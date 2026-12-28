# Candidate Directive: Forensic Learning Record (Deep Inspection): matrixorigin/matrixone

- **Directive ID**: `CD-REV-798269`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `matrixorigin-matrixone`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`
- **Observed At**: 2026-12-28T15:05:55.660Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
In [CI run 52157218578 / job
161281582125](https://github.com/matrixorigin/matrixone/actions/runs/52157218578/job/161281582125)
(`TestIssue35405LockserviceFencingIsolation`), the recovery transaction
failed inside `txnClient.New()` with `cannot commit a orphan transaction
on invalid cn` joined with `transaction error: update txn snapshot`,
even though it waited behind `waitMarkAllActiveAbortedC` until
`service.Resume()` completed and Round 2 logged `abortedCount: 0`:
1. **Stale pre-barrier `createAt` self-aborts post-`Resume`
transactions**: `newTxnOperator` / `initForRestart`
(`pkg/txn/client/operator.go`) stamped `op.reset.createAt = time.Now()`
before `doCreateTxn` waited on `waitMarkAllActiveAbortedC` (or
`pausedC`). When a concurrent in-flight commit from the same fence wave
(`delete from m

**File**: `pkg/tests/issues/issue_test.go` (modified, +0/-6)
```diff
@@ -1009,12 +1009,6 @@ func TestIssue35405LockserviceFencingIsolation(t *testing.T) {
 		require.ErrorAs(t, longErr, &longCodeErr, "long SQL returned %v", longErr)
 		require.Equal(t, moerr.ErrCannotCommitOnInvalidCN, longCodeErr.ErrorCode())
 
-		// The abort worker can cancel SQL while pending commits still keep the
-		// CN fenced. Wait for TN to clear the fence before starting a new txn.
-		require.Eventually(t, func() bool {
-			return !allocator.HasInvalidService(lockSID)
-		}, 10*time.Second, 10*time.Millisecond, "TN did not clear the fence for %s", lockSID)
-
 		// Post-Resume admission must succeed, and re-inserting key 0 proves the
 		// interrupted long txn rolled back its workspace and released its row lock.
 		err = exec.ExecTxn(ctx, func(txn executor.TxnExecutor) error {
```

