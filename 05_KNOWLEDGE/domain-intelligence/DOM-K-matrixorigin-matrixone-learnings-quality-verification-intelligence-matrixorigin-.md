# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: matrixorigin-matrixone-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin-matrixone-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-07T13:30:01.449Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-matrixorigin-matrixone-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin-matrixone-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-07T13:30:01.449Z`  
> **Learning ID**: `LEARN-EVO-matrixorigin-matrixone-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin-matrixone-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source**: github ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Source Version**: `cc985a5b`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-07T13:29:51.201Z  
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
> **Harvest Timestamp**: 2026-12-07T13:29:51.195Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `matrixorigin/matrixone`
- **Description**: AI-native HTAP database with Git-for-Data and built-in vector search, serving as the data and memory backbone for intelligent agents and applications.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 2070 stars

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
- **Issue #34019** (2026-12-07): **[4.2.9-hotfix] Transfer CN object summaries across ALTER**
  *Symptoms*: ## What type of PR is this?  - [x] BUG  ## Which issue(s) this PR fixes:  Backports #33752 to `4.2.9-hotfix`. Related to #33683.  ## What this PR does / why we need it:  COPY ALTER duplicates file-backed workspace writes for the replacement table. Compaction uses the CN object summary to locate both the table and its metadata batch. A stale summary can make a subsequent PREPARE fail with error 1146 or cause compaction to miss rows.  Move the summary's table name and batch pointer with the write. On statement rollback, restore earlier summaries in reverse order, retain files referenced by surviving entries, and collect orphaned files.  The only cherry-pick conflict was next to the existing rollback callback slice reset. The backport clears the callbacks there. The production changes match the source PR. The rollback test uses the hotfix branch's existing active-table fixture because the source PR's clone-tail fixture is absent here.  The embed regression starts an isolated single-CN test cluster using the target branch's API. A short temporary directory keeps the frontend Unix socket path within the Darwin length limit.  ### Validation on the hotfix branch  Darwin arm64, Go 1.27.1, race detector enabled.  - `TestAlterWorkspaceObjectTransferRollback` passed 100 repetitions, including preservation of the earlier file and collection of the rolled-back file. - `TestCopyAlterCompactsBackfillInSameTransaction` passed in 16.19s. It checked the spilled object, binary-protocol PREPARE/

- **Issue #34018** (2026-12-07): **[4.2.9-hotfix] Cancel snapshot writes when a table-tail flush fails**
  *Symptoms*: ## What type of PR is this?  - [x] BUG  ## Which issue(s) this PR fixes:  Backports #33493 to `4.2.9-hotfix`. Related to #33490.  ## What this PR does / why we need it:  A failed table-tail flush could return while snapshot children continued writing on an I/O worker. The parent now records each child before scheduling, retires queued work and cancels active writers in both the data and tombstone groups before waiting for local cleanup. The same cleanup runs if the parent panics. A backend that ignores cancellation can delay completion until the writer exits.  Clean cherry-pick with the same stable patch ID as the source PR.  ### Validation on the hotfix branch  Darwin arm64, Go 1.27.1, race detector enabled.  - `TestAbortSnapshotWrites`, `TestSnapshotWriteStartDuringAbort` and `TestFlushTableTailRetiresQueuedSnapshotOnPanic` each passed 100 repetitions. - The complete `pkg/vm/engine/tae/tables/jobs` package passed. - `TestFlushTabletail`, `TestFlushTableErrorHandle`, `TestFlushTableErrorHandle2` and `TestFlushTransferTombstonesRollback` passed. 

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

### Incident Patch 1: `b6b7bf7c` (2026-12-06)
**Commit Message**: fix(logservice): preserve newer snapshot exports during interrupted cleanup (#33941)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

issue #33511

## What this PR does / why we need it:

Interrupted snapshot-export cleanup could select a replica's abandoned
`.generating` directory and delete a newer export that reused the same
path.

- Hold the existing logservice export admission lock from enumeration
through detachment and keep new requests fenced while failed-export
recovery is pending.
- Move abandoned generating directories into a staged batch, persist the
renamed batch before deletion, and limit retries of a sealed batch to
its own directory.
- Reconcile abandoned exports before rebuilding the snapshot inventory
on both cold and control-plane data-replica starts. If an export still
belongs to the previous worker, use the existing deferred cleanup after
Dragonboat confirms that worker stopped.
- Add regressions for replacement attempts before the first move, reuse
after cleanup, failed removal, and restart recovery through the
control-plane c

**File**: `pkg/logservice/service_commands_test.go` (modified, +39/-0)
```diff
@@ -17,6 +17,7 @@ package logservice
 import (
 	"context"
 	"fmt"
+	"os"
 	"testing"
 	"time"
 
@@ -168,6 +169,44 @@ func TestHandleStartReplica(t *testing.T) {
 	runServiceTest(t, false, false, fn)
 }
 
+func TestHandleStartReplicaRecoversInterruptedExport(t *testing.T) {
+	runServiceTest(t, false, false, func(t *testing.T, s *Service) {
+		const shardID, replicaID = uint64(1), uint64(1)
+		mgr := s.store.snapshotMgr
+		fs := mgr.cfg.FS
+		nid := nodeID{shardID: shardID, replicaID: replicaID}
+		testPrepareSnapshot(t, mgr, nid, 100)
+		testPrepareSnapshot(t, mgr, nid, 200)
+		testPrepareSnapshot(t, mgr, nid, 300)
+		complete := mgr.snapshotPath(nid, 100)
+		tombstone := mgr.snapshotPath(nid, 200) + "-1.removing"
+		require.NoError(t, fs.Rename(mgr.snapshotPath(nid, 200), tombstone))
+		batch := fs.PathJoin(mgr.exportPath(shardID, replicaID), generatingCleanupBatch)
+		require.NoError(t, fs.MkdirAll(batch, defaultExportedDirMode))
+		abandoned := mgr.snapshotPath(nid, 300)
+		require.NoError(t, fs.Rename(abandoned, fs.PathJoin(batch, fs.PathBase(abandoned)+"-1.generating")))
+		require.False(t, mgr.NeedsFailedExportCleanup(shardID, replicaID))
+
+		s.handleCommands([]pb.ScheduleCommand{{
+			UUID: s.ID(),
+			ConfigChange: &pb.ConfigChange{
+				ChangeType:     pb.StartReplica,
+				Replica:        pb.Replica{UUID: s.ID(), ShardID: shardID, ReplicaID: replicaID},
+				InitialMembers: map[uint64]string{replicaID: s.ID()},
+			},
+		}})
+
+		mustHaveReplica(t, s.store, shardID, replicaID)
+		_, err := fs.Stat(batch)
+		require.ErrorIs(t, err, os.ErrNotExist)
+		_, err = fs.Stat(tombstone)
+		require.ErrorIs(t, err, os.ErrNotExist)
+		_, err = fs.Stat(complete)
+		require.NoError(t, err)
+		require.Equal(t, uint64(100), mgr.NewestIndex(shardID, replicaID))
+	})
+}
+
 func TestHandleAddNonVotingReplica(t *testing.T) {
 	store1, store2, err := getTestStores()
 	require.NoError(t, err)
```

**File**: `pkg/logservice/snapshot.go` (modified, +84/-37)
```diff
@@ -19,6 +19,7 @@ import (
 	"fmt"
 	"os"
 	"path/filepath"
+	"slices"
 	"sort"
 	"sync"
 
@@ -30,6 +31,8 @@ import (
 const (
 	defaultExportedDirMode = 0755
 	snapshotPathPattern    = "snapshot-%016X"
+	generatingCleanupStage = ".generating-cleanup-staging"
+	generatingCleanupBatch = ".generating-cleanup-removing"
 )
 
 // snapshotIndex is type indicates the index of snapshot.
@@ -206,11 +209,7 @@ func (ss *snapshotRecord) removeAt(i int) error {
 	if !renamed {
 		return nil
 	}
-	if err := syncExportDir(ss.fs, parent); err != nil {
-		ss.failedExportCleanup = true
-		return err
-	}
-	if err := ss.fs.RemoveAll(removing); err != nil {
+	if err := removeExportTombstone(ss.fs, parent, removing); err != nil {
 		ss.failedExportCleanup = true
 		return err
 	}
@@ -336,38 +335,34 @@ func (sm *snapshotManager) prepareDir(path string) error {
 }
 
 // ReconcileInterruptedExport removes exports abandoned by a stopped worker.
-// A final directory is renamed before deletion so partial deletion remains
-// discoverable on the next retry or after a process restart.
+// The log service places its export directory under the data directory owned
+// by its NodeHost. Within that owner, store.beginExport must admit each
+// Dragonboat request before it can write here. Keep that admission closed
+// from enumeration through detachment of the abandoned directories.
 func (sm *snapshotManager) ReconcileInterruptedExport(shardID, replicaID uint64) error {
+	sm.mu.Lock()
+	defer sm.mu.Unlock()
+	if ss := sm.snapshots[nodeID{shardID: shardID, replicaID: replicaID}]; ss != nil && ss.hasUnresolvedExport() {
+		return errSnapshotExportPending
+	}
+
+	fs := sm.cfg.FS
 	path := sm.exportPath(shardID, replicaID)
 	if err := sm.prepareDir(path); err != nil {
 		return err
 	}
-	names, err := sm.cfg.FS.List(path)
+	names, err := fs.List(path)
 	if err != nil {
 		return err
 	}
-	// Finish removals from earlier attempts before renaming new candidates.
+
+	// Finish earlier final-export removals before renaming new candidates.
 	for _, name := range names {
-		var index uint64
-		var from uint64
+		var index, from uint64
 		count, err := fmt.Sscanf(name, snapshotPathPattern+"-%d.removing", &index, &from)
 		if err == nil && count == 2 && from == replicaID &&
 			name == fmt.Sprintf(snapshotPathPattern+"-%d.removing", index, replicaID) {
-			// A previous parent sync may have failed. Make the tombstone durable
-			// before a retry can remove the flag and metadata beneath it.
-			if err := syncExportDir(sm.cfg.FS, path); err != nil {
-				return err
-			}
-			if err := sm.cfg.FS.RemoveAll(sm.cfg.FS.PathJoin(path, name)); err != nil {
-				return err
-			}
-			continue
-		}
-		count, err = fmt.Sscanf(name, snapshotPathPattern+"-%d.generating", &index, &from)
-		if err == nil && count == 2 && from == replicaID &&
-			name == fmt.Sprintf(snapshotPathPattern+"-%d.generating", index, replicaID) {
-			if err := sm.cfg.FS.RemoveAll(sm.cfg.FS.PathJoin(path, name)); err != nil {
+			if err := removeExportTombstone(fs, path, fs.PathJoin(path, name)); err != nil {
 				return err
 			}
 		}
@@ -378,29 +373,71 @@ func (sm *snapshotManager) ReconcileInterruptedExport(shardID, replicaID uint64)
 		if err != nil || count != 1 || name != fmt.Sprintf(snapshotPathPattern, index) {
 			continue
 		}
-		dir := sm.cfg.FS.PathJoin(path, name)
-		_, err = sm.cfg.FS.Stat(sm.cfg.FS.PathJoin(dir, "dragonboat.snapshot.message"))
+		dir := fs.PathJoin(path, name)
+		_, err = fs.Stat(fs.PathJoin(dir, "dragonboat.snapshot.message"))
 		if errors.Is(err, os.ErrNotExist) {
 			continue
 		}
 		if err != nil {
 			return err
 		}
-		removing := sm.cfg.FS.PathJoin(path,
-			fmt.Sprintf(snapshotPathPattern+"-%d.removing", index, replicaID))
-		if err := sm.cfg.FS.Rename(dir, removing); err != nil {
+		removing := fs.PathJoin(path, fmt.Sprintf(snapshotPathPattern+"-%d.removing", index, replicaID))
+		if err := fs.Rename(dir, removing); err != nil {
 			return err
 		}
-		// Make the recovery name durable before RemoveAll can erase the flag
-		// and metadata that identified the original directory.
-		if err := syncExportDir(sm.cfg.FS, path); err != nil {
+		if err := removeExportTombstone(fs, path, removing); err != nil {
 			return err
 		}
-		if err := sm.cfg.FS.RemoveAll(removing); err != nil {
+	}
+	return reconcileGeneratingExports(fs, path, names, replicaID)
+}
+
+// Stage every abandoned generating export before deleting any contents. Once
+// the batch is sealed, retries own only that batch, even if Dragonboat has
+// reused one of the original paths.
+func reconcileGeneratingExports(fs vfs.FS, path string, names []string, replicaID uint64) error {
+	removing := fs.PathJoin(path, generatingCleanupBatch)
+	if slices.Contains(names, generatingCleanupBatch) {
+		return removeExportTombstone(fs, path, removing)
+	}
+	staging := fs.PathJoin(path, generatingCleanupStage)
+	staged := slices.Contains(names, generatingCleanupStage)
+	for _, name := range names {
+		var ind
```

**File**: `pkg/logservice/snapshot_test.go` (modified, +123/-2)
```diff
@@ -194,6 +194,94 @@ func TestReconcileInterruptedExport(t *testing.T) {
 	require.Equal(t, 2, mgr.Count(shardID, replicaID))
 }
 
+// Install a new generation immediately before the first recursive removal.
+type replaceGeneratingExportFS struct {
+	vfs.FS
+	generating string
+	batch      string
+	injected   bool
+	failures   int
+}
+
+func (fs *replaceGeneratingExportFS) RemoveAll(path string) error {
+	if !fs.injected && (path == fs.generating || path == fs.batch) {
+		fs.injected = true
+		if path == fs.generating {
+			if err := fs.FS.Rename(path, path+".old"); err != nil {
+				return err
+			}
+		}
+		if err := fs.FS.MkdirAll(fs.generating, defaultExportedDirMode); err != nil {
+			return err
+		}
+		f, err := fs.FS.Create(fs.PathJoin(fs.generating, "generation.txt"))
+		if err != nil {
+			return err
+		}
+		_, err = f.Write([]byte("new-generation"))
+		closeErr := f.Close()
+		if err != nil {
+			return err
+		}
+		if closeErr != nil {
+			return closeErr
+		}
+	}
+	if fs.failures > 0 && (path == fs.generating || path == fs.batch) {
+		fs.failures--
+		return os.ErrPermission
+	}
+	return fs.FS.RemoveAll(path)
+}
+
+func TestReconcileInterruptedExportPreservesNewGeneration(t *testing.T) {
+	for _, failures := range []int{0, 2} {
+		t.Run(fmt.Sprintf("failures=%d", failures), func(t *testing.T) {
+			const shardID, replicaID = uint64(1), uint64(2)
+			fs := &replaceGeneratingExportFS{FS: vfs.Default, failures: failures}
+			mgr := newSnapshotManager(&Config{FS: fs, SnapshotExportDir: t.TempDir()})
+			nid := nodeID{shardID: shardID, replicaID: replicaID}
+			fs.generating = mgr.snapshotPath(nid, 300) + "-2.generating"
+			fs.batch = fs.PathJoin(mgr.exportPath(shardID, replicaID), ".generating-cleanup-removing")
+			otherAbandoned := mgr.snapshotPath(nid, 301) + "-2.generating"
+			for _, path := range []string{fs.generating, otherAbandoned} {
+				require.NoError(t, fs.MkdirAll(path, defaultExportedDirMode))
+			}
+			require.NoError(t, os.WriteFile(fs.PathJoin(fs.generating, "abandoned"), nil, 0600))
+
+			err := mgr.ReconcileInterruptedExport(shardID, replicaID)
+			require.True(t, fs.injected, "the replacement must happen during production cleanup")
+			sentinel := fs.PathJoin(fs.generating, "generation.txt")
+			for range failures {
+				require.ErrorIs(t, err, os.ErrPermission)
+				contents, readErr := os.ReadFile(sentinel)
+				require.NoError(t, readErr)
+				require.Equal(t, "new-generation", string(contents))
+				// Restart with no in-memory state before retrying the old removal.
+				mgr = newSnapshotManager(mgr.cfg)
+				err = mgr.ReconcileInterruptedExport(shardID, replicaID)
+			}
+			require.NoError(t, err)
+			contents, err := os.ReadFile(sentinel)
+			require.NoError(t, err, "cleanup removed the new generation")
+			require.Equal(t, "new-generation", string(contents))
+			for _, path := range []string{fs.batch, otherAbandoned, fs.PathJoin(fs.generating, "abandoned")} {
+				_, err = fs.Stat(path)
+				require.ErrorIs(t, err, os.ErrNotExist)
+			}
+
+			// An admitted writer owns the canonical path. A stale cleanup
+			// call must leave it alone even after the old tombstone is gone.
+			require.True(t, mgr.BeginExport(shardID, replicaID))
+			defer mgr.FinishExport(shardID, replicaID, false)
+			require.ErrorIs(t, mgr.ReconcileInterruptedExport(shardID, replicaID), errSnapshotExportPending)
+			contents, err = os.ReadFile(sentinel)
+			require.NoError(t, err)
+			require.Equal(t, "new-generation", string(contents))
+		})
+	}
+}
+
 type removeErrorFS struct{ vfs.FS }
 
 func (fs removeErrorFS) RemoveAll(string) error { return os.ErrPermission }
@@ -318,6 +406,31 @@ func (fs *selectiveRenameErrorFS) Rename(oldname, newname string) error {
 	return fs.FS.Rename(oldname, newname)
 }
 
+func TestReconcileInterruptedExportRetriesUnsealedBatch(t *testing.T) {
+	const shardID, replicaID = uint64(1), uint64(2)
+	fs := &selectiveRenameErrorFS{FS: vfs.Default}
+	cfg := &Config{FS: fs, SnapshotExportDir: t.TempDir()}
+	mgr := newSnapshotManager(cfg)
+	path := mgr.exportPath(shardID, replicaID)
+	generating := mgr.snapshotPath(nodeID{shardID: shardID, replicaID: replicaID}, 300) + "-2.generating"
+	require.NoError(t, fs.MkdirAll(generating, defaultExportedDirMode))
+
+	// All candidates were staged, but the batch had not been sealed.
+	staging := fs.PathJoin(path, generatingCleanupStage)
+	fs.blockedPath = staging
+	require.ErrorIs(t, mgr.ReconcileInterruptedExport(shardID, replicaID), os.ErrPermission)
+	_, err := fs.Stat(fs.PathJoin(staging, fs.PathBase(generating)))
+	require.NoError(t, err)
+
+	fs.blockedPath = ""
+	restarted := newSnapshotManager(cfg)
+	require.NoError(t, restarted.ReconcileInterruptedExport(shardID, replicaID))
+	for _, removed := range []string{generating, staging, fs.PathJoin(path, generatingCleanupBatch)} {
+		_, err := fs.Stat(removed)
+		require.ErrorIs(t, err, os.ErrNotExist)
+	}
+}
+
 func TestDropInvalidRetainsCandidateUntilRemovalSucceeds(t *testing.T) {
 	fs := 
```

**File**: `pkg/logservice/store.go` (modified, +8/-3)
```diff
@@ -778,9 +778,6 @@ func (l *store) startReplicas(ctx context.Context) error {
 				}
 			}
 		} else {
-			if err := l.snapshotMgr.ReconcileInterruptedExport(rec.ShardID, rec.ReplicaID); err != nil {
-				return err
-			}
 			if !rec.NonVoting {
 				if err := l.startReplica(rec.ShardID, rec.ReplicaID, nil, false); err != nil {
 					return err
@@ -888,6 +885,14 @@ func (l *store) openDataReplicaLocked(shardID, replicaID uint64,
 			return dragonboat.ErrShardNotFound
 		}
 	}
+	// store.mu keeps new exports out while we recover abandoned files.
+	// An unresolved export may still belong to the previous worker. Let
+	// Dragonboat confirm that worker has stopped before scheduling its cleanup.
+	if !l.snapshotMgr.HasUnresolvedExport(shardID, replicaID) {
+		if err := l.snapshotMgr.ReconcileInterruptedExport(shardID, replicaID); err != nil {
+			return err
+		}
+	}
 	cfg := getRaftConfig(shardID, replicaID)
 	cfg.IsNonVoting = nonVoting
 	if err := l.snapshotMgr.Init(shardID, replicaID); err != nil {
```

**File**: `pkg/logservice/truncation.go` (modified, +15/-13)
```diff
@@ -289,9 +289,9 @@ func (l *store) exportSnapshot(ctx context.Context, shardID uint64, replicaID ui
 	if err := l.beginExport(shardID, replicaID); err != nil {
 		return err
 	}
-	var mayFinishLater, transferred bool
+	var mayFinishLater, released bool
 	defer func() {
-		if !transferred {
+		if !released {
 			l.snapshotMgr.FinishExport(shardID, replicaID, mayFinishLater)
 		}
 	}()
@@ -324,7 +324,7 @@ func (l *store) exportSnapshot(ctx context.Context, shardID uint64, replicaID ui
 		idx, err = exportedSnapshotResult(result)
 	case <-ctx.Done():
 		l.snapshotMgr.RetainPendingExport(shardID, replicaID, rs)
-		transferred = true
+		released = true
 		if errors.Is(ctx.Err(), context.DeadlineExceeded) {
 			return dragonboat.ErrTimeout
 		}
@@ -337,8 +337,10 @@ func (l *store) exportSnapshot(ctx context.Context, shardID uint64, replicaID ui
 			// directory and reload a final export if commit finished before the
 			// filesystem reported an error. This permits a quiescent shard to
 			// retry at the same index on the next tick.
+			l.snapshotMgr.MarkFailedExportCleanup(shardID, replicaID)
+			l.snapshotMgr.FinishExport(shardID, replicaID, false)
+			released = true
 			if cleanupErr := l.reconcileFailedExport(shardID, replicaID); cleanupErr != nil {
-				l.snapshotMgr.MarkFailedExportCleanup(shardID, replicaID)
 				return errors.Join(err, cleanupErr)
 			}
 		}
@@ -397,6 +399,7 @@ func (l *store) reconcileFailedExport(shardID, replicaID uint64) error {
 	}
 	l.shardSnapshotInfo.setSnapshotIndex(shardID,
 		l.snapshotMgr.NewestIndex(shardID, replicaID))
+	l.snapshotMgr.ClearFailedExportCleanup(shardID, replicaID)
 	return nil
 }
 
@@ -698,22 +701,21 @@ func (l *store) processShardTruncateLogWithReplica(ctx context.Context, shardID
 	if pending {
 		return nil
 	}
-	if resolved && result.Error() != nil {
+	var resultErr error
+	if resolved {
+		resultErr = result.Error()
 		var exportErr *dragonboat.SnapshotExportError
-		if errors.As(result.Error(), &exportErr) {
-			if err := l.reconcileFailedExport(shardID, replicaID); err != nil {
-				l.snapshotMgr.MarkFailedExportCleanup(shardID, replicaID)
-				return errors.Join(result.Error(), err)
-			}
-		} else {
-			return result.Error()
+		if resultErr != nil && !errors.As(resultErr, &exportErr) {
+			return resultErr
 		}
 	}
 	if l.snapshotMgr.NeedsFailedExportCleanup(shardID, replicaID) {
 		if err := l.reconcileFailedExport(shardID, replicaID); err != nil {
+			if resultErr != nil {
+				return errors.Join(resultErr, err)
+			}
 			return err
 		}
-		l.snapshotMgr.ClearFailedExportCleanup(shardID, replicaID)
 	}
 	// Do NOT process truncation before leader is OK.
 	leaderID, err := l.leaderID(shardID)
```

**File**: `pkg/logservice/truncation_test.go` (modified, +75/-0)
```diff
@@ -38,6 +38,81 @@ import (
 	"github.com/stretchr/testify/require"
 )
 
+type afterExportListFS struct {
+	vfs.FS
+	path      string
+	afterList func() error
+}
+
+func (fs *afterExportListFS) List(path string) ([]string, error) {
+	names, err := fs.FS.List(path)
+	if err == nil && path == fs.path && fs.afterList != nil {
+		afterList := fs.afterList
+		fs.afterList = nil
+		err = afterList()
+	}
+	return names, err
+}
+
+func TestInterruptedExportFencesReplacementAfterList(t *testing.T) {
+	const shardID, replicaID = uint64(1), uint64(2)
+	fs := &afterExportListFS{FS: vfs.Default}
+	mgr := newSnapshotManager(&Config{FS: fs, SnapshotExportDir: t.TempDir()})
+	l := &store{snapshotMgr: mgr}
+	l.mu.metadata.Shards = []metadata.LogShard{{
+		LogShardRecord: metadata.LogShardRecord{ShardID: shardID},
+		ReplicaID:      replicaID,
+	}}
+	fs.path = mgr.exportPath(shardID, replicaID)
+	generating := mgr.snapshotPath(nodeID{shardID: shardID, replicaID: replicaID}, 300) + "-2.generating"
+	sentinel := fs.PathJoin(generating, "generation.txt")
+	require.NoError(t, fs.MkdirAll(generating, defaultExportedDirMode))
+	require.NoError(t, os.WriteFile(sentinel, []byte("old-generation"), 0600))
+
+	writeReplacement := func(replace bool) error {
+		if err := l.beginExport(shardID, replicaID); err != nil {
+			return err
+		}
+		defer mgr.FinishExport(shardID, replicaID, false)
+		if replace {
+			if err := fs.Rename(generating, generating+".previous"); err != nil {
+				return err
+			}
+		}
+		if err := fs.MkdirAll(generating, defaultExportedDirMode); err != nil {
+			return err
+		}
+		return os.WriteFile(sentinel, []byte("new-generation"), 0600)
+	}
+
+	var reached, admitted bool
+	fs.afterList = func() error {
+		reached = true
+		// The synchronous hook runs before the first destructive filesystem
+		// operation for this pathname. If the admission mutex is held, a
+		// producer cannot reach this write until reconciliation releases it.
+		if !mgr.mu.TryLock() {
+			return nil
+		}
+		mgr.mu.Unlock()
+		admitted = true
+		return writeReplacement(true)
+	}
+	require.NoError(t, mgr.ReconcileInterruptedExport(shardID, replicaID))
+	require.True(t, reached)
+	if admitted {
+		contents, err := os.ReadFile(sentinel)
+		t.Fatalf("replacement admitted after List: contents=%q readErr=%v", contents, err)
+	}
+	_, err := fs.Stat(generating)
+	require.ErrorIs(t, err, os.ErrNotExist, "the abandoned generation must be removed")
+
+	require.NoError(t, writeReplacement(false))
+	contents, err := os.ReadFile(sentinel)
+	require.NoError(t, err)
+	require.Equal(t, "new-generation", string(contents), "the next export can reuse the path")
+}
+
 type pausedExportRenameFS struct {
 	vfs.FS
 	entered chan struct{}
```

---

### Incident Patch 2: `d416460e` (2026-12-06)
**Commit Message**: [main] fix clone delete visibility and transaction ownership (#33968)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [x] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Fixes #33828

## What this PR does / why we need it:

Fix #33828: deleting from a clone could resurrect a row already deleted
from its source, then fail COMMIT with `ExpectedEOB`. The patch also
closes caller-transaction and SI source-boundary defects found at the
same CLONE / DATA BRANCH entry points.

### Changes

- Include inherited raw RowID DELETEs when rewriting a shared object,
scoped to its logical table and physical object. Retire consumed old
RowIDs only after all fallible work succeeds, preserving PK/accounting
values, pinned readers and unrelated workspace entries.
- Preserve the clone-source marker across unchanged-object republication
and attach source objects before inherited DELETEs after final workspace
maintenance. Ordinary DML ordering is unchanged.
- Use authoritative transaction mode for background execution and source
restoration. BEGIN and `autocommit=0` copies no longer commit privately
or survive ROLLBACK.


**File**: `pkg/embed/clone_commit_matrix_test.go` (added, +355/-0)
```diff
@@ -0,0 +1,355 @@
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
+package embed
+
+import (
+	"context"
+	"database/sql"
+	"fmt"
+	"math/rand"
+	"slices"
+	"strings"
+	"testing"
+	"time"
+
+	"github.com/matrixorigin/matrixone/pkg/cnservice"
+	"github.com/matrixorigin/matrixone/pkg/objectio"
+	"github.com/matrixorigin/matrixone/pkg/util/fault"
+	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
+)
+
+// Small functional sequences exercise clone publication and ordinary DML in
+// the same transaction. The oracle is an independent row model, not another
+// clone or an aggregate that could miss a resurrected/deleted pair of rows.
+// All scenarios reuse the existing cluster; none changes global thresholds.
+func TestCloneCommitMutationMatrixAcrossCNs(t *testing.T) {
+	RunBaseClusterTests(t, func(cluster Cluster) {
+		var services [2]cnservice.Service
+		var dbs [2]*sql.DB
+		for i := range services {
+			cn, err := cluster.GetCNService(i)
+			require.NoError(t, err)
+			services[i] = cn.RawService().(cnservice.Service)
+			dbs[i], err = sql.Open("mysql", fmt.Sprintf("dump:111@tcp(127.0.0.1:%d)/", cn.GetServiceConfig().CN.Frontend.Port))
+			require.NoError(t, err)
+			defer dbs[i].Close()
+		}
+		serial := 0
+		for _, representation := range []string{"inline", "unflushed_delete", "persisted_delete"} {
+			for _, surface := range []string{"table_clone", "table_branch", "database_clone", "database_branch"} {
+				for _, indexed := range []bool{false, true} {
+					for _, rollback := range []bool{false, true} {
+						for _, profile := range []struct {
+							seed       int64
+							forceSpill bool
+						}{{seed: 19}, {seed: 71, forceSpill: true}} {
+							name := fmt.Sprintf("%s/%s/index=%t/rollback=%t/seed=%d/spill=%t", representation, surface, indexed, rollback, profile.seed, profile.forceSpill)
+							writerCN := serial % len(services)
+							serial++
+							t.Run(name, func(t *testing.T) {
+								testCloneCommitMutationScenario(t, services, dbs, writerCN, cloneMutationScenario{
+									representation: representation, surface: surface, indexed: indexed, rollback: rollback,
+									seed: profile.seed, forceSpill: profile.forceSpill,
+								})
+							})
+						}
+					}
+				}
+			}
+		}
+		// Failure after final spill must roll back metadata, ordinary DML and
+		// every logical clone together, including their secondary indexes.
+		for _, surface := range []string{"table_clone", "table_branch", "database_clone", "database_branch"} {
+			t.Run("commit_failure/"+surface, func(t *testing.T) {
+				testCloneCommitMutationScenario(t, services, dbs, 0, cloneMutationScenario{
+					representation: "unflushed_delete", surface: surface,
+					indexed: true, rollback: true, seed: 19, failCommit: true,
+				})
+			})
+		}
+		// More than one wave of independent table/index writers must publish
+		// together. All tables also share source object RowIDs, so table-ID
+		// isolation remains essential when retiring and ordering their deletes.
+		for _, surface := range []string{"database_clone", "database_branch"} {
+			for _, failCommit := range []bool{false, true} {
+				t.Run(fmt.Sprintf("many_tables/%s/fail=%t", surface, failCommit), func(t *testing.T) {
+					testCloneCommitMutationScenario(t, services, dbs, 1, cloneMutationScenario{
+						representation: "unflushed_delete", surface: surface, indexed: true,
+						rollback: failCommit, seed: 19, failCommit: failCommit,
+						additionalTables: 20, forceCommitSpill: true,
+					})
+				})
+			}
+		}
+	})
+}
+
+type cloneMutationScenario struct {
+	representation   string
+	surface          string
+	indexed          bool
+	rollback         bool
+	seed             int64
+	forceSpill       bool
+	failCommit       bool
+	additionalTables int
+	forceCommitSpill bool
+}
+
+func testCloneCommitMutationScenario(t *testing.T, services [2]cnservice.Service, dbs [2]*sql.DB, writerCN int, scenario cloneMutationScenario) {
+	t.Helper()
+	representation, surface := scenario.representation, scenario.surface
+	indexed, rollback, seed := scenario.indexed, scenario.rollback, scenario.seed
+	ctx, cancel := context.WithTimeout(t.Context(), 90*time.Second)
+	defer cancel()
+	writer, err := dbs[writerCN].Conn(ctx)
+	require.NoError(t, err)
+	defer writer.Close()
+	const srcDB, dstDB = "clone_commit_matrix_src", "clone_commit_matrix_dst"
+	defer func() {
+		cleanup, stop := context.WithTimeout(context.Back
```

**File**: `pkg/embed/clone_delete_ownership_test.go` (added, +231/-0)
```diff
@@ -0,0 +1,231 @@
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
+package embed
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
+	"github.com/matrixorigin/matrixone/pkg/cnservice"
+	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
+)
+
+func TestCloneRewriteKeepsPersistedDeletesAcrossCNs(t *testing.T) {
+	testCloneRewriteKeepsInheritedDeletesAcrossCNs(t, cloneDeleteTestOptions{flushDelete: true})
+}
+
+func TestCloneRewriteKeepsUnflushedDeletesAcrossCNs(t *testing.T) {
+	testCloneRewriteKeepsInheritedDeletesAcrossCNs(t, cloneDeleteTestOptions{})
+}
+
+func TestCloneRewriteKeepsUnflushedDeletesInUnchangedObjects(t *testing.T) {
+	testCloneRewriteKeepsInheritedDeletesAcrossCNs(t, cloneDeleteTestOptions{secondObject: true})
+}
+
+func TestCloneRewriteKeepsUnflushedIndexedDeletesAcrossCNs(t *testing.T) {
+	testCloneRewriteKeepsInheritedDeletesAcrossCNs(t, cloneDeleteTestOptions{indexed: true})
+}
+
+func TestCloneRewriteRollsBackUnflushedIndexedDeletesAcrossCNs(t *testing.T) {
+	testCloneRewriteKeepsInheritedDeletesAcrossCNs(t, cloneDeleteTestOptions{indexed: true, rollback: true})
+}
+
+func TestDataBranchRewriteKeepsUnflushedDeletesAcrossCNs(t *testing.T) {
+	testCloneRewriteKeepsInheritedDeletesAcrossCNs(t, cloneDeleteTestOptions{databaseBranch: true})
+}
+
+type cloneDeleteTestOptions struct {
+	flushDelete    bool
+	secondObject   bool
+	indexed        bool
+	rollback       bool
+	databaseBranch bool
+}
+
+func testCloneRewriteKeepsInheritedDeletesAcrossCNs(t *testing.T, opts cloneDeleteTestOptions) {
+	t.Helper()
+	RunBaseClusterTests(t, func(cluster Cluster) {
+		ctx, cancel := context.WithTimeout(t.Context(), 90*time.Second)
+		defer cancel()
+
+		var services [2]ServiceOperator
+		var dbs [2]*sql.DB
+		var conns [2]*sql.Conn
+		for i := range services {
+			cn, err := cluster.GetCNService(i)
+			require.NoError(t, err)
+			services[i] = cn
+			dbs[i], err = sql.Open("mysql", fmt.Sprintf("dump:111@tcp(127.0.0.1:%d)/", cn.GetServiceConfig().CN.Frontend.Port))
+			require.NoError(t, err)
+			defer dbs[i].Close()
+			conns[i], err = dbs[i].Conn(ctx)
+			require.NoError(t, err)
+			defer conns[i].Close()
+		}
+		require.NotEqual(t, services[0].ServiceID(), services[1].ServiceID())
+		require.NotEqual(t, services[0].GetServiceConfig().CN.Frontend.Port, services[1].GetServiceConfig().CN.Frontend.Port)
+		writer := conns[0]
+		exec := func(statement string) {
+			t.Helper()
+			_, err := writer.ExecContext(ctx, statement)
+			require.NoError(t, err, statement)
+		}
+		checkQuery := func(t *testing.T, conn *sql.Conn, query string, want [][2]int) {
+			t.Helper()
+			rows, err := conn.QueryContext(ctx, query)
+			require.NoError(t, err, query)
+			defer rows.Close()
+			var got [][2]int
+			for rows.Next() {
+				var row [2]int
+				require.NoError(t, rows.Scan(&row[0], &row[1]), query)
+				got = append(got, row)
+			}
+			require.NoError(t, rows.Err(), query)
+			require.Equal(t, want, got, query)
+		}
+		checkRows := func(t *testing.T, conn *sql.Conn, table string, want [][2]int) {
+			t.Helper()
+			checkQuery(t, conn, "select id, a from "+table+" order by id", want)
+			if !opts.indexed {
+				return
+			}
+			// Probe the values of both deleted rows as well as every surviving row.
+			query := "select id, a from " + table + " force index(idx_a) where a between 11 and 88 order by id"
+			plan, err := conn.QueryContext(ctx, "explain "+query)
+			require.NoError(t, err, query)
+			defer plan.Close()
+			var usesIndex bool
+			for plan.Next() {
+				var line string
+				require.NoError(t, plan.Scan(&line), query)
+				usesIndex = usesIndex || strings.Contains(line, "Index Table Scan") && strings.Contains(line, ".idx_a")
+			}
+			require.NoError(t, plan.Err(), query)
+			require.True(t, usesIndex, "expected idx_a scan: %s", query)
+			checkQuery(t, conn, query, want)
+		}
+
+		const dbName = "clone_persisted_delete_cross_cn"
+		const source = dbName + ".src"
+		const branchDB = dbName + "_branch"
+		clone := dbName + ".copy_t"
+		if opts.databaseBranch {
+			clone = branchDB + ".src"
+		}
+		const sibling = dbName + ".sibling"
+		// Finish cleanup before the fixture releases its lock. Use a new
+		// session for DROP so cleanup also works if the writer disconnected.
+		defer func() {
+			cleanupCtx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
+
```

**File**: `pkg/embed/clone_si_visibility_test.go` (added, +275/-0)
```diff
@@ -0,0 +1,275 @@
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
+package embed
+
+import (
+	"context"
+	"database/sql"
+	"fmt"
+	"sync"
+	"testing"
+	"time"
+
+	"github.com/matrixorigin/matrixone/pkg/cnservice"
+	"github.com/matrixorigin/matrixone/pkg/frontend"
+	"github.com/matrixorigin/matrixone/pkg/pb/metadata"
+	"github.com/matrixorigin/matrixone/pkg/pb/txn"
+	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
+)
+
+// Configure SI before startup: the release session variable is a compatibility
+// value and cannot change the actual engine isolation. Never mutate defaults
+// underneath the shared RC fixture or its background task connections.
+func TestCloneKeepsCallerSISnapshotAcrossCNs(t *testing.T) {
+	// The SI configuration needs a private cluster. Release idle canonical
+	// fixtures through their owners before acquiring complete-cluster admission.
+	require.NoError(t, CloseBaseClusterTests())
+	require.NoError(t, CloseSingleCNBaseClusterTests())
+	cluster, err := StartTestCluster(WithCNCount(2), WithPreStart(func(service ServiceOperator) {
+		if service.ServiceType() == metadata.ServiceType_CN {
+			service.Adjust(func(config *ServiceConfig) {
+				config.CN.Txn.Isolation = txn.TxnIsolation_SI.String()
+				config.CN.SQLAddress = fmt.Sprintf("127.0.0.1:%d", config.CN.Frontend.Port)
+			})
+		}
+	}))
+	if cluster != nil {
+		defer func() { assert.NoError(t, cluster.Close()) }()
+	}
+	require.NoError(t, err)
+	var services [2]cnservice.Service
+	var dbs [2]*sql.DB
+	for i := range dbs {
+		service, err := cluster.GetCNService(i)
+		require.NoError(t, err)
+		services[i] = service.RawService().(cnservice.Service)
+		dbs[i], err = sql.Open("mysql", fmt.Sprintf("dump:111@tcp(127.0.0.1:%d)/", service.GetServiceConfig().CN.Frontend.Port))
+		require.NoError(t, err)
+		defer dbs[i].Close()
+	}
+	for _, surface := range []string{"table", "database"} {
+		t.Run("autocommit/"+surface, func(t *testing.T) {
+			testCloneAutocommitSISnapshot(t, services, dbs, surface)
+		})
+		for _, mode := range []string{"begin", "autocommit_disabled"} {
+			for _, rollback := range []bool{false, true} {
+				t.Run(fmt.Sprintf("%s/%s/rollback=%t", surface, mode, rollback), func(t *testing.T) {
+					ctx, cancel := context.WithTimeout(t.Context(), 90*time.Second)
+					defer cancel()
+					writer, err := dbs[0].Conn(ctx)
+					require.NoError(t, err)
+					defer writer.Close()
+					other, err := dbs[1].Conn(ctx)
+					require.NoError(t, err)
+					defer other.Close()
+					exec := func(conn *sql.Conn, statement string) {
+						t.Helper()
+						_, err := conn.ExecContext(ctx, statement)
+						require.NoError(t, err, statement)
+					}
+					check := func(conn *sql.Conn, table string, want [][2]int) {
+						t.Helper()
+						rows, err := conn.QueryContext(ctx, "select id,v from "+table+" order by id")
+						require.NoError(t, err)
+						defer rows.Close()
+						var got [][2]int
+						for rows.Next() {
+							var row [2]int
+							require.NoError(t, rows.Scan(&row[0], &row[1]))
+							got = append(got, row)
+						}
+						require.NoError(t, rows.Err())
+						require.Equal(t, want, got, table)
+					}
+					const sourceDB, targetDB = "clone_si_source", "clone_si_target"
+					source, target := sourceDB+".src", targetDB+".copy_t"
+					if surface == "database" {
+						target = targetDB + ".src"
+					}
+					defer func() {
+						cleanup, stop := context.WithTimeout(context.Background(), 30*time.Second)
+						defer stop()
+						for _, statement := range []string{"rollback", "set autocommit=1", "drop database if exists " + targetDB, "drop database if exists " + sourceDB} {
+							_, err := writer.ExecContext(cleanup, statement)
+							assert.NoError(t, err, statement)
+						}
+					}()
+					exec(writer, "set session transaction_isolation='REPEATABLE-READ'")
+					exec(writer, "create database "+sourceDB)
+					exec(writer, "create table "+source+"(id int primary key,v int)")
+					exec(writer, "insert into "+source+" values(1,100)")
+					if surface == "table" {
+						exec(writer, "create database "+targetDB)
+					}
+					if mode == "begin" {
+						exec(writer, "begin")
+					} else {
+						exec(writer, "set autocommit=0")
+					}
+					check(writer, source, [][2]int{{1, 100}})
+					exec(writer, "update "+source+" set v=111 where id=1")
+					exec(other, "insert into "+source+" values(2,200)")
+					externalCommit := services[1].GetTx
```

**File**: `pkg/frontend/authenticate.go` (modified, +7/-13)
```diff
@@ -2230,20 +2230,17 @@ func getSqlForCheckDatabaseTable(
 		return "", moerr.NewInternalErrorNoCtx("no account id found in the ctx")
 	}
 
-	return getSqlForCheckDatabaseTableWithSnapshot(ctx, dbName, tableName, account, 0)
+	return getSqlForCheckDatabaseTableWithSnapshot(ctx, dbName, tableName, account, timestamp.Timestamp{})
 }
 
 func getSqlForCheckDatabaseTableWithSnapshot(
 	_ context.Context,
 	dbName string,
 	tableName string,
 	account uint32,
-	snapshotTS int64,
+	snapshotTS timestamp.Timestamp,
 ) (string, error) {
-	snapshotSpec := ""
-	if snapshotTS != 0 {
-		snapshotSpec = fmt.Sprintf(" {MO_TS = %d}", snapshotTS)
-	}
+	snapshotSpec := moTimestampSQL(snapshotTS)
 
 	// The account id disambiguates identical database/table names across tenants.
 	return fmt.Sprintf(
@@ -5606,7 +5603,7 @@ func copyTablePrivileges(
 	bh BackgroundExec,
 	srcDB, srcTable, dstDB, dstTable string,
 	srcAccountID, dstAccountID uint32,
-	snapshotTS int64,
+	snapshotTS timestamp.Timestamp,
 ) error {
 	srcCtx := defines.AttachAccountId(ctx, srcAccountID)
 	dstCtx := defines.AttachAccountId(ctx, dstAccountID)
@@ -5615,15 +5612,12 @@ func copyTablePrivileges(
 	if err != nil {
 		return err
 	}
-	dstObjID, err := getTableIdWithSnapshot(dstCtx, bh, dstDB, dstTable, dstAccountID, 0)
+	dstObjID, err := getTableIdWithSnapshot(dstCtx, bh, dstDB, dstTable, dstAccountID, timestamp.Timestamp{})
 	if err != nil {
 		return err
 	}
 
-	snapshotSpec := ""
-	if snapshotTS != 0 {
-		snapshotSpec = fmt.Sprintf(" {MO_TS = %d}", snapshotTS)
-	}
+	snapshotSpec := moTimestampSQL(snapshotTS)
 	sql := fmt.Sprintf(
 		`select role_id, role_name, privilege_id, privilege_name, privilege_level, with_grant_option
 		 from mo_catalog.mo_role_privs%s
@@ -5708,7 +5702,7 @@ func getTableIdWithSnapshot(
 	bh BackgroundExec,
 	dbName, tableName string,
 	accountID uint32,
-	snapshotTS int64,
+	snapshotTS timestamp.Timestamp,
 ) (int64, error) {
 	sql, err := getSqlForCheckDatabaseTableWithSnapshot(ctx, dbName, tableName, accountID, snapshotTS)
 	if err != nil {
```

**File**: `pkg/frontend/authenticate_test.go` (modified, +63/-51)
```diff
@@ -19476,16 +19476,16 @@ func TestCopyTablePrivileges(t *testing.T) {
 	newBackgroundExec := func(t *testing.T, srcRows, dstRows [][]interface{}, privRows [][]interface{}) *backgroundExecTest {
 		t.Helper()
 
-		srcSQL, err := getSqlForCheckDatabaseTableWithSnapshot(ctx, "src_db", "src_tbl", 1001, 0)
+		srcSQL, err := getSqlForCheckDatabaseTableWithSnapshot(ctx, "src_db", "src_tbl", 1001, timestamp.Timestamp{})
 		require.NoError(t, err)
-		dstSQL, err := getSqlForCheckDatabaseTableWithSnapshot(ctx, "dst_db", "dst_tbl", 1001, 0)
+		dstSQL, err := getSqlForCheckDatabaseTableWithSnapshot(ctx, "dst_db", "dst_tbl", 1001, timestamp.Timestamp{})
 		require.NoError(t, err)
 
 		bh := &backgroundExecTest{}
 		bh.init()
 		bh.sql2result[srcSQL] = newMrsForCheckDatabaseTable(srcRows)
 		bh.sql2result[dstSQL] = newMrsForCheckDatabaseTable(dstRows)
-		bh.sql2result[copyTablePrivilegesSelectSQLForTest(srcID, 0)] = newMrsForCopyTablePrivileges(privRows)
+		bh.sql2result[copyTablePrivilegesSelectSQLForTest(srcID, timestamp.Timestamp{})] = newMrsForCopyTablePrivileges(privRows)
 		return bh
 	}
 
@@ -19499,7 +19499,7 @@ func TestCopyTablePrivileges(t *testing.T) {
 			},
 		)
 
-		err := copyTablePrivileges(ctx, newSession(), bh, "src_db", "src_tbl", "dst_db", "dst_tbl", 1001, 1001, 0)
+		err := copyTablePrivileges(ctx, newSession(), bh, "src_db", "src_tbl", "dst_db", "dst_tbl", 1001, 1001, timestamp.Timestamp{})
 		require.NoError(t, err)
 
 		inserts := filterExecutedSQLsForTest(bh.executedSQLs, "insert into mo_catalog.mo_role_privs")
@@ -19513,7 +19513,7 @@ func TestCopyTablePrivileges(t *testing.T) {
 	t.Run("does nothing when source table has no explicit table grants", func(t *testing.T) {
 		bh := newBackgroundExec(t, [][]interface{}{{srcID}}, [][]interface{}{{dstID}}, nil)
 
-		err := copyTablePrivileges(ctx, newSession(), bh, "src_db", "src_tbl", "dst_db", "dst_tbl", 1001, 1001, 0)
+		err := copyTablePrivileges(ctx, newSession(), bh, "src_db", "src_tbl", "dst_db", "dst_tbl", 1001, 1001, timestamp.Timestamp{})
 		require.NoError(t, err)
 
 		require.Empty(t, filterExecutedSQLsForTest(bh.executedSQLs, "insert into mo_catalog.mo_role_privs"))
@@ -19527,7 +19527,7 @@ func TestCopyTablePrivileges(t *testing.T) {
 			[][]interface{}{{int64(3001), "reader", int64(PrivilegeTypeSelect), "select", "d.t", "true"}},
 		)
 
-		err := copyTablePrivileges(ctxWithUser, &Session{}, bh, "src_db", "src_tbl", "dst_db", "dst_tbl", 1001, 1001, 0)
+		err := copyTablePrivileges(ctxWithUser, &Session{}, bh, "src_db", "src_tbl", "dst_db", "dst_tbl", 1001, 1001, timestamp.Timestamp{})
 		require.NoError(t, err)
 
 		inserts := filterExecutedSQLsForTest(bh.executedSQLs, "insert into mo_catalog.mo_role_privs")
@@ -19538,44 +19538,44 @@ func TestCopyTablePrivileges(t *testing.T) {
 	t.Run("returns error when source table cannot be resolved", func(t *testing.T) {
 		bh := newBackgroundExec(t, nil, [][]interface{}{{dstID}}, nil)
 
-		err := copyTablePrivileges(ctx, newSession(), bh, "src_db", "src_tbl", "dst_db", "dst_tbl", 1001, 1001, 0)
+		err := copyTablePrivileges(ctx, newSession(), bh, "src_db", "src_tbl", "dst_db", "dst_tbl", 1001, 1001, timestamp.Timestamp{})
 		require.Error(t, err)
 		require.Contains(t, err.Error(), `there is no table "src_tbl" in database "src_db"`)
 	})
 
 	t.Run("returns error when destination table cannot be resolved", func(t *testing.T) {
 		bh := newBackgroundExec(t, [][]interface{}{{srcID}}, nil, nil)
 
-		err := copyTablePrivileges(ctx, newSession(), bh, "src_db", "src_tbl", "dst_db", "dst_tbl", 1001, 1001, 0)
+		err := copyTablePrivileges(ctx, newSession(), bh, "src_db", "src_tbl", "dst_db", "dst_tbl", 1001, 1001, timestamp.Timestamp{})
 		require.Error(t, err)
 		require.Contains(t, err.Error(), `there is no table "dst_tbl" in database "dst_db"`)
 	})
 
 	t.Run("returns source lookup exec error", func(t *testing.T) {
 		bh := newBackgroundExec(t, [][]interface{}{{srcID}}, [][]interface{}{{dstID}}, nil)
-		srcSQL, err := getSqlForCheckDatabaseTableWithSnapshot(ctx, "src_db", "src_tbl", 1001, 0)
+		srcSQL, err := getSqlForCheckDatabaseTableWithSnapshot(ctx, "src_db", "src_tbl", 1001, timestamp.Timestamp{})
 		require.NoError(t, err)
 		bh.sql2err[srcSQL] = fmt.Errorf("source lookup failed")
 
-		err = copyTablePrivileges(ctx, newSession(), bh, "src_db", "src_tbl", "dst_db", "dst_tbl", 1001, 1001, 0)
+		err = copyTablePrivileges(ctx, newSession(), bh, "src_db", "src_tbl", "dst_db", "dst_tbl", 1001, 1001, timestamp.Timestamp{})
 		require.Error(t, err)
 		require.Contains(t, err.Error(), "source lookup failed")
 	})
 
 	t.Run("returns privilege query exec error", func(t *testing.T) {
 		bh := newBackgroundExec(t, [][]interface{}{{srcID}}, [][]interface{}{{dstID}}, nil)
-		bh.sql2err[copyTablePrivilegesSelectSQLForTest(srcID, 0)] = fmt.Errorf("privilege lookup failed")
+		bh.sql2err[copyTablePrivilegesSelectSQLForTest(srcID, timestamp.Timestamp{})] = fmt.Errorf("privilege lookup failed")
 
-		err := copyTablePriv
```

**File**: `pkg/frontend/clone.go` (modified, +83/-87)
```diff
@@ -20,8 +20,8 @@ import (
 	"runtime/trace"
 	"slices"
 	"sort"
-	"strconv"
 	"strings"
+	"sync/atomic"
 
 	"github.com/matrixorigin/matrixone/pkg/catalog"
 	"github.com/matrixorigin/matrixone/pkg/common/moerr"
@@ -34,6 +34,7 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/pb/lock"
 	plan2 "github.com/matrixorigin/matrixone/pkg/pb/plan"
 	"github.com/matrixorigin/matrixone/pkg/pb/timestamp"
+	pbtxn "github.com/matrixorigin/matrixone/pkg/pb/txn"
 	"github.com/matrixorigin/matrixone/pkg/sql/colexec/lockop"
 	"github.com/matrixorigin/matrixone/pkg/sql/compile"
 	"github.com/matrixorigin/matrixone/pkg/sql/parsers"
@@ -672,46 +673,33 @@ func cloneSnapshotTxnOperator(ses *Session, bh BackgroundExec) TxnOperator {
 	return ses.proc.GetTxnOperator()
 }
 
-func getBackExecutor(
-	ctx context.Context,
-	ses *Session,
-	opts ...*BackgroundExecOption,
-) (BackgroundExec, func(error) error, error) {
-	return getBackExecutorInternal(ctx, ses, false, opts...)
-}
+var cloneSourceSnapshotHook atomic.Pointer[func(*Session)]
 
-// getBackExecutorWithTxnHandler is used by database clone, which can run
-// immediately after BEGIN before the process transaction operator is refreshed.
-func getBackExecutorWithTxnHandler(
-	ctx context.Context,
-	ses *Session,
-	opts ...*BackgroundExecOption,
-) (BackgroundExec, func(error) error, error) {
-	return getBackExecutorInternal(ctx, ses, true, opts...)
+// SetCloneSourceSnapshotHookForTest coordinates source reads before a clone
+// opens its private executor. Production leaves this process-local hook unset.
+func SetCloneSourceSnapshotHookForTest(hook func(*Session)) func() {
+	var next *func(*Session)
+	if hook != nil {
+		next = &hook
+	}
+	previous := cloneSourceSnapshotHook.Swap(next)
+	return func() { cloneSourceSnapshotHook.Store(previous) }
 }
 
-func getBackExecutorInternal(
+func getBackExecutor(
 	ctx context.Context,
 	ses *Session,
-	useTxnHandler bool,
 	opts ...*BackgroundExecOption,
 ) (BackgroundExec, func(error) error, error) {
-
 	var (
 		err      error
 		bh       BackgroundExec
 		deferred func(error) error
 	)
 
-	var explicitTxn bool
-	if useTxnHandler {
-		// TxnHandler is authoritative for an explicit transaction. The process
-		// operator is not refreshed by the BEGIN statement itself.
-		explicitTxn = ses.GetTxnHandler().OptionBitsIsSet(OPTION_BEGIN)
-	} else {
-		explicitTxn = ses.proc.GetTxnOperator().TxnOptions().ByBegin
-	}
-	if explicitTxn {
+	// The session owns transaction mode. The process operator can be stale
+	// immediately after BEGIN, and ByBegin does not cover autocommit=0.
+	if ses.GetTxnHandler().InMultiStmtTransactionMode() {
 		bh = ses.GetShareTxnBackgroundExec(ctx, false)
 		bh.ClearExecResultSet()
 		return bh, func(err error) error {
@@ -757,19 +745,11 @@ func resolveSnapshot(
 
 var resolveSnapshotForClone = resolveSnapshot
 
-func newMoTimestampHint(snapshotTS int64) *tree.AtTimeStamp {
-	origin := strconv.FormatInt(snapshotTS, 10)
-	return &tree.AtTimeStamp{
-		Type: tree.ATMOTIMESTAMP,
-		Expr: tree.NewNumVal[int64](snapshotTS, origin, false, tree.P_int64),
-	}
-}
-
-func cloneTableRestoreSQL(stmt *tree.CloneTable, snapshotTS int64) string {
+func cloneTableRestoreSQL(stmt *tree.CloneTable, snapshotTS timestamp.Timestamp) string {
 	restoreStmt := *stmt
 	restoreStmt.ToAccountOpt = nil
 	restoreStmt.CopyGrants = false
-	if snapshotTS != 0 {
+	if !snapshotTS.IsEmpty() {
 		restoreStmt.SrcTable.AtTsExpr = newMoTimestampHint(snapshotTS)
 	}
 	return tree.StringWithOpts(
@@ -780,19 +760,40 @@ func cloneTableRestoreSQL(stmt *tree.CloneTable, snapshotTS int64) string {
 	)
 }
 
-// generatedCloneRestoreSnapshotTS returns the timestamp to put in nested clone
-// restore SQL. An explicit transaction must retain the shared transaction view
-// so it can read its own uncommitted source data and metadata. The caller still
-// keeps the generated timestamp for data-branch bookkeeping.
-func generatedCloneRestoreSnapshotTS(ses *Session, snapshotTS int64) int64 {
-	if ses.GetTxnHandler().OptionBitsIsSet(OPTION_BEGIN) {
-		return 0
+// Caller-owned transactions must read their own workspace rather than open a
+// separate historical reader; autocommit carries the complete source fence.
+func generatedCloneRestoreSnapshotTS(ses *Session, readTS timestamp.Timestamp) timestamp.Timestamp {
+	if ses.GetTxnHandler().InMultiStmtTransactionMode() {
+		return timestamp.Timestamp{}
 	}
-	return snapshotTS
+	return readTS
+}
+
+// Read selection is independent of the private RC transaction that owns target
+// writes and lineage admission. DATA BRANCH retains its existing RC owner.
+func cloneUsesCallerSISnapshot(ctx context.Context, ses *Session) bool {
+	dataBranch, _ := ctx.Value(dataBranchCloneLockCtxKey{}).(bool)
+	caller := ses.proc.GetTxnOperator()
+	return !dataBranch && caller != nil && caller.Txn().Isolation == pbtxn.TxnIsolation_SI
+}
+
+func readCloneSourceSnapshot(ctx context.Context, ses *Session, bh BackgroundExec) (timestamp.Timestamp,
```

**File**: `pkg/frontend/clone_database_source.go` (modified, +9/-5)
```diff
@@ -576,6 +576,13 @@ func collectCloneDatabaseSource(
 	// the caller's snapshot still names the subscriber's logical database.
 	snapshot := accounts.snapshot
 	requestSnapshot := snapshot
+	if stmt.AtTsExpr == nil && cloneUsesCallerSISnapshot(ctx, ses) {
+		// Catalog discovery belongs to the caller's SI view even when target
+		// writes are owned by a private RC transaction.
+		reader := ses.GetShareTxnBackgroundExec(ctx, false)
+		defer reader.Close()
+		bh = reader
+	}
 
 	srcDBName := stmt.SrcDatabase.String()
 	subMeta, err := ses.GetTxnCompileCtx().GetSubscriptionMeta(srcDBName, snapshot)
@@ -606,14 +613,11 @@ func collectCloneDatabaseSource(
 		return source, moerr.NewBadDB(ctx, srcDBName)
 	}
 
-	sourceAccountID, sourceTS := accounts.opAccountId, int64(0)
+	sourceAccountID, sourceTS := accounts.opAccountId, snapshotTimestamp(snapshot)
 	if snapshot != nil {
 		if snapshot.Tenant != nil {
 			sourceAccountID = snapshot.Tenant.TenantID
 		}
-		if snapshot.TS != nil {
-			sourceTS = snapshot.TS.PhysicalTime
-		}
 	}
 	source.defaults, err = readDatabaseDefaultsForRestore(ctx, bh, srcDBName, sourceAccountID, sourceTS)
 	if err != nil {
@@ -823,7 +827,7 @@ func getDatabaseRoutineMetadataRows(
 	sourceSnapshot := ""
 	if snapshot != nil {
 		if snapshot.TS != nil {
-			sourceSnapshot = fmt.Sprintf(" {MO_TS = %d}", snapshot.TS.PhysicalTime)
+			sourceSnapshot = moTimestampSQL(*snapshot.TS)
 		}
 		if snapshot.Tenant != nil {
 			queryCtx = defines.AttachAccountId(queryCtx, snapshot.Tenant.TenantID)
```

**File**: `pkg/frontend/clone_database_source_test.go` (modified, +2/-2)
```diff
@@ -78,7 +78,7 @@ func TestCollectCloneDatabaseSourceReusesFKDefinitions(t *testing.T) {
 			bh := &backgroundExecTest{}
 			bh.init()
 			bh.sql2result["SELECT 1 FROM mo_catalog.mo_database"+spec+" WHERE datname = 'source_db' AND account_id = 7 LIMIT 1"] = newMrsForCheckDatabase([][]interface{}{{1}})
-			listSQL := buildTableInfoListSQL(database, "", ts, 7)
+			listSQL := buildTableInfoListSQL(database, "", timestamp.Timestamp{PhysicalTime: ts}, 7)
 			bh.sql2result[listSQL] = newMrsForRestoreStringRows([]string{"name", "type", "kind", "view"}, [][]interface{}{
 				{"child", "BASE TABLE", catalog.SystemOrdinaryRel, ""},
 				{"parent", "BASE TABLE", catalog.SystemOrdinaryRel, ""},
@@ -88,7 +88,7 @@ func TestCollectCloneDatabaseSourceReusesFKDefinitions(t *testing.T) {
 				"child":  "create table source_db.child (id int primary key, parent_id int, foreign key (parent_id) references source_db.parent(id))",
 			} {
 				bh.sql2result["show create table `source_db`.`"+table+"`"+spec] = newMrsForRestoreStringRows([]string{"table", "sql"}, [][]interface{}{{table, ddl}})
-				bh.sql2result[buildTableInfoListSQL(database, table, ts, 7)] = newMrsForRestoreStringRows([]string{"name", "type", "kind", "view"}, [][]interface{}{{table, "BASE TABLE", catalog.SystemOrdinaryRel, ""}})
+				bh.sql2result[buildTableInfoListSQL(database, table, timestamp.Timestamp{PhysicalTime: ts}, 7)] = newMrsForRestoreStringRows([]string{"name", "type", "kind", "view"}, [][]interface{}{{table, "BASE TABLE", catalog.SystemOrdinaryRel, ""}})
 			}
 			bh.sql2result["select db_name, table_name, refer_db_name, refer_table_name from mo_catalog.mo_foreign_keys"+spec+" where db_name = 'source_db'"] = newMrsForRestoreStringRows([]string{"db", "table", "ref_db", "ref_table"}, nil)
 			stmt := &tree.CloneDatabase{SrcDatabase: database, DstDatabase: "target_db"}
```

---

### Incident Patch 3: `9c9b7200` (2026-12-07)
**Commit Message**: fix(plan): restore selective IN backfill on hidden-PK tables (#33932)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Documentation
- [ ] Feature
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Refs #33929 (severity/s-1). Leave the issue open for the TKE and 129
nightly confirmation. Parent/merge comparison on #33866 reproduced the
switch from indexed backfill to a scan.

## What this PR does / why we need it:

On a table without a declared primary key, the planner charged a
noncovering secondary-index lookup for probing the hidden PK across the
table, but priced the competing plain scan as though a selective IN on
an unordered column also pruned almost all physical blocks. For
scattered keys that is not what the scan does.

For a single IN and sufficiently overlapping object ranges, use the
observed row population to price the competing physical work. Do not
extrapolate to unsampled objects or charge deferred output columns on
miss blocks. Share the existing late-materialization type classification
with the scan. Keep the hidden-PK probe and block-grain payload costs
from #33866; no forced index or row cardinality change. Without usable
layout evidence, ke

**File**: `docs/design/20261102-regular-index-backfill.md` (modified, +44/-0)
```diff
@@ -37,4 +37,48 @@ An ordinary backfill without ordered PK block pruning must price PK probing inde
 
 Ordered PKs with pruning retain the per-key estimate. Available statistics describe marginal selectivity and object ranges, so they cannot distinguish a set of adjacent base PKs from a scattered set of the same size. A one-block-per-key estimate can reject a measured clustered lookup even when it reads a single block. Changing that ordered decision requires evidence about the secondary-to-primary key layout. The prefix model, unknown-range comparison, candidate ranking and FORCE behavior retain their own existing estimates.
 
+For hidden-PK backfill with a single IN on an unordered column, few output rows
+do not imply that the ordinary scan can prune most blocks. If statistics
+show nearly complete overlap across sampled objects and broad key ranges
+inside their blocks, use the estimated coverage of the observed rows to
+estimate the competing scan and the block budget for materializing lookup
+payloads. Charge extra scan blocks only for eager columns and the predicate;
+late output columns need not be read on misses. During a stats refresh, sample up
+to four evenly spaced block zone maps per already-loaded object for a leading
+integer index column. Weight the fraction of the object key range covered by
+each sample by its row count. Wide object ranges alone may hide well-clustered
+blocks. This does not change row cardinalities, executable filters, or the
+full-table charge for probing an unordered PK. Keep the original estimate for
+independent filters, ordered columns, missing or unusable layout data (including
+older statistics), and scans with LIMIT or OFFSET that may stop early.
+
+High object overlap does not imply that each bound value is rare. If an
+optional PK filter exceeds its capacity, the original IN on the base table
+still determines all results. For the local, nonunique backfill admitted
+above, the probe need not copy every surviving payload merely to project
+left-hand columns. Preserve the scan predicate and filter producer; compose
+only direct column references, retaining the original plan for forced access
+and computed projections.
+
+For a direct, single-worker optional build, use this execution's encoded IN
+values to check immutable index blocks already in the metadata cache. Count
+only whole visible blocks whose two untruncated key bounds share a requested
+prefix, without double-counting overlapping needles. If that lower bound
+exceeds the existing PK filter limit, skip the index read and publish PASS
+(never DROP). An unflushed insert cannot reduce the sealed lower bound; its
+rows are not counted. Missing metadata, deletes, or exhausting the inspection budget
+cannot establish overflow; run the ordinary build. This is a performance
+decision, not a source of rows. No I/O or per-key cache is added; prepared
+executions make a fresh decision from their own values.
+
+A session's `sql_select_limit` is applied after costing. For a direct
+streaming SELECT with a session cap below the optional filter's capacity,
+let the base predicate run without first building that filter. Do not do this
+for aggregates, sorts, or SQL_CALC_FOUND_ROWS, where an output limit does not
+bound the input work. This favors early matches; it does not make a sparse
+capped scan cheap. An unlimited sparse lookup keeps the indexed path.
+Changing the session cap must not reuse a parameter-specialized pipeline
+compiled with the previous cap; keep the prepared handle and replace the
+affected pipeline on its next execution.
+
 Validation compares ordinary backfill with a pruned base scan in the planner and exercises AUTO, FORCE and IGNORE on flushed narrow and wide tables. It checks the result independently of elapsed time and uses the ordered clustered case as a positive control.
```

**File**: `pkg/frontend/computation_wrapper_test.go` (modified, +90/-0)
```diff
@@ -4527,6 +4527,96 @@ func TestPreparedExecutionBindingKeyPreservesIdentity(t *testing.T) {
 	}
 }
 
+func TestSQLSelectLimitChangeExpiresOnlyStaticPreparedSpecialization(t *testing.T) {
+	ses, prepared, cw, execCtx := newPreparedExecuteEnv(t, 219)
+	t.Cleanup(ses.Close)
+	t.Cleanup(cw.releaseRuntimeCacheRetiredCompiles)
+	ctx := execCtx.reqCtx
+	const variable = plan2.SQLSelectLimitVariable
+	require.NoError(t, ses.SetSessionSysVar(ctx, variable, uint64(3)))
+	preparePlan := prepared.PreparePlan
+	newCompile := func(stmt *PrepareStmt) *compile.Compile {
+		return compile.NewCompile("", "", stmt.Sql, "", "", nil, cw.proc, stmt.PrepareStmt, false, nil, time.Now())
+	}
+	newRuntimePlan := func(sessionLimit bool) *plan.Plan {
+		root := &plan.Node{NodeType: plan.Node_VALUE_SCAN}
+		if !sessionLimit {
+			root.Limit = plan2.MakePlan2Uint64ConstExprWithType(1)
+		}
+		return &plan.Plan{Plan: &plan.Plan_Query{Query: &plan.Query{
+			StmtType: plan.Query_SELECT, ApplySqlSelectLimit: sessionLimit, Steps: []int32{0}, Nodes: []*plan.Node{root},
+		}}}
+	}
+	entries := []struct {
+		stmt                   *PrepareStmt
+		key                    string
+		sessionLimit, physical bool
+		plan                   *plan.Plan
+		compile                *compile.Compile
+	}{
+		{stmt: prepared, key: "static", sessionLimit: true, physical: true},
+		{stmt: &PrepareStmt{Name: "explicit", Sql: "select 1 limit 1"}, key: "explicit", physical: true},
+		{stmt: &PrepareStmt{Name: "logical", Sql: "select 1"}, key: "logical", sessionLimit: true},
+	}
+	metadata := [][]byte{[]byte("cached column payload")}
+	for i := range entries {
+		entry := &entries[i]
+		if entry.stmt != prepared {
+			require.NoError(t, ses.SetPrepareStmt(ctx, entry.stmt.Name, entry.stmt))
+		}
+		entry.plan = newRuntimePlan(entry.sessionLimit)
+		if entry.physical {
+			entry.compile = newCompile(entry.stmt)
+		}
+		require.Nil(t, entry.stmt.installRuntimeSpecializationCache(entry.key, entry.plan, entry.compile, nil, nil, metadata))
+	}
+	board := cw.proc.GetMessageBoard()
+	require.NotNil(t, board)
+	checkCache := func(expired bool, wantLimit uint64) {
+		t.Helper()
+		value, err := ses.GetSessionSysVar(variable)
+		require.NoError(t, err)
+		require.Equal(t, wantLimit, value)
+		for _, entry := range entries {
+			stmt, err := ses.GetPrepareStmt(ctx, entry.stmt.Name)
+			require.NoError(t, err)
+			require.Same(t, entry.stmt, stmt)
+			key := entry.key
+			if expired && stmt == prepared {
+				key = ""
+			}
+			require.Equal(t, key, stmt.runtimeSpecializationKey, entry.key)
+			require.Same(t, entry.plan, stmt.runtimePlan, entry.key)
+			require.Same(t, entry.compile, stmt.runtimeCompile, entry.key)
+			require.Equal(t, metadata, stmt.runtimeColDefData, entry.key)
+			require.False(t, stmt.needsRebuild || stmt.compileNeedsRebuild, entry.key)
+		}
+		require.Same(t, preparePlan, prepared.PreparePlan)
+		require.Same(t, board, cw.proc.GetMessageBoard(), "SET must not release the shared process state")
+	}
+
+	require.NoError(t, ses.SetSessionSysVar(ctx, variable, int64(3)))
+	checkCache(false, 3)
+	require.Error(t, ses.SetSessionSysVar(ctx, variable, 3.5))
+	checkCache(false, 3)
+	require.NoError(t, ses.SetSessionSysVar(ctx, variable, uint64(4)))
+	checkCache(true, 4)
+	require.Empty(t, cw.runtimeCacheRetiredCompiles, "only normal replacement retires the cached compile")
+
+	replacement := newCompile(prepared)
+	newPlan := newRuntimePlan(true)
+	cw.runtimeCacheTarget, cw.runtimeCacheKey, cw.runtimeCachePlan = prepared, "replacement", newPlan
+	require.True(t, cw.completeRuntimeCacheCandidate(replacement, nil))
+	stmt, err := ses.GetPrepareStmt(ctx, prepared.Name)
+	require.NoError(t, err)
+	require.Same(t, prepared, stmt)
+	require.Equal(t, "replacement", stmt.runtimeSpecializationKey)
+	require.Same(t, newPlan, stmt.runtimePlan)
+	require.Same(t, replacement, stmt.runtimeCompile)
+	require.Len(t, cw.runtimeCacheRetiredCompiles, 1)
+	require.Same(t, entries[0].compile, cw.runtimeCacheRetiredCompiles[0].compile)
+}
+
 func TestRuntimeSpecializationReplacementCommitsOnlyAfterCompileSuccess(t *testing.T) {
 	_, prepareStmt, cw, _ := newPreparedExecuteEnvForSQL(t, 208, "select ?")
 	defer prepareStmt.Close()
```

**File**: `pkg/frontend/session.go` (modified, +14/-0)
```diff
@@ -2521,6 +2521,20 @@ func (ses *Session) invalidateForeignKeyDeletePlans() {
 	}
 }
 
+// A parameter-specialized TP pipeline is compiled for its first EXECUTE
+// before the frontend promotes it to a reusable Compile. Its output limit is
+// therefore static. Expire only that cache key; the next EXECUTE replaces the
+// pipeline through its normal owner, without closing the prepared handle.
+func (ses *Session) invalidateStaticSelectLimitSpecializations() {
+	ses.mu.Lock()
+	defer ses.mu.Unlock()
+	for _, stmt := range ses.prepareStmts {
+		if stmt.runtimeCompile != nil && stmt.runtimePlan.GetQuery().GetApplySqlSelectLimit() {
+			stmt.runtimeSpecializationKey = ""
+		}
+	}
+}
+
 // markPreparedPlansForRollupAlgorithmChange marks prepared plan generations
 // stale without closing their handles. The session variable is read while
 // building the physical rollup plan, so EXECUTE must rebuild the plan after
```

**File**: `pkg/frontend/types.go` (modified, +6/-3)
```diff
@@ -2011,8 +2011,9 @@ func (ses *Session) setSessionSysVar(ctx context.Context, name string, val inter
 		name == "fulltext2_search_df_cutoff" || name == "fulltext2_threads_search" || name == "fulltext_bloom_filter_pushdown" ||
 		name == "join_spill_mem" || name == "agg_spill_mem" || name == "sort_spill_mem"
 	foreignKeyChecks := name == "foreign_key_checks"
+	selectLimit := name == plan2.SQLSelectLimitVariable
 	var oldPlanDependency interface{}
-	if planDependencyVariable || foreignKeyChecks {
+	if planDependencyVariable || foreignKeyChecks || selectLimit {
 		oldValue, getErr := ses.GetSessionSysVar(name)
 		if getErr != nil {
 			return getErr
@@ -2083,7 +2084,7 @@ func (ses *Session) setSessionSysVar(ctx context.Context, name string, val inter
 	if err == nil && name == "sql_mode" {
 		ses.updateSqlModeNoAutoValueOnZero(val)
 	}
-	if err == nil && (planDependencyVariable || foreignKeyChecks) {
+	if err == nil && (planDependencyVariable || foreignKeyChecks || selectLimit) {
 		newValue, getErr := ses.GetSessionSysVar(name)
 		if getErr != nil {
 			return getErr
@@ -2093,7 +2094,9 @@ func (ses *Session) setSessionSysVar(ctx context.Context, name string, val inter
 			return getErr
 		}
 		if oldPlanDependency != newValue {
-			if foreignKeyChecks {
+			if selectLimit {
+				ses.invalidateStaticSelectLimitSpecializations()
+			} else if foreignKeyChecks {
 				ses.invalidateForeignKeyDeletePlans()
 			} else {
 				ses.invalidateCachedPlans(true)
```

**File**: `pkg/pb/statsinfo/statsinfo.pb.go` (modified, +98/-65)
```diff
@@ -141,6 +141,9 @@ type ShuffleRange struct {
 	Uniform     float64      `protobuf:"fixed64,13,opt,name=Uniform,proto3" json:"Uniform,omitempty"`
 	Result      []float64    `protobuf:"fixed64,14,rep,packed,name=Result,proto3" json:"Result,omitempty"`
 	SampleRatio float64      `protobuf:"fixed64,15,opt,name=SampleRatio,proto3" json:"SampleRatio,omitempty"`
+	// Row-weighted block/object key span in sampled objects for point-backfill
+	// costing. Zero (also on older producers) supplies no evidence.
+	BlockSpanRatio float64 `protobuf:"fixed64,16,opt,name=BlockSpanRatio,proto3" json:"BlockSpanRatio,omitempty"`
 }
 
 func (m *ShuffleRange) Reset()         { *m = ShuffleRange{} }
@@ -281,6 +284,13 @@ func (m *ShuffleRange) GetSampleRatio() float64 {
 	return 0
 }
 
+func (m *ShuffleRange) GetBlockSpanRatio() float64 {
+	if m != nil {
+		return m.BlockSpanRatio
+	}
+	return 0
+}
+
 // Optional row-distribution statistics collected by manual ANALYZE. Values are
 // byte-ordered prefixes (at most 64 bytes), including repeated and empty values.
 // SampleRows includes NULLs, which are omitted from Values.
@@ -680,75 +690,76 @@ func init() {
 func init() { proto.RegisterFile("statsinfo.proto", fileDescriptor_a3f8e561c9795adb) }
 
 var fileDescriptor_a3f8e561c9795adb = []byte{
-	// 1087 bytes of a gzipped FileDescriptorProto
+	// 1100 bytes of a gzipped FileDescriptorProto
 	0x1f, 0x8b, 0x08, 0x00, 0x00, 0x00, 0x00, 0x00, 0x02, 0xff, 0x94, 0x56, 0xcd, 0x6e, 0x23, 0x45,
 	0x17, 0x4d, 0xbb, 0xdb, 0x8e, 0x7d, 0xfd, 0x93, 0x7c, 0xa5, 0x7c, 0x99, 0x56, 0x84, 0x4c, 0x63,
 	0x60, 0x64, 0x22, 0x26, 0x11, 0x41, 0x42, 0xc3, 0xf0, 0x23, 0x25, 0x36, 0x30, 0x9e, 0x99, 0x64,
 	0x46, 0xe5, 0x90, 0x05, 0xac, 0xca, 0x4e, 0xd9, 0x69, 0xd2, 0xee, 0x6e, 0xfa, 0x27, 0xd8, 0x79,
-	0x0a, 0x16, 0x3c, 0x00, 0x8f, 0xc0, 0x63, 0xcc, 0x72, 0x96, 0xac, 0x00, 0x25, 0x0b, 0xde, 0x81,
-	0x15, 0xba, 0xb7, 0xba, 0x9d, 0xb6, 0xd3, 0x0a, 0xca, 0xca, 0x75, 0x4e, 0x9d, 0x7b, 0xaa, 0xeb,
-	0xd6, 0xad, 0x5b, 0x86, 0xb5, 0x30, 0x12, 0x51, 0x68, 0xbb, 0x23, 0x6f, 0xc7, 0x0f, 0xbc, 0xc8,
-	0x63, 0x95, 0x39, 0xb1, 0xf5, 0x68, 0x6c, 0x47, 0x67, 0xf1, 0x60, 0x67, 0xe8, 0x4d, 0x76, 0xc7,
-	0xde, 0xd8, 0xdb, 0x25, 0xc5, 0x20, 0x1e, 0x11, 0x22, 0x40, 0x23, 0x15, 0xd9, 0xfa, 0x5b, 0x83,
-	0x6a, 0xff, 0x2c, 0x1e, 0x8d, 0x1c, 0xf9, 0x54, 0x0a, 0x9f, 0x6d, 0x83, 0xf1, 0x42, 0x8e, 0x22,
-	0x53, 0xb3, 0xb4, 0x76, 0x75, 0x6f, 0x73, 0xe7, 0x66, 0xa5, 0x8c, 0x8a, 0x93, 0x86, 0x7d, 0x08,
-	0x45, 0x6e, 0x8f, 0xcf, 0x22, 0xb3, 0x70, 0xa7, 0x58, 0x89, 0xd8, 0x3a, 0xe8, 0xcf, 0xe5, 0xcc,
-	0xd4, 0x2d, 0xad, 0xad, 0x71, 0x1c, 0xb2, 0x0d, 0x28, 0x9e, 0x08, 0x27, 0x96, 0xa6, 0x41, 0x9c,
-	0x02, 0x6c, 0x13, 0x4a, 0x4f, 0x25, 0xd9, 0x16, 0x2d, 0xad, 0xad, 0xf3, 0x04, 0xb1, 0x06, 0x14,
-	0xfa, 0x97, 0x66, 0x89, 0xb8, 0x42, 0xff, 0x12, 0xa3, 0x8f, 0x62, 0xc7, 0x09, 0xcd, 0x55, 0xa2,
-	0x14, 0x60, 0x26, 0xac, 0x72, 0x79, 0x21, 0x83, 0x50, 0x9a, 0x65, 0x4b, 0x6b, 0x97, 0x79, 0x0a,
-	0x5b, 0xff, 0x14, 0xa0, 0x96, 0x7c, 0x16, 0x17, 0xee, 0x58, 0xb2, 0xb7, 0xa0, 0xd2, 0x0b, 0xfb,
-	0x51, 0x70, 0x3c, 0xf3, 0x25, 0xed, 0xb7, 0xcc, 0x6f, 0x88, 0x64, 0xb9, 0xc2, 0x7c, 0xb9, 0x6d,
-	0x30, 0x8e, 0x03, 0x29, 0xe9, 0xfb, 0xef, 0x48, 0x0c, 0x6a, 0x70, 0xab, 0x87, 0xb6, 0x9b, 0x6c,
-	0x0b, 0x87, 0xc4, 0x88, 0x29, 0xed, 0x08, 0x19, 0x31, 0x65, 0x0c, 0x8c, 0x43, 0xdb, 0x0d, 0xcd,
-	0x92, 0xa5, 0xb7, 0x6b, 0x9c, 0xc6, 0xc4, 0x89, 0x29, 0xee, 0x48, 0x71, 0x62, 0x4a, 0x1c, 0xf7,
-	0x7e, 0x0a, 0xcd, 0xb2, 0xa5, 0xb7, 0x75, 0x4e, 0xe3, 0x9b, 0xad, 0x57, 0x88, 0x4c, 0xb6, 0xbe,
-	0x09, 0xa5, 0x43, 0x31, 0x7d, 0x21, 0x5d, 0x13, 0x54, 0xe2, 0x14, 0x42, 0xf5, 0xd7, 0x8e, 0x18,
-	0x87, 0x66, 0xd5, 0xd2, 0xdb, 0x65, 0xae, 0x00, 0x26, 0xea, 0xe5, 0x85, 0x0c, 0x1c, 0xe1, 0x9b,
-	0x35, 0xfa, 0xaa, 0x14, 0xe2, 0xcc, 0xb7, 0xae, 0x3d, 0xf2, 0x82, 0x89, 0x59, 0x57, 0x33, 0x09,
-	0xc4, 0x15, 0xb8, 0x0c, 0x63, 0x27, 0x32, 0x1b, 0x96, 0xde, 0xd6, 0x78, 0x82, 0x98, 0x05, 0xd5,
-	0xbe, 0x98, 0xf8, 0x98, 0xd8, 0xc8, 0xf6, 0xcc, 0x35, 0x8a, 0xca, 0x52, 0xad, 0x3f, 0x0b, 0xf0,
-	0xff, 0x83, 0x59, 0xa4, 0x32, 0xdf, 0xb5, 0xc3, 0x28, 0xb0, 0x07, 0x71, 0x64, 0x7b, 0x2e, 0xae,
-	0x76, 0x22, 0x83, 0xd0, 0xf6, 0x5c, 0x3a, 0x83, 0x3a, 0x4f, 0x21, 0xae, 0x86, 0x27, 0xd1, 0x3b,
-	0xa5, 0x53, 0xa8, 0xf3, 0x04, 0x61, 0x44, 0xe7, 0x4c, 0x04, 0xa1, 0x8c, 0xe8, 0x30, 0xea, 0x3c,
-	0x85, 0x6c, 0x1b, 0xd6, 0x3b, 0x9e, 0xe3, 0xe0, 0x8a, 0x6e, 0x6a, 0x6a, 0x90, 0xe4, 0x16, 0xcf,
-	0x5a, 0x50, 0x3b, 0x16, 0x03, 0x47, 0xa6, 0xba, 0x22, 0xe9, 0x16, 0x38, 0xd4, 0x74, 0x3c, 0x27,
-	0x9e, 0xb8, 0x7d, 0xf9, 0xa3, 0x1b, 0x4f, 0xa8, 0xf8, 0xea, 0x7c, 0x81, 0x63, 0x0f, 0xa1, 0xf1,
-	0xca, 0xf3, 0x63, 0x65, 0x4e, 0x27, 0x85, 0xf5, 0x68, 0xf0, 0x25, 0x96, 0x35, 0x01, 0x92, 0x84,
-	0xa8, 0xd3, 0x44, 0x4d, 0x86, 0x41, 0x9f, 0x8e, 0x87, 0x28, 0x92, 0x8a, 0x35, 0x2b, 0x54, 0x92,
-	0x4b, 0x2c, 0x66, 0x85, 0xee, 0x49, 0x68, 0x02, 0x55, 0x49, 0x82, 0x5a, 0xbf, 0x01, 0x54, 0xfa,
-	0x58, 0x93, 0x3d, 0x77, 0xe4, 0xb1, 0xc7, 0x50, 0x3a, 0x3a, 0xbd, 0x38, 0x14, 0xbe,
```

**File**: `pkg/sql/colexec/indexbuild/build.go` (modified, +30/-0)
```diff
@@ -40,6 +40,27 @@ func (indexBuild *IndexBuild) OpType() vm.OpType {
 	return vm.IndexBuild
 }
 
+// SkipHotPrefix arms the current local execution before reader construction.
+// Skipping an optional build must publish PASS, not look like an empty scan.
+func (indexBuild *IndexBuild) SkipHotPrefix() bool {
+	return indexBuild.skipOptionalBuild("IndexBuildHotPrefixSkips")
+}
+
+func (indexBuild *IndexBuild) SkipForSessionLimit() bool {
+	return indexBuild.skipOptionalBuild("IndexBuildSessionLimitSkips")
+}
+
+func (indexBuild *IndexBuild) skipOptionalBuild(stat string) bool {
+	spec := indexBuild.RuntimeFilterSpec
+	if spec == nil || spec.MustApply || spec.UseMembershipFilter {
+		return false
+	}
+	indexBuild.skipStat = stat
+	// Child preparation may fail before Prepare opens the new terminal gate.
+	indexBuild.ctr.runtimeFilterDone = false
+	return true
+}
+
 func (indexBuild *IndexBuild) Prepare(proc *process.Process) (err error) {
 	if indexBuild.OpAnalyzer == nil {
 		indexBuild.OpAnalyzer = process.NewAnalyzer(indexBuild.GetIdx(), indexBuild.IsFirst, indexBuild.IsLast, "index build")
@@ -53,6 +74,9 @@ func (indexBuild *IndexBuild) Prepare(proc *process.Process) (err error) {
 	// idempotent.
 	ctr.runtimeFilterDone = false
 	ctr.runtimeFilterUsable = false
+	if indexBuild.skipStat != "" {
+		return nil
+	}
 	if spec := indexBuild.RuntimeFilterSpec; spec != nil {
 		buildExpr := runtimefilter.BuildKeyExpr(spec)
 		if buildExpr == nil || buildExpr.GetCol() == nil ||
@@ -97,6 +121,12 @@ func (indexBuild *IndexBuild) Call(proc *process.Process) (vm.CallResult, error)
 	for {
 		switch ctr.state {
 		case ReceiveBatch:
+			if indexBuild.skipStat != "" {
+				analyzer.GetOpStats().AddExtraStat(indexBuild.skipStat, 1)
+				ctr.sendRuntimeFilterPass(indexBuild.RuntimeFilterSpec, proc)
+				ctr.state = End
+				continue
+			}
 			if err := ctr.build(indexBuild, proc, analyzer); err != nil {
 				indexBuild.finalizeBuildFailure(proc)
 				return result, err
```

**File**: `pkg/sql/colexec/indexbuild/build_test.go` (modified, +62/-0)
```diff
@@ -562,6 +562,68 @@ func TestIndexBuildResetOnBuildErrorFailsOpen(t *testing.T) {
 	require.Zero(t, proc.Mp().CurrNB())
 }
 
+func TestIndexBuildOptionalSkipSendsPassAndResets(t *testing.T) {
+	proc := indexBuildTestProcess(t)
+	spec := indexBuildRawSpec(109, 16, types.T_int32.ToType())
+	arg := NewArgument()
+	child := &indexBuildErrorOperator{
+		MockOperator: colexec.NewMockOperator(),
+		err:          errors.New("index child was called"),
+	}
+	defer cleanupIndexBuild(t, arg, child.MockOperator, proc)
+	arg.RuntimeFilterSpec = spec
+	arg.AppendChild(child)
+	require.NoError(t, child.Prepare(proc))
+
+	const hotStat, sessionStat = "IndexBuildHotPrefixSkips", "IndexBuildSessionLimitSkips"
+	for _, tc := range []struct {
+		name, stat, otherStat string
+		arm                   func() bool
+	}{
+		{"hot prefix", hotStat, sessionStat, arg.SkipHotPrefix},
+		{"session limit", sessionStat, hotStat, arg.SkipForSessionLimit},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			t.Cleanup(func() {
+				spec.MustApply = false
+				arg.Reset(proc, false, nil)
+				proc.GetMessageBoard().Reset()
+			})
+			spec.MustApply = true
+			require.False(t, tc.arm())
+			spec.MustApply = false
+			require.True(t, tc.arm())
+			prepareIndexBuild(t, arg, proc)
+			result, err := vm.Exec(arg, proc)
+			require.NoError(t, err)
+			require.Equal(t, vm.ExecStop, result.Status)
+			stats := arg.OpAnalyzer.GetOpStats().ExtraStats
+			require.Equal(t, int64(1), stats[tc.stat])
+			require.NotContains(t, stats, tc.otherStat)
+
+			arg.Reset(proc, false, nil)
+			arg.Reset(proc, false, nil)
+			rt := receiveIndexBuildRuntimeFilter(t, proc, spec.Tag)
+			require.Equal(t, int32(message.RuntimeFilter_PASS), rt.Typ)
+			require.Zero(t, rt.Card)
+			require.Empty(t, rt.Data)
+			proc.GetMessageBoard().Reset()
+
+			require.NoError(t, arg.Prepare(proc))
+			_, err = vm.Exec(arg, proc)
+			require.ErrorIs(t, err, child.err, "next execution must run the ordinary build")
+			arg.Reset(proc, true, err)
+			proc.GetMessageBoard().Reset()
+
+			require.True(t, tc.arm())
+			arg.Reset(proc, false, nil)
+			arg.Reset(proc, false, nil)
+			rt = receiveIndexBuildRuntimeFilter(t, proc, spec.Tag)
+			require.Equal(t, int32(message.RuntimeFilter_PASS), rt.Typ, "stop before Prepare must not send DROP")
+		})
+	}
+}
+
 func TestIndexBuildCallErrorUnblocksRuntimeFilterBeforeReset(t *testing.T) {
 	proc := indexBuildTestProcess(t)
 	spec := indexBuildRawSpec(108, 16, types.T_int32.ToType())
```

**File**: `pkg/sql/colexec/indexbuild/types.go` (modified, +5/-1)
```diff
@@ -52,6 +52,7 @@ type container struct {
 type IndexBuild struct {
 	ctr                     container
 	RuntimeFilterSpec       *plan.RuntimeFilterSpec
+	skipStat                string
 	allocationAccount       *mpool.AllocationAccount
 	runtimeFilterAllocation *mpool.AccountBinding
 	vm.OperatorBase
@@ -134,7 +135,9 @@ func (indexBuild *IndexBuild) Reset(proc *process.Process, pipelineFailed bool,
 	runtimeSucceed := indexBuild.ctr.state > HandleRuntimeFilter
 
 	if !indexBuild.ctr.runtimeFilterDone {
-		if !runtimeSucceed && (pipelineFailed || err != nil) {
+		if indexBuild.skipStat != "" {
+			indexBuild.ctr.sendRuntimeFilterPass(indexBuild.RuntimeFilterSpec, proc)
+		} else if !runtimeSucceed && (pipelineFailed || err != nil) {
 			message.FinalizeRuntimeFilterOnBuildError(
 				indexBuild.RuntimeFilterSpec, proc.GetMessageBoard())
 		} else {
@@ -144,6 +147,7 @@ func (indexBuild *IndexBuild) Reset(proc *process.Process, pipelineFailed bool,
 		indexBuild.ctr.runtimeFilterDone =
 			indexBuild.RuntimeFilterSpec != nil
 	}
+	indexBuild.skipStat = ""
 	indexBuild.ctr.state = ReceiveBatch
 	indexBuild.ctr.runtimeFilterUsable = false
 	if indexBuild.ctr.buf != nil {
```

#### Recent Merged Pull Requests:
- **PR #34019** (2026-12-07): [4.2.9-hotfix] Transfer CN object summaries across ALTER (@iamlinjunhong)
- **PR #34018** (2026-12-07): [4.2.9-hotfix] Cancel snapshot writes when a table-tail flush fails (@iamlinjunhong)
- **PR #34014** (2026-12-07): test(proxy): wait for the restarted pipes before Test_transfer checks the close (@zuyu)
- **PR #34012** (2026-12-07): Accept SQL_TSI time-unit aliases (@iamlinjunhong)
- **PR #34009** (2026-12-07): docs: clarify temporary table clone transaction semantics (@iamlinjunhong)
- **PR #34008** (2026-12-07): fix(iceberg): preserve NULLs in partial-column inserts (@iamlinjunhong)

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

## X. logservice): preserve newer snapshot exports during interrupted cleanup

**RULE**:
When implementing operations in `pkg/logservice/service_commands_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b6b7bf7c`: logservice): preserve newer snapshot exports during interrupted cleanup. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/logservice/service_commands_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"os"
func TestHandleStartReplicaRecoversInterruptedExport(t *testing.T) {
	runServiceTest(t, false, false, func(t *testing.T, s *Service) {
		const shardID, replicaID = uint64(1), uint64(1)
		mgr := s.store.snapshotMgr
		fs := mgr.cfg.FS
		nid := nodeID{shardID: shardID, replicaID: replicaID}
		testPrepareSnapshot(t, mgr, nid, 100)
		testPrepareSnapshot(t, mgr, nid, 200)
		testPrepareSnapshot(t, mgr, nid, 300)
		complete := mgr.snapshotPath(nid, 100)
		tombstone := mgr.snapshotPath(nid, 200) + "-1.removing"
		require.NoError(t, fs.Rename(mgr.snapshotPath(nid, 200), tombstone))
		batch := fs.PathJoin(mgr.exportPath(shardID, replicaID), generatingCleanupBatch)
		require.NoError(t, fs.MkdirAll(batch, defaultExportedDirMode))
		abandoned := mgr.snapshotPath(nid, 300)
		require.NoError(t, fs.Rename(abandoned, fs.PathJoin(batch, fs.PathBase(abandoned)+"-1.generating")))
		require.False(t, mgr.NeedsFailedExportCleanup(shardID, replicaID))

		s.handleCommands([]pb.ScheduleCommand{{
			UUID: s.ID(),
			ConfigChange: &pb.ConfigChange{
				ChangeType:     pb.StartReplica,
				Replica:        pb.Replica{UUID: s.ID(), ShardID: shardID, ReplicaID: replicaID},
				InitialMembers: map[uint64]stri
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b6b7bf7c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
