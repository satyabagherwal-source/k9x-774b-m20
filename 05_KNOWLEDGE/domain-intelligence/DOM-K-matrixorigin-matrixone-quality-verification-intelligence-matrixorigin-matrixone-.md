# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: matrixorigin/matrixone Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin/matrixone",
  "source_url": "https://github.com/matrixorigin/matrixone",
  "source_version": "80594934",
  "license": "Apache-2.0",
  "timestamp": "2026-12-09T19:35:25.992Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-matrixorigin-matrixone",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin/matrixone](https://github.com/matrixorigin/matrixone) (Revision: `80594934`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-09T19:35:25.992Z`  
> **Learning ID**: `learn-github-matrixorigin-matrixone`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin/matrixone:

# Forensic Learning Record (Deep Inspection): matrixorigin/matrixone

> **Canonical Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-09T19:35:24.111Z  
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
- **Issue #34188** (2026-12-09): **perf(test): reduce duplicate UT input work**
  *Symptoms*: ## Summary  - reuse aggregate SUM input batches within selected parent subtests - reduce repeated multi-batch inputs while preserving two-sided BatchMerge checks - remove Decimal64 order combinations that are identical for zero or one keyed row - reduce ordinary AVG spill inputs while retaining a full-size 5,000-row two-stage control  The PR contains only four deterministic SUM/AVG test changes. It does not change production logging, shared fixtures, test timeouts, or short-mode coverage.  ## Validation  - Independent focused reviews: no blocking findings - Full non-short race for the changed SUM tests - Full non-short race for `TestGroupDerivesAvgFromSumAndCount`: 11.067s - Exact FLOAT/DOUBLE parent+chunk filtering: 1.909s - `go vet ./pkg/sql/colexec/aggexec ./pkg/sql/colexec/group`  Targeted local macOS/arm64 runs showed wall-time reductions of about 26% for the SUM counting test, 25% for the float-fill test, and 47% for the AVG spill test. Incremental SCA and incremental UT Racing remain required for final acceptance. 

- **Issue #34187** (2026-12-09): **[4.2-dev] Fix correlated DISTINCT cardinality and EXISTS ancestor gates**
  *Symptoms*: ## What type of PR is this?  - [ ] API-change - [x] BUG - [x] Improvement - [ ] Documentation - [ ] Feature - [ ] Test and CI - [ ] Code Refactoring  ## Which issue(s) this PR fixes:  Closes #34118. Related to #33981 and #33982.  ## What this PR does / why we need it:  - Count the original DISTINCT key among matching scalar subquery rows. Return a matched row and keep the ordinary SINGLE-join cardinality error when two distinct values match. Preserve hash lookup for equality predicates and use bounded, execution-local reuse for repeated range probes. - Preserve branch-local, row-independent ancestor predicates across nested EXISTS reductions. Keep NULL and NOT EXISTS behavior and the enclosing row filters. - Validate framed ENUM domain definitions without allocating member headers when the binder only needs validation.  The review follow-up enforces the memo allocation-owner invariant and prepares the first matched grouping key once per probe. Correlation pull-up keeps local filter terms below the scalar aggregate, including in UPDATE.  The 4.2.10 scope covers the qualified DISTINCT and ancestor-gate cases. A UNION arm that reads both its own rows and multiple ancestor bindings can still return 20102. Some conditional and paginated scalar shapes also remain open.  Validation against the current 4.2-dev base includes 177 passing correlated-subquery BVT statements, 270 outer-join comparisons against MySQL, 21 native prepared-statement controls, targeted race tests, two-CN execu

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

### Incident Patch 1: `33c7751b` (2026-12-09)
**Commit Message**: fix(merge): apply backpressure to vacuum scans (#34015)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Related: https://github.com/matrixorigin/matrixflow/issues/23655

## What this PR does / why we need it:

Vacuum checks could keep scanning and enqueueing compact candidates
while merge scheduling was paused for memory pressure. Apply
backpressure within the existing MergeScheduler:

- Coalesce recurring Vacuum intents per table; preserve explicit
manual/policy lifetimes.
- Gate scans on existing memory headroom, same-table merge completion,
and one in-flight slot. Background scans also wait for pending
same-table manual requests (merge or Vacuum). Ready manual Vacuum
requests have priority for the global slot; unrelated scans can still
proceed during cooldown. Bound automatic compact batches to 10
candidates.
- Admit fresh results via the existing reservation lifecycle. Discard
denied candidates; a batch with no admission progress cools down for one
minute without changing ordinary merge backoff.
- Preserve one final manual Vacuum attempt when 

**File**: `pkg/vm/engine/tae/db/merge/object_notification_test.go` (modified, +1/-1)
```diff
@@ -83,7 +83,7 @@ func TestObjectOpsDoesNotPostponeEarlierTrigger(t *testing.T) {
 	for i := 0; i <= objectOpsTriggerThreshold; i++ {
 		sched.OnCreateNonAppendObject(table)
 	}
-	sched.handleTaskTrigger(sched.generation.Load(), NewMMsgTaskTrigger(table).WithByUser(true))
+	sched.handleTaskTrigger(NewMMsgTaskTrigger(table).WithByUser(true))
 	readyAt := supp.todo.readyAt
 
 	sched.drainPendingObjectOps()
```

**File**: `pkg/vm/engine/tae/db/merge/reservation_accounting_probe_test.go` (modified, +49/-51)
```diff
@@ -242,7 +242,7 @@ func runMergeReservationAccountingProbe(t *testing.T, originSize uint32, checkGl
 					// Run the real single-threaded scheduler transition directly.
 					// No service, worker goroutine, wall-clock sleep, or fake
 					// operator state is involved.
-					sched.handleTaskTrigger(nil, trigger)
+					sched.handleTaskTrigger(trigger)
 					supp := sched.supps[table.ID()]
 					require.False(t, sched.allPaused)
 					require.False(t, supp.paused)
@@ -333,7 +333,7 @@ func TestMergeReservationContinuesAfterDenial(t *testing.T) {
 	trigger := NewMMsgTaskTrigger(table).WithByUser(true).WithAssignedTasks([]mergeTask{
 		{objs: table.stats[:3]}, {objs: table.stats[3:6]}, {objs: table.stats[6:]},
 	})
-	sched.handleTaskTrigger(nil, trigger)
+	sched.handleTaskTrigger(trigger)
 	supp := sched.supps[table.ID()]
 	sched.doSched(nil, supp.todo)
 	require.Len(t, executor.tasks, 2)
@@ -410,7 +410,7 @@ func TestMergeReservationInlineCompletion(t *testing.T) {
 	trigger := NewMMsgTaskTrigger(table).WithAssignedTasks([]mergeTask{
 		{objs: table.stats[:3]}, {objs: table.stats[3:6]}, {objs: table.stats[6:]},
 	})
-	sched.handleTaskTrigger(nil, trigger)
+	sched.handleTaskTrigger(trigger)
 	supp := sched.supps[table.ID()]
 	sched.doSched(nil, supp.todo)
 	t.Cleanup(func() {
@@ -744,7 +744,7 @@ func TestOldMergeCompletionCannotWakeReplacementTable(t *testing.T) {
 	oldSupporter.AddTask()
 	observer := sched.taskObserverFactory(oldSupporter, 40, rc)
 	observer.Admit()
-	sched.handleTaskTrigger(nil, NewMMsgTaskTrigger(table).WithAssignedTasks([]mergeTask{{eSize: 1}}))
+	sched.handleTaskTrigger(NewMMsgTaskTrigger(table).WithAssignedTasks([]mergeTask{{eSize: 1}}))
 	oldSupporter.todo.table = &droppedMergeTable{MergeTable: table}
 	sched.doSched(nil, oldSupporter.todo)
 	require.Empty(t, sched.pendingOneShots)
@@ -792,7 +792,7 @@ func TestManualMergeRetrySurvivesMetadataCommit(t *testing.T) {
 	retry := NewMMsgTaskTrigger(table).WithByUser(true)
 	retry.retryUntil = clock.Now().Add(manualMergeRetryWindow)
 	retry.assigns = []mergeTask{{eSize: 80, note: "retained after ALTER"}}
-	sched.handleTaskTrigger(nil, retry)
+	sched.handleTaskTrigger(retry)
 	sched.pq.Update(supp.todo, clock.Now())
 
 	replacement := promotionTable(table.ID())
@@ -826,7 +826,7 @@ func TestExpiredManualMergeRetryReleasesMetadataUnderMemoryPressure(t *testing.T
 	retry := NewMMsgTaskTrigger(table).WithByUser(true)
 	retry.retryUntil = clock.Now().Add(manualMergeRetryWindow)
 	retry.assigns = []mergeTask{{eSize: 40 * mpool.MB, note: "expire under pressure"}}
-	sched.handleTaskTrigger(nil, retry)
+	sched.handleTaskTrigger(retry)
 	sched.pq.Update(supp.todo, clock.Now())
 	sched.Start()
 	t.Cleanup(sched.Stop)
@@ -874,7 +874,7 @@ func TestExpiredManualMergeRetryReleasesMetadataWhilePaused(t *testing.T) {
 	retry := NewMMsgTaskTrigger(table).WithByUser(true)
 	retry.retryUntil = clock.Now().Add(manualMergeRetryWindow)
 	retry.assigns = []mergeTask{{eSize: 1, note: "expire while paused"}}
-	sched.handleTaskTrigger(nil, retry)
+	sched.handleTaskTrigger(retry)
 	sched.Start()
 	t.Cleanup(sched.Stop)
 	ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
@@ -920,7 +920,7 @@ func TestManualMergeRetryChecksRecoveredHeadroomBeforeDeadline(t *testing.T) {
 	retry := NewMMsgTaskTrigger(table).WithByUser(true)
 	retry.retryUntil = clock.Now().Add(15 * time.Second)
 	retry.assigns = []mergeTask{{eSize: 80 * mpool.MB, note: "headroom recovered"}}
-	sched.handleTaskTrigger(nil, retry)
+	sched.handleTaskTrigger(retry)
 	sched.pq.Update(supp.todo, clock.Now())
 	sched.Start()
 	t.Cleanup(sched.Stop)
@@ -1004,7 +1004,7 @@ func TestNamedObjectMergeUsesVisibleStatisticsForAdmission(t *testing.T) {
 			sched := NewMergeScheduler(time.Hour,
 				&dummyCatalogSource{initTables: []catalog.MergeTable{table}}, executor, newFakeClock())
 			sched.PatchTestRscController(rc)
-			sched.handleTaskTrigger(nil, NewMMsgTaskTrigger(table).WithByUser(true).
+			sched.handleTaskTrigger(NewMMsgTaskTrigger(table).WithByUser(true).
 				WithAssignedTasks(NewMergeTaskFromSpecObjects(slices.Clone(named), 1)))
 			sched.doSched(nil, sched.supps[table.ID()].todo)
 			if tc.wantAsk {
@@ -1062,7 +1062,7 @@ func TestManualMergeRetryRetainsExecutorRejection(t *testing.T) {
 	sched := NewMergeScheduler(time.Second,
 		&dummyCatalogSource{initTables: []catalog.MergeTable{table}}, executor, clock)
 	sched.PatchTestRscController(rc)
-	sched.handleTaskTrigger(nil, NewMMsgTaskTrigger(table).WithByUser(true).
+	sched.handleTaskTrigger(NewMMsgTaskTrigger(table).WithByUser(true).
 		WithAssignedTasks(NewMergeTaskFromSpecObjects([]*objectio.ObjectStats{stat}, 1)))
 	supp := sched.supps[table.ID()]
 	sched.doSched(nil, supp.todo)
@@ -1103,7 +1103,7 @@ func TestEmptyVacuumTriggersBackOffOnlyOncePerPass(t *testing.T) {
 
 	// Separate vacuum notifications can also wake an otherwise idle table.
 	for range 64 {
-		sched.handleTaskTrigger(nil, NewMMsgTaskTrigger(table).WithTombstone(Defaul
```

**File**: `pkg/vm/engine/tae/db/merge/scheduler.go` (modified, +532/-175)
```diff
@@ -44,6 +44,9 @@ const (
 	bigDataTaskCntThreshold   = 4
 	objectOpsTriggerThreshold = 5
 	manualMergeRetryWindow    = time.Minute
+	maxVacuumBatchCandidates  = 10
+	vacuumDenialBackoff       = time.Minute
+	mergePauseHeadroom        = 500 * mpool.MB
 	maxIdleMergeInterval      = 24 * time.Hour
 	// The deadline timer can fire a little late. Allow one final attempt, then
 	// expire retained candidates at the end of this bounded grace period.
@@ -104,6 +107,9 @@ type MergeScheduler struct {
 	// Only tables with queued one-shot work need release notifications or retry timers.
 	pendingOneShots map[*todoSupporter]struct{}
 
+	// One scan (including its unread result) across scheduler generations.
+	vacuumInFlight atomic.Pointer[vacuumScan]
+
 	msgChan      chan *MMsg
 	bootstrapMsg *MMsg
 
@@ -184,6 +190,7 @@ func (a *MergeScheduler) Stop() {
 		generation := a.generation.Load()
 		if generation != nil {
 			close(generation.stopCh)
+			a.cancelVacuum(generation)
 		}
 		<-a.stopRecv
 	}
@@ -387,11 +394,6 @@ type MMsgTableChange struct {
 	EstSize   int
 }
 
-type MMsgVacuumCheck struct {
-	Table catalog.MergeTable
-	opts  *VacuumOpts
-}
-
 type MMsgConfigBootstrap struct {
 	ReadSettingsBatch func() (*batch.Batch, func())
 }
@@ -412,9 +414,10 @@ var DefaultTrigger = &MMsgTaskTrigger{
 }
 
 type MMsgTaskTrigger struct {
-	expire     time.Time
-	retryUntil time.Time // final scheduled check for already gathered, denied one-shot tasks
-	byUser     bool
+	expire      time.Time
+	retryUntil  time.Time // deadline for deferred one-shot tasks or vacuum requests
+	vacuumAfter time.Time // scan cooldown, independent of the table merge schedule
+	byUser      bool
 
 	table catalog.MergeTable
 
@@ -441,6 +444,7 @@ func (b *MMsgTaskTrigger) Clone() *MMsgTaskTrigger {
 	return &MMsgTaskTrigger{
 		expire:       b.expire,
 		retryUntil:   b.retryUntil,
+		vacuumAfter:  b.vacuumAfter,
 		byUser:       b.byUser,
 		table:        b.table,
 		l0:           b.l0.Clone(),
@@ -654,6 +658,8 @@ func (a *MergeScheduler) sendIOForGeneration(
 		return true
 	case <-generation.stopCh:
 		return false
+	default:
+		return false
 	}
 }
 
@@ -819,71 +825,334 @@ func (m *todoSupporter) AddTask() {
 	m.mergingTaskCnt.Add(1)
 }
 
-func (a *MergeScheduler) ioVacuumCheck(
-	generation *mergeSchedulerGeneration,
-	msg MMsgVacuumCheck,
-) {
-	stats, err := CalculateVacuumStats(context.Background(),
-		msg.Table,
-		msg.opts,
-		a.clock.Now(),
-	)
-	if err != nil {
-		logutil.Warn("MergeExecutorEvent",
-			zap.String("warn", "calculate vacuum stats"),
-			zap.String("table", msg.Table.GetNameDesc()),
-			zap.Error(err),
-		)
-		return
+// region: vacuum scans
+
+// vacuumScan is the scheduler-wide slot, from dispatch through consumption of
+// the result. The main loop owns the intent in supp.triggers; the I/O loop
+// reads only the captured table and options. No second scan can be queued while
+// the slot contains a result, even across Stop/Start.
+type vacuumScan struct {
+	generation  *mergeSchedulerGeneration
+	supp        *todoSupporter
+	trigger     *MMsgTaskTrigger
+	table       catalog.MergeTable
+	opts        VacuumOpts
+	ctx         context.Context
+	cancel      context.CancelFunc
+	result      chan vacuumResult
+	ordinaryDue bool // main-loop owned: an ordinary table check was postponed by this scan
+}
+
+type vacuumResult struct {
+	scan           *vacuumScan
+	tasks          []mergeTask
+	mergeTombstone bool
+	err            error
+}
+
+func (b *MMsgTaskTrigger) isVacuumRequest() bool {
+	return b.expire.IsZero() && b.vacuum != nil &&
+		b.l0 == nil && b.ln == nil && b.tomb == nil && len(b.assigns) == 0
+}
+
+// Coalesce recurring requests separately from explicit policy requests.
+// Their lifetimes differ: an expired patch must not consume an automatic
+// request. Manual commands are independent one-shots.
+func (a *MergeScheduler) queueVacuumRequest(supp *todoSupporter, request *MMsgTaskTrigger) {
+	if !request.byUser {
+		for _, pending := range supp.triggers {
+			if pending.byUser || !pending.isVacuumRequest() ||
+				pending.retryUntil.IsZero() != request.retryUntil.IsZero() {
+				continue
+			}
+			if !request.retryUntil.IsZero() {
+				// Update a pending patch check, without restarting a scan
+				// just because its deadline changed.
+				if *pending.vacuum != *request.vacuum {
+					pending.vacuum = request.vacuum
+					pending.vacuumAfter = request.vacuumAfter
+					if scan := a.vacuumInFlight.Load(); scan != nil && scan.trigger == pending {
+						scan.cancel()
+					}
+				}
+				pending.retryUntil = request.retryUntil
+			}
+			if request.vacuumAfter.After(pending.vacuumAfter) {
+				pending.vacuumAfter = request.vacuumAfter
+			}
+			return
+		}
 	}
+	if request.vacuumAfter.IsZero() {
+		request.vacuumAfter = a.clock.Now()
+	}
+	if request.byUser || !request.retryUntil.IsZero() {
+		supp.triggers = append(supp.triggers, request)
+	} else {
+		supp.requeueManualRetry(request)
+	}
+	a.pendingOneShots[supp] = st
```

**File**: `pkg/vm/engine/tae/db/merge/scheduler_test.go` (modified, +937/-149)
```diff
@@ -18,6 +18,7 @@ import (
 	"container/heap"
 	"context"
 	"iter"
+	"strings"
 	"sync"
 	"sync/atomic"
 	"testing"
@@ -230,7 +231,7 @@ func TestHandleTaskTriggerNilPointerFixed(t *testing.T) {
 	// After the fix: This should NOT panic
 	// The early nil check should return gracefully
 	require.NotPanics(t, func() {
-		scheduler.handleTaskTrigger(nil, msg)
+		scheduler.handleTaskTrigger(msg)
 	}, "Should not panic after moving nil check before vacuum check")
 }
 
@@ -376,15 +377,13 @@ func TestScheduler(t *testing.T) {
 			opts.testInject = &vacuumTestInject{
 				err: moerr.NewInternalError(context.Background(), "test"),
 			}
-			trigger := NewMMsgTaskTrigger(tables[0]).WithVacuumCheck(opts)
+			trigger := NewMMsgTaskTrigger(tables[0]).WithByUser(true).WithVacuumCheck(opts)
 			sched.SendTrigger(trigger)
 		}
 
 		opts2 := NewVacuumOpts()
-		// Keep HollowTopK above the injected task count: a full HollowTopK arms a
-		// wall-clock 10s vacuum recheck whose persistent inject would emit an
-		// extra ExecuteFor event into the exactly-sized drain below under CI
-		// stalls. The recheck path has its own fake-clock test.
+		// A full batch asks for another scan after its merges finish.
+		// This fixture injects one candidate; the rescan has its own test.
 		opts2.HollowTopK = 2
 		opts2.testInject = &vacuumTestInject{
 			compactTask: []mergeTask{
@@ -398,7 +397,7 @@ func TestScheduler(t *testing.T) {
 			},
 			tombstoneVacPercent: 0.6,
 		}
-		trigger := NewMMsgTaskTrigger(tables[0]).WithVacuumCheck(opts2)
+		trigger := NewMMsgTaskTrigger(tables[0]).WithByUser(true).WithVacuumCheck(opts2)
 		sched.SendTrigger(trigger)
 
 		// assert: answer.DataMergeCnt == 1
@@ -499,60 +498,129 @@ func TestSchedulerQueryDeadlineUsesInjectedClock(t *testing.T) {
 	}
 }
 
-func TestVacuumRecheckArmsOnFullHollowTopKUsingInjectedClock(t *testing.T) {
-	clock := newFakeClock()
-	db := catalog.MockDBEntryWithAccInfo(1, 1001)
-	table := catalog.ToMergeTable(catalog.MockTableEntryWithDB(db, 1001))
-	sched := NewMergeScheduler(
-		time.Hour,
-		&dummyCatalogSource{initTables: []catalog.MergeTable{table}},
-		&dummyExecutor{},
-		clock,
-	)
-	generation := newMergeSchedulerGeneration()
-
-	newOpts := func(hollowTopK int) *VacuumOpts {
-		opts := NewVacuumOpts()
-		opts.HollowTopK = hollowTopK
-		opts.testInject = &vacuumTestInject{
-			compactTask: []mergeTask{{
-				objs: []*objectio.ObjectStats{
-					newTestObjectStats(t, 1, 2, 30*mpool.MB, 1000, 1, nil, 0),
-				},
-				note:  "test",
-				level: 1,
-			}},
-		}
-		return opts
+// takeVacuumScan consumes only the I/O handoff, without advancing the main
+// loop. Tests can independently control scan completion and result admission.
+func takeVacuumScan(t *testing.T, sched *MergeScheduler, generation *mergeSchedulerGeneration) *vacuumScan {
+	t.Helper()
+	select {
+	case msg := <-generation.ioChan:
+		require.Equal(t, MMsgKindVacuumCheck, msg.Kind)
+		scan := msg.Value.(*vacuumScan)
+		require.Same(t, scan, sched.vacuumInFlight.Load())
+		return scan
+	default:
+		t.Fatal("a vacuum scan must have been admitted")
+		return nil
 	}
+}
 
-	// A partially hollow table (tasks < HollowTopK) sends only the compact
-	// trigger and must not arm the recheck.
-	sched.ioVacuumCheck(generation, MMsgVacuumCheck{Table: table, opts: newOpts(2)})
-	require.Len(t, sched.msgChan, 1)
-	clock.Advance(time.Minute)
-	require.Never(t, func() bool { return len(sched.msgChan) > 1 },
-		50*time.Millisecond, time.Millisecond,
-		"a partially hollow table must not schedule a vacuum recheck")
-
-	// A fully hollow table (tasks == HollowTopK) arms one recheck that fires
-	// only after the injected clock crosses the 10s deadline.
-	sched.ioVacuumCheck(generation, MMsgVacuumCheck{Table: table, opts: newOpts(1)})
-	require.Len(t, sched.msgChan, 2)
-	clock.Advance(10*time.Second - time.Nanosecond)
-	require.Never(t, func() bool { return len(sched.msgChan) > 2 },
-		50*time.Millisecond, time.Millisecond,
-		"the vacuum recheck must not fire before its deadline")
-	clock.Advance(time.Nanosecond)
-	require.Eventually(t, func() bool { return len(sched.msgChan) == 3 },
-		schedulerTestHangTimeout, time.Millisecond,
-		"the vacuum recheck must fire once the injected clock crosses the deadline")
-	<-sched.msgChan
-	<-sched.msgChan
-	recheck := <-sched.msgChan
-	require.Equal(t, MMsgKindTrigger, recheck.Kind)
-	trigger := recheck.Value.(*MMsgTaskTrigger)
-	require.NotNil(t, trigger.vacuum, "the recheck must carry a vacuum check")
+func TestVacuumBackpressure(t *testing.T) {
+	clock := newFakeClock()
+	table, other := promotionTable(9010), promotionTable(9011)
+	executor := &delayedCompletionExecutor{tasks: make(chan mergeTask, 2)}
+	sched := NewMergeScheduler(time.Second,
+		&dummyCatalogSource{initTables: []catalog.MergeTable{table, other}}, executor, clock)
+	rc := newTestRscController(0)
+	sched.PatchTestRscController(rc)
+	gen := sched.generation.Load()
+	supp, otherSupp := sched.supps[table.ID()], sched.supps[other
```

**File**: `pkg/vm/engine/tae/db/merge/statVacuum.go` (modified, +17/-1)
```diff
@@ -313,6 +313,9 @@ func CalculateVacuumStats(ctx context.Context,
 	opts *VacuumOpts,
 	now time.Time,
 ) (*VacuumStats, error) {
+	if err := ctx.Err(); err != nil {
+		return nil, err
+	}
 	if opts.testInject != nil {
 		if opts.testInject.err != nil {
 			return nil, opts.testInject.err
@@ -332,7 +335,14 @@ func CalculateVacuumStats(ctx context.Context,
 		bufferBatch        any
 		bufferBatchCleanup func()
 		objDelCounter      = make(map[types.Objectid]int)
-		each               = func(rowid types.Rowid, _ bool, _ int) error {
+		each               = func(rowid types.Rowid, _ bool, rowIdx int) error {
+			// Check cancellation during long scans without polling the context
+			// for every row in the tombstone block.
+			if rowIdx&1023 == 0 {
+				if err := ctx.Err(); err != nil {
+					return err
+				}
+			}
 			objDelCounter[*rowid.BorrowObjectID()]++
 			return nil
 		}
@@ -342,6 +352,9 @@ func CalculateVacuumStats(ctx context.Context,
 
 	// collect stats
 	for item := range tbl.IterTombstoneItem() {
+		if err := ctx.Err(); err != nil {
+			return nil, err
+		}
 		stat := item.GetObjectStats()
 		oSize := stat.OriginSize()
 		if opts.CheckBigOnly && oSize < options.DefaultMaxOsizeObjBytes {
@@ -380,6 +393,9 @@ func CalculateVacuumStats(ctx context.Context,
 		totalDataRows := uint64(0)
 		hittedDelRows := uint64(0)
 		for item := range tbl.IterDataItem() {
+			if err := ctx.Err(); err != nil {
+				return nil, err
+			}
 			stat := item.GetObjectStats()
 			totalDataRows += uint64(stat.Rows())
 			del := objDelCounter[*stat.ObjectName().ObjectId()]
```

---

### Incident Patch 2: `5b589eca` (2026-12-09)
**Commit Message**: perf: reduce loop join and numeric evaluation overhead (#34121)

## What type of PR is this?

- [ ] API-change
- [ ] BUG
- [x] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Related to #34109. The mixed-input JOIN correctness check is already
present on main (#29919); this PR reduces the cost of executing such
valid predicates.

## What this PR does / why we need it:

A loop join predicate can be evaluated for many candidate rows.
Profiling a mixed-input integer predicate showed repeated boolean
parameter construction for each candidate and repeated scalar integer
widening, with considerable allocation and GC cost.

- Reuse the boolean parameter wrapper within an already-produced
condition window, without carrying it across windows or
dependent-condition suspension.
- Reuse fixed-width value slices in the existing no-NULL, non-constant
binary evaluation paths. NULL and error handling continue through the
existing branches.
- Extend the existing safe integer widening path to broadcast non-NULL
constants. Unsupported casts and NULLs keep the existing fallback.

### Validation

- `go vet -mod=readonly ./pkg/sql

**File**: `pkg/sql/colexec/loopjoin/join_test.go` (modified, +31/-0)
```diff
@@ -1033,6 +1033,37 @@ func TestLoopJoinConditionEvaluationWindowsOnlyOversizedBuildBatches(t *testing.
 	require.Zero(t, proc.Mp().CurrNB())
 }
 
+func TestLoopJoinConstantConditionAcrossBuildRows(t *testing.T) {
+	for _, tc := range []struct {
+		name      string
+		joinType  plan.Node_JoinType
+		condition *plan.Literal
+		rows      int
+		markNull  bool
+	}{
+		{"inner true", plan.Node_INNER, &plan.Literal{Value: &plan.Literal_Bval{Bval: true}}, 3, false},
+		{"mark null", plan.Node_MARK, &plan.Literal{Isnull: true}, 1, true},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			join, proc, _ := newLoopJoinCancellationFixture(t, tc.joinType, [][]int32{{1, 2, 3}})
+			join.NonEqCond = &plan.Expr{
+				Typ:  plan.Type{Id: int32(types.T_bool)},
+				Expr: &plan.Expr_Lit{Lit: tc.condition},
+			}
+			require.NoError(t, join.Prepare(proc))
+			result, err := join.Call(proc)
+			require.NoError(t, err)
+			require.NotNil(t, result.Batch)
+			require.Equal(t, tc.rows, result.Batch.RowCount())
+			if tc.markNull {
+				require.True(t, result.Batch.Vecs[1].IsNull(0))
+			} else {
+				require.Equal(t, []int32{1, 2, 3}, vector.MustFixedColNoTypeCheck[int32](result.Batch.Vecs[1])[:tc.rows])
+			}
+		})
+	}
+}
+
 func TestLoopJoinConditionWindowAccountsForWideNullableBatches(t *testing.T) {
 	mp := mpool.MustNewZero()
 	const columns = 128
```

**File**: `pkg/sql/colexec/loopjoin/probe.go` (modified, +10/-10)
```diff
@@ -283,13 +283,8 @@ func (ctr *container) conditionResult(
 	return vec, end, nil
 }
 
-func conditionMatchAt(vec *vector.Vector, row int) (match, isNull bool) {
-	rs := vector.GenerateFunctionFixedTypeParameter[bool](vec)
-	idx := uint64(row)
-	if vec.IsConst() {
-		idx = 0
-	}
-	value, null := rs.GetValue(idx)
+func conditionMatchAt(values vector.FunctionParameterWrapper[bool], row int) (match, isNull bool) {
+	value, null := values.GetValue(uint64(row))
 	return !null && value, null
 }
 
@@ -339,10 +334,14 @@ func (ctr *container) scanProbeMatches(
 					return
 				}
 			}
+			var values vector.FunctionParameterWrapper[bool]
+			if vec != nil {
+				values = vector.GenerateFunctionFixedTypeParameter[bool](vec)
+			}
 			for row := start; row < end; row++ {
 				match, null := true, false
-				if vec != nil {
-					match, null = conditionMatchAt(vec, row-ctr.condStart)
+				if values != nil {
+					match, null = conditionMatchAt(values, row-ctr.condStart)
 				}
 				hasNull = hasNull || null
 				if !match {
@@ -604,8 +603,9 @@ func (ctr *container) probe(
 							return nil
 						}
 						windowStart := ctr.condStart
+						values := vector.GenerateFunctionFixedTypeParameter[bool](vec)
 						for ; row < windowEnd; row++ {
-							match, _ := conditionMatchAt(vec, row-windowStart)
+							match, _ := conditionMatchAt(values, row-windowStart)
 							if !match {
 								continue
 							}
```

**File**: `pkg/sql/plan/function/baseTemplate.go` (modified, +27/-36)
```diff
@@ -140,10 +140,6 @@ func opBinaryFixedFixedToFixed[
 
 	c1, c2 := parameters[0].IsConst(), parameters[1].IsConst()
 	rsNull := rsVec.GetNulls()
-	rsAnyNull := false
-	if length == 0 {
-		return nil
-	}
 	if c1 && c2 {
 		v1, null1 := p1.GetValue(0)
 		v2, null2 := p2.GetValue(0)
@@ -165,7 +161,7 @@ func opBinaryFixedFixedToFixed[
 		if null1 {
 			rsNull.AddRange(0, uint64(length))
 		} else {
-			if p2.WithAnyNullValue() || rsAnyNull {
+			if p2.WithAnyNullValue() {
 				nulls.Or(rsNull, parameters[1].GetNulls(), rsNull)
 				rowCount := uint64(length)
 				for i := uint64(0); i < rowCount; i++ {
@@ -176,10 +172,10 @@ func opBinaryFixedFixedToFixed[
 					rss[i] = resultFn(v1, v2)
 				}
 			} else {
+				values := p2.UnSafeGetAllValue()
 				rowCount := uint64(length)
 				for i := uint64(0); i < rowCount; i++ {
-					v2, _ := p2.GetValue(i)
-					rss[i] = resultFn(v1, v2)
+					rss[i] = resultFn(v1, values[i])
 				}
 			}
 		}
@@ -191,7 +187,7 @@ func opBinaryFixedFixedToFixed[
 		if null2 {
 			rsVec.GetNulls().AddRange(0, uint64(length))
 		} else {
-			if p1.WithAnyNullValue() || rsAnyNull {
+			if p1.WithAnyNullValue() {
 				nulls.Or(rsVec.GetNulls(), parameters[0].GetNulls(), rsVec.GetNulls())
 				rowCount := uint64(length)
 				for i := uint64(0); i < rowCount; i++ {
@@ -202,18 +198,18 @@ func opBinaryFixedFixedToFixed[
 					rss[i] = resultFn(v1, v2)
 				}
 			} else {
+				values := p1.UnSafeGetAllValue()
 				rowCount := uint64(length)
 				for i := uint64(0); i < rowCount; i++ {
-					v1, _ := p1.GetValue(i)
-					rss[i] = resultFn(v1, v2)
+					rss[i] = resultFn(values[i], v2)
 				}
 			}
 		}
 		return nil
 	}
 
 	// basic case.
-	if p1.WithAnyNullValue() || p2.WithAnyNullValue() || rsAnyNull {
+	if p1.WithAnyNullValue() || p2.WithAnyNullValue() {
 		nulls.Or(rsNull, parameters[0].GetNulls(), rsNull)
 		nulls.Or(rsNull, parameters[1].GetNulls(), rsNull)
 		rowCount := uint64(length)
@@ -228,11 +224,10 @@ func opBinaryFixedFixedToFixed[
 		return nil
 	}
 
+	values1, values2 := p1.UnSafeGetAllValue(), p2.UnSafeGetAllValue()
 	rowCount := uint64(length)
 	for i := uint64(0); i < rowCount; i++ {
-		v1, _ := p1.GetValue(i)
-		v2, _ := p2.GetValue(i)
-		rss[i] = resultFn(v1, v2)
+		rss[i] = resultFn(values1[i], values2[i])
 	}
 	return nil
 }
@@ -251,7 +246,6 @@ func opBinaryFixedFixedToFixedWithErrorCheck[
 
 	c1, c2 := parameters[0].IsConst(), parameters[1].IsConst()
 	rsNull := rsVec.GetNulls()
-	rsAnyNull := false
 
 	if c1 && c2 {
 		v1, null1 := p1.GetValue(0)
@@ -277,7 +271,7 @@ func opBinaryFixedFixedToFixedWithErrorCheck[
 		if null1 {
 			rsNull.AddRange(0, uint64(length))
 		} else {
-			if p2.WithAnyNullValue() || rsAnyNull {
+			if p2.WithAnyNullValue() {
 				nulls.Or(rsNull, parameters[1].GetNulls(), rsNull)
 				rowCount := uint64(length)
 				for i := uint64(0); i < rowCount; i++ {
@@ -292,10 +286,10 @@ func opBinaryFixedFixedToFixedWithErrorCheck[
 					rss[i] = r
 				}
 			} else {
+				values := p2.UnSafeGetAllValue()
 				rowCount := uint64(length)
 				for i := uint64(0); i < rowCount; i++ {
-					v2, _ := p2.GetValue(i)
-					r, err := resultFn(v1, v2)
+					r, err := resultFn(v1, values[i])
 					if err != nil {
 						return err
 					}
@@ -311,7 +305,7 @@ func opBinaryFixedFixedToFixedWithErrorCheck[
 		if null2 {
 			rsNull.AddRange(0, uint64(length))
 		} else {
-			if p1.WithAnyNullValue() || rsAnyNull {
+			if p1.WithAnyNullValue() {
 				nulls.Or(rsNull, parameters[0].GetNulls(), rsNull)
 				rowCount := uint64(length)
 				for i := uint64(0); i < rowCount; i++ {
@@ -326,10 +320,10 @@ func opBinaryFixedFixedToFixedWithErrorCheck[
 					rss[i] = r
 				}
 			} else {
+				values := p1.UnSafeGetAllValue()
 				rowCount := uint64(length)
 				for i := uint64(0); i < rowCount; i++ {
-					v1, _ := p1.GetValue(i)
-					r, err := resultFn(v1, v2)
+					r, err := resultFn(values[i], v2)
 					if err != nil {
 						return err
 					}
@@ -341,7 +335,7 @@ func opBinaryFixedFixedToFixedWithErrorCheck[
 	}
 
 	// basic case.
-	if p1.WithAnyNullValue() || p2.WithAnyNullValue() || rsAnyNull {
+	if p1.WithAnyNullValue() || p2.WithAnyNullValue() {
 		nulls.Or(rsNull, parameters[0].GetNulls(), rsNull)
 		nulls.Or(rsNull, parameters[1].GetNulls(), rsNull)
 		rowCount := uint64(length)
@@ -360,11 +354,10 @@ func opBinaryFixedFixedToFixedWithErrorCheck[
 		return nil
 	}
 
+	values1, values2 := p1.UnSafeGetAllValue(), p2.UnSafeGetAllValue()
 	rowCount := uint64(length)
 	for i := uint64(0); i < rowCount; i++ {
-		v1, _ := p1.GetValue(i)
-		v2, _ := p2.GetValue(i)
-		r, err := resultFn(v1, v2)
+		r, err := resultFn(values1[i], values2[i])
 		if err != nil {
 			return err
 		}
@@ -387,7 +380,6 @@ func opBinaryFixedFixedToFixedWithNullOnError[
 
 	c1, c2 := parameters[0].IsConst(), parameters[1].IsConst()
 	rsNull := rsVec.GetNulls()
-	rsAnyNull := false
 
 	if c1 && c2 {
 		v1, null1 := p1.GetValue(0)
@@ -414,7 +406,7 @@ func opBinaryFixedFixedToFixedWithNullOnError[
 		if null1 
```

**File**: `pkg/sql/plan/function/base_template_selection_test.go` (modified, +17/-0)
```diff
@@ -382,6 +382,7 @@ func TestBinaryFixedExecutionContracts(t *testing.T) {
 		{"constants", constant, constant, []int64{14, 14}, nil, 1},
 		{"left constant", constant, right, []int64{17, 27, 37}, nil, 3},
 		{"right constant", flat, constant, []int64{8, 9, 10}, nil, 3},
+		{"two vectors", flat, right, []int64{11, 22, 33}, nil, 3},
 		{"source null", NewFunctionTestInput(types.T_int64.ToType(), []int64{1, 2, 3}, []bool{false, true, false}), right, []int64{11, 0, 33}, []bool{false, true, false}, 2},
 	} {
 		t.Run(tc.name, func(t *testing.T) {
@@ -395,6 +396,22 @@ func TestBinaryFixedExecutionContracts(t *testing.T) {
 		})
 	}
 
+	t.Run("null on error keeps other rows", func(t *testing.T) {
+		eval := func(parameters []*vector.Vector, result vector.FunctionResultWrapper, proc *process.Process, length int) error {
+			return opBinaryFixedFixedToFixedWithNullOnError(parameters, result, proc, length, func(left, right int64) (int64, error) {
+				if right == 20 {
+					return 0, moerr.NewInvalidInputNoCtx("invalid value")
+				}
+				return left + right, nil
+			})
+		}
+		c := NewFunctionTestCase(proc, []FunctionTestInput{flat, right},
+			NewFunctionTestResult(types.T_int64.ToType(), false, []int64{11, 0, 33}, []bool{false, true, false}), eval)
+		t.Cleanup(c.Free)
+		ok, info := c.Run()
+		require.True(t, ok, info)
+	})
+
 	t.Run("reuse with changed constant", func(t *testing.T) {
 		calls = 0
 		c := NewFunctionTestCase(proc, []FunctionTestInput{constant, right}, NewFunctionTestResult(types.T_int64.ToType(), false, []int64{17, 27}, nil), fn)
```

**File**: `pkg/sql/plan/function/func_cast.go` (modified, +9/-2)
```diff
@@ -3980,7 +3980,7 @@ func floatNumToFixFloat[T1 constraints.Float](
 func widenIntegerBatch[T1, T2 constraints.Integer | constraints.Float](
 	from vector.FunctionParameterWrapper[T1], to *vector.FunctionResult[T2], length int) bool {
 	source := from.GetSourceVector()
-	if length <= 0 || source.IsConst() || !source.GetNulls().IsEmpty() {
+	if length <= 0 || source.IsConstNull() || !source.GetNulls().IsEmpty() {
 		return false
 	}
 	sourceOID, targetOID := source.GetType().Oid, to.GetType().Oid
@@ -3990,8 +3990,15 @@ func widenIntegerBatch[T1, T2 constraints.Integer | constraints.Float](
 	}
 	values := vector.MustFixedColWithTypeCheck[T1](source)
 	dst := vector.MustFixedColWithTypeCheck[T2](to.GetResultVector())
-	_ = values[length-1]
 	_ = dst[length-1]
+	if source.IsConst() {
+		value := T2(values[0])
+		for i := 0; i < length; i++ {
+			dst[i] = value
+		}
+		return true
+	}
+	_ = values[length-1]
 	for i := 0; i < length; i++ {
 		dst[i] = T2(values[i])
 	}
```

**File**: `pkg/sql/plan/function/func_cast_integer_widen_test.go` (modified, +16/-1)
```diff
@@ -121,7 +121,7 @@ func TestIntegerWideningReuse(t *testing.T) {
 			source.SetClass(vector.CONSTANT)
 		}
 		require.NoError(t, fc.result.PreExtendAndReset(state.length))
-		require.Equal(t, state.length > 0 && !state.nullable && !state.constant, widenIntegerBatch(from, to, state.length))
+		require.Equal(t, state.length > 0 && !state.nullable, widenIntegerBatch(from, to, state.length))
 		// Recreate the parameter wrapper after changing const/NULL classification.
 		from = vector.GenerateFunctionFixedTypeParameter[int8](source)
 		require.NoError(t, fc.result.PreExtendAndReset(state.length))
@@ -176,6 +176,21 @@ func TestIntegerWideningConstNull(t *testing.T) {
 	}
 }
 
+func TestIntegerWideningConstUnsigned(t *testing.T) {
+	proc := newMemoryFunctionTestProcess(t)
+	t.Cleanup(func() { proc.Free(); require.Zero(t, proc.Mp().CurrNB()) })
+	source, err := vector.NewConstFixed(types.T_uint32.ToType(), uint32(math.MaxUint32), 3, proc.Mp())
+	require.NoError(t, err)
+	t.Cleanup(func() { source.Free(proc.Mp()) })
+	result := vector.NewFunctionResultWrapper(types.T_uint64.ToType(), proc.Mp())
+	t.Cleanup(result.Free)
+	require.NoError(t, result.PreExtendAndReset(3))
+	from := vector.GenerateFunctionFixedTypeParameter[uint32](source)
+	to := vector.MustFunctionResult[uint64](result)
+	require.True(t, widenIntegerBatch(from, to, 3))
+	require.Equal(t, []uint64{math.MaxUint32, math.MaxUint32, math.MaxUint32}, vector.MustFixedColWithTypeCheck[uint64](result.GetResultVector()))
+}
+
 func BenchmarkIntegerWideningCastPipeline(b *testing.B) {
 	const rows = 8192
 	for _, sourceOID := range []types.T{types.T_int8, types.T_int16, types.T_int32, types.T_uint8, types.T_uint16, types.T_uint32} {
```

---

### Incident Patch 3: `80594934` (2026-12-09)
**Commit Message**: fix: unblock distributed runtime filters and reduce ANALYZE I/O (#34169)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [x] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Related to #26768.

## What this PR does / why we need it:

- Remove optional scan runtime-filter waits when a distributed scan has no publisher on its execution CN. Retain colocated and required filters without changing the reusable logical plan.
- Avoid unnecessary data reads during `ANALYZE`: retain the SELECT privilege and column-binding checks with a zero-row probe, and use exact column reads for sparse block or column selections.
- Prefetch only the selected physical extents through the existing bounded FileService scheduler. Dense scans retain their existing caching policy; missing prefetches fall back to ordinary reads.

TPC-DS SF1000 on TKE (2 × 14 CPUs / 55 GiB; identical dataset manifest):

| Build | Time for 25 ANALYZE calls | Q1 |
| --- | ---: | ---: |
| [Original, `1343e90`](https://github.com/matrixorigin/mo-auto-test/actions/runs/48045993929/job/147410996430) | Not timed separately; ≤17m47s including other work |

**File**: `pkg/embed/prepared_analyze_test.go` (modified, +5/-1)
```diff
@@ -381,6 +381,8 @@ func TestPreparedAnalyzeOverMySQLProtocol(t *testing.T) {
 		userStmt, err := userConn.PrepareContext(ctx, "analyze table t(a)")
 		require.NoError(t, err)
 		defer userStmt.Close()
+		querySingle(userStmt, expectedAnalyzeRow{
+			tableName: "prepared_analyze_test.t", columnsAnalyzed: 1, populationRows: 3})
 		exec("revoke select on table prepared_analyze_test.t from prepared_analyze_role")
 		func() {
 			unauthorizedRows, queryErr := userStmt.QueryContext(ctx)
@@ -390,7 +392,9 @@ func TestPreparedAnalyzeOverMySQLProtocol(t *testing.T) {
 				}()
 				require.NoError(t, unauthorizedRows.Err())
 			}
-			require.Error(t, queryErr)
+			require.ErrorContains(t, queryErr, "privilege")
 		}()
+		_, err = userConn.ExecContext(ctx, "analyze table t(a)")
+		require.ErrorContains(t, err, "privilege")
 	})
 }
```

**File**: `pkg/frontend/manual_analyze.go` (modified, +3/-1)
```diff
@@ -270,7 +270,9 @@ func buildAnalyzeAuthorizationProbe(
 	ctx.WriteIdentifier(tree.Identifier(databaseName))
 	ctx.WriteByte('.')
 	ctx.WriteIdentifier(tree.Identifier(tableName))
-	ctx.WriteString(" where false")
+	// Keep the SELECT privilege check and column bindings, but eliminate the
+	// physical scan. A constant-false filter alone can still open table readers.
+	ctx.WriteString(" limit 0")
 	return ctx.String()
 }
 
```

**File**: `pkg/frontend/manual_analyze_test.go` (modified, +1/-1)
```diff
@@ -40,7 +40,7 @@ func TestBuildAnalyzeAuthorizationProbeQuotesIdentifiers(t *testing.T) {
 	probe := buildAnalyzeAuthorizationProbe(
 		"select-db", "tick`table", tree.IdentifierList{"select", "a-b", "tick`name"})
 	require.Equal(t,
-		"select `select`,`a-b`,`tick``name` from `select-db`.`tick``table` where false",
+		"select `select`,`a-b`,`tick``name` from `select-db`.`tick``table` limit 0",
 		probe)
 }
 
```

**File**: `pkg/sql/compile/compile.go` (modified, +3/-0)
```diff
@@ -1560,6 +1560,9 @@ func (c *Compile) compileQuery(qry *plan.Query) ([]*Scope, error) {
 		return nil, err
 	}
 	c.validateDeepRuntimeFilterTopology(deepTags, deepLogicalSafe, steps)
+	if c.execType == plan2.ExecTypeAP_MULTICN {
+		pruneUnreachableOptionalScanRuntimeFilters(qry, steps)
+	}
 	c.bindLocalRuntimeFilterDomains(qry, steps)
 
 	c.installMarkScanGuard(qry, steps)
```

**File**: `pkg/sql/compile/runtime_filter_topology.go` (modified, +75/-21)
```diff
@@ -330,35 +330,89 @@ func perCNLocalRuntimeFilterTopologyError(
 	return nil
 }
 
-func disableOptionalRuntimeFilter(tag int32, topology runtimeFilterTopology) {
-	// Optional filters may be disabled only as a pair before pipelines start.
-	// Preserve the logical plan for reuse, but prevent physical initialization
-	// from restoring a consumer whose publisher is no longer present.
-	for _, consumer := range topology.consumers[tag] {
-		if consumer == nil || consumer.DataSource == nil {
+// Broadcast placement can gather a join on the coordinator while its table
+// scans remain distributed (for example, when the build reads a materialized
+// CTE). The logical filter then has no publisher on some scan CNs. A scan
+// waits for its tag before opening readers, and messages are current-CN only.
+// Remove just those optional scan waits; colocated filters and join execution
+// remain unchanged. Index, dedup and required filters have separate contracts.
+func pruneUnreachableOptionalScanRuntimeFilters(qry *plan.Query, roots []*Scope) {
+	if qry == nil {
+		return
+	}
+	scanTags := make(map[int32]bool)
+	for _, node := range qry.Nodes {
+		if node == nil || node.NodeType != plan.Node_TABLE_SCAN {
+			continue
+		}
+		for _, spec := range node.RuntimeFilterProbeList {
+			if spec != nil && spec.Tag > 0 {
+				scanTags[spec.Tag] = scanTags[spec.Tag] || spec.MustApply
+			}
+		}
+	}
+	if len(scanTags) == 0 {
+		return
+	}
+	var tags []int32
+	for _, node := range qry.Nodes {
+		if node == nil || node.NodeType != plan.Node_JOIN ||
+			node.JoinType == plan.Node_INDEX || node.JoinType == plan.Node_DEDUP {
 			continue
 		}
-		specs := consumer.DataSource.RuntimeFilterSpecs
+		for _, spec := range node.RuntimeFilterBuildList {
+			if spec != nil && !spec.MustApply {
+				if required, ok := scanTags[spec.Tag]; ok && !required {
+					tags = append(tags, spec.Tag)
+				}
+			}
+		}
+	}
+	topology := collectRuntimeFilterTopology(roots, tags)
+	for _, tag := range tags {
+		for _, consumer := range topology.consumers[tag] {
+			reachable := false
+			for _, producer := range topology.producers[tag] {
+				if sameRuntimeFilterExecutionNode(consumer.NodeInfo, producer.NodeInfo) {
+					reachable = true
+					break
+				}
+			}
+			if !reachable {
+				removeRuntimeFilterScanConsumer(consumer, tag)
+			}
+		}
+	}
+}
+
+func removeRuntimeFilterScanConsumer(consumer *Scope, tag int32) {
+	if consumer == nil || consumer.DataSource == nil {
+		return
+	}
+	withoutTag := func(specs []*plan.RuntimeFilterSpec) []*plan.RuntimeFilterSpec {
 		kept := make([]*plan.RuntimeFilterSpec, 0, len(specs))
 		for _, spec := range specs {
 			if spec == nil || spec.Tag != tag {
 				kept = append(kept, spec)
 			}
 		}
-		consumer.DataSource.RuntimeFilterSpecs = kept
-		if node := consumer.DataSource.node; node != nil {
-			// Datasource initialization, scan clones and remote serialization
-			// read this node again. Keep a per-source copy so they cannot
-			// resurrect the disabled consumer, without mutating a reusable plan.
-			private := *node
-			private.RuntimeFilterProbeList = make([]*plan.RuntimeFilterSpec, 0, len(node.RuntimeFilterProbeList))
-			for _, spec := range node.RuntimeFilterProbeList {
-				if spec == nil || spec.Tag != tag {
-					private.RuntimeFilterProbeList = append(private.RuntimeFilterProbeList, spec)
-				}
-			}
-			consumer.DataSource.node = &private
-		}
+		return kept
+	}
+	consumer.DataSource.RuntimeFilterSpecs = withoutTag(consumer.DataSource.RuntimeFilterSpecs)
+	if node := consumer.DataSource.node; node != nil {
+		// Datasource initialization, scan clones and remote serialization
+		// read this node again. Keep a per-source copy so they cannot
+		// resurrect the disabled consumer, without mutating a reusable plan.
+		private := *node
+		private.RuntimeFilterProbeList = withoutTag(node.RuntimeFilterProbeList)
+		consumer.DataSource.node = &private
+	}
+}
+
+func disableOptionalRuntimeFilter(tag int32, topology runtimeFilterTopology) {
+	// The publisher can be disabled only after removing every scan consumer.
+	for _, consumer := range topology.consumers[tag] {
+		removeRuntimeFilterScanConsumer(consumer, tag)
 	}
 
 	seen := make(map[*Scope]struct{})
```

**File**: `pkg/sql/compile/runtime_filter_topology_test.go` (modified, +31/-0)
```diff
@@ -86,6 +86,37 @@ func makeRuntimeFilterProducerScope(tag int32, cn engine.Node) (*Scope, *hashbui
 	return &Scope{NodeInfo: cn, RootOp: build}, build
 }
 
+func TestPruneUnreachableOptionalScanRuntimeFilters(t *testing.T) {
+	cn1 := engine.Node{Id: "cn1", Addr: "cn1:6001"}
+	cn2 := engine.Node{Id: "cn2", Addr: "cn2:6001"}
+	localOnly := &plan.RuntimeFilterSpec{Tag: 1}
+	colocated := &plan.RuntimeFilterSpec{Tag: 2}
+	required := &plan.RuntimeFilterSpec{Tag: 3, MustApply: true}
+	all := []*plan.RuntimeFilterSpec{localOnly, colocated, required}
+	logical := &plan.Node{NodeType: plan.Node_TABLE_SCAN, RuntimeFilterProbeList: all}
+	qry := &plan.Query{Nodes: []*plan.Node{logical, {
+		NodeType: plan.Node_JOIN, JoinType: plan.Node_INNER, RuntimeFilterBuildList: all,
+	}}}
+	local := &Scope{NodeInfo: cn1, DataSource: &Source{node: logical, RuntimeFilterSpecs: all}}
+	remote := &Scope{NodeInfo: cn2, DataSource: &Source{node: logical, RuntimeFilterSpecs: all}}
+	producer1, build1 := makeRuntimeFilterProducerScope(localOnly.Tag, cn1)
+	defer build1.Release()
+	producer2, build2 := makeRuntimeFilterProducerScope(colocated.Tag, cn1)
+	defer build2.Release()
+	producer3, build3 := makeRuntimeFilterProducerScope(colocated.Tag, cn2)
+	defer build3.Release()
+	pruneUnreachableOptionalScanRuntimeFilters(qry, []*Scope{local, remote, producer1, producer2, producer3})
+	// Preserve useful filters, required waits, and the logical plan reused by
+	// other scans. Only the remote scan's unreachable optional tag is removed.
+	require.Equal(t, all, local.DataSource.RuntimeFilterSpecs)
+	require.Equal(t, []*plan.RuntimeFilterSpec{colocated, required}, remote.DataSource.RuntimeFilterSpecs)
+	require.Equal(t, remote.DataSource.RuntimeFilterSpecs, remote.DataSource.node.RuntimeFilterProbeList)
+	require.Equal(t, all, logical.RuntimeFilterProbeList)
+	require.NotNil(t, build1.RuntimeFilterSpec)
+	require.NotNil(t, build2.RuntimeFilterSpec)
+	require.NotNil(t, build3.RuntimeFilterSpec)
+}
+
 func TestValidateLocalRuntimeFilterTopology(t *testing.T) {
 	const tag int32 = 7
 	cn1 := engine.Node{Id: "cn1", Addr: "cn1:6001"}
```

**File**: `pkg/tests/sqlintegration/multicn/runtime_filter_placement_test.go` (added, +106/-0)
```diff
@@ -0,0 +1,106 @@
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
+package multicn
+
+import (
+	"context"
+	"database/sql"
+	"fmt"
+	"strings"
+	"testing"
+	"time"
+
+	_ "github.com/go-sql-driver/mysql"
+	"github.com/matrixorigin/matrixone/pkg/clusterservice"
+	"github.com/matrixorigin/matrixone/pkg/embed"
+	"github.com/matrixorigin/matrixone/pkg/pb/metadata"
+	"github.com/matrixorigin/matrixone/pkg/sql/plan"
+	"github.com/matrixorigin/matrixone/pkg/tests/testutils"
+	"github.com/stretchr/testify/require"
+)
+
+func TestRuntimeFilterMaterializedBuildMultiCN(t *testing.T) {
+	embed.RunBaseClusterTests(t, func(cluster embed.Cluster) {
+		ctx, cancel := context.WithTimeout(context.Background(), 2*time.Minute)
+		defer cancel()
+		cn, err := cluster.GetCNService(0)
+		require.NoError(t, err)
+		inventory := clusterservice.GetMOCluster(cn.ServiceID())
+		refresher, ok := inventory.(clusterservice.AuthoritativeRefresher)
+		require.True(t, ok)
+		var peer string
+		require.Eventually(t, func() bool {
+			if refresher.Refresh(ctx) != nil {
+				return false
+			}
+			count := 0
+			inventory.GetCNService(clusterservice.NewSelector(), func(service metadata.CNService) bool {
+				count++
+				if service.ServiceID != cn.ServiceID() {
+					peer = service.PipelineServiceAddress
+				}
+				return true
+			})
+			return count == 2 && peer != ""
+		}, 30*time.Second, 100*time.Millisecond)
+		db, err := sql.Open("mysql", fmt.Sprintf("dump:111@tcp(127.0.0.1:%d)/", cn.GetServiceConfig().CN.Frontend.Port))
+		require.NoError(t, err)
+		defer db.Close()
+		conn, err := db.Conn(ctx)
+		require.NoError(t, err)
+		defer conn.Close()
+		const schema = "runtime_filter_materialized_build"
+		defer func() {
+			cleanupCtx, cleanupCancel := context.WithTimeout(context.Background(), 30*time.Second)
+			defer cleanupCancel()
+			_, err := db.ExecContext(cleanupCtx, "drop database if exists "+schema)
+			require.NoError(t, err)
+		}()
+		for _, statement := range []string{
+			"create database " + schema, "use " + schema,
+			"create table fact(k int primary key)",
+			"insert into fact select result from generate_series(1,16384) g",
+			"create table dim(k int)",
+			"insert into dim values (1),(2),(2),(3),(20000),(null)",
+			"select mo_ctl('dn','flush','" + schema + ".fact')",
+			"select mo_ctl('dn','flush','" + schema + ".dim')",
+			"set session optimizer_hints='disableRightJoin=1'",
+			"set max_dop=2",
+		} {
+			_, err := conn.ExecContext(ctx, statement)
+			require.NoError(t, err, statement)
+		}
+		oldForce := plan.GetForceScanOnMultiCN()
+		defer plan.SetForceScanOnMultiCN(oldForce)
+		plan.SetForceScanOnMultiCN(true)
+		// The reused CTE is materialized on the coordinator. Its join's
+		// optional runtime filter must not block the remote fact scan.
+		const query = `with keys_cte as (select k from dim group by k)
+select count(*) from fact join keys_cte c on fact.k=c.k
+union all select count(*) from keys_cte order by 1`
+		logical, err := testutils.QueryText(ctx, conn, "explain "+query)
+		require.NoError(t, err)
+		require.Contains(t, strings.ToLower(logical), "sink scan", logical)
+		require.Contains(t, strings.ToLower(logical), "runtime filter probe: fact.k", logical)
+		runCtx, runCancel := context.WithTimeout(ctx, 20*time.Second)
+		defer runCancel()
+		result, err := testutils.QueryText(runCtx, conn, query)
+		require.NoError(t, err)
+		require.Equal(t, "3\n5", result)
+		physical, err := testutils.QueryText(runCtx, conn, "explain phyplan analyze "+query)
+		require.NoError(t, err)
+		require.Contains(t, physical, peer, "must retain remote scan work")
+	})
+}
```

**File**: `pkg/vm/engine/disttae/analyze.go` (modified, +41/-6)
```diff
@@ -40,6 +40,7 @@ import (
 	analyzestats "github.com/matrixorigin/matrixone/pkg/statistics/analyze"
 	"github.com/matrixorigin/matrixone/pkg/util/fault"
 	"github.com/matrixorigin/matrixone/pkg/vm/engine"
+	"github.com/matrixorigin/matrixone/pkg/vm/engine/readutil"
 	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/index"
 	"github.com/matrixorigin/matrixone/pkg/vm/process"
 	"go.uber.org/zap"
@@ -101,6 +102,7 @@ type analyzeColumnState struct {
 	column       *plan.ColDef
 	tableVersion uint32
 	name         string
+	seqnum       uint16
 	typ          types.Type
 	ndv          *analyzestats.NDVAccumulator
 	sampleNulls  uint64
@@ -190,6 +192,7 @@ func (tbl *txnTable) AnalyzeTable(
 	if err = selectedData.AttachTombstones(tombstones); err != nil {
 		return nil, err
 	}
+	scanCtx := analyzeScanReadContext(ctx, tableDef, len(columns), uint64(len(selectedBlocks)), populationBlocks)
 
 	stats := plan2.NewStatsInfo()
 	stats.TableName = tbl.tableName
@@ -242,9 +245,10 @@ func (tbl *txnTable) AnalyzeTable(
 				ndv = analyzestats.NewFullScanNDVAccumulator()
 			}
 			states[i] = analyzeColumnState{
-				name: column.Name,
-				typ:  types.New(types.T(column.Typ.Id), column.Typ.Width, column.Typ.Scale),
-				ndv:  ndv,
+				name:   column.Name,
+				seqnum: uint16(column.Seqnum),
+				typ:    types.New(types.T(column.Typ.Id), column.Typ.Width, column.Typ.Scale),
+				ndv:    ndv,
 			}
 			if stringSlots > 0 && !column.Typ.PadSpace && analyzestats.SupportsByteRange(types.NewWithCharset(types.T(column.Typ.Id), column.Typ.Width, column.Typ.Scale, uint8(column.Typ.Charset))) {
 				states[i].distribution = analyzestats.NewByteRangeSampler(stringSlots)
@@ -282,9 +286,9 @@ func (tbl *txnTable) AnalyzeTable(
 		}
 		var passRows, passBytes uint64
 		if workers > 1 {
-			passRows, passBytes, err = tbl.scanAnalyzeColumnParallel(ctx, proc, selectedData, selected, states, request.Seed, workers, memo.rows)
+			passRows, passBytes, err = tbl.scanAnalyzeColumnParallel(scanCtx, proc, selectedData, selected, states, request.Seed, workers, memo.rows)
 		} else {
-			passRows, passBytes, err = tbl.scanAnalyzeColumnGroup(ctx, proc, selectedData, selected, states, request.Seed, memo.rows, nil)
+			passRows, passBytes, err = tbl.scanAnalyzeColumnGroup(scanCtx, proc, selectedData, selected, states, request.Seed, memo.rows, nil)
 		}
 		if err != nil {
 			return nil, err
@@ -336,6 +340,28 @@ func (tbl *txnTable) AnalyzeTable(
 	return result, nil
 }
 
+// A sparse block or column selection must not download unrelated object data.
+// Preserve whole-object caching for dense scans, where later column passes
+// can reuse the downloaded bytes. The decision covers all passes, not just
+// the width of an individual reader.
+func analyzeScanReadContext(ctx context.Context, tableDef *plan.TableDef, columns int, selectedBlocks, populationBlocks uint64) context.Context {
+	if selectedBlocks == populationBlocks {
+		visible := 0
+		for _, col := range tableDef.Cols {
+			if !col.Hidden {
+				visible++
+			}
+		}
+		if columns == visible {
+			return ctx
+		}
+	}
+	// ColumnPrefetch may fetch unselected blocks of an object's column.
+	// The collector prefetches only its selected extents instead.
+	policy := fileservice.GetFileServicePolicy(ctx) &^ fileservice.ColumnPrefetch
+	return fileservice.WithFileServicePolicy(ctx, policy|fileservice.ExactColumnsRead)
+}
+
 // At K=32768 the incidence arrays use 1.375 MiB. Allow for the bounded
 // row witness set and overlapping old/new backing storage during growth.
 const analyzeSketchCharge = 4 << 20
@@ -687,7 +713,7 @@ func (tbl *txnTable) scanAnalyzeColumnParallel(ctx context.Context, proc *proces
 		}
 		p := &parts[i]
 		typ := states[0].typ
-		p.s = []analyzeColumnState{{name: states[0].name, typ: typ, ndv: analyzestats.NewNDVAccumulator(defaultAnalyzeDistinctValues), zoneMap: index.NewZM(typ.Oid, typ.Scale)}}
+		p.s = []analyzeColumnState{{name: states[0].name, seqnum: states[0].seqnum, typ: typ, ndv: analyzestats.NewNDVAccumulator(defaultAnalyzeDistinctValues), zoneMap: index.NewZM(typ.Oid, typ.Scale)}}
 		shard := data.DataSlice(lo, hi)
 		memo := analyzeDecisionShard(decisions, lo, hi)
 		g.Go(func() error {
@@ -741,7 +767,16 @@ func (tbl *txnTable) scanAnalyzeColumnGroup(
 
 	data := batch.NewWithTypes(attrTypes, proc.Mp())
 	defer data.Clean(proc.Mp())
+	fs := tbl.getTxn().engine.fs
+	var prefetch fileservice.PrefetchScan
+	defer prefetch.End()
+	policy := fileservice.GetFileServicePolicy(ctx)
+	prefetcher, canPrefetch := fs.(fileservice.ObjectPrefetcher)
+	canPrefetch = canPrefetch && policy.Any(fileservice.ExactRead) && policy.SkipsFullFilePreloads() && !policy.Any(fileservice.SkipDiskCache)
 	for rangeIndex := range selected {
+		if canPrefetch && rangeIndex%readutil.BatchPrefetchSize == 0 {
+			prefetchAnalyzeBlocks(ctx, fs, prefetcher, &prefetch, selected[rangeIndex:min(rangeIndex+readutil.BatchPrefetchSize, len(selected))], states)
+		}
 		descriptor := &selected[rangeIndex]
 
```

#### Recent Merged Pull Requests:
- **PR #34188** (2026-12-09): perf(test): reduce duplicate UT input work (@XuPeng-SH)
- **PR #34187** (2026-12-09): [4.2-dev] Fix correlated DISTINCT cardinality and EXISTS ancestor gates (@XuPeng-SH)
- **PR #34186** (2026-12-09): fix(test): stabilize reconnect and starcount admission (@XuPeng-SH)
- **PR #34173** (2026-12-09): perf(plan): collapse derived grouped BIGINT MAX (@VioletQwQ-0)
- **PR #34169** (2026-12-09): fix: unblock distributed runtime filters and reduce ANALYZE I/O (@aptend)
- **PR #34167** (2026-12-09): Fix numeric bitwise aggregates on 4.2-dev (@VioletQwQ-0)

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

## X. merge): apply backpressure to vacuum scans

**RULE**:
When implementing operations in `pkg/vm/engine/tae/db/merge/object_notification_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `33c7751b`: merge): apply backpressure to vacuum scans. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/vm/engine/tae/db/merge/object_notification_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	sched.handleTaskTrigger(NewMMsgTaskTrigger(table).WithByUser(true))
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	sched.handleTaskTrigger(sched.generation.Load(), NewMMsgTaskTrigger(table).WithByUser(true))
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `33c7751b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