**File**: `pkg/txn/client/client.go` (modified, +179/-81)
```diff
@@ -229,9 +229,10 @@ type txnClientLifecycle struct {
 // txnOperator pointers are reused by RestartTxn, so a pointer alone is not a
 // sufficient identity for work that is collected now and applied later.
 type activeTxnGeneration struct {
-	op       *txnOperator
-	txnID    string
-	createAt time.Time
+	op         *txnOperator
+	generation uint64
+	txnID      string
+	createAt   time.Time
 }
 
 func (g activeTxnGeneration) tryMarkAborted(reason error) (marked, retry bool) {
@@ -241,7 +242,7 @@ func (g activeTxnGeneration) tryMarkAborted(reason error) (marked, retry bool) {
 		// and needs the invalid-service fence to remain in effect.
 		return false, true
 	}
-	return g.op.markAbortedAndUnlock(g.txnID, g.createAt, reason), false
+	return g.op.markAbortedAndUnlock(g.generation, g.txnID, g.createAt, reason), false
 }
 
 type abortObservation struct {
@@ -310,6 +311,13 @@ type txnClient struct {
 		// FIFO queue for ready to active txn
 		waitActiveTxns            activeTxnQueue
 		waitMarkAllActiveAbortedC chan struct{}
+		// Monotonic admission/abort cutoffs guarded by client.mu so that
+		// transactions admitted after an abort barrier clears never compare
+		// older than pre-Resume observations, and transactions admitted before
+		// a barrier is installed always compare older than that observation.
+		lastAdmittedAt  time.Time
+		lastAbortCutoff time.Time
+		handledAbortAt  time.Time
 	}
 
 	// abortC only carries wakeups. latestAbortObservation retains the newest invalid-CN
@@ -350,7 +358,7 @@ func (client *txnClient) addActiveTxn(op *txnOperator) {
 // latestAbortObservation is already visible here and the creator marks op itself.
 func (client *txnClient) markTxnAbortedIfObserved(op *txnOperator) {
 	if observation := client.atomic.latestAbortObservation.Load(); observation != nil &&
-		op.reset.createAt.Before(observation.at) {
+		op.reset.admittedAt.Before(observation.at) {
 		op.markAbortedIfGeneration(string(op.reset.txnID), op.reset.createAt, observation.err)
 	}
 }
@@ -425,11 +433,12 @@ func (client *txnClient) collectActiveTxnGenerationsBefore(
 		shard := &client.activeTxns[i]
 		shard.RLock()
 		for txnID, op := range shard.txns {
-			if op.reset.createAt.Before(cutoff) {
+			if op.reset.admittedAt.Before(cutoff) {
 				generations = append(generations, activeTxnGeneration{
-					op:       op,
-					txnID:    txnID,
-					createAt: op.reset.createAt,
+					op:         op,
+					generation: op.generation.Load(),
+					txnID:      txnID,
+					createAt:   op.reset.createAt,
 				})
 			}
 		}
@@ -1179,6 +1188,11 @@ func (client *txnClient) waitForReadyLocked(
 			case <-pausedC:
 			}
 			client.mu.Lock()
+			// A fence may have appeared while paused. Waiting for it can
+			// drop client.mu again, so the loop must also recheck pause.
+			if err := client.waitMarkAllActiveAbortedLocked(ctx); err != nil {
+				return err
+			}
 			client.logger.Warn("txn client is in ready state",
 				zap.String("txn ID", hex.EncodeToString(txnID)))
 		}
@@ -1233,6 +1247,14 @@ func (client *txnClient) tryOpenAdmittedTxn(ctx context.Context, op *txnOperator
 // openReadyTxnLocked consumes client.mu and performs the sole admission
 // transition, shared by ordinary creation and the proven non-waiting path.
 func (client *txnClient) openReadyTxnLocked(op *txnOperator) {
+	now := time.Now()
+	if !client.mu.lastAbortCutoff.IsZero() && !now.After(client.mu.lastAbortCutoff) {
+		now = client.mu.lastAbortCutoff.Add(time.Nanosecond)
+	}
+	op.reset.admittedAt = now
+	if now.After(client.mu.lastAdmittedAt) {
+		client.mu.lastAdmittedAt = now
+	}
 
 	if !op.opts.options.UserTxn() ||
 		client.mu.users < client.maxActiveTxn {
@@ -1262,14 +1284,11 @@ func (client *txnClient) closeTxn(ctx context.Context, txnOp TxnOperator, event
 	txn := event.Txn
 	key := string(txn.ID)
 
-	// markAllActiveTxnAborted only sends a non-blocking signal to abortC and
-	// does not touch client.mu, so no need to hold the lock here. Holding it
-	// on every close caused heavy mutex contention under high-concurrency
-	// autocommit workloads (sysbench point_select 1000vu). Preserve the
-	// original signal-before-remove ordering. The abort signal is
-	// asynchronous, so correctness does not rely on the closing txn being
-	// observed by the later active-txn traversal. removeActiveTxn uses its
-	// own sharded lock.
+	// Normal closes skip client.mu here to avoid hot-path contention under
+	// high-concurrency autocommit workloads. Only a genuine non-locally-aborted
+	// invalid-CN commit enters markAllActiveTxnAborted, which installs the
+	// admission barrier under client.mu before removing the trigger txn from
+	// activeTxns so new admissions cannot slip past the fence before Resume.
 	if moerr.IsMoErrCode(event.Err, moerr.ErrCannotCommitOnInvalidCN) &&
 		!event.LocallyAborted {
 		serviceID := txn.LockService
@@ -1367,10 +1386,13 @@ func (client *txnClient) releaseUserTxnLocked() []*txnOperator {
 	if client.mu.users < 0 {
 		panic("BUG: 
```

