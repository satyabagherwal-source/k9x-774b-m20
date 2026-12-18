# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: matrixorigin/matrixone Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin/matrixone",
  "source_url": "https://github.com/matrixorigin/matrixone",
  "source_version": "ece48ea4",
  "license": "Apache-2.0",
  "timestamp": "2026-12-18T15:45:17.072Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-matrixorigin-matrixone",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin/matrixone](https://github.com/matrixorigin/matrixone) (Revision: `ece48ea4`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-18T15:45:17.072Z`  
> **Learning ID**: `learn-github-matrixorigin-matrixone`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 65%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin/matrixone:

# Forensic Learning Record (Deep Inspection): matrixorigin/matrixone

> **Canonical Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-18T15:45:15.175Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `matrixorigin/matrixone`
- **Description**: AI-native HTAP database with Git-for-Data and built-in vector search, serving as the data and memory backbone for intelligent agents and applications.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 2075 stars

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
- **Issue #35172** (2026-12-18): **fix(python-sdk): keep rejected updates out of subsequent writes**
  *Symptoms*: ## What type of PR is this?  - [ ] API-change - [x] BUG - [ ] Improvement - [ ] Documentation - [ ] Feature - [ ] Test and CI - [ ] Code Refactoring  ## Which issue(s) this PR fixes:  Fixes #35169  ## What this PR does / why we need it:  After `q.update(value=100, text="bogus")` raises on enum validation, `q.update(text="blue").execute()` also writes the rejected `value=100`. A plain `q.execute()` can unexpectedly write instead of reading.  Stage each call's assignments and parameters locally. Only extend the existing lists and switch to UPDATE once construction succeeds. This preserves earlier successful calls, lazy SQL expression rendering and the original exception. No change to execution-time errors or retries.  - Both sync and async: 4 new regression tests failed before and passed after. Both servers returned `(1, 100, 'blue')` before and `(1, 2, 'blue')` after on two consecutive runs; the control row never changed. - Live probes and `scripts/run_contracts.py --suite core` on official 4.2.9 (`6c05e42`) and an embedded source build (`a9a7ec4e`): 45/45 each, zero skips. During validation `main` advanced to `ece48ea4`; the clients, workflow and agent-guidance trees are identical. Server evidence is for the tested revisions only. - Python 3.11.18 offline contracts on SQLAlchemy 1.4.54 / 2.0.43 / 2.1.10: 3,403 / 3,399 / 3,407 passed, zero skips. - Fatal flake8 checks, wheel/sdist build, Twine, diff checks and independent code review passed. This covers the SDK builder, not th

- **Issue #35171** (2026-12-18): **fix(iceberg): validate SQL placeholders in external engine environment commands**
  *Symptoms*: ## What type of PR is this?  - [ ] API-change - [x] BUG - [ ] Improvement - [ ] Documentation - [ ] Feature - [x] Test and CI - [ ] Code Refactoring  ## Which issue(s) this PR fixes:  Fixes #35170  ## What this PR does / why we need it:  A command named by `command_env` could omit `{sql}`. When a fixed response happened to match another engine, the standalone runner returned success without passing SQL to the reference command.  Resolve environment commands during preflight of an actual run and apply the existing placeholder rule before launching any engine. Keep `--validate-only` independent of local environment settings and preserve inline command precedence. The check enforces a literal placeholder. It cannot prove what an arbitrary shell command does with its arguments.  ### Verification  - The new self-test failed on main with `external runner accepted a command_env value without {sql}`. A two-engine fixture produced identical checksums and exit 0 on main. The candidate exited 1 before creating reports or starting the first engine. The positive fixture explicitly checks the SQL argument. - `make test-iceberg-external-templates` passed the 12 template scenarios, golden example and both runner self-tests with artifact checks. `TestGoldenRealScenarioExampleValidates` was also checked with verbose output. A resource-limited build failed and a separate run overlapped edits to the shell script and exited 2. Only the full rerun on the final files counted. Go used single-job con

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

### Incident Patch 1: `ee3dfa4c` (2026-12-17)
**Commit Message**: fix(frontend): reject out-of-range PITR timestamps before conversion (#35015)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Fixes #34615

## What this PR does / why we need it:

PITR could interpret a far-future restore request as a historical timestamp because the parsed time overflowed when converted to Unix nanoseconds. Check the exact signed 64-bit nanosecond bounds before conversion. Keep local-time parsing and the existing retention checks for representable timestamps.

Regression tests cover both bounds, malformed input, and early rejection before restore work or index catalog access. Embedded SQL tests verify that restore requests for 2611 and 2999 return a range error and leave the original row intact.

The embedded test now uses the shared single-CN fixture. It drops its PITR and database before closing the SQL client, so it can run alongside other embedded tests in the same process.

### Validation

- Reproduced the cluster conflict by running the load-inline and PITR tests in one process with native CGO.
- On `f4d520da6a`, `mo-cgo-te

**File**: `pkg/embed/pitr_timestamp_range_test.go` (added, +70/-0)
```diff
@@ -0,0 +1,70 @@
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
+package embed
+
+import (
+	"context"
+	"fmt"
+	"testing"
+	"time"
+
+	"github.com/stretchr/testify/require"
+)
+
+func TestPitrRejectsTimestampOutsideUnixNanoRange(t *testing.T) {
+	RunSingleCNBaseClusterTests(t, func(cluster Cluster) {
+		cn, err := cluster.GetCNService(0)
+		require.NoError(t, err)
+		db := recoverySQLClient(t, cn)
+		defer func() { require.NoError(t, db.Close()) }()
+		defer func() {
+			ctx, cancel := context.WithTimeout(context.Background(), time.Minute)
+			defer cancel()
+			for _, statement := range []string{
+				"drop pitr if exists pitr_timestamp_34615",
+				"drop database if exists pitr_timestamp_34615",
+			} {
+				_, err := db.ExecContext(ctx, statement)
+				require.NoError(t, err, statement)
+			}
+		}()
+
+		ctx, cancel := context.WithTimeout(t.Context(), 2*time.Minute)
+		defer cancel()
+		for _, statement := range []string{
+			"create database pitr_timestamp_34615",
+			"create pitr pitr_timestamp_34615 for database pitr_timestamp_34615 range 1 'h'",
+			"create table pitr_timestamp_34615.t (id int primary key)",
+			"insert into pitr_timestamp_34615.t values (7)",
+		} {
+			_, err := db.ExecContext(ctx, statement)
+			require.NoError(t, err, statement)
+		}
+		assertUnchanged := func(t *testing.T) {
+			t.Helper()
+			var id int
+			require.NoError(t, db.QueryRowContext(ctx, "select id from pitr_timestamp_34615.t").Scan(&id))
+			require.Equal(t, 7, id)
+		}
+		for _, input := range []string{"2611-07-05 11:14:26", "2999-01-01 00:00:00"} {
+			t.Run(input, func(t *testing.T) {
+				statement := fmt.Sprintf("restore database pitr_timestamp_34615 from pitr pitr_timestamp_34615 '%s'", input)
+				_, err := db.ExecContext(ctx, statement)
+				require.ErrorContains(t, err, "outside the range representable by UnixNano")
+				assertUnchanged(t)
+			})
+		}
+	})
+}
```

**File**: `pkg/frontend/index_relation_access_test.go` (modified, +28/-0)
```diff
@@ -214,6 +214,34 @@ func TestIndexRelationAccessCallerAndInternalScope(t *testing.T) {
 	require.Error(t, checkResolvedIndexRelation(body, index, index, "", 0))
 }
 
+func TestIndexRelationPitrTimestampOutsideUnixNanoRangeBeforeCatalog(t *testing.T) {
+	ctrl := gomock.NewController(t)
+	proc := testutil.NewProcess(t)
+	defer proc.Free()
+	proc.Ctx = defines.AttachAccountId(context.Background(), 0)
+	txnOp := mock_frontend.NewMockTxnOperator(ctrl)
+	txnOp.EXPECT().Txn().Return(txn.TxnMeta{}).AnyTimes()
+	storage := mock_frontend.NewMockEngine(ctrl)
+	lookupCalls := 0
+	storage.EXPECT().Database(gomock.Any(), "db", gomock.Any()).DoAndReturn(
+		func(context.Context, string, any) (engine.Database, error) {
+			lookupCalls++
+			return nil, errors.New("catalog lookup must not happen")
+		}).AnyTimes()
+	ses, _ := newObservedProtocolSession()
+	ses.SetFromRealUser(true)
+	ses.SetTenantInfo(&TenantInfo{Tenant: "sys", User: "reader", DefaultRole: "public"})
+	ses.txnHandler = InitTxnHandler("", storage, proc.Ctx, txnOp)
+	execCtx := &ExecCtx{reqCtx: proc.Ctx, ses: ses, proc: proc, input: &UserInput{}}
+	ses.txnCompileCtx = &TxnCompilerContext{execCtx: execCtx}
+
+	err := checkExplicitIndexTargetCatalog(execCtx, explicitIndexTarget{
+		database: "db", table: "t", pitrTimestamp: "2999-01-01 00:00:00",
+	})
+	require.ErrorContains(t, err, "outside the range representable by UnixNano")
+	require.Zero(t, lookupCalls)
+}
+
 func TestCloneIndexAdmissionRestoresSourceScopeOnError(t *testing.T) {
 	ctrl := gomock.NewController(t)
 	proc := testutil.NewProcess(t)
```

**File**: `pkg/frontend/pitr.go` (modified, +6/-1)
```diff
@@ -2323,7 +2323,12 @@ func doResolveTimeStamp(timeStamp string) (ts int64, err error) {
 	if err != nil {
 		return
 	}
-	ts = t.UTC().UnixNano()
+	utc := t.UTC()
+	if utc.Before(time.Unix(0, math.MinInt64)) || utc.After(time.Unix(0, math.MaxInt64)) {
+		err = moerr.NewInternalErrorNoCtxf("input timestamp %q is outside the range representable by UnixNano", timeStamp)
+		return
+	}
+	ts = utc.UnixNano()
 	return
 }
 
```

**File**: `pkg/frontend/pitr_test.go` (modified, +58/-0)
```diff
@@ -18,6 +18,7 @@ import (
 	"context"
 	"errors"
 	"fmt"
+	"math"
 	"strings"
 	"testing"
 	"time"
@@ -117,6 +118,63 @@ func Test_checkPitrInValidDurtion(t *testing.T) {
 	})
 }
 
+func TestDoResolveTimeStampUnixNanoRange(t *testing.T) {
+	loc, err := time.LoadLocation("Local")
+	require.NoError(t, err)
+	const layout = "2006-01-02 15:04:05"
+	minSecond := int64(math.MinInt64) / int64(time.Second)
+	maxSecond := int64(math.MaxInt64) / int64(time.Second)
+	formatSecond := func(sec int64) string {
+		return time.Unix(sec, 0).In(loc).Format(layout)
+	}
+	ordinary := "2024-03-02 01:02:03"
+	ordinaryTime, err := time.ParseInLocation(layout, ordinary, loc)
+	require.NoError(t, err)
+
+	for _, tc := range []struct {
+		name    string
+		input   string
+		want    int64
+		wantErr bool
+	}{
+		{name: "minimum representable second", input: formatSecond(minSecond), want: minSecond * int64(time.Second)},
+		{name: "below minimum", input: formatSecond(minSecond - 1), wantErr: true},
+		{name: "maximum representable second", input: formatSecond(maxSecond), want: maxSecond * int64(time.Second)},
+		{name: "above maximum", input: formatSecond(maxSecond + 1), wantErr: true},
+		{name: "ordinary local time", input: ordinary, want: ordinaryTime.UnixNano()},
+		{name: "issue overflow example", input: "2611-07-05 11:14:26", wantErr: true},
+		{name: "issue wrapped error example", input: "2999-01-01 00:00:00", wantErr: true},
+		{name: "ordinary future control", input: "2027-01-01 00:00:00", want: time.Date(2027, 1, 1, 0, 0, 0, 0, loc).UnixNano()},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			t.Logf("location %s, input %q", loc, tc.input)
+			got, err := doResolveTimeStamp(tc.input)
+			if tc.wantErr {
+				require.ErrorContains(t, err, "outside the range representable by UnixNano")
+				return
+			}
+			require.NoError(t, err)
+			require.Equal(t, tc.want, got)
+		})
+	}
+
+	_, err = doResolveTimeStamp("not-a-time")
+	var parseErr *time.ParseError
+	require.ErrorAs(t, err, &parseErr)
+}
+
+func TestRestorePitrRejectsTimestampOutsideUnixNanoRangeBeforeWork(t *testing.T) {
+	ses, bh, ctx := newPitrLifecycleTestSession(t)
+	_, err := doRestorePitr(ctx, ses, &tree.RestorePitr{
+		Level:        tree.RESTORELEVELDATABASE,
+		Name:         "pitr01",
+		DatabaseName: "db01",
+		TimeStamp:    "2999-01-01 00:00:00",
+	})
+	require.ErrorContains(t, err, "outside the range representable by UnixNano")
+	require.Empty(t, bh.executedSQLs)
+}
+
 func Test_checkPitrValidOrNot_AllowsExplicitCurrentAccountForScopedRestore(t *testing.T) {
 	tenant := &TenantInfo{
 		Tenant:   "acc01",
```

---

### Incident Patch 2: `a33ae98e` (2026-12-18)
**Commit Message**: perf(loopjoin): stage referenced probe columns and batch contiguous inner matches (#35103)

## What type of PR is this?

- [ ] API-change
- [ ] BUG
- [x] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Fixes #33652
Fixes #33729

## What this PR does / why we need it:

A generic LoopJoin used to stage every probe column for each condition
window, including wide payloads that only appear in the output. It now
stages just the referenced probe columns at their original positions.
Unknown expression shapes keep full staging.

For conditioned INNER joins, contiguous matches now use the existing
range copy. The scan stops at the first match that exceeds the row or
byte budget and resumes there. False and NULL predicates skip output
sizing. Isolated matches retain the single-row copy. PairCondition and
outer join bookkeeping are unchanged.

### Validation

- Native CGO with `make thirdparties`, then `mo-cgo-test -json -count=1
./pkg/sql/colexec/loopjoin` and the same command with `-race`. Both
passed on `89572a4fc0`. Formatting and `go vet
./pkg/sql/colexec/loopjoin` passed.
- The one-row byte budget regression check

**File**: `pkg/sql/colexec/loopjoin/condition_staging_range_test.go` (added, +599/-0)
```diff
@@ -0,0 +1,599 @@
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
+package loopjoin
+
+import (
+	"context"
+	"strings"
+	"testing"
+
+	"github.com/matrixorigin/matrixone/pkg/common/moerr"
+	"github.com/matrixorigin/matrixone/pkg/common/mpool"
+	"github.com/matrixorigin/matrixone/pkg/container/batch"
+	"github.com/matrixorigin/matrixone/pkg/container/types"
+	"github.com/matrixorigin/matrixone/pkg/container/vector"
+	"github.com/matrixorigin/matrixone/pkg/pb/plan"
+	"github.com/matrixorigin/matrixone/pkg/sql/colexec"
+	"github.com/matrixorigin/matrixone/pkg/sql/plan/function"
+	"github.com/matrixorigin/matrixone/pkg/testutil"
+	"github.com/matrixorigin/matrixone/pkg/vm/message"
+	"github.com/stretchr/testify/require"
+)
+
+func loopJoinIssueColumn(typ types.Type, rel, col int) *plan.Expr {
+	return &plan.Expr{
+		Typ: plan.Type{Id: int32(typ.Oid), Width: typ.Width, Scale: typ.Scale},
+		Expr: &plan.Expr_Col{Col: &plan.ColRef{
+			RelPos: int32(rel), ColPos: int32(col),
+		}},
+	}
+}
+
+func loopJoinIssuePredicate(
+	t testing.TB, name string, argTypes []types.Type, args ...*plan.Expr,
+) *plan.Expr {
+	t.Helper()
+	fr, err := function.GetFunctionByName(context.Background(), name, argTypes)
+	require.NoError(t, err)
+	return &plan.Expr{
+		Typ: plan.Type{Id: int32(types.T_bool)},
+		Expr: &plan.Expr_F{F: &plan.Function{
+			Args: args,
+			Func: &plan.ObjectRef{Obj: fr.GetEncodedOverloadID(), ObjName: name},
+		}},
+	}
+}
+
+func TestLoopJoinConditionStagesOnlyReferencedProbeColumns(t *testing.T) {
+	int32Type := types.T_int32.ToType()
+	varcharType := types.T_varchar.ToType()
+	for _, tc := range []struct {
+		name      string
+		condition func(testing.TB) *plan.Expr
+		expected  []int
+	}{
+		{
+			name: "nested and duplicate references",
+			condition: func(t testing.TB) *plan.Expr {
+				return loopJoinIssuePredicate(t, "and", []types.Type{types.T_bool.ToType(), types.T_bool.ToType()},
+					loopJoinIssuePredicate(t, "=", []types.Type{int32Type, int32Type},
+						loopJoinIssueColumn(int32Type, 0, 0), loopJoinIssueColumn(int32Type, 1, 0)),
+					loopJoinIssuePredicate(t, "=", []types.Type{int32Type, int32Type},
+						loopJoinIssueColumn(int32Type, 0, 2), loopJoinIssueColumn(int32Type, 0, 2)))
+			},
+			expected: []int{1, 0, 1, 0},
+		},
+		{
+			name: "constant without probe references",
+			condition: func(testing.TB) *plan.Expr {
+				return &plan.Expr{
+					Typ:  plan.Type{Id: int32(types.T_bool)},
+					Expr: &plan.Expr_Lit{Lit: &plan.Literal{Value: &plan.Literal_Bval{Bval: true}}},
+				}
+			},
+			expected: make([]int, 4),
+		},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			proc := testutil.NewProcessWithOwnedMPool(t, "", mpool.MustNewZero())
+			probe := batch.NewWithSize(4)
+			probe.Vecs[0] = testutil.MakeInt32Vector([]int32{7}, nil, proc.Mp())
+			probe.Vecs[1] = testutil.MakeVarcharVector([]string{strings.Repeat("x", 256)}, nil, proc.Mp())
+			probe.Vecs[2] = testutil.MakeInt32Vector([]int32{9}, nil, proc.Mp())
+			probe.Vecs[3] = testutil.MakeVarcharVector([]string{strings.Repeat("y", 256)}, nil, proc.Mp())
+			probe.SetRowCount(1)
+			build := makeInt32LoopJoinBatch(proc.Mp(), []int32{7, 7, 7})
+			join := &LoopJoin{
+				NonEqCond:  tc.condition(t),
+				LeftTypes:  []types.Type{int32Type, varcharType, int32Type, varcharType},
+				RightTypes: []types.Type{int32Type},
+			}
+			account := installLoopJoinTestAllocation(t, join)
+			require.NoError(t, join.Prepare(proc))
+			join.ctr.joinBat, join.ctr.cfs = colexec.NewJoinBatch(probe, proc.Mp())
+			calls := make([]int, len(join.ctr.cfs))
+			for i, cf := range join.ctr.cfs {
+				join.ctr.cfs[i] = func(dst, src *vector.Vector, row int64, count int) error {
+					calls[i]++
+					return cf(dst, src, row, count)
+				}
+			}
+
+			vec, window, end, err := join.ctr.evalConditionWindow(join, proc, probe, 0, build, 0)
+			require.NoError(t, err)
+			require.Nil(t, window)
+			require.Equal(t, build.RowCount(), end)
+			require.NotNil(t, vec)
+			require.Equal(t, build.RowCount(), join.ctr.joinBat.RowCount())
+			require.Len(t, join.ctr.joinBat.Vecs, len(probe.Vecs))
+			require.Equal(t, tc.expected, calls)
+			for col, expectedCalls := range tc.expected {
+				if expectedCalls > 0 {
+					require.Equal(t, build.RowCount(), join.ctr.joinBat.Vecs[col].Length())
+				} else {
+					require.Zero(t, join.ctr.joinBat.Vecs[col].Length())
+				}
+			}
+
+			join.Free(proc, false, nil)
+			probe.Clean
```

**File**: `pkg/sql/colexec/loopjoin/join.go` (modified, +18/-11)
```diff
@@ -79,18 +79,25 @@ func (loopJoin *LoopJoin) Prepare(proc *process.Process) error {
 		loopJoin.OpAnalyzer.Reset()
 	}
 
-	if loopJoin.PairCondition == nil && loopJoin.NonEqCond != nil && loopJoin.ctr.expr == nil {
-		var execs []colexec.ExpressionExecutor
-		execs, err = hashbuild.NewExpressionExecutors(
-			proc,
-			[]*plan.Expr{loopJoin.NonEqCond},
-			loopJoin.allocationAccount,
-			loopJoin.OwnsConstantFilterDiagnostics,
-		)
-		if err != nil {
-			return err
+	if loopJoin.PairCondition == nil && loopJoin.NonEqCond != nil {
+		loopJoin.ctr.conditionProbeCols = nil
+		if columns, safe := conditionProbeColumns(
+			loopJoin.NonEqCond, len(loopJoin.LeftTypes), len(loopJoin.RightTypes)); safe {
+			loopJoin.ctr.conditionProbeCols = columns
+		}
+		if loopJoin.ctr.expr == nil {
+			var execs []colexec.ExpressionExecutor
+			execs, err = hashbuild.NewExpressionExecutors(
+				proc,
+				[]*plan.Expr{loopJoin.NonEqCond},
+				loopJoin.allocationAccount,
+				loopJoin.OwnsConstantFilterDiagnostics,
+			)
+			if err != nil {
+				return err
+			}
+			loopJoin.ctr.expr = execs[0]
 		}
-		loopJoin.ctr.expr = execs[0]
 	}
 	return err
 }
```

**File**: `pkg/sql/colexec/loopjoin/probe.go` (modified, +165/-3)
```diff
@@ -15,6 +15,8 @@
 package loopjoin
 
 import (
+	"sort"
+
 	"github.com/matrixorigin/matrixone/pkg/common/moerr"
 	"github.com/matrixorigin/matrixone/pkg/container/batch"
 	"github.com/matrixorigin/matrixone/pkg/container/vector"
@@ -92,6 +94,37 @@ func (ctr *container) admittedJoinedRows(
 	return count
 }
 
+// admittedConditionedInnerRun returns the admitted match prefix and the next
+// row to process. A nonmatch is consumed; an unadmitted match remains at next.
+func (ctr *container) admittedConditionedInnerRun(
+	ap *LoopJoin,
+	inBat *batch.Batch,
+	probeRow int,
+	buildBat *batch.Batch,
+	values vector.FunctionParameterWrapper[bool],
+	windowStart, windowEnd, start, currentRows int,
+) (admitted, matches, next int) {
+	usedBytes := 0
+	for next = start; next < windowEnd; next++ {
+		match, _ := conditionMatchAt(values, next-windowStart)
+		if !match {
+			next++
+			break
+		}
+		if matches == 0 {
+			usedBytes = ctr.resBat.Size()
+		}
+		matches++
+		rowBytes := ctr.joinedRowBytes(ap, inBat, probeRow, buildBat, next)
+		if !ctr.canAppendRow(currentRows+admitted, usedBytes, rowBytes) {
+			break
+		}
+		usedBytes += rowBytes
+		admitted++
+	}
+	return admitted, matches, next
+}
+
 func (ctr *container) appendJoinedRange(
 	ap *LoopJoin,
 	proc *process.Process,
@@ -175,6 +208,106 @@ func (ctr *container) appendMarkRow(
 	return nil
 }
 
+// conditionProbeColumns returns the probe slots referenced by expression shapes
+// whose complete column closure is known. Other shapes use full staging.
+func conditionProbeColumns(expr *plan.Expr, probeColumns, buildColumns int) ([]int, bool) {
+	if expr == nil {
+		return nil, false
+	}
+	refs := make(map[int]struct{})
+	var visit func(*plan.Expr) bool
+	visit = func(current *plan.Expr) bool {
+		if current == nil {
+			return false
+		}
+		switch node := current.Expr.(type) {
+		case *plan.Expr_Col:
+			if node.Col == nil {
+				return false
+			}
+			pos := int(node.Col.ColPos)
+			switch node.Col.RelPos {
+			case 0:
+				if pos < 0 || pos >= probeColumns {
+					return false
+				}
+				refs[pos] = struct{}{}
+			case 1:
+				if pos < 0 || pos >= buildColumns {
+					return false
+				}
+			default:
+				return false
+			}
+			return true
+		case *plan.Expr_Lit:
+			return node.Lit != nil
+		case *plan.Expr_P:
+			return node.P != nil
+		case *plan.Expr_V:
+			return node.V != nil
+		case *plan.Expr_T:
+			return node.T != nil
+		case *plan.Expr_F:
+			if node.F == nil {
+				return false
+			}
+			for _, arg := range node.F.Args {
+				if !visit(arg) {
+					return false
+				}
+			}
+			return true
+		case *plan.Expr_List:
+			if node.List == nil {
+				return false
+			}
+			for _, item := range node.List.List {
+				if !visit(item) {
+					return false
+				}
+			}
+			return true
+		default:
+			return false
+		}
+	}
+	if !visit(expr) {
+		return nil, false
+	}
+	columns := make([]int, 0, len(refs))
+	for pos := range refs {
+		columns = append(columns, pos)
+	}
+	sort.Ints(columns)
+	return columns, true
+}
+
+func (ctr *container) setConditionBatchValues(inBat *batch.Batch, probeRow int, length int) error {
+	selective := ctr.conditionProbeCols != nil &&
+		len(ctr.joinBat.Vecs) == len(inBat.Vecs) && len(ctr.cfs) == len(inBat.Vecs)
+	if selective {
+		for _, pos := range ctr.conditionProbeCols {
+			if pos < 0 || pos >= len(inBat.Vecs) {
+				selective = false
+				break
+			}
+		}
+	}
+	if !selective {
+		return colexec.SetJoinBatchValues(
+			ctr.joinBat, inBat, int64(probeRow), length, ctr.cfs)
+	}
+	for _, pos := range ctr.conditionProbeCols {
+		if err := ctr.cfs[pos](
+			ctr.joinBat.Vecs[pos], inBat.Vecs[pos], int64(probeRow), length); err != nil {
+			return err
+		}
+	}
+	ctr.joinBat.SetRowCount(length)
+	return nil
+}
+
 func (ctr *container) evalConditionWindow(
 	ap *LoopJoin,
 	proc *process.Process,
@@ -214,8 +347,7 @@ func (ctr *container) evalConditionWindow(
 			window = nil
 		}
 	}()
-	if err = colexec.SetJoinBatchValues(
-		ctr.joinBat, inBat, int64(probeRow), end-start, ctr.cfs); err != nil {
+	if err = ctr.setConditionBatchValues(inBat, probeRow, end-start); err != nil {
 		return nil, nil, 0, err
 	}
 	vec, err = ctr.expr.Eval(
@@ -604,9 +736,38 @@ func (ctr *container) probe(
 						}
 						windowStart := ctr.condStart
 						values := vector.GenerateFunctionFixedTypeParameter[bool](vec)
-						for ; row < windowEnd; row++ {
+						for row < windowEnd {
+							if ap.JoinType == plan.Node_INNER && ctr.expr != nil && ap.PairCondition == nil {
+								admitted, matches, next := ctr.admittedConditionedInnerRun(
+									ap, inbat, i, bat, values, windowStart, windowEnd, row, rowCountIncrease)
+								if matches == 0 {
+									row = next
+									continue
+								}
+								if admitted == 0 {
+									ctr.yieldProbe(result, rowCountIncrease, i, idx, row, matched)
+									return nil
+								}
+								if matches == 1 {
+									err = ctr.appendJoinedRow(ap, proc, inbat, i, bat, row)
+								} else {
+									err = c
```

**File**: `pkg/sql/colexec/loopjoin/types.go` (modified, +5/-1)
```diff
@@ -127,7 +127,10 @@ type container struct {
 	joinBat  *batch.Batch
 	expr     colexec.ExpressionExecutor
 	cfs      []func(*vector.Vector, *vector.Vector, int64, int) error
-	mp       *message.JoinMap
+	// conditionProbeCols is nil when the expression shape is not known to be
+	// safe for selective staging. A non-nil empty slice means no probe refs.
+	conditionProbeCols []int
+	mp                 *message.JoinMap
 
 	// FULL OUTER JOIN bookkeeping. rightRowsMatched is a flat bitmap over
 	// all build rows; bit i is set when build row i matched at least one
@@ -353,6 +356,7 @@ func (ctr *container) cleanNonEqCondExecutor() {
 		ctr.expr = nil
 	}
 	ctr.expr = nil
+	ctr.conditionProbeCols = nil
 }
 
 func (ctr *container) cleanHashMap() {
```

---

### Incident Patch 3: `832306a4` (2026-12-18)
**Commit Message**: fix(sql): handle ISCP discovery lag and restore standalone RC retries (#35080)

## What type of PR is this?

- [x] BUG
- [x] Test and CI

## Which issue(s) this PR fixes

Follow-up to the [ALTER COPY failure on
#34004](https://github.com/matrixorigin/matrixone/actions/runs/50214131693/job/154865719365)
and [the same failure on
#35013](https://github.com/matrixorigin/matrixone/actions/runs/50217962106/job/154878425950).
Also addresses recovery test instability seen on
[#35061](https://github.com/matrixorigin/matrixone/actions/runs/50217841672/job/154880106609).

## What this PR does / why we need it

- Keep each observed ISCP owner pending until its consumer drain
succeeds. If its query address is missing, request an asynchronous
inventory refresh and retry that owner within the same readiness
deadline. A retryable RPC response can install a fence while a consumer
is still running. Confirm the drain before reading the next assignment.
Persistent absence or unavailability fails closed and unwinds tracked
fences.
- Fence the captured and currently published executor under the same
lock used for registration. Cancel and wait for both generations outside
that lock. Later generations inh

**File**: `pkg/fileservice/disk_cache_prefetch_range_test.go` (modified, +4/-0)
```diff
@@ -2090,6 +2090,10 @@ func TestFillProbeFlightBytesWithinBudget(t *testing.T) {
 // first part at the block the read needs.
 func TestFillProbeSplitStartsAtJoinedReadBlock(t *testing.T) {
 	fs, _, data := newObjectSplitFS(t, objectSplitConfig{parts: 2, min: 128 << 10}, 300<<10)
+	// The busy fill takes the background slot. Leave one foreground slot so
+	// storage observes admission order even if the lead goroutine is preempted
+	// between acquiring room and calling Read.
+	limitRoom(t, fs.server, 2, 1)
 	probeBusy(t, fs)
 	starts := &startRecorder{ObjectStorage: fs.server.raw}
 	fs.server.raw = starts
```

**File**: `pkg/iscp/runtime_cancel.go` (modified, +40/-17)
```diff
@@ -68,9 +68,8 @@ func UnregisterExecutorRuntime(cnUUID string, exec *ISCPTaskExecutor) {
 	if cnUUID == "" || exec == nil {
 		return
 	}
-	if current, ok := iscpExecutors.Load(cnUUID); ok && current == exec {
-		iscpExecutors.Delete(cnUUID)
-	}
+	// A late unregister must never remove a replacement generation.
+	iscpExecutors.CompareAndDelete(cnUUID, exec)
 }
 
 func GetExecutorRuntime(cnUUID string) (*ISCPTaskExecutor, bool) {
@@ -227,17 +226,34 @@ func (exec *ISCPTaskExecutor) isJobFencedLocked(key JobRuntimeKey, now time.Time
 
 // InstallJobFence upserts both the executor-local and generation-independent CN fence.
 func (exec *ISCPTaskExecutor) InstallJobFence(key JobRuntimeKey, ttl time.Duration) {
+	exec.installJobFence(key, ttl)
+}
+
+// installJobFence returns the generation published at fence installation.
+// Registration takes the same lock, so an earlier replacement is fenced here
+// and a later one inherits the CN fence before it can admit consumers.
+func (exec *ISCPTaskExecutor) installJobFence(key JobRuntimeKey, ttl time.Duration) *ISCPTaskExecutor {
 	if exec == nil || ttl <= 0 {
-		return
+		return exec
 	}
 	now := time.Now()
 	fence := JobFence{ExpireAt: now.Add(ttl)}
+	current := exec
 	if exec.cnUUID != "" {
 		cnJobFences.Lock()
 		defer cnJobFences.Unlock()
 		cleanupExpiredCNJobFencesLocked(now)
 		cnJobFences.fences[cnJobFenceKey{CNUUID: exec.cnUUID, JobRuntimeKey: key}] = fence
+		if registered, ok := GetExecutorRuntime(exec.cnUUID); ok && registered != exec {
+			current = registered
+			current.installLocalJobFence(key, fence)
+		}
 	}
+	exec.installLocalJobFence(key, fence)
+	return current
+}
+
+func (exec *ISCPTaskExecutor) installLocalJobFence(key JobRuntimeKey, fence JobFence) {
 	exec.runtimeMu.Lock()
 	exec.ensureRuntimeMapsLocked()
 	exec.fencedJobs[key] = fence
@@ -255,17 +271,32 @@ func (exec *ISCPTaskExecutor) CancelAndDrainJobConsumer(
 		return nil
 	}
 	key := NewJobRuntimeKey(accountID, tableID, jobName, jobID)
+	current := exec.installJobFence(key, RollbackFenceTTL())
+	// Never hold the registry lock across cancellation callbacks or waits.
+	handles := exec.cancelJobConsumers(key)
+	if current != exec {
+		handles = append(handles, current.cancelJobConsumers(key)...)
+	}
+
+	for _, h := range handles {
+		select {
+		case <-h.done:
+		case <-ctx.Done():
+			return ctx.Err()
+		}
+	}
+	return nil
+}
+
+func (exec *ISCPTaskExecutor) cancelJobConsumers(key JobRuntimeKey) []*RunningJobConsumer {
 	groupKey := key.consumerGroupKey()
 	cancelErr := moerr.NewInternalErrorNoCtx("iscp job consumer canceled")
-
-	ttl := RollbackFenceTTL()
-	exec.InstallJobFence(key, ttl)
 	exec.runtimeMu.Lock()
 	exec.ensureRuntimeMapsLocked()
 	handles := make([]*RunningJobConsumer, 0, 1)
 	if byJobID := exec.runningConsumers[groupKey]; byJobID != nil {
 		for runningJobID, h := range byJobID {
-			if jobID != 0 && runningJobID != jobID {
+			if key.JobID != 0 && runningJobID != key.JobID {
 				continue
 			}
 			handles = append(handles, h)
@@ -278,15 +309,7 @@ func (exec *ISCPTaskExecutor) CancelAndDrainJobConsumer(
 		}
 	}
 	exec.runtimeMu.Unlock()
-
-	for _, h := range handles {
-		select {
-		case <-h.done:
-		case <-ctx.Done():
-			return ctx.Err()
-		}
-	}
-	return nil
+	return handles
 }
 
 func (exec *ISCPTaskExecutor) RemoveJobFence(key JobRuntimeKey) {
```

**File**: `pkg/iscp/runtime_cancel_test.go` (modified, +44/-0)
```diff
@@ -580,3 +580,47 @@ func mustEncodeRuntimeJobSpec(t *testing.T) []byte {
 	require.NoError(t, err)
 	return encodeJSONRows(t, []string{spec})[0]
 }
+
+func TestCNJobFenceDrainsPublishedReplacementBeforeReturning(t *testing.T) {
+	synctest.Test(t, func(t *testing.T) {
+		const cn = "drain-published-replacement"
+		key := NewJobRuntimeKey(1, 2, "index_replaced", 7)
+		old, current, next := newRuntimeTestExecutor(), newRuntimeTestExecutor(), newRuntimeTestExecutor()
+		old.cnUUID, current.cnUUID, next.cnUUID = cn, cn, cn
+		defer func() {
+			RemoveCNJobFence(cn, key)
+			UnregisterExecutorRuntime(cn, current)
+			UnregisterExecutorRuntime(cn, next)
+		}()
+		RegisterExecutorRuntime(cn, old)
+		RegisterExecutorRuntime(cn, current)
+		UnregisterExecutorRuntime(cn, old)
+		consumer, cancel := context.WithCancel(t.Context())
+		defer cancel()
+		h, ok := current.RegisterRunningConsumer(key, key.JobID, 1, cancel, nil)
+		require.True(t, ok)
+		ctx, stop := context.WithCancel(t.Context())
+		defer stop()
+		done := make(chan error, 1)
+		go func() {
+			done <- old.CancelAndDrainJobConsumer(ctx, key.AccountID, key.TableID, key.JobName, key.JobID)
+		}()
+		synctest.Wait()
+		require.ErrorIs(t, consumer.Err(), context.Canceled)
+		select {
+		case <-done:
+			t.Fatal("drain returned before the replacement consumer exited")
+		default:
+		}
+		// Registration must be able to proceed while the drain waits, and a
+		// later generation must inherit the fence before admitting consumers.
+		RegisterExecutorRuntime(cn, next)
+		_, ok = next.RegisterRunningConsumer(key, key.JobID, 2, func() {}, nil)
+		require.False(t, ok)
+		current.UnregisterRunningConsumer(h)
+		require.NoError(t, <-done)
+		old.RemoveJobFence(key)
+		require.False(t, next.IsJobFenced(key))
+		require.False(t, old.RenewJobFence(key, time.Minute))
+	})
+}
```

**File**: `pkg/logservice/bootstrap_queue_recovery_33008_test.go` (modified, +3/-2)
```diff
@@ -34,6 +34,7 @@ import (
 )
 
 func TestDynamicBootstrapRecoversLostRepliesWithTwoRaftVoters(t *testing.T) {
+	acquireRecoveryCluster(t)
 	const shard = 77
 	ctx, cancel := context.WithTimeout(t.Context(), 35*time.Second)
 	defer cancel()
@@ -44,7 +45,7 @@ func TestDynamicBootstrapRecoversLostRepliesWithTwoRaftVoters(t *testing.T) {
 		configs[i] = getServiceTestConfig()
 		// Disk-backed Raft needs room for race-runner scheduling delays
 		// when both surviving voters are required for quorum.
-		configs[i].RTTMillisecond = 100
+		configs[i].RTTMillisecond = recoveryRTTMillis
 		configs[i].DataDir = t.TempDir()
 		configs[i].SnapshotExportDir = filepath.Join(configs[i].DataDir, "export")
 		configs[i].FS = vfs.Default
@@ -152,7 +153,7 @@ func TestDynamicBootstrapRecoversLostRepliesWithTwoRaftVoters(t *testing.T) {
 		entry := getTestUserEntry()
 		entry[len(entry)-1] = byte(i + 1)
 		var lsn uint64
-		waitForRecovery(t, ctx, "write and peer read through the surviving cohort", 9*time.Second, time.Second, func(attempt context.Context) bool {
+		waitForRecovery(t, ctx, "write and peer read through the surviving cohort", 9*time.Second, raftAttemptTimeout, func(attempt context.Context) bool {
 			if lsn == 0 {
 				var err error
 				lsn, err = writer.store.append(attempt, shard, entry)
```

**File**: `pkg/logservice/quorum_handoff_33008_test.go` (modified, +2/-1)
```diff
@@ -46,6 +46,7 @@ func (c *handoffHeartbeatClient) SendLogHeartbeat(ctx context.Context, hb pb.Log
 // The Start was delivered while A/B had quorum. C must reopen its configured
 // local voter after B fails, without another read from the now unavailable HA.
 func TestDeliveredExistingHAKeeperStartRestoresQuorum(t *testing.T) {
+	acquireRecoveryCluster(t)
 	ctx, cancel := context.WithTimeout(context.Background(), 60*time.Second)
 	defer cancel()
 	var configs [3]Config
@@ -54,7 +55,7 @@ func TestDeliveredExistingHAKeeperStartRestoresQuorum(t *testing.T) {
 	seeds := make([]string, 0, len(configs))
 	for i := range configs {
 		configs[i] = getServiceTestConfig()
-		configs[i].RTTMillisecond = 100
+		configs[i].RTTMillisecond = recoveryRTTMillis
 		configs[i].DataDir = t.TempDir()
 		configs[i].SnapshotExportDir = filepath.Join(configs[i].DataDir, "exported-snapshot")
 		configs[i].FS = vfs.Default
```

**File**: `pkg/logservice/recovery_33008_test.go` (modified, +3/-10)
```diff
@@ -28,7 +28,6 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/hakeeper"
 	pb "github.com/matrixorigin/matrixone/pkg/pb/logservice"
 	"github.com/matrixorigin/matrixone/pkg/pb/metadata"
-	"github.com/matrixorigin/matrixone/pkg/testutil/clusteradmission"
 	"github.com/stretchr/testify/require"
 )
 
@@ -44,14 +43,7 @@ func TestRecoverConfiguredReplicaDespiteStaleStartupView(t *testing.T) {
 
 func testRecoverExistingReplicaWithoutRetiredStore(t *testing.T, staleStartupView bool) {
 	t.Helper()
-	// This disk-backed three-store fixture needs an uninterrupted Raft quorum.
-	// Share the embedded-cluster admission budget instead of competing with
-	// pooled cluster startups, which can deliver several elections' worth of
-	// queued ticks together under coverage. Keep the recovery deadline scoped
-	// to the scenario, after admission, and release only after service cleanup.
-	lease, err := clusteradmission.Acquire(t.Context(), clusteradmission.Exclusive)
-	require.NoError(t, err)
-	t.Cleanup(func() { require.NoError(t, lease.Release()) })
+	acquireRecoveryCluster(t)
 	ctx, cancel := context.WithTimeout(context.Background(), 50*time.Second)
 	defer cancel()
 	var configs [3]Config
@@ -60,7 +52,7 @@ func testRecoverExistingReplicaWithoutRetiredStore(t *testing.T, staleStartupVie
 	seeds := make([]string, 0, len(configs))
 	for i := range configs {
 		configs[i] = getServiceTestConfig()
-		configs[i].RTTMillisecond = 100
+		configs[i].RTTMillisecond = recoveryRTTMillis
 		configs[i].DataDir = t.TempDir()
 		configs[i].SnapshotExportDir = filepath.Join(configs[i].DataDir, "exported-snapshot")
 		configs[i].FS = vfs.Default
@@ -164,6 +156,7 @@ func testRecoverExistingReplicaWithoutRetiredStore(t *testing.T, staleStartupVie
 	c = services[2]
 	require.True(t, c.store.nh.HasNodeInfo(1, 13))
 	if staleStartupView {
+		waitForRecoveryPeers(t, ctx, []*Service{a, c})
 		// Gossip can omit a newly committed voter. A quorum-backed check
 		// prevents that stale view from permanently skipping its local files.
 		require.False(t, c.store.isSkippedZombie(1, 13))
```

**File**: `pkg/logservice/recovery_fixture_33008_test.go` (modified, +19/-1)
```diff
@@ -22,6 +22,8 @@ import (
 	"time"
 
 	pb "github.com/matrixorigin/matrixone/pkg/pb/logservice"
+	"github.com/matrixorigin/matrixone/pkg/testutil/clusteradmission"
+	"github.com/stretchr/testify/require"
 )
 
 func (l *store) isSkippedZombie(shardID, replicaID uint64) bool {
@@ -31,11 +33,27 @@ func (l *store) isSkippedZombie(shardID, replicaID uint64) bool {
 	return ok
 }
 
+// Give disk-backed voters room to process delayed ticks without repeatedly
+// starting elections under instrumentation. Keep the phase deadlines fixed.
+const recoveryRTTMillis = 200
+
+func acquireRecoveryCluster(t *testing.T) {
+	t.Helper()
+	// This disk-backed three-store fixture needs an uninterrupted Raft quorum.
+	// Share the embedded-cluster admission budget instead of competing with
+	// pooled cluster startups, which can deliver several elections' worth of
+	// queued ticks together under coverage. Keep the recovery deadline scoped
+	// to the scenario, after admission, and release only after service cleanup.
+	lease, err := clusteradmission.Acquire(t.Context(), clusteradmission.Exclusive)
+	require.NoError(t, err)
+	t.Cleanup(func() { require.NoError(t, lease.Release()) })
+}
+
 // waitForRecovery runs each probe synchronously so a timeout cannot leave a
 // callback using a service after test cleanup has started.
 // raftAttemptTimeout bounds one attempt of a probe that needs a Raft quorum
 // round trip: a proposal, or a linearizable read such as a membership query.
-// Dragonboat counts the deadline in ticks of RTTMillisecond (100ms in these
+// Dragonboat counts the deadline in ticks of RTTMillisecond (200ms in these
 // tests), and a loaded runner delivers ticks in bursts. A few hundred
 // milliseconds can then expire before the leader has written, replicated and
 // applied an entry that does commit, on every attempt. A probe that fails
```

**File**: `pkg/sql/compile/iscp_util.go` (modified, +42/-26)
```diff
@@ -251,6 +251,7 @@ func drainIndexCdcTaskConsumer(
 	readyCtx, cancel := context.WithTimeout(c.proc.Ctx, iscpDrainReadyTimeout)
 	defer cancel()
 	var runnerCN string
+	var pendingRunner bool
 	fencedRunners := make(map[string]struct{})
 	fencedTargets := newISCPDrainTargetSet()
 	txnOp := c.proc.GetTxnOperator()
@@ -337,27 +338,31 @@ func drainIndexCdcTaskConsumer(
 		if readyCtx.Err() != nil {
 			return cleanupAfterFailure(notReadyErr(), nil)
 		}
-		// The daemon-task assignment is independent of the DDL transaction.
-		// Use a fresh internal transaction on every attempt so a runner handoff
-		// after the DDL snapshot can be observed.
-		runnerCN, err = iscpGetTaskRunnerFunc(readyCtx, c.proc.GetService(), nil)
-		if err != nil {
+		// A task handoff does not stop the previous owner's consumers. Keep
+		// retrying the observed owner until it drains, even if its address is
+		// missing or the RPC installed a fence but could not confirm quiescence.
+		if !pendingRunner {
+			// Read the assignment in a fresh transaction after each successful drain.
+			runnerCN, err = iscpGetTaskRunnerFunc(readyCtx, c.proc.GetService(), nil)
+			if err != nil {
+				if readyCtx.Err() != nil {
+					return cleanupAfterFailure(notReadyErr(), nil)
+				}
+				return cleanupAfterFailure(err, nil)
+			}
 			if readyCtx.Err() != nil {
 				return cleanupAfterFailure(notReadyErr(), nil)
 			}
-			return cleanupAfterFailure(err, nil)
-		}
-		if readyCtx.Err() != nil {
-			return cleanupAfterFailure(notReadyErr(), nil)
-		}
-		if runnerCN == "" {
-			runnerCN = c.proc.GetService()
-		}
-		// A successful drain is not the ownership linearization point: the daemon
-		// task can move while the request is in flight. Converge only after a
-		// fresh runner read observes an owner this DDL already fenced.
-		if _, ok := fencedRunners[runnerCN]; ok {
-			break
+			if runnerCN == "" {
+				runnerCN = c.proc.GetService()
+			}
+			// A successful drain is not the ownership linearization point: the daemon
+			// task can move while the request is in flight. Converge only after a
+			// fresh runner read observes an owner this DDL already fenced.
+			if _, ok := fencedRunners[runnerCN]; ok {
+				break
+			}
+			pendingRunner = true
 		}
 
 		var target iscpDrainTarget
@@ -394,6 +399,11 @@ func drainIndexCdcTaskConsumer(
 			if readyCtx.Err() != nil {
 				return cleanupAfterFailure(notReadyErr(), nil)
 			}
+			if queryAddress == "" {
+				// No RPC was sent on this attempt. Preserve any earlier fences.
+				waitForISCPReadiness(readyCtx)
+				continue
+			}
 			target = iscpDrainTarget{
 				runnerCN:     runnerCN,
 				qc:           qc,
@@ -417,18 +427,13 @@ func drainIndexCdcTaskConsumer(
 				if readyCtx.Err() != nil {
 					return cleanupAfterFailure(notReadyErr(), nil)
 				}
-				timer := time.NewTimer(iscpDrainRetryInterval)
-				select {
-				case <-readyCtx.Done():
-					timer.Stop()
-					return cleanupAfterFailure(notReadyErr(), nil)
-				case <-timer.C:
-				}
+				waitForISCPReadiness(readyCtx)
 				continue
 			}
 		}
 
 		fencedRunners[runnerCN] = struct{}{}
+		pendingRunner = false
 		addFencedTarget(target)
 
 		// Start a new bounded readiness generation after every successful drain.
@@ -673,6 +678,17 @@ func (l iscpJobFenceLease) Stop() {
 	}
 }
 
+func waitForISCPReadiness(ctx context.Context) {
+	timer := time.NewTimer(iscpDrainRetryInterval)
+	defer timer.Stop()
+	select {
+	case <-ctx.Done():
+	case <-timer.C:
+	}
+}
+
+// An empty address with no error means the cluster snapshot has not published
+// the runner yet. The caller must rediscover ownership before trying again.
 func getCNQueryAddress(ctx context.Context, service string, cnUUID string) (string, error) {
 	cluster, err := clusterservice.GetMOClusterWithContext(ctx, service)
 	if err != nil {
@@ -692,7 +708,7 @@ func getCNQueryAddress(ctx context.Context, service string, cnUUID string) (stri
 		return "", err
 	}
 	if queryAddress == "" {
-		return "", moerr.NewInternalErrorf(ctx, "cannot find query address for CN %s", cnUUID)
+		cluster.ForceRefresh(false)
 	}
 	return queryAddress, nil
 }
```

#### Recent Merged Pull Requests:
- **PR #35172** (closed): fix(python-sdk): keep rejected updates out of subsequent writes (@MatrixAdventurer)
- **PR #35171** (closed): fix(iceberg): validate SQL placeholders in external engine environment commands (@MatrixAdventurer)
- **PR #35168** (closed): fix(iceberg): propagate cleanup errors from the local E2E exit trap (@MatrixAdventurer)
- **PR #35166** (closed): fix(udf): preserve scalar Python results when handlers reuse mutable storage (@MatrixAdventurer)
- **PR #35165** (closed): fix(python-sdk): restore the release script’s artifact check (@MatrixAdventurer)
- **PR #35163** (closed): fix(iceberg): skip setup-only engines in query result comparisons (@MatrixAdventurer)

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

## X. frontend): reject out-of-range PITR timestamps before conversion

**RULE**:
When implementing operations in `pkg/embed/pitr_timestamp_range_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ee3dfa4c`: frontend): reject out-of-range PITR timestamps before conversion. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/embed/pitr_timestamp_range_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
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

package embed

import (
	"context"
	"fmt"
	"testing"
	"time"

	"github.com/stretchr/testify/require"
)

func TestPitrRejectsTimestampOutsideUnixNanoRange(t *testing.T) {
	RunSingleCNBaseClusterTests(t, func(cluster Cluster) {
		cn, err := cluster.GetCNService(0)
		require.NoError(t, err)
		db := recoverySQLClient(t, cn)
		defer func() { require.NoError(t, db.Close()) }()
		defer func() {
			ctx, cancel := context.WithTimeout(context.Background(), time.Minute)
			defer cancel()
			for _, statement := range []string{
				"drop pitr if exists pitr_timestamp_34615",
				"drop database if exists pitr_times
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ee3dfa4c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
