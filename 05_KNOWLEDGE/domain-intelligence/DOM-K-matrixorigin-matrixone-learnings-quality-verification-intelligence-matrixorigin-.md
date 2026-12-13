# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: matrixorigin-matrixone-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin-matrixone-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T17:30:58.604Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-matrixorigin-matrixone-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin-matrixone-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T17:30:58.604Z`  
> **Learning ID**: `LEARN-EVO-matrixorigin-matrixone-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin-matrixone-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source**: github ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Source Version**: `a4c19d9e`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-13T17:30:16.957Z  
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
> **Harvest Timestamp**: 2026-12-13T17:30:16.951Z  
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
- **Issue #34553** (2026-12-13): **test: cover grouped scalar correlations in aggregate arguments**
  *Symptoms*: ## What type of PR is this?  - [ ] API-change - [ ] BUG - [ ] Improvement - [ ] Documentation - [ ] Feature - [x] Test and CI - [ ] Code Refactoring  ## Which issue(s) this PR fixes:  issue #34401  ## What this PR does / why we need it:  Extend the nested-aggregate BVT on `main` to cover a scalar subquery correlated on an outer grouping key from inside an aggregate argument. The planner fixes are already merged on `main` (#34493) and `4.2-dev` (#34492). This PR adds SQL and expected results on `main`.  - Require the reported query and its independently materialized control to both return `(1, 40)`. - Assert the four exact rows from the multi-key `GROUP BY` and `HAVING` case. This covers duplicate outer rows, missing and NULL keys, and a correlation in the grouped projection. - Use a dedicated database with a pre-run drop and final cleanup.  Validation:  - Ubuntu Linux amd64 at `e314cf3a53da0871b0da83ccc1c380f0e128597d` against `main@8152861d7aa2`. The BVT runner used the checked-out commit, ran the exact-row SQL oracle and invoked `io.mo.Tester` with `method=run rate=100 nometa` for `test/distributed/cases/subquery/nested-aggregate-subquery.sql` and `test/distributed/cases/subquery/correlated_aggregate_membership.sql`. Both cases passed in each iteration (27 and 43 checks per iteration). `SAME_INSTANCE_PASS=2/2 POST_RUN1_CLEANUP_VERIFIED=true`. - The report records error 1064 on `1889f229a77e`. The tested `main` base already includes the planner fix. The SQL oracle passed for

- **Issue #34552** (2026-12-13): **test(fileservice): unblock publisher on assertion failure**
  *Symptoms*: ## What type of PR is this?  - [ ] API-change - [ ] BUG - [ ] Improvement - [ ] Documentation - [ ] Feature - [x] Test and CI - [ ] Code Refactoring  ## Which issue(s) this PR fixes:  Fixes #34547  ## What this PR does / why we need it:  `publication_in_flight` intentionally blocks a cache publication while the loader indexes the directories it found. Previously, the fatal hold assertion ran before the test released and joined that publisher; if the assertion failed, deferred cache close waited on the still-blocked publication. This change snapshots the hold predicate in the indexing hook, releases and joins before load completion, and asserts the saved value afterward. A once-only fallback cleanup also releases and joins before cache close. The loader hook now handles either publication reaching its barrier or the `Put` finishing early, and reports any `Put` error on the test goroutine. The original hold assertion and cache-content checks remain.  Validation: - `mo-cgo-test -race -json -count=100 -timeout 120s -run '^TestIndexFileCacheLoadWithUnknownTrash$' ./pkg/fileservice` — passed; all five subtests ran and passed 100 times, with no failures or skips. - After rebasing on current `main`, `mo-cgo-test -race -json -count=1 -timeout 30s -run '^TestIndexFileCacheLoadWithUnknownTrash$' ./pkg/fileservice` — passed; all five subtests ran and passed. - A temporary forced-false assertion probe produced the expected `the load holds publications` failure without a test-timeout panic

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

### Incident Patch 1: `a80dd130` (2026-12-13)
**Commit Message**: fix(plan): preserve correlated aggregate rows in quantified comparisons (#34493)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Related to #34484, #34470 and #34471.

## What this PR does / why we need it:

Pulling a correlated predicate through an aggregate can drop its
implicit row on empty input or split an original group by the inner
correlation key. A MARK join then compares against the wrong set. In
#34470 that lets UPDATE and DELETE touch key 3 as well as key 2.

- Preserve the input relation for IN, NOT IN, ANY and ALL. Reduce
exactly one row to a scalar comparison only when the executor defines
how to recover an empty group. A grouped or filtered aggregate can
return zero rows.
- For ranges that split a group, group matches by outer occurrence. For
eligible COUNT queries, count repeated inner keys before joining, sum
the partial counts and restore the original type and empty-input result.
Keep all join and group keys. A declared unique key, high estimated
cardinality or a large input with missing statistics blocks the
optimization. Drop 

**File**: `pkg/container/types/testdata/typeswitch_baseline.txt` (modified, +0/-2)
```diff
@@ -253,8 +253,6 @@ pkg/sql/plan/build_load.go	isDirectParallelLoadType	vector chain	1	T_array_bf16,
 pkg/sql/plan/build_util.go	buildDefaultExprWithColumnsForceDomain	temporal	1	T_time,T_year
 pkg/sql/plan/build_util.go	zeroTemporalDefaultLiteral	temporal	1	T_time,T_year
 pkg/sql/plan/build_vector_index_util.go	ivfEntryRewritePlan	vector chain	1	T_array_bf16,T_array_float16,T_array_float32,T_array_float4,T_array_float64,T_array_float8
-pkg/sql/plan/cte_reuse.go	cteAggregateIsTotal	decimal	1	T_decimal256
-pkg/sql/plan/cte_reuse.go	cteAggregateIsTotal	float	1	T_bf16,T_float16,T_float4,T_float8
 pkg/sql/plan/expr_opt.go	compositeRangeOrderPreserving	temporal	1	T_year
 pkg/sql/plan/expr_opt.go	numericComparisonWitness	float	1	T_bf16,T_float16,T_float4,T_float8
 pkg/sql/plan/function/arithmetic.go	divOperatorSupports	float	1	T_bf16,T_float16,T_float4,T_float8