**File**: `pkg/txn/client/client_test.go` (modified, +492/-14)
```diff
@@ -1433,7 +1433,7 @@ func TestAbortScanDoesNotCancelCommittedSQL(t *testing.T) {
 
 				// The scan observes a live transaction, but delivers the fence
 				// after commit and before the frontend releases its own token.
-				cutoff := op.(*txnOperator).reset.createAt.Add(time.Nanosecond)
+				cutoff := op.(*txnOperator).reset.admittedAt.Add(time.Nanosecond)
 				collected := client.collectActiveTxnGenerationsBefore(cutoff)
 				require.Len(t, collected, 1)
 				commitCtx := WithRunSQLSkipToken(sqlCtx, token)
@@ -1471,7 +1471,7 @@ func TestAbortScanDoesNotMarkRestartedGeneration(t *testing.T) {
 		// generation, then delay the mutation until the same operator pointer has
 		// been reused by RestartTxn.
 		collected := client.collectActiveTxnGenerationsBefore(
-			old.reset.createAt.Add(time.Nanosecond))
+			old.reset.admittedAt.Add(time.Nanosecond))
 		require.Len(t, collected, 1)
 		require.Same(t, old, collected[0].op)
 
@@ -2843,7 +2843,199 @@ func TestWaitAbortMarked(t *testing.T) {
 	require.NoError(t, tc.openTxn(context.Background(), op))
 }
 
+type fixedTxnIDGenerator struct {
+	id []byte
+}
+
+func (g fixedTxnIDGenerator) Generate() []byte {
+	return append([]byte(nil), g.id...)
+}
+
 func TestDirectAdmissionPublishedAfterAbortScanIsMarked(t *testing.T) {
+	runtime.SetupServiceBasedRuntime("", runtime.DefaultRuntime())
+	targetID := []byte("direct-admission-race-txn")
+	tc := NewTxnClient("", newTestTxnSender())
+	defer func() { require.NoError(t, tc.Close()) }()
+	tc.Resume()
+	client := tc.(*txnClient)
+	client.generator = fixedTxnIDGenerator{id: targetID}
+
+	// Park the creator strictly between openReadyTxnLocked (which releases
+	// client.mu and records the admission cutoff) and addActiveTxn (which
+	// publishes op into its shard). Storing latestAbortObservation while the
+	// shard is locked without waking the worker isolates the creator-side
+	// markTxnAbortedIfObserved handshake.
+	targetShard := client.getActiveTxnShard(string(targetID))
+	targetShard.Lock()
+	unlocked := false
+	defer func() {
+		if !unlocked {
+			targetShard.Unlock()
+		}
+	}()
+
+	resultC := make(chan txnCreateResult, 1)
+	go func() {
+		created, err := tc.New(context.Background(), timestamp.Timestamp{}, WithUserTxn())
+		resultC <- txnCreateResult{op: created, err: err}
+	}()
+
+	require.Eventually(t, func() bool {
+		client.mu.RLock()
+		defer client.mu.RUnlock()
+		return client.mu.users == 1
+	}, 5*time.Second, time.Millisecond)
+
+	reason := moerr.NewCannotCommitOnInvalidCNNoCtx()
+	client.mu.RLock()
+	cutoff := client.mu.lastAdmittedAt.Add(time.Nanosecond)
+	client.mu.RUnlock()
+	client.atomic.latestAbortObservation.Store(&abortObservation{
+		at:  cutoff,
+		err: reason,
+	})
+
+	targetShard.Unlock()
+	unlocked = true
+
+	var result txnCreateResult
+	select {
+	case result = <-resultC:
+	case <-time.After(5 * time.Second):
+		t.Fatal("direct admission did not finish after shard unlock")
+	}
+	require.Error(t, result.err)
+	var abortErr *moerr.Error
+	require.ErrorAs(t, result.err, &abortErr)
+	require.Equal(t, moerr.ErrCannotCommitOnInvalidCN, abortErr.ErrorCode())
+	require.Nil(t, result.op)
+	require.Zero(t, client.atomic.activeTxnCount.Load())
+	client.mu.RLock()
+	users := client.mu.users
+	client.mu.RUnlock()
+	require.Zero(t, users)
+}
+
+type admissionWaitContext struct {
+	context.Context
+	waits chan struct{}
+}
+
+func (c *admissionWaitContext) Done() <-chan struct{} {
+	select {
+	case c.waits <- struct{}{}:
+	default:
+	}
+	return c.Context.Done()
+}
+
+func TestPausedAdmissionRechecksAbortBarrier(t *testing.T) {
+	for _, entry := range []string{"New", "RestartTxn", "GetLatestSnapshot"} {
+		t.Run(entry, func(t *testing.T) {
+			RunTxnTests(func(tc TxnClient, _ rpc.TxnSender) {
+				ctx, cancel := context.WithTimeout(t.Context(), 5*time.Second)
+				defer cancel()
+				client := tc.(*txnClient)
+				var reusable TxnOperator
+				if entry == "RestartTxn" {
+					var err error
+					reusable, err = client.New(ctx, timestamp.Timestamp{})
+					require.NoError(t, err)
+					require.NoError(t, reusable.Rollback(ctx))
+				}
+				service := &blockingResumeLockService{entered: make(chan struct{}), release: make(chan struct{})}
+				release := sync.OnceFunc(func() { close(service.release) })
+				defer release()
+				client.lockService = service
+				client.Pause()
+				waitCtx := &admissionWaitContext{Context: ctx, waits: make(chan struct{}, 1)}
+				done := make(chan txnCreateResult, 1)
+				go func() {
+					var op TxnOperator
+					var err error
+					switch entry {
+					case "New":
+						op, err = client.New(waitCtx, timestamp.Timestamp{}, WithTxnMode(txn.TxnMode_Optimistic))
+					case "RestartTxn":
+						op, err = client.RestartTxn(waitCtx, reusable, timestamp.Timestamp{}, WithTxnMode(txn.TxnMode_Optimistic))
+					case "GetLatestSnapshot":
+						_, err = client.GetLatestSnapshot(waitCtx, timestamp.Timestamp{})
+					}
+					done <- txnCreateResult{op: op, err: err}
+				}()
+				select {
+			
```

