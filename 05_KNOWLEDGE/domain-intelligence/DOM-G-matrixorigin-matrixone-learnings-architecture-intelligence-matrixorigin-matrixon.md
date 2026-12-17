# Domain G — Architecture Intelligence: Architecture Intelligence: matrixorigin-matrixone-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin-matrixone-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T07:35:06.652Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-matrixorigin-matrixone-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin-matrixone-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T07:35:06.652Z`  
> **Learning ID**: `LEARN-EVO-matrixorigin-matrixone-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin-matrixone-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source**: github ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Source Version**: `dbeb19c1`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-17T07:34:33.148Z  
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
> **Harvest Timestamp**: 2026-12-17T07:34:33.143Z  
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
- **Issue #34965** (2026-12-17): **fix(lockservice): reserve time to retry initial CN lock client dials**
  *Symptoms*: ## What type of PR is this?  - [ ] API-change - [x] BUG - [ ] Improvement - [ ] Documentation - [ ] Feature - [ ] Test and CI - [ ] Code Refactoring  ## Which issue(s) this PR fixes:  Related to #34934  ## What this PR does / why we need it:  A new CN lock client backend can spend its entire 5s connect budget on one TCP dial. When that dial times out, the caller receives 20500 before MORPC can try another connection.  This change caps the first dial at 2s for the ordinary CN `lock-client` when the budget can accommodate two such attempts. After a timeout it waits 200ms, leaving about 2.8s for the next dial under the default budget. The retry happens before the backend is published or any lock request is sent. Exhausting the budget still returns `ErrRPCTimeout` as in #30951.  Reconnects keep their existing backoff and queued-write handling. The control, active transaction, validation and keeper clients and the TN allocator retain their previous dial policy. The ordinary CN transport also carries Unlock, BatchUnlock and GetBind.  Per-attempt logs now include the connection phase, attempt number, timeout, elapsed time and remaining budget. The new `mo_rpc_backend_connect_attempt_duration_seconds` histogram separates dial time from backoff.  ### Validation  - With a mock session and simulated clock, a first dial that consumes its timeout followed by a 1.5s successful dial went from a 5s timeout on main to success in 3.7s. Persistent timeouts still returned 20500 at 5s. - 24 focus

- **Issue #34955** (2026-12-17): **fix(python-sdk): preserve logger settings on rejected configuration updates**
  *Symptoms*: ## What type of PR is this?  - [ ] API-change - [x] BUG - [ ] Improvement - [ ] Documentation - [ ] Feature - [x] Test and CI - [ ] Code Refactoring  ## Which issue(s) this PR fixes:  Fixes #34954.  ## What this PR does / why we need it:  MatrixOneLogger.update_config writes settings before validating all requested values. A rejected multi-field call can leave a different SQL logging mode or threshold in effect.  Validate every supplied field before assigning any setting. Preserve validation order, error messages and zero-threshold handling. No additional synchronization or changes to query execution.  ### Validation  - [Regression tests](https://github.com/MatrixAdventurer/matrixone/blob/c7c4849a1b60144230d0a627e15a627d82e0e04d/clients/python/tests/offline/test_logger_levels.py) on Python 3.12.16 / SQLAlchemy 2.0.59, against main at ebded628f589: 3 failed, 7 passed before the fix; 10 passed after it. - From clients/python: python scripts/run_contracts.py — 3398 passed, 116 subtests passed, no skipped tests. The local offline run emitted 13 warnings. - Fatal flake8 checks, git diff --check, wheel/sdist build and twine check passed. - Independent review covered the submitted patch. This is local SDK/CLI behavior only; no online MatrixOne release or source-server certification, or hosted CI result, is claimed.  由LW授权的ChatGPT Business智能体提交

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

### Incident Patch 1: `48e00037` (2026-12-17)
**Commit Message**: fix(objectio): preserve sparse and non-monotonic seqnums in stats and backup (#34902)

## What type of PR is this?

- [x] BUG

## Which issue(s) this PR fixes:

issue #33035

## What this PR does / why we need it:

Implements standalone prerequisite **PR 2a.0** from [Native Schema
Evolution v1 Design Revision
6](https://github.com/matrixorigin/matrixone/issues/33035#issuecomment-7768020720)
(§2 items 1–3), fixing four sparse/non-monotonic `SeqNum` defects across
`pkg/objectio`, `pkg/objectio/ioutil`, and `pkg/vm/engine/tae/logtail`
(`mo_backup`):

Changes:
- `pkg/objectio/block.go`: add `PersistedColumnSeqnums(block)` returning
physically present column seqnums (`DataType() != 0`), stably ordered by
recorded positional `Idx()`.
- `pkg/objectio/const.go`: add `SpecialColumnLayout.IsSpecial` and
`RemapSpecialColumnLayout` to map metadata-slot positions to loaded
`batch.Vecs` indices.
- `pkg/objectio/writer.go`:
- Fix `describeObjectHelper` via `sortKeyColumnIndex` to resolve
`w.sortKeySeqnum` in the active block's `seqnums.Seqs` rather than
indexing positional `colmeta` directly by `SeqNum` (prevents omitted
`SortKeyZoneMap` on sparse layouts and wrong-column `SortKeyZoneMap`
corrupt

**File**: `pkg/objectio/block.go` (modified, +33/-0)
```diff
@@ -15,7 +15,9 @@
 package objectio
 
 import (
+	"cmp"
 	"fmt"
+	"slices"
 
 	"github.com/matrixorigin/matrixone/pkg/logutil"
 	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/index"
@@ -172,3 +174,34 @@ func SumSizeOfBlocks(blocks []BlockObject) (size, osize uint32) {
 	}
 	return
 }
+
+type persistedColumnSeqnum struct {
+	seqnum uint16
+	idx    uint16
+}
+
+// PersistedColumnSeqnums returns the metadata-slot seqnums of every column
+// physically present in block (DataType != 0), stably ordered by each column's
+// recorded positional index.
+func PersistedColumnSeqnums(block BlockObject) []uint16 {
+	metaColCnt := block.GetMetaColumnCount()
+	columns := make([]persistedColumnSeqnum, 0, metaColCnt)
+	for i := uint32(0); i < uint32(metaColCnt); i++ {
+		seqnum := uint16(i)
+		col := block.ColumnMeta(seqnum)
+		if col.DataType() != 0 {
+			columns = append(columns, persistedColumnSeqnum{
+				seqnum: seqnum,
+				idx:    col.Idx(),
+			})
+		}
+	}
+	slices.SortStableFunc(columns, func(a, b persistedColumnSeqnum) int {
+		return cmp.Compare(a.idx, b.idx)
+	})
+	seqnums := make([]uint16, len(columns))
+	for i, col := range columns {
+		seqnums[i] = col.seqnum
+	}
+	return seqnums
+}
```

**File**: `pkg/objectio/const.go` (modified, +27/-0)
```diff
@@ -102,6 +102,33 @@ func (layout SpecialColumnLayout) Resolve(seqnum uint16) (uint16, bool) {
 	}
 }
 
+func (layout SpecialColumnLayout) IsSpecial(pos uint16) bool {
+	if pos == InvalidSpecialColumnPosition {
+		return false
+	}
+	return pos == layout.PhysicalAddr || pos == layout.CommitTS || pos == layout.Abort
+}
+
+// RemapSpecialColumnLayout translates metadata-slot positions in layout into
+// positional batch indices matching seqnums. Absent positions remain
+// InvalidSpecialColumnPosition.
+func RemapSpecialColumnLayout(layout SpecialColumnLayout, seqnums []uint16) SpecialColumnLayout {
+	remap := func(pos uint16) uint16 {
+		if pos == InvalidSpecialColumnPosition {
+			return InvalidSpecialColumnPosition
+		}
+		if idx := slices.Index(seqnums, pos); idx >= 0 {
+			return uint16(idx)
+		}
+		return InvalidSpecialColumnPosition
+	}
+	return SpecialColumnLayout{
+		PhysicalAddr: remap(layout.PhysicalAddr),
+		CommitTS:     remap(layout.CommitTS),
+		Abort:        remap(layout.Abort),
+	}
+}
+
 // ResolveSpecialColumnLayout resolves appendable special columns by their
 // format-defined positions and validates their types. This keeps old
 // commitTS-only objects readable while preventing a user TS/bool column from
