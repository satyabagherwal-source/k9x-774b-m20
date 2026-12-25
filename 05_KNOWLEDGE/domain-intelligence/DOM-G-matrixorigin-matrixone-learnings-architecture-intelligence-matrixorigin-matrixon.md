# Domain G — Architecture Intelligence: Architecture Intelligence: matrixorigin-matrixone-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin-matrixone-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T13:24:11.660Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-matrixorigin-matrixone-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin-matrixone-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T13:24:11.660Z`  
> **Learning ID**: `LEARN-EVO-matrixorigin-matrixone-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin-matrixone-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source**: github ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Source Version**: `6c89baeb`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-25T13:24:02.255Z  
> **Learning ID**: `learn-github-matrixorigin-matrixone`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): matrixorigin/matrixone

> **Canonical Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-25T13:24:02.246Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `matrixorigin/matrixone`
- **Description**: AI-native HTAP database with Git-for-Data and built-in vector search, serving as the data and memory backbone for intelligent agents and applications.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 2076 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `clients/python/examples/example_20_sqlalchemy_engine_integration.py`
```
#!/usr/bin/env python3

# Copyright 2021 - 2022 Matrix Origin
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#      http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

"""
Example 20: SQLAlchemy Engine Integration - Comprehensive SQLAlchemy Engine Operations

MatrixOne SQLAlchemy Engine Integration Example

This example demonstrates how to use MatrixOne Client and AsyncClient
with existing SQLAlchemy engines, making it easy to integrate MatrixOne
into existing SQLAlchemy-based projects.
"""

import asyncio
import logging
from sqlalchemy import create_engine, text
from sqlalchemy.ext.asyncio import create_async_engine
from matrixone import Client, AsyncClient
from matrixone.config import get_connection_params, print_config
from matrixone.logger import create_default_logger

# Create MatrixOne logger for all logging
logger = create_default_logger(sql_log_mode="auto")