**File**: `pkg/txn/client/operator.go` (modified, +16/-5)
```diff
@@ -270,6 +270,7 @@ type txnOperator struct {
 	lockService         lockservice.LockService
 	timestampWaiter     TimestampWaiter
 	terminalCall        atomic.Uint32
+	generation          atomic.Uint64
 	catalogReadRevision atomic.Uint64
 
 	// Published snapshot writes hold both mu and snapshotMu. GC reads
@@ -305,6 +306,7 @@ type txnOperator struct {
 		waiter                             *activeTxnWaiter
 		waitActiveCost                     time.Duration
 		createAt                           time.Time
+		admittedAt                         time.Time // Abort cutoff set under client.mu before queue or shard publication.
 		commitAt                           time.Time
 		createTs                           timestamp.Timestamp
 		cannotCleanWorkspace               atomic.Bool
@@ -745,6 +747,7 @@ func (tc *txnOperator) initWithRunSQLGate(
 
 	tc.initReset(sealRunSQL)
 	tc.initProtectedFields(sealRunSQL)
+	tc.generation.Add(1)
 	tc.catalogReadRevision.Add(1)
 
 	tc.mu.txn = txnMeta
@@ -771,6 +774,7 @@ func (tc *txnOperator) initReset(sealRunSQL bool) {
 	tc.reset.waiter = nil
 	tc.reset.waitActiveCost = 0
 	tc.reset.createAt = time.Time{}
+	tc.reset.admittedAt = time.Time{}
 	tc.reset.commitAt = time.Time{}
 	tc.reset.createTs = timestamp.Timestamp{}
 	tc.reset.cannotCleanWorkspace.Store(false)
@@ -2710,14 +2714,21 @@ func (tc *txnOperator) markAbortedIfGeneration(
 	reason error,
 ) bool {
 	tc.mu.Lock()
-	return tc.markAbortedAndUnlock(txnID, createAt, reason)
+	return tc.markAbortedAndUnlock(tc.generation.Load(), txnID, createAt, reason)
 }
 
-func (tc *txnOperator) markAbortedAndUnlock(txnID string, createAt time.Time, reason error) bool {
+func (tc *txnOperator) markAbortedAndUnlock(
+	generation uint64,
+	txnID string,
+	createAt time.Time,
+	reason error,
+) bool {
 	// A skipped SQL token can outlive commit. A delayed scan must not
-	// cancel that statement after the transaction has closed.
-	if tc.mu.closed || tc.opts.options.ReadOnly() || string(tc.reset.txnID) != txnID ||
-		!tc.reset.createAt.Equal(createAt) {
+	// cancel that statement after the transaction has closed. Checking
+	// generation under tc.mu first also prevents a stale worker from reading
+	// reset fields of a restarted generation before openReadyTxnLocked finishes.
+	if tc.mu.closed || tc.opts.options.ReadOnly() || tc.generation.Load() != generation ||
+		string(tc.reset.txnID) != txnID || !tc.reset.createAt.Equal(createAt) {
 		tc.mu.Unlock()
 		return false
 	}
```