```

**File**: `pkg/objectio/ioutil/loadfuncs.go` (modified, +22/-12)
```diff
@@ -17,6 +17,7 @@ package ioutil
 import (
 	"context"
 	"math"
+	"slices"
 
 	"github.com/matrixorigin/matrixone/pkg/common/bitmap"
 	"github.com/matrixorigin/matrixone/pkg/common/moerr"
@@ -858,11 +859,10 @@ func LoadOneBlockWithSpecialLayout(
 	if data.BlockHeader().Appendable() {
 		sortKey = data.BlockHeader().SortKey()
 	}
-	layout = objectio.ResolveSpecialColumnLayout(data.GetBlockMeta(uint32(key.ID())))
-	idxes := make([]uint16, data.BlockHeader().ColumnCount())
-	for i := range idxes {
-		idxes[i] = uint16(i)
-	}
+	blockMeta := data.GetBlockMeta(uint32(key.ID()))
+	rawLayout := objectio.ResolveSpecialColumnLayout(blockMeta)
+	idxes := objectio.PersistedColumnSeqnums(blockMeta)
+	layout = objectio.RemapSpecialColumnLayout(rawLayout, idxes)
 	bat, err := objectio.ReadOneBlockAllColumns(ctx, &data, key.Name().String(),
 		uint32(key.ID()), idxes, fileservice.SkipAllCache, fs)
 	return bat, sortKey, layout, err
@@ -941,22 +941,32 @@ func LoadBlocksWithSpecialLayouts(
 	blockIDs []uint16,
 	mp *mpool.MPool,
 ) ([]*batch.Batch, []objectio.SpecialColumnLayout, error) {
+	if len(blockIDs) == 0 {
+		return nil, nil, nil
+	}
 	meta, err := objectio.FastLoadObjectMeta(ctx, &key, false, fs)
 	if err != nil {
 		return nil, nil, err
 	}
 	data := meta.MustGetMeta(objectio.SchemaData)
-	cols := make([]uint16, data.BlockHeader().ColumnCount())
-	for i := range cols {
-		cols[i] = uint16(i)
+	cols := objectio.PersistedColumnSeqnums(data.GetBlockMeta(uint32(blockIDs[0])))
+	layouts := make([]objectio.SpecialColumnLayout, len(blockIDs))
+	for i, id := range blockIDs {
+		blockMeta := data.GetBlockMeta(uint32(id))
+		if i > 0 {
+			blockCols := objectio.PersistedColumnSeqnums(blockMeta)
+			if !slices.Equal(blockCols, cols) {
+				return nil, nil, moerr.NewInternalErrorNoCtx("block column layout mismatch within object")
+			}
+		}
+		layouts[i] = objectio.RemapSpecialColumnLayout(
+			objectio.ResolveSpecialColumnLayout(blockMeta),
+			cols,
+		)
 	}
 	batches, err := objectio.ReadBlocksAllColumns(ctx, &data, key.Name().String(), blockIDs, cols, fileservice.SkipAllCache, fs, mp)
 	if err != nil {
 		return nil, nil, err
 	}
-	layouts := make([]objectio.SpecialColumnLayout, len(blockIDs))
-	for i, id := range blockIDs {
-		layouts[i] = objectio.ResolveSpecialColumnLayout(data.GetBlockMeta(uint32(id)))
-	}
 	return batches, layouts, nil
 }
```

**File**: `pkg/objectio/ioutil/loadfuncs_test.go` (modified, +113/-0)
```diff
@@ -944,3 +944,116 @@ func TestObjectReadersRejectEmptyLocation(t *testing.T) {
 	require.Zero(t, destination.Length())
 	require.Zero(t, mp.CurrNB())
 }
+
+func TestLoadBlockWithSpecialLayoutSparseAndNonMonotonic(t *testing.T) {
+	ctx := context.Background()
+	mp := mpool.MustNewZero()
+	defer mpool.DeleteMPool(mp)
+
+	tests := []struct {
+		name              string
+		seqnums           []uint16
+		sortKeyPos        int
+		wantSortKeySeqnum uint16
+		wantCommitIdx     uint16
+		wantAbortIdx      uint16
+	}{
+		{
+			name:              "sparse dropped columns with commitTS and abort",
+			seqnums:           []uint16{0, 3, objectio.SEQNUM_COMMITTS, objectio.SEQNUM_ABORT},
+			sortKeyPos:        1,
+			wantSortKeySeqnum: 3,
+			wantCommitIdx:     2,
+			wantAbortIdx:      3,
+		},
+		{
+			name:              "non-monotonic composite pk evolved layout",
+			seqnums:           []uint16{0, 1, 3, 2, objectio.SEQNUM_COMMITTS, objectio.SEQNUM_ABORT},
+			sortKeyPos:        3,
+			wantSortKeySeqnum: 2,
+			wantCommitIdx:     4,
+			wantAbortIdx:      5,
+		},
+	}
+
+	for _, tc := range tests {
+		t.Run(tc.name, func(t *testing.T) {
+			fs := testutil.NewSharedFS()
+			writer := ConstructWriter(0, tc.seqnums, tc.sortKeyPos, true, false, fs)
+			writer.SetAppendable()
+
+			userColCount := len(tc.seqnums) - 2
+			for blk := range 2 {
+				bat := batch.NewWithSize(len(tc.seqnums))
+				for c := range userColCount {
+					bat.Vecs[c] = vector.NewVec(types.T_int64.ToType(), mp)
+					require.NoError(t, vector.AppendFixedList(
+						bat.Vecs[c],
+						[]int64{int64(blk*100 + c*10 + 1), int64(blk*100 + c*10 + 2)},
+						nil,
+						mp,
+					))
+				}
+				bat.Vecs[userColCount] = vector.NewVec(types.T_TS.ToType(), mp)
+				require.NoError(t, vector.AppendFixedList(
+					bat.Vecs[userColCount],
+					[]types.TS{types.BuildTS(int64(blk+10), 0), types.BuildTS(int64(blk+20), 0)},
+					nil,
+					mp,
+				))
+				bat.Vecs[userColCount+1] = vector.NewVec(types.T_bool.ToType(), mp)
+				require.NoError(t, vector.AppendFixedList(
+					bat.Vecs[userColCount+1],
+					[]bool{false, true},
+					nil,
+					mp,
+				))
+				bat.SetRowCount(2)
+				_, err := writer.WriteBatch(bat)
+				bat.Clean(mp)
+				require.NoError(t, err)
+			}
+			_, _, err := writer.Sync(ctx)
+			require.NoError(t, err)
+			stats := writer.GetObjectStats(objectio.WithAppendable())
+
+			// Single-block loader must load all present columns and remap special positions to batch indices.
+			loc0 := stats.BlockLocation(0, objectio.BlockMaxRows)
+			loaded, sortKey, layout, err := LoadOneBlockWithSpecialLayout(ctx, fs, loc0, objectio.SchemaData)
+			require.NoError(t, err)
+			defer loaded.Clean(mp)
+			require.Equal(t, tc.wantSortKeySeqnum, sortKey)
+			require.Equal(t, tc.wantCommitIdx, layout.CommitTS)
+			require.Equal(t, tc.wantAbortIdx, layout.Abort)
+			require.Len(t, loaded.Vecs, len(tc.seqnums))
+			require.Equal(t, []int64{1, 2}, vector.MustFixedColWithTypeCheck[int64](loaded.Vecs[0]))
+			require.Equal(t, []types.TS{types.BuildTS(10, 0), types.BuildTS(20, 0)},
+				vector.MustFixedColWithTypeCheck[types.TS](loaded.Vecs[layout.CommitTS]))
+			require.Equal(t, []bool{false, true},
+				vector.MustFixedColWithTypeCheck[bool](loaded.Vecs[layout.Abort]))
+
+			// Multi-block coalesced loader must load both blocks with matching remapped layouts.
+			batches, layouts, err := LoadBlocksWithSpecialLayouts(ctx, fs, loc0, []uint16{0, 1}, mp)
+			require.NoError(t, err)
+			require.Len(t, batches, 2)
+			require.Len(t, layouts, 2)
+			for i, b := range batches {
+				require.Equal(t, tc.wantCommitIdx, layouts[i].CommitTS)
+				require.Equal(t, tc.wantAbortIdx, layouts[i].Abort)
+				require.Len(t, b.Vecs, len(tc.seqnums))
+				require.Equal(t, []int64{int64(i*100 + 1), int64(i*100 + 2)},
+					vector.MustFixedColWithTypeCheck[int64](b.Vecs[0]))
+				require.Equal(t, []bool{false, true},
+					vector.MustFixedColWithTypeCheck[bool](b.Vecs[layouts[i].Abort]))
+				b.Clean(mp)
+			}
+
+			// Empty block list is handled cleanly without panic.
+			emptyBatches, emptyLayouts, err := LoadBlocksWithSpecialLayouts(ctx, fs, loc0, nil, mp)
+			require.NoError(t, err)
+			require.Nil(t, emptyBatches)
+			require.Nil(t, emptyLayouts)
+		})
+	}
+	require.Zero(t, mp.CurrNB())
+}
```

**File**: `pkg/objectio/meta.go` (modified, +34/-9)
```diff
@@ -321,14 +321,39 @@ func (zma ZoneMapArea) BlockCount() uint32 {
 	return types.DecodeUint32(zma[:blockCountLen])
 }
 
-func (zma ZoneMapArea) GetZoneMap(idx uint16, BlockID uint32) ZoneMap {
-	offStart := blockCountLen + BlockID*posLen
-	offEnd := blockCountLen + BlockID*posLen + blockOffset
-	blockOff := types.DecodeUint32(zma[offStart:offEnd])
-	blockLength := types.DecodeUint32(zma[offStart+blockLen : offEnd+blockLen])
-	offset := blockOff + uint32(idx)*ZoneMapSize
-	return persistedZoneMapView(ZoneMap(zma[offset : offset+blockLength]))
+// GetZoneMap returns a view bounded by the owning block, or nil when the
+// slot is missing or the persisted index cannot identify the block safely.
+func (zma ZoneMapArea) GetZoneMap(idx uint16, blockID uint32) ZoneMap {
+	areaLength := uint64(len(zma))
+	if areaLength < blockCountLen {
+		return nil
+	}
+	blockIndex := BlockIndex(zma)
+	blockCount := blockIndex.BlockCount()
+	indexLength := blockCountLen + uint64(blockCount)*posLen
+	if blockID >= blockCount || indexLength > areaLength {
+		return nil
+	}
 
+	blockOff, blockLength := blockIndex.BlockMetaPos(blockID)
+	blockEnd := uint64(blockOff) + uint64(blockLength)
+	lastOff, lastLength := blockIndex.BlockMetaPos(blockCount - 1)
+	if uint64(lastOff)+uint64(lastLength) != areaLength {
+		// Old writers used uint16 arithmetic for indexed lengths and offsets,
+		// but emitted every slot. Only a single-block area identifies the full
+		// block unambiguously without separate per-block metadata.
+		if blockCount != 1 || uint64(blockOff) != indexLength ||
+			blockEnd >= areaLength || (areaLength-blockEnd)%(1<<16) != 0 {
+			return nil
+		}
+		blockEnd = areaLength
+	}
+
+	offset := uint64(blockOff) + uint64(idx)*ZoneMapSize
+	if uint64(blockOff) < indexLength || blockEnd > areaLength || offset+ZoneMapSize > blockEnd {
+		return nil
+	}
+	return persistedZoneMapView(ZoneMap(zma[offset:blockEnd:blockEnd]))
 }
 
 type Header []byte
@@ -354,8 +379,8 @@ func (h Header) SetSchemaVersion(ver uint32) {
 	copy(h[8+2+ExtentSize:8+2+ExtentSize+4], types.EncodeUint32(&ver))
 }
 
-func (h Header) SchemaVersion(ver uint32) {
-	types.DecodeUint32(h[8+2+ExtentSize : 8+2+ExtentSize+4])
+func (h Header) SchemaVersion() uint32 {
+	return types.DecodeUint32(h[8+2+ExtentSize : 8+2+ExtentSize+4])
 }
 
 // Magic returns the object magic stored in the first 8 bytes of the header
```

**File**: `pkg/objectio/writer.go` (modified, +30/-3)
```diff
@@ -315,15 +315,42 @@ func (w *objectWriterV1) GetObjectStats(opts ...ObjectStatsOptions) (copied Obje
 	return copied
 }
 
+func (w *objectWriterV1) sortKeyColumnIndex(idx DataMetaType, colmetaLen int) (int, bool) {
+	if w.sortKeySeqnum == math.MaxUint16 || colmetaLen == 0 {
+		return 0, false
+	}
+	var seqs []uint16
+	if len(w.blocks[idx]) > 0 && w.blocks[idx][0].seqnums != nil {
+		seqs = w.blocks[idx][0].seqnums.Seqs
+	} else if w.seqnums != nil {
+		seqs = w.seqnums.Seqs
+	}
+	if len(seqs) > 0 {
+		for i, seq := range seqs {
+			if seq == w.sortKeySeqnum {
+				if i < colmetaLen {
+					return i, true
+				}
+				return 0, false
+			}
+		}
+		return 0, false
+	}
+	if int(w.sortKeySeqnum) < colmetaLen {
+		return int(w.sortKeySeqnum), true
+	}
+	return 0, false
+}
+
 func describeObjectHelper(w *objectWriterV1, colmeta []ColumnMeta, idx DataMetaType) ObjectStats {
 	ss := NewObjectStats()
 	SetObjectStatsObjectName(ss, w.name)
 	SetObjectStatsExtent(ss, Header(w.buffer.vector.Entries[0].Data).Extent())
 	SetObjectStatsRowCnt(ss, w.totalRow)
 	SetObjectStatsBlkCnt(ss, uint32(len(w.blocks[idx])))
 
-	if len(colmeta) > int(w.sortKeySeqnum) {
-		SetObjectStatsSortKeyZoneMap(ss, colmeta[w.sortKeySeqnum].rawZoneMap())
+	if sortKeyIdx, ok := w.sortKeyColumnIndex(idx, len(colmeta)); ok {
+		SetObjectStatsSortKeyZoneMap(ss, colmeta[sortKeyIdx].rawZoneMap())
 	}
 	SetObjectStatsSize(ss, w.size)
 	SetObjectStatsOriginSize(ss, w.originSize)
@@ -595,7 +622,7 @@ func (w *objectWriterV1) prepareZoneMapArea(blocks []blockData, blockCount uint3
 	zoneMapAreaIndex.SetBlockCount(blockCount)
 	zoneMapAreaStart := uint32(zoneMapAreaIndex.Length())
 	for i, block := range blocks {
-		n := uint32(block.meta.GetMetaColumnCount() * ZoneMapSize)
+		n := uint32(block.meta.GetMetaColumnCount()) * ZoneMapSize
 		zoneMapAreaIndex.SetBlockMetaPos(uint32(i), zoneMapAreaStart, n)
 		zoneMapAreaStart += n
 	}
```

**File**: `pkg/objectio/writer_test.go` (modified, +287/-0)
```diff
@@ -752,3 +752,290 @@ func TestObjectWriterRejectsUnresolvedTypeBeforeMutation(t *testing.T) {
 	}
 	require.Zero(t, mp.CurrNB())
 }
+
+func TestObjectWriterSortKeyZoneMapSparseAndNonMonotonic(t *testing.T) {
+	ctx := context.Background()
+	mp := mpool.MustNewZero()
+	defer mpool.DeleteMPool(mp)
+
+	tests := []struct {
+		name          string
+		seqnums       []uint16
+		colVals       [][]int64
+		sortKeySeqnum uint16
+		wantInited    bool
+		wantMin       int64
+		wantMax       int64
+	}{
+		{
+			name:    "non-monotonic composite pk evolved layout",
+			seqnums: []uint16{0, 1, 3, 2},
+			colVals: [][]int64{
+				{1, 2},
+				{10, 20},
+				{1000, 2000}, // added user column at positional idx 2, seqnum 3
+				{50, 60},     // composite PK at positional idx 3, seqnum 2
+			},
+			sortKeySeqnum: 2,
+			wantInited:    true,
+			wantMin:       50,
+			wantMax:       60,
+		},
+		{
+			name:    "sparse dropped column layout with sortKey >= len(colmeta)",
+			seqnums: []uint16{0, 5},
+			colVals: [][]int64{
+				{1, 2},
+				{700, 800},
+			},
+			sortKeySeqnum: 5,
+			wantInited:    true,
+			wantMin:       700,
+			wantMax:       800,
+		},
+		{
+			name:    "absent sortKey seqnum leaves sortKey zonemap uninitialized",
+			seqnums: []uint16{0, 5},
+			colVals: [][]int64{
+				{1, 2},
+				{700, 800},
+			},
+			sortKeySeqnum: 99,
+			wantInited:    false,
+		},
+	}
+
+	for _, tc := range tests {
+		t.Run(tc.name, func(t *testing.T) {
+			fs, err := fileservice.NewMemoryFS(defines.SharedFileServiceName, fileservice.DisabledCacheConfig, nil)
+			require.NoError(t, err)
+			defer fs.Close(ctx)
+
+			bat := batch.NewWithSize(len(tc.colVals))
+			defer bat.Clean(mp)
+			metas := make([]ColumnMeta, len(tc.colVals))
+			for i, vals := range tc.colVals {
+				vec := vector.NewVec(types.T_int64.ToType(), mp)
+				require.NoError(t, vector.AppendFixedList(vec, vals, nil, mp))
+				bat.Vecs[i] = vec
+				zm := index.NewZM(types.T_int64, 0)
+				require.NoError(t, index.BatchUpdateZM(zm, vec))
+				meta := BuildObjectColumnMeta()
+				meta.SetZoneMap(zm)
+				metas[i] = meta
+			}
+			bat.SetRowCount(len(tc.colVals[0]))
+
+			id := NewObjectid()
+			objName := BuildObjectNameWithObjectID(&id)
+			writer, err := NewObjectWriter(objName, fs, 0, tc.seqnums, nil)
+			require.NoError(t, err)
+			writer.SetSortKeySeqnum(tc.sortKeySeqnum)
+			_, err = writer.Write(bat)
+			require.NoError(t, err)
+			writer.WriteObjectMeta(ctx, uint32(bat.RowCount()), metas)
+			blocks, err := writer.WriteEnd(ctx)
+			require.NoError(t, err)
+			require.Len(t, blocks, 1)
+
+			stats := writer.GetObjectStats()
+			zm := stats.SortKeyZoneMap()
+			require.Equal(t, tc.wantInited, zm.IsInited())
+			if tc.wantInited {
+				require.Equal(t, tc.wantMin, types.DecodeInt64(zm.GetMinBuf()))
+				require.Equal(t, tc.wantMax, types.DecodeInt64(zm.GetMaxBuf()))
+			}
+
+			loc := BuildLocation(objName, blocks[0].BlockHeader().MetaLocation(), blocks[0].GetRows(), blocks[0].GetID())
+			loaded, err := FastLoadObjectMeta(ctx, &loc, false, fs)
+			require.NoError(t, err)
+			dataMeta := loaded.MustDataMeta()
+			require.Equal(t, tc.sortKeySeqnum, dataMeta.BlockHeader().SortKey())
+			for i, seq := range tc.seqnums {
+				colZM := dataMeta.MustGetColumn(seq).ZoneMap()
+				require.True(t, colZM.IsInited())
+				require.Equal(t, tc.colVals[i][0], types.DecodeInt64(colZM.GetMinBuf()))
+				require.Equal(t, tc.colVals[i][len(tc.colVals[i])-1], types.DecodeInt64(colZM.GetMaxBuf()))
+			}
+		})
+	}
+	require.Zero(t, mp.CurrNB())
+}
+
+func TestPrepareZoneMapAreaHighMetaColumnCountNoOverflow(t *testing.T) {
+	for _, count := range []uint16{1023, 1024, 1025} {
+		for _, blockCount := range []uint32{1, 2} {
+			t.Run(fmt.Sprintf("%d-slots-%d-blocks", count, blockCount), func(t *testing.T) {
+				ctx := t.Context()
+				mp := mpool.MustNewZero()
+				defer func() {
+					require.Zero(t, mp.CurrNB())
+					mpool.DeleteMPool(mp)
+				}()
+				fs, err := fileservice.NewMemoryFS(defines.SharedFileServiceName, fileservice.DisabledCacheConfig, nil)
+				require.NoError(t, err)
+				defer fs.Close(ctx)
+
+				lastSeqnum := count - 1
+				id := NewObjectid()
+				objName := BuildObjectNameWithObjectID(&id)
+				writer, err := NewObjectWriter(objName, fs, 0, []uint16{0, lastSeqnum}, nil)
+				require.NoError(t, err)
+				writer.SetSortKeySeqnum(lastSeqnum)
+
+				objectZMs := []ZoneMap{index.NewZM(types.T_int64, 0), index.NewZM(types.T_int64, 0)}
+				for i := range blockCount {
+					bat := batch.NewWithSize(2)
+					defer bat.Clean(mp)
+					for col := range bat.Vecs {
+						min := int64(100*i) + int64(10*col) + 42
+						bat.Vecs[col] = vector.NewVec(types.T_int64.ToType(), mp)
+						require.NoError(t, vector.AppendFixedList(bat.Vecs[col], []int64{min, min + 5}, nil, mp))
+						require.NoError(t, index.BatchUpdateZM(objectZMs[col], bat.Vecs[col]))
+					}
+					bat.SetRowCount(2)
+					block, err := writer.Write(bat)
+					require.NoError(t, err)
+					for col, seqnum := ra
```

**File**: `pkg/vm/engine/tae/blockio/read_test.go` (modified, +83/-0)
```diff
@@ -3161,3 +3161,86 @@ func TestEnsureCacheVectors(t *testing.T) {
 	ensureCacheVectors(&bat, 3, true)
 	require.Len(t, bat.Vecs, 5)
 }
+
+func TestBlockDataReadBackupSparseAndNonMonotonic(t *testing.T) {
+	ctx := context.Background()
+	mp := mpool.MustNewZero()
+	defer mpool.DeleteMPool(mp)
+
+	tests := []struct {
+		name              string
+		seqnums           []uint16
+		sortKeyPos        int
+		wantSortKeySeqnum uint16
+	}{
+		{
+			name:              "sparse dropped column",
+			seqnums:           []uint16{0, 3, objectio.SEQNUM_COMMITTS, objectio.SEQNUM_ABORT},
+			sortKeyPos:        1,
+			wantSortKeySeqnum: 3,
+		},
+		{
+			name:              "non-monotonic composite pk evolved",
+			seqnums:           []uint16{0, 1, 3, 2, objectio.SEQNUM_COMMITTS, objectio.SEQNUM_ABORT},
+			sortKeyPos:        3,
+			wantSortKeySeqnum: 2,
+		},
+	}
+
+	for _, tc := range tests {
+		t.Run(tc.name, func(t *testing.T) {
+			fs := testutil.NewSharedFS()
+			userColCount := len(tc.seqnums) - 2
+			input := batch.NewWithSize(len(tc.seqnums))
+			for c := range userColCount {
+				input.Vecs[c] = vector.NewVec(types.T_int32.ToType(), mp)
+				for row := range 4 {
+					require.NoError(t, vector.AppendFixed(input.Vecs[c], int32(c*100+row), false, mp))
+				}
+			}
+			input.Vecs[userColCount] = vector.NewVec(objectio.TSType, mp)
+			input.Vecs[userColCount+1] = vector.NewVec(types.T_bool.ToType(), mp)
+			commitTSs := []types.TS{
+				types.BuildTS(1, 0),
+				types.BuildTS(1, 0),
+				types.BuildTS(1, 0),
+				types.BuildTS(5, 0), // beyond cutoff=2
+			}
+			aborts := []bool{false, true, false, false}
+			for row := range 4 {
+				require.NoError(t, vector.AppendFixed(input.Vecs[userColCount], commitTSs[row], false, mp))
+				require.NoError(t, vector.AppendFixed(input.Vecs[userColCount+1], aborts[row], false, mp))
+			}
+			input.SetRowCount(4)
+
+			writer := ioutil.ConstructWriter(0, tc.seqnums, tc.sortKeyPos, true, false, fs)
+			writer.SetAppendable()
+			_, err := writer.WriteBatch(input)
+			require.NoError(t, err)
+			_, _, err = writer.Sync(ctx)
+			require.NoError(t, err)
+			stats := writer.GetObjectStats(objectio.WithAppendable())
+			info := stats.ConstructBlockInfo(0)
+			input.Clean(mp)
+
+			// Row 1 is aborted, row 2 is deleted by tombstone, row 3 is beyond cutoff => only row 0 survives.
+			loaded, sortKey, err := BlockDataReadBackup(
+				ctx,
+				&info,
+				&blockReadTestDataSource{deleted: []uint64{2}},
+				nil,
+				types.BuildTS(2, 0),
+				fs,
+				engine.DebugAllocator,
+			)
+			require.NoError(t, err)
+			defer loaded.Clean(engine.DebugAllocator)
+			require.Equal(t, tc.wantSortKeySeqnum, sortKey)
+			require.Len(t, loaded.Vecs, len(tc.seqnums))
+			for c := range userColCount {
+				require.Equal(t, []int32{int32(c * 100)}, vector.MustFixedColWithTypeCheck[int32](loaded.Vecs[c]))
+			}
+		})
+	}
+	require.Zero(t, mp.CurrNB())
+}
```

---

### Incident Patch 2: `632bc74d` (2026-12-17)
**Commit Message**: fix(plan): preserve ENUM and SET numeric ordering in compound queries (#34941)

## What type of PR is this?

- [x] BUG

## Which issue(s) this PR fixes:

issue #34730

## What this PR does / why we need it:

Changes:
- Use ENUM ordinals and SET bitmaps for hidden numeric compound sort expressions such as `ORDER BY x+0` when compatible type provenance is available across the compound arms.
- Compute the numeric sort key after the set operation. Set equality, visible results, and explicit text coercions retain their existing semantics.
- Cover the ordering, scalar and `LIMIT` selection, and the value persisted by `INSERT ... SELECT`. Include empty-member SET and CHAR comparison cases across set operators.

QA required: yes. This changes user-visible SQL ordering and can change which row is inserted. After merge, verify the original ENUM ordering and persisted value, and check the explicit text-cast control on the target build.

Validation:
- Base `7a754feb160b043f8d0adca8af9d1698f027b76e`: the ENUM regression selected and inserted `10` where the expected value was `2`.
- Ubuntu, PR head `0a13631953ed622f254ee438411c6388e7b0a141`: `go vet ./pkg/sql/plan` and `go test -race -count=1 ./

**File**: `pkg/sql/plan/mysql_special_types.go` (modified, +24/-5)
```diff
@@ -914,6 +914,19 @@ func (bc *BindContext) mysqlSpecialOrderTypeForExpr(expr *plan.Expr) *plan.Type
 	return DeepCopyType(binding.mysqlSpecialOrderTypes[col.ColPos])
 }
 
+// A compound ORDER BY can decode a scalar key from the set output's display
+// value. Keep this lookup separate from consumers of retained storage identity:
+// materializing an extra column inside the set would change its equality tuple.
+func (bc *BindContext) compoundNumericOrderTypeForExpr(expr *plan.Expr) *plan.Type {
+	if bc.compoundOrderInputTag == 0 || expr == nil || !types.T(expr.Typ.Id).IsMySQLString() {
+		return nil
+	}
+	if col := expr.GetCol(); col != nil && col.RelPos == bc.compoundOrderInputTag {
+		return bc.mysqlSpecialOrderTypes[col.ColPos]
+	}
+	return nil
+}
+
 // mysqlSpecialGroupStorageSlotFor recovers the hidden storage-identity slot a
 // GroupBinder registered beside a visible ENUM/SET display group key. The
 // sibling is itself a group key of the same GROUP BY, so referencing it above
@@ -1248,7 +1261,7 @@ func (b *baseBinder) useStoredMySQLSpecialTypesForNumericContractWithProvenance(
 		if _, direct := storedMySQLSpecialTypeExpr(arg); direct {
 			continue
 		}
-		if b.ctx.mysqlSpecialOrderTypeForExpr(arg) != nil {
+		if b.ctx.mysqlSpecialOrderTypeForExpr(arg) != nil || b.ctx.compoundNumericOrderTypeForExpr(arg) != nil {
 			hasProvenanceCandidate = true
 			break
 		}
@@ -1312,12 +1325,18 @@ func (b *baseBinder) useStoredMySQLSpecialTypesForNumericContractWithProvenance(
 		if _, direct := storedMySQLSpecialTypeExpr(arg); direct {
 			continue
 		}
-		storageType := b.ctx.mysqlSpecialOrderTypeForExpr(arg)
-		if storageType == nil {
+		var recovered *plan.Expr
+		var err error
+		if storageType := b.ctx.compoundNumericOrderTypeForExpr(arg); storageType != nil {
+			if !mysqlSpecialNumericTypeReversible(storageType) {
+				continue
+			}
+			recovered, err = makeMySQLSpecialNumericValue(ctx, arg, storageType)
+		} else if b.ctx.mysqlSpecialOrderTypeForExpr(arg) != nil {
+			recovered, err = b.mysqlSpecialNumericOperand(ctx, arg)
+		} else {
 			continue
 		}
-
-		recovered, err := b.mysqlSpecialNumericOperand(ctx, arg)
 		if err != nil {
 			return nil, err
 		}
```

**File**: `pkg/sql/plan/query_builder.go` (modified, +2/-0)
```diff
@@ -5802,7 +5802,9 @@ func (builder *QueryBuilder) buildUnionWithResultLen(
 					}
 				}
 				var err error
+				ctx.compoundOrderInputTag = lastTag
 				expr, err = orderBinder.BindExpr(order.Expr)
+				ctx.compoundOrderInputTag = 0
 				if err != nil {
 					return 0, err
 				}
```

**File**: `pkg/sql/plan/types.go` (modified, +3/-0)
```diff
@@ -1118,6 +1118,9 @@ type BindContext struct {
 	// The generated plan consumes the provenance by materializing an ordinary
 	// numeric sort expression, so this metadata never crosses the plan wire.
 	mysqlSpecialOrderTypes map[int32]*plan.Type
+	// compoundOrderInputTag identifies the set output while binding its ORDER BY.
+	// Reversible display values from this input can supply scalar numeric keys.
+	compoundOrderInputTag int32
 	// mysqlSpecialCanonicalTypes records outputs whose SQL-visible value has
 	// already passed through GROUP BY or DISTINCT and must be canonically
 	// re-encoded when a persisted View exposes an ENUM/SET catalog type.
```

**File**: `test/distributed/cases/dtype/issue_34730_compound_enum_set_order.result` (added, +129/-0)
```diff
@@ -0,0 +1,129 @@
+drop database if exists compound_enum_set_order;
+create database compound_enum_set_order;
+use compound_enum_set_order;
+create table enum_values (x enum('10','2'));
+insert into enum_values values ('2'),('10');
+create table set_values (x set('10','2'));
+insert into set_values values ('2'),('10'),('10,2');
+create table destination (v varchar(10));
+select x from enum_values union all select null order by x+0;
+-- @metacmp(true)
+➤ x[12,65535,0]  𝄀
+null  𝄀
+10  𝄀
+2
+select x from enum_values union all select null order by x+0 limit 1;
+➤ x[12,65535,0]  𝄀
+null
+select x from enum_values union all select null order by x+0 limit 1 offset 1;
+➤ x[12,65535,0]  𝄀
+10
+select x from enum_values union all select null order by x+0 limit 1 offset 2;
+➤ x[12,65535,0]  𝄀
+2
+explain verbose select x from enum_values union all select null order by x+0;
+-- @regex("Output: .*_enum_display_to_index", true)
+➤ TP QUERY PLAN[12,-1,0]  𝄀
+Output: _enum_display_to_index
+select x from (select x from enum_values union all select null) d order by x+0;
+➤ x[12,65535,0]  𝄀
+null  𝄀
+10  𝄀
+2
+select x from enum_values union all select null order by x;
+➤ x[12,65535,0]  𝄀
+null  𝄀
+10  𝄀
+2
+select x as label from enum_values union all select null order by label+0 desc limit 1;
+➤ label[12,65535,0]  𝄀
+2
+insert into destination select x from enum_values union all select null order by x+0 desc limit 1;
+select v from destination;
+➤ v[12,10,0]  𝄀
+2
+select (select x from enum_values union all select null order by x+0 desc limit 1) as v;
+➤ v[12,65535,0]  𝄀
+2
+select x from enum_values union all select x from enum_values union all select null union all select null order by x+0;
+➤ x[12,65535,0]  𝄀
+null  𝄀
+null  𝄀
+10  𝄀
+10  𝄀
+2  𝄀
+2
+select x from enum_values union all select x from enum_values union distinct select null order by x+0;
+➤ x[12,65535,0]  𝄀
+null  𝄀
+10  𝄀
+2
+select x from enum_values union all select x from enum_values union distinct select null order by x+0 limit 1 offset 1;
+➤ x[12,65535,0]  𝄀
+10
+select x from (select x from enum_values union all select null) d except select null order by x+0;
+➤ x[12,65535,0]  𝄀
+10  𝄀
+2
+select x from (select x from enum_values union all select null) d except select null order by x+0 limit 1;
+➤ x[12,65535,0]  𝄀
+10
+select x from set_values union all select null order by x+0, x;
+➤ x[12,65535,0]  𝄀
+null  𝄀
+10  𝄀
+2  𝄀
+10,2
+select x from set_values union distinct select null order by x+0 desc limit 1;
+➤ x[12,65535,0]  𝄀
+10,2
+select cast(x as char(10)) as x from enum_values union all select null order by x+0;
+➤ x[1,10,0]  𝄀
+null  𝄀
+2  𝄀
+10
+select cast(x as char(10)) as x from enum_values union all select null order by x+0 desc limit 1;
+➤ x[1,10,0]  𝄀
+10
+select x from enum_values union all select '3' order by x+0;
+➤ x[12,65535,0]  𝄀
+2  𝄀
+3  𝄀
+10
+create table other_values (x enum('10','2','3'));
+insert into other_values values ('3');
+select x from enum_values union all select x from other_values union all select null order by x+0;
+➤ x[12,65535,0]  𝄀
+null  𝄀
+2  𝄀
+3  𝄀
+10
+create table empty_set_values (id int primary key, s set('', 'a'), c char(2));
+insert into empty_set_values values (1,0,'k'),(2,1,'k'),(3,0,'k'),(4,2,'m');
+select s from empty_set_values where id in (1,4) union distinct select s from empty_set_values where id = 2 order by length(s), find_in_set('',s);
+➤ s[12,65535,0]  𝄀
+  𝄀
+a
+select s,c from empty_set_values where id in (1,4) union distinct select s,c from empty_set_values where id = 2 order by c, find_in_set('',s);
+➤ s[12,65535,0]  ¦  c[1,2,0]  𝄀
+  ¦  k  𝄀
+a  ¦  m
+select s,c from empty_set_values where id in (1,4) union all select s,c from empty_set_values where id = 2 order by c, find_in_set('',s);
+➤ s[12,65535,0]  ¦  c[1,2,0]  𝄀
+  ¦  k  𝄀
+  ¦  k  𝄀
+a  ¦  m
+select s,c from empty_set_values where id in (1,4) except select s,c from empty_set_values where id = 2 order by c, find_in_set('',s);
+➤ s[12,65535,0]  ¦  c[1,2,0]  𝄀
+a  ¦  m
+select s,c from empty_set_values where id in (1,3,4) except all select s,c from empty_set_values where id = 2 order by c, find_in_set('',s);
+➤ s[12,65535,0]  ¦  c[1,2,0]  𝄀
+  ¦  k  𝄀
+a  ¦  m
+select s,c from empty_set_values where id in (1,4) intersect select s,c from empty_set_values where id = 2 order by c, find_in_set('',s);
+➤ s[12,65535,0]  ¦  c[1,2,0]  𝄀
+  ¦  k
+select s,c from empty_set_values where id in (1,3,4) intersect all select s,c from empty_set_values where id = 2 order by c, find_in_set('',s);
+➤ s[12,65535,0]  ¦  c[1,2,0]  𝄀
+  ¦  k
+drop database compound_enum_set_order;
```

**File**: `test/distributed/cases/dtype/issue_34730_compound_enum_set_order.sql` (added, +44/-0)
```diff
@@ -0,0 +1,44 @@
+drop database if exists compound_enum_set_order;
+create database compound_enum_set_order;
+use compound_enum_set_order;
+create table enum_values (x enum('10','2'));
+insert into enum_values values ('2'),('10');
+create table set_values (x set('10','2'));
+insert into set_values values ('2'),('10'),('10,2');
+create table destination (v varchar(10));
+-- @metacmp(true)
+select x from enum_values union all select null order by x+0;
+select x from enum_values union all select null order by x+0 limit 1;
+select x from enum_values union all select null order by x+0 limit 1 offset 1;
+select x from enum_values union all select null order by x+0 limit 1 offset 2;
+-- @regex("Output: .*_enum_display_to_index", true)
+explain verbose select x from enum_values union all select null order by x+0;
+select x from (select x from enum_values union all select null) d order by x+0;
+select x from enum_values union all select null order by x;
+select x as label from enum_values union all select null order by label+0 desc limit 1;
+insert into destination select x from enum_values union all select null order by x+0 desc limit 1;
+select v from destination;
+select (select x from enum_values union all select null order by x+0 desc limit 1) as v;
+select x from enum_values union all select x from enum_values union all select null union all select null order by x+0;
+select x from enum_values union all select x from enum_values union distinct select null order by x+0;
+select x from enum_values union all select x from enum_values union distinct select null order by x+0 limit 1 offset 1;
+select x from (select x from enum_values union all select null) d except select null order by x+0;
+select x from (select x from enum_values union all select null) d except select null order by x+0 limit 1;
+select x from set_values union all select null order by x+0, x;
+select x from set_values union distinct select null order by x+0 desc limit 1;
+select cast(x as char(10)) as x from enum_values union all select null order by x+0;
+select cast(x as char(10)) as x from enum_values union all select null order by x+0 desc limit 1;
+select x from enum_values union all select '3' order by x+0;
+create table other_values (x enum('10','2','3'));
+insert into other_values values ('3');
+select x from enum_values union all select x from other_values union all select null order by x+0;
+create table empty_set_values (id int primary key, s set('', 'a'), c char(2));
+insert into empty_set_values values (1,0,'k'),(2,1,'k'),(3,0,'k'),(4,2,'m');
+select s from empty_set_values where id in (1,4) union distinct select s from empty_set_values where id = 2 order by length(s), find_in_set('',s);
+select s,c from empty_set_values where id in (1,4) union distinct select s,c from empty_set_values where id = 2 order by c, find_in_set('',s);
+select s,c from empty_set_values where id in (1,4) union all select s,c from empty_set_values where id = 2 order by c, find_in_set('',s);
+select s,c from empty_set_values where id in (1,4) except select s,c from empty_set_values where id = 2 order by c, find_in_set('',s);
+select s,c from empty_set_values where id in (1,3,4) except all select s,c from empty_set_values where id = 2 order by c, find_in_set('',s);
+select s,c from empty_set_values where id in (1,4) intersect select s,c from empty_set_values where id = 2 order by c, find_in_set('',s);
+select s,c from empty_set_values where id in (1,3,4) intersect all select s,c from empty_set_values where id = 2 order by c, find_in_set('',s);
+drop database compound_enum_set_order;
```

---

### Incident Patch 3: `93427028` (2026-12-17)
**Commit Message**: fix(frontend): align query publication source lock group and global lock order (#34901)

## What type of PR is this?

- [x] BUG

## Which issue(s) this PR fixes:

issue #33035

## What this PR does / why we need it:

Implements prerequisite **PR 2a.1** from [Native Schema Evolution v1
Design Revision
6](https://github.com/matrixorigin/matrixone/issues/33035#issuecomment-7768020720)
(§3.1), fixing the `QUERY PUBLICATION` lock-namespace mismatch (`group =
0` vs DDL `group = sourceAccountID`) and `A <-> T` lock-order inversion
across `CREATE`, `ALTER`, and restore replay without modifying global
SQL `LockOp`.

Changes:
- `pkg/frontend/clone.go`: factor shared explicit `mo_catalog.mo_tables`
catalog-row lock helpers (`lockTableCatalogRowWithProcess`,
`newTableCatalogLockProcess`, `lockTableCatalogRow`) locking the exact
`(account_id, reldatabase, relname)` composite key in `group =
accountID` (matching `pkg/sql/compile/ddl.go:lockMoTable` and
`lockDataBranchCloneSource`), with nil/optimistic guards and
deterministic pool cleanup.
- `pkg/frontend/query_publication.go`,
`pkg/frontend/publication_subscription.go`,
`pkg/frontend/publication_replay.go`:
- Replace SQL `SELECT ... FROM mo_cat

**File**: `pkg/frontend/clone.go` (modified, +103/-17)
```diff
@@ -46,6 +46,7 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/txn/client"
 	"github.com/matrixorigin/matrixone/pkg/util/json"
 	"github.com/matrixorigin/matrixone/pkg/util/sysview"
+	"github.com/matrixorigin/matrixone/pkg/vm/engine"
 	"github.com/matrixorigin/matrixone/pkg/vm/engine/disttae"
 	"github.com/matrixorigin/matrixone/pkg/vm/process"
 )
@@ -269,24 +270,37 @@ func withCloneLockContext(
 	return lockRows()
 }
 
-func lockDataBranchCloneSource(
+func lockTableCatalogRowWithProcess(
 	ctx context.Context,
-	ses *Session,
-	bh BackgroundExec,
-	fromAccountID uint32,
+	lockProc *process.Process,
+	accountID uint32,
 	databaseName, tableName string,
+	mode lock.LockMode,
 ) error {
-	if locked, _ := ctx.Value(dataBranchCloneLockCtxKey{}).(bool); !locked {
-		return nil
+	if lockProc == nil || lockProc.Base == nil {
+		return moerr.NewInternalError(ctx, "table catalog lock requires a process")
 	}
-	lockProc := newDataBranchCloneLockProcess(ctx, ses, bh)
-	defer lockProc.Free()
 	txnOp := lockProc.GetTxnOperator()
-	if err := validateDataBranchCreateTxn(txnOp.Txn().IsPessimistic()); err != nil {
-		return err
+	if txnOp == nil {
+		return moerr.NewInternalError(ctx, "table catalog lock requires an active transaction")
+	}
+	if !txnOp.Txn().IsPessimistic() {
+		return moerr.NewNotSupported(ctx, "table catalog lock requires a pessimistic transaction")
+	}
+	if lockProc.GetLockService() == nil {
+		return moerr.NewInternalError(ctx, "table catalog lock requires a lock service")
+	}
+	if lockProc.Mp() == nil {
+		return moerr.NewInternalError(ctx, "table catalog lock requires a memory pool")
 	}
-	sourceCtx := defines.AttachAccountId(ctx, fromAccountID)
 	eng := lockProc.GetSessionInfo().StorageEngine
+	if eng == nil {
+		return moerr.NewInternalError(ctx, "table catalog lock requires a storage engine")
+	}
+	if ee, ok := eng.(*engine.EntireEngine); ok && (ee == nil || ee.Engine == nil) {
+		return moerr.NewInternalError(ctx, "table catalog lock requires a storage engine")
+	}
+	sourceCtx := defines.AttachAccountId(ctx, accountID)
 	db, err := eng.Database(sourceCtx, catalog.MO_CATALOG, txnOp)
 	if err != nil {
 		return err
@@ -296,15 +310,14 @@ func lockDataBranchCloneSource(
 		return err
 	}
 	lockBat, err := cloneCatalogLockBatch(
-		lockProc, fromAccountID, databaseName, tableName,
+		lockProc, accountID, databaseName, tableName,
 	)
 	if err != nil {
 		return err
 	}
 	defer lockBat.Vecs[0].Free(lockProc.Mp())
-	// ALTER locks this exact mo_tables composite key exclusively. A shared
-	// catalog-row lock serializes source-ID/snapshot selection with ALTER while
-	// allowing source-table DML and sibling branch clones to continue.
+	// DDL (lockMoTable) locks this exact mo_tables composite key
+	// (account_id, reldatabase, relname) in group = accountID.
 	return withCloneLockContext(lockProc, sourceCtx, func() error {
 		return lockop.LockRows(
 			eng,
@@ -314,13 +327,86 @@ func lockDataBranchCloneSource(
 			lockBat,
 			0,
 			*lockBat.Vecs[0].GetType(),
-			lock.LockMode_Shared,
+			mode,
 			lock.Sharding_None,
-			fromAccountID,
+			accountID,
 		)
 	})
 }
 
+func newTableCatalogLockProcess(
+	ctx context.Context,
+	ses *Session,
+	bh BackgroundExec,
+) (*process.Process, error) {
+	back, ok := bh.(*backExec)
+	if !ok || back == nil || back.backSes == nil {
+		return nil, moerr.NewInternalError(ctx, "table catalog lock requires a background executor")
+	}
+	txnHandler := back.backSes.GetTxnHandler()
+	if txnHandler == nil {
+		return nil, moerr.NewInternalError(ctx, "table catalog lock requires a transaction handler")
+	}
+	txnOp := txnHandler.GetTxn()
+	if txnOp == nil {
+		return nil, moerr.NewInternalError(ctx, "table catalog lock requires an active transaction")
+	}
+	if ses == nil {
+		ses = upstreamUserSession(back.backSes)
+	}
+	if ses == nil || ses.proc == nil || ses.proc.Base == nil {
+		return nil, moerr.NewInternalError(ctx, "table catalog lock requires a session-backed executor")
+	}
+	lockProc := newCloneLockProcess(ctx, ses, txnOp)
+	if lockProc.Base.SessionInfo.StorageEngine == nil {
+		lockProc.Base.SessionInfo.StorageEngine = txnHandler.GetStorage()
+	}
+	return lockProc, nil
+}
+
+// lockTableCatalogRow acquires an explicit row lock on mo_catalog.mo_tables
+// for (accountID, databaseName, tableName) in group = accountID using the
+// background executor's active pessimistic transaction.
+func lockTableCatalogRow(
+	ctx context.Context,
+	ses *Session,
+	bh BackgroundExec,
+	accountID uint32,
+	databaseName, tableName string,
+	mode lock.LockMode,
+) error {
+	lockProc, err := newTableCatalogLockProcess(ctx, ses, bh)
+	if err != nil {
+		return err
+	}
+	defer lockProc.Free()
+	return lockTableCatalogRowWithProcess(ctx, lockProc, accountID, databaseName, tableName, mode)
+}
+
+func lockDataBranchCloneSource(
+	ctx context.Context,
+	ses *Session,
+	bh BackgroundExec,
+	fromAccountID uint32,
+	databaseName, tableName string,
+) error {
+	if locked, _ := ctx.Value(dataBranch
```

**File**: `pkg/frontend/pitr.go` (modified, +11/-19)
```diff
@@ -1275,7 +1275,6 @@ func doRestorePitr(ctx context.Context, ses *Session, stmt *tree.RestorePitr) (s
 	viewMap := make(map[string]*tableInfo)
 	databaseRecreated := false
 
-	queryPublicationRestoreState(ctx).deferPitr = true
 	// restore according the restore level
 	switch restoreLevel {
 	case tree.RESTORELEVELACCOUNT:
@@ -1334,9 +1333,8 @@ func doRestorePitr(ctx context.Context, ses *Session, stmt *tree.RestorePitr) (s
 		}
 	}
 
-	for _, pub := range queryPublicationRestoreState(ctx).pitrPublications {
-		toCtx := defines.AttachAccount(ctx, tenantInfo.TenantID, pub.Creator, pub.Owner)
-		if err = createPublicationFromRestoreInfo(toCtx, bh, pub, ts, publicationOmittedViews(viewMap)); err != nil {
+	if queryPublicationRestoreState(ctx).pitrReplayDB {
+		if err = createPubByPitr(ctx, ses.GetService(), bh, pitrName, dbName, tenantInfo.TenantID, ts, publicationOmittedViews(viewMap)); err != nil {
 			return stats, err
 		}
 	}
@@ -1705,14 +1703,12 @@ func restoreToDatabaseOrTableWithPitr(
 		}
 	}
 
-	// Only database-level PITR replays here. Account PITR waits for all
-	// restored databases, foreign keys, and views before replaying grants.
-	if !restoreToTbl && ctx.Value(tree.CloneLevelCtxKey{}) != tree.RestoreCloneLevelAccount {
-		getLogger(sid).Info(fmt.Sprintf("[%s] start to create pub: %v", pitrName, dbName))
-		if err = createPubByPitr(ctx, sid, bh, pitrName, dbName, curAccount, ts, nil); err != nil {
-			return
-		}
+	// A subscription restore returns from its own branch above. An account
+	// restore replays all of its publications together after restoring views.
+	if state := queryPublicationRestoreState(ctx); state != nil && ctx.Value(tree.CloneLevelCtxKey{}) == tree.RestoreCloneLevelDatabase {
+		state.pitrReplayDB = databaseRecreated
 	}
+
 	return
 }
 
@@ -2744,7 +2740,7 @@ func getCreateDatabaseSqlInPitr(ctx context.Context,
 	return definition, err
 }
 
-// createPubByPitr create pub after the database is created by pitr
+// createPubByPitr replays a restored database's publications after its tables and views exist.
 func createPubByPitr(
 	ctx context.Context,
 	sid string,
@@ -2772,22 +2768,18 @@ func createPubByPitr(
 		return err
 	}
 
-	// restore pub to toAccount
+	var batch publicationReplayBatch
 	for _, pubInfo := range pubInfos {
-		if state := queryPublicationRestoreState(ctx); pubInfo.IsQuery() && state != nil && state.deferPitr {
-			state.pitrPublications = append(state.pitrPublications, pubInfo)
-			continue
-		}
 		// mo_pubs stores the role in owner and the user in creator.  AttachAccount
 		// takes the user before the role, so keep the historical publication
 		// identities in their respective context slots while replaying the CREATE.
 		toCtx := defines.AttachAccount(ctx, toAccountId, pubInfo.Creator, pubInfo.Owner)
 		getLogger(sid).Info(fmt.Sprintf("[%s] recreate publication %s for database %s", pitrName, pubInfo.PubName, pubInfo.DbName))
-		if err = createPublicationFromRestoreInfo(toCtx, bh, pubInfo, ts, omittedViews); err != nil {
+		if err = createPublicationFromRestoreInfo(toCtx, bh, pubInfo, ts, omittedViews, &batch); err != nil {
 			return
 		}
 	}
-	return
+	return batch.write(ctx, bh)
 }
 
 // updatePitrObjectId
```

**File**: `pkg/frontend/publication_replay.go` (modified, +58/-15)
```diff
@@ -12,8 +12,10 @@
 package frontend
 
 import (
+	"cmp"
 	"context"
 	"fmt"
+	"slices"
 	"strconv"
 	"strings"
 
@@ -174,14 +176,56 @@ func publicationStatementForReplay(pub *pubsub.PubInfo) *tree.CreatePublication
 		tree.NewAccountsSetOption(allAccounts, accounts, nil, nil), pub.Comment)
 }
 
+// A restore transaction prepares every publication's recipient and database
+// locks, then locks the union of QUERY sources before the first admission lock.
+type publicationReplayBatch struct {
+	sources []queryPublicationRestoreSource
+	writes  []func() error
+}
+
+func (batch *publicationReplayBatch) add(meta *plan2.SubscriptionMeta, def *pubsub.QueryPublicationDefinition, write func() error) {
+	if def != nil && !def.Unavailable {
+		for _, source := range def.Sources {
+			batch.sources = append(batch.sources, queryPublicationRestoreSource{
+				account: uint32(meta.AccountId), db: meta.DbName, table: source.Name,
+			})
+		}
+	}
+	batch.writes = append(batch.writes, write)
+}
+
+func (batch *publicationReplayBatch) write(ctx context.Context, bh BackgroundExec) error {
+	slices.SortFunc(batch.sources, func(a, b queryPublicationRestoreSource) int {
+		if a.account != b.account {
+			return cmp.Compare(a.account, b.account)
+		}
+		if a.db != b.db {
+			return strings.Compare(a.db, b.db)
+		}
+		return strings.Compare(a.table, b.table)
+	})
+	for _, source := range slices.Compact(batch.sources) {
+		sourceCtx := defines.AttachAccountId(ctx, source.account)
+		if err := lockQueryPublicationSourceRow(sourceCtx, bh, source.account, source.db, source.table); err != nil {
+			return err
+		}
+	}
+	for _, write := range batch.writes {
+		if err := write(); err != nil {
+			return err
+		}
+	}
+	return nil
+}
+
 // createPublicationFromRestoreInfo keeps replay on the ordinary creation path,
 // including current database identity, historical principals and subscriber state.
-func createPublicationFromRestoreInfo(ctx context.Context, bh BackgroundExec, pub *pubsub.PubInfo, ts int64, omittedViews map[restoreObjectName]struct{}) error {
+func createPublicationFromRestoreInfo(ctx context.Context, bh BackgroundExec, pub *pubsub.PubInfo, ts int64, omittedViews map[restoreObjectName]struct{}, batch *publicationReplayBatch) error {
 	if pub.InvalidScope {
 		return moerr.NewInvalidInputf(ctx, "cannot restore publication %s with invalid scope", pub.PubName)
 	}
 	if pub.IsQuery() {
-		return replayQueryPublication(ctx, bh, pub, ts)
+		return replayQueryPublication(ctx, bh, pub, ts, batch)
 	}
 	replay, err := publicationInfoForBulkRestore(ctx, bh, pub, ts, omittedViews)
 	if err != nil {
@@ -196,7 +240,7 @@ func createPublicationFromRestoreInfo(ctx context.Context, bh BackgroundExec, pu
 			return err
 		}
 	}
-	return createPublicationWithTableSelection(ctx, bh, statement, replay.TablesStr == pubsub.TableAll, lowerCaseTableNames)
+	return preparePublicationCreate(ctx, bh, statement, replay.TablesStr == pubsub.TableAll, lowerCaseTableNames, batch, nil)
 }
 
 // publicationOmittedViews records only omissions confirmed by this restore's
@@ -262,10 +306,9 @@ type queryPublicationRestoreTarget struct {
 }
 
 type queryPublicationRestore struct {
-	needed           map[queryPublicationRestoreSource]struct{}
-	recreated        map[queryPublicationRestoreTarget]uint64
-	pitrPublications []*pubsub.PubInfo
-	deferPitr        bool
+	needed       map[queryPublicationRestoreSource]struct{}
+	recreated    map[queryPublicationRestoreTarget]uint64
+	pitrReplayDB bool
 }
 
 func trackQueryPublicationRestore(ctx context.Context) context.Context {
@@ -364,13 +407,13 @@ func recordQueryPublicationRestoreTable(ctx context.Context, bh BackgroundExec,
 	state.recreated[queryPublicationRestoreTarget{source: source, target: target, db: tbl.dbName, table: tbl.tblName}] = relation.GetTableID(targetCtx)
 }
 
-func replayQueryPublication(ctx context.Context, bh BackgroundExec, pub *pubsub.PubInfo, ts int64) error {
+func replayQueryPublication(ctx context.Context, bh BackgroundExec, pub *pubsub.PubInfo, ts int64, batch *publicationReplayBatch) error {
 	fail := func() error {
 		return moerr.NewInvalidInputf(ctx, "cannot restore query publication %s: source identity or schema changed", pub.PubName)
 	}
 	state := queryPublicationRestoreState(ctx)
-	back, ok := bh.(*backExec)
-	if state == nil || !ok || ts <= 0 {
+	ses := queryPublicationSessionFromExec(bh)
+	if state == nil || ses == nil || ts <= 0 {
 		return fail()
 	}
 	definition, err := pubsub.DecodeQueryPublication(pub.QueryDefinition)
@@ -387,7 +430,7 @@ func replayQueryPublication(ctx context.Context, bh BackgroundExec, pub *pubsub.
 		return err
 	}
 	tcc := InitTxnCompilerContext(pub.DbName)
-	tcc.SetExecCtx(&ExecCtx{reqCtx: ctx, ses: back.backSes})
+	tcc.SetExecCtx(&ExecCtx{reqCtx: ctx, ses: ses})
 	historicalMeta := &plan.SubscriptionMeta{DbName: pub.DbName, AccountId: int32(pub.PubAccountId), QueryDatabaseId: pub.DbId}
 	snapshot := &plan.Snapshot{TS: &timestamp.Timestamp{PhysicalTime: ts}}
```

**File**: `pkg/frontend/publication_replay_test.go` (modified, +4/-4)
```diff
@@ -67,7 +67,7 @@ func TestCreatePublicationFromRestoreInfoPropagatesError(t *testing.T) {
 			bh.sql2err[getAccountIdNamesSql] = failure
 			pub := &pubsub.PubInfo{PubName: "p", DbName: "db", TablesStr: pubsub.TableAll, SubAccountsStr: accounts}
 			ctx := defines.AttachAccountId(t.Context(), sysAccountID)
-			require.ErrorIs(t, createPublicationFromRestoreInfo(ctx, bh, pub, 42, nil), failure)
+			require.ErrorIs(t, createPublicationFromRestoreInfo(ctx, bh, pub, 42, nil, nil), failure)
 			require.Equal(t, []string{getAccountIdNamesSql}, bh.executedSQLs, "replay must abort before any catalog write")
 		})
 	}
@@ -159,7 +159,7 @@ func TestPublicationReplayOmitsOnlyBulkSkippedTables(t *testing.T) {
 				insertion := errors.New("publication insertion reached")
 				bh.sql2err[want] = insertion
 				if tc.want == "" || tc.want == pubsub.TableAll {
-					require.ErrorIs(t, createPublicationFromRestoreInfo(ctx, bh, pub, 42, nil), insertion)
+					require.ErrorIs(t, createPublicationFromRestoreInfo(ctx, bh, pub, 42, nil, nil), insertion)
 				} else {
 					require.ErrorIs(t, createPublicationWithTableSelection(ctx, bh, statement, false, 1), insertion)
 				}
@@ -182,7 +182,7 @@ func TestPublicationReplayRequiresCaseModeForRetainedSelection(t *testing.T) {
 				{"ext-t", "BASE TABLE", catalog.SystemExternalRel, ""},
 			})
 			ctx := defines.AttachAccountId(t.Context(), sysAccountID)
-			require.ErrorContains(t, createPublicationFromRestoreInfo(ctx, bh, pub, 42, nil),
+			require.ErrorContains(t, createPublicationFromRestoreInfo(ctx, bh, pub, 42, nil, nil),
 				"session variable lower_case_table_names is unavailable")
 			require.Equal(t, []string{query}, bh.executedSQLs, "missing mode must fail before catalog writes")
 		})
@@ -234,6 +234,6 @@ func TestPublicationReplayPropagatesHistoricalTableError(t *testing.T) {
 	failure := errors.New("historical table metadata unavailable")
 	bh.sql2err[query] = failure
 	ctx := defines.AttachAccountId(t.Context(), sysAccountID)
-	require.ErrorIs(t, createPublicationFromRestoreInfo(ctx, bh, pub, 42, nil), failure)
+	require.ErrorIs(t, createPublicationFromRestoreInfo(ctx, bh, pub, 42, nil, nil), failure)
 	require.Equal(t, []string{query}, bh.executedSQLs, "failed historical lookup must abort before catalog writes")
 }
```

**File**: `pkg/frontend/publication_subscription.go` (modified, +124/-42)
```diff
@@ -274,7 +274,14 @@ func createPublication(ctx context.Context, bh BackgroundExec, cp *tree.CreatePu
 // Public CREATE retains the omitted-TABLE-means-ALL contract. Restore also
 // admits an explicit empty selection left by DROP TABLE, without widening it
 // to ALL or bypassing the usual database/account checks and subscriber updates.
-func createPublicationWithTableSelection(ctx context.Context, bh BackgroundExec, cp *tree.CreatePublication, allTables bool, sessionLowerCaseTableNames int64, queryReplay ...*pubsub.QueryPublicationDefinition) (err error) {
+func createPublicationWithTableSelection(ctx context.Context, bh BackgroundExec, cp *tree.CreatePublication, allTables bool, sessionLowerCaseTableNames int64) error {
+	return preparePublicationCreate(ctx, bh, cp, allTables, sessionLowerCaseTableNames, nil, nil)
+}
+
+func preparePublicationCreate(
+	ctx context.Context, bh BackgroundExec, cp *tree.CreatePublication, allTables bool, sessionLowerCaseTableNames int64,
+	batch *publicationReplayBatch, queryReplay *pubsub.QueryPublicationDefinition,
+) (err error) {
 	var (
 		sql             string
 		dbId            uint64
@@ -442,62 +449,87 @@ func createPublicationWithTableSelection(ctx context.Context, bh BackgroundExec,
 		}
 	}
 
-	if err = lockPublicationSchemaEvolution(ctx, bh); err != nil {
-		return err
-	}
-
+	var (
+		querySes  FeSession
+		queryMeta *plan.SubscriptionMeta
+		queryDef  *pubsub.QueryPublicationDefinition
+	)
 	if cp.Query != nil {
-		back, ok := bh.(*backExec)
-		if !ok {
+		querySes = queryPublicationSessionFromExec(bh)
+		if querySes == nil {
 			return moerr.NewInternalError(ctx, "query publication binding requires a SQL transaction")
 		}
-		binding := InitTxnCompilerContext(dbName)
-		binding.SetExecCtx(&ExecCtx{reqCtx: ctx, ses: back.backSes})
-		meta := &plan.SubscriptionMeta{Name: pubName, DbName: dbName, AccountId: int32(accountId), QueryDatabaseId: dbId}
-
-		var encoded []byte
-		if len(queryReplay) != 0 {
-			expected := queryReplay[0]
-			if !expected.Unavailable {
-				current, bindErr := plan2.RebindQueryPublicationDefinition(binding, cp.Query, meta, nil, expected)
-				if bindErr != nil {
-					return bindErr
-				}
-				if !plan2.QueryPublicationContractMatches(expected, current, true) {
-					return moerr.NewInvalidInput(ctx, "restored query publication source changed")
-				}
-				for i, source := range current.Sources {
-					if source.PhysicalID != expected.Sources[i].PhysicalID {
-						return moerr.NewInvalidInput(ctx, "restored query publication table was replaced")
-					}
-				}
-			}
-			encoded, err = pubsub.MarshalQueryPublication(expected)
-			if err != nil {
-				return err
-			}
-			if len(encoded) > pubsub.MaxStoredQueryPublicationDefinitionBytes {
-				return moerr.NewInvalidInput(ctx, "query publication definition is too large")
-			}
+		queryMeta = &plan.SubscriptionMeta{Name: pubName, DbName: dbName, AccountId: int32(accountId), QueryDatabaseId: dbId}
+		if queryReplay != nil {
+			queryDef = queryReplay
 		} else {
+			binding := InitTxnCompilerContext(dbName)
+			binding.SetExecCtx(&ExecCtx{reqCtx: ctx, ses: querySes})
 			var mode string
 			divPrecision := function.DefaultDivPrecisionIncrement
-			if owner := upstreamUserSession(back.backSes); owner != nil {
+			if owner := upstreamUserSession(querySes); owner != nil {
 				rawMode, _ := owner.GetSessionSysVar("sql_mode")
 				mode, _ = rawMode.(string)
 				rawPrecision, _ := owner.GetSessionSysVar("div_precision_increment")
 				if value, ok := rawPrecision.(int64); ok {
 					divPrecision = int32(value)
 				}
 			}
-			definition, bindErr := plan2.BuildQueryPublicationDefinition(binding, cp.Query, meta, sessionLowerCaseTableNames, mode, divPrecision)
+			var bindErr error
+			queryDef, bindErr = plan2.BuildQueryPublicationDefinition(binding, plan2.DeepCopySelect(cp.Query), queryMeta, sessionLowerCaseTableNames, mode, divPrecision)
 			if bindErr != nil {
 				return bindErr
 			}
-			if err = lockQueryPublicationSources(ctx, bh, binding, meta, definition); err != nil {
+		}
+	}
+
+	ifNotExists := cp.IfNotExists
+	query := cp.Query
+	if queryReplay != nil {
+		// The replay verifier parses the frozen definition independently.
+		query = nil
+	}
+	finish := func() error {
+		return finishPublicationCreate(ctx, bh, ifNotExists, sql, accountId, accountName, pubName,
+			dbName, tablesStr, comment, subAccounts, querySes, query, queryMeta, queryDef, queryReplay != nil)
+	}
+	if batch != nil {
+		batch.add(queryMeta, queryDef, finish)
+		return nil
+	}
+	if err = lockQueryPublicationSources(ctx, bh, queryMeta, queryDef); err != nil {
+		return err
+	}
+	return finish()
+}
+
+func finishPublicationCreate(
+	ctx context.Context, bh BackgroundExec, ifNotExists bool, sql string, accountId uint32,
+	accountName, pubName, dbName, tablesStr, comment string, subAccounts map[int32]*pubsub.AccountInfo,
+	querySes FeSession, query *tree.Select, queryMeta *plan.SubscriptionMeta, queryDef *pubsub.QueryP
```

**File**: `pkg/frontend/query_publication.go` (modified, +263/-16)
```diff
@@ -17,6 +17,7 @@ package frontend
 import (
 	"context"
 	"fmt"
+	"slices"
 	"strconv"
 	"strings"
 
@@ -25,8 +26,10 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/common/pubsub"
 	"github.com/matrixorigin/matrixone/pkg/common/sqlquote"
 	"github.com/matrixorigin/matrixone/pkg/defines"
+	"github.com/matrixorigin/matrixone/pkg/pb/lock"
 	"github.com/matrixorigin/matrixone/pkg/pb/plan"
 	"github.com/matrixorigin/matrixone/pkg/pb/timestamp"
+	"github.com/matrixorigin/matrixone/pkg/sql/parsers/tree"
 	plan2 "github.com/matrixorigin/matrixone/pkg/sql/plan"
 	"github.com/matrixorigin/matrixone/pkg/vm/engine"
 )
@@ -99,29 +102,128 @@ func publicationCatalogColumns(ctx context.Context, bh BackgroundExec, restoreTS
 	return "scope_kind", "query_definition"
 }
 
-// The database lock is already held. Lock source catalog keys in the
-// definition's sorted order and verify the exact generation after each lock.
-// COPY ALTER locks these same keys exclusively before changing the source.
-func lockQueryPublicationSources(ctx context.Context, bh BackgroundExec, binding *TxnCompilerContext,
-	meta *plan2.SubscriptionMeta, definition *pubsub.QueryPublicationDefinition,
+type queryPublicationSessionProvider interface {
+	queryPublicationSession() FeSession
+}
+
+func (back *backExec) queryPublicationSession() FeSession {
+	if back == nil || back.backSes == nil {
+		return nil
+	}
+	return back.backSes
+}
+
+func queryPublicationSessionFromExec(bh BackgroundExec) FeSession {
+	provider, ok := bh.(queryPublicationSessionProvider)
+	if !ok {
+		return nil
+	}
+	return provider.queryPublicationSession()
+}
+
+var lockQueryPublicationSourceRow = func(
+	ctx context.Context,
+	bh BackgroundExec,
+	accountID uint32,
+	dbName, tableName string,
 ) error {
+	return lockTableCatalogRow(ctx, nil, bh, accountID, dbName, tableName, lock.LockMode_Shared)
+}
+
+func sortedQueryPublicationSourceNames(definition *pubsub.QueryPublicationDefinition) []string {
+	if definition == nil || len(definition.Sources) == 0 {
+		return nil
+	}
+	names := make([]string, 0, len(definition.Sources))
 	for _, source := range definition.Sources {
-		sql := fmt.Sprintf("select rel_id from mo_catalog.mo_tables where account_id = %d and reldatabase = %s and relname = %s and rel_id = %d for share",
-			uint32(meta.AccountId), sqlquote.String(meta.DbName), sqlquote.String(source.Name), source.PhysicalID)
-		bh.ClearExecResultSet()
-		if err := bh.Exec(ctx, sql); err != nil {
-			return err
+		if source.Name != "" {
+			names = append(names, source.Name)
 		}
-		rows, err := getResultSet(ctx, bh)
-		if err != nil {
+	}
+	slices.Sort(names)
+	return slices.Compact(names)
+}
+
+// The database lock is already held and the global schema-evolution admission
+// lock has not been acquired yet. Lock every referenced source table catalog
+// row in sorted order in the source account's lock group so concurrent DDL
+// (lockMoTable in group = sourceAccountID) serializes cleanly without A <-> T
+// lock-order inversion.
+func lockQueryPublicationSources(
+	ctx context.Context,
+	bh BackgroundExec,
+	meta *plan2.SubscriptionMeta,
+	definition *pubsub.QueryPublicationDefinition,
+) error {
+	if meta == nil || definition == nil || definition.Unavailable {
+		return nil
+	}
+	sourceAccountID := uint32(meta.AccountId)
+	sourceCtx := defines.AttachAccountId(ctx, sourceAccountID)
+	for _, name := range sortedQueryPublicationSourceNames(definition) {
+		if err := lockQueryPublicationSourceRow(sourceCtx, bh, sourceAccountID, meta.DbName, name); err != nil {
 			return err
 		}
-		if !execResultArrayHasData(rows) {
+	}
+	return nil
+}
+
+func isQueryPublicationSourceDriftError(ctx context.Context, err error) bool {
+	if err == nil || CancelCheck(ctx) != nil || isPublicationProbeInfrastructureError(err) {
+		return false
+	}
+	return moerr.IsMoErrCode(err, moerr.OkExpectedEOB) ||
+		moerr.IsMoErrCode(err, moerr.ErrBadDB) ||
+		moerr.IsMoErrCode(err, moerr.ErrNoSuchTable) ||
+		moerr.IsMoErrCode(err, moerr.ErrBadFieldError) ||
+		moerr.IsMoErrCode(err, moerr.ErrInvalidInput) ||
+		moerr.IsMoErrCode(err, moerr.ErrNotSupported)
+}
+
+func queryPublicationSourcesCoveredBy(locked, actual []pubsub.QueryPublicationSource) bool {
+	for _, source := range actual {
+		if !slices.ContainsFunc(locked, func(candidate pubsub.QueryPublicationSource) bool {
+			return candidate.Name == source.Name
+		}) {
+			return false
+		}
+	}
+	return true
+}
+
+// verifyQueryPublicationForCreate runs strictly after acquiring A-S and
+// advancing the snapshot to the TN logtail read barrier. It performs an
+// authoritative rebind and verifies physical rel_id and source contracts
+// without acquiring any earlier-order D or T lock.
+func verifyQueryPublicationForCreate(
+	ctx context.Context,
+	ses FeSession,
+	stmt *tree.Select,
+	meta *plan2.SubscriptionMeta,
+	definition *pubsub.QueryPublicationDefinition,
+) error {
+	rebindCtx := InitTxnCompilerContext(meta.DbName)
+	rebindCtx.SetExecCtx(&ExecCtx{re
```

**File**: `pkg/frontend/query_publication_test.go` (modified, +1030/-1)
```diff
@@ -12,19 +12,31 @@
 package frontend
 
 import (
+	"bytes"
 	"context"
 	"fmt"
+	"strconv"
+	"strings"
 	"testing"
 
 	"github.com/golang/mock/gomock"
 	"github.com/matrixorigin/matrixone/pkg/catalog"
 	"github.com/matrixorigin/matrixone/pkg/common/moerr"
 	"github.com/matrixorigin/matrixone/pkg/common/pubsub"
+	"github.com/matrixorigin/matrixone/pkg/container/types"
 	"github.com/matrixorigin/matrixone/pkg/defines"
-
+	mock_frontend "github.com/matrixorigin/matrixone/pkg/frontend/test"
+	"github.com/matrixorigin/matrixone/pkg/lockservice"
+	"github.com/matrixorigin/matrixone/pkg/pb/lock"
 	"github.com/matrixorigin/matrixone/pkg/pb/plan"
+	"github.com/matrixorigin/matrixone/pkg/pb/timestamp"
+	"github.com/matrixorigin/matrixone/pkg/pb/txn"
+	"github.com/matrixorigin/matrixone/pkg/sql/parsers/dialect/mysql"
+	"github.com/matrixorigin/matrixone/pkg/sql/parsers/tree"
 	plan2 "github.com/matrixorigin/matrixone/pkg/sql/plan"
 	"github.com/matrixorigin/matrixone/pkg/util/json"
+	"github.com/matrixorigin/matrixone/pkg/vm/engine"
+	"github.com/prashantv/gostub"
 	"github.com/stretchr/testify/require"
 )
 
@@ -347,3 +359,1020 @@ func TestQueryPublicationStatementUsesBoundSubscriber(t *testing.T) {
 	_, err = queryPublicationSubscriptionAtStatement(ctx, ses, sub, data, authority)
 	require.ErrorContains(t, err, "the account reader is not allowed")
 }
+
+type recordedCatalogLockRequest struct {
+	tableID uint64
+	rows    [][]byte
+	txnID   []byte
+	options lock.LockOptions
+}
+
+type recordingCatalogLockService struct {
+	lockservice.LockService
+	serviceID string
+	requests  []recordedCatalogLockRequest
+	lockErr   error
+}
+
+func (s *recordingCatalogLockService) GetServiceID() string {
+	return s.serviceID
+}
+
+func (s *recordingCatalogLockService) GetConfig() lockservice.Config {
+	return lockservice.Config{MaxLockRowCount: 1000}
+}
+
+func (s *recordingCatalogLockService) Lock(
+	_ context.Context,
+	tableID uint64,
+	rows [][]byte,
+	txnID []byte,
+	options lock.LockOptions,
+) (lock.Result, error) {
+	clonedRows := make([][]byte, len(rows))
+	for i, row := range rows {
+		clonedRows[i] = append([]byte(nil), row...)
+	}
+	s.requests = append(s.requests, recordedCatalogLockRequest{
+		tableID: tableID,
+		rows:    clonedRows,
+		txnID:   append([]byte(nil), txnID...),
+		options: options,
+	})
+	if s.lockErr != nil {
+		return lock.Result{}, s.lockErr
+	}
+	return lock.Result{
+		NewLockAdd: true,
+		Timestamp:  timestamp.Timestamp{PhysicalTime: 10},
+		LockedOn: lock.LockTable{
+			Valid:     true,
+			Table:     tableID,
+			Group:     options.Group,
+			ServiceID: s.serviceID,
+		},
+	}, nil
+}
+
+func TestLockTableCatalogRowGroupAndKeyMatchesDDL(t *testing.T) {
+	for _, tc := range []struct {
+		name      string
+		accountID uint32
+		dbName    string
+		tableName string
+	}{
+		{name: "sys tenant group 0", accountID: catalog.System_Account, dbName: "sales", tableName: "orders"},
+		{name: "ordinary tenant group sourceAccountID", accountID: 7, dbName: "tenant_sales", tableName: "orders"},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			ctrl := gomock.NewController(t)
+			ls := &recordingCatalogLockService{serviceID: "cn-lock-test"}
+			storage := mock_frontend.NewMockEngine(ctrl)
+			moCatalogDB := mock_frontend.NewMockDatabase(ctrl)
+			moTablesRel := mock_frontend.NewMockRelation(ctrl)
+			txnOp := mock_frontend.NewMockTxnOperator(ctrl)
+
+			txnMeta := txn.TxnMeta{
+				ID:          []byte("qp-txn-1"),
+				Mode:        txn.TxnMode_Pessimistic,
+				Isolation:   txn.TxnIsolation_RC,
+				SnapshotTS:  timestamp.Timestamp{PhysicalTime: 20},
+				LockService: ls.serviceID,
+			}
+			txnOp.EXPECT().Txn().Return(txnMeta).AnyTimes()
+			txnOp.EXPECT().TxnOptions().Return(txn.TxnOptions{}).AnyTimes()
+			txnOp.EXPECT().CreateTS().Return(timestamp.Timestamp{PhysicalTime: 10}).AnyTimes()
+			txnOp.EXPECT().AddWaitLock(uint64(catalog.MO_TABLES_ID), gomock.Any(), gomock.Any()).Return(uint64(1)).Times(1)
+			txnOp.EXPECT().RemoveWaitLock(uint64(1)).Times(1)
+			txnOp.EXPECT().AddLockTable(gomock.Any()).DoAndReturn(func(lt lock.LockTable) error {
+				require.Equal(t, tc.accountID, lt.Group)
+				require.Equal(t, uint64(catalog.MO_TABLES_ID), lt.Table)
+				return nil
+			}).Times(1)
+
+			storage.EXPECT().Database(gomock.Any(), catalog.MO_CATALOG, txnOp).DoAndReturn(
+				func(ctx context.Context, _ string, _ TxnOperator) (engine.Database, error) {
+					gotAccount, err := defines.GetAccountId(ctx)
+					require.NoError(t, err)
+					require.Equal(t, tc.accountID, gotAccount)
+					return moCatalogDB, nil
+				},
+			).Times(1)
+			moCatalogDB.EXPECT().Relation(gomock.Any(), catalog.MO_TABLES, nil).Return(moTablesRel, nil).Times(1)
+			moTablesRel.EXPECT().GetTableID(gomock.Any()).Return(uint64(catalog.MO_TABLES_ID)).Times(1)
+			moTablesRel.EXPECT().GetTableDef(gomock.Any()).Return(&plan.TableDef{
+				DbName: catalog.MO_CATALOG,
+				Name:   catalog.MO_TABLES,
+			}).AnyTimes()
+			moTablesRel.EXPECT().GetTableNa
```

**File**: `pkg/frontend/snapshot.go` (modified, +3/-2)
```diff
@@ -4575,6 +4575,7 @@ func createPubs(
 		return err
 	}
 	principalMaps := make(map[catalogRestoreAccountPair]*catalogRestorePrincipalIdentityMap)
+	var batch publicationReplayBatch
 
 	for _, pubInfo := range pubInfos {
 		targetAccount, ok := targetAccounts[pubInfo.PubAccountName]
@@ -4616,12 +4617,12 @@ func createPubs(
 		// The CREATE statement carries the stable database name. createPublication
 		// resolves it inside the target tenant and persists the current database
 		// ID, so the historical PubInfo.DbId must not be replayed.
-		err = createPublicationFromRestoreInfo(toCtx, bh, pubInfo, snapshotTs, omittedViews)
+		err = createPublicationFromRestoreInfo(toCtx, bh, pubInfo, snapshotTs, omittedViews, &batch)
 		if err != nil {
 			return
 		}
 	}
-	return
+	return batch.write(ctx, bh)
 }
 
 func findSnapshotSubscriptionToRestore(
```

#### Recent Merged Pull Requests:
- **PR #34965** (closed): fix(lockservice): reserve time to retry initial CN lock client dials (@VioletQwQ-0)
- **PR #34955** (closed): fix(python-sdk): preserve logger settings on rejected configuration updates (@MatrixAdventurer)
- **PR #34953** (closed): fix(mo-diag): preserve repeated and multiline commands in history (@MatrixAdventurer)
- **PR #34951** (closed): fix(mo-diag): keep CDC action results separate from refresh errors (@MatrixAdventurer)
- **PR #34949** (closed): fix(mo-diag): distinguish late, unknown and unavailable CDC watermarks (@MatrixAdventurer)
- **PR #34945** (2026-12-17): [4.2-dev] fix(plan): support independent nested NOT EXISTS in WHERE (@ck89119)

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

## X. objectio): preserve sparse and non-monotonic seqnums in stats and backup

**RULE**:
When implementing operations in `pkg/objectio/block.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `48e00037`: objectio): preserve sparse and non-monotonic seqnums in stats and backup. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/objectio/block.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"cmp"
	"slices"

type persistedColumnSeqnum struct {
	seqnum uint16
	idx    uint16
}

// PersistedColumnSeqnums returns the metadata-slot seqnums of every column
// physically present in block (DataType != 0), stably ordered by each column's
// recorded positional index.
func PersistedColumnSeqnums(block BlockObject) []uint16 {
	metaColCnt := block.GetMetaColumnCount()
	columns := make([]persistedColumnSeqnum, 0, metaColCnt)
	for i := uint32(0); i < uint32(metaColCnt); i++ {
		seqnum := uint16(i)
		col := block.ColumnMeta(seqnum)
		if col.DataType() != 0 {
			columns = append(columns, persistedColumnSeqnum{
				seqnum: seqnum,
				idx:    col.Idx(),
			})
		}
	}
	slices.SortStableFunc(columns, func(a, b persistedColumnSeqnum) int {
		return cmp.Compare(a.idx, b.idx)
	})
	seqnums := make([]uint16, len(columns))
	for i, col := range columns {
		seqnums[i] = col.seqnum
	}
	return seqnums
}
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `48e00037` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
