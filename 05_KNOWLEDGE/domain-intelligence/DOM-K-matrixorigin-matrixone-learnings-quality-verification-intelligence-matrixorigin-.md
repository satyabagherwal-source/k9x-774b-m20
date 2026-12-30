# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: matrixorigin-matrixone-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin-matrixone-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T01:13:54.765Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-matrixorigin-matrixone-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin-matrixone-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T01:13:54.765Z`  
> **Learning ID**: `LEARN-EVO-matrixorigin-matrixone-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin-matrixone-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source**: github ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Source Version**: `f466a985`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T01:13:43.998Z  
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
> **Harvest Timestamp**: 2026-12-30T01:13:43.991Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `matrixorigin/matrixone`
- **Description**: AI-native HTAP database with Git-for-Data and built-in vector search, serving as the data and memory backbone for intelligent agents and applications.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 2079 stars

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

    if not isinstance(filename, str) or not filename:
        raise ValueError('Stage filename must be a non-empty string')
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

### Core Architecture Module: `pkg/backup/utils.go`
```
// Copyright 2023 Matrix Origin
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//	http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package backup

import (
	"context"
	"strconv"
	"strings"

	"github.com/matrixorigin/matrixone/pkg/common/moerr"
	"github.com/matrixorigin/matrixone/pkg/sql/parsers/tree"
	"github.com/matrixorigin/matrixone/pkg/version"
)

func buildInfo() string {
	infos := []string{
		"GoVersion: " + version.GoVersion,
		"BranchName: " + version.BranchName,
		"CommitID: " + version.CommitID,
		"BuildTime: " + version.BuildTime,
		"Version: " + version.Version,
	}
	return strings.Join(infos, "|")
}

// SaveLaunchConfigPath saves all config file paths for the standalone config
func SaveLaunchConfigPath(typ string, paths []string) {
	launchConfigPaths[typ] = paths
}

func getS3Config(ctx context.Context, option []string) (*s3Config, error) {
	conf := &s3Config{}
	for i := 0; i < len(option); i += 2 {
		switch strings.ToLower(option[i]) {
		case "endpoint":
			conf.endpoint = option[i+1]
		case "region":
			conf.region = option[i+1]
		case "access_key_id":
			conf.accessKeyId = option[i+1]
		case "secret_access_key":
			conf.secretAccessKey = option[i+1]
		case "bucket":
			conf.bucket = option[i+1]
		case "filepath":
			conf.filepath = option[i+1]
		case "compression":
			conf.compression = option[i+1]
		case "provider":
			conf.provider = option[i+1]
		case "role_arn":
			conf.roleArn = option[i+1]
		case "external_id":
			conf.externalId = option[i+1]
		case "format":
			format := strings.ToLower(option[i+1])
			if format != tree.CSV && format != tree.JSONLINE {
				return nil, moerr.NewBadConfigf(ctx, "the format '%s' is not supported", format)
			}
			conf.format = format
		case "jsondata":
			jsondata := strings.ToLower(option[i+1])
			if jsondata != tree.OBJECT && jsondata != tree.ARRAY {
				return nil, moerr.NewBadConfigf(ctx, "the jsondata '%s' is not supported", jsondata)
			}
			conf.jsonData = jsondata
			conf.format = tree.JSONLINE
		case "is_minio":
			isMinioData := strings.ToLower(option[i+1])
			if isMinioData != "true" && isMinioData != "false" {
				return nil, moerr.NewBadConfigf(ctx, "the is_minio '%s' is not supported", isMinioData)
			}
			if isMinioData == "true" {
				conf.isMinio = true
			} else {
				conf.isMinio = false
			}
		case "parallelism":
			parallelismData := strings.ToLower(option[i+1])
			parall, err := strconv.ParseUint(parallelismData, 10, 16)
			if err != nil {
				return nil, moerr.NewBadConfigf(ctx, "the parallelism '%s' is invalid", parallelismData)
			}
			conf.parallelism = uint16(parall)
		default:
			return nil, moerr.NewBadConfigf(ctx, "the keyword '%s' is not support", strings.ToLower(option[i]))
		}
	}
	if conf.format == tree.JSONLINE && len(conf.jsonData) == 0 {
		return nil, moerr.NewBadConfig(ctx, "the jsondata must be specified")
	}
	if len(conf.format) == 0 {
		conf.format = tree.CSV
	}
	return conf, nil
}

```

### Core Architecture Module: `pkg/bootstrap/versions/utils.go`
```
// Copyright 2021 Matrix Origin
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//	http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package versions

import (
	"time"

	"github.com/matrixorigin/matrixone/pkg/common/pubsub"
	"github.com/matrixorigin/matrixone/pkg/container/types"
	"github.com/matrixorigin/matrixone/pkg/container/vector"
	"github.com/matrixorigin/matrixone/pkg/util/executor"
)

const (
	getPubInfosSql = "select pub_name, database_name, database_id, table_list, account_list, created_time, update_time, comment from mo_catalog.mo_pubs"
)

var GetPubInfos = func(txn executor.TxnExecutor, accountId uint32, accountName string) (pubInfos []*pubsub.PubInfo, err error) {
	var exist bool
	if exist, err = CheckTableDefinition(txn, accountId, "mo_catalog", "mo_pubs"); err != nil || !exist {
		return
	}

	// select from old mo_pubs table, which located in each account
	res, err := txn.Exec(getPubInfosSql, executor.StatementOption{}.WithAccountID(accountId))
	if err != nil {
		return
	}
	defer res.Close()

	res.ReadRows(func(rows int, cols []*vector.Vector) bool {
		for i := 0; i < rows; i++ {
			var pubInfo pubsub.PubInfo
			pubInfo.PubAccountName = accountName
			pubInfo.PubName = cols[0].GetStringAt(i)
			pubInfo.DbName = cols[1].GetStringAt(i)
			pubInfo.DbId = vector.GetFixedAtWithTypeCheck[uint64](cols[2], i)
			pubInfo.TablesStr = cols[3].GetStringAt(i)
			pubInfo.SubAccountsStr = cols[4].GetStringAt(i)
			pubInfo.CreateTime = vector.GetFixedAtWithTypeCheck[types.Timestamp](cols[5], i).String2(time.Local, cols[5].GetType().Scale)
			if !cols[6].IsNull(uint64(i)) {
				pubInfo.UpdateTime = vector.GetFixedAtWithTypeCheck[types.Timestamp](cols[6], i).String2(time.Local, cols[6].GetType().Scale)
			}
			pubInfo.Comment = cols[7].GetStringAt(i)
			pubInfos = append(pubInfos, &pubInfo)
		}
		return true
	})
	return
}

// GetAllPubInfos returns map[pubAccountName#pubName] -> pubInfo
var GetAllPubInfos = func(txn executor.TxnExecutor, accNameInfoMap map[string]*pubsub.AccountInfo) (map[string]*pubsub.PubInfo, error) {
	allPubInfos := make(map[string]*pubsub.PubInfo)
	for _, accountInfo := range accNameInfoMap {
		pubInfos, err := GetPubInfos(txn, uint32(accountInfo.Id), accountInfo.Name)
		if err != nil {
			return nil, err
		}

		for _, pubInfo := range pubInfos {
			allPubInfos[accountInfo.Name+"#"+pubInfo.PubName] = pubInfo
		}
	}
	return allPubInfos, nil
}

```

### Core Architecture Module: `pkg/catalog/secondary_index_utils.go`
```
// Copyright 2023 Matrix Origin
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

package catalog

import (
	"fmt"
	"sort"
	"strconv"
	"strings"

	"github.com/matrixorigin/matrixone/pkg/common/moerr"
	"github.com/matrixorigin/matrixone/pkg/sql/parsers/tree"
	"github.com/matrixorigin/matrixone/pkg/util/json"
	"github.com/matrixorigin/matrixone/pkg/vectorindex/metric"
)

// Index Algorithm names
const (
	MoIndexDefaultAlgo   = tree.INDEX_TYPE_INVALID   // used by UniqueIndex or default SecondaryIndex
	MoIndexBTreeAlgo     = tree.INDEX_TYPE_BTREE     // used for Mocking MySQL behaviour.
	MoIndexRTreeAlgo     = tree.INDEX_TYPE_RTREE     // used for Spatial Index on GEOMETRY columns
	MoIndexIvfFlatAlgo   = tree.INDEX_TYPE_IVFFLAT   // used for IVF flat index on Vector/Array columns
	MOIndexMasterAlgo    = tree.INDEX_TYPE_MASTER    // used for Master Index on VARCHAR columns
	MOIndexFullTextAlgo  = tree.INDEX_TYPE_FULLTEXT  // used for Fulltext Index on VARCHAR columns
	MoIndexHnswAlgo      = tree.INDEX_TYPE_HNSW      // used for HNSW Index on Vector/Array columns
	MoIndexCagraAlgo     = tree.INDEX_TYPE_CAGRA     // used for CAGRA Index on Vector/Array columns
	MoIndexIvfpqAlgo     = tree.INDEX_TYPE_IVFPQ     // used for IVFPQ Index on Vector/Array columns
	MoIndexFullText2Algo = tree.INDEX_TYPE_FULLTEXT2 // CREATE FULLTEXT2 INDEX: WAND positional engine on TEXT/VARCHAR columns
)

// ToLower is used for before comparing AlgoType and IndexAlgoParamOpType. Reason why they are strings
//  1. Changing AlgoType from string to Enum will break the backward compatibility.
//     "panic: Unable to find target column from predefined table columns"
//  2. IndexAlgoParamOpType is serialized and stored in the mo_indexes as JSON string.
func ToLower(str string) string {
	return strings.ToLower(strings.TrimSpace(str))
}

// IsNullIndexAlgo is used to skip printing the default "" index algo in the restoreDDL and buildShowCreateTable
func IsNullIndexAlgo(algo string) bool {
	_algo := ToLower(algo)
	return _algo == MoIndexDefaultAlgo.ToString()
}

// IsRegularIndexAlgo are indexes which will be handled by regular index flow, ie the one where
// we have one hidden table.
func IsRegularIndexAlgo(algo string) bool {
	_algo := ToLower(algo)
	return _algo == MoIndexDefaultAlgo.ToString() || _algo == MoIndexBTreeAlgo.ToString() || _algo == MoIndexRTreeAlgo.ToString()
}

func IsRTreeIndexAlgo(algo string) bool {
	_algo := ToLower(algo)
	return _algo == MoIndexRTreeAlgo.ToString()
}