---
```

## Identified Root Cause / Problem
In [CI run 52157218578 / job
161281582125](https://github.com/matrixorigin/matrixone/actions/runs/52157218578/job/161281582125)
(`TestIssue35405LockserviceFencingIsolation`), the recovery transaction
failed inside `txnClient.New()` with `cannot commit a orphan transaction
on invalid cn` joined with `transaction error: update txn snapshot`,
even though it waited behind `waitMarkAllActiveAbortedC` until
`service.Resume()` completed and Round 2 logged `abortedCount: 0`:
1. **Stale pre-barrier `createAt` self-aborts post-`Resume`
transactions**: `newTxnOperator` / `initForRestart`
(`pkg/txn/client/operator.go`) stamped `op.reset.createAt = time.Now()`
before `doCreateTxn` waited on `waitMarkAllActiveAbortedC` (or
`pausedC`). When a concurrent in-flight commit from the same fence wave
(`delete from m

**File**: `pkg/tests/issues/issue_test.go` (modified, +0/-6)
```diff
@@ -1009,12 +1009,6 @@ func TestIssue35405LockserviceFencingIsolation(t *testing.T) {
 		require.ErrorAs(t, longErr, &longCodeErr, "long SQL returned %v", longErr)
 		require.Equal(t, moerr.ErrCannotCommitOnInvalidCN, longCodeErr.ErrorCode())
 
-		// The abort worker can cancel SQL while pending commits still keep the
-		// CN fenced. Wait for TN to clear the fence before starting a new txn.
-		require.Eventually(t, func() bool {
-			return !allocator.HasInvalidService(lockSID)
-		}, 10*time.Second, 10*time.Millisecond, "TN did not clear the fence for %s", lockSID)
-
 		// Post-Resume admission must succeed, and re-inserting key 0 proves the
 		// interrupted long txn rolled back its workspace and released its row lock.
 		err = exec.ExecTxn(ctx, func(txn executor.TxnExecutor) error {
```

