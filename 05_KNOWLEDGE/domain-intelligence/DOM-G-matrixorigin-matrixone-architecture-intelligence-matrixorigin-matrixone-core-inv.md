# Domain G — Architecture Intelligence: Architecture Intelligence: matrixorigin/matrixone Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin/matrixone",
  "source_url": "https://github.com/matrixorigin/matrixone",
  "source_version": "bd8fb751",
  "license": "Apache-2.0",
  "timestamp": "2026-12-19T22:15:00.374Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-matrixorigin-matrixone",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin/matrixone](https://github.com/matrixorigin/matrixone) (Revision: `bd8fb751`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-19T22:15:00.374Z`  
> **Learning ID**: `learn-github-matrixorigin-matrixone`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin/matrixone:

# Forensic Learning Record (Deep Inspection): matrixorigin/matrixone

> **Canonical Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-19T22:14:57.571Z  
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
- **Issue #35229** (2026-12-19): **perf(function): scale decimal second intervals directly in DATE_ADD**
  *Symptoms*: ## What type of PR is this?  - [ ] API-change - [ ] BUG - [x] Improvement - [ ] Documentation - [ ] Feature - [ ] Test and CI - [ ] Code Refactoring  ## Which issue(s) this PR fixes:  Fixes #33988  ## What this PR does / why we need it:  For a dynamic DECIMAL SECOND interval, DATE_ADD used to format each coefficient and parse the resulting string to get microseconds. The calendar interval evaluator now reuses the typed scaling functions from TIMESTAMPADD for DECIMAL64, DECIMAL128 and DECIMAL256. It checks the unit per row so DAY rounding and mixed-unit vectors retain their existing semantics.  The new tests compare the typed result with the previous text conversion across scales and signed boundaries. They also cover NULL coefficients and units, mixed units and rejection of unsupported compound units by the calendar helper.  ### Validation  - Built native dependencies with `make thirdparties` and `make cgo`. Ran `mo-cgo-test -json -count=1 -timeout=600s ./pkg/sql/plan/function` with CGO enabled. All 2,877 top-level tests passed, along with six focused planner tests in a separate run. - Ran `BenchmarkToCalendarIntervalDecimalSecond` with `-benchmem -count=3`. For each width, allocations per 1,024-row batch fell from 1,027 to 5 and allocated bytes fell from 16,432 to 352. These are microbenchmark results. - Ran the issue's DATE_ADD and TIMESTAMPADD queries on an isolated server. Their distinct plans produced the same CRC32 sums at 8,192 rows (17,554,420,809,305) and 16,384 rows

- **Issue #35227** (2026-12-19): **test: isolate LogService replica replacement and deadline-sensitive CI fixtures**
  *Symptoms*: ## What type of PR is this?  - [x] Test and CI  ## Which issue(s) this PR fixes  Related to issue #33980 and #34266. This leaves the Dragonboat production issue open. These failures surfaced in [Coverage GROUP0](https://github.com/matrixorigin/matrixone/actions/runs/50269127128/job/155046678312) and [Ubuntu race UT](https://github.com/matrixorigin/matrixone/actions/runs/50267902911/job/155042691914) on #35061. The IVFFlat regression is handled separately in that PR.  ## What this PR does / why we need it  - Close the old Dragonboat host before seeding replica 4 on the same disk. StopReplica can return before worker unload. Preserve both records and exercise real service restart, committed membership and quorum-loss recovery for voter and non-voter replacements. - Use virtual time and MemoryFS in the stalled upload test. Keep the ownership, capacity, cancellation and persisted sequence assertions. - Give independent cleanup operations their own bounded contexts. The deep-lineage fixture capped a 30s catalog operation and the following DROP at 10s combined. Receipt cleanup shared 5s across multiple SQL statements. - Repeat the identical scheduled FORCE command once only on the explicit ambiguous-commit deadline response. Keep the gate held and check the async task and run states. Any other error still fails.  No production code changes. The timing failures were diagnosed from CI logs. They were not all reproduced locally.  ## Validation  - Both LogService replacement tests and 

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

### Incident Patch 1: `b25bc19e` (2026-12-19)
**Commit Message**: fix(lockservice): wait for admitted commits before rebind (#35212)

## Summary

Fixes #35203. Related to #34999.

After abrupt lock owner loss, a replacement could accept a conflicting
UPDATE while a transaction admitted under the old binding was still
committing on TN. Both could commit and leave duplicate primary keys.
The reproducer force-closes the owner. It does not establish the same
failure after successful graceful drain.

## Design

- Register the request's immutable bindings in the source CN's commit
controller during validation. The TN handler releases that exact slice
on return. Overlapping retries can finish out of order. Only overlapping
attempts need additional entries.
- Serialize admission and replacement under the allocator lock. Only
reassignment scans live attempts across source CNs. Wait outside the
lock and revalidate the requester and binding on wakeup. Old rejected
transaction IDs are separate from live requests and own their bytes even
on refresh.
- Defer blocked GetBind responses through the allocator stopper so
heartbeats and unrelated requests can proceed. At most 256 deferred
responses per allocator. Additional blocked requests get
ErrServiceUnavailable

**File**: `pkg/lockservice/lock_table_allocator.go` (modified, +221/-135)
```diff
@@ -19,14 +19,14 @@ import (
 	"errors"
 	"math"
 	"strconv"
+	"strings"
 	"sync"
 	"time"
 
 	"github.com/google/uuid"
 	"github.com/matrixorigin/matrixone/pkg/common/log"
 	"github.com/matrixorigin/matrixone/pkg/common/moerr"
 	"github.com/matrixorigin/matrixone/pkg/common/morpc"
-	"github.com/matrixorigin/matrixone/pkg/common/refs"
 	moruntime "github.com/matrixorigin/matrixone/pkg/common/runtime"
 	"github.com/matrixorigin/matrixone/pkg/common/stopper"
 	"github.com/matrixorigin/matrixone/pkg/common/util"
@@ -42,6 +42,8 @@ import (
 const keepBindGraceFactor = 2
 
 const (
+	// Only rebinds blocked by a commit consume a slot, never ordinary GetBind requests.
+	maxPendingRebinds       = 256
 	getActiveTxnMaxAttempts = 3
 	getActiveTxnRetryDelay  = 100 * time.Millisecond
 )
@@ -56,6 +58,7 @@ type lockTableAllocator struct {
 	service         string
 	logger          *log.MOLogger
 	stopper         *stopper.Stopper
+	rebindSlots     chan struct{}
 	keepBindTimeout time.Duration
 	clock           clock.Clock
 	address         string
@@ -134,6 +137,7 @@ func NewLockTableAllocator(
 		stopper: stopper.NewStopper(tag,
 			stopper.WithLogger(logger.RawLogger().Named(tag))),
 		keepBindTimeout: keepBindTimeout,
+		rebindSlots:     make(chan struct{}, maxPendingRebinds),
 		clock:           rt.Clock(),
 		allocatorID:     uuid.New().String(),
 		version:         uint64(time.Now().UnixNano()),
@@ -180,15 +184,26 @@ func (l *lockTableAllocator) Get(
 	tableID uint64,
 	originTableID uint64,
 	sharding pb.Sharding) pb.LockTable {
+	req := pb.GetBindRequest{ServiceID: serviceID, Group: group, Table: tableID, OriginTable: originTableID, Sharding: sharding}
+	binds := l.bindRequester(serviceID)
+	for {
+		bind, pending := l.registerBind(binds, req)
+		if pending == nil {
+			return bind
+		}
+		<-pending
+	}
+}
+
+func (l *lockTableAllocator) bindRequester(serviceID string) *serviceBinds {
 	binds := l.getServiceBinds(serviceID)
 	if binds == nil {
 		binds = l.registerService(serviceID)
 	}
-	if binds == nil {
-		return pb.LockTable{}
+	if binds != nil {
+		l.markServicePresent(serviceID)
 	}
-	l.markServicePresent(serviceID)
-	return l.registerBind(binds, group, tableID, originTableID, sharding)
+	return binds
 }
 
 func (l *lockTableAllocator) KeepLockTableBind(serviceID string) bool {
@@ -238,22 +253,22 @@ func (l *lockTableAllocator) addCannotCommitLocked(values []pb.OrphanTxn) [][]by
 	return committing
 }
 
-func (l *lockTableAllocator) FinishCommit(serviceID string, txnID []byte) {
+func (l *lockTableAllocator) FinishCommit(serviceID string, txnID []byte, binds []pb.LockTable) {
 	l.ctlMu.RLock()
 	defer l.ctlMu.RUnlock()
 
 	value, ok := l.ctl.Load(serviceID)
-	if !ok {
+	if ok {
+		c := value.(*commitCtl)
+		if !c.finishCommit(util.UnsafeBytesToString(txnID), binds) {
+			l.logger.Warn("finish unregistered commit",
+				zap.String("serviceID", serviceID),
+				zap.Binary("txn", txnID))
+		}
+	} else {
 		l.logger.Warn("finish commit without control state",
 			zap.String("serviceID", serviceID),
 			zap.Binary("txn", txnID))
-		return
-	}
-	c := value.(*commitCtl)
-	if !c.finishCommit(util.UnsafeBytesToString(txnID)) {
-		l.logger.Warn("finish unregistered commit",
-			zap.String("serviceID", serviceID),
-			zap.Binary("txn", txnID))
 	}
 }
 
@@ -401,7 +416,7 @@ func (l *lockTableAllocator) Valid(
 		commitMeta = commitMetas[0]
 	}
 	c := l.getCtl(serviceID)
-	state := c.beginCommit(util.UnsafeBytesToString(txnID), commitMeta)
+	state := c.beginCommitWithBinds(util.UnsafeBytesToString(txnID), commitMeta, binds)
 	if state == cannotCommitState {
 		return nil, moerr.NewCannotCommitOrphanNoCtx()
 	}
@@ -852,26 +867,30 @@ func (l *lockTableAllocator) registerService(
 	return b
 }
 
-func (l *lockTableAllocator) registerBind(
-	binds *serviceBinds,
-	group uint32,
-	tableID uint64,
-	originTableID uint64,
-	sharding pb.Sharding) pb.LockTable {
+// registerBind returns a completion signal only when reassignment must wait.
+// Retry with the original requester so that retirement during the wait wins.
+func (l *lockTableAllocator) registerBind(binds *serviceBinds, req pb.GetBindRequest) (pb.LockTable, <-chan struct{}) {
 	l.mu.Lock()
 	defer l.mu.Unlock()
-	// GetBind's admission check and Get are separate calls. A drain or
-	// retirement may have won between them; never return even an existing
-	// binding through that stale request.
-	if l.mu.services[binds.serviceID] != binds ||
+	if binds == nil || l.mu.services[binds.serviceID] != binds ||
 		!binds.isStatus(pb.Status_ServiceLockEnable) {
-		return pb.LockTable{}
+		return pb.LockTable{}, nil
 	}
-
-	if old, ok := l.getLockTablesLocked(group)[tableID]; ok {
-		return l.tryRebindLocked(binds, group, old, tableID)
+	if old, ok := l.getLockTablesLocked(req.Group)[req.Table]; ok {
+		return l.tryRebindLocked(binds, req.Group, old, req.Table)
 	}
-	return l.createBindLocked(binds, group, tableID, originTableID, sharding)
+	return l.createBindLocked(binds, req.Grou
```

**File**: `pkg/lockservice/lock_table_allocator_recovery_test.go` (modified, +25/-23)
```diff
@@ -16,14 +16,14 @@ package lockservice
 
 import (
 	"context"
+	"fmt"
 	"sync"
 	"sync/atomic"
 	"testing"
 	"time"
 
 	"github.com/matrixorigin/matrixone/pkg/common/log"
 	"github.com/matrixorigin/matrixone/pkg/common/moerr"
-	"github.com/matrixorigin/matrixone/pkg/common/refs"
 	pb "github.com/matrixorigin/matrixone/pkg/pb/lock"
 	"github.com/matrixorigin/matrixone/pkg/pb/metadata"
 	"github.com/stretchr/testify/require"
@@ -87,13 +87,13 @@ func TestAbsentActiveTxnOwnerQuiescesUntilMembershipReturns(t *testing.T) {
 		require.False(t, a.HasInvalidService(sid), "membership absence is not retirement evidence")
 		_, absent := a.ownerAbsentSince.Load(sid)
 		require.True(t, absent, "absence still needs a bounded cleanup lifecycle")
-		_, exists := ctl.getCommitState("orphan")
+		_, exists := ctl.getCtlState("orphan")
 		require.True(t, exists, "absence must not stand in for a negative GetActiveTxn response")
 		_, err := a.Valid(sid, []byte("late"), nil)
 		require.NoError(t, err, "unknown membership must not fence a new owner")
 		_, absent = a.ownerAbsentSince.Load(sid)
 		require.False(t, absent, "admission itself is positive owner evidence")
-		a.FinishCommit(sid, []byte("late"))
+		a.FinishCommit(sid, []byte("late"), nil)
 
 		tracking.inventory.cluster.AddCN(metadata.CNService{
 			ServiceID: "departed", LockServiceAddress: "restored:1234",
@@ -102,12 +102,12 @@ func TestAbsentActiveTxnOwnerQuiescesUntilMembershipReturns(t *testing.T) {
 		require.Equal(t, 1, tracking.sends, "membership restoration must allow the next sweep to probe")
 		_, absent = a.ownerAbsentSince.Load(sid)
 		require.False(t, absent, "a successful owner probe clears cleanup-only absence")
-		_, exists = ctl.getCommitState("orphan")
+		_, exists = ctl.getCtlState("orphan")
 		require.True(t, exists)
 		a.resumeService(sid)
 		_, err = a.Valid(sid, []byte("new"), nil)
 		require.NoError(t, err)
-		a.FinishCommit(sid, []byte("new"))
+		a.FinishCommit(sid, []byte("new"), nil)
 
 		tracking.inventory.cluster.RemoveCN("departed")
 		a.inactiveService.Store(sid, time.Now().Add(-2*time.Hour))
@@ -133,7 +133,7 @@ func TestAbsentActiveTxnObservationCannotRefenceAfterResume(t *testing.T) {
 			return false, nil, errActiveTxnOwnerAbsent
 		}, time.Hour)
 		require.False(t, a.HasInvalidService("s1"))
-		_, exists := ctl.getCommitState("orphan")
+		_, exists := ctl.getCtlState("orphan")
 		require.True(t, exists)
 	})
 }
@@ -161,7 +161,7 @@ func TestCleanCommitStateRetriesTransientBackendClose(t *testing.T) {
 		require.Equal(t, int32(2), calls.Load())
 		require.Equal(t, int32(1), client.resets.Load())
 		require.False(t, a.HasInvalidService("s1"))
-		_, ok := c.getCommitState("active")
+		_, ok := c.getCtlState("active")
 		require.True(t, ok)
 	})
 }
@@ -189,7 +189,7 @@ func TestCleanCommitStateConfirmsInvalidAfterEndpointReset(t *testing.T) {
 
 		require.Equal(t, int32(2), calls.Load())
 		require.Equal(t, int32(1), client.resets.Load())
-		_, ok := ctl.getCommitState("active")
+		_, ok := ctl.getCtlState("active")
 		require.True(t, ok, "a response from the stale endpoint deleted live state")
 	})
 }
@@ -214,7 +214,7 @@ func TestCleanCommitStateAcceptsConfirmedInvalidService(t *testing.T) {
 
 		require.Equal(t, int32(2), calls.Load())
 		require.Equal(t, int32(1), client.resets.Load())
-		_, ok := ctl.getCommitState("old")
+		_, ok := ctl.getCtlState("old")
 		require.False(t, ok)
 	})
 }
@@ -240,7 +240,7 @@ func TestCleanCommitStatePreservesStateWhenNegativeConfirmationResetFails(t *tes
 		require.Equal(t, int32(1), calls.Load())
 		require.Equal(t, int32(1), client.resets.Load())
 		require.False(t, a.HasInvalidService("s1"))
-		_, ok := ctl.getCommitState("live")
+		_, ok := ctl.getCtlState("live")
 		require.True(t, ok, "failed reset must leave control state unknown")
 	})
 }
@@ -262,7 +262,7 @@ func TestCleanCommitStateFencesAfterBoundedConnectionFailures(t *testing.T) {
 
 		require.Equal(t, int32(getActiveTxnMaxAttempts), calls.Load())
 		require.True(t, a.HasInvalidService("s1"))
-		_, ok := c.getCommitState("orphan")
+		_, ok := c.getCtlState("orphan")
 		require.True(t, ok, "unknown service must retain cannot-commit tombstones")
 	})
 }
@@ -353,7 +353,7 @@ func TestAbsentActiveTxnOwnerKeepsPendingBindUnknown(t *testing.T) {
 				"absence must not erase the orphan tombstone")
 			_, err = a.Valid(serviceID, []byte("new"), nil)
 			require.NoError(t, err)
-			a.FinishCommit(serviceID, []byte("new"))
+			a.FinishCommit(serviceID, []byte("new"), nil)
 		}
 	})
 }
@@ -547,7 +547,7 @@ func TestDisableTableBindsAtGenerationFencesRetiredOwner(t *testing.T) {
 			a.resumeService(serviceID)
 			_, err = a.Valid(serviceID, []byte("new"), nil)
 			require.NoError(t, err)
-			a.FinishCommit(serviceID, []byte("new"))
+			a.FinishCommit(serviceID, []byte("new"), nil)
 		}
 	})
 }
@@ -575,14 +575,14 @@ func TestCleanCommitStateExpiryPreservesFreshRecoveryEpoch(t *testing.T) {
 					return true, nil, tc.err
 				}, time.Hour)
 				require.Tru
```

**File**: `pkg/lockservice/lock_table_allocator_stale_snapshot_test.go` (modified, +4/-4)
```diff
@@ -66,9 +66,9 @@ func TestCleanerDoesNotDeleteTombstoneCreatedAfterServiceSnapshot(
 			require.Empty(t, committing)
 
 			targetCtl := a.getCtl(targetService)
-			state, ok := targetCtl.getCommitState(string(txnID))
+			state, ok := targetCtl.getCtlState(string(txnID))
 			require.True(t, ok)
-			require.Equal(t, cannotCommitState, state.state)
+			require.Equal(t, cannotCommitState, state)
 
 			// Let the cleaner finish collecting snapshots and apply them.
 			close(releaseSecondQuery)
@@ -82,14 +82,14 @@ func TestCleanerDoesNotDeleteTombstoneCreatedAfterServiceSnapshot(
 
 			// A snapshot obtained before this tombstone was created must not
 			// be allowed to delete it.
-			state, ok = targetCtl.getCommitState(string(txnID))
+			state, ok = targetCtl.getCtlState(string(txnID))
 			require.True(
 				t,
 				ok,
 				"a stale active-txn snapshot deleted a newer "+
 					"cannot-commit tombstone",
 			)
-			require.Equal(t, cannotCommitState, state.state)
+			require.Equal(t, cannotCommitState, state)
 		},
 		func(a *lockTableAllocator) {
 			a.options.getActiveTxnFunc = func(
```

**File**: `pkg/lockservice/lock_table_allocator_test.go` (modified, +290/-77)
```diff
@@ -19,7 +19,9 @@ import (
 	"errors"
 	"fmt"
 	"math"
+	"math/rand/v2"
 	goruntime "runtime"
+	"sync"
 	"sync/atomic"
 	"testing"
 	"time"
@@ -28,19 +30,14 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/clusterservice"
 	"github.com/matrixorigin/matrixone/pkg/common/moerr"
 	"github.com/matrixorigin/matrixone/pkg/common/morpc"
-	"github.com/matrixorigin/matrixone/pkg/common/refs"
 	"github.com/matrixorigin/matrixone/pkg/common/reuse"
 	"github.com/matrixorigin/matrixone/pkg/common/runtime"
 	"github.com/matrixorigin/matrixone/pkg/common/stopper"
-	"github.com/matrixorigin/matrixone/pkg/logutil"
 	pb "github.com/matrixorigin/matrixone/pkg/pb/lock"
 	"github.com/matrixorigin/matrixone/pkg/pb/metadata"
 	"github.com/matrixorigin/matrixone/pkg/pb/timestamp"
-	"github.com/matrixorigin/matrixone/pkg/txn/clock"
 	"github.com/stretchr/testify/assert"
 	"github.com/stretchr/testify/require"
-	"go.uber.org/zap"
-	"golang.org/x/exp/rand"
 )
 
 func TestLockTableAllocatorCloseJoinsErrorsAndIsIdempotent(t *testing.T) {
@@ -503,34 +500,251 @@ func TestValid(t *testing.T) {
 			assert.Empty(t, valid)
 
 			c := a.getCtl("s1")
-			state, ok := c.getCommitState(string([]byte{}))
+			state, ok := c.getCtlState(string([]byte{}))
 			require.True(t, ok)
-			require.Equal(t, committingState, state.state)
-			require.Equal(t, refs.LockedCount(1), state.inflight)
+			require.Equal(t, committingState, state)
 		})
 }
 
+func TestRebindWaitsForAdmittedCommit(t *testing.T) {
+	for _, tc := range []struct {
+		name            string
+		oldService      string
+		newService      string
+		retireOld       bool
+		omitAllocatorID bool
+	}{
+		{name: "retired owner", oldService: "s1", newService: "s2", retireOld: true},
+		{name: "restarted owner", oldService: "0000000000000000001-uuid", newService: "0000000000000000002-uuid"},
+		{name: "retired owner with legacy bind", oldService: "s1", newService: "s2", retireOld: true, omitAllocatorID: true},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			runLockTableAllocatorTest(
+				t,
+				time.Hour,
+				func(a *lockTableAllocator) {
+					oldBind := a.Get(tc.oldService, 0, 4, 0, pb.Sharding_None)
+					commitBind := oldBind
+					if tc.omitAllocatorID {
+						commitBind.AllocatorID = ""
+					}
+					bindings := []pb.LockTable{commitBind}
+					for range 2 {
+						invalid, err := a.Valid(tc.oldService, []byte("txn"), bindings)
+						require.NoError(t, err)
+						require.Empty(t, invalid)
+					}
+
+					if tc.retireOld {
+						a.disableTableBindsWithoutDelete(a.getServiceBinds(tc.oldService))
+					}
+					newBind := make(chan pb.LockTable, 1)
+					go func() {
+						newBind <- a.Get(tc.newService, 0, 4, 0, pb.Sharding_None)
+					}()
+
+					require.Eventually(t, func() bool {
+						ctl := a.getCtl(oldBind.ServiceID)
+						ctl.mu.Lock()
+						defer ctl.mu.Unlock()
+						return ctl.committing["txn"].done != nil
+					}, time.Second, time.Millisecond)
+					select {
+					case bind := <-newBind:
+						t.Fatalf("rebound before admitted commit finished: %+v", bind)
+					default:
+					}
+
+					a.FinishCommit(tc.oldService, []byte("txn"), bindings)
+					require.NotNil(t, a.waitForBindCommit(oldBind))
+					select {
+					case bind := <-newBind:
+						t.Fatalf("rebound before all admitted commits finished: %+v", bind)
+					default:
+					}
+					a.FinishCommit(tc.oldService, []byte("txn"), bindings)
+					select {
+					case bind := <-newBind:
+						require.True(t, bind.Valid)
+						require.Equal(t, tc.newService, bind.ServiceID)
+						require.True(t, bind.Changed(oldBind))
+					case <-time.After(time.Second):
+						t.Fatal("rebind did not continue after admitted commit finished")
+					}
+					invalid, err := a.Valid(tc.oldService, []byte("late"), []pb.LockTable{oldBind})
+					require.NoError(t, err)
+					require.Equal(t, []uint64{oldBind.Table}, invalid)
+				},
+			)
+		})
+	}
+}
+
+func TestRebindOverlappingCommitRequests(t *testing.T) {
+	runLockTableAllocatorTest(t, time.Hour, func(a *lockTableAllocator) {
+		first := a.Get("owner", 1, 4, 4, pb.Sharding_None)
+		other := a.Get("owner", 2, 4, 4, pb.Sharding_None)
+		attempts := [][]pb.LockTable{{first}, {first}, {other}}
+		ids := [][]byte{[]byte("txn"), []byte("txn"), []byte("txn")}
+		for i, binds := range attempts {
+			invalid, err := a.Valid("source", ids[i], binds)
+			require.NoError(t, err)
+			require.Empty(t, invalid)
+		}
+		a.disableTableBinds(a.getServiceBinds("owner"))
+		// Finish the middle request first. The transport can reuse its storage
+		// immediately, even though another request has identical contents.
+		finish := func(i int) {
+			a.FinishCommit("source", ids[i], attempts[i])
+			clear(attempts[i])
+			clear(ids[i])
+		}
+		finish(1)
+		require.NotNil(t, a.waitForBindCommit(first))
+		pending := a.waitForBindCommit(other)
+		require.NotNil(t, pending)
+		finish(0)
+		require.Nil(t, a.waitForBindCommit(first))
+		require.Equal(t, "new", a.Get("new", 1, 4, 4, pb.Sharding_None).ServiceID)
+
```

**File**: `pkg/lockservice/orphan_txn_test.go` (modified, +1/-1)
```diff
@@ -721,7 +721,7 @@ func TestCannotCommitTxnCanBeRemovedWithNotInActiveTxn(t *testing.T) {
 				require.True(t, ok)
 
 				c := v.(*commitCtl)
-				_, ok = c.getCommitState(string([]byte{1}))
+				_, ok = c.getCtlState(string([]byte{1}))
 				if c.size() == 1 && ok {
 					return
 				}
```

**File**: `pkg/lockservice/types.go` (modified, +5/-3)
```diff
@@ -281,10 +281,12 @@ type LockTableAllocator interface {
 	// commitMeta carries the absolute Commit deadline and source-CN sequence
 	// when the caller has them. A zero value is accepted for legacy/internal
 	// callers unless an unknown-commit fence is active.
-	// Every successful call must be paired with exactly one FinishCommit call.
+	// Every successful call must be paired with exactly one FinishCommit call
+	// using the same binds slice. Keep txnID and binds immutable until then.
 	Valid(serviceID string, txnID []byte, binds []pb.LockTable, commitMeta ...CommitRequestMeta) ([]uint64, error)
-	// FinishCommit marks the end of a commit attempt registered by Valid.
-	FinishCommit(serviceID string, txnID []byte)
+	// FinishCommit ends a successful Valid registration and releases its bind
+	// references so allocator rebinds can proceed.
+	FinishCommit(serviceID string, txnID []byte, binds []pb.LockTable)
 	// AddCannotCommit add cannot commit txn.
 	AddCannotCommit(values []pb.OrphanTxn) [][]byte
 	// AddInvalidService add invalid service
```

**File**: `pkg/lockservice/unknown_commit_test.go` (modified, +5/-5)
```diff
@@ -75,7 +75,7 @@ func TestResolveCommitUnknownWaitsForAllocatorFence(t *testing.T) {
 			}
 		}, 200*time.Millisecond, 10*time.Millisecond)
 
-		allocator.FinishCommit(service.serviceID, holderTxn)
+		allocator.FinishCommit(service.serviceID, holderTxn, nil)
 
 		var result lockResult
 		select {
@@ -183,7 +183,7 @@ func TestUnknownCommitRemoveCallbackCanReenterClose(t *testing.T) {
 				closeResult <- service.Close()
 			},
 		))
-		allocator.FinishCommit(service.serviceID, txnID)
+		allocator.FinishCommit(service.serviceID, txnID, nil)
 
 		select {
 		case err := <-closeResult:
@@ -329,7 +329,7 @@ func TestUnknownCommitDuplicateCallbackKeepsNewOwner(t *testing.T) {
 		require.Zero(t, firstCalled.Load())
 		require.Zero(t, secondCalled.Load())
 
-		allocator.FinishCommit(service.serviceID, txnID)
+		allocator.FinishCommit(service.serviceID, txnID, nil)
 		select {
 		case <-resolutionDone:
 		case <-time.After(5 * time.Second):
@@ -559,7 +559,7 @@ func TestUnknownCommitBatchFencesOnlyNonCommittingTxns(t *testing.T) {
 
 		_, err = allocator.Valid(service.serviceID, unstartedTxn, nil)
 		require.Error(t, err, "the batch fence must reject a late Commit")
-		allocator.FinishCommit(service.serviceID, committingTxn)
+		allocator.FinishCommit(service.serviceID, committingTxn, nil)
 	})
 }
 
@@ -686,7 +686,7 @@ func TestUnknownCommitFenceRejectsOnlyOlderCommitSequences(t *testing.T) {
 			},
 		)
 		require.NoError(t, err)
-		allocator.FinishCommit(service.serviceID, newTxnID)
+		allocator.FinishCommit(service.serviceID, newTxnID, nil)
 	})
 }
 
```

**File**: `pkg/txn/service/service_cn_handler.go` (modified, +5/-1)
```diff
@@ -232,7 +232,11 @@ func (s *service) Commit(ctx context.Context, request *txn.TxnRequest, response
 			response.TxnError = txn.WrapError(moerr.NewLockTableBindChanged(ctx), 0)
 			return nil
 		}
-		defer s.allocator.FinishCommit(request.Txn.LockService, request.Txn.ID)
+		defer s.allocator.FinishCommit(
+			request.Txn.LockService,
+			request.Txn.ID,
+			request.Txn.LockTables,
+		)
 	}
 
 	txnID := request.Txn.ID
```

---

### Incident Patch 2: `29bc0bf8` (2026-12-19)
**Commit Message**: fix(lockservice): retry unsubmitted first locks after CN scale-down (#34999)

## What type of PR is this?

- [x] BUG

## Which issue(s) this PR fixes:

Fixes #34995

## What this PR does / why we need it:

After a controlled scale-down from three CNs to one, the survivor may
still route its first catalog lock to a retired CN. If MORPC fails
before accepting that request, the old route can disappear while the
caller is still discovering the owner, creating a backend, waiting
behind a proxy leader or refreshing the bind. Treating route
invalidation as proof of possible ownership fenced the transaction and
made the first DROP fail with 20702.

### Lock ownership and retry

- Invalidate dispatch to the old route immediately. Keep the first
private intent and heartbeat reference visible until its own outcome is
known. A keeper miss can precede the TN response. Remember the first
known successor independently of whether it can be cached yet.
- Mark a first lock submitted when MORPC returns a Future. A missing
owner with no successor interrupts an accepted wait immediately. A known
replacement says where a retry would go, but cannot prove the old owner
rejected the request. Allow 100 ms f

**File**: `pkg/lockservice/lock_table_proxy.go` (modified, +14/-22)
```diff
@@ -282,41 +282,33 @@ func (lp *localLockTableProxy) lock(
 		return
 	}
 
-	// wait first done
+	// The leader's RPC cannot grant a lock to this independent follower.
+	// Revalidate its route before cache admission or direct fallback.
 	if w != nil {
 		txnID := bytes.Clone(txn.txnID)
 		txnGeneration := txn.generation
+		if options.firstRemoteBind != nil {
+			txn.setBindPhaseLocked(lp.getBind(), bindUnsent)
+		}
 		txn.Unlock()
 		value := w.wait(ctx, lp.logger)
-		txn.Lock()
-		if txnGeneration != txn.generation {
-			lp.mu.Lock()
-			lp.removeTxnLocked(key, v, txn, ErrTxnNotFound)
-			lp.mu.Unlock()
-			cb(pb.Result{}, ErrTxnNotFound)
-			return
+		failure := value.err
+		retryDirect := errors.Is(failure, errRetryUncachedProxyLock)
+		if retryDirect {
+			failure = nil // direct fallback still owns the intent
 		}
-		if terminalErr := txn.terminalLockErrorLocked(txnID); terminalErr != nil {
+		if err := options.resumeUnsentLock(txn, txnGeneration, txnID, lp.getBind(), failure); err != nil {
 			lp.mu.Lock()
-			lp.removeTxnLocked(key, v, txn, terminalErr)
+			lp.removeTxnLocked(key, v, txn, err)
 			lp.mu.Unlock()
-			cb(pb.Result{}, terminalErr)
+			cb(pb.Result{}, err)
 			return
 		}
-		if errors.Is(value.err, errRetryUncachedProxyLock) {
-			// This follower was never checked under its own transaction ID.
-			// Bypass the cache for this attempt instead of serially rebuilding
-			// generations that may each prove uncacheable for the same reason.
+		if retryDirect {
+			// The leader couldn't seed the cache. Retry under our own identity.
 			lp.remote.lock(ctx, txn, rows, options, cb)
 			return
 		}
-		if value.err != nil {
-			lp.mu.Lock()
-			lp.removeTxnLocked(key, v, txn, value.err)
-			lp.mu.Unlock()
-			cb(pb.Result{}, value.err)
-			return
-		}
 	}
 
 	lp.mu.Lock()
```

**File**: `pkg/lockservice/lock_table_remote.go` (modified, +83/-50)
```diff
@@ -17,7 +17,6 @@ package lockservice
 import (
 	"bytes"
 	"context"
-	"encoding/hex"
 	"errors"
 	"io"
 	"net"
@@ -102,6 +101,15 @@ func newRemoteLockTable(
 	return l
 }
 
+func (l *remoteLockTable) sendLock(ctx context.Context, req *pb.Request, first *activeTxn) (*pb.Response, bool, error) {
+	if c, ok := l.client.(*client); ok {
+		return c.send(ctx, req, first)
+	}
+	// Custom transports expose no submission proof.
+	resp, err := l.client.Send(ctx, req)
+	return resp, true, err
+}
+
 func (l *remoteLockTable) lock(
 	ctx context.Context,
 	txn *activeTxn,
@@ -154,14 +162,6 @@ func (l *remoteLockTable) lock(
 	}
 	txnGeneration := txn.generation
 	first := opts.firstRemoteBind != nil && req.Method != pb.Method_TryLock
-	if first {
-		txn.setBindReplyPendingLocked(l.bind, true)
-	}
-
-	// rpc maybe wait too long, to avoid deadlock, we need unlock txn, and lock again
-	// after rpc completed
-	txn.Unlock()
-
 	// Bound the RPC by the absolute lock deadline plus transport slack so the
 	// lock-table owner has enough time to return ErrLockTimeout before the
 	// client-side RPC deadline fires.
@@ -174,7 +174,18 @@ func (l *remoteLockTable) lock(
 			rpcCancel()
 		}
 	}()
-	resp, err := l.client.Send(rpcCtx, req)
+	var discovery *activeTxn
+	if first {
+		phase := bindSubmitted
+		if _, ok := l.client.(*client); ok {
+			phase = bindUnsent
+			discovery = txn
+		}
+		txn.startBindRPCLocked(l.bind, phase, rpcCancel)
+	}
+	// Do not hold txn across discovery or transport I/O.
+	txn.Unlock()
+	resp, submitted, err := l.sendLock(rpcCtx, req, discovery)
 	if writerFairAdmission && moerr.IsMoErrCode(err, moerr.ErrNotSupported) {
 		// The capability-bearing method is rejected by an old or locally
 		// downgraded owner before admission. Retrying as Exclusive is stronger
@@ -183,7 +194,25 @@ func (l *remoteLockTable) lock(
 		req.Method = pb.Method_Lock
 		req.Lock.Options.Mode = pb.LockMode_Exclusive
 		req.Lock.Options.WriterFair = false
-		resp, err = l.client.Send(rpcCtx, req)
+		if discovery != nil && submitted {
+			// Rejection proves no grant. Recheck publication before permitting
+			// a second dispatch, in the same lock order as first admission.
+			s := opts.firstRemoteBind
+			s.bindChangeMu.RLock()
+			txn.Lock()
+			if txnGeneration != txn.generation || !bytes.Equal(req.Lock.TxnID, txn.txnID) {
+				err = ErrTxnNotFound
+			} else {
+				err = s.prepareWriterFairFallbackLocked(txn, l.bind)
+			}
+			s.bindChangeMu.RUnlock()
+			if err != nil {
+				cb(pb.Result{}, err)
+				return
+			}
+			txn.Unlock()
+		}
+		resp, submitted, err = l.sendLock(rpcCtx, req, discovery)
 	}
 	if resp != nil {
 		defer releaseResponse(resp)
@@ -215,17 +244,21 @@ func (l *remoteLockTable) lock(
 		}
 	}
 
-	txn.Lock()
-
-	// txn closed
-	if txnGeneration != txn.generation ||
-		!bytes.Equal(req.Lock.TxnID, txn.txnID) {
-		cb(pb.Result{}, ErrTxnNotFound)
-		return
+	if first && !submitted {
+		if e := opts.resumeUnsentLock(txn, txnGeneration, req.Lock.TxnID, l.bind, ctx.Err()); e != nil {
+			cb(pb.Result{}, e)
+			return
+		}
+	} else {
+		txn.Lock()
+		if txnGeneration != txn.generation || !bytes.Equal(req.Lock.TxnID, txn.txnID) {
+			cb(pb.Result{}, ErrTxnNotFound)
+			return
+		}
 	}
 	// Keep a redirected request visible to the bind fence until the allocator
 	// refresh below completes. NewBind itself may already be out of date.
-	if first && (err != nil || resp.NewBind == nil) {
+	if first && submitted && (err != nil || resp.NewBind == nil) {
 		if trackErr := txn.finishBindReplyLocked(l.bind, req.Lock.Rows, req.Lock.Options, l.logger); trackErr != nil {
 			cb(pb.Result{}, errors.Join(ErrLockTableBindChanged, trackErr))
 			return
@@ -291,6 +324,9 @@ func (l *remoteLockTable) lock(
 
 	if err == nil {
 		if resp.NewBind != nil {
+			if first {
+				txn.setBindPhaseLocked(l.bind, bindUnsent)
+			}
 			txn.Unlock()
 			successor, err := l.handleReturnedBind(ctx, resp, false)
 			if first {
@@ -301,7 +337,7 @@ func (l *remoteLockTable) lock(
 			if first {
 				s := opts.firstRemoteBind
 				if sameTxn && !txn.bindChanged {
-					s.releaseRedirectedBind(txn, l.bind, successor)
+					err = s.settleRedirectedBindLocked(txn, l.bind, successor)
 				}
 				s.bindChangeMu.RUnlock()
 			}
@@ -478,13 +514,16 @@ func (l *remoteLockTable) lock(
 		return
 	}
 
-	// Transport failures are indeterminate. Keep one unconfirmed witness for
+	unsent := first && !submitted && txn.privateBindIntentLocked(l.bind)
+
+	// Transport failures after submission are indeterminate. Keep one unconfirmed witness for
 	// cleanup; remote unlock releases the owner's complete table ownership by
 	// transaction ID. Unconfirmed rows are excluded from wait-for traversal, so
 	// an ambiguous failed Lock cannot invent holder edges.
-	// ErrNotSupported is an application response proving that the owner published
-	// no ownership.
-	if !moerr.IsMoErrCode(err, moerr.ErrNotSupported) {
+	// Preserve the application's cleanup convention for ErrNotSupp
```

**File**: `pkg/lockservice/rpc.go` (modified, +23/-8)
```diff
@@ -269,32 +269,43 @@ func closeCreatedClients(clients []io.Closer) error {
 }
 
 func (c *client) Send(ctx context.Context, request *pb.Request) (*pb.Response, error) {
+	resp, _, err := c.send(ctx, request, nil)
+	return resp, err
+}
+
+// Only a failure before MORPC accepts the request proves that the owner
+// cannot have granted it. The same error code from Future.Get or a peer
+// does not carry that guarantee.
+func (c *client) send(ctx context.Context, request *pb.Request, first *activeTxn) (resp *pb.Response, submitted bool, err error) {
 	method := request.Method
 	if err := checkMethodVersion(ctx, c.service, request); err != nil {
-		return nil, err
+		return nil, false, err
 	}
-	f, err := c.asyncSend(ctx, request, false)
+	f, err := c.asyncSend(ctx, request, false, first)
 	if err != nil {
-		return nil, err
+		return nil, false, err
 	}
 	defer f.Close()
+	if first != nil {
+		first.markBindSubmitted(request.LockTable, c.logger)
+	}
 
 	v, err := f.Get()
 	if err != nil {
 		observeLockserviceRemoteRPCError(method, err)
-		return nil, err
+		return nil, true, err
 	}
-	resp := v.(*pb.Response)
+	resp = v.(*pb.Response)
 	if err := resp.UnwrapError(); err != nil {
 		observeLockserviceRemoteRPCError(method, err)
 		releaseResponse(resp)
 		// uuid and ip changed, async refresh cluster
 		if moerr.IsMoErrCode(err, moerr.ErrNotSupported) {
 			c.cluster.ForceRefresh(false)
 		}
-		return nil, err
+		return nil, true, err
 	}
-	return resp, nil
+	return resp, true, nil
 }
 
 func checkMethodVersion(
@@ -333,7 +344,7 @@ func checkMethodVersion(
 }
 
 func (c *client) AsyncSend(ctx context.Context, request *pb.Request) (*morpc.Future, error) {
-	return c.asyncSend(ctx, request, true)
+	return c.asyncSend(ctx, request, true, nil)
 }
 
 // lookupLockServiceAddress resolves an internal lock protocol endpoint from
@@ -414,6 +425,7 @@ func (c *client) asyncSend(
 	ctx context.Context,
 	request *pb.Request,
 	useKeeperTransport bool,
+	first *activeTxn,
 ) (*morpc.Future, error) {
 	// FIXME(fagongzi): too many mem alloc in trace
 	ctx, span := trace.Debug(ctx, "lockservice.client.send")
@@ -510,6 +522,9 @@ func (c *client) asyncSend(
 		address = c.activeTxnBackend(sid, address)
 		transport = c.activeTxnTransport()
 	}
+	if first != nil && !first.canSendBind(request.LockTable) {
+		return nil, ErrLockTableBindChanged
+	}
 	f, err := transport.Send(ctx, address, request)
 	if err != nil {
 		return returnError(err)
```

**File**: `pkg/lockservice/service.go` (modified, +111/-41)
```diff
@@ -371,9 +371,9 @@ func (s *service) acquireTxnClosureAdmission(
 // continue refreshing that generation until it is fenced and cleaned up.
 type remoteBindKey struct {
 	group       uint32
+	sharding    pb.Sharding
 	table       uint64
 	originTable uint64
-	sharding    pb.Sharding
 	serviceID   string
 	version     uint64
 	allocatorID string
@@ -1277,10 +1277,8 @@ func (s *service) adoptRemoteHandoffLockTableRefs(
 		holder := replacement.lockHolders[bind.Group]
 		if holder != nil {
 			recordedBind, holdsTable := holder.tableBinds[bind.Table]
-			_, ownsRef := holder.tableBindIntents[bind.Table]
-			if holdsTable && recordedBind.Equal(bind) && !ownsRef {
-				holder.tableBindIntents[bind.Table] = bindIntent{LockTable: recordedBind}
-				adopted = true
+			if holdsTable && recordedBind.Equal(bind) {
+				adopted = replacement.lockTableBindTouched(recordedBind)
 			}
 		}
 		replacement.Unlock()
@@ -1519,6 +1517,9 @@ func (s *service) acquireTxnBindRef(
 	admission *lockAdmission,
 ) error {
 	if bind.ServiceID != s.serviceID {
+		if err := txn.checkRemoteOwnerLocked(bind.ServiceID, false, s.logger); err != nil {
+			return err
+		}
 		if !s.acquireRemoteTxnBindRef(txn, bind, admission) {
 			return ErrLockTableBindChanged
 		}
@@ -1566,7 +1567,7 @@ func (s *service) acquireRemoteTxnBindRef(txn *activeTxn, bind pb.LockTable, adm
 	key := makeRemoteBindKey(bind)
 	if holder := txn.lockHolders[bind.Group]; holder != nil {
 		if recorded, ok := holder.tableBindIntents[bind.Table]; ok {
-			if makeRemoteBindKey(recorded.LockTable) != key {
+			if recorded.key != key {
 				return false
 			}
 			s.mu.RLock()
@@ -1599,39 +1600,103 @@ func (s *service) acquireRemoteTxnBindRef(txn *activeTxn, bind pb.LockTable, adm
 	return s.acquireRemoteBindRefLocked(key, bind)
 }
 
-// A NewBind response rejects the request before admission. Only retire a
-// freshly published intent while it is still exclusive to that request.
-// The caller holds bindChangeMu for reading and txn's mutex.
-func (s *service) releaseRedirectedBind(txn *activeTxn, bind, successor pb.LockTable) {
-	// Check the refreshed route under the same publication barrier as admission.
-	current := s.tableGroups.get(bind.Group, bind.Table)
-	next := makeRemoteBindKey(successor)
-	if !successor.Valid || current == nil || makeRemoteBindKey(current.getBind()) != next {
-		txn.markBindChangedLocked(s.logger)
-		return
+// Both a transport refusal and an independent proxy waiter prove no RPC
+// went out for this txn. Rejoin under the publication barrier before allowing
+// a first attempt to continue or retire. Return holding txn's mutex.
+func (opts *LockOptions) resumeUnsentLock(
+	txn *activeTxn, generation uint64, id []byte, bind pb.LockTable, failure error,
+) error {
+	first := opts.firstRemoteBind
+	if first != nil {
+		first.bindChangeMu.RLock()
+		defer first.bindChangeMu.RUnlock()
 	}
-	if txn.closing.Load() {
-		return
+	txn.Lock()
+	if txn.generation != generation {
+		return ErrTxnNotFound
 	}
-	h := txn.lockHolders[bind.Group]
-	if h == nil || !h.tableBindIntents[bind.Table].Equal(bind) {
-		return
+	if err := txn.terminalLockErrorLocked(id); err != nil {
+		return err
 	}
-	if _, held := h.tableBinds[bind.Table]; held || txn.isRemoteUnlockRequiredLocked(bind.Group, bind.Table) {
-		return
+	if first == nil {
+		return failure
 	}
-	intent := h.tableBindIntents[bind.Table]
-	// The owner reply proves refusal, not the current generation. Only a
-	// confirmed restart observed during publication can justify a retry.
-	if intent.shared || !txn.matchesRestartLocked(bind, next) {
-		txn.markBindChangedLocked(s.logger)
-		return
+	if _, revoked := txn.bindReplacements[makeRemoteBindKey(bind)]; revoked || failure != nil {
+		return first.settleUnacquiredBindLocked(txn, bind, failure)
+	}
+	txn.setBindPhaseLocked(bind, bindIdle)
+	return nil
+}
+
+// A negative RPC outcome only settles this request. Under bindChangeMu
+// and txn's mutex, recheck the exact published route and all dependencies
+// acquired while discovery, transport or the TN lookup was in progress.
+func (s *service) tryRetireBindIntentLocked(txn *activeTxn, bind pb.LockTable) bool {
+	if txn.bindChanged || !txn.privateBindIntentLocked(bind) {
+		return false
+	}
+	key := makeRemoteBindKey(bind)
+	next, revoked := txn.bindReplacements[key]
+	if revoked {
+		// A detached route goes through cold admission on retry. A cold
+		// lookup by another txn may have filled it since the keeper miss.
+		if current := s.tableGroups.get(bind.Group, bind.Table); current != nil {
+			b := current.getBind()
+			candidate := makeRemoteBindKey(b)
+			if !b.Valid || !canReplaceRemoteBind(bind, next, candidate) {
+				return false
+			}
+			next = candidate
+		}
+	}
+	if txn.hasStaleOwnerDependencyLocked(bind, next) {
+		return false
 	}
-	delete(txn.restartFences, makeRemoteBindKey(bind))
-	delete(h.tableBindIntents, bind.Table)
+	delete(txn.bindReplacements, key)
+	delete(txn.lockHolders[bind.Group].tab
```

**File**: `pkg/lockservice/service_remote_test.go` (modified, +675/-16)
```diff
@@ -31,6 +31,7 @@ import (
 	moruntime "github.com/matrixorigin/matrixone/pkg/common/runtime"
 	"github.com/matrixorigin/matrixone/pkg/defines"
 	pb "github.com/matrixorigin/matrixone/pkg/pb/lock"
+	"github.com/matrixorigin/matrixone/pkg/pb/metadata"
 	"github.com/matrixorigin/matrixone/pkg/pb/timestamp"
 	"github.com/matrixorigin/matrixone/pkg/util/toml"
 	"github.com/stretchr/testify/assert"
@@ -3330,6 +3331,523 @@ func TestAsyncRemoteLockCompletionUsesPooledRequestSnapshot(t *testing.T) {
 	)
 }
 
+// The first lookup returns a stale address only after a second transaction
+// has refreshed the table. No request should reach that address.
+type delayedOwnerDiscovery struct {
+	clusterservice.MOCluster
+	waiting atomic.Bool
+	arrived chan struct{}
+	resume  chan struct{}
+}
+
+func (d *delayedOwnerDiscovery) GetCNServiceWithoutWorkingState(sel clusterservice.Selector, apply func(metadata.CNService) bool) {
+	if d.waiting.CompareAndSwap(false, true) {
+		close(d.arrived)
+		<-d.resume
+		apply(metadata.CNService{ServiceID: "removed", LockServiceAddress: "stale-address"})
+		return
+	}
+	d.MOCluster.GetCNServiceWithoutWorkingState(sel, apply)
+}
+
+type staleOwnerTransport struct {
+	morpc.RPCClient
+	sent atomic.Bool
+}
+
+func (c *staleOwnerTransport) Send(ctx context.Context, addr string, msg morpc.Message) (*morpc.Future, error) {
+	if addr == "stale-address" {
+		c.sent.Store(true)
+		return nil, syscall.ECONNRESET
+	}
+	return c.RPCClient.Send(ctx, addr, msg)
+}
+
+func TestConcurrentFirstLocksAfterOwnerRemoval(t *testing.T) {
+	runLockServiceTests(t, []string{"survivor"}, func(alloc *lockTableAllocator, services []*service) {
+		s := services[0]
+		const table = uint64(2)
+		removed := getServiceIdentifier("removed", time.Now().UnixNano())
+		old := alloc.Get(removed, 0, table, table, pb.Sharding_None)
+		remote := s.createLockTableByBind(old).(*remoteLockTable)
+		c := remote.client.(*client)
+		d := &delayedOwnerDiscovery{MOCluster: c.cluster, arrived: make(chan struct{}), resume: make(chan struct{})}
+		transport := &staleOwnerTransport{RPCClient: c.client}
+		remote.client = &client{service: c.service, logger: c.logger, cluster: d, client: transport}
+		s.tableGroups.set(0, table, remote)
+		alloc.disableTableBinds(alloc.getServiceBinds(removed))
+
+		ctx, cancel := context.WithTimeout(t.Context(), 10*time.Second)
+		defer cancel()
+		lock := func(id string) error {
+			_, err := s.Lock(ctx, table, [][]byte{[]byte(id)}, []byte(id), newTestRowSharedOptions())
+			return err
+		}
+		for _, id := range []string{"slow", "fast"} {
+			defer func() { assert.NoError(t, s.Unlock(ctx, []byte(id), timestamp.Timestamp{})) }()
+		}
+		done := make(chan error, 1)
+		go func() { done <- lock("slow") }()
+		select {
+		case <-d.arrived:
+		case <-ctx.Done():
+			close(d.resume)
+			t.Fatal(ctx.Err())
+		}
+		fast := lock("fast")
+		close(d.resume)
+		slow := <-done
+		require.False(t, transport.sent.Load())
+		require.Same(t, ErrLockRouteRefreshed, fast)
+		require.Same(t, ErrLockRouteRefreshed, slow)
+		require.NoError(t, lock("fast"))
+		require.NoError(t, lock("slow"))
+	})
+}
+
+// Publication and dispatch must have exactly one winner. Once dispatch wins,
+// even a lost reply needs an unlock route to the original owner.
+func TestFirstLockDispatchFence(t *testing.T) {
+	for _, owner := range []string{"owner", "replacement", "missing"} {
+		for _, timing := range []string{"before-send", "during-send", "after-send"} {
+			t.Run(owner+"/"+timing, func(t *testing.T) {
+				id := []byte("dispatch")
+				txn := newActiveTxn(id, string(id), newFixedSlicePool(8), "")
+				defer reuse.Free(txn, nil)
+				old := pb.LockTable{ServiceID: getServiceIdentifier("owner", 1700000000000000000), Table: 1, Version: 1, Valid: true}
+				next := old
+				next.ServiceID = getServiceIdentifier(owner, 1700000000000000001)
+				next.Version++
+				txn.Lock()
+				require.True(t, txn.lockTableBindTouched(old))
+				_, cancel := context.WithCancel(t.Context())
+				defer cancel()
+				txn.startBindRPCLocked(old, bindUnsent, cancel)
+				txn.Unlock()
+				if timing != "before-send" {
+					require.True(t, txn.canSendBind(old))
+					if timing == "after-send" {
+						txn.markBindSubmitted(old, getLogger(""))
+					}
+				}
+				var fenced bool
+				if owner == "missing" {
+					txn.Lock()
+					fenced = txn.fenceByExactBindLocked(old, remoteBindKey{}, getLogger(""))
+					txn.Unlock()
+				} else {
+					fenced = txn.fenceByBindChanged(next, getLogger(""))
+				}
+				if timing == "before-send" {
+					require.False(t, fenced)
+					require.False(t, txn.canSendBind(old))
+					txn.Lock()
+					defer txn.Unlock()
+					require.False(t, txn.fenceByExactBindLocked(old, makeRemoteBindKey(next), getLogger("")))
+					return
+				}
+				if timing == "during-send" {
+					require.False(t, fenced)
+					txn.markBindSubmitted(old, getLogger(""))
+				}
+				txn.Lock()
+				defer txn.Unlock()
+				require.Equal(t, owner == "missing", txn.bindCh
```

**File**: `pkg/lockservice/txn.go` (modified, +205/-74)
```diff
@@ -20,6 +20,7 @@ import (
 	"fmt"
 	"sync"
 	"sync/atomic"
+	"time"
 
 	"github.com/matrixorigin/matrixone/pkg/common/log"
 	"github.com/matrixorigin/matrixone/pkg/common/moerr"
@@ -45,21 +46,46 @@ type tableLockHolder struct {
 	// for remote, uncertain, Shared or sharded ownership. Keeping them inline
 	// doubles the common holder allocation size and regresses Lock+Unlock.
 	extra *tableLockHolderExtra
-	// tableBindIntents is common admission bookkeeping and remains inline.
+	// Store intents by value, without a separate heap object per table.
 	tableBindIntents map[uint64]bindIntent
 }
 
 // A bind intent is owned by one transaction and table. Only the first
 // outstanding remote RPC can prove that the intent never became a grant.
 type bindIntent struct {
-	pb.LockTable
-	shared        bool
-	awaitingReply bool
-}
+	key       remoteBindKey
+	valid     bool
+	shared    bool
+	phase     bindRPCPhase
+	cancelRPC context.CancelFunc
+}
+
+// The key already contains the entire bind identity. Keep validity separate:
+// it is part of the snapshot, but must not affect route identity.
+func (intent bindIntent) bind() pb.LockTable {
+	return pb.LockTable{
+		Group:       intent.key.group,
+		Table:       intent.key.table,
+		OriginTable: intent.key.originTable,
+		Sharding:    intent.key.sharding,
+		ServiceID:   intent.key.serviceID,
+		Version:     intent.key.version,
+		AllocatorID: intent.key.allocatorID,
+		Valid:       intent.valid,
+	}
+}
+
+type bindRPCPhase uint8
+
+const (
+	bindIdle      bindRPCPhase = iota
+	bindUnsent                 // no accepted RPC, including discovery and rejected requests
+	bindSubmitted              // MORPC accepted the request and the reply is outstanding
+)
 
 func (h *tableLockHolder) intentBind(table uint64) (pb.LockTable, bool) {
 	intent, ok := h.tableBindIntents[table]
-	return intent.LockTable, ok
+	return intent.bind(), ok
 }
 
 type tableLockHolderExtra struct {
@@ -174,9 +200,14 @@ type activeTxn struct {
 	// cleanup while holding bindChangeMu.
 	closing atomic.Bool
 
-	// Only restart redirects need generation evidence. Keep it out of the
+	// Record revoked routes and their first known replacements. Keep this out of the
 	// per-table intent value so ordinary lock maps stay in their size class.
-	restartFences map[remoteBindKey]remoteBindKey
+	bindReplacements map[remoteBindKey]remoteBindKey
+
+	// Index granted remote binds by CN UUID across tables and groups.
+	// Keep the common single-owner case allocation-free.
+	firstRemoteOwner  string
+	otherRemoteOwners map[string]string
 
 	// test-only hook: called before lockAdded; return non-nil to abort
 	beforeLockAdded func(txnID []byte, locks [][]byte) error
@@ -1065,7 +1096,7 @@ func (txn *activeTxn) lockTableBindTouched(bind pb.LockTable) bool {
 	if _, ok := h.tableBindIntents[bind.Table]; ok {
 		return false
 	}
-	h.tableBindIntents[bind.Table] = bindIntent{LockTable: bind}
+	h.tableBindIntents[bind.Table] = bindIntent{key: makeRemoteBindKey(bind), valid: bind.Valid}
 	return true
 }
 
@@ -1079,9 +1110,9 @@ func (txn *activeTxn) iterLockTableBindsLocked(
 		for table, bind := range h.tableBinds {
 			fn(group, table, bind)
 		}
-		for table, bind := range h.tableBindIntents {
+		for table, intent := range h.tableBindIntents {
 			if _, ok := h.tableBinds[table]; !ok {
-				fn(group, table, bind.LockTable)
+				fn(group, table, intent.bind())
 			}
 		}
 	}
@@ -1360,7 +1391,9 @@ func (txn *activeTxn) reset() {
 	txn.remoteService = ""
 	txn.deadlockFound = false
 	txn.bindChanged = false
-	txn.restartFences = nil
+	txn.bindReplacements = nil
+	txn.firstRemoteOwner = ""
+	txn.otherRemoteOwners = nil
 	txn.closing.Store(false)
 }
 
@@ -1398,45 +1431,135 @@ func (txn *activeTxn) markDeadlockLocked(
 	}
 }
 
-// The first ordinary RPC can defer a restart fence until its outcome is
-// known. A redirect stays pending through the allocator refresh.
-func (txn *activeTxn) setBindReplyPendingLocked(bind pb.LockTable, pending bool) {
+// Only this request's private intent can be retired. Called under txn's mutex.
+func (txn *activeTxn) privateBindIntentLocked(bind pb.LockTable) bool {
+	h := txn.lockHolders[bind.Group]
+	intent, ok := h.tableBindIntents[bind.Table]
+	if !ok || intent.key != makeRemoteBindKey(bind) || intent.shared || txn.closing.Load() {
+		return false
+	}
+	_, held := h.tableBinds[bind.Table]
+	return !held && !txn.isRemoteUnlockRequiredLocked(bind.Group, bind.Table)
+}
+
+// Store only the current RPC's cancellation handle. The exclusive fallback
+// shares its deadline with the original writer-fair attempt.
+func (txn *activeTxn) startBindRPCLocked(bind pb.LockTable, phase bindRPCPhase, cancel context.CancelFunc) {
 	h := txn.lockHolders[bind.Group]
 	intent := h.tableBindIntents[bind.Table]
-	intent.awaitingReply = pending
+	intent.phase, intent.cancelRPC = phase, cancel
 	h.tableBindIntents[bind.Table] = intent
 }
 
-// A grant or ambiguous outcome cannot discharge a deferred restart fence
```

**File**: `pkg/lockservice/txn_test.go` (modified, +18/-8)
```diff
@@ -561,17 +561,25 @@ func TestLockTableBindTouchedTracksFenceIntentOnly(t *testing.T) {
 		txn := newActiveTxn(id, string(id), fsp, "")
 		defer reuse.Free(txn, nil)
 
-		bind := pb.LockTable{Group: 0, Table: 1, ServiceID: "s1", Version: 1}
-		assert.True(t, txn.lockTableBindTouched(bind))
-		assert.False(t, txn.lockTableBindTouched(bind))
-
-		h := txn.getHoldLocksLocked(bind.Group)
-		assert.Empty(t, h.tableBinds)
-		assert.Equal(t, bind, h.tableBindIntents[bind.Table].LockTable)
+		bind := pb.LockTable{
+			Table: 1, ServiceID: "s1", Version: 1, Valid: true,
+			OriginTable: 42, Sharding: pb.Sharding_ByRow, AllocatorID: "allocator",
+		}
+		otherTable, otherGroup := bind, bind
+		otherTable.Table++
+		otherGroup.Group++
+		otherGroup.Valid = false
+		binds := []pb.LockTable{bind, otherTable, otherGroup}
+		for _, current := range binds {
+			require.True(t, txn.lockTableBindTouched(current))
+			require.False(t, txn.lockTableBindTouched(current))
+			assert.Empty(t, txn.lockHolders[current.Group].tableBinds)
+		}
 
+		require.ElementsMatch(t, binds, txn.lockTableBindsLocked())
 		refs := make(map[uint32]map[uint64]uint64)
 		txn.incLockTableRef(refs, bind.ServiceID)
-		assert.Equal(t, uint64(1), refs[bind.Group][bind.Table])
+		assert.Equal(t, map[uint32]map[uint64]uint64{0: {1: 1, 2: 1}, 1: {1: 1}}, refs)
 
 		changed := bind
 		changed.Version++
@@ -580,6 +588,8 @@ func TestLockTableBindTouchedTracksFenceIntentOnly(t *testing.T) {
 
 		txn.reset()
 		assert.Empty(t, txn.lockHolders)
+		require.True(t, txn.lockTableBindTouched(changed))
+		assert.Equal(t, []pb.LockTable{changed}, txn.lockTableBindsLocked())
 	})
 }
 
```

**File**: `pkg/lockservice/types.go` (modified, +4/-0)
```diff
@@ -39,6 +39,10 @@ var (
 	ErrDeadlockCheckBusy = moerr.NewDeadlockCheckBusyNoCtx()
 	// ErrLockTableBindChanged lock table and lock service bind changed
 	ErrLockTableBindChanged = moerr.NewLockTableBindChangedNoCtx()
+	// ErrLockRouteRefreshed is a local retry hint for a first lock that
+	// was not granted and whose route changed. Across RPC it degrades to the
+	// ordinary bind-changed error and its conservative backoff.
+	ErrLockRouteRefreshed = moerr.NewLockTableBindChangedNoCtx()
 	// ErrLockTableNotFound lock table not found on remote lock service
 	ErrLockTableNotFound = moerr.NewLockTableNotFoundNoCtx()
 	// ErrLockConflict lock option conflict
```

---

### Incident Patch 3: `924ebcfc` (2026-12-19)
**Commit Message**: fix(frontend): write SELECT INTO OUTFILE during EXPLAIN ANALYZE (#34885)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Fixes #34746

## What this PR does / why we need it:

EXPLAIN ANALYZE runs the inner SELECT but discarded its batches, so INTO
OUTFILE never wrote the requested file. Prepared statements also expose
the wrapped SELECT only after compilation.

Use the same export setup, path checks and cleanup as a direct SELECT.
Send the inner batches to the file and keep the EXPLAIN statistics as
the only client result. Plain EXPLAIN still creates no file.

Mark the first export batch as published before writing it. If the write
fails after emitting part of the file, sequence retry must decline
replay to avoid duplicate rows. A nil batch or an EXPLAIN ANALYZE
without OUTFILE leaves the publication flag unset.

Validation on `021c9b37ec8b80720bd28042d4b6861d9eec1877`

- The new regression failed before the fix on both successful export and
write failure. All four cases passed after the fix, including the nil
batch and no-OUTFILE controls. Sequen

**File**: `pkg/frontend/computation_wrapper.go` (modified, +19/-3)
```diff
@@ -3306,16 +3306,32 @@ func siriusStatementSelected(sql string, stmt tree.Statement) bool {
 // EXPLAIN ANALYZE and EXPLAIN PHYPLAN execute the inner query only to collect
 // runtime data. Their result rows are constructed by the frontend after the
 // pipeline finishes, so inner-query batches must never reach the client output
-// callback. Apply the same rule both when compiling a fresh pipeline and when
-// resetting a cached prepared pipeline for another execution.
+// callback. EXPLAIN ANALYZE SELECT INTO OUTFILE diverts those batches to its
+// statement-scoped export owner instead. Apply the same rule both when compiling
+// a fresh pipeline and when resetting a cached prepared pipeline for another execution.
 func compileOutputCallback(
 	execCtx *ExecCtx,
 	ses FeSession,
 	stmt tree.Statement,
 	fill func(*batch.Batch, *perfcounter.CounterSet) error,
 ) func(*batch.Batch, *perfcounter.CounterSet) error {
 	switch stmt.(type) {
-	case *tree.ExplainAnalyze, *tree.ExplainPhyPlan:
+	case *tree.ExplainAnalyze:
+		return func(bat *batch.Batch, crs *perfcounter.CounterSet) error {
+			if bat == nil {
+				return nil
+			}
+			if session, ok := ses.(*Session); ok {
+				if ep := session.GetExportConfig(); ep.needExportToFile() {
+					// The export file is an externally visible result prefix. Publish
+					// before writing so sequence retry cannot replay partial output.
+					markSequenceRetryPublished(execCtx)
+					return ep.Write(execCtx, crs, bat)
+				}
+			}
+			return nil
+		}
+	case *tree.ExplainPhyPlan:
 		return func(*batch.Batch, *perfcounter.CounterSet) error { return nil }
 	default:
 		return selectIntoUserVariablesOutputCallback(execCtx, ses, stmt, fill)
```

**File**: `pkg/frontend/explain_analyze_outfile_test.go` (added, +406/-0)
```diff
@@ -0,0 +1,406 @@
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
+	"errors"
+	"os"
+	"path/filepath"
+	"strings"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+
+	"github.com/matrixorigin/matrixone/pkg/container/batch"
+	"github.com/matrixorigin/matrixone/pkg/container/types"
+	"github.com/matrixorigin/matrixone/pkg/container/vector"
+	"github.com/matrixorigin/matrixone/pkg/pb/plan"
+	"github.com/matrixorigin/matrixone/pkg/perfcounter"
+	"github.com/matrixorigin/matrixone/pkg/sql/parsers/tree"
+	"github.com/matrixorigin/matrixone/pkg/vm/process"
+)
+
+type explainOutfileTestWriter struct {
+	testMysqlWriter
+	rows      []string
+	otherRows int
+	eof       int
+}
+
+func (w *explainOutfileTestWriter) WriteLengthEncodedNumber(uint64) error { return nil }
+
+func (w *explainOutfileTestWriter) WriteColumnDef(context.Context, Column, int) error {
+	return nil
+}
+
+func (w *explainOutfileTestWriter) WriteEOFIFAndNoFlush(uint16, uint16) error { return nil }
+
+func (w *explainOutfileTestWriter) WriteEOFOrOK(uint16, uint16) error {
+	w.eof++
+	return nil
+}
+
+func (w *explainOutfileTestWriter) Write(_ *ExecCtx, _ *perfcounter.CounterSet, bat *batch.Batch) error {
+	if bat == nil {
+		return nil
+	}
+	if len(bat.Vecs) == 1 && bat.Vecs[0].GetType().Oid == types.T_varchar {
+		for row := range bat.RowCount() {
+			w.rows = append(w.rows, string(bat.Vecs[0].GetBytesAt(row)))
+		}
+		return nil
+	}
+	w.otherRows += bat.RowCount()
+	return nil
+}
+
+func newExplainOutfileBatch(t *testing.T, ses *Session) *batch.Batch {
+	t.Helper()
+	bat := batch.NewWithSize(1)
+	bat.Vecs[0] = vector.NewVec(types.T_int64.ToType(), ses.pool)
+	for _, value := range []int64{1, 2, 3} {
+		require.NoError(t, vector.AppendFixed(bat.Vecs[0], value, false, ses.pool))
+	}
+	bat.SetRowCount(3)
+	t.Cleanup(func() { bat.Clean(ses.pool) })
+	return bat
+}
+
+func newExplainOutfileContext(
+	t *testing.T,
+	cfg *tree.ExportParam,
+) (*Session, *ExecCtx, *ExportConfig, *explainOutfileTestWriter) {
+	t.Helper()
+	ses := newValidateSession(t)
+	ses.pool = ses.proc.Mp()
+	ses.proc.Base.TxnOperator = newTestTxnOp()
+	ses.txnHandler = &TxnHandler{}
+	ses.SetMysqlResultSet(&MysqlResultSet{})
+	writer := &explainOutfileTestWriter{}
+	resper := NewMysqlResp(writer)
+	resper.binWr = nil
+	ses.respr = resper
+
+	selectStmt := &tree.Select{}
+	if cfg != nil {
+		selectStmt.Ep = cfg
+		ses.InitExportConfig(cfg)
+	}
+	stmt := tree.NewExplainAnalyze(selectStmt, "text")
+	stmt.Options = []tree.OptionElem{tree.MakeOptionElem(tree.AnalyzeOption, "true")}
+	queryPlan := newResultColumnTestPlan(1)
+	queryPlan.GetQuery().Nodes[0].AnalyzeInfo = &plan.AnalyzeInfo{InputRows: 3, OutputRows: 3}
+	execCtx := &ExecCtx{
+		reqCtx:     context.Background(),
+		ses:        ses,
+		proc:       ses.proc,
+		stmt:       stmt,
+		cw:         &TxnComputationWrapper{stmt: stmt, plan: queryPlan},
+		resper:     resper,
+		input:      &UserInput{},
+		isLastStmt: true,
+	}
+	source := newExplainOutfileBatch(t, ses)
+	execCtx.runner = exportStatusRunner{run: func() error {
+		return compileOutputCallback(execCtx, ses, stmt, nil)(source, nil)
+	}}
+	ep := ses.GetExportConfig()
+	t.Cleanup(func() {
+		if ep != nil && ep.ctx != nil {
+			ep.Close()
+		}
+		ses.ClearExportParam()
+	})
+	return ses, execCtx, ep, writer
+}
+
+func requireExportFinished(t *testing.T, ep *ExportConfig) {
+	t.Helper()
+	require.NotNil(t, ep)
+	require.Nil(t, ep.ctx)
+	require.Nil(t, ep.mrs)
+	require.Nil(t, ep.ByteChan)
+	require.Nil(t, ep.BatchMap)
+	require.Nil(t, ep.AsyncWriter)
+	require.Nil(t, ep.AsyncGroup)
+}
+
+func runDirectSelectOutfile(t *testing.T, cfg *tree.ExportParam) []byte {
+	t.Helper()
+	ses := newValidateSession(t)
+	ses.pool = ses.proc.Mp()
+	ses.SetMysqlResultSet(&MysqlResultSet{})
+	ses.InitExportConfig(cfg)
+	ep := ses.GetExportConfig()
+	t.Cleanup(func() {
+		if ep.ctx != nil {
+			ep.Close()
+		}
+		ses.ClearExportParam()
+	})
+	column := &MysqlColumn{}
+	column.SetName("id")
+	column.SetColumnType(11)
+	writer := &explainOutfileTestWriter{}
+	resper := NewMysqlResp(writer)
+	resper.binWr = nil
+	execCtx := &ExecCtx{
+		reqCtx: context.Background(),
+		ses:    ses,
+		proc:   ses.proc,
+		stmt:   &tree.Select{Ep: cfg},
+		cw:     exportStatusColumns{columns: []interface{}{column}},
+		resper: resper,
+	}
+	source := newExplainOutfileBatch(t, ses)
+	execCtx.runner = exportStatusRunner{run: f
```

**File**: `pkg/frontend/mysql_cmd_executor.go` (modified, +55/-15)
```diff
@@ -6568,6 +6568,42 @@ func dispatchStmt(ses FeSession,
 	}
 }
 
+func statementExportParam(stmt tree.Statement) *tree.ExportParam {
+	switch st := stmt.(type) {
+	case *tree.Select:
+		return st.Ep
+	case *tree.ExplainAnalyze:
+		if selectStmt, ok := st.Statement.(*tree.Select); ok {
+			return selectStmt.Ep
+		}
+	}
+	return nil
+}
+
+// initStatementExport admits and initializes the statement-scoped export owner.
+// The caller defers the returned cleanup for the rest of statement execution.
+func initStatementExport(ses *Session, execCtx *ExecCtx) (cleanup func(), err error) {
+	ep := statementExportParam(execCtx.stmt)
+	if ep == nil {
+		return nil, nil
+	}
+	if getPu(ses.GetService()).SV.DisableSelectInto {
+		return nil, moerr.NewSyntaxError(execCtx.reqCtx, "Unsupport select statement")
+	}
+	ses.InitExportConfig(ep)
+	initialized := false
+	defer func() {
+		if !initialized {
+			ses.ClearExportParam()
+		}
+	}()
+	if err = doCheckFilePath(execCtx.reqCtx, ses, ep); err != nil {
+		return nil, err
+	}
+	initialized = true
+	return ses.ClearExportParam, nil
+}
+
 func executeStmt(ses *Session,
 	execCtx *ExecCtx,
 ) (err error) {
@@ -6592,22 +6628,15 @@ func executeStmt(ses *Session,
 		//in the computation engine
 	}
 
+	clearExport, err := initStatementExport(ses, execCtx)
+	if err != nil {
+		return err
+	}
+	if clearExport != nil {
+		defer clearExport()
+	}
+
 	switch st := execCtx.stmt.(type) {
-	case *tree.Select:
-		if st.Ep != nil {
-			if getPu(ses.GetService()).SV.DisableSelectInto {
-				err = moerr.NewSyntaxError(execCtx.reqCtx, "Unsupport select statement")
-				return
-			}
-			ses.InitExportConfig(st.Ep)
-			defer func() {
-				ses.ClearExportParam()
-			}()
-			err = doCheckFilePath(execCtx.reqCtx, ses, st.Ep)
-			if err != nil {
-				return
-			}
-		}
 	case *tree.CreateDatabase:
 		err = inputNameIsInvalid(execCtx.reqCtx, string(st.Name))
 		if err != nil {
@@ -6689,6 +6718,17 @@ func executeStmt(ses *Session,
 	// cw.Compile may rewrite the stmt in the EXECUTE statement, we fetch the latest version
 	//need to check again.
 	execCtx.stmt = execCtx.cw.GetAst()
+	if ses.GetExportConfig() == nil {
+		// A prepared EXECUTE exposes its wrapped statement only after Compile.
+		// Admit and initialize its export owner before any pipeline can run.
+		clearExport, err = initStatementExport(ses, execCtx)
+		if err != nil {
+			return err
+		}
+		if clearExport != nil {
+			defer clearExport()
+		}
+	}
 	switch execCtx.stmt.StmtKind().ExecLocation() {
 	case tree.EXEC_IN_FRONTEND:
 		_, err = execInFrontend(ses, execCtx)
```

**File**: `pkg/frontend/result_row_stmt.go` (modified, +21/-0)
```diff
@@ -551,6 +551,21 @@ func executeResultRowStmt(ses *Session, execCtx *ExecCtx) (err error) {
 		}
 
 	case *tree.ExplainAnalyze, *tree.ExplainPhyPlan:
+		var ep *ExportConfig
+		exportCompleted := false
+		if _, ok := statement.(*tree.ExplainAnalyze); ok {
+			ep = ses.GetExportConfig()
+			if ep.needExportToFile() {
+				defer func() {
+					err = finishStatementExport(ses, ep, exportCompleted, err)
+				}()
+				// Keep export metadata separate from the EXPLAIN result schema.
+				if err = openStatementExport(ses, execCtx, &MysqlResultSet{}); err != nil {
+					return
+				}
+			}
+		}
+
 		query := execCtx.cw.Plan().GetQuery()
 		var reqCtx = execCtx.reqCtx
 		var txnHaveDDL bool
@@ -595,6 +610,12 @@ func executeResultRowStmt(ses *Session, execCtx *ExecCtx) (err error) {
 		if _, err = execCtx.runner.Run(0); err != nil {
 			return
 		}
+		if ep.needExportToFile() {
+			if err = exportAllDataFromBatches(ep); err != nil {
+				return
+			}
+			exportCompleted = true
+		}
 
 		// only log if run time is longer than 1s
 		if time.Since(runBegin) > time.Second {
```

**File**: `pkg/frontend/status_stmt.go` (modified, +48/-38)
```diff
@@ -55,11 +55,56 @@ func grantDatabaseOwnershipAfterCreate(
 	})
 }
 
+// openStatementExport initializes the export owner with the wrapped query's
+// schema. The caller supplies mrs because EXPLAIN has a distinct client schema.
+func openStatementExport(ses *Session, execCtx *ExecCtx, mrs *MysqlResultSet) (err error) {
+	ep := ses.GetExportConfig()
+	columns, err := execCtx.cw.GetColumns(execCtx.reqCtx)
+	if err != nil {
+		ses.Error(execCtx.reqCtx,
+			"Failed to get columns from computation handler",
+			zap.Error(err))
+		return err
+	}
+	for _, c := range columns {
+		mysqlc := c.(Column)
+		mrs.AddColumn(mysqlc)
+	}
+	freezeResultMetadata(execCtx.runner)
+
+	ep.DefaultBufSize = getPu(ses.GetService()).SV.ExportDataDefaultFlushSize
+	initExportFileParam(ep, mrs)
+	ep.mrs = mrs
+	ep.ctx = execCtx.reqCtx
+	ep.init()
+	ep.service = ses.GetService()
+	return openNewFile(ep.ctx, ep, mrs)
+}
+
+// finishStatementExport is the sole terminal owner for a statement export.
+func finishStatementExport(ses *Session, ep *ExportConfig, completed bool, err error) error {
+	// A producer panic skips the ordered drain. Abort before joining abandoned
+	// publishers; the panic continues to the outer recovery boundary.
+	cause := err
+	if !completed && cause == nil {
+		cause = context.Canceled
+	}
+	err = ep.finish(cause)
+	if ep.auditEnabled && ses.tStmt != nil {
+		ses.tStmt.UpdateOutfileReceipt(
+			outfileFormat(ep.userConfig),
+			ep.auditBytesWritten,
+			ep.auditRowsWritten,
+			completed && err == nil,
+		)
+	}
+	return err
+}
+
 // executeStatusStmt run the statement that responses status t
 func executeStatusStmt(ses *Session, execCtx *ExecCtx) (err error) {
 	var loadLocalErrGroup *errgroup.Group
 	var loadLocalWaited bool
-	var columns []interface{}
 
 	mrs := ses.GetMysqlResultSet()
 	ep := ses.GetExportConfig()
@@ -137,44 +182,9 @@ func executeStatusStmt(ses *Session, execCtx *ExecCtx) (err error) {
 		if ep.needExportToFile() {
 			exportCompleted := false
 			defer func() {
-				// A producer panic skips the ordered drain. Abort before joining
-				// abandoned publishers; the panic continues to the existing outer
-				// recovery boundary without changing its payload.
-				cause := err
-				if !exportCompleted && cause == nil {
-					cause = context.Canceled
-				}
-				err = ep.finish(cause)
-				if ep.auditEnabled && ses.tStmt != nil {
-					ses.tStmt.UpdateOutfileReceipt(
-						outfileFormat(ep.userConfig),
-						ep.auditBytesWritten,
-						ep.auditRowsWritten,
-						exportCompleted && err == nil,
-					)
-				}
+				err = finishStatementExport(ses, ep, exportCompleted, err)
 			}()
-			columns, err = execCtx.cw.GetColumns(execCtx.reqCtx)
-			if err != nil {
-				ses.Error(execCtx.reqCtx,
-					"Failed to get columns from computation handler",
-					zap.Error(err))
-				return
-			}
-			for _, c := range columns {
-				mysqlc := c.(Column)
-				mrs.AddColumn(mysqlc)
-			}
-			freezeResultMetadata(execCtx.runner)
-
-			// open new file
-			ep.DefaultBufSize = getPu(ses.GetService()).SV.ExportDataDefaultFlushSize
-			initExportFileParam(ep, mrs)
-			ep.mrs = mrs
-			ep.ctx = execCtx.reqCtx
-			ep.init()
-			ep.service = ses.GetService()
-			if err = openNewFile(ep.ctx, ep, mrs); err != nil {
+			if err = openStatementExport(ses, execCtx, mrs); err != nil {
 				return
 			}
 
```

**File**: `pkg/tests/issues/export_lifecycle_test.go` (modified, +94/-0)
```diff
@@ -29,6 +29,33 @@ import (
 	"time"
 )
 
+func readExportLifecycleCSV(t *testing.T, path string) ([]byte, [][]string) {
+	t.Helper()
+	contents, err := os.ReadFile(path)
+	require.NoError(t, err)
+	rows, err := csv.NewReader(strings.NewReader(string(contents))).ReadAll()
+	require.NoError(t, err)
+	return contents, rows
+}
+
+func queryExportLifecyclePlan(t *testing.T, query func() (*sql.Rows, error)) []string {
+	t.Helper()
+	rows, err := query()
+	require.NoError(t, err)
+	defer rows.Close()
+	columns, err := rows.Columns()
+	require.NoError(t, err)
+	require.Len(t, columns, 1, "inner SELECT columns must not leak into the EXPLAIN response")
+	var lines []string
+	for rows.Next() {
+		var line string
+		require.NoError(t, rows.Scan(&line))
+		lines = append(lines, line)
+	}
+	require.NoError(t, rows.Err())
+	return lines
+}
+
 // Public SQL control for successful content, destination failure and session reuse.
 // Cancellation phase synchronization is covered in frontend's real statement tests.
 func TestExportLifecyclePublicSQL(t *testing.T) {
@@ -75,5 +102,72 @@ func TestExportLifecyclePublicSQL(t *testing.T) {
 		var count int
 		require.NoError(t, conn.QueryRowContext(ctx, "select count(*) from t").Scan(&count))
 		require.Equal(t, 2, count)
+
+		mustExec(t, ctx, conn, "create table explain_base(id int primary key, note varchar(16))")
+		mustExec(t, ctx, conn, "insert into explain_base values (1,'a'),(2,'b'),(3,'c')")
+		for round := 0; round < 2; round++ {
+			roundDir := t.TempDir()
+			plainPath := filepath.Join(roundDir, "plain.csv")
+			directPath := filepath.Join(roundDir, "direct.csv")
+			analyzePath := filepath.Join(roundDir, "analyze.csv")
+			textPreparePath := filepath.Join(roundDir, "text-prepare.csv")
+			binaryPreparePath := filepath.Join(roundDir, "binary-prepare.csv")
+			analyzeSQL := func(path string) string {
+				return fmt.Sprintf("explain analyze select id,note into outfile '%s' from explain_base where id<=3 order by id", path)
+			}
+
+			plainLines := queryExportLifecyclePlan(t, func() (*sql.Rows, error) {
+				return conn.QueryContext(ctx, fmt.Sprintf("explain select id,note into outfile '%s' from explain_base where id<=3 order by id", plainPath))
+			})
+			require.NotEmpty(t, plainLines)
+			require.NoFileExists(t, plainPath)
+
+			mustExec(t, ctx, conn, fmt.Sprintf("select id,note into outfile '%s' from explain_base where id<=3 order by id", directPath))
+			wantBytes, wantRows := readExportLifecycleCSV(t, directPath)
+			require.Equal(t, [][]string{{"id", "note"}, {"1", "a"}, {"2", "b"}, {"3", "c"}}, wantRows)
+			checkAnalyze := func(lines []string, path string) {
+				require.NotEmpty(t, lines)
+				require.Contains(t, strings.Join(lines, "\n"), "outputRows=3")
+				for _, line := range lines {
+					for _, innerValue := range []string{"1", "2", "3", "a", "b", "c"} {
+						require.NotEqual(t, innerValue, line, "inner SELECT row leaked into EXPLAIN response")
+					}
+				}
+				gotBytes, gotRows := readExportLifecycleCSV(t, path)
+				require.Equal(t, wantBytes, gotBytes)
+				require.Equal(t, wantRows, gotRows)
+			}
+			checkAnalyze(queryExportLifecyclePlan(t, func() (*sql.Rows, error) {
+				return conn.QueryContext(ctx, analyzeSQL(analyzePath))
+			}), analyzePath)
+
+			prepareName := fmt.Sprintf("explain_outfile_%d", round)
+			prepareSQL := strings.ReplaceAll(analyzeSQL(textPreparePath), "'", "''")
+			mustExec(t, ctx, conn, fmt.Sprintf("prepare %s from '%s'", prepareName, prepareSQL))
+			func() {
+				defer func() {
+					cleanupCtx, cleanupCancel := context.WithTimeout(context.Background(), 10*time.Second)
+					defer cleanupCancel()
+					_, err := conn.ExecContext(cleanupCtx, "deallocate prepare "+prepareName)
+					require.NoError(t, err)
+				}()
+				checkAnalyze(queryExportLifecyclePlan(t, func() (*sql.Rows, error) {
+					return conn.QueryContext(ctx, "execute "+prepareName)
+				}), textPreparePath)
+			}()
+
+			func() {
+				stmt, err := conn.PrepareContext(ctx, analyzeSQL(binaryPreparePath))
+				require.NoError(t, err)
+				defer stmt.Close()
+				checkAnalyze(queryExportLifecyclePlan(t, func() (*sql.Rows, error) {
+					return stmt.QueryContext(ctx)
+				}), binaryPreparePath)
+			}()
+
+			var note string
+			require.NoError(t, conn.QueryRowContext(ctx, "select note from explain_base where id=3").Scan(&note))
+			require.Equal(t, "c", note)
+		}
 	})
 }
```

#### Recent Merged Pull Requests:
- **PR #35229** (2026-12-19): perf(function): scale decimal second intervals directly in DATE_ADD (@aptend)
- **PR #35227** (2026-12-19): test: isolate LogService replica replacement and deadline-sensitive CI fixtures (@XuPeng-SH)
- **PR #35224** (2026-12-19): fix(preinsert): reduce statement retries for overlapping AUTO_INCREMENT IDs across CNs (@LeftHandCold)
- **PR #35222** (2026-12-19): test(multicn): wait for committed schema changes on peer CNs in 4.2-dev (@XuPeng-SH)
- **PR #35221** (2026-12-19): fix(aggexec): drain grouped COUNT(DISTINCT) before fixed index growth exceeds the MPool limit (@LeftHandCold)
- **PR #35220** (2026-12-19): fix(plan): avoid full scans on single-row ON DUPLICATE KEY target lookups with stale stats (@LeftHandCold)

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

## X. lockservice): wait for admitted commits before rebind

**RULE**:
When implementing operations in `pkg/lockservice/lock_table_allocator.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b25bc19e`: lockservice): wait for admitted commits before rebind. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/lockservice/lock_table_allocator.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"strings"
	// Only rebinds blocked by a commit consume a slot, never ordinary GetBind requests.
	maxPendingRebinds       = 256
	rebindSlots     chan struct{}
		rebindSlots:     make(chan struct{}, maxPendingRebinds),
	req := pb.GetBindRequest{ServiceID: serviceID, Group: group, Table: tableID, OriginTable: originTableID, Sharding: sharding}
	binds := l.bindRequester(serviceID)
	for {
		bind, pending := l.registerBind(binds, req)
		if pending == nil {
			return bind
		}
		<-pending
	}
}

func (l *lockTableAllocator) bindRequester(serviceID string) *serviceBinds {
	if binds != nil {
		l.markServicePresent(serviceID)
	return binds
func (l *lockTableAllocator) FinishCommit(serviceID string, txnID []byte, binds []pb.LockTable) {
	if ok {
		c := value.(*commitCtl)
		if !c.finishCommit(util.UnsafeBytesToString(txnID), binds) {
			l.logger.Warn("finish unregistered commit",
				zap.String("serviceID", serviceID),
				zap.Binary("txn", txnID))
		}
	} else {
	state := c.beginCommitWithBinds(util.UnsafeBytesToString(txnID), commitMeta, binds)
// registerBind returns a completion signal only when reassignment must wait.
// Retry with the original requester so that retirement during the wait w
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	"github.com/matrixorigin/matrixone/pkg/common/refs"
	if binds == nil {
		return pb.LockTable{}
	l.markServicePresent(serviceID)
	return l.registerBind(binds, group, tableID, originTableID, sharding)
func (l *lockTableAllocator) FinishCommit(serviceID string, txnID []byte) {
	if !ok {
		return
	}
	c := value.(*commitCtl)
	if !c.finishCommit(util.UnsafeBytesToString(txnID)) {
		l.logger.Warn("finish unregistered commit",
			zap.String("serviceID", serviceID),
			zap.Binary("txn", txnID))
	state := c.beginCommit(util.UnsafeBytesToString(txnID), commitMeta)
func (l *lockTableAllocator) registerBind(
	binds *serviceBinds,
	group uint32,
	tableID uint64,
	originTableID uint64,
	sharding pb.Sharding) pb.LockTable {
	// GetBind's admission check and Get are separate calls. A drain or
	// retirement may have won between them; never return even an existing
	// binding through that stale request.
	if l.mu.services[binds.serviceID] != binds ||
		return pb.LockTable{}

	if old, ok := l.getLockTablesLocked(group)[tableID]; ok {
		return l.tryRebindLocked(binds, group, old, tableID)
	return l.createBindLocked(binds, group, tableID, originTableID, sharding)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b25bc19e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
