# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: matrixorigin-matrixone-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin-matrixone-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T18:32:51.636Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-matrixorigin-matrixone-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin-matrixone-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T18:32:51.636Z`  
> **Learning ID**: `LEARN-EVO-matrixorigin-matrixone-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin-matrixone-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source**: github ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Source Version**: `914470d7`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T18:32:44.624Z  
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
> **Harvest Timestamp**: 2026-12-01T18:32:44.618Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `matrixorigin/matrixone`
- **Description**: AI-native HTAP database with Git-for-Data and built-in vector search, serving as the data and memory backbone for intelligent agents and applications.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 2069 stars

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
        mapped_table = getattr(table, '__table__', None)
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
- **Issue #33619** (2026-12-01): **fix(ddl): preserve current indexes when adding partitions**
  *Symptoms*: ## What type of PR is this?  - [ ] API-change - [x] BUG - [ ] Improvement - [ ] Documentation - [ ] Feature - [ ] Test and CI - [ ] Code Refactoring  ## Which issue(s) this PR fixes:  Fixes #33393.  ## What this PR does / why we need it:  `ADD PARTITION` used the original CREATE text to build its physical table. An index added or replaced later could be missing, or a different index could occupy the expected slot. Both indexed reads and writes route through those slots. CREATE also groups indexes by type, while ALTER appends them in statement order.  Build the physical child from the live parent in the DDL transaction using the existing LIKE planner. Match the generated hidden tables to the parent order by index name and component role. Both routing paths now validate the requested slot. A previously created partition with a missing or incompatible slot returns a diagnostic identifying the partition. Writes open and cache only the hidden relations their plan needs.  Concurrent index DDL already holds the parent definition lock when it enumerates partitions. ADD PARTITION now participates in that lock, and the transaction reuses cached partition membership only at the snapshot that supplied it. With the lock alone, an index DDL that waited could still omit the partition that just committed.  ### Validation  - Exercised ordinary and UNIQUE indexes across old and new partitions after DROP/ADD, including changing a same-name key prefix. Checked forced reads, UPDATE, DELETE, and d

- **Issue #33618** (2026-12-01): **test(iscp): make drain readiness tests deterministic on 4.2-dev**
  *Symptoms*: ## What type of PR is this?  - [x] Test and CI  ## What does this PR do?  Backport the ISCP drain test changes from #30334 to `4.2-dev`.  The coverage run on #33590 failed in `TestDrainIndexCdcTaskConsumerBoundsPersistentNotReady`. The test used a 30 ms wall-clock readiness deadline and also required at least one drain RPC. The runner had been discovered, but the deadline elapsed before the mock received the first request. The UT producer exited before publishing its profile, which also blocked the coverage merge.  Use `testing/synctest` for the persistent-not-ready, runner discovery, and long-drain tests. Construct their process fixtures before entering the test bubble. Synthetic time advances when the test goroutines block. The existing assertions about drain requests, readiness timeout, the statement deadline, and runner changes no longer depend on the CI runner honoring a 30 ms wall-clock window.  [Failing coverage job](https://github.com/matrixorigin/matrixone/actions/runs/46680668814/job/142761918411?pr=33590)  ## Verification  - Full `pkg/sql/compile` short suite passed with coverage instrumentation (63.1% statement coverage). - All three backported tests and the fresh-runner retry test, repeated 100 times each under the race detector at `GOMAXPROCS=1` and `4`. - Incremental static analysis reported zero issues. 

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

### Incident Patch 1: `cb2309da` (2026-12-01)
**Commit Message**: test: cut repeated work in slow race UT cases (#33596)

## What type of PR is this?

- [x] Test and CI

## Which issue(s) this PR fixes:

Related to #32745 (race UT and flaky-test tracker). Follows #33584.

## What this PR does / why we need it:

Reduce repeated fixture work, data volume, I/O, and fixed waits across
nine race UT cases.

- Share two snapshot/restore rounds between publications of the same
data shape. Keep independent no-publication controls and check every
publication and subscription after each restore, including access denial
after an excluded name is reused.
- Reclaim the obsolete branch-copy and dropped truncate-probe files
together. Keep the real flush, L0 merge, physical reclamation, restart,
and exact post-restart rows.
- Reduce the multi-CN Top and bulk-write fixtures while still exercising
remote Merge Top, the auto-increment cache boundary, workspace object
writes, and ADD/DROP PRIMARY KEY copy.
- Batch LIKE test inserts with bound binary values and reuse exact scan
results across temporal index checks. Keep the NULL and malformed-byte
cases, plan checks, clock transitions, and text/binary prepared
execution.
- Run three independent managed-LSN blackholes 

**File**: `pkg/embed/branch_checkpoint_restart_test.go` (modified, +3/-0)
```diff
@@ -321,6 +321,7 @@ func assertDiskGCReclaimsProbe(
 	db *sql.DB,
 	c Cluster,
 	sc branchRestartScenario,
+	alreadyObservedObjects ...string,
 ) {
 	t.Helper()
 
@@ -360,6 +361,8 @@ func assertDiskGCReclaimsProbe(
 	_, err := db.ExecContext(ctx, fmt.Sprintf("drop table %s", probeTable))
 	require.NoError(t, err)
 
+	objectNames = append(objectNames, alreadyObservedObjects...)
+
 	_, err = db.ExecContext(ctx, "select mo_ctl('dn','globalcheckpoint','')")
 	require.NoError(t, err)
 
```

**File**: `pkg/embed/branch_truncate_test.go` (modified, +25/-29)
```diff
@@ -15,9 +15,11 @@
 package embed
 
 import (
+	"context"
 	"database/sql"
 	"fmt"
 	"os"
+	"path/filepath"
 	"strconv"
 	"strings"
 	"testing"
@@ -689,6 +691,9 @@ func TestDataBranchClearBoundaryAfterGC(t *testing.T) {
 	db.SetMaxOpenConns(1)
 	t.Cleanup(func() { assert.NoError(t, db.Close()) })
 	ctx := t.Context()
+	// Create two materializations with explicit flushes. Table size is not
+	// used as the trigger for either flush or the subsequent forced merge.
+	const baseRows, appendedRows = 64, 8
 	exec := func(stmt string) {
 		t.Helper()
 		_, err = db.ExecContext(ctx, stmt)
@@ -698,7 +703,7 @@ func TestDataBranchClearBoundaryAfterGC(t *testing.T) {
 		"create database bd_boundary_gc",
 		"use bd_boundary_gc",
 		"create table m1(k int primary key, v int)",
-		"insert into m1 select result, result from generate_series(1, 5000) g",
+		fmt.Sprintf("insert into m1 select result, result from generate_series(1, %d) g", baseRows),
 		"data branch create table m2 from m1",
 		"alter table m2 add column extra int default 0, algorithm=copy",
 		"select mo_ctl('dn','flush','bd_boundary_gc.m2')",
@@ -719,34 +724,18 @@ func TestDataBranchClearBoundaryAfterGC(t *testing.T) {
 		return names
 	}()
 	require.NotEmpty(t, initial)
+	for _, name := range initial {
+		_, err := os.Stat(filepath.Join(c.(*cluster).options.dataPath, "s3", name))
+		require.NoError(t, err, "copy materialization object %s must exist before merge", name)
+	}
 	exec("update m2 set v=10000 where k=1")
-	exec("insert into m2 select result, result, 0 from generate_series(5001, 6000) g")
+	exec(fmt.Sprintf("insert into m2 select result, result, 0 from generate_series(%d, %d) g", baseRows+1, baseRows+appendedRows))
 	exec("select mo_ctl('dn','flush','bd_boundary_gc.m2')")
 	exec("select mo_ctl('dn','inspect','merge trigger -t bd_boundary_gc.m2 --kind l0 --l0-oneshot')")
 	const diff = "data branch diff m2 against m1 output count"
 	var count int
 	require.NoError(t, db.QueryRowContext(ctx, diff).Scan(&count))
-	require.Equal(t, 1001, count)
-	deadline := time.Now().Add(90 * time.Second)
-	for {
-		exec("select mo_ctl('dn','globalcheckpoint','')")
-		exec("select mo_ctl('dn','diskcleaner','force_gc')")
-		reclaimed := true
-		for _, name := range initial {
-			_, err := os.Stat(c.(*cluster).options.dataPath + "/s3/" + name)
-			if !os.IsNotExist(err) {
-				reclaimed = false
-			}
-		}
-		if reclaimed {
-			break
-		}
-		require.True(t, time.Now().Before(deadline), "copy materialization objects %v were not reclaimed", initial)
-		time.Sleep(2 * time.Second)
-	}
-	t.Logf("copy materialization objects reclaimed: %v", initial)
-	require.NoError(t, db.QueryRowContext(ctx, diff).Scan(&count))
-	require.Equal(t, 1001, count)
+	require.Equal(t, appendedRows+1, count)
 
 	exec("create table clear_root(k int primary key, v int)")
 	exec("insert into clear_root values (1,10),(2,20),(3,30)")
@@ -771,9 +760,16 @@ func TestDataBranchClearBoundaryAfterGC(t *testing.T) {
 			query("select k,v from bd_boundary_gc.clear_root order by k", 2))
 	}
 	assertTruncateDiff(queryBeforeRestart)
-	assertDiskGCReclaimsProbe(t, ctx, db, c, branchRestartScenario{
+	// The copy's obsolete objects and the truncate probe can be checked in
+	// the same GC cycle. Both sets are recorded while the files exist.
+	gcCtx, cancelGC := context.WithTimeout(ctx, 90*time.Second)
+	defer cancelGC()
+	assertDiskGCReclaimsProbe(t, gcCtx, db, c, branchRestartScenario{
 		database: "bd_boundary_gc", reclaimProbeTable: "truncate_gc_probe",
-	})
+	}, initial...)
+	cancelGC()
+	require.NoError(t, db.QueryRowContext(ctx, diff).Scan(&count))
+	require.Equal(t, appendedRows+1, count)
 	assertTruncateDiff(queryBeforeRestart)
 	require.NoError(t, db.Close())
 	require.NoError(t, c.Stop())
@@ -785,10 +781,10 @@ func TestDataBranchClearBoundaryAfterGC(t *testing.T) {
 	_, query := branchClearSQL(t, restarted)
 	assertTruncateDiff(query)
 	rows := query("data branch diff bd_boundary_gc.m2 against bd_boundary_gc.m1", 5)
-	require.Len(t, rows, 1001)
-	want := make(map[string][]string, 1001)
+	require.Len(t, rows, appendedRows+1)
+	want := make(map[string][]string, appendedRows+1)
 	want["1"] = []string{"m2", "UPDATE", "1", "10000"}
-	for id := 5001; id <= 6000; id++ {
+	for id := baseRows + 1; id <= baseRows+appendedRows; id++ {
 		k := strconv.Itoa(id)
 		want[k] = []string{"m2", "INSERT", k, k}
 	}
@@ -797,7 +793,7 @@ func TestDataBranchClearBoundaryAfterGC(t *testing.T) {
 		delete(want, row[2])
 	}
 	require.Empty(t, want)
-	t.Log("after restart: 1 update, 1000 inserts, 0 deletes")
+	t.Logf("after restart: 1 update, %d inserts, 0 deletes", appendedRows)
 }
 
 func branchClearSQL(t *testing.T, db *sql.DB) (exec func(string), query func(string, int) [][]string) {
```

**File**: `pkg/embed/snapshot_publication_replay_test.go` (modified, +75/-48)
```diff
@@ -421,56 +421,75 @@ func TestSnapshotPublicationSkipsExternalTables(t *testing.T) {
 		owner.SetMaxOpenConns(1)
 		defer owner.Close()
 		defer sub.Close()
-		for _, tc := range []struct {
+		type publicationCase struct {
 			name, selection, want string
-			unservableView        bool
+		}
+		for _, fixture := range []struct {
+			name           string
+			unservableView bool
+			publications   []publicationCase
 		}{
 			{name: "no_publication"},
-			{name: "all_tables", selection: "*", want: "*"},
-			{name: "ordinary", selection: "base_t", want: "base_t"},
-			{name: "external_only", selection: "`ext-t`"},
-			{name: "mixed", selection: "base_t,`ext-t`", want: "base_t"},
+			{name: "external_tables", publications: []publicationCase{
+				{name: "all_tables", selection: "*", want: "*"},
+				{name: "ordinary", selection: "base_t", want: "base_t"},
+				{name: "external_only", selection: "`ext-t`"},
+				{name: "mixed", selection: "base_t,`ext-t`", want: "base_t"},
+			}},
 			{name: "unservable_no_publication", unservableView: true},
-			{name: "unservable_all_tables", selection: "*", want: "*", unservableView: true},
-			{name: "unservable_explicit", selection: "base_t,v_ft", want: "base_t", unservableView: true},
+			{name: "unservable_view", unservableView: true, publications: []publicationCase{
+				{name: "unservable_all_tables", selection: "*", want: "*"},
+				{name: "unservable_explicit", selection: "base_t,v_ft", want: "base_t"},
+			}},
 		} {
-			if !t.Run(tc.name, func(t *testing.T) {
+			if !t.Run(fixture.name, func(t *testing.T) {
 				ctx, cancel := context.WithTimeout(t.Context(), 3*time.Minute)
 				defer cancel()
 				exec := func(query string) {
 					t.Helper()
 					_, err := owner.ExecContext(ctx, query)
 					require.NoError(t, err, query)
 				}
-				const db, pub, snap = "external_pub_db", "external_pub", "external_pub_snapshot"
+				const db, snap = "external_pub_db", "external_pub_snapshot"
+				publicationName := func(tc publicationCase) string { return "external_pub_" + tc.name }
+				aliasName := func(tc publicationCase) string { return "external_pub_subscription_" + tc.name }
 				exec("create database " + db)
 				defer func() {
-					_, err := sub.Exec("drop database if exists external_pub_subscription")
-					require.NoError(t, err)
-					for _, query := range []string{"drop snapshot if exists " + snap, "drop publication if exists " + pub, "drop database if exists " + db} {
-						_, err := owner.Exec(query)
-						require.NoError(t, err, query)
+					cleanupCtx, cancelCleanup := context.WithTimeout(context.Background(), 30*time.Second)
+					defer cancelCleanup()
+					cleanup := func(client *sql.DB, query string) {
+						t.Helper()
+						if _, err := client.ExecContext(cleanupCtx, query); err != nil {
+							t.Errorf("cleanup %s: %v", query, err)
+						}
 					}
+					for _, tc := range fixture.publications {
+						cleanup(sub, "drop database if exists "+aliasName(tc))
+						cleanup(owner, "drop publication if exists "+publicationName(tc))
+					}
+					cleanup(owner, "drop snapshot if exists "+snap)
+					cleanup(owner, "drop database if exists "+db)
 				}()
 				exec("create table " + db + ".base_t(id int primary key, body text)")
 				exec("insert into " + db + ".base_t(id) values(1)")
 				exec("create external table " + db + ".`ext-t`(id int) infile{'filepath'='/unused-publication-test.csv','format'='csv'}")
-				if tc.unservableView {
+				if fixture.unservableView {
 					exec("use " + db)
 					exec("create fulltext index ft_body on " + db + ".base_t(body)")
 					exec("create view " + db + ".v_ft as select id from base_t where match(body) against('hello')")
 				}
-				if tc.selection != "" {
+				for _, tc := range fixture.publications {
 					selection := ""
 					if tc.selection != "*" {
 						selection = " table " + tc.selection
 					}
+					pub := publicationName(tc)
 					exec("create publication " + pub + " database " + db + selection + " account external_pub_sub comment 'external selection'")
-					_, err := sub.ExecContext(ctx, "create database external_pub_subscription from external_pub_owner publication "+pub)
+					_, err := sub.ExecContext(ctx, "create database "+aliasName(tc)+" from external_pub_owner publication "+pub)
 					require.NoError(t, err)
 				}
 				level := "database " + db
-				if tc.unservableView {
+				if fixture.unservableView {
 					exec("drop index ft_body on " + db + ".base_t")
 				}
 				exec("create snapshot " + snap + " for " + level)
@@ -480,43 +499,51 @@ func TestSnapshotPublicationSkipsExternalTables(t *testing.T) {
 					var rows int
 					require.NoError(t, owner.QueryRowContext(ctx, "select count(*) from "+db+".base_t").Scan(&rows))
 					require.Equal(t, 1, rows, "skipping an external table must not roll back the ordinary table restore")
-					require.NoError(t, owner.QueryRowContext(ctx, "select count(*) from mo_catalog.mo_tables where reldatabase='"+db+"' and relname='ext-t'").Scan(&rows))
+					requir
```

**File**: `pkg/logservice/client_test.go` (modified, +26/-21)
```diff
@@ -1152,27 +1152,32 @@ func TestManagedLSNOperationsLeaveIsolatedEstablishedConnection(t *testing.T) {
 				return c.SetRequiredLsn(ctx, 100)
 			}},
 		}
-		for _, operation := range operations {
-			t.Run(operation.name, func(t *testing.T) {
-				address, drop, cleanup := startDroppingResponseProxy(t, cfg.ServiceAddresses[0])
-				defer cleanup()
-				proxyCfg := cfg
-				proxyCfg.ServiceAddresses = []string{address}
-				ctx, cancel := context.WithTimeout(context.Background(), 25*time.Second)
-				defer cancel()
-				client, err := NewClient(ctx, "", proxyCfg)
-				require.NoError(t, err)
-				defer client.Close()
-				_, err = client.GetRequiredLsn(ctx)
-				require.NoError(t, err)
-				drop.Store(true)
-				client.(*managedClient).cfg.ServiceAddresses = cfg.ServiceAddresses
-				start := time.Now()
-				require.NoError(t, operation.call(ctx, client))
-				require.Less(t, time.Since(start), 15*time.Second)
-				require.NoError(t, ctx.Err())
-			})
-		}
+		// The group joins all proxy/client lifetimes before the shared
+		// logservice is closed by RunClientTest.
+		t.Run("operations", func(t *testing.T) {
+			for _, operation := range operations {
+				t.Run(operation.name, func(t *testing.T) {
+					t.Parallel()
+					address, drop, cleanup := startDroppingResponseProxy(t, cfg.ServiceAddresses[0])
+					defer cleanup()
+					proxyCfg := cfg
+					proxyCfg.ServiceAddresses = []string{address}
+					ctx, cancel := context.WithTimeout(context.Background(), 25*time.Second)
+					defer cancel()
+					client, err := NewClient(ctx, "", proxyCfg)
+					require.NoError(t, err)
+					defer client.Close()
+					_, err = client.GetRequiredLsn(ctx)
+					require.NoError(t, err)
+					drop.Store(true)
+					client.(*managedClient).cfg.ServiceAddresses = cfg.ServiceAddresses
+					start := time.Now()
+					require.NoError(t, operation.call(ctx, client))
+					require.Less(t, time.Since(start), 15*time.Second)
+					require.NoError(t, ctx.Err())
+				})
+			}
+		})
 	})
 }
 
```

**File**: `pkg/tests/dml/dml_test.go` (modified, +7/-2)
```diff
@@ -97,7 +97,12 @@ func TestForcedMultiCNDeleteAndInsertIgnore(t *testing.T) {
 		execSQLDB(t, ctx, db, "insert into forced_src values (31),(31),(31),(31)")
 		execSQLDB(t, ctx, db, "create table forced_dst (b bit(4))")
 		execSQLDB(t, ctx, db, "create table forced_top_src (id bigint, k bigint, payload varchar(64))")
-		execSQLDB(t, ctx, db, "insert into forced_top_src select result, 99999-result, repeat('x',64) from generate_series(0,99999) g")
+		// Keep four source blocks so the remote gather still has real input
+		// on both workers.
+		const topSourceRows = 32 * 1024
+		execSQLDB(t, ctx, db, fmt.Sprintf(
+			"insert into forced_top_src select result, %d-result, repeat('x',64) from generate_series(0,%d) g",
+			topSourceRows-1, topSourceRows-1))
 
 		// Force only the operations under test. Applying this process-wide test
 		// hook to fixture DDL would exercise an unrelated execution path and can
@@ -124,7 +129,7 @@ func TestForcedMultiCNDeleteAndInsertIgnore(t *testing.T) {
 				var payload string
 				require.NoError(t, rows.Scan(&id, &key, &payload))
 				require.Equal(t, int64(count), key)
-				require.Equal(t, int64(99999-count), id)
+				require.Equal(t, int64(topSourceRows-1-count), id)
 				require.Equal(t, strings.Repeat("x", 64), payload)
 				count++
 			}
```

**File**: `pkg/tests/issues/bigdata_bulk_write_test.go` (modified, +3/-3)
```diff
@@ -74,11 +74,11 @@ func TestBigDataBulkWriteAndPrimaryKeyCopyPreserveRows(t *testing.T) {
 			inline_value varchar(23), area_value varchar(24),
 			inline_vector vecf32(4), area_vector vecf64(3))`)
 
-		// 32768 rows cross the default 10000-ID cache boundary with real
-		// consumed rows. CN1 has no table cache from CREATE and must resolve
+		// Cross the default 10000-ID cache boundary and two 8192-row blocks
+		// with real consumed rows. CN1 has no table cache from CREATE and must resolve
 		// hidden fake-PK ownership through the committed catalog before inserting.
 		// The fixture reuses the existing cluster and has no time-based oracle.
-		const rows = 32768
+		const rows = 2*8192 + 1
 		const idSum = uint64(rows * (rows + 1) / 2)
 		verify := func(t *testing.T, reader *sql.DB, extraRows int) {
 			t.Helper()
```

**File**: `pkg/tests/sqlintegration/like_prefix_index_test.go` (modified, +6/-3)
```diff
@@ -51,10 +51,13 @@ func TestLikePrefixIndex(t *testing.T) {
 		// case-insensitive collation keeps the folding LIKE predicate (issue
 		// #31175, covered by TestLikePrefixCaseInsensitiveKeepsFoldedPredicate).
 		exec("create table t(id int primary key, name varchar(40) collate utf8mb4_bin, payload varchar(80), key ix(name),key ix_multi(name,payload))")
-		for i, value := range []any{"abc", "abcd", "abc_def", "abc%def", "abd", "ab", "", "中文", "中文尾", "ab\x00c", nil, "\x7f", "\x7fa", "\x80", "\xc2\x80"} {
-			_, err := conn.ExecContext(ctx, "insert into t values(?,?,?)", i, value, "payload")
-			require.NoError(t, err)
+		names := []any{"abc", "abcd", "abc_def", "abc%def", "abd", "ab", "", "中文", "中文尾", "ab\x00c", nil, "\x7f", "\x7fa", "\x80", "\xc2\x80"}
+		args := make([]any, 0, 3*len(names))
+		for i, name := range names {
+			args = append(args, i, name, "payload")
 		}
+		_, err = conn.ExecContext(ctx, "insert into t values "+strings.Repeat("(?,?,?),", len(names)-1)+"(?,?,?)", args...)
+		require.NoError(t, err)
 		explain := func(query string) string {
 			t.Helper()
 			rows, err := conn.QueryContext(ctx, "explain "+query)
```

**File**: `pkg/tests/sqlintegration/temporal_explain_index_test.go` (modified, +18/-4)
```diff
@@ -260,9 +260,23 @@ func TestTemporalExplainIndexParity(t *testing.T) {
 		// The same dynamic SQL must remain eligible for a fresh cost decision
 		// after a previously selective index choice becomes dense, and back.
 		denseClock := time.Date(2019, time.January, 1, 0, 0, 0, 0, time.UTC).Unix()
+		// Only the clock varies. The base table and the unrelated DDL leave
+		// the exact reference rows unchanged across execution protocols.
+		var denseExpected map[int64]string
+		expectedAt := func(clock int64) map[int64]string {
+			t.Helper()
+			if clock == sparseClock {
+				return expected
+			}
+			if denseExpected == nil {
+				denseExpected = ids("select id,d from events ignore index(idx_d) where d > now(6)")
+				require.Len(t, denseExpected, 100001)
+			}
+			return denseExpected
+		}
 		for _, clock := range []int64{sparseClock, denseClock, sparseClock} {
 			exec(fmt.Sprintf("set timestamp=%d", clock))
-			want := ids("select id,d from events ignore index(idx_d) where d > now(6)")
+			want := expectedAt(clock)
 			require.Equal(t, want, ids(query))
 			require.Equal(t, want, ids(query))
 			path := explain("explain ", query)
@@ -279,19 +293,19 @@ func TestTemporalExplainIndexParity(t *testing.T) {
 		// of the selective-to-dense transition.
 		exec(fmt.Sprintf("set timestamp=%d", sparseClock))
 		exec("prepare temporal_prepared from 'select id,d from events where d > now(6)'")
-		require.Equal(t, ids("select id,d from events ignore index(idx_d) where d > now(6)"), ids("execute temporal_prepared"))
+		require.Equal(t, expected, ids("execute temporal_prepared"))
 		binaryPrepared, err := conn.PrepareContext(ctx, "select id,d from events where d > now(6) and id >= ?")
 		require.NoError(t, err)
 		defer binaryPrepared.Close()
 		binaryIDs := func() map[int64]string {
 			t.Helper()
 			return readIDs(t, func() (*sql.Rows, error) { return binaryPrepared.QueryContext(ctx, int64(0)) })
 		}
-		require.Equal(t, ids("select id,d from events ignore index(idx_d) where d > now(6)"), binaryIDs())
+		require.Equal(t, expected, binaryIDs())
 		exec("create table unrelated_ddl(id int)")
 		for _, clock := range []int64{sparseClock, denseClock, sparseClock} {
 			exec(fmt.Sprintf("set timestamp=%d", clock))
-			want := ids("select id,d from events ignore index(idx_d) where d > now(6)")
+			want := expectedAt(clock)
 			require.Equal(t, want, ids("execute temporal_prepared"))
 			require.Equal(t, want, ids("execute temporal_prepared"))
 			require.Equal(t, want, binaryIDs(), "binary prepared execution must retain clock and schema behavior")
```

---

### Incident Patch 2: `6674873f` (2026-12-01)
**Commit Message**: test(embed): eliminate redundant branch clear race work (#33581)

## What type of PR is this?

- [x] Improvement
- [x] Test and CI
- [x] Code Refactoring

## Which issue(s) this PR fixes:

Related to #32745 (embedded fixture and suite timeout tracking) and
#32003 (the branch-clear regression). This reduces test load. The timing
comparison does not establish that a specific flake is fixed.

## What this PR does / why we need it:

`TestDataBranchAfterTableClear` took 178–291 seconds in four successful
main-target Ubuntu/x86 race UT jobs. Two embedded subtests replayed the
complete distributed SQL fixtures and accounted for 76–136 seconds of
that time. This PR removes those replays and their private SQL/result
parser. The distributed files and golden results remain byte-for-byte
unchanged. BVT group 1 executed both in [a sampled
run](https://github.com/matrixorigin/matrixone/actions/runs/46577471337/job/142407335565)
with 422 passing statements and zero skips.

The embedded race test retains the original merge/clear/PICK regression
and the source/destination and physical lineage checks. It checks
explicit-transaction TRUNCATE rejection, unchanged table identity after
rollback, and pro

**File**: `pkg/embed/branch_truncate_test.go` (modified, +63/-122)
```diff
@@ -15,7 +15,6 @@
 package embed
 
 import (
-	"bufio"
 	"database/sql"
 	"fmt"
 	"os"
@@ -25,6 +24,7 @@ import (
 	"time"
 
 	_ "github.com/go-sql-driver/mysql"
+	"github.com/matrixorigin/matrixone/pkg/objectio"
 	"github.com/matrixorigin/matrixone/pkg/pb/metadata"
 	"github.com/stretchr/testify/assert"
 	"github.com/stretchr/testify/require"
@@ -50,6 +50,8 @@ func TestDataBranchAfterTableClear(t *testing.T) {
 	t.Cleanup(func() { assert.NoError(t, db.Close()) })
 	db.SetMaxOpenConns(1)
 
+	// The full statement matrices in merge_issue_32003.sql and
+	// branch_rebuild_lifecycle.sql run in distributed BVT.
 	for i, tc := range []struct {
 		name    string
 		clear   string
@@ -75,6 +77,18 @@ func TestDataBranchAfterTableClear(t *testing.T) {
 			exec("insert into m1 values (1,'a'),(2,'b')")
 			exec("data branch create table m2 from m1")
 			before := query(idsSQL, 2)
+			checkTruncateLifecycle := tc.name == "fresh_src_truncate"
+			if checkTruncateLifecycle {
+				tx, err := db.BeginTx(t.Context(), nil)
+				require.NoError(t, err)
+				defer tx.Rollback()
+				_, err = tx.ExecContext(t.Context(), tc.clear)
+				require.ErrorContains(t, err, "TRUNCATE on a data-branch lineage is not supported inside an explicit transaction")
+				require.NoError(t, tx.Rollback())
+				require.Equal(t, before, query(idsSQL, 2))
+				require.Equal(t, [][]string{{"table"}}, query(
+					"select level from mo_catalog.mo_branch_metadata where table_id="+before[1][1]+" and not table_deleted", 1))
+			}
 			if tc.merged {
 				exec("insert into m2 values (3,'new')")
 				exec("update m2 set v='mod' where k=1")
@@ -133,7 +147,15 @@ func TestDataBranchAfterTableClear(t *testing.T) {
 			default:
 				assert.ElementsMatch(t, [][]string{{"m1", "DELETE", "1", "a"}, {"m1", "DELETE", "2", "b"}}, diff)
 			}
-			exec("data branch delete table m2")
+			if checkTruncateLifecycle {
+				snapshots := fmt.Sprintf("select count(*) from mo_catalog.mo_snapshots where kind = 'branch' and sname in ('__mo_branch_%s','__mo_branch_%s')",
+					before[1][1], after[1][1])
+				require.Equal(t, [][]string{{"2"}}, query(snapshots, 1))
+				exec("data branch delete table m2")
+				require.Equal(t, [][]string{{"0"}}, query(snapshots, 1))
+			} else {
+				exec("data branch delete table m2")
+			}
 			exec("drop database " + dbName)
 		})
 	}
@@ -286,48 +308,46 @@ func TestDataBranchAfterTableClear(t *testing.T) {
 		exec("use branch_clear_inherited_update")
 		exec("create table ancestor (k int primary key, v varchar(10))")
 		exec("data branch create table src from ancestor")
-		exec("insert into src values (4,'old')")
-		exec("insert into ancestor values (4,'inherited')")
+		exec("insert into src values (4,'old'),(5,'old')")
+		exec("insert into ancestor values (4,'inherited'),(5,'inherited')")
 
-		cases := []struct {
-			dst      string
-			strategy string
-			modified bool
-			wantErr  bool
-			want     string
-		}{
-			{"inherited_fail", "fail", false, false, "new"},
-			{"inherited_skip", "skip", false, false, "new"},
-			{"inherited_accept", "accept", false, false, "new"},
-			{"modified_fail", "fail", true, true, "local"},
-			{"modified_skip", "skip", true, false, "local"},
-			{"modified_accept", "accept", true, false, "new"},
-		}
-		for _, tc := range cases {
-			exec("data branch create table " + tc.dst + " from ancestor")
-			if tc.modified {
-				exec("update " + tc.dst + " set v='local' where k=4")
-			}
+		strategies := []string{"fail", "skip", "accept"}
+		for _, strategy := range strategies {
+			dst := "dst_" + strategy
+			exec("data branch create table " + dst + " from ancestor")
+			exec("update " + dst + " set v='local' where k=5")
 		}
 		exec("create snapshot clear_inherited_update_lo for account sys")
 		t.Cleanup(func() { _, _ = db.Exec("drop snapshot clear_inherited_update_lo") })
 		exec("truncate table src")
-		exec("insert into src values (4,'new')")
+		exec("insert into src values (4,'new'),(5,'new')")
 		exec("create snapshot clear_inherited_update_hi for account sys")
 		t.Cleanup(func() { _, _ = db.Exec("drop snapshot clear_inherited_update_hi") })
 
-		for _, tc := range cases {
-			t.Run(tc.dst, func(t *testing.T) {
-				_, query := branchClearSQL(t, db)
-				pick := "data branch pick src into " + tc.dst +
-					" between snapshot clear_inherited_update_lo and clear_inherited_update_hi keys(4) when conflict " + tc.strategy
-				_, err := db.ExecContext(t.Context(), pick)
-				if tc.wantErr {
-					require.ErrorContains(t, err, "conflict: src INSERT and "+tc.dst+" INSERT on pk(4) with different values")
+		for _, strategy := range strategies {
+			t.Run(strategy, func(t *testing.T) {
+				exec, query := branchClearSQL(t, db)
+				dst := "dst_" + strategy
+				pick := "data branch pick src into " + dst +
+					" between snapshot clear_inherited_update_lo and clear_inherited_update_hi"
+				rows := "select * from " + dst + " order by k"
+
+				// Use separate statements so a rejected conflict cannot undo the
+				// suc
```

---

### Incident Patch 3: `15fb4995` (2026-12-01)
**Commit Message**: test: reduce publication and snapshot race fixture work (#33584)

## What type of PR is this?

- [x] Improvement
- [x] Test and CI
- [x] Code Refactoring

## Which issue(s) this PR fixes:

Related to #32745 (embedded fixture and UT timeout tracking). Follow-up
to #33581. This reduces fixture work and makes no claim that a specific
flake is fixed.

## What this PR does / why we need it:

Main-target Ubuntu race runs spend substantial time booting temporary
clusters and rebuilding publication and account catalogs. The suite can
exercise the same lock, restore and authorization outcomes with less
setup:

- Run the two publication lock scopes in one two-CN fixture. Seed five
ordered accounts before the covering-range phase, remove its restored
publications, then reuse the accounts for explicit-target locking.
Cluster starts fall from 2 to 1 and account creations from 13 to 8. The
four-row lock budget, hold/wait ordering, exact grants, retry error, and
unrelated account inside the requested key span are still asserted.
- Combine apostrophe, backslash and quoted database/publication
identifiers in one round-trip replay scenario. Keep two restore attempts
and exact comment/metadata assert

**File**: `pkg/embed/publication_account_lock_test.go` (modified, +37/-22)
```diff
@@ -61,35 +61,48 @@ func startPublicationAccountLockCluster(t *testing.T, lockBudget toml.ByteSize)
 	return c
 }
 
-func TestCreatePublicationExplicitTargetLockScope(t *testing.T) {
+func TestPublicationAccountLockScopes(t *testing.T) {
 	// Keep the budget small while testing more targets than one lock batch.
 	const lockBudget = 4
 	c := startPublicationAccountLockCluster(t, lockBudget)
+	setup := newPublicationAccountSQL(t, c)
+	defer setup.stopStatements()
+	for _, name := range []string{"range_a", "range_b", "range_c", "range_d", "range_e"} {
+		setup.createAccount(name)
+	}
+
+	// ACCOUNT ALL must see exactly the five subscriber accounts. Run it
+	// before adding the extra accounts for the explicit-target cases.
+	if !t.Run("covering_range", func(t *testing.T) {
+		testPublicationAccountCoveringRange(t, c)
+	}) {
+		return
+	}
+	t.Run("explicit_targets", func(t *testing.T) {
+		testCreatePublicationExplicitTargetLockScope(t, c)
+	})
+}
+
+func testCreatePublicationExplicitTargetLockScope(t *testing.T, c Cluster) {
 	fixture := newPublicationAccountSQL(t, c)
 	defer fixture.stopStatements()
 	fixture.exec(fixture.left, "create database pub_lock_src")
-	fixture.createAccount("pub_lock_first")
 	// The unrelated account falls inside the span of the wide list, so a
 	// covering range and a full table lock both fail the DROP oracle.
-	fixture.createAccount("pub_lock_unrelated_wide")
-	targets := []string{"pub_lock_first"}
-	for i := 1; i <= lockBudget; i++ {
-		name := fmt.Sprintf("pub_lock_target_%02d", i)
-		fixture.createAccount(name)
-		targets = append(targets, name)
-	}
+	targets := []string{"range_a", "range_c", "range_d", "range_e", "pub_lock_last"}
+	fixture.createAccount("pub_lock_last")
 	fixture.createAccount("pub_lock_unrelated_single")
 	accountID := func(name string) int {
 		return fixture.number(fixture.left, "select account_id from mo_catalog.mo_account where account_name=?", name)
 	}
-	unrelatedID := accountID("pub_lock_unrelated_wide")
+	unrelatedID := accountID("range_b")
 	require.Less(t, accountID(targets[0]), unrelatedID)
 	require.Less(t, unrelatedID, accountID(targets[1]))
 
 	t.Run("existing publication during recipient drop", func(t *testing.T) {
 		f := newPublicationAccountSQL(t, c)
 		defer f.stopStatements()
-		f.exec(f.left, "create publication pub_lock_existing database pub_lock_src account pub_lock_first")
+		f.exec(f.left, "create publication pub_lock_existing database pub_lock_src account range_a")
 		f.createAccount("pub_lock_unused")
 		id := f.number(f.left, "select account_id from mo_catalog.mo_account where account_name='pub_lock_unused'")
 		gate, err := f.left.BeginTx(f.ctx, nil)
@@ -112,18 +125,18 @@ func TestCreatePublicationExplicitTargetLockScope(t *testing.T) {
 		require.False(t, waited, "an existing publication must return before the recipient DROP is unblocked")
 		require.NoError(t, gate.Rollback())
 		require.NoError(t, <-drop)
-		require.Equal(t, 1, f.number(f.left, "select count(*) from mo_catalog.mo_subs where pub_name='pub_lock_existing' and sub_account_name='pub_lock_first' and status=0"))
+		require.Equal(t, 1, f.number(f.left, "select count(*) from mo_catalog.mo_subs where pub_name='pub_lock_existing' and sub_account_name='range_a' and status=0"))
 		require.Zero(t, f.number(f.left, "select count(*) from mo_catalog.mo_subs where pub_name='pub_lock_existing' and sub_account_id=?", id))
 	})
 
 	t.Run("publication dropped before source table becomes valid", func(t *testing.T) {
 		f := newPublicationAccountSQL(t, c)
 		defer f.stopStatements()
-		const create = "create publication if not exists pub_recheck database pub_new_src table t account pub_lock_target_01"
+		const create = "create publication if not exists pub_recheck database pub_new_src table t account range_c"
 		const publications = "select count(*) from mo_catalog.mo_pubs where account_id=0 and pub_name='pub_recheck'"
 		const grants = "select count(*) from mo_catalog.mo_subs where pub_account_id=0 and pub_name='pub_recheck'"
 		f.exec(f.left, "create database pub_new_src")
-		f.exec(f.left, "create publication pub_recheck database pub_lock_src account pub_lock_first")
+		f.exec(f.left, "create publication pub_recheck database pub_lock_src account range_a")
 
 		// Pause after the shared source lock is granted. An exclusive lock as a
 		// barrier would itself force this statement to retry before validation.
@@ -169,7 +182,7 @@ func TestCreatePublicationExplicitTargetLockScope(t *testing.T) {
 		f.exec(f.right, create)
 		require.Equal(t, 1, f.number(f.left, publications+" and database_name='pub_new_src' and table_list='t'"))
 		require.Equal(t, 1, f.number(f.left, grants))
-		require.Equal(t, 1, f.number(f.left, grants+" and sub_account_name='pub_lock_target_01' and status=0"))
+		require.Equal(t, 1, f.number(f.left, grants+" and sub_account_name='range_c' and status=0"))
 	})
 
 	for _, tc := range []struct {
@@ -178,7 +191,7 @@ func TestCreatePublicationExplicitTargetLockScope(t 
```

**File**: `pkg/embed/snapshot_publication_replay_test.go` (modified, +85/-86)
```diff
@@ -51,10 +51,8 @@ func TestSnapshotDatabasePublicationReplayBoundaries(t *testing.T) {
 			viewScope, incompleteViewScope              bool
 			caseSensitive, caseCollision                bool
 		}{
-			{name: "quoted_comment", comment: "owner's copy"},
-			{name: "backslash_comment", comment: `owner's C:\new\table\`},
+			{name: "quoted_database_publication_and_comment", comment: `owner's C:\new\table\`, database: "review-db", publication: "review-pub"},
 			{name: "external_fk", comment: "live publication", externalFK: true},
-			{name: "quoted_database_and_publication", database: "review-db", publication: "review-pub"},
 			{name: "quoted_identifiers", database: "review-db", publication: "review-pub", table: "review-items", explicitTables: true},
 			{name: "empty_accounts", comment: "owner's empty authorization", emptyAccounts: true},
 			{name: "empty_quoted_tables", database: "review-empty-db", publication: "review-empty-pub", table: "review-items", explicitTables: true, emptyAccounts: true},
@@ -293,98 +291,99 @@ func TestSnapshotEmptyPublicationTablesRestore(t *testing.T) {
 		defer admin.Close()
 		ctx, cancel := context.WithTimeout(t.Context(), 2*time.Minute)
 		defer cancel()
-		exec := func(query string) {
+		exec := func(t *testing.T, query string) {
 			t.Helper()
 			_, err := admin.ExecContext(ctx, query)
 			require.NoError(t, err, query)
 		}
-		exec("create account empty_tables_sub admin_name 'admin' identified by '111'")
-		cancel()
-		defer func() { _, err := admin.Exec("drop account empty_tables_sub"); require.NoError(t, err) }()
+		cleanup := func(conn *sql.DB, query string, timeout time.Duration) {
+			t.Helper()
+			ctx, cancel := context.WithTimeout(context.Background(), timeout)
+			defer cancel()
+			if _, err := conn.ExecContext(ctx, query); err != nil {
+				t.Errorf("cleanup %q: %v", query, err)
+			}
+		}
+		exec(t, "create account empty_tables_sub admin_name 'admin' identified by '111'")
+		// Tenant teardown must drain the whole tenant catalog.
+		defer cleanup(admin, "drop account empty_tables_sub", 2*time.Minute)
 		cn, err := c.GetCNService(0)
 		require.NoError(t, err)
 		sub, err := sql.Open("mysql", fmt.Sprintf("empty_tables_sub#admin:111@tcp(127.0.0.1:%d)/", cn.GetServiceConfig().CN.Frontend.Port))
 		require.NoError(t, err)
 		defer sub.Close()
-		for _, accounts := range []string{"all", "named", "empty"} {
-			if !t.Run(accounts, func(t *testing.T) {
-				ctx, cancel := context.WithTimeout(t.Context(), 2*time.Minute)
-				defer cancel()
-				exec := func(query string) {
-					t.Helper()
-					_, err := admin.ExecContext(ctx, query)
-					require.NoError(t, err, query)
-				}
-				db := sqlquote.Ident("empty-tables-" + accounts)
-				const pub, snap = "`empty-tables-pub`", "empty_tables_snapshot"
-				exec("create database " + db)
-				defer func() {
-					_, err := sub.Exec("drop database if exists empty_tables_subscription")
-					require.NoError(t, err)
-					for _, query := range []string{"drop snapshot if exists " + snap, "drop publication if exists " + pub, "drop database " + db} {
-						_, err := admin.Exec(query)
-						require.NoError(t, err, query)
-					}
-				}()
-				exec("create table " + db + ".`private-t`(id int primary key)")
-				exec("insert into " + db + ".`private-t` values(1)")
-				exec("create table " + db + ".`published-t`(id int primary key)")
-				grant := "empty_tables_sub"
-				if accounts == "all" {
-					grant = "all"
-				}
-				exec("create publication " + pub + " database " + db + " table `published-t` account " + grant + " comment 'owner''s zero tables'")
-				_, err := sub.ExecContext(ctx, "create database empty_tables_subscription from sys publication "+pub)
-				require.NoError(t, err)
-				exec("drop table " + db + ".`published-t`")
-				if accounts == "empty" {
-					exec("alter publication " + pub + " account drop empty_tables_sub")
-				}
-				assertSelection := func() {
-					t.Helper()
-					var all bool
-					var tables, grants, comment string
-					require.NoError(t, admin.QueryRowContext(ctx, "select all_table,table_list,account_list,comment from mo_catalog.mo_pubs where pub_name='empty-tables-pub'").Scan(&all, &tables, &grants, &comment))
-					require.False(t, all)
-					require.Empty(t, tables)
-					wantGrant := grant
-					if accounts == "empty" {
-						wantGrant = ""
-					}
-					require.Equal(t, wantGrant, grants)
-					require.Equal(t, "owner's zero tables", comment)
-				}
-				assertSelection()
-				exec("create snapshot " + snap + " for database " + db)
-				exec("insert into " + db + ".`private-t` values(2)")
-				for range 2 {
-					exec("restore database " + db + "{snapshot='" + snap + "'}")
-					var rows int
-					require.NoError(t, admin.QueryRowContext(ctx, "select count(*) from "+db+".`private-t`").Scan(&rows))
-					require.Equal(t, 1, rows)
-					assertSelection()
-					var pubTables string
-					require.NoError(t, admin.QueryRowContext(ctx, "select pub_tables from mo_catalog.mo_subs where pub_n
```

**File**: `pkg/tests/sqlintegration/database_defaults_recovery_test.go` (modified, +5/-4)
```diff
@@ -40,8 +40,7 @@ func TestDatabaseDefaultsFailureAndRecovery(t *testing.T) {
 		require.NoError(t, err)
 		defer db.Close()
 		const schema = "c03_recovery"
-		defer cleanupSQLIntegration(t, cn, "drop snapshot if exists c03_recovery_snapshot", "drop pitr if exists c03_recovery_pitr", "drop database if exists "+schema,
-			"drop account if exists c03_restore_source", "drop account if exists c03_restore_target")
+		defer cleanupSQLIntegration(t, cn, "drop snapshot if exists c03_recovery_snapshot", "drop pitr if exists c03_recovery_pitr", "drop database if exists "+schema)
 		exec := func(t *testing.T, ctx context.Context, connection *sql.DB, statement string) {
 			t.Helper()
 			_, err := connection.ExecContext(ctx, statement)
@@ -173,6 +172,9 @@ func TestDatabaseDefaultsFailureAndRecovery(t *testing.T) {
 		if !t.Run("cross account identity and revision remapping", func(t *testing.T) {
 			ctx, cancel := context.WithTimeout(t.Context(), 180*time.Second)
 			defer cancel()
+			// After the tenant connections close, drop both catalogs before the
+			// unrelated system-database cluster restore snapshots them.
+			defer cleanupSQLIntegration(t, cn, "drop account if exists c03_restore_source", "drop account if exists c03_restore_target")
 			exec(t, ctx, db, "create account c03_restore_source admin_name 'root' identified by '111'")
 			exec(t, ctx, db, "create account c03_restore_target admin_name 'root' identified by '111'")
 			open := func(name string) *sql.DB {
@@ -204,8 +206,7 @@ func TestDatabaseDefaultsFailureAndRecovery(t *testing.T) {
 			return // Later scenarios depend on this state; quarantine the failed fixture.
 		}
 
-		// Destructive cluster restore runs last; the existing fixture owns every
-		// account and database and closes earlier tenant connections beforehand.
+		// Destructive cluster restore runs last, after cross-account cleanup.
 		if !t.Run("cluster snapshot TS restores source defaults", func(t *testing.T) {
 			ctx, cancel := context.WithTimeout(t.Context(), 180*time.Second)
 			defer cancel()
```

#### Recent Merged Pull Requests:
- **PR #33619** (2026-12-01): fix(ddl): preserve current indexes when adding partitions (@XuPeng-SH)
- **PR #33618** (2026-12-01): test(iscp): make drain readiness tests deterministic on 4.2-dev (@XuPeng-SH)
- **PR #33616** (2026-12-01): fix(ddl): preserve referenced DECIMAL keys during COPY ALTER (@XuPeng-SH)
- **PR #33613** (2026-12-01): fix: expand filtered IVFFlat PRE searches on short pages (@VioletQwQ-0)
- **PR #33611** (2026-12-01): ci: enable the CS Coverage Go module proxy (@XuPeng-SH)
- **PR #33596** (2026-12-01): test: cut repeated work in slow race UT cases (@XuPeng-SH)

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

## X. test: cut repeated work in slow race UT cases

**RULE**:
When implementing operations in `pkg/embed/branch_checkpoint_restart_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `cb2309da`: test: cut repeated work in slow race UT cases. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/embed/branch_checkpoint_restart_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	alreadyObservedObjects ...string,
	objectNames = append(objectNames, alreadyObservedObjects...)

```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `cb2309da` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