**File**: `pkg/txn/client/client.go` (modified, +179/-81)
```diff
@@ -229,9 +229,10 @@ type txnClientLifecycle struct {
 // txnOperator pointers are reused by RestartTxn, so a pointer alone is not a
 // sufficient identity for work that is collected now and applied later.
 type activeTxnGeneration struct {
-	op       *txnOperator
-	txnID    string
-	createAt time.Time
+	op         *txnOperator
+	generation uint64
+	txnID      string
+	createAt   time.Time
 }
 
 func (g activeTxnGeneration) tryMarkAborted(reason error) (marked, retry bool) {
@@ -241,7 +242,7 @@ func (g activeTxnGeneration) tryMarkAborted(reason error) (marked, retry bool) {
 		// and needs the invalid-service fence to remain in effect.
 		return false, true
 	}
-	return g.op.markAbortedAndUnlock(g.txnID, g.createAt, reason), false
+	return g.op.markAbortedAndUnlock(g.generation, g.txnID, g.createAt, reason), false
 }
 
 type abortObservation struct {
@@ -310,6 +311,13 @@ type txnClient struct {
 		// FIFO queue for ready to active txn
 		waitActiveTxns            activeTxnQueue
 		waitMarkAllActiveAbortedC chan struct{}
+		// Monotonic admission/abort cutoffs guarded by client.mu so that
+		// transactions admitted after an abort barrier clears never compare
+		// older than pre-Resume observations, and transactions admitted before
+		// a barrier is installed always compare older than that observation.
+		lastAdmittedAt  time.Time
+		lastAbortCutoff time.Time
+		handledAbortAt  time.Time
 	}
 
 	// abortC only carries wakeups. latestAbortObservation retains the newest invalid-CN
@@ -350,7 +358,7 @@ func (client *txnClient) addActiveTxn(op *txnOperator) {
 // latestAbortObservation is already visible here and the creator marks op itself.
 func (client *txnClient) markTxnAbortedIfObserved(op *txnOperator) {
 	if observation := client.atomic.latestAbortObservation.Load(); observation != nil &&
-		op.reset.createAt.Before(observation.at) {
+		op.reset.admittedAt.Before(observation.at) {
 		op.markAbortedIfGeneration(string(op.reset.txnID), op.reset.createAt, observation.err)
 	}
 }
@@ -425,11 +433,12 @@ func (client *txnClient) collectActiveTxnGenerationsBefore(
 		shard := &client.activeTxns[i]
 		shard.RLock()
 		for txnID, op := range shard.txns {
-			if op.reset.createAt.Before(cutoff) {
+			if op.reset.admittedAt.Before(cutoff) {
 				generations = append(generations, activeTxnGeneration{
-					op:       op,
-					txnID:    txnID,
-					createAt: op.reset.createAt,
+					op:         op,
+					generation: op.generation.Load(),
+					txnID:      txnID,
+					createAt:   op.reset.createAt,
 				})
 			}
 		}
@@ -1179,6 +1188,11 @@ func (client *txnClient) waitForReadyLocked(
 			case <-pausedC:
 			}
 			client.mu.Lock()
+			// A fence may have appeared while paused. Waiting for it can
+			// drop client.mu again, so the loop must also recheck pause.
+			if err := client.waitMarkAllActiveAbortedLocked(ctx); err != nil {
+				return err
+			}
 			client.logger.Warn("txn client is in ready state",
 				zap.String("txn ID", hex.EncodeToString(txnID)))
 		}
@@ -1233,6 +1247,14 @@ func (client *txnClient) tryOpenAdmittedTxn(ctx context.Context, op *txnOperator
 // openReadyTxnLocked consumes client.mu and performs the sole admission
 // transition, shared by ordinary creation and the proven non-waiting path.
 func (client *txnClient) openReadyTxnLocked(op *txnOperator) {
+	now := time.Now()
+	if !client.mu.lastAbortCutoff.IsZero() && !now.After(client.mu.lastAbortCutoff) {
+		now = client.mu.lastAbortCutoff.Add(time.Nanosecond)
+	}
+	op.reset.admittedAt = now
+	if now.After(client.mu.lastAdmittedAt) {
+		client.mu.lastAdmittedAt = now
+	}
 
 	if !op.opts.options.UserTxn() ||
 		client.mu.users < client.maxActiveTxn {
@@ -1262,14 +1284,11 @@ func (client *txnClient) closeTxn(ctx context.Context, txnOp TxnOperator, event
 	txn := event.Txn
 	key := string(txn.ID)
 
-	// markAllActiveTxnAborted only sends a non-blocking signal to abortC and
-	// does not touch client.mu, so no need to hold the lock here. Holding it
-	// on every close caused heavy mutex contention under high-concurrency
-	// autocommit workloads (sysbench point_select 1000vu). Preserve the
-	// original signal-before-remove ordering. The abort signal is
-	// asynchronous, so correctness does not rely on the closing txn being
-	// observed by the later active-txn traversal. removeActiveTxn uses its
-	// own sharded lock.
+	// Normal closes skip client.mu here to avoid hot-path contention under
+	// high-concurrency autocommit workloads. Only a genuine non-locally-aborted
+	// invalid-CN commit enters markAllActiveTxnAborted, which installs the
+	// admission barrier under client.mu before removing the trigger txn from
+	// activeTxns so new admissions cannot slip past the fence before Resume.
 	if moerr.IsMoErrCode(event.Err, moerr.ErrCannotCommitOnInvalidCN) &&
 		!event.LocallyAborted {
 		serviceID := txn.LockService
@@ -1367,10 +1386,13 @@ func (client *txnClient) releaseUserTxnLocked() []*txnOperator {
 	if client.mu.users < 0 {
 		panic("BUG: 
```

