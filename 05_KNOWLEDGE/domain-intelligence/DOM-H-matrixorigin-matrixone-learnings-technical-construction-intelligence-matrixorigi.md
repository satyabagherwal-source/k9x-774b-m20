# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: matrixorigin-matrixone-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin-matrixone-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T23:35:15.508Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-matrixorigin-matrixone-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin-matrixone-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T23:35:15.508Z`  
> **Learning ID**: `LEARN-EVO-matrixorigin-matrixone-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin-matrixone-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source**: github ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Source Version**: `9e6e3482`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-26T23:35:08.289Z  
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
> **Harvest Timestamp**: 2026-12-26T23:35:08.282Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `matrixorigin/matrixone`
- **Description**: AI-native HTAP database with Git-for-Data and built-in vector search, serving as the data and memory backbone for intelligent agents and applications.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 2077 stars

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

### Incident Patch 1: `1b4fe3f8` (2026-12-26)
**Commit Message**: fix(sql): round decimal text assigned to integer columns in strict mode (#36137)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Fixes #33141

## What this PR does / why we need it:

Strict INSERT SELECT and JOIN UPDATE rejected numeric strings such as
`1.5` and `1e2` when assigning them to integer columns. Non-strict
assignment rounded fractional inputs silently.

Use the existing exact decimal parser for complete numeric text in both
modes. Round ties away from zero and emit Note 1265 when conversion
discards a nonzero fraction. Exact integers such as `100e-2` need no
note. Keep strict errors for malformed text and overflow, and preserve
the existing clipping and suffix warnings in non-strict and IGNORE
assignments. Explicit CAST and external file parsing keep their existing
behavior.

The prepared-statement tests now distinguish text `2.5` (stored as 3)
from `float64(2.5)` (stored as 2). They also check that malformed and
out-of-range values leave no row and that the statement can be reused
after each error. Under IGNORE, `12.9` produces Note 1

**File**: `pkg/sql/plan/function/func_cast.go` (modified, +70/-39)
```diff
@@ -7825,6 +7825,7 @@ func strToSignedWithProc[T constraints.Signed](
 	var i uint64
 	var l = uint64(length)
 	isBinary := to.ArgumentIsBin(0)
+	// Complete decimal and scientific character input uses the assignment contract.
 	if mode.isAssignment() {
 		bitSize = integerAssignmentBitSize(to.GetType(), bitSize)
 		if isBinary && IsBinaryCharacterType(from.GetType()) {
@@ -7879,15 +7880,18 @@ func strToSignedWithProc[T constraints.Signed](
 					if moerr.IsMoErrCode(err, moerr.ErrOutOfRange) {
 						return err
 					}
-					if (mode == castModeAssignmentIgnore || (mode == castModeAssignment && !isStrictSqlMode(proc))) &&
-						!isBinary && !isAssignmentSpecialNumericSyntax(s) {
-						if prefix, hasPrefix, truncated, prefixErr := assignmentIntegerPrefix(s); hasPrefix {
+					if mode.isAssignment() && !isBinary && !isAssignmentSpecialNumericSyntax(s) {
+						adjustAssignment := mode == castModeAssignmentIgnore ||
+							(mode == castModeAssignment && !isStrictSqlMode(proc))
+						if prefix, hasPrefix, truncated, adjusted, prefixErr := assignmentIntegerPrefix(s); hasPrefix {
 							if prefixErr == nil {
 								var prefixed int64
 								prefixed, prefixErr = parseSignedCastString(prefix, bitSize)
-								if prefixErr == nil {
+								if prefixErr == nil && (adjustAssignment || !truncated) {
 									if truncated {
 										appendTruncatedAssignmentConversionWarning(proc, "INTEGER", s)
+									} else if adjusted {
+										appendAdjustedAssignmentConversionNote(proc, "INTEGER", s)
 									}
 									result = T(prefixed)
 									if err = to.Append(result, false); err != nil {
@@ -7896,7 +7900,7 @@ func strToSignedWithProc[T constraints.Signed](
 									continue
 								}
 							}
-							if errors.Is(prefixErr, strconv.ErrRange) {
+							if adjustAssignment && errors.Is(prefixErr, strconv.ErrRange) {
 								clipped := int64(maxBitValue(bitSize - 1))
 								if strings.HasPrefix(prefix, "-") {
 									clipped = -int64(uint64(1) << (bitSize - 1))
@@ -7907,8 +7911,10 @@ func strToSignedWithProc[T constraints.Signed](
 								}
 								continue
 							}
-							err = prefixErr
-						} else if isIntegerLexicalConversionError(err) {
+							if adjustAssignment || !truncated {
+								err = prefixErr
+							}
+						} else if adjustAssignment && isIntegerLexicalConversionError(err) {
 							appendInvalidAssignmentConversionWarning(proc, "INTEGER", s)
 							result = 0
 							if err = to.Append(result, false); err != nil {
@@ -8172,6 +8178,19 @@ func appendTruncatedAssignmentConversionWarning(proc *process.Process, targetTyp
 	)
 }
 
+func appendAdjustedAssignmentConversionNote(proc *process.Process, targetType, value string) {
+	if proc == nil {
+		return
+	}
+	message := util.Abbreviate(fmt.Sprintf("Data truncated for %s value: '%-.128s'", targetType, value), -1)
+	if appender, ok := proc.GetWarningSink().(process.NoteDiagnosticAppender); ok {
+		appender.AppendNoteDiagnostic(moerr.WARN_DATA_TRUNCATED, message)
+		return
+	}
+	// Legacy sinks cannot retain the note level; keep the diagnostic visible.
+	appendTruncatedAssignmentConversionWarning(proc, targetType, value)
+}
+
 func appendTemporalAssignmentConversionWarning(proc *process.Process, targetType, value string) {
 	if proc == nil {
 		return
@@ -8191,47 +8210,48 @@ func appendTemporalAssignmentConversionWarning(proc *process.Process, targetType
 // numeric. The shared parser keeps precision beyond float64 and bounds work by
 // input length, even for large exponents.
 func ParseDecimalInteger(value string) (string, error) {
-	integer, hasPrefix, truncated, err := assignmentIntegerPrefix(value)
+	integer, hasPrefix, truncated, _, err := assignmentIntegerPrefix(value)
 	if !hasPrefix || truncated {
 		return "", strconv.ErrSyntax
 	}
 	return integer, err
 }
 
 // assignmentIntegerPrefix returns the exact decimal prefix rounded to an
-// integer using assignment semantics and whether a non-whitespace suffix is
-// discarded. It is intentionally separate from leadingDecimalIntegerPrefix,
-// which serves explicit casts and truncates at the decimal point. hasPrefix
-// distinguishes lexical values such as "abc" from numeric values that round
-// to zero.
-func assignmentIntegerPrefix(s string) (integer string, hasPrefix, truncated bool, err error) {
+// integer using assignment semantics, whether a non-whitespace suffix is
+// discarded, and whether rounding discards a nonzero fraction. It is
+// intentionally separate from leadingDecimalIntegerPrefix, which serves
+// explicit casts and truncates at the decimal point. hasPrefix distinguishes
+// lexical values such as "abc" from numeric values that round to zero.
+func assignmentIntegerPrefix(s string) (integer string, hasPrefix, truncated, adjusted bool, err error) {
 	prefix, negative, ok := scanDecimalFloatPrefix(s)
 	if !ok {
-		return "", false, false, nil
+		return "", false, false, false, nil
 	}
 	prefixEnd := skipASCIISpace(s, 0) + len(prefix)
 	truncated = ski
```

**File**: `pkg/sql/plan/function/func_cast_ignore_test.go` (modified, +112/-2)
```diff
@@ -55,6 +55,41 @@ func runAssignmentIgnoreStringCast(t *testing.T, sourceType, targetType types.Ty
 	return result, session, nil
 }
 
+func runAssignmentStringCast(t *testing.T, targetType types.Type,
+	values []string, nulls []bool, sqlMode string) (*vector.Vector, *numericWarningSession, error) {
+	t.Helper()
+	session := &numericWarningSession{}
+	proc := newMemoryFunctionTestProcess(t)
+	t.Cleanup(func() {
+		proc.Free()
+		require.Zero(t, proc.Mp().CurrNB())
+	})
+	proc.Session = session
+	proc.SetResolveVariableFunc(func(name string, _, _ bool) (interface{}, error) {
+		if name == "sql_mode" {
+			return sqlMode, nil
+		}
+		return nil, nil
+	})
+	tc := NewFunctionTestCase(
+		proc,
+		[]FunctionTestInput{
+			NewFunctionTestInput(types.T_varchar.ToType(), values, nulls),
+			NewFunctionTestInput(targetType, emptyCastTargetValues(targetType), nil),
+		},
+		NewFunctionTestResult(targetType, false, nil, nil),
+		NewAssignCast,
+	)
+	t.Cleanup(tc.Free)
+	result, err := tc.DebugRun()
+	if err != nil {
+		return nil, session, err
+	}
+	require.Equal(t, targetType, *result.GetType())
+	require.Equal(t, len(values), result.Length())
+	return result, session, nil
+}
+
 func emptyCastTargetValues(typ types.Type) any {
 	switch typ.Oid {
 	case types.T_int8:
@@ -121,7 +156,7 @@ func TestAssignmentIgnoreAdjustsLexicalNumericAndTemporalValues(t *testing.T) {
 			stripWarningMessages(session.warnings))
 	})
 
-	t.Run("complete unsigned decimal and exponent do not warn", func(t *testing.T) {
+	t.Run("complete unsigned values note only fractional adjustment", func(t *testing.T) {
 		result, session, err := runAssignmentIgnoreStringCast(
 			t, types.T_varchar.ToType(), types.T_uint32.ToType(),
 			[]string{"12.9", "1e2", "12.9tail", "1e2tail"}, nil, false)
@@ -131,6 +166,8 @@ func TestAssignmentIgnoreAdjustsLexicalNumericAndTemporalValues(t *testing.T) {
 			{code: moerr.WARN_DATA_TRUNCATED},
 			{code: moerr.WARN_DATA_TRUNCATED},
 		}, stripWarningMessages(session.warnings))
+		require.Equal(t, []numericWarning{{code: moerr.WARN_DATA_TRUNCATED}},
+			stripWarningMessages(session.notes))
 	})
 
 	t.Run("fraction and exponent numeric prefixes round", func(t *testing.T) {
@@ -146,6 +183,8 @@ func TestAssignmentIgnoreAdjustsLexicalNumericAndTemporalValues(t *testing.T) {
 			{code: moerr.WARN_DATA_TRUNCATED},
 			{code: moerr.WARN_DATA_TRUNCATED},
 		}, stripWarningMessages(session.warnings))
+		require.Equal(t, []numericWarning{{code: moerr.WARN_DATA_TRUNCATED}},
+			stripWarningMessages(session.notes))
 	})
 
 	t.Run("unsigned negative clips to zero", func(t *testing.T) {
@@ -511,7 +550,7 @@ func TestAssignmentPrefixClassification(t *testing.T) {
 		{value: "abc", hasIntegerPrefix: false, hasDecimalPrefix: false},
 	} {
 		t.Run(tc.value, func(t *testing.T) {
-			integerPrefix, hasIntegerPrefix, truncated, err := assignmentIntegerPrefix(tc.value)
+			integerPrefix, hasIntegerPrefix, truncated, _, err := assignmentIntegerPrefix(tc.value)
 			require.NoError(t, err)
 			require.Equal(t, tc.hasIntegerPrefix, hasIntegerPrefix)
 			require.Equal(t, tc.truncated, truncated)
@@ -553,6 +592,77 @@ func TestAssignmentIgnoreClipsRoundedStringToIntegerBounds(t *testing.T) {
 	}
 }
 
+func TestAssignmentDecimalTextSQLModes(t *testing.T) {
+	for _, sqlMode := range []string{"STRICT_TRANS_TABLES", ""} {
+		name := "nonstrict"
+		if sqlMode != "" {
+			name = "strict"
+		}
+		t.Run(name+"/signed", func(t *testing.T) {
+			result, session, err := runAssignmentStringCast(t, types.T_int64.ToType(),
+				[]string{"1.5", "-1.5", "2.5", "1e2", "1.0", "100e-2", "1.4"}, nil, sqlMode)
+			require.NoError(t, err)
+			require.Equal(t, []int64{2, -2, 3, 100, 1, 1, 1},
+				vector.MustFixedColWithTypeCheck[int64](result))
+			require.Empty(t, session.warnings)
+			require.Equal(t, []numericWarning{
+				{code: moerr.WARN_DATA_TRUNCATED},
+				{code: moerr.WARN_DATA_TRUNCATED},
+				{code: moerr.WARN_DATA_TRUNCATED},
+				{code: moerr.WARN_DATA_TRUNCATED},
+			}, stripWarningMessages(session.notes))
+		})
+
+		t.Run(name+"/unsigned", func(t *testing.T) {
+			result, session, err := runAssignmentStringCast(t, types.T_uint64.ToType(),
+				[]string{"1.5", "2.5", "1e2", "1.0", "100e-2", "1.4"}, nil, sqlMode)
+			require.NoError(t, err)
+			require.Equal(t, []uint64{2, 3, 100, 1, 1, 1},
+				vector.MustFixedColWithTypeCheck[uint64](result))
+			require.Empty(t, session.warnings)
+			require.Equal(t, []numericWarning{
+				{code: moerr.WARN_DATA_TRUNCATED},
+				{code: moerr.WARN_DATA_TRUNCATED},
+				{code: moerr.WARN_DATA_TRUNCATED},
+			}, stripWarningMessages(session.notes))
+		})
+	}
+}
+
+func TestAssignmentDecimalTextStrictControls(t *testing.T) {
+	for _, tc := range []struct {
+		name   string
+		target types.Type
+		value  string
+	}{
+		{name: "signed suffix", target: types.T_int64.ToType(), value: "1.5tail"},
+		{name: "signed invalid", target: types.T_int64.ToType(), value: "abc"},
+		{name: "signed rounded overflow", target: types.T_in
```

**File**: `pkg/sql/plan/function/func_explicit_cast_test.go` (modified, +5/-0)
```diff
@@ -430,6 +430,7 @@ type numericWarning struct {
 
 type numericWarningSession struct {
 	warnings []numericWarning
+	notes    []numericWarning
 }
 
 func (*numericWarningSession) GetTempTable(string, string) (string, bool) { return "", false }
@@ -441,6 +442,10 @@ func (s *numericWarningSession) AppendWarningDiagnostic(code uint16, msg string)
 	s.warnings = append(s.warnings, numericWarning{code: code, msg: msg})
 }
 
+func (s *numericWarningSession) AppendNoteDiagnostic(code uint16, msg string) {
+	s.notes = append(s.notes, numericWarning{code: code, msg: msg})
+}
+
 func TestNumericStringPrefixWarning(t *testing.T) {
 	session := &numericWarningSession{}
 	proc := &process.Process{Session: session}
```

**File**: `pkg/tests/issues/issue_28469_test.go` (modified, +17/-5)
```diff
@@ -106,13 +106,16 @@ func TestIssue28469IntegerAssignment(t *testing.T) {
 			}
 			mustExec(t, ctx, conn, "delete from dst where id=1")
 			_, err = stmt.ExecContext(ctx, "2.5")
-			require.Error(t, err)
+			require.NoError(t, err)
 			var count int
 			require.NoError(t, conn.QueryRowContext(ctx, "select count(*) from dst").Scan(&count))
-			require.Zero(t, count)
+			require.Equal(t, 1, count)
+			var got int64
+			require.NoError(t, conn.QueryRowContext(ctx, "select v from dst").Scan(&got))
+			require.Equal(t, int64(3), got)
+			mustExec(t, ctx, conn, "delete from dst where id=1")
 			_, err = stmt.ExecContext(ctx, float64(-2.5))
 			require.NoError(t, err)
-			var got int64
 			require.NoError(t, conn.QueryRowContext(ctx, "select v from dst").Scan(&got))
 			require.Equal(t, int64(-2), got)
 		})
@@ -135,22 +138,31 @@ func TestIssue28469IntegerAssignment(t *testing.T) {
 				{name: "integer_again", v: int64(127), u: uint64(math.MaxUint64), wantV: 127, wantU: math.MaxUint64},
 				{name: "null", wantNull: true},
 				{name: "string", v: "7", u: "8", wantV: 7, wantU: 8},
-				{name: "string_fraction", v: "2.5", u: int64(9), wantError: true},
+				{name: "string_fraction", v: "2.5", u: "2.5", wantV: 3, wantU: 3},
+				{name: "string_malformed", v: "malformed", u: int64(1), wantError: true},
 				{name: "signed_overflow", v: int64(128), u: uint64(0), wantError: true},
 				{name: "unsigned_underflow", v: int64(1), u: int64(-1), wantError: true},
+				{name: "unsigned_overflow", v: int64(1), u: "1e100", wantError: true},
 				{name: "recover", v: int64(9), u: uint64(9), wantV: 9, wantU: 9},
 			} {
 				t.Run(tc.name, func(t *testing.T) {
 					mustExec(t, ctx, conn, "delete from integer_reuse where id=1")
 					_, err := stmt.ExecContext(ctx, tc.v, tc.u)
 					if tc.wantError {
 						require.Error(t, err)
-						if tc.name == "signed_overflow" || tc.name == "unsigned_underflow" {
+						if tc.name == "signed_overflow" || tc.name == "unsigned_underflow" || tc.name == "unsigned_overflow" {
 							require.ErrorContains(t, err, "out of range")
 						}
 						var changed int
 						require.NoError(t, conn.QueryRowContext(ctx, "select count(*) from integer_reuse").Scan(&changed))
 						require.Zero(t, changed)
+						_, err = stmt.ExecContext(ctx, int64(9), uint64(9))
+						require.NoError(t, err)
+						var recoveredV int64
+						var recoveredU uint64
+						require.NoError(t, conn.QueryRowContext(ctx, "select v,u from integer_reuse where id=1").Scan(&recoveredV, &recoveredU))
+						require.Equal(t, int64(9), recoveredV)
+						require.Equal(t, uint64(9), recoveredU)
 						return
 					}
 					require.NoError(t, err)
```

**File**: `pkg/tests/issues/issue_28680_test.go` (modified, +12/-2)
```diff
@@ -114,7 +114,7 @@ func TestIssue28680IgnoreConversionExecutionBoundaries(t *testing.T) {
 		requireWarningCodes(t, ctx, conn, map[uint16]int{1265: 1})
 		_, err = insertStmt.ExecContext(ctx, 5, "12.9", "1.25", "2024-01-04")
 		require.NoError(t, err)
-		requireNoWarnings(t, ctx, conn)
+		requireNoteCodes(t, ctx, conn, map[uint16]int{1265: 1})
 		_, err = insertStmt.ExecContext(ctx, 6, "12.9tail", "1.25", "2024-01-05")
 		require.NoError(t, err)
 		requireWarningCodes(t, ctx, conn, map[uint16]int{1265: 1})
@@ -345,6 +345,16 @@ func requireNoWarnings(t *testing.T, ctx context.Context, conn *sql.Conn) {
 }
 
 func requireWarningCodes(t *testing.T, ctx context.Context, conn *sql.Conn, want map[uint16]int) {
+	t.Helper()
+	requireDiagnosticCodes(t, ctx, conn, "Warning", want)
+}
+
+func requireNoteCodes(t *testing.T, ctx context.Context, conn *sql.Conn, want map[uint16]int) {
+	t.Helper()
+	requireDiagnosticCodes(t, ctx, conn, "Note", want)
+}
+
+func requireDiagnosticCodes(t *testing.T, ctx context.Context, conn *sql.Conn, wantLevel string, want map[uint16]int) {
 	t.Helper()
 	rows, err := conn.QueryContext(ctx, "show warnings")
 	require.NoError(t, err)
@@ -355,7 +365,7 @@ func requireWarningCodes(t *testing.T, ctx context.Context, conn *sql.Conn, want
 		var level, message string
 		var code uint16
 		require.NoError(t, rows.Scan(&level, &code, &message))
-		require.Equal(t, "Warning", level)
+		require.Equal(t, wantLevel, level)
 		got[code]++
 	}
 	require.NoError(t, rows.Err())
```

**File**: `test/distributed/cases/dml/insert/issue_33141_integer_text_assignment.result` (added, +319/-0)
```diff
@@ -0,0 +1,319 @@
+drop database if exists issue_33141_integer_text_assignment;
+create database issue_33141_integer_text_assignment;
+use issue_33141_integer_text_assignment;
+set @issue_33141_saved_mode=@@session.sql_mode;
+create table int_text_src(id int primary key, s varchar(64));
+insert into int_text_src values
+(1,'1.5'),(2,'-1.5'),(3,'2.5'),(4,'1e2'),(5,'1.0'),(6,'100e-2'),
+(7,null),(8,'1.5tail'),(9,'abc'),(10,'127.5'),(11,'-0.5'),
+(12,'0x10'),(13,'0b10'),(14,'9007199254740992.6'),
+(15,'9223372036854775807.4'),(16,'-9223372036854775808.4'),
+(17,'18446744073709551615.4'),(18,'9223372036854775807.5'),
+(19,'18446744073709551615.5');
+create table int_text_dst(id int primary key, i bigint, u bigint unsigned);
+create table int_text_upd(id int primary key, i bigint default 0, u bigint unsigned default 0);
+insert into int_text_upd(id) select id from int_text_src;
+create table int_text_tiny(id int primary key, i tinyint, u tinyint unsigned);
+select cast('1.5' as signed) as si,cast('1.5' as unsigned) as ui,cast('1e2' as signed) as se;
+➤ si[-5,64,0]  ¦  ui[-5,64,0]  ¦  se[-5,64,0]  𝄀
+1  ¦  1  ¦  1
+show warnings;
+➤ Level[12,0,0]  ¦  Code[5,0,0]  ¦  Message[12,0,0]
+set sql_mode='STRICT_TRANS_TABLES';
+insert into int_text_dst(id,i) select id,s from int_text_src where id in (1,2,3) order by id;
+show warnings;
+➤ Level[12,0,0]  ¦  Code[5,0,0]  ¦  Message[12,0,0]  𝄀
+Note  ¦  1265  ¦  Data truncated for INTEGER value: '1.5'  𝄀
+Note  ¦  1265  ¦  Data truncated for INTEGER value: '-1.5'  𝄀
+Note  ¦  1265  ¦  Data truncated for INTEGER value: '2.5'
+insert into int_text_dst(id,u) select id+100,s from int_text_src where id in (1,3) order by id;
+show warnings;
+➤ Level[12,0,0]  ¦  Code[5,0,0]  ¦  Message[12,0,0]  𝄀
+Note  ¦  1265  ¦  Data truncated for INTEGER value: '1.5'  𝄀
+Note  ¦  1265  ¦  Data truncated for INTEGER value: '2.5'
+insert into int_text_dst(id,i,u) select id,s,s from int_text_src where id=4;
+show warnings;
+➤ Level[12,0,0]  ¦  Code[5,0,0]  ¦  Message[12,0,0]
+insert into int_text_dst(id,i,u) select id,s,s from int_text_src where id in (5,6,7,12,13) order by id;
+show warnings;
+➤ Level[12,0,0]  ¦  Code[5,0,0]  ¦  Message[12,0,0]
+select id,i,u from int_text_dst order by id;
+➤ id[4,32,0]  ¦  i[-5,64,0]  ¦  u[-5,64,0]  𝄀
+1  ¦  2  ¦  null  𝄀
+2  ¦  -2  ¦  null  𝄀
+3  ¦  3  ¦  null  𝄀
+4  ¦  100  ¦  100  𝄀
+5  ¦  1  ¦  1  𝄀
+6  ¦  1  ¦  1  𝄀
+7  ¦  null  ¦  null  𝄀
+12  ¦  16  ¦  16  𝄀
+13  ¦  2  ¦  2  𝄀
+101  ¦  null  ¦  2  𝄀
+103  ¦  null  ¦  3
+update int_text_upd d join int_text_src s on d.id=s.id set d.i=s.s where s.id in (1,2,3);
+show warnings;
+➤ Level[12,0,0]  ¦  Code[5,0,0]  ¦  Message[12,0,0]  𝄀
+Note  ¦  1265  ¦  Data truncated for INTEGER value: '1.5'  𝄀
+Note  ¦  1265  ¦  Data truncated for INTEGER value: '-1.5'  𝄀
+Note  ¦  1265  ¦  Data truncated for INTEGER value: '2.5'
+update int_text_upd d join int_text_src s on d.id=s.id set d.u=s.s where s.id in (1,3);
+show warnings;
+➤ Level[12,0,0]  ¦  Code[5,0,0]  ¦  Message[12,0,0]  𝄀
+Note  ¦  1265  ¦  Data truncated for INTEGER value: '1.5'  𝄀
+Note  ¦  1265  ¦  Data truncated for INTEGER value: '2.5'
+update int_text_upd d join int_text_src s on d.id=s.id set d.i=s.s,d.u=s.s where s.id=4;
+show warnings;
+➤ Level[12,0,0]  ¦  Code[5,0,0]  ¦  Message[12,0,0]
+select id,i,u from int_text_upd where id<=4 order by id;
+➤ id[4,32,0]  ¦  i[-5,64,0]  ¦  u[-5,64,0]  𝄀
+1  ¦  2  ¦  2  𝄀
+2  ¦  -2  ¦  0  𝄀
+3  ¦  3  ¦  3  𝄀
+4  ¦  100  ¦  100
+insert into int_text_dst(id,i) select id,s from int_text_src where id in (14,15,16) order by id;
+show warnings;
+➤ Level[12,0,0]  ¦  Code[5,0,0]  ¦  Message[12,0,0]  𝄀
+Note  ¦  1265  ¦  Data truncated for INTEGER value: '9007199254740992.6'  𝄀
+Note  ¦  1265  ¦  Data truncated for INTEGER value: '9223372036854775807.4'  𝄀
+Note  ¦  1265  ¦  Data truncated for INTEGER value: '-9223372036854775808.4'
+insert into int_text_dst(id,u) select id,s from int_text_src where id=17;
+show warnings;
+➤ Level[12,0,0]  ¦  Code[5,0,0]  ¦  Message[12,0,0]  𝄀
+Note  ¦  1265  ¦  Data truncated for INTEGER value: '18446744073709551615.4'
+select id,i,u from int_text_dst where id between 14 and 17 order by id;
+➤ id[4,32,0]  ¦  i[-5,64,0]  ¦  u[-5,64,0]  𝄀
+14  ¦  9007199254740993  ¦  null  𝄀
+15  ¦  9223372036854775807  ¦  null  𝄀
+16  ¦  -9223372036854775808  ¦  null  𝄀
+17  ¦  null  ¦  18446744073709551615
+insert into int_text_dst(id,i) select id,s from int_text_src where id=18;
+Data truncation: data out of range: data type int64, value '9223372036854775807.5'
+show warnings;
+➤ Level[12,0,0]  ¦  Code[5,0,0]  ¦  Message[12,0,0]  𝄀
+Error  ¦  1690  ¦  data out of range: data type int64, value '9223372036854775807.5'
+insert into int_text_dst(id,u) select id,s from int_text_src where id=19;
+Data truncation: data out of range: data type uint64, value '18446744073709551615.5'
+show warnings;
+➤ Level[12,0,0]  ¦  Code[5,0,0]  ¦  Message[12,0,0]  𝄀
+Error  ¦  1690  ¦  data 
```

**File**: `test/distributed/cases/dml/insert/issue_33141_integer_text_assignment.sql` (added, +163/-0)
```diff
@@ -0,0 +1,163 @@
+-- @suite
+-- @case
+-- @desc: strict and non-strict DML round complete decimal/scientific text assigned to integers
+-- @label:bvt
+
+drop database if exists issue_33141_integer_text_assignment;
+create database issue_33141_integer_text_assignment;
+use issue_33141_integer_text_assignment;
+set @issue_33141_saved_mode=@@session.sql_mode;
+
+create table int_text_src(id int primary key, s varchar(64));
+insert into int_text_src values
+(1,'1.5'),(2,'-1.5'),(3,'2.5'),(4,'1e2'),(5,'1.0'),(6,'100e-2'),
+(7,null),(8,'1.5tail'),(9,'abc'),(10,'127.5'),(11,'-0.5'),
+(12,'0x10'),(13,'0b10'),(14,'9007199254740992.6'),
+(15,'9223372036854775807.4'),(16,'-9223372036854775808.4'),
+(17,'18446744073709551615.4'),(18,'9223372036854775807.5'),
+(19,'18446744073709551615.5');
+create table int_text_dst(id int primary key, i bigint, u bigint unsigned);
+create table int_text_upd(id int primary key, i bigint default 0, u bigint unsigned default 0);
+insert into int_text_upd(id) select id from int_text_src;
+create table int_text_tiny(id int primary key, i tinyint, u tinyint unsigned);
+
+-- Explicit CAST keeps its independent expression semantics.
+select cast('1.5' as signed) as si,cast('1.5' as unsigned) as ui,cast('1e2' as signed) as se;
+show warnings;
+
+-- Strict INSERT SELECT accepts complete numeric text and warns only for adjustments.
+set sql_mode='STRICT_TRANS_TABLES';
+insert into int_text_dst(id,i) select id,s from int_text_src where id in (1,2,3) order by id;
+show warnings;
+insert into int_text_dst(id,u) select id+100,s from int_text_src where id in (1,3) order by id;
+show warnings;
+insert into int_text_dst(id,i,u) select id,s,s from int_text_src where id=4;
+show warnings;
+insert into int_text_dst(id,i,u) select id,s,s from int_text_src where id in (5,6,7,12,13) order by id;
+show warnings;
+select id,i,u from int_text_dst order by id;
+
+-- Strict JOIN UPDATE uses the same assignment conversion and diagnostics.
+update int_text_upd d join int_text_src s on d.id=s.id set d.i=s.s where s.id in (1,2,3);
+show warnings;
+update int_text_upd d join int_text_src s on d.id=s.id set d.u=s.s where s.id in (1,3);
+show warnings;
+update int_text_upd d join int_text_src s on d.id=s.id set d.i=s.s,d.u=s.s where s.id=4;
+show warnings;
+select id,i,u from int_text_upd where id<=4 order by id;
+
+-- Exact rounding remains precise beyond float64 and at signed/unsigned extrema.
+insert into int_text_dst(id,i) select id,s from int_text_src where id in (14,15,16) order by id;
+show warnings;
+insert into int_text_dst(id,u) select id,s from int_text_src where id=17;
+show warnings;
+select id,i,u from int_text_dst where id between 14 and 17 order by id;
+
+-- Strict overflow and negative unsigned assignments still fail without partial rows.
+insert into int_text_dst(id,i) select id,s from int_text_src where id=18;
+show warnings;
+insert into int_text_dst(id,u) select id,s from int_text_src where id=19;
+show warnings;
+insert into int_text_tiny(id,i) select id,s from int_text_src where id=10;
+show warnings;
+insert into int_text_tiny(id,u) select id,s from int_text_src where id=11;
+show warnings;
+select count(*) as strict_range_rows from int_text_dst where id in (18,19);
+select count(*) as strict_tiny_rows from int_text_tiny;
+
+-- Strict invalid/suffix policy and statement rollback remain intact.
+insert into int_text_dst(id,i) select id,s from int_text_src where id=8;
+show warnings;
+insert into int_text_dst(id,i) select id,s from int_text_src where id=9;
+show warnings;
+insert into int_text_dst(id,i) select id+200,s from int_text_src where id in (1,8) order by id;
+show warnings;
+select count(*) as strict_rollback_rows from int_text_dst where id>=200;
+update int_text_upd d join int_text_src s on d.id=s.id set d.i=s.s where s.id=8;
+show warnings;
+update int_text_upd set i=99 where id=1;
+update int_text_upd d join int_text_src s on d.id=s.id set d.i=s.s where s.id in (1,8);
+select id,i from int_text_upd where id in (1,8) order by id;
+
+-- Non-strict INSERT SELECT and JOIN UPDATE expose the same adjusted values.
+set sql_mode='';
+truncate table int_text_dst;
+update int_text_upd set i=0,u=0;
+insert into int_text_dst(id,i) select id,s from int_text_src where id in (1,2,3) order by id;
+show warnings;
+insert into int_text_dst(id,u) select id+100,s from int_text_src where id in (1,3) order by id;
+show warnings;
+insert into int_text_dst(id,i,u) select id,s,s from int_text_src where id=4;
+show warnings;
+select id,i,u from int_text_dst order by id;
+update int_text_upd d join int_text_src s on d.id=s.id set d.i=s.s where s.id in (1,2,3);
+show warnings;
+update int_text_upd d join int_text_src s on d.id=s.id set d.u=s.s where s.id in (1,3);
+show warnings;
+update int_text_upd d join int_text_src s on d.id=s.id set d.i=s.s,d.u=s.s where s.id=4;
+show warnings;
+select id,i,u from int_text_upd where id<=4 order by id;
+
+-- Non-strict suffix, invalid, overflow and negative unsigned policies
```

---

### Incident Patch 2: `c9bdbfb1` (2026-12-26)
**Commit Message**: fix(sql): guard outer MIN/MAX preaggregation with analyzed key coverage (#36231)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [x] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Fixes #36189

## What this PR does / why we need it:

The cost model from #36027 assumed uniform key overlap. Even with equal
distinct counts and identical bounds, two sparse sets can have very few
keys in common. Preaggregating the entire fact table then does much more
work than joining first.

### Planning with exact membership

- Collect exact key membership before row sampling in the existing
ANALYZE scan. Require complete block and row coverage. Track at most two
integer columns, preferring a single-column primary key. Each bitmap
covers a span of up to 65,536 values. An eight-worker single-column pass
reserves up to 120 KiB. The existing 16 KiB protobuf budget gives
frequency records priority.
- For unfiltered MIN/MAX joins to that primary key, require coverage of
every non-NULL fact key. Count unmatched preserved rows in the
join-first aggregate and include a NULL group when costing
preaggregation. Require the for

**File**: `pkg/common/hashmap/inthashmap_test.go` (modified, +167/-0)
```diff
@@ -642,3 +642,170 @@ func TestIntHashMap_MarshalUnmarshal(t *testing.T) {
 	})
 
 }
+
+// A preview is speculative until commit. An absent proposed group may occur
+// more than once and precede the next accepted key. Its ID must never leak
+// into the dense mapping, even if the same unit is retried.
+func TestPreviewMatchedIntGroups(t *testing.T) {
+	for _, direct := range []bool{false, true} {
+		t.Run(map[bool]string{false: "hash", true: "direct"}[direct], func(t *testing.T) {
+			mp := mpool.MustNewZero()
+			defer func() { require.Zero(t, mp.CurrNB()) }()
+			g, err := NewIntHashMap(false, mp)
+			require.NoError(t, err)
+			defer g.Free()
+			if direct {
+				require.NoError(t, g.EnableDirectIndex())
+			}
+			b, err := NewIntHashMap(false, mp)
+			require.NoError(t, err)
+			defer b.Free()
+			vec := vector.NewVec(types.T_int64.ToType(), mp)
+			defer vec.Free(mp)
+			for _, k := range []int64{7, 0, 9, 5, -11, 0, 7, -11, 9, 0, 4, 5, 7, 4, -11, 9, 7} {
+				require.NoError(t, vector.AppendFixed(vec, k, false, mp))
+			}
+			v := []*vector.Vector{vec}
+			group, build := g.NewTransactionalIterator(), b.NewIterator()
+			_, _, err = build.Insert(0, 4, v)
+			require.NoError(t, err)
+			_, _, err = group.Insert(0, 1, v)
+			require.NoError(t, err)
+			var plan InsertPlan
+			for range 2 {
+				matched, missed, err := PreviewMatchedIntGroups(group, build, 4, 9, v, g.GroupCount(), &plan)
+				require.NoError(t, err)
+				require.Equal(t, 3, missed)
+				require.Equal(t, []uint64{2, 3, 2, 4}, matched)
+				require.Equal(t, uint64(1), g.GroupCount())
+				require.Equal(t, uint64(3), plan.NewGroups())
+				require.True(t, plan.complete, "space is available for all verified proposals")
+				require.Equal(t, []uint64{0, 2, 1, 0, 3, 2, 0, 4, 1}, plan.Values())
+				require.Equal(t, []uint8{0, 1, 0, 0, 1, 0, 0, 1, 0}, plan.Inserted())
+			}
+			ids, _, err := group.CommitPreview(&plan)
+			require.NoError(t, err)
+			require.Equal(t, []uint64{0, 2, 1, 0, 3, 2, 0, 4, 1}, ids)
+			require.Equal(t, uint64(4), g.GroupCount())
+			for _, tc := range []struct {
+				start, missed int
+				want          []uint64
+			}{{13, 2, []uint64{0, 0}}, {15, 0, []uint64{3, 1}}, {0, 0, []uint64{1, 2, 3, 4}}} {
+				_, missed, err := PreviewMatchedIntGroups(group, build, tc.start, len(tc.want), v, g.GroupCount(), &plan)
+				require.NoError(t, err)
+				require.Equal(t, tc.missed, missed)
+				require.Zero(t, plan.NewGroups())
+				ids, _, err = group.CommitPreview(&plan)
+				require.NoError(t, err)
+				require.Equal(t, tc.want, ids)
+				require.Equal(t, uint64(4), g.GroupCount())
+			}
+		})
+	}
+}
+
+func TestPreviewMatchedIntGroupsDirectMigration(t *testing.T) {
+	mp := mpool.MustNewZero()
+	defer func() { require.Zero(t, mp.CurrNB()) }()
+	g, err := NewIntHashMap(false, mp)
+	require.NoError(t, err)
+	defer g.Free()
+	require.NoError(t, g.EnableDirectIndex())
+	b, err := NewIntHashMap(false, mp)
+	require.NoError(t, err)
+	defer b.Free()
+	k := vector.NewVec(types.T_uint64.ToType(), mp)
+	defer k.Free(mp)
+	require.NoError(t, vector.AppendFixedList(k, []uint64{0, 1 << 61, 42, 42, 42, 42, 0, 0, 1 << 61, 42, 0, 0, 42, 42}, nil, mp))
+	vecs := []*vector.Vector{k}
+	group, build := g.NewTransactionalIterator(), b.NewIterator()
+	_, _, err = build.Insert(0, 2, vecs)
+	require.NoError(t, err)
+	var plan InsertPlan
+	_, missed, err := PreviewMatchedIntGroups(group, build, 2, 12, vecs, 0, &plan)
+	require.NoError(t, err)
+	require.Equal(t, 7, missed)
+	require.Equal(t, []uint64{0, 0, 0, 0, 1, 1, 2, 0, 1, 1, 0, 0}, plan.Values())
+	require.Equal(t, []uint8{0, 0, 0, 0, 1, 0, 1, 0, 0, 0, 0, 0}, plan.Inserted())
+	ids, _, err := group.CommitPreview(&plan)
+	require.NoError(t, err)
+	require.False(t, g.DirectIndexed())
+	require.Equal(t, []uint64{0, 0, 0, 0, 1, 1, 2, 0, 1, 1, 0, 0}, ids)
+	ids, _, err = group.Find(0, 3, vecs)
+	require.NoError(t, err)
+	require.Equal(t, []uint64{1, 2, 0}, ids)
+}
+
+// The group table grows independently of the already-built index. The
+// selection includes repeated rejected rows, collisions and arbitrary order.
+func TestPreviewMatchedIntGroupsResize(t *testing.T) {
+	mp := mpool.MustNewZero()
+	defer func() { require.Zero(t, mp.CurrNB()) }()
+	group, err := NewIntHashMap(false, mp)
+	require.NoError(t, err)
+	defer group.Free()
+	build, err := NewIntHashMap(false, mp)
+	require.NoError(t, err)
+	defer build.Free()
+	g, b := group.NewTransactionalIterator(), build.NewIterator()
+	v := vector.NewVec(types.T_int64.ToType(), mp)
+	defer v.Free(mp)
+	vecs := []*vector.Vector{v}
+	const keys = 32 * UnitLimit
+	for i := 0; i < keys; i++ {
+		require.NoError(t, vector.AppendFixed(v, int64(keys-1-i), false, mp))
+	}
+	for i := 0; i < keys; i += UnitLimit {
+		_, _, err = b.Insert(i, UnitLimit, vecs)
+		require.NoError(t, err)
+	}
+	want := make(map[int64]uint64)
+	var plan InsertPlan
+	for start := 0; start < 2*keys; start += UnitLimit {
+		out := make([]uint64, UnitLimit)
+		missing := 0
+		for j := range ou
```

**File**: `pkg/common/hashmap/iterator.go` (modified, +160/-0)
```diff
@@ -846,6 +846,166 @@ func (itr *transactionalIntIterator) Preflight(
 	return nil
 }
 
+// SupportsIntKeyLookup checks the encoding before a consumer accepts a batch
+// whose new groups must be validated against this index.
+func SupportsIntKeyLookup(build Iterator) bool {
+	b, ok := build.(*intHashMapIterator)
+	return ok && b != nil && b.mp != nil && !b.mp.hasNull
+}
+
+// PreviewMatchedIntGroups admits only keys in build. Committed groups must
+// be a subset of build. The returned build ordinals identify
+// newly matched keys and are borrowed until the next build lookup.
+// Plan values always belong to the grouping map, never the build map.
+func PreviewMatchedIntGroups(
+	groups TransactionalIterator, build Iterator, start, count int, vecs []*vector.Vector, base uint64, plan *InsertPlan,
+) ([]uint64, int, error) {
+	plan.reset()
+	g, ok := groups.(*transactionalIntIterator)
+	if plan == nil || !ok || g == nil || g.intHashMapIterator == nil || g.mp == nil || g.mp.hasNull ||
+		!SupportsIntKeyLookup(build) || g.intHashMapIterator == build || g.mp.rows != base ||
+		len(vecs) != 1 || vecs[0] == nil || !vecs[0].GetType().Oid.IsInteger() ||
+		vecs[0].IsDict() || vecs[0].HasNull() {
+		return nil, 0, mpool.ErrAllocationAccountInvalid
+	}
+	ids, valid, err := g.Find(start, count, vecs)
+	if err != nil {
+		return nil, 0, err
+	}
+	b := build.(*intHashMapIterator)
+	b.ensureCapacity(count)
+	n, runs := b.collectUnresolved(g.keys[:count], ids)
+	plan.direct = g.mp.direct != nil
+	clear(plan.inserted[:count])
+	matched, missed := 0, 0
+	if n > 0 {
+		b.findEncodedKeys(n)
+		// Compact only verified matches into the front of the lookup
+		// scratch. Keep the original positions to scatter the group IDs.
+		for i, id := range b.values[:n] {
+			row := b.keyOffs[i]
+			if runs {
+				end := uint32(b.zValues[i])
+				if id == 0 {
+					clear(valid[row:end])
+					missed += int(end - row)
+					continue
+				}
+				b.zValues[matched] = int64(end)
+			} else if id == 0 {
+				valid[row] = 0
+				missed++
+				continue
+			}
+			b.values[matched], b.keyOffs[matched] = id, row
+			matched++
+		}
+	}
+	plan.count, plan.base, plan.epoch = count, base, g.epoch
+	plan.complete, plan.version = true, g.mp.hashMap.Version()
+	if matched > 0 {
+		// The two maps have unrelated IDs. Reuse lookup scratch to plan
+		// only verified proposals, keeping the build ordinals for the join.
+		proposals := b.hashes[:matched]
+		var first [UnitLimit]uint8
+		if !plan.direct {
+			for i, row := range b.keyOffs[:matched] {
+				b.keys[i] = g.hashes[row]
+			}
+			plan.newGroups, plan.version, plan.complete, err = g.mp.hashMap.PlanInsertBatch(
+				matched, base, nil, b.keys[:matched], nil, proposals,
+				plan.slots[:matched], first[:matched], false, true)
+			if err != nil {
+				return nil, 0, err
+			}
+		}
+		if plan.direct || !plan.complete {
+			// A unique build ordinal is an exact key identity. Direct plans
+			// need no collision slots. A full hash table resolves them on resize.
+			clear(proposals)
+			plan.newGroups, err = previewMissingIntHashes(base, nil, b.values[:matched], proposals, first[:matched], false)
+			if err != nil {
+				return nil, 0, err
+			}
+		}
+		// Row numbers are increasing and row >= i. Expand backwards so
+		// scattering slots cannot overwrite another proposal's source.
+		for i := matched - 1; i >= 0; i-- {
+			row := b.keyOffs[i]
+			ids[row], plan.inserted[row] = proposals[i], first[i]
+			plan.slots[row] = plan.slots[i]
+			if runs {
+				for j := int64(row) + 1; j < b.zValues[i]; j++ {
+					ids[j] = proposals[i]
+				}
+			}
+		}
+		if plan.direct {
+			copy(plan.slots[:count], g.keys[:count])
+		}
+	}
+	plan.intOwner, plan.ready = g, true
+	return b.values[:matched], missed, nil
+}
+
+func sameFourKeys(v *[4]uint64, key uint64) bool {
+	return (v[0]^key)|(v[1]^key)|(v[2]^key)|(v[3]^key) == 0
+}
+
+// collectUnresolved gathers keys and positions for a single bounded lookup.
+func (itr *intHashMapIterator) collectUnresolved(keys, ids []uint64) (int, bool) {
+	// Equal adjacent keys share a Group ID or one unresolved lookup.
+	// A constant first block selects the encoding, never the result.
+	if len(keys) >= 4 && sameFourKeys((*[4]uint64)(keys), keys[0]) {
+		n := 0
+		for start := 0; start < len(keys); {
+			end := start + 1
+			for end+4 <= len(keys) {
+				v := (*[4]uint64)(keys[end : end+4])
+				if !sameFourKeys(v, keys[start]) {
+					break
+				}
+				end += 4
+			}
+			for end < len(keys) && keys[end] == keys[start] {
+				end++
+			}
+			if ids[start] == 0 {
+				itr.keys[n], itr.keyOffs[n], itr.zValues[n] = keys[start], uint32(start), int64(end)
+				n++
+			}
+			start = end
+		}
+		return n, true
+	}
+	n := 0
+	collect := func(i int, id uint64) {
+		// Reuse the unclaimed slot until the next hole. The write is
+		// unconditional to avoid branching on randomly interleaved hits.
+		itr.keys[n], itr.keyOffs[n] = keys[i], uint32(i)
+		if id == 0 {
+			n++
+		}
+	}
+	i := 0
+	for ; i
```

**File**: `pkg/container/hashtable/int64_hash_map.go` (modified, +7/-1)
```diff
@@ -603,7 +603,13 @@ func (ht *Int64HashMap) FindBatch(n int, hashes []uint64, keysPtr unsafe.Pointer
 		for i, hash := range hashes {
 			for idx := hash & mask; ; idx = (idx + 1) & mask {
 				cell := &cells[idx]
-				if cell.Key == hash || cell.Mapped == 0 {
+				// A hit and an empty cell both finish the lookup. Use
+				// one comparison even when hits and misses alternate.
+				key := cell.Key
+				if cell.Mapped == 0 {
+					key = hash
+				}
+				if key == hash {
 					values[i] = cell.Mapped
 					break
 				}
```

**File**: `pkg/container/hashtable/int64_prefetch_test.go` (modified, +16/-2)
```diff
@@ -109,13 +109,27 @@ func TestInt64HashMapPrefetchedFindSegmentLayouts(t *testing.T) {
 	before := append([]Int64HashMapCell(nil), cells...)
 	ht := Int64HashMap{mp: mp, blockCellCntBits: 3, cellCntMask: 15, cellCnt: 16, elemCnt: 5}
 	ht.cells = [][]Int64HashMapCell{cells[:8], cells[8:]}
-	hashes := []uint64{15, 31, 47, 63, 7, 23, 39, 15, 1}
+	hashes := []uint64{15, 31, 47, 63, 7, 23, 39, 15, 1, 0, 16}
 	for _, group := range []int{1, 2, 3, maxProbeGroup} {
 		got := make([]uint64, len(hashes))
 		ht.findBatchPrefetched(hashes, got, group)
-		require.Equal(t, []uint64{1, 2, 3, 0, 4, 5, 0, 1, 0}, got, "group %d", group)
+		require.Equal(t, []uint64{1, 2, 3, 0, 4, 5, 0, 1, 0, 0, 0}, got, "group %d", group)
 	}
 	require.Equal(t, before, cells)
+
+	// The single-block loop must also walk past occupied, unequal keys
+	// after wrapping, including when the sought hash itself is zero.
+	ht.blockCellCntBits = 4
+	ht.cells = [][]Int64HashMapCell{cells}
+	want, got := make([]uint64, len(hashes)), make([]uint64, len(hashes))
+	for _, mapped := range []uint64{0, 6} {
+		cells[2] = Int64HashMapCell{Key: 0, Mapped: mapped}
+		copy(before, cells)
+		ht.findBatchByCell(hashes, want)
+		ht.FindBatch(len(hashes), hashes, nil, got)
+		require.Equal(t, want, got)
+		require.Equal(t, before, cells)
+	}
 }
 
 // BenchmarkInt64HashMapProbe looks up present keys in random order, 256 at
```

**File**: `pkg/pb/statsinfo/statsinfo.go` (modified, +1/-0)
```diff
@@ -22,6 +22,7 @@ import (
 const (
 	ExactJoinDistributionVersion uint32 = 1
 	ExactJoinMaxColumns                 = 4
+	ExactJoinMaxProtoBytes              = 16 << 10
 	ExactJoinMaxRows             uint64 = 100000
 )
 
```

**File**: `pkg/pb/statsinfo/statsinfo.pb.go` (modified, +641/-89)
```diff
@@ -672,19 +672,126 @@ func (m *JoinPairDistribution) GetValues() []*JoinPairFrequency {
 	return nil
 }
 
+// Exact membership of every visible non-NULL integer in one analyzed column.
+// Base is the minimum after flipping the type's sign bit for signed keys.
+// Bit i (least significant first) represents Base + i.
+type IntegerDomain struct {
+	Name        string `protobuf:"bytes,1,opt,name=Name,proto3" json:"Name,omitempty"`
+	Seqnum      uint32 `protobuf:"varint,2,opt,name=Seqnum,proto3" json:"Seqnum,omitempty"`
+	TypeId      uint32 `protobuf:"varint,3,opt,name=TypeId,proto3" json:"TypeId,omitempty"`
+	Base        uint64 `protobuf:"fixed64,4,opt,name=Base,proto3" json:"Base,omitempty"`
+	Span        uint32 `protobuf:"varint,5,opt,name=Span,proto3" json:"Span,omitempty"`
+	Bitmap      []byte `protobuf:"bytes,6,opt,name=Bitmap,proto3" json:"Bitmap,omitempty"`
+	NullRows    uint64 `protobuf:"varint,7,opt,name=NullRows,proto3" json:"NullRows,omitempty"`
+	NonNullRows uint64 `protobuf:"varint,8,opt,name=NonNullRows,proto3" json:"NonNullRows,omitempty"`
+}
+
+func (m *IntegerDomain) Reset()         { *m = IntegerDomain{} }
+func (m *IntegerDomain) String() string { return proto.CompactTextString(m) }
+func (*IntegerDomain) ProtoMessage()    {}
+func (*IntegerDomain) Descriptor() ([]byte, []int) {
+	return fileDescriptor_a3f8e561c9795adb, []int{7}
+}
+func (m *IntegerDomain) XXX_Unmarshal(b []byte) error {
+	return m.Unmarshal(b)
+}
+func (m *IntegerDomain) XXX_Marshal(b []byte, deterministic bool) ([]byte, error) {
+	if deterministic {
+		return xxx_messageInfo_IntegerDomain.Marshal(b, m, deterministic)
+	} else {
+		b = b[:cap(b)]
+		n, err := m.MarshalToSizedBuffer(b)
+		if err != nil {
+			return nil, err
+		}
+		return b[:n], nil
+	}
+}
+func (m *IntegerDomain) XXX_Merge(src proto.Message) {
+	xxx_messageInfo_IntegerDomain.Merge(m, src)
+}
+func (m *IntegerDomain) XXX_Size() int {
+	return m.ProtoSize()
+}
+func (m *IntegerDomain) XXX_DiscardUnknown() {
+	xxx_messageInfo_IntegerDomain.DiscardUnknown(m)
+}
+
+var xxx_messageInfo_IntegerDomain proto.InternalMessageInfo
+
+func (m *IntegerDomain) GetName() string {
+	if m != nil {
+		return m.Name
+	}
+	return ""
+}
+
+func (m *IntegerDomain) GetSeqnum() uint32 {
+	if m != nil {
+		return m.Seqnum
+	}
+	return 0
+}
+
+func (m *IntegerDomain) GetTypeId() uint32 {
+	if m != nil {
+		return m.TypeId
+	}
+	return 0
+}
+
+func (m *IntegerDomain) GetBase() uint64 {
+	if m != nil {
+		return m.Base
+	}
+	return 0
+}
+
+func (m *IntegerDomain) GetSpan() uint32 {
+	if m != nil {
+		return m.Span
+	}
+	return 0
+}
+
+func (m *IntegerDomain) GetBitmap() []byte {
+	if m != nil {
+		return m.Bitmap
+	}
+	return nil
+}
+
+func (m *IntegerDomain) GetNullRows() uint64 {
+	if m != nil {
+		return m.NullRows
+	}
+	return 0
+}
+
+func (m *IntegerDomain) GetNonNullRows() uint64 {
+	if m != nil {
+		return m.NonNullRows
+	}
+	return 0
+}
+
 type ExactJoinDistribution struct {
 	Version        uint32                    `protobuf:"varint,1,opt,name=Version,proto3" json:"Version,omitempty"`
 	TableVersion   uint32                    `protobuf:"varint,2,opt,name=TableVersion,proto3" json:"TableVersion,omitempty"`
 	PopulationRows uint64                    `protobuf:"varint,3,opt,name=PopulationRows,proto3" json:"PopulationRows,omitempty"`
 	Columns        []*JoinColumnDistribution `protobuf:"bytes,4,rep,name=Columns,proto3" json:"Columns,omitempty"`
 	Pairs          []*JoinPairDistribution   `protobuf:"bytes,5,rep,name=Pairs,proto3" json:"Pairs,omitempty"`
+	// Exclusive ANALYZE snapshot (types.TS), only for integer membership.
+	IntegerDomainSnapshot []byte `protobuf:"bytes,6,opt,name=IntegerDomainSnapshot,proto3" json:"IntegerDomainSnapshot,omitempty"`
+	// Independent of frequency admission and ordinary row sampling.
+	IntegerDomains []*IntegerDomain `protobuf:"bytes,7,rep,name=IntegerDomains,proto3" json:"IntegerDomains,omitempty"`
 }
 
 func (m *ExactJoinDistribution) Reset()         { *m = ExactJoinDistribution{} }
 func (m *ExactJoinDistribution) String() string { return proto.CompactTextString(m) }
 func (*ExactJoinDistribution) ProtoMessage()    {}
 func (*ExactJoinDistribution) Descriptor() ([]byte, []int) {
-	return fileDescriptor_a3f8e561c9795adb, []int{7}
+	return fileDescriptor_a3f8e561c9795adb, []int{8}
 }
 func (m *ExactJoinDistribution) XXX_Unmarshal(b []byte) error {
 	return m.Unmarshal(b)
@@ -748,6 +855,20 @@ func (m *ExactJoinDistribution) GetPairs() []*JoinPairDistribution {
 	return nil
 }
 
+func (m *ExactJoinDistribution) GetIntegerDomainSnapshot() []byte {
+	if m != nil {
+		return m.IntegerDomainSnapshot
+	}
+	return nil
+}
+
+func (m *ExactJoinDistribution) GetIntegerDomains() []*IntegerDomain {
+	if m != nil {
+		return m.IntegerDomains
+	}
+	return nil
+}
+
 type StatsInfo struct {
 	NdvMap               map[string]float64                `protobuf:"bytes,1,rep,name=NdvMap,proto3" json:"NdvMap,omitempty" protobuf_key:"bytes,1,opt,name=key,proto3" protob
```

**File**: `pkg/sql/colexec/group/exec2.go` (modified, +49/-7)
```diff
@@ -31,6 +31,7 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/sql/colexec"
 	"github.com/matrixorigin/matrixone/pkg/sql/colexec/aggexec"
 	"github.com/matrixorigin/matrixone/pkg/sql/colexec/hashbuild"
+	"github.com/matrixorigin/matrixone/pkg/sql/colexec/hashjoin"
 	"github.com/matrixorigin/matrixone/pkg/sql/colexec/shuffle"
 	"github.com/matrixorigin/matrixone/pkg/vm"
 	"github.com/matrixorigin/matrixone/pkg/vm/process"
@@ -439,6 +440,24 @@ func GetKeyWidth(id types.T, width0 int32, nullable bool) (width int) {
 	return width
 }
 
+// Only a directly consuming MIN/MAX can admit probe keys in its own
+// insert preview. Recheck eligibility after each flush.
+func (group *Group) nextInput(proc *process.Process) (vm.CallResult, *hashjoin.ExtremumProbe, error) {
+	child := group.GetChildren(0)
+	if j, ok := child.(*hashjoin.HashJoin); ok && group.ctr.mtyp == H8 && !group.ctr.keyNullable &&
+		!group.ctr.isSpilling() && len(group.ctr.spillBkts) == 0 &&
+		group.membership == nil && len(group.GroupBy) == 1 &&
+		len(group.GroupByHashKey) == 0 && !group.ProducesGroupingSets() && len(group.Aggs) == 1 {
+		a := &group.Aggs[0]
+		if (a.GetAggID() == aggexec.AggIdOfMin || a.GetAggID() == aggexec.AggIdOfMax) && !a.IsDistinct() &&
+			len(a.GetExtraConfig()) == 0 && len(a.GetArgExpressions()) == 1 {
+			return j.CallForExtremum(proc, group.OpAnalyzer, group.GroupBy[0], a.GetArgExpressions()[0])
+		}
+	}
+	r, err := vm.ChildrenCall(child, proc, group.OpAnalyzer)
+	return r, nil, err
+}
+
 // main entry of the group operator.
 func (group *Group) Call(
 	proc *process.Process,
@@ -468,15 +487,18 @@ func (group *Group) Call(
 
 		// receive all data, loop till exhuasted.
 		for !group.ctr.inputDone {
-			var r vm.CallResult
-			r, err = vm.ChildrenCall(group.GetChildren(0), proc, group.OpAnalyzer)
+			r, probe, err := group.nextInput(proc)
 			if err != nil {
 				return vm.CancelResult, err
 			}
 			if r.Status == vm.ExecYield {
 				return r, nil
 			}
 
+			if probe != nil {
+				r.Batch = probe.Input
+			}
+
 			// all handled, going to eval mode.
 			//
 			// XXX: Note that this test, r.Batch == nil is treated as ExecStop.
@@ -491,7 +513,6 @@ func (group *Group) Call(
 				group.ctr.inputDone = true
 			}
 
-			// empty batch, skip.
 			if r.Batch == nil || r.Batch.IsEmpty() {
 				continue
 			}
@@ -517,7 +538,7 @@ func (group *Group) Call(
 					continue
 				}
 			}
-			needSpill, err = group.buildOneBatch(proc, input)
+			needSpill, err = group.buildInput(proc, input, probe)
 			if err != nil {
 				return vm.CancelResult, err
 			}
@@ -662,6 +683,10 @@ func (ctr *container) previewGroups(start, count int, keys []*vector.Vector, has
 }
 
 func (group *Group) buildOneBatch(proc *process.Process, bat *batch.Batch) (bool, error) {
+	return group.buildInput(proc, bat, nil)
+}
+
+func (group *Group) buildInput(proc *process.Process, bat *batch.Batch, probe *hashjoin.ExtremumProbe) (bool, error) {
 	var err error
 	inputRowBase := group.ctr.inputRowCount
 	if group.hasGroupConcat() && bat != nil && bat.RowCount() > 0 {
@@ -742,6 +767,7 @@ func (group *Group) buildOneBatch(proc *process.Process, bat *batch.Batch) (bool
 		// here is a strange loop.   our hash table exposed something called
 		// hashmap.UnitLimit -- which limits per iteration insert mini batch size.
 		count := bat.RowCount()
+		accepted := count
 		var hashes []uint64
 		if group.NumChildren() == 1 {
 			if child, ok := group.GetChildren(0).(*shuffle.Shuffle); ok {
@@ -784,6 +810,7 @@ func (group *Group) buildOneBatch(proc *process.Process, bat *batch.Batch) (bool
 						hashBytesBefore = group.ctr.hr.Hash.Size()
 					}
 				}
+				missed := 0
 				if err == nil {
 					hashKeyVecs := group.ctr.hashKeyVectors(
 						group.ctr.groupByEvaluate.Vec)
@@ -792,7 +819,12 @@ func (group *Group) buildOneBatch(proc *process.Process, bat *batch.Batch) (bool
 						preview, compact, err = group.ctr.previewCompactGroups(hashKeyVecs, i, n)
 					}
 					if err == nil && !compact {
-						err = group.ctr.previewGroups(i, n, hashKeyVecs, hashes)
+						if probe != nil {
+							hr := &group.ctr.hr
+							missed, err = probe.Preview(hr.TxnItr, i, n, hashKeyVecs, hr.Hash.GroupCount(), &hr.insertPlan)
+						} else {
+							err = group.ctr.previewGroups(i, n, hashKeyVecs, hashes)
+						}
 						if err == nil {
 							preview.values = group.ctr.hr.insertPlan.Values()
 							preview.inserted = group.ctr.hr.insertPlan.Inserted()
@@ -896,6 +928,7 @@ func (group *Group) buildOneBatch(proc *process.Process, bat *batch.Batch) (bool
 						if group.membership != nil {
 							group.observeMembership(i, aggregateGroups)
 						}
+						accepted -= missed
 						if preview.existingOnly {
 							compactHitRows += int64(n)
 						} else {
@@ -946,7 +979,16 @@ func (group *Group) buildOneBatch(proc *process.Process, bat *batch.Batch) (bool
 		// Spill replay may split one logical batch into dozens of tiny
 		// records. Use the existing chunk check between normal-sized
```

**File**: `pkg/sql/colexec/group/resident_extremum_test.go` (added, +187/-0)
```diff
@@ -0,0 +1,187 @@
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
+package group
+
+import (
+	"testing"
+
+	"github.com/matrixorigin/matrixone/pkg/common/hashmap"
+	"github.com/matrixorigin/matrixone/pkg/common/mpool"
+	"github.com/matrixorigin/matrixone/pkg/container/batch"
+	"github.com/matrixorigin/matrixone/pkg/container/types"
+	"github.com/matrixorigin/matrixone/pkg/container/vector"
+	"github.com/matrixorigin/matrixone/pkg/pb/plan"
+	"github.com/matrixorigin/matrixone/pkg/sql/colexec"
+	"github.com/matrixorigin/matrixone/pkg/sql/colexec/aggexec"
+	"github.com/matrixorigin/matrixone/pkg/sql/colexec/hashbuild"
+	"github.com/matrixorigin/matrixone/pkg/sql/colexec/hashjoin"
+	"github.com/matrixorigin/matrixone/pkg/testutil"
+	"github.com/matrixorigin/matrixone/pkg/vm"
+	"github.com/matrixorigin/matrixone/pkg/vm/message"
+	"github.com/stretchr/testify/require"
+)
+
+type rejectExtremumUnit struct {
+	aggexec.GroupAggFuncExec
+	rejected bool
+}
+
+func (a *rejectExtremumUnit) PreflightBatchFill(offset int, ids []uint64, args []*vector.Vector) error {
+	if offset == hashmap.UnitLimit && !a.rejected {
+		a.rejected = true
+		return mpool.ErrAllocationAccountCapacity
+	}
+	return a.GroupAggFuncExec.PreflightBatchFill(offset, ids, args)
+}
+
+func TestResidentExtremumJoin(t *testing.T) {
+	t.Run("final", func(t *testing.T) { testResidentExtremumJoin(t, true, 0, false) })
+	t.Run("partial", func(t *testing.T) { testResidentExtremumJoin(t, false, 0, false) })
+	t.Run("flush after third group", func(t *testing.T) { testResidentExtremumJoin(t, false, 3, false) })
+	t.Run("capacity retry", func(t *testing.T) { testResidentExtremumJoin(t, true, 0, true) })
+}
+
+func testResidentExtremumJoin(t *testing.T, final bool, spillMem int64, retry bool) {
+	proc := testutil.NewProcess(t)
+	t.Cleanup(proc.Free)
+	proc.SetMessageBoard(message.NewMessageBoard())
+	key := colExpr(0, types.T_int32)
+	key.Typ.NotNullable = true
+	measure := colExpr(1, types.T_int32)
+	g := newGroupOp(proc, []*plan.Expr{key}, []aggexec.AggFuncExecExpression{
+		aggexec.MakeAggFunctionExpression(aggexec.AggIdOfMin, false, []*plan.Expr{measure}, nil),
+	})
+	g.NeedEval = final
+	g.SpillMem = spillMem
+	alloc := installGroupTestAllocation(t, g, proc, 64<<20)
+	build := &hashbuild.HashBuild{NeedHashMap: true, Conditions: []*plan.Expr{key}, NeedBatches: true, HashOnPK: true, JoinMapTag: 1, JoinMapRefCnt: 1}
+	typ := types.T_int32.ToType()
+	j := &hashjoin.HashJoin{
+		JoinType: plan.Node_RIGHT, IsRightJoin: true, HashOnPK: true, EqConds: [][]*plan.Expr{{key}, {key}},
+		LeftTypes: []types.Type{typ, typ}, RightTypes: []types.Type{typ},
+		ResultCols: []colexec.ResultPos{{Rel: 1, Pos: 0}, {Rel: 0, Pos: 1}}, JoinMapTag: 1, NumCPU: 1, IsMerger: true,
+	}
+	t.Cleanup(func() {
+		g.Free(proc, false, nil)
+		j.Reset(proc, false, nil)
+		build.Reset(proc, false, nil)
+		j.Free(proc, false, nil)
+		build.Free(proc, false, nil)
+		colexec.FreeMockChildren(j)
+		colexec.FreeMockChildren(build)
+		finalizeGroupTestAllocation(t, g, alloc)
+	})
+	require.NoError(t, build.SetAllocationAccount(alloc.account))
+	require.NoError(t, j.SetAllocationAccount(alloc.account))
+	input := func(keys, vals []int32) *batch.Batch {
+		b := batch.NewWithSize(1)
+		b.Vecs[0] = testutil.MakeInt32Vector(keys, nil, proc.Mp())
+		if vals != nil {
+			b.Vecs = append(b.Vecs, testutil.MakeInt32Vector(vals, nil, proc.Mp()))
+		}
+		b.SetRowCount(len(keys))
+		return b
+	}
+	build.AppendChild(colexec.NewMockOperator().WithBatchs([]*batch.Batch{input([]int32{0, 1, 2, 3, 5, 6}, nil)}))
+	// Seed key 1, mix in a miss, then introduce key 2 after a committed
+	// prefix. Key 3 is null-extended only at finalization.
+	keys, vals := make([]int32, hashmap.UnitLimit+1), make([]int32, hashmap.UnitLimit+1)
+	for i := range keys {
+		keys[i], vals[i] = 1, 50
+	}
+	keys[0], vals[0] = 4, -10
+	vals[1] = 2
+	keys[hashmap.UnitLimit], vals[hashmap.UnitLimit] = 2, 7
+	// A NULL encoded as zero must never update the real group for 0.
+	tail := input([]int32{1, 2, 0, 0}, []int32{3, 4, -99, 5})
+	tail.Vecs[0].GetNulls().Add(2)
+	// A whole batch of previously unseen keys matches. The next one
+	// misses on its last run and must use ordinary outer-join semantics.
+	runs := make([]int32, 2*hashmap.UnitLimit)
+	payload := make([]int32, len(runs))
+	for i := range runs {
+		runs[i], payload[i] = 5, int32(len(runs)-i)
+	}
+	all := input(runs, payload)
+	for i := range 
```

---

### Incident Patch 3: `a179c7e0` (2026-12-26)
**Commit Message**: fix(sql): broadcast constant DECIMAL arithmetic results across LoopJoin rows (#36268)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Fixes #34731

## What this PR does / why we need it:

LoopJoin evaluates both bounds of a correlated DECIMAL range over a
batch of candidate rows. When both operands are constant, the arithmetic
kernel writes only one result. Reading the remaining slots caused the
reported query to return 10, NULL and NULL instead of 30, 70 and 40.

Compute the scalar with a separate NULL bitmap and copy its value or
NULL to each unmasked row. This also handles a masked first row. Keep
the existing error handling and the vector path for nonconstant inputs.

### Validation

- Built the native dependencies and ran CGO tests on
`824cf1a6cc815af021bb6cfe09af74da3f5c2009`. All 29 focused tests and
subtests passed three times. The complete function and loopjoin suites
passed with 16,910 named tests and subtests and no skips. Formatting and
go vet passed.
- Three runs on a fresh server returned 30, 70 and 40, matching the
literal controls.

**File**: `pkg/sql/plan/function/baseTemplate.go` (modified, +29/-1)
```diff
@@ -103,7 +103,35 @@ func decimalBatchArith[TIn templateDec, TOut templateDecOut](parameters []*vecto
 	} else {
 		v2 = p2.UnSafeGetAllValue()
 	}
-	err := arithFn(v1, v2, rss, scale1, scale2, rsNull)
+	var err error
+	if c1 && c2 && length > 1 {
+		// A mask on logical row zero must not suppress a value needed elsewhere.
+		// Track kernel-generated NULLs independently from that existing mask.
+		var value [1]TOut
+		kernelNulls, nullErr := nulls.NewWithSize(1, proc.Mp())
+		if nullErr != nil {
+			return nullErr
+		}
+		defer kernelNulls.Free()
+		err = arithFn(v1, v2, value[:], scale1, scale2, kernelNulls)
+		if err == nil {
+			if kernelNulls.Contains(0) {
+				for row := 0; row < length; row++ {
+					if !rsNull.Contains(uint64(row)) {
+						rsNull.Add(uint64(row))
+					}
+				}
+			} else {
+				for row := 0; row < length; row++ {
+					if !rsNull.Contains(uint64(row)) {
+						rss[row] = value[0]
+					}
+				}
+			}
+		}
+	} else {
+		err = arithFn(v1, v2, rss, scale1, scale2, rsNull)
+	}
 	if err != nil {
 		if moerr.IsMoErrCode(err, moerr.ErrInvalidInput) {
 			return moerr.NewOutOfRange(proc.Ctx, "DECIMAL", err.Error())
```

**File**: `pkg/sql/plan/function/decimal_batch_arith_test.go` (added, +353/-0)
```diff
@@ -0,0 +1,353 @@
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
+package function
+
+import (
+	"math"
+	"testing"
+
+	"github.com/matrixorigin/matrixone/pkg/common/moerr"
+	"github.com/matrixorigin/matrixone/pkg/container/nulls"
+	"github.com/matrixorigin/matrixone/pkg/container/types"
+	"github.com/matrixorigin/matrixone/pkg/container/vector"
+	"github.com/matrixorigin/matrixone/pkg/testutil"
+	"github.com/stretchr/testify/require"
+)
+
+type decimalBinaryBatchKernel[T templateDec] func(
+	v1, v2, rs []T, scale1, scale2 int32, rsnull *nulls.Nulls) error
+
+func checkDecimalConstantBatch[T templateDec](
+	t *testing.T,
+	leftType, rightType, resultType types.Type,
+	left, right, want, poison T,
+	length int,
+	kernel decimalBinaryBatchKernel[T],
+) {
+	t.Helper()
+	proc := testutil.NewProcess(t)
+	leftVec, err := vector.NewConstFixed(leftType, left, length, proc.Mp())
+	require.NoError(t, err)
+	defer leftVec.Free(proc.Mp())
+	rightVec, err := vector.NewConstFixed(rightType, right, length, proc.Mp())
+	require.NoError(t, err)
+	defer rightVec.Free(proc.Mp())
+	result := vector.NewFunctionResultWrapper(resultType, proc.Mp())
+	defer result.Free()
+
+	// Reuse the same result allocation to catch stale values in unwritten slots.
+	for round := 0; round < 2; round++ {
+		require.NoError(t, result.PreExtendAndReset(length))
+		values := vector.MustFixedColNoTypeCheck[T](result.GetResultVector())
+		for i := range values {
+			values[i] = poison
+		}
+		err = decimalBatchArith[T, T](
+			[]*vector.Vector{leftVec, rightVec}, result, proc, length, kernel)
+		require.NoError(t, err)
+		for row, value := range values {
+			require.Equal(t, want, value, "round %d row %d", round, row)
+		}
+	}
+}
+
+func TestDecimalBatchArithTwoConstants(t *testing.T) {
+	d64Type := func(scale int32) types.Type {
+		return types.New(types.T_decimal64, 18, scale)
+	}
+	d128Type := func(scale int32) types.Type {
+		return types.New(types.T_decimal128, 38, scale)
+	}
+	d256Type := func(scale int32) types.Type {
+		return types.New(types.T_decimal256, 65, scale)
+	}
+
+	t.Run("d64_add_same_scale", func(t *testing.T) {
+		checkDecimalConstantBatch(t, d64Type(2), d64Type(2), d64Type(2),
+			types.Decimal64(1000), types.Decimal64(25), types.Decimal64(1025),
+			types.Decimal64(math.MaxUint64), 3, d64Add)
+	})
+	t.Run("d64_add_mixed_scale", func(t *testing.T) {
+		checkDecimalConstantBatch(t, d64Type(1), d64Type(2), d64Type(2),
+			types.Decimal64(100), types.Decimal64(25), types.Decimal64(1025),
+			types.Decimal64(math.MaxUint64), 3, d64Add)
+	})
+	t.Run("d64_sub_same_scale", func(t *testing.T) {
+		checkDecimalConstantBatch(t, d64Type(2), d64Type(2), d64Type(2),
+			types.Decimal64(1000), types.Decimal64(25), types.Decimal64(975),
+			types.Decimal64(math.MaxUint64), 3, d64Sub)
+	})
+	t.Run("d64_sub_mixed_scale", func(t *testing.T) {
+		checkDecimalConstantBatch(t, d64Type(1), d64Type(2), d64Type(2),
+			types.Decimal64(100), types.Decimal64(25), types.Decimal64(975),
+			types.Decimal64(math.MaxUint64), 3, d64Sub)
+	})
+	t.Run("d128_add_same_scale", func(t *testing.T) {
+		checkDecimalConstantBatch(t, d128Type(2), d128Type(2), d128Type(2),
+			types.Decimal128{B0_63: 1000}, types.Decimal128{B0_63: 25},
+			types.Decimal128{B0_63: 1025},
+			types.Decimal128{B0_63: math.MaxUint64, B64_127: math.MaxUint64}, 3, d128Add)
+	})
+	t.Run("d128_add_mixed_scale", func(t *testing.T) {
+		checkDecimalConstantBatch(t, d128Type(1), d128Type(2), d128Type(2),
+			types.Decimal128{B0_63: 100}, types.Decimal128{B0_63: 25},
+			types.Decimal128{B0_63: 1025},
+			types.Decimal128{B0_63: math.MaxUint64, B64_127: math.MaxUint64}, 3, d128Add)
+	})
+	t.Run("d128_sub_same_scale", func(t *testing.T) {
+		checkDecimalConstantBatch(t, d128Type(2), d128Type(2), d128Type(2),
+			types.Decimal128{B0_63: 1000}, types.Decimal128{B0_63: 25},
+			types.Decimal128{B0_63: 975},
+			types.Decimal128{B0_63: math.MaxUint64, B64_127: math.MaxUint64}, 3, d128Sub)
+	})
+	t.Run("d128_sub_mixed_scale", func(t *testing.T) {
+		checkDecimalConstantBatch(t, d128Type(1), d128Type(2), d128Type(2),
+			types.Decimal128{B0_63: 100}, types.Decimal128{B0_63: 25},
+			types.Decimal128{B0_63: 975},
+			types.Decimal128{B0_63: math.MaxUint64, B64_127: math.MaxUint64}, 3, d128Sub)
+	})
+	t.Run("d256_add_same_scale", func(t *testing.T) {
+		checkDecimalConstantBatch(t, d256Type(2), d256Type(2), d256Type(2),
+			types.Decimal256{B0_63: 1000}, types
```

**File**: `test/distributed/cases/join/issue_34731_decimal_loopjoin.result` (added, +82/-0)
```diff
@@ -0,0 +1,82 @@
+drop database if exists issue_34731_decimal_loopjoin;
+create database issue_34731_decimal_loopjoin;
+use issue_34731_decimal_loopjoin;
+create table a (id int primary key, decv decimal(10,2));
+create table b (id int primary key, decv decimal(10,2), v int);
+insert into a values (1,10.00),(2,20.00),(3,30.00);
+insert into b values (1,10.00,10),(2,11.00,20),(3,20.00,30),(4,21.00,40),(5,30.00,15),(6,31.00,25);
+select a.id, (select sum(b.v) from b where b.decv >= a.decv - 1.25 and b.decv <= a.decv + 2.50) as s from a order by a.id;
+➤ id[4,32,0]  ¦  s[3,32,0]  𝄀
+1  ¦  30  𝄀
+2  ¦  70  𝄀
+3  ¦  40
+select a.id, (select sum(b.v) from b where b.decv >= a.decv - 1.25 and b.decv <= a.decv + 2.50) as s from a order by a.id;
+➤ id[4,32,0]  ¦  s[3,32,0]  𝄀
+1  ¦  30  𝄀
+2  ¦  70  𝄀
+3  ¦  40
+select sum(v) as s_30 from b where decv >= 8.75 and decv <= 12.50;
+➤ s_30[3,32,0]  𝄀
+30
+select sum(v) as s_70 from b where decv >= 18.75 and decv <= 22.50;
+➤ s_70[3,32,0]  𝄀
+70
+select sum(v) as s_40 from b where decv >= 28.75 and decv <= 32.50;
+➤ s_40[3,32,0]  𝄀
+40
+select a.id as a_id, b.id as b_id from a join b on b.decv >= a.decv - 1.25 and b.decv <= a.decv + 2.50 order by a.id, b.id;
+➤ a_id[4,32,0]  ¦  b_id[4,32,0]  𝄀
+1  ¦  1  𝄀
+1  ¦  2  𝄀
+2  ¦  3  𝄀
+2  ¦  4  𝄀
+3  ¦  5  𝄀
+3  ¦  6
+select count(*) as pairs from a join b on b.decv >= a.decv - 1.25 and b.decv <= a.decv + 2.50;
+➤ pairs[-5,64,0]  𝄀
+6
+select a.id, (select sum(b.v) from b where b.v > 10 and b.decv >= a.decv - 1.25 and b.decv <= a.decv + 2.50) as s from a order by a.id;
+➤ id[4,32,0]  ¦  s[3,32,0]  𝄀
+1  ¦  20  𝄀
+2  ¦  70  𝄀
+3  ¦  40
+select id, decv + 1.25 as plus_same, decv - 1.25 as minus_same from a order by id;
+➤ id[4,32,0]  ¦  plus_same[3,18,2]  ¦  minus_same[3,18,2]  𝄀
+1  ¦  11.25  ¦  8.75  𝄀
+2  ¦  21.25  ¦  18.75  𝄀
+3  ¦  31.25  ¦  28.75
+select id, decv + cast(1.2 as decimal(10,1)) as plus_mixed, decv - cast(1.2 as decimal(10,1)) as minus_mixed from a order by id;
+➤ id[4,32,0]  ¦  plus_mixed[3,18,2]  ¦  minus_mixed[3,18,2]  𝄀
+1  ¦  11.20  ¦  8.80  𝄀
+2  ¦  21.20  ¦  18.80  𝄀
+3  ¦  31.20  ¦  28.80
+insert into a values (4,null);
+select a.id, (select sum(b.v) from b where b.decv >= a.decv - 1.25 and b.decv <= a.decv + 2.50) as s from a where id = 4;
+➤ id[4,32,0]  ¦  s[3,32,0]  𝄀
+4  ¦  null
+create table a_single (id int primary key, decv decimal(10,2));
+insert into a_single values (1,10.00);
+select a_single.id, (select sum(b.v) from b where b.decv >= a_single.decv - 1.25 and b.decv <= a_single.decv + 2.50) as s from a_single;
+➤ id[4,32,0]  ¦  s[3,32,0]  𝄀
+1  ¦  30
+create table a_empty (id int primary key, decv decimal(10,2));
+select a_empty.id, (select sum(b.v) from b where b.decv >= a_empty.decv - 1.25 and b.decv <= a_empty.decv + 2.50) as s from a_empty;
+➤ id[4,32,0]  ¦  s[3,32,0]
+select count(*) as empty_pairs from a_empty join b on b.decv >= a_empty.decv - 1.25 and b.decv <= a_empty.decv + 2.50;
+➤ empty_pairs[-5,64,0]  𝄀
+0
+select id, decv from a order by id;
+➤ id[4,32,0]  ¦  decv[3,10,2]  𝄀
+1  ¦  10.00  𝄀
+2  ¦  20.00  𝄀
+3  ¦  30.00  𝄀
+4  ¦  null
+select id, decv, v from b order by id;
+➤ id[4,32,0]  ¦  decv[3,10,2]  ¦  v[4,32,0]  𝄀
+1  ¦  10.00  ¦  10  𝄀
+2  ¦  11.00  ¦  20  𝄀
+3  ¦  20.00  ¦  30  𝄀
+4  ¦  21.00  ¦  40  𝄀
+5  ¦  30.00  ¦  15  𝄀
+6  ¦  31.00  ¦  25
+drop database issue_34731_decimal_loopjoin;
```

**File**: `test/distributed/cases/join/issue_34731_decimal_loopjoin.sql` (added, +40/-0)
```diff
@@ -0,0 +1,40 @@
+drop database if exists issue_34731_decimal_loopjoin;
+create database issue_34731_decimal_loopjoin;
+use issue_34731_decimal_loopjoin;
+create table a (id int primary key, decv decimal(10,2));
+create table b (id int primary key, decv decimal(10,2), v int);
+insert into a values (1,10.00),(2,20.00),(3,30.00);
+insert into b values (1,10.00,10),(2,11.00,20),(3,20.00,30),(4,21.00,40),(5,30.00,15),(6,31.00,25);
+
+-- Correlated non-equi LoopJoin and same-session result reuse.
+select a.id, (select sum(b.v) from b where b.decv >= a.decv - 1.25 and b.decv <= a.decv + 2.50) as s from a order by a.id;
+select a.id, (select sum(b.v) from b where b.decv >= a.decv - 1.25 and b.decv <= a.decv + 2.50) as s from a order by a.id;
+
+-- Independent literal controls and all direct join pairs.
+select sum(v) as s_30 from b where decv >= 8.75 and decv <= 12.50;
+select sum(v) as s_70 from b where decv >= 18.75 and decv <= 22.50;
+select sum(v) as s_40 from b where decv >= 28.75 and decv <= 32.50;
+select a.id as a_id, b.id as b_id from a join b on b.decv >= a.decv - 1.25 and b.decv <= a.decv + 2.50 order by a.id, b.id;
+select count(*) as pairs from a join b on b.decv >= a.decv - 1.25 and b.decv <= a.decv + 2.50;
+
+-- Build-side selection: b.id=1 is filtered out, so later rows must be valid.
+select a.id, (select sum(b.v) from b where b.v > 10 and b.decv >= a.decv - 1.25 and b.decv <= a.decv + 2.50) as s from a order by a.id;
+
+-- Same- and mixed-scale add/subtract controls.
+select id, decv + 1.25 as plus_same, decv - 1.25 as minus_same from a order by id;
+select id, decv + cast(1.2 as decimal(10,1)) as plus_mixed, decv - cast(1.2 as decimal(10,1)) as minus_mixed from a order by id;
+
+-- NULL, empty, and single-row outer inputs.
+insert into a values (4,null);
+select a.id, (select sum(b.v) from b where b.decv >= a.decv - 1.25 and b.decv <= a.decv + 2.50) as s from a where id = 4;
+create table a_single (id int primary key, decv decimal(10,2));
+insert into a_single values (1,10.00);
+select a_single.id, (select sum(b.v) from b where b.decv >= a_single.decv - 1.25 and b.decv <= a_single.decv + 2.50) as s from a_single;
+create table a_empty (id int primary key, decv decimal(10,2));
+select a_empty.id, (select sum(b.v) from b where b.decv >= a_empty.decv - 1.25 and b.decv <= a_empty.decv + 2.50) as s from a_empty;
+select count(*) as empty_pairs from a_empty join b on b.decv >= a_empty.decv - 1.25 and b.decv <= a_empty.decv + 2.50;
+
+-- Source data remains unchanged after the expression evaluations.
+select id, decv from a order by id;
+select id, decv, v from b order by id;
+drop database issue_34731_decimal_loopjoin;
```

#### Recent Merged Pull Requests:
- **PR #36327** (2026-12-26): perf(colexec): reduce locking when joins build Bloom filters (TPC-H Q8) (@zuyu)
- **PR #36317** (2026-12-26): fix(python): separate query sources, joined filters and bulk write targets (@XuPeng-SH)
- **PR #36313** (2026-12-26): fix(frontend): allow late first bytes from active proxy peers (@Ariznawlll)
- **PR #36311** (closed): test(python): preserve snapshot timestamps at the UTC second boundary (@MatrixAdventurer)
- **PR #36307** (closed): docs(python): correct the PITR policy manager example (@MatrixAdventurer)
- **PR #36304** (closed): fix(python): reject missing SELECT sources before dispatch (@MatrixAdventurer)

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

## X. sql): round decimal text assigned to integer columns in strict mode

**RULE**:
When implementing operations in `pkg/sql/plan/function/func_cast.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1b4fe3f8`: sql): round decimal text assigned to integer columns in strict mode. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/sql/plan/function/func_cast.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	// Complete decimal and scientific character input uses the assignment contract.
					if mode.isAssignment() && !isBinary && !isAssignmentSpecialNumericSyntax(s) {
						adjustAssignment := mode == castModeAssignmentIgnore ||
							(mode == castModeAssignment && !isStrictSqlMode(proc))
						if prefix, hasPrefix, truncated, adjusted, prefixErr := assignmentIntegerPrefix(s); hasPrefix {
								if prefixErr == nil && (adjustAssignment || !truncated) {
									} else if adjusted {
										appendAdjustedAssignmentConversionNote(proc, "INTEGER", s)
							if adjustAssignment && errors.Is(prefixErr, strconv.ErrRange) {
							if adjustAssignment || !truncated {
								err = prefixErr
							}
						} else if adjustAssignment && isIntegerLexicalConversionError(err) {
func appendAdjustedAssignmentConversionNote(proc *process.Process, targetType, value string) {
	if proc == nil {
		return
	}
	message := util.Abbreviate(fmt.Sprintf("Data truncated for %s value: '%-.128s'", targetType, value), -1)
	if appender, ok := proc.GetWarningSink().(process.NoteDiagnosticAppender); ok {
		appender.AppendNoteDiagnostic(moerr.WARN_DATA_TRUNCATED, message)
		return
	}
	// Legacy sinks cannot retain
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
					if (mode == castModeAssignmentIgnore || (mode == castModeAssignment && !isStrictSqlMode(proc))) &&
						!isBinary && !isAssignmentSpecialNumericSyntax(s) {
						if prefix, hasPrefix, truncated, prefixErr := assignmentIntegerPrefix(s); hasPrefix {
								if prefixErr == nil {
							if errors.Is(prefixErr, strconv.ErrRange) {
							err = prefixErr
						} else if isIntegerLexicalConversionError(err) {
	integer, hasPrefix, truncated, err := assignmentIntegerPrefix(value)
// integer using assignment semantics and whether a non-whitespace suffix is
// discarded. It is intentionally separate from leadingDecimalIntegerPrefix,
// which serves explicit casts and truncates at the decimal point. hasPrefix
// distinguishes lexical values such as "abc" from numeric values that round
// to zero.
func assignmentIntegerPrefix(s string) (integer string, hasPrefix, truncated bool, err error) {
		return "", false, false, nil
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1b4fe3f8` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
