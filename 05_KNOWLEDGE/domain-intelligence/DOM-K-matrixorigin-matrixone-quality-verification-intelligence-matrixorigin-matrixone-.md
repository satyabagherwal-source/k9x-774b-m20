# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: matrixorigin/matrixone Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin/matrixone",
  "source_url": "https://github.com/matrixorigin/matrixone",
  "source_version": "1043eca7",
  "license": "Apache-2.0",
  "timestamp": "2026-12-11T06:41:49.142Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-matrixorigin-matrixone",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin/matrixone](https://github.com/matrixorigin/matrixone) (Revision: `1043eca7`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-11T06:41:49.142Z`  
> **Learning ID**: `learn-github-matrixorigin-matrixone`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin/matrixone:

# Forensic Learning Record (Deep Inspection): matrixorigin/matrixone

> **Canonical Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-11T06:41:47.216Z  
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
- **Issue #34320** (2026-12-11): **[4.2.9-hotfix] Backport Aliyun EOF handling for fresh TN outputs**
  *Symptoms*: ## What type of PR is this?  - [x] BUG  ## Which issue(s) this PR fixes  Backports #34270 and #34299 to 4.2.9-hotfix on top of #34258. Related to #34099.  ## What this PR does / why we need it  An Aliyun EOF can be returned to the TN task for an exclusively allocated, unpublished output. A successful confirmation of the write ID, length and CRC64 still completes the write. When confirmation is unavailable, the task can abandon the key and retry with a fresh name. A preflight failure before the PUT also returns a task error. Cancellation is preserved.  This covers table-tail merged data and tombstones, standalone TN merge outputs, and the private checkpoint range index. Reusable appendable snapshots and final checkpoint publication retain their existing safeguards.  ## Hotfix adaptation  Standalone merge on this branch schedules failed-output cleanup asynchronously. Record the physical name at writer creation, before Sync produces object stats, and pass those names to the existing cleanup job. Allocating a new segment when the 16-bit file number rolls over keeps retry outputs distinct. The backport preserves the hotfix transaction and cleanup scheduling paths.  ## Verification on the hotfix commits  - Full Go tests for fileservice, objectio/ioutil, TAE tables/jobs, logtail and checkpoint passed. Targeted race tests, the existing flush rollback, merge ordering and tombstone visibility regressions, and lint on the touched packages passed. - Standalone TN merge via the Aliyun SDK

- **Issue #34312** (2026-12-11): **test(embed): synchronize cross-CN delete checks**
  *Symptoms*: ## What type of PR is this?  - [x] BUG - [x] Test and CI  ## Which issue(s) this PR fixes:  Fixes #34311.  ## What this PR does / why we need it:  The indexed DELETE integration test writes on CN0 and then reads on CN1 without establishing cross-CN commit visibility. Under the default freshness setting, CN1 can legitimately start from an earlier logtail watermark. The [observed CI failure](https://github.com/matrixorigin/matrixone/actions/runs/48676948046/job/149618145484?pr=34309) returned four rows from the forced index after DELETE reported four affected rows.  Before CN1 consumes the initial fixture and before it checks the committed DELETE, wait for that specific CN to apply CN0's latest commit timestamp. Keep the existing index, row-count and plan assertions. The wait uses the test context and verifies a nonempty commit and a snapshot beyond it.  This uses the existing logtail waiter instead of a cluster-wide SQL SYNCCOMMIT: an instrumented local run showed that SYNCCOMMIT could return before service discovery included the reader CN. The CI log did not record the failing read's snapshot, so it does not establish that stale visibility caused that particular failure or rule out a separate product defect.  Validation on macOS/ARM, Go 1.27.1, after rebase to main:  - Focused embedded test: `-race -short -tags matrixone_test -count=3` — passed. - Existing timestamp-waiter timeout, cancellation and close cases: `-race -count=1` — passed. - `make static-check-changed STATIC_CH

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

### Incident Patch 1: `1043eca7` (2026-12-11)
**Commit Message**: fix(frontend,plan): return ER_UNSUPPORTED_PS (1295) for unsupported prepared statements (#34180)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

issue #34148

## What this PR does / why we need it:

### Problem
When PHP `PDO` (`PDO::ATTR_EMULATE_PREPARES => false`) or `mysqli::prepare()` sends binary `COM_STMT_PREPARE` for commands unsupported by server-side prepared statements (such as `SHOW WARNINGS`, `SHOW ERRORS`, `FLUSH PRIVILEGES`, `COMMIT`, `ROLLBACK`, `LOCK/UNLOCK TABLES`), MatrixOne returned generic internal/syntax errors (`20101` / `1064`) instead of MySQL's `1295 / HY000 (ER_UNSUPPORTED_PS)`. Because `pdo_mysql` falls back to emulated prepare specifically on errno `1295`, PHP applications and ORMs crashed instead of falling back cleanly; furthermore, failing through normal execution could clobber prior session diagnostics (`SHOW WARNINGS` after `INSERT IGNORE`) or roll back an active transaction.

### Root Cause & Fix
1. **Typed `ER_UNSUPPORTED_PS` error (`pkg/common/moerr/error.go`, `sqlstate_test.go`)**:
   - Add `ErrUnsupportedPS` (M

**File**: `pkg/common/moerr/error.go` (modified, +6/-0)
```diff
@@ -185,6 +185,7 @@ const (
 	ErrIndexDatalink          uint16 = 20352
 	ErrBadNullError           uint16 = 20353
 	ErrDupValueInType         uint16 = 20354
+	ErrUnsupportedPS          uint16 = 20355
 
 	// Group 4: unexpected state and io errors
 	ErrInvalidState                             uint16 = 20400
@@ -561,6 +562,7 @@ var errorMsgRefer = map[uint16]moErrorMsgItem{
 	ErrConstraintViolation:          {ER_CHECK_CONSTRAINT_VIOLATED, []string{MySQLDefaultSqlState}, "constraint violation: %s"},
 	ErrBadNullError:                 {ER_BAD_NULL_ERROR, []string{"23000"}, "Column '%-.192s' cannot be null"},
 	ErrDupValueInType:               {ER_DUPLICATED_VALUE_IN_TYPE, []string{MySQLDefaultSqlState}, "Column '%-.100s' has duplicated value '%-.64s' in %s"},
+	ErrUnsupportedPS:                {ER_UNSUPPORTED_PS, []string{MySQLDefaultSqlState}, "This command is not supported in the prepared statement protocol yet"},
 	ErrDuplicateCheckConstraintName: {ER_CHECK_CONSTRAINT_DUP_NAME, []string{MySQLDefaultSqlState}, "Duplicate check constraint name '%-.192s'"},
 	ErrIndexVectorDimension:         {ER_UNKNOWN_ERROR, []string{MySQLDefaultSqlState}, "vector dimension does not match the index: %s"},
 	ErrIndexVectorNonFinite:         {ER_UNKNOWN_ERROR, []string{MySQLDefaultSqlState}, "vector has a NaN or infinite element"},
@@ -2087,6 +2089,10 @@ func NewTableMustHaveVisibleColumn(ctx context.Context) *Error {
 	return newError(ctx, ErrTableMustHaveAVisibleColumn)
 }
 
+func NewUnsupportedPS(ctx context.Context) *Error {
+	return newError(ctx, ErrUnsupportedPS)
+}
+
 func NewMaxPreparedStmtCountReached(ctx context.Context, limit uint64) *Error {
 	return newError(ctx, ErrMaxPreparedStmtCountReached, limit)
 }
```

**File**: `pkg/common/moerr/sqlstate_test.go` (modified, +8/-0)
```diff
@@ -63,6 +63,14 @@ func TestDuplicateEntrySqlState(t *testing.T) {
 	require.Equal(t, "23000", err.SqlState())
 }
 
+func TestUnsupportedPSSqlState(t *testing.T) {
+	err := NewUnsupportedPS(t.Context())
+	require.Equal(t, ErrUnsupportedPS, err.ErrorCode())
+	require.Equal(t, uint16(1295), err.MySQLCode())
+	require.Equal(t, "HY000", err.SqlState())
+	require.Equal(t, MysqlErrorMsgRefer[ER_UNSUPPORTED_PS].ErrorMsgOrFormat, err.Error())
+}
+
 // TestIsRealError pins moerr's code taxonomy: Ok signals, Info and Warning
 // codes are carried by the same type as failures but are not failures. Callers
 // that act on an error -- aborting a transaction, for one -- must be able to
```

**File**: `pkg/frontend/issue_33353_33367_prepared_show_native_test.go` (modified, +4/-0)
```diff
@@ -1035,5 +1035,9 @@ func TestIssue33353PreparedShowInvalidationNative(t *testing.T) {
 			require.Equal(t, issue3335xRows(t, ctx, preparer, "show create table e3335x_defs.mo_database_defaults"), defaultsFlipped,
 				"the refreshed handle agrees with the direct render after the default change")
 		})
+
+		t.Run("unsupported_prepare_preserves_diagnostics", func(t *testing.T) {
+			testUnsupportedPreparePreservesDiagnosticsNative(t, cn)
+		})
 	})
 }
```

**File**: `pkg/frontend/mysql_cmd_executor.go` (modified, +111/-24)
```diff
@@ -379,12 +379,19 @@ func redactStatementTextForLogging(statement tree.Statement, text string) string
 // redactStatementErrorForLogging replaces a parser echo of __mo_query before it
 // reaches a client, statement telemetry, or the terminal statement logger.
 func redactStatementErrorForLogging(err error, text string) error {
-	if err == nil || sqlmongodb.RedactSQLForDiagnostics(text) == text {
+	if err == nil || moerr.IsMoErrCode(err, moerr.ErrUnsupportedPS) || sqlmongodb.RedactSQLForDiagnostics(text) == text {
 		return err
 	}
 	return moerr.NewParseErrorNoCtx("parse error in <redacted MongoDB __mo_query statement>")
 }
 
+func normalizeStatementParseError(ctx context.Context, err error) error {
+	if _, positioned := err.(mysql.PositionedErr); positioned {
+		return moerr.NewParseError(ctx, err.Error())
+	}
+	return err
+}
+
 func refreshProcessStmtProfileForPreparedStmt(proc *process.Process, statement tree.Statement) {
 	if proc == nil || statement == nil {
 		return
@@ -400,7 +407,7 @@ func refreshProcessStmtProfileForPreparedStmt(proc *process.Process, statement t
 
 var RecordParseErrorStatement = func(ctx context.Context, ses *Session, proc *process.Process, envBegin time.Time,
 	envStmt []string, sqlTypes []string, err error) (context.Context, error) {
-	retErr := moerr.NewParseError(ctx, err.Error())
+	retErr := normalizeStatementParseError(ctx, err)
 	/*
 		!!!NOTE: the sql may be empty string.
 		So, the sqlTypes may be empty slice.
@@ -3156,10 +3163,7 @@ func parsePreparedStatement(execCtx *ExecCtx, ses *Session, rewritten string) (s
 		// ER_PARSE_ERROR (1064/42000) the same way the statement would be
 		// rejected when executed directly, instead of a generic 1105
 		// internal error.
-		if _, positioned := err.(mysql.PositionedErr); positioned {
-			err = moerr.NewParseError(execCtx.reqCtx, err.Error())
-		}
-		return rewritten, nil, nil, err
+		return rewritten, nil, nil, normalizeStatementParseError(execCtx.reqCtx, err)
 	}
 	if len(stmts) != 1 {
 		for _, stmt := range stmts {
@@ -3216,14 +3220,14 @@ func createPrepareStmtInSession(
 	if err := executableExplainLocalLoadReject(execCtx.reqCtx, saveStmt); err != nil {
 		return nil, err
 	}
-	if _, ok := saveStmt.(*tree.FlushPrivileges); ok {
-		return nil, moerr.NewNotSupported(execCtx.reqCtx, "preparing FLUSH PRIVILEGES")
-	}
 	// Every executable handle must prove which policy actually participated
 	// in planning. Publication cannot repair missing provenance afterward.
 	if !preparedOwnerPolicyCaptured(execCtx) {
 		return nil, moerr.NewInvalidState(execCtx.reqCtx, "prepared statement requires a captured owner policy before planning")
 	}
+	if err := plan2.CheckPrepareStatement(execCtx.reqCtx, saveStmt); err != nil {
+		return nil, err
+	}
 	// Nested planning may change the session's current statement. Capture the
 	// owner statement now; neighboring statements in the request are irrelevant.
 	nonuser := executionSes.GetStmtProfile().GetSqlSourceType() == constant.CloudNoUserSql
@@ -4841,9 +4845,28 @@ var GetComputationWrapper = func(execCtx *ExecCtx, db string, user string, eng e
 		parser := ses.GetMySQLParser()
 		stmts, parsedFragments, err = parseSqlWithFragments(execCtx, parser, parserSQLMode)
 		if err != nil {
+			if execCtx.input.nativePrepare {
+				err = nativePrepareParseError(execCtx, err)
+			}
 			return nil, err
 		}
 		jsonTablePolicyWarnings = parser.JSONTablePolicyWarnings()
+		if execCtx.input.nativePrepare && len(stmts) == 1 {
+			// The wire payload is a statement. Only SQL PREPARE accepts a
+			// string literal or a user variable as its source.
+			prepared, ok := stmts[0].(*tree.PrepareStmt)
+			if !ok {
+				stmts[0].Free()
+				return nil, moerr.NewParseError(execCtx.reqCtx, "expected a statement to prepare")
+			}
+			if err = plan2.CheckPrepareStatement(execCtx.reqCtx, prepared.Stmt); err != nil {
+				if moerr.IsMoErrCode(err, moerr.ErrUnsupportedPS) || moerr.IsMoErrCode(err, moerr.ErrParseError) {
+					prepared.Stmt.Free()
+					prepared.Free()
+					return nil, err
+				}
+			}
+		}
 		if execCtx.rewriteEnabled {
 			err = parsers.AddRewriteHintsWithSQLModeAndLowerCaseTableNames(
 				execCtx.reqCtx, stmts, execCtx.input.getSql(), parserSQLMode, parserLowerCaseTableNames(ses))
@@ -4921,6 +4944,36 @@ var GetComputationWrapper = func(execCtx *ExecCtx, db string, user string, eng e
 	return cws, nil
 }
 
+// The wrapper grammar admits only a subset of SQL. A syntax error there
+// warrants a second parse of the payload to distinguish a valid, unsupported
+// command or feature from malformed SQL. Keep the original error otherwise.
+func nativePrepareParseError(execCtx *ExecCtx, parseErr error) error {
+	if _, ok := parseErr.(mysql.PositionedErr); !ok {
+		return parseErr
+	}
+	lowerCaseTableNames, sqlMode := parseSqlOptions(execCtx)
+	sql, err := extractPrepareStmtSQL(execCtx.reqCtx, execCtx.input.getSql(), sqlMode)
+	if err != nil {
+		return parseErr
+	}
+	stmts, err := mysql.ParseWithSQLMode(exec
```

**File**: `pkg/frontend/mysql_cmd_executor_test.go` (modified, +214/-36)
```diff
@@ -4500,32 +4500,6 @@ func TestGetComputationWrapperUsesRequestRewriteSnapshot(t *testing.T) {
 	require.NotContains(t, selectStmt.RewriteOption.Rewrites, "src.t")
 }
 
-func TestComStmtPrepareRejectsFlushPrivileges(t *testing.T) {
-	stubEmptyRewriteRuleCache(t)
-	ctx := defines.AttachAccountId(context.Background(), sysAccountID)
-	ctrl := gomock.NewController(t)
-	ses := newTestSession(t, ctrl)
-	defer ses.Close()
-	ses.txnHandler = &TxnHandler{}
-
-	execCtx := newTestExecCtx(ctx, ctrl)
-	execCtx.ses = ses
-	resp, err := ExecRequest(ses, execCtx, &Request{
-		cmd:  COM_STMT_PREPARE,
-		data: []byte("flush privileges"),
-	})
-	require.NoError(t, err)
-	require.NotNil(t, resp)
-	require.Equal(t, ErrorResponse, resp.category)
-	require.Equal(t, int(COM_STMT_PREPARE), resp.cmd)
-	require.True(t, moerr.IsMoErrCode(resp.GetData().(error), moerr.ErrParseError),
-		"the COM_STMT_PREPARE rejection must come from the prepareable-statement parser: %v", resp.GetData())
-
-	prepared, err := ses.GetPrepareStmt(ctx, getPrepareStmtName(ses.GetLastStmtId()))
-	require.Error(t, err)
-	require.Nil(t, prepared)
-}
-
 func TestExecRequestStmtPreparePreservesMandatoryRewritePolicy(t *testing.T) {
 	const inlineSQL = `/*+ {"rewrites":{"db.t":"select * from db.t where inline_visible = 1"}} */ ` +
 		"select * from db.t"
@@ -11571,6 +11545,112 @@ func TestExecRequestStmtPrepareAcceptsExplainAndSetVariable(t *testing.T) {
 	prepared, err = ses.GetPrepareStmt(ctx, stmtName)
 	require.NoError(t, err)
 	require.Equal(t, nonPolicyJSON, strings.TrimSpace(prepared.Sql))
+
+	t.Run("planning failure", func(t *testing.T) {
+		original := buildPlanWithAuthorization
+		t.Cleanup(func() { buildPlanWithAuthorization = original })
+		internalErr := moerr.NewInternalError(ctx, "injected prepare planning failure")
+		buildPlanWithAuthorization = func(_ context.Context, _ FeSession, _ plan.CompilerContext,
+			stmt tree.Statement, _ *plan.PlanningInput) (*plan.Plan, error) {
+			require.IsType(t, &tree.Select{}, stmt.(*tree.PrepareStmt).Stmt)
+			return nil, internalErr
+		}
+
+		handleCount := len(ses.prepareStmts)
+		resp, err := ExecRequest(ses, execCtx, &Request{cmd: COM_STMT_PREPARE, data: []byte("select ?")})
+		require.NoError(t, err)
+		require.Equal(t, ErrorResponse, resp.category)
+		require.ErrorIs(t, resp.GetData().(error), internalErr)
+		require.Len(t, ses.prepareStmts, handleCount)
+	})
+}
+
+func TestExecRequestStmtPrepareReleasesCompileOnFailure(t *testing.T) {
+	for _, stage := range []string{"response", "commit", "sql commit"} {
+		t.Run(stage, func(t *testing.T) {
+			ctx := defines.AttachAccountId(t.Context(), sysAccountID)
+			ctrl := gomock.NewController(t)
+			ses := newTestSession(t, ctrl)
+			t.Cleanup(ses.Close)
+			ses.ruleCache = map[string]string{}
+			ses.GetResponser().MysqlRrWr().(*MysqlProtocolImpl).SetSession(ses)
+
+			txnOp := mock_frontend.NewMockTxnOperator(ctrl)
+			txnOp.EXPECT().Txn().Return(txn.TxnMeta{}).AnyTimes()
+			txnOp.EXPECT().SnapshotTS().Return(timestamp.Timestamp{}).AnyTimes()
+			txnOp.EXPECT().GetWorkspace().Return(newTestWorkspace()).AnyTimes()
+			txnOp.EXPECT().SetFootPrints(gomock.Any(), gomock.Any()).AnyTimes()
+			txnOp.EXPECT().Status().Return(txn.TxnStatus_Active).AnyTimes()
+			txnOp.EXPECT().TryEnterRunSqlWithTokenAndSQL(gomock.Any(), gomock.Any()).Return(uint64(1), nil).AnyTimes()
+			txnOp.EXPECT().ExitRunSqlWithToken(gomock.Any()).AnyTimes()
+
+			storage := mock_frontend.NewMockEngine(ctrl)
+			ses.txnHandler = InitTxnHandler(ses.GetService(), storage, ctx, txnOp)
+			execCtx := newTestExecCtx(ctx, ctrl)
+			execCtx.ses = ses
+
+			// Keep an unrelated statement in the map to detect over-broad cleanup.
+			const existingName = "existing"
+			existing := &PrepareStmt{Name: existingName}
+			require.NoError(t, ses.SetPrepareStmt(ctx, existingName, existing))
+			injectedErr := errors.New("injected prepare " + stage + " failure")
+			var registered *PrepareStmt
+			var hadRegisteredCompile bool
+			// Observe the handle at the point of failure, before cleanup
+			// gets the opportunity to undo registration.
+			captureRegistered := func(stmt *PrepareStmt) error {
+				registered = stmt
+				hadRegisteredCompile = stmt != nil && ses.prepareStmts[stmt.Name] == stmt && stmt.compile != nil
+				return injectedErr
+			}
+			original := ses.respr
+			t.Cleanup(func() { ses.respr = original })
+			writer := &failingPrepareResponseWriter{MysqlRrWr: original.MysqlRrWr(), fail: captureRegistered}
+			ses.respr = NewMysqlResp(writer)
+			if stage == "commit" || stage == "sql commit" {
+				ses.txnHandler.shareTxn = false
+				storage.EXPECT().Hints().Return(engine.Hints{CommitOrRollbackTimeout: time.Minute})
+				txnOp.EXPECT().Commit(gomock.Any()).DoAndReturn(func(context.Context) error {
+					return captureRegistered(execCtx.prepareStmt)
+				})
+			}
+
+			var req *Request
+			var expectedName string
+			if stage == "sql commit" {
+				req = &Request{cmd: COM_QUERY, data: []byte("prepare
```

**File**: `pkg/frontend/prepared_diagnostics_native_test.go` (added, +241/-0)
```diff
@@ -0,0 +1,241 @@
+//go:build integration
+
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
+package frontend_test
+
+import (
+	"context"
+	"strings"
+	"testing"
+	"time"
+
+	"github.com/go-sql-driver/mysql"
+	"github.com/google/uuid"
+	"github.com/matrixorigin/matrixone/pkg/embed"
+	"github.com/stretchr/testify/require"
+)
+
+func testUnsupportedPreparePreservesDiagnosticsNative(t *testing.T, cn embed.ServiceOperator) {
+	ctx, cancel := context.WithTimeout(t.Context(), time.Minute)
+	defer cancel()
+	db := openNativeViewSchemaSQL(t, ctx, cn, "dump:111", "")
+	conn, err := db.Conn(ctx)
+	require.NoError(t, err)
+	defer conn.Close()
+	// Closing conn discards its session before cleanup uses the pool.
+	db.SetMaxIdleConns(0)
+
+	assertWireError := func(t *testing.T, err error, code uint16, state string) {
+		t.Helper()
+		var wireErr *mysql.MySQLError
+		require.ErrorAs(t, err, &wireErr)
+		require.Equal(t, code, wireErr.Number)
+		require.Equal(t, state, string(wireErr.SQLState[:]))
+	}
+	exec := func(t *testing.T, query string) {
+		t.Helper()
+		_, err := conn.ExecContext(ctx, query)
+		require.NoError(t, err, query)
+	}
+	dropOnCleanup := func(query string) {
+		t.Cleanup(func() {
+			cleanupCtx, cancel := context.WithTimeout(context.Background(), 15*time.Second)
+			defer cancel()
+			if _, err := db.ExecContext(cleanupCtx, query); err != nil {
+				t.Errorf("%s: %v", query, err)
+			}
+		})
+	}
+
+	suffix := strings.ReplaceAll(uuid.NewString(), "-", "")
+	database := "prepare_diagnostics_" + suffix
+	dropOnCleanup("drop database if exists " + database)
+	exec(t, "create database "+database)
+	exec(t, "use "+database)
+	exec(t, "create table t(id int primary key)")
+	exec(t, "insert into t values (1)")
+	exec(t, "set session mo_rollback_txn_on_error = 1")
+
+	tx, err := conn.BeginTx(ctx, nil)
+	require.NoError(t, err)
+	defer tx.Rollback()
+	_, err = tx.ExecContext(ctx, "insert into t values (2)")
+	require.NoError(t, err)
+	for _, query := range []string{"show warnings", "show errors"} {
+		_, err := tx.ExecContext(ctx, "insert ignore into t values (1)")
+		require.NoError(t, err)
+
+		// Reproduce the two commands issued by a client which retries
+		// ER_UNSUPPORTED_PS through the text protocol on this connection.
+		prepared, err := tx.PrepareContext(ctx, query)
+		if prepared != nil {
+			prepared.Close()
+		}
+		assertWireError(t, err, 1295, "HY000")
+		func() {
+			rows, err := tx.QueryContext(ctx, "show warnings")
+			require.NoError(t, err)
+			defer rows.Close()
+			require.True(t, rows.Next(), query)
+			var level, message string
+			var code int
+			require.NoError(t, rows.Scan(&level, &code, &message))
+			require.Equal(t, "Warning", level)
+			require.Equal(t, 1062, code)
+			require.Contains(t, message, "Duplicate entry")
+			require.False(t, rows.Next(), "the probe must not add its error to the diagnostics")
+			require.NoError(t, rows.Err())
+		}()
+	}
+	require.NoError(t, tx.Commit())
+	var count int
+	require.NoError(t, conn.QueryRowContext(ctx, "select count(*) from t").Scan(&count))
+	require.Equal(t, 2, count, "the failed probes must leave the open transaction intact")
+
+	t.Run("SHOW ERRORS text fallback", func(t *testing.T) {
+		_, err := conn.ExecContext(ctx, "insert into t values (1)")
+		var seedErr *mysql.MySQLError
+		require.ErrorAs(t, err, &seedErr)
+		require.Equal(t, uint16(1062), seedErr.Number)
+
+		prepared, err := conn.PrepareContext(ctx, "show errors")
+		if prepared != nil {
+			defer prepared.Close()
+		}
+		assertWireError(t, err, 1295, "HY000")
+
+		rows, err := conn.QueryContext(ctx, "show errors")
+		require.NoError(t, err)
+		defer rows.Close()
+		require.True(t, rows.Next(), "SHOW ERRORS must return the seeded duplicate-key error")
+		var level, message string
+		var code uint16
+		require.NoError(t, rows.Scan(&level, &code, &message))
+		require.Equal(t, "Error", level)
+		require.Equal(t, seedErr.Number, code)
+		require.Equal(t, seedErr.Message, message)
+		require.False(t, rows.Next(), "SHOW ERRORS must contain only the original error")
+		require.NoError(t, rows.Err())
+		t.Logf("SHOW ERRORS returned (%q, %d, %q)", level, code, message)
+	})
+
+	t.Run("SQL prepare capability", func(t *testing.T) {
+		exec(t, "flush privileges")
+		for _, query := range []string{
+			"show warnings", "show errors", "show accounts", "flush privileges",
+			"commit", "rollback", "lock tables missing read", "unlock tables",
+		
```

**File**: `pkg/frontend/protocol.go` (modified, +3/-1)
```diff
@@ -332,7 +332,9 @@ func (mp *MysqlProtocolImpl) sendErrorResponse(resp *Response) error {
 
 	// Error diagnostics use Session.mu and therefore must be recorded before
 	// taking the protocol lock used to serialize the packet.
-	if ses != nil {
+	// Drivers can retry an unsupported native prepare as a text statement.
+	// Keep the preceding diagnostics intact for that statement to inspect.
+	if ses != nil && (resp.cmd != int(COM_STMT_PREPARE) || code != moerr.ER_UNSUPPORTED_PS) {
 		ses.appendErrorDiagnostic(code, errMsg)
 	}
 	mp.m.Lock()
```

**File**: `pkg/frontend/self_handle.go` (modified, +2/-0)
```diff
@@ -111,6 +111,7 @@ func execInFrontend(ses *Session, execCtx *ExecCtx) (stats statistic.StatsArray,
 		)
 		if err != nil {
 			ses.RemovePrepareStmt(execCtx.prepareStmt.Name)
+			execCtx.prepareStmt = nil
 			return
 		}
 	case *tree.PrepareString, *tree.PrepareVar:
@@ -132,6 +133,7 @@ func execInFrontend(ses *Session, execCtx *ExecCtx) (stats statistic.StatsArray,
 		)
 		if err != nil {
 			ses.RemovePrepareStmt(execCtx.prepareStmt.Name)
+			execCtx.prepareStmt = nil
 			return
 		}
 	case *tree.PauseDaemonTask:
```

---

### Incident Patch 2: `151cc708` (2026-12-11)
**Commit Message**: perf(test): reduce race UT scheduling and fixture overhead (#34304)

## What type of PR is this?

- [x] Test and CI

## Which issue(s) this PR fixes:

Related to #34204.

## What this PR does / why we need it:

Race UT runs on one runner with a bounded process and embedded-cluster
budget. As the test inventory grows, static root batches develop long
tails. In an earlier revision of this PR, treating roots missing from a
partial profile as 1 ms tests put 162 of 206 `pkg/embed` roots in one
batch; that batch took about 23 minutes in CI. Main's existing
round-robin partitioner did not have this particular defect.

- Use recorded durations as scheduling hints for the existing bounded
batches. Spread unprofiled roots across batches by count and preserve
the isolated clone root. The compiled test binary remains the source of
selection. If the profile is absent or unusable, retain the existing
package-specific partitioning. Parse the profile once and report how
many selected roots have timing hints.
- Report a bounded list of slow fixture phases with the owning test and
process, allowing future runs to distinguish startup, scenario and
cleanup costs.
- Keep every ALTER scenario while dire

**File**: `Makefile` (modified, +4/-1)
```diff
@@ -603,6 +603,9 @@ UT_PARALLEL ?= 1
 UT_LIGHT_PARALLEL ?= 6
 UT_LINK_PARALLEL ?= 3
 UT_SHARD ?= all
+# Optional root-cost profile for deterministic batching. Missing files keep
+# the existing round-robin layouts; unprofiled roots are distributed evenly.
+UT_RACE_COST_PROFILE ?= $(ROOT_DIR)/optools/testdata/ut_race_cost_profile.tsv
 # The outer lifecycle budget covers every sequential UT stage, not one package.
 # A cold race run can spend over an hour in light/issues/embedded before the
 # heavy/engine/plan stages start. Keep per-package UT_TIMEOUT unchanged and
@@ -655,7 +658,7 @@ UT_OVERLAP_LIGHT_PARALLEL ?= 2
 # to receive TERM and bounded KILL cleanup in sequence.
 UT_HELPER_TERM_GRACE_TICKS ?= 60
 export UT_EMBEDDED_BATCHES
-export UT_SHARD UT_HARD_TIMEOUT UT_HEARTBEAT_INTERVAL UT_PREBUILD_EMBEDDED UT_PREBUILD_MIN_FREE_KB UT_EMBEDDED_HARD_TIMEOUT_SECONDS UT_ISSUES_BATCHES UT_ISSUES_BATCH_PARALLEL UT_EMBEDDED_PACKAGE_PARALLEL UT_OVERLAP_PLAN PLAN_RACE_PARALLEL PLAN_TEST_PARALLEL UT_OVERLAP_LIGHT UT_OVERLAP_LIGHT_PARALLEL UT_LIGHT_PARALLEL UT_LINK_PARALLEL UT_HELPER_TERM_GRACE_TICKS
+export UT_SHARD UT_HARD_TIMEOUT UT_HEARTBEAT_INTERVAL UT_PREBUILD_EMBEDDED UT_PREBUILD_MIN_FREE_KB UT_EMBEDDED_HARD_TIMEOUT_SECONDS UT_ISSUES_BATCHES UT_ISSUES_BATCH_PARALLEL UT_EMBEDDED_PACKAGE_PARALLEL UT_OVERLAP_PLAN PLAN_RACE_PARALLEL PLAN_TEST_PARALLEL UT_OVERLAP_LIGHT UT_OVERLAP_LIGHT_PARALLEL UT_LIGHT_PARALLEL UT_LINK_PARALLEL UT_HELPER_TERM_GRACE_TICKS UT_RACE_COST_PROFILE
 # Native compilation runs before Go tests, so it can use an explicit UT CPU
 # budget without increasing peak race-test memory. With the default UT value,
 # omit -j and preserve recursive make's jobserver contract: a plain make stays
```

**File**: `optools/run_ut.sh` (modified, +30/-4)
```diff
@@ -2871,7 +2871,7 @@ function run_race_test_batches_impl(){
     local directory import_path test_file deadline=0 status=0 index effective_go_flags
     local remaining fallback_timeout
     local -a shard_patterns=() shard_counts=()
-    local test_count=0
+    local test_count=0 profiled_count=0
     local -a race_packages=() race_dirs=() race_binaries=() race_patterns=() race_deadlines=()
     # Preparation may finish without batch JSON (ordinary fallback or timeout).
     # Establish report ownership now; the dispatcher replaces it with partials
@@ -2919,13 +2919,26 @@ function run_race_test_batches_impl(){
         deadline=$(( $(date +%s) + 10#${UT_TIMEOUT} * 60 ))
         run_race_inventory_with_deadline "${directory}" "${binary}" "${inventory}" "${deadline}" || status=$?
     fi
-    local partition_layout=contiguous isolated_root=""
+    local partition_layout=contiguous fallback_layout=contiguous isolated_root="" partition_profile=""
     if (( status == 0 && 10#${parallel} > 1 )); then
         partition_layout=roundrobin
         if [[ "${package}" == github.com/matrixorigin/matrixone/pkg/tests/sqlintegration &&
             "${batches}" == 4 && "${parallel}" == 4 ]]; then
             partition_layout=cost-roundrobin
         fi
+        fallback_layout=${partition_layout}
+        if [[ -n "${UT_RACE_COST_PROFILE:-}" && -f "${UT_RACE_COST_PROFILE}" && -r "${UT_RACE_COST_PROFILE}" ]]; then
+            case "${package}" in
+                github.com/matrixorigin/matrixone/pkg/tests/issues|\
+                github.com/matrixorigin/matrixone/pkg/embed|\
+                github.com/matrixorigin/matrixone/pkg/tests/dml|\
+                github.com/matrixorigin/matrixone/pkg/tests/issues/isolated|\
+                github.com/matrixorigin/matrixone/pkg/tests/sqlintegration)
+                    partition_layout=cost-lpt
+                    partition_profile=${UT_RACE_COST_PROFILE}
+                    ;;
+            esac
+        fi
         if [[ "${package}" == github.com/matrixorigin/matrixone/pkg/embed &&
             "${batches}" == 8 && "${parallel}" == 4 ]]; then
             # CI 48255424010: the clone matrix alone took 24.27m in a
@@ -2934,9 +2947,18 @@ function run_race_test_batches_impl(){
         fi
     fi
     if (( status == 0 )); then
-        partition_race_test_inventory "${inventory}" "${batches}" "${partition_layout}" "${isolated_root}" || status=$?
+        partition_race_test_inventory "${inventory}" "${batches}" "${partition_layout}" "${isolated_root}" "${package}" "${partition_profile}" || status=$?
     fi
     if batched_race_cancel_requested; then status=125; fi
+    if (( status != 0 && status != 125 )) && [[ "${partition_layout}" == cost-lpt ]]; then
+        # Profile errors should not turn a bounded batched run into a slow
+        # single-process run. Discovery is checked again by the fallback.
+        logger "WRN" "${package} cost profile unavailable or invalid; use ${fallback_layout} batches" >&2
+        partition_layout=${fallback_layout}
+        status=0
+        partition_race_test_inventory "${inventory}" "${batches}" "${partition_layout}" "${isolated_root}" || status=$?
+        if batched_race_cancel_requested; then status=125; fi
+    fi
     if (( status == 124 || status == 125 )); then
         if (( status == 124 )); then
             logger "ERR" "${package} batching discovery exhausted its shared timeout; refusing an unbounded fallback" >&2
@@ -2988,7 +3010,11 @@ function run_race_test_batches_impl(){
         local GOMAXPROCS=${child_go_budget}
         export GOMAXPROCS
     fi
-    logger "INF" "Run ${batches} ${package} batches with bounded parallelism ${parallel} and ${partition_layout} partition" >&2
+    local profile_summary=""
+    if [[ "${partition_layout}" == cost-lpt ]]; then
+        profile_summary=", profiled=${profiled_count}/${test_count}"
+    fi
+    logger "INF" "Run ${batches} ${package} batches with bounded parallelism ${parallel} and ${partition_layout} partition (roots=${test_count}, partition_counts=${shard_counts[*]} before priority ordering${profile_summary})" >&2
     if batched_race_cancel_requested; then return 125; fi
     status=0
     MO_TEST_CLUSTER_ADMISSION_POOL_SIZE="${parallel}" \
```

**File**: `optools/summarize_ut_setup.py` (modified, +13/-0)
```diff
@@ -17,6 +17,7 @@
 
 from __future__ import annotations
 
+import heapq
 import json
 import re
 import sys
@@ -462,6 +463,18 @@ def observe(event: dict, line_length: int) -> None:
             f"total={format_duration(float(total))} max={format_duration(float(maximum))}"
             f"{error_suffix}"
         )
+    # Aggregates alone cannot identify which test owns a slow fixture phase.
+    # Report a bounded set from the already-read records, including the test
+    # process and cluster when available so the run can be diagnosed later.
+    for fields, seconds in heapq.nlargest(5, records, key=lambda record: record[1]):
+        if seconds < 1:
+            break
+        print(
+            f"[ut_setup] slow phase fixture={fields['fixture']} phase={fields['phase']} "
+            f"duration={format_duration(seconds)} status={fields.get('status', '?')} "
+            f"package={fields.get('package', '?')[:200]} test={fields.get('test', '?')[:200]} "
+            f"pid={fields.get('pid', '?')} cluster={fields.get('cluster_id', '?')}"
+        )
     diagnosis = summarize_embedded_diagnostics(records)
     if diagnosis is not None:
         print(diagnosis)
```

**File**: `optools/testdata/ut_race_cost_profile.tsv` (added, +272/-0)
```diff
@@ -0,0 +1,272 @@
+# Integer millisecond costs from successful CI runs 48492959500 and 48490501836.
+# All roots found in those reports; unprofiled roots are distributed evenly.
+github.com/matrixorigin/matrixone/pkg/embed	TestAnalyzeParallelVisibilityAndFailure	22305
+github.com/matrixorigin/matrixone/pkg/embed	TestAnyShardReadyTimeout	1
+github.com/matrixorigin/matrixone/pkg/embed	TestBaseClusterOnlyStartOnce	10685
+github.com/matrixorigin/matrixone/pkg/embed	TestBasicClusterUsesShortStartupRetryIntervals	15
+github.com/matrixorigin/matrixone/pkg/embed	TestCDCLowPrecisionGeneratedCopyAdmission	8550
+github.com/matrixorigin/matrixone/pkg/embed	TestCDCMixedCaseOrdinaryNoFullAttachment	13265
+github.com/matrixorigin/matrixone/pkg/embed	TestCDCSessionValueCopyAndNoFullSeedOracles	27490
+github.com/matrixorigin/matrixone/pkg/embed	TestCDCSinkSessionStripsNBEAndPreservesTextJSONBit	2630
+github.com/matrixorigin/matrixone/pkg/embed	TestCDCSourceGenerationGuardAcrossCN	63770
+github.com/matrixorigin/matrixone/pkg/embed	TestCDCTargetGenerationContractsOnMO	78430
+github.com/matrixorigin/matrixone/pkg/embed	TestCDCTargetGuardRejectsOptimisticModeBeforeTargetCreate	11165
+github.com/matrixorigin/matrixone/pkg/embed	TestCDCTargetSetupTransientDiagnosticOnMO	44565
+github.com/matrixorigin/matrixone/pkg/embed	TestCDCWatermarkUpdaterRuntimeRetirement	14760
+github.com/matrixorigin/matrixone/pkg/embed	TestCatalogDecimalMigrationUsesCurrentStatementContext	17080
+github.com/matrixorigin/matrixone/pkg/embed	TestCatalogVersionOrderingUsesSemanticVersionAndOffset	12760
+github.com/matrixorigin/matrixone/pkg/embed	TestCatalogViewReplacementPreservesGrants	15370
+github.com/matrixorigin/matrixone/pkg/embed	TestClockOffsetBoundRetainedWhenMonitoringDisabled	1
+github.com/matrixorigin/matrixone/pkg/embed	TestCloneCommitMutationMatrixAcrossCNs	558870
+github.com/matrixorigin/matrixone/pkg/embed	TestCloneRewriteKeepsUnflushedDeletesAcrossCNs	15015
+github.com/matrixorigin/matrixone/pkg/embed	TestCloneRewriteKeepsUnflushedDeletesInUnchangedObjects	13200
+github.com/matrixorigin/matrixone/pkg/embed	TestCloneRewriteKeepsUnflushedIndexedDeletesAcrossCNs	14875
+github.com/matrixorigin/matrixone/pkg/embed	TestClusterAdmissionAtStart	1755
+github.com/matrixorigin/matrixone/pkg/embed	TestClusterAdmissionCoversFullLifecycle	1585
+github.com/matrixorigin/matrixone/pkg/embed	TestClusterCloseCompletedErrorReleasesOwnership	1
+github.com/matrixorigin/matrixone/pkg/embed	TestClusterClosePendingOwnerPrecedesDependencies	1
+github.com/matrixorigin/matrixone/pkg/embed	TestClusterLifecycleAndCNExpansion	19070
+github.com/matrixorigin/matrixone/pkg/embed	TestClusterPortLeasesAreExclusive	1
+github.com/matrixorigin/matrixone/pkg/embed	TestClusterRejectsNegativeCNCounts	1
+github.com/matrixorigin/matrixone/pkg/embed	TestClusterStopCancelsStartupAndAllowsRestart	1
+github.com/matrixorigin/matrixone/pkg/embed	TestClusterStopRetainsPortLease	1
+github.com/matrixorigin/matrixone/pkg/embed	TestColumnsUpgradeAutomaticScenarioCompletion	64870
+github.com/matrixorigin/matrixone/pkg/embed	TestColumnsUpgradeManualFailFastThenComplete	43115
+github.com/matrixorigin/matrixone/pkg/embed	TestColumnsUpgradeWithoutEntryKeepsPredecessorDefinitions	49185
+github.com/matrixorigin/matrixone/pkg/embed	TestCreateEmbeddedIcebergTenantAccountRejectsInvalidRetryPolicy	1
+github.com/matrixorigin/matrixone/pkg/embed	TestCreateEmbeddedIcebergTenantAccountRejectsNonConnectionErrors	1
+github.com/matrixorigin/matrixone/pkg/embed	TestCreateEmbeddedIcebergTenantAccountStopsWhenContextIsCancelled	1
+github.com/matrixorigin/matrixone/pkg/embed	TestDataBranchAfterTableClear	183155
+github.com/matrixorigin/matrixone/pkg/embed	TestDataBranchClearBoundaryAfterGC	41035
+github.com/matrixorigin/matrixone/pkg/embed	TestDefaultTmpFileServiceUsesServiceDataDir	1
+github.com/matrixorigin/matrixone/pkg/embed	TestDiscardSharedClusterOnlyAcceptsCompletedWithdrawalTimeout	1
+github.com/matrixorigin/matrixone/pkg/embed	TestDoStartLockedConcurrentErrors	1
+github.com/matrixorigin/matrixone/pkg/embed	TestDoStartLockedErrorPaths	1
+github.com/matrixorigin/matrixone/pkg/embed	TestDoStartLockedJoinsCNBeforeReturningInfrastructureFailure	1
+github.com/matrixorigin/matrixone/pkg/embed	TestDropAccountConcurrentPublicationGrant	54340
+github.com/matrixorigin/matrixone/pkg/embed	TestEnumSetAssignmentCompatibilityOverMySQLProtocol	18190
+github.com/matrixorigin/matrixone/pkg/embed	TestFileServiceFactoryScopesMemoryCacheMetrics	20
+github.com/matrixorigin/matrixone/pkg/embed	TestFrontendExpressionContextAcrossRequests	17150
+github.com/matrixorigin/matrixone/pkg/embed	TestGetInitValueWithEmptyNameMustPanic	1
+github.com/matrixorigin/matrixone/pkg/embed	TestIcebergSQLEngineEmbeddedRejectsInlineCatalogSecret	95
+github.com/matrixorigin/matrixone/pkg/embed	TestIdxcronQuotedTableRename	20940
+github.com/matrixorigin/matrixone/pkg/embed	TestIndexedEqualityPrunesDeleteMaintenance	21825
+github.com/matrixorigin/matrix
```

**File**: `optools/ut_inventory_test.go` (modified, +214/-4)
```diff
@@ -101,6 +101,174 @@ for ((i=0;i<${#shard_patterns[@]};i++)); do printf '%s\t%s\n' "${shard_patterns[
 	}
 }
 
+func TestRaceInventoryLPTPartition(t *testing.T) {
+	t.Parallel()
+	names := []string{"TestA", "TestB", "TestC", "TestD", "TestE", "TestF", "TestG", "TestH"}
+	costs := map[string]int{
+		"TestA": 100, "TestB": 90, "TestC": 80, "TestD": 70,
+		"TestE": 20, "TestF": 10, "TestG": 10,
+	}
+	dir := t.TempDir()
+	inventory := filepath.Join(dir, "inventory")
+	profile := filepath.Join(dir, "profile")
+	if err := os.WriteFile(inventory, []byte(strings.Join(names, "\n")), 0600); err != nil {
+		t.Fatal(err)
+	}
+	if err := os.WriteFile(profile, []byte("example/pkg\tTestA\t100\nexample/pkg\tTestB\t90\nexample/pkg\tTestC\t80\nexample/pkg\tTestD\t70\nexample/pkg\tTestE\t20\nexample/pkg\tTestF\t10\nexample/pkg\tTestG\t10"), 0600); err != nil {
+		t.Fatal(err)
+	}
+	out, err := exec.Command("bash", "-c", `set -u; source ./ut_tools.bash
+partition_race_test_inventory "$1" 2 cost-lpt "" example/pkg "$2" || exit $?
+[[ "$profiled_count" == 7 && "$test_count" == 8 ]] || exit 3
+for ((i=0;i<${#shard_patterns[@]};i++)); do printf '%s\t%s\n' "${shard_patterns[i]}" "${shard_counts[i]}"; done`,
+		"bash", inventory, profile).CombinedOutput()
+	if err != nil {
+		t.Fatalf("partition LPT inventory: %v\n%s", err, out)
+	}
+	wantGroups := [][]string{{"TestA", "TestD", "TestE", "TestH"}, {"TestB", "TestC", "TestF", "TestG"}}
+	wantCosts := []int{191, 190}
+	seen := make(map[string]int)
+	for group, line := range strings.Split(strings.TrimSpace(string(out)), "\n") {
+		fields := strings.Split(line, "\t")
+		if len(fields) != 2 {
+			t.Fatalf("bad pattern/count record: %q", line)
+		}
+		re := regexp.MustCompile(fields[0])
+		var got []string
+		total := 0
+		for _, name := range names {
+			if !re.MatchString(name) {
+				continue
+			}
+			seen[name]++
+			got = append(got, name)
+			cost := 1
+			if profileCost, ok := costs[name]; ok {
+				cost = profileCost
+			}
+			total += cost
+		}
+		if !reflect.DeepEqual(got, wantGroups[group]) || total != wantCosts[group] {
+			t.Fatalf("group %d got roots %v cost %d, want %v cost %d", group, got, total, wantGroups[group], wantCosts[group])
+		}
+		if fields[1] != strconv.Itoa(len(got)) {
+			t.Fatalf("pattern/count disagree: %q", line)
+		}
+	}
+	for _, name := range names {
+		if seen[name] != 1 {
+			t.Fatalf("root %q executed in %d groups", name, seen[name])
+		}
+	}
+}
+
+func TestRaceInventoryUnprofiledRootsAreDistributed(t *testing.T) {
+	t.Parallel()
+	for _, tc := range []struct {
+		name, profile, isolated string
+	}{
+		{"partial", "example/pkg\tTestSlowA\t50000\nexample/pkg\tTestSlowB\t10000\n", ""},
+		{"empty", "", ""},
+		{"isolated", "example/pkg\tTestSlowA\t50000\nexample/pkg\tTestSlowB\t10000\n", "TestSlowA"},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			names := []string{"TestSlowA", "TestSlowB"}
+			for i := 0; i < 60; i++ {
+				names = append(names, fmt.Sprintf("TestNew%02d", i))
+			}
+			dir := t.TempDir()
+			inventory, profile := filepath.Join(dir, "inventory"), filepath.Join(dir, "profile")
+			if err := os.WriteFile(inventory, []byte(strings.Join(names, "\n")), 0600); err != nil {
+				t.Fatal(err)
+			}
+			if err := os.WriteFile(profile, []byte(tc.profile), 0600); err != nil {
+				t.Fatal(err)
+			}
+			out, err := exec.Command("bash", "-c", `set -u; source ./ut_tools.bash
+partition_race_test_inventory "$1" 4 cost-lpt "$3" example/pkg "$2" || exit $?
+for ((i=0;i<${#shard_patterns[@]};i++)); do printf '%s\t%s\n' "${shard_patterns[i]}" "${shard_counts[i]}"; done`,
+				"bash", inventory, profile, tc.isolated).CombinedOutput()
+			if err != nil {
+				t.Fatalf("partition: %v\n%s", err, out)
+			}
+			lines := strings.Split(strings.TrimSpace(string(out)), "\n")
+			if len(lines) != 4 {
+				t.Fatalf("got %d groups, want 4", len(lines))
+			}
+			seen := make(map[string]int)
+			var unprofiledCounts []int
+			for group, line := range lines {
+				fields := strings.Split(line, "\t")
+				if len(fields) != 2 {
+					t.Fatalf("bad pattern/count record: %q", line)
+				}
+				re := regexp.MustCompile(fields[0])
+				matched, unprofiled := 0, 0
+				for _, name := range names {
+					if re.MatchString(name) {
+						seen[name]++
+						matched++
+						if !strings.Contains(tc.profile, "\t"+name+"\t") {
+							unprofiled++
+						}
+					}
+				}
+				if fields[1] != strconv.Itoa(matched) {
+					t.Fatalf("pattern/count disagree: %q, matched %d", line, matched)
+				}
+				if tc.isolated != "" && group == 0 {
+					if matched != 1 || !re.MatchString(tc.isolated) {
+						t.Fatalf("isolated group selected unexpected roots: %q", fields[0])
+					}
+					continue
+				}
+				unprofiledCounts = append(unprofiledCounts, unprofiled)
+			}
+			for _, name := range names {
+				if seen[name] != 1 {
+					t.Fatalf("root %q selected in %d groups", name, seen[name])
+				}
+			}
+			slices.Sort(unprofiledCounts)
+			if unprofiledCounts[len(unprofiledCounts)-1]-unp
```

**File**: `optools/ut_tools.bash` (modified, +76/-11)
```diff
@@ -119,19 +119,22 @@ function install_go_ut_analysis() {
 
 # Partition roots from the exact race binary. Keep each root indivisible so
 # subtests, fuzz seeds and internal stress loops retain their ordinary selection.
-# Callers own shard_patterns, shard_counts and test_count in their local scope.
+# Callers own shard_patterns, shard_counts and test_count in their local scope;
+# cost-lpt also returns profiled_count.
 # Bash dynamic scoping keeps this compatible with Bash 3.2.
 function partition_race_test_inventory() {
     local inventory=$1 groups=$2 layout=$3 isolated_root=${4:-}
+    local package=${5:-} profile=${6:-}
     local name escaped meta index=0 group width duplicates priority hint alternatives
+    local cost
     local isolated=0
-    local -a names=() ranked_names=()
+    local -a names=() ranked_names=() costs=() ranked_costs=() group_costs=() group_unknown=()
 
     shard_patterns=()
     shard_counts=()
     test_count=0
     if ! [[ "${groups}" =~ ^[1-9][0-9]*$ ]] || (( groups > 64 )) ||
-        [[ "${layout}" != roundrobin && "${layout}" != contiguous && "${layout}" != cost-roundrobin ]] ||
+        [[ "${layout}" != roundrobin && "${layout}" != contiguous && "${layout}" != cost-roundrobin && "${layout}" != cost-lpt ]] ||
         [[ ! -r "${inventory}" ]]; then
         return 2
     fi
@@ -155,7 +158,7 @@ function partition_race_test_inventory() {
     if (( isolated == 1 )); then
         # Reserve one existing process generation for a measured long root.
         # Never split its subtests or enlarge the caller's process/CPU budget.
-        (( groups > 1 )) && [[ "${layout}" == roundrobin ]] || return 2
+        (( groups > 1 )) && [[ "${layout}" == roundrobin || "${layout}" == cost-lpt ]] || return 2
     fi
 
     if [[ "${layout}" == cost-roundrobin ]]; then
@@ -180,18 +183,74 @@ function partition_race_test_inventory() {
         names=("${ranked_names[@]}")
     fi
 
+    if [[ "${layout}" == cost-lpt ]]; then
+        # Profile costs are positive milliseconds. An unprofiled root has
+        # cost zero and stays after measured roots in binary order. Read the
+        # profile once so a growing test inventory does not make this quadratic.
+        profiled_count=0
+        [[ -n "${package}" && -f "${profile}" && -r "${profile}" ]] || return 2
+        local ranked_rows
+        ranked_rows=$(
+            set -o pipefail
+            printf '%s\n' "${names[@]}" | LC_ALL=C awk -F '\t' -v package="${package}" '
+                FILENAME == "-" { roots[++count] = $0; wanted[$0] = 1; next }
+                $1 == package && ($2 in wanted) {
+                    if (NF != 3 || $3 !~ /^[1-9][0-9]*$/ || length($3) > 10 || ($2 in recorded)) {
+                        failed = 1
+                        exit 2
+                    }
+                    recorded[$2] = $3
+                }
+                END {
+                    if (failed) exit 2
+                    for (i = 1; i <= count; i++) {
+                        name = roots[i]
+                        printf "%s\t%d\t%s\n", (name in recorded) ? recorded[name] : "0", i-1, name
+                    }
+                }
+            ' - "${profile}" | LC_ALL=C sort -t $'\t' -k1,1nr -k2,2n
+        ) || return 2
+        ranked_names=()
+        ranked_costs=()
+        while IFS=$'\t' read -r cost index name; do
+            ranked_names+=("${name}")
+            ranked_costs+=("${cost}")
+            if [[ "${cost}" != 0 ]]; then profiled_count=$((profiled_count + 1)); fi
+        done <<< "${ranked_rows}"
+        (( ${#ranked_names[@]} == ${#names[@]} )) || return 2
+        names=("${ranked_names[@]}")
+        costs=("${ranked_costs[@]}")
+        index=0
+    fi
+
     width=$(( (${#names[@]} + groups - 1) / groups ))
     for (( group=0; group<groups; group++ )); do
         shard_patterns[group]=''
         shard_counts[group]=0
+        group_costs[group]=0
+        group_unknown[group]=0
     done
     for name in "${names[@]}"; do
-        if (( isolated == 1 )); then
-            if [[ "${name}" == "${isolated_root}" ]]; then
-                group=0
-            else
-                group=$(( 1 + index % (groups - 1) ))
-            fi
+        if (( isolated == 1 )) && [[ "${name}" == "${isolated_root}" ]]; then
+            group=0
+        elif [[ "${layout}" == cost-lpt ]]; then
+            group=0
+            if (( isolated == 1 )); then group=1; fi
+            for (( priority=group+1; priority<groups; priority++ )); do
+                if (( costs[index] == 0 )); then
+                    # A partial profile says nothing about the cost of new
+                    # roots. Spread them first by count so an old profile
+                    # cannot funnel all new tests into one slow batch.
+                    if (( group_unknown[priority] < group_unknown[group] ||
+                          (group_unknown[priority] == group_unknown[group] && group_costs[priority] < group_costs[group]) )); then

```

**File**: `optools/ut_tools_test.go` (modified, +6/-0)
```diff
@@ -737,6 +737,12 @@ func TestSummarizeUTSetupReportsCumulativePhases(t *testing.T) {
 	if !strings.Contains(text, "fixture=shared-cluster phase=hour-start count=1 total=62.05m max=62.05m") {
 		t.Fatalf("missing hour duration summary: %s", text)
 	}
+	if !strings.Contains(text, "slow phase fixture=shared-cluster phase=hour-start duration=62.05m status=ready package=example/cluster test=TestCluster4 pid=? cluster=?") {
+		t.Fatalf("slow phase owner missing: %s", text)
+	}
+	if count := strings.Count(text, "[ut_setup] slow phase "); count != 5 {
+		t.Fatalf("slow phase output is not bounded to five records: got %d: %s", count, text)
+	}
 	if !strings.Contains(text, "fixture=issue26875 phase=database-create count=1 total=100.00ms max=100.00ms errors=1") {
 		t.Fatalf("missing setup error summary: %s", text)
 	}
```

**File**: `pkg/sql/colexec/aggexec/vector_matmul_alloc_test.go` (modified, +7/-3)
```diff
@@ -114,13 +114,17 @@ func vmParseBoundCoversParse(t *testing.T, nq, dim int) {
 			if name == "vecblock-json" && nq > 1 {
 				continue
 			}
-			// other goroutines can only add to the process's allocation; take the least of
-			// several runs. Each is cold: sync.Pool keeps a victim cache through one garbage
-			// collection, so collect once more than vmGoAlloc does to empty sonic's pools.
+			// Other goroutines can only add allocations. Retry a failing measurement;
+			// one passing sample already establishes the bound. Each is cold: sync.Pool
+			// keeps a victim cache through one garbage collection, so collect once more
+			// than vmGoAlloc does to empty sonic's pools.
 			alloc := uint64(math.MaxUint64)
 			for range 5 {
 				runtime.GC()
 				alloc = min(alloc, vmGoAlloc(func() { _, _ = parseVectorMatmulConfig(raw, typ) }))
+				if alloc <= bound {
+					break
+				}
 			}
 			require.LessOrEqual(t, alloc, bound, msg)
 		}
```

---

### Incident Patch 3: `86016c47` (2026-12-10)
**Commit Message**: Add gated LogService fault injection for nightly regression (#33846)

## What type of PR is this?

- [x] API-change
- [x] BUG
- [x] Test and CI

## Which issue(s) this PR fixes:

Fixes #33189. Related to #32133, #32534, #32912, #32916, #32933 and
#32934.

## What this PR does / why we need it:

The ordinary nightly regression cannot inject faults into a LogService
process through SQL. This adds a `LOG` target to `fault_inject()`,
resolves LogStores from HAKeeper cluster details, and sends bounded
control RPCs to selected stores. The LogService receiver and fault hooks
compile only with `BUILD_TAGS=mo_nightly_fault_injection`. The ordinary
production build rejects the control RPC even when the runtime flag is
set. The tagged test build also requires
`logservice.enable-fault-injection = true`; SQL invocation is restricted
to sys moadmin.

The hooks cover one-shot failures before Append/AppendWAL commit and
lost replies after successful Append/AppendWAL, Read, GetTruncate, and
LogStore heartbeat handling. Fault-point listing includes attempted
trigger counts, and actual lost-reply hits are logged. Bulk control fans
out concurrently so one unavailable LogStore does not starve the other

**File**: `docs/design/20261210-logservice-nightly-fault-control.md` (added, +119/-0)
```diff
@@ -0,0 +1,119 @@
+# LogService fault control for isolated nightly runs
+
+Status: the PR author reports misuxi approved this design outside GitHub, as
+recorded in [the PR discussion](https://github.com/matrixorigin/matrixone/pull/33846#issuecomment-7577600236).
+GitHub review requirements still apply; the nightly lane is not ready to enable.
+
+Owner: `jiangxinmeng1` owns the MatrixOne implementation and the nightly
+workflow integration. `@LeftHandCold` and `@XuPeng-SH` are the LogService code
+owners and design decision reviewers. The nightly lane is tracked in
+[`mo-nightly-regression#1994`](https://github.com/matrixorigin/mo-nightly-regression/pull/1994);
+its workflow owner (`jiangxinmeng1`) must accept the artifact and network
+isolation gates below
+before that lane is enabled.
+
+Owning issue: [`matrixone#33189`](https://github.com/matrixorigin/matrixone/issues/33189).
+Implementation: [`matrixone#33846`](https://github.com/matrixorigin/matrixone/pull/33846).
+
+## Problem and invariant
+
+The nightly SQL harness can inject CN and TN faults but cannot target a
+LogStore. It therefore cannot reliably exercise reply loss, pre-commit failure,
+or quorum loss through the same SQL-driven cluster test. The test needs a way to
+select LogStores, trigger one-shot faults, and verify that each fault was hit.
+
+The safety invariant is that a release `mo-service` cannot execute a
+state-changing LogService fault-control RPC, even if a configuration file sets
+`enable-fault-injection = true`. A tagged test binary may execute it only in an
+ephemeral, network-isolated cluster where the runtime flag is enabled. No
+release image or shared test cluster may contain that tagged binary.
+
+Success means the ordinary build rejects `FAULT_INJECT` and all LogService
+fault hooks are inert; the tagged build can run bounded one-shot faults in the
+isolated nightly lane; and the nightly run records the image digest, source
+revision, fault hits, final data ledger, and cleanup outcome.
+
+## Decision and alternatives
+
+The current CN/TN-only `fault_inject()` surface cannot reach a LogStore. Adding
+an internal `LOG` target reuses SQL admission and HAKeeper discovery. The CN
+sends a bounded request to each selected LogStore; the LogStore owns its local
+fault map and the decision to reject or execute the request. Keeping only a
+runtime flag would leave the state-changing receiver in release binaries and
+would require new receiving-service authentication. Compiling the receiver and
+hooks only with `mo_nightly_fault_injection` is the chosen release boundary.
+
+This is a test capability, not a supported operator API. The wire method is
+reserved for a test build. No catalog or durable state changes. The fault map
+is process-local and disappears when its LogStore process exits.
+
+## Control and failure flow
+
+1. Existing `fault_inject()` SQL admission permits the sys `moadmin` caller.
+   The `LOG` target resolves LogStore UUIDs and service addresses from
+   HAKeeper cluster details. An explicit UUID set limits the fanout; the empty
+   set selects the discovered stores in stable UUID order.
+2. The CN sends each control RPC with a five-second per-store deadline and a
+   ten-second overall deadline. Each destination has its own result slot, so
+   one unreachable LogStore does not prevent requests to the others. The
+   response records per-store errors instead of claiming a global success.
+3. The default build has a separate `!mo_nightly_fault_injection` receiver that
+   always returns `NotSupported`; its reply-loss and pre-commit hooks return
+   false. Setting the runtime flag cannot change those compile-time facts.
+4. The tagged receiver checks `enable-fault-injection` before changing the
+   process-local fault map. Fault hooks check that flag and the fault-map
+   status, honor RPC cancellation, and log actual reply-loss hits. A process
+   restart clears all injected state.
+5. The test records fault-point hit counts and compares the TN's final table
+   with an external ledger after restart. A missing hit, late hit, mismatched
+   ledger, unexpected process restart, or cleanup failure fails the lane.
+
+The tagged receiver has no authenticated caller identity at its own RPC
+boundary. Its security boundary is therefore the isolated test network, not
+the SQL privilege check alone. Do not deploy the tagged binary in a shared or
+production network. If that deployment is ever required, add and review
+receiving-service authorization first.
+
+## Build and release separation
+
+The release and ordinary CI build use the Makefile's empty `BUILD_TAGS` value.
+They compile `fault_inject_default.go`; `FAULT_INJECT` remains rejected. The
+nightly lane must build a **separate immutable test image** from the exact
+MatrixOne revision with `BUILD_TAGS=mo_nightly_fault_injection`, publish it
+under a test-only image name or digest, and record the tag and digest in its
+evidence. The lane must check the embedded Go bui
```

**File**: `pkg/logservice/client.go` (modified, +27/-1)
```diff
@@ -190,6 +190,14 @@ func NewStandbyClient(ctx context.Context, sid string, cfg ClientConfig) (Standb
 // NewStandbyClientWithRetry creates a Log Service client with retry.
 func NewStandbyClientWithRetry(
 	ctx context.Context, sid string, cfg ClientConfig,
+) StandbyClient {
+	return newStandbyClientWithRetry(ctx, sid, cfg, nil)
+}
+
+// onBackoff is an optional test observer. It runs after the retry timer is
+// created, immediately before the cancellation-aware wait begins.
+func newStandbyClientWithRetry(
+	ctx context.Context, sid string, cfg ClientConfig, onBackoff func(),
 ) StandbyClient {
 	var c StandbyClient
 	createFn := func() error {
@@ -212,11 +220,29 @@ func NewStandbyClientWithRetry(
 			return nil
 
 		case <-timer.C:
+			if ctx.Err() != nil {
+				return nil
+			}
 			panic("failed to create logservice client")
 
 		default:
 			if err := createFn(); err != nil {
-				time.Sleep(time.Second * 3)
+				retry := time.NewTimer(time.Second * 3)
+				if onBackoff != nil {
+					onBackoff()
+				}
+				select {
+				case <-ctx.Done():
+					retry.Stop()
+					return nil
+				case <-timer.C:
+					retry.Stop()
+					if ctx.Err() != nil {
+						return nil
+					}
+					panic("failed to create logservice client")
+				case <-retry.C:
+				}
 				continue
 			}
 			return c
```

**File**: `pkg/logservice/config.go` (modified, +3/-0)
```diff
@@ -69,6 +69,9 @@ var (
 
 // Config defines the Configurations supported by the Log Service.
 type Config struct {
+	// EnableFaultInjection permits the internal fault-injection RPC in binaries
+	// built with mo_nightly_fault_injection. It defaults to false.
+	EnableFaultInjection bool `toml:"enable-fault-injection"`
 	// CatalogMetadataMaintenance requires the controlled stop of all legacy
 	// HAKeeper executors before enabling; its durable latch cannot be unset.
 	CatalogMetadataMaintenance bool `toml:"catalog-metadata-maintenance"`
```

**File**: `pkg/logservice/fault_inject.go` (added, +59/-0)
```diff
@@ -0,0 +1,59 @@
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
+package logservice
+
+import (
+	"context"
+	"sync"
+	"time"
+
+	pb "github.com/matrixorigin/matrixone/pkg/pb/logservice"
+)
+
+// InjectFault sends one bounded control request to a LogStore. The server
+// accepts it only in a nightly fault-injection build with the runtime flag set.
+func InjectFault(ctx context.Context, sid, address, command, parameter string) (string, error) {
+	ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
+	defer cancel()
+	respPool := &sync.Pool{}
+	respPool.New = func() any { return &RPCResponse{pool: respPool} }
+	client, err := getRPCClient(ctx, sid, address, respPool,
+		defaultMaxMessageSize, false, 5*time.Second, "fault-inject")
+	if err != nil {
+		return "", err
+	}
+	defer client.Close()
+	req := &RPCRequest{Request: pb.Request{
+		Method: pb.FAULT_INJECT,
+		FaultInjectRequest: &pb.FaultInjectRequest{
+			Method: command, Parameters: parameter,
+		},
+	}}
+	future, err := client.Send(ctx, address, req)
+	if err != nil {
+		return "", err
+	}
+	defer future.Close()
+	msg, err := future.Get()
+	if err != nil {
+		return "", err
+	}
+	resp := msg.(*RPCResponse)
+	defer resp.Release()
+	if err := toError(ctx, resp.Response); err != nil {
+		return "", err
+	}
+	return resp.FaultInjectResult, nil
+}
```

**File**: `pkg/logservice/fault_inject_default.go` (added, +43/-0)
```diff
@@ -0,0 +1,43 @@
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
+//go:build !mo_nightly_fault_injection
+
+package logservice
+
+import (
+	"context"
+
+	"github.com/matrixorigin/matrixone/pkg/common/moerr"
+	pb "github.com/matrixorigin/matrixone/pkg/pb/logservice"
+)
+
+const logFaultControlCompiled = false
+
+// Production binaries never accept the state-changing LogService control RPC,
+// even if a deployment accidentally enables the runtime test flag.
+func (s *Service) handleFaultInject(ctx context.Context, req pb.Request) pb.Response {
+	resp := getResponse(req)
+	resp.ErrorCode, resp.ErrorMessage = toErrorCode(
+		moerr.NewNotSupported(ctx, "logservice fault injection is unavailable in this build"))
+	return resp
+}
+
+func (s *Service) shouldDropLogServiceReply(context.Context, pb.MethodType) bool {
+	return false
+}
+
+func (s *Service) shouldFailAppendBeforeCommit(context.Context, bool) bool {
+	return false
+}
```

**File**: `pkg/logservice/fault_inject_nightly.go` (added, +84/-0)
```diff
@@ -0,0 +1,84 @@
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
+//go:build mo_nightly_fault_injection
+
+package logservice
+
+import (
+	"context"
+
+	"github.com/matrixorigin/matrixone/pkg/common/moerr"
+	"github.com/matrixorigin/matrixone/pkg/logutil"
+	pb "github.com/matrixorigin/matrixone/pkg/pb/logservice"
+	"github.com/matrixorigin/matrixone/pkg/util/fault"
+	"go.uber.org/zap"
+)
+
+const logFaultControlCompiled = true
+
+func (s *Service) handleFaultInject(ctx context.Context, req pb.Request) pb.Response {
+	resp := getResponse(req)
+	if !s.cfg.EnableFaultInjection {
+		resp.ErrorCode, resp.ErrorMessage = toErrorCode(
+			moerr.NewNotSupported(ctx, "logservice fault injection is disabled"))
+		return resp
+	}
+	if req.FaultInjectRequest == nil {
+		resp.ErrorCode, resp.ErrorMessage = toErrorCode(
+			moerr.NewNotSupported(ctx, "missing fault injection request"))
+		return resp
+	}
+	resp.FaultInjectResult = fault.HandleFaultInject(ctx,
+		req.FaultInjectRequest.Method, req.FaultInjectRequest.Parameters)
+	return resp
+}
+
+func (s *Service) shouldDropLogServiceReply(ctx context.Context, method pb.MethodType) bool {
+	if !s.cfg.EnableFaultInjection || !fault.Status() {
+		return false
+	}
+	var point string
+	switch method {
+	case pb.APPEND:
+		point = "logservice_append_reply_lost"
+	case pb.APPEND_WAL:
+		point = "logservice_append_wal_reply_lost"
+	case pb.READ:
+		point = "logservice_read_reply_lost"
+	case pb.GET_TRUNCATE:
+		point = "logservice_get_truncate_reply_lost"
+	case pb.LOG_HEARTBEAT:
+		point = "logservice_log_heartbeat_reply_lost"
+	default:
+		return false
+	}
+	_, _, hit := fault.TriggerFaultWithContext(ctx, point)
+	if hit {
+		logutil.Info("logservice reply loss injected", zap.String("fault_point", point))
+	}
+	return hit
+}
+
+func (s *Service) shouldFailAppendBeforeCommit(ctx context.Context, wal bool) bool {
+	if !s.cfg.EnableFaultInjection || !fault.Status() {
+		return false
+	}
+	point := "logservice_append_before_commit"
+	if wal {
+		point = "logservice_append_wal_before_commit"
+	}
+	_, _, hit := fault.TriggerFaultWithContext(ctx, point)
+	return hit
+}
```

**File**: `pkg/logservice/fault_inject_test.go` (added, +212/-0)
```diff
@@ -0,0 +1,212 @@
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
+package logservice
+
+import (
+	"context"
+	"encoding/json"
+	"testing"
+	"time"
+
+	"github.com/lni/dragonboat/v4"
+	"github.com/lni/vfs"
+	"github.com/stretchr/testify/require"
+
+	pb "github.com/matrixorigin/matrixone/pkg/pb/logservice"
+	"github.com/matrixorigin/matrixone/pkg/util/fault"
+)
+
+func TestLogServiceFaultControlGate(t *testing.T) {
+	ctx := context.Background()
+	req := pb.Request{Method: pb.FAULT_INJECT, FaultInjectRequest: &pb.FaultInjectRequest{
+		Method: fault.StatusFault,
+	}}
+	s := &Service{}
+	resp, _ := s.handle(ctx, req, nil)
+	require.Error(t, toError(ctx, resp))
+
+	s.cfg.EnableFaultInjection = true
+	if !logFaultControlCompiled {
+		resp, _ = s.handle(ctx, req, nil)
+		require.ErrorContains(t, toError(ctx, resp), "unavailable in this build")
+		return
+	}
+	resp, _ = s.handle(ctx, pb.Request{Method: pb.FAULT_INJECT}, nil)
+	require.Error(t, toError(ctx, resp))
+	resp, _ = s.handle(ctx, req, nil)
+	require.NoError(t, toError(ctx, resp))
+	require.Contains(t, resp.FaultInjectResult, "disabled")
+}
+
+func TestStandbyRetryHonorsCancellationDuringBackoff(t *testing.T) {
+	cfg := ClientConfig{} // validation fails before any network request
+	require.Error(t, cfg.ValidateStandbyClient())
+	cancelled, cancelNow := context.WithCancel(context.Background())
+	cancelNow()
+	require.Nil(t, NewStandbyClientWithRetry(cancelled, "", cfg))
+	ctx, cancel := context.WithCancel(context.Background())
+	t.Cleanup(cancel)
+	backoffStarted := make(chan struct{}, 1)
+	done := make(chan StandbyClient, 1)
+	go func() {
+		done <- newStandbyClientWithRetry(ctx, "", cfg, func() {
+			select {
+			case backoffStarted <- struct{}{}:
+			default:
+			}
+		})
+	}()
+	select {
+	case <-backoffStarted:
+	case <-time.After(2 * time.Second):
+		t.Fatal("standby retry never entered backoff")
+	}
+	cancel()
+	select {
+	case client := <-done:
+		require.Nil(t, client)
+	case <-time.After(500 * time.Millisecond):
+		t.Fatal("standby retry ignored caller cancellation during backoff")
+	}
+}
+
+func TestInjectFaultHonorsCanceledContext(t *testing.T) {
+	ctx, cancel := context.WithCancel(context.Background())
+	cancel()
+	_, err := InjectFault(ctx, "", "127.0.0.1:1", fault.StatusFault, "")
+	require.ErrorIs(t, err, context.Canceled)
+}
+
+func TestLogServiceOneShotFaultPhases(t *testing.T) {
+	ctx := context.Background()
+	fault.Disable()
+	require.True(t, fault.Enable())
+	t.Cleanup(func() { fault.Disable() })
+	s := &Service{cfg: Config{EnableFaultInjection: true}}
+	if !logFaultControlCompiled {
+		for _, point := range []string{
+			"logservice_append_before_commit",
+			"logservice_append_wal_before_commit",
+			"logservice_append_wal_reply_lost",
+		} {
+			require.NoError(t, fault.AddFaultPoint(ctx, point, "1:1::", "return", 0, "", false))
+		}
+		require.False(t, s.shouldFailAppendBeforeCommit(ctx, false))
+		require.False(t, s.shouldFailAppendBeforeCommit(ctx, true))
+		require.False(t, s.shouldDropLogServiceReply(ctx, pb.APPEND_WAL))
+		return
+	}
+
+	for _, tc := range []struct {
+		method pb.MethodType
+		point  string
+	}{
+		{pb.APPEND, "logservice_append_before_commit"},
+		{pb.APPEND_WAL, "logservice_append_wal_before_commit"},
+	} {
+		require.NoError(t, fault.AddFaultPoint(ctx, tc.point, "1:1::", "return", 0, "", false))
+		resp, _ := s.handle(ctx, pb.Request{Method: tc.method}, nil)
+		require.ErrorIs(t, toError(ctx, resp), dragonboat.ErrTimeout)
+		var points []fault.Point
+		require.NoError(t, json.Unmarshal([]byte(fault.ListAllFaultPoints()), &points))
+		require.Len(t, points, 1)
+		require.Equal(t, tc.point, points[0].Name)
+		require.Equal(t, int64(1), points[0].Count)
+		_, err := fault.RemoveFaultPoint(ctx, tc.point)
+		require.NoError(t, err)
+	}
+
+	point := "logservice_append_wal_reply_lost"
+	require.NoError(t, fault.AddFaultPoint(ctx, point, "1:1::", "return", 0, "", false))
+	require.True(t, s.shouldDropLogServiceReply(ctx, pb.APPEND_WAL))
+	require.False(t, s.shouldDropLogServiceReply(ctx, pb.APPEND_WAL))
+	require.False(t, s.shouldDropLogServiceReply(ctx, pb.FAULT_INJECT))
+
+	require.NoError(t, fault.AddFaultPoint(ctx, point, "1:1::", "wait", 0, "", false))
+	cancelCtx, cancel := context.WithTimeout(ctx, 50*time.Millisecond)
+	defer cancel()
+	started := time.Now()
+	require.True(t, s.shouldDropLogServiceReply(cancelCtx, pb.APPEND_WAL))
+	require.Less(t, time.Since(sta
```

**File**: `pkg/logservice/recovery_33008_test.go` (modified, +1/-0)
```diff
@@ -175,6 +175,7 @@ func testRecoverExistingReplicaWithoutRetiredStore(t *testing.T, staleStartupVie
 	require.Error(t, err, "one surviving data voter must not commit")
 	waitForRecoveryPeers(t, ctx, []*Service{a, c})
 	readMembership(c, 0, members)
+	readMembership(a, 0, members)
 	waitForRecovery(t, ctx, "reopened HAKeeper client", 10*time.Second, time.Second, func(attempt context.Context) bool {
 		var err error
 		c.haClient, err = NewLogHAKeeperClient(attempt, c.ID(), clientConfig)
```

#### Recent Merged Pull Requests:
- **PR #34320** (2026-12-11): [4.2.9-hotfix] Backport Aliyun EOF handling for fresh TN outputs (@LeftHandCold)
- **PR #34312** (2026-12-11): test(embed): synchronize cross-CN delete checks (@XuPeng-SH)
- **PR #34309** (2026-12-11): fix(system): do not log from package init (@zuyu)
- **PR #34307** (2026-12-11): perf: reduce floating SUM join execution overhead (@XuPeng-SH)
- **PR #34304** (2026-12-11): perf(test): reduce race UT scheduling and fixture overhead (@XuPeng-SH)
- **PR #34302** (2026-12-10): test: isolate publication account drop timeouts (@XuPeng-SH)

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

## X. frontend,plan): return ER_UNSUPPORTED_PS for unsupported prepared statements

**RULE**:
When implementing operations in `pkg/common/moerr/error.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1043eca7`: frontend,plan): return ER_UNSUPPORTED_PS for unsupported prepared statements. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/common/moerr/error.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	ErrUnsupportedPS          uint16 = 20355
	ErrUnsupportedPS:                {ER_UNSUPPORTED_PS, []string{MySQLDefaultSqlState}, "This command is not supported in the prepared statement protocol yet"},
func NewUnsupportedPS(ctx context.Context) *Error {
	return newError(ctx, ErrUnsupportedPS)
}

```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1043eca7` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