**File**: `pkg/txn/client/client_test.go` (modified, +492/-14)
```diff
@@ -1433,7 +1433,7 @@ func TestAbortScanDoesNotCancelCommittedSQL(t *testing.T) {
 
 				// The scan observes a live transaction, but delivers the fence
 				// after commit and before the frontend releases its own token.
-				cutoff := op.(*txnOperator).reset.createAt.Add(time.Nanosecond)
+				cutoff := op.(*txnOperator).reset.admittedAt.Add(time.Nanosecond)
 				collected := client.collectActiveTxnGenerationsBefore(cutoff)
 				require.Len(t, collected, 1)
 				commitCtx := WithRunSQLSkipToken(sqlCtx, token)
@@ -1471,7 +1471,7 @@ func TestAbortScanDoesNotMarkRestartedGeneration(t *testing.T) {
 		// generation, then delay the mutation until the same operator pointer has
 		// been reused by RestartTxn.
 		collected := client.collectActiveTxnGenerationsBefore(
-			old.reset.createAt.Add(time.Nanosecond))
+			old.reset.admittedAt.Add(time.Nanosecond))
 		require.Len(t, collected, 1)
 		require.Same(t, old, collected[0].op)
 
@@ -2843,7 +2843,199 @@ func TestWaitAbortMarked(t *testing.T) {
 	require.NoError(t, tc.openTxn(context.Background(), op))
 }
 
+type fixedTxnIDGenerator struct {
+	id []byte
+}
+
+func (g fixedTxnIDGenerator) Generate() []byte {
+	return append([]byte(nil), g.id...)
+}
+
 func TestDirectAdmissionPublishedAfterAbortScanIsMarked(t *testing.T) {
+	runtime.SetupServiceBasedRuntime("", runtime.DefaultRuntime())
+	targetID := []byte("direct-admission-race-txn")
+	tc := NewTxnClient("", newTestTxnSender())
+	defer func() { require.NoError(t, tc.Close()) }()
+	tc.Resume()
+	client := tc.(*txnClient)
+	client.generator = fixedTxnIDGenerator{id: targetID}
+
+	// Park the creator strictly between openReadyTxnLocked (which releases
+	// client.mu and records the admission cutoff) and addActiveTxn (which
+	// publishes op into its shard). Storing latestAbortObservation while the
+	// shard is locked without waking the worker isolates the creator-side
+	// markTxnAbortedIfObserved handshake.
+	targetShard := client.getActiveTxnShard(string(targetID))
+	targetShard.Lock()
+	unlocked := false
+	defer func() {
+		if !unlocked {
+			targetShard.Unlock()
+		}
+	}()
+
+	resultC := make(chan txnCreateResult, 1)
+	go func() {
+		created, err := tc.New(context.Background(), timestamp.Timestamp{}, WithUserTxn())
+		resultC <- txnCreateResult{op: created, err: err}
+	}()
+
+	require.Eventually(t, func() bool {
+		client.mu.RLock()
+		defer client.mu.RUnlock()
+		return client.mu.users == 1
+	}, 5*time.Second, time.Millisecond)
+
+	reason := moerr.NewCannotCommitOnInvalidCNNoCtx()
+	client.mu.RLock()
+	cutoff := client.mu.lastAdmittedAt.Add(time.Nanosecond)
+	client.mu.RUnlock()
+	client.atomic.latestAbortObservation.Store(&abortObservation{
+		at:  cutoff,
+		err: reason,
+	})
+
+	targetShard.Unlock()
+	unlocked = true
+
+	var result txnCreateResult
+	select {
+	case result = <-resultC:
+	case <-time.After(5 * time.Second):
+		t.Fatal("direct admission did not finish after shard unlock")
+	}
+	require.Error(t, result.err)
+	var abortErr *moerr.Error
+	require.ErrorAs(t, result.err, &abortErr)
+	require.Equal(t, moerr.ErrCannotCommitOnInvalidCN, abortErr.ErrorCode())
+	require.Nil(t, result.op)
+	require.Zero(t, client.atomic.activeTxnCount.Load())
+	client.mu.RLock()
+	users := client.mu.users
+	client.mu.RUnlock()
+	require.Zero(t, users)
+}
+
+type admissionWaitContext struct {
+	context.Context
+	waits chan struct{}
+}
+
+func (c *admissionWaitContext) Done() <-chan struct{} {
+	select {
+	case c.waits <- struct{}{}:
+	default:
+	}
+	return c.Context.Done()
+}
+
+func TestPausedAdmissionRechecksAbortBarrier(t *testing.T) {
+	for _, entry := range []string{"New", "RestartTxn", "GetLatestSnapshot"} {
+		t.Run(entry, func(t *testing.T) {
+			RunTxnTests(func(tc TxnClient, _ rpc.TxnSender) {
+				ctx, cancel := context.WithTimeout(t.Context(), 5*time.Second)
+				defer cancel()
+				client := tc.(*txnClient)
+				var reusable TxnOperator
+				if entry == "RestartTxn" {
+					var err error
+					reusable, err = client.New(ctx, timestamp.Timestamp{})
+					require.NoError(t, err)
+					require.NoError(t, reusable.Rollback(ctx))
+				}
+				service := &blockingResumeLockService{entered: make(chan struct{}), release: make(chan struct{})}
+				release := sync.OnceFunc(func() { close(service.release) })
+				defer release()
+				client.lockService = service
+				client.Pause()
+				waitCtx := &admissionWaitContext{Context: ctx, waits: make(chan struct{}, 1)}
+				done := make(chan txnCreateResult, 1)
+				go func() {
+					var op TxnOperator
+					var err error
+					switch entry {
+					case "New":
+						op, err = client.New(waitCtx, timestamp.Timestamp{}, WithTxnMode(txn.TxnMode_Optimistic))
+					case "RestartTxn":
+						op, err = client.RestartTxn(waitCtx, reusable, timestamp.Timestamp{}, WithTxnMode(txn.TxnMode_Optimistic))
+					case "GetLatestSnapshot":
+						_, err = client.GetLatestSnapshot(waitCtx, timestamp.Timestamp{})
+					}
+					done <- txnCreateResult{op: op, err: err}
+				}()
+				select {
+			
```

