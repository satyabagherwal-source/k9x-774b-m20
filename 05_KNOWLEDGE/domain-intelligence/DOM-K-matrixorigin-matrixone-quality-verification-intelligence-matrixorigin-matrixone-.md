# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: matrixorigin/matrixone Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin/matrixone",
  "source_url": "https://github.com/matrixorigin/matrixone",
  "source_version": "19c31296",
  "license": "Apache-2.0",
  "timestamp": "2026-12-11T21:44:41.745Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-matrixorigin-matrixone",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin/matrixone](https://github.com/matrixorigin/matrixone) (Revision: `19c31296`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-11T21:44:41.745Z`  
> **Learning ID**: `learn-github-matrixorigin-matrixone`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin/matrixone:

# Forensic Learning Record (Deep Inspection): matrixorigin/matrixone

> **Canonical Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-11T21:44:39.357Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `matrixorigin/matrixone`
- **Description**: AI-native HTAP database with Git-for-Data and built-in vector search, serving as the data and memory backbone for intelligent agents and applications.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 2071 stars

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
    return callable(getattr(result, 'keys', None)) and callable(getattr(result, 'fetchall', None))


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
- **Issue #34383** (2026-12-11): **perf(test): reduce redundant UT Racing work**
  *Symptoms*: ## Summary  - Parallelize independent UT scenarios with process-local resources. - Batch clone mutation verification while retaining ordinary and forced-index checks. - Remove unused simulations and repeated full-scan calculations in test helpers. - Initialize the default runtime before parallel test cases create processes.  ## Measured impact  Local same-environment A/B runs on Darwin/arm64 with Go 1.27.1 and `-race`:  | Test scope | Before | After | | --- | ---: | ---: | | Four `pkg/embed` clone roots | 175.049s | 168.278s | | `pkg/fileservice/s3fifo` | 14.260s | 6.371s | | `pkg/fileservice/lrucache` | 3.522s | 2.504s | | `pkg/common/collation` | 6.292s | 5.698s | | Metric retry scenarios, 3 runs | 3.788s | 2.448s | | `pkg/sql/colexec/aggexec` | 74.568s | 35.684s | | `pkg/sql/colexec/group` | 24.500s | 19.909s |  The per-run cumulative saving is about 60.2s (counting the metric improvement once). This is a sum of local package/target measurements, not a full-lane wall-time claim.  ## Full non-short validation  Tested revision: `398ea83b317e954582801038a57a3bbb5db94ddb`.  For each package below, the race command was:  ```bash .agents/skills/mo-dev/scripts/mo-cgo-test -race -count=1 -timeout=20m -json ./<package> ```  `go vet -mod=readonly ./<package>` then ran separately. Both commands exited 0 for every package:  | Package | Race exit | Vet exit | Race elapsed | | --- | ---: | ---: | ---: | | `pkg/common/collation` | 0 | 0 | 7s | | `pkg/embed` | 0 | 0 | 1223s | | `pkg/files
  **Post-Mortem & Fix Analysis**:
  > ### Qodo reviews are paused for this user.  Troubleshooting steps vary by plan [Learn more →](https://docs.qodo.ai/subscription-plans#what-you%E2%80%99ll-see-when-reviews-are-paused)   **On a Teams plan?** Reviews resume once this user has a paid seat *and* their Git account is linked in Qodo. [Link Git account →](https://docs.qodo.ai/subscription-plans#linking-a-git-account)  **Using GitHub Enterprise Server, GitLab Self-Managed, or Bitbucket Data Center?** These require an Enterprise plan - Contact us [Contact us →](https://docs.qodo.ai/qodo-support#support) 
  > This pull request is merged. <!-- mergify:queue-control-withdrawn:queue -->

- **Issue #34382** (2026-12-11): **fix(ci): roll out coverage native cache header fix**
  *Symptoms*: ## What type of PR is this?  - [ ] API-change - [x] BUG - [ ] Improvement - [ ] Documentation - [ ] Feature - [x] Test and CI - [ ] Code Refactoring  ## Which issue(s) this PR fixes:  Related to #34224  ## What this PR does / why we need it:  After #34269 removed CRoaring, the CS Coverage node cache still required `roaring.h`, so both Coverage groups fail during native preparation before tests run.  Update the Coverage selector, worker, merge and identity-contract pins together to the CI workflow revision from matrixorigin/CI#535. That workflow uses a reviewed helper snapshot that drops the obsolete header check while retaining native build and cache-integrity checks. The CI check now runs the regression from the exact pinned helper snapshot and verifies that the three helper refs agree. The MatrixOne workflows pin the merged CI revision `f24c24d`; the merged workflow in turn pins the reviewed helper snapshot `881c7b5`.  Validation: - The helper's node-cache and CGo-preparation tests passed: 14 passed, 1 Linux-only test skipped on macOS. - The new focused regression test passed in a Linux arm64 container and failed against the old helper; it covers native-cache hit/miss, required headers and old/new header sets. - All three changed MatrixOne workflows and all three changed CI workflows parsed as YAML; the full pin chain was checked. - The new CI gate passed actionlint, a real remote sparse-checkout and unittest, and consistent, mismatched, invalid, and duplicate pin cases. - 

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

### Incident Patch 1: `2bb2b16e` (2026-12-11)
**Commit Message**: fix(frontend): wait for source export cleanup on migration fallback (#34325)

## What type of PR is this?

- [x] BUG
- [ ] API-change
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Fixes #34317

## What this PR does / why we need it:

A Proxy migration RPC can time out while the source CN is still
unwinding `MigrateConnFrom`. Proxy then resumes the original backend.
Previously, an ordinary request arriving during this interval failed the
lifecycle busy guard and closed an otherwise recoverable MySQL
connection with client error 2013.

This change:

- Marks **source export** separately from other lifecycle operations,
under the same admission lock.
- Makes an ordinary request wait for source export's `endOperation`,
**not just cancellation of its RPC context**, before accessing the
session.
- Bounds the exceptional wait to 10 seconds using the routine context;
cancellation and routine close wake it promptly. The normal request path
does not allocate a timeout or wakeup callback.
- Keeps reset/import/other lifecycle conflicts and concurrent-request
admission fail-fast. It does not remove the session owne

**File**: `pkg/frontend/migrate.go` (modified, +87/-2)
```diff
@@ -18,8 +18,14 @@ import (
 	"context"
 	"sync"
 	"sync/atomic"
+	"time"
 )
 
+// A timed-out export may still be unwinding on the source CN when the Proxy
+// resumes the original connection. Bound the request's wait for that unwind;
+// an unresponsive lifecycle operation must not retain a connection forever.
+const migrationRequestWaitTimeout = 10 * time.Second
+
 // migrateController is created in Routine and used to serialize lifecycle
 // operations with routine cleanup.
 type migrateController struct {
@@ -33,8 +39,17 @@ type migrateController struct {
 	closed bool
 	// inProgress indicates if a lifecycle operation is in progress.
 	inProgress bool
+	// exportInProgress distinguishes source export from reset, import and other
+	// lifecycle operations. Only export permits an ordinary request to wait.
+	exportInProgress bool
 	// requestInProgress indicates if a SQL request owns the routine session.
 	requestInProgress bool
+	// exportRequestPending reserves one request waiting for source export
+	// cleanup. It does not grant session ownership. The timestamp is published
+	// separately so the disconnect monitor can see the waiter without taking
+	// the lifecycle lock.
+	exportRequestPending   bool
+	exportRequestStartedAt atomic.Int64
 	// resetWaiterPending reserves the single reset caller allowed to wait for
 	// the current request to finish.
 	resetWaiterPending bool
@@ -50,6 +65,9 @@ type migrateController struct {
 	// operationWaitHook is test-only. It marks the admission wait while an
 	// in-flight request still owns the session being exported.
 	operationWaitHook func()
+	// exportRequestWaitHook is test-only; it observes a request waiting for the
+	// source export without allowing it to access the session concurrently.
+	exportRequestWaitHook func(context.Context)
 	// tryBeginOperationHook is test-only. Production leaves it nil; tests use
 	// it to pause a failed optimistic admission attempt.
 	tryBeginOperationHook func()
@@ -100,6 +118,14 @@ func (mc *migrateController) beginOperation() bool {
 // caller is released by operation completion, routine close, or its own
 // context cancellation.
 func (mc *migrateController) beginOperationWithContext(ctx context.Context) (context.Context, bool) {
+	return mc.beginOperationWithKind(ctx, false)
+}
+
+func (mc *migrateController) beginExportWithContext(ctx context.Context) (context.Context, bool) {
+	return mc.beginOperationWithKind(ctx, true)
+}
+
+func (mc *migrateController) beginOperationWithKind(ctx context.Context, export bool) (context.Context, bool) {
 	if ctx == nil {
 		ctx = context.Background()
 	}
@@ -120,7 +146,11 @@ func (mc *migrateController) beginOperationWithContext(ctx context.Context) (con
 		}
 		mc.cond.Wait()
 	}
-	return mc.startOperationLocked(ctx)
+	operationCtx, ok := mc.startOperationLocked(ctx)
+	if ok {
+		mc.exportInProgress = export
+	}
+	return operationCtx, ok
 }
 
 // beginOperationAfterRequestWithContext starts a lifecycle operation after an
@@ -214,7 +244,61 @@ func (mc *migrateController) startOperationLocked(ctx context.Context) (context.
 func (mc *migrateController) tryBeginRequest() bool {
 	mc.Lock()
 	defer mc.Unlock()
-	if mc.closed || mc.inProgress || mc.requestInProgress {
+	return mc.tryBeginRequestLocked()
+}
+
+// beginRequestWithContext preserves fail-fast admission for reset/import and
+// concurrent requests. A source export is different: after the Proxy abandons
+// migration it can resume the old backend before the export has finished
+// handling cancellation. Wait for endOperation, not merely operationCtx.Done,
+// so that the request never overlaps the export's session access.
+func (mc *migrateController) beginRequestWithContext(ctx context.Context) bool {
+	if ctx == nil {
+		ctx = context.Background()
+	}
+	mc.Lock()
+	defer mc.Unlock()
+	if ctx.Err() != nil {
+		return false
+	}
+	if mc.exportRequestPending {
+		return false
+	}
+	if !mc.inProgress || !mc.exportInProgress || mc.closed || mc.requestInProgress {
+		return mc.tryBeginRequestLocked()
+	}
+	mc.exportRequestPending = true
+	mc.exportRequestStartedAt.Store(clientRequestClockValue(time.Now()))
+	defer func() {
+		mc.exportRequestPending = false
+		mc.exportRequestStartedAt.Store(0)
+	}()
+	// Keep the ordinary request fast path free of timers and wakeup callbacks.
+	waitCtx, cancel := context.WithTimeoutCause(ctx, migrationRequestWaitTimeout, context.DeadlineExceeded)
+	defer cancel()
+	stopWakeup := context.AfterFunc(waitCtx, func() {
+		mc.Lock()
+		mc.cond.Broadcast()
+		mc.Unlock()
+	})
+	defer stopWakeup()
+	if mc.exportRequestWaitHook != nil {
+		mc.exportRequestWaitHook(waitCtx)
+	}
+	for mc.inProgress && mc.exportInProgress && !mc.closed && waitCtx.Err() == nil {
+		mc.cond.Wait()
+	}
+	if waitCtx.Err() != nil {
+		return false
+	}
+	// Release the reservation under the same lock before acquiring the
+	// request, so no other caller can take the session between the two.
+	mc.exportRequestPending = false
+	ret
```

**File**: `pkg/frontend/migration_fallback_test.go` (added, +268/-0)
```diff
@@ -0,0 +1,268 @@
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
+	"sync"
+	"testing"
+	"time"
+
+	"github.com/golang/mock/gomock"
+	"github.com/stretchr/testify/require"
+)
+
+func TestMigrationFallbackRequestWaitsForExportCleanup(t *testing.T) {
+	mc := newMigrateController()
+	ctx, cancel := context.WithCancel(context.Background())
+	defer cancel()
+	_, ok := mc.beginExportWithContext(ctx)
+	require.True(t, ok)
+	var finish sync.Once
+	t.Cleanup(func() { finish.Do(mc.endOperation) })
+	waiting := make(chan context.Context, 1)
+	mc.exportRequestWaitHook = func(ctx context.Context) { waiting <- ctx }
+	result := make(chan bool, 1)
+	go func() { result <- mc.beginRequestWithContext(context.Background()) }()
+	var waitCtx context.Context
+	select {
+	case waitCtx = <-waiting:
+	case <-time.After(time.Second):
+		t.Fatal("request did not wait for source export")
+	}
+	require.NotZero(t, mc.exportRequestStartedAt.Load())
+	deadline, bounded := waitCtx.Deadline()
+	require.True(t, bounded)
+	require.LessOrEqual(t, time.Until(deadline), migrationRequestWaitTimeout)
+	require.Positive(t, time.Until(deadline))
+
+	// A canceled RPC is not proof that its source handler has released session
+	// ownership. Requests must remain excluded until endOperation, even then.
+	cancel()
+	require.False(t, mc.tryBeginRequest())
+	select {
+	case <-result:
+		t.Fatal("request admitted before source export cleanup")
+	default:
+	}
+	finish.Do(mc.endOperation)
+	select {
+	case admitted := <-result:
+		require.True(t, admitted)
+	case <-time.After(time.Second):
+		t.Fatal("request did not resume after export cleanup")
+	}
+	require.Zero(t, mc.exportRequestStartedAt.Load())
+	require.False(t, mc.tryBeginOperation())
+	mc.endRequest()
+	require.True(t, mc.tryBeginRequest())
+	mc.endRequest()
+	// The source-export exception must not leak into the next lifecycle kind.
+	require.True(t, mc.tryBeginOperation())
+	require.False(t, mc.beginRequestWithContext(context.Background()))
+	mc.endOperation()
+}
+
+func TestMigrationFallbackRequestWaitCanBeInterrupted(t *testing.T) {
+	for _, closeRoutine := range []bool{false, true} {
+		name := "caller canceled"
+		if closeRoutine {
+			name = "routine closed"
+		}
+		t.Run(name, func(t *testing.T) {
+			mc := newMigrateController()
+			_, ok := mc.beginExportWithContext(context.Background())
+			require.True(t, ok)
+			defer mc.endOperation()
+			waiting := make(chan struct{})
+			mc.exportRequestWaitHook = func(context.Context) { close(waiting) }
+			ctx, cancel := context.WithCancel(context.Background())
+			defer cancel()
+			result := make(chan bool, 1)
+			go func() { result <- mc.beginRequestWithContext(ctx) }()
+			select {
+			case <-waiting:
+			case <-time.After(time.Second):
+				t.Fatal("request did not reach export admission wait")
+			}
+			if closeRoutine {
+				mc.startClose()
+			} else {
+				cancel()
+			}
+			select {
+			case admitted := <-result:
+				require.False(t, admitted)
+			case <-time.After(time.Second):
+				t.Fatal("request admission ignored cancellation/close")
+			}
+			require.Zero(t, mc.exportRequestStartedAt.Load())
+			mc.Lock()
+			inProgress, requestInProgress := mc.inProgress, mc.requestInProgress
+			mc.Unlock()
+			require.True(t, inProgress, "waiter must not release export ownership")
+			require.False(t, requestInProgress)
+		})
+	}
+}
+
+func TestMigrationFallbackRejectsSecondPendingRequest(t *testing.T) {
+	mc := newMigrateController()
+	_, ok := mc.beginExportWithContext(context.Background())
+	require.True(t, ok)
+	var finish sync.Once
+	t.Cleanup(func() { finish.Do(mc.endOperation) })
+	waiting := make(chan struct{})
+	var observed sync.Once
+	mc.exportRequestWaitHook = func(context.Context) { observed.Do(func() { close(waiting) }) }
+	first := make(chan bool, 1)
+	go func() { first <- mc.beginRequestWithContext(context.Background()) }()
+	select {
+	case <-waiting:
+	case <-time.After(3 * time.Second):
+		t.Fatal("first request did not wait for export")
+	}
+	startedAt := mc.exportRequestStartedAt.Load()
+	require.NotZero(t, startedAt)
+	second := make(chan bool, 1)
+	go func() { second <- mc.beginRequestWithContext(context.Background()) }()
+	select {
+	case admitted := <-second:
+		require.False(t, admitted)
+		require.Equal(t, startedAt, mc.exportRequestStartedAt.Load(), "rejected request must not clear the waiter's marker")
+	case <-time.After(time.Seco
```

**File**: `pkg/frontend/routine.go` (modified, +13/-1)
```diff
@@ -175,6 +175,12 @@ func (rt *Routine) requestRunningLongerThan(nowValue int64, minimum time.Duratio
 		return false
 	}
 	startedAt := rt.requestStartedAt.Load()
+	if rt.mc != nil {
+		pendingAt := rt.mc.exportRequestStartedAt.Load()
+		if pendingAt != 0 && (startedAt == 0 || pendingAt < startedAt) {
+			startedAt = pendingAt
+		}
+	}
 	if startedAt == 0 {
 		return false
 	}
@@ -804,7 +810,13 @@ func (rt *Routine) migrateConnectionFromActionWithCapabilities(
 	resp *query.MigrateConnFromResponse,
 	preparedStatementProtocolSupported ...bool,
 ) error {
-	operationCtx, ok := rt.mc.beginOperationWithContext(ctx)
+	var operationCtx context.Context
+	var ok bool
+	if action == query.MigrateConnFromAction_MigrateConnFromExport {
+		operationCtx, ok = rt.mc.beginExportWithContext(ctx)
+	} else {
+		operationCtx, ok = rt.mc.beginOperationWithContext(ctx)
+	}
 	if !ok {
 		if ctx != nil {
 			if cause := context.Cause(ctx); cause != nil {
```

**File**: `pkg/frontend/routine_manager.go` (modified, +1/-1)
```diff
@@ -427,7 +427,7 @@ func (rm *RoutineManager) Handler(rs *Conn, msg []byte) (err error) {
 	if req.GetCmd() == COM_RESET_CONNECTION || req.GetCmd() == COM_CHANGE_USER {
 		return routine.handleSessionCommand(ctx, req)
 	}
-	if !routine.mc.tryBeginRequest() {
+	if !routine.mc.beginRequestWithContext(routine.getCancelRoutineCtx()) {
 		return moerr.NewInternalError(ctx, "cannot process request as routine is closed or busy")
 	}
 	defer routine.mc.endRequest()
```

**File**: `pkg/frontend/socket_liveness_unix_test.go` (modified, +86/-0)
```diff
@@ -18,17 +18,103 @@ package frontend
 
 import (
 	"bytes"
+	"context"
 	"crypto/tls"
 	"fmt"
 	"net"
+	"sync"
 	"testing"
 	"time"
 
+	"github.com/golang/mock/gomock"
 	"github.com/stretchr/testify/require"
 
 	"github.com/matrixorigin/matrixone/pkg/config"
 )
 
+func TestMigrationFallbackPeerDisconnectMonitor(t *testing.T) {
+	for _, disconnected := range []bool{false, true} {
+		name := "connected peer resumes after cleanup"
+		if disconnected {
+			name = "disconnected peer cancels pending request"
+		}
+		t.Run(name, func(t *testing.T) {
+			server, client := tcpConnectionPair(t)
+			t.Cleanup(func() { _ = server.Close(); _ = client.Close() })
+			ses := newTestSession(t, gomock.NewController(t))
+			routine := NewRoutine(context.Background(), ses.GetResponser().MysqlRrWr(), getPu("").SV)
+			routine.setSession(ses)
+			conn := &Conn{id: 34317, conn: server, remoteAddr: "loopback", livenessProbe: newSocketLivenessProbe(server)}
+			rm := &RoutineManager{ctx: context.Background(), clients: map[*Conn]*Routine{conn: routine},
+				routinesByConnID: map[uint32]*Routine{34317: routine}}
+			ses.setRoutineManager(rm)
+			ses.setRoutine(routine)
+			_, ok := routine.mc.beginExportWithContext(context.Background())
+			require.True(t, ok)
+			var finish sync.Once
+			done := make(chan error, 1)
+			t.Cleanup(func() {
+				finish.Do(routine.mc.endOperation)
+				select {
+				case <-done:
+				case <-time.After(5 * time.Second):
+					t.Error("handler did not finish")
+				}
+				ses.Close()
+				routine.cancelRoutineFunc()
+			})
+			waiting := make(chan struct{})
+			routine.mc.exportRequestWaitHook = func(context.Context) { close(waiting) }
+			go func() { done <- rm.Handler(conn, []byte{byte(COM_PING)}) }()
+			select {
+			case <-waiting:
+			case <-time.After(5 * time.Second):
+				t.Fatal("handler did not reach export admission wait")
+			}
+			require.Zero(t, routine.requestStartedAt.Load(), "waiting must not claim an executing request")
+			require.NotZero(t, routine.mc.exportRequestStartedAt.Load())
+			if disconnected {
+				require.NoError(t, client.(*net.TCPConn).SetLinger(0))
+				require.NoError(t, client.Close())
+				require.Eventually(t, func() bool {
+					closed, err := connectionPeerClosed(conn)
+					return err == nil && closed
+				}, 3*time.Second, time.Millisecond)
+			}
+			rm.cancelDisconnectedRequests(time.Now(), 0, connectionPeerClosed)
+			if disconnected {
+				select {
+				case err := <-done:
+					require.Error(t, err)
+					require.Zero(t, routine.mc.exportRequestStartedAt.Load())
+					done <- err // leave the completion for cleanup
+				case <-time.After(3 * time.Second):
+					t.Fatal("disconnect monitor did not wake the pending handler")
+				}
+				routine.mc.Lock()
+				inProgress, requestInProgress := routine.mc.inProgress, routine.mc.requestInProgress
+				routine.mc.Unlock()
+				require.True(t, inProgress, "disconnect must not release export ownership")
+				require.False(t, requestInProgress, "disconnected request must not own the session")
+			} else {
+				select {
+				case err := <-done:
+					t.Fatalf("live request returned before export cleanup: %v", err)
+				default:
+				}
+				finish.Do(routine.mc.endOperation)
+				select {
+				case err := <-done:
+					require.NoError(t, err)
+					done <- err
+				case <-time.After(3 * time.Second):
+					t.Fatal("live request did not resume after export cleanup")
+				}
+			}
+		})
+	}
+}
+
 func tcpConnectionPair(t testing.TB) (net.Conn, net.Conn) {
 	t.Helper()
 	listener, err := net.Listen("tcp", "127.0.0.1:0")
```

---

### Incident Patch 2: `3c9e0179` (2026-12-11)
**Commit Message**: fix(wal): drain replay entries and guard write admission on cancellation (#34324)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Fixes #34293

## What this PR does / why we need it:

`LogServiceDriver.Replay(ctx)` could hang when its context was canceled
while scheduling a multi-entry WAL record:

1. `streamApplying` exited immediately on `ctx.Done()` without draining
`applyC`, stranding the producer either on the unguarded `applyC <- e`
send (capacity 20) or on `lastScheduled.WaitDone()` at EOF / missing-DSN
barriers, and abandoning queued entries without completion or pool
return.
2. Unsuccessful write-mode replay (canceled, failed, or panicked) still
published a writable state after skipping DSN initialization, allowing
subsequent `Append` / `Truncate` calls to proceed and reuse DSN 1.
3. Producer/apply panics could unwind without draining queued entries or
joining `applyReplayTxnLoop` before `WalReplayer.Schedule` ran
`ctl.Done(nil)`.

This PR fixes the replay cancellation and failure lifecycle:

- **Cancelable entry walk & single-owner trans

**File**: `pkg/vm/engine/tae/db/replay.go` (modified, +46/-34)
```diff
@@ -291,13 +291,6 @@ func (replayer *WalReplayer) Schedule(
 	ctl *replayCtl,
 	err error,
 ) {
-	var (
-		wg       sync.WaitGroup
-		cmdQueue = make(chan *txnbase.TxnCmd, 100)
-	)
-	wg.Add(1)
-	go replayer.applyReplayTxnLoop(cmdQueue, &wg)
-
 	ctl = newReplayCtl(
 		replayer,
 		mode,
@@ -310,39 +303,58 @@ func (replayer *WalReplayer) Schedule(
 		},
 	)
 	ctx, ctl.causeCancel = context.WithCancelCause(ctx)
+	go replayer.runReplay(ctx, ctl, make(chan *txnbase.TxnCmd, 100))
+	return
+}
 
-	go func() {
-		var err2 error
-		defer func() {
-			logger := logutil.Info
-			if err2 != nil {
-				logger = logutil.Error
-			}
-			logger(
-				"Wal-Replay-Trace-End",
-				zap.Duration("apply-cost", replayer.applyDuration),
-				zap.Int("read-count", replayer.readCount),
-				zap.Int("apply-count", replayer.applyCount),
-				zap.Uint64("max-lsn", replayer.maxLSN.Load()),
-				zap.Error(err2),
-			)
-			ctl.Done(err2)
-		}()
-		err2 = replayer.db.Wal.Replay(
-			ctx,
-			replayer.MakeReplayHandle(cmdQueue),
-			ctl.GetMode,
-			nil,
-		)
+func (replayer *WalReplayer) runReplay(ctx context.Context, ctl *replayCtl, cmdQueue chan *txnbase.TxnCmd) {
+	var wg sync.WaitGroup
+	wg.Add(1)
+	go replayer.applyReplayTxnLoop(cmdQueue, &wg)
+
+	queueClosed := false
+	closeQueueAndWait := func() {
+		if queueClosed {
+			return
+		}
 		cmdQueue <- txnbase.NewEndCmd()
 		close(cmdQueue)
+		queueClosed = true
 		wg.Wait()
-		if err2 != nil {
-			return
+	}
+
+	var err error
+	normalExit := false
+	defer func() {
+		if !normalExit {
+			if err == nil {
+				err = moerr.NewInternalErrorNoCtx("WAL replay panicked")
+			}
+			// Ordinary returns still use the completion hook to release checkpoint pins.
+			ctl.onSuccess = nil
 		}
-		err2 = replayer.postReplayWal()
+		closeQueueAndWait()
+		logger := logutil.Info
+		if err != nil {
+			logger = logutil.Error
+		}
+		logger(
+			"Wal-Replay-Trace-End",
+			zap.Duration("apply-cost", replayer.applyDuration),
+			zap.Int("read-count", replayer.readCount),
+			zap.Int("apply-count", replayer.applyCount),
+			zap.Uint64("max-lsn", replayer.maxLSN.Load()),
+			zap.Error(err),
+		)
+		ctl.Done(err)
 	}()
-	return
+
+	err = replayer.db.Wal.Replay(ctx, replayer.MakeReplayHandle(cmdQueue), ctl.GetMode, nil)
+	closeQueueAndWait()
+	if err == nil {
+		err = replayer.postReplayWal()
+	}
+	normalExit = true
 }
 
 func (replayer *WalReplayer) MaxLSN() uint64 {
```

**File**: `pkg/vm/engine/tae/db/replay_test.go` (modified, +100/-0)
```diff
@@ -18,6 +18,7 @@ import (
 	"context"
 	"errors"
 	"testing"
+	"testing/synctest"
 
 	"github.com/matrixorigin/matrixone/pkg/common/moerr"
 	"github.com/matrixorigin/matrixone/pkg/container/types"
@@ -26,12 +27,111 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/catalog"
 	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/db/checkpoint"
 	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/iface/data"
+	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/iface/txnif"
+	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/logstore/driver"
+	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/logstore/wal"
 	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/logtail"
 	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/tables"
 	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/txn/txnbase"
 	"github.com/stretchr/testify/require"
 )
 
+type replayPanicWAL struct {
+	wal.Store
+	replay func()
+}
+
+func (w replayPanicWAL) Replay(context.Context, wal.ApplyHandle, func() driver.ReplayMode, *driver.ReplayOption) error {
+	w.replay()
+	return nil
+}
+
+type replayCloseCommand struct {
+	txnif.TxnCmd
+	closeTxn func()
+}
+
+func (cmd replayCloseCommand) Close() { cmd.closeTxn() }
+
+func TestWalReplayerPanicDrainsQueue(t *testing.T) {
+	for _, tc := range []struct {
+		name       string
+		panicValue any
+	}{
+		{name: "non-nil", panicValue: errors.New("WAL replay failed")},
+		{name: "legacy nil"},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			if tc.panicValue == nil {
+				t.Setenv("GODEBUG", "panicnil=1")
+			}
+			synctest.Test(t, func(t *testing.T) {
+				closing, release := make(chan struct{}), make(chan struct{})
+				panicking := make(chan struct{})
+				backend := replayPanicWAL{replay: func() {
+					<-closing
+					close(panicking)
+					panic(tc.panicValue)
+				}}
+				// These pre-checkpoint commands need only be drained and closed.
+				replayer := newWalReplayer(&DB{Wal: backend}, types.BuildTS(1, 0), 0)
+				calledOnDone := false
+				ctl := newReplayCtl(replayer, driver.ReplayMode_ReplayForWrite, func() { calledOnDone = true })
+				cmdQueue := make(chan *txnbase.TxnCmd, 2)
+				active := txnbase.NewTxnCmd()
+				active.Lsn = 1
+				active.AddCmd(replayCloseCommand{closeTxn: func() {
+					close(closing)
+					<-release
+				}})
+				cmdQueue <- active
+				queued := txnbase.NewTxnCmd()
+				queued.Lsn = 2
+				queuedClosed := make(chan struct{})
+				queued.AddCmd(replayCloseCommand{closeTxn: func() { close(queuedClosed) }})
+				cmdQueue <- queued
+
+				recovered := make(chan any, 1)
+				go func() {
+					returned := false
+					defer func() {
+						if !returned {
+							recovered <- recover()
+						}
+						close(recovered)
+					}()
+					replayer.runReplay(t.Context(), ctl, cmdQueue)
+					returned = true
+				}()
+				<-panicking
+				synctest.Wait()
+				select {
+				case <-ctl.doneCh:
+					t.Error("replay finished while a transaction was still in flight")
+				default:
+				}
+				close(release)
+
+				require.ErrorContains(t, ctl.Wait(), "WAL replay panicked")
+				require.False(t, calledOnDone)
+				select {
+				case <-queuedClosed:
+				default:
+					t.Fatal("replay finished before closing the queued transaction")
+				}
+				require.EqualValues(t, 2, replayer.MaxLSN())
+				value, panicked := <-recovered
+				require.True(t, panicked, "WAL replay returned without panicking")
+				if tc.panicValue == nil {
+					require.Nil(t, value)
+				} else {
+					require.Same(t, tc.panicValue, value)
+				}
+			})
+		})
+	}
+}
+
 func TestReplayRejectsLegacyMultiTNTransaction(t *testing.T) {
 	replayer := &WalReplayer{}
 	cmd := txnbase.NewTxnCmd()
```

**File**: `pkg/vm/engine/tae/logstore/driver/logservicedriver/driver.go` (modified, +14/-9)
```diff
@@ -56,15 +56,11 @@ func newReplayState(
 	return &replayState{
 		mode:   mode,
 		done:   done,
+		err:    err,
 		waitCh: waitCh,
 	}
 }
 
-func (s *replayState) Done(err error) {
-	s.err = err
-	close(s.waitCh)
-}
-
 func (s *replayState) WaitC() <-chan struct{} {
 	return s.waitCh
 }
@@ -267,19 +263,26 @@ func (d *LogServiceDriver) Replay(
 	mode := modeGetter()
 
 	oldState := d.replayState.Load()
-	if oldState != nil && oldState.done {
-		return moerr.NewInternalErrorNoCtx("replay already done")
+	if oldState != nil {
+		if oldState.done {
+			return moerr.NewInternalErrorNoCtx("replay already done")
+		}
+		return moerr.NewInternalErrorNoCtx("concurrent replay")
 	}
 
 	replayState := newReplayState(false, nil, mode, nil)
 	if !d.replayState.CompareAndSwap(oldState, replayState) {
 		return moerr.NewInternalErrorNoCtx("concurrent replay")
 	}
 
+	returned := false
 	defer func() {
+		if !returned {
+			err = errReplayPanicked
+		}
 		doneState := newReplayState(true, err, mode, replayState.waitCh)
 		d.replayState.Store(doneState)
-		doneState.Done(err)
+		close(doneState.waitCh)
 	}()
 
 	onLogRecord := func(r logservice.LogRecord) {
@@ -337,6 +340,7 @@ func (d *LogServiceDriver) Replay(
 	)
 
 	err = replayer.Replay(ctx)
+	returned = true
 	return
 }
 
@@ -440,5 +444,6 @@ func (d *LogServiceDriver) GetCfg() *Config {
 
 func (d *LogServiceDriver) canWrite() bool {
 	replayState := d.replayState.Load()
-	return replayState != nil && replayState.done && replayState.mode == driver.ReplayMode_ReplayForWrite
+	return replayState != nil && replayState.done && replayState.err == nil &&
+		replayState.mode == driver.ReplayMode_ReplayForWrite
 }
```

**File**: `pkg/vm/engine/tae/logstore/driver/logservicedriver/logentry.go` (modified, +52/-6)
```diff
@@ -16,10 +16,12 @@ package logservicedriver
 
 import (
 	"bytes"
+	"context"
 	"fmt"
 	"sort"
 	"sync"
 
+	"github.com/matrixorigin/matrixone/pkg/common/moerr"
 	"github.com/matrixorigin/matrixone/pkg/common/mpool"
 	"github.com/matrixorigin/matrixone/pkg/container/intervals"
 	"github.com/matrixorigin/matrixone/pkg/container/types"
@@ -421,16 +423,60 @@ func (e *LogEntry) AppendEntry(buf []byte) (offset, length uint32) {
 // PXU TODO: codec?
 func (e LogEntry) ForEachEntry(
 	fn func(entry *entry.Entry),
-) (err error) {
+) error {
+	return e.forEachEntry(context.Background(), entry.NewEmptyEntry, func(en *entry.Entry) error {
+		fn(en)
+		return nil
+	})
+}
+
+// forEachEntry transfers each decoded entry to visit, which owns it even if
+// the visit fails. A failed visit stops the walk.
+func (e LogEntry) forEachEntry(
+	ctx context.Context,
+	newEntry func() *entry.Entry,
+	visit func(*entry.Entry) error,
+) error {
 	for i, end := 0, int(e.GetEntryCount()); i < end; i++ {
+		if ctx.Err() != nil {
+			return context.Cause(ctx)
+		}
 		buf := e.GetEntry(i)
-		entry := entry.NewEmptyEntry()
-		if _, err = entry.UnmarshalBinary(buf[:]); err != nil {
-			return
+		en := newEntry()
+		if err := decodeLogEntry(en, buf); err != nil {
+			return err
+		}
+		if err := visit(en); err != nil {
+			return err
 		}
-		fn(entry)
 	}
-	return
+	return nil
+}
+
+func decodeLogEntry(en *entry.Entry, buf []byte) (err error) {
+	decoded := false
+	defer finishUntransferredEntry(en, &decoded, &err)
+	_, err = en.UnmarshalBinary(buf)
+	decoded = err == nil
+	return err
+}
+
+var errReplayEntryUnwound = moerr.NewInternalErrorNoCtx("WAL replay unwound before transferring entry ownership")
+
+func finishUntransferredEntry(en *entry.Entry, transferred *bool, err *error) {
+	if *transferred {
+		return
+	}
+	cause := *err
+	if cause == nil {
+		cause = errReplayEntryUnwound
+	}
+	finishReplayEntry(en, cause)
+}
+
+func finishReplayEntry(en *entry.Entry, err error) {
+	en.DoneWithErr(err)
+	en.Entry.Free()
 }
 
 type SkipCmd []byte
```

**File**: `pkg/vm/engine/tae/logstore/driver/logservicedriver/replay_cancel_test.go` (added, +625/-0)
```diff
@@ -0,0 +1,625 @@
+// Copyright 2024 Matrix Origin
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
+package logservicedriver
+
+import (
+	"context"
+	"errors"
+	"fmt"
+	"testing"
+	"testing/synctest"
+
+	"github.com/matrixorigin/matrixone/pkg/logservice"
+	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/logstore/driver"
+	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/logstore/driver/entry"
+	walentry "github.com/matrixorigin/matrixone/pkg/vm/engine/tae/logstore/entry"
+	"github.com/stretchr/testify/require"
+)
+
+type observedReplayEntry struct {
+	walentry.Entry
+	wrapper *entry.Entry
+	frees   int
+	err     error
+	freed   chan struct{}
+	onFree  func()
+}
+
+func (e *observedReplayEntry) Free() {
+	e.frees++
+	if e.frees == 1 {
+		// The production wrapper's WaitGroup detects a missing or duplicate
+		// completion. Waiting here also checks completion happens before Free.
+		e.err = e.wrapper.WaitDone()
+		if e.onFree != nil {
+			e.onFree()
+		}
+		e.Entry.Free()
+		if e.freed != nil {
+			close(e.freed)
+		}
+	}
+}
+
+type replayCancelFixture struct {
+	backend *mockDriver
+	records map[uint64]LogEntry
+	entries []observedReplayEntry
+	decoded int
+}
+
+func newReplayCancelFixture(t *testing.T, ranges ...[2]uint64) *replayCancelFixture {
+	t.Helper()
+	f := &replayCancelFixture{
+		backend: newMockDriver(0, nil, 1),
+		records: make(map[uint64]LogEntry),
+	}
+	var total uint64
+	for i, dsns := range ranges {
+		psn := uint64(i + 1)
+		const safeDSN = 1
+		f.backend.recordSpecs = append(f.backend.recordSpecs, [5]uint64{
+			uint64(Cmd_Normal), psn, dsns[0], dsns[1], safeDSN,
+		})
+		f.records[psn] = encodeReplayCancelRecord(t, dsns, safeDSN)
+		total += dsns[1] - dsns[0] + 1
+	}
+
+	// Acquire the pooled Bases outside synctest. Replay completes the driver
+	// wrapper and resets the Base, whose own WaitGroup stays outside the bubble.
+	f.entries = make([]observedReplayEntry, total)
+	for i := range f.entries {
+		e := &f.entries[i]
+		e.Entry = walentry.GetBase()
+		t.Cleanup(func() {
+			if e.frees == 0 {
+				e.Entry.Free()
+			}
+		})
+	}
+	return f
+}
+
+func encodeReplayCancelRecord(t *testing.T, dsns [2]uint64, safeDSN uint64) LogEntry {
+	t.Helper()
+	w := NewLogEntryWriter()
+	w.SetSafeDSN(safeDSN)
+	for dsn := dsns[0]; dsn <= dsns[1]; dsn++ {
+		e := entry.MockEntryWithPayload(nil)
+		defer e.Entry.Free()
+		e.DSN = dsn
+		e.Entry.GetInfo().(*walentry.Info).GroupLSN = dsn + 100
+		require.NoError(t, w.AppendEntry(e))
+	}
+	record, err := w.Finish()
+	require.NoError(t, err)
+	return record
+}
+
+func (f *replayCancelFixture) newEntry() *entry.Entry {
+	e := &f.entries[f.decoded]
+	f.decoded++
+	e.wrapper = entry.NewEntry(e)
+	return e.wrapper
+}
+
+func (f *replayCancelFixture) replayer(handle driver.ApplyHandle) *replayer {
+	r := newReplayer(handle, f.backend, 1, WithReplayerUnmarshalLogRecord(
+		func(record logservice.LogRecord) LogEntry { return f.records[record.Lsn] },
+	))
+	r.newEntry = f.newEntry
+	return r
+}
+
+func (f *replayCancelFixture) requireCompletions(t *testing.T, expected ...error) {
+	t.Helper()
+	require.Equal(t, len(expected), f.decoded, "decoded entries")
+	for i, want := range expected {
+		require.Equal(t, 1, f.entries[i].frees, "entry %d", i)
+		require.ErrorIs(t, f.entries[i].err, want, "entry %d", i)
+	}
+}
+
+func replayAsync(ctx context.Context, r *replayer) <-chan error {
+	done := make(chan error, 1)
+	go func() { done <- r.Replay(ctx) }()
+	return done
+}
+
+type replayReadErrorDriver struct {
+	*mockDriver
+	fail func() error
+}
+
+func (d replayReadErrorDriver) readFromBackend(
+	ctx context.Context, firstPSN uint64, maxSize int,
+) (uint64, []logservice.LogRecord, error) {
+	if firstPSN == 2 {
+		return firstPSN, nil, d.fail()
+	}
+	return d.mockDriver.readFromBackend(ctx, firstPSN, maxSize)
+}
+
+func TestReplayCancellation(t *testing.T) {
+	cause := errors.New("stop WAL replay")
+
+	for _, size := range []uint64{2, 22, 50} {
+		name := fmt.Sprintf("full queue record-%d", size)
+		if size == 2 {
+			name = "in-flight accounting at EOF"
+		}
+		t.Run(name, func(t *testing.T) {
+			f := newReplayCancelFixture(t, [2]uint64{1, size})
+			synctest.Test(t, func(t *testing.T) {
+				ctx, cancel := context.WithCancelCause(t.Context())
+				defer cancel(nil)
+				started, release := make(chan struct{}), make(chan struct{})
+				var handled, applied []uint64
+				r := f.replayer(func(e *entry.Entry) driver.ReplayEntryState {
+					handle
```

**File**: `pkg/vm/engine/tae/logstore/driver/logservicedriver/replayer.go` (modified, +121/-64)
```diff
@@ -29,6 +29,7 @@ import (
 	pb "github.com/matrixorigin/matrixone/pkg/pb/logservice"
 	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/logstore/driver"
 	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/logstore/driver/entry"
+	"github.com/samber/lo"
 	"go.uber.org/zap"
 )
 
@@ -44,6 +45,8 @@ const (
 	DefaultPollTruncateInterval = time.Second * 5
 )
 
+var errReplayPanicked = moerr.NewInternalErrorNoCtx("WAL replay panicked")
+
 type pendingDSNRange struct {
 	start uint64
 	end   uint64
@@ -186,6 +189,7 @@ type replayerDriver interface {
 type replayer struct {
 	readBatchSize        int
 	pollTruncateInterval time.Duration
+	newEntry             func() *entry.Entry
 
 	driver replayerDriver
 	handle driver.ApplyHandle
@@ -266,6 +270,7 @@ func newReplayer(
 		handle:        handle,
 		driver:        driver,
 		readBatchSize: readBatchSize,
+		newEntry:      entry.NewEmptyEntry,
 	}
 	r.replayedState.readCache = newReadCache()
 	r.replayedState.pendingRecords = btree.NewG(32, func(a, b pendingDSNRange) bool {
@@ -402,21 +407,20 @@ func (r *replayer) initReadWatermarks(ctx context.Context) (err error) {
 func (r *replayer) Replay(
 	ctx context.Context,
 ) (err error) {
-	var (
-		readDone      bool
-		resultC       = make(chan error, 1)
-		applyC        = make(chan *entry.Entry, 20)
-		applyCClosed  bool
-		lastScheduled *entry.Entry
-		errMsg        string
-	)
-	closeApplyC := func() {
-		if !applyCClosed {
-			close(applyC)
-			applyCClosed = true
-		}
-	}
+	replayCtx, cancelReplay := context.WithCancelCause(ctx)
+	defer cancelReplay(nil)
+
+	var errMsg string
+	panicking := true
 	defer func() {
+		if panicking {
+			return
+		}
+		// Workers have finished. Catch cancellation after the last entry
+		// completed while preserving an error already returned by replay.
+		if err == nil {
+			err = context.Cause(replayCtx)
+		}
 		fields := r.exportFields(0)
 		logger := logutil.Info
 		if err != nil {
@@ -435,35 +439,56 @@ func (r *replayer) Replay(
 
 	// init the read watermarks to use the next sequnce number of the
 	// truncated PSN as the start PSN to read
-	if err = r.initReadWatermarks(ctx); err != nil {
+	if err = r.initReadWatermarks(replayCtx); err != nil {
+		panicking = false
 		return
 	}
 
 	var (
-		wg       sync.WaitGroup
-		waitTime = time.Millisecond
+		wg              sync.WaitGroup
+		applyC          = make(chan *entry.Entry, 20)
+		applierPanicked bool
+		applierPanicVal any
 	)
 
 	wg.Add(2)
-	ctx2, cancel := context.WithCancel(ctx)
-	// a dedicated goroutine to replay entries from the applyC
-	go r.streamApplying(ctx, applyC, resultC, &wg)
-	go r.pollTruncateLoop(ctx2, &wg)
+	pollCtx, cancelPoll := context.WithCancel(replayCtx)
+	go func() {
+		defer wg.Done()
+		applierPanicked, applierPanicVal = r.streamApplying(replayCtx, applyC, cancelReplay)
+	}()
+	go r.pollTruncateLoop(pollCtx, &wg)
 
 	defer func() {
 		// Replay is the only owner that closes applyC. Closing it here also
 		// releases streamApplying when the read path unwinds through a panic.
-		closeApplyC()
-		cancel()
+		close(applyC)
+		cancelPoll()
 		wg.Wait()
+		// Preserve a producer panic if Replay is already unwinding.
+		if !panicking && applierPanicked {
+			panicking = true
+			panic(applierPanicVal)
+		}
 	}()
 
+	errMsg, err = r.scheduleReplay(replayCtx, applyC)
+	panicking = false
+	return
+}
+
+func (r *replayer) scheduleReplay(ctx context.Context, applyC chan<- *entry.Entry) (errMsg string, err error) {
+	var (
+		readDone      bool
+		lastScheduled *entry.Entry
+		waitTime      = time.Millisecond
+	)
+
 	// read log records batch by batch and schedule the records for apply
 	for {
 		select {
 		case <-ctx.Done():
 			err = context.Cause(ctx)
-			closeApplyC()
 			logutil.Error(
 				"Wal-Replay-Context-Done",
 				zap.Error(err),
@@ -487,7 +512,6 @@ func (r *replayer) Replay(
 			}
 			if err != nil {
 				errMsg = fmt.Sprintf("read loop schedule apply error: %v", err)
-				closeApplyC()
 				return
 			}
 			time.Sleep(waitTime)
@@ -516,7 +540,6 @@ func (r *replayer) Replay(
 
 	if err != nil {
 		errMsg = fmt.Sprintf("read and schedule error in loop: %v", err)
-		closeApplyC()
 		return
 	}
 
@@ -532,22 +555,15 @@ func (r *replayer) Replay(
 
 	if err != nil {
 		errMsg = fmt.Sprintf("schedule apply error: %v", err)
-		closeApplyC()
 		return
 	}
 
 	r.replayedState.readCache.clear()
 
 	if lastScheduled != nil {
-		lastScheduled.WaitDone()
-	}
-
-	closeApplyC()
-
-	// wait for the replay to finish
-	if applyErr := <-resultC; applyErr != nil {
-		err = applyErr
-		errMsg = fmt.Sprintf("apply error: %v", applyErr)
+		if err = lastScheduled.WaitDone(); err != nil {
+			errMsg = fmt.Sprintf("apply error: %v", err)
+		}
 	}
 
 	return
@@ -560,6 +576,9 @@ func (r *replayer) tryScheduleApply(
 	readState ReadState,
 ) (scheduled *entry.Entry, err error) {
 	scheduled = lastScheduled
+	if ctx.Err() != nil {
+		return scheduled, context.Cause(ctx)
+	}
 
 	// readCache isEmpty means all readed records h
```

**File**: `pkg/vm/engine/tae/logstore/driver/logservicedriver/truncate.go` (modified, +4/-1)
```diff
@@ -29,6 +29,10 @@ import (
 // PXU TODO: Truncate(ctx context.Context, dsn uint64, sync bool) error
 // driver lsn -> entry lsn
 func (d *LogServiceDriver) Truncate(dsn uint64) error {
+	if !d.canWrite() {
+		return ErrNeedReplayForWrite
+	}
+
 	for {
 		old := d.truncateDSNIntent.Load()
 		if dsn <= old {
@@ -60,7 +64,6 @@ func (d *LogServiceDriver) onTruncateRequests(items ...any) {
 		logutil.Warn(
 			"Wal-Readonly-Skip-Truncate",
 			zap.Uint64("dsn-intent", d.truncateDSNIntent.Load()),
-			zap.Uint64("truncated-psn", d.truncatedPSN),
 		)
 		return
 	}
```

---

### Incident Patch 3: `968d10ad` (2026-12-11)
**Commit Message**: perf(runtimefilter): let a join-build domain's sources add keys at the same time (#34380)

Related to #30838.

## What

A join-build local domain is a Bloom filter of a hash join's build keys,
applied at the probe-side scan. Its sources are the copies of the join's
build: on TPC-H SF100, 10 or 11 shuffled builds of 1.2–1.5M keys each,
all adding to one shared 16–32 MiB filter. Each source held the domain's
mutex while adding an 8192-row batch, so the builds added one at a time,
and each spent most of its domain time waiting. Q21's lineitem build
spent 233.4 ms per instance on the domain; Q3's orders build spent 102
ms.

This PR lets a domain's sources add at the same time:
- **One source:** plain `AddVector`, as before. There's nothing to
contend with.
- **More than one source:**
- Sources add under the domain's read lock, sharing a
`BlockedFilterLocks`: 64 stripe locks over contiguous ranges of the
filter's blocks, each lock in its own cache line.
- `AddVectorStriped` hashes the batch, counting-sorts the hashes by
stripe, and adds each stripe's run with the same vector loop `AddVector`
uses (NEON or AVX2), under that stripe's lock.
- It passes over stripes another source holds and

**File**: `pkg/common/bloomfilter/blockedfilter.go` (modified, +142/-0)
```diff
@@ -16,6 +16,7 @@ package bloomfilter
 
 import (
 	"math/bits"
+	"sync"
 
 	"github.com/matrixorigin/matrixone/pkg/common/malloc"
 	"github.com/matrixorigin/matrixone/pkg/common/util"
@@ -190,6 +191,147 @@ func (f *BlockedFilter) AddVector(v *vector.Vector) bool {
 	return true
 }
 
+// blockedFilterAddChunk is how many keys a striped add sorts by stripe at a
+// time: a whole 8192-row batch. Each stripe lock then covers about 128 keys;
+// with 1024-key chunks, 16 keys per lock, 10 writers filling a 16 MiB filter
+// took as long as with one mutex, as the locks' cache lines moved between
+// cores.
+const blockedFilterAddChunk = 8192
+
+// blockedFilterStripes is how many stripes BlockedFilterLocks splits a filter
+// into: contiguous ranges of blocks, each with its own lock.
+const blockedFilterStripes = 64
+
+// BlockedFilterLocks lets several goroutines add to one filter at the same
+// time (AddVectorStriped). Each lock guards one stripe of the blocks, and sits
+// in a cache line of its own, so writers on different stripes share nothing.
+type BlockedFilterLocks struct {
+	stripes [blockedFilterStripes]struct {
+		sync.Mutex
+		_ [56]byte
+	}
+}
+
+// BlockedFilterLocksBytes is the size of a BlockedFilterLocks: a 64-byte
+// cache line per stripe.
+const BlockedFilterLocksBytes = blockedFilterStripes * 64
+
+// BlockedFilterScratch is one writer's working memory for AddVectorStriped:
+// a chunk of hashed keys, and the same hashes sorted by stripe. It is too
+// large for the writer's stack (a goroutine stack that grows to hold it is
+// copied, and again after each time the runtime shrinks it), so each writer
+// keeps one for all its adds and the caller accounts for it.
+type BlockedFilterScratch struct {
+	hashes, sorted [blockedFilterAddChunk]uint64
+}
+
+// BlockedFilterScratchBytes is the size of a BlockedFilterScratch.
+const BlockedFilterScratchBytes = 2 * blockedFilterAddChunk * 8
+
+// AddVectorStriped is AddVector for a filter that other goroutines fill at the
+// same time, each with AddVectorStriped, the same locks and a scratch of its
+// own. It sets the same bits as AddVector. Tests of the filter must happen
+// after every add, ordered by the caller's synchronization, as for AddVector.
+func (f *BlockedFilter) AddVectorStriped(v *vector.Vector, locks *BlockedFilterLocks, scratch *BlockedFilterScratch) bool {
+	keys, nulls, n, ok := blockedFilterInput(v)
+	if !ok {
+		return false
+	}
+	if n > 0 {
+		switch v.GetType().TypeSize() {
+		case 1:
+			blockedFilterAddStriped(f.blocks, blockedFilterKeys[int8](keys, n), nulls, locks, scratch)
+		case 2:
+			blockedFilterAddStriped(f.blocks, blockedFilterKeys[int16](keys, n), nulls, locks, scratch)
+		case 4:
+			blockedFilterAddStriped(f.blocks, blockedFilterKeys[int32](keys, n), nulls, locks, scratch)
+		case 8:
+			blockedFilterAddStriped(f.blocks, blockedFilterKeys[int64](keys, n), nulls, locks, scratch)
+		default:
+			return false
+		}
+	}
+	return true
+}
+
+// blockedFilterAddStriped hashes a chunk of keys, sorts the hashes by stripe
+// (a counting sort) and adds each stripe's hashes under its lock, with the
+// same vector loop AddVector uses. A writer holds one lock at a time and
+// passes over the stripes others hold, so writers seldom wait. Atomic ORs
+// would need no lock, but cost about 6x the vector add per key even with one
+// writer (eight ordered atomics per key on arm64): more than a shared mutex
+// loses to waiting.
+func blockedFilterAddStriped[T blockedFilterInt](blocks [][8]uint32, keys []T, nulls []uint64, locks *BlockedFilterLocks, scratch *BlockedFilterScratch) {
+	hashes, sorted := &scratch.hashes, &scratch.sorted
+	mask := uint64(len(blocks) - 1)
+	// A stripe is a run of len(blocks)/64 blocks, or one block in a smaller
+	// filter.
+	shift := max(bits.TrailingZeros64(uint64(len(blocks)))-bits.TrailingZeros64(blockedFilterStripes), 0)
+	for base := 0; base < len(keys); base += blockedFilterAddChunk {
+		chunk := keys[base:min(base+blockedFilterAddChunk, len(keys))]
+		n := 0
+		var start [blockedFilterStripes + 1]int
+		for i, k := range chunk {
+			if blockedFilterNull(nulls, base+i) {
+				continue
+			}
+			h := blockedFilterHash(uint64(int64(k)))
+			hashes[n] = h
+			n++
+			start[((h>>32)&mask)>>shift+1]++
+		}
+		for s := 1; s <= blockedFilterStripes; s++ {
+			start[s] += start[s-1]
+		}
+		next := start
+		for _, h := range hashes[:n] {
+			s := ((h >> 32) & mask) >> shift
+			sorted[next[s]] = h
+			next[s]++
+		}
+		var pending uint64
+		for s := range blockedFilterStripes {
+			if start[s] != start[s+1] {
+				pending |= 1 << s
+			}
+		}
+		// Writers see the stripes in the same order: skip a stripe another
+		// writer holds and come back to it, rather than queue behind it.
+		// Wait only when every stripe left is held.
+		for pending != 0 {
+			waited := pending
+			for m := pending; m != 0; m &= m - 1 {
+				s := bits.TrailingZeros64(m)
+				if locks.stripes[s].TryLock() {
+					blockedFilterA
```

**File**: `pkg/common/bloomfilter/blockedfilter_probe_nosimd.go` (modified, +4/-0)
```diff
@@ -20,6 +20,10 @@ func blockedFilterAdd[T blockedFilterInt](blocks [][8]uint32, keys []T, nulls []
 	blockedFilterAddScalar(blocks, keys, nulls)
 }
 
+func blockedFilterAddHashes(blocks [][8]uint32, hashes []uint64) {
+	blockedFilterAddHashesScalar(blocks, hashes)
+}
+
 func blockedFilterTestHashes(blocks [][8]uint32, hashes []uint64, found []uint8) {
 	blockedFilterTestHashesScalar(blocks, hashes, found)
 }
```

**File**: `pkg/common/bloomfilter/blockedfilter_probe_simd_amd64.go` (modified, +16/-0)
```diff
@@ -45,6 +45,22 @@ func blockedFilterAddAVX2[T blockedFilterInt](blocks [][8]uint32, keys []T, null
 	}
 }
 
+// blockedFilterAddHashes is blockedFilterAdd for keys already hashed.
+func blockedFilterAddHashes(blocks [][8]uint32, hashes []uint64) {
+	if !blockedFilterAVX2 {
+		blockedFilterAddHashesScalar(blocks, hashes)
+		return
+	}
+	mask := uint64(len(blocks) - 1)
+	salt := archsimd.LoadUint32x8Array(&blockedFilterSalt)
+	one := archsimd.BroadcastUint32x8(1)
+	for _, h := range hashes {
+		b := &blocks[(h>>32)&mask]
+		bit := one.ShiftLeft(archsimd.BroadcastUint32x8(uint32(h)).Mul(salt).ShiftAllRight(27))
+		archsimd.LoadUint32x8Array(b).Or(bit).StoreArray(b)
+	}
+}
+
 // blockedFilterTestHashes checks a key's eight words as one AVX2 vector,
 // when the CPU has AVX2, and falls back to the scalar loop otherwise.
 func blockedFilterTestHashes(blocks [][8]uint32, hashes []uint64, found []uint8) {
```

**File**: `pkg/common/bloomfilter/blockedfilter_probe_simd_arm64.go` (modified, +17/-0)
```diff
@@ -42,6 +42,23 @@ func blockedFilterAdd[T blockedFilterInt](blocks [][8]uint32, keys []T, nulls []
 	}
 }
 
+// blockedFilterAddHashes is blockedFilterAdd for keys already hashed.
+func blockedFilterAddHashes(blocks [][8]uint32, hashes []uint64) {
+	mask := uint64(len(blocks) - 1)
+	saltLo := archsimd.LoadUint32x4(blockedFilterSalt[0:4])
+	saltHi := archsimd.LoadUint32x4(blockedFilterSalt[4:8])
+	one := archsimd.BroadcastUint32x4(1)
+	down := blockedFilterDown()
+	for _, h := range hashes {
+		b := &blocks[(h>>32)&mask]
+		hv := archsimd.BroadcastUint32x4(uint32(h))
+		bitLo := one.Shift(hv.Mul(saltLo).Shift(down).BitsToInt32())
+		bitHi := one.Shift(hv.Mul(saltHi).Shift(down).BitsToInt32())
+		archsimd.LoadUint32x4(b[0:4]).Or(bitLo).Store(b[0:4])
+		archsimd.LoadUint32x4(b[4:8]).Or(bitHi).Store(b[4:8])
+	}
+}
+
 // blockedFilterTestHashes checks a key's eight words as two NEON vectors: one
 // multiply and one per-lane shift make four bit masks at once.
 func blockedFilterTestHashes(blocks [][8]uint32, hashes []uint64, found []uint8) {
```

**File**: `pkg/common/bloomfilter/blockedfilter_test.go` (modified, +132/-0)
```diff
@@ -19,6 +19,7 @@ import (
 	"math/rand/v2"
 	"runtime"
 	"slices"
+	"sync"
 	"sync/atomic"
 	"testing"
 
@@ -417,3 +418,134 @@ func TestBlockedFilterEstimatesItsFalsePositiveRate(t *testing.T) {
 		})
 	}
 }
+
+// Striped adds from several writers set exactly the bits serial adds do,
+// whatever the order: in a filter of many blocks per stripe and in one of
+// fewer blocks than stripes, over several chunks of rows with NULLs.
+func TestBlockedFilterAddStripedMatchesSerial(t *testing.T) {
+	mp := mpool.MustNewZero()
+	// One type of each key width, and an unsigned one.
+	for _, oid := range []types.T{types.T_int8, types.T_int16, types.T_int32, types.T_int64, types.T_uint64} {
+		for _, size := range []int64{8 * 5000, 40} {
+			const writers, perWriter = 8, 5000
+			serial, shared := newTestBlockedFilter(t, size), newTestBlockedFilter(t, size)
+			vecs := make([]*vector.Vector, writers)
+			for w := range vecs {
+				vecs[w] = vector.NewVec(oid.ToType(), mp)
+				for i := 0; i < perWriter; i++ {
+					// Writers overlap on a third of their keys, and some rows are NULL.
+					key := int64(w*perWriter*2/3 + i)
+					require.NoError(t, vector.AppendAny(vecs[w], castTestKey(oid, key), i%97 == 0, mp))
+				}
+				require.True(t, serial.AddVector(vecs[w]))
+			}
+			var locks BlockedFilterLocks
+			var wg sync.WaitGroup
+			added := make([]bool, writers)
+			for w, vec := range vecs {
+				wg.Go(func() {
+					added[w] = shared.AddVectorStriped(vec, &locks, new(BlockedFilterScratch))
+				})
+			}
+			wg.Wait()
+			require.NotContains(t, added, false)
+			require.Equal(t, serial.blocks, shared.blocks, "%s, %d blocks", oid.String(), len(shared.blocks))
+			for _, vec := range vecs {
+				vec.Free(mp)
+			}
+		}
+	}
+	unsupported := vector.NewVec(types.T_varchar.ToType(), mp)
+	defer unsupported.Free(mp)
+	require.False(t, newTestBlockedFilter(t, 40).AddVectorStriped(unsupported, &BlockedFilterLocks{}, new(BlockedFilterScratch)))
+	var scratch BlockedFilterScratch
+	require.Equal(t, BlockedFilterScratchBytes, 8*(len(scratch.hashes)+len(scratch.sorted)))
+}
+
+// BenchmarkBlockedFilterAddWriters fills a filter of TPC-H Q7's size (10
+// sources of 1.2M orders keys) from 8192-row batches: by one writer, and by 10
+// writers sharing a mutex (AddVector) or the stripe locks (AddVectorStriped).
+func BenchmarkBlockedFilterAddWriters(b *testing.B) {
+	const perWriter, batch = 1_200_000, 8192
+	mp := mpool.MustNewZero()
+	rng := rand.New(rand.NewPCG(1, 1))
+	vecs := make([][]*vector.Vector, 10)
+	for w := range vecs {
+		for left := perWriter; left > 0; left -= batch {
+			vec := vector.NewVec(types.T_int64.ToType(), mp)
+			for range min(left, batch) {
+				if err := vector.AppendFixed(vec, rng.Int64(), false, mp); err != nil {
+					b.Fatal(err)
+				}
+			}
+			vecs[w] = append(vecs[w], vec)
+		}
+	}
+	for _, c := range []struct {
+		name    string
+		writers int
+		striped bool
+	}{{"writers=1/plain", 1, false}, {"writers=1/striped", 1, true}, {"writers=10/mutex", 10, false}, {"writers=10/striped", 10, true}} {
+		b.Run(c.name, func(b *testing.B) {
+			f, ok := NewBlockedFilter(int64(perWriter * len(vecs)))
+			if !ok {
+				b.Fatal("alloc")
+			}
+			defer f.Free()
+			var mu sync.Mutex
+			var locks BlockedFilterLocks
+			scratch := make([]BlockedFilterScratch, c.writers)
+			for b.Loop() {
+				clear(f.blocks)
+				var wg sync.WaitGroup
+				for w := range c.writers {
+					wg.Go(func() {
+						for _, vec := range vecs[w] {
+							if c.striped {
+								f.AddVectorStriped(vec, &locks, &scratch[w])
+								continue
+							}
+							mu.Lock()
+							f.AddVector(vec)
+							mu.Unlock()
+						}
+					})
+				}
+				wg.Wait()
+			}
+			b.ReportMetric(float64(b.Elapsed().Nanoseconds())/float64(b.N*c.writers*perWriter), "ns/key")
+		})
+	}
+	for _, w := range vecs {
+		for _, vec := range w {
+			vec.Free(mp)
+		}
+	}
+}
+
+// The vector add of hashed keys sets the bits the portable loop does.
+func TestBlockedFilterAddHashesMatchesScalar(t *testing.T) {
+	rng := rand.New(rand.NewPCG(3, 3))
+	hashes := make([]uint64, 20_000)
+	for i := range hashes {
+		hashes[i] = blockedFilterHash(rng.Uint64())
+	}
+	vec, scalar := newTestBlockedFilter(t, 5000), newTestBlockedFilter(t, 5000)
+	blockedFilterAddHashes(vec.blocks, hashes)
+	blockedFilterAddHashesScalar(scalar.blocks, hashes)
+	require.Equal(t, scalar.blocks, vec.blocks)
+}
+
+func castTestKey(oid types.T, v int64) any {
+	switch oid {
+	case types.T_int8:
+		return int8(v)
+	case types.T_int16:
+		return int16(v)
+	case types.T_int32:
+		return int32(v)
+	case types.T_uint64:
+		return uint64(v)
+	}
+	return v
+}
```

**File**: `pkg/sql/colexec/runtimefilter/local_domain.go` (modified, +79/-29)
```diff
@@ -18,6 +18,7 @@ import (
 	"context"
 	"math"
 	"sync"
+	"sync/atomic"
 	"time"
 
 	"github.com/matrixorigin/matrixone/pkg/common/bloomfilter"
@@ -58,7 +59,13 @@ type LocalDomainSnapshot struct {
 // LocalDomain owns one complete integer domain for one execution generation.
 // Compile closes it only after every source and probe scope has stopped.
 type LocalDomain struct {
-	mu            sync.Mutex
+	// mu guards the domain's state. Sources add keys to the filter under its
+	// read lock, all at once (see LocalDomainSource.AddVector); every state
+	// change takes the write lock, so none overlaps an add.
+	mu sync.RWMutex
+	// locks, set when the domain has more than one source, lets the sources
+	// add to the filter at the same time.
+	locks         *bloomfilter.BlockedFilterLocks
 	typ           types.T
 	peak          uint64
 	estimatedRows int64
@@ -85,10 +92,14 @@ type LocalDomain struct {
 	sealed     bool
 	closed     bool
 	err        error
-	nonempty   bool
-	buildRows  int64
-	buildTime  time.Duration
-	done       chan struct{}
+	// nonempty, buildRows and buildTime are updated by sources under the read
+	// lock. buildTime is the sum over sources of the time each spent adding,
+	// waits for stripe locks included, plus the seal: with sources that add
+	// at the same time it exceeds the elapsed time.
+	nonempty  atomic.Bool
+	buildRows atomic.Int64
+	buildTime atomic.Int64 // nanoseconds
+	done      chan struct{}
 }
 
 // LocalDomainBinding is immutable compile-owned routing metadata. It contains no
@@ -107,6 +118,10 @@ type LocalDomainBinding struct {
 type LocalDomainSource struct {
 	owner    *LocalDomain
 	complete bool
+	// scratch is this source's working memory for striped adds, from its
+	// first add until it completes. The domain's peak accounts for one per
+	// source.
+	scratch *bloomfilter.BlockedFilterScratch
 }
 
 func NewLocalDomain(typ types.T, rows int64, sources, probes int, maxProbeNDV float64) (*LocalDomain, uint64) {
@@ -130,6 +145,11 @@ func NewSizedLocalDomain(typ types.T, rows, filterKeys int64, sources, probes in
 		return nil, 0
 	}
 	peak := bytes + uint64(probes)*(LocalDomainBatchRows*9+256) + uint64(sources)*128
+	if sources > 1 {
+		// Sources that add at the same time share the stripe locks, and each
+		// holds a scratch of its own while it adds.
+		peak += bloomfilter.BlockedFilterLocksBytes + uint64(sources)*bloomfilter.BlockedFilterScratchBytes
+	}
 	if peak > LocalDomainQueryCap {
 		return nil, 0
 	}
@@ -390,6 +410,9 @@ func (d *LocalDomain) Begin(proc *process.Process, id, count int) (*LocalDomainS
 	if d.expected == 0 {
 		d.expected = count
 		d.sources = make([]*LocalDomainSource, count)
+		if count > 1 {
+			d.locks = new(bloomfilter.BlockedFilterLocks)
+		}
 	} else if d.expected != count {
 		return nil, moerr.NewInvalidStateNoCtx("inconsistent local domain source count")
 	}
@@ -423,44 +446,67 @@ func (p *LocalDomainSource) AddVector(ctx context.Context, vec *vector.Vector, r
 		return context.Cause(ctx)
 	}
 	d := p.owner
-	d.mu.Lock()
-	defer d.mu.Unlock()
+	// The sources of a domain (the copies of a join's hash build) add their
+	// keys at the same time: under the read lock, each stripe of the filter
+	// under its own lock, so one source's adds seldom wait for another's
+	// (TPC-H Q7's 10 builds of 1.2M keys each into one 16 MiB filter).
+	d.mu.RLock()
+	reason, err := p.addVectorShared(vec, rows)
+	d.mu.RUnlock()
+	if reason != LocalDomainActive {
+		d.mu.Lock()
+		if !d.closed {
+			d.disableLocked(reason)
+		}
+		d.mu.Unlock()
+	}
+	return err
+}
+
+// addVectorShared adds vec's keys under the domain's read lock. It returns the
+// reason to disable the domain for, or LocalDomainActive.
+func (p *LocalDomainSource) addVectorShared(vec *vector.Vector, rows int) (LocalDomainPassReason, error) {
+	d := p.owner
 	if p.complete || d.closed {
-		return moerr.NewInvalidStateNoCtx("local domain source is complete")
+		return LocalDomainActive, moerr.NewInvalidStateNoCtx("local domain source is complete")
 	}
 	if d.pass {
-		return nil
+		return LocalDomainActive, nil
 	}
 	if vec == nil || vec.GetType().Oid != d.typ || rows < 0 || rows > LocalDomainBatchRows ||
 		(!vec.IsConst() && vec.Length() != rows) || (vec.IsConst() && rows > 0 && vec.Length() == 0) {
-		d.disableLocked(LocalDomainUnsupported)
-		return nil
+		return LocalDomainUnsupported, nil
 	}
 	if rows == 0 || vec.IsConstNull() {
-		return nil
+		return LocalDomainActive, nil
 	}
 	keys := rows
 	if !vec.IsConst() {
 		keys -= vec.GetNulls().CountRange(0, uint64(rows))
 	}
-	d.buildRows += int64(keys)
-	if float64(d.buildRows)/d.maxProbeNDV >= d.maxPass {
+	if float64(d.buildRows.Add(int64(keys)))/d.maxProbeNDV >= d.maxPass {
 		// PASS needs no complete-domain proof. Stop optional work as soon
 		// as every target is already unprofitable; normal query work continues.
-		d.disableLocked(LocalDomainUnprofitable)
-		return nil
+		return LocalDomainUnprofitable, nil
 	}
 	start := ti
```

**File**: `pkg/sql/colexec/runtimefilter/local_domain_test.go` (modified, +101/-0)
```diff
@@ -176,6 +176,107 @@ func TestLocalDomainConcurrentSources(t *testing.T) {
 	require.Zero(t, g.Snapshot().Used)
 }
 
+// Sources add their keys at the same time, under the read lock: no key is
+// lost, and the observed count is exact. A Close racing the adds frees the
+// filter only once no add is running.
+func TestLocalDomainConcurrentSourcesDistinctKeys(t *testing.T) {
+	proc, g := localDomainTestProcess(t, 16<<20)
+	const sources, batches, perBatch = 8, 4, 500
+	d, peak := NewLocalDomain(types.T_int64, sources*batches*perBatch, sources, 1, 100_000_000)
+	t.Cleanup(d.Close)
+	vecs := make([][]*vector.Vector, sources)
+	for id := range vecs {
+		for b := range batches {
+			keys := make([]int64, perBatch)
+			for i := range keys {
+				keys[i] = int64(((id*batches+b)*perBatch + i) * 7)
+			}
+			vec := testutil.MakeInt64Vector(keys, nil, proc.Mp())
+			t.Cleanup(func() { vec.Free(proc.Mp()) })
+			vecs[id] = append(vecs[id], vec)
+		}
+	}
+	// The reservation covers a scratch for each source that adds at the same
+	// time, beside the filter and the stripe locks; one source needs neither.
+	filter, ok := bloomfilter.BlockedFilterBytes(sources * batches * perBatch)
+	require.True(t, ok)
+	const probe = LocalDomainBatchRows*9 + 256
+	require.Equal(t, filter+probe+sources*(128+bloomfilter.BlockedFilterScratchBytes)+bloomfilter.BlockedFilterLocksBytes, peak)
+	_, single := NewLocalDomain(types.T_int64, sources*batches*perBatch, 1, 1, 100_000_000)
+	require.Equal(t, filter+probe+128, single)
+	var wg sync.WaitGroup
+	failed := make([]error, sources)
+	for id := range sources {
+		wg.Go(func() {
+			p, err := d.Begin(proc, id, sources)
+			for _, vec := range vecs[id] {
+				if err == nil {
+					err = p.AddVector(proc.Ctx, vec, perBatch)
+				}
+			}
+			if err == nil {
+				p.Complete(false)
+			}
+			failed[id] = err
+		})
+	}
+	wg.Wait()
+	for _, err := range failed {
+		require.NoError(t, err)
+	}
+	require.Equal(t, peak, g.Snapshot().Used, "the sources' scratch is reserved while they add")
+	bloom, empty, err := d.Wait(proc.Ctx)
+	require.NoError(t, err)
+	require.False(t, empty)
+	for id := range vecs {
+		for _, vec := range vecs[id] {
+			mask := make([]uint8, perBatch)
+			require.True(t, bloom.TestFixedVectorInto(vec, mask))
+			for _, found := range mask {
+				require.Equal(t, uint8(1), found, "no key is lost")
+			}
+		}
+	}
+	rows, _, _ := d.Stats()
+	require.Equal(t, int64(sources*batches*perBatch), rows)
+	d.Close()
+	require.Zero(t, g.Snapshot().Used)
+
+	// A budget one byte short of the peak, scratch included, refuses the
+	// domain; the peak itself admits it.
+	for _, short := range []uint64{1, 0} {
+		tightProc, tight := localDomainTestProcess(t, peak-short)
+		bounded, _ := NewLocalDomain(types.T_int64, sources*batches*perBatch, sources, 1, 100_000_000)
+		t.Cleanup(bounded.Close)
+		_, err := bounded.Begin(tightProc, 0, sources)
+		require.NoError(t, err)
+		require.Equal(t, short != 0, bounded.AdmissionRefused())
+		require.Equal(t, short == 0, bounded.Enabled())
+		if short == 0 {
+			require.Equal(t, peak, tight.Snapshot().Used)
+		}
+	}
+
+	racing, _ := NewLocalDomain(types.T_int64, sources*batches*perBatch, sources, 1, 100_000_000)
+	t.Cleanup(racing.Close)
+	for id := range sources {
+		wg.Go(func() {
+			p, err := racing.Begin(proc, id, sources)
+			if err != nil {
+				return
+			}
+			for _, vec := range vecs[id] {
+				if p.AddVector(proc.Ctx, vec, perBatch) != nil {
+					return
+				}
+			}
+		})
+	}
+	racing.Close()
+	wg.Wait()
+	require.Zero(t, g.Snapshot().Used)
+}
+
 func TestLocalDomainCompletedCardinalityAdmission(t *testing.T) {
 	proc, _ := localDomainTestProcess(t, 16<<20)
 	// The estimate fails the 10% ratio. Actual completed keys may still qualify.
```

#### Recent Merged Pull Requests:
- **PR #34383** (2026-12-11): perf(test): reduce redundant UT Racing work (@XuPeng-SH)
- **PR #34382** (2026-12-11): fix(ci): roll out coverage native cache header fix (@XuPeng-SH)
- **PR #34381** (closed): perf(test): skip unused OPT simulation (@XuPeng-SH)
- **PR #34380** (2026-12-11): perf(runtimefilter): let a join-build domain's sources add keys at the same time (@zuyu)
- **PR #34378** (2026-12-11): [4.2-dev] test: isolate canceled delete cache deadlines (@XuPeng-SH)
- **PR #34377** (2026-12-11): perf(test): shorten single-runner UT racing critical paths (@XuPeng-SH)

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

## X. frontend): wait for source export cleanup on migration fallback

**RULE**:
When implementing operations in `pkg/frontend/migrate.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2bb2b16e`: frontend): wait for source export cleanup on migration fallback. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/frontend/migrate.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"time"
// A timed-out export may still be unwinding on the source CN when the Proxy
// resumes the original connection. Bound the request's wait for that unwind;
// an unresponsive lifecycle operation must not retain a connection forever.
const migrationRequestWaitTimeout = 10 * time.Second

	// exportInProgress distinguishes source export from reset, import and other
	// lifecycle operations. Only export permits an ordinary request to wait.
	exportInProgress bool
	// exportRequestPending reserves one request waiting for source export
	// cleanup. It does not grant session ownership. The timestamp is published
	// separately so the disconnect monitor can see the waiter without taking
	// the lifecycle lock.
	exportRequestPending   bool
	exportRequestStartedAt atomic.Int64
	// exportRequestWaitHook is test-only; it observes a request waiting for the
	// source export without allowing it to access the session concurrently.
	exportRequestWaitHook func(context.Context)
	return mc.beginOperationWithKind(ctx, false)
}

func (mc *migrateController) beginExportWithContext(ctx context.Context) (context.Context, bool) {
	return mc.beginOperationWithKind(ctx, true)
}

func (mc *migrateContro
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	return mc.startOperationLocked(ctx)
	if mc.closed || mc.inProgress || mc.requestInProgress {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2bb2b16e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
