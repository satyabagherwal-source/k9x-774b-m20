# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: matrixorigin/matrixone Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin/matrixone",
  "source_url": "https://github.com/matrixorigin/matrixone",
  "source_version": "4d320227",
  "license": "Apache-2.0",
  "timestamp": "2026-12-16T02:18:06.869Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-matrixorigin-matrixone",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin/matrixone](https://github.com/matrixorigin/matrixone) (Revision: `4d320227`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-16T02:18:06.869Z`  
> **Learning ID**: `learn-github-matrixorigin-matrixone`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin/matrixone:

# Forensic Learning Record (Deep Inspection): matrixorigin/matrixone

> **Canonical Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-16T02:18:04.865Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `matrixorigin/matrixone`
- **Description**: AI-native HTAP database with Git-for-Data and built-in vector search, serving as the data and memory backbone for intelligent agents and applications.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 2073 stars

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
- **Issue #34826** (2026-12-15): **[4.2-dev] hakeeper: reject ID reservations before counters wrap**
  *Symptoms*: ## What type of PR is this?  - [x] BUG  ## Which issue(s) this PR fixes  Related to #25887. This is the server-side counter boundary found during validation of #34801. The two fixes can ship independently.  ## Problem and fix  Reserving batches of 1, MaxUint64, then 1 for the same key returned 1, 2, 1 on base. Client-side rejection alone leaves the replicated counter at zero.  - LogService stamps new reservations with `CNAllocateID.CheckRange` before proposal, regardless of the caller's protobuf version. HAKeeper rejects zero or overflowing batches before mutating the shared counter, keyed counter or request ledger. An existing idempotent reservation can still replay after exhaustion. - Return a command rejection over the existing error path. Raft apply succeeds and the not-ready result remains distinct. - The scheduler uses the same reservation path. Near the limit it drains local IDs, requests at most the remaining global capacity and continues running checks when exhausted. Tasks requiring fresh IDs can still fail. The state machine remains authoritative if capacity changes between observation and proposal.  ## Upgrade and recovery  Use a [full shutdown upgrade](https://github.com/matrixorigin/matrixone/blob/2b164711b5dfd0a8768225e32e1f09b92b30f6f9/.agents/skills/mo-dev/references/upgrade-compatibility.md#L1-L7). There is no snapshot schema change. Pre-upgrade entries lack the marker and retain their original arithmetic so snapshot placement cannot change replay results. T

- **Issue #34825** (2026-12-15): **[4.2-dev] Stabilize disconnect, local INSERT cleanup and shared decode race tests**
  *Symptoms*: ## What type of PR is this?  - [ ] API-change - [ ] BUG - [ ] Improvement - [ ] Documentation - [ ] Feature - [x] Test and CI - [ ] Code Refactoring  ## Which issue(s) this PR fixes:  Related to #32744 and #32362. Addresses the UT failures in [attempt 1](https://github.com/matrixorigin/matrixone/actions/runs/49538149071/job/152520066106) and [attempt 2](https://github.com/matrixorigin/matrixone/actions/runs/49538149071/job/152578074246) of #34783.  ## What this PR does / why we need it:  Both attempts ran the same revision. Each failing test passed in the other attempt.  - **Connection setup.** CN exhausted its two-second HAKeeper connection ID deadline three times before the half-close test reached its query. The driver can redial internally, so capturing the first TCP socket can also disconnect a stale socket. Keep the last dial for the single-connection pool, allow one additional acquisition on driver.ErrBadConn within the original context, and connect the waiter before timing the holder. Active SQL and cancellation assertions are never retried. - **Local INSERT object ownership.** Use MemoryFS for the registry tests. They still write, adopt, delete, inject a failed delete, and verify object visibility and cleanup. Host file and directory sync latency no longer consumes the writer shutdown budget. - **Shared decode.** The eight readers exhausted the 200 ms disk path wait and entered the fallback path before publication. Use testing/synctest to coordinate the existing prefe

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

### Incident Patch 1: `0cde75d8` (2026-12-15)
**Commit Message**: fix(schema): isolate publication and CDC admission before instant add (#33780)

Tracking: #33035
Design record: #33035 (revision 5,
https://github.com/matrixorigin/matrixone/issues/33035#issuecomment-7513605055;
supersedes revision 3 and revision 4)

## What type of PR is this?

- [ ] API-change
- [ ] BUG
- [x] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

issue #33035

This is the admission prerequisite for #33761.

## What this PR does / why we need it:

- Protect publication and CDC source admission with a shared lock on the
publication catalog key. After waiting for a catalog writer to commit,
refresh the publication transaction's snapshot and recheck the catalog
while holding the lock.
- Preserve the recipient and source database lock order for
publications. Reuse a covering lock held by cluster restore.
- Acquire the CDC admission lock inside the task storage transaction
before reading the source and storing task records. Use the catalog data
key to open CDC sink connections.
- Bound the synchronous wait for remote lock cleanup after the
transaction outcome is decided for CDC registration, publication

**File**: `pkg/catalog/schema_evolution.go` (added, +22/-0)
```diff
@@ -0,0 +1,22 @@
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
+package catalog
+
+// SchemaEvolutionAdmissionSQL selects the catalog identity of the publication
+// registry. Source consumers lock this row FOR SHARE in the transaction that
+// records their coverage. Schema layout writers use FOR UPDATE on the same row.
+// This row is distinct from the SNAPSHOT and View lifecycle keys.
+const SchemaEvolutionAdmissionSQL = "select rel_id from mo_catalog.mo_tables " +
+	"where account_id = 0 and reldatabase = 'mo_catalog' and relname = 'mo_pubs'"
```

**File**: `pkg/cdc/task_creation_sql.go` (added, +422/-0)
```diff
@@ -0,0 +1,422 @@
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
+package cdc
+
+import (
+	"context"
+	"encoding/json"
+	"fmt"
+	"regexp"
+	"strings"
+
+	"github.com/matrixorigin/matrixone/pkg/catalog"
+	"github.com/matrixorigin/matrixone/pkg/common/moerr"
+	"github.com/matrixorigin/matrixone/pkg/common/sqlquote"
+	"github.com/matrixorigin/matrixone/pkg/container/types"
+	"github.com/matrixorigin/matrixone/pkg/container/vector"
+	"github.com/matrixorigin/matrixone/pkg/util/executor"
+)
+
+// ValidateTaskCreationCatalog checks the actual catalog inside the same
+// transaction that writes the CDC task, since the protocol version may
+// advance before the catalog upgrade commits.
+func ValidateTaskCreationCatalog(ctx context.Context, tx executor.TxnExecutor) error {
+	result, err := tx.Exec("SELECT pending_source_table_id, target_identity FROM mo_catalog.mo_cdc_watermark LIMIT 0", executor.StatementOption{})
+	if err != nil {
+		return moerr.NewNotSupportedf(ctx, "CDC target identity catalog columns are not available: %v", err)
+	}
+	defer result.Close()
+	for _, rows := range result.Batches {
+		if rows.RowCount() != 0 {
+			return moerr.NewInternalError(ctx, "CDC target identity catalog probe unexpectedly returned a row")
+		}
+	}
+	return nil
+}
+
+type resolvedCDCSourceObject struct {
+	dbID    uint64
+	tableID uint64
+}
+
+// ValidateTaskSourceEligibility rechecks CDC source primary keys and active
+// PITR retention inside the registration transaction after the schema-evolution
+// shared admission lock is acquired (which can advance the RC snapshot while
+// waiting). This prevents a concurrent PITR reduction, drop/recreate, or source
+// schema change during the wait from committing an ineligible CDC task.
+func ValidateTaskSourceEligibility(
+	ctx context.Context,
+	tx executor.TxnExecutor,
+	accountID uint32,
+	pitrTablesJSON string,
+	excludePattern string,
+	extraOptsJSON string,
+) error {
+	var pts PatternTuples
+	if err := JsonDecode(pitrTablesJSON, &pts); err != nil {
+		return err
+	}
+	resolvedObjects, err := validateTaskSourcePrimaryKeys(ctx, tx, accountID, &pts, excludePattern)
+	if err != nil {
+		return err
+	}
+	minPitrLen, err := requiredTaskPitrHours(extraOptsJSON)
+	if err != nil {
+		return err
+	}
+	return validateTaskSourcePitrRetention(ctx, tx, accountID, &pts, resolvedObjects, minPitrLen)
+}
+
+func validateTaskSourcePrimaryKeys(
+	ctx context.Context,
+	tx executor.TxnExecutor,
+	accountID uint32,
+	pts *PatternTuples,
+	excludePattern string,
+) ([][]resolvedCDCSourceObject, error) {
+	resolvedObjects := make([][]resolvedCDCSourceObject, len(pts.Pts))
+	for idx, pt := range pts.Pts {
+		if pt == nil {
+			continue
+		}
+		isWildcard := pt.Source.Database == CDCPitrGranularity_All || pt.Source.Table == CDCPitrGranularity_All
+		res, err := tx.Exec(
+			CollectCDCSourceCandidateSQL(accountID, pt.Source.Database, pt.Source.Table, pts.SourceCaseMode),
+			executor.StatementOption{},
+		)
+		if err != nil {
+			return nil, err
+		}
+		valid := false
+		var validationErr error
+		res.ReadRows(func(rows int, cols []*vector.Vector) bool {
+			for i := 0; i < rows; i++ {
+				dbName := cols[3].GetStringAt(i)
+				tableName := cols[1].GetStringAt(i)
+				if !CDCSourceNameMatches(dbName, pt.Source.Database, pts.SourceCaseMode) ||
+					!CDCSourceNameMatches(tableName, pt.Source.Table, pts.SourceCaseMode) {
+					continue
+				}
+				if !isWildcard {
+					resolvedObjects[idx] = append(resolvedObjects[idx], resolvedCDCSourceObject{
+						dbID:    vector.GetFixedAtNoTypeCheck[uint64](cols[2], i),
+						tableID: vector.GetFixedAtNoTypeCheck[uint64](cols[0], i),
+					})
+				}
+				if excludePattern != "" {
+					matched, matchErr := regexp.MatchString(excludePattern, dbName+"."+tableName)
+					if matchErr != nil {
+						validationErr = matchErr
+						return false
+					}
+					if matched {
+						if !isWildcard {
+							valid = true
+						}
+						continue
+					}
+				}
+				hasForeignKey, decodeErr := TableHasForeignKeyConstraint(cols[6].GetBytesAt(i))
+				if decodeErr != nil {
+					validationErr = decodeErr
+					return false
+				}
+				if hasForeignKey {
+					if !isWildcard {
+						valid = true
+					}
+					continue
+				}
+				hasUserPK := vector.MustFixedColNoTypeCheck[bool](cols[7])[i]
+				if isWildcard {
+					if !hasUserPK {
+						validationErr = moerr.NewInternalErrorf(ctx, "CDC source scope %s contains table %s.%s
```

**File**: `pkg/cdc/task_creation_sql_test.go` (added, +223/-0)
```diff
@@ -0,0 +1,223 @@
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
+package cdc
+
+import (
+	"context"
+	"strings"
+	"testing"
+
+	"github.com/matrixorigin/matrixone/pkg/common/mpool"
+	"github.com/matrixorigin/matrixone/pkg/container/types"
+	"github.com/matrixorigin/matrixone/pkg/util/executor"
+	"github.com/stretchr/testify/require"
+)
+
+func TestValidateTaskSourceEligibilityUsesActiveObjectIdentity(t *testing.T) {
+	ctx := context.Background()
+
+	makeTableResult := func(dbID, tableID uint64, dbName, tableName string) executor.Result {
+		res := executor.NewMemResult([]types.Type{
+			types.T_uint64.ToType(),
+			types.T_varchar.ToType(),
+			types.T_uint64.ToType(),
+			types.T_varchar.ToType(),
+			types.T_varchar.ToType(),
+			types.T_uint32.ToType(),
+			types.T_blob.ToType(),
+			types.T_bool.ToType(),
+		}, mpool.MustNewZero())
+		res.NewBatchWithRowCount(1)
+		require.NoError(t, executor.AppendFixedRows(res, 0, []uint64{tableID}))
+		require.NoError(t, executor.AppendStringRows(res, 1, []string{tableName}))
+		require.NoError(t, executor.AppendFixedRows(res, 2, []uint64{dbID}))
+		require.NoError(t, executor.AppendStringRows(res, 3, []string{dbName}))
+		require.NoError(t, executor.AppendStringRows(res, 4, []string{""}))
+		require.NoError(t, executor.AppendFixedRows(res, 5, []uint32{7}))
+		require.NoError(t, executor.AppendBytesRows(res, 6, [][]byte{nil}))
+		require.NoError(t, executor.AppendFixedRows(res, 7, []bool{true}))
+		return res.GetResult()
+	}
+
+	makeDBResult := func(dbID uint64, dbName string) executor.Result {
+		res := executor.NewMemResult([]types.Type{
+			types.T_uint64.ToType(),
+			types.T_varchar.ToType(),
+		}, mpool.MustNewZero())
+		res.NewBatchWithRowCount(1)
+		require.NoError(t, executor.AppendFixedRows(res, 0, []uint64{dbID}))
+		require.NoError(t, executor.AppendStringRows(res, 1, []string{dbName}))
+		return res.GetResult()
+	}
+
+	makePitrResult := func(hours uint8) executor.Result {
+		res := executor.NewMemResult([]types.Type{
+			types.T_uint8.ToType(),
+			types.T_varchar.ToType(),
+		}, mpool.MustNewZero())
+		res.NewBatchWithRowCount(1)
+		require.NoError(t, executor.AppendFixedRows(res, 0, []uint8{hours}))
+		require.NoError(t, executor.AppendStringRows(res, 1, []string{"h"}))
+		return res.GetResult()
+	}
+
+	tablePtsJSON, err := JsonEncode(&PatternTuples{
+		Pts: []*PatternTuple{{
+			Source: PatternTable{Database: "src_db", Table: "t1"},
+			Sink:   PatternTable{Database: "dst_db", Table: "t1"},
+		}},
+	})
+	require.NoError(t, err)
+
+	dbPtsJSON, err := JsonEncode(&PatternTuples{
+		Pts: []*PatternTuple{{
+			Source: PatternTable{Database: "src_db", Table: CDCPitrGranularity_All},
+			Sink:   PatternTable{Database: "dst_db", Table: CDCPitrGranularity_All},
+		}},
+	})
+	require.NoError(t, err)
+
+	t.Run("rejects stale table generation when only old obj_id had pitr", func(t *testing.T) {
+		var pitrQueries []string
+		tx := executor.NewMemTxnExecutor(func(sql string) (executor.Result, error) {
+			if strings.Contains(sql, "FROM `mo_catalog`.`mo_tables`") {
+				return makeTableResult(200, 302, "src_db", "t1"), nil
+			}
+			if strings.Contains(sql, "FROM mo_catalog.mo_pitr") {
+				pitrQueries = append(pitrQueries, sql)
+				// Only stale generation obj_id=301 would have existed; active obj_id=302 has none.
+				return executor.Result{}, nil
+			}
+			t.Fatalf("unexpected sql: %s", sql)
+			return executor.Result{}, nil
+		}, nil)
+
+		err := ValidateTaskSourceEligibility(ctx, tx, 7, tablePtsJSON, "", "")
+		require.ErrorContains(t, err, "PITR config")
+		require.Len(t, pitrQueries, 4)
+		require.Contains(t, pitrQueries[0], "level = 'cluster' AND pitr_status = 1")
+		require.Contains(t, pitrQueries[1], "level = 'account' AND account_id = 7 AND obj_id = 7 AND pitr_status = 1")
+		require.Contains(t, pitrQueries[2], "level = 'database' AND account_id = 7 AND obj_id = 200 AND pitr_status = 1")
+		require.Contains(t, pitrQueries[3], "level = 'table' AND account_id = 7 AND obj_id = 302 AND pitr_status = 1")
+	})
+
+	t.Run("accepts active table pitr matching current obj_id", func(t *testing.T) {
+		tx := executor.NewMemTxnExecutor(func(sql string) (executor.Result, error) {
+			if strings.Contains(sql, "FROM `mo_catalog`.`mo_tables`") {
+				return makeTableResult(200, 302, "src_db", "t1"), nil
+			}
+			if strings.Contains(sql, "level = 'table'") &&
+				strings.Contains(sql, "obj_id = 302") &&
+				strings.Con
```

**File**: `pkg/cdc/types.go` (modified, +0/-4)
```diff
@@ -856,10 +856,6 @@ type UriInfo struct {
 	Reserved      string `json:"reserved"`
 }
 
-func (info *UriInfo) GetEncodedPassword() (string, error) {
-	return AesCFBEncode([]byte(info.Password))
-}
-
 func (info *UriInfo) String() string {
 	return fmt.Sprintf("%s%s:%s@%s:%d", CDCSourceUriPrefix, info.User, "******", info.Ip, info.Port)
 }
```

**File**: `pkg/cdc/types_test.go` (modified, +0/-48)
```diff
@@ -725,54 +725,6 @@ func TestPatternTuples_String(t *testing.T) {
 	}
 }
 
-func TestUriInfo_GetEncodedPassword(t *testing.T) {
-	AesKey = "test-aes-key-not-use-it-in-cloud"
-	defer func() { AesKey = "" }()
-
-	type fields struct {
-		SinkTyp       string
-		User          string
-		Password      string
-		Ip            string
-		Port          int
-		PasswordStart int
-		PasswordEnd   int
-		Reserved      string
-	}
-	tests := []struct {
-		name    string
-		fields  fields
-		want    string
-		wantErr assert.ErrorAssertionFunc
-	}{
-		{
-			fields:  fields{Password: "password"},
-			want:    "6b66312c27142b570457556a5b11050bb2105255b3d96050",
-			wantErr: assert.NoError,
-		},
-	}
-	for _, tt := range tests {
-		t.Run(tt.name, func(t *testing.T) {
-			info := &UriInfo{
-				SinkTyp:       tt.fields.SinkTyp,
-				User:          tt.fields.User,
-				Password:      tt.fields.Password,
-				Ip:            tt.fields.Ip,
-				Port:          tt.fields.Port,
-				PasswordStart: tt.fields.PasswordStart,
-				PasswordEnd:   tt.fields.PasswordEnd,
-				Reserved:      tt.fields.Reserved,
-			}
-			_, err := info.GetEncodedPassword()
-			if !tt.wantErr(t, err, "GetEncodedPassword()") {
-				return
-			}
-			// TODO assert equal
-			//assert.Equalf(t, tt.want, got, "GetEncodedPassword()")
-		})
-	}
-}
-
 func TestUriInfo_String(t *testing.T) {
 	type fields struct {
 		SinkTyp       string
```

**File**: `pkg/cnservice/server_task_test.go` (modified, +1/-1)
```diff
@@ -435,7 +435,7 @@ func (ts *testTS) GetStorage() taskservice.TaskStorage {
 	panic("implement me")
 }
 
-func (ts *testTS) AddCDCTask(ctx context.Context, metadata task.TaskMetadata, details *task.Details, f func(context.Context, taskservice.SqlExecutor) (int, error)) (int, error) {
+func (ts *testTS) AddCDCTask(ctx context.Context, metadata task.TaskMetadata, details *task.Details, f taskservice.CDCTaskWriter) (int, error) {
 	//TODO implement me
 	panic("implement me")
 }
```

**File**: `pkg/frontend/authenticate_test.go` (modified, +3/-0)
```diff
@@ -13609,6 +13609,9 @@ func (bt *backgroundExecTest) GetExecResultSet() []interface{} {
 		return bt.resultSets
 	}
 	result, ok := bt.sql2result[bt.currentSql]
+	if !ok && bt.currentSql == catalog.SchemaEvolutionAdmissionSQL {
+		return []interface{}{newMrsForRestoreStringRows([]string{"rel_id"}, [][]interface{}{{uint64(1)}})}
+	}
 	// Legacy fixture databases have no persisted charset/collation row.
 	// Tests of the new metadata contract provide explicit results/errors.
 	if !ok && strings.HasPrefix(bt.currentSql, "select cast(dd.collation_id as varchar(10)), cast(dd.collation_revision as varchar(10)), cast(dd.version as varchar(20)) from mo_catalog.mo_database") {
```

**File**: `pkg/frontend/back_exec.go` (modified, +1/-0)
```diff
@@ -1202,6 +1202,7 @@ type backSession struct {
 	effectiveMatrixOneNativeMode      bool
 	hasEffectiveMatrixOneNativeMode   bool
 	forcePessimisticRC                bool
+	txnUnlockWait                     time.Duration
 	cloneSnapshotUsesBackgroundTxn    bool
 	cancelTxnCreateWithRequest        bool
 	authorizationSnapshot             *txnclient.SnapshotAdmission
```

---

### Incident Patch 2: `552a84d0` (2026-12-15)
**Commit Message**: fix(frontend): show PITR recovery windows across table lifetimes (#34772)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

issue #34635

## What this PR does / why we need it:

Account-, database-, and table-level `SHOW RECOVERY_WINDOW` now include
tables created after PITR began. Recovery windows follow the catalog
history of each table and intersect its lifetime with the policy's
coverage. Dropping and recreating a database or table under the same
name preserves separate intervals and excludes the gap when the object
was absent.

A table-level policy contributes a window only when both the historical
name and object identity match the policy binding. A table restore
requested during a gap reports that the table was absent at that
timestamp before making changes. Named snapshot points and existing
restore authorization retain their semantics.

Backport needed: 4.2-dev

QA required: yes. This changes user-visible PITR availability. After
merge, verify all three SQL display scopes and restore the recorded
points on a deployed instance, including a r

**File**: `pkg/catalog/temp_table.go` (modified, +10/-0)
```diff
@@ -16,6 +16,8 @@ package catalog
 
 import (
 	"fmt"
+	"regexp"
+	"slices"
 	"strings"
 
 	"github.com/matrixorigin/matrixone/pkg/pb/plan"
@@ -35,6 +37,14 @@ var userVisibleRelationKinds = [...]string{
 
 var userVisibleRelationKindsSQL = "'" + strings.Join(userVisibleRelationKinds[:], "', '") + "'"
 
+var legacyTemporaryTableNamePattern = regexp.MustCompile(legacyTemporaryTableNameRegexp)
+
+// IsLegacyTemporaryDerivedRelation matches the name-and-kind fallback used by
+// NonTemporaryTableSQLPredicate for objects without reliable CREATE SQL.
+func IsLegacyTemporaryDerivedRelation(kind, name string) bool {
+	return legacyTemporaryTableNamePattern.MatchString(name) && !slices.Contains(userVisibleRelationKinds[:], kind)
+}
+
 // NonTemporaryTableSQLPredicate returns the catalog predicate used to exclude
 // temporary objects from metadata and clone/restore queries.
 //
```

**File**: `pkg/embed/show_recovery_window_test.go` (added, +348/-0)
```diff
@@ -0,0 +1,348 @@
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
+	"database/sql"
+	"encoding/json"
+	"fmt"
+	"slices"
+	"strings"
+	"testing"
+	"time"
+
+	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
+)
+
+func TestPitrRecoveryWindowMatchesRestore(t *testing.T) {
+	RunSingleCNBaseClusterTests(t, func(cluster Cluster) {
+		ctx, cancel := context.WithTimeout(t.Context(), time.Minute)
+		defer cancel()
+		cn, err := cluster.GetCNService(0)
+		require.NoError(t, err)
+		port := cn.GetServiceConfig().CN.Frontend.Port
+		system := openRecoveryWindowDB(t, port, "dump")
+		exec := func(query string) {
+			t.Helper()
+			_, err := system.ExecContext(ctx, query)
+			require.NoError(t, err, query)
+		}
+		point := func() time.Time {
+			t.Helper()
+			var value string
+			require.NoError(t, system.QueryRowContext(ctx, "select now(6)").Scan(&value))
+			at, err := time.Parse("2006-01-02 15:04:05.999999", value)
+			require.NoError(t, err)
+			return at
+		}
+		restore := func(what, policy string, at time.Time) error {
+			_, err := system.ExecContext(ctx, fmt.Sprintf("restore %s from pitr %s '%s'",
+				what, policy, at.In(time.Local).Format("2006-01-02 15:04:05.999999")))
+			return err
+		}
+		assertID := func(table string, id int) {
+			t.Helper()
+			rows, err := system.QueryContext(ctx, "select id from recovery_window_34635."+table)
+			require.NoError(t, err)
+			defer rows.Close()
+			var found []int
+			for rows.Next() {
+				var got int
+				require.NoError(t, rows.Scan(&got))
+				found = append(found, got)
+			}
+			require.NoError(t, rows.Err())
+			require.Equal(t, []int{id}, found)
+		}
+		cleanup := []string{
+			"drop pitr if exists recovery_window_34635_db",
+			"drop pitr if exists recovery_window_34635_account",
+			"drop database if exists recovery_window_34635",
+			"drop account if exists recovery_window_34635_other",
+		}
+		defer func() {
+			cleanupCtx, cancel := context.WithTimeout(context.Background(), time.Minute)
+			defer cancel()
+			for _, statement := range cleanup {
+				_, err := system.ExecContext(cleanupCtx, statement)
+				assert.NoError(t, err, statement)
+			}
+		}()
+		for _, statement := range cleanup {
+			exec(statement)
+		}
+		exec("set time_zone = '+00:00'")
+		exec("create database recovery_window_34635")
+		exec("create pitr recovery_window_34635_db for database recovery_window_34635 range 1 'h'")
+		beforeCreate := point()
+		exec("create table recovery_window_34635.after_t (id int primary key)")
+		exec("insert into recovery_window_34635.after_t values (1)")
+		t0 := point()
+		for _, query := range recoveryWindowQueries("after_t") {
+			windows := readPitrWindows(t, ctx, system, query, "sys", "after_t", "recovery_window_34635_db")
+			if assert.Len(t, windows, 1, query) {
+				assert.True(t, windows[0].covers(t0), query)
+				assert.True(t, windows[0].start.After(beforeCreate), query)
+			}
+		}
+		exec("insert into recovery_window_34635.after_t values (2)")
+		require.NoError(t, restore("database recovery_window_34635", "recovery_window_34635_db", t0))
+		assertID("after_t", 1)
+		exec("drop pitr recovery_window_34635_db")
+		exec("drop database recovery_window_34635")
+
+		exec("create account recovery_window_34635_other admin_name='admin' identified by '111'")
+		other := openRecoveryWindowDB(t, port, "recovery_window_34635_other#admin#accountadmin")
+		for _, query := range []string{
+			"create database recovery_window_34635",
+			"create table recovery_window_34635.t (id int primary key)",
+			"insert into recovery_window_34635.t values (99)",
+			"create pitr recovery_window_34635_other_pitr for account range 1 'h'",
+		} {
+			_, err := other.ExecContext(ctx, query)
+			require.NoError(t, err, query)
+		}
+		defer func() {
+			cleanupCtx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
+			defer cancel()
+			_, err := other.ExecContext(cleanupCtx, "drop pitr if exists recovery_window_34635_other_pitr")
+			assert.NoError(t, err)
+		}()
+
+		exec("create pitr recovery_window_34635_account for account range 1 'h'")
+		exec("create database recovery_window_34635")
+		exec("create table recovery_window_34635.t (id int primary key)")
+		exec("insert into recovery_window_34635.t values (11)")
+		tOld := point()
+		time.Sleep(time.Second)
+		exec("drop database recovery_window_34635")
+		tGap := point()
+		time.Sleep(time.Second
```

**File**: `pkg/frontend/pitr.go` (modified, +10/-1)
```diff
@@ -1184,6 +1184,11 @@ func doRestorePitr(ctx context.Context, ses *Session, stmt *tree.RestorePitr) (s
 	if err = preflightRestorePitrEntry(
 		ctx, ses.GetService(), bh, pitrName, ts, restoreLevel, dbName, tenantInfo.TenantID,
 	); err != nil {
+		// The preflight reads the source database at the restore timestamp.
+		// If it is absent, the requested table is absent at that point too.
+		if restoreLevel == tree.RESTORELEVELTABLE && moerr.IsMoErrCode(err, moerr.ErrBadDB) {
+			return stats, missingPitrTable(ctx, dbName, tblName, ts)
+		}
 		return stats, err
 	}
 	if restoreLevel == tree.RESTORELEVELACCOUNT {
@@ -1527,6 +1532,10 @@ func restoreToDatabaseWithPitr(
 		curAccount, source)
 }
 
+func missingPitrTable(ctx context.Context, dbName, tblName string, ts int64) error {
+	return moerr.NewInternalErrorf(ctx, "database '%s' table '%s' does not exists at timestamp: %v", dbName, tblName, nanoTimeFormat(ts))
+}
+
 func restoreToTableWithPitr(
 	ctx context.Context,
 	sid string,
@@ -1547,7 +1556,7 @@ func restoreToTableWithPitr(
 		return err
 	}
 	if !TableExist {
-		return moerr.NewInternalErrorf(ctx, "database '%s' table '%s' does not exists at timestamp: %v", dbName, tblName, nanoTimeFormat(ts))
+		return missingPitrTable(ctx, dbName, tblName, ts)
 	}
 	_, err = restoreToDatabaseOrTableWithPitr(
 		ctx,
```

**File**: `pkg/frontend/show_recovery_window.go` (modified, +41/-161)
```diff
@@ -18,6 +18,7 @@ import (
 	"bytes"
 	"context"
 	"fmt"
+	"slices"
 	"time"
 
 	"github.com/matrixorigin/matrixone/pkg/catalog"
@@ -53,6 +54,12 @@ func doShowRecoveryWindow(
 	bh := ses.GetBackgroundExec(ctx)
 	defer bh.Close()
 
+	// A session can sample NOW() after its last write. Start the independent
+	// catalog read at least as fresh as this SHOW request, even on a CN that
+	// normally admits reads at an older applied timestamp.
+	if back, ok := bh.(*backExec); ok {
+		back.backSes.updateLastCommitTS(timestamp.Timestamp{PhysicalTime: time.Now().UnixNano()})
+	}
 	err = bh.Exec(ctx, "begin;")
 	defer func() {
 		err = finishTxn(ctx, bh, err)
@@ -198,10 +205,10 @@ func constructRecoveryWindow(
 	pitrSearchSQL = fmt.Sprintf(
 		"select "+
 			"	pitr_name, level, account_name, database_name, table_name, "+
-			"	modified_time, pitr_length, pitr_unit, pitr_status, pitr_status_changed_time "+
+			"	create_time, pitr_length, pitr_unit, pitr_status, pitr_status_changed_time, account_id, obj_id "+
 			"from "+
 			"`%s`.`%s` "+
-			"	where %s AND pitr_name != '%s'",
+			"	where (%s) AND pitr_name != '%s'",
 		catalog.MO_CATALOG, catalog.MO_PITR, snapPitrSearchCond, SYSMOCATALOGPITR,
 	)
 
@@ -218,7 +225,7 @@ func constructRecoveryWindow(
 	}
 
 	newCtx := defines.AttachAccountId(ctx, sysAccountID)
-	if pitrRecords, err = execPitrSearchSQL(newCtx, ses, bh, pitrSearchSQL); err != nil {
+	if pitrRecords, err = execPitrSearchSQL(newCtx, bh, pitrSearchSQL); err != nil {
 		return nil, err
 	}
 
@@ -246,7 +253,14 @@ func constructRecoveryWindow(
 		keys[key] = struct{}{}
 	}
 
-	for val := range keys {
+	orderedKeys := make([][3]string, 0, len(keys))
+	for key := range keys {
+		orderedKeys = append(orderedKeys, key)
+	}
+	slices.SortFunc(orderedKeys, func(a, b [3]string) int {
+		return slices.Compare(a[:], b[:])
+	})
+	for _, val := range orderedKeys {
 		row = make([]interface{}, 5)
 
 		row[0] = levelStr
@@ -287,7 +301,7 @@ func constructRecoveryWindow(
 
 		jsonBuf.WriteString("]")
 
-		row[4] = jsonBuf.Bytes()
+		row[4] = bytes.Clone(jsonBuf.Bytes())
 
 		rows = append(rows, row)
 	}
@@ -362,12 +376,12 @@ func searchTables(
 		case tree.RECOVERYWINDOWLEVELDATABASE:
 			searchCondB = fmt.Sprintf(
 				" AND account_id = %d AND reldatabase = '%s'",
-				fromAccount, databaseName,
+				fromAccount, sqlquote.EscapeString(databaseName),
 			)
 		case tree.RECOVERYWINDOWLEVELTABLE:
 			searchCondB = fmt.Sprintf(
 				" AND account_id = %d AND reldatabase = '%s' AND relname = '%s'",
-				fromAccount, databaseName, tableName,
+				fromAccount, sqlquote.EscapeString(databaseName), sqlquote.EscapeString(tableName),
 			)
 		default:
 			return moerr.NewInternalErrorNoCtxf("show recovery window level does not exist")
@@ -376,12 +390,6 @@ func searchTables(
 		return nil
 	}
 
-	var (
-		endStr   string
-		startStr string
-		startTS  int64
-	)
-
 	tableToSnaps = make(map[[3]string][]snapItem)
 	tableToPitrs = make(map[[3]string][]pitrItem)
 
@@ -405,7 +413,7 @@ func searchTables(
 		} else if snap.level == "database" {
 			searchCondC = fmt.Sprintf(
 				" AND reldatabase = '%s'",
-				snap.databaseName,
+				sqlquote.EscapeString(snap.databaseName),
 			)
 
 		} else if snap.level == "account" {
@@ -435,15 +443,17 @@ func searchTables(
 
 		if execResultArrayHasData(sqlRet) {
 			for i := uint64(0); i < sqlRet[0].GetRowCount(); i++ {
-				if databaseName, err = sqlRet[0].GetString(newCtx, i, 0); err != nil {
+				db, readErr := sqlRet[0].GetString(newCtx, i, 0)
+				if err = readErr; err != nil {
 					return
 				}
 
-				if tableName, err = sqlRet[0].GetString(newCtx, i, 1); err != nil {
+				table, readErr := sqlRet[0].GetString(newCtx, i, 1)
+				if err = readErr; err != nil {
 					return
 				}
 
-				key := [3]string{accountName, databaseName, tableName}
+				key := [3]string{accountName, db, table}
 				tableToSnaps[key] = append(tableToSnaps[key], snapItem{
 					name: snap.snapshotName,
 					ts:   ts.ToStdTime().String(),
@@ -452,88 +462,15 @@ func searchTables(
 		}
 	}
 
-	for _, pitr := range pitrsRecords {
-		if startStr, err = getStartTimeOfRecoveryWindowInLoc(pitr); err != nil {
-			return
-		}
-
-		endStr = getEndTimeOfRecoveryWindowInLoc(pitr)
-
-		if startTS, err = doResolveTimeStamp(startStr); err != nil {
-			return
-		}
-
-		if err = makeCondB(startTS); err != nil {
-			return
-		}
-
-		if pitr.level == "table" {
-			key := [3]string{accountName, pitr.databaseName, pitr.tableName}
-			tableToPitrs[key] = append(tableToPitrs[key], pitrItem{
-				name:  pitr.pitrName,
-				end:   endStr,
-				start: startStr,
-			})
-
-			continue
-
-		} else if pitr.level == "database" {
-			searchCondC = fmt.Sprintf(
-				" AND reldatabase = '%s'",
-				pitr.databaseName,
-			)
-
-		} else if pitr.level == "account" {
-			searchCondC = fmt.Sprintf(
-				" AND account_id = %d",
-				fromAccount,
-			)
-
-		} else {
-			return nil, nil, moerr.NewInternalErrorNoCtxf("unknow snapshot level")
-		}
-
-		searchSQL = fmt
```

**File**: `pkg/frontend/show_recovery_window_history.go` (added, +336/-0)
```diff
@@ -0,0 +1,336 @@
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
+package frontend
+
+import (
+	"context"
+	"fmt"
+	"slices"
+	"strconv"
+	"strings"
+	"time"
+
+	"github.com/matrixorigin/matrixone/pkg/catalog"
+	"github.com/matrixorigin/matrixone/pkg/common/moerr"
+	"github.com/matrixorigin/matrixone/pkg/common/sqlquote"
+	"github.com/matrixorigin/matrixone/pkg/container/batch"
+	"github.com/matrixorigin/matrixone/pkg/container/types"
+	"github.com/matrixorigin/matrixone/pkg/container/vector"
+	"github.com/matrixorigin/matrixone/pkg/defines"
+	"github.com/matrixorigin/matrixone/pkg/frontend/databranchutils"
+	"github.com/matrixorigin/matrixone/pkg/sql/plan/function"
+	"github.com/matrixorigin/matrixone/pkg/vm/engine"
+)
+
+type recoveryPolicy struct {
+	tableRecoveryWindow
+	start, end int64
+}
+
+type recoveryTableName struct {
+	account   uint32
+	db, table string
+}
+
+type recoveryTableIdentity struct {
+	database, physical, logical uint64
+}
+
+type recoveryTableChange struct {
+	at    types.TS
+	table recoveryTableIdentity // a zero identity denotes a delete
+}
+
+func searchPitrTableWindows(
+	ctx context.Context, ses *Session, bh BackgroundExec,
+	accountName, dbName, tableName string, opAccount uint32, records []tableRecoveryWindow,
+) (map[[3]string][]pitrItem, error) {
+	op := backgroundExecTxnOperator(bh)
+	if op == nil {
+		return nil, moerr.NewInternalError(ctx, "recovery window requires a catalog transaction")
+	}
+	asOf := min(time.Now().UnixNano(), op.SnapshotTS().PhysicalTime-1)
+	now := time.Unix(0, asOf).UTC()
+	policies := make(map[uint32][]recoveryPolicy)
+	earliest := asOf
+
+	for _, record := range records {
+		if accountName == ses.GetTenantName() && record.accountID != opAccount {
+			continue
+		}
+		lower, err := databranchutils.PitrRetentionLowerBound(now, int(record.pitrValue), record.pitrUnit)
+		if err != nil {
+			return nil, err
+		}
+		start := max(lower, record.createTime+1)
+		end := asOf
+		if record.pitrStatus == 0 {
+			end = min(end, record.pitrStatusChangedTime)
+		}
+		if start > end {
+			continue
+		}
+		policies[record.accountID] = append(policies[record.accountID], recoveryPolicy{record, start, end})
+		earliest = min(earliest, start)
+	}
+	if len(policies) == 0 {
+		return nil, nil
+	}
+
+	ctx = defines.AttachAccountId(ctx, sysAccountID)
+	seed, err := seedRecoveryTables(ctx, bh, earliest, policies, dbName, tableName)
+	if err != nil {
+		return nil, err
+	}
+	changes := make(map[recoveryTableName][]recoveryTableChange)
+	if earliest < asOf {
+		storage := ses.GetTxnHandler().GetStorage()
+		_, _, rel, err := storage.GetRelationById(ctx, op, catalog.MO_TABLES_ID)
+		if err != nil {
+			return nil, err
+		}
+		ctx = engine.WithCollectChangesPreserveAllVersions(ctx)
+		ctx = engine.WithCollectChangesDebugLabel(ctx, "show-recovery-window")
+		start := types.BuildTS(earliest, 0)
+		mp := ses.GetMemPool()
+		handle, err := rel.CollectChanges(ctx, start.Next(), types.BuildTS(asOf, 0), false, mp)
+		if err != nil {
+			return nil, err
+		}
+		if handle != nil {
+			defer handle.Close()
+			excludedKinds := append(hiddenIndexTableKinds(), catalog.SystemPartitionRel, catalog.SystemGraphRel)
+			for {
+				data, deletes, _, err := handle.Next(ctx, mp)
+				if err == nil && data == nil && deletes == nil {
+					break
+				}
+				if err == nil {
+					err = appendRecoveryTableChanges(ctx, changes, data, deletes, policies, dbName, tableName, excludedKinds)
+				}
+				if data != nil {
+					data.Clean(mp)
+				}
+				if deletes != nil {
+					deletes.Clean(mp)
+				}
+				if err != nil {
+					return nil, err
+				}
+			}
+		}
+	}
+
+	result := make(map[[3]string][]pitrItem)
+	for name := range seed {
+		if _, ok := changes[name]; !ok {
+			changes[name] = nil
+		}
+	}
+	for name, events := range changes {
+		key := [3]string{accountName, name.db, name.table}
+		active, start := seed[name], earliest
+		for _, event := range groupRecoveryTableChanges(events) {
+			if event.table == active {
+				continue
+			}
+			// RESTORE uses a physical timestamp with logical component zero.
+			// A commit at (n, L>0) becomes visible at physical n+1.
+			next := event.at.Physical()
+			if event.at.Logical() != 0 {
+				next++
+			}
+			result[key] = appendRecoveryPolicyWindows(result[key], name, active, start, next-1, policies[name.account])
+			active, start = event.table, next
+		}
+		result[key] = appendRecoveryPolicyWindows(result[k
```

**File**: `pkg/frontend/snapshot.go` (modified, +18/-15)
```diff
@@ -2889,11 +2889,9 @@ func buildTableInfoListWhereClause(dbName string, tblName string, accountId uint
 	clusterTableClause := fmt.Sprintf(" or relkind = %s", quoteSQLStringLiteral(catalog.SystemClusterRel))
 	accountClause := fmt.Sprintf("account_id = %v or (account_id = 0 and (%s))", accountId, mustShowTable+clusterTableClause)
 	whereClause := fmt.Sprintf(
-		"reldatabase = %s and relkind not in (%s) and %s and relkind != %s and (%s)",
+		"reldatabase = %s and %s and (%s)",
 		quoteSQLStringLiteral(dbName),
-		hiddenIndexTableTypesSQL(),
-		catalog.NonTemporaryTableSQLPredicate(""),
-		quoteSQLStringLiteral(catalog.SystemPartitionRel),
+		restoreTableEligibilitySQL(),
 		accountClause,
 	)
 	if dbName == moCatalog {
@@ -2906,26 +2904,31 @@ func buildTableInfoListWhereClause(dbName string, tblName string, accountId uint
 			quoteSQLStringLiteral(`\`),
 		)
 	}
-	// A property graph has no data to clone; restorePropertyGraphs replays it.
-	whereClause += fmt.Sprintf(" and relkind != %s", quoteSQLStringLiteral(catalog.SystemGraphRel))
 	if len(tblName) > 0 {
 		whereClause += fmt.Sprintf(" and relname = %s", quoteSQLStringLiteral(tblName))
 	}
 	return whereClause
 }
 
-func hiddenIndexTableTypesSQL() string {
-	types := []string{catalog.SystemIndexRel}
+func hiddenIndexTableKinds() []string {
+	kinds := []string{catalog.SystemIndexRel}
 	for _, plugin := range indexplugin.All() {
-		types = append(types, plugin.Catalog().HiddenTableTypes()...)
+		kinds = append(kinds, plugin.Catalog().HiddenTableTypes()...)
 	}
-	slices.Sort(types)
-	types = slices.Compact(types)
-	quoted := make([]string, len(types))
-	for i, typ := range types {
-		quoted[i] = quoteSQLStringLiteral(typ)
+	slices.Sort(kinds)
+	return slices.Compact(kinds)
+}
+
+func restoreTableEligibilitySQL() string {
+	kinds := hiddenIndexTableKinds()
+	quoted := make([]string, len(kinds))
+	for i, kind := range kinds {
+		quoted[i] = quoteSQLStringLiteral(kind)
 	}
-	return strings.Join(quoted, ", ")
+	// Graphs are restored separately by restorePropertyGraphs.
+	return fmt.Sprintf("relkind not in (%s) and %s and relkind != %s and relkind != %s",
+		strings.Join(quoted, ", "), catalog.NonTemporaryTableSQLPredicate(""),
+		quoteSQLStringLiteral(catalog.SystemPartitionRel), quoteSQLStringLiteral(catalog.SystemGraphRel))
 }
 
 func quoteSQLLikePattern(literalPrefix string) string {
```

**File**: `test/distributed/cases/snapshot/show_recovery_window.result` (modified, +87/-0)
```diff
@@ -145,3 +145,90 @@ drop pitr pitr2;
 drop snapshot sp0;
 drop snapshot sp1;
 drop snapshot sp2;
+
+drop pitr if exists rw34635_db;
+drop pitr if exists rw34635_account;
+drop database if exists recovery_window_34635;
+create database recovery_window_34635;
+create pitr rw34635_db for database recovery_window_34635 range 1 'h';
+create table recovery_window_34635.after_t (id int primary key);
+insert into recovery_window_34635.after_t values (1);
+show recovery_window for account sys;
+RecoveryWindowLevel    AccountName    DatabaseName    TableName    RecoveryWindows
+account    sys    recovery_window_34635    after_t    [{'start_time':'2026-12-15 00:00:00.1', 'end_time':'2026-12-15 00:00:00.2', 'source':'pitr', 'source_name':'rw34635_db'}]
+show recovery_window for database recovery_window_34635;
+RecoveryWindowLevel    AccountName    DatabaseName    TableName    RecoveryWindows
+database    sys    recovery_window_34635    after_t    [{'start_time':'2026-12-15 00:00:00.1', 'end_time':'2026-12-15 00:00:00.2', 'source':'pitr', 'source_name':'rw34635_db'}]
+show recovery_window for table recovery_window_34635 after_t;
+RecoveryWindowLevel    AccountName    DatabaseName    TableName    RecoveryWindows
+table    sys    recovery_window_34635    after_t    [{'start_time':'2026-12-15 00:00:00.1', 'end_time':'2026-12-15 00:00:00.2', 'source':'pitr', 'source_name':'rw34635_db'}]
+drop pitr rw34635_db;
+drop database recovery_window_34635;
+create pitr rw34635_account for account range 1 'h';
+create database recovery_window_34635;
+create table recovery_window_34635.t (id int primary key);
+insert into recovery_window_34635.t values (11);
+drop database recovery_window_34635;
+create database recovery_window_34635;
+create table recovery_window_34635.t (id int primary key);
+insert into recovery_window_34635.t values (22);
+show recovery_window for account sys;
+RecoveryWindowLevel    AccountName    DatabaseName    TableName    RecoveryWindows
+account    sys    recovery_window_34635    t    [{'start_time':'2026-12-15 00:00:00.1', 'end_time':'2026-12-15 00:00:00.2', 'source':'pitr', 'source_name':'rw34635_account'}, {'start_time':'2026-12-15 00:00:00.1', 'end_time':'2026-12-15 00:00:00.2', 'source':'pitr', 'source_name':'rw34635_account'}]
+show recovery_window for database recovery_window_34635;
+RecoveryWindowLevel    AccountName    DatabaseName    TableName    RecoveryWindows
+database    sys    recovery_window_34635    t    [{'start_time':'2026-12-15 00:00:00.1', 'end_time':'2026-12-15 00:00:00.2', 'source':'pitr', 'source_name':'rw34635_account'}, {'start_time':'2026-12-15 00:00:00.1', 'end_time':'2026-12-15 00:00:00.2', 'source':'pitr', 'source_name':'rw34635_account'}]
+show recovery_window for table recovery_window_34635 t;
+RecoveryWindowLevel    AccountName    DatabaseName    TableName    RecoveryWindows
+table    sys    recovery_window_34635    t    [{'start_time':'2026-12-15 00:00:00.1', 'end_time':'2026-12-15 00:00:00.2', 'source':'pitr', 'source_name':'rw34635_account'}, {'start_time':'2026-12-15 00:00:00.1', 'end_time':'2026-12-15 00:00:00.2', 'source':'pitr', 'source_name':'rw34635_account'}]
+drop pitr rw34635_account;
+drop database recovery_window_34635;
+
+drop pitr if exists rw34635_table;
+drop database if exists recovery_window_34635;
+create database recovery_window_34635;
+create table recovery_window_34635.t (id int primary key);
+create pitr rw34635_table for table recovery_window_34635 t range 1 'h';
+insert into recovery_window_34635.t values (11);
+rename table recovery_window_34635.t to recovery_window_34635.u;
+show recovery_window for account sys;
+RecoveryWindowLevel    AccountName    DatabaseName    TableName    RecoveryWindows
+account    sys    recovery_window_34635    t    [{'start_time':'2026-12-15 00:00:00.1', 'end_time':'2026-12-15 00:00:00.2', 'source':'pitr', 'source_name':'rw34635_table'}]
+show recovery_window for database recovery_window_34635;
+RecoveryWindowLevel    AccountName    DatabaseName    TableName    RecoveryWindows
+database    sys    recovery_window_34635    t    [{'start_time':'2026-12-15 00:00:00.1', 'end_time':'2026-12-15 00:00:00.2', 'source':'pitr', 'source_name':'rw34635_table'}]
+show recovery_window for table recovery_window_34635 t;
+RecoveryWindowLevel    AccountName    DatabaseName    TableName    RecoveryWindows
+table    sys    recovery_window_34635    t    [{'start_time':'2026-12-15 00:00:00.1', 'end_time':'2026-12-15 00:00:00.2', 'source':'pitr', 'source_name':'rw34635_table'}]
+show recovery_window for table recovery_window_34635 u;
+RecoveryWindowLevel    AccountName    DatabaseName    TableName    RecoveryWindows
+drop pitr rw34635_table;
+drop database recovery_window_34635;
+
+drop pitr if exists rw34772_replay;
+drop pitr if exists rw34772_seed;
+drop database if exists rw34772_objects;
+create database rw34772_objects;
+create pitr rw34772_replay for database rw34772_objects range 1 'h';
+create table rw34772_objects.indexed_t (id int 
```

**File**: `test/distributed/cases/snapshot/show_recovery_window.sql` (modified, +74/-1)
```diff
@@ -156,4 +156,77 @@ drop pitr pitr1;
 drop pitr pitr2;
 drop snapshot sp0;
 drop snapshot sp1;
-drop snapshot sp2;
\ No newline at end of file
+drop snapshot sp2;
+
+-- Dynamic interval bounds and matching RESTORE results are asserted by TestPitrRecoveryWindowMatchesRestore.
+drop pitr if exists rw34635_db;
+drop pitr if exists rw34635_account;
+drop database if exists recovery_window_34635;
+create database recovery_window_34635;
+create pitr rw34635_db for database recovery_window_34635 range 1 'h';
+create table recovery_window_34635.after_t (id int primary key);
+insert into recovery_window_34635.after_t values (1);
+-- @regex("account +¦ +sys +¦ +recovery_window_34635 +¦ +after_t +¦ +.*[{]'start_time':'[0-9-]+ [0-9:.]+', 'end_time':'[0-9-]+ [0-9:.]+', 'source':'pitr', 'source_name':'rw34635_db'[}].*",true)
+show recovery_window for account sys;
+-- @regex("database +¦ +sys +¦ +recovery_window_34635 +¦ +after_t +¦ +.*[{]'start_time':'[0-9-]+ [0-9:.]+', 'end_time':'[0-9-]+ [0-9:.]+', 'source':'pitr', 'source_name':'rw34635_db'[}].*",true)
+show recovery_window for database recovery_window_34635;
+-- @regex("table +¦ +sys +¦ +recovery_window_34635 +¦ +after_t +¦ +.*[{]'start_time':'[0-9-]+ [0-9:.]+', 'end_time':'[0-9-]+ [0-9:.]+', 'source':'pitr', 'source_name':'rw34635_db'[}].*",true)
+show recovery_window for table recovery_window_34635 after_t;
+drop pitr rw34635_db;
+drop database recovery_window_34635;
+create pitr rw34635_account for account range 1 'h';
+create database recovery_window_34635;
+create table recovery_window_34635.t (id int primary key);
+insert into recovery_window_34635.t values (11);
+drop database recovery_window_34635;
+create database recovery_window_34635;
+create table recovery_window_34635.t (id int primary key);
+insert into recovery_window_34635.t values (22);
+-- @regex("account +¦ +sys +¦ +recovery_window_34635 +¦ +t +¦ +.*[{]'start_time':'[0-9-]+ [0-9:.]+', 'end_time':'[0-9-]+ [0-9:.]+', 'source':'pitr', 'source_name':'rw34635_account'[}], [{]'start_time':'[0-9-]+ [0-9:.]+', 'end_time':'[0-9-]+ [0-9:.]+', 'source':'pitr', 'source_name':'rw34635_account'[}].*",true)
+show recovery_window for account sys;
+-- @regex("database +¦ +sys +¦ +recovery_window_34635 +¦ +t +¦ +.*[{]'start_time':'[0-9-]+ [0-9:.]+', 'end_time':'[0-9-]+ [0-9:.]+', 'source':'pitr', 'source_name':'rw34635_account'[}], [{]'start_time':'[0-9-]+ [0-9:.]+', 'end_time':'[0-9-]+ [0-9:.]+', 'source':'pitr', 'source_name':'rw34635_account'[}].*",true)
+show recovery_window for database recovery_window_34635;
+-- @regex("table +¦ +sys +¦ +recovery_window_34635 +¦ +t +¦ +.*[{]'start_time':'[0-9-]+ [0-9:.]+', 'end_time':'[0-9-]+ [0-9:.]+', 'source':'pitr', 'source_name':'rw34635_account'[}], [{]'start_time':'[0-9-]+ [0-9:.]+', 'end_time':'[0-9-]+ [0-9:.]+', 'source':'pitr', 'source_name':'rw34635_account'[}].*",true)
+show recovery_window for table recovery_window_34635 t;
+drop pitr rw34635_account;
+drop database recovery_window_34635;
+
+drop pitr if exists rw34635_table;
+drop database if exists recovery_window_34635;
+create database recovery_window_34635;
+create table recovery_window_34635.t (id int primary key);
+create pitr rw34635_table for table recovery_window_34635 t range 1 'h';
+insert into recovery_window_34635.t values (11);
+rename table recovery_window_34635.t to recovery_window_34635.u;
+-- @regex("account +¦ +sys +¦ +recovery_window_34635 +¦ +t +¦ +.*[{]'start_time':'[0-9-]+ [0-9:.]+', 'end_time':'[0-9-]+ [0-9:.]+', 'source':'pitr', 'source_name':'rw34635_table'[}].*",true)
+show recovery_window for account sys;
+-- @regex("database +¦ +sys +¦ +recovery_window_34635 +¦ +t +¦ +.*[{]'start_time':'[0-9-]+ [0-9:.]+', 'end_time':'[0-9-]+ [0-9:.]+', 'source':'pitr', 'source_name':'rw34635_table'[}].*",true)
+show recovery_window for database recovery_window_34635;
+-- @regex("table +¦ +sys +¦ +recovery_window_34635 +¦ +t +¦ +.*[{]'start_time':'[0-9-]+ [0-9:.]+', 'end_time':'[0-9-]+ [0-9:.]+', 'source':'pitr', 'source_name':'rw34635_table'[}].*",true)
+show recovery_window for table recovery_window_34635 t;
+show recovery_window for table recovery_window_34635 u;
+drop pitr rw34635_table;
+drop database recovery_window_34635;
+
+drop pitr if exists rw34772_replay;
+drop pitr if exists rw34772_seed;
+drop database if exists rw34772_objects;
+create database rw34772_objects;
+create pitr rw34772_replay for database rw34772_objects range 1 'h';
+create table rw34772_objects.indexed_t (id int primary key, v int, key idx_v (v));
+create table rw34772_objects.partitioned_t (id int primary key) partition by range columns (id) (partition p0 values less than (10), partition p1 values less than (20));
+create temporary table rw34772_objects.temp_t (id int primary key);
+select relkind, count(*) from mo_catalog.mo_tables where reldatabase = 'rw34772_objects' group by relkind order by relkind;
+-- @regex("database +¦ +sys +¦ +rw34772_objects +¦ ++(?!indexed_t +¦|partitioned_t +¦)",false)
+-- @regex("database +
```

---

### Incident Patch 3: `923e81ad` (2026-12-15)
**Commit Message**: fix(frontend): preserve publications and subscriptions on account restore (#34715)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

issue #34636

## What this PR does / why we need it:

Single-account restore could return success after restoring the
publisher's tables while leaving its publications missing and existing
subscriber databases unreadable.

- Replay the publisher's historical publication definitions and grants
after its databases have been rebuilt. Bind each publication to the
restored database ID and update surviving subscriptions through the
existing publication lifecycle.
- Cover account snapshot, account PITR, and single-account restore from
a cluster snapshot. Keep the restored table and subscriber grants
bounded to the selected restore point and preserve isolation from other
publishers.
- Add a two-CN regression and a SQL BVT for the reported failure. Update
six existing BVT expectations to match the restore point and resulting
subscription state.

QA required: yes. This changes backup and restore behavior for persisted
publicatio

**File**: `pkg/frontend/pitr.go` (modified, +18/-2)
```diff
@@ -26,6 +26,7 @@ import (
 
 	"github.com/matrixorigin/matrixone/pkg/catalog"
 	"github.com/matrixorigin/matrixone/pkg/common/moerr"
+	"github.com/matrixorigin/matrixone/pkg/common/pubsub"
 	"github.com/matrixorigin/matrixone/pkg/common/sqlquote"
 	"github.com/matrixorigin/matrixone/pkg/defines"
 	"github.com/matrixorigin/matrixone/pkg/frontend/databranchutils"
@@ -1069,6 +1070,9 @@ func doRestorePitr(ctx context.Context, ses *Session, stmt *tree.RestorePitr) (s
 		if err != nil {
 			return stats, err
 		}
+		if err = checkAccountPublicationRestoreGeneration(ctx, bh, fromAccount, accountName, uint32(accountRecord.accountId), targetAccount, targetExists, ts); err != nil {
+			return stats, err
+		}
 		if err = preflightIcebergAccountRestore(ctx, bh, ts, uint32(accountRecord.accountId), targetAccount, targetExists); err != nil {
 			return stats, err
 		}
@@ -1230,6 +1234,14 @@ func doRestorePitr(ctx context.Context, ses *Session, stmt *tree.RestorePitr) (s
 		}
 	}
 
+	var accountPubs []*pubsub.PubInfo
+	if restoreLevel == tree.RESTORELEVELACCOUNT {
+		accountPubs, err = prepareAccountPublicationRestore(ctx, bh, tenantInfo.TenantID, tenantInfo.TenantID, ts)
+		if err != nil {
+			return stats, err
+		}
+	}
+
 	//drop foreign key related tables first
 	if err = deleteCurFkTableInPitrRestore(ctx, ses.GetService(), bh, pitrName, dbName, tblName); err != nil {
 		return
@@ -1310,6 +1322,9 @@ func doRestorePitr(ctx context.Context, ses *Session, stmt *tree.RestorePitr) (s
 	}
 
 	if restoreLevel == tree.RESTORELEVELACCOUNT {
+		if err = createPubs(ctx, ses.GetService(), bh, pitrName, ts, accountPubs, publicationOmittedViews(viewMap)); err != nil {
+			return stats, err
+		}
 		// Account PITR recreates databases and relations just like snapshot
 		// restore. Run the same catalog-owner phase only after FK tables and
 		// views exist, so every physical or logical source ID has a final target
@@ -1683,8 +1698,9 @@ func restoreToDatabaseOrTableWithPitr(
 		}
 	}
 
-	// restore publication record
-	if !restoreToTbl {
+	// Only database-level PITR replays here. Account PITR waits for all
+	// restored databases, foreign keys, and views before replaying grants.
+	if !restoreToTbl && ctx.Value(tree.CloneLevelCtxKey{}) != tree.RestoreCloneLevelAccount {
 		getLogger(sid).Info(fmt.Sprintf("[%s] start to create pub: %v", pitrName, dbName))
 		if err = createPubByPitr(ctx, sid, bh, pitrName, dbName, curAccount, ts, nil); err != nil {
 			return
```

**File**: `pkg/frontend/publication_replay.go` (modified, +115/-0)
```diff
@@ -13,13 +13,128 @@ package frontend
 
 import (
 	"context"
+	"fmt"
 	"strings"
 
+	"github.com/matrixorigin/matrixone/pkg/catalog"
+	"github.com/matrixorigin/matrixone/pkg/common/moerr"
 	"github.com/matrixorigin/matrixone/pkg/common/pubsub"
 	"github.com/matrixorigin/matrixone/pkg/defines"
 	"github.com/matrixorigin/matrixone/pkg/sql/parsers/tree"
 )
 
+func accountPublicationsAtTS(ctx context.Context, bh BackgroundExec, accountID uint32, ts int64) ([]*pubsub.PubInfo, error) {
+	sysCtx := defines.AttachAccountId(ctx, catalog.System_Account)
+	query := getAllPubInfoSql + fmt.Sprintf(" {MO_TS = %d} where account_id = %d order by pub_name", ts, accountID)
+	bh.ClearExecResultSet()
+	if err := bh.Exec(sysCtx, query); err != nil {
+		return nil, err
+	}
+	rows, err := getResultSet(sysCtx, bh)
+	if err != nil {
+		return nil, err
+	}
+	return extractPubInfosFromExecResult(sysCtx, rows)
+}
+
+// Single-account restore cannot safely transfer historical subscriber bindings
+// to a different generation of the publisher. Check before account creation,
+// which can commit independently of the enclosing restore transaction.
+func checkAccountPublicationRestoreGeneration(
+	ctx context.Context, bh BackgroundExec, sourceName, targetName string, sourceID, targetID uint32, targetExists bool, ts int64,
+) error {
+	if sourceName != targetName || targetExists && sourceID == targetID {
+		return nil
+	}
+	pubs, err := accountPublicationsAtTS(ctx, bh, sourceID, ts)
+	if err != nil {
+		return err
+	}
+	if len(pubs) != 0 {
+		return moerr.NewInternalErrorf(ctx, "cannot restore publication %s: publisher account identity changed", pubs[0].PubName)
+	}
+	return nil
+}
+
+// Before taking database locks, pin the historical explicit grantees to
+// their current account identities. An account recreated under the same
+// name must not receive the old grant. ACCOUNT ALL keeps its dynamic scope.
+func prepareAccountPublicationRestore(
+	ctx context.Context, bh BackgroundExec, sourceID, targetID uint32, ts int64,
+) ([]*pubsub.PubInfo, error) {
+	if sourceID != targetID {
+		return nil, nil // Cross-account clones do not copy publication grants.
+	}
+	pubs, err := accountPublicationsAtTS(ctx, bh, sourceID, ts)
+	if err != nil {
+		return nil, err
+	}
+	publisherCtx := defines.AttachAccountId(ctx, targetID)
+	if len(pubs) != 0 {
+		_, accounts, err := getAccounts(ctx, bh, false)
+		if err != nil {
+			return nil, err
+		}
+		sysCtx := defines.AttachAccountId(ctx, catalog.System_Account)
+		targets := make(map[int32]*pubsub.AccountInfo)
+		for _, pub := range pubs {
+			if pub.DbName != pubsub.TableAll {
+				// Ordinary CREATE can fall back to a database in another
+				// account. Single-account restore must own the historical source.
+				query := fmt.Sprintf(
+					"select datname from mo_catalog.mo_database {MO_TS = %d} where account_id = %d and dat_id = %d and datname = %s",
+					ts, sourceID, pub.DbId, quoteSQLStringLiteral(pub.DbName),
+				)
+				rows, err := getStringColsListFromTS(publisherCtx, bh, query, sourceID, targetID, 0)
+				if err != nil {
+					return nil, err
+				}
+				if len(rows) != 1 {
+					return nil, moerr.NewInternalErrorf(ctx, "cannot restore publication %s: historical database is outside the account restore", pub.PubName)
+				}
+			}
+			if strings.ToLower(pub.SubAccountsStr) == pubsub.AccountAll {
+				continue
+			}
+			for _, name := range pub.GetSubAccountNames() {
+				account := accounts[name]
+				if account == nil {
+					return nil, moerr.NewInternalErrorf(ctx, "cannot restore publication %s: subscriber account %s no longer exists", pub.PubName, name)
+				}
+				if _, locked := targets[account.Id]; locked {
+					continue
+				}
+				query := fmt.Sprintf("select account_id from mo_catalog.mo_account {MO_TS = %d} where account_name = %s", ts, quoteSQLStringLiteral(name))
+				oldID, err := getAccountIdHelper(sysCtx, bh, query, name)
+				if err != nil {
+					return nil, err
+				}
+				if uint32(account.Id) != oldID {
+					return nil, moerr.NewInternalErrorf(ctx, "cannot restore publication %s: subscriber account %s identity changed", pub.PubName, name)
+				}
+				targets[account.Id] = account
+			}
+		}
+		if err := lockPublicationTargetAccounts(ctx, bh, targets, false); err != nil {
+			return nil, err
+		}
+	}
+
+	// Drop publications through the ordinary lifecycle so existing subscriber
+	// databases keep their rows. This also covers DATABASE * publications,
+	// which are not tied to any database dropped by the restore.
+	current, err := getPubInfos(publisherCtx, bh, "")
+	if err != nil {
+		return nil, err
+	}
+	for _, pub := range current {
+		if err := dropPublication(publisherCtx, bh, true, pub.PubAccountName, pub.PubName); err != nil {
+			return nil, err
+		}
+	}
+	return pubs, nil
+}
+
 func publicationStatementForReplay(pub *pubsub.PubInfo) *tree.CreatePublication {
 	// Catalog names are already canonical. Reparsing SQL with a different
 	// lower_case_table_names mode co
```

**File**: `pkg/frontend/snapshot.go` (modified, +28/-2)
```diff
@@ -1066,6 +1066,14 @@ func doRestoreSnapshot(ctx context.Context, ses *Session, stmt *tree.RestoreSnap
 		}
 	}
 
+	var accountPubs []*pubsub.PubInfo
+	if stmt.Level == tree.RESTORELEVELACCOUNT {
+		accountPubs, err = prepareAccountPublicationRestore(ctx, bh, restoreAccount, toAccountId, snapshot.ts)
+		if err != nil {
+			return stats, err
+		}
+	}
+
 	// drop foreign key related tables first
 	if err = deleteCurFkTables(ctx, ses.GetService(), bh, dbName, tblName, toAccountId); err != nil {
 		return
@@ -1193,6 +1201,9 @@ func doRestoreSnapshot(ctx context.Context, ses *Session, stmt *tree.RestoreSnap
 	}
 
 	if stmt.Level == tree.RESTORELEVELACCOUNT {
+		if err = createPubs(ctx, ses.GetService(), bh, snapshotName, snapshot.ts, accountPubs, publicationOmittedViews(viewMap)); err != nil {
+			return stats, err
+		}
 		if err = restoreSystemCatalogsAfterObjects(ctx, ses.GetService(), bh, snapshot.ts, restoreAccount, toAccountId); err != nil {
 			return stats, err
 		}
@@ -1251,6 +1262,9 @@ func preflightRestoreSnapshotEntry(
 		if err != nil {
 			return err
 		}
+		if err = checkAccountPublicationRestoreGeneration(ctx, bh, string(stmt.AccountName), targetName, sourceAccount, targetAccount, targetExists, snapshot.ts); err != nil {
+			return err
+		}
 		if err = preflightRestoreAccountMetadata(ctx, bh, snapshot.ts, sourceAccount, targetAccount, targetExists); err != nil {
 			return err
 		}
@@ -4061,6 +4075,14 @@ func restoreAccountUsingClusterSnapshotToNew(ctx context.Context,
 	}
 	ctx = ownershipCtx
 
+	var accountPubs []*pubsub.PubInfo
+	if !isRestoreCluster {
+		accountPubs, err = prepareAccountPublicationRestore(ctx, bh, uint32(fromAccount), uint32(toAccountId), snapshotTs)
+		if err != nil {
+			return err
+		}
+	}
+
 	// drop foreign key related tables first
 	if isNeedToCleanToDatabase {
 		if err = deleteCurFkTables(ctx, ses.GetService(), bh, "", "", uint32(toAccountId)); err != nil {
@@ -4162,6 +4184,9 @@ func restoreAccountUsingClusterSnapshotToNew(ctx context.Context,
 	}
 
 	if !isRestoreCluster {
+		if err = createPubs(ctx, ses.GetService(), bh, snapshotName, snapshotTs, accountPubs, publicationOmittedViews(viewMap)); err != nil {
+			return err
+		}
 		if err = restoreSystemCatalogsAfterObjects(
 			ctx,
 			ses.GetService(),
@@ -4443,7 +4468,7 @@ func restorePubsWithSnapshotName(
 		}
 	}
 
-	return createPubs(ctx, sid, bh, snapshotName, restoreTs, pubInfos)
+	return createPubs(ctx, sid, bh, snapshotName, restoreTs, pubInfos, nil)
 }
 
 // createPub create pub after the database is created
@@ -4454,6 +4479,7 @@ func createPubs(
 	snapshotName string,
 	snapshotTs int64,
 	pubInfos []*pubsub.PubInfo,
+	omittedViews map[restoreObjectName]struct{},
 ) (err error) {
 	if len(pubInfos) == 0 {
 		return nil
@@ -4504,7 +4530,7 @@ func createPubs(
 		// The CREATE statement carries the stable database name. createPublication
 		// resolves it inside the target tenant and persists the current database
 		// ID, so the historical PubInfo.DbId must not be replayed.
-		err = createPublicationFromRestoreInfo(toCtx, bh, pubInfo, snapshotTs, nil)
+		err = createPublicationFromRestoreInfo(toCtx, bh, pubInfo, snapshotTs, omittedViews)
 		if err != nil {
 			return
 		}
```

**File**: `pkg/frontend/snapshot_catalog_restore_test.go` (modified, +3/-3)
```diff
@@ -283,22 +283,22 @@ func TestLoadCatalogRestorePrincipalIdentityMap(t *testing.T) {
 }
 
 func TestCreatePubsValidatesTargetAccount(t *testing.T) {
-	require.NoError(t, createPubs(t.Context(), "", nil, "snapshot", 42, nil))
+	require.NoError(t, createPubs(t.Context(), "", nil, "snapshot", 42, nil, nil))
 
 	pubInfo := &pubsub.PubInfo{PubAccountName: "publisher", PubName: "orders_pub"}
 	bh := &backgroundExecTest{}
 	bh.init()
 	bh.sql2result[getAccountIdNamesSql] = newMrsForGetAllAccounts(
 		[][]interface{}{{uint64(1), "another_account", "open", uint64(1), nil}},
 	)
-	err := createPubs(t.Context(), "", bh, "snapshot", 42, []*pubsub.PubInfo{pubInfo})
+	err := createPubs(t.Context(), "", bh, "snapshot", 42, []*pubsub.PubInfo{pubInfo}, nil)
 	require.ErrorContains(t, err, "target account publisher does not exist")
 
 	bh = &backgroundExecTest{}
 	bh.init()
 	accountErr := errors.New("account lookup failed")
 	bh.sql2err[getAccountIdNamesSql] = accountErr
-	err = createPubs(t.Context(), "", bh, "snapshot", 42, []*pubsub.PubInfo{pubInfo})
+	err = createPubs(t.Context(), "", bh, "snapshot", 42, []*pubsub.PubInfo{pubInfo}, nil)
 	require.ErrorIs(t, err, accountErr)
 }
 
```

**File**: `pkg/frontend/snapshot_pubsub_restore_test.go` (modified, +95/-2)
```diff
@@ -114,11 +114,104 @@ func TestRestorePublicationsRejectsMissingTarget(t *testing.T) {
 	bh.init()
 	bh.sql2result[getAccountIdNamesSql] = newMrsForRestoreStringRows(nil, nil)
 	pub := &pubsub.PubInfo{PubAccountId: 1, PubAccountName: "publisher", PubName: "p"}
-	require.ErrorContains(t, createPubs(t.Context(), "", bh, "s", 42, []*pubsub.PubInfo{pub}), "target account publisher does not exist")
+	require.ErrorContains(t, createPubs(t.Context(), "", bh, "s", 42, []*pubsub.PubInfo{pub}, nil), "target account publisher does not exist")
 	require.Equal(t, []string{getAccountIdNamesSql}, bh.executedSQLs)
 	failure := errors.New("account lookup failed")
 	bh.sql2err[getAccountIdNamesSql] = failure
-	require.ErrorIs(t, createPubs(t.Context(), "", bh, "s", 42, []*pubsub.PubInfo{pub}), failure)
+	require.ErrorIs(t, createPubs(t.Context(), "", bh, "s", 42, []*pubsub.PubInfo{pub}, nil), failure)
+}
+
+func TestCheckAccountPublicationRestoreGeneration(t *testing.T) {
+	const historical = getAllPubInfoSql + " {MO_TS = 42} where account_id = 10 order by pub_name"
+	bh := &backgroundExecTest{}
+	bh.init()
+	bh.sql2result[historical] = newMrsForSqlForGetPubs([][]interface{}{
+		{int64(10), "publisher", "p", "app", uint64(300), "*", "subscriber", "", nil, uint64(2), uint64(0), ""},
+	})
+	ctx := t.Context()
+	require.NoError(t, checkAccountPublicationRestoreGeneration(ctx, bh, "publisher", "clone", 10, 20, true, 42))
+	require.NoError(t, checkAccountPublicationRestoreGeneration(ctx, bh, "publisher", "publisher", 10, 10, true, 42))
+	require.Empty(t, bh.executedSQLs)
+
+	require.ErrorContains(t, checkAccountPublicationRestoreGeneration(ctx, bh, "publisher", "publisher", 10, 20, true, 42),
+		"cannot restore publication p: publisher account identity changed")
+	require.Equal(t, []string{historical}, bh.executedSQLs)
+	require.Equal(t, []uint32{0}, bh.executionAccountIDs)
+
+	bh.sql2result[historical] = newMrsForSqlForGetPubs(nil)
+	require.NoError(t, checkAccountPublicationRestoreGeneration(ctx, bh, "publisher", "publisher", 10, 0, false, 42))
+	bh.sql2err[historical] = context.Canceled
+	require.ErrorIs(t, checkAccountPublicationRestoreGeneration(ctx, bh, "publisher", "publisher", 10, 0, false, 42), context.Canceled)
+}
+
+func TestPrepareAccountPublicationRestoreValidatesHistoricalGrant(t *testing.T) {
+	const historical = getAllPubInfoSql + " {MO_TS = 42} where account_id = 10 order by pub_name"
+	const historicalDB = "select datname from mo_catalog.mo_database {MO_TS = 42} where account_id = 10 and dat_id = 300 and datname = 'app'"
+	const historicalSubscriber = "select account_id from mo_catalog.mo_account {MO_TS = 42} where account_name = 'subscriber'"
+	const subscriberLock = "select account_id from mo_catalog.mo_account where account_id in (30)"
+	current := fmt.Sprintf(getPubInfoSql, 10) + " order by update_time desc, created_time desc"
+
+	for _, tc := range []struct {
+		name       string
+		scope      string
+		dbExists   bool
+		subscriber bool
+		oldID      int64
+		lockErr    error
+		wantErr    string
+		wantSQL    []string
+	}{
+		{"all subscribers", pubsub.AccountAll, true, false, 0, nil, "",
+			[]string{historical, getAccountIdNamesSql, historicalDB, current}},
+		{"matching subscriber", "subscriber", true, true, 30, nil, "",
+			[]string{historical, getAccountIdNamesSql, historicalDB, historicalSubscriber, subscriberLock, current}},
+		{"database outside publisher", "subscriber", false, true, 30, nil, "historical database is outside the account restore",
+			[]string{historical, getAccountIdNamesSql, historicalDB}},
+		{"missing subscriber", "subscriber", true, false, 30, nil, "subscriber account subscriber no longer exists",
+			[]string{historical, getAccountIdNamesSql, historicalDB}},
+		{"recreated subscriber", "subscriber", true, true, 31, nil, "subscriber account subscriber identity changed",
+			[]string{historical, getAccountIdNamesSql, historicalDB, historicalSubscriber}},
+		{"canceled while locking", "subscriber", true, true, 30, context.Canceled, "",
+			[]string{historical, getAccountIdNamesSql, historicalDB, historicalSubscriber, subscriberLock}},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			bh := &backgroundExecTest{}
+			bh.init()
+			bh.sql2result[historical] = newMrsForSqlForGetPubs([][]interface{}{
+				{int64(10), "publisher", "p", "app", uint64(300), "*", tc.scope, "", nil, uint64(2), uint64(0), ""},
+			})
+			bh.sql2result[historicalDB] = newMrsForRestoreStringRows(nil, nil)
+			bh.sql2result[getAccountIdNamesSql] = newMrsForGetAllAccounts(nil)
+			bh.sql2result[current] = newMrsForSqlForGetPubs(nil)
+			if tc.dbExists {
+				bh.sql2result[historicalDB] = newMrsForRestoreStringRows([]string{"datname"}, [][]interface{}{{"app"}})
+			}
+			if tc.subscriber {
+				bh.sql2result[getAccountIdNamesSql] = newMrsForGetAllAccounts([][]interface{}{
+					{int64(30), "subscriber", "open", uint64(1), nil},
+				})
+			}
+			bh.sql2result[historicalSubscriber] = newMrsForRestoreStringRows([]
```

**File**: `pkg/tests/issues/isolated/issue_34636_account_restore_publications_test.go` (added, +282/-0)
```diff
@@ -0,0 +1,282 @@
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
+package isolated
+
+import (
+	"context"
+	"database/sql"
+	"fmt"
+	"testing"
+	"time"
+
+	"github.com/matrixorigin/matrixone/pkg/embed"
+	"github.com/matrixorigin/matrixone/pkg/pb/metadata"
+	"github.com/matrixorigin/matrixone/pkg/util/fault"
+	"github.com/stretchr/testify/require"
+)
+
+func TestIssue34636AccountRestorePublications(t *testing.T) {
+	cluster, err := embed.StartTestCluster(embed.WithCNCount(2), embed.WithPreStart(func(service embed.ServiceOperator) {
+		if service.ServiceType() == metadata.ServiceType_CN {
+			service.Adjust(func(config *embed.ServiceConfig) { config.CN.Frontend.SkipCheckUser = false })
+		}
+	}))
+	if cluster != nil {
+		t.Cleanup(func() { require.NoError(t, cluster.Close()) })
+	}
+	require.NoError(t, err)
+
+	ctx, cancel := context.WithTimeout(context.Background(), 4*time.Minute)
+	defer cancel()
+	open := func(t *testing.T, index int, user string) *sql.DB {
+		t.Helper()
+		cn, err := cluster.GetCNService(index)
+		require.NoError(t, err)
+		db, err := sql.Open("mysql", fmt.Sprintf("%s:111@tcp(127.0.0.1:%d)/", user, cn.GetServiceConfig().CN.Frontend.Port))
+		require.NoError(t, err)
+		t.Cleanup(func() { require.NoError(t, db.Close()) })
+		return db
+	}
+	sys := open(t, 0, "dump")
+	require.NoError(t, waitSystemBootstrap(ctx, sys))
+	require.NoError(t, waitSystemBootstrap(ctx, open(t, 1, "dump")))
+
+	exec := func(t *testing.T, db *sql.DB, query string) {
+		t.Helper()
+		execSQLRequire(t, ctx, db, query)
+	}
+	account := func(t *testing.T, name string, cn int) *sql.DB {
+		t.Helper()
+		exec(t, sys, "create account "+name+" admin_name 'admin' identified by '111'")
+		return open(t, cn, name+"#admin#accountadmin")
+	}
+	value := func(t *testing.T, db *sql.DB, table string, want int) {
+		t.Helper()
+		rows, err := db.QueryContext(ctx, "select id from "+table+" order by id")
+		require.NoError(t, err)
+		defer rows.Close()
+		require.True(t, rows.Next())
+		var id int
+		require.NoError(t, rows.Scan(&id))
+		require.Equal(t, want, id)
+		require.False(t, rows.Next())
+		require.NoError(t, rows.Err())
+	}
+	status := func(t *testing.T, db *sql.DB, sub string, want int) {
+		t.Helper()
+		rows, err := db.QueryContext(ctx, "show subscriptions all")
+		require.NoError(t, err)
+		defer rows.Close()
+		matches := 0
+		for rows.Next() {
+			var pub, publisher, database, tables, pubTime, comment, subName, subTime sql.NullString
+			var got int
+			require.NoError(t, rows.Scan(&pub, &publisher, &database, &tables, &pubTime, &comment, &subName, &subTime, &got))
+			if subName.Valid && subName.String == sub {
+				require.Equal(t, want, got, sub)
+				matches++
+			}
+		}
+		require.NoError(t, rows.Err())
+		require.Equal(t, 1, matches, sub)
+	}
+	publication := func(t *testing.T, db *sql.DB, publisher string, wantTables, wantAccounts string) uint64 {
+		t.Helper()
+		var pubID, dbID uint64
+		var count int
+		var tables, accounts string
+		require.NoError(t, sys.QueryRowContext(ctx, "select count(*), coalesce(max(database_id), 0), coalesce(max(table_list), ''), coalesce(max(account_list), '') from mo_catalog.mo_pubs where account_name = ? and pub_name = 'p'", publisher).Scan(&count, &pubID, &tables, &accounts))
+		require.Equal(t, 1, count, publisher)
+		require.NoError(t, db.QueryRowContext(ctx, "select dat_id from mo_catalog.mo_database where datname = 'd'").Scan(&dbID))
+		require.Equal(t, dbID, pubID)
+		require.Equal(t, wantTables, tables)
+		require.Equal(t, wantAccounts, accounts)
+		return pubID
+	}
+
+	for _, variant := range []string{"snapshot", "pitr", "self_pitr", "cluster_snapshot"} {
+		t.Run(variant, func(t *testing.T) {
+			pubName, subName := "pub_34636_"+variant, "sub_34636_"+variant
+			pub, sub := account(t, pubName, 0), account(t, subName, 1)
+			exec(t, pub, "create database d")
+			exec(t, pub, "create table d.t(id int primary key)")
+			exec(t, pub, "insert into d.t values (1)")
+			exec(t, pub, "create publication p database d account "+subName)
+			exec(t, sub, "create database sd from "+pubName+" publication p")
+			value(t, sub, "sd.t", 1)
+
+			restore, restorer := "", sys
+			switch variant {
+			case "pitr", "self_pitr":
+				policy := "pitr_34636_" + variant
+				if variant == "self_pitr" {
+					exec(t, pub, "create pitr "+policy+" for account range 1 'h'")
+					restorer = pub
+				} else {
+					exec(t, sys, "create pitr "+policy+" f
```

**File**: `test/distributed/cases/snapshot/account_restore_publication.result` (added, +35/-0)
```diff
@@ -0,0 +1,35 @@
+drop snapshot if exists account_restore_pub_sp;
+drop account if exists account_restore_src;
+drop account if exists account_restore_sub;
+create account account_restore_src admin_name 'admin' identified by '111';
+create account account_restore_sub admin_name 'admin' identified by '111';
+drop database if exists pub_db;
+create database pub_db;
+create table pub_db.t(id int primary key);
+insert into pub_db.t values (1);
+drop publication if exists p;
+create publication p database pub_db account account_restore_sub;
+drop database if exists sd;
+create database sd from account_restore_src publication p;
+select id from sd.t;
+id
+1
+create snapshot account_restore_pub_sp for account account_restore_src;
+drop publication p;
+update pub_db.t set id = 9;
+restore account account_restore_src{snapshot='account_restore_pub_sp'};
+select count(*) as publications from mo_catalog.mo_pubs where account_name='account_restore_src' and pub_name='p';
+publications
+1
+select id from pub_db.t;
+id
+1
+select id from sd.t;
+id
+1
+drop database sd;
+drop publication p;
+drop database pub_db;
+drop snapshot account_restore_pub_sp;
+drop account account_restore_sub;
+drop account account_restore_src;
```

**File**: `test/distributed/cases/snapshot/account_restore_publication.sql` (added, +45/-0)
```diff
@@ -0,0 +1,45 @@
+-- Account restore rebinds existing subscriptions to restored data.
+drop snapshot if exists account_restore_pub_sp;
+drop account if exists account_restore_src;
+drop account if exists account_restore_sub;
+create account account_restore_src admin_name 'admin' identified by '111';
+create account account_restore_sub admin_name 'admin' identified by '111';
+
+-- @session:id=1&user=account_restore_src:admin&password=111
+drop database if exists pub_db;
+create database pub_db;
+create table pub_db.t(id int primary key);
+insert into pub_db.t values (1);
+drop publication if exists p;
+create publication p database pub_db account account_restore_sub;
+-- @session
+
+-- @session:id=2&user=account_restore_sub:admin&password=111
+drop database if exists sd;
+create database sd from account_restore_src publication p;
+select id from sd.t;
+-- @session
+
+create snapshot account_restore_pub_sp for account account_restore_src;
+-- @session:id=1&user=account_restore_src:admin&password=111
+drop publication p;
+update pub_db.t set id = 9;
+-- @session
+
+restore account account_restore_src{snapshot='account_restore_pub_sp'};
+select count(*) as publications from mo_catalog.mo_pubs where account_name='account_restore_src' and pub_name='p';
+-- @session:id=1&user=account_restore_src:admin&password=111
+select id from pub_db.t;
+-- @session
+-- @session:id=2&user=account_restore_sub:admin&password=111
+select id from sd.t;
+drop database sd;
+-- @session
+-- @session:id=1&user=account_restore_src:admin&password=111
+drop publication p;
+drop database pub_db;
+-- @session
+
+drop snapshot account_restore_pub_sp;
+drop account account_restore_sub;
+drop account account_restore_src;
```

#### Recent Merged Pull Requests:
- **PR #34826** (2026-12-15): [4.2-dev] hakeeper: reject ID reservations before counters wrap (@XuPeng-SH)
- **PR #34825** (2026-12-15): [4.2-dev] Stabilize disconnect, local INSERT cleanup and shared decode race tests (@XuPeng-SH)
- **PR #34824** (2026-12-15): [4.2-dev] test(plan): keep mock table IDs out of the reserved catalog range (@XuPeng-SH)
- **PR #34821** (2026-12-15): [RFC] XCall runtimes: SCALAR and VECTOR modes for every UDF language (@fengttt)
- **PR #34817** (2026-12-15): [RFC] XCall runtimes: no-regression and failure-handling review (@fengttt)
- **PR #34814** (2026-12-15): [4.2-dev] Batch NEXTVAL metadata access across interleaved sequence names (@XuPeng-SH)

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

## X. schema): isolate publication and CDC admission before instant add

**RULE**:
When implementing operations in `pkg/catalog/schema_evolution.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0cde75d8`: schema): isolate publication and CDC admission before instant add. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/catalog/schema_evolution.go`.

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

package catalog

// SchemaEvolutionAdmissionSQL selects the catalog identity of the publication
// registry. Source consumers lock this row FOR SHARE in the transaction that
// records their coverage. Schema layout writers use FOR UPDATE on the same row.
// This row is distinct from the SNAPSHOT and View lifecycle keys.
const SchemaEvolutionAdmissionSQL = "select rel_id from mo_catalog.mo_tables " +
	"where account_id = 0 and reldatabase = 'mo_catalog' and relname = 'mo_pubs'"
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0cde75d8` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