**File**: `pkg/txn/client/operator.go` (modified, +16/-5)
```diff
@@ -270,6 +270,7 @@ type txnOperator struct {
 	lockService         lockservice.LockService
 	timestampWaiter     TimestampWaiter
 	terminalCall        atomic.Uint32
+	generation          atomic.Uint64
 	catalogReadRevision atomic.Uint64
 
 	// Published snapshot writes hold both mu and snapshotMu. GC reads
@@ -305,6 +306,7 @@ type txnOperator struct {
 		waiter                             *activeTxnWaiter
 		waitActiveCost                     time.Duration
 		createAt                           time.Time
+		admittedAt                         time.Time // Abort cutoff set under client.mu before queue or shard publication.
 		commitAt                           time.Time
 		createTs                           timestamp.Timestamp
 		cannotCleanWorkspace               atomic.Bool
@@ -745,6 +747,7 @@ func (tc *txnOperator) initWithRunSQLGate(
 
 	tc.initReset(sealRunSQL)
 	tc.initProtectedFields(sealRunSQL)
+	tc.generation.Add(1)
 	tc.catalogReadRevision.Add(1)
 
 	tc.mu.txn = txnMeta
@@ -771,6 +774,7 @@ func (tc *txnOperator) initReset(sealRunSQL bool) {
 	tc.reset.waiter = nil
 	tc.reset.waitActiveCost = 0
 	tc.reset.createAt = time.Time{}
+	tc.reset.admittedAt = time.Time{}
 	tc.reset.commitAt = time.Time{}
 	tc.reset.createTs = timestamp.Timestamp{}
 	tc.reset.cannotCleanWorkspace.Store(false)
@@ -2710,14 +2714,21 @@ func (tc *txnOperator) markAbortedIfGeneration(
 	reason error,
 ) bool {
 	tc.mu.Lock()
-	return tc.markAbortedAndUnlock(txnID, createAt, reason)
+	return tc.markAbortedAndUnlock(tc.generation.Load(), txnID, createAt, reason)
 }
 
-func (tc *txnOperator) markAbortedAndUnlock(txnID string, createAt time.Time, reason error) bool {
+func (tc *txnOperator) markAbortedAndUnlock(
+	generation uint64,
+	txnID string,
+	createAt time.Time,
+	reason error,
+) bool {
 	// A skipped SQL token can outlive commit. A delayed scan must not
-	// cancel that statement after the transaction has closed.
-	if tc.mu.closed || tc.opts.options.ReadOnly() || string(tc.reset.txnID) != txnID ||
-		!tc.reset.createAt.Equal(createAt) {
+	// cancel that statement after the transaction has closed. Checking
+	// generation under tc.mu first also prevents a stale worker from reading
+	// reset fields of a restarted generation before openReadyTxnLocked finishes.
+	if tc.mu.closed || tc.opts.options.ReadOnly() || tc.generation.Load() != generation ||
+		string(tc.reset.txnID) != txnID || !tc.reset.createAt.Equal(createAt) {
 		tc.mu.Unlock()
 		return false
 	}
```

---

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