func IsIvfIndexAlgo(algo string) bool {
	_algo := ToLower(algo)
	return _algo == MoIndexIvfFlatAlgo.ToString()
}

func IsMasterIndexAlgo(algo string) bool {
	_algo := ToLower(algo)
	return _algo == MOIndexMasterAlgo.ToString()
}

func IsFullTextIndexAlgo(algo string) bool {
	_algo := ToLower(algo)
	return _algo == MOIndexFullTextAlgo.ToString()
}

// IsFullText2IndexAlgo reports the distinct WAND positional fulltext engine
// (CREATE FULLTEXT2 INDEX). It is a separate algo from classic fulltext so its
// plugin hooks stay static; query routing / MATCH detection treat both.
func IsFullText2IndexAlgo(algo string) bool {
	_algo := ToLower(algo)
	return _algo == MoIndexFullText2Algo.ToString()
}

// ------------------------[START] IndexAlgoParams------------------------
const (
	MaxIVFProbeLimit        = 80000
	IndexAlgoParamLists     = "lists"
	IndexAlgoParamOpType    = "op_type"
	HnswM                   = "m"
	HnswEfConstruction      = "ef_construction"
	HnswEfSearch            = "ef_search"
	Async                   = "async"
	AutoUpdate              = "auto_update"
	Day                     = "day"
	Hour                    = "hour"
	Second                  = "second"
	DistributionMode        = "distribution_mode"
	Quantization            = "quantization"
	BitsPerCode             = "bits_per_code"
	IntermediateGraphDegree = "intermediate_graph_degree"
	GraphDegree             = "graph_degree"
	ITopkSize               = "itopk_size"
	// IncludedColumns persists INCLUDE metadata inside algo_params. Consumers
	// prefer plan.IndexDef.IncludedColumns when present and fall back to this key
	// for catalog-loaded definitions.
	IncludedColumns = "included_columns"

	// Index-defining build params, settable as CREATE INDEX options (parsed by
	// each plugin's ParamsFromTree). Written into flat algo_params only when
	// explicitly specified, read back by the build path (table functions /
	// sync), and rendered by IndexParamsToStringList for SHOW CREATE.
	IndexAlgoParamKmeansTrainPercent  = "kmeans_train_percent"
	IndexAlgoParamKmeansMaxIteration  = "kmeans_max_iteration"
	IndexAlgoParamMaxIndexCapacity    = "max_index_capacity"
	IndexAlgoParamQuantizerTrainLimit = "quantizer_train_limit"

	// IndexAlgoParamMaxBadRecords is the number of source rows an index may leave out because
	// it cannot store them. Recorded only when specified; absence means 0.
	IndexAlgoParamMaxBadRecords = "max_bad_records"

	// IndexAlgoParamMaxPostingsCapacity (fulltext2): max postings (term occurrences)
	// per built segment. Bounds per-segment build memory regardless of doc size —
	// max_index_capacity (docs) is a poor memory proxy since a doc can hold one token
	// or tens of thousands. A segment seals on whichever cap (docs OR postings) is hit
	// first. Recorded only when explicitly specified; absence ⇒ DefaultPostingCapacity.
	IndexAlgoParamMaxPostingsCapacity = "max_postings_capacity"

	// IndexAlgoParamJSONIncludeKeys (fulltext2, parser=json): "false" ⇒ index leaf
	// VALUES only, the pre-tuple behaviour. Absent ⇒ "true": the json word breaker
	// indexes each leaf as a (tag, value) tuple so a key/value association is one
	// searchable term.
	IndexAlgoParamJSONIncludeKeys = "include_keys"

	// IndexAlgoParamPositionFree (fulltext2): "true" ⇒ build a position-free index
	// (bag-of-words retrieval only, ~half the footprint; the FST term dict is kept).
	// Recorded only when POSITION_FREE=TRUE; absence ⇒ positional (phrase-capable).
	IndexAlgoParamPositionFree = "position_free"

	// IndexAlgoParamTokenFilter (fulltext2): the comma-separated token_filter analyzer
	// chain (currently only "stop"), applied symmetrically at build/CDC/query so a
	// dropped token (stopword) never breaks a query for it. Recorded only when set.
	IndexAlgoParamTokenFilter = "token_filter"

	IndexAlgoParamKeyPartOrder = "key_part_order"
	// IndexAlgoParamPrefixLengths is the legacy, delimiter-separated encoding.
	// It remains readable for metadata written by older versions.
	IndexAlgoParamPrefixLengths = "prefix_lengths"
	// IndexAlgoParamPrefixLengthsV2 stores a JSON object in a string value.
	// Unlike the legacy colon/comma-separated value, it can represent every
	// legal quoted column name without ambiguity.
	IndexAlgoParamPrefixLengthsV2 = "prefix_lengths_v2"

	// IndexAlgoParamVersion selects the index engine version. Currently fulltext
	// only: unset/1 = classic SQL engine, 2 = WAND-based fulltext v2. The fulltext
	// plugin routes each hook to the matching engine by this value.
	IndexAlgoParamVersion = "version"
)

func ParseIncludeColumnsValue(raw string) ([]string, error) {
	raw = strings.TrimSpace(raw)
	if raw == "" {
		return nil, nil
	}

	if strings.HasPrefix(raw, "[") {
		var cols []string
		if err := json.Unmarshal([]byte(raw), &cols); err == nil {
			return cols, nil
		}
	}

	parts := strings.Split(raw, ",")
	cols := make([]string, 0, len(parts))
	for _, part := range parts {
		part = strings.TrimSpace(part)
		if part == "" {
			continue
		}
		cols = append(cols, part)
	}
	if len(cols) == 0 {
		return nil, nil
	}
	return cols, nil
}

// IncludeColumnsFromIndexParams returns the INCLUDE columns of an index's algo-params
// JSON (the IncludedColumns key, or the historical "include_columns").
func IncludeColumnsFromIndexParams(indexParams string) ([]string, error) {
	if indexParams == "" {
		return nil, nil
	}
	var params map[string]json.RawMessage
	if err := json.Unmarshal([]byte(indexParams), &params); err != nil {
		return nil, err
	}
	value, ok := params[IncludedColumns]
	if !ok {
		value, ok = params["include_columns"]
	}
	if !ok {
		return nil, nil
	}
	var raw string
	if err := json.Unmarshal(value, &raw); err != nil {
		return nil, err
	}
	return ParseIncludeColumnsValue(raw)
}

// MarshalIncludeColumnsValue encodes INCLUDE column names without losing
// commas or leading/trailing whitespace that are valid inside quoted SQL
// identifiers. ParseIncludeColumnsValue retains support for the historical
// comma-separated representation when catalog metadata is reloaded.
func MarshalIncludeColumnsValue(cols []string) (string, error) {
	if len(cols) == 0 {
		return "", nil
	}
	encoded, err := json.Marshal(cols)
	if err != nil {
		return "", err
	}
	return string(encoded), nil
}

/* 1. ToString Functions */