class SQLAlchemyEngineIntegrationDemo:
    """Demonstrates SQLAlchemy engine integration capabilities with comprehensive testing."""

    def __init__(self):
        self.logger = create_default_logger(sql_log_mode="auto")
        self.results = {
            'tests_run': 0,
            'tests_passed': 0,
            'tests_failed': 0,
            'unexpected_results': [],
            'engine_integration_performance': {},
        }

    def test_sync_engine_integration(self):
        """Test sync SQLAlchemy engine integration"""
        print("\n=== Sync SQLAlchemy Engine Integration Tests ===")

        self.results['tests_run'] += 1

        try:
            # Get connection parameters from config
            host, port, user, password, database = get_connection_params()

            # Test sync engine integration
            self.logger.info("Test: Sync SQLAlchemy Engine Integration")
            try:
                # Create SQLAlchemy engine
                connection_string = f"mysql+pymysql://{user}:{password}@{host}:{port}/{database}"
                engine = create_engine(connection_string)

                # Create MatrixOne Client from existing SQLAlchemy engine
                client = Client.from_engine(engine)
                self.logger.info("✅ Created MatrixOne Client from SQLAlchemy engine")

                # Test basic functionality
                result = client.execute("SELECT 1 as test_value")
                rows = result.fetchall()
                self.logger.info(f"📊 Test query result: {rows[0][0]}")

                # Test database operations
                test_db = "demo_engine_db"
                client.execute(f"CREATE DATABASE IF NOT EXISTS {test_db}")
                client.execute(f"USE {test_db}")

                # Create test table
                client.execute("DROP TABLE IF EXISTS engine_test")
                client.execute("CREATE TABLE engine_test (id INT PRIMARY KEY, name VARCHAR(100))")

                # Insert test data
                client.execute("INSERT INTO engine_test VALUES (1, 'Test Data 1')")
                client.execute("INSERT INTO engine_test VALUES (2, 'Test Data 2')")

                # Query test data
                result = client.execute("SELECT COUNT(*) FROM engine_test")
                count = result.fetchone()[0]
                self.logger.info(f"📊 Test table has {count} records")

                # Cleanup
                client.execute(f"DROP DATABASE IF EXISTS {test_db}")

                self.results['tests_passed'] += 1

            except Exception as e:
                self.logger.error(f"❌ Sync engine integration test failed: {e}")
                self.results['tests_failed'] += 1
                self.results['unexpected_results'].append({'test': 'Sync SQLAlchemy Engine Integration', 'error': str(e)})

        except Exception as e:
            self.logger.error(f"❌ Sync engine integration test failed: {e}")
            self.results['tests_failed'] += 1
            self.results['unexpected_results'].append({'test': 'Sync Engine Integration', 'error': str(e)})

    async def test_async_engine_integration(self):
        """Test async SQLAlchemy engine integration"""
        print("\n=== Async SQLAlchemy Engine Integration Tests ===")

        self.results['tests_run'] += 1

        try:
            # Get connection parameters from config
            host, port, user, password, database = get_connection_params()

            # Test async engine integration
            self.logger.info("Test: Async SQLAlchemy Engine Integration")
            try:
                # Create async SQLAlchemy engine
                connection_string = f"mysql+aiomysql://{user}:{password}@{host}:{port}/{database}"
                async_engine = create_async_engine(connection_string)

                # Create MatrixOne AsyncClient from existing SQLAlchemy engine
                client = AsyncClient.from_engine(async_engine)
                self.logger.info("✅ Created MatrixOne AsyncClient from SQLAlchemy engine")

                # Test basic functionality
                result = await client.execute("SELECT 1 as async_test_value")
                rows = result.fetchall()
                self.logger.info(f"📊 Async test query result: {rows[0][0]}")

                # Test database operations
                test_db = "demo_async_engine_db"
                await client.execute(f"CREATE DATABASE IF NOT EXISTS {test_db}")
                await client.execute(f"USE {test_db}")

                # Create test table
                await client.execute("DROP TABLE IF EXISTS async_engine_test")
                await client.execute("CREATE TABLE async_engine_test (id INT PRIMARY KEY, name VARCHAR(100))")

                # Insert test data
                await client.execute("INSERT INTO async_engine_test VALUES (1, 'Async Test Data 1')")
                await client.execute("INSERT INTO async_engine_test VALUES (2, 'Async Test Data 2')")

                # Query test data
                result = await client.execute("SELECT COUNT(*) FROM async_engine_test")
                count = result.fetchone()[0]
                self.logger.info(f"📊 Async test table has {count} records")

                # Cleanup
                await client.execute(f"DROP DATABASE IF EXISTS {test_db}")
                await client.disconnect()

                self.results['tests_passed'] += 1

            except Exception as e:
                self.logger.error(f"❌ Async engine integration test failed: {e}")
                self.results['tests_failed'] += 1
                self.results['unexpected_results'].append({'test': 'Async SQLAlchemy Engine Integration', 'error': str(e)})

        except Exception as e:
            self.logger.error(f"❌ Async engine integration test failed: {e}")
            self.results['tests_failed'] += 1
            self.results['unexpected_results'].append({'test': 'Async Engine Integration', 'error': str(e)})

    def test_engine_reuse(self):
        """Test engine reuse functionality"""
        print("\n=== Engine Reuse Tests ===")

        self.results['tests_run'] += 1

        try:
            # Get connection parameters from config
            host, port, user, password, database = get_connection_params()

            # Test engine reuse
            self.logger.info("Test: Engine Reuse")
            try:
                # Create SQLAlchemy engine
                connection_string = f"mysql+pymysql://{user}:{password}@{host}:{port}/{database}"
                engine = create_engine(connection_string)

                # Create multiple clients from the same engine
                client1 = Client.from_engine(engine)
                client2 = Client.from_engine(engine)

                self.logger.info("✅ Created multiple clients from same engine")

                # Test both clients work
                result1 = client1.execute("SELECT 1 as client1_test")
                result2 = client2.execute("SELECT 2 as client2_test")

                self.logger.info(f"📊 Client 1 result: {result1.fetchone()[0]}")
                self.logger.info(f"📊 Client 2 result: {result2.fetchone()[0]}")

                self.results['tests_passed'] += 1

            except Exception as e:
                self.logger.error(f"❌ Engine reuse test failed: {e}")
                self.results['tests_failed'] += 1
                self.results['unexpected_results'].append({'test': 'Engine Reuse', 'error': str(e)})

        except Exception as e:
            self.logger.error(f"❌ Engine reuse test failed: {e}")
            self.results['tests_failed'] += 1
            self.results['unexpected_results'].append({'test': 'Engine Reuse', 'error': str(e)})

    def test_custom_engine_configuration(self):
        """Test custom engine configuration"""
        print("\n=== Custom Engine Configuration Tests ===")

        self.results['tests_run'] += 1

        try:
            # Get connection parameters from config
            host, port, user, password, database = get_connection_params()

            # Test custom engine configuration
            self.logger.info("Test: Custom Engine Configuration")
            try:
                # Create SQLAlchemy engine with custom configuration
                connection_string = f"mysql+pymysql://{user}:{password}@{host}:{port}/{database}"
                engine = create_engine(connection_string, pool_size=5, max_overflow=10, pool_pre_ping=True, echo=False)

                # Create MatrixOne Client from custom engine
                client = Client.from_engine(engine)
                self.logger.info("✅ Created MatrixOne Client from custom engine
```

### Core Architecture Module: `clients/python/examples/example_connection_hooks.py`
```
#!/usr/bin/env python3

# Copyright 2021 - 2022 Matrix Origin
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#      http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

"""
Example: Connection Hooks - Automatic Feature Enablement on Connection

This example demonstrates how to use connection hooks to automatically
enable features like IVF, HNSW, and fulltext search after connecting to MatrixOne:

1. Basic connection hooks with predefined actions
2. Custom callback functions
3. Mixed actions and custom callbacks
4. Asynchronous connection hooks
5. String-based action names
6. Practical application examples
7. Error handling and logging

Connection hooks allow you to automatically configure your MatrixOne client
whenever a new connection is established, eliminating the need for manual
feature enablement.
"""

import asyncio
import logging
from matrixone import Client, AsyncClient
from matrixone.connection_hooks import ConnectionAction, create_connection_hook
from matrixone.config import get_connection_kwargs, print_config
from matrixone.logger import create_default_logger


class ConnectionHooksDemo:
    """Demonstrates connection hooks capabilities with comprehensive testing."""

    def __init__(self):
        self.logger = create_default_logger(
            sql_log_mode="auto",
        )
        self.results = {
            'tests_run': 0,
            'tests_passed': 0,
            'tests_failed': 0,
            'unexpected_results': [],
            'connection_hooks_tested': [],
        }
        # Get connection parameters and filter to only supported ones
        all_params = get_connection_kwargs()
        self.connection_params = {
            'host': all_params['host'],
            'port': all_params['port'],
            'user': all_params['user'],
            'password': all_params['password'],
            'database': all_params['database'],
        }
        # Note: on_connect is available in all_params but we'll set it explicitly in examples

    def sync_connection_hooks_example(self):
        """Demonstrate connection hooks with synchronous client"""
        print("=== Synchronous Connection Hooks Example ===")

        # Example 1: Enable all features
        print("\n1. Enable all features:")
        self.results['tests_run'] += 1
        client = Client()
        try:
            client.connect(
                **self.connection_params,
                on_connect=[ConnectionAction.ENABLE_ALL],
            )
            print("✓ Connected with all features enabled")
            self.results['tests_passed'] += 1
            self.results['connection_hooks_tested'].append('ENABLE_ALL')
        except Exception as e:
            print(f"✗ Connection failed: {e}")
            self.results['tests_failed'] += 1
            self.results['unexpected_results'].append(f"ENABLE_ALL failed: {e}")
        finally:
            if client.connected():
                client.disconnect()

        # Example 2: Enable only vector operations
        print("\n2. Enable only vector operations:")
        self.results['tests_run'] += 1
        client = Client()
        try:
            client.connect(
                **self.connection_params,
                on_connect=[ConnectionAction.ENABLE_VECTOR],
            )
            print("✓ Connected with vector operations enabled")
            self.results['tests_passed'] += 1
            self.results['connection_hooks_tested'].append('ENABLE_VECTOR')
        except Exception as e:
            print(f"✗ Connection failed: {e}")
            self.results['tests_failed'] += 1
            self.results['unexpected_results'].append(f"ENABLE_VECTOR failed: {e}")
        finally:
            if client.connected():
                client.disconnect()

        # Example 3: Enable only fulltext search
        print("\n3. Enable only fulltext search:")
        self.results['tests_run'] += 1
        client = Client()
        try:
            client.connect(
                **self.connection_params,
                on_connect=[ConnectionAction.ENABLE_FULLTEXT],
            )
            print("✓ Connected with fulltext search enabled")
            self.results['tests_passed'] += 1
            self.results['connection_hooks_tested'].append('ENABLE_FULLTEXT')
        except Exception as e:
            print(f"✗ Connection failed: {e}")
            self.results['tests_failed'] += 1
            self.results['unexpected_results'].append(f"ENABLE_FULLTEXT failed: {e}")
        finally:
            if client.connected():
                client.disconnect()

        # Example 4: Custom callback function
        print("\n4. Custom callback function:")
        self.results['tests_run'] += 1

        def my_callback(client):
            print(f"  Custom callback: Connected to {client._connection_params['host']}:{client._connection_params['port']}")
            print(f"  Database: {client._connection_params['database']}")

        client = Client()
        try:
            client.connect(**self.connection_params, on_connect=my_callback)
            print("✓ Connected with custom callback")
            self.results['tests_passed'] += 1
            self.results['connection_hooks_tested'].append('CUSTOM_CALLBACK')
        except Exception as e:
            print(f"✗ Connection failed: {e}")
            self.results['tests_failed'] += 1
            self.results['unexpected_results'].append(f"CUSTOM_CALLBACK failed: {e}")
        finally:
            if client.connected():
                client.disconnect()

        # Example 5: Mixed actions and custom callback
        print("\n5. Mixed actions and custom callback:")
        self.results['tests_run'] += 1

        def setup_callback(client):
            print(f"  Setup callback: Setting up client for {client._connection_params['database']}")
            # You can add custom setup logic here

        client = Client()
        try:
            client.connect(
                **self.connection_params,
                on_connect=create_connection_hook(
                    actions=[ConnectionAction.ENABLE_FULLTEXT, ConnectionAction.ENABLE_IVF], custom_hook=setup_callback
                ),
            )
            print("✓ Connected with mixed actions and custom callback")
            self.results['tests_passed'] += 1
            self.results['connection_hooks_tested'].append('MIXED_ACTIONS')
        except Exception as e:
            print(f"✗ Connection failed: {e}")
            self.results['tests_failed'] += 1
            self.results['unexpected_results'].append(f"MIXED_ACTIONS failed: {e}")
        finally:
            if client.connected():
                client.disconnect()

    async def async_connection_hooks_example(self):
        """Demonstrate connection hooks with asynchronous client"""
        print("\n=== Asynchronous Connection Hooks Example ===")

        # Example 1: Enable all features
        print("\n1. Enable all features:")
        self.results['tests_run'] += 1
        client = AsyncClient()
        try:
            await client.connect(
                **self.connection_params,
                on_connect=[ConnectionAction.ENABLE_ALL],
            )
            print("✓ Connected with all features enabled")
            self.results['tests_passed'] += 1
            self.results['connection_hooks_tested'].append('ASYNC_ENABLE_ALL')
        except Exception as e:
            print(f"✗ Connection failed: {e}")
            self.results['tests_failed'] += 1
            self.results['unexpected_results'].append(f"ASYNC_ENABLE_ALL failed: {e}")
        finally:
            if client.connected():
                await client.disconnect()

        # Example 2: Custom async callback
        print("\n2. Custom async callback:")
        self.results['tests_run'] += 1

        async def async_callback(client):
            print(f"  Async callback: Connected to {client._connection_params['host']}:{client._connection_params['port']}")
            print(f"  Database: {client._connection_params['database']}")
            # Simulate some async setup
            await asyncio.sleep(0.1)
            print("  Async setup completed")

        client = AsyncClient()
        try:
            await client.connect(**self.connection_params, on_connect=async_callback)
            print("✓ Connected with async callback")
            self.results['tests_passed'] += 1
            self.results['connection_hooks_tested'].append('ASYNC_CUSTOM_CALLBACK')
        except Exception as e:
            print(f"✗ Connection failed: {e}")
            self.results['tests_failed'] += 1
            self.results['unexpected_results'].append(f"ASYNC_CUSTOM_CALLBACK failed: {e}")
        finally:
            if client.connected():
                await client.disconnect()

        # Example 3: String action names
        print("\n3. Using string action names:")
        self.results['tests_run'] += 1
        client = AsyncClient()
        try:
            await client.connect(
                **self.connection_params,
                on_connect=["enable_fulltext", "enable_ivf"],
            )
            print("✓ Connected with string action names")
            self.results['tests_passed'] += 1
            self.results['connection_hooks_tested'].append('ASYNC_STRING_ACTIONS')
        except Exception as e:
            print(f"✗ Connection failed: {e}")
            self.results['tests_failed'] += 1
            self.results['unexpected_results'].append(f"ASYNC_STRING_ACTIONS failed: {e}")
        finally:
            if client.connected():
         
```

### Core Architecture Module: `clients/python/matrixone/_analytics_workers.py`
```
# Copyright 2026 Matrix Origin
# Licensed under the Apache License, Version 2.0.
"""Per-client bounded blocking work, independent of an asyncio loop's lifetime."""

import asyncio
import os
import threading
import uuid
from collections import deque
from concurrent.futures import Future, ThreadPoolExecutor
from functools import partial
from contextvars import copy_context


async def _wait(future):
    wrapped = asyncio.wrap_future(future)
    try:
        return await asyncio.shield(wrapped)
    except asyncio.CancelledError:
        # Completion/accounting belongs to the concurrent future, even if the
        # awaiting loop is gone. Consume an eventual asyncio-side exception.
        wrapped.add_done_callback(lambda done: None if done.cancelled() else done.exception())
        raise


class _Executor:
    """Retire a failed generation before another job can enter its queue."""

    def __init__(self, capacity, prefix, on_failure=None):
        self._executor = ThreadPoolExecutor(max_workers=capacity, thread_name_prefix=prefix)
        self._lock = threading.Lock()
        self._failure = None
        self._on_failure = on_failure

    @property
    def failed(self):
        with self._lock:
            return self._failure is not None

    def submit(self, function, *args, _register=None, **kwargs):
        decision = threading.Event()
        accepted = False
        rejection = None

        def execute():
            decision.wait()
            if accepted:
                return function(*args, **kwargs)
            raise RuntimeError('Analytics submission was rejected') from rejection

        with self._lock:
            if self._failure is not None:
                raise RuntimeError(
                    'Analytics worker generation failed; reconnect or retry cleanup explicitly'
                ) from self._failure
            try:
                future = self._executor.submit(execute)
                if _register is not None:
                    _register(future)
                accepted = True
            except BaseException as error:
                # CPython may enqueue before thread creation raises. That
                # wrapper must never perform unrecorded work later.
                rejection = self._failure = error
                try:
                    self._executor.shutdown(wait=False)
                except BaseException as cleanup_error:
                    error.cleanup_error = cleanup_error
                if self._on_failure is not None:
                    self._on_failure()
                raise
            finally:
                decision.set()
        return future


class _Admission:
    def __init__(self, capacity, executor=None):
        self._available = capacity
        self._executor = executor
        self._waiters = deque()
        self._lock = threading.Lock()
        self._closed = False

    async def acquire(self):
        future = Future()
        with self._lock:
            if self._closed:
                raise RuntimeError('Analytics admission is closed')
            if self._available:
                self._available -= 1
                future.set_result(_Lease(self))
            else:
                self._waiters.append(future)
        try:
            return await _wait(future)
        except BaseException:
            if future.cancel():
                with self._lock:
                    try:
                        self._waiters.remove(future)
                    except ValueError:
                        pass
            else:
                # A grant may be marked running without having a result yet.
                # Never block this event loop waiting for its producer thread.
                def return_grant(done):
                    if not done.cancelled() and done.exception() is None:
                        done.result().release()

                future.add_done_callback(return_grant)
            raise

    def release(self):
        granted = None
        with self._lock:
            while self._waiters:
                future = self._waiters.popleft()
                if future.set_running_or_notify_cancel():
                    granted = future
                    break
            if granted is None:
                self._available += 1
        if granted is not None:
            # Completion callbacks may return a canceled caller's grant and
            # therefore reacquire this admission lock.
            granted.set_result(_Lease(self))

    def set_open(self, value):
        rejected = []
        with self._lock:
            self._closed = not value
            if not value:
                while self._waiters:
                    future = self._waiters.popleft()
                    if future.set_running_or_notify_cancel():
                        rejected.append(future)
        for future in rejected:
            future.set_exception(RuntimeError('Analytics admission is closed'))


class _Lease:
    """A canceled await does not release a still-running worker's admission."""

    def __init__(self, admission):
        self._admission = admission
        self._lock = threading.Lock()
        self._future = None
        self._closed = False

    def submit(self, function, *args, _on_submitted=None, **kwargs):
        with self._lock:
            if self._closed or self._future is not None:
                raise RuntimeError('Worker lease is closed or already running')
            context = copy_context()

            def registered(future):
                future.add_done_callback(self._completed)
                self._future = future
                if _on_submitted is not None:
                    _on_submitted(future)

            return self._admission._executor.submit(
                context.run, partial(function, *args, **kwargs), _register=registered
            )

    async def run(self, function, *args, **kwargs):
        return await _wait(self.submit(function, *args, **kwargs))

    def _completed(self, future):
        with self._lock:
            if self._future is not future:
                return
            self._future = None
            release = self._closed
        if release:
            self._admission.release()

    def release(self):
        with self._lock:
            if self._closed:
                return
            self._closed = True
            release = self._future is None
        if release:
            self._admission.release()


class AnalyticsWorkers:
    """Two CPU/I/O jobs and two staged uploads, plus one independent unlink lane.

    Keep this owner across reconnects. A blocked foreign reader or filesystem
    operation cannot be forcibly interrupted; it stays charged until completion.
    """

    def __init__(self):
        self.workers = _Admission(2)
        self._executor = self._cpu_executor()
        self.workers._executor = self._executor
        self._unlink_executor = _Executor(1, 'mo-unlink')
        self._staging = _Admission(2)
        self._lock = threading.Lock()
        self._uploads = {}
        self._unlink_queue = deque()
        self._unlink_active = None

    def _cpu_executor(self):
        return _Executor(2, 'mo-analytics', lambda: self.workers.set_open(False))

    def set_open(self, value):
        if value and self._executor.failed:
            self._executor = self._cpu_executor()
            self.workers._executor = self._executor
        self.workers.set_open(value)
        self._staging.set_open(value)
        if not value:
            with self._lock:
                uploads = tuple(self._uploads.values())
            for upload in uploads:
                upload.cancelled.set()

    async def run(self, function, *args, **kwargs):
        cancelled = threading.Event()
        lease = await self.workers.acquire()
        try:
            return await lease.run(function, *args, cancelled=cancelled, **kwargs)
        except BaseException:
            cancelled.set()
            raise
        finally:
            lease.release()

    async def upload(self):
        permit = await self._staging.acquire()
        upload = StagingOperation(self, permit)
        with self._lock:
            self._uploads[upload.id] = upload
        return upload

    def pending(self):
        with self._lock:
            uploads = tuple(self._uploads.values())
        return tuple(upload.status() for upload in uploads)

    async def retry_cleanup(self, operation_id):
        with self._lock:
            upload = self._uploads[operation_id]
            if self._unlink_executor.failed:
                self._unlink_executor = _Executor(1, 'mo-unlink')
        with upload._lock:
            if upload._cleanup_error is None:
                raise RuntimeError('Operation does not have a failed cleanup')
            upload._cleanup_error = None
            upload._cleanup = Future()
            completion = upload._cleanup
            upload._cleanup_queued = False
        upload.finish()
        await _wait(completion)

    def _enqueue_unlink(self, upload):
        with self._lock:
            self._unlink_queue.append(upload)
        self._dispatch_unlink()

    def _dispatch_unlink(self):
        with self._lock:
            if self._unlink_active is not None or not self._unlink_queue:
                return
            upload = self._unlink_queue.popleft()
            self._unlink_active = upload
        # Submit just one item. The bounded staging owners retain queued work;
        # ThreadPoolExecutor's unbounded queue is never used as admission.
        with upload._lock:
            completion = upload._cleanup
        try:
            future = self._unlink_executor.submit(upload._unlink)
        except BaseException as error:
            future = Future()
            future.set_exception(error)
        future.add_done_callback(partial(self._unlinked, upload, completion))

    def _unlinked(self, upload, completion, future):
        try:
            error = future.exception()
    
```

### Core Architecture Module: `clients/python/matrixone/_utils.py`
```
"""Shared internal utilities for MatrixOne SDK modules."""

from typing import Optional, Union, Type

try:
    from sqlalchemy import Table
    from sqlalchemy.orm import DeclarativeMeta as _unused  # noqa: F401

    SQLALCHEMY_AVAILABLE = True
except ImportError:
    SQLALCHEMY_AVAILABLE = False


def get_table_name(table: Union[str, Type], *, quoted=False) -> str:
    """Extract table name from string or ORM model.

    Supports:
    - "table_name"
    - "db.table_name"
    - ORM model's resolved table name and schema for db.table
    """
    from ._sql_literals import sql_identifier, sql_object_name

    if isinstance(table, str):
        return sql_object_name(table, qualified=True) if quoted else table
    if SQLALCHEMY_AVAILABLE:
        mapped_table = table if isinstance(table, Table) else getattr(table, '__table__', None)
        if isinstance(mapped_table, Table):
            if quoted:
                name = sql_identifier(mapped_table.name)
                return sql_identifier(mapped_table.schema) + '.' + name if mapped_table.schema else name
            return mapped_table.fullname
    if SQLALCHEMY_AVAILABLE and hasattr(table, '__tablename__'):
        name = table.__tablename__
        if hasattr(table, '__table_args__'):
            args = table.__table_args__
            if isinstance(args, dict) and 'schema' in args:
                return (
                    sql_identifier(args['schema']) + '.' + sql_identifier(name)
                    if quoted
                    else f"{args['schema']}.{name}"
                )
        return sql_identifier(name) if quoted else name
    raise ValueError(f"Invalid table parameter: {table}. Expected string or ORM model.")


def require_non_empty(value: str, param_name: str) -> str:
    """Validate that a string parameter is non-empty."""
    if not value:
        raise ValueError(f"{param_name} must be a non-empty string")
    return value


# The server rejects these statements with "DATA BRANCH MERGE/PICK is not
# supported in transactions" (pkg/frontend/data_branch.go) when they arrive
# inside a transaction. SQLAlchemy keeps pooled pymysql/aiomysql connections
# in implicit-transaction mode (autocommit=False), and its do_begin is a
# no-op, so a plain engine.begin() lands these statements in an implicit,
# never-committed transaction. They must execute on an AUTOCOMMIT-mode
# connection instead. Classification below is a bounded linear scan, not a
# regex: every user query passes through it, so it must not backtrack.


def _skip_space_and_comments(sql: str, pos: int) -> int:
    """Advance past whitespace and MatrixOne comments, returning the index of
    the next meaningful character.

    Mirrors pkg/sql/parsers/dialect/mysql/scanner.go: `/* ... */` block
    comments are inert, `// ...` and `# ...` are line comments, `-- ...` is a
    line comment only when the dashes are followed by whitespace or
    end-of-line. `/*! ... */` is an executable MySQL comment: the scanner
    steps inside (skipping an optional 5-digit version) because the server
    executes its contents. Its `*/` terminator is likewise transparent; that
    can only affect leading-word matching for statements that are invalid SQL
    either way. A comment that never terminates consumes the rest of the
    string.
    """
    n = len(sql)
    while pos < n:
        ch = sql[pos]
        if ch.isspace():
            pos += 1
            continue
        if sql.startswith("/*!", pos):
            pos += 3
            if sql[pos : pos + 5].isdigit():
                pos += 5
            continue
        if sql.startswith("*/", pos):
            # terminator of an enclosing executable comment; transparent
            pos += 2
            continue
        if sql.startswith("/*", pos):
            end = sql.find("*/", pos + 2)
            if end == -1:
                return n
            pos = end + 2
            continue
        if sql.startswith("--", pos) and (pos + 2 == n or sql[pos + 2].isspace()):
            end = sql.find("\n", pos + 2)
            if end == -1:
                return n
            pos = end + 1
            continue
        if sql.startswith("//", pos):
            end = sql.find("\n", pos + 2)
            if end == -1:
                return n
            pos = end + 1
            continue
        if ch == "#":
            end = sql.find("\n", pos + 1)
            if end == -1:
                return n
            pos = end + 1
            continue
        break
    return pos


def _read_word(sql: str, pos: int) -> tuple:
    """Read one SQL word ([A-Za-z0-9_$]*) starting at pos; return (word, next)."""
    n = len(sql)
    end = pos
    while end < n and (sql[end].isalnum() or sql[end] in "_$"):
        end += 1
    return sql[pos:end], end


def reject_unscoped_transaction(sql):
    """Reject transaction control on pooled Client calls, which cannot own a transaction."""
    from sqlalchemy.sql.elements import TextClause

    if isinstance(sql, TextClause):
        sql = sql.text
    if not isinstance(sql, str):
        return
    pos = _skip_space_and_comments(sql, 0)
    first, pos = _read_word(sql, pos)
    pos = _skip_space_and_comments(sql, pos)
    second, _ = _read_word(sql, pos)
    first, second = first.lower(), second.lower()
    if (
        first in ('begin', 'commit', 'rollback', 'savepoint')
        or (first == 'start' and second == 'transaction')
        or (first == 'release' and second == 'savepoint')
    ):
        raise ValueError('Transaction control requires client.session(); Client.execute uses pooled connections')


def is_non_transactional_statement(sql: Optional[str]) -> bool:
    """True for client-level branch operations and table DDL requiring autocommit.

    Leading and inter-keyword whitespace/comments are consumed with the
    server's lexical rules, so "data /* trace */ branch merge ...",
    "// trace\\ndata branch merge ..." and "/*! data branch merge src into
    dst */" (MySQL executable comment) classify like the server executes
    them, while a MERGE/PICK-shaped phrase sitting only inside an inert
    comment (e.g. "-- data branch merge a into b\\nSELECT 1") does not.
    """
    if not isinstance(sql, str):
        from sqlalchemy.sql.elements import TextClause
        from sqlalchemy.sql.ddl import DDL

        if isinstance(sql, TextClause):
            sql = sql.text
        elif isinstance(sql, DDL):
            sql = sql.statement
        else:
            return False
    if not sql:
        return False
    pos = 0
    words = []
    for _ in range(3):
        pos = _skip_space_and_comments(sql, pos)
        word, pos = _read_word(sql, pos)
        if not word:
            break
        words.append(word.lower())
    return (
        bool(words)
        and words[0] == 'truncate'
        or len(words) >= 2
        and words[:2] == ['alter', 'table']
        or len(words) >= 3
        and words[:2] == ['data', 'branch']
        and words[2] in ('merge', 'pick')
    )


def discard_unrestored_connection(conn):
    """Remove an unrestorable checkout and terminate it without pool reset IO.

    Detach before termination: SQLAlchemy 1.4 invalidate listeners can raise
    before disposal. Invalidation alone after detach does not close the DBAPI
    handle, so retain and terminate it even if a detach callback raises.
    """
    if conn.closed or conn.invalidated:
        return
    proxy = conn.connection
    raw = getattr(proxy, "dbapi_connection", None)
    if raw is None:  # SQLAlchemy < 1.4.24
        raw = proxy.connection
    try:
        conn.detach()
    finally:
        try:
            conn.dialect.do_terminate(raw)
        finally:
            conn.invalidate()


def result_returns_rows(result):
    """CursorResult declares its shape; ORM row results expose keys/fetchall."""
    declared = getattr(result, 'returns_rows', None)
    if declared is not None:
        return bool(declared)
    from sqlalchemy.exc import ResourceClosedError

    if not callable(getattr(result, 'keys', None)) or not callable(getattr(result, 'fetchall', None)):
        return False
    try:
        result.keys()
    except ResourceClosedError:
        # ORM bulk DML may return an IteratorResult without row metadata.
        return False
    return True


def affected_rows(result, statement, params):
    count = getattr(result, 'rowcount', None)
    if count is not None:
        return count
    # ORM executemany omits rowcount. Only plain inserts have a known
    # one-to-one mapping; updates and conflict handlers may affect fewer rows.
    from sqlalchemy.sql.dml import Insert

    if type(statement) is Insert and isinstance(params, list) and not statement._prefixes:
        return len(params)
    return -1


def rows_from_result(result):
    """Read a manager-owned result from buffered Client or SQLAlchemy Session."""
    if result is None:
        return []
    rows = getattr(result, 'rows', None)
    return rows if rows is not None else result.fetchall()


def stage_file_uri(name, filename):
    """Encode a logical Stage identifier while preserving legacy filename syntax."""
    import re
    from urllib.parse import quote
    from ._sql_literals import sql_identifier

    sql_identifier(name)  # Shared identifier bounds/NUL validation.
    root = 'stage://' + name if re.fullmatch(r'[A-Za-z0-9_.-]+', name) else 'stage:///' + quote(name, safe='')
    return root + '/' + filename

```

### Core Architecture Module: `clients/python/matrixone/connection_hooks.py`
```
# Copyright 2021 - 2022 Matrix Origin
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#      http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

"""
Connection hooks for MatrixOne clients
"""

from enum import Enum
from contextvars import ContextVar
import inspect
import threading
from typing import Callable, List, Optional, Union

from sqlalchemy import event, text
from sqlalchemy.engine import Engine
from sqlalchemy.ext.asyncio import AsyncEngine

_initializing_clients = ContextVar('matrixone_initializing_clients', default=())
_settings_registration = threading.Lock()


def assert_not_in_hook(client):
    if any(owner is client for owner in _initializing_clients.get()):
        raise RuntimeError(
            'on_connect cannot reenter the same client pool; use ConnectionAction for session initialization'
        )


class ConnectionAction(Enum):
    """Predefined connection actions that can be executed after connecting"""

    ENABLE_IVF = "enable_ivf"
    ENABLE_HNSW = "enable_hnsw"
    ENABLE_FULLTEXT = "enable_fulltext"
    ENABLE_VECTOR = "enable_vector"  # Enables both IVF and HNSW
    ENABLE_ALL = "enable_all"  # Enables all features


class ConnectionHook:
    """Connection hook that executes actions after successful connection"""

    def __init__(
        self, actions: Optional[List[Union[ConnectionAction, str]]] = None, custom_hook: Optional[Callable] = None
    ):
        """
        Initialize connection hook

        Args:

            actions: List of predefined actions to execute
            custom_hook: Custom callback function to execute
        """
        self.actions = actions or []
        self.custom_hook = custom_hook
        self._action_handlers = {
            ConnectionAction.ENABLE_IVF: self._enable_ivf_with_connection,
            ConnectionAction.ENABLE_HNSW: self._enable_hnsw_with_connection,
            ConnectionAction.ENABLE_FULLTEXT: self._enable_fulltext_with_connection,
            ConnectionAction.ENABLE_VECTOR: self._enable_vector_with_connection,
            ConnectionAction.ENABLE_ALL: self._enable_all_with_connection,
        }
        self._client_ref = None  # Will be set when hook is attached to a client
        self._async_engine = False
        self._settings = {}
        self._settings_revision = 0
        self._settings_lock = threading.Lock()
        self._settings_publication_lock = threading.Lock()
        self._settings_token = object()

    def set_client(self, client):
        """Set the client reference for this hook"""
        self._client_ref = client

    def attach_to_engine(self, engine):
        """Initialize once per physical generation, including already-open adoption."""
        self._async_engine = isinstance(engine, AsyncEngine)
        target = engine.sync_engine if self._async_engine else engine
        event.listen(target, 'checkout', self._on_checkout)

    def _on_checkout(self, dbapi_connection, connection_record, connection_proxy):
        assert_not_in_hook(self._client_ref)
        # Checkout owns cleanup even on cancellation in SQLAlchemy 1.4 and 2.0.
        # Existing engine connections may predate hook attachment. Record.info
        # is cleared by SQLAlchemy when a physical connection is replaced.
        self._on_connect_sync(dbapi_connection, connection_record)
        self._apply_settings(dbapi_connection, connection_record)

    def _apply_settings(self, connection, record):
        if not self._settings:
            return
        with self._settings_lock:
            revision, settings = self._settings_revision, self._settings
        if record.info.get(self._settings_token) == revision:
            return
        cursor = connection.cursor()
        try:
            for name, value in settings.items():
                cursor.execute('SET ' + name + ' = %s', (value,))
        finally:
            cursor.close()
        record.info[self._settings_token] = revision

    def _on_connect_sync(self, dbapi_connection, connection_record):
        client = self._client_ref
        if client is None or connection_record.info.get(self):
            return
        assert_not_in_hook(client)
        connection_record.info[self] = True
        token = _initializing_clients.set(_initializing_clients.get() + (client,))
        try:
            for action in self.actions:
                action = ConnectionAction(action) if isinstance(action, str) else action
                self._action_handlers[action](client, dbapi_connection)
            if self.custom_hook is not None:
                result = self.custom_hook(client)
                if inspect.isawaitable(result):
                    if not self._async_engine:
                        if inspect.iscoroutine(result):
                            result.close()
                        raise TypeError('An asynchronous on_connect callback requires AsyncClient')
                    # The adapter's checkout event runs inside SQLAlchemy's
                    # greenlet, so this suspends admission until completion.
                    from sqlalchemy.util.concurrency import await_only

                    await_only(result)
        except Exception as error:
            client.logger.warning(f'Connection hook execution failed: {error}')
        finally:
            _initializing_clients.reset(token)

    async def execute_async(self, client) -> None:
        """Execute hook actions asynchronously (for immediate execution)"""
        try:
            # For immediate execution, we need to get a connection from the client
            # This is a fallback for when we don't have a specific connection
            if hasattr(client, '_engine') and client._engine:
                async with client._engine.connect() as conn:
                    # Execute actions directly on async connection
                    await self.execute_async_on_connection(client, conn)
            else:
                client.logger.warning("No engine available for connection hook execution")

        except Exception as e:
            client.logger.warning(f"Connection hook execution failed: {e}")

    async def execute_async_on_connection(self, client, async_connection) -> None:
        """Execute hook actions on an AsyncConnection (SQLAlchemy async connection)"""
        try:
            # Execute predefined actions
            for action in self.actions:
                if isinstance(action, str):
                    action = ConnectionAction(action)

                # Execute SQL directly on async connection
                if action == ConnectionAction.ENABLE_IVF:
                    await async_connection.execute(text("SET experimental_ivf_index = 1"))
                    client.logger.debug("✓ Enabled IVF vector operations")
                elif action == ConnectionAction.ENABLE_HNSW:
                    await async_connection.execute(text("SET experimental_hnsw_index = 1"))
                    client.logger.debug("✓ Enabled HNSW vector operations")
                elif action == ConnectionAction.ENABLE_FULLTEXT:
                    await async_connection.execute(text("SET experimental_fulltext_index = 1"))
                    client.logger.debug("✓ Enabled fulltext search operations")
                elif action == ConnectionAction.ENABLE_VECTOR:
                    await async_connection.execute(text("SET experimental_ivf_index = 1"))
                    await async_connection.execute(text("SET experimental_hnsw_index = 1"))
                    client.logger.debug("✓ Enabled vector operations")
                elif action == ConnectionAction.ENABLE_ALL:
                    await async_connection.execute(text("SET experimental_ivf_index = 1"))
                    await async_connection.execute(text("SET experimental_hnsw_index = 1"))
                    await async_connection.execute(text("SET experimental_fulltext_index = 1"))
                    client.logger.debug("✓ Enabled all operations")
                else:
                    client.logger.warning(f"Unknown connection action: {action}")

            # Execute custom hook if provided
            if self.custom_hook:
                if hasattr(self.custom_hook, '__call__'):
                    # Check if it's an async function
                    if hasattr(self.custom_hook, '__code__') and self.custom_hook.__code__.co_flags & 0x80:
                        await self.custom_hook(client)
                    else:
                        # Try to call it as sync
                        result = self.custom_hook(client)
                        # If it returns a coroutine, await it
                        if hasattr(result, '__await__'):
                            await result

        except Exception as e:
            client.logger.warning(f"Connection hook execution failed: {e}")

    async def execute_async_with_connection(self, client, dbapi_connection) -> None:
        """Execute hook actions asynchronously using the provided connection"""
        try:
            # Execute predefined actions with connection
            for action in self.actions:
                if isinstance(action, str):
                    action = ConnectionAction(action)

                if action in self._action_handlers:
                    # For async, we still use the sync methods since they work with direct connection
                    self._action_handlers[action](client, dbapi_connection)
                else:
                    client.logger.warning(f"Unknown connection action: {action}")

            # Execute custom hook if provided

```

### Core Architecture Module: `clients/python/matrixone/index_utils.py`
```
# Copyright 2021 - 2022 Matrix Origin
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#      http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

"""
Index utilities - Shared logic for secondary index operations
"""


def read_index_metadata(connection, table_name, database=None):
    """Resolve the tenant/database and index keys on the counting connection."""
    from sqlalchemy import text
    from ._sql_literals import identifier_parts

    parts = identifier_parts(table_name, qualified=True)
    if len(parts) == 2:
        if database is not None and database != parts[0]:
            raise ValueError('Explicit database conflicts with qualified table name')
        database = parts[0]
    elif database is None:
        result = connection.exec_driver_sql('SELECT DATABASE()')
        try:
            database = result.scalar()
        finally:
            result.close()
    if not database:
        raise ValueError('Index verification requires a database')
    result = connection.execute(
        text("""
        SELECT i.id, i.name, i.index_table_name, i.type, i.column_name,
               i.ordinal_position, i.algo, i.algo_table_type
        FROM mo_catalog.mo_indexes i JOIN mo_catalog.mo_tables t ON i.table_id=t.rel_id
        WHERE t.account_id=CURRENT_ACCOUNT_ID()
          AND (t.reldatabase=:database OR (@@lower_case_table_names<>0 AND LOWER(t.reldatabase)=LOWER(:database)))
          AND (t.relname=:table OR (@@lower_case_table_names<>0 AND LOWER(t.relname)=LOWER(:table)))
          AND i.type IN ('MULTIPLE','UNIQUE')
        ORDER BY i.id, i.ordinal_position
    """),
        {'database': database, 'table': parts[-1]},
    )
    try:
        return database, parts[-1], result.fetchall()
    finally:
        result.close()


def index_count_report(connection, table_name):
    """Count UNIQUE entries against non-NULL keys, within one read transaction."""
    from ._sql_literals import sql_identifier

    database, table, metadata = read_index_metadata(connection, table_name)
    quote = lambda name: sql_identifier(name, force=True)
    target = quote(database) + '.' + quote(table)
    groups = {}
    for identity, name, physical, kind, column, ordinal, algorithm, family in metadata:
        if not physical or str(algorithm or '').lower() not in ('', 'btree') or family:
            raise ValueError('Count verification supports ordinary and UNIQUE B-tree indexes only')
        key = (identity, name, physical, kind)
        groups.setdefault(key, []).append((ordinal, column))
    aggregates = ['COUNT(*) AS main_count']
    expectations = []
    actuals = []
    for (_, name, physical, kind), columns in groups.items():
        if kind == 'UNIQUE':
            if [position for position, _ in columns] != list(range(1, len(columns) + 1)):
                raise ValueError('Incomplete UNIQUE index key metadata')
            predicate = ' AND '.join(quote(column) + ' IS NOT NULL' for _, column in columns)
            expected_position = len(aggregates)
            aggregates.append('COUNT(CASE WHEN ' + predicate + ' THEN 1 END) AS expected_' + str(expected_position))
        else:
            expected_position = 0
        expectations.append((name, physical, expected_position))
        actuals.append('(SELECT COUNT(*) FROM ' + quote(database) + '.' + quote(physical) + ')')
    sql = 'SELECT counts.*' + (', ' + ', '.join(actuals) if actuals else '')
    sql += ' FROM (SELECT ' + ', '.join(aggregates) + ' FROM ' + target + ') AS counts'
    result = connection.exec_driver_sql(sql, execution_options={'no_parameters': True})
    try:
        row = result.fetchone()
    finally:
        result.close()
    details = [
        {'name': name, 'table': physical, 'expected': row[expected], 'actual': row[len(aggregates) + index]}
        for index, (name, physical, expected) in enumerate(expectations)
    ]
    return row[0], details


def verify_count_report(report):
    count, details = report
    mismatches = [item for item in details if item['actual'] != item['expected']]
    if mismatches:
        raise ValueError(
            'Index count verification failed!\n'
            + '\n'.join(
                '%s: %s entries, expected %s' % (item['name'], item['actual'], item['expected']) for item in mismatches
            )
        )
    return count

```

### Core Architecture Module: `cmd/mo-service/lifecycle.go`
```
// Copyright 2026 Matrix Origin
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//      http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package main

import (
	"context"
	"errors"
	"sync"
	"time"

	"github.com/matrixorigin/matrixone/pkg/logutil"
	"go.uber.org/zap"
)

type serviceRole uint8

const (
	serviceRoleProxy serviceRole = iota
	serviceRoleCN
	serviceRoleTN
	serviceRoleLog
	serviceRolePython
	serviceRoleCount
)

func (r serviceRole) String() string {
	switch r {
	case serviceRoleProxy:
		return "proxy"
	case serviceRoleCN:
		return "cn"
	case serviceRoleTN:
		return "tn"
	case serviceRoleLog:
		return "log"
	case serviceRolePython:
		return "python"
	default:
		return "unknown"
	}
}

type serviceRoleState struct {
	stopOnce sync.Once
	stopC    chan struct{}
	wg       sync.WaitGroup

	errMu sync.Mutex
	err   error
	count int
}

type serviceSupervisor struct {
	roles [serviceRoleCount]serviceRoleState

	// Set before any role starts. A Python-only process must exit on worker
	// failure so its process supervisor can restart it.
	pythonWorkerRequired bool

	shutdownOnce       sync.Once
	shutdownErr        error
	dynamicCleanupOnce sync.Once
	dynamicCleanupErr  error
	fatalC             chan error

	dynamicCNStop func(context.Context) error
}

func newServiceSupervisor() *serviceSupervisor {
	s := &serviceSupervisor{}
	for i := range s.roles {
		s.roles[i].stopC = make(chan struct{})
	}
	s.fatalC = make(chan error, 1)
	return s
}

func (s *serviceSupervisor) failureC() <-chan error {
	if s == nil {
		return nil
	}
	return s.fatalC
}

func (s *serviceSupervisor) notifyFatal(err error) {
	if s == nil || err == nil {
		return
	}
	select {
	case s.fatalC <- err:
	default:
	}
}

// registerTask reserves a role slot before starting its stopper task. Shutdown
// is only invoked after startup has returned, so Add and Wait cannot race.
func (s *serviceSupervisor) registerTask(role serviceRole) func(error) {
	if s == nil {
		return func(error) {}
	}
	state := &s.roles[role]
	state.errMu.Lock()
	state.count++
	state.errMu.Unlock()
	state.wg.Add(1)
	var finishOnce sync.Once
	return func(err error) {
		finishOnce.Do(func() {
			if err != nil {
				state.errMu.Lock()
				state.err = errors.Join(state.err, err)
				state.errMu.Unlock()
			}
			state.wg.Done()
		})
	}
}

// roleContext derives a context that is cancelled when the supervisor reaches
// the role's shutdown phase. Service tasks use it only for their run loops;
// the service Close method still owns its orderly shutdown.
func (s *serviceSupervisor) roleContext(parent context.Context, role serviceRole) (context.Context, context.CancelFunc) {
	if s == nil {
		return parent, func() {}
	}
	ctx, cancel := context.WithCancel(parent)
	go func() {
		select {
		case <-s.roles[role].stopC:
			cancel()
		case <-parent.Done():
			cancel()
		case <-ctx.Done():
		}
	}()
	return ctx, cancel
}

func (s *serviceSupervisor) setDynamicCNStop(stop func(context.Context) error) {
	if s != nil {
		s.dynamicCNStop = stop
	}
}

func (s *serviceSupervisor) cleanupDynamicCN(ctx context.Context) error {
	if s == nil || s.dynamicCNStop == nil {
		return nil
	}
	s.dynamicCleanupOnce.Do(func() {
		cleanupCtx, cancel := context.WithTimeout(ctx, time.Minute)
		defer cancel()
		s.dynamicCleanupErr = s.dynamicCNStop(cleanupCtx)
	})
	return s.dynamicCleanupErr
}

func (s *serviceSupervisor) stopRole(
	ctx context.Context,
	role serviceRole,
) error {
	state := &s.roles[role]
	state.stopOnce.Do(func() { close(state.stopC) })
	done := make(chan struct{})
	go func() {
		state.wg.Wait()
		close(done)
	}()
	ticker := time.NewTicker(30 * time.Second)
	defer ticker.Stop()
	start := time.Now()
	for {
		select {
		case <-done:
			state.errMu.Lock()
			err := state.err
			count := state.count
			state.errMu.Unlock()
			logutil.Info("shutdown role drained",
				zap.String("shutdown_phase", role.String()),
				zap.Int("service_count", count),
				zap.Duration("duration", time.Since(start)),
				zap.Bool("clean_handoff", err == nil && role == serviceRoleCN),
				zap.Error(err))
			return err
		case <-ticker.C:
			state.errMu.Lock()
			count := state.count
			state.errMu.Unlock()
			logutil.Warn("shutdown role still draining",
				zap.String("shutdown_phase", role.String()),
				zap.Int("service_count", count),
				zap.Duration("duration", time.Since(start)))
		case <-ctx.Done():
			return ctx.Err()
		}
	}
}

func (s *serviceSupervisor) shutdown(ctx context.Context) error {
	if s == nil {
		return nil
	}
	s.shutdownOnce.Do(func() {
		defer func() {
			if s.shutdownErr != nil {
				s.shutdownErr = errors.Join(s.shutdownErr, s.cleanupDynamicCN(context.Background()))
			}
		}()

		// The built-in proxy is not a stopper task and must stop accepting
		// external SQL before CN ingress is withdrawn.
		if cnProxy != nil {
			if err := cnProxy.Stop(); err != nil {
				s.shutdownErr = err
				return
			}
		}

		phases := []struct {
			role    serviceRole
			timeout time.Duration
		}{
			{serviceRoleProxy, time.Minute},
			{serviceRoleCN, time.Minute},
			{serviceRolePython, time.Minute},
			{serviceRoleTN, 4 * time.Minute},
			{serviceRoleLog, time.Minute},
		}

		for _, phase := range phases {
			phaseCtx, cancel := context.WithTimeout(ctx, phase.timeout)
			start := time.Now()
			logutil.Info("shutdown phase start",
				zap.String("shutdown_phase", phase.role.String()),
				zap.Duration("timeout", phase.timeout))
			var err error
			if phase.role == serviceRoleCN && s.dynamicCNStop != nil {
				dynamicDone := make(chan error, 1)
				go func() { dynamicDone <- s.cleanupDynamicCN(phaseCtx) }()
				err = errors.Join(err, s.stopRole(phaseCtx, phase.role))
				err = errors.Join(err, <-dynamicDone)
			} else {
				err = errors.Join(err, s.stopRole(phaseCtx, phase.role))
			}
			cancel()
			logutil.Info("shutdown phase done",
				zap.String("shutdown_phase", phase.role.String()),
				zap.Duration("duration", time.Since(start)),
				zap.Bool("clean_handoff", err == nil && phase.role == serviceRoleCN),
				zap.Error(err))
			if err != nil {
				s.shutdownErr = errors.Join(s.shutdownErr, err)
				// Do not tear down a dependency after any role failed to close.
				// The caller must fail-stop and let recovery resolve an unknown
				// commit or an incomplete owner handoff.
				return
			}
		}
	})
	return s.shutdownErr
}

func (s *serviceSupervisor) shutdownAfterFatal(ctx context.Context) error {
	if s == nil {
		return nil
	}
	return s.shutdown(ctx)
}

```

### Core Architecture Module: `optools/tpch_compare/engine.go`
```
// Copyright 2026 Matrix Origin
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package main

import (
	"bufio"
	"context"
	"database/sql"
	"errors"
	"fmt"
	"io"
	"math/big"
	"os"
	"path/filepath"
	"slices"
	"strconv"
	"strings"
	"time"

	_ "github.com/duckdb/duckdb-go/v2"
	"github.com/go-sql-driver/mysql"
)

type Engine struct {
	Name        string `json:"name"`
	Database    string `json:"database"`
	DSNEnv      string `json:"dsn_env,omitempty"`
	Threads     int    `json:"threads"`
	MemoryBytes int64  `json:"memory_bytes"`
}

func quoteSQL(s string) string { return "'" + strings.ReplaceAll(s, "'", "''") + "'" }

func openEngine(ctx context.Context, e Engine) (*sql.DB, error) {
	var db *sql.DB
	var err error
	switch e.Name {
	case "mo":
		if !strings.HasPrefix(e.Database, "tpch_compare_") {
			return nil, errors.New("MO database must use the private tpch_compare_ prefix")
		}
		var cfg *mysql.Config
		cfg, err = mysql.ParseDSN(os.Getenv(e.DSNEnv))
		if err != nil {
			return nil, errors.New("invalid MO DSN")
		}
		if cfg.Net != "tcp" || (!strings.HasPrefix(cfg.Addr, "127.0.0.1:") && !strings.HasPrefix(cfg.Addr, "localhost:")) {
			return nil, errors.New("benchmark MO DSN must address an owned loopback deployment")
		}
		cfg.DBName = e.Database
		cfg.ParseTime = true
		cfg.MultiStatements = false
		cfg.InterpolateParams = false
		cfg.Collation = "utf8mb4_bin"
		cfg.Timeout = 10 * time.Second
		cfg.ReadTimeout = 0
		cfg.WriteTimeout = 0
		db, err = sql.Open("mysql", cfg.FormatDSN())
	case "duckdb":
		db, err = sql.Open("duckdb", e.Database)
	default:
		return nil, fmt.Errorf("unknown engine %q", e.Name)
	}
	if err != nil {
		return nil, err
	}
	db.SetMaxOpenConns(max(e.Threads+1, 9))
	db.SetMaxIdleConns(max(e.Threads+1, 9))
	if err := db.PingContext(ctx); err != nil {
		_ = db.Close()
		return nil, fmt.Errorf("%s readiness: %w", e.Name, err)
	}
	return db, nil
}

func configureConn(ctx context.Context, db *sql.DB, e Engine) (*sql.Conn, error) {
	conn, err := db.Conn(ctx)
	if err != nil {
		return nil, err
	}
	settings := []string{"SET time_zone = '+00:00'", "SET sql_mode = 'ANSI,ONLY_FULL_GROUP_BY'", "SET div_precision_increment = 6", "SET save_query_result = off", "SET SESSION agg_spill_mem = 2147483648"}
	if e.Name == "duckdb" {
		settings = []string{"SET TimeZone = 'UTC'", fmt.Sprintf("SET threads = %d", e.Threads), fmt.Sprintf("SET memory_limit = '%dB'", e.MemoryBytes*4/5), "SET enable_progress_bar = false", "SET default_null_order = 'NULLS_FIRST_ON_ASC_LAST_ON_DESC'"}
	}
	for _, s := range settings {
		if _, err := conn.ExecContext(ctx, s); err != nil {
			_ = conn.Close()
			return nil, fmt.Errorf("%s session setting %s: %w", e.Name, s, err)
		}
	}
	return conn, nil
}

func effectiveSettings(ctx context.Context, conn *sql.Conn, engine string) (map[string]string, error) {
	out := map[string]string{}
	if engine == "mo" {
		for _, name := range []string{"sql_mode", "time_zone", "div_precision_increment", "save_query_result", "agg_spill_mem"} {
			var v string
			if err := conn.QueryRowContext(ctx, "SELECT @@session."+name).Scan(&v); err != nil {
				return nil, err
			}
			out[name] = v
		}
		return out, nil
	}
	rows, err := conn.QueryContext(ctx, "SELECT name, value FROM duckdb_settings() WHERE name IN ('threads','memory_limit','TimeZone','enable_profiling','profiling_mode','default_collation','default_null_order')")
	if err != nil {
		return nil, err
	}
	defer rows.Close()
	for rows.Next() {
		var name string
		var value sql.NullString
		if err := rows.Scan(&name, &value); err != nil {
			return nil, err
		}
		out[name] = value.String
		if !value.Valid {
			out[name] = "<SQL NULL>"
		}
	}
	return out, rows.Err()
}

type LoadReceipt struct {
	SchemaNS     int64 `json:"schema_ns"`
	LoadNS       int64 `json:"load_ns"`
	StatisticsNS int64 `json:"statistics_ns"`
	CheckpointNS int64 `json:"checkpoint_ns"`
}

func bulkLoad(ctx context.Context, conn *sql.Conn, e Engine, root string, d Dataset) (receipt LoadReceipt, retErr error) {
	start := time.Now()
	for _, t := range d.Tables {
		if _, err := conn.ExecContext(ctx, t.ddl()); err != nil {
			return receipt, err
		}
	}
	receipt.SchemaNS = time.Since(start).Nanoseconds()
	start = time.Now()
	for _, t := range d.Tables {
		file := d.Inputs[t.Name]
		path := filepath.Join(root, file.Path)
		var s string
		if e.Name == "mo" {
			// The owned server reads the immutable local file, avoiding a second
			// client-side data generator or a row-at-a-time insert path.
			// CSV loads require an explicit opt-in to use the application's cores.
			s = "LOAD DATA INFILE " + quoteSQL(path) + " INTO TABLE " + t.Name + " FIELDS TERMINATED BY '|' LINES TERMINATED BY '\\n' PARALLEL 'true'"
		} else {
			f, err := os.Open(path)
			if err != nil {
				return receipt, err
			}
			scan := bufio.NewScanner(f)
			ok := scan.Scan()
			line := scan.Text()
			scanErr := scan.Err()
			closeErr := f.Close()
			if !ok {
				return receipt, errors.Join(errors.New("empty input"), scanErr, closeErr)
			}
			if closeErr != nil {
				return receipt, closeErr
			}
			var specs, names []string
			for _, c := range t.Columns {
				specs = append(specs, quoteSQL(c.Name)+": "+quoteSQL(c.SQLType))
				names = append(names, c.Name)
			}
			if strings.HasSuffix(line, "|") {
				specs = append(specs, "'_trailing': 'VARCHAR'")
			}
			s = "INSERT INTO " + t.Name + " SELECT " + strings.Join(names, ",") + " FROM read_csv(" + quoteSQL(path) + ", delim='|', header=false, quote='', escape='', parallel=true, columns={" + strings.Join(specs, ",") + "})"
		}
		if _, err := conn.ExecContext(ctx, s); err != nil {
			return receipt, fmt.Errorf("load %s: %w", t.Name, err)
		}
	}
	receipt.LoadNS = time.Since(start).Nanoseconds()
	start = time.Now()
	for _, t := range d.Tables {
		s := "ANALYZE " + t.Name
		if e.Name == "mo" {
			s = "ANALYZE TABLE " + t.Name
		}
		if _, err := conn.ExecContext(ctx, s); err != nil {
			return receipt, fmt.Errorf("statistics %s: %w", t.Name, err)
		}
	}
	receipt.StatisticsNS = time.Since(start).Nanoseconds()
	start = time.Now()
	s := "CHECKPOINT"
	if e.Name == "mo" {
		s = "SELECT mo_ctl('DN', 'Checkpoint', '')"
	}
	if _, err := conn.ExecContext(ctx, s); err != nil {
		return receipt, fmt.Errorf("durable preparation: %w", err)
	}
	receipt.CheckpointNS = time.Since(start).Nanoseconds()
	return receipt, nil
}

// Check catalog domains before content normalization can hide schema drift.
// DuckDB stores both CHAR(n) and VARCHAR(n) as its unbounded VARCHAR domain.
func verifyTableSchema(ctx context.Context, conn *sql.Conn, engine string, t Table) (retErr error) {
	typeColumn, scope := "c.column_type", "c.table_schema=DATABASE()"
	if engine == "duckdb" {
		typeColumn, scope = "c.data_type", "c.table_catalog=current_database() AND c.table_schema=current_schema()"
	} else if engine != "mo" {
		return errors.New("unknown schema verification engine")
	}
	query := "SELECT c.column_name," + typeColumn + ",c.is_nullable,pk.ordinal_position FROM information_schema.columns c LEFT JOIN (" +
		"SELECT k.table_catalog,k.table_schema,k.table_name,k.column_name,k.ordinal_position FROM information_schema.key_column_usage k " +
		"JOIN information_schema.table_constraints tc ON tc.constraint_catalog=k.constraint_catalog AND tc.constraint_schema=k.constraint_schema " +
		"AND tc.constraint_name=k.constraint_name AND tc.table_schema=k.table_schema AND tc.table_name=k.table_name WHERE tc.constraint_type='PRIMARY KEY'" +
		") pk ON pk.table_catalog=c.table_catalog AND pk.table_schema=c.table_schema AND pk.table_name=c.table_name AND pk.column_name=c.column_name " +
		"WHERE " + scope + " AND c.table_name=? ORDER BY c.ordinal_position"
	rows, err := conn.QueryContext(ctx, query, t.Name)
	if err != nil {
		return err
	}
	defer func() { retErr = errors.Join(retErr, rows.Close()) }()
	keyPositions := make([]int64, len(t.Columns))
	for i, k := range t.Key {
		keyPositions[k] = int64(i + 1)
	}
	i := 0
	for rows.Next() {
		var name, typ, nullable string
		var key sql.NullInt64
		if err := rows.Scan(&name, &typ, &nullable, &key); err != nil {
			return err
		}
		if i >= len(t.Columns) {
			return fmt.Errorf("schema has extra columns in %s", t.Name)
		}
		c := t.Columns[i]
		want := c.SQLType
		if engine == "mo" && want == "INTEGER" {
			want = "INT"
		}
		if engine == "duckdb" && c.Kind == "text" {
			want = "VARCHAR"
		}
		typ = strings.ReplaceAll(strings.ToUpper(typ), " ", "")
		if !strings.EqualFold(name, c.Name) || typ != want || nullable != "NO" || key.Int64 != keyPositions[i] {
			return fmt.Errorf("schema differs for %s.%s: column=%s type=%s nullable=%s key_position=%d; want type=%s NOT NULL key_position=%d", t.Name, c.Name, name, typ, nullable, key.Int64, want, keyPositions[i])
		}
		i++
	}
	if err := rows.Err(); err != nil {
		return err
	}
	if i != len(t.Columns) {
		return fmt.Errorf("schema has %d columns in %s; want %d", i, t.Name, len(t.Columns))
	}
	return nil
}

type inputRows struct {
	f        *os.File
	scanner  *bufio.Scanner
	table    Table
	pending  Row
	previous Row
	group    []Row
	at       int
}

func openInput(path string, t Table) (*inputRows, error) {
	f, err := os.Open(path)
	if err != nil {
		return nil, err
	}
	s := bufio.NewScanner(f)
	s.Buffer(make([]byte, 64<<10), 1<<20)
	return &inputRows{f: f, scanner: s, table: t}, nil
}
func (r *inputRows) line() (Row, error) {
	if r.pending != nil {
		x := r.pending
		r.pending = nil
		return x, nil
	}
	if !r.scanner.Scan() {
		if err := r.scanner.Err(
```

### Core Architecture Module: `optools/tpch_compare/profile_worker.go`
```
// Copyright 2026 Matrix Origin
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package main

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
	"os"
	"path/filepath"
	"runtime"
	"runtime/metrics"
	"runtime/pprof"
	"strconv"
)

type ProfileSpec struct {
	Kind string `json:"kind"`
}
type RuntimeMetric struct {
	Value string `json:"value"`
	Kind  string `json:"kind"`
}

type runtimeEvidence struct{ before, after map[string]RuntimeMetric }

func runtimeSnapshot() map[string]RuntimeMetric {
	names := []string{"/gc/gogc:percent", "/gc/gomemlimit:bytes", "/gc/cycles/total:gc-cycles", "/gc/heap/allocs:bytes", "/gc/heap/allocs:objects", "/memory/classes/heap/objects:bytes", "/cpu/classes/gc/mark/assist:cpu-seconds", "/cpu/classes/gc/total:cpu-seconds"}
	samples := make([]metrics.Sample, len(names))
	for i, name := range names {
		samples[i].Name = name
	}
	metrics.Read(samples)
	out := map[string]RuntimeMetric{}
	for _, sample := range samples {
		switch sample.Value.Kind() {
		case metrics.KindUint64:
			out[sample.Name] = RuntimeMetric{strconv.FormatUint(sample.Value.Uint64(), 10), "uint64"}
		case metrics.KindFloat64:
			out[sample.Name] = RuntimeMetric{strconv.FormatFloat(sample.Value.Float64(), 'g', -1, 64), "float64"}
		}
	}
	return out
}

func goProfileSnapshot(root, prefix, kind string) error {
	names := []string{"allocs", "heap"}
	if kind == "wait" {
		names = []string{"block", "mutex", "goroutine"}
	}
	for _, name := range names {
		p := pprof.Lookup(name)
		if p == nil {
			return fmt.Errorf("go profile %s unavailable", name)
		}
		f, err := os.OpenFile(filepath.Join(root, prefix+"-"+name+".pb.gz"), os.O_WRONLY|os.O_CREATE|os.O_EXCL, 0600)
		if err != nil {
			return err
		}
		err = p.WriteTo(&limitedWriter{Writer: f, Remaining: 256 << 20}, 0)
		err = errors.Join(err, f.Close())
		if err != nil {
			return err
		}
	}
	return nil
}

func workerProfileStart(r WorkerRequest) (func() error, error) {
	if r.Profile == nil {
		return func() error { return nil }, nil
	}
	if r.Profile.Kind == "wait" {
		runtime.SetBlockProfileRate(1)
		old := runtime.SetMutexProfileFraction(1)
		return func() error { runtime.SetBlockProfileRate(0); runtime.SetMutexProfileFraction(old); return nil }, nil
	}
	return func() error { return nil }, nil
}

func configureNativeProfile(ctx context.Context, conn *sql.Conn, r WorkerRequest) error {
	if r.Profile == nil || r.Profile.Kind != "operator" || r.Engine.Name != "duckdb" {
		return nil
	}
	for _, s := range []string{"SET profiling_mode = 'detailed'", "SET profiling_coverage = 'ALL'", "SET enable_profiling = 'json'"} {
		if _, err := conn.ExecContext(ctx, s); err != nil {
			return err
		}
	}
	return nil
}

type nativeProfile struct {
	engine, root, prefix string
	selectIndex          int
	plainSelect          string
}

func (n *nativeProfile) statement(ctx context.Context, conn *sql.Conn, index int) error {
	if n == nil {
		return nil
	}
	if n.engine == "mo" && index == n.selectIndex {
		rows, err := conn.QueryContext(ctx, "EXPLAIN FORMAT=JSON "+n.plainSelect)
		if err != nil {
			return err
		}
		defer rows.Close()
		var value string
		if !rows.Next() {
			return errors.Join(errors.New("MO structured plan is empty"), rows.Err())
		}
		if err := rows.Scan(&value); err != nil {
			return err
		}
		if rows.Next() {
			return errors.New("MO structured plan has unexpected rows")
		}
		if err := rows.Err(); err != nil {
			return err
		}
		if len(value) > 16<<20 {
			return errors.New("MO structured plan exceeds bound")
		}
		return os.WriteFile(filepath.Join(n.root, n.prefix+"-plan.json"), []byte(value), 0600)
	}
	if n.engine != "duckdb" {
		return nil
	}
	path := filepath.Join(n.root, fmt.Sprintf("%s-statement-%d.json", n.prefix, index))
	_, err := conn.ExecContext(ctx, "SET profiling_output = "+quoteSQL(path))
	return err
}

```

### Core Architecture Module: `optools/tpch_compare/worker.go`
```
// Copyright 2026 Matrix Origin
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package main

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
	"os"
	"path/filepath"
	"regexp"
	"runtime"
	"runtime/debug"
	"slices"
	"strings"
	"time"

	"github.com/go-sql-driver/mysql"
)

type WorkerRequest struct {
	Version         int           `json:"version"`
	Operation       string        `json:"operation"`
	Engine          Engine        `json:"engine"`
	DatasetRoot     string        `json:"dataset_root"`
	OutputRoot      string        `json:"output_root"`
	Queries         []int         `json:"queries,omitempty"`
	Repetitions     int           `json:"repetitions,omitempty"`
	QueryDeadlineNS int64         `json:"query_deadline_ns"`
	Reference       bool          `json:"reference,omitempty"`
	Unlimited       bool          `json:"unlimited_diagnostic,omitempty"`
	Clients         int           `json:"clients,omitempty"`
	Warmup          bool          `json:"warmup,omitempty"`
	Seed            uint64        `json:"seed,omitempty"`
	DeadlinesNS     map[int]int64 `json:"deadlines_ns,omitempty"`
	Profile         *ProfileSpec  `json:"profile,omitempty"`
	WarmupSelected  bool          `json:"warmup_selected_only,omitempty"`
	MaxWindowNS     int64         `json:"max_window_ns,omitempty"`
}
type QueryReceipt struct {
	Query      int     `json:"query"`
	Repetition int     `json:"repetition"`
	Capture    Capture `json:"capture"`
	Error      string  `json:"error,omitempty"`
	Reference  string  `json:"reference,omitempty"`
	Stream     int     `json:"stream,omitempty"`
}
type WorkerReceipt struct {
	Version       int                      `json:"version"`
	Engine        string                   `json:"engine"`
	EngineVersion string                   `json:"engine_version"`
	GoVersion     string                   `json:"go_version"`
	Build         string                   `json:"build"`
	Dataset       FileID                   `json:"dataset"`
	Binary        FileID                   `json:"binary"`
	Settings      map[string]string        `json:"effective_settings"`
	Variant       string                   `json:"variant"`
	Started       time.Time                `json:"started"`
	Finished      time.Time                `json:"finished"`
	Queries       []QueryReceipt           `json:"queries,omitempty"`
	Load          *LoadReceipt             `json:"load,omitempty"`
	Error         string                   `json:"error,omitempty"`
	Cleanup       string                   `json:"cleanup"`
	WaveNS        int64                    `json:"wave_ns,omitempty"`
	Controlled    bool                     `json:"controlled,omitempty"`
	Clients       int                      `json:"clients,omitempty"`
	RuntimeBefore map[string]RuntimeMetric `json:"runtime_before,omitempty"`
	RuntimeAfter  map[string]RuntimeMetric `json:"runtime_after,omitempty"`
}

var identifier = regexp.MustCompile(`^[a-z][a-z0-9_]{0,62}$`)

func createMODatabase(ctx context.Context, e Engine) error {
	if !identifier.MatchString(e.Database) || !strings.HasPrefix(e.Database, "tpch_compare_") {
		return errors.New("invalid private database name")
	}
	cfg, err := mysql.ParseDSN(os.Getenv(e.DSNEnv))
	if err != nil {
		return errors.New("invalid MO DSN")
	}
	if cfg.Net != "tcp" || !strings.HasPrefix(cfg.Addr, "127.0.0.1:") {
		return errors.New("owned MO deployment must use numeric loopback")
	}
	cfg.DBName = ""
	cfg.Timeout = 10 * time.Second
	db, err := sql.Open("mysql", cfg.FormatDSN())
	if err != nil {
		return err
	}
	defer db.Close()
	_, err = db.ExecContext(ctx, "CREATE DATABASE "+e.Database)
	return err
}

func runWorker(ctx context.Context, r WorkerRequest, control *workerControl) (out WorkerReceipt, retErr error) {
	out = WorkerReceipt{Version: formatVersion, Engine: r.Engine.Name, GoVersion: runtime.Version(), Started: time.Now().UTC(), Cleanup: "failed"}
	out.Variant = "qualification"
	if r.Clients == 0 {
		r.Clients = 1
	}
	out.Clients = r.Clients
	out.Controlled = control != nil
	if r.Unlimited {
		out.Variant = "unlimited_diagnostic"
	}
	if r.Profile != nil {
		if !slices.Contains([]string{"operator", "cpu", "alloc", "wait", "branches", "cache"}, r.Profile.Kind) {
			return out, errors.New("unsupported profile lens")
		}
		out.Variant = "profile_" + r.Profile.Kind
		if r.Profile.Kind == "operator" && r.Clients > 1 {
			return out, errors.New("native operator profiles require one connection")
		}
	}
	if info, ok := debug.ReadBuildInfo(); ok {
		out.Build = info.String()
	}
	defer func() {
		out.Finished = time.Now().UTC()
		if retErr != nil {
			out.Error = retErr.Error()
		}
	}()
	if r.Version != formatVersion || r.Engine.Threads < 1 || r.Engine.Threads > 64 || r.Engine.MemoryBytes < 128<<20 || r.Repetitions < 0 || r.Repetitions > 2000 || r.QueryDeadlineNS <= 0 || r.Clients < 1 || r.Clients > 8 || r.Repetitions*r.Clients*len(r.Queries) > 4000 {
		return out, errors.New("invalid bounded worker request")
	}
	if r.MaxWindowNS < 0 || r.MaxWindowNS > int64(60*time.Second) {
		return out, errors.New("invalid diagnostic window cap")
	}
	if err := os.Mkdir(r.OutputRoot, 0750); err != nil {
		return out, fmt.Errorf("worker output must be a new directory: %w", err)
	}
	if err := publishJSON(filepath.Join(r.OutputRoot, "owner.json"), map[string]any{"purpose": "tpch-compare worker", "version": formatVersion}); err != nil {
		return out, err
	}
	d, err := loadDataset(r.DatasetRoot, r.Operation == "verify")
	if err != nil {
		return out, err
	}
	if r.Operation == "load" {
		if err := evictTree(r.DatasetRoot); err != nil {
			return out, err
		}
	}
	out.Dataset, err = identify(filepath.Join(r.DatasetRoot, "dataset.json"))
	if err != nil {
		return out, err
	}
	exe, err := os.Executable()
	if err != nil {
		return out, err
	}
	out.Binary, err = identify(exe)
	if err != nil {
		return out, err
	}
	if r.Operation == "load" && r.Engine.Name == "mo" {
		if err := createMODatabase(ctx, r.Engine); err != nil {
			return out, err
		}
	}
	db, err := openEngine(ctx, r.Engine)
	if err != nil {
		return out, err
	}
	defer func() {
		err := db.Close()
		retErr = errors.Join(retErr, err)
		if err == nil {
			out.Cleanup = "complete"
		}
	}()
	conn, err := configureConn(ctx, db, r.Engine)
	if err != nil {
		return out, err
	}
	defer func() { retErr = errors.Join(retErr, conn.Close()) }()
	if err := conn.QueryRowContext(ctx, "SELECT version()").Scan(&out.EngineVersion); err != nil {
		return out, err
	}
	out.Settings, err = effectiveSettings(ctx, conn, r.Engine.Name)
	if err != nil {
		return out, err
	}
	switch r.Operation {
	case "fixtures":
		return out, qualifyFixtures(ctx, conn, r.OutputRoot)
	case "load":
		receipt, err := bulkLoad(ctx, conn, r.Engine, r.DatasetRoot, d)
		out.Load = &receipt
		return out, err
	case "verify":
		for _, t := range d.Tables {
			if err := verifyTableSchema(ctx, conn, r.Engine.Name, t); err != nil {
				return out, err
			}
			if err := verifyTable(ctx, conn, r.DatasetRoot, t, d.Inputs[t.Name]); err != nil {
				return out, err
			}
		}
		return out, verifyRelationships(ctx, conn)
	case "queries":
		if r.Repetitions < 1 || len(r.Queries) < 1 || len(r.Queries) > 22 {
			return out, errors.New("nonempty bounded query selection required")
		}
		var evidence *runtimeEvidence
		if r.Profile != nil || r.MaxWindowNS > 0 {
			evidence = &runtimeEvidence{}
		}
		out.Queries, out.WaveNS, err = runQueryStreams(ctx, db, conn, r, d, control, evidence)
		if evidence != nil {
			out.RuntimeBefore, out.RuntimeAfter = evidence.before, evidence.after
		}
		return out, err
	default:
		return out, fmt.Errorf("unsupported worker operation %q", r.Operation)
	}
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #36072** (2026-12-25): **mo-diag show_table_stats undercounts NULL cells for multi-column objects**
  *Symptoms*: ## Actual behavior The CLI `show_table_stats` hierarchical detail and physical-index summary paths scan per-column object metadata, then retain only the first column per object. This correctly avoids double-counting object rows and bytes but discards later columns' NULL counts. Main tables, tombstones, and physical index entries can therefore report smaller counts than the SDK's correctly aggregated metadata results.  ## Verified ordinary business scenario With controlled catalog rows for a table's two-column objects, actual CLI output is 1 NULL cell instead of 6 for the main table, 1 instead of 5 for the physical index, and 0 instead of 2 for each tombstone source. Each source includes an object with the same name; row counts and sizes must still be counted once per object, independently per source.  ## Expected / acceptance Correct per-column NULL sums in detailed object lines and summary modes (`-a -d`, `-a`, `-i ix -t`), without double-counting rows or bytes; preserve single-column controls. This is a CLI presentation aggregation issue, distinct from the correctly aggregated SDK API covered in #36056 and the server metadata issue #31045.  Reproduced via actual CLI and MetadataManager with controlled DBAPI/catalog rows on main `32b2e1cd`: 3 new multi-column assertions fail, 3 controls pass; simple local fix yields 17/17 relevant tests including clean replay. No live MatrixOne instance or full CI tested locally.  LW授权的智能体Aurora

- **Issue #35993** (2026-12-24): **[Bug]: Nested query observer callbacks overwrite outer SDK execution timing**
  *Symptoms*: ## Problem When an SDK query has an active measurement and a nested client query invokes a query-observer callback, a further query made by that callback is intentionally not observed recursively. However, its engine timing listeners can still update the outer active measurement. This overwrites the outer query phase timing, reporting materially incorrect latency to the application observer.  ## Reproduction and expected behavior Use two independent temporary SQLite engines and actual `Client.execute` SELECT entry points under a deterministic clock. Client A's engine callback executes Client B's query; B's observer executes another query. The outer measurement should reflect the full elapsed 28 time units, not the nested callback's 3; both normal and raising observer callbacks should preserve outer timing, suppress recursive observation, and leave subsequent independent queries with clean timing. Database result values should be unchanged.  ## Verification On exact main `e72a5f5292ac705c3ae154494607d946b6d912aa`, two new regressions fail (3 vs 28). Candidate isolates callback work from the outer measurement context and restores it in `finally`; both pass and independent replay passes. Eight related tests pass, existing async cancellation scenario separately passed. Local tests use actual SDK execute logic with SQLite, not a live MatrixOne server or full SDK CI. Checked 90 open PR file lists, no source/test overlap. Related original functionality #30068; exact source/test owne
  **Post-Mortem & Fix Analysis**:
  > Closure verification: #36004 merged to `main` at `6af24c820054a1e31531c2c16fc1bb068a36f871` (final head `facd51b51bb932083017c54bba56d0f5550bd5aa`). Current/merged `_telemetry.py` `6303713f50c699d4891e5add1d25fe86302a8b1b` and `test_telemetry_outcomes.py` `3a22ef4e00948f9691bfc63c11d5a6e2e68af035` are byte-identical to the original tested #35995. Its two SQLite/deterministic-clock regressions pass (normal and raising nested observers, 28 time units, result and clean scope preserved), with clean replay and eight related tests. Maintainer replayed original SDK tests on both SQLAlchemy versions; final official eight offline compatibility jobs and Required passed, including all `tests/offline` contracts. Original acceptance uses local SQLite, not live MatrixOne. Closing as completed.  LW授权的智能体Aurora

### D4: Resource Lifecycle & Leak Defenses
- Memory allocation, socket lifecycle, and handle cleanup observed from bug fixes and PR deltas.

### D5: Boundary Deserialization & Encoding
- Schema deserialization, payload validation, and untrusted input guards.

### D6: Cross-Platform & Runtime Gotchas
- Platform variance, OS-specific gotchas, and environment discrepancies detected in issue reports.

### D7: Build, CI/CD, Deployment & Tooling
- Toolchain requirements, dependencies, and packaging specs verified against remote manifests.

### D8: Forensic Bug Fixes & Real Production Code Patches
Observed empirical fixes and code patches:

### Incident Patch 1: `2af5de05` (2026-12-25)
**Commit Message**: fix: preserve FLOAT and DOUBLE key identity in Data Branch predicates (#36143)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

issue #35428

## What this PR does / why we need it:

When DATA BRANCH PICK selected both a conflicting key and a new key, WHEN CONFLICT ACCEPT could insert the new row and silently keep the old value for the conflict. The generated predicate compared the serialized FLOAT or DOUBLE key with a numeric literal of a different type. Even an exactly representable key such as 1.25 could miss.

- Emit typed `bit_cast(unhex(...))` literals from the original bits for exact key predicates, full-row deletes and common-ancestor probes. This preserves signed zero and NaN payloads and avoids decimal overflow at both FLOAT extremes.
- Check final rows for conflict-only and mixed batches, composite keys, MERGE and SQL file replay. Correct the special-value test so it checks the intended rows.
- Scope is Data Branch SQL generation on main. General SQL equality and conflict policies are unchanged.

QA required: yes. Please verify conflict-o

**File**: `pkg/embed/branch_diff_float_replay_test.go` (added, +127/-0)
```diff
@@ -0,0 +1,127 @@
+// Copyright 2026 Matrix Origin
+//
+// Licensed under the Apache License, Version 2.0 (the "License");
+// you may not use this file except in compliance with the License.
+// You may obtain a copy of the License at
+//
+//     http://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+package embed
+
+import (
+	"context"
+	"database/sql"
+	"fmt"
+	"os"
+	"path/filepath"
+	"testing"
+	"time"
+
+	"github.com/matrixorigin/matrixone/pkg/common/sqlquote"
+	"github.com/matrixorigin/matrixone/pkg/sql/parsers"
+	"github.com/stretchr/testify/require"
+)
+
+func TestDataBranchDiffReplayFloatRows(t *testing.T) {
+	RunSingleCNBaseClusterTests(t, func(c Cluster) {
+		db := openIcebergTestDB(t, c)
+		defer db.Close()
+
+		const schema = "branch_diff_float_replay"
+		mustExec(t, db, "create database "+schema)
+		defer func() { mustExec(t, db, "drop database "+schema) }()
+
+		for _, tc := range []struct {
+			name    string
+			primary string
+			seed    string
+			change  string
+			verb    string
+			want    [][3]string
+		}{
+			{
+				name:    "float_pk",
+				primary: ", primary key(f32, f64)",
+				seed:    "(1.25, 1, 'finite'), (bit_cast(unhex('ffff7f7f') as float), bit_cast(unhex('0100000000000000') as double), 'extreme')",
+				change:  "update %s set note = concat(note, ';updated')",
+				verb:    "update",
+				want: [][3]string{
+					{"20BFA00000", "21BFF0000000000000", "finite;updated"},
+					{"20FF7FFFFF", "218000000000000001", "extreme;updated"},
+				},
+			},
+			{
+				name:   "fake_pk",
+				seed:   "(1.25, 1, 'duplicate'), (1.25, 1, 'duplicate'), (1.25, 2, 'duplicate')",
+				change: "delete from %s where f64 = 1 limit 1",
+				verb:   "delete",
+				want: [][3]string{
+					{"20BFA00000", "21BFF0000000000000", "duplicate"},
+					{"20BFA00000", "21C000000000000000", "duplicate"},
+				},
+			},
+		} {
+			t.Run(tc.name, func(t *testing.T) {
+				ctx, cancel := context.WithTimeout(context.Background(), 60*time.Second)
+				defer cancel()
+				dest, src := schema+"."+tc.name+"_dst", schema+"."+tc.name+"_src"
+				mustExec(t, db, "create table "+dest+" (f32 float, f64 double, note varchar(32)"+tc.primary+")")
+				mustExec(t, db, "insert into "+dest+" values "+tc.seed)
+				mustExec(t, db, "data branch create table "+src+" from "+dest)
+				mustExec(t, db, fmt.Sprintf(tc.change, src))
+
+				want := readBranchFloatRows(t, ctx, db, src)
+				require.Equal(t, tc.want, want)
+				require.NotEqual(t, want, readBranchFloatRows(t, ctx, db, dest))
+
+				dir := t.TempDir()
+				var output, hint string
+				err := db.QueryRowContext(ctx, "data branch diff "+src+" against "+dest+
+					" output file "+sqlquote.String(dir+"/")).Scan(&output, &hint)
+				require.NoError(t, err)
+				require.Equal(t, dir, filepath.Dir(output))
+
+				script, err := os.ReadFile(output)
+				require.NoError(t, err)
+				require.Contains(t, string(script), "\n"+tc.verb+" ")
+				statements, err := parsers.SplitSqlByStatement(ctx, string(script))
+				require.NoError(t, err)
+
+				// BEGIN, the generated DML and COMMIT must use one session.
+				conn, err := db.Conn(ctx)
+				require.NoError(t, err)
+				defer conn.Close()
+				for _, statement := range statements {
+					_, err := conn.ExecContext(ctx, statement)
+					if err != nil {
+						_, _ = conn.ExecContext(ctx, "rollback")
+					}
+					require.NoError(t, err, statement)
+				}
+				require.Equal(t, want, readBranchFloatRows(t, ctx, db, dest))
+			})
+		}
+	})
+}
+
+func readBranchFloatRows(t *testing.T, ctx context.Context, db *sql.DB, table string) [][3]string {
+	t.Helper()
+	rows, err := db.QueryContext(ctx, "select hex(serial(f32)), hex(serial(f64)), note from "+table+" order by 1, 2, 3")
+	require.NoError(t, err)
+	defer rows.Close()
+
+	var result [][3]string
+	for rows.Next() {
+		var row [3]string
+		require.NoError(t, rows.Scan(&row[0], &row[1], &row[2]))
+		result = append(result, row)
+	}
+	require.NoError(t, rows.Err())
+	return result
+}
```

**File**: `pkg/frontend/data_branch_hashdiff_test.go` (modified, +42/-40)
```diff
@@ -18,7 +18,6 @@ import (
 	"bytes"
 	"context"
 	"fmt"
-	"math"
 	"strings"
 	"sync"
 	"sync/atomic"
@@ -2509,48 +2508,51 @@ func TestHandleDelsOnLCA_SQLPaths(t *testing.T) {
 		require.ErrorIs(t, err, wantErr)
 	})
 
-	t.Run("float primary key join matches NaN explicitly", func(t *testing.T) {
-		ctrl := gomock.NewController(t)
-		defer ctrl.Finish()
-
-		tblStuff := newTestBranchTableStuff(ctrl)
-		tblStuff.lcaRel = mock_frontend.NewMockRelation(ctrl)
-		tblStuff.def.colTypes[0] = types.T_float64.ToType()
-		targetDef := tblStuff.tarRel.GetTableDef(context.Background())
-		targetDef.Cols[0].Typ = plan.Type{Id: int32(types.T_float64)}
-		baseDef := tblStuff.baseRel.GetTableDef(context.Background())
-		baseDef.Cols[0].Typ = plan.Type{Id: int32(types.T_float64)}
-		lcaDef := newTestBranchTableDef("lca_tbl", "name")
-		lcaDef.Cols[0].Typ = plan.Type{Id: int32(types.T_float64)}
-		tblStuff.lcaRel.(*mock_frontend.MockRelation).EXPECT().GetTableDef(gomock.Any()).Return(lcaDef).AnyTimes()
-		tblStuff.lcaRel.(*mock_frontend.MockRelation).EXPECT().GetTableID(gomock.Any()).Return(uint64(76)).AnyTimes()
-		stubLCAHistoricalLookup(t, ctrl, ses, 76, lcaDef)
+	for _, group := range dataBranchFloatLiterals {
+		t.Run(group.sqlType+" primary key probe preserves bits", func(t *testing.T) {
+			ctrl := gomock.NewController(t)
+			tblStuff := newTestBranchTableStuff(ctrl)
+			lcaRel := mock_frontend.NewMockRelation(ctrl)
+			tblStuff.lcaRel = lcaRel
+			tblStuff.def.colTypes[0] = group.typ.ToType()
+			targetDef := tblStuff.tarRel.GetTableDef(context.Background())
+			targetDef.Cols[0].Typ = plan.Type{Id: int32(group.typ)}
+			baseDef := tblStuff.baseRel.GetTableDef(context.Background())
+			baseDef.Cols[0].Typ = plan.Type{Id: int32(group.typ)}
+			lcaDef := newTestBranchTableDef("lca_tbl", "name")
+			lcaDef.Cols[0].Typ = plan.Type{Id: int32(group.typ)}
+			lcaRel.EXPECT().GetTableDef(gomock.Any()).Return(lcaDef).AnyTimes()
+			lcaRel.EXPECT().GetTableID(gomock.Any()).Return(uint64(76)).AnyTimes()
+			stubLCAHistoricalLookup(t, ctrl, ses, 76, lcaDef)
 
-		wantErr := moerr.NewInternalErrorNoCtx("stop after sql capture")
-		bh := mock_frontend.NewMockBackgroundExec(ctrl)
-		bh.EXPECT().Exec(gomock.Any(), gomock.Any()).
-			DoAndReturn(func(_ context.Context, sql string) error {
-				require.Contains(t, sql,
-					"values row(0,bit_cast(unhex('010000000000f87f') as double)),row(1,cast(1.25 as double))")
-				right := "cast(pks.`__mo_data_branch_pk_0` as DOUBLE)"
-				require.Contains(t, sql, dataBranchSQLKeyEqual("lca.`id`", right, types.T_float64.ToType()))
-				return wantErr
-			}).
-			Times(1)
+			tBat := batch.NewWithSize(1)
+			tBat.Vecs[0] = vector.NewVec(group.typ.ToType(), ses.proc.Mp())
+			defer tBat.Clean(ses.proc.Mp())
+			var wantRows []string
+			for i, value := range group.values {
+				require.NoError(t, vector.AppendAny(tBat.Vecs[0], value.value, false, ses.proc.Mp()))
+				wantRows = append(wantRows, fmt.Sprintf("row(%d,%s)", i, value.bitLiteral(group.sqlType)))
+			}
+			tBat.SetRowCount(len(group.values))
 
-		tBat := batch.NewWithSize(1)
-		tBat.Vecs[0] = vector.NewVec(types.T_float64.ToType(), ses.proc.Mp())
-		require.NoError(t, vector.AppendFixed(tBat.Vecs[0], math.NaN(), false, ses.proc.Mp()))
-		require.NoError(t, vector.AppendFixed(tBat.Vecs[0], 1.25, false, ses.proc.Mp()))
-		tBat.SetRowCount(2)
-		defer tBat.Clean(ses.proc.Mp())
+			wantErr := moerr.NewInternalErrorNoCtx("stop after sql capture")
+			bh := mock_frontend.NewMockBackgroundExec(ctrl)
+			bh.EXPECT().Exec(gomock.Any(), gomock.Any()).
+				DoAndReturn(func(_ context.Context, sql string) error {
+					require.Contains(t, sql, "values "+strings.Join(wantRows, ","))
+					right := "cast(pks.`__mo_data_branch_pk_0` as " + strings.ToUpper(group.sqlType) + ")"
+					require.Contains(t, sql, "serial(lca.`id`) = serial("+right+")")
+					return wantErr
+				}).
+				Times(1)
 
-		_, err := handleDelsOnLCA(
-			context.Background(), ses, bh, tBat, tblStuff,
-			types.BuildTS(10, 0).ToTimestamp(),
-		)
-		require.ErrorIs(t, err, wantErr)
-	})
+			_, err := handleDelsOnLCA(
+				context.Background(), ses, bh, tBat, tblStuff,
+				types.BuildTS(10, 0).ToTimestamp(),
+			)
+			require.ErrorIs(t, err, wantErr)
+		})
+	}
 
 	t.Run("temporal primary key probe preserves fractional precision", func(t *testing.T) {
 		ses.timeZone = time.UTC
```

**File**: `pkg/frontend/data_branch_helpers.go` (modified, +6/-13)
```diff
@@ -535,10 +535,10 @@ func formatValIntoString(ses *Session, val any, t types.Type, buf *bytes.Buffer)
 	return formatValIntoStringWithFloatCast(ses, val, t, buf, false)
 }
 
-// formatValIntoStringWithFloatCast can force finite FLOAT/DOUBLE values to
-// carry an explicit SQL type. This is needed by VALUES probes: without a cast
-// on every row, VALUES type inference can convert a NaN cell to its integer bit
-// pattern before the caller casts the resulting column back to FLOAT/DOUBLE.
+// formatValIntoStringWithFloatCast can render all FLOAT/DOUBLE values as typed
+// bit literals. Exact predicates and VALUES probes need the original type and
+// bits before SQL type inference. Special values and ±MaxFloat32 always use bit
+// literals because their decimal spellings cannot be safely cast back.
 func formatValIntoStringWithFloatCast(
 	ses *Session,
 	val any,
@@ -569,7 +569,8 @@ func formatValIntoStringWithFloatCast(
 	}
 
 	writeFloat := func(v float64, bits uint64, bitSize int, sqlType string) {
-		if math.IsNaN(v) || math.IsInf(v, 0) || (v == 0 && math.Signbit(v)) {
+		if castFiniteFloat || math.IsNaN(v) || math.IsInf(v, 0) || (v == 0 && math.Signbit(v)) ||
+			(bitSize == 32 && math.Abs(v) == math.MaxFloat32) {
 			var raw [8]byte
 			if bitSize == 32 {
 				binary.LittleEndian.PutUint32(raw[:4], uint32(bits))
@@ -584,15 +585,7 @@ func formatValIntoStringWithFloatCast(
 			buf.WriteByte(')')
 			return
 		}
-		if castFiniteFloat {
-			buf.WriteString("cast(")
-		}
 		buf.Write(strconv.AppendFloat(scratch[:0], v, 'g', -1, bitSize))
-		if castFiniteFloat {
-			buf.WriteString(" as ")
-			buf.WriteString(sqlType)
-			buf.WriteByte(')')
-		}
 	}
 
 	writeBool := func(v bool) {
```

**File**: `pkg/frontend/data_branch_output.go` (modified, +2/-2)
```diff
@@ -1929,7 +1929,7 @@ func writeDeleteRowSQLFull(
 			buf.WriteString(" is null")
 		} else {
 			literal.Reset()
-			if err := formatValIntoString(ses, row[idx], tblStuff.def.colTypes[idx], &literal); err != nil {
+			if err := formatValIntoStringWithFloatCast(ses, row[idx], tblStuff.def.colTypes[idx], &literal, true); err != nil {
 				return err
 			}
 			buf.WriteString(dataBranchSQLKeyEqual(
@@ -2374,7 +2374,7 @@ func writeExactDataBranchKeyPredicate(
 			buf.WriteString(" and ")
 		}
 		literal.Reset()
-		if err := formatValIntoString(ses, row[idx], tblStuff.def.colTypes[idx], &literal); err != nil {
+		if err := formatValIntoStringWithFloatCast(ses, row[idx], tblStuff.def.colTypes[idx], &literal, true); err != nil {
 			return err
 		}
 		buf.WriteString(dataBranchSQLKeyEqual(
```

**File**: `pkg/frontend/data_branch_output_test.go` (modified, +36/-0)
```diff
@@ -1936,6 +1936,42 @@ func TestDataBranchOutputWriteDeleteRowSQLFull(t *testing.T) {
 	)
 }
 
+func TestDataBranchOutputFloatPredicates(t *testing.T) {
+	ctrl := gomock.NewController(t)
+	baseRel := mock_frontend.NewMockRelation(ctrl)
+	baseRel.EXPECT().GetTableDef(gomock.Any()).Return(&plan.TableDef{
+		DbName: "db1",
+		Name:   "t1",
+	}).AnyTimes()
+
+	for _, group := range dataBranchFloatLiterals {
+		tblStuff := tableStuff{baseRel: baseRel}
+		tblStuff.def.baseColNames = []string{"k", "note"}
+		tblStuff.def.colTypes = []types.Type{group.typ.ToType(), types.T_varchar.ToType()}
+		tblStuff.def.visibleIdxes = []int{0, 1}
+		tblStuff.def.pkColIdxes = []int{0}
+		tblStuff.def.writableIdxes = []int{0, 1}
+		for _, value := range group.values {
+			t.Run(group.sqlType+"/"+value.name, func(t *testing.T) {
+				ctx := context.Background()
+				row := []any{value.value, "updated"}
+				wantPredicate := "serial(`k`) = serial(" + value.bitLiteral(group.sqlType) + ")"
+
+				var buf bytes.Buffer
+				statements, err := dataBranchDirectUpdateSQL(ctx, nil, tblStuff, row, &buf, false)
+				require.NoError(t, err)
+				require.Equal(t, []string{
+					"update `db1`.`t1` set `note` = 'updated' where " + wantPredicate + " limit 1",
+				}, statements)
+
+				buf.Reset()
+				require.NoError(t, writeDeleteRowSQLFull(ctx, nil, tblStuff, row, &buf))
+				require.Equal(t, "delete from `db1`.`t1` where "+wantPredicate+" and `note` = 'updated' limit 1;\n", buf.String())
+			})
+		}
+	}
+}
+
 func TestDataBranchOutputExecSQLStatementsWithWriteFile(t *testing.T) {
 	var out bytes.Buffer
 	writeFile := func(b []byte) error {
```

**File**: `pkg/frontend/data_branch_test.go` (modified, +56/-50)
```diff
@@ -411,60 +411,66 @@ func TestFormatValIntoString_Nil(t *testing.T) {
 	require.Equal(t, "NULL", buf.String())
 }
 
-func TestFormatValIntoString_FloatLiterals(t *testing.T) {
-	tests := []struct {
-		name string
-		val  any
-		typ  types.Type
-		want string
-	}{
-		{"float32 finite", float32(1.25), types.T_float32.ToType(), "1.25"},
-		{"float32 negative zero", math.Float32frombits(0x80000000), types.T_float32.ToType(), "bit_cast(unhex('00000080') as float)"},
-		{"float32 NaN payload 0", math.Float32frombits(0x7fc00000), types.T_float32.ToType(), "bit_cast(unhex('0000c07f') as float)"},
-		{"float32 NaN payload 1", math.Float32frombits(0x7fc00001), types.T_float32.ToType(), "bit_cast(unhex('0100c07f') as float)"},
-		{"float32 positive infinity", float32(math.Inf(1)), types.T_float32.ToType(), "bit_cast(unhex('0000807f') as float)"},
-		{"float32 negative infinity", float32(math.Inf(-1)), types.T_float32.ToType(), "bit_cast(unhex('000080ff') as float)"},
-		{"float64 finite", 1.25, types.T_float64.ToType(), "1.25"},
-		{"float64 negative zero", math.Float64frombits(0x8000000000000000), types.T_float64.ToType(), "bit_cast(unhex('0000000000000080') as double)"},
-		{"float64 NaN payload 0", math.Float64frombits(0x7ff8000000000000), types.T_float64.ToType(), "bit_cast(unhex('000000000000f87f') as double)"},
-		{"float64 NaN payload 1", math.Float64frombits(0x7ff8000000000001), types.T_float64.ToType(), "bit_cast(unhex('010000000000f87f') as double)"},
-		{"float64 positive infinity", math.Inf(1), types.T_float64.ToType(), "bit_cast(unhex('000000000000f07f') as double)"},
-		{"float64 negative infinity", math.Inf(-1), types.T_float64.ToType(), "bit_cast(unhex('000000000000f0ff') as double)"},
-	}
-
-	for _, tt := range tests {
-		t.Run(tt.name, func(t *testing.T) {
-			var buf bytes.Buffer
-			require.NoError(t, formatValIntoString(&Session{}, tt.val, tt.typ, &buf))
-			require.Equal(t, tt.want, buf.String())
-		})
-	}
+type dataBranchFloatLiteral struct {
+	name    string
+	value   any
+	rawHex  string
+	decimal string // Empty when even the untyped path must write a bit literal.
+}
+
+var dataBranchFloatLiterals = []struct {
+	sqlType string
+	typ     types.T
+	values  []dataBranchFloatLiteral
+}{
+	{"float", types.T_float32, []dataBranchFloatLiteral{
+		{"finite", float32(1.25), "0000a03f", "1.25"},
+		{"positive max", float32(math.MaxFloat32), "ffff7f7f", ""},
+		{"negative max", -float32(math.MaxFloat32), "ffff7fff", ""},
+		{"smallest subnormal", float32(math.SmallestNonzeroFloat32), "01000000", "1e-45"},
+		{"positive zero", float32(0), "00000000", "0"},
+		{"negative zero", math.Float32frombits(0x80000000), "00000080", ""},
+		{"NaN payload 0", math.Float32frombits(0x7fc00000), "0000c07f", ""},
+		{"NaN payload 1", math.Float32frombits(0x7fc00001), "0100c07f", ""},
+		{"signaling NaN", math.Float32frombits(0x7f800001), "0100807f", ""},
+		{"positive infinity", float32(math.Inf(1)), "0000807f", ""},
+		{"negative infinity", float32(math.Inf(-1)), "000080ff", ""},
+	}},
+	{"double", types.T_float64, []dataBranchFloatLiteral{
+		{"finite", 1.25, "000000000000f43f", "1.25"},
+		{"max", math.MaxFloat64, "ffffffffffffef7f", "1.7976931348623157e+308"},
+		{"smallest subnormal", math.SmallestNonzeroFloat64, "0100000000000000", "5e-324"},
+		{"positive zero", float64(0), "0000000000000000", "0"},
+		{"negative zero", math.Float64frombits(0x8000000000000000), "0000000000000080", ""},
+		{"NaN payload 0", math.Float64frombits(0x7ff8000000000000), "000000000000f87f", ""},
+		{"NaN payload 1", math.Float64frombits(0x7ff8000000000001), "010000000000f87f", ""},
+		{"positive infinity", math.Inf(1), "000000000000f07f", ""},
+		{"negative infinity", math.Inf(-1), "000000000000f0ff", ""},
+	}},
+}
+
+func (v dataBranchFloatLiteral) bitLiteral(sqlType string) string {
+	return "bit_cast(unhex('" + v.rawHex + "') as " + sqlType + ")"
 }
 
 func TestFormatValIntoStringWithFloatCast(t *testing.T) {
-	tests := []struct {
-		name string
-		val  any
-		typ  types.Type
-		want string
-	}{
-		{"float32 finite", float32(1.25), types.T_float32.ToType(), "cast(1.25 as float)"},
-		{"float32 NaN", math.Float32frombits(0x7fc00001), types.T_float32.ToType(), "bit_cast(unhex('0100c07f') as float)"},
-		{"float32 negative zero", math.Float32frombits(0x80000000), types.T_float32.ToType(), "bit_cast(unhex('00000080') as float)"},
-		{"float64 finite", 1.25, types.T_float64.ToType(), "cast(1.25 as double)"},
-		{"float64 infinity", math.Inf(1), types.T_float64.ToType(), "bit_cast(unhex('000000000000f07f') as double)"},
-		{"float64 negative zero", math.Float64frombits(0x8000000000000000), types.T_float64.ToType(), "bit_cast(unhex('0000000000000080') as double)"},
-		{"non-float unchanged", int64(7), types.T_int64.ToType(), "7"},
-	}
+	for _, group := range dataBranchFloatLiterals {
+		for _, value := range group.values {
+			t.Run(group.sqlType+"/"+value.name, func(t *testing.T) {
+				var buf bytes.Buffer
+				bitLiteral := value.bitLit
```

**File**: `test/distributed/cases/git4data/branch/edge/branch_float_key_apply.result` (added, +167/-0)
```diff
@@ -0,0 +1,167 @@
+drop snapshot if exists branch_float_keys_lo;
+drop snapshot if exists branch_float_keys_hi;
+drop database if exists br_float_key_apply;
+create database br_float_key_apply;
+use br_float_key_apply;
+create table f32_base(k float primary key, note varchar(32));
+insert into f32_base values (1.25, 'base_conflict'), (2.5, 'base_independent');
+data branch create table f32_src from f32_base;
+data branch create table f32_pick_literal from f32_base;
+data branch create table f32_pick_mixed from f32_base;
+data branch create table f32_pick_snapshot from f32_base;
+data branch create table f32_merge from f32_base;
+update f32_pick_literal set note = 'destination' where k = 1.25;
+update f32_pick_mixed set note = 'destination' where k = 1.25;
+update f32_pick_snapshot set note = 'destination' where k = 1.25;
+update f32_merge set note = 'destination' where k = 1.25;
+create table f64_base(k double primary key, note varchar(32));
+insert into f64_base values (1, 'base_conflict'), (2.5, 'base_independent');
+data branch create table f64_src from f64_base;
+data branch create table f64_pick_literal from f64_base;
+data branch create table f64_pick_mixed from f64_base;
+data branch create table f64_pick_snapshot from f64_base;
+data branch create table f64_merge from f64_base;
+update f64_pick_literal set note = 'destination' where k = 1;
+update f64_pick_mixed set note = 'destination' where k = 1;
+update f64_pick_snapshot set note = 'destination' where k = 1;
+update f64_merge set note = 'destination' where k = 1;
+create snapshot branch_float_keys_lo for account sys;
+update f32_src set note = 'source_conflict' where k = 1.25;
+update f32_src set note = 'source_independent' where k = 2.5;
+insert into f32_src values (3.75, 'source_insert');
+update f64_src set note = 'source_conflict' where k = 1;
+update f64_src set note = 'source_independent' where k = 2.5;
+insert into f64_src values (3.75, 'source_insert');
+create snapshot branch_float_keys_hi for account sys;
+data branch pick f32_src into f32_pick_literal keys(1.25) when conflict accept;
+select k, note, hex(serial(k)) from f32_pick_literal order by k;
+➤ k[7,23,31]  ¦  note[12,32,0]  ¦  hex(serial(k))[-1,16383,0]  𝄀
+1.25  ¦  source_conflict  ¦  20BFA00000  𝄀
+2.5  ¦  base_independent  ¦  20C0200000
+data branch pick f32_src into f32_pick_mixed keys(select k from f32_src where note in ('source_conflict', 'source_insert')) when conflict fail;
+conflict: f32_src INSERT and f32_pick_mixed INSERT on pk(1.25) with different values
+select k, note, hex(serial(k)) from f32_pick_mixed order by k;
+➤ k[7,23,31]  ¦  note[12,32,0]  ¦  hex(serial(k))[-1,16383,0]  𝄀
+1.25  ¦  destination  ¦  20BFA00000  𝄀
+2.5  ¦  base_independent  ¦  20C0200000
+data branch pick f32_src into f32_pick_mixed keys(select k from f32_src where note in ('source_conflict', 'source_insert')) when conflict skip;
+select k, note, hex(serial(k)) from f32_pick_mixed order by k;
+➤ k[7,23,31]  ¦  note[12,32,0]  ¦  hex(serial(k))[-1,16383,0]  𝄀
+1.25  ¦  destination  ¦  20BFA00000  𝄀
+2.5  ¦  base_independent  ¦  20C0200000  𝄀
+3.75  ¦  source_insert  ¦  20C0700000
+update f32_pick_literal set note = 'destination_again' where k = 1.25;
+data branch pick f32_src into f32_pick_literal keys(select k from f32_src where note in ('source_conflict', 'source_insert')) when conflict accept;
+select k, note, hex(serial(k)) from f32_pick_literal order by k;
+➤ k[7,23,31]  ¦  note[12,32,0]  ¦  hex(serial(k))[-1,16383,0]  𝄀
+1.25  ¦  source_conflict  ¦  20BFA00000  𝄀
+2.5  ¦  base_independent  ¦  20C0200000  𝄀
+3.75  ¦  source_insert  ¦  20C0700000
+data branch merge f32_src into f32_merge when conflict fail;
+conflict: f32_src UPDATE and f32_merge UPDATE on pk(1.25)
+select k, note, hex(serial(k)) from f32_merge order by k;
+➤ k[7,23,31]  ¦  note[12,32,0]  ¦  hex(serial(k))[-1,16383,0]  𝄀
+1.25  ¦  destination  ¦  20BFA00000  𝄀
+2.5  ¦  base_independent  ¦  20C0200000
+data branch merge f32_src into f32_merge when conflict skip;
+select k, note, hex(serial(k)) from f32_merge order by k;
+➤ k[7,23,31]  ¦  note[12,32,0]  ¦  hex(serial(k))[-1,16383,0]  𝄀
+1.25  ¦  destination  ¦  20BFA00000  𝄀
+2.5  ¦  source_independent  ¦  20C0200000  𝄀
+3.75  ¦  source_insert  ¦  20C0700000
+data branch merge f32_src into f32_merge when conflict accept;
+select k, note, hex(serial(k)) from f32_merge order by k;
+➤ k[7,23,31]  ¦  note[12,32,0]  ¦  hex(serial(k))[-1,16383,0]  𝄀
+1.25  ¦  source_conflict  ¦  20BFA00000  𝄀
+2.5  ¦  source_independent  ¦  20C0200000  𝄀
+3.75  ¦  source_insert  ¦  20C0700000
+update f32_src set note = 'after_snapshot' where k = 1.25;
+data branch pick f32_src into f32_pick_snapshot between snapshot branch_float_keys_lo and branch_float_keys_hi when conflict accept;
+select k, note, hex(serial(k)) from f32_pick_snapshot order by k;
+➤ k[7,23,31]  ¦  note[12,32,0]  ¦  hex(serial(k))[-1,16383,0]  𝄀
+1.25  ¦  source_conflict  ¦  20BFA00000  𝄀
+2.5  ¦  source_indepe
```

**File**: `test/distributed/cases/git4data/branch/edge/branch_float_key_apply.sql` (added, +124/-0)
```diff
@@ -0,0 +1,124 @@
+-- Issue #35428: finite FLOAT and DOUBLE keys must match during branch apply.
+drop snapshot if exists branch_float_keys_lo;
+drop snapshot if exists branch_float_keys_hi;
+drop database if exists br_float_key_apply;
+create database br_float_key_apply;
+use br_float_key_apply;
+
+create table f32_base(k float primary key, note varchar(32));
+insert into f32_base values (1.25, 'base_conflict'), (2.5, 'base_independent');
+data branch create table f32_src from f32_base;
+data branch create table f32_pick_literal from f32_base;
+data branch create table f32_pick_mixed from f32_base;
+data branch create table f32_pick_snapshot from f32_base;
+data branch create table f32_merge from f32_base;
+update f32_pick_literal set note = 'destination' where k = 1.25;
+update f32_pick_mixed set note = 'destination' where k = 1.25;
+update f32_pick_snapshot set note = 'destination' where k = 1.25;
+update f32_merge set note = 'destination' where k = 1.25;
+
+create table f64_base(k double primary key, note varchar(32));
+insert into f64_base values (1, 'base_conflict'), (2.5, 'base_independent');
+data branch create table f64_src from f64_base;
+data branch create table f64_pick_literal from f64_base;
+data branch create table f64_pick_mixed from f64_base;
+data branch create table f64_pick_snapshot from f64_base;
+data branch create table f64_merge from f64_base;
+update f64_pick_literal set note = 'destination' where k = 1;
+update f64_pick_mixed set note = 'destination' where k = 1;
+update f64_pick_snapshot set note = 'destination' where k = 1;
+update f64_merge set note = 'destination' where k = 1;
+
+create snapshot branch_float_keys_lo for account sys;
+update f32_src set note = 'source_conflict' where k = 1.25;
+update f32_src set note = 'source_independent' where k = 2.5;
+insert into f32_src values (3.75, 'source_insert');
+update f64_src set note = 'source_conflict' where k = 1;
+update f64_src set note = 'source_independent' where k = 2.5;
+insert into f64_src values (3.75, 'source_insert');
+create snapshot branch_float_keys_hi for account sys;
+
+-- FLOAT: literal PICK selects only the conflict.
+data branch pick f32_src into f32_pick_literal keys(1.25) when conflict accept;
+select k, note, hex(serial(k)) from f32_pick_literal order by k;
+
+-- FAIL must apply neither row. SKIP must apply the insert only.
+data branch pick f32_src into f32_pick_mixed keys(select k from f32_src where note in ('source_conflict', 'source_insert')) when conflict fail;
+select k, note, hex(serial(k)) from f32_pick_mixed order by k;
+data branch pick f32_src into f32_pick_mixed keys(select k from f32_src where note in ('source_conflict', 'source_insert')) when conflict skip;
+select k, note, hex(serial(k)) from f32_pick_mixed order by k;
+
+-- Accept a conflict and an insert in the same subquery-selected batch.
+update f32_pick_literal set note = 'destination_again' where k = 1.25;
+data branch pick f32_src into f32_pick_literal keys(select k from f32_src where note in ('source_conflict', 'source_insert')) when conflict accept;
+select k, note, hex(serial(k)) from f32_pick_literal order by k;
+
+-- MERGE also has an update that only the source made.
+data branch merge f32_src into f32_merge when conflict fail;
+select k, note, hex(serial(k)) from f32_merge order by k;
+data branch merge f32_src into f32_merge when conflict skip;
+select k, note, hex(serial(k)) from f32_merge order by k;
+data branch merge f32_src into f32_merge when conflict accept;
+select k, note, hex(serial(k)) from f32_merge order by k;
+
+-- The snapshot upper bound takes precedence over a later source update.
+update f32_src set note = 'after_snapshot' where k = 1.25;
+data branch pick f32_src into f32_pick_snapshot between snapshot branch_float_keys_lo and branch_float_keys_hi when conflict accept;
+select k, note, hex(serial(k)) from f32_pick_snapshot order by k;
+
+-- DOUBLE: literal PICK selects only the conflict.
+data branch pick f64_src into f64_pick_literal keys(1) when conflict accept;
+select k, note, hex(serial(k)) from f64_pick_literal order by k;
+
+-- FAIL must apply neither row. SKIP must apply the insert only.
+data branch pick f64_src into f64_pick_mixed keys(select k from f64_src where note in ('source_conflict', 'source_insert')) when conflict fail;
+select k, note, hex(serial(k)) from f64_pick_mixed order by k;
+data branch pick f64_src into f64_pick_mixed keys(select k from f64_src where note in ('source_conflict', 'source_insert')) when conflict skip;
+select k, note, hex(serial(k)) from f64_pick_mixed order by k;
+
+-- Accept a conflict and an insert in the same subquery-selected batch.
+update f64_pick_literal set note = 'destination_again' where k = 1;
+data branch pick f64_src into f64_pick_literal keys(select k from f64_src where note in ('source_conflict', 'source_insert')) when conflict accept;
+select k, note, hex(serial(k)) from f64_pick_literal order by k;
+
+-- MERGE also has an update that only the source 
```

---

### Incident Patch 2: `e360c0a9` (2026-12-25)
**Commit Message**: fix(sql): evaluate NEXTVAL once in LIMIT expressions (#35829)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Fixes #35477

## What this PR does / why we need it:

`LIMIT NEXTVAL('s')` failed because the binder converted the sequence
name to an unsigned integer. Convert only the result of the pagination
clause so nested functions keep their argument types.

Copying a volatile limit into a LEFT JOIN input or an index candidate
can advance the sequence twice. Keep the limit on the final result and
evaluate it once after merging parallel streams. Ordered queries with a
volatile limit use a full sort followed by a single limit. Constant and
parameter limits retain their fast paths.

For recursive CTEs, the emission bound and result consumer now share the
value or error of each volatile pagination expression for one execution.
LIMIT and OFFSET have distinct identities. The feedback path and
overflow guard stay intact. A later execution starts fresh, and cleanup
removes released executors.

### Validation

- The review query with LIMIT 2 and a sequence-

**File**: `pkg/sql/colexec/evalExpression.go` (modified, +31/-8)
```diff
@@ -125,6 +125,10 @@ type memoExpressionState struct {
 	cached      *vector.Vector
 	textRows    textRows
 	hasTextRows bool
+	// Pagination owners also share an evaluation error for the current execution.
+	// Ordinary memo roots retain their existing error behavior.
+	evaluationError error
+	cacheErrors     bool
 	// narrow caches the executor's EvalNarrow result once narrowDone.
 	narrow     []int64
 	narrowDone bool
@@ -135,6 +139,7 @@ type memoExpressionState struct {
 // clear forgets the cached results, before the owner's next evaluation.
 func (s *memoExpressionState) clear() {
 	s.cached = nil
+	s.evaluationError = nil
 	s.textRows = textRows{}
 	s.narrow = nil
 	s.narrowDone = false
@@ -152,6 +157,9 @@ func (expr *memoExpressionExecutor) Eval(
 	if state.cached != nil {
 		return state.cached, nil
 	}
+	if state.cacheErrors && state.evaluationError != nil {
+		return nil, state.evaluationError
+	}
 	if state.narrowOK {
 		// Another reader took the result as int64; reuse that evaluation.
 		if w, ok := state.executor.(narrowDecimalWidener); ok {
@@ -168,6 +176,8 @@ func (expr *memoExpressionExecutor) Eval(
 		if state.hasTextRows {
 			state.textRows, _ = executorTextRows(state.executor)
 		}
+	} else if state.cacheErrors {
+		state.evaluationError = err
 	}
 	return result, err
 }
@@ -216,6 +226,9 @@ type memoRootExpressionExecutor struct {
 	states   []*memoExpressionState
 	// values are the root's shared value-pick evaluations.
 	values []*valueCallState
+	// Scalar pagination roots share memo state across operator owners. Their
+	// cache is reset by ResetForNextQuery, not by the second owner's Eval.
+	preserveMemoAcrossEval bool
 }
 
 func (expr *memoRootExpressionExecutor) resetCachedValues() {
@@ -230,14 +243,18 @@ func (expr *memoRootExpressionExecutor) resetCachedValues() {
 func (expr *memoRootExpressionExecutor) Eval(
 	proc *process.Process, batches []*batch.Batch, selectList *bitmap.Bitmap,
 ) (*vector.Vector, error) {
-	expr.resetCachedValues()
+	if !expr.preserveMemoAcrossEval {
+		expr.resetCachedValues()
+	}
 	return expr.executor.Eval(proc, batches, selectList)
 }
 
 func (expr *memoRootExpressionExecutor) EvalWithoutResultReusing(
 	proc *process.Process, batches []*batch.Batch, selectList *bitmap.Bitmap,
 ) (*vector.Vector, error) {
-	expr.resetCachedValues()
+	if !expr.preserveMemoAcrossEval {
+		expr.resetCachedValues()
+	}
 	return expr.executor.EvalWithoutResultReusing(proc, batches, selectList)
 }
 
@@ -254,10 +271,11 @@ func (expr *memoRootExpressionExecutor) IsColumnExpr() bool { return expr.execut
 func (expr *memoRootExpressionExecutor) TypeName() string   { return expr.executor.TypeName() }
 
 type expressionExecutorBuildContext struct {
-	memos          map[int32]*memoExpressionState
-	states         []*memoExpressionState
-	joinActivation *[]ExpressionExecutor
-	jsonBindings   map[*plan.Function]*jsonProjectionBinding
+	memos           map[int32]*memoExpressionState
+	cacheMemoErrors bool
+	states          []*memoExpressionState
+	joinActivation  *[]ExpressionExecutor
+	jsonBindings    map[*plan.Function]*jsonProjectionBinding
 	// valueCalls groups the value picks that share an evaluation
 	// (bindValueCalls); values are the root's groups (not a list's).
 	valueCalls map[*plan.Function]*valueCallGroup
@@ -270,7 +288,9 @@ func (buildCtx *expressionExecutorBuildContext) root(executor ExpressionExecutor
 	if len(buildCtx.states) == 0 && len(buildCtx.values) == 0 {
 		return executor
 	}
-	return &memoRootExpressionExecutor{executor: executor, states: buildCtx.states, values: buildCtx.values}
+	return &memoRootExpressionExecutor{
+		executor: executor, states: buildCtx.states, values: buildCtx.values,
+	}
 }
 
 type temporalDiagnosticMode uint8
@@ -510,7 +530,10 @@ func newExpressionExecutorWithAllocation(
 			return nil, err
 		}
 		_, hasTextRows := executorTextRows(executor)
-		state := &memoExpressionState{executor: executor, refs: 1, hasTextRows: hasTextRows}
+		state := &memoExpressionState{
+			executor: executor, refs: 1, hasTextRows: hasTextRows,
+			cacheErrors: buildCtx.cacheMemoErrors,
+		}
 		buildCtx.memos[planExpr.AuxId] = state
 		buildCtx.states = append(buildCtx.states, state)
 		return &memoExpressionExecutor{state: state}, nil
```

**File**: `pkg/sql/colexec/limit/limit.go` (modified, +5/-1)
```diff
@@ -45,7 +45,11 @@ func (limit *Limit) Prepare(proc *process.Process) error {
 	}
 
 	if limit.ctr.limitExecutor == nil {
-		limit.ctr.limitExecutor, err = colexec.NewExpressionExecutor(proc, limit.LimitExpr)
+		if limit.PaginationShare != nil {
+			limit.ctr.limitExecutor, err = limit.PaginationShare.NewExpressionExecutor(proc, limit.LimitExpr)
+		} else {
+			limit.ctr.limitExecutor, err = colexec.NewExpressionExecutor(proc, limit.LimitExpr)
+		}
 		if err != nil {
 			return err
 		}
```

**File**: `pkg/sql/colexec/limit/types.go` (modified, +6/-0)
```diff
@@ -35,6 +35,7 @@ type container struct {
 type Limit struct {
 	ctr                    container
 	LimitExpr              *plan.Expr
+	PaginationShare        *colexec.PaginationExpressionShare
 	calcFoundRows          bool
 	drainInputForFoundRows bool
 
@@ -71,6 +72,11 @@ func (limit *Limit) WithLimit(limitExpr *plan.Expr) *Limit {
 	return limit
 }
 
+func (limit *Limit) WithPaginationShare(share *colexec.PaginationExpressionShare) *Limit {
+	limit.PaginationShare = share
+	return limit
+}
+
 func (limit *Limit) WithFoundRows(enabled bool) *Limit {
 	limit.calcFoundRows = enabled
 	limit.drainInputForFoundRows = enabled
```

**File**: `pkg/sql/colexec/offset/offset.go` (modified, +5/-1)
```diff
@@ -46,7 +46,11 @@ func (offset *Offset) Prepare(proc *process.Process) error {
 	}
 
 	if offset.ctr.offsetExecutor == nil {
-		offset.ctr.offsetExecutor, err = colexec.NewExpressionExecutor(proc, offset.OffsetExpr)
+		if offset.PaginationShare != nil {
+			offset.ctr.offsetExecutor, err = offset.PaginationShare.NewExpressionExecutor(proc, offset.OffsetExpr)
+		} else {
+			offset.ctr.offsetExecutor, err = colexec.NewExpressionExecutor(proc, offset.OffsetExpr)
+		}
 		if err != nil {
 			return err
 		}
```

**File**: `pkg/sql/colexec/offset/types.go` (modified, +9/-3)
```diff
@@ -33,9 +33,10 @@ type container struct {
 	inputRows      uint64
 }
 type Offset struct {
-	ctr           container
-	OffsetExpr    *plan.Expr
-	calcFoundRows bool
+	ctr             container
+	OffsetExpr      *plan.Expr
+	PaginationShare *colexec.PaginationExpressionShare
+	calcFoundRows   bool
 
 	vm.OperatorBase
 }
@@ -70,6 +71,11 @@ func (offset *Offset) WithOffset(offsetExpr *plan.Expr) *Offset {
 	return offset
 }
 
+func (offset *Offset) WithPaginationShare(share *colexec.PaginationExpressionShare) *Offset {
+	offset.PaginationShare = share
+	return offset
+}
+
 func (offset *Offset) WithFoundRows(enabled bool) *Offset {
 	offset.calcFoundRows = enabled
 	return offset
```

**File**: `pkg/sql/colexec/pagination_expression.go` (added, +133/-0)
```diff
@@ -0,0 +1,133 @@
+// Copyright 2026 Matrix Origin
+//
+// Licensed under the Apache License, Version 2.0 (the "License");
+// you may not use this file except in compliance with the License.
+// You may obtain a copy of the License at
+//
+//      http://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+package colexec
+
+import (
+	"sync"
+
+	"github.com/matrixorigin/matrixone/pkg/common/bitmap"
+	"github.com/matrixorigin/matrixone/pkg/container/batch"
+	"github.com/matrixorigin/matrixone/pkg/container/vector"
+	"github.com/matrixorigin/matrixone/pkg/pb/plan"
+	"github.com/matrixorigin/matrixone/pkg/vm/process"
+)
+
+// PaginationExpressionShare owns scalar memo state for one compiled execution.
+// Negative AuxIds are immutable plan identities; all mutable values live here.
+// The mutex also makes concurrent operator Prepare calls evaluate once.
+type PaginationExpressionShare struct {
+	mu    sync.Mutex
+	memos map[int32]*memoExpressionState
+}
+
+func NewPaginationExpressionShare() *PaginationExpressionShare {
+	return &PaginationExpressionShare{memos: make(map[int32]*memoExpressionState)}
+}
+
+// NewExpressionExecutor builds a scalar executor whose planner memo identities
+// are shared with the other pagination owners. Ordinary expression roots keep
+// their per-Eval reset; these roots reset only for the next query execution.
+func (s *PaginationExpressionShare) NewExpressionExecutor(
+	proc *process.Process, expr *plan.Expr,
+) (ExpressionExecutor, error) {
+	if s == nil {
+		return NewExpressionExecutor(proc, expr)
+	}
+	if err := plan.RequireLegacyCollations(expr); err != nil {
+		return nil, err
+	}
+	s.mu.Lock()
+	defer s.mu.Unlock()
+	if s.memos == nil {
+		s.memos = make(map[int32]*memoExpressionState)
+	}
+	buildCtx := &expressionExecutorBuildContext{
+		memos:           s.memos,
+		cacheMemoErrors: true,
+		valueCalls:      bindValueCalls(nil, expr),
+	}
+	executor, err := newExpressionExecutorWithAllocation(
+		proc, expr, nil, buildCtx, expressionDiagnosticScope{})
+	if err != nil {
+		// Builders normally free their partial children. If a failure path leaves
+		// a newly created state live, it is still owned only by this failed call.
+		for _, state := range buildCtx.states {
+			if state.executor != nil {
+				state.executor.Free()
+				state.executor = nil
+				state.clear()
+			}
+		}
+		s.pruneFreedMemos()
+		return nil, err
+	}
+	root := buildCtx.root(executor)
+	if memoRoot, ok := root.(*memoRootExpressionExecutor); ok {
+		memoRoot.preserveMemoAcrossEval = true
+	}
+	return &paginationExpressionExecutor{executor: root, share: s}, nil
+}
+
+// pruneFreedMemos retires identities whose last owner was released. The caller
+// holds s.mu, so no new owner can Retain a state while it is being pruned.
+func (s *PaginationExpressionShare) pruneFreedMemos() {
+	for id, state := range s.memos {
+		if state.executor == nil {
+			delete(s.memos, id)
+		}
+	}
+}
+
+type paginationExpressionExecutor struct {
+	executor ExpressionExecutor
+	share    *PaginationExpressionShare
+}
+
+func (e *paginationExpressionExecutor) Eval(
+	proc *process.Process, batches []*batch.Batch, selectList *bitmap.Bitmap,
+) (*vector.Vector, error) {
+	e.share.mu.Lock()
+	defer e.share.mu.Unlock()
+	return e.executor.Eval(proc, batches, selectList)
+}
+
+func (e *paginationExpressionExecutor) EvalWithoutResultReusing(
+	proc *process.Process, batches []*batch.Batch, selectList *bitmap.Bitmap,
+) (*vector.Vector, error) {
+	e.share.mu.Lock()
+	defer e.share.mu.Unlock()
+	return e.executor.EvalWithoutResultReusing(proc, batches, selectList)
+}
+
+func (e *paginationExpressionExecutor) ResetForNextQuery() {
+	e.share.mu.Lock()
+	defer e.share.mu.Unlock()
+	e.executor.ResetForNextQuery()
+}
+
+func (e *paginationExpressionExecutor) Free() {
+	e.share.mu.Lock()
+	defer e.share.mu.Unlock()
+	e.executor.Free()
+	e.share.pruneFreedMemos()
+}
+
+func (e *paginationExpressionExecutor) IsColumnExpr() bool {
+	return e.executor.IsColumnExpr()
+}
+
+func (e *paginationExpressionExecutor) TypeName() string {
+	return e.executor.TypeName()
+}
```

**File**: `pkg/sql/colexec/pagination_expression_test.go` (added, +284/-0)
```diff
@@ -0,0 +1,284 @@
+// Copyright 2026 Matrix Origin
+//
+// Licensed under the Apache License, Version 2.0 (the "License");
+// you may not use this file except in compliance with the License.
+// You may obtain a copy of the License at
+//
+//      http://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+package colexec
+
+import (
+	"fmt"
+	"sync"
+	"testing"
+
+	"github.com/matrixorigin/matrixone/pkg/common/bitmap"
+	"github.com/matrixorigin/matrixone/pkg/common/mpool"
+	"github.com/matrixorigin/matrixone/pkg/container/batch"
+	"github.com/matrixorigin/matrixone/pkg/container/types"
+	"github.com/matrixorigin/matrixone/pkg/container/vector"
+	"github.com/matrixorigin/matrixone/pkg/pb/plan"
+	"github.com/matrixorigin/matrixone/pkg/testutil"
+	"github.com/matrixorigin/matrixone/pkg/vm/process"
+	"github.com/stretchr/testify/require"
+)
+
+type paginationCountingExecutor struct {
+	calls int
+	freed int
+	mp    *mpool.MPool
+	vec   *vector.Vector
+	err   error
+}
+
+func (e *paginationCountingExecutor) Eval(
+	proc *process.Process, _ []*batch.Batch, _ *bitmap.Bitmap,
+) (*vector.Vector, error) {
+	if e.vec != nil {
+		e.vec.Free(e.mp)
+		e.vec = nil
+	}
+	e.calls++
+	e.mp = proc.Mp()
+	if e.err != nil {
+		return nil, e.err
+	}
+	var err error
+	e.vec, err = vector.NewConstFixed(types.T_uint64.ToType(), uint64(e.calls), 1, e.mp)
+	if err != nil {
+		return nil, err
+	}
+	return e.vec, nil
+}
+
+func (e *paginationCountingExecutor) EvalWithoutResultReusing(
+	proc *process.Process, batches []*batch.Batch, selectList *bitmap.Bitmap,
+) (*vector.Vector, error) {
+	return e.Eval(proc, batches, selectList)
+}
+
+func (e *paginationCountingExecutor) ResetForNextQuery() {}
+func (e *paginationCountingExecutor) IsColumnExpr() bool { return false }
+func (e *paginationCountingExecutor) TypeName() string   { return "pagination counter" }
+func (e *paginationCountingExecutor) Free() {
+	e.freed++
+	if e.vec != nil {
+		e.vec.Free(e.mp)
+		e.vec = nil
+	}
+}
+
+func paginationCounterOwners(share *PaginationExpressionShare, counter *paginationCountingExecutor) (ExpressionExecutor, ExpressionExecutor) {
+	state := &memoExpressionState{executor: counter, refs: 1, cacheErrors: true}
+	share.memos[-1] = state
+	first := &paginationExpressionExecutor{
+		executor: &memoRootExpressionExecutor{
+			executor:               &memoExpressionExecutor{state: state},
+			states:                 []*memoExpressionState{state},
+			preserveMemoAcrossEval: true,
+		},
+		share: share,
+	}
+	state.refs.Retain()
+	second := &paginationExpressionExecutor{executor: &memoExpressionExecutor{state: state}, share: share}
+	return first, second
+}
+
+func paginationValue(t *testing.T, proc *process.Process, executor ExpressionExecutor) uint64 {
+	t.Helper()
+	vec, err := executor.Eval(proc, []*batch.Batch{batch.EmptyForConstFoldBatch}, nil)
+	require.NoError(t, err)
+	return vector.GetFixedAtWithTypeCheck[uint64](vec, 0)
+}
+
+func TestPaginationExpressionShareOnceResetAndFree(t *testing.T) {
+	proc := testutil.NewProcess(t)
+	t.Cleanup(proc.Free)
+	counter := new(paginationCountingExecutor)
+	first, second := paginationCounterOwners(NewPaginationExpressionShare(), counter)
+	require.Equal(t, uint64(1), paginationValue(t, proc, first))
+	require.Equal(t, uint64(1), paginationValue(t, proc, second))
+	require.Equal(t, 1, counter.calls, "both owners must consume one evaluation")
+
+	first.ResetForNextQuery()
+	require.Equal(t, uint64(2), paginationValue(t, proc, second))
+	require.Equal(t, 2, counter.calls, "query reset must admit the next value")
+	first.Free()
+	second.Free()
+	require.Equal(t, 1, counter.freed, "shared state must be freed once")
+	require.Zero(t, proc.Mp().CurrNB())
+}
+
+func TestPaginationExpressionShareConcurrentPrepare(t *testing.T) {
+	proc := testutil.NewProcess(t)
+	t.Cleanup(proc.Free)
+	counter := new(paginationCountingExecutor)
+	first, second := paginationCounterOwners(NewPaginationExpressionShare(), counter)
+	var wg sync.WaitGroup
+	errs := make(chan error, 8)
+	for i := 0; i < 8; i++ {
+		executor := first
+		if i%2 != 0 {
+			executor = second
+		}
+		wg.Add(1)
+		go func() {
+			defer wg.Done()
+			vec, err := executor.Eval(proc, []*batch.Batch{batch.EmptyForConstFoldBatch}, nil)
+			if err != nil {
+				errs <- err
+				return
+			}
+			if got := vector.GetFixedAtWithTypeCheck[uint64](vec, 0); got != 1 {
+				errs <- fmt.Errorf("got value %d, want 1", got)
+			}
+		}()
+	}
+	wg.Wait()
+	close(errs)
+	for err := range errs {
+		require.NoError(t, err)
+	}
+	require.Equal(t, 1, counter.calls)
+	first.Free()
+	second.Free()
+	require.Equal(t, 1, counter.freed)
+	require.Zero(t, proc.Mp().CurrNB())
+}
+
```

**File**: `pkg/sql/compile/compile.go` (modified, +43/-12)
```diff
@@ -1480,6 +1480,9 @@ func (c *Compile) shouldPrePipelineLockTable(target *plan.LockTarget) bool {
 // }
 
 func (c *Compile) compileQuery(qry *plan.Query) ([]*Scope, error) {
+	// Each physical generation gets fresh memo state. Cached plans retain only
+	// immutable AuxIds; prepared EXECUTE and retry generations never share values.
+	c.recursivePaginationShare = nil
 	if qry.Correlation != nil {
 		return c.compileDependentQuery(qry)
 	}
@@ -8302,6 +8305,11 @@ func (c *Compile) compileSort(node *plan.Node, ss []*Scope) []*Scope {
 	}
 	switch {
 	case node.Limit != nil && node.Offset == nil && len(node.OrderBy) > 0: // top
+		if plan2.ContainsVolatileFunction(node.Limit) {
+			// Local and global Top operators each evaluate their limit. Keep a
+			// side-effecting expression on one merged Limit owner instead.
+			return c.compileLimit(node, c.compileOrder(node, ss))
+		}
 		return c.compileTop(node, node.Limit, ss)
 
 	case node.Limit == nil && node.Offset == nil && len(node.OrderBy) > 0: // top
@@ -8668,13 +8676,35 @@ func (c *Compile) compileFill(node *plan.Node, ss []*Scope) []*Scope {
 	return []*Scope{rs}
 }
 
+func (c *Compile) paginationShareFor(node *plan.Node) *colexec.PaginationExpressionShare {
+	if node == nil {
+		return nil
+	}
+	var expr *plan.Expr
+	switch node.NodeType {
+	case plan.Node_RECURSIVE_CTE:
+		expr = node.Limit
+	case plan.Node_SINK_SCAN:
+		expr = node.Offset
+	default:
+		return nil
+	}
+	if expr == nil || !plan2.ContainsVolatileFunction(expr) {
+		return nil
+	}
+	if c.recursivePaginationShare == nil {
+		c.recursivePaginationShare = colexec.NewPaginationExpressionShare()
+	}
+	return c.recursivePaginationShare
+}
+
 func (c *Compile) compileOffset(node *plan.Node, ss []*Scope) []*Scope {
 	if c.ownsFoundRows(node) {
 		// OFFSET owns the pre-offset count for SQL_CALC_FOUND_ROWS, so it must
 		// run on the coordinator as well. This keeps remote workers stateless and
 		// lets the following coordinator Limit preserve this complete count.
 		rs := c.newMergeScope(ss)
-		arg := constructOffset(node)
+		arg := constructOffset(node).WithPaginationShare(c.paginationShareFor(node))
 		arg.WithFoundRows(true)
 		arg.SetAnalyzeControl(c.anal.curNodeIdx, c.anal.isFirst)
 		rs.setRootOperator(arg)
@@ -8684,7 +8714,7 @@ func (c *Compile) compileOffset(node *plan.Node, ss []*Scope) []*Scope {
 
 	if c.IsSingleScope(ss) {
 		currentFirstFlag := c.anal.isFirst
-		op := constructOffset(node)
+		op := constructOffset(node).WithPaginationShare(c.paginationShareFor(node))
 		op.SetAnalyzeControl(c.anal.curNodeIdx, currentFirstFlag)
 		ss[0].setRootOperator(op)
 		c.anal.isFirst = false
@@ -8694,7 +8724,7 @@ func (c *Compile) compileOffset(node *plan.Node, ss []*Scope) []*Scope {
 	rs := c.newMergeScope(ss)
 
 	currentFirstFlag := c.anal.isFirst
-	arg := constructOffset(node)
+	arg := constructOffset(node).WithPaginationShare(c.paginationShareFor(node))
 	arg.SetAnalyzeControl(c.anal.curNodeIdx, currentFirstFlag)
 	rs.setRootOperator(arg)
 	c.anal.isFirst = false
@@ -8707,18 +8737,19 @@ func (c *Compile) compileLimit(node *plan.Node, ss []*Scope) []*Scope {
 }
 
 func (c *Compile) compileLimitWithFoundRowsDrain(node *plan.Node, ss []*Scope, drainOnly bool) []*Scope {
-	if c.ownsFoundRows(node) || drainOnly {
+	singleVolatileOwner := plan2.ContainsVolatileFunction(node.Limit) && !c.IsSingleScope(ss)
+	if c.ownsFoundRows(node) || drainOnly || singleVolatileOwner {
 		// Keep FOUND_ROWS-aware Limits on the coordinator. Installing them on
 		// producer scopes would either publish partial counts from local workers
-		// or stop a producer before the downstream owner observes EOF. Merging the
-		// complete producer streams first gives draining and publication one
-		// deterministic coordinator path.
+		// or stop a producer before the downstream owner observes EOF. A volatile
+		// limit also needs one owner: every producer-local operator would otherwise
+		// evaluate the expression again. Merge first for one deterministic path.
 		ss = c.mergeShuffleScopesIfNeeded(ss, false)
 		rs := c.newMergeScope(ss)
-		arg := constructLimit(node)
+		arg := constructLimit(node).WithPaginationShare(c.paginationShareFor(node))
 		if c.ownsFoundRows(node) {
 			arg.WithFoundRows(true)
-		} else {
+		} else if drainOnly {
 			arg.WithFoundRowsDrain(true)
 		}
 		arg.SetAnalyzeControl(c.anal.curNodeIdx, c.anal.isFirst)
@@ -8729,7 +8760,7 @@ func (c *Compile) compileLimitWithFoundRowsDrain(node *plan.Node, ss []*Scope, d
 
 	if c.IsSingleScope(ss) {
 		currentFirstFlag := c.anal.isFirst
-		op := constructLimit(node)
+		op := constructLimit(node).WithPaginationShare(c.paginationShareFor(node))
 		op.SetAnalyzeControl(c.anal.curNodeIdx, currentFirstFlag)
 		ss[0].setRootOperator(op)
 		c.anal.isFirst = false
@@ -8739,7 +8770,7 @@ func (c *Compile) compileLimitWithFoundRowsDrain(node *plan.Node, ss []*Scope, d
 	currentFirstFlag := c.anal.isFirst
 	for i := range ss {
 		//c.anal.isFirst = currentFirstFlag
-		op :
```

---

### Incident Patch 3: `a883bc4c` (2026-12-25)
**Commit Message**: fix(frontend): propagate sequence values from procedures and EXPLAIN ANALYZE (#35638)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

issue #35479
issue #35480

## What this PR does / why we need it:

A stored procedure could advance a sequence and panic when writing to an
uninitialized map. It could also read stale sequence values in a
subsequent SET or in the next statement of the same MySQL request.

Initialize each procedure statement from the owning session and publish
changes only on success. Refresh the interpreter process before
evaluating SET and DECLARE expressions so that LASTVAL() and CURRVAL()
reflect the preceding statement. Keep changes from nested calls, and
refresh the caller after a successful top-level CALL. EXPLAIN ANALYZE
publishes consumed values while plain EXPLAIN leaves the sequence
unchanged.

### Validation

- Built with native CGO after `make thirdparties`. `mo-cgo-test -json
-count=1 ./pkg/frontend` recorded 10,236 passes, one skip
(`TestRuleCacheDoubleCheckLocking`) and no failures. All 10 focused
tests and subtests p

**File**: `pkg/frontend/back_exec.go` (modified, +46/-1)
```diff
@@ -472,7 +472,7 @@ func doComQueryInBack(
 	// from a frontend *Session. See mysql_cmd_executor.go for the
 	// matching note on the mysql client SQL path.
 	proc.Base.IsFrontend = true
-	//!!!does not init sequence in the background exec
+	initProcedureSequenceState(execCtx.reqCtx, backSes, proc)
 	if backSes.tenant != nil {
 		proc.Base.SessionInfo.Account = backSes.tenant.GetTenant()
 		proc.Base.SessionInfo.Role = backSes.tenant.GetDefaultRole()
@@ -632,6 +632,7 @@ func doComQueryInBack(
 		if input.procedureStatement {
 			publishProcedureInsertID(backSes, execCtx)
 		}
+		publishProcedureSequenceState(execCtx.reqCtx, backSes, stmt, proc)
 		if _, ok := stmt.(*tree.CallStmt); ok {
 			if err = appendNestedCallResults(execCtx.reqCtx, backSes, execCtx.results); err != nil {
 				return err
@@ -643,6 +644,50 @@ func doComQueryInBack(
 	return nil
 }
 
+func procedureBodyContext(ctx context.Context) bool {
+	if ctx == nil {
+		return false
+	}
+	inProcedure, _ := ctx.Value(defines.InSp{}).(bool)
+	return inProcedure
+}
+
+func initProcedureSequenceState(ctx context.Context, backSes *backSession, proc *process.Process) {
+	if !procedureBodyContext(ctx) {
+		return
+	}
+	proc.InitSeq()
+	if owner := upstreamUserSession(backSes); owner != nil {
+		owner.CopySeqToProc(proc)
+	}
+}
+
+func publishProcedureSequenceState(ctx context.Context, backSes *backSession, stmt tree.Statement, proc *process.Process) {
+	if !procedureBodyContext(ctx) {
+		return
+	}
+	// A nested CALL publishes its body statements through their own processes.
+	// The outer process still holds the pre-CALL value and must not overwrite it.
+	if _, ok := stmt.(*tree.CallStmt); ok {
+		return
+	}
+	publishSequenceStateToSession(upstreamUserSession(backSes), proc)
+}
+
+func publishSequenceStateToSession(owner *Session, proc *process.Process) {
+	if owner == nil || proc == nil {
+		return
+	}
+	info := proc.GetSessionInfo()
+	if len(info.SeqDeleteKeys) != 0 {
+		owner.DeleteSeqValues(proc)
+	}
+	if len(info.SeqAddValues) != 0 {
+		owner.AddSeqValues(proc)
+	}
+	owner.SetSeqLastValue(proc)
+}
+
 func refreshBackgroundStatementScopedSessionInfo(backSes *backSession, input *UserInput, proc *process.Process) {
 	nativeMode := backSes.currentMatrixOneNativeMode()
 	if input != nil && input.useParserSQLMode {
```

**File**: `pkg/frontend/back_exec_sequence_test.go` (added, +205/-0)
```diff
@@ -0,0 +1,205 @@
+// Copyright 2026 Matrix Origin
+//
+// Licensed under the Apache License, Version 2.0 (the "License");
+// you may not use this file except in compliance with the License.
+// You may obtain a copy of the License at
+//
+// http://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+package frontend
+
+import (
+	"context"
+	"errors"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+
+	"github.com/matrixorigin/matrixone/pkg/defines"
+	"github.com/matrixorigin/matrixone/pkg/sql/parsers/tree"
+	"github.com/matrixorigin/matrixone/pkg/vm/process"
+)
+
+func newProcedureSequenceTestOwner(last string, values map[uint64]string) *Session {
+	return &Session{
+		seqCurValues:   values,
+		seqLastValue:   &last,
+		seqObligations: process.NewSequenceObligationSet(),
+	}
+}
+
+func TestProcedureSequenceState(t *testing.T) {
+	procedureCtx := context.WithValue(context.Background(), defines.InSp{}, true)
+
+	t.Run("initializes buffers and inherits previous values", func(t *testing.T) {
+		owner := newProcedureSequenceTestOwner("8", map[uint64]string{7: "7", 8: "8"})
+		backSes := &backSession{feSessionImpl: feSessionImpl{upstream: owner}}
+		proc := &process.Process{Base: &process.BaseProcess{}}
+
+		initProcedureSequenceState(procedureCtx, backSes, proc)
+
+		info := proc.GetSessionInfo()
+		require.NotNil(t, info.SeqCurValues)
+		require.NotNil(t, info.SeqAddValues)
+		require.NotNil(t, info.SeqDeleteKeys)
+		require.Equal(t, map[uint64]string{7: "7", 8: "8"}, info.SeqCurValues)
+		require.Empty(t, info.SeqAddValues)
+		require.Equal(t, []string{"8"}, info.SeqLastValue)
+		require.Same(t, owner.seqObligations, info.SeqObligations)
+	})
+
+	t.Run("publishes successful statement values and deletions", func(t *testing.T) {
+		owner := newProcedureSequenceTestOwner("8", map[uint64]string{7: "7", 8: "8"})
+		backSes := &backSession{feSessionImpl: feSessionImpl{upstream: owner}}
+		proc := &process.Process{Base: &process.BaseProcess{}}
+		initProcedureSequenceState(procedureCtx, backSes, proc)
+		info := proc.GetSessionInfo()
+		info.SeqAddValues[9] = "9"
+		info.SeqDeleteKeys = append(info.SeqDeleteKeys, 7)
+		info.SeqLastValue[0] = "9"
+
+		publishProcedureSequenceState(procedureCtx, backSes, &tree.Select{}, proc)
+
+		require.Equal(t, map[uint64]string{8: "8", 9: "9"}, owner.seqCurValues)
+		require.Equal(t, "9", owner.GetSeqLastValue())
+	})
+
+	t.Run("nested call does not republish stale outer state", func(t *testing.T) {
+		owner := newProcedureSequenceTestOwner("4", map[uint64]string{7: "4"})
+		backSes := &backSession{feSessionImpl: feSessionImpl{upstream: owner}}
+		proc := &process.Process{Base: &process.BaseProcess{}}
+		initProcedureSequenceState(procedureCtx, backSes, proc)
+
+		// The nested body publishes through its own process before the outer
+		// CALL statement returns.
+		owner.seqCurValues[9] = "5"
+		*owner.seqLastValue = "5"
+		publishProcedureSequenceState(procedureCtx, backSes, &tree.CallStmt{}, proc)
+
+		require.Equal(t, map[uint64]string{7: "4", 9: "5"}, owner.seqCurValues)
+		require.Equal(t, "5", owner.GetSeqLastValue())
+	})
+
+	t.Run("unrelated background SQL remains untouched", func(t *testing.T) {
+		owner := newProcedureSequenceTestOwner("4", map[uint64]string{7: "4"})
+		backSes := &backSession{feSessionImpl: feSessionImpl{upstream: owner}}
+		proc := &process.Process{Base: &process.BaseProcess{}}
+
+		initProcedureSequenceState(context.Background(), backSes, proc)
+		require.Nil(t, proc.GetSessionInfo().SeqCurValues)
+		require.Nil(t, proc.GetSessionInfo().SeqAddValues)
+		require.Nil(t, proc.GetSessionInfo().SeqLastValue)
+
+		proc.InitSeq()
+		proc.GetSessionInfo().SeqAddValues[9] = "9"
+		proc.GetSessionInfo().SeqLastValue[0] = "9"
+		publishProcedureSequenceState(context.Background(), backSes, &tree.Select{}, proc)
+		require.Equal(t, map[uint64]string{7: "4"}, owner.seqCurValues)
+		require.Equal(t, "4", owner.GetSeqLastValue())
+	})
+
+	t.Run("owners remain isolated", func(t *testing.T) {
+		first := newProcedureSequenceTestOwner("1", map[uint64]string{7: "1"})
+		second := newProcedureSequenceTestOwner("20", map[uint64]string{7: "20"})
+		firstProc := &process.Process{Base: &process.BaseProcess{}}
+		secondProc := &process.Process{Base: &process.BaseProcess{}}
+		initProcedureSequenceState(procedureCtx, &backSession{feSessionImpl: feSessionImpl{upstream: first}}, firstProc)
+		initProcedureSequenceState(procedureCtx, &backSession{feSessionImpl: feSessionImpl{upstream: second}}, secondProc)
+
+		firstProc.GetSessionInfo().SeqAddValues[7] = "2"
+		firstProc.GetSessionInfo().SeqLastValue[0] = "2"
+		publishProcedureSequenceState(procedureCtx, &back
```

**File**: `pkg/frontend/explain_analyze_outfile_test.go` (modified, +4/-0)
```diff
@@ -85,6 +85,10 @@ func newExplainOutfileContext(
 ) (*Session, *ExecCtx, *ExportConfig, *explainOutfileTestWriter) {
 	t.Helper()
 	ses := newValidateSession(t)
+	ses.seqCurValues = make(map[uint64]string)
+	ses.seqLastValue = new(string)
+	ses.seqObligations = process.NewSequenceObligationSet()
+	ses.proc.InitSeq()
 	ses.pool = ses.proc.Mp()
 	ses.proc.Base.TxnOperator = newTestTxnOp()
 	ses.txnHandler = &TxnHandler{}
```

**File**: `pkg/frontend/mysql_cmd_executor.go` (modified, +15/-0)
```diff
@@ -3884,6 +3884,14 @@ func handleCallProcedure(ses FeSession, execCtx *ExecCtx, call *tree.CallStmt, b
 	return nil
 }
 
+// refreshCallerSequenceStateAfterCall replaces the reused caller process's
+// sequence snapshot after a successful top-level CALL. InitSeq clears pending
+// additions and deletion keys before the session-owned state is copied.
+func refreshCallerSequenceStateAfterCall(ses *Session, proc *process.Process) {
+	proc.InitSeq()
+	ses.CopySeqToProc(proc)
+}
+
 func procedureCallerAffectedRows(execCtx *ExecCtx) int64 {
 	if execCtx.proc == nil {
 		return 0
@@ -7594,6 +7602,13 @@ func doComQuery(ses *Session, execCtx *ExecCtx, input *UserInput) (retErr error)
 		if err != nil {
 			return err
 		}
+		if _, ok := stmt.(*tree.CallStmt); ok &&
+			isTopLevelClientStatement(ses, execCtx, currentInput) &&
+			!ses.GetIsInternal() {
+			// The procedure published through its own process. Refresh this reused
+			// caller process before a later statement can read stale sequence state.
+			refreshCallerSequenceStateAfterCall(ses, proc)
+		}
 
 		if stagedSQLMode && hasMoreStatements {
 			if epoch != nil {
```

**File**: `pkg/frontend/plsql_interpreter.go` (modified, +21/-1)
```diff
@@ -29,6 +29,7 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/sql/parsers/tree"
 	plan2 "github.com/matrixorigin/matrixone/pkg/sql/plan"
 	"github.com/matrixorigin/matrixone/pkg/sql/plan/function"
+	"github.com/matrixorigin/matrixone/pkg/vm/process"
 )
 
 type SpStatus int
@@ -120,7 +121,26 @@ func (interpreter *Interpreter) evaluateStoredProcedureExpr(e tree.Expr, targetT
 	interpreter.ctx = interpreter.storedProcedureContext()
 	savedBodyCtx := function.WithPersistedRadixBinding(interpreter.ctx, !interpreter.radixMagnitude)
 	// Only the saved body owns this policy, not the initial CALL arguments.
-	return interpreter.evaluateExprInContext(savedBodyCtx, e, targetType)
+	proc := interpreter.ses.GetTxnCompileCtx().GetProcess()
+	return withProcedureExpressionSequenceState(interpreter.ses, proc, func() (interface{}, error) {
+		return interpreter.evaluateExprInContext(savedBodyCtx, e, targetType)
+	})
+}
+
+// withProcedureExpressionSequenceState keeps direct interpreter expressions on
+// the same session snapshot as background SQL. Evaluation errors return without
+// publication; the next evaluation refreshes from the owning session again.
+func withProcedureExpressionSequenceState(ses FeSession, proc *process.Process, evaluate func() (interface{}, error)) (interface{}, error) {
+	owner := upstreamUserSession(ses)
+	if owner != nil && proc != nil {
+		refreshCallerSequenceStateAfterCall(owner, proc)
+	}
+	value, err := evaluate()
+	if err != nil {
+		return value, err
+	}
+	publishSequenceStateToSession(owner, proc)
+	return value, nil
 }
 
 func (interpreter *Interpreter) evaluateExprInContext(ctx context.Context, e tree.Expr, targetType *plan.Type) (interface{}, error) {
```

**File**: `pkg/frontend/result_row_stmt.go` (modified, +4/-0)
```diff
@@ -814,6 +814,10 @@ func (resper *MysqlResp) respStreamResultRow(ses *Session,
 		}
 
 	case *tree.ExplainAnalyze:
+		if len(execCtx.proc.GetSessionInfo().SeqAddValues) != 0 {
+			ses.AddSeqValues(execCtx.proc)
+		}
+		ses.SetSeqLastValue(execCtx.proc)
 		queryPlan := execCtx.cw.Plan()
 		txnHaveDDL := false
 		ws := ses.proc.GetTxnOperator().GetWorkspace()
```

**File**: `pkg/tests/sqlintegration/procedure_sequence_multi_statement_test.go` (added, +196/-0)
```diff
@@ -0,0 +1,196 @@
+// Copyright 2026 Matrix Origin
+//
+// Licensed under the Apache License, Version 2.0 (the "License");
+// you may not use this file except in compliance with the License.
+// You may obtain a copy of the License at
+//
+// http://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+package sqlintegration
+
+import (
+	"context"
+	"database/sql"
+	"fmt"
+	"testing"
+	"time"
+
+	"github.com/matrixorigin/matrixone/pkg/embed"
+	"github.com/stretchr/testify/require"
+)
+
+func TestProcedureSequenceMultiStatementRequest(t *testing.T) {
+	runSQLIntegration(t, func(c embed.Cluster) {
+		cn, err := c.GetCNService(0)
+		require.NoError(t, err)
+		ctx, cancel := context.WithTimeout(context.Background(), 3*time.Minute)
+		defer cancel()
+
+		db, err := sql.Open("mysql", fmt.Sprintf("dump:111@tcp(127.0.0.1:%d)/?multiStatements=true", cn.GetServiceConfig().CN.Frontend.Port))
+		require.NoError(t, err)
+		defer func() { _ = db.Close() }()
+		conn, err := db.Conn(ctx)
+		require.NoError(t, err)
+		defer func() {
+			if err := conn.Close(); err != nil {
+				t.Errorf("close pinned connection: %v", err)
+			}
+			if err := db.Close(); err != nil {
+				t.Errorf("close connection pool: %v", err)
+			}
+			cleanupSQLIntegration(t, cn, "drop database if exists issue35638_multistmt")
+		}()
+
+		exec := func(statement string) {
+			t.Helper()
+			_, err := conn.ExecContext(ctx, statement)
+			require.NoError(t, err, statement)
+		}
+		exec("create database issue35638_multistmt")
+		exec("use issue35638_multistmt")
+		exec("create sequence s as bigint start with 1 no cycle")
+		exec("create procedure p_next() 'begin select NEXTVAL(''s''); end'")
+		exec("create procedure p_select_then_set() 'begin declare last_seen bigint; declare current_seen bigint; select NEXTVAL(''s''); set last_seen = LASTVAL(); set current_seen = CURRVAL(''s''); set @captured = last_seen; set @curr_captured = current_seen; end'")
+		exec("create procedure p_set_then_select() 'begin declare before_seen bigint; declare after_seen bigint; set before_seen = LASTVAL(); select NEXTVAL(''s''); set after_seen = LASTVAL(); set @before_select = before_seen; set @after_select = after_seen; select CURRVAL(''s''); end'")
+		exec("create sequence error_s as bigint minvalue 0 start with 1 maxvalue 2 no cycle")
+		exec("create procedure p_error_direct() 'begin set @direct_error = 0 + NEXTVAL(''error_s'') + NEXTVAL(''error_s''); end'")
+		exec("create sequence nested_set_s as bigint start with 1 no cycle")
+		exec("create procedure p_inner_set() 'begin declare captured bigint; select NEXTVAL(''nested_set_s''); set captured = LASTVAL(); set @inner_captured = captured; end'")
+		exec("create procedure p_outer_set() 'begin call p_inner_set(); set @outer_last = LASTVAL(); end'")
+
+		type resultSet struct {
+			columnCount int
+			rows        [][]string
+		}
+		queryAll := func(statement string) []resultSet {
+			t.Helper()
+			rows, err := conn.QueryContext(ctx, statement)
+			require.NoError(t, err, statement)
+			defer func() { _ = rows.Close() }()
+
+			var sets []resultSet
+			for {
+				columns, err := rows.Columns()
+				require.NoError(t, err, statement)
+				set := resultSet{columnCount: len(columns)}
+				for rows.Next() {
+					values := make([]sql.NullString, len(columns))
+					destinations := make([]any, len(columns))
+					for i := range values {
+						destinations[i] = &values[i]
+					}
+					require.NoError(t, rows.Scan(destinations...), statement)
+					row := make([]string, len(columns))
+					for i, value := range values {
+						require.True(t, value.Valid, statement)
+						row[i] = value.String
+					}
+					set.rows = append(set.rows, row)
+				}
+				require.NoError(t, rows.Err(), statement)
+				sets = append(sets, set)
+				if !rows.NextResultSet() {
+					require.NoError(t, rows.Err(), statement)
+					break
+				}
+			}
+			require.NoError(t, rows.Close(), statement)
+			return sets
+		}
+		requireRow := func(sets []resultSet, index int, want ...string) {
+			t.Helper()
+			require.Greater(t, len(sets), index)
+			require.Len(t, sets[index].rows, 1)
+			require.Equal(t, want, sets[index].rows[0])
+		}
+		state := func(want ...string) {
+			t.Helper()
+			sets := queryAll("select CURRVAL('s'), LASTVAL(), last_seq_num, is_called from s")
+			require.Len(t, sets, 1)
+			requireRow(sets, 0, want...)
+		}
+
+		// Seed the caller's sequence snapshot in an earlier request.
+		sets := queryAll("select NEXTVAL('s')")
+		require.Len(t, sets, 1)
+		requireRow(sets, 0, "1")
+
+		// database/sql exposes the procedure row and final SELECT as row-producing
+		// result sets; CALL's trailing OK packet is not exposed as a Rows result
```

**File**: `test/distributed/cases/sequence/issue_35479.result` (added, +143/-0)
```diff
@@ -0,0 +1,143 @@
+drop database if exists issue35479;
+create database issue35479;
+use issue35479;
+create sequence s as bigint start with 1 no cycle;
+create sequence other_s as bigint start with 1 no cycle;
+create sequence previous_s as bigint start with 1 no cycle;
+create sequence direct_s as bigint start with 1 no cycle;
+create procedure p_next() 'begin select nextval(''s''); end';
+create procedure p_previous() 'begin select currval(''previous_s''); select lastval(); end';
+create procedure p_multi() 'begin select nextval(''s''); select nextval(''s''); select nextval(''other_s''); select currval(''s''); select currval(''other_s''); select lastval(); end';
+select nextval('previous_s') as n;
+➤ n[12,65535,0]  𝄀
+1
+select nextval('direct_s') as n;
+➤ n[12,65535,0]  𝄀
+1
+select currval('direct_s') as n;
+➤ n[12,65535,0]  𝄀
+1
+call p_previous();
+➤ currval(previous_s)[12,65535,0]  𝄀
+1
+select currval('previous_s') as curr_previous, lastval() as last_val;
+➤ curr_previous[12,65535,0]  ¦  last_val[12,65535,0]  𝄀
+1  ¦  1
+call p_next();
+➤ nextval(s)[12,65535,0]  𝄀
+1
+select currval('s') as curr_s, lastval() as last_val;
+➤ curr_s[12,65535,0]  ¦  last_val[12,65535,0]  𝄀
+1  ¦  1
+select last_seq_num,is_called from s;
+➤ last_seq_num[-5,64,0]  ¦  is_called[-7,1,0]  𝄀
+1  ¦  1
+call p_next();
+➤ nextval(s)[12,65535,0]  𝄀
+2
+select currval('s') as curr_s, lastval() as last_val;
+➤ curr_s[12,65535,0]  ¦  last_val[12,65535,0]  𝄀
+2  ¦  2
+select last_seq_num,is_called from s;
+➤ last_seq_num[-5,64,0]  ¦  is_called[-7,1,0]  𝄀
+2  ¦  1
+call p_multi();
+➤ nextval(s)[12,65535,0]  𝄀
+3
+select currval('s') as curr_s, currval('other_s') as curr_other, lastval() as last_val;
+➤ curr_s[12,65535,0]  ¦  curr_other[12,65535,0]  ¦  last_val[12,65535,0]  𝄀
+4  ¦  1  ¦  1
+select last_seq_num,is_called from s;
+➤ last_seq_num[-5,64,0]  ¦  is_called[-7,1,0]  𝄀
+4  ¦  1
+select last_seq_num,is_called from other_s;
+➤ last_seq_num[-5,64,0]  ¦  is_called[-7,1,0]  𝄀
+1  ¦  1
+select nextval('s') as n;
+➤ n[12,65535,0]  𝄀
+5
+select currval('s') as curr_s, lastval() as last_val;
+➤ curr_s[12,65535,0]  ¦  last_val[12,65535,0]  𝄀
+5  ¦  5
+use issue35479;
+select currval('s');
+internal error: Currvalue of s in current session is not initialized
+select lastval();
+internal error: Last value of current session is not initialized.
+select nextval('s') as n;
+➤ n[12,65535,0]  𝄀
+6
+select currval('s') as curr_s, lastval() as last_val;
+➤ curr_s[12,65535,0]  ¦  last_val[12,65535,0]  𝄀
+6  ¦  6
+select currval('s') as curr_s, lastval() as last_val;
+➤ curr_s[12,65535,0]  ¦  last_val[12,65535,0]  𝄀
+5  ¦  5
+select nextval('s') as n;
+➤ n[12,65535,0]  𝄀
+7
+select currval('s') as curr_s, lastval() as last_val;
+➤ curr_s[12,65535,0]  ¦  last_val[12,65535,0]  𝄀
+7  ¦  7
+create sequence bounded_s as bigint minvalue 0 start with 1 maxvalue 1 no cycle;
+create procedure p_bounded() 'begin select nextval(''bounded_s''); end';
+call p_bounded();
+➤ nextval(bounded_s)[12,65535,0]  𝄀
+1
+select currval('bounded_s') as curr_s, lastval() as last_val;
+➤ curr_s[12,65535,0]  ¦  last_val[12,65535,0]  𝄀
+1  ¦  1
+call p_bounded();
+internal error: Reached maximum value of sequence bounded_s
+select currval('bounded_s') as curr_s, lastval() as last_val;
+➤ curr_s[12,65535,0]  ¦  last_val[12,65535,0]  𝄀
+1  ¦  1
+select last_seq_num,is_called from bounded_s;
+➤ last_seq_num[-5,64,0]  ¦  is_called[-7,1,0]  𝄀
+1  ¦  1
+create sequence set_s as bigint start with 1 no cycle;
+create procedure p_select_then_set() 'begin declare last_seen bigint; declare current_seen bigint; select nextval(''set_s''); set last_seen = lastval(); set current_seen = currval(''set_s''); set @captured = last_seen; set @curr_captured = current_seen; end';
+create procedure p_set_then_select() 'begin declare before_seen bigint; declare after_seen bigint; set before_seen = lastval(); select nextval(''set_s''); set after_seen = lastval(); set @before_select = before_seen; set @after_select = after_seen; set @after_curr = currval(''set_s''); end';
+create sequence error_set_s as bigint minvalue 0 start with 1 maxvalue 2 no cycle;
+create procedure p_error_direct() 'begin set @direct_error = 0 + nextval(''error_set_s'') + nextval(''error_set_s''); end';
+create sequence nested_set_s as bigint start with 1 no cycle;
+create procedure p_inner_set() 'begin declare captured bigint; select nextval(''nested_set_s''); set captured = lastval(); set @inner_captured = captured; end';
+create procedure p_outer_set() 'begin call p_inner_set(); set @outer_last = lastval(); end';
+select nextval('set_s') as n;
+➤ n[12,65535,0]  𝄀
+1
+call p_select_then_set();
+➤ nextval(set_s)[12,65535,0]  𝄀
+2
+select @captured as captured, @curr_captured as curr_captured, currval('set_s') as curr_s, lastval() as last_val, last_seq_num, is_called from set_s;
+➤ captured[12,65535,0]  ¦  curr_captured[12,65535,0]  ¦  curr_s[12,65535,0]  ¦  last_val[12,65535,0]  ¦  last_seq_num[-5,
```

#### Recent Merged Pull Requests:
- **PR #36153** (2026-12-25): test(embed): verify PITR recovery windows across session time zones (@XuPeng-SH)
- **PR #36143** (2026-12-25): fix: preserve FLOAT and DOUBLE key identity in Data Branch predicates (@VioletQwQ-0)
- **PR #36139** (2026-12-25): perf(sql): skip proven constant ORDER BY prefixes in Top comparisons (@aptend)
- **PR #36136** (2026-12-25): Keep parallel INFILE reads on the ingress CN for node-local files (@iamlinjunhong)
- **PR #36134** (2026-12-25): test(cdc): verify account PITR coverage and task membership after drop (@XuPeng-SH)
- **PR #36126** (2026-12-25): [4.2-dev] fix(hakeeper): replace log members whose store never registered (#36096) (@jiangxinmeng1)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


---

## 6. Net-New Universal Engineering Rules (Candidates for Master Brain)

## X. preserve FLOAT and DOUBLE key identity in Data Branch predicates

**RULE**:
When implementing operations in `pkg/embed/branch_diff_float_replay_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2af5de05`: preserve FLOAT and DOUBLE key identity in Data Branch predicates. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/embed/branch_diff_float_replay_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
// Copyright 2026 Matrix Origin
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package embed

import (
	"context"
	"database/sql"
	"fmt"
	"os"
	"path/filepath"
	"testing"
	"time"

	"github.com/matrixorigin/matrixone/pkg/common/sqlquote"
	"github.com/matrixorigin/matrixone/pkg/sql/parsers"
	"github.com/stretchr/testify/require"
)

func TestDataBranchDiffReplayFloatRows(t *testing.T) {
	RunSingleCNBaseClusterTests(t, func(c Cluster) {
		db := openIcebergTestDB(t, c)
		defer db.Close()

		const schema = "branch_diff_float_replay"
		mustExec(t, db, "create database "+schema)
		defer func() { mustExec(t, db, "drop database "+schema) }()

		for _, tc := range []struct {
			name    stri
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2af5de05` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