```

**File**: `pkg/sql/colexec/dependent/program.go` (modified, +4/-6)
```diff
@@ -1328,9 +1328,8 @@ func (t *pullTask) step(ctx context.Context) (vm.ContinuationStep, error) {
 				count++
 			}
 			for c.boundPC < count {
-				value, err := c.boundFrame.Value(c.boundPC)
-				if err != nil {
-					task, err := c.boundFrame.Task(c.boundPC)
+				value, task, err := c.boundFrame.ValueOrTask(c.boundPC)
+				if err != nil || task != nil {
 					return vm.ContinuationStep{Child: task}, err
 				}
 				if value.Length() != 1 || value.IsNull(0) || value.GetType().Oid != types.T_uint64 {
@@ -1486,9 +1485,8 @@ func (t *pullTask) step(ctx context.Context) (vm.ContinuationStep, error) {
 			continue
 		}
 		if c.expr < nexprs {
-			value, err := c.frame.Value(c.expr)
-			if err != nil {
-				child, err := c.frame.Task(c.expr)
+			value, child, err := c.frame.ValueOrTask(c.expr)
+			if err != nil || child != nil {
 				return vm.ContinuationStep{Child: child}, err
 			}
 			if c.expr < nfilters && (value.IsNull(0) || !vector.GetFixedAtNoTypeCheck[bool](value, 0)) {
```

**File**: `pkg/sql/colexec/dependent/program_test.go` (modified, +8/-1)
```diff
@@ -16,6 +16,7 @@ package dependent_test
 
 import (
 	"context"
+	"sync/atomic"
 	"testing"
 
 	"github.com/matrixorigin/matrixone/pkg/common/mpool"
@@ -29,6 +30,7 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/sql/parsers/dialect/mysql"
 	plan2 "github.com/matrixorigin/matrixone/pkg/sql/plan"
 	"github.com/matrixorigin/matrixone/pkg/testutil"
+	"github.com/matrixorigin/matrixone/pkg/util/errutil"
 	"github.com/matrixorigin/matrixone/pkg/vm"
 	"github.com/matrixorigin/matrixone/pkg/vm/process"
 	"github.com/stretchr/testify/require"
@@ -57,7 +59,7 @@ func TestPublicDependentStreamingExecution(t *testing.T) {
 	defer rt.SetGlobalVariables(moruntime.MOProtocolVersion, previous)
 	rt.SetGlobalVariables(moruntime.MOProtocolVersion, defines.MORPCVersion119)
 	optimizer := plan2.NewMockOptimizer(true, proc)
-	stmts, err := mysql.Parse(proc.Ctx, `SELECT n1.N_NATIONKEY, (SELECT (SELECT n1.N_NATIONKEY + n2.N_REGIONKEY FROM NATION n3 WHERE n3.N_NATIONKEY = n2.N_NATIONKEY) FROM NATION n2 WHERE n2.N_NATIONKEY = n1.N_NATIONKEY) FROM NATION n1`, 1)
+	stmts, err := mysql.Parse(proc.Ctx, `SELECT n1.N_NATIONKEY, (SELECT (SELECT n1.N_NATIONKEY + n2.N_REGIONKEY FROM NATION n3 WHERE n3.N_NATIONKEY = n2.N_NATIONKEY) FROM NATION n2 WHERE n2.N_NATIONKEY = n1.N_NATIONKEY) FROM NATION n1 LIMIT 5`, 1)
 	require.NoError(t, err)
 	defer stmts[0].Free()
 	p, err := plan2.BuildPlan(optimizer.CurrentContext(), stmts[0], false, nil)
@@ -105,6 +107,10 @@ func TestPublicDependentStreamingExecution(t *testing.T) {
 	})
 	require.NoError(t, err)
 	require.Empty(t, opened)
+	// Demanding a limit or row expression for the first time is not an error.
+	var reports atomic.Int64
+	defer errutil.SetErrorReporter(errutil.GetReportErrorFunc())
+	errutil.SetErrorReporter(func(context.Context, error, int) { reports.Add(1) })
 	for range 2 {
 		func() {
 			op := &dependent.Operator{Template: template}
@@ -146,4 +152,5 @@ func TestPublicDependentStreamingExecution(t *testing.T) {
 		}()
 	}
 	require.Equal(t, map[int32]int{0: 2, 1: 8, 3: 6}, opened)
+	require.Zero(t, reports.Load())
 }
```

**File**: `pkg/sql/colexec/dependent_expression.go` (modified, +31/-7)
```diff
@@ -253,15 +253,38 @@ func (p *DependentExpressionProgram) NewFrame(proc *process.Process, inputs []De
 	return &DependentExpressionFrame{program: p, proc: proc, factory: factory, allocation: allocation, budget: budget, inputs: append([]DependentInput(nil), inputs...), cells: make([]dependentExprCell, len(p.instructions)), charged: size}, nil
 }
 
-func (f *DependentExpressionFrame) Task(root int) (vm.Continuation, error) {
+func (f *DependentExpressionFrame) rootIndex(root int) (int, error) {
 	if f.closed || root < 0 || root >= len(f.program.roots) {
-		return nil, moerr.NewInternalErrorNoCtx("invalid dependent root")
+		return 0, moerr.NewInternalErrorNoCtx("invalid dependent root")
 	}
 	if f.failure != nil {
-		return nil, f.failure
+		return 0, f.failure
+	}
+	return f.program.roots[root], nil
+}
+
+func (f *DependentExpressionFrame) Task(root int) (vm.Continuation, error) {
+	index, err := f.rootIndex(root)
+	if err != nil {
+		return nil, err
 	}
-	return f.task(f.program.roots[root])
+	return f.task(index)
 }
+
+// ValueOrTask returns a memoized result or the continuation needed to
+// compute it. A first demand is normal and must not create a diagnostic.
+func (f *DependentExpressionFrame) ValueOrTask(root int) (*vector.Vector, vm.Continuation, error) {
+	index, err := f.rootIndex(root)
+	if err != nil {
+		return nil, nil, err
+	}
+	if cell := &f.cells[index]; cell.ready {
+		return cell.value, nil, nil
+	}
+	task, err := f.task(index)
+	return nil, task, err
+}
+
 func (f *DependentExpressionFrame) task(index int) (vm.Continuation, error) {
 	size := uint64(unsafe.Sizeof(dependentExpressionTask{}))
 	if err := f.budget.AcquireAllocationCapacity(size); err != nil {
@@ -270,10 +293,11 @@ func (f *DependentExpressionFrame) task(index int) (vm.Continuation, error) {
 	return &dependentExpressionTask{frame: f, index: index, charged: size}, nil
 }
 func (f *DependentExpressionFrame) Value(root int) (*vector.Vector, error) {
-	if f.closed || f.failure != nil || root < 0 || root >= len(f.program.roots) {
-		return nil, moerr.NewInternalErrorNoCtx("dependent frame has no successful result")
+	index, err := f.rootIndex(root)
+	if err != nil {
+		return nil, err
 	}
-	cell := &f.cells[f.program.roots[root]]
+	cell := &f.cells[index]
 	if !cell.ready {
 		return nil, moerr.NewInternalErrorNoCtx("dependent result not ready")
 	}
```

**File**: `pkg/sql/colexec/dependent_expression_test.go` (modified, +9/-2)
```diff
@@ -126,11 +126,14 @@ func TestDependentExpressionDemandAndResume(t *testing.T) {
 			defer frame.Close()
 			budget, err := proc.GetExecutionResourceBudget()
 			require.NoError(t, err)
-			root, err := frame.Task(0)
+			value, root, err := frame.ValueOrTask(0)
 			require.NoError(t, err)
+			require.Nil(t, value)
+			require.NotNil(t, root)
 			require.NoError(t, vm.RunContinuation(proc.Ctx, budget, root, nil))
-			value, err := frame.Value(0)
+			value, root, err = frame.ValueOrTask(0)
 			require.NoError(t, err)
+			require.Nil(t, root)
 			require.Equal(t, int64(7), vector.GetFixedAtNoTypeCheck[int64](value, 0))
 			require.Equal(t, []uint32{7}, factory.opened)
 			require.Equal(t, []uint32{7}, factory.closed)
@@ -193,6 +196,10 @@ func TestDependentExpressionCaptureAndCleanupFailure(t *testing.T) {
 			require.ErrorIs(t, err, sentinel)
 			_, err = frame.Value(0)
 			require.Error(t, err)
+			value, retry, err := frame.ValueOrTask(0)
+			require.ErrorIs(t, err, sentinel)
+			require.Nil(t, value)
+			require.Nil(t, retry)
 		}
 		require.Equal(t, []uint32{1}, factory.closed)
 		frame.Close()
```

**File**: `pkg/sql/plan/base_binder.go` (modified, +51/-49)
```diff
@@ -1211,7 +1211,8 @@ func (b *baseBinder) joinOnNamespaceResolved(db, table string) bool {
 }
 
 func (b *baseBinder) correlatedGroupByColPos(depth int32, astName, table, col string) (int32, bool) {
-	if depth == 0 || b.ctx == nil || len(b.ctx.groupByAst) == 0 {
+	// An aggregate argument runs on input rows, before the group tag exists.
+	if depth == 0 || b.aggregateInputCorrelation || b.ctx == nil || len(b.ctx.groupByAst) == 0 {
 		return 0, false
 	}
 	if pos, ok := b.ctx.groupByAst[astName]; ok && int(pos) < len(b.ctx.groups) {
@@ -3306,20 +3307,7 @@ func (b *baseBinder) bindComparisonExpr(astExpr *tree.ComparisonExpr, depth int3
 						return nil, moerr.NewInvalidInput(b.GetContext(), "subquery returns more than 1 column")
 					}
 				}
-				leftArg, err = b.useStoredMySQLSpecialTypesForNumericSubquery(leftArg, rightArg)
-				if err != nil {
-					return nil, err
-				}
-
-				subquery.Typ = plan.SubqueryRef_IN
-				subquery.Child = leftArg
-
-				rightArg.Typ = plan.Type{
-					Id:          int32(types.T_bool),
-					NotNullable: leftArg.Typ.NotNullable && rightArg.Typ.NotNullable,
-				}
-
-				return rightArg, nil
+				return b.bindQuantifiedComparison(leftArg, rightArg, plan.SubqueryRef_IN, "=")
 			} else {
 				return BindFuncExprImplByPlanExpr(b.GetContext(), "in", []*plan.Expr{leftArg, rightArg})
 			}
@@ -3359,20 +3347,7 @@ func (b *baseBinder) bindComparisonExpr(astExpr *tree.ComparisonExpr, depth int3
 						return nil, moerr.NewInvalidInput(b.GetContext(), "subquery should return 1 column")
 					}
 				}
-				leftArg, err = b.useStoredMySQLSpecialTypesForNumericSubquery(leftArg, rightArg)
-				if err != nil {
-					return nil, err
-				}
-
-				subquery.Typ = plan.SubqueryRef_NOT_IN
-				subquery.Child = leftArg
-
-				rightArg.Typ = plan.Type{
-					Id:          int32(types.T_bool),
-					NotNullable: leftArg.Typ.NotNullable && rightArg.Typ.NotNullable,
-				}
-
-				return rightArg, nil
+				return b.bindQuantifiedComparison(leftArg, rightArg, plan.SubqueryRef_NOT_IN, "<>")
 			} else {
 				expr, err := BindFuncExprImplByPlanExpr(b.GetContext(), "in", []*plan.Expr{leftArg, rightArg})
 				if err != nil {
@@ -3422,27 +3397,11 @@ func (b *baseBinder) bindComparisonExpr(astExpr *tree.ComparisonExpr, depth int3
 					return nil, moerr.NewInvalidInput(b.GetContext(), "subquery should return 1 column")
 				}
 			}
-			child, err = b.useStoredMySQLSpecialTypesForNumericSubquery(child, expr)
-			if err != nil {
-				return nil, err
-			}
-
-			subquery.Op = op
-			subquery.Child = child
-
-			switch astExpr.SubOp {
-			case tree.ANY, tree.SOME:
-				subquery.Typ = plan.SubqueryRef_ANY
-			case tree.ALL:
-				subquery.Typ = plan.SubqueryRef_ALL
+			kind := plan.SubqueryRef_ANY
+			if astExpr.SubOp == tree.ALL {
+				kind = plan.SubqueryRef_ALL
 			}
-
-			expr.Typ = plan.Type{
-				Id:          int32(types.T_bool),
-				NotNullable: expr.Typ.NotNullable && child.Typ.NotNullable,
-			}
-
-			return expr, nil
+			return b.bindQuantifiedComparison(child, expr, kind, op)
 		} else {
 			return nil, moerr.NewInvalidInputf(b.GetContext(), "subquery '%s' is not a quantifying subquery", astExpr.SubOp.ToString())
 		}
@@ -3460,6 +3419,46 @@ func (b *baseBinder) bindComparisonExpr(astExpr *tree.ComparisonExpr, depth int3
 	return b.bindFuncExprImplByAstExpr(op, args, depth)
 }
 
+func (b *baseBinder) bindQuantifiedComparison(left, right *Expr, kind plan.SubqueryRef_Type, op string) (*Expr, error) {
+	left, err := b.useStoredMySQLSpecialTypesForNumericSubquery(left, right)
+	if err != nil {
+		return nil, err
+	}
+
+	// All four quantifiers over exactly one row reduce to a comparison,
+	// including UNKNOWN. Bind before decorrelation so the scalar path owns
+	// empty aggregate input and range reaggregation. At most one is not enough.
+	sub := right.GetSub()
+	_, inner := b.subqueryNodeAndContext(right)
+	if sub.Typ == plan.SubqueryRef_SCALAR && sub.RowSize == 1 && inner != nil && inner.isCorrelated &&
+		left.GetList() == nil && b.builder.exactlyOneRow(sub.NodeId) && !hasSubquery(left) &&
+		canRestoreAggregateResults(inner.aggregates) && !b.builder.planSubtreeContainsVolatile(sub.NodeId) {
+		inner.scalarizedQuantifier = true
+		// A positive literal LIMIT with no offset cannot discard this row.
+		// Remove it before scalar decorrelation tries to partition the input.
+		for id := sub.NodeId; ; {
+			n := b.builder.qry.Nodes[id]
+			n.Limit, n.Offset = nil, nil
+			if n.NodeType == plan.Node_AGG {
+				break
+			}
+			id = n.Children[0]
+		}
+		return b.builder.generateRowComparisonWithSource(op, left, []*Expr{right}, true, inner)
+	}
+
+	sub.Typ = kind
+	sub.Child = left
+	if kind == plan.SubqueryRef_ANY || kind == plan.SubqueryRef_ALL {
+		sub.Op = op
+	}
+	right.Typ = plan.Type{
+		Id:          int32(types.T_bool),
+		NotNullable: left.Typ.NotNullable && right.Typ.NotNullable,
+	}
+	return right, nil
+}
+
 // bindRowScalarSubqueryComparison preserves a direct row comparison until the
 // scalar subq
```

**File**: `pkg/sql/plan/bind_context.go` (modified, +4/-0)
```diff
@@ -96,6 +96,10 @@ func NewBindContext(builder *QueryBuilder, parent *BindContext) *BindContext {
 		bc.mysqlConditionalBooleanContractsValid = parent.mysqlConditionalBooleanContractsValid
 		bc.existentialBlock = parent.existentialBlock
 		bc.subqueryNestingDepth = parent.subqueryNestingDepth
+		// Like parentQuery, skip scopes without a binder (set operations, WITH).
+		if parent.binder == nil {
+			bc.aggregateInputParent = parent.aggregateInputParent
+		}
 		bc.lower = parent.lower
 		bc.defaultDatabase = parent.defaultDatabase
 		bc.cteName = parent.cteName
```

**File**: `pkg/sql/plan/correlation_range.go` (modified, +297/-0)
```diff
@@ -17,9 +17,306 @@ package plan
 import (
 	"github.com/matrixorigin/matrixone/pkg/common/moerr"
 	"github.com/matrixorigin/matrixone/pkg/pb/plan"
+	"github.com/matrixorigin/matrixone/pkg/sql/colexec/aggexec"
 	"github.com/matrixorigin/matrixone/pkg/sql/plan/function"
 )
 
+// The scalar rewrite must be able to restore every missing group.
+func canRestoreAggregateResults(aggregates []*plan.Expr) bool {
+	for _, agg := range aggregates {
+		fn := agg.GetF()
+		if fn == nil || fn.Func == nil ||
+			aggexec.GetEmptyResultKind(fn.Func.Obj&function.DistinctMask) == aggexec.EmptyResultUnsupported {
+			return false
+		}
+	}
+	return true
+}
+
+// Pull-up can evaluate a whole group before the outer row asks for it.
+// Check the expressions feeding and consuming the aggregate as well as the
+// operation itself. A total MIN, for example, does not make ABS(MIN(x)) total.
+func (builder *QueryBuilder) aggregateEvaluationIsTotal(n *plan.Node) bool {
+	if len(n.WinSpecList) != 0 {
+		return false
+	}
+	valueTotal := func(expr *plan.Expr) bool {
+		return builder.existentialValueIsTotal(expr, nil) || localCTEWidenedAbsIsTotal(expr)
+	}
+	for _, list := range [][]*plan.Expr{n.ProjectList, n.GroupBy} {
+		for _, expr := range list {
+			if !valueTotal(expr) {
+				return false
+			}
+		}
+	}
+	for _, list := range [][]*plan.Expr{n.FilterList, n.OnList} {
+		for _, expr := range list {
+			if !builder.aggregatePredicateIsTotal(correlationProofExpr(expr)) {
+				return false
+			}
+		}
+	}
+	for _, order := range n.OrderBy {
+		if !valueTotal(order.Expr) {
+			return false
+		}
+	}
+	for _, agg := range n.AggList {
+		fn := agg.GetF()
+		if fn == nil || fn.Func == nil ||
+			(!aggregateOperationIsTotal(fn.Func.Obj&function.DistinctMask, fn.Args) && !builder.groupedMeasureTotalSum(agg)) {
+			return false
+		}
+		for _, arg := range fn.Args {
+			if !valueTotal(arg) {
+				return false
+			}
+		}
+	}
+	return true
+}
+
+func (builder *QueryBuilder) aggregatePredicateIsTotal(expr *plan.Expr) bool {
+	// Null-safe equality has the same non-NULL operand domain as equality.
+	if fn := expr.GetF(); fn != nil && fn.Func != nil && fn.Func.ObjName == "<=>" {
+		return len(fn.Args) == 2 && fn.Args[0].Typ.Id == fn.Args[1].Typ.Id &&
+			isTruncationSafeComparison(function.EQUAL, fn.Args)
+	}
+	return builder.existentialPredicateIsTotal(expr, nil) || localCTEGuardedPredicateSafe(expr)
+}
+
+// prepareCorrelatedAggregate returns true when the original relation must
+// run in its invocation. Otherwise pull-up is safe, possibly after grouping
+// the matching input by outer row identity.
+func (builder *QueryBuilder) prepareCorrelatedAggregate(outerID int32, sub *plan.SubqueryRef, ctx *BindContext, guarded bool) bool {
+	inner := builder.ctxByNode[sub.NodeId]
+	scalar := sub.Typ == plan.SubqueryRef_SCALAR
+	if inner == nil || (scalar && !inner.scalarizedQuantifier) || (!scalar && sub.Child == nil) {
+		return false
+	}
+
+	// Follow only the child edges used by pullupCorrelatedPredicates. A
+	// predicate above an independent aggregate does not cross that aggregate.
+	var crossed *plan.Node
+	var split, hasAggregate, correlatedAbove bool
+	total := true
+	var visit func(int32, *plan.Node, bool) bool
+	visit = func(id int32, agg *plan.Node, paginated bool) bool {
+		n := builder.qry.Nodes[id]
+		paginated = paginated || n.Limit != nil || n.Offset != nil
+		input := agg != nil
+		if n.NodeType == plan.Node_AGG {
+			agg = n
+			hasAggregate = true
+		}
+		if n.NodeType == plan.Node_FILTER {
+			for _, pred := range n.FilterList {
+				if !hasCorrCol(pred) {
+					continue
+				}
+				if agg == nil {
+					correlatedAbove = true
+					continue
+				}
+				if crossed != nil && crossed != agg {
+					return true
+				}
+				crossed = agg
+				if !collectCorrelatedPaginationPartitionKeys(pred, nil) &&
+					(paginated || !predicateUsesGroupKeys(pred, agg.GroupBy)) {
+					split = true
+				}
+			}
+		}
+		for _, child := range n.Children {
+			if visit(child, agg, paginated) {
+				return true
+			}
+		}
+		if (crossed == nil && !correlatedAbove) || !hasAggregate {
+			return false
+		}
+		// Only the scalar result is restored after the join. Extra
+		// projections such as ORDER BY keys still run inside.
+		if scalar && id == sub.NodeId && n.NodeType == plan.Node_PROJECT && len(n.ProjectList) == 1 {
+			return false
+		}
+		// Filters below the aggregate can be pushed below a domain join.
+		// Restricting group keys cannot protect a throwing input filter.
+		if input {
+			// A second aggregate is independent only if no predicate
+			// was pulled through it on the way to the enclosing group.
+			return n == crossed || !builder.aggregateEvaluationIsTotal(n)
+		}
+		total = total && builder.aggregateEvaluationIsTotal(n)
+		return false
+	}
+	if visit(sub.NodeId, nil, false) {
+		return true
+	}
+	if !hasAggregate || (crossed == nil && !correlatedAbove) {
+		return false
+	}
+	// MARK evaluates the bound comparison, including implicit casts.
```

---

### Incident Patch 2: `a4c19d9e` (2026-12-13)
**Commit Message**: fix(plan): handle cyclic foreign key cascades in REPLACE (#34510)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

issue #33667

## What this PR does / why we need it:

Fix single-row `REPLACE` on a cross-table cyclic `ON DELETE CASCADE`
graph. The previous planner could fail with `invalid set operation input
schema before remap`.

- Traverse the cascade to completion and deduplicate deletions by table
and row ID. Keep the replacement row separate from the recursive delete
set.
- Reject a replacement whose foreign key would lose its last matching
parent. A surviving parent with the same referenced key prefix still
satisfies the constraint.
- Drain the current recursive feedback round when a lock retry requires
it so the statement can return the retry error without stranding the
pipeline.

Reject multiple logical input rows before cyclic foreign-key actions,
including prepared input and `REPLACE SELECT`. Maintain FULLTEXT,
IVF_FLAT, and MASTER indexes when the cascade deletes another row of the
target table.

The fix covers cycles made entirely of `

**File**: `pkg/sql/colexec/lockop/lock_op.go` (modified, +6/-0)
```diff
@@ -314,6 +314,12 @@ func callNonBlocking(
 			}
 			return result, lockOp.ctr.retryError
 		}
+		// A feedback round marker bypasses row locking.
+		// If a retry is pending, a read past it would wait on this same round.
+		if result.Batch.Last() {
+			return result, lockOp.ctr.retryError
+		}
+
 		if !result.Batch.IsEmpty() {
 			lockOp.ctr.lockCount += int64(result.Batch.RowCount())
 			if err := performLock(result.Batch, proc, lockOp, analyzer, -1); err != nil {
```

**File**: `pkg/sql/colexec/lockop/lock_op_retry_test.go` (modified, +11/-1)
```diff
@@ -56,11 +56,13 @@ func TestLockOpRetryBeforeOutput(t *testing.T) {
 		retry      bool
 		definition bool
 		childError error
+		feedback   bool
 		cancel     bool
 	}{
 		{name: "streaming without conflict", limit: 1},
 		{name: "retry without limit", retry: true},
 		{name: "retry with limit", limit: 1, retry: true},
+		{name: "retry at feedback round boundary", retry: true, feedback: true},
 		{name: "definition change overrides row retry", limit: 1, retry: true, definition: true},
 		{name: "child error while draining", limit: 1, retry: true, childError: assert.AnError},
 		{name: "cancellation while draining", limit: 1, retry: true, cancel: true},
@@ -83,6 +85,14 @@ func TestLockOpRetryBeforeOutput(t *testing.T) {
 						batches = append(batches, batch.EmptyBatch)
 					}
 				}
+				if tc.feedback {
+					marker := batch.NewWithSize(1)
+					marker.Vecs[0] = testutil.MakeVarcharVector([]string{"round marker"}, nil, proc.Mp())
+					marker.SetRowCount(1)
+					marker.SetLast()
+					defer marker.Clean(proc.Mp())
+					batches = append(batches, marker)
+				}
 				pulled, ended := 0, false
 				child := &lockRetryErrorChild{MockOperator: colexec.NewMockOperator().WithBatchs(batches).
 					WithBatchCallback(func(index int) {
@@ -163,7 +173,7 @@ func TestLockOpRetryBeforeOutput(t *testing.T) {
 					require.Equal(t, 1, locks)
 					lockedKeys = lockedKeys[:1]
 				} else {
-					require.True(t, ended)
+					require.Equal(t, !tc.feedback, ended)
 					require.Equal(t, len(batches), pulled, "finish locking the input before retrying")
 					require.Equal(t, 2, locks)
 				}
```

**File**: `pkg/sql/plan/bind_insert.go` (modified, +11/-4)
```diff
@@ -155,7 +155,7 @@ func (builder *QueryBuilder) bindInsert(stmt *tree.Insert, bindCtx *BindContext)
 
 	irregularIndexes := getIrregularIndexes(tableDef)
 
-	lastNodeID, colName2Idx, skipUniqueIdx, autoIncrementGeneratedColumn, err := builder.initInsertReplaceStmt(bindCtx, rowsForBinding, stmt.Columns, dmlCtx.objRefs[0], dmlCtx.tableDefs[0], false, false)
+	lastNodeID, colName2Idx, skipUniqueIdx, autoIncrementGeneratedColumn, err := builder.initInsertReplaceStmt(bindCtx, rowsForBinding, stmt.Columns, dmlCtx.objRefs[0], dmlCtx.tableDefs[0], false, false, false)
 	if err != nil {
 		return 0, err
 	}
@@ -5676,7 +5676,7 @@ func (builder *QueryBuilder) stripGeneratedDefaultCols(astCols tree.IdentifierLi
 	return newCols, &newRowsAST, nil
 }
 
-func (builder *QueryBuilder) initInsertReplaceStmt(bindCtx *BindContext, astRows *tree.Select, astCols tree.IdentifierList, objRef *plan.ObjectRef, tableDef *plan.TableDef, isReplace bool, colRefAsDefault bool) (int32, map[string]int32, []bool, int32, error) {
+func (builder *QueryBuilder) initInsertReplaceStmt(bindCtx *BindContext, astRows *tree.Select, astCols tree.IdentifierList, objRef *plan.ObjectRef, tableDef *plan.TableDef, isReplace, colRefAsDefault, cyclicReplace bool) (int32, map[string]int32, []bool, int32, error) {
 	var (
 		lastNodeID int32
 		err        error
@@ -5819,7 +5819,7 @@ func (builder *QueryBuilder) initInsertReplaceStmt(bindCtx *BindContext, astRows
 	}
 
 	_, typedValues := rowsForInsert.Select.(*tree.ValuesClause)
-	return builder.appendInsertReplaceSourceCasts(bindCtx, lastNodeID, insertColumns, objRef, tableDef, isReplace, typedValues)
+	return builder.appendInsertReplaceSourceCasts(bindCtx, lastNodeID, insertColumns, objRef, tableDef, isReplace, typedValues, cyclicReplace)
 }
 
 // insertDecimalRadixAssignment uses the visible SELECT field rather than
@@ -5888,7 +5888,7 @@ func (builder *QueryBuilder) castInsertSourceColumn(projExpr, sourceExpr *plan.E
 // pre-insert nodes (defaults, auto-increment, composite keys, ...) plus the
 // per-table dedup/write nodes. It is shared by single-table INSERT/REPLACE and
 // by every target of a multi-table INSERT.
-func (builder *QueryBuilder) appendInsertReplaceSourceCasts(bindCtx *BindContext, lastNodeID int32, insertColumns []string, objRef *plan.ObjectRef, tableDef *plan.TableDef, isReplace, typedValues bool) (int32, map[string]int32, []bool, int32, error) {
+func (builder *QueryBuilder) appendInsertReplaceSourceCasts(bindCtx *BindContext, lastNodeID int32, insertColumns []string, objRef *plan.ObjectRef, tableDef *plan.TableDef, isReplace, typedValues, cyclicReplace bool) (int32, map[string]int32, []bool, int32, error) {
 	var err error
 	lastNode := builder.qry.Nodes[lastNodeID]
 	if len(insertColumns) != len(lastNode.ProjectList) {
@@ -5927,6 +5927,13 @@ func (builder *QueryBuilder) appendInsertReplaceSourceCasts(bindCtx *BindContext
 		insertColToExpr[column] = projExpr
 	}
 
+	if cyclicReplace {
+		lastNodeID, err = builder.guardCyclicReplaceSource(bindCtx, lastNodeID)
+		if err != nil {
+			return 0, nil, nil, -1, err
+		}
+	}
+
 	if isReplace {
 		lastNodeID, colName2Idx, skipUniqueIdx, err := builder.appendNodesForReplaceStmt(bindCtx, lastNodeID, tableDef, objRef, insertColToExpr)
 		return lastNodeID, colName2Idx, skipUniqueIdx, -1, err
```

**File**: `pkg/sql/plan/bind_multi_insert.go` (modified, +1/-1)
```diff
@@ -588,7 +588,7 @@ func (builder *QueryBuilder) bindMultiInsertGroup(
 			return err
 		}
 		lastNodeID, colName2Idx, skipUniqueIdx, autoIncrementGeneratedColumn, err = builder.appendInsertReplaceSourceCasts(
-			tCtx, lastNodeID, branch.insertColumns, objRef, tableDef, false, false)
+			tCtx, lastNodeID, branch.insertColumns, objRef, tableDef, false, false, false)
 		if err != nil {
 			return err
 		}
```

**File**: `pkg/sql/plan/bind_replace.go` (modified, +12/-3)
```diff
@@ -72,13 +72,17 @@ func (builder *QueryBuilder) bindReplace(stmt *tree.Replace, bindCtx *BindContex
 	}
 
 	irregularIndexes := getIrregularIndexes(tableDef)
+	cascade, err := builder.findCyclicReplaceCascade(bindCtx, dmlCtx.objRefs[0], tableDef)
+	if err != nil {
+		return 0, err
+	}
 
-	lastNodeID, colName2Idx, skipUniqueIdx, _, err := builder.initInsertReplaceStmt(bindCtx, stmt.Rows, stmt.Columns, dmlCtx.objRefs[0], dmlCtx.tableDefs[0], true, stmt.IsSetFormat)
+	lastNodeID, colName2Idx, skipUniqueIdx, _, err := builder.initInsertReplaceStmt(bindCtx, stmt.Rows, stmt.Columns, dmlCtx.objRefs[0], dmlCtx.tableDefs[0], true, stmt.IsSetFormat, cascade != nil)
 	if err != nil {
 		return 0, err
 	}
 
-	return builder.appendDedupAndMultiUpdateNodesForBindReplace(bindCtx, dmlCtx, lastNodeID, colName2Idx, skipUniqueIdx, irregularIndexes)
+	return builder.appendDedupAndMultiUpdateNodesForBindReplace(bindCtx, dmlCtx, lastNodeID, colName2Idx, skipUniqueIdx, irregularIndexes, cascade)
 }
 
 func (builder *QueryBuilder) appendReplaceConflictLookup(
@@ -486,6 +490,7 @@ func (builder *QueryBuilder) appendDedupAndMultiUpdateNodesForBindReplace(
 	colName2Idx map[string]int32,
 	skipUniqueIdx []bool,
 	irregularIndexes []*plan.IndexDef,
+	cascade *replaceCascadeGraph,
 ) (int32, error) {
 	objRef := dmlCtx.objRefs[0]
 	tableDef := dmlCtx.tableDefs[0]
@@ -1352,7 +1357,11 @@ func (builder *QueryBuilder) appendDedupAndMultiUpdateNodesForBindReplace(
 		delCtx.sourceStep = actionStep
 		delCtx.rowIdPos = int(tableDef.Name2ColIndex[catalog.Row_ID])
 		delCtx.skipTargetDelete = true
-		err := buildDeletePlans(builder.compCtx, builder, bindCtx, delCtx)
+		if cascade != nil {
+			err = builder.buildCyclicReplaceCascade(bindCtx, delCtx, actionTag, sharedStep, cascade)
+		} else {
+			err = buildDeletePlans(builder.compCtx, builder, bindCtx, delCtx)
+		}
 		putDmlPlanCtx(delCtx)
 		if err != nil {
 			return 0, err
```

**File**: `pkg/sql/plan/build_dml_util.go` (modified, +23/-18)
```diff
@@ -118,6 +118,7 @@ type dmlPlanCtx struct {
 	// whose base-table delete is owned by another operator (modern REPLACE).
 	// Recursive child actions still build their normal delete/update branches.
 	skipTargetDelete               bool
+	cascadeClosureResolved         bool
 	preserveUpdateSourceProjection bool
 	// fkSetNullColumns records columns that are unconditionally NULL in every
 	// row of this recursive FK update source. An index representation that
@@ -999,7 +1000,7 @@ func buildDeletePlans(ctx CompilerContext, builder *QueryBuilder, bindCtx *BindC
 	// DELETE-driven updates lock their referenced keys during match discovery.
 	isUpdate := delCtx.updateColLength > 0
 	resolvedUpdate := isUpdate && builder.deleteFKActions != nil
-	if delCtx.isFkRecursionCall && len(delCtx.tableDef.RefChildTbls) > 0 && !resolvedUpdate {
+	if delCtx.isFkRecursionCall && len(delCtx.tableDef.RefChildTbls) > 0 && !resolvedUpdate && !delCtx.cascadeClosureResolved {
 		lockedSourceID := appendDeleteSourceScan()
 		lockTag := delCtx.sourceTag
 		var err error
@@ -1165,7 +1166,7 @@ func buildDeletePlans(ctx CompilerContext, builder *QueryBuilder, bindCtx *BindC
 	}
 
 	// if some table references to this table
-	if enabled && len(delCtx.tableDef.RefChildTbls) > 0 {
+	if enabled && len(delCtx.tableDef.RefChildTbls) > 0 && !delCtx.cascadeClosureResolved {
 		nameTypMap := make(map[string]*plan.Type)
 		idNameMap := make(map[uint64]string)
 		nameIdxMap := make(map[string]int32)
@@ -2628,22 +2629,8 @@ func appendSelfReferCascadeSource(
 	builder.preserveSinkProjection[recursiveSinkID] = struct{}{}
 	recursiveSourceStep := builder.appendStep(recursiveSinkID)
 
-	cteScanID := builder.appendNode(&Node{
-		NodeType: plan.Node_RECURSIVE_CTE,
-		SourceStep: []int32{
-			initialSourceStep,
-			recursiveSourceStep,
-		},
-		ProjectList:            getProjectionByLastNodeWithTag(builder, initialSinkID, cteTag),
-		BindingTags:            []int32{cteTag},
-		RecursiveUnionDistinct: true,
-	}, bindCtx)
-	cteSourceStep := int32(len(builder.qry.Steps))
-	builder.qry.Nodes[recursiveScanID].SourceStep[0] = cteSourceStep
-	cteSinkID := appendSinkNodeWithTag(builder, bindCtx, cteScanID, cteTag)
-	builder.qry.Nodes[cteSinkID].RecursiveSink = true
-	builder.preserveSinkProjection[cteSinkID] = struct{}{}
-	cteSourceStep = builder.appendStep(cteSinkID)
+	cteSourceStep := builder.finishTaggedCascadeClosure(bindCtx, cteTag,
+		[]int32{initialSourceStep, recursiveSourceStep}, []int32{recursiveScanID})
 
 	lastNodeID := builder.appendTaggedSinkScan(bindCtx, cteSourceStep, cteTag)
 	if builder.preserveScanProjection == nil {
@@ -2665,6 +2652,24 @@ func appendSelfReferCascadeSource(
 	return lastNodeID, nil
 }
 
+// finishTaggedCascadeClosure gives self and cross-table cascades the same
+// recursive UNION DISTINCT output and feedback wiring.
+func (builder *QueryBuilder) finishTaggedCascadeClosure(bindCtx *BindContext, tag int32, steps, feedback []int32) int32 {
+	anchor := builder.qry.Steps[steps[0]]
+	read := builder.appendNode(&Node{
+		NodeType: plan.Node_RECURSIVE_CTE, SourceStep: steps, RecursiveUnionDistinct: true,
+		ProjectList: getProjectionByLastNodeWithTag(builder, anchor, tag), BindingTags: []int32{tag},
+	}, bindCtx)
+	sink := appendSinkNodeWithTag(builder, bindCtx, read, tag)
+	builder.qry.Nodes[sink].RecursiveSink = true
+	builder.preserveSinkProjection[sink] = struct{}{}
+	source := builder.appendStep(sink)
+	for _, scan := range feedback {
+		builder.qry.Nodes[scan].SourceStep[0] = source
+	}
+	return source
+}
+
 // appendSelfReferCascadeSourceLocal builds the legacy DELETE recursive branch
 // after createQuery has already remapped the main query. Every expression uses
 // execution-local input positions; no later global-tag remap is available.
```

**File**: `pkg/sql/plan/build_replace_cascade.go` (added, +373/-0)
```diff
@@ -0,0 +1,373 @@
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
+package plan
+
+import (
+	"github.com/matrixorigin/matrixone/pkg/common/moerr"
+	"github.com/matrixorigin/matrixone/pkg/pb/plan"
+	"github.com/matrixorigin/matrixone/pkg/sql/internal/materialized"
+)
+
+type cascadeTable struct {
+	ref *ObjectRef
+	def *TableDef
+}
+
+type replaceCascadeGraph struct {
+	tables []cascadeTable
+	edges  map[uint64][]updateParentForeignKey
+}
+
+// Only cross-table cycles made entirely of CASCADE edges use snapshot closure.
+func (builder *QueryBuilder) findCyclicReplaceCascade(
+	bindCtx *BindContext, ref *ObjectRef, def *TableDef,
+) (*replaceCascadeGraph, error) {
+	if len(def.RefChildTbls) == 0 {
+		return nil, nil
+	}
+	if enabled, err := IsForeignKeyChecksEnabled(builder.compCtx); err != nil || !enabled {
+		return nil, err
+	}
+	tables := []cascadeTable{{ref, def}}
+	edges := make(map[uint64][]updateParentForeignKey)
+	active := make(map[uint64]bool)
+	var cycle, otherAction bool
+	var visit func(*TableDef) error
+	visit = func(table *TableDef) error {
+		active[table.TblId] = true
+		defer delete(active, table.TblId)
+		cols := make(map[uint64]struct{}, len(table.Cols))
+		for _, col := range table.Cols {
+			cols[col.ColId] = struct{}{}
+		}
+		children, err := builder.collectUpdateForeignKeyEdges(bindCtx, table, cols, false)
+		if err != nil {
+			return err
+		}
+		edges[table.TblId] = children
+		for _, edge := range children {
+			child := edge.childTableDef
+			if edge.fk.OnDelete != plan.ForeignKeyDef_CASCADE {
+				otherAction = true
+				continue
+			}
+			if active[child.TblId] && child.TblId != table.TblId {
+				cycle = true
+			}
+			if _, seen := edges[child.TblId]; !seen {
+				tables = append(tables, cascadeTable{edge.childObjRef, child})
+				if err := visit(child); err != nil {
+					return err
+				}
+			}
+		}
+		return nil
+	}
+	if err := visit(def); err != nil || !cycle || otherAction {
+		return nil, err
+	}
+	return &replaceCascadeGraph{tables: tables, edges: edges}, nil
+}
+
+func (builder *QueryBuilder) guardCyclicReplaceSource(bindCtx *BindContext, inputID int32) (int32, error) {
+	ctx := builder.GetContext()
+	count, err := BindFuncExprImplByPlanExpr(ctx, "count", []*Expr{makePlan2Int64ConstExprWithType(1)})
+	if err != nil {
+		return 0, err
+	}
+	tag := builder.genNewBindTag()
+	atMostOne, err := BindFuncExprImplByPlanExpr(ctx, "<=", []*Expr{
+		GetColExpr(count.Typ, tag, 0), makePlan2Int64ConstExprWithType(1),
+	})
+	if err != nil {
+		return 0, err
+	}
+	check, err := BindFuncExprImplByPlanExpr(ctx, "assert", []*Expr{
+		atMostOne,
+		makePlan2StringConstExprWithType("multi-row REPLACE on cyclic foreign key CASCADE"),
+		makePlan2StringConstExprWithType("unsupported_dml"),
+	})
+	if err != nil {
+		return 0, err
+	}
+
+	// Count at most two offered rows before defaults, auto-increment and
+	// conflict lookup. The whole partition must be read before any row passes.
+	// A separate LIMIT preserves pagination already bound on the source.
+	limited := builder.appendNode(&plan.Node{
+		NodeType: plan.Node_SORT, Children: []int32{inputID}, Limit: makePlan2Uint64ConstExprWithType(2),
+	}, bindCtx)
+	window := builder.appendNode(&plan.Node{
+		NodeType: plan.Node_WINDOW, Children: []int32{limited}, BindingTags: []int32{tag},
+		WinSpecList: []*Expr{{
+			Typ: count.Typ,
+			Expr: &plan.Expr_W{W: &plan.WindowSpec{
+				WindowFunc: count,
+				Name:       "count",
+				Frame: &plan.FrameClause{
+					Type:  plan.FrameClause_ROWS,
+					Start: &plan.FrameBound{Type: plan.FrameBound_PRECEDING, UnBounded: true},
+					End:   &plan.FrameBound{Type: plan.FrameBound_FOLLOWING, UnBounded: true},
+				},
+			}},
+		}},
+	}, bindCtx)
+	return builder.appendNode(&plan.Node{
+		NodeType: plan.Node_ASSERT, Children: []int32{window}, FilterList: []*Expr{check},
+	}, bindCtx), nil
+}
+
+// Discover (table ID, row ID) pairs before assigning one delete writer per table.
+func (builder *QueryBuilder) buildCyclicReplaceCascade(
+	bindCtx *BindContext, root *dmlPlanCtx, rootTag, replaceStep int32, graph *replaceCascadeGraph,
+) error {
+	tables, edges := graph.tables, graph.edges
+
+	// These streams feed both discovery and the writes that depend on it.
+	builder.qry.Nodes[builder.qry.Steps[root.sourceStep]].ExtraOptions = materialized.CTESinkOption
+	builder.qry.Nodes[builder.qry.Steps[replaceStep]].ExtraOptions = materialized.CTESinkOption
+	cteTag :=
```

**File**: `pkg/sql/plan/index_table_dml_test.go` (modified, +13/-13)
```diff
@@ -150,7 +150,7 @@ func TestAppendDedupAndMultiUpdateNodesForBindInsert_CompositeUniqueLockKeyMater
 	dmlCtx.tableDefs = []*planpb.TableDef{tableDef}
 
 	lastNodeID, colName2Idx, skipUniqueIdx, _, err := builder.initInsertReplaceStmt(
-		bindCtx, stmt.Rows, stmt.Columns, dmlCtx.objRefs[0], dmlCtx.tableDefs[0], false, false,
+		bindCtx, stmt.Rows, stmt.Columns, dmlCtx.objRefs[0], dmlCtx.tableDefs[0], false, false, false,
 	)
 	require.NoError(t, err)
 
@@ -190,7 +190,7 @@ func TestAppendDedupAndMultiUpdateNodesForBindInsert_SingleUniqueMissingCol(t *t
 	dmlCtx.tableDefs = []*planpb.TableDef{tableDef}
 
 	lastNodeID, colName2Idx, skipUniqueIdx, _, err := builder.initInsertReplaceStmt(
-		bindCtx, stmt.Rows, stmt.Columns, dmlCtx.objRefs[0], dmlCtx.tableDefs[0], false, false,
+		bindCtx, stmt.Rows, stmt.Columns, dmlCtx.objRefs[0], dmlCtx.tableDefs[0], false, false, false,
 	)
 	require.NoError(t, err)
 
@@ -223,7 +223,7 @@ func TestAppendDedupAndMultiUpdateNodesForBindInsert_CompositeUniqueMissingPartI
 	dmlCtx.tableDefs = []*planpb.TableDef{tableDef}
 
 	lastNodeID, colName2Idx, skipUniqueIdx, _, err := builder.initInsertReplaceStmt(
-		bindCtx, stmt.Rows, stmt.Columns, dmlCtx.objRefs[0], dmlCtx.tableDefs[0], false, false,
+		bindCtx, stmt.Rows, stmt.Columns, dmlCtx.objRefs[0], dmlCtx.tableDefs[0], false, false, false,
 	)
 	require.NoError(t, err)
 
@@ -264,7 +264,7 @@ func TestAppendDedupAndMultiUpdateNodesForBindInsert_CompositeUniqueMissingPartI
 	dmlCtx.tableDefs = []*planpb.TableDef{tableDef}
 
 	lastNodeID, colName2Idx, skipUniqueIdx, _, err := builder.initInsertReplaceStmt(
-		bindCtx, stmt.Rows, stmt.Columns, dmlCtx.objRefs[0], dmlCtx.tableDefs[0], false, false,
+		bindCtx, stmt.Rows, stmt.Columns, dmlCtx.objRefs[0], dmlCtx.tableDefs[0], false, false, false,
 	)
 	require.NoError(t, err)
 
@@ -303,7 +303,7 @@ func TestAppendDedupAndMultiUpdateNodesForBindInsert_SecondaryIndexMissingPart(t
 	dmlCtx.tableDefs = []*planpb.TableDef{tableDef}
 
 	lastNodeID, colName2Idx, skipUniqueIdx, _, err := builder.initInsertReplaceStmt(
-		bindCtx, stmt.Rows, stmt.Columns, dmlCtx.objRefs[0], dmlCtx.tableDefs[0], false, false,
+		bindCtx, stmt.Rows, stmt.Columns, dmlCtx.objRefs[0], dmlCtx.tableDefs[0], false, false, false,
 	)
 	require.NoError(t, err)
 
@@ -475,12 +475,12 @@ func TestBindReplaceWithUniqueSecondaryIndex(t *testing.T) {
 	require.True(t, hasUnique, "dept table is expected to have a unique secondary index")
 
 	lastNodeID, colName2Idx, skipUniqueIdx, _, err := builder.initInsertReplaceStmt(
-		bindCtx, stmt.Rows, stmt.Columns, dmlCtx.objRefs[0], dmlCtx.tableDefs[0], true, false,
+		bindCtx, stmt.Rows, stmt.Columns, dmlCtx.objRefs[0], dmlCtx.tableDefs[0], true, false, false,
 	)
 	require.NoError(t, err)
 
 	rootID, err := builder.appendDedupAndMultiUpdateNodesForBindReplace(
-		bindCtx, dmlCtx, lastNodeID, colName2Idx, skipUniqueIdx, nil,
+		bindCtx, dmlCtx, lastNodeID, colName2Idx, skipUniqueIdx, nil, nil,
 	)
 	require.NoError(t, err)
 	require.NotZero(t, rootID)
@@ -511,12 +511,12 @@ func TestBindReplaceWithCompositeUniqueIndex(t *testing.T) {
 	dmlCtx.tableDefs = []*planpb.TableDef{tableDef}
 
 	lastNodeID, colName2Idx, skipUniqueIdx, _, err := builder.initInsertReplaceStmt(
-		bindCtx, stmt.Rows, stmt.Columns, dmlCtx.objRefs[0], dmlCtx.tableDefs[0], true, false,
+		bindCtx, stmt.Rows, stmt.Columns, dmlCtx.objRefs[0], dmlCtx.tableDefs[0], true, false, false,
 	)
 	require.NoError(t, err)
 
 	rootID, err := builder.appendDedupAndMultiUpdateNodesForBindReplace(
-		bindCtx, dmlCtx, lastNodeID, colName2Idx, skipUniqueIdx, nil,
+		bindCtx, dmlCtx, lastNodeID, colName2Idx, skipUniqueIdx, nil, nil,
 	)
 	require.NoError(t, err)
 	require.NotZero(t, rootID)
@@ -546,14 +546,14 @@ func TestBindReplaceSkipsUniqueIndexForStaticNull(t *testing.T) {
 	require.True(t, tableDef.Indexes[0].Unique)
 
 	lastNodeID, colName2Idx, skipUniqueIdx, _, err := builder.initInsertReplaceStmt(
-		bindCtx, stmt.Rows, stmt.Columns, dmlCtx.objRefs[0], dmlCtx.tableDefs[0], true, false,
+		bindCtx, stmt.Rows, stmt.Columns, dmlCtx.objRefs[0], dmlCtx.tableDefs[0], true, false, false,
 	)
 	require.NoError(t, err)
 	require.Len(t, skipUniqueIdx, 1)
 	require.True(t, skipUniqueIdx[0], "unique index should be skipped when a UK part is static NULL")
 
 	rootID, err := builder.appendDedupAndMultiUpdateNodesForBindReplace(
-		bindCtx, dmlCtx, lastNodeID, colName2Idx, skipUniqueIdx, getIrregularIndexes(tableDef),
+		bindCtx, dmlCtx, lastNodeID, colName2Idx, skipUniqueIdx, getIrregularIndexes(tableDef), nil,
 	)
 	require.NoError(t, err)
 	require.NotZero(t, rootID)
@@ -608,14 +608,14 @@ func TestBindReplaceSkipsCompositeUniqueIndexForAnyStaticNull(t *testing.T) {
 			require.True(t, tableDef.Indexes[0].Unique)
 
 			lastNodeID, colName2Idx, skipUniqueIdx, _, err := builder.initInsertReplaceStmt(
-				bindCtx, stmt.Rows, stmt.Columns, dmlCtx.objRefs[0], dmlCtx.tableDefs[0], true, false,
+				bindCtx, stmt.Rows, stmt.Columns, dmlCtx.objRefs[0]
```

---

### Incident Patch 3: `625f83b4` (2026-12-13)
**Commit Message**: fix(shuffle): record the shuffle's blocking waits as wait time (#34512)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Fixes #34511

## What this PR does / why we need it:

A local shuffle's consumer blocks until its producer has a batch, but never recorded that wait. The idle time counted as active time, so `EXPLAIN ANALYZE` added it to the `timeConsumed` of the join or aggregate above the shuffle. On TPC-H SF100 Q21 the joins reported 34.1 s, where a CPU profile shows about 4.0 s. The same number feeds the statement's CPU time and CU.

- **Waits:** the operator's three blocking waits are now wait time: the local consumer (`callLocal`), a synchronous worker waiting for the other workers, and one waiting for room in the pool.
- **Producer work:** the producer goroutine's partitioning (key evaluation, hashing or range lookup, writing to the pool) was not measured; it was hidden in the consumer's wait. It is now timed and added to the shuffle's active time in `Reset`, after the producer has been joined, where its row counts are already merged. The 

**File**: `pkg/sql/colexec/shuffle/shuffle.go` (modified, +66/-17)
```diff
@@ -21,6 +21,7 @@ import (
 	"fmt"
 	"math"
 	"slices"
+	"time"
 
 	"github.com/matrixorigin/matrixone/pkg/common/hashmap/keycodec"
 	moerr "github.com/matrixorigin/matrixone/pkg/common/moerr"
@@ -31,6 +32,7 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/container/vector"
 	"github.com/matrixorigin/matrixone/pkg/pb/plan"
 	"github.com/matrixorigin/matrixone/pkg/sql/colexec"
+	"github.com/matrixorigin/matrixone/pkg/util/resource"
 	"github.com/matrixorigin/matrixone/pkg/vm"
 	routing "github.com/matrixorigin/matrixone/pkg/vm/engine/shuffle"
 	"github.com/matrixorigin/matrixone/pkg/vm/message"
@@ -164,6 +166,9 @@ func (shuffle *Shuffle) Call(proc *process.Process) (vm.CallResult, error) {
 
 func (shuffle *Shuffle) callSynchronous(proc *process.Process) (vm.CallResult, error) {
 	analyzer := shuffle.OpAnalyzer
+	defer func() {
+		process.StopAnalyzerWaitDuration(analyzer, shuffle.takeLockWait(), resource.WaitOther)
+	}()
 
 	// Put old buf back to pool after cleaning data
 	if shuffle.ctr.buf != nil {
@@ -172,9 +177,12 @@ func (shuffle *Shuffle) callSynchronous(proc *process.Process) (vm.CallResult, e
 		shuffle.ctr.buf = nil
 	}
 
-	getFull := shuffle.ctr.shufflePool.getAnyFullBatch
-	getLast := shuffle.ctr.shufflePool.getAnyStoppedBatch
-	wait := func() { shuffle.ctr.shufflePool.waitAnyBatchOrEnd(proc) }
+	getFull := func() *batch.Batch { return shuffle.ctr.shufflePool.getAnyFullBatch(&shuffle.ctr.lockWait) }
+	getLast := func() *batch.Batch { return shuffle.ctr.shufflePool.getAnyStoppedBatch(&shuffle.ctr.lockWait) }
+	wait := func() {
+		defer analyzer.WaitStop(time.Now())
+		shuffle.ctr.shufflePool.waitAnyBatchOrEnd(proc)
+	}
 
 	for {
 		result := vm.NewCallResult()
@@ -205,10 +213,7 @@ func (shuffle *Shuffle) callSynchronous(proc *process.Process) (vm.CallResult, e
 				result.Batch = tmpBat
 				return result, nil
 			}
-			select {
-			case <-spaceWaiter:
-			case <-shuffle.ctr.shufflePool.endingWaiter:
-			case <-proc.Ctx.Done():
+			if !shuffle.waitSpace(proc, spaceWaiter) {
 				return vm.CancelResult, nil
 			}
 			continue
@@ -274,42 +279,74 @@ func (shuffle *Shuffle) callSynchronous(proc *process.Process) (vm.CallResult, e
 	}
 }
 
+// waitSpace blocks until the pool has room for the pending batch or is ending.
+// It returns false when the pipeline is canceled.
+func (shuffle *Shuffle) waitSpace(proc *process.Process, spaceWaiter <-chan struct{}) bool {
+	defer shuffle.OpAnalyzer.WaitStop(time.Now())
+	select {
+	case <-spaceWaiter:
+	case <-shuffle.ctr.shufflePool.endingWaiter:
+	case <-proc.Ctx.Done():
+		return false
+	}
+	return true
+}
+
 // callLocal is the consumer half of the fixed-bucket local exchange. Its
 // producer runs independently, so bounded pool writes cannot prevent this
 // goroutine from draining its bucket, including when local shuffles nest.
 func (shuffle *Shuffle) callLocal(proc *process.Process) (vm.CallResult, error) {
+	// ctr.lockWait belongs to the producer goroutine.
+	var lockWait time.Duration
+	defer func() {
+		process.StopAnalyzerWaitDuration(shuffle.OpAnalyzer, lockWait, resource.WaitOther)
+	}()
 	shuffle.releasePreviousLocalBatch(proc)
 	shuffle.startLocalProducer(proc)
 
 	for {
-		if bat := shuffle.ctr.shufflePool.getFullBatch(shuffle.CurrentShuffleIdx); bat != nil {
+		if bat := shuffle.ctr.shufflePool.getFullBatch(shuffle.CurrentShuffleIdx, &lockWait); bat != nil {
 			return shuffle.returnLocalBatch(proc, bat, true)
 		}
 
 		if shuffle.ctr.shufflePool.allStop() {
 			if err := shuffle.ctr.shufflePool.terminalError(); err != nil {
 				return vm.CancelResult, err
 			}
-			if bat := shuffle.ctr.shufflePool.getStoppedBatch(shuffle.CurrentShuffleIdx); bat != nil {
+			if bat := shuffle.ctr.shufflePool.getStoppedBatch(shuffle.CurrentShuffleIdx, &lockWait); bat != nil {
 				return shuffle.returnLocalBatch(proc, bat, true)
 			}
 			return vm.CancelResult, nil
 		}
 
-		select {
-		case handoff := <-shuffle.ctr.directBatches:
+		handoff, stopped, err := shuffle.waitLocalBatch(proc)
+		if stopped {
+			return vm.CancelResult, err
+		}
+		if handoff.bat != nil {
 			shuffle.ctr.directAck = handoff.ack
 			return shuffle.returnLocalBatch(proc, handoff.bat, false)
-		case <-shuffle.ctr.shufflePool.batchWaiters[shuffle.CurrentShuffleIdx]:
-		case <-shuffle.ctr.shufflePool.endingWaiters[shuffle.CurrentShuffleIdx]:
-		case <-shuffle.ctr.consumerDone:
-			return vm.CancelResult, nil
-		case <-proc.Ctx.Done():
-			return vm.CancelResult, context.Cause(proc.Ctx)
 		}
 	}
 }
 
+// waitLocalBatch blocks until this bucket has a batch or the pool is ending.
+// The producer runs concurrently, so the time spent here is wait time, not
+// work of this operator. handoff is empty when the batch is in the pool.
+func (shuffle *Shuffle) waitLocalBatch(proc *process.Process) (handoff directHandoff, stopped bool, err error) {
+	defer shuffle.OpAnalyzer.WaitStop(time.Now())
+	select {
+	case handoff = <-shuffle.ctr.directBatches:
+	case <-shuffle.ctr.shufflePool.batchWai
```

**File**: `pkg/sql/colexec/shuffle/shuffle_test.go` (modified, +2/-2)
```diff
@@ -865,7 +865,7 @@ func TestEvalAndShuffleConstRoutesForeignBucketThroughPool(t *testing.T) {
 	require.NoError(t, err)
 	require.Nil(t, output)
 	require.Empty(t, arg.ctr.sels[0], "whole-bucket routing must not construct identity indices")
-	pooled := arg.ctr.shufflePool.getLastBatch(0)
+	pooled := arg.ctr.shufflePool.getLastBatch(0, nil)
 	require.NotNil(t, pooled)
 	require.Equal(t, int32(0), pooled.ShuffleIDX)
 	require.Equal(t, input.RowCount(), pooled.RowCount())
@@ -939,7 +939,7 @@ func TestEvalAndShuffleSingleBucketExpressionRoutesForeignBucketThroughPool(t *t
 	output, err := arg.evalAndShuffle(input, proc)
 	require.NoError(t, err)
 	require.Nil(t, output)
-	pooled := arg.ctr.shufflePool.getLastBatch(targetBucket)
+	pooled := arg.ctr.shufflePool.getLastBatch(targetBucket, nil)
 	require.NotNil(t, pooled)
 	require.Equal(t, targetBucket, pooled.ShuffleIDX)
 	require.Equal(t, input.RowCount(), pooled.RowCount())
```

**File**: `pkg/sql/colexec/shuffle/shufflepool.go` (modified, +41/-20)
```diff
@@ -19,6 +19,7 @@ import (
 	"math"
 	"sync"
 	"sync/atomic"
+	"time"
 	"unsafe"
 
 	"github.com/matrixorigin/matrixone/pkg/common/moerr"
@@ -746,8 +747,11 @@ func (sp *ShufflePool) publishReady(bucket int32, count int) {
 	}
 }
 
-func (sp *ShufflePool) getFullBatch(shuffleIDX int32) *batch.Batch {
-	sp.batchLocks[shuffleIDX].Lock()
+// The functions that take batches out of the pool add the time they were
+// blocked on bucket locks to lockWait, as tryWriteMode does.
+
+func (sp *ShufflePool) getFullBatch(shuffleIDX int32, lockWait *time.Duration) *batch.Batch {
+	sp.lockBucket(int(shuffleIDX), lockWait)
 	var bat *batch.Batch
 	if !sp.closed[shuffleIDX] {
 		bat = sp.popReadyBatchLocked(shuffleIDX)
@@ -759,7 +763,7 @@ func (sp *ShufflePool) getFullBatch(shuffleIDX int32) *batch.Batch {
 	return bat
 }
 
-func (sp *ShufflePool) getAnyFullBatch() *batch.Batch {
+func (sp *ShufflePool) getAnyFullBatch(lockWait *time.Duration) *batch.Batch {
 	if !sp.drainAll {
 		return nil
 	}
@@ -769,7 +773,7 @@ func (sp *ShufflePool) getAnyFullBatch() *batch.Batch {
 		case <-sp.anyBatchWaiter:
 		default:
 		}
-		bat := sp.popReadyBatch(bucket)
+		bat := sp.popReadyBatch(bucket, lockWait)
 		if len(sp.readyBuckets) > 0 {
 			sp.notifyAnyBatch()
 		}
@@ -779,8 +783,8 @@ func (sp *ShufflePool) getAnyFullBatch() *batch.Batch {
 	}
 }
 
-func (sp *ShufflePool) popReadyBatch(bucket int32) *batch.Batch {
-	sp.batchLocks[bucket].Lock()
+func (sp *ShufflePool) popReadyBatch(bucket int32, lockWait *time.Duration) *batch.Batch {
+	sp.lockBucket(int(bucket), lockWait)
 	bat := sp.popReadyBatchLocked(bucket)
 	sp.batchLocks[bucket].Unlock()
 	if bat == nil {
@@ -806,8 +810,8 @@ func (sp *ShufflePool) popReadyBatchLocked(bucket int32) *batch.Batch {
 	return bat
 }
 
-func (sp *ShufflePool) getLastBatch(shuffleIDX int32) *batch.Batch {
-	sp.batchLocks[shuffleIDX].Lock()
+func (sp *ShufflePool) getLastBatch(shuffleIDX int32, lockWait *time.Duration) *batch.Batch {
+	sp.lockBucket(int(shuffleIDX), lockWait)
 	defer sp.batchLocks[shuffleIDX].Unlock()
 	if sp.closed[shuffleIDX] {
 		return nil
@@ -823,28 +827,28 @@ func (sp *ShufflePool) getLastBatch(shuffleIDX int32) *batch.Batch {
 	return nil
 }
 
-func (sp *ShufflePool) getStoppedBatch(shuffleIDX int32) *batch.Batch {
+func (sp *ShufflePool) getStoppedBatch(shuffleIDX int32, lockWait *time.Duration) *batch.Batch {
 	// The caller's earlier ready check can race with the final publication.
 	// Once all producers stop, recheck ready batches before draining tails.
-	if bat := sp.getFullBatch(shuffleIDX); bat != nil {
+	if bat := sp.getFullBatch(shuffleIDX, lockWait); bat != nil {
 		return bat
 	}
-	return sp.getLastBatch(shuffleIDX)
+	return sp.getLastBatch(shuffleIDX, lockWait)
 }
 
-func (sp *ShufflePool) getAnyStoppedBatch() *batch.Batch {
+func (sp *ShufflePool) getAnyStoppedBatch(lockWait *time.Duration) *batch.Batch {
 	// Claim the ready token normally; getAnyLastBatch must not steal a full
 	// batch whose token another consumer has already claimed.
-	if bat := sp.getAnyFullBatch(); bat != nil {
+	if bat := sp.getAnyFullBatch(lockWait); bat != nil {
 		return bat
 	}
-	return sp.getAnyLastBatch()
+	return sp.getAnyLastBatch(lockWait)
 }
 
 // getLastPartialBatch claims only a non-ready tail. Full batches remain owned
 // by their ready queue tokens, including tokens already claimed by a consumer.
-func (sp *ShufflePool) getLastPartialBatch(shuffleIDX, producer int32) *batch.Batch {
-	sp.batchLocks[shuffleIDX].Lock()
+func (sp *ShufflePool) getLastPartialBatch(shuffleIDX, producer int32, lockWait *time.Duration) *batch.Batch {
+	sp.lockBucket(int(shuffleIDX), lockWait)
 	defer sp.batchLocks[shuffleIDX].Unlock()
 	bs := sp.batchSets[shuffleIDX][producer]
 	if bs.Length() == bs.ReadyCount() {
@@ -855,7 +859,7 @@ func (sp *ShufflePool) getLastPartialBatch(shuffleIDX, producer int32) *batch.Ba
 	return bat
 }
 
-func (sp *ShufflePool) getAnyLastBatch() *batch.Batch {
+func (sp *ShufflePool) getAnyLastBatch(lockWait *time.Duration) *batch.Batch {
 	producerLanes := uint32(max(1, int(sp.maxHolders)))
 	if sp.producerBatchMaxRows < objectio.BlockMaxRows {
 		producerLanes++ // include the shared same-provenance tail
@@ -868,7 +872,7 @@ func (sp *ShufflePool) getAnyLastBatch() *batch.Batch {
 		}
 		bucket := int32(idx / producerLanes)
 		producer := int32(idx % producerLanes)
-		if bat := sp.getLastPartialBatch(bucket, producer); bat != nil {
+		if bat := sp.getLastPartialBatch(bucket, producer, lockWait); bat != nil {
 			return bat
 		}
 	}
@@ -899,15 +903,32 @@ func (sp *ShufflePool) tryWrite(
 	startOffset int,
 	proc *process.Process,
 ) (nextPosition int, nextOffset int, wait <-chan struct{}, done bool, err error) {
-	return sp.tryWriteMode(srcBatch, sels, producer, startPosition, startOffset, false, proc)
+	return sp.tryWriteMode(srcBatch, sels, producer, startPosition, startOffset, false, nil, proc)
+}
+
+// lockBucket locks a bucket and adds the time it was blocked to lockWai
```

**File**: `pkg/sql/colexec/shuffle/shufflepool_rotation_test.go` (modified, +10/-10)
```diff
@@ -84,7 +84,7 @@ func TestShufflePoolRotatedMixedResume(t *testing.T) {
 				require.Equal(t, 4, offset)
 				require.NotNil(t, waiter)
 				physical := int32((1 + position) % 3)
-				consume(physical, sp.getFullBatch(physical))
+				consume(physical, sp.getFullBatch(physical, nil))
 				select {
 				case <-waiter:
 				default:
@@ -105,10 +105,10 @@ func TestShufflePoolRotatedMixedResume(t *testing.T) {
 			require.Zero(t, offset)
 			require.Nil(t, waiter)
 			for bucket := int32(0); bucket < 3; bucket++ {
-				for output := sp.getFullBatch(bucket); output != nil; output = sp.getFullBatch(bucket) {
+				for output := sp.getFullBatch(bucket, nil); output != nil; output = sp.getFullBatch(bucket, nil) {
 					consume(bucket, output)
 				}
-				if output := sp.getLastBatch(bucket); output != nil {
+				if output := sp.getLastBatch(bucket, nil); output != nil {
 					consume(bucket, output)
 				}
 				var want []int64
@@ -133,24 +133,24 @@ func TestShufflePoolWholeResumeKeepsPhysicalBucket(t *testing.T) {
 		got = append(got, vector.MustFixedColNoTypeCheck[int64](output.Vecs[0])...)
 		sp.discardBatch(output, proc.Mp())
 	}
-	position, offset, waiter, done, err := sp.tryWriteMode(input, nil, 1, 2, 0, true, proc)
+	position, offset, waiter, done, err := sp.tryWriteMode(input, nil, 1, 2, 0, true, nil, proc)
 	require.NoError(t, err)
 	for !done {
 		require.Equal(t, 2, position)
 		require.NotNil(t, waiter)
-		consume(sp.getFullBatch(2))
-		position, offset, waiter, done, err = sp.tryWriteMode(input, nil, 1, position, offset, true, proc)
+		consume(sp.getFullBatch(2, nil))
+		position, offset, waiter, done, err = sp.tryWriteMode(input, nil, 1, position, offset, true, nil, proc)
 		require.NoError(t, err)
 	}
-	for output := sp.getFullBatch(2); output != nil; output = sp.getFullBatch(2) {
+	for output := sp.getFullBatch(2, nil); output != nil; output = sp.getFullBatch(2, nil) {
 		consume(output)
 	}
-	if output := sp.getLastBatch(2); output != nil {
+	if output := sp.getLastBatch(2, nil); output != nil {
 		consume(output)
 	}
 	require.Equal(t, []int64{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13}, got)
 	for bucket := int32(0); bucket < 2; bucket++ {
-		require.Nil(t, sp.getFullBatch(bucket))
-		require.Nil(t, sp.getLastBatch(bucket))
+		require.Nil(t, sp.getFullBatch(bucket, nil))
+		require.Nil(t, sp.getLastBatch(bucket, nil))
 	}
 }
```

**File**: `pkg/sql/colexec/shuffle/shufflepool_test.go` (modified, +34/-34)
```diff
@@ -91,11 +91,11 @@ func TestShufflePoolStopDrainsReadyPublishedAfterEmptyRead(t *testing.T) {
 
 			var readReady, readStopped func() *batch.Batch
 			if tc.drainAll {
-				readReady = sp.getAnyFullBatch
-				readStopped = sp.getAnyStoppedBatch
+				readReady = func() *batch.Batch { return sp.getAnyFullBatch(nil) }
+				readStopped = func() *batch.Batch { return sp.getAnyStoppedBatch(nil) }
 			} else {
-				readReady = func() *batch.Batch { return sp.getFullBatch(0) }
-				readStopped = func() *batch.Batch { return sp.getStoppedBatch(0) }
+				readReady = func() *batch.Batch { return sp.getFullBatch(0, nil) }
+				readStopped = func() *batch.Batch { return sp.getStoppedBatch(0, nil) }
 			}
 
 			// The producer may publish its last full batch after this empty read
@@ -138,12 +138,12 @@ func TestShufflePoolDrainAllBucketsIsFair(t *testing.T) {
 	}
 
 	for expected := int32(0); expected < 3; expected++ {
-		bat := sp.getAnyLastBatch()
+		bat := sp.getAnyLastBatch(nil)
 		require.NotNil(t, bat)
 		require.Equal(t, expected, bat.ShuffleIDX)
 		bat.Clean(proc.Mp())
 	}
-	require.Nil(t, sp.getAnyLastBatch())
+	require.Nil(t, sp.getAnyLastBatch(nil))
 	sp.abort(proc.Mp())
 	require.Equal(t, int64(0), proc.Mp().CurrNB())
 }
@@ -217,7 +217,7 @@ func TestShufflePoolBoundsReadyBatchesAndResumes(t *testing.T) {
 	require.Equal(t, sp.readyLimit, sp.readyCount)
 
 	for !done {
-		first := sp.getAnyFullBatch()
+		first := sp.getAnyFullBatch(nil)
 		require.NotNil(t, first)
 		sp.discardBatch(first, proc.Mp())
 		select {
@@ -232,10 +232,10 @@ func TestShufflePoolBoundsReadyBatchesAndResumes(t *testing.T) {
 	require.True(t, done)
 	require.LessOrEqual(t, sp.readyCount, sp.readyLimit)
 
-	for bat := sp.getAnyFullBatch(); bat != nil; bat = sp.getAnyFullBatch() {
+	for bat := sp.getAnyFullBatch(nil); bat != nil; bat = sp.getAnyFullBatch(nil) {
 		sp.discardBatch(bat, proc.Mp())
 	}
-	last := sp.getAnyLastBatch()
+	last := sp.getAnyLastBatch(nil)
 	if last != nil {
 		sp.discardBatch(last, proc.Mp())
 	}
@@ -253,13 +253,13 @@ func TestShufflePoolWholeBucketResumesWithoutSelection(t *testing.T) {
 	require.True(t, sp.hold())
 	input := testutil.NewBatch([]types.Type{types.T_int64.ToType()}, false, objectio.BlockMaxRows*4, proc.Mp())
 	defer input.Clean(proc.Mp())
-	bucket, offset, waiter, done, err := sp.tryWriteMode(input, nil, 0, 0, 0, true, proc)
+	bucket, offset, waiter, done, err := sp.tryWriteMode(input, nil, 0, 0, 0, true, nil, proc)
 	require.NoError(t, err)
 	require.False(t, done)
 	require.Equal(t, objectio.BlockMaxRows*2, offset)
 	rows := 0
 	for !done {
-		ready := sp.getAnyFullBatch()
+		ready := sp.getAnyFullBatch(nil)
 		require.NotNil(t, ready)
 		rows += ready.RowCount()
 		sp.discardBatch(ready, proc.Mp())
@@ -268,14 +268,14 @@ func TestShufflePoolWholeBucketResumesWithoutSelection(t *testing.T) {
 		default:
 			t.Fatal("freeing a ready batch did not wake the range writer")
 		}
-		bucket, offset, waiter, done, err = sp.tryWriteMode(input, nil, 0, bucket, offset, true, proc)
+		bucket, offset, waiter, done, err = sp.tryWriteMode(input, nil, 0, bucket, offset, true, nil, proc)
 		require.NoError(t, err)
 	}
-	for ready := sp.getAnyFullBatch(); ready != nil; ready = sp.getAnyFullBatch() {
+	for ready := sp.getAnyFullBatch(nil); ready != nil; ready = sp.getAnyFullBatch(nil) {
 		rows += ready.RowCount()
 		sp.discardBatch(ready, proc.Mp())
 	}
-	if last := sp.getAnyLastBatch(); last != nil {
+	if last := sp.getAnyLastBatch(nil); last != nil {
 		rows += last.RowCount()
 		sp.discardBatch(last, proc.Mp())
 	}
@@ -320,14 +320,14 @@ func TestShufflePoolKeepsIndependentProducerTails(t *testing.T) {
 
 	require.Zero(t, sp.readyCount,
 		"switching producers must not publish their independent partial tails")
-	require.Nil(t, sp.getFullBatch(0))
+	require.Nil(t, sp.getFullBatch(0, nil))
 	for range inputs {
-		tail := sp.getLastBatch(0)
+		tail := sp.getLastBatch(0, nil)
 		require.NotNil(t, tail)
 		require.Equal(t, 2, tail.RowCount())
 		sp.discardBatch(tail, mp)
 	}
-	require.Nil(t, sp.getLastBatch(0))
+	require.Nil(t, sp.getLastBatch(0, nil))
 
 	fullSels := make([]int64, objectio.BlockMaxRows)
 	for producer, input := range inputs {
@@ -350,12 +350,12 @@ func TestShufflePoolKeepsIndependentProducerTails(t *testing.T) {
 	}
 	require.Equal(t, 2, sp.readyCount)
 	for range inputs {
-		output := sp.getFullBatch(0)
+		output := sp.getFullBatch(0, nil)
 		require.NotNil(t, output)
 		require.Equal(t, objectio.BlockMaxRows, output.RowCount())
 		sp.discardBatch(output, mp)
 	}
-	require.Nil(t, sp.getFullBatch(0))
+	require.Nil(t, sp.getFullBatch(0, nil))
 	require.Zero(t, sp.readyCount)
 }
 
@@ -373,9 +373,9 @@ func TestShufflePoolMatchingProducersCoalesce(t *testing.T) {
 			defer proc.Free()
 			sp := NewShufflePool(1, producers, tc.drainAll)
 			defer sp.abort(proc.Mp())
-			getFull := func() *batch.Batch { return sp.getFullBatch(0) }
+			getFull := func() *batch.Batch { return sp.getFullBatch(0, nil) }
 			if 
```

**File**: `pkg/sql/colexec/shuffle/types.go` (modified, +10/-0)
```diff
@@ -17,6 +17,7 @@ package shuffle
 import (
 	"context"
 	"sync"
+	"time"
 
 	"github.com/matrixorigin/matrixone/pkg/common/mpool"
 	"github.com/matrixorigin/matrixone/pkg/common/reuse"
@@ -116,6 +117,12 @@ type container struct {
 	producerDone    chan struct{}
 	producerRows    int64
 	producerSize    int64
+	// producerActive is the producer's own partitioning time. The analyzer
+	// belongs to the consumer goroutine, so Reset adds it after the join.
+	producerActive time.Duration
+	// lockWait is the time a local shuffle's producer, or a synchronous
+	// worker, was blocked on bucket locks, until takeLockWait accounts for it.
+	lockWait time.Duration
 
 	directBatches chan directHandoff
 	directAck     chan struct{}
@@ -236,6 +243,7 @@ func (shuffle *Shuffle) Reset(proc *process.Process, pipelineFailed bool, err er
 			stats := shuffle.OpAnalyzer.GetOpStats()
 			stats.InputRows += shuffle.ctr.producerRows
 			stats.InputSize += shuffle.ctr.producerSize
+			stats.TimeConsumed += int64(shuffle.ctr.producerActive)
 		}
 	} else if !pipelineFailed && err == nil {
 		shuffle.stopWritingOnce()
@@ -284,6 +292,8 @@ func (shuffle *Shuffle) Reset(proc *process.Process, pipelineFailed bool, err er
 	shuffle.ctr.producerDone = nil
 	shuffle.ctr.producerRows = 0
 	shuffle.ctr.producerSize = 0
+	shuffle.ctr.producerActive = 0
+	shuffle.ctr.lockWait = 0
 	shuffle.ctr.directBatches = nil
 	shuffle.ctr.directAck = nil
 	shuffle.ctr.consumerDone = nil
```

**File**: `pkg/sql/colexec/shuffle/wait_time_test.go` (added, +391/-0)
```diff
@@ -0,0 +1,391 @@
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
+package shuffle
+
+import (
+	"context"
+	"fmt"
+	"sync"
+	"testing"
+	"testing/synctest"
+	"time"
+
+	"github.com/stretchr/testify/require"
+
+	"github.com/matrixorigin/matrixone/pkg/common/bitmap"
+	"github.com/matrixorigin/matrixone/pkg/common/mpool"
+	"github.com/matrixorigin/matrixone/pkg/container/batch"
+	"github.com/matrixorigin/matrixone/pkg/container/types"
+	"github.com/matrixorigin/matrixone/pkg/container/vector"
+	"github.com/matrixorigin/matrixone/pkg/objectio"
+	"github.com/matrixorigin/matrixone/pkg/pb/plan"
+	"github.com/matrixorigin/matrixone/pkg/sql/colexec"
+	"github.com/matrixorigin/matrixone/pkg/testutil"
+	"github.com/matrixorigin/matrixone/pkg/util/resource"
+	"github.com/matrixorigin/matrixone/pkg/vm"
+	routing "github.com/matrixorigin/matrixone/pkg/vm/engine/shuffle"
+	"github.com/matrixorigin/matrixone/pkg/vm/process"
+)
+
+// The tests in this file run on synctest's fake clock. It advances only while
+// every goroutine is blocked, so each sleep below is the only elapsed time.
+
+// slowChild takes delay to produce each batch and the end of input.
+type slowChild struct {
+	*colexec.MockOperator
+	delay time.Duration
+}
+
+func (c *slowChild) Call(proc *process.Process) (vm.CallResult, error) {
+	time.Sleep(c.delay)
+	return c.MockOperator.Call(proc)
+}
+
+// slowKey is a key expression that takes delay to evaluate column 0. It
+// reports lockWait of that as time blocked on a bucket lock: a goroutine
+// blocked on a mutex would stop the fake clock.
+type slowKey struct {
+	colexec.ExpressionExecutor
+	shuffle         *Shuffle
+	delay, lockWait time.Duration
+}
+
+func (e *slowKey) Eval(_ *process.Process, bats []*batch.Batch, _ *bitmap.Bitmap) (*vector.Vector, error) {
+	time.Sleep(e.delay)
+	e.shuffle.ctr.lockWait += e.lockWait
+	return bats[0].Vecs[0], nil
+}
+
+func (e *slowKey) Free() {}
+
+// onFakeClock runs fn in a synctest bubble with n processes that share mp, and
+// checks that fn returned all memory. The processes' background services start
+// outside the bubble, which would otherwise wait for them; their pipeline
+// contexts belong to it.
+func onFakeClock(t *testing.T, n int, fn func(t *testing.T, mp *mpool.MPool, procs []*process.Process)) {
+	mp := mpool.MustNewZero()
+	parent := testutil.NewProcessWithOwnedMPool(t, "", mp)
+	defer parent.Free()
+	synctest.Test(t, func(t *testing.T) {
+		procs := make([]*process.Process, n)
+		for i := range procs {
+			procs[i] = parent.NewNoContextChildProc(0)
+			procs[i].BuildPipelineContext(parent.GetTopContext())
+			defer procs[i].Cancel(nil)
+		}
+		fn(t, mp, procs)
+	})
+	require.Zero(t, mp.CurrNB())
+}
+
+// keysForBucket returns n distinct int64 keys that hash to bucket.
+func keysForBucket(bucket, bucketNum uint64, n int) []int64 {
+	keys := make([]int64, 0, n)
+	for v := int64(0); len(keys) < n; v++ {
+		if routing.SimpleInt64HashToRange(uint64(v), bucketNum) == bucket {
+			keys = append(keys, v)
+		}
+	}
+	return keys
+}
+
+func newKeyBatch(mp *mpool.MPool, keys []int64) *batch.Batch {
+	bat := batch.NewWithSize(1)
+	bat.Vecs[0] = testutil.NewInt64Vector(len(keys), types.T_int64.ToType(), mp, false, nil, keys)
+	bat.SetRowCount(len(keys))
+	return bat
+}
+
+func newHashShuffle(bucketNum, idx int32, pool *ShufflePool, child vm.Operator) *Shuffle {
+	arg := NewArgument()
+	arg.BucketNum = bucketNum
+	arg.CurrentShuffleIdx = idx
+	arg.ShuffleType = int32(plan.ShuffleType_Hash)
+	arg.SetShufflePool(pool)
+	arg.AppendChild(child)
+	return arg
+}
+
+func drainRows(t *testing.T, arg *Shuffle, proc *process.Process) (rows int) {
+	for {
+		result, err := vm.Exec(arg, proc)
+		require.NoError(t, err)
+		if result.Batch == nil || result.Status == vm.ExecStop {
+			return rows
+		}
+		rows += result.Batch.RowCount()
+	}
+}
+
+// A local shuffle's consumer is idle while its producer runs the child, and
+// the producer's partitioning is the shuffle's only work.
+func TestLocalShuffleSeparatesWaitFromWork(t *testing.T) {
+	const childDelay, keyDelay, lockWait = time.Second, 5 * time.Second, 2 * time.Second
+
+	for _, tc := range []struct {
+		name   string
+		bucket uint64 // bucket of the input rows; the consumer drains bucket 0
+		rows   int
+	}{
+		{"direct handoff", 0, 4},
+		{"other bucket", 1, 0},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			onFakeClock(t, 1, func(t *testing.T, mp *mpool.MPool, procs [
```

#### Recent Merged Pull Requests:
- **PR #34553** (2026-12-13): test: cover grouped scalar correlations in aggregate arguments (@VioletQwQ-0)
- **PR #34552** (2026-12-13): test(fileservice): unblock publisher on assertion failure (@XuPeng-SH)
- **PR #34551** (closed): [4.2.9-hotfix] fix: reduce bulk insert fragmentation and improve range scans (backport #34236) (@LeftHandCold)
- **PR #34550** (closed): [4.2.9-hotfix] fix: preserve SUM semantics across join pushdown (backport #34206) (@LeftHandCold)
- **PR #34549** (2026-12-13): perf(plan, readutil): reduce repeated session analysis and PK filter test work (@XuPeng-SH)
- **PR #34546** (2026-12-13): fix(fileservice): avoid unbounded staging links on exclusive local writes (@LeftHandCold)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
