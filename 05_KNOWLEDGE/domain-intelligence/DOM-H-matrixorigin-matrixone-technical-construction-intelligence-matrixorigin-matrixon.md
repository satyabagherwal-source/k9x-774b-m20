# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: matrixorigin/matrixone Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin/matrixone",
  "source_url": "https://github.com/matrixorigin/matrixone",
  "source_version": "f0266339",
  "license": "Apache-2.0",
  "timestamp": "2027-01-02T01:26:30.253Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-matrixorigin-matrixone",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin/matrixone](https://github.com/matrixorigin/matrixone) (Revision: `f0266339`).  
> **License**: Apache-2.0 | **Timestamp**: `2027-01-02T01:26:30.253Z`  
> **Learning ID**: `learn-github-matrixorigin-matrixone`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), B (Product Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin/matrixone:

# Forensic Learning Record (Deep Inspection): matrixorigin/matrixone

> **Canonical Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2027-01-02T01:26:27.710Z  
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

### Incident Patch 1: `70e3b3c6` (2027-01-01)
**Commit Message**: fix(system,fulltext2): harden load budget, V6 decode bounds, INCLUDE metadata, datalink errors, and deep pagination (#37199)

## What type of PR is this?

- [x] BUG

## Which issue(s) this PR fixes:

issue #36819

## What this PR does / why we need it:

Hardens five `FULLTEXT2` boundary, codec, schema-metadata, datalink
error-classification, and deep-pagination defects on `main` (Refs
#36510, #36521; separate `4.2-dev` tracking in #37106).

### Changes

1. **Saturating memory budget & cgroup quota normalization
(`pkg/common/system/system.go`, `pkg/fulltext2/storage.go`)**:
- Forward-ports saturating `availHeapBudget()` and pre-multiply `ndoc`
overflow checks from `4.2-dev` `#36521` into
`checkBaseLoadBudgetWithMem` and `tailLoadBudget`, preventing
`MemoryTotal() == 0` underflow and `int64` multiplication wraparound.
- Normalizes cgroup v1 `PAGE_COUNTER_MAX` sentinel values across 4/16/64
KiB page sizes, saturates `MemoryAvailable()` against `uint64`
underflow, and preserves a known container quota on transient cgroup
read errors or `limit <= 0`.
2. **V6 `docmap` / `INCLUDE` / CDC pre-allocation bounds & WAND
partial-decode error propagation (`pkg/fulltext2/serialize.go`,
`segment.g

**File**: `pkg/common/system/init_output_test.go` (modified, +45/-6)
```diff
@@ -76,30 +76,69 @@ func TestInitQuotaFailuresGoToStderr(t *testing.T) {
 
 	for _, tc := range []struct {
 		name    string
+		initMem uint64
 		src     quotaSources
 		want    string
 		wantCPU int32
 		wantMem uint64
 	}{
 		{
-			name: "container without controllers or host stats",
-			src:  quotaSources{inContainer: true, cpuStats: failCPU, memLimit: failMem, hostMemory: failHost},
+			name:    "container without controllers or host stats",
+			initMem: 0,
+			src:     quotaSources{inContainer: true, cpuStats: failCPU, memLimit: failMem, hostMemory: failHost},
 			want: "matrixone: failed to get cgroup cpu stats: no cgroup controller\n" +
 				"matrixone: failed to get cgroup mem limit: no cgroup controller\n" +
 				"matrixone: failed to get host memory stats: no host memory stats\n",
 			wantCPU: 3,
-			wantMem: 5,
+			wantMem: 0,
+		},
+		{
+			name:    "container without controllers falls back to host memory at init",
+			initMem: 0,
+			src:     quotaSources{inContainer: true, cpuStats: failCPU, memLimit: failMem, hostMemory: host},
+			want: "matrixone: failed to get cgroup cpu stats: no cgroup controller\n" +
+				"matrixone: failed to get cgroup mem limit: no cgroup controller\n",
+			wantCPU: 3,
+			wantMem: NormalizeMemoryCapacity(hostTotal),
 		},
 		{
-			name: "container without controllers falls back to host memory",
-			src:  quotaSources{inContainer: true, cpuStats: failCPU, memLimit: failMem, hostMemory: host},
+			name:    "container preserves known quota on transient cgroup read error",
+			initMem: 4 << 30,
+			src:     quotaSources{inContainer: true, cpuStats: failCPU, memLimit: failMem, hostMemory: host},
 			want: "matrixone: failed to get cgroup cpu stats: no cgroup controller\n" +
 				"matrixone: failed to get cgroup mem limit: no cgroup controller\n",
 			wantCPU: 3,
+			wantMem: 4 << 30,
+		},
+		{
+			name:    "container preserves known quota on zero cgroup reading",
+			initMem: 4 << 30,
+			src: quotaSources{
+				inContainer: true,
+				cpuStats:    failCPU,
+				memLimit:    func(int) (int64, error) { return 0, nil },
+				hostMemory:  host,
+			},
+			want:    "matrixone: failed to get cgroup cpu stats: no cgroup controller\n",
+			wantCPU: 3,
+			wantMem: 4 << 30,
+		},
+		{
+			name:    "container explicit unlimited cgroup falls back to host memory",
+			initMem: 4 << 30,
+			src: quotaSources{
+				inContainer: true,
+				cpuStats:    failCPU,
+				memLimit:    func(int) (int64, error) { return int64(cgroupV1Unlimited), nil },
+				hostMemory:  host,
+			},
+			want:    "matrixone: failed to get cgroup cpu stats: no cgroup controller\n",
+			wantCPU: 3,
 			wantMem: NormalizeMemoryCapacity(hostTotal),
 		},
 		{
 			name:    "host without memory stats",
+			initMem: 5,
 			src:     quotaSources{hostMemory: failHost},
 			want:    "matrixone: failed to get host memory stats: no host memory stats\n",
 			wantCPU: int32(runtime.NumCPU()),
@@ -108,7 +147,7 @@ func TestInitQuotaFailuresGoToStderr(t *testing.T) {
 	} {
 		t.Run(tc.name, func(t *testing.T) {
 			cpuNum.Store(3)
-			memoryTotal.Store(5)
+			memoryTotal.Store(tc.initMem)
 			var stderr bytes.Buffer
 			refreshQuotaConfigFrom(tc.src, stderrQuotaReport(&stderr))
 			require.Equal(t, tc.want, stderr.String())
```

**File**: `pkg/common/system/system.go` (modified, +49/-19)
```diff
@@ -105,7 +105,25 @@ func CgroupMemoryLimit() uint64 {
 // physical host cannot have a finite memory capacity anywhere near this
 // sentinel, so values at or above it are unambiguously invalid for sizing.
 func NormalizeMemoryCapacity(limit uint64) uint64 {
-	if limit == 0 || limit >= cgroupV1Unlimited {
+	return normalizeMemoryCapacity(limit, uint64(os.Getpagesize()))
+}
+
+func normalizeMemoryCapacity(limit, pageSize uint64) uint64 {
+	if limit == 0 {
+		return 0
+	}
+	if pageSize == 0 || pageSize&(pageSize-1) != 0 {
+		pageSize = 4096
+	}
+	// cgroup v1 PAGE_COUNTER_MAX in bytes is LONG_MAX rounded down to the
+	// kernel page boundary (4 KiB, 16 KiB, or 64 KiB). Cap against both
+	// the runtime page size and the 4 KiB sentinel so values at or above
+	// either unlimited marker are normalized to 0.
+	unlimited := uint64(math.MaxInt64) &^ (pageSize - 1)
+	if unlimited > cgroupV1Unlimited {
+		unlimited = cgroupV1Unlimited
+	}
+	if limit >= unlimited {
 		return 0
 	}
 	return limit
@@ -119,7 +137,7 @@ func NormalizeMemoryCapacity(limit uint64) uint64 {
 // limit, and MemoryAvailableIncludingCache's second tier still derived a budget
 // from it.
 func normalizeCgroupLimit(limit int64) uint64 {
-	if limit <= 0 || uint64(limit) >= cgroupV1Unlimited {
+	if limit <= 0 {
 		return 0
 	}
 	return NormalizeMemoryCapacity(uint64(limit))
@@ -458,7 +476,7 @@ func MemoryAvailable() uint64 {
 			logutil.Errorf("failed to get memory usage: %v", err)
 			return 0
 		}
-		return memoryTotal.Load() - uint64(used)
+		return saturatingAvailableMemory(memoryTotal.Load(), used)
 	}
 	mem, err := hostMemoryStats()
 	if err != nil {
@@ -467,6 +485,13 @@ func MemoryAvailable() uint64 {
 	return mem.Free
 }
 
+func saturatingAvailableMemory(total uint64, used int64) uint64 {
+	if used < 0 || uint64(used) >= total {
+		return 0
+	}
+	return total - uint64(used)
+}
+
 // MemoryAvailableIncludingCache returns memory that could be allocated on this
 // node after reclaiming clean file cache, without swapping anonymous memory.
 // This is the number to use for sizing bulk
@@ -793,27 +818,32 @@ func refreshQuotaConfigFrom(src quotaSources, report quotaReport) {
 			}
 		}
 		limit, err := src.memLimit(pid)
-		if err != nil {
-			report("cgroup mem limit", err)
-			if total, ok := hostMemoryTotal(); ok {
-				if normalized := NormalizeMemoryCapacity(total); normalized > 0 {
-					memoryTotal.Store(normalized)
-				}
+		if err != nil || limit <= 0 {
+			if err != nil {
+				report("cgroup mem limit", err)
 			}
-		} else {
-			if normalized := normalizeCgroupLimit(limit); normalized > 0 {
-				memoryTotal.Store(normalized)
-			} else {
-				// An unlimited cgroup is not a 9.2 EB machine. Keep the host
-				// capacity as the total so automatic consumers still have a
-				// finite sizing input; CgroupMemoryLimit independently remains
-				// zero and therefore does not impose a bound.
+			// Transient cgroup read errors and zero/negative readings must
+			// preserve an already-discovered container quota. Only fall back
+			// to host memory during initial bootstrap (memoryTotal == 0).
+			if memoryTotal.Load() == 0 {
 				if total, ok := hostMemoryTotal(); ok {
-					if effective := effectiveContainerMemoryTotal(limit, total); effective > 0 {
-						memoryTotal.Store(effective)
+					if normalized := NormalizeMemoryCapacity(total); normalized > 0 {
+						memoryTotal.CompareAndSwap(0, normalized)
 					}
 				}
 			}
+		} else if normalized := normalizeCgroupLimit(limit); normalized > 0 {
+			memoryTotal.Store(normalized)
+		} else {
+			// An unlimited cgroup is not a 9.2 EB machine. Keep the host
+			// capacity as the total so automatic consumers still have a
+			// finite sizing input; CgroupMemoryLimit independently remains
+			// zero and therefore does not impose a bound.
+			if total, ok := hostMemoryTotal(); ok {
+				if effective := effectiveContainerMemoryTotal(limit, total); effective > 0 {
+					memoryTotal.Store(effective)
+				}
+			}
 		}
 	} else {
 		cpuNum.Store(int32(runtime.NumCPU()))
```

**File**: `pkg/common/system/system_test.go` (modified, +17/-0)
```diff
@@ -656,3 +656,20 @@ func TestProcessResidentMemory(t *testing.T) {
 	require.True(t, ok)
 	require.NotZero(t, resident)
 }
+
+func TestSaturatingAvailableMemory(t *testing.T) {
+	require.Equal(t, uint64(0), saturatingAvailableMemory(8<<30, -1))
+	require.Equal(t, uint64(0), saturatingAvailableMemory(8<<30, 8<<30))
+	require.Equal(t, uint64(0), saturatingAvailableMemory(8<<30, (8<<30)+1))
+	require.Equal(t, uint64(0), saturatingAvailableMemory(0, 1024))
+	require.Equal(t, uint64(3<<30), saturatingAvailableMemory(8<<30, 5<<30))
+}
+
+func TestNormalizeMemoryCapacityPageBoundaries(t *testing.T) {
+	for _, pageSize := range []uint64{4096, 16384, 65536} {
+		sentinel := uint64(1<<63-1) &^ (pageSize - 1)
+		require.Zero(t, normalizeMemoryCapacity(sentinel, pageSize), "pageSize=%d", pageSize)
+		require.Zero(t, normalizeMemoryCapacity(uint64(1<<63-1), pageSize), "pageSize=%d", pageSize)
+		require.Equal(t, uint64(8<<30), normalizeMemoryCapacity(8<<30, pageSize), "pageSize=%d", pageSize)
+	}
+}
```

**File**: `pkg/datalink/datalink.go` (modified, +1/-1)
```diff
@@ -137,7 +137,7 @@ func readBytes(r io.ReadCloser, limit int) ([]byte, error) {
 		return nil, err
 	}
 	if len(data) > limit {
-		return nil, moerr.NewInternalErrorNoCtx("Data too long for blob")
+		return nil, moerr.NewDataTruncatedNoCtx("blob", "Data too long for blob")
 	}
 	if closeErr != nil {
 		return nil, closeErr
```

**File**: `pkg/datalink/docx/docx.go` (modified, +33/-13)
```diff
@@ -19,6 +19,7 @@ import (
 	"bufio"
 	"bytes"
 	"encoding/xml"
+	"errors"
 	"fmt"
 	"io"
 	"strings"
@@ -31,12 +32,12 @@ func ParseText(filename string) (string, error) {
 
 	doc, err := openWordFile(filename)
 	if err != nil {
-		return "", moerr.NewInternalErrorNoCtx(fmt.Sprintf("Error opening file %s - %s", filename, err))
+		return "", moerr.NewInvalidInputNoCtx(fmt.Sprintf("Error opening file %s - %s", filename, err))
 	}
 
 	docx, err := Parse(doc)
 	if err != nil {
-		return "", moerr.NewInternalErrorNoCtx(fmt.Sprintf("Error parsing %s - %s", filename, err))
+		return "", moerr.NewInvalidInputNoCtx(fmt.Sprintf("Error parsing %s - %s", filename, err))
 	}
 
 	return docx.AsText(), nil
@@ -104,7 +105,7 @@ func ParseTextFromReader(reader io.ReaderAt, size int64) (string, error) {
 
 	docx, err := Parse(doc)
 	if err != nil {
-		return "", moerr.NewInternalErrorNoCtx(fmt.Sprintf("Error parsing %s", err))
+		return "", moerr.NewInvalidInputNoCtx(fmt.Sprintf("Error parsing %s", err))
 	}
 
 	return docx.AsText(), nil
@@ -154,21 +155,40 @@ func GetPlainText(data []byte) ([]byte, error) {
 func GetPlainTextLimited(data []byte, limit int) ([]byte, error) {
 	z, err := zip.NewReader(bytes.NewReader(data), int64(len(data)))
 	if err != nil {
-		return nil, err
+		return nil, wrapDocxInputError(err)
 	}
 	for _, f := range z.File {
 		if f.Name == "word/document.xml" {
 			r, err := f.Open()
 			if err != nil {
-				return nil, err
+				return nil, wrapDocxInputError(err)
 			}
 			defer r.Close()
-			return readText(r, limit)
+			out, err := readText(r, limit)
+			if err != nil {
+				return nil, wrapDocxInputError(err)
+			}
+			return out, nil
 		}
 	}
 	return nil, nil
 }
 
+// wrapDocxInputError normalizes non-moerr parse/decompression failures on
+// already-downloaded DOCX bytes into ErrInvalidInput so truncated XML or
+// deflate streams ("unexpected EOF") are not misclassified as transient
+// network read errors by downstream datalink retry logic.
+func wrapDocxInputError(err error) error {
+	if err == nil {
+		return nil
+	}
+	var moErr *moerr.Error
+	if errors.As(err, &moErr) {
+		return err
+	}
+	return moerr.NewInvalidInputNoCtx(err.Error())
+}
+
 const wordXMLChunkBytes, maxWordXMLMarkupBytes, maxWordXMLDepth = 32 << 10, 4 << 20, 16 << 10
 
 type entityGuard struct {
@@ -199,7 +219,7 @@ func (g *entityGuard) step(r *bufio.Reader, b byte) (byte, error) {
 		g.state = 4
 	}
 	if g.length++; g.length > 64 {
-		return 0, moerr.NewInternalErrorNoCtx("invalid XML character entity")
+		return 0, moerr.NewInvalidInputNoCtx("invalid XML character entity")
 	}
 	return b, nil
 }
@@ -291,7 +311,7 @@ func (r *wordXMLInput) ReadByte() (byte, error) {
 		q := r.quote
 		r.quote = 0
 		if r.markupBytes += 48; r.markupBytes > maxWordXMLMarkupBytes {
-			return 0, moerr.NewInternalErrorNoCtx("word xml markup too large")
+			return 0, moerr.NewInvalidInputNoCtx("word xml markup too large")
 		} else if err := validateAttrValue(r.Reader, q); err != nil {
 			return 0, err
 		}
@@ -349,7 +369,7 @@ func (r *wordXMLInput) ReadByte() (byte, error) {
 		}
 	}
 	if r.markupBytes++; r.markupBytes > maxWordXMLMarkupBytes {
-		return 0, moerr.NewInternalErrorNoCtx("word xml markup too large")
+		return 0, moerr.NewInvalidInputNoCtx("word xml markup too large")
 	}
 	return r.emit(b)
 }
@@ -413,7 +433,7 @@ func validateAttrValue(r *bufio.Reader, q byte) error {
 	for {
 		b, err := r.ReadByte()
 		if err == io.EOF {
-			return moerr.NewInternalErrorNoCtx("unexpected EOF in XML attribute")
+			return moerr.NewInvalidInputNoCtx("unexpected EOF in XML attribute")
 		} else if err != nil {
 			return err
 		}
@@ -479,9 +499,9 @@ func readText(r io.Reader, limit int) ([]byte, error) {
 			frames = append(frames, sp-baseSP)
 			depth := len(frames)
 			if depth > maxWordXMLDepth {
-				return nil, moerr.NewInternalErrorNoCtx("word xml nesting too deep")
+				return nil, moerr.NewInvalidInputNoCtx("word xml nesting too deep")
 			} else if pinned > maxWordXMLMarkupBytes {
-				return nil, moerr.NewInternalErrorNoCtx("word xml markup too large")
+				return nil, moerr.NewInvalidInputNoCtx("word xml markup too large")
 			}
 			if paragraph == 0 && t.Name.Local == "p" {
 				paragraph = depth
@@ -510,7 +530,7 @@ func readText(r io.Reader, limit int) ([]byte, error) {
 			sp, frames = sp-frames[depth-1], frames[:depth-1]
 		}
 		if len(part) > limit-out.Len() {
-			return nil, moerr.NewInternalErrorNoCtx("Data too long for blob")
+			return nil, moerr.NewDataTruncatedNoCtx("blob", "Data too long for blob")
 		}
 		out.Write(part)
 	}
```

**File**: `pkg/datalink/pdf/pdf.go` (modified, +34/-5)
```diff
@@ -17,6 +17,7 @@ import (
 	"bufio"
 	"bytes"
 	"context"
+	"errors"
 	"io"
 	"os/exec"
 	"strconv"
@@ -95,7 +96,7 @@ func (t *limitedText) write(s string, limit int) error {
 			n = 0
 		}
 		if len(strings.TrimRightFunc(s, unicode.IsSpace)) > n {
-			return moerr.NewInternalErrorNoCtx("Data too long for blob")
+			return moerr.NewDataTruncatedNoCtx("blob", "Data too long for blob")
 		}
 		for n > 0 && !utf8.RuneStart(s[n]) {
 			n--
@@ -118,7 +119,14 @@ func readPages(ctx context.Context, data []byte, limit int) ([]byte, error) {
 	var buf limitedText
 	pdfr, err := gopdf.NewReader(bytes.NewReader(data), int64(len(data)))
 	if err != nil {
-		return nil, err
+		if ctx != nil && ctx.Err() != nil {
+			return nil, ctx.Err()
+		}
+		var moErr *moerr.Error
+		if errors.As(err, &moErr) {
+			return nil, err
+		}
+		return nil, moerr.NewInvalidInputNoCtx(err.Error())
 	}
 
 	npage := pdfr.NumPage()
@@ -158,10 +166,16 @@ func GetPlainTextLimited(ctx context.Context, data []byte, limit int) ([]byte, e
 	cmd.Stdin = bytes.NewReader(data)
 	stdout, err := cmd.StdoutPipe()
 	if err != nil {
-		return nil, err
+		if parentCtx.Err() != nil {
+			return nil, parentCtx.Err()
+		}
+		return nil, moerr.NewInternalErrorf(parentCtx, "error executing pdftotext binary: %v", err)
 	}
 	if err := cmd.Start(); err != nil {
-		return nil, err
+		if parentCtx.Err() != nil {
+			return nil, parentCtx.Err()
+		}
+		return nil, moerr.NewInternalErrorf(parentCtx, "error executing pdftotext binary: %v", err)
 	}
 	out, err := readTSV(stdout, limit)
 	if err != nil {
@@ -178,11 +192,26 @@ func GetPlainTextLimited(ctx context.Context, data []byte, limit int) ([]byte, e
 		if parentCtx.Err() != nil {
 			return nil, parentCtx.Err()
 		}
+		var exitErr *exec.ExitError
+		if errors.As(waitErr, &exitErr) && isPdftotextInputError(exitErr) {
+			return nil, moerr.NewInvalidInputf(parentCtx, "error executing pdftotext binary: %v", waitErr)
+		}
 		return nil, moerr.NewInternalErrorf(parentCtx, "error executing pdftotext binary: %v", waitErr)
 	}
 	return out, nil
 }
 
+func isPdftotextInputError(exitErr *exec.ExitError) bool {
+	if exitErr == nil {
+		return false
+	}
+	code := exitErr.ExitCode()
+	if code > 0 && code < 126 {
+		return true
+	}
+	return isPdftotextCrashSignal(exitErr.ProcessState)
+}
+
 func readTSV(r io.Reader, limit int) ([]byte, error) {
 	scanner := bufio.NewScanner(r)
 	scanner.Buffer(nil, limit+bufio.MaxScanTokenSize)
@@ -192,7 +221,7 @@ func readTSV(r io.Reader, limit int) ([]byte, error) {
 	for scanner.Scan() {
 		fields := bytes.Fields(scanner.Bytes())
 		if len(fields) < 11 {
-			return nil, moerr.NewInternalErrorNoCtx("invalid pdftotext row")
+			return nil, moerr.NewInvalidInputNoCtx("invalid pdftotext row")
 		}
 		n, err := strconv.Atoi(string(fields[1]))
 		if err != nil {
```

**File**: `pkg/datalink/pdf/pdf_test.go` (modified, +24/-0)
```diff
@@ -253,4 +253,28 @@ func TestGetPlainTextLimitedCancelPartialRow(t *testing.T) {
 	}
 	_, err = GetPlainTextLimited(t.Context(), []byte("%PDF-1.4"), 4)
 	require.ErrorContains(t, err, "Data too long for blob")
+	require.True(t, moerr.IsMoErrCode(err, moerr.ErrDataTruncated), "%v", err)
+}
+
+func TestGetPlainTextLimitedPdfToTextExitCodeClassification(t *testing.T) {
+	defer reset(PDFTOTEXT_EXISTS)
+	PDFTOTEXT_EXISTS = true
+	origCmd := pdftotext_command
+	t.Cleanup(func() { pdftotext_command = origCmd })
+
+	// Non-zero Poppler exit code (e.g. exit 1 / 99) -> deterministic ErrInvalidInput.
+	pdftotext_command = func(ctx context.Context) *exec.Cmd {
+		return exec.CommandContext(ctx, "sh", "-c", "exit 1")
+	}
+	_, err := GetPlainTextLimited(t.Context(), []byte("%PDF-1.4"), 64)
+	require.Error(t, err)
+	require.True(t, moerr.IsMoErrCode(err, moerr.ErrInvalidInput), "expected ErrInvalidInput for exit 1, got %v", err)
+
+	// Loader/missing binary exit code (127) -> retryable ErrInternal.
+	pdftotext_command = func(ctx context.Context) *exec.Cmd {
+		return exec.CommandContext(ctx, "sh", "-c", "exit 127")
+	}
+	_, err = GetPlainTextLimited(t.Context(), []byte("%PDF-1.4"), 64)
+	require.Error(t, err)
+	require.True(t, moerr.IsMoErrCode(err, moerr.ErrInternal), "expected ErrInternal for exit 127, got %v", err)
 }
```

**File**: `pkg/datalink/pdf/signal_other.go` (added, +23/-0)
```diff
@@ -0,0 +1,23 @@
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
+//go:build !unix
+
+package pdf
+
+import "os"
+
+func isPdftotextCrashSignal(*os.ProcessState) bool {
+	return false
+}
```

---

### Incident Patch 2: `46719cdc` (2027-01-01)
**Commit Message**: fix(gc): restore retained PITR ownership history (#36644)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Fixes #36390.

## What this PR does / why we need it:

An appendable `mo_tables` object may receive rows between the
checkpoints that report its creation and retirement. Processing object
events alone can miss a DROP. After restart, GC may then select data
still protected by PITR.

- Use the checkpoint kind to derive the last included timestamp. A
global ending at `G` covers through `G.Prev()`. An incremental,
compacted or backup checkpoint includes its end. Keep the physical
checkpoint marker unchanged. GC persists the inclusive cut in its window
and catalog pair, so cold replay can process a DROP at `G` even after
the global has gone. A protected checkpoint stops the scan before a
later eligible one can advance the watermark.
- Apply catalog rows through the checkpoint boundary. Persist references
to objects with later commits. Defer a future delete until it is due. A
missing target for a due incremental delete fails the scan and leaves
the 

**File**: `pkg/backup/backup_test.go` (modified, +38/-0)
```diff
@@ -1032,6 +1032,7 @@ func TestBackupRestoreGlobalCheckpointWithFreshWAL(t *testing.T) {
 
 	var sourceGlobalLSN uint64
 	var sourceGlobalEnd types.TS
+	allowScan := func(*checkpoint.CheckpointEntry) bool { return true }
 	const udfSource = "def f(ctx): return 1"
 	digest := udf.PythonInlineArtifactDigest("f", udfSource)
 	artifact := path.Join(udf.PythonArtifactDirectory, "7", digest)
@@ -1076,6 +1077,15 @@ func TestBackupRestoreGlobalCheckpointWithFreshWAL(t *testing.T) {
 				require.NoError(t, rel.Append(ctx, rows))
 				require.NoError(t, txn.Commit(ctx))
 			}()
+			// Leave disk GC one incremental behind the global checkpoint at the
+			// backup cut. Restore must carry the remaining checkpoint scan inputs.
+			if offset == 0 {
+				require.NoError(t, source.DB.ForceCheckpoint(ctx, source.TxnMgr.Now()))
+				cleaner := source.DiskCleaner.GetCleaner()
+				cleaner.EnableGC()
+				require.NoError(t, cleaner.Process(ctx, allowScan))
+				require.NotNil(t, cleaner.GetScanWaterMark())
+			}
 		}
 		require.NoError(t, source.ForceGlobalCheckpoint(ctx, source.TxnMgr.Now(), time.Second))
 		global := source.BGCheckpointRunner.MaxGlobalCheckpoint()
@@ -1097,6 +1107,7 @@ func TestBackupRestoreGlobalCheckpointWithFreshWAL(t *testing.T) {
 		locations := []string{backupTime.Format(time.DateTime), globalBackup}
 		seen := make(map[string]bool)
 		compacted := source.BGCheckpointRunner.GetCompacted()
+		require.Nil(t, compacted)
 		for _, entry := range source.BGCheckpointRunner.GetAllCheckpointsForBackup(compacted) {
 			name := entry.GetLocation().Name().String()
 			if !seen[name] {
@@ -1125,6 +1136,14 @@ func TestBackupRestoreGlobalCheckpointWithFreshWAL(t *testing.T) {
 		require.NoError(t, err)
 		manifestRows, err := fromCsvBytes(manifest)
 		require.NoError(t, err)
+		incrementals := source.BGCheckpointRunner.GetAllIncrementalCheckpoints()
+		require.GreaterOrEqual(t, len(incrementals), 2)
+		for _, entry := range incrementals {
+			name := entry.GetLocation().Name().String()
+			checksum, err := checksumFile(ctx, opts.Fs, name)
+			require.NoError(t, err)
+			require.Equal(t, fmt.Sprintf("%x", checksum), csvFieldForPath(t, manifestRows, name, 2))
+		}
 		for name, value := range pythonObjects {
 			checksum, err := checksumFile(ctx, opts.Fs, name)
 			require.NoError(t, err)
@@ -1156,6 +1175,16 @@ func TestBackupRestoreGlobalCheckpointWithFreshWAL(t *testing.T) {
 		require.Equal(t, value, string(got))
 	}
 	restored.BindSchema(schema)
+	// The inherited GC window is ahead of its catalog pair. Recover the
+	// catalog in memory, then publish a newer global before GC can scan.
+	checkReplay := func() {
+		t.Helper()
+		cleaner := restored.DiskCleaner.GetCleaner()
+		require.NoError(t, cleaner.Replay(ctx))
+		require.NotNil(t, cleaner.GetScanWaterMark())
+		require.Equal(t, sourceGlobalEnd.Prev(), cleaner.GetScanWaterMark().GetEnd())
+	}
+	checkReplay()
 	require.NoError(t, restored.ForceGlobalCheckpoint(ctx, restored.TxnMgr.Now(), time.Second))
 	global := restored.BGCheckpointRunner.MaxGlobalCheckpoint()
 	predecessor := restored.BGCheckpointRunner.MaxIncrementalCheckpoint()
@@ -1226,6 +1255,15 @@ func TestBackupRestoreGlobalCheckpointWithFreshWAL(t *testing.T) {
 	require.Equal(t, globalEnd, incremental.GetStart())
 	require.Equal(t, incrementalEnd, incremental.GetEnd())
 	require.Equal(t, incrementalLSN, incremental.LSN())
+
+	// Cold replay must stop at the inherited cut, even with a newer global
+	// available. Only a successful scan may advance it to the latest ICKP.
+	checkReplay()
+	cleaner := restored.DiskCleaner.GetCleaner()
+	cleaner.EnableGC()
+	require.NoError(t, cleaner.Process(ctx, allowScan))
+	require.Equal(t, incrementalEnd, cleaner.GetScanWaterMark().GetEnd())
+	require.NotNil(t, cleaner.GetCheckpointGCWaterMark())
 	txn, rel := restored.GetRelation()
 	readComplete := false
 	defer func() {
```

**File**: `pkg/backup/catalog_history.go` (modified, +162/-0)
```diff
@@ -26,13 +26,175 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/container/types"
 	"github.com/matrixorigin/matrixone/pkg/container/vector"
 	"github.com/matrixorigin/matrixone/pkg/fileservice"
+	"github.com/matrixorigin/matrixone/pkg/objectio"
 	"github.com/matrixorigin/matrixone/pkg/objectio/ioutil"
 	"github.com/matrixorigin/matrixone/pkg/util/executor"
 	"github.com/matrixorigin/matrixone/pkg/vm/engine"
 	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/db/checkpoint"
+	gc "github.com/matrixorigin/matrixone/pkg/vm/engine/tae/db/gc/v3"
 	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/logtail"
 )
 
+type backupCheckpoints struct {
+	entries     []*checkpoint.CheckpointEntry
+	compacted   *checkpoint.CheckpointEntry
+	rootThrough types.TS
+}
+
+func readBackupCheckpoints(
+	ctx context.Context, sid string, dst fileservice.FileService, copied []*taeFile,
+) (backupCheckpoints, error) {
+	var replay backupCheckpoints
+	metas := make([]ioutil.TSRangeFile, 0, len(copied))
+	for _, file := range copied {
+		meta := ioutil.DecodeCKPMetaName(path.Base(file.path))
+		if meta.IsMetadataFile() || meta.IsCompactExt() {
+			metas = append(metas, meta)
+		}
+	}
+	slices.SortFunc(metas, func(a, b ioutil.TSRangeFile) int {
+		return a.GetEnd().Compare(b.GetEnd())
+	})
+	seen := make(map[string]struct{})
+	for _, meta := range metas {
+		entries, err := checkpoint.ReadEntriesFromMeta(
+			ctx, sid, ioutil.GetCheckpointDir(), meta.GetName(), 0, nil, engine.CheckpointAllocator, dst,
+		)
+		if err != nil {
+			return backupCheckpoints{}, err
+		}
+		if meta.IsCompactExt() {
+			found := false
+			for _, entry := range entries {
+				entryEnd := entry.GetEnd()
+				if !entry.IsFinished() || !entry.IsCompact() || !entryEnd.EQ(meta.GetEnd()) {
+					continue
+				}
+				found = true
+				// Metadata is ordered by end timestamp.
+				replay.compacted = entry
+				break
+			}
+			if !found {
+				return backupCheckpoints{}, moerr.NewInternalErrorf(ctx, "missing compacted checkpoint in %s", meta.GetName())
+			}
+			continue
+		}
+		for _, entry := range entries {
+			if !entry.IsFinished() {
+				continue
+			}
+			// Only the full checkpoint's own metadata establishes the cut.
+			// Later files can also mention older globals. The first ICKP
+			// starts at zero, but unlike a global it includes its end.
+			if start, end := entry.GetStart(), entry.GetEnd(); meta.RangeEqual(&start, &end) && start.IsEmpty() {
+				replay.rootThrough = entry.GetInclusiveEnd()
+			}
+			if !entry.IsIncremental() && !entry.IsBackup() {
+				continue
+			}
+			loc := entry.GetLocation()
+			if loc.IsEmpty() {
+				return backupCheckpoints{}, moerr.NewInternalError(ctx, "missing checkpoint location for GC replay")
+			}
+			key := loc.Name().String()
+			if _, ok := seen[key]; ok {
+				continue
+			}
+			seen[key] = struct{}{}
+			replay.entries = append(replay.entries, entry)
+		}
+	}
+	if replay.compacted != nil {
+		if end := replay.compacted.GetInclusiveEnd(); end.GT(&replay.rootThrough) {
+			replay.rootThrough = end
+		}
+	}
+	slices.SortFunc(replay.entries, func(a, b *checkpoint.CheckpointEntry) int {
+		aEnd, bEnd := a.GetEnd(), b.GetEnd()
+		if cmp := aEnd.Compare(&bEnd); cmp != 0 {
+			return cmp
+		}
+		aStart, bStart := a.GetStart(), b.GetStart()
+		return aStart.Compare(&bStart)
+	})
+	return replay, nil
+}
+
+func pendingCatalogLocations(
+	ctx context.Context, fs fileservice.FileService, catalog gc.CatalogFiles, files []*taeFile,
+) ([]objectio.Location, error) {
+	if catalog.Snapshot.GetName() == "" {
+		return nil, nil
+	}
+	for _, meta := range []ioutil.TSRangeFile{catalog.Snapshot, catalog.Account} {
+		name := meta.GetGCFullName()
+		if !slices.ContainsFunc(files, func(file *taeFile) bool { return file.path == name }) {
+			return nil, moerr.NewInternalErrorf(ctx, "missing GC catalog metadata %s", name)
+		}
+	}
+	return logtail.LoadPendingCatalogLocations(ctx, catalog.Snapshot.GetGCFullName(), fs)
+}
+
+func (checkpoints backupCheckpoints) addReplayFiles(
+	ctx context.Context, src, dst fileservice.FileService,
+	catalog gc.CatalogFiles, gcFiles []*taeFile, files logtail.BackupFiles,
+) error {
+	through := *catalog.Snapshot.GetEnd()
+	baseline := through
+	var compactedEnd types.TS
+	if checkpoints.compacted != nil {
+		compactedEnd = checkpoints.compacted.GetEnd()
+	}
+	if checkpoints.rootThrough.GT(&baseline) {
+		baseline = checkpoints.rootThrough
+	}
+	if err := catalog.ValidateHistory(ctx, baseline, checkpoints.entries); err != nil {
+		return err
+	}
+	pending, err := pendingCatalogLocations(ctx, dst, catalog, gcFiles)
+	if err != nil {
+		return err
+	}
+	for _, loc := range pending {
+		files.Require(loc)
+	}
+
+	if compactedEnd.GT(&through) {
+		loc := checkpoints.compacted.GetLocation()
+		if loc.IsEmpty() {
+			return moerr.NewInternalError(ctx, "missing compacted checkpoint location for GC replay")
+		}
+		if err := logtail.VisitGCBackupFiles(
+			ctx, src, loc, checkpoints.compacted.GetVersion(), l
```

**File**: `pkg/backup/tae.go` (modified, +84/-53)
```diff
@@ -439,7 +439,7 @@ func execBackup(
 	// Pin the metadata and copy the exact predecessor's history before the
 	// potentially long data copy. These root-level index objects are not part
 	// of LoadCheckpointEntriesFromKey or the ckp directory itself.
-	checkpointMetaFiles, minTs, err := copyFiles.copyCheckpointDir(ctx, sid, srcFs, dstFs, "ckp", start, files)
+	checkpointMetaFiles, _, err := copyFiles.copyCheckpointDir(ctx, sid, srcFs, dstFs, "ckp", start, files)
 	if err != nil {
 		return err
 	}
@@ -449,6 +449,10 @@ func execBackup(
 	if err != nil {
 		return err
 	}
+	checkpoints, err := readBackupCheckpoints(ctx, sid, dstFs, checkpointMetaFiles)
+	if err != nil {
+		return err
+	}
 
 	if pitr != nil {
 		if err := addPITRPrefix(ctx, sid, dstFs, checkpointMetaFiles, pitr, start); err != nil {
@@ -458,6 +462,13 @@ func execBackup(
 			return err
 		}
 	}
+	gcFiles, catalog, err := copyFiles.copyGCDir(ctx, srcFs, dstFs, "gc", start, checkpoints.rootThrough)
+	if err != nil {
+		return err
+	}
+	if err = checkpoints.addReplayFiles(ctx, srcFs, dstFs, catalog, gcFiles, logtail.BackupFiles(files)); err != nil {
+		return err
+	}
 	dstHave, err := loadLocalResumeObjects(ctx, dstFs, files, globalIndex)
 	if err != nil {
 		return err
@@ -481,13 +492,8 @@ func execBackup(
 		return err
 	}
 	taeFileList = append(taeFileList, artifactFiles...)
-	// copy gc meta
-	sizeList, err := copyFiles.copyGCDir(ctx, srcFs, dstFs, "gc", start, minTs)
-	if err != nil {
-		return err
-	}
 	copyDuration += time.Since(startTime)
-	taeFileList = append(taeFileList, sizeList...)
+	taeFileList = append(taeFileList, gcFiles...)
 	startTime = time.Now()
 	if trimString != "" {
 		cnLocation, err := objectio.StringToLocation(cnLoc)
@@ -892,71 +898,48 @@ func CopyGCDir(
 	dir string,
 	backup, min types.TS,
 ) ([]*taeFile, error) {
-	return (backupFileCopier{}).copyGCDir(ctx, srcFs, dstFs, dir, backup, min)
+	files, _, err := (backupFileCopier{}).copyGCDir(ctx, srcFs, dstFs, dir, backup, min)
+	return files, err
 }
 
 func (c backupFileCopier) copyGCDir(
 	ctx context.Context,
 	srcFs, dstFs fileservice.FileService,
 	dir string,
 	backup, min types.TS,
-) ([]*taeFile, error) {
+) ([]*taeFile, gc.CatalogFiles, error) {
 	var checksum []byte
+	var catalog gc.CatalogFiles
 
 	metaFiles, files, err := listBackupMetaFiles(ctx, srcFs, dir, backup)
 	if err != nil {
-		return nil, err
+		return nil, gc.CatalogFiles{}, err
 	}
 	taeFiles := make([]*taeFile, 0, len(files))
-	copyFiles := make([]ioutil.TSRangeFile, 0)
+	var copyFiles []ioutil.TSRangeFile
+	var scanned gc.WindowRange
+	var hasWindow bool
 	for _, metaFile := range metaFiles {
-		if metaFile.IsAcctExt() || metaFile.IsSnapshotExt() {
-			file, err := c.copyMetaFile(ctx, srcFs, dstFs, dir, backup, files[metaFile.GetIdx()])
-			if err != nil {
-				return nil, err
-			}
-			taeFiles = append(taeFiles, file)
-			continue
-		}
 		if !metaFile.IsCKPFile() && !metaFile.IsFullGCExt() {
 			continue
 		}
+		hasWindow = true
 		window := gc.NewGCWindow(engine.DebugAllocator, srcFs)
-		err = window.ReadTable(ctx, metaFile.GetGCFullName(), srcFs)
-		if err != nil {
-			return nil, err
+		if err := window.ReadTable(ctx, metaFile.GetGCFullName(), srcFs); err != nil {
+			return nil, gc.CatalogFiles{}, err
 		}
-		defer window.Close()
-		objects := window.GetObjectStats()
-		filesList := make([]*taeFile, 0)
-		needCopy := true
-		for _, object := range objects {
-			objectName := object.ObjectName().String()
-			checksum, err = c.copyFileWithRetry(ctx, srcFs, dstFs, objectName, "")
-			if err != nil {
-				if !moerr.IsMoErrCode(err, moerr.ErrFileNotFound) {
-					return nil, err
-				}
-				logutil.Warnf("[Backup] copy file %v failed", objectName)
-				needCopy = false
-				break
-			}
-			entry, err := dstFs.StatFile(ctx, objectName)
-			if err != nil {
-				return nil, err
-			}
-			filesList = append(filesList, &taeFile{
-				path:     objectName,
-				size:     entry.Size,
-				checksum: checksum,
-				needCopy: true,
-				ts:       backup,
-			})
+		windowRange := window.Range()
+		filesList, needCopy, err := c.copyGCWindowObjects(ctx, srcFs, dstFs, window.GetObjectStats(), backup)
+		window.Close()
+		if err != nil {
+			return nil, gc.CatalogFiles{}, err
 		}
-		if needCopy {
-			copyFiles = append(copyFiles, metaFile)
-			taeFiles = append(taeFiles, filesList...)
+		if !needCopy {
+			continue
 		}
+		scanned.Merge(windowRange)
+		copyFiles = append(copyFiles, metaFile)
+		taeFiles = append(taeFiles, filesList...)
 	}
 
 	for i, metaFile := range copyFiles {
@@ -972,7 +955,7 @@ func (c backupFileCopier) copyGCDir(
 		}
 		checksum, err = c.copyFileWithRetry(ctx, srcFs, dstFs, metaFile.GetName(), dir, name)
 		if err != nil {
-			return nil, err
+			return nil, gc.CatalogFiles{}, err
 		}
 		taeFiles = append(taeFiles, &taeFile{
 			path:     dir + string(os.PathSeparator) + name,
@@ -982,7 +965,55 @@ func (c backupFileCopier) copyGCDir(
 			ts:       backup,
 		})
 	}
-	return taeFile
```

**File**: `pkg/backup/tae_gc_test.go` (modified, +282/-0)
```diff
@@ -17,9 +17,11 @@ package backup
 import (
 	"context"
 	"errors"
+	"path"
 	"strconv"
 	"testing"
 
+	"github.com/matrixorigin/matrixone/pkg/catalog"
 	"github.com/matrixorigin/matrixone/pkg/common/moerr"
 	"github.com/matrixorigin/matrixone/pkg/container/batch"
 	"github.com/matrixorigin/matrixone/pkg/container/types"
@@ -28,7 +30,10 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/objectio"
 	"github.com/matrixorigin/matrixone/pkg/objectio/ioutil"
 	"github.com/matrixorigin/matrixone/pkg/vm/engine"
+	"github.com/matrixorigin/matrixone/pkg/vm/engine/ckputil"
+	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/db/checkpoint"
 	gc "github.com/matrixorigin/matrixone/pkg/vm/engine/tae/db/gc/v3"
+	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/logtail"
 	"github.com/stretchr/testify/require"
 )
 
@@ -152,6 +157,283 @@ func TestCopyGCDirPropagatesObjectCopyFailure(t *testing.T) {
 	}
 }
 
+func TestBackupRetainsCompactedCatalogForRebuild(t *testing.T) {
+	ctx := t.Context()
+	fs := newBackupMemoryFS(t, "compacted")
+	defer fs.Close(context.Background())
+	end := types.BuildTS(30, 0)
+	name := path.Clean(ioutil.EncodeCompactCKPMetadataFullName(types.TS{}, end))
+	mp := engine.CheckpointAllocator
+	bat := ckputil.NewObjectListBatch(mp)
+	defer bat.Clean(mp)
+	packer := types.NewPacker()
+	defer packer.Close()
+	segment := objectio.NewSegmentid()
+	add := func(kind int8, appendable, retired bool) string {
+		t.Helper()
+		id := *objectio.BuildObjectName(segment, uint16(bat.Vecs[0].Length())).ObjectId()
+		stats := objectio.NewObjectStatsWithObjectID(&id, appendable, false, false)
+		require.NoError(t, objectio.SetObjectStatsBlkCnt(stats, 1))
+		packer.Reset()
+		ckputil.EncodeCluser(packer, catalog.MO_TABLES_ID, kind, &id, false)
+		var drop types.TS
+		if retired {
+			drop = types.BuildTS(28, 0)
+		}
+		for i, value := range []any{uint32(0), uint64(catalog.MO_CATALOG_ID), uint64(catalog.MO_TABLES_ID),
+			kind, stats[:], types.BuildTS(1, 0), drop, packer.Bytes()} {
+			require.NoError(t, vector.AppendAny(bat.Vecs[i], value, false, mp))
+		}
+		return stats.ObjectName().String()
+	}
+	appendable := add(ckputil.ObjectType_Data, true, true)
+	retired := add(ckputil.ObjectType_Data, false, true)
+	liveMask := add(ckputil.ObjectType_Tombstone, false, false)
+	retiredMask := add(ckputil.ObjectType_Tombstone, false, true)
+	bat.SetRowCount(4)
+	sinker := ckputil.NewDataSinker(mp, fs)
+	defer sinker.Close()
+	require.NoError(t, sinker.Write(ctx, bat))
+	data := logtail.NewCheckpointDataWithSinker(sinker, mp)
+	index, _, err := data.Sync(ctx, fs)
+	require.NoError(t, err)
+	writeBackupCheckpointMetadata(t, fs, types.TS{}, end, index, checkpoint.ET_Compacted)
+	checkpoints, err := readBackupCheckpoints(ctx, "", fs, []*taeFile{{path: name}})
+	require.NoError(t, err)
+	// A crash before the first account file must leave backup dependent on
+	// checkpoint history alone. The orphan is neither read nor copied.
+	dst := newBackupMemoryFS(t, "gc-rebuild")
+	defer dst.Close(context.Background())
+	snapshot := ioutil.MakeGCFullName(ioutil.EncodeSnapshotMetadataName(types.TS{}, end))
+	require.NoError(t, writeFile(ctx, fs, snapshot, []byte("unpublished")))
+	gcFiles, catalogState, err := (backupFileCopier{}).copyGCDir(ctx, fs, dst, "gc", end, types.TS{})
+	require.NoError(t, err)
+	require.Empty(t, gcFiles)
+	files := logtail.BackupFiles{}
+	require.ErrorContains(t, (backupCheckpoints{}).addReplayFiles(ctx, fs, dst, catalogState, gcFiles, files), "incomplete GC catalog history")
+	require.Empty(t, files)
+	require.NoError(t, checkpoints.addReplayFiles(ctx, fs, dst, catalogState, gcFiles, files))
+	for _, key := range []string{index.Name().String(), appendable, retired, liveMask} {
+		require.Contains(t, files, key)
+		require.True(t, files[key].NeedCopy)
+	}
+	require.NotContains(t, files, retiredMask)
+
+	// An incremental suffix needs only appendable mo_tables data. The global
+	// checkpoint remains the normal restore root and does not supply this suffix.
+	globalEnd := types.BuildTS(10, 0)
+	global := path.Clean(ioutil.EncodeCKPMetadataFullName(types.TS{}, globalEnd))
+	incremental := path.Clean(ioutil.EncodeCKPMetadataFullName(globalEnd, end))
+	writeBackupCheckpointMetadata(t, fs, types.TS{}, globalEnd, index, checkpoint.ET_Global)
+	writeBackupCheckpointMetadata(t, fs, globalEnd, end, index, checkpoint.ET_Incremental)
+	checkpoints, err = readBackupCheckpoints(ctx, "", fs, []*taeFile{{path: global}, {path: incremental}})
+	require.NoError(t, err)
+	gap := backupCheckpoints{rootThrough: checkpoints.rootThrough, entries: []*checkpoint.CheckpointEntry{
+		checkpoint.NewCheckpointEntry("", globalEnd.Next(), end, checkpoint.ET_Incremental),
+	}}
+	require.ErrorContains(t, gap.addReplayFiles(ctx, fs, dst, gc.CatalogFiles{}, nil, nil), "GC catalog history gap")
+	files = logtail.BackupFiles{}
+	require.NoError(t, checkpoints.addReplayFiles(ctx, fs, fs, gc.CatalogFiles{}, nil, files))
+	require.Contains(t, files, app
```

**File**: `pkg/objectio/read_sub_block_test.go` (modified, +74/-0)
```diff
@@ -22,8 +22,12 @@ import (
 	"github.com/stretchr/testify/require"
 
 	"github.com/matrixorigin/matrixone/pkg/common/mpool"
+	"github.com/matrixorigin/matrixone/pkg/container/batch"
+	"github.com/matrixorigin/matrixone/pkg/container/types"
+	"github.com/matrixorigin/matrixone/pkg/container/vector"
 	"github.com/matrixorigin/matrixone/pkg/fileservice"
 	"github.com/matrixorigin/matrixone/pkg/fileservice/fscache"
+	"github.com/matrixorigin/matrixone/pkg/util/toml"
 )
 
 // failingReadFS fails its read number failAt, counted from 0, after that read has
@@ -111,3 +115,73 @@ func TestReadSubBlockReleasesEarlierBlocksOnError(t *testing.T) {
 		})
 	}
 }
+
+func TestReadSubBlockHonorsDataCachePolicy(t *testing.T) {
+	ctx := t.Context()
+	mp := mpool.MustNewZero()
+	defer mpool.DeleteMPool(mp)
+	defer func() { require.Zero(t, mp.CurrNB()) }()
+	dir := t.TempDir()
+	capacity := toml.ByteSize(1 << 20)
+	cached, err := fileservice.NewLocalFS(
+		ctx, "shared", dir, fileservice.CacheConfig{MemoryCapacity: &capacity}, nil,
+	)
+	require.NoError(t, err)
+	defer cached.Close(ctx)
+	publisher, err := fileservice.NewLocalFS(ctx, "shared", dir, fileservice.DisabledCacheConfig, nil)
+	require.NoError(t, err)
+	defer publisher.Close(ctx)
+
+	const name = "gc/window.snap"
+	var metaExtent Extent
+	write := func(owner uint64) {
+		t.Helper()
+		columns := []types.Type{types.T_uint64.ToType()}
+		base := batch.NewWithTypes(columns, mp)
+		defer base.Clean(mp)
+		require.NoError(t, vector.AppendFixed[uint64](base.Vecs[0], 0, false, mp))
+		base.SetRowCount(1)
+
+		links := batch.NewWithTypes(columns, mp)
+		defer links.Clean(mp)
+		require.NoError(t, vector.AppendFixed[uint64](links.Vecs[0], owner, false, mp))
+		links.SetRowCount(1)
+
+		writer, err := NewObjectWriterSpecial(WriterGC, name, publisher)
+		require.NoError(t, err)
+		_, err = writer.WriteWithoutSeqnum(base)
+		require.NoError(t, err)
+		_, _, err = writer.WriteSubBlock(links, ConvertToSchemaType(0))
+		require.NoError(t, err)
+		written, err := writer.WriteEnd(ctx)
+		require.NoError(t, err)
+		metaExtent = written[0].BlockHeader().MetaLocation()
+	}
+	read := func(policy fileservice.Policy, want uint64) {
+		t.Helper()
+		reader, err := NewObjectReaderWithStr(name, cached,
+			WithMetaCachePolicyOption(fileservice.SkipAllCache),
+			WithDataCachePolicyOption(policy),
+		)
+		require.NoError(t, err)
+		reader.CacheMetaExtent(&metaExtent)
+		vecs, err := reader.ReadSubBlock(ctx, []uint16{0}, nil, 0, mp)
+		for i := range vecs {
+			defer ReleaseIOVector(&vecs[i])
+		}
+		require.NoError(t, err)
+		require.Len(t, vecs, 1)
+		require.Equal(t, policy, vecs[0].Policy)
+		require.Len(t, vecs[0].Entries, 1)
+		data, err := DecodeCached(vecs[0].Entries[0].CachedData, mp)
+		require.NoError(t, err)
+		decoded := data.(*vector.Vector)
+		defer decoded.Free(mp)
+		require.Equal(t, want, vector.GetFixedAtWithTypeCheck[uint64](decoded, 0))
+	}
+
+	write(1001)
+	read(0, 1001)
+	write(1002)
+	read(fileservice.SkipAllCache, 1002)
+}
```

**File**: `pkg/objectio/reader.go` (modified, +7/-5)
```diff
@@ -182,15 +182,17 @@ func (r *objectReaderV1) ReadSubBlock(
 	}
 	meta, _ := metaHeader.SubMeta(blk)
 	ioVecs = make([]fileservice.IOVector, 0, meta.BlockCount())
+	start := meta.BlockHeader().StartID()
 	for i := uint32(0); i < meta.BlockCount(); i++ {
-		var ioVec fileservice.IOVector
-		ioVec, err = ReadOneBlockWithMeta(ctx, &meta, r.name, meta.BlockHeader().StartID()+uint16(i), idxs, typs, m, r.fs, columnCacheConstructorFactory, fileservice.Policy(0))
-		if err != nil {
-			// The caller gets nothing to release, so drop the blocks read before.
+		ioVec, readErr := ReadOneBlockWithMeta(
+			ctx, &meta, r.name, start+uint16(i), idxs, typs, m, r.fs,
+			columnCacheConstructorFactory, r.dataReadPolicy,
+		)
+		if readErr != nil {
 			for j := range ioVecs {
 				ReleaseIOVector(&ioVecs[j])
 			}
-			return nil, err
+			return nil, readErr
 		}
 		ioVecs = append(ioVecs, ioVec)
 	}
```

**File**: `pkg/vm/engine/tae/db/checkpoint/chain_test.go` (modified, +50/-0)
```diff
@@ -57,3 +57,53 @@ func TestCheckpointChain(t *testing.T) {
 		})
 	}
 }
+
+func TestGlobalBoundarySingleton(t *testing.T) {
+	store := newRunnerStore("", 0, 0)
+	r := &runner{store: store}
+	g := types.BuildTS(20, 1)
+	entry := func(kind EntryType, start, end types.TS) *CheckpointEntry {
+		return NewCheckpointEntry("", start, end, kind, WithStateEntryOption(ST_Finished))
+	}
+	global := entry(ET_Global, types.TS{}, g)
+	store.AddGCKPFinishedEntry(global)
+	require.Len(t, r.CheckpointsUpTo(g.Prev()), 1)
+	require.Empty(t, r.CheckpointsUpTo(g))
+	first := entry(ET_Incremental, g, g)
+	store.AddNewIncrementalEntry(first)
+	require.Equal(t, []*CheckpointEntry{global, first}, store.GetAllCheckpointsForBackup(nil))
+	require.Len(t, r.CheckpointsUpTo(g), 2)
+	require.Len(t, r.FinishedCheckpoints(), 2)
+	require.Equal(t, []*CheckpointEntry{first}, r.ICKPSeekLT(g.Prev(), 1))
+	require.Empty(t, r.ICKPSeekLT(g, 1))
+	compact := entry(ET_Compacted, types.TS{}, g)
+	require.Equal(t, []*CheckpointEntry{compact, global}, store.GetAllCheckpointsForBackup(compact))
+}
+
+func TestHistoricalCheckpointCut(t *testing.T) {
+	store := newRunnerStore("", 0, 0)
+	r := &runner{store: store}
+	a, b, c := types.BuildTS(10, 0), types.BuildTS(20, 0), types.BuildTS(30, 0)
+	finished := WithStateEntryOption(ST_Finished)
+	tail := NewCheckpointEntry("", a.Next(), b, ET_Incremental, finished)
+	store.AddNewIncrementalEntry(tail)
+	store.AddNewIncrementalEntry(NewCheckpointEntry("", b.Next(), c, ET_Incremental, finished))
+
+	// A catalog at a can use the retained suffix without the prefix needed
+	// for a full table lookup. A later checkpoint cannot fill that prefix.
+	pending := NewCheckpointEntry("", types.TS{}, b.Next(), ET_Global)
+	require.True(t, store.AddGCKPIntent(pending))
+	require.Equal(t, []*CheckpointEntry{tail}, r.CheckpointsForReplay(a, b))
+	require.Empty(t, r.CheckpointsUpTo(b))
+	require.True(t, store.RemoveGCKPIntent())
+
+	first := NewCheckpointEntry("", types.TS{}, a.Next(), ET_Global, finished)
+	latest := NewCheckpointEntry("", types.TS{}, c.Next(), ET_Global, finished)
+	store.AddGCKPFinishedEntry(first)
+	store.AddGCKPFinishedEntry(latest)
+	require.Equal(t, []*CheckpointEntry{first}, r.CheckpointsForReplay(types.TS{}, a))
+	require.Len(t, r.CheckpointsUpTo(a), 1)
+	require.Equal(t, []*CheckpointEntry{first, tail}, r.CheckpointsForReplay(types.TS{}, b))
+	require.Len(t, r.CheckpointsUpTo(b), 2)
+	require.Equal(t, []*CheckpointEntry{latest}, store.GetAllCheckpointsForBackup(nil))
+}
```

**File**: `pkg/vm/engine/tae/db/checkpoint/entry.go` (modified, +10/-0)
```diff
@@ -224,6 +224,16 @@ func (e *CheckpointEntry) LSN() uint64 {
 
 func (e *CheckpointEntry) GetStart() types.TS { return e.start }
 func (e *CheckpointEntry) GetEnd() types.TS   { return e.end }
+
+// GetInclusiveEnd returns the last timestamp covered by this checkpoint.
+// A global checkpoint stores the first timestamp of its successor in end.
+func (e *CheckpointEntry) GetInclusiveEnd() types.TS {
+	if e.IsGlobal() {
+		return e.end.Prev()
+	}
+	return e.end
+}
+
 func (e *CheckpointEntry) GetState() State {
 	e.RLock()
 	defer e.RUnlock()
```

---

### Incident Patch 3: `3fd85ef4` (2027-01-01)
**Commit Message**: feat(security): use mutual TLS between CNs and check their compute group (#37233)

## What type of PR is this?

- [ ] API-change
- [ ] BUG
- [ ] Improvement
- [ ] Documentation
- [x] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

issue #37189

## What this PR does / why we need it:

It answers the open question of the design, connections between CNs, in
two steps. Both are in `docs/design/tn_connection_security.md`.

**Step 1: mutual TLS between all CNs.** The pipeline, lock, query and
shard listeners of a CN follow the same rule as the TN: plain from
`trusted-networks`, mutual TLS from any other address. CNs use the
certificates that they already have.

**Step 2: the compute group in the certificate.** The certificate of a
CN with a group also has a URI, for example
`matrixone://compute-group/acc1/analytics`. It is checked in three
places:

- A CN whose certificate is for another group does not start.
- HAKeeper refuses its heartbeat, so it does not join.
- Both sides of a pipeline connection must be in the same group.

Locks, `KILL`, `mo_ctl` and shards cross groups, so only the role is
checked there. CNs without a group need nothing new. With

**File**: `cmd/mo-service/main.go` (modified, +7/-0)
```diff
@@ -36,6 +36,7 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/cnservice"
 	"github.com/matrixorigin/matrixone/pkg/common/malloc"
 	"github.com/matrixorigin/matrixone/pkg/common/moerr"
+	"github.com/matrixorigin/matrixone/pkg/common/morpc"
 	"github.com/matrixorigin/matrixone/pkg/common/runtime"
 	"github.com/matrixorigin/matrixone/pkg/common/stopper"
 	"github.com/matrixorigin/matrixone/pkg/common/system"
@@ -302,7 +303,13 @@ func startService(
 		if err != nil {
 			return err
 		}
+		// These clients only connect to other CNs.
+		security, err := morpc.NewCNSecurity(cfg.CN.Security, func(string) bool { return false })
+		if err != nil {
+			return err
+		}
 		for i := range cfg.FileServices {
+			security.Apply(&cfg.FileServices[i].Cache.RPC)
 			cfg.FileServices[i].Cache.KeyRouterFactory = gossipNode.DistKeyCacheGetter()
 			cfg.FileServices[i].Cache.QueryClient, err = qclient.NewQueryClient(
 				cfg.CN.UUID, cfg.FileServices[i].Cache.RPC,
```

**File**: `docs/design/cn_compute_group.md` (modified, +3/-0)
```diff
@@ -33,6 +33,9 @@ compute-group-account = "acc1"   # optional
   "Joining and leaving".
 - The identity is the pair (account, group). Two accounts can both have an
   `analytics` group, and these share no CN.
+- With mutual TLS, the certificate of the CN must also name the group, see
+  [the design](tn_connection_security.md#step-2-the-compute-group-in-the-certificate).
+  Otherwise the config file alone decides.
 - The values are read once at startup. No command changes them; `mo_ctl` label
   updates do not touch them. To move a CN, change the file and restart it.
 - Group names use letters, digits, `_` and `-`, up to 64 characters, and are
```

**File**: `docs/design/tn_connection_security.md` (modified, +133/-49)
```diff
@@ -6,17 +6,16 @@
 ## Goal
 
 Today the RPC connections between nodes are plain TCP, without encryption or
-authentication. The TN and the log service, which runs HAKeeper, should accept
-two kinds of connections:
+authentication. The TN, the log service, which runs HAKeeper, and the CNs should
+accept two kinds of connections:
 
 1. From a **trusted network**: no encryption and no authentication, as today.
 2. From **any other address**: encrypted, and both sides prove who they are.
 
 A cluster that configures nothing behaves exactly as it does today.
 
-The first part of this document is the design.
-[Connections between CNs](#open-question-connections-between-cns) are an open
-question. The last part,
+The first part of this document is the design. The rules for a CN that connects to
+another CN are in [Connections between CNs](#connections-between-cns). The last part,
 [How to get a certificate](#how-to-get-a-certificate), is for operators.
 
 ## Configuration
@@ -43,10 +42,12 @@ cert-file = "/etc/mo/tls/cn.crt"
 key-file  = "/etc/mo/tls/cn.key"
 ```
 
-A proxy has the three files in `[proxy.security]`. A CN or proxy inside a trusted
+A proxy has the three files in `[proxy.security]`. If only some CNs have files, the
+CNs with files and the proxies with files also need `trusted-networks`, see
+[Connections between CNs](#connections-between-cns). A CN or proxy inside a trusted
 network needs no configuration.
 
-What the TN and the log service accept:
+What the TN, the log service and a CN accept:
 
 | `trusted-networks` | Certificate files | Trusted address | Other address |
 |---|---|---|---|
@@ -63,8 +64,7 @@ What the TN and the log service accept:
   connections.
 - The three files belong together. A service does not start if only some of them
   are set, if a file cannot be loaded, or if an entry of `trusted-networks` is
-  invalid. `trusted-networks` in `[cn.security]` or `[proxy.security]` is also an
-  error.
+  invalid.
 
 ## Authentication
 
@@ -114,9 +114,7 @@ first request to a `discovery-address`.
 
 The TN also opens connections to CNs, mainly to the lock service. They carry the
 same kind of data, so they follow the same rule: **plain if the address of the CN
-is in `trusted-networks`, otherwise TLS**. For this, a CN with certificate files
-accepts TLS on its lock, query and shard listeners. It still accepts plain
-connections there, because the other CNs use them.
+is in `trusted-networks`, otherwise TLS**.
 
 ## How it works
 
@@ -153,16 +151,19 @@ The choice is made when a connection is opened:
 
 - The transaction and logtail clients of a CN only talk to the TN. With
   certificate files they always use TLS.
-- The lock, query and shard clients of a CN talk to the TN and to other CNs. They
-  use TLS if the address belongs to a TN in the cluster information.
+- The lock, query and shard clients of a CN talk to the TN and to other CNs. If the
+  address belongs to a TN in the cluster information, they expect the certificate
+  of a TN, otherwise that of a CN. The pipeline client and the client of the remote
+  file cache only talk to CNs.
 - The clients of HAKeeper and the log only talk to the log service. With
   certificate files, CNs and proxies always use TLS for them.
 - The clients of the TN and of the log nodes compare the address with
   `trusted-networks`. A host name is resolved first, and all of its addresses must
   be trusted. Otherwise, and if it cannot be resolved, they use TLS.
 
-There is no fallback from TLS to plain. If the handshake fails, the connection
-fails.
+There is no fallback from TLS to plain, except between CNs and from a proxy to a CN
+[at a trusted address](#step-1-mutual-tls-between-all-cns). Otherwise, if the
+handshake fails, the connection fails.
 
 ### Certificate files
 
@@ -187,12 +188,15 @@ service uses.
    now accepts plain and TLS connections from every IPv4 and IPv6 address. With
    only the first entry, a client that connects over IPv6 without TLS is refused.
 3. On each CN and proxy outside the trusted networks, set the certificate files
-   and restart it. It now uses TLS.
-4. Look for `rpc connection accepted` with `"tls": false` in the log of the TN and
-   the log nodes. These should come only from the networks to be trusted.
+   and the same `trusted-networks` as in step 2, and restart it. It now uses TLS to
+   every node that supports it. CNs with a compute group need the group in their
+   certificate.
+4. Look for `rpc connection accepted` with `"tls": false` in the log of the TN, the
+   log nodes and the CNs. These should come only from the networks to be trusted.
+   The TN still uses plain connections to CNs until step 5.
    If nodes have IPv4 and IPv6 addresses, look for both.
-5. Set `trusted-networks` to its final value on the TN and the log nodes, and
-   restart them one after the other. A trusted node with both kinds of address
+5. Set `trusted-networks` to its final value, and restart the nodes one after the
+   other:
```

**File**: `pkg/cnservice/cnclient/client.go` (modified, +1/-0)
```diff
@@ -112,6 +112,7 @@ func NewPipelineClient(
 		// on earlier backends for this CN. Retry the first timeout promptly.
 		morpc.WithBackendInitialDialTimeout(cfg.ConnectAttemptTimeout),
 		morpc.WithBackendLogger(logger),
+		morpc.WithBackendSecurity(cfg.Security),
 	)
 
 	clientOptions := make([]morpc.ClientOption, 0, 2)
```

**File**: `pkg/cnservice/cnclient/types.go` (modified, +2/-0)
```diff
@@ -57,6 +57,8 @@ type PipelineConfig struct {
 	WriteBufferSize int
 	// RPC rpc config
 	RPC rpc.Config
+	// Security sets which connections use mutual TLS.
+	Security *morpc.Security
 }
 
 // PipelineClient pipeline client
```

**File**: `pkg/cnservice/server.go` (modified, +7/-2)
```diff
@@ -101,6 +101,10 @@ func NewService(
 	if err != nil {
 		return nil, err
 	}
+	group := morpc.CertGroup{Account: cfg.ComputeGroupAccount, Name: cfg.ComputeGroup}
+	if err := security.CheckOwnGroup(group); err != nil {
+		return nil, err
+	}
 	security.Apply(&cfg.RPC)
 
 	//set frontend parameters
@@ -284,7 +288,8 @@ func NewService(
 				}
 			}),
 		),
-		morpc.WithServerDisableAutoCancelContext())
+		morpc.WithServerDisableAutoCancelContext(),
+		morpc.WithServerSecurity(security.ForQueries(group)))
 	if err != nil {
 		return nil, err
 	}
@@ -295,7 +300,7 @@ func NewService(
 	c, err := cnclient.NewPipelineClient(
 		cfg.UUID,
 		srv.pipelineServiceServiceAddr(),
-		&cnclient.PipelineConfig{RPC: cfg.RPC},
+		&cnclient.PipelineConfig{RPC: cfg.RPC, Security: security.ForQueries(group)},
 	)
 	if err != nil {
 		return nil, err
```

**File**: `pkg/cnservice/types.go` (modified, +1/-1)
```diff
@@ -233,7 +233,7 @@ type Config struct {
 	// RPC rpc config used to build txn sender
 	RPC rpc.Config `toml:"rpc"`
 
-	// Security has the certificate files for mutual TLS with the TN.
+	// Security sets which connections from and to this CN use mutual TLS.
 	Security morpc.SecurityConfig `toml:"security"`
 
 	// Cluster configuration
```

**File**: `pkg/common/morpc/backend.go` (modified, +14/-1)
```diff
@@ -220,6 +220,7 @@ type remoteBackend struct {
 	rateLimitLogger *logutil.RateLimitedLogger
 	codec           Codec
 	conn            goetty.IOSession
+	plainOptions    []goetty.Option // for a plain connection if the remote has no TLS
 	writeC          chan *Future
 	waitWriteC      chan struct{}
 	stopWriteC      chan struct{}
@@ -355,10 +356,13 @@ func NewRemoteBackend(
 		rb.options.goettyOptions = append(rb.options.goettyOptions,
 			goetty.WithSessionDisableAutoResetInBuffer())
 	}
-	if secure, err := rb.options.security.clientOption(remote); err != nil {
+	if secure, plainFallback, err := rb.options.security.clientOption(remote); err != nil {
 		rb.logger.Error("connect to remote failed", append(rb.logFields(), zap.Error(err))...)
 		return nil, err
 	} else if secure != nil {
+		if plainFallback {
+			rb.plainOptions = rb.options.goettyOptions
+		}
 		// The slice can be shared with the backends of other addresses.
 		rb.options.goettyOptions = append(slices.Clone(rb.options.goettyOptions), secure)
 	}
@@ -1348,6 +1352,15 @@ func (rb *remoteBackend) resetConn(phase connectPhase) error {
 			retryWait = connectRetryTick
 		}
 		err := rb.conn.Connect(rb.remote, attemptTimeout)
+		if err != nil && phase == initialConnect && rb.plainOptions != nil && hasNoTLS(err) {
+			// No other goroutine uses the backend yet.
+			rb.logger.Info("remote has no TLS, use a plain connection to the trusted address",
+				append(rb.logFields(), zap.NamedError("handshake", err))...)
+			_ = rb.conn.Close()
+			rb.conn = goetty.NewIOSession(rb.plainOptions...)
+			rb.plainOptions = nil
+			err = rb.conn.Connect(rb.remote, attemptTimeout)
+		}
 		finished := rb.options.connectNow()
 		rb.metrics.observeConnectAttempt(phase, finished.Sub(dialStart), err)
 		attemptFields := func() []zap.Field {
```

#### Recent Merged Pull Requests:
- **PR #37307** (2027-01-02): [4.2-dev] tae: keep GC protection until a table drop commits (@XuPeng-SH)
- **PR #37306** (2027-01-01): [4.2-dev] test: consolidate CCPR iteration fixtures and verify retry state (@XuPeng-SH)
- **PR #37305** (2027-01-01): [4.2-dev] publication: respect the GC retention period for dropped CCPR logs (@XuPeng-SH)
- **PR #37303** (2027-01-01): [4.2-dev] perf(disttae): refresh each statistics key once and reduce changed-table allocations (@XuPeng-SH)
- **PR #37301** (2027-01-01): [4.2-dev] fix: keep healthy SHOW PROCESSLIST sessions visible during CN outages (@XuPeng-SH)
- **PR #37300** (2027-01-01): fix(sql): relay unpartitioned S3 UPDATE changed-row counts (@ck89119)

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

## X. system,fulltext2): harden load budget, V6 decode bounds, INCLUDE metadata, datal

**RULE**:
When implementing operations in `pkg/common/system/init_output_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `70e3b3c6`: system,fulltext2): harden load budget, V6 decode bounds, INCLUDE metadata, datalink errors, and deep pagination. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/common/system/init_output_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
		initMem uint64
			name:    "container without controllers or host stats",
			initMem: 0,
			src:     quotaSources{inContainer: true, cpuStats: failCPU, memLimit: failMem, hostMemory: failHost},
			wantMem: 0,
		},
		{
			name:    "container without controllers falls back to host memory at init",
			initMem: 0,
			src:     quotaSources{inContainer: true, cpuStats: failCPU, memLimit: failMem, hostMemory: host},
			want: "matrixone: failed to get cgroup cpu stats: no cgroup controller\n" +
				"matrixone: failed to get cgroup mem limit: no cgroup controller\n",
			wantCPU: 3,
			wantMem: NormalizeMemoryCapacity(hostTotal),
			name:    "container preserves known quota on transient cgroup read error",
			initMem: 4 << 30,
			src:     quotaSources{inContainer: true, cpuStats: failCPU, memLimit: failMem, hostMemory: host},
			wantMem: 4 << 30,
		},
		{
			name:    "container preserves known quota on zero cgroup reading",
			initMem: 4 << 30,
			src: quotaSources{
				inContainer: true,
				cpuStats:    failCPU,
				memLimit:    func(int) (int64, error) { return 0, nil },
				hostMemory:  host,
			},
			want:    "matrixone: failed to get cgroup cpu stats: no cgroup controller\n",
			want
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
			name: "container without controllers or host stats",
			src:  quotaSources{inContainer: true, cpuStats: failCPU, memLimit: failMem, hostMemory: failHost},
			wantMem: 5,
			name: "container without controllers falls back to host memory",
			src:  quotaSources{inContainer: true, cpuStats: failCPU, memLimit: failMem, hostMemory: host},
			memoryTotal.Store(5)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `70e3b3c6` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