// IndexParamsToStringList used by buildShowCreateTable and restoreDDL
// Eg:- "LIST = 10 op_type 'vector_l2_ops'"
// NOTE: don't set default values here as it is used by SHOW and RESTORE DDL.
func IndexParamsToStringList(indexParams string) (string, error) {
	result, err := IndexParamsStringToMap(indexParams)
	if err != nil {
		return "", err
	}

	res := ""
	if val, ok := result[IndexAlgoParamLists]; ok {
		res += fmt.Sprintf(" %s = %s ", IndexAlgoParamLists, val)
	}

	if val, ok := result[HnswM]; ok {
		res += fmt.Sprintf(" %s = %s ", HnswM, val)
	}

	if val, ok := result[HnswEfConstruction]; ok {
		res += fmt.Sprintf(" %s = %s ", HnswEfConstruction, val)
	}

	if val, ok := result[HnswEfSea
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

### Incident Patch 1: `967af6f8` (2026-12-29)
**Commit Message**: fix(plan): deduplicate joined UPDATE rows before evaluating assignments (#36832)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Fixes #36768

## What this PR does / why we need it:

Three matches for two target rows could evaluate SET three times. With a
sequence capped at two, that extra call aborted the UPDATE.

Choose one whole source row per physical target row after FROM and
WHERE, before lowering assignments. A single target can discard
unmatched and duplicate rows at this point. Multiple targets use
independent selectors because a losing match for one table can still
update another. Which source row wins remains unspecified. Apply the
per-partition bound after costing so the row estimate still covers the
whole UPDATE.

- Evaluate volatile IN, NOT IN, ANY and ALL probes once per selected
row. Check the bound MARK predicate including implicit casts before
allowing early evaluation.
- Constrain safe SINGLE joins with the target selector. Conditional
lookups also require a structural proof of at most one row. Keep unsafe
lookups inside the tar

**File**: `pkg/pb/plan/correlation.go` (modified, +2/-2)
```diff
@@ -228,10 +228,10 @@ func (q *Query) proveSharedCTEClosure(root int32, invocation bool, admit func(in
 }
 
 // IsStatementSharedCTEStep identifies a once-run CTE source explicitly
-// admitted by MERGE binding. The step owner remains region zero even if
+// admitted by MERGE or UPDATE binding. The step owner remains region zero even if
 // every reader is in a dependent invocation.
 func (q *Query) IsStatementSharedCTEStep(step int32) bool {
-	if q == nil || q.StmtType != Query_MERGE || q.Correlation == nil ||
+	if q == nil || (q.StmtType != Query_MERGE && q.StmtType != Query_UPDATE) || q.Correlation == nil ||
 		step < 0 || int(step) >= len(q.Steps) || int(step) >= len(q.Correlation.StepOwners) ||
 		q.Correlation.StepOwners[step] != 0 {
 		return false
```

**File**: `pkg/sql/plan/base_binder.go` (modified, +1/-1)
```diff
@@ -6772,7 +6772,7 @@ func (b *baseBinder) evaluateUnusedSQLUDFArgs(args []*plan.Expr, body *plan.Expr
 		// or a conditional branch inside the argument itself.
 		if hasSubquery(arg) {
 			var err error
-			arg, err = b.builder.bindGuardedSubqueries(arg, b.conditionalSQLUDFCall, make(map[int32]*plan.Expr))
+			arg, err = b.builder.bindGuardedSubqueries(arg, b.conditionalSQLUDFCall, guardedSubqueryScope{memo: make(map[int32]*plan.Expr)})
 			if err != nil {
 				return nil, err
 			}
```

**File**: `pkg/sql/plan/bind_update.go` (modified, +328/-151)
```diff
@@ -533,7 +533,15 @@ func (builder *QueryBuilder) bindUpdate(stmt *tree.Update, bindCtx *BindContext,
 		slices.IndexFunc(dmlCtx.tableDefs[0].Cols, func(col *plan.ColDef) bool {
 			return col != nil && col.OnUpdate != nil && col.OnUpdate.Expr != nil
 		}) >= 0
-	sequentialAssignments := !updateHasMultipleSourceTables(stmt) && len(dmlCtx.tableDefs) == 1 &&
+	hasMultipleSources := updateHasMultipleSourceTables(stmt)
+	isMultiTargetUpdate := updatedTargetCount > 1
+	if isMultiTargetUpdate || (hasMultipleSources && updatedTargetCount == 1) {
+		bindCtx.joinedUpdate = &joinedUpdateProjection{
+			multiTarget: isMultiTargetUpdate,
+			assignments: make(map[int]*joinedUpdateTarget),
+		}
+	}
+	sequentialAssignments := !hasMultipleSources && len(dmlCtx.tableDefs) == 1 &&
 		len(dmlCtx.updateAssignments) == 1 &&
 		(len(dmlCtx.updateAssignments[0]) > 1 || hasOnUpdateColumn || stmt.Limit != nil) && stmt.From == nil
 	sequentialExprs := make([][]UpdateAssignment, len(dmlCtx.aliases))
@@ -679,6 +687,17 @@ func (builder *QueryBuilder) bindUpdate(stmt *tree.Update, bindCtx *BindContext,
 			selectList = append(selectList, tree.SelectExpr{Expr: oldColumn})
 			selectList[oldPos] = tree.SelectExpr{Expr: updateExpr}
 		}
+		if update := bindCtx.joinedUpdate; update != nil && (!update.multiTarget || len(dmlCtx.updateCol2Expr[i]) != 0) {
+			pos, ok := oldColName2Idx[alias+"."+catalog.Row_ID]
+			if !ok {
+				return 0, moerr.NewInternalErrorf(builder.GetContext(), "bind update err, can not find row_id for target %s", alias)
+			}
+			target := &joinedUpdateTarget{index: i, rowIDPos: pos}
+			update.targets = append(update.targets, target)
+			for colName := range dmlCtx.updateCol2Expr[i] {
+				update.assignments[int(newColName2Idx[alias+"."+colName])] = target
+			}
+		}
 	}
 	coalesceRepeatedPhysicalTargetIrregularIndexes(dmlCtx, inlineIrregularIndexes)
 	// Merge target table list with PostgreSQL-style FROM sources so that the
@@ -737,7 +756,7 @@ func (builder *QueryBuilder) bindUpdate(stmt *tree.Update, bindCtx *BindContext,
 	selectNode := builder.qry.Nodes[lastNodeID]
 	selectNodeTag := selectNode.BindingTags[0]
 	orderPos := int32(-1)
-	if !stmt.Ignore && len(dmlCtx.tableDefs) == 1 && !updateHasMultipleSourceTables(stmt) && stmt.From == nil {
+	if !stmt.Ignore && len(dmlCtx.tableDefs) == 1 && !hasMultipleSources && stmt.From == nil {
 		tableDef := dmlCtx.tableDefs[0]
 		keyChanged, keyErr := singleTableUpdateMayChangeUniqueKey(builder.GetContext(), tableDef, dmlCtx.updateCol2Expr[0])
 		if keyErr != nil {
@@ -772,7 +791,6 @@ func (builder *QueryBuilder) bindUpdate(stmt *tree.Update, bindCtx *BindContext,
 			orderPos += int32(len(dmlCtx.tableDefs[0].Cols))
 		}
 	}
-	isMultiTargetUpdate := updatedTargetCount > 1
 	if isMultiTargetUpdate {
 		if builder.updateTargetScans == nil {
 			builder.updateTargetScans = make(map[int32]struct{})
@@ -796,30 +814,13 @@ func (builder *QueryBuilder) bindUpdate(stmt *tree.Update, bindCtx *BindContext,
 		targetRowNumberPos[i] = -1
 	}
 	if isMultiTargetUpdate {
-		for i, alias := range dmlCtx.aliases {
-			if len(dmlCtx.updateCol2Expr[i]) == 0 {
-				continue
-			}
-			identityPos := oldColName2Idx[alias+"."+catalog.Row_ID]
-			activeExpr, buildErr := BindFuncExprImplByPlanExpr(
-				builder.GetContext(),
-				"isnotnull",
-				[]*plan.Expr{DeepCopyExpr(selectNode.ProjectList[identityPos])},
-			)
-			if buildErr != nil {
-				return 0, buildErr
-			}
-			targetBranchActivePos[i] = int32(len(selectNode.ProjectList))
-			selectNode.ProjectList = append(selectNode.ProjectList, activeExpr)
-			lastNodeID, targetRowNumberPos[i], err = builder.appendTargetRowNumberBelowAssignmentProject(
-				bindCtx,
-				lastNodeID,
-				selectNode,
-				identityPos,
-			)
-			if err != nil {
-				return 0, err
-			}
+		if selectNode.NodeType != plan.Node_PROJECT || len(selectNode.Children) != 1 {
+			return 0, moerr.NewInternalError(builder.GetContext(), "multi-target UPDATE assignment input must be a single-child project")
+		}
+		for _, target := range bindCtx.joinedUpdate.targets {
+			pos := int32(len(selectNode.ProjectList))
+			targetBranchActivePos[target.index], targetRowNumberPos[target.index] = pos, pos+1
+			selectNode.ProjectList = append(selectNode.ProjectList, target.selected, target.rowNumber)
 		}
 	}
 	hasReadOnlyUpdateSource := dmlCtx.hasReadOnlySource || len(dmlCtx.aliases) > updatedTargetCount
@@ -876,14 +877,16 @@ func (builder *QueryBuilder) bindUpdate(stmt *tree.Update, bindCtx *BindContext,
 	// Guard the entire conversion/legacy expression before materialization.
 	// Reuse the same selector owner for explicit and automatic values, while
 	// avoiding a second guard around already-materialized explicit values.
-	guardAssignments := func(assignments map[string]int32, publishBranchActive bool) error {
+	guardAssignments := func(assignments map[string]int32) error {
 		if !guardTargetAssignmentEvaluation {
 			return nil
 		}
 		for i, alias := range dmlCtx.aliases {
 			if len(
```

**File**: `pkg/sql/plan/build_test.go` (modified, +409/-20)
```diff
@@ -4652,11 +4652,403 @@ func TestUpdatePgStyleFromDedupsDuplicateSourceMatchesOnNewPath(t *testing.T) {
 	if !hasUpdateFromDedupWindow(query, 1) {
 		t.Fatalf("UPDATE FROM should dedup duplicate source matches with row_number window partitioned by row_id")
 	}
-	if !hasUpdateFromDedupInt64Selector(query) {
+	if !slices.ContainsFunc(query.Nodes, isUpdateFromDedupInt64Selector) {
 		t.Fatalf("UPDATE FROM dedup selector should explicitly cast row_number to int64")
 	}
 }
 
+func TestJoinedUpdateEvaluatesAssignmentAfterDedup(t *testing.T) {
+	for _, sql := range []string{
+		"update nation n join nation2 s on n.n_regionkey=s.r_regionkey set n.n_regionkey=nextval('s')",
+		"update nation n set n_regionkey=s.r_regionkey+nextval('s') from nation2 s where n.n_regionkey=s.r_regionkey",
+		"update nation n join nation2 s on n.n_regionkey=s.r_regionkey " +
+			"set n.n_regionkey=if(cast(nextval('s') as signed) in (select r_regionkey from region),1,0)",
+		"update nation n set n_regionkey=if(cast(nextval('s') as signed)+s.r_regionkey in (select r_regionkey from region),1,0) " +
+			"from nation2 s where s.n_nationkey=1 and n.n_regionkey=s.r_regionkey",
+	} {
+		t.Run(sql, func(t *testing.T) {
+			p := mustPlan(t, newTestOptimizer(t), sql)
+			q := p.GetQuery()
+			require.True(t, hasUpdateFromDedupWindow(q, 1))
+			require.Equal(t, 1, admissionPrefixFuncCounts(t, p)["nextval"])
+			var assignment *plan.Node
+			for _, node := range q.Nodes {
+				require.False(t, slices.ContainsFunc(node.OnList, ContainsSequenceFunction),
+					"a join can repeat its predicate for each matching pair")
+				if node.NodeType == plan.Node_PROJECT && slices.ContainsFunc(node.ProjectList, ContainsSequenceFunction) {
+					assignment = node
+				}
+			}
+			require.NotNil(t, assignment)
+			window := findNodeUnder(q, assignment.NodeId, plan.Node_WINDOW)
+			require.NotNil(t, window)
+			require.True(t, isUpdateFromDedupInt64Selector(window),
+				"only the selected source row may evaluate the assignment: %v", window.FilterList)
+			require.Len(t, window.Children, 1)
+			partition := q.Nodes[window.Children[0]]
+			require.Equal(t, plan.Node_PARTITION, partition.NodeType)
+			require.EqualValues(t, 1, partition.PartitionByCount)
+			require.Equal(t, uint64(1), partition.Limit.GetLit().GetU64Val())
+			require.Len(t, partition.OrderBy, 2)
+			require.True(t, exprContainsColName(partition.OrderBy[0].Expr, catalog.Row_ID))
+			require.NotNil(t, partition.OrderBy[1].Expr.GetLit())
+			require.Equal(t, q.Nodes[partition.Children[0]].Stats.Outcnt, partition.Stats.Outcnt,
+				"a per-target bound must not become a global limit")
+		})
+	}
+}
+
+func TestJoinedUpdateLowersAssignmentSubqueryAfterDedup(t *testing.T) {
+	p := mustPlan(t, newTestOptimizer(t), "update nation n join nation2 s on n.n_regionkey=s.r_regionkey "+
+		"set n.n_regionkey=if(s.n_nationkey in (select r_regionkey from region),1,0)")
+	q := p.GetQuery()
+	for _, n := range q.Nodes {
+		if n.NodeType == plan.Node_JOIN && n.JoinType == plan.Node_MARK {
+			window := findNodeUnder(q, n.Children[0], plan.Node_WINDOW)
+			require.NotNil(t, window, "the assignment must probe only the selected rows")
+			require.True(t, isUpdateFromDedupInt64Selector(window))
+			return
+		}
+	}
+	t.Fatal("missing assignment MARK join")
+}
+
+func TestMultiTargetUpdateGuardsAssignmentProbe(t *testing.T) {
+	p := mustPlan(t, newTestOptimizer(t), "update nation n join nation2 s on n.n_regionkey=s.r_regionkey "+
+		"set n.n_regionkey=if(cast(nextval('s') as signed) in (select r_regionkey from region),1,0), s.n_name=n.n_name")
+	q := p.GetQuery()
+	require.Equal(t, 1, admissionPrefixFuncCounts(t, p)["nextval"])
+	for _, n := range q.Nodes {
+		if n.NodeType != plan.Node_PROJECT {
+			continue
+		}
+		for _, expr := range n.ProjectList {
+			if !ContainsSequenceFunction(expr) {
+				continue
+			}
+			guard := expr.GetF()
+			require.Equal(t, "if", guard.GetFunc().GetObjName())
+			require.Len(t, guard.Args, 3)
+			require.True(t, exprContainsFunc(guard.Args[0], "isnotnull"))
+			require.True(t, ContainsSequenceFunction(guard.Args[1]), "only the selected target may evaluate the probe")
+			return
+		}
+	}
+	t.Fatal("missing target-local assignment")
+}
+
+func TestMultiTargetUpdateGuardsQuantifiedComparison(t *testing.T) {
+	const prefix = "update nation n left join nation2 s on n.n_nationkey=s.n_nationkey " +
+		"set n.n_regionkey=7, s.r_regionkey=if("
+	for _, test := range []struct {
+		comparison string
+		batch      bool
+	}{
+		{"n.n_regionkey in (select r_name from region)", false},
+		{"n.n_name not in (select r_regionkey from region)", false},
+		{"n.n_name = any (select r_regionkey from region)", false},
+		{"n.n_regionkey <> all (select r_name from region)", false},
+		{"n.n_regionkey in (select r_regionkey from region)", true},
+		{"n.n_regionkey <> all (select r_regionkey from region)", true},
+	} {
+		for _, target := range []string{"s.n_nationkey is null", "s.n_nationkey is not null"} {
+			t.Run
```

**File**: `pkg/sql/plan/correlation_binding.go` (modified, +46/-14)
```diff
@@ -654,24 +654,34 @@ func (builder *QueryBuilder) bindDependentSubquery(sub *plan.SubqueryRef, statem
 		} else {
 			call.Lhs = []*plan.Expr{DeepCopyExpr(sub.Child)}
 		}
+		op := sub.Op
+		if sub.Typ == plan.SubqueryRef_IN || sub.Typ == plan.SubqueryRef_NOT_IN {
+			op = "="
+		}
 		lhs := make([]*plan.Expr, len(call.Lhs))
 		rhs := make([]*plan.Expr, len(program.OutputTypes))
 		for i, e := range call.Lhs {
 			lhs[i] = GetColExpr(e.Typ, 0, int32(i))
 		}
 		for i, typ := range program.OutputTypes {
 			rhs[i] = GetColExpr(typ, 1, int32(i))
+			// Local slots carry the display type but not its ENUM origin.
+			// Resolve the rule on the same operands as MARK, then apply it
+			// to the slots so the comparison never replays the probe.
+			if i < len(lhs) && needsEnumTextPredicate(op, []*plan.Expr{call.Lhs[i], getProjectExpr(i, ctx, false)}, ctx) {
+				args, err := applyEnumTextPredicate(builder.GetContext(), op, []*plan.Expr{lhs[i], rhs[i]})
+				if err != nil {
+					return nil, err
+				}
+				lhs[i], rhs[i] = args[0], args[1]
+			}
 		}
 		var left *plan.Expr
 		if len(lhs) == 1 {
 			left = lhs[0]
 		} else {
 			left = &plan.Expr{Typ: plan.Type{Id: int32(types.T_tuple)}, Expr: &plan.Expr_List{List: &plan.ExprList{List: lhs}}}
 		}
-		op := sub.Op
-		if sub.Typ == plan.SubqueryRef_IN || sub.Typ == plan.SubqueryRef_NOT_IN {
-			op = "="
-		}
 		var err error
 		call.Comparison, err = builder.generateRowComparisonWithProjects(op, left, rhs, false)
 		if err != nil {
@@ -1084,19 +1094,27 @@ func ancestorOwnsCorrelation(ctx *BindContext, corr *plan.CorrColRef) bool {
 }
 
 func (builder *QueryBuilder) bindDependentJoinCondition(e *plan.Expr) (*plan.Expr, error) {
-	return builder.bindGuardedSubqueries(e, true, nil)
+	return builder.bindGuardedSubqueries(e, true, guardedSubqueryScope{})
+}
+
+type guardedSubqueryScope struct {
+	memo map[int32]*plan.Expr
+	// Only a SET guard that introduced dependent execution may carry the
+	// update's statement owner through a comparison operand.
+	updateCtx *BindContext
+	outerID   int32
 }
 
 // Bind subqueries in conditionally demanded expressions as dependent calls.
 // With guarded=false, the expression itself is demanded, but a later argument
 // of a short-circuit function may still be skipped.
-// A memo preserves the shared first operand of a lowered IFNULL when binding
-// an omitted UDF argument; its condition and result arm use the same value.
-func (builder *QueryBuilder) bindGuardedSubqueries(e *plan.Expr, guarded bool, memo map[int32]*plan.Expr) (bound *plan.Expr, err error) {
+// A comparison operand or omitted UDF argument shares one memo across
+// the condition and result arm of each lowered IFNULL.
+func (builder *QueryBuilder) bindGuardedSubqueries(e *plan.Expr, guarded bool, scope guardedSubqueryScope) (bound *plan.Expr, err error) {
 	if e == nil {
 		return nil, nil
 	}
-	if memo != nil && e.AuxId < 0 {
+	if memo := scope.memo; memo != nil && e.AuxId < 0 {
 		id := e.AuxId
 		if previous, ok := memo[id]; ok {
 			return DeepCopyExpr(previous), nil
@@ -1109,15 +1127,29 @@ func (builder *QueryBuilder) bindGuardedSubqueries(e *plan.Expr, guarded bool, m
 		}()
 	}
 	if sub := e.GetSub(); sub != nil {
+		var statementOwner *BindContext
+		if ctx := scope.updateCtx; ctx != nil {
+			required, err := builder.subqueryInvocationRequired(scope.outerID, sub, ctx, false, guarded)
+			if err != nil {
+				return nil, err
+			}
+			if required {
+				// A pre-existing invocation cannot capture an outer CTE.
+				// Scope is passed by value so sibling readers keep their owner.
+				scope.updateCtx = nil
+			} else {
+				statementOwner = ctx.queryBlockOwner
+			}
+		}
 		if sub.Child != nil {
-			sub.Child, err = builder.bindGuardedSubqueries(sub.Child, guarded, memo)
+			sub.Child, err = builder.bindGuardedSubqueries(sub.Child, guarded, scope)
 			if err != nil {
 				return nil, err
 			}
 		}
 		if guarded {
-			bound, err = builder.bindDependentSubquery(sub)
-			if err == nil && memo != nil {
+			bound, err = builder.bindDependentSubquery(sub, statementOwner)
+			if err == nil && scope.memo != nil {
 				bound.PreparedNumeric = copyPreparedNumericMetadata(e.PreparedNumeric)
 			}
 			return bound, err
@@ -1127,7 +1159,7 @@ func (builder *QueryBuilder) bindGuardedSubqueries(e *plan.Expr, guarded bool, m
 	if f := e.GetF(); f != nil {
 		for i, arg := range f.Args {
 			childGuarded := guarded || i > 0 && conditionallyEvaluatesScalarArgument(f.Func)
-			next, err := builder.bindGuardedSubqueries(arg, childGuarded, memo)
+			next, err := builder.bindGuardedSubqueries(arg, childGuarded, scope)
 			if err != nil {
 				return nil, err
 			}
@@ -1136,7 +1168,7 @@ func (builder *QueryBuilder) bindGuardedSubqueries(e *plan.Expr, guarded bool, m
 	}
 	if list := e.GetList(); list != nil {
 		for i, arg := range list.List {
-			next, err := builder.bindGuardedSubqueries(arg, guarded, memo)
+			next, err := builder.bindGuardedSubqueries(arg, guarded, scope)
 			i
```

**File**: `pkg/sql/plan/correlation_prepare.go` (modified, +18/-1)
```diff
@@ -95,7 +95,24 @@ func refreshPreparedCorrelationExpr(
 		if err != nil {
 			return false, err
 		}
-		changed = changed || updated
+		if updated {
+			// Rebinding can propagate the winning COLLATE priority to a
+			// same-charset operand. Tuple slots keep their producer's
+			// provenance. Real charset conversions remain on the casts.
+			if err := plan.VisitExprTree(call.Comparison, func(e *plan.Expr) error {
+				if col := e.GetCol(); col != nil {
+					if typ, ok := resolve(col, e.Typ); ok {
+						e.Typ.CollationCoercibility = typ.CollationCoercibility
+						e.Typ.CollationCoercibilitySet = typ.CollationCoercibilitySet
+						e.Typ.CollationMergeConflict = typ.CollationMergeConflict
+					}
+				}
+				return nil
+			}); err != nil {
+				return false, err
+			}
+			changed = true
+		}
 	} else if call.Reducer == plan.SubqueryRef_SCALAR {
 		if len(program.OutputTypes) != 1 {
 			return false, moerr.NewInternalError(ctx, "invalid prepared scalar outputs")
```

**File**: `pkg/sql/plan/cte_identity.go` (modified, +5/-4)
```diff
@@ -261,10 +261,10 @@ func (cte *CTERef) declaredIn(owner *BindContext) bool {
 // publication; invocation-local or captured sources are not eligible.
 func (builder *QueryBuilder) admitStatementSharedCTE(root int32, statementOwner *BindContext) bool {
 	pending := make(map[int32]bool)
-	// The outermost publication must be declared by the MERGE statement.
+	// The outermost publication must be declared by the DML statement.
 	// A nested producer may be declared inside the body of a publication
 	// already reached by this closure: that body runs once in region zero.
-	// Do not generalize this to an arbitrary descendant of the MERGE block,
+	// Do not generalize this to an arbitrary descendant of the DML block,
 	// or to a declaration inside a private recursive member.
 	bodyOwners := make(map[*BindContext]bool)
 	owned := func(declaration *BindContext) bool {
@@ -362,7 +362,7 @@ func (builder *QueryBuilder) validateCTEInvocation(root int32, statementOwner *B
 		if bound := builder.semanticCTESinks[id]; bound != nil && bound.evaluation.valueUnstable {
 			ref := bound.ref
 			if !ref.declaredIn(owner) {
-				// A guarded MERGE clause may read a nonrecursive CTE owned
+				// A guarded DML expression may read a nonrecursive CTE owned
 				// by the statement itself. Keep its once-run producer in
 				// region zero; dependent calls read independent cursors on
 				// that producer instead of rebinding or re-evaluating it.
@@ -385,7 +385,8 @@ func (builder *QueryBuilder) validateCTEInvocation(root int32, statementOwner *B
 					}
 				}
 				if declaredRound != round {
-					if statementOwner != nil && declaredRound == nil && builder.admitInvocationSharedCTE(id, owner) {
+					if statementOwner != nil && declaredRound == nil && builder.qry.StmtType == planpb.Query_MERGE &&
+						builder.admitInvocationSharedCTE(id, owner) {
 						return nil
 					}
 					return moerr.NewNYI(builder.GetContext(), "shared CTE capture across recursive rounds")
```

**File**: `pkg/sql/plan/flatten_subquery.go` (modified, +47/-17)
```diff
@@ -599,6 +599,28 @@ func (builder *QueryBuilder) inlineDeepTablelessScalar(sub *plan.SubqueryRef) *p
 	return value
 }
 
+// Check the ordinary lowering rules before a DML guard defers the call.
+// The same rules apply to a nested subquery in the comparison operand.
+func (builder *QueryBuilder) subqueryInvocationRequired(
+	nodeID int32, subquery *plan.SubqueryRef, ctx *BindContext, nullResultRejected, guarded bool,
+) (bool, error) {
+	// Preserve the deep-correlation proof. Check other aggregate crossings
+	// on the original relation before pull-up can change its groups.
+	dependent := builder.subqueryNeedsDependent(subquery)
+	if dependent {
+		dependent = !builder.legacyDeepScalarAggregateSafe(subquery, nullResultRejected)
+	} else {
+		dependent = builder.existentialAggregateNeedsDependent(subquery) ||
+			builder.rangeScalarNeedsDependent(nodeID, subquery, ctx, guarded) ||
+			builder.prepareCorrelatedAggregate(nodeID, subquery, ctx, guarded)
+	}
+	if !dependent && (ctx == nil || !ctx.icebergMergeClauseActive) &&
+		subquery.Typ != plan.SubqueryRef_SCALAR && subquery.Child != nil && hasSubquery(subquery.Child) {
+		return false, moerr.NewNotSupported(builder.GetContext(), "a quantified subquery's left operand can't contain subquery")
+	}
+	return dependent, nil
+}
+
 func (builder *QueryBuilder) flattenSubqueryWithConsumer(
 	nodeID int32, subquery *plan.SubqueryRef, ctx *BindContext,
 	nullResultRejected bool, consumer existentialConsumer, guarded bool,
@@ -618,18 +640,24 @@ func (builder *QueryBuilder) flattenSubqueryWithConsumer(
 	if id, expr, handled, err := builder.tryDeepExistential(nodeID, subquery, ctx, consumer); handled {
 		return id, expr, err
 	}
-	// Preserve the deep-correlation proof. Check other aggregate crossings
-	// on the original relation before pull-up can change its groups.
-	dependent := builder.subqueryNeedsDependent(subquery)
-	if dependent {
-		dependent = !builder.legacyDeepScalarAggregateSafe(subquery, nullResultRejected)
-	} else {
-		dependent = builder.existentialAggregateNeedsDependent(subquery) ||
-			builder.rangeScalarNeedsDependent(nodeID, subquery, ctx, guarded) ||
-			builder.prepareCorrelatedAggregate(nodeID, subquery, ctx, guarded)
+	dependent, bindErr := builder.subqueryInvocationRequired(nodeID, subquery, ctx, nullResultRejected, guarded)
+	if bindErr != nil {
+		return 0, nil, bindErr
+	}
+	var updateSelector *plan.Expr
+	var statementOwner *BindContext
+	if !dependent && ctx != nil && ctx.joinedUpdate != nil && ctx.joinedUpdate.current != nil {
+		dependent, updateSelector = builder.joinedUpdateSubquery(ctx.joinedUpdate.current, subquery, guarded)
+		if dependent {
+			// Deferring a SET reader must not move its statement's CTE
+			// producer into the invocation. validateCTEInvocation proves
+			// ownership of the entire publication before sharing it.
+			statementOwner = ctx.queryBlockOwner
+		}
 	}
 	if mergeClause {
 		dependent = true
+		statementOwner = ctx.queryBlockOwner
 	}
 	rootZeroDependent := builder.scalarRootZeroNeedsDependent(subquery)
 	if rootZeroDependent {
@@ -655,16 +683,18 @@ func (builder *QueryBuilder) flattenSubqueryWithConsumer(
 		if subquery.Child != nil && hasSubquery(subquery.Child) {
 			// The left operand has the same demand as the comparison. Hoisting
 			// it into a JOIN would evaluate even an unselected CASE branch.
+			// IFNULL tests and returns copies of the same source. Bind it
+			// once across the operand, including nested tuples and functions.
+			scope := guardedSubqueryScope{memo: make(map[int32]*plan.Expr)}
+			if statementOwner != nil && !mergeClause {
+				scope.updateCtx, scope.outerID = ctx, nodeID
+			}
 			var err error
-			subquery.Child, err = builder.bindDependentJoinCondition(subquery.Child)
+			subquery.Child, err = builder.bindGuardedSubqueries(subquery.Child, true, scope)
 			if err != nil {
 				return 0, nil, err
 			}
 		}
-		var statementOwner *BindContext
-		if mergeClause {
-			statementOwner = ctx.queryBlockOwner
-		}
 		var domain *localCTEDomain
 		if !mergeClause && !rootZeroDependent {
 			domain = builder.rankingDomain(nodeID, subquery, ctx)
@@ -685,9 +715,6 @@ func (builder *QueryBuilder) flattenSubqueryWithConsumer(
 		return nodeID, bound, err
 	}
 	if subquery.Child != nil && hasSubquery(subquery.Child) {
-		if subquery.Typ != plan.SubqueryRef_SCALAR {
-			return 0, nil, moerr.NewNotSupported(builder.GetContext(), "a quantified subquery's left operand can't contain subquery")
-		}
 		var err error
 		nodeID, subquery.Child, err = builder.flattenSubqueriesWithContext(nodeID, subquery.Child, ctx, false)
 		if err != nil {
@@ -1067,6 +1094,9 @@ func (builder *QueryBuilder) flattenSubqueryWithConsumer(
 				"correlated aggregate row result cannot be safely decorrelated")
 		}
 
+		if updateSelector != nil && joinType == plan.Node_SINGLE {
+			joinPreds = append(joinPreds, DeepCopyExpr(updateSelector))
+		}
 		nodeID = builder.appendNode(&plan.Node{
 			NodeType: plan.Node_JOIN,
```

---

### Incident Patch 2: `f19c96e3` (2026-12-29)
**Commit Message**: fix(sql): match Unicode letters and decimal digits in POSIX regexp classes (#35190)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Fixes #33214

## What this PR does / why we need it:

Text POSIX `[:alpha:]` and `[:digit:]` now match Unicode Alphabetic and
Decimal_Number across subject lengths. Binary matching keeps its byte
semantics. Ordinary patterns share a cached RE2 matcher. The original
pattern determines multiline behavior. The compatibility engine keeps
its existing subject and evaluation limits.

A failed complemented member no longer rejects the rest of a union. The
case-insensitive path folds Unicode binary properties before
complementing them. Literal hyphens next to expanded sets stay literal
and malformed ranges still fail. For Lu, Ll and Lt, the matcher tests
the original rune against the requested category plus its simple-fold
equivalents before applying negation. For example, ℂ matches the
complement of Ll, A matches the complement of Lt, and ǆ folds to a
titlecase letter. Named captures containing Other_Lowercase and
Other_Uppe

**File**: `pkg/sql/plan/function/func_builtin_regexp.go` (modified, +18/-7)
```diff
@@ -2326,13 +2326,19 @@ func buildRE2MatcherForKey(key regexpCacheKey, expand bool) (*regexp.Regexp, *sy
 		expanded = rewritten != pattern
 		pattern = rewritten
 	}
-	expression := regexpPatternWithPureMatchTypeRE2(pattern, key.matchType)
+	// Keep the original, flag-bearing expression for multiline classification.
+	// Only the consuming classes in the compiled expression are expanded.
+	source := regexpPatternWithPureMatchTypeRE2(pattern, key.matchType)
+	var expression string
+	var unicodePOSIX bool
+	var err error
 	if key.binary {
-		var err error
-		expression, err = encodeBinaryRegexpPattern(expression, key.binaryCaseFold)
-		if err != nil {
-			return nil, nil, expanded, err
-		}
+		expression, err = encodeBinaryRegexpPattern(source, key.binaryCaseFold)
+	} else {
+		expression, unicodePOSIX, err = translateUnicodePOSIX(source)
+	}
+	if err != nil {
+		return nil, nil, expanded, err
 	}
 	lineMode := regexp.UnixLines
 	if regexpMatchTypeWideMultiline(key.matchType) {
@@ -2344,7 +2350,12 @@ func buildRE2MatcherForKey(key regexpCacheKey, expand bool) (*regexp.Regexp, *sy
 			}
 		}
 	}
-	reg, err := regexp.CompileWithLineMode(expression, lineMode)
+	var reg *regexp.Regexp
+	if unicodePOSIX {
+		reg, err = regexp.CompileUnicodePOSIX(expression, source, lineMode)
+	} else {
+		reg, err = regexp.CompileWithLineMode(expression, lineMode)
+	}
 	if err != nil {
 		return nil, nil, expanded, err
 	}
```

**File**: `pkg/sql/plan/function/internal/regexp/backtrack.go` (modified, +1/-1)
```diff
@@ -310,7 +310,7 @@ func (re *Regexp) tryBacktrack(b *bitState, i input, pc uint32, pos int) bool {
 
 		case syntax.InstEmptyWidth:
 			flag := i.context(pos)
-			if !flag.match(syntax.EmptyOp(inst.Arg), re.lineMode) {
+			if !flag.match(syntax.EmptyOp(inst.Arg), re.lineMode, re.unicodeWordBoundary) {
 				continue
 			}
 			pc = inst.Out
```

**File**: `pkg/sql/plan/function/internal/regexp/exec.go` (modified, +9/-5)
```diff
@@ -132,7 +132,7 @@ func crlfBetween(f lazyFlag) bool {
 	return rune(f>>32) == '\r' && rune(f) == '\n'
 }
 
-func (f lazyFlag) match(op syntax.EmptyOp, mode LineMode) bool {
+func (f lazyFlag) match(op syntax.EmptyOp, mode LineMode, unicodeWordBoundary bool) bool {
 	if mode != UnixLines && op&(syntax.EmptyBeginLine|syntax.EmptyEndLine) != 0 {
 		r1, r2 := rune(f>>32), rune(f)
 		if op&syntax.EmptyBeginLine != 0 {
@@ -183,7 +183,11 @@ func (f lazyFlag) match(op syntax.EmptyOp, mode LineMode) bool {
 	if op == 0 {
 		return true
 	}
-	if syntax.IsWordChar(r1) != syntax.IsWordChar(r2) {
+	wordBefore, wordAfter := syntax.IsWordChar(r1), syntax.IsWordChar(r2)
+	if unicodeWordBoundary {
+		wordBefore, wordAfter = isUnicodeWordChar(r1), isUnicodeWordChar(r2)
+	}
+	if wordBefore != wordAfter {
 		op &^= syntax.EmptyWordBoundary
 	} else {
 		op &^= syntax.EmptyNoWordBoundary
@@ -367,7 +371,7 @@ Again:
 		pc = i.Arg
 		goto Again
 	case syntax.InstEmptyWidth:
-		if cond.match(syntax.EmptyOp(i.Arg), m.re.lineMode) {
+		if cond.match(syntax.EmptyOp(i.Arg), m.re.lineMode, m.re.unicodeWordBoundary) {
 			pc = i.Out
 			goto Again
 		}
@@ -455,7 +459,7 @@ func (re *Regexp) doOnePass(ir io.RuneReader, ib []byte, is string, pos, ncap in
 	pc := re.onepass.Start
 	inst := &re.onepass.Inst[pc]
 	// If there is a simple literal prefix, skip over it.
-	if pos == 0 && flag.match(syntax.EmptyOp(inst.Arg), re.lineMode) &&
+	if pos == 0 && flag.match(syntax.EmptyOp(inst.Arg), re.lineMode, re.unicodeWordBoundary) &&
 		len(re.prefix) > 0 && i.canCheckPrefix() {
 		// Match requires literal prefix; fast search for it.
 		if !i.hasPrefix(re) {
@@ -503,7 +507,7 @@ func (re *Regexp) doOnePass(ir io.RuneReader, ib []byte, is string, pos, ncap in
 		case syntax.InstNop:
 			continue
 		case syntax.InstEmptyWidth:
-			if !flag.match(syntax.EmptyOp(inst.Arg), re.lineMode) {
+			if !flag.match(syntax.EmptyOp(inst.Arg), re.lineMode, re.unicodeWordBoundary) {
 				goto Return
 			}
 			continue
```

**File**: `pkg/sql/plan/function/internal/regexp/lines.go` (modified, +6/-2)
```diff
@@ -49,11 +49,15 @@ func CompileWithLineMode(expr string, mode LineMode) (*Regexp, error) {
 	if err != nil {
 		return nil, err
 	}
+	re.setLineMode(expr, mode)
+	return re, nil
+}
+
+func (re *Regexp) setLineMode(source string, mode LineMode) {
 	re.lineMode = mode
 	if mode != UnixLines {
-		re.lineMask = regexpclass.Classify(expr, regexpclass.DialectRE2).SuppressCRLFInterior()
+		re.lineMask = regexpclass.Classify(source, regexpclass.DialectRE2).SuppressCRLFInterior()
 	}
-	return re, nil
 }
 
 // FindStringIndexAt searches from a byte offset without slicing away context.
```

**File**: `pkg/sql/plan/function/internal/regexp/regexp.go` (modified, +18/-17)
```diff
@@ -77,23 +77,24 @@ import (
 // A Regexp is safe for concurrent use by multiple goroutines,
 // except for configuration methods, such as [Regexp.Longest].
 type Regexp struct {
-	lineMode       LineMode     // immutable MatrixOne line-assertion policy
-	lineMask       bool         // suppress match starts at a CRLF interior (line-anchored, non-exempt)
-	expr           string       // as passed to Compile
-	prog           *syntax.Prog // compiled program
-	onepass        *onePassProg // onepass program or nil
-	numSubexp      int
-	maxBitStateLen int
-	subexpNames    []string
-	prefix         string         // required prefix in unanchored matches
-	prefixBytes    []byte         // prefix, as a []byte
-	prefixRune     rune           // first rune in prefix
-	prefixEnd      uint32         // pc for last rune in prefix
-	mpool          int            // pool for machines
-	matchcap       int            // size of recorded match lengths
-	prefixComplete bool           // prefix is the entire regexp
-	cond           syntax.EmptyOp // empty-width conditions required at start of match
-	minInputLen    int            // minimum length of the input in bytes
+	lineMode            LineMode     // immutable MatrixOne line-assertion policy
+	lineMask            bool         // suppress match starts at a CRLF interior (line-anchored, non-exempt)
+	unicodeWordBoundary bool         // use the compatibility engine's Unicode word classification
+	expr                string       // as passed to Compile
+	prog                *syntax.Prog // compiled program
+	onepass             *onePassProg // onepass program or nil
+	numSubexp           int
+	maxBitStateLen      int
+	subexpNames         []string
+	prefix              string         // required prefix in unanchored matches
+	prefixBytes         []byte         // prefix, as a []byte
+	prefixRune          rune           // first rune in prefix
+	prefixEnd           uint32         // pc for last rune in prefix
+	mpool               int            // pool for machines
+	matchcap            int            // size of recorded match lengths
+	prefixComplete      bool           // prefix is the entire regexp
+	cond                syntax.EmptyOp // empty-width conditions required at start of match
+	minInputLen         int            // minimum length of the input in bytes
 
 	// This field can be modified by the Longest method,
 	// but it is otherwise read-only.
```

**File**: `pkg/sql/plan/function/internal/regexp/word_boundary.go` (added, +36/-0)
```diff
@@ -0,0 +1,36 @@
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
+package regexp
+
+import "unicode"
+
+// CompileUnicodePOSIX matches expanded classes with Unicode word boundaries.
+// Class expansion can change which alternatives appear empty. Derive the
+// CRLF start policy from the original SQL pattern, as regexp2 does.
+func CompileUnicodePOSIX(expr, source string, mode LineMode) (*Regexp, error) {
+	re, err := Compile(expr)
+	if err != nil {
+		return nil, err
+	}
+	re.setLineMode(source, mode)
+	re.unicodeWordBoundary = true
+	return re, nil
+}
+
+// isUnicodeWordChar mirrors regexp2's UTS#18 simple-word classification.
+func isUnicodeWordChar(r rune) bool {
+	return unicode.In(r,
+		unicode.L, unicode.Mn, unicode.Nd, unicode.Pc) || r == '\u200C' || r == '\u200D'
+}
```

**File**: `pkg/sql/plan/function/internal/regexp/word_boundary_test.go` (added, +79/-0)
```diff
@@ -0,0 +1,79 @@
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
+package regexp
+
+import (
+	"strings"
+	"testing"
+)
+
+func TestUnicodeWordBoundaryAllExecutors(t *testing.T) {
+	for _, tc := range []struct {
+		name    string
+		pattern string
+		prefix  string
+	}{
+		{name: "onepass", pattern: `\A(?:é|A| )\b1\z`},
+		{name: "bitstate", pattern: `(a|ab)*\b1$`},
+		{name: "nfa", pattern: `(a|ab)*\b1$`, prefix: strings.Repeat("x", 1<<18)},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			unicodeRE, err := CompileUnicodePOSIX(tc.pattern, tc.pattern, UnixLines)
+			if err != nil {
+				t.Fatal(err)
+			}
+			asciiRE, err := CompileWithLineMode(tc.pattern, UnixLines)
+			if err != nil {
+				t.Fatal(err)
+			}
+
+			switch tc.name {
+			case "onepass":
+				if unicodeRE.onepass == nil {
+					t.Fatal("did not select one-pass executor")
+				}
+			case "bitstate":
+				if unicodeRE.onepass != nil || len(tc.prefix) >= unicodeRE.maxBitStateLen {
+					t.Fatal("did not select bit-state executor")
+				}
+			case "nfa":
+				if unicodeRE.onepass != nil || len(tc.prefix) < unicodeRE.maxBitStateLen {
+					t.Fatal("did not select NFA executor")
+				}
+			}
+
+			for _, suffix := range []struct {
+				name        string
+				value       string
+				wantASCII   bool
+				wantUnicode bool
+			}{
+				{name: "unicode_letter_digit", value: "é1", wantASCII: true, wantUnicode: false},
+				{name: "ascii_letter_digit", value: "A1", wantASCII: false, wantUnicode: false},
+				{name: "ascii_space_digit", value: " 1", wantASCII: true, wantUnicode: true},
+			} {
+				t.Run(suffix.name, func(t *testing.T) {
+					subject := tc.prefix + suffix.value
+					if got := unicodeRE.MatchString(subject); got != suffix.wantUnicode {
+						t.Fatalf("Unicode boundary got %v, want %v", got, suffix.wantUnicode)
+					}
+					if got := asciiRE.MatchString(subject); got != suffix.wantASCII {
+						t.Fatalf("default ASCII boundary got %v, want %v", got, suffix.wantASCII)
+					}
+				})
+			}
+		})
+	}
+}
```

**File**: `pkg/sql/plan/function/internal/regexp2/regexp_re2_test.go` (modified, +84/-0)
```diff
@@ -99,6 +99,66 @@ func TestRE2NamedAscii_Concat(t *testing.T) {
 	}
 }
 
+func TestRE2FoldedPropertyComplement(t *testing.T) {
+	for _, property := range []string{"Lu", "Ll", "Lt"} {
+		for _, tc := range []struct {
+			subject string
+			want    bool
+		}{
+			{subject: "A", want: property == "Lt"},
+			{subject: "a", want: property == "Lt"},
+			{subject: "ℂ", want: property != "Lu"},
+			{subject: "İ", want: property != "Lu"},
+			{subject: "ı", want: property != "Ll"},
+			{subject: "Ǆ", want: false},
+			{subject: "ǅ", want: false},
+			{subject: "ǆ", want: false},
+			{subject: "1", want: true},
+			{subject: "!", want: true},
+		} {
+			t.Run(property+"/"+tc.subject, func(t *testing.T) {
+				r := MustCompile(`(?i)^[\P{`+property+`}]$`, RE2)
+				got, err := r.MatchString(tc.subject)
+				if err != nil {
+					t.Fatal(err)
+				}
+				if got != tc.want {
+					t.Fatalf("MatchString(%q) = %v, want %v", tc.subject, got, tc.want)
+				}
+			})
+		}
+	}
+	for _, tc := range []struct {
+		name, pattern, subject string
+		want                   bool
+	}{
+		{name: "standalone_upper_A", pattern: `(?i)^\P{Lu}$`, subject: "A", want: false},
+		{name: "standalone_upper_a", pattern: `(?i)^\P{Lu}$`, subject: "a", want: false},
+		{name: "standalone_sensitive_A", pattern: `^\P{Lu}$`, subject: "A", want: false},
+		{name: "standalone_sensitive_a", pattern: `^\P{Lu}$`, subject: "a", want: true},
+		{name: "union_A", pattern: `(?i)^[\P{Lu}[:digit:]]$`, subject: "A", want: false},
+		{name: "union_reversed_A", pattern: `(?i)^[[:digit:]\P{Lu}]$`, subject: "A", want: false},
+		{name: "union_number", pattern: `(?i)^[\P{Lu}[:digit:]]$`, subject: "1", want: true},
+		{name: "outer_negation_A", pattern: `(?i)^[^\P{Lu}\P{Ll}]$`, subject: "A", want: true},
+		{name: "outer_negation_number", pattern: `(?i)^[^\P{Lu}\P{Ll}]$`, subject: "1", want: false},
+		{name: "subtraction_A", pattern: `(?i)^[\P{Lu}-[1]]$`, subject: "A", want: false},
+		{name: "subtraction_removed", pattern: `(?i)^[\P{Lu}-[1]]$`, subject: "1", want: false},
+		{name: "subtraction_other_number", pattern: `(?i)^[\P{Lu}-[2]]$`, subject: "2", want: false},
+		{name: "subtraction_surviving_one", pattern: `(?i)^[\P{Lu}-[2]]$`, subject: "1", want: true},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			r := MustCompile(tc.pattern, RE2)
+			got, err := r.MatchString(tc.subject)
+			if err != nil {
+				t.Fatal(err)
+			}
+			if got != tc.want {
+				t.Fatalf("MatchString(%q) = %v, want %v", tc.subject, got, tc.want)
+			}
+		})
+	}
+}
+
 func TestRE2Dollar_Singleline(t *testing.T) {
 	// PCRE allows for \n after the $ and RE2 doesn't
 	r := MustCompile(`^ac$\n`, RE2)
@@ -221,3 +281,27 @@ func TestRE2EndZ_Singleline(t *testing.T) {
 		t.Fatal("Expected no match")
 	}
 }*/
+
+func TestRE2FoldedPropertyIdentity(t *testing.T) {
+	for _, tc := range []struct {
+		pattern, subject string
+		want             bool
+	}{
+		{`(?i)\p{Ll}`, "ℂ", false},
+		{`(?i)\p{Lu}`, "ℂ", true},
+		{`(?i)\p{Lt}`, "A", false},
+		{`(?i)\p{Lt}`, "ǆ", true},
+		{`(?i)\P{Ll}`, "İ", true},
+		{`(?i)^[\P{Ll}[:digit:]]+$`, "ℂİ1", true},
+		{`(?i)^[[:digit:]\P{Ll}]+?$`, "ℂİ1", true},
+		{`(?i)^[\P{Ll}]{2}$`, "ℂİ", true},
+		{`(?i)^[^\P{Ll}]$`, "ℂ", false},
+		{`(?i)^[\P{Lt}\p{Ll}]$`, "Ǆ", true},
+		{`(?i)^[\P{Lt}-[a]]$`, "A", false},
+	} {
+		re := MustCompile(tc.pattern, RE2)
+		if got, err := re.MatchString(tc.subject); err != nil || got != tc.want {
+			t.Errorf("%s on %q returned %v, %v; want %v", tc.pattern, tc.subject, got, err, tc.want)
+		}
+	}
+}
```

---

### Incident Patch 3: `9fe0c97d` (2026-12-29)
**Commit Message**: fix(compile): report rows copied by ALTER TABLE COPY (#36855)

## What type of PR is this?
- [x] BUG
- [x] Test and CI

## Which issue(s) this PR fixes
Refs #32884. Companion 4.2-dev PR: #36840.

## What this PR does / why we need it

The internal INSERT ... SELECT into the COPY replacement correctly
counted copied base rows, but the outer ALTER discarded that count. OK
packet and ROW_COUNT() returned zero even after physically copying rows.

Retain the existing executor Result.AffectedRows, overwriting (not
adding) the count if main's private replica must be prepared again.
Publish the final generation's count only at successful statement
completion after the existing cleanup checks. No extra COUNT scan, no
accounting of index, allocator or catalog statements, and no protocol or
algorithm-selection change. Actual INPLACE/INSTANT remains zero
(consistent with the [MySQL executed-algorithm
distinction](https://dev.mysql.com/doc/refman/8.0/en/innodb-online-ddl-performance.html)).

## Validation

Exact main base `6603799877356b85dd37fb0753bbc4d91b101e13`, isolated
Linux/amd64, Go 1.27.1, repository-supported ARCHSIMD=0 build; native
dependencies built from repository sources. Candidat

**File**: `pkg/sql/compile/alter.go` (modified, +30/-6)
```diff
@@ -945,9 +945,11 @@ func convertDBEOBToNoSuchTable(ctx context.Context, e error, dbName, tblName str
 }
 
 type alterAutoIncrementResetCleanup struct {
-	c        *Compile
-	tableIDs []uint64
-	tracked  map[uint64]struct{}
+	c             *Compile
+	tableIDs      []uint64
+	tracked       map[uint64]struct{}
+	copyRows      uint64
+	copyCompleted bool
 }
 
 func newAlterAutoIncrementResetCleanup(c *Compile) *alterAutoIncrementResetCleanup {
@@ -985,7 +987,16 @@ func (cleanup *alterAutoIncrementResetCleanup) finish(statementErr *error) {
 	if *statementErr == nil && cleanup.c.proc.Ctx != nil {
 		*statementErr = cleanup.c.proc.Ctx.Err()
 	}
-	if *statementErr == nil || len(cleanup.tableIDs) == 0 {
+	if *statementErr == nil {
+		// Only a fully successful COPY reports the base rows of the final
+		// replacement generation. Catalog, index and allocator writes do not
+		// contribute to the user-visible count.
+		if cleanup.copyCompleted {
+			cleanup.c.setAffectedRows(cleanup.copyRows)
+		}
+		return
+	}
+	if len(cleanup.tableIDs) == 0 {
 		return
 	}
 
@@ -1818,6 +1829,7 @@ func (s *Scope) alterTableCopy(c *Compile, cleanup *alterAutoIncrementResetClean
 	var newRel engine.Relation
 	var population *internalSequenceState
 	var copyReadTS types.TS
+	var copiedRows uint64
 	copyTblName := qry.CopyTableDef.Name
 	replicaCreated := false
 	// Both generations use the same preparation, including index seeds and
@@ -1938,7 +1950,7 @@ func (s *Scope) alterTableCopy(c *Compile, cleanup *alterAutoIncrementResetClean
 		// new statement. Capture its snapshot before preparing each generation.
 		insertTmpDataSQL, readTS := alterCopySourceRead(qry.InsertTmpDataSql, lineagePlan, lineageTxnOp.SnapshotTS())
 		copyReadTS = readTS
-		err = func() error {
+		copiedRows, err = func() (uint64, error) {
 			restoreCtx := c.proc.Ctx
 			if restoreCtx == nil {
 				restoreCtx = c.proc.GetTopContext()
@@ -1953,7 +1965,15 @@ func (s *Scope) alterTableCopy(c *Compile, cleanup *alterAutoIncrementResetClean
 			population = newPopulationSequenceState(c.proc)
 			c.proc.Ctx = context.WithValue(ctx, internalSequenceStateKey{}, population)
 			defer func() { c.proc.Ctx = restoreCtx }()
-			return c.runSqlWithOptions(insertTmpDataSQL, opt)
+			if insertTmpDataSQL == "" {
+				return 0, nil
+			}
+			res, err := c.runSqlWithResultAndOptions(insertTmpDataSQL, NoAccountId, opt)
+			if err != nil {
+				return 0, err
+			}
+			defer res.Close()
+			return res.AffectedRows, nil
 		}()
 		if err != nil {
 			c.proc.Error(c.proc.Ctx, "insert data to copy table for alter table",
@@ -2658,6 +2678,10 @@ func (s *Scope) alterTableCopy(c *Compile, cleanup *alterAutoIncrementResetClean
 			zap.Error(err))
 		return err
 	}
+	// prepareReplica can run again after retiring an obsolete generation.
+	// copiedRows is overwritten on each successful preparation, not summed.
+	cleanup.copyRows = copiedRows
+	cleanup.copyCompleted = true
 	return nil
 }
 
```

**File**: `pkg/sql/compile/alter_test.go` (modified, +45/-6)
```diff
@@ -2498,6 +2498,40 @@ func TestCheckAlterCopyForeignKeyUsesLiveChildMetadataWithoutGeneratedColumns(t
 	require.ErrorContains(t, err, "db.child")
 }
 
+func TestAlterCopyResultPublication(t *testing.T) {
+	for _, rows := range []uint64{0, 1, 17, 8192, 1 << 32} {
+		for _, mode := range []string{"complete", "incomplete", "failure", "canceled"} {
+			t.Run(fmt.Sprintf("%s/%d", mode, rows), func(t *testing.T) {
+				proc := testutil.NewProcess(t)
+				c := NewCompile("test", "test", "alter table t", "", "", nil, proc, nil, false, nil, time.Now())
+				defer c.Release()
+				cleanup := newAlterAutoIncrementResetCleanup(c)
+				cleanup.copyRows = rows
+				cleanup.copyCompleted = mode != "incomplete"
+				var err error
+				if mode == "failure" {
+					err = errors.New("alter failed after copying rows")
+				}
+				if mode == "canceled" {
+					ctx, cancel := context.WithCancel(context.Background())
+					cancel()
+					proc.Ctx = ctx
+				}
+				cleanup.finish(&err)
+				if mode == "complete" {
+					require.NoError(t, err)
+					require.Equal(t, rows, c.getAffectedRows())
+				} else {
+					require.Zero(t, c.getAffectedRows())
+				}
+				if mode == "canceled" {
+					require.ErrorIs(t, err, context.Canceled)
+				}
+			})
+		}
+	}
+}
+
 func TestAlterCopyAutoIncrementCleanupDiscardsTrackedReset(t *testing.T) {
 	ctrl := gomock.NewController(t)
 	proc := testutil.NewProcess(t)
@@ -2702,6 +2736,7 @@ type alterCopyInsertSpyExecutor struct {
 	createErr       error
 	insertSQL       string
 	insertErr       error
+	insertResult    executor.Result
 	insertCtx       context.Context
 	insertOption    executor.StatementOption
 	results         map[string]executor.Result
@@ -3393,7 +3428,7 @@ func (e *alterCopyInsertSpyExecutor) Exec(
 	if sql == e.insertSQL {
 		e.insertCtx = ctx
 		e.insertOption = opts.StatementOption()
-		return executor.Result{}, e.insertErr
+		return e.insertResult, e.insertErr
 	}
 	if e.errs != nil {
 		if err, ok := e.errs[sql]; ok {
@@ -3996,7 +4031,8 @@ func TestAlterCopyFailsAfterPhysicalWorkWithoutReleasingGate(t *testing.T) {
 			ctrl := gomock.NewController(t)
 			defer ctrl.Finish()
 			exec := &alterCopyInsertSpyExecutor{
-				insertSQL: "insert into dept_copy select * from dept",
+				insertSQL:    "insert into dept_copy select * from dept",
+				insertResult: executor.Result{AffectedRows: 17},
 				errs: map[string]error{
 					databranchutils.LineageOwnerLifecyclePessimisticLockSQL(): tc.gateErr,
 				},
@@ -4012,6 +4048,7 @@ func TestAlterCopyFailsAfterPhysicalWorkWithoutReleasingGate(t *testing.T) {
 
 			err := scope.AlterTableCopy(c)
 			require.ErrorContains(t, err, tc.wantErr.Error())
+			require.Zero(t, c.getAffectedRows(), "failed publication must not publish the copy count")
 			insertIndex := slices.Index(exec.executedSQLs, exec.insertSQL)
 			gateIndex := slices.Index(
 				exec.executedSQLs, databranchutils.LineageOwnerLifecyclePessimisticLockSQL(),
@@ -4763,10 +4800,11 @@ func TestScopeAlterTableCopyInsertTmpDataPipelineFlush(t *testing.T) {
 			eng.EXPECT().Database(gomock.Any(), "test", gomock.Any()).Return(mockDb, nil).AnyTimes()
 
 			spyExec := &alterCopyInsertSpyExecutor{
-				createSQL: alterTable.CreateTmpTableSql,
-				createErr: tc.createErr,
-				insertSQL: alterTable.InsertTmpDataSql,
-				insertErr: insertErr,
+				createSQL:    alterTable.CreateTmpTableSql,
+				createErr:    tc.createErr,
+				insertSQL:    alterTable.InsertTmpDataSql,
+				insertErr:    insertErr,
+				insertResult: executor.Result{AffectedRows: 17},
 			}
 			rt := moruntime.DefaultRuntime()
 			priorExecutor, hadExecutor := rt.GetGlobalVariables(moruntime.InternalSQLExecutor)
@@ -4794,6 +4832,7 @@ func TestScopeAlterTableCopyInsertTmpDataPipelineFlush(t *testing.T) {
 			origCtx := proc.Ctx
 
 			err := s.AlterTableCopy(c)
+			require.Zero(t, c.getAffectedRows(), "failed copy must not publish executor count")
 			if tc.stale {
 				require.True(t, moerr.IsMoErrCode(err, moerr.ErrTxnNeedRetryWithDefChanged), "%v", err)
 				require.NotContains(t, spyExec.executedSQLs, alterTable.CreateTmpTableSql)
```

**File**: `test/distributed/cases/ddl/alter_copy_affected_rows.result` (added, +56/-0)
```diff
@@ -0,0 +1,56 @@
+drop database if exists alter_copy_affected_rows;
+create database alter_copy_affected_rows;
+use alter_copy_affected_rows;
+create table t(id int primary key, v int, d decimal(10,4), s varchar(12), key iv(v));
+alter table t algorithm=copy, modify v bigint;
+select row_count() as copied_rows;
+➤ copied_rows[-5,64,0]  𝄀
+0
+insert into t values (1,10,1.1200,'a'),(2,20,2.3400,'b'),(3,30,3.5600,'c');
+alter table t modify d decimal(8,2);
+select row_count() as copied_rows;
+➤ copied_rows[-5,64,0]  𝄀
+3
+alter table t algorithm=copy, add column x int default 9;
+select row_count() as copied_rows;
+➤ copied_rows[-5,64,0]  𝄀
+3
+select id,v,d,ascii(s) as ascii_s,x from t order by id;
+➤ id[4,32,0]  ¦  v[-5,64,0]  ¦  d[3,8,2]  ¦  ascii_s[4,32,0]  ¦  x[4,32,0]  𝄀
+1  ¦  10  ¦  1.12  ¦  97  ¦  9  𝄀
+2  ¦  20  ¦  2.34  ¦  98  ¦  9  𝄀
+3  ¦  30  ¦  3.56  ¦  99  ¦  9
+alter table t add index ix(x);
+select row_count() as copied_rows;
+➤ copied_rows[-5,64,0]  𝄀
+0
+alter table t algorithm=copy, change column s label varchar(24);
+select row_count() as copied_rows;
+➤ copied_rows[-5,64,0]  𝄀
+3
+select id,v,d,ascii(label) as ascii_label,x from t force index(iv) where v >= 20 order by id;
+➤ id[4,32,0]  ¦  v[-5,64,0]  ¦  d[3,8,2]  ¦  ascii_label[4,32,0]  ¦  x[4,32,0]  𝄀
+2  ¦  20  ¦  2.34  ¦  98  ¦  9  𝄀
+3  ¦  30  ¦  3.56  ¦  99  ¦  9
+create table dup(v int, tag varchar(12));
+insert into dup values (1,'a'),(1,'a'),(2,'b');
+alter table dup algorithm=copy, modify v bigint;
+select row_count() as copied_rows;
+➤ copied_rows[-5,64,0]  𝄀
+3
+select v,ascii(tag) as ascii_tag,count(*) as copies from dup group by v,tag order by v,tag;
+➤ v[-5,64,0]  ¦  ascii_tag[4,32,0]  ¦  copies[-5,64,0]  𝄀
+1  ¦  97  ¦  2  𝄀
+2  ¦  98  ¦  1
+create table failcopy(id int primary key,v int);
+insert into failcopy values (1,1),(2,1);
+alter table failcopy algorithm=copy, add unique key uk(v);
+Duplicate entry '1' for key 'v'
+select count(*) as retained_rows from failcopy;
+➤ retained_rows[-5,64,0]  𝄀
+2
+alter table failcopy algorithm=copy, modify v bigint;
+select row_count() as copied_rows;
+➤ copied_rows[-5,64,0]  𝄀
+2
+drop database alter_copy_affected_rows;
```

**File**: `test/distributed/cases/ddl/alter_copy_affected_rows.sql` (added, +30/-0)
```diff
@@ -0,0 +1,30 @@
+-- COPY reports only base rows copied. Metadata-only changes report zero.
+drop database if exists alter_copy_affected_rows;
+create database alter_copy_affected_rows;
+use alter_copy_affected_rows;
+create table t(id int primary key, v int, d decimal(10,4), s varchar(12), key iv(v));
+alter table t algorithm=copy, modify v bigint;
+select row_count() as copied_rows;
+insert into t values (1,10,1.1200,'a'),(2,20,2.3400,'b'),(3,30,3.5600,'c');
+alter table t modify d decimal(8,2);
+select row_count() as copied_rows;
+alter table t algorithm=copy, add column x int default 9;
+select row_count() as copied_rows;
+select id,v,d,ascii(s) as ascii_s,x from t order by id;
+alter table t add index ix(x);
+select row_count() as copied_rows;
+alter table t algorithm=copy, change column s label varchar(24);
+select row_count() as copied_rows;
+select id,v,d,ascii(label) as ascii_label,x from t force index(iv) where v >= 20 order by id;
+create table dup(v int, tag varchar(12));
+insert into dup values (1,'a'),(1,'a'),(2,'b');
+alter table dup algorithm=copy, modify v bigint;
+select row_count() as copied_rows;
+select v,ascii(tag) as ascii_tag,count(*) as copies from dup group by v,tag order by v,tag;
+create table failcopy(id int primary key,v int);
+insert into failcopy values (1,1),(2,1);
+alter table failcopy algorithm=copy, add unique key uk(v);
+select count(*) as retained_rows from failcopy;
+alter table failcopy algorithm=copy, modify v bigint;
+select row_count() as copied_rows;
+drop database alter_copy_affected_rows;
```

#### Recent Merged Pull Requests:
- **PR #36916** (2026-12-29): docs(colexec): explain how ordered scans find short groups (@zuyu)
- **PR #36915** (2026-12-29): fix(frontend): end the session's transaction after an unknown inner commit (@fengttt)
- **PR #36913** (2026-12-30): [4.2-dev] fix(frontend): eliminate false diffs for equal keyless Data Branch multisets (@gouhongshen)
- **PR #36910** (2026-12-30): fix(frontend): eliminate false diffs for equal keyless Data Branch multisets (@gouhongshen)
- **PR #36907** (2026-12-29): [4.2-dev] Recover LogService truncation from corrupt exported snapshots (@jiangxinmeng1)
- **PR #36906** (2026-12-29): docs(colexec): explain when recursive CTEs can skip repeat visits (@zuyu)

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

## X. plan): deduplicate joined UPDATE rows before evaluating assignments

**RULE**:
When implementing operations in `pkg/pb/plan/correlation.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `967af6f8`: plan): deduplicate joined UPDATE rows before evaluating assignments. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/pb/plan/correlation.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
// admitted by MERGE or UPDATE binding. The step owner remains region zero even if
	if q == nil || (q.StmtType != Query_MERGE && q.StmtType != Query_UPDATE) || q.Correlation == nil ||
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// admitted by MERGE binding. The step owner remains region zero even if
	if q == nil || q.StmtType != Query_MERGE || q.Correlation == nil ||
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `967af6f8` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
