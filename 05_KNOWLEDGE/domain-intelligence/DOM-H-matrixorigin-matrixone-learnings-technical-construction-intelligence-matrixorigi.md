# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: matrixorigin-matrixone-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin-matrixone-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T14:47:55.405Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-matrixorigin-matrixone-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin-matrixone-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T14:47:55.405Z`  
> **Learning ID**: `LEARN-EVO-matrixorigin-matrixone-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), C (Market & Business Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin-matrixone-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source**: github ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Source Version**: `6302cd4e`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T14:47:45.779Z  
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
> **Harvest Timestamp**: 2026-12-02T14:47:45.773Z  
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
- **Issue #33685** (2026-12-02): **[4.2-dev] Stabilize lock and clone race tests**
  *Symptoms*: ## What type of PR is this?  - [ ] API-change - [ ] BUG - [ ] Improvement - [ ] Documentation - [ ] Feature - [x] Test and CI - [ ] Code Refactoring  ## Which issue(s) this PR fixes:  Fixes #33657  Related to #29165 and the [x86 race UT failures](https://github.com/matrixorigin/matrixone/actions/runs/46850647337/job/143403324427).  ## What this PR does / why we need it:  - Backport the deterministic duplicate-bind regression from #29171. Two transactions hold shared locks while competing callbacks deliver duplicate binds. The test still verifies table identity, no replacement or fencing, and successful subsequent locking and cleanup. - Run the mutable-tail restart case on two CNs with a test-owned data directory. Retain the cross-CN writes, restart, persisted data and transaction rollback assertions. The post-restart phase has its own deadline and refreshes the restarted CN's TN routing snapshot before beginning the write transaction. A deferred rollback covers assertion failures. Closing the private cluster and removing its directory replaces SQL teardown. - Run the system-catalog clone scenario through the connection pool with a separate cleanup deadline for each database. Cancelling one DROP can no longer close the connection used by subsequent view scenarios.  Local validation uses Go 1.26.4 on Linux x86_64 with the CI race flags. The three formerly failing tests and the affected fixture checks passed on the final revision. The full lockservice race suite passed. The dupl

- **Issue #33684** (2026-12-02): **Stabilize the LogService bootstrap recovery race test**
  *Symptoms*: ## What type of PR is this?  - [ ] API-change - [ ] BUG - [ ] Improvement - [ ] Documentation - [ ] Feature - [x] Test and CI - [ ] Code Refactoring  ## Which issue(s) this PR fixes:  Related to #33008. This stabilizes the bootstrap recovery regression test introduced by #33010.  ## What this PR does / why we need it:  The disk-backed `TestDynamicBootstrapRecoversLostRepliesWithTwoRaftVoters` requires both surviving voters to answer quorum checks. The fixture inherited a 10 ms Raft tick, which makes the quorum check interval 100 ms. In the failing race run, ticks queued up and the elected leader lost quorum after 106 ms. The append then timed out. [CI failure](https://github.com/matrixorigin/matrixone/actions/runs/46857803874/job/143379019055)  Use a 100 ms Raft tick in this fixture, matching the adjacent disk-backed recovery tests. The test still shuts down the third voter before replaying both lost bootstrap replies, then proves that each survivor can write a record and read the peer's record. The write/read polling keeps its 9 s deadline.  ### Validation  - The exact test passed 11 consecutive times under `-race` on two CPUs. - `go vet` and incremental SCA passed for `pkg/logservice`. - The full `pkg/logservice` race run passed, including the target test. 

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

### Incident Patch 1: `0f2e1996` (2026-12-02)
**Commit Message**: fix(merge): enforce aggregate TN-memory headroom at admission (#33244)

## What type of PR is this?

- [x] BUG
- [x] Improvement

## Which issue(s) this PR fixes:

Related to #33203. This is an OOM-risk mitigation, not a claim that the
incident's full allocation path is proven or that every OOM is
prevented.

## What this PR does / why we need it:

Merge candidate sizing already keeps a one-third margin against the TN
process-RSS-adjusted headroom, but the final `Acquire` only checked each
reservation against the full remaining headroom. Multiple candidates
gathered against one snapshot could collectively consume the margin. In
the MNL2 16-GiB DN incident, the Merge limit was 12 GiB and the logged
outstanding estimated reservations reached 8.312 GiB while RSS rose
rapidly; this motivates the aggregate guard but does not prove all RSS
growth was caused by Merge.

For the specialized Merge throttler, final CAS admission now uses
`floor(2/3 × max(0, limit − sampled process RSS)) − existing
reservations`. Rejected tasks do not execute or acquire ownership.
Ordinary throttlers and the raw `Available()` signal remain unchanged;
the rejection log now includes the actual admission-availabl

**File**: `pkg/common/rscthrottler/admission_concurrency_test.go` (modified, +27/-9)
```diff
@@ -94,17 +94,22 @@ func TestDefaultAdmissionBoundaries(t *testing.T) {
 		{"merge", 100, 200, 30, 10, 60, true},
 	} {
 		t.Run(tc.name, func(t *testing.T) {
-			for _, ask := range []int64{0, max(0, tc.avail-1), tc.avail, tc.avail + 1} {
+			admissionAvailable := tc.avail
+			if tc.merge {
+				headroom := max(int64(0), tc.limit-tc.rss)
+				admissionAvailable = max(int64(0), headroom/3*2+(headroom%3)*2/3-tc.reserved)
+			}
+			for _, ask := range []int64{0, max(0, admissionAvailable-1), admissionAvailable, admissionAvailable + 1} {
 				m := admissionFixture(tc.limit, tc.total, tc.rss, tc.reserved, tc.merge)
 				require.Equal(t, tc.avail, m.Available())
 				left, ok := m.Acquire(ask)
-				if ask <= tc.avail {
+				if ask <= admissionAvailable {
 					require.True(t, ok)
-					require.Equal(t, tc.avail-ask, left)
+					require.Equal(t, admissionAvailable-ask, left)
 					require.Equal(t, tc.reserved+ask, m.reserved.Load())
 				} else {
 					require.False(t, ok)
-					require.Equal(t, tc.avail, left)
+					require.Equal(t, admissionAvailable, left)
 					require.Equal(t, tc.reserved, m.reserved.Load())
 				}
 			}
@@ -160,26 +165,35 @@ func TestDefaultAdmissionExhaustedMemoryDoesNotWrap(t *testing.T) {
 		t.Run(map[bool]string{false: "physical", true: "merge"}[merge], func(t *testing.T) {
 			// A prior reservation may remain after RSS rises above the budget.
 			m := admissionFixture(math.MaxInt64, math.MaxInt64, 0, 0, merge)
-			_, ok := m.Acquire(math.MaxInt64)
+			initialAsk := int64(math.MaxInt64)
+			if merge {
+				initialAsk = initialAsk/3*2 + (initialAsk%3)*2/3
+			}
+			_, ok := m.Acquire(initialAsk)
 			require.True(t, ok)
 			m.limit.Store(100)
 			m.actualTotalMemory.Store(100)
 			for _, rss := range []int64{99, 100, 102} {
 				m.rss.Store(rss)
 				require.Zero(t, m.Available())
 				left, ok := m.Acquire(1)
-				if ok || left != 0 || m.reserved.Load() != math.MaxInt64 {
+				if ok || left != 0 || m.reserved.Load() != initialAsk {
 					t.Errorf("rss=%d: left=%d, granted=%t, reserved=%d", rss, left, ok, m.reserved.Load())
 				}
 			}
 
 			// Releasing the old reservation does not create capacity while RSS
 			// is above budget. Capacity returns when RSS falls below budget.
-			require.Zero(t, m.Release(math.MaxInt64))
+			require.Zero(t, m.Release(initialAsk))
 			left, ok := m.Acquire(1)
 			require.False(t, ok)
 			require.Zero(t, left)
-			m.rss.Store(99)
+			if merge {
+				// Two bytes of headroom admit one byte after the margin.
+				m.rss.Store(98)
+			} else {
+				m.rss.Store(99)
+			}
 			left, ok = m.Acquire(1)
 			require.True(t, ok)
 			require.Zero(t, left)
@@ -188,7 +202,11 @@ func TestDefaultAdmissionExhaustedMemoryDoesNotWrap(t *testing.T) {
 			require.True(t, ok)
 			require.Equal(t, int64(-1), left)
 			require.Equal(t, int64(2), m.reserved.Load())
-			require.Equal(t, int64(1), m.Release(2))
+			wantAvailable := int64(1)
+			if merge {
+				wantAvailable = 2 // Available reports raw headroom, not admission margin.
+			}
+			require.Equal(t, wantAvailable, m.Release(2))
 		})
 	}
 }
```

**File**: `pkg/common/rscthrottler/merge_aggregate_admission_test.go` (added, +149/-0)
```diff
@@ -0,0 +1,149 @@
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
+package rscthrottler
+
+import (
+	"math"
+	"sync"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+)
+
+func TestMergeAggregateAdmissionKeepsHeadroom(t *testing.T) {
+	// Use a fixed sampled RSS so the test exercises admission, not the host's
+	// own memory pressure or the one-second process sampling interval.
+	m := &memThrottler{}
+	m.options.specializedForMerge = true
+	m.limit.Store(90)
+	m.rss.Store(10)
+	m.lastRefresh.Store(math.MaxInt64)
+	m.mergeAvailDebounce.Store(math.MaxInt64)
+
+	// With 80 bytes of live headroom, the existing two-thirds safety margin
+	// must cover *all* concurrent Merge reservations, not each in isolation.
+	_, granted := m.Acquire(40)
+	require.True(t, granted)
+	left, granted := m.Acquire(14)
+	require.False(t, granted)
+	require.Equal(t, int64(13), left)
+	require.Equal(t, int64(40), m.reserved.Load())
+	left, granted = m.Acquire(13)
+	require.True(t, granted)
+	require.Zero(t, left)
+	_, granted = m.Acquire(1)
+	require.False(t, granted)
+	m.Release(13)
+
+	// Memory used by the rest of TN is part of the budget even before a Merge
+	// reservation changes; a denial must not own or release a grant.
+	m.rss.Store(50)
+	left, granted = m.Acquire(1)
+	require.False(t, granted)
+	require.Zero(t, left)
+	require.Equal(t, int64(40), m.reserved.Load())
+
+	m.Release(40)
+	left, granted = m.Acquire(26)
+	require.True(t, granted)
+	require.Zero(t, left)
+	m.Release(26)
+	require.Zero(t, m.reserved.Load())
+
+	// The aggregate margin is Merge-specific; ordinary throttlers still
+	// admit against their full available budget.
+	ordinary := &memThrottler{}
+	ordinary.limit.Store(90)
+	ordinary.rss.Store(10)
+	ordinary.actualTotalMemory.Store(90)
+	ordinary.lastRefresh.Store(math.MaxInt64)
+	_, granted = ordinary.Acquire(40)
+	require.True(t, granted)
+	_, granted = ordinary.Acquire(14)
+	require.True(t, granted)
+	ordinary.Release(54)
+}
+
+func TestMergeConcurrentAdmissionKeepsAggregateBound(t *testing.T) {
+	m := &memThrottler{}
+	m.options.specializedForMerge = true
+	m.limit.Store(90)
+	m.lastRefresh.Store(math.MaxInt64)
+	m.mergeAvailDebounce.Store(math.MaxInt64)
+
+	start := make(chan struct{})
+	results := make(chan bool, 2)
+	var wg sync.WaitGroup
+	for range 2 {
+		wg.Add(1)
+		go func() {
+			defer wg.Done()
+			<-start
+			_, granted := m.Acquire(40)
+			results <- granted
+		}()
+	}
+	close(start)
+	wg.Wait()
+	close(results)
+	grantedCount := 0
+	for granted := range results {
+		if granted {
+			grantedCount++
+		}
+	}
+	require.Equal(t, 1, grantedCount)
+	require.Equal(t, int64(40), m.reserved.Load())
+	m.Release(40)
+	require.Zero(t, m.reserved.Load())
+}
+
+func TestMergeAdmissionCASRetryAndRounding(t *testing.T) {
+	m := &memThrottler{}
+	m.options.specializedForMerge = true
+	m.limit.Store(90)
+	m.rss.Store(10)
+	m.lastRefresh.Store(math.MaxInt64)
+	m.mergeAvailDebounce.Store(math.MaxInt64)
+	observed := m.reserved.Load()
+	_, granted := m.Acquire(40)
+	require.True(t, granted)
+	_, granted, retry := m.tryAcquire(40, observed)
+	require.False(t, granted)
+	require.True(t, retry, "a stale reservation snapshot must retry after CAS contention")
+	_, granted = m.Acquire(40)
+	require.False(t, granted, "the retry must see the aggregate budget already consumed")
+	require.Equal(t, int64(40), m.reserved.Load())
+	m.Release(40)
+
+	for _, tc := range []struct {
+		headroom, budget int64
+	}{
+		{0, 0}, {1, 0}, {2, 1}, {3, 2},
+	} {
+		m := &memThrottler{}
+		m.options.specializedForMerge = true
+		m.limit.Store(tc.headroom)
+		m.lastRefresh.Store(math.MaxInt64)
+		m.mergeAvailDebounce.Store(math.MaxInt64)
+		left, granted := m.Acquire(tc.budget)
+		require.True(t, granted, "headroom=%d", tc.headroom)
+		require.Zero(t, left)
+		left, granted = m.Acquire(1)
+		require.False(t, granted, "headroom=%d", tc.headroom)
+		require.Zero(t, left)
+		m.Release(tc.budget)
+	}
+}
```

**File**: `pkg/common/rscthrottler/resource_throttler.go` (modified, +16/-4)
```diff
@@ -315,9 +315,9 @@ func (m *memThrottler) PrintUsage() {
 	)
 }
 
-// Acquire requires memory from memThrottler,
-// it returns (new available, true) if success, or
-// (available, false).
+// Acquire requires memory from memThrottler. Its returned availability is the
+// grantable admission budget; Merge's Available and Release still report raw
+// memory headroom before the aggregate safety margin.
 func (m *memThrottler) Acquire(ask int64) (int64, bool) {
 
 	m.Refresh()
@@ -338,6 +338,7 @@ func (m *memThrottler) Acquire(ask int64) (int64, bool) {
 			fmt.Sprintf("%s-Acquire", MemoryThrottlerLogHeader),
 			zap.String("err", "out of available"),
 			zap.String("ask", units.BytesSize(float64(ask))),
+			zap.String("admission-available", units.BytesSize(float64(left))),
 			zap.String("detail", m.String()),
 		)
 	}
@@ -447,7 +448,18 @@ func defaultAcquirePolicy(m *memThrottler, ask int64) (int64, bool) {
 // tryAcquire binds the availability check to the reservation committed by CAS.
 func (m *memThrottler) tryAcquire(ask, observed int64) (left int64, granted, retry bool) {
 	reserved := max(0, observed)
-	avail := m.availableForReserved(reserved)
+	var avail int64
+	if m.options.specializedForMerge {
+		// resourceAvailable keeps one third of the current TN headroom free
+		// when sizing an individual Merge task. Apply the same margin to
+		// the aggregate reservation at the final admission point, otherwise
+		// several tasks gathered against the same headroom can consume it all.
+		headroom := m.availableForReserved(0)
+		budget := headroom/3*2 + (headroom%3)*2/3
+		avail = max(0, budget-reserved)
+	} else {
+		avail = m.availableForReserved(reserved)
+	}
 	if !m.options.allowOutOfMemoryAcquire && avail < ask {
 		return avail, false, false
 	}
```

**File**: `pkg/tnservice/store_constructor_test.go` (modified, +2/-0)
```diff
@@ -67,6 +67,8 @@ func TestTNConstructorMetadataFailureRetiresOwners(t *testing.T) {
 		}
 	})
 	cfg := &Config{UUID: sid, DataDir: t.TempDir(), InStandalone: true}
+	cfg.ListenAddress = "unix://" + socketDir + "/txn.sock"
+	cfg.ServiceAddress = cfg.ListenAddress
 	cfg.LockService.ListenAddress = "unix://" + socketDir + "/lock.sock"
 	cfg.LockService.ServiceAddress = cfg.LockService.ListenAddress
 	owner, err := NewService(cfg, rt, metadataReadFailure{fs, sentinel}, func(value Service) { acquired = value.(*store) },
```

**File**: `pkg/vm/engine/tae/db/merge/executor.go` (modified, +30/-10)
```diff
@@ -16,7 +16,6 @@ package merge
 
 import (
 	"errors"
-	"slices"
 
 	"github.com/matrixorigin/matrixone/pkg/logutil"
 	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/catalog"
@@ -57,13 +56,9 @@ func (e *executor) executeFor(entry *catalog.TableEntry, task mergeTask) (succes
 		return
 	}
 
-	objs := make([]*catalog.ObjectEntry, 0, len(task.objs))
-
-	for _, obj := range task.objs {
-		objEntry, _ := entry.GetObjectByID(obj.ObjectName().ObjectId(), task.isTombstone)
-		if objEntry != nil {
-			objs = append(objs, objEntry)
-		}
+	objs, complete := resolveMergeTaskObjects(entry, task)
+	if !complete {
+		return false
 	}
 
 	for _, o := range objs {
@@ -72,7 +67,27 @@ func (e *executor) executeFor(entry *catalog.TableEntry, task mergeTask) (succes
 		}
 	}
 
-	return e.scheduleMergeObjects(slices.Clone(objs), entry, task.isTombstone, level, note, doneCB)
+	return e.scheduleMergeObjects(objs, entry, task.isTombstone, level, note, task.resolveNamedObjects, doneCB)
+}
+
+func resolveMergeTaskObjects(entry *catalog.TableEntry, task mergeTask) ([]*catalog.ObjectEntry, bool) {
+	objs := make([]*catalog.ObjectEntry, 0, len(task.objs))
+	for _, obj := range task.objs {
+		if obj == nil {
+			if task.resolveNamedObjects {
+				return nil, false
+			}
+			continue
+		}
+		objEntry, _ := entry.GetObjectByID(obj.ObjectName().ObjectId(), task.isTombstone)
+		if task.resolveNamedObjects && (objEntry == nil || objEntry.HasDropIntent()) {
+			return nil, false
+		}
+		if objEntry != nil {
+			objs = append(objs, objEntry)
+		}
+	}
+	return objs, true
 }
 
 func (e *executor) scheduleMergeObjects(
@@ -81,6 +96,7 @@ func (e *executor) scheduleMergeObjects(
 	isTombstone bool,
 	level int8,
 	note string,
+	requireComplete bool,
 	doneCB *taskObserver,
 ) (success bool) {
 	scopes := make([]model.ID, 0, len(mObjs))
@@ -89,7 +105,11 @@ func (e *executor) scheduleMergeObjects(
 	}
 	factory := func(ctx *tasks.Context, txn txnif.AsyncTxn) (tasks.Task, error) {
 		txn.GetMemo().IsFlushOrMerge = true
-		task, err := jobs.NewMergeObjectsTask(ctx,
+		create := jobs.NewMergeObjectsTask
+		if requireComplete {
+			create = jobs.NewMergeObjectsTaskExact
+		}
+		task, err := create(ctx,
 			txn,
 			mObjs,
 			e.rt,
```

**File**: `pkg/vm/engine/tae/db/merge/reservation_accounting_probe_test.go` (modified, +1132/-2)
```diff
@@ -18,16 +18,20 @@ import (
 	"context"
 	"fmt"
 	"iter"
+	"slices"
 	"sort"
 	"strings"
 	"testing"
 	"time"
 
+	"github.com/jonboulle/clockwork"
 	"github.com/matrixorigin/matrixone/pkg/common/mpool"
 	"github.com/matrixorigin/matrixone/pkg/container/types"
 	"github.com/matrixorigin/matrixone/pkg/objectio"
 	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/catalog"
 	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/mergesort"
+	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/options"
+	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/tables/jobs"
 	"github.com/stretchr/testify/assert"
 	"github.com/stretchr/testify/require"
 )
@@ -40,6 +44,35 @@ type reservationProbeDecision struct {
 	granted bool
 }
 
+type observedRetryClock struct {
+	*fakeClock
+	resets chan retryTimerReset
+}
+
+func (c *observedRetryClock) NewTimer(d time.Duration) clockwork.Timer {
+	return &observedRetryTimer{Timer: c.fakeClock.NewTimer(d), clock: c.fakeClock, resets: c.resets}
+}
+
+type retryTimerReset struct {
+	at    time.Time
+	delay time.Duration
+}
+
+type observedRetryTimer struct {
+	clockwork.Timer
+	clock  *fakeClock
+	resets chan<- retryTimerReset
+}
+
+func (t *observedRetryTimer) Reset(d time.Duration) bool {
+	ok := t.Timer.Reset(d)
+	select {
+	case t.resets <- retryTimerReset{at: t.clock.Now(), delay: d}:
+	default:
+	}
+	return ok
+}
+
 type reservationProbeRSC struct {
 	limit     int64
 	held      int64
@@ -295,9 +328,9 @@ func TestMergeReservationContinuesAfterDenial(t *testing.T) {
 	clock := newFakeClock()
 	rc := &reservationProbeRSC{limit: large * 3 / 2}
 	executor := &delayedCompletionExecutor{tasks: make(chan mergeTask, 3)}
-	sched := NewMergeScheduler(time.Hour, &dummyCatalogSource{initTables: []catalog.MergeTable{table}}, executor, clock)
+	sched := NewMergeScheduler(5*time.Second, &dummyCatalogSource{initTables: []catalog.MergeTable{table}}, executor, clock)
 	sched.PatchTestRscController(rc)
-	trigger := NewMMsgTaskTrigger(table).WithAssignedTasks([]mergeTask{
+	trigger := NewMMsgTaskTrigger(table).WithByUser(true).WithAssignedTasks([]mergeTask{
 		{objs: table.stats[:3]}, {objs: table.stats[3:6]}, {objs: table.stats[6:]},
 	})
 	sched.handleTaskTrigger(nil, trigger)
@@ -322,6 +355,17 @@ func TestMergeReservationContinuesAfterDenial(t *testing.T) {
 	first.doneCB.OnExecDone(nil)
 	require.Zero(t, rc.held)
 	require.Equal(t, []int64{small, large}, rc.releases)
+
+	clock.Advance(5 * time.Second)
+	sched.doSched(nil, supp.todo)
+	require.Len(t, executor.tasks, 1, "already submitted candidates must not run again")
+	retried := <-executor.tasks
+	t.Cleanup(func() { retried.doneCB.OnExecDone(nil) })
+	require.Equal(t, table.stats[3:6], retried.objs)
+	require.Equal(t, large, rc.held)
+	retried.doneCB.OnExecDone(nil)
+	require.Zero(t, rc.held)
+	require.Empty(t, supp.triggers)
 }
 
 type inlineCompletionExecutor struct {
@@ -387,3 +431,1089 @@ func TestMergeReservationInlineCompletion(t *testing.T) {
 	require.Zero(t, rc.held)
 	require.Equal(t, []int64{size, size, size}, rc.releases)
 }
+
+// The simulated RSS and reservations let gathering and aggregate admission
+// see different available budgets without relying on the test host's memory.
+type manualMergeAdmissionProbe struct {
+	*testRscController
+	budget    int64
+	decisions chan reservationProbeDecision
+}
+
+func (r *manualMergeAdmissionProbe) Acquire(ask int64) (int64, bool) {
+	available := max(0, r.budget-r.reserved.Load())
+	granted := ask <= available
+	if granted {
+		r.reserved.Add(ask)
+		available -= ask
+	}
+	select {
+	case r.decisions <- reservationProbeDecision{ask: ask, granted: granted}:
+	default:
+	}
+	return available, granted
+}
+
+func TestManualMergeAfterReservationDenial(t *testing.T) {
+	for _, tc := range []struct {
+		name    string
+		held    int64
+		expires bool
+	}{
+		{name: "budget_available"},
+		{name: "retry_after_release", held: 3 * mpool.GB},
+		{name: "bounded_retry", held: 3 * mpool.GB, expires: true},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			table := promotionTable(8904)
+			objs := []*objectio.ObjectStats{
+				newTestObjectStats(t, 1, 3, 300*mpool.MB, 2, 1, nil, 0),
+				newTestObjectStats(t, 2, 4, 300*mpool.MB, 2, 1, nil, 0),
+			}
+			const interval = 5 * time.Second
+			clock := newFakeClock()
+			rc := &manualMergeAdmissionProbe{
+				testRscController: newTestRscController(6 * mpool.GB),
+				budget:            4 * mpool.GB,
+				decisions:         make(chan reservationProbeDecision, 4),
+			}
+			rc.reserved.Store(tc.held)
+			estimate := int64(mergesort.EstimateMergeSizeWithBlockRows(
+				IterStats(objs), table.GetBlockMaxRows()))
+			require.True(t, resourceAvailable(estimate, rc), "both objects must pass gathering")
+			if tc.held != 0 {
+				require.Greater(t, estimate, rc.budget-tc.held, "final admission must deny the full task")
+			}
+
+			executor := &delayedCompletionExecutor{tasks: make(chan mergeTask, 2)}
+			sched := NewMergeScheduler(interval, &dummyCatalogSou
```

**File**: `pkg/vm/engine/tae/db/merge/scheduler.go` (modified, +404/-76)
```diff
@@ -43,29 +43,37 @@ import (
 const (
 	bigDataTaskCntThreshold   = 4
 	objectOpsTriggerThreshold = 5
+	manualMergeRetryWindow    = time.Minute
+	maxIdleMergeInterval      = 24 * time.Hour
+	// The deadline timer can fire a little late. Allow one final attempt, then
+	// expire retained candidates at the end of this bounded grace period.
+	manualMergeRetryGrace = 5 * time.Second
 )
 
 var ErrMergeSchedulerStopped = moerr.NewInternalErrorNoCtx("merge scheduler stopped")
 
 type mergeTask struct {
-	objs        []*objectio.ObjectStats
-	isTombstone bool
-	level       int8
-	note        string
-	oSize       int
-	eSize       int
-	doneCB      *taskObserver
+	objs                []*objectio.ObjectStats
+	resolveNamedObjects bool
+	isTombstone         bool
+	level               int8
+	note                string
+	oSize               int
+	eSize               int
+	doneCB              *taskObserver
 }
 
 type mergeSchedulerGeneration struct {
-	stopCh chan struct{}
-	ioChan chan *MMsg
+	stopCh              chan struct{}
+	ioChan              chan *MMsg
+	reservationReleased chan struct{}
 }
 
 func newMergeSchedulerGeneration() *mergeSchedulerGeneration {
 	return &mergeSchedulerGeneration{
-		stopCh: make(chan struct{}),
-		ioChan: make(chan *MMsg, 256),
+		stopCh:              make(chan struct{}),
+		ioChan:              make(chan *MMsg, 256),
+		reservationReleased: make(chan struct{}, 1),
 	}
 }
 
@@ -83,10 +91,13 @@ type MergeScheduler struct {
 	supps map[uint64]*todoSupporter
 
 	// control flow
-	allPaused  bool
-	generation atomic.Pointer[mergeSchedulerGeneration]
-	stopRecv   chan struct{}
-	stopped    atomic.Bool
+	allPaused   bool
+	generation  atomic.Pointer[mergeSchedulerGeneration]
+	lifecycleMu sync.Mutex // Start must not rearm the queue before Stop joins the old loop
+	stopRecv    chan struct{}
+	stopped     atomic.Bool
+	// Only tables with queued one-shot work need release notifications or retry timers.
+	pendingOneShots map[*todoSupporter]struct{}
 
 	msgChan      chan *MMsg
 	bootstrapMsg *MMsg
@@ -111,7 +122,8 @@ func NewMergeScheduler(
 		baseInterval: baseInterval,
 		executor:     executor,
 
-		supps: make(map[uint64]*todoSupporter),
+		supps:           make(map[uint64]*todoSupporter),
+		pendingOneShots: make(map[*todoSupporter]struct{}),
 
 		stopRecv: make(chan struct{}, 1),
 		msgChan:  make(chan *MMsg, 4096),
@@ -152,6 +164,8 @@ func (a *MergeScheduler) PatchTestRscController(rc rscthrottler.RSCThrottler) {
 }
 
 func (a *MergeScheduler) Stop() {
+	a.lifecycleMu.Lock()
+	defer a.lifecycleMu.Unlock()
 	if a.stopped.CompareAndSwap(false, true) {
 		generation := a.generation.Load()
 		if generation != nil {
@@ -162,6 +176,8 @@ func (a *MergeScheduler) Stop() {
 }
 
 func (a *MergeScheduler) Start() {
+	a.lifecycleMu.Lock()
+	defer a.lifecycleMu.Unlock()
 	if a.stopped.CompareAndSwap(true, false) {
 		generation := a.generation.Load()
 		select {
@@ -170,6 +186,9 @@ func (a *MergeScheduler) Start() {
 			a.generation.Store(generation)
 		default:
 		}
+		// A task from the previous generation may have completed while stopped.
+		// Recheck retained one-shot work before publishing the new loop.
+		a.handleReservationReleased()
 		if a.bootstrapMsg != nil {
 			generation.ioChan <- &MMsg{
 				Kind:       a.bootstrapMsg.Kind,
@@ -223,9 +242,26 @@ func (a *MergeScheduler) taskObserverFactory(
 	return &taskObserver{f: func() {
 		supp.DoneTask()
 		rc.Release(int64(size))
+		a.notifyReservationReleased()
 	}}
 }
 
+func (a *MergeScheduler) notifyReservationReleased() {
+	if a.stopped.Load() {
+		return
+	}
+	generation := a.generation.Load()
+	if generation == nil {
+		return
+	}
+	// A single wake rechecks all waiters. Completion may run inline while
+	// the scheduler is submitting work, even with a full command queue.
+	select {
+	case generation.reservationReleased <- struct{}{}:
+	default:
+	}
+}
+
 type taskObserver struct {
 	mu        sync.Mutex
 	admitted  bool
@@ -337,8 +373,9 @@ var DefaultTrigger = &MMsgTaskTrigger{
 }
 
 type MMsgTaskTrigger struct {
-	expire time.Time
-	byUser bool
+	expire     time.Time
+	retryUntil time.Time // final scheduled check for already gathered, denied one-shot tasks
+	byUser     bool
 
 	table catalog.MergeTable
 
@@ -364,6 +401,7 @@ type MMsgTaskTrigger struct {
 func (b *MMsgTaskTrigger) Clone() *MMsgTaskTrigger {
 	return &MMsgTaskTrigger{
 		expire:       b.expire,
+		retryUntil:   b.retryUntil,
 		byUser:       b.byUser,
 		table:        b.table,
 		l0:           b.l0.Clone(),
@@ -389,6 +427,8 @@ func (b *MMsgTaskTrigger) String() string {
 	var buf bytes.Buffer
 	if !b.expire.IsZero() {
 		buf.WriteString(fmt.Sprintf("expire{%s}", time.Until(b.expire).Round(time.Second)))
+	} else if !b.retryUntil.IsZero() {
+		buf.WriteString(fmt.Sprintf("retry-until{%s}", b.retryUntil.Format(time.RFC3339)))
 	}
 	if b.l0 != nil {
 		if buf.Len() > 0 {
@@ -484,10 +524,11 @@ func (b *MMsgTaskTrigger) WithAssignedTasks(tasks []mergeTask) *MMsgTaskTrigger
 /
```

**File**: `pkg/vm/engine/tae/db/test/db_test.go` (modified, +12/-4)
```diff
@@ -3029,12 +3029,13 @@ func TestMergeBlocksIntoMultipleObjects(t *testing.T) {
 		assert.NoError(t, txn.Commit(context.Background()))
 	}
 
+	var original *catalog.ObjectEntry
 	{
 		t.Log("************split one object into two objects************")
 
 		txn, rel = tae.GetRelation()
-		obj := testutil.GetOneObject(rel).GetMeta().(*catalog.ObjectEntry)
-		objHandle, err := rel.GetObject(obj.ID(), false)
+		original = testutil.GetOneObject(rel).GetMeta().(*catalog.ObjectEntry)
+		objHandle, err := rel.GetObject(original.ID(), false)
 		assert.NoError(t, err)
 
 		objsToMerge := []*catalog.ObjectEntry{objHandle.GetMeta().(*catalog.ObjectEntry)}
@@ -3086,8 +3087,15 @@ func TestMergeBlocksIntoMultipleObjects(t *testing.T) {
 		testutil.CheckAllColRowsByScan(t, rel, 10, true)
 
 		objsToMerge := []*catalog.ObjectEntry{objHandle1.GetMeta().(*catalog.ObjectEntry), objHandle2.GetMeta().(*catalog.ObjectEntry)}
-		task, err := jobs.NewMergeObjectsTask(nil, txn, objsToMerge, tae.Runtime, 0, false)
-		assert.NoError(t, err)
+		// The split retired the original entry after it was captured. A named
+		// merge must reject the whole set even when its first input is live.
+		stale := []*catalog.ObjectEntry{objsToMerge[0], original}
+		task, err := jobs.NewMergeObjectsTaskExact(nil, txn, stale, tae.Runtime, 0, false)
+		require.True(t, moerr.IsMoErrCode(err, moerr.ErrInvalidInput), "got %v", err)
+		require.Nil(t, task)
+
+		task, err = jobs.NewMergeObjectsTaskExact(nil, txn, objsToMerge, tae.Runtime, 0, false)
+		require.NoError(t, err)
 		assert.NoError(t, task.OnExec(context.Background()))
 		assert.NoError(t, txn.Commit(context.Background()))
 		{
```

---

### Incident Patch 2: `25785843` (2026-12-02)
**Commit Message**: IVF: preserve qualifying NULL vectors and distinguish signed-zero primary keys in Top-K (#33597)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Addresses #33586 and #33587 on `main`. Both issues also track `4.2-dev`;
this PR does not backport either fix. Fixes #33610 on main.

## What this PR does / why we need it:

Both failures silently change business rows even when the returned count
is correct. An unhinted Top-2 over documents awaiting an embedding used
to select IDs `[1,3]` instead of `[2,1]`. Filtered IVF over two distinct
stored floating keys used to select the same business record twice
(`[0,0]` instead of `[0,1]`). In both cases a successful `INSERT …
SELECT` could commit the wrong IDs.

- **NULL embeddings.** A synchronous IVF index contains no entry for
NULL embeddings. For ordinary distance ordering where those rows are
still eligible, combine the IVF candidates with eligible NULL rows from
the same base snapshot **before** final ordering/pagination. The extra
scan keeps the original predicates, uses object/block NULL-count
filtering

**File**: `docs/design/20261028-index-ignored-rows.md` (modified, +13/-0)
```diff
@@ -213,6 +213,19 @@ so they do not distort the centroids or the int8/uint8 bounds.
 
 **Search vectors.** A query vector the index cannot store is rejected with the same error.
 
+**IVF-Flat relational Top-K.** `MAX_BAD_RECORDS` controls index admission, not
+which rows an unoptimized SQL sort may evaluate. If the planner does not find an
+IVF rewrite (for example, a membership-filtered derived Top-K under its own
+consumer sort), keep its existing relational sort and propagate SQL distance
+errors. A recognized tolerant async IVF rewrite that falls back to qualify rows
+before pagination or preserve SQL NULL ordering retains the existing IVF
+treatment only of current, storage-rejected rows whose SQL scores overflow.
+It still ranks finite scores and retains NULL scores. This fallback's internal
+predicate may run on peer CNs: as for other pipeline expressions, the
+[shutdown-upgrade contract](physical-index-access.md#ownership-failure-and-compatibility)
+requires the same binary on every executing CN. No persisted index format or
+worker capability gate changes.
+
 **Asynchronous build.** It writes the index in statements that commit one at a time, so a build
 stopped by the limit keeps the entries and ignored rows written before it stopped; REINDEX starts
 both over.
```

**File**: `pkg/common/docfilter/exact_keys.go` (modified, +86/-13)
```diff
@@ -30,16 +30,17 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/container/vector"
 )
 
-// exactKeys retains immutable key bytes and one globally sorted, chunked row
-// directory. The directory avoids copying variable-width keys or creating a
-// whole-build Vector. Two-level binary search probes one complete exact set.
+// exactKeys retains one globally sorted, chunked directory of key addresses,
+// or of raw bits for serialized float row identities. Two-level binary search
+// probes one complete exact set without creating a whole-build vector.
 type exactKeys struct {
-	keys    *keycodec.KeyPayload
-	views   []vector.Vector
-	rows    [][]uint64
-	typ     types.Type
-	refs    refs.Count
-	release func()
+	keys             *keycodec.KeyPayload
+	views            []vector.Vector
+	rows             [][]uint64
+	typ              types.Type
+	serialFloatProbe types.T
+	refs             refs.Count
+	release          func()
 }
 
 func (f *exactKeys) value(address uint64) []byte {
@@ -72,6 +73,21 @@ func NewExactKeys(ctx context.Context, keys *keycodec.KeyPayload, typ types.Type
 	if keys == nil || !types.MembershipKeyTypeCompatible(keys.Type().Oid, typ.Oid) || (!keycodec.SupportsExactRawRuntimeFilter(typ.Oid) && typ.Oid != types.T_float32 && typ.Oid != types.T_float64) {
 		return nil, moerr.NewInvalidInputNoCtx("docfilter: unsupported exact key domain")
 	}
+	return newExactKeys(ctx, keys, typ, 0, admission)
+}
+
+// NewExactSerialFloatKeys probes fixed-width float keys against a payload of
+// SERIAL(float) results. Unlike SQL float equality, this domain distinguishes
+// signed zero and NaN payloads. IVF uses it to filter stored row identities.
+func NewExactSerialFloatKeys(ctx context.Context, keys *keycodec.KeyPayload, probeType types.T, admission MemoryAdmission) (MembershipFilter, error) {
+	if keys == nil || keys.Type().Oid != types.T_varchar || keys.Type().Charset != types.CharsetBinary ||
+		(probeType != types.T_float32 && probeType != types.T_float64) { // typeswitch:partial the raw-bit codec below only decodes FLOAT and DOUBLE keys.
+		return nil, moerr.NewInvalidInputNoCtx("docfilter: invalid serialized float key domain")
+	}
+	return newExactKeys(ctx, keys, keys.Type(), probeType, admission)
+}
+
+func newExactKeys(ctx context.Context, keys *keycodec.KeyPayload, typ types.Type, serialFloatProbe types.T, admission MemoryAdmission) (MembershipFilter, error) {
 	n, parts := keys.Rows(), uint64(keys.ChunkCount())
 	rowParts := (n + 8191) / 8192
 	// Include Go allocation rounding and both descriptor directories. Scratch
@@ -85,7 +101,7 @@ func NewExactKeys(ctx context.Context, keys *keycodec.KeyPayload, typ types.Type
 	if err != nil {
 		return nil, err
 	}
-	f := &exactKeys{keys: keys, typ: typ, release: release}
+	f := &exactKeys{keys: keys, typ: typ, serialFloatProbe: serialFloatProbe, release: release}
 	if !keys.Retain() {
 		if release != nil {
 			release()
@@ -108,6 +124,22 @@ func NewExactKeys(ctx context.Context, keys *keycodec.KeyPayload, typ types.Type
 	}
 	f.views = make([]vector.Vector, keys.ChunkCount())
 	runs := make([][]uint64, len(f.views))
+	compareRows := func(a, b uint64) int { return f.compare(f.value(a), f.value(b)) }
+	var packedWidth int
+	var packedTag byte
+	if serialFloatProbe != 0 {
+		// Determine the exact single-field layout from the existing serializer.
+		// A different tuple shape must not look like a valid membership set.
+		var buf [9]byte
+		p := types.NewPackerWithFixedBuffer(buf[:])
+		if serialFloatProbe == types.T_float32 {
+			p.EncodeFloat32(0)
+		} else {
+			p.EncodeFloat64(0)
+		}
+		packedWidth, packedTag = len(p.GetBuf()), p.GetBuf()[0]
+		compareRows = cmp.Compare[uint64]
+	}
 	part := 0
 	err = keys.VisitEncoded(ctx, func(data []byte) error {
 		v := &f.views[part]
@@ -116,11 +148,30 @@ func NewExactKeys(ctx context.Context, keys *keycodec.KeyPayload, typ types.Type
 		}
 		run := make([]uint64, 0, v.Length())
 		for row := 0; row < v.Length(); row++ {
-			if !v.IsNull(uint64(row)) && !f.notJoinable(v.GetRawBytesAt(row)) {
+			if v.IsNull(uint64(row)) {
+				continue
+			}
+			value := v.GetRawBytesAt(row)
+			if serialFloatProbe != 0 {
+				// Decode once on build, instead of allocating or comparing in the
+				// packed domain for every persisted/in-memory candidate probe.
+				if len(value) != packedWidth || value[0] != packedTag {
+					return moerr.NewInvalidInputNoCtx("docfilter: malformed serialized float key")
+				}
+				x, _, err := types.UnpackNthElement(value, 0)
+				if err != nil {
+					return err
+				}
+				if serialFloatProbe == types.T_float32 {
+					run = append(run, uint64(math.Float32bits(x.(float32))))
+				} else {
+					run = append(run, math.Float64bits(x.(float64)))
+				}
+			} else if !f.notJoinable(value) {
 				run = append(run, uint64(part)<<13|uint64(row))
 			}
 		}
-		slices.SortFunc(run, func(a, b uint64) int { return f.compare(f.value(a), f.value(b)) })
+		slices.SortFunc(run, compareRows)
 		runs[part]
```

**File**: `pkg/common/docfilter/exact_keys_test.go` (modified, +123/-0)
```diff
@@ -15,6 +15,7 @@
 package docfilter
 
 import (
+	"bytes"
 	"context"
 	"fmt"
 	"math"
@@ -109,3 +110,125 @@ func TestExactKeysFloatNullAndCancellation(t *testing.T) {
 	require.ErrorIs(t, err, context.Canceled)
 	require.ElementsMatch(t, admission.acquired, admission.released)
 }
+
+func TestExactSerialFloatKeysPreserveStoredIdentity(t *testing.T) {
+	for _, tc := range []struct {
+		typ  types.T
+		bits [4]uint64 // +0, -0, and two different NaN payloads
+	}{
+		{types.T_float32, [4]uint64{0, 0x80000000, 0x7fc00001, 0x7fc00002}},
+		{types.T_float64, [4]uint64{0, 0x8000000000000000, 0x7ff8000000000001, 0x7ff8000000000002}},
+	} {
+		t.Run(tc.typ.String(), func(t *testing.T) {
+			ctx := context.Background()
+			mp := mpool.MustNewZero()
+			packedType := types.T_varchar.ToType()
+			packedType.Charset = types.CharsetBinary
+			keys := vector.NewVec(packedType, mp)
+			defer keys.Free(mp)
+			var scratch [9]byte
+			packer := types.NewPackerWithFixedBuffer(scratch[:])
+			// The candidate's raw FLOAT/DOUBLE bytes and the producer's SERIAL(pk)
+			// representation are deliberately different inputs to the same filter.
+			for _, i := range []int{1, 2} {
+				packer.Reset()
+				if tc.typ == types.T_float32 {
+					packer.EncodeFloat32(math.Float32frombits(uint32(tc.bits[i])))
+				} else {
+					packer.EncodeFloat64(math.Float64frombits(tc.bits[i]))
+				}
+				require.NoError(t, vector.AppendBytes(keys, packer.GetBuf(), false, mp))
+			}
+			data, err := keys.MarshalBinary()
+			require.NoError(t, err)
+			payload, err := keycodec.NewKeyPayload(ctx, [][]byte{data}, 0, nil)
+			require.NoError(t, err)
+			defer payload.Release()
+			f, err := NewExactSerialFloatKeys(ctx, payload, tc.typ, nil)
+			require.NoError(t, err)
+			defer f.Free()
+			require.True(t, f.Exact())
+			for i, bits := range tc.bits {
+				raw := types.EncodeFixed(bits)
+				if tc.typ == types.T_float32 {
+					raw = types.EncodeFixed(uint32(bits))
+				}
+				require.Equalf(t, i == 1 || i == 2, f.Test(raw), "stored bits: %x", bits)
+				require.Zero(t, testing.AllocsPerRun(10, func() { f.Test(raw) }))
+			}
+			require.False(t, f.Test([]byte{0}), "wrong physical width")
+		})
+	}
+}
+
+func TestExactSerialFloatKeysAcrossChunksAndMalformed(t *testing.T) {
+	ctx := context.Background()
+	mp := mpool.MustNewZero()
+	packedType := types.T_varchar.ToType()
+	packedType.Charset = types.CharsetBinary
+	encodeChunk := func(t *testing.T, rows int, key func(int) []byte) []byte {
+		t.Helper()
+		v := vector.NewVec(packedType, mp)
+		defer v.Free(mp)
+		for i := range rows {
+			require.NoError(t, vector.AppendBytes(v, key(i), false, mp))
+		}
+		data, err := v.MarshalBinary()
+		require.NoError(t, err)
+		return data
+	}
+	var scratch [9]byte
+	packer := types.NewPackerWithFixedBuffer(scratch[:])
+	encodeBits := func(bits uint64) []byte {
+		packer.Reset()
+		packer.EncodeFloat64(math.Float64frombits(bits))
+		return packer.GetBuf()
+	}
+	const n = keycodec.KeyChunkRows
+	const negativeZero = uint64(1) << 63
+	t.Run("mixed chunks", func(t *testing.T) {
+		// Sort and merge reversed unsigned values, then cross the output chunk
+		// boundary with the raw sign bit and a negative normal value.
+		second := []uint64{negativeZero, 1, math.Float64bits(-1)}
+		chunks := [][]byte{
+			encodeChunk(t, n, func(i int) []byte { return encodeBits(uint64(2 * (n - i))) }),
+			encodeChunk(t, len(second), func(i int) []byte { return encodeBits(second[i]) }),
+		}
+		keys, err := keycodec.NewKeyPayload(ctx, chunks, 0, nil)
+		require.NoError(t, err)
+		defer keys.Release()
+		f, err := NewExactSerialFloatKeys(ctx, keys, types.T_float64, nil)
+		require.NoError(t, err)
+		defer f.Free()
+		for bits := uint64(1); bits <= 2*n; bits++ {
+			require.Equal(t, bits == 1 || bits&1 == 0, f.Test(types.EncodeFixed(bits)))
+		}
+		for _, bits := range second {
+			require.True(t, f.Test(types.EncodeFixed(bits)))
+		}
+		require.False(t, f.Test(types.EncodeFixed(uint64(0))))
+	})
+
+	t.Run("malformed key releases admission", func(t *testing.T) {
+		badTag := bytes.Clone(encodeBits(1))
+		badTag[0] = 0xff
+		data := encodeChunk(t, 3, func(i int) []byte {
+			if i == 1 {
+				return badTag
+			}
+			return encodeBits(uint64(i))
+		})
+		released := 0
+		keys, err := keycodec.NewKeyPayload(ctx, [][]byte{data}, 0, func() { released++ })
+		require.NoError(t, err)
+		admission := &recordingMemoryAdmission{grant: true}
+		f, err := NewExactSerialFloatKeys(ctx, keys, types.T_float64, admission)
+		keys.Release()
+		require.ErrorContains(t, err, "malformed serialized float key")
+		require.Nil(t, f)
+		require.Equal(t, 1, released)
+		require.NotEmpty(t, admission.acquired)
+		require.ElementsMatch(t, admission.acquired, admission.released)
+	})
+	require.Zero(t, mp.CurrNB())
+}
```

**File**: `pkg/sql/plan/apply_indices.go` (modified, +14/-12)
```diff
@@ -6922,24 +6922,26 @@ func hintedIndexContainsQualifyingRows(index *plan.IndexDef, node *plan.Node) bo
 		if !ok || position < 0 || int(position) >= len(node.TableDef.Cols) {
 			return false
 		}
-		column := node.TableDef.Cols[position]
-		if column.Typ.NotNullable && (column.Default == nil || !column.Default.NullAbility) {
-			continue
-		}
-		proven := false
-		for _, filter := range node.FilterList {
-			if filterRejectsTargetNull(filter, node.BindingTags[0], position) {
-				proven = true
-				break
-			}
-		}
-		if !proven {
+		if !scanColumnProvenNonNull(node, position) {
 			return false
 		}
 	}
 	return true
 }
 
+func scanColumnProvenNonNull(scan *plan.Node, position int32) bool {
+	column := scan.TableDef.Cols[position]
+	if column.Typ.NotNullable && (column.Default == nil || !column.Default.NullAbility) {
+		return true
+	}
+	for _, filter := range scan.FilterList {
+		if filterRejectsTargetNull(filter, scan.BindingTags[0], position) {
+			return true
+		}
+	}
+	return false
+}
+
 func filterRejectsTargetNull(expr *plan.Expr, tag, position int32) bool {
 	fn := expr.GetF()
 	if fn == nil || fn.Func == nil {
```

**File**: `pkg/sql/plan/apply_indices_ivfflat.go` (modified, +319/-49)
```diff
@@ -42,14 +42,17 @@ type ivfIndexContext struct {
 	partType        plan.Type
 	pkPos           int32
 	pkType          plan.Type
+	quantization    string
 	lossyEntries    bool
 	nThread         int64
 	nProbe          int64
 	totalLists      int64
 	pushdownEnabled bool
 
-	// Auto mode support.
-	isAutoMode bool // Whether in auto mode
+	isAutoMode bool
+	// Ordinary ORDER BY must retain NULL rows even when session settings
+	// choose ANN. Explicit BY RANK opts into the existing candidate semantics.
+	preserveSQLNulls bool
 }
 
 // shouldUseForceMode determines if force mode (full table scan) should be used
@@ -329,6 +332,97 @@ func removeIvfCandidateImpliedNotNullFilter(
 	return remaining, removed
 }
 
+func (builder *QueryBuilder) buildIvfNullCandidateScan(scan *plan.Node, partPos int32, limit, runtimeQuery *plan.Expr) (*plan.Node, error) {
+	// Inherit the source table and snapshot, but never its ANN row-lookup
+	// narrowing. A row filter proves membership, and its block-filter copy
+	// skips persisted objects and blocks with no NULL values.
+	nullScan := DeepCopyNode(scan)
+	builder.rebindScanNode(nullScan)
+	col := nullScan.TableDef.Cols[partPos]
+	ref := GetColExpr(col.Typ, nullScan.BindingTags[0], partPos)
+	ref.GetCol().Name = col.Name
+	predicate, err := BindFuncExprImplByPlanExpr(builder.GetContext(), "isnull", []*plan.Expr{ref})
+	if err != nil {
+		return nil, err
+	}
+	if runtimeQuery != nil {
+		// Bind this at execution, not preparation. A NULL search vector
+		// makes every qualifying row's distance NULL; IVF emits none.
+		payload := DeepCopyExpr(runtimeQuery)
+		payload.Typ.NotNullable = false // Its vector type was copied from the indexed column.
+		queryNull, err := BindFuncExprImplByPlanExpr(builder.GetContext(), "isnull", []*plan.Expr{payload})
+		if err != nil {
+			return nil, err
+		}
+		if scanColumnProvenNonNull(scan, partPos) {
+			predicate = queryNull
+		} else {
+			predicate, err = BindFuncExprImplByPlanExpr(builder.GetContext(), "or", []*plan.Expr{queryNull, predicate})
+			if err != nil {
+				return nil, err
+			}
+		}
+	}
+	nullScan.FilterList = append([]*plan.Expr{predicate}, nullScan.FilterList...)
+	if builder.optimizerHints == nil || builder.optimizerHints.blockFilter != 2 {
+		blockPredicate := DeepCopyExpr(predicate)
+		blockPredicate.CandidateFilter = true // Retain the independent metadata filter at stats recalculation.
+		nullScan.BlockFilterList = append([]*plan.Expr{blockPredicate}, nullScan.BlockFilterList...)
+	}
+	nullScan.Limit, nullScan.Offset = DeepCopyExpr(limit), nil
+	nullScan.NarrowScan = false
+	return nullScan, nil
+}
+
+const ivfNullCandidateUnionOption = "ivfflat_null_candidates"
+
+// appendIvfNullCandidateUnion adds a disjoint set of eligible base rows to
+// the IVF candidates. All NULL scores tie; LIMIT+OFFSET rows
+// suffice regardless of NULL ordering. Only the outer sort owns pagination.
+func (builder *QueryBuilder) appendIvfNullCandidateUnion(
+	ctx *BindContext, annRoot int32, indexScan, nullScan *plan.Node, pkPos int32, includeColumns []string,
+) (int32, int32) {
+	nullID := builder.appendNode(nullScan, ctx)
+	cols := indexScan.TableDef.Cols
+	left, right, output := make([]*plan.Expr, len(cols)), make([]*plan.Expr, len(cols)), make([]*plan.Expr, len(cols))
+	leftTag, rightTag, outputTag := builder.genNewBindTag(), builder.genNewBindTag(), builder.genNewBindTag()
+	for i, col := range cols {
+		pos := int32(i)
+		left[i] = GetColExpr(col.Typ, indexScan.BindingTags[0], pos)
+		output[i] = GetColExpr(col.Typ, leftTag, pos)
+	}
+	right[0] = GetColExpr(cols[0].Typ, nullScan.BindingTags[0], pkPos)
+	scoreType := cols[1].Typ
+	scoreType.NotNullable = false
+	right[1] = &plan.Expr{Typ: scoreType, Expr: &plan.Expr_Lit{Lit: &plan.Literal{Isnull: true}}}
+	for i, name := range includeColumns {
+		pos := nullScan.TableDef.Name2ColIndex[name]
+		right[2+i] = GetColExpr(cols[2+i].Typ, nullScan.BindingTags[0], pos)
+	}
+	annID := builder.appendNode(&plan.Node{
+		NodeType: plan.Node_PROJECT, Children: []int32{annRoot}, BindingTags: []int32{leftTag}, ProjectList: left,
+	}, ctx)
+	nullID = builder.appendNode(&plan.Node{
+		NodeType: plan.Node_PROJECT, Children: []int32{nullID}, BindingTags: []int32{rightTag}, ProjectList: right,
+	}, ctx)
+	builder.addNameByColRef(outputTag, indexScan.TableDef)
+	return builder.appendNode(&plan.Node{
+		NodeType: plan.Node_UNION_ALL, Children: []int32{annID, nullID}, BindingTags: []int32{outputTag}, ProjectList: output,
+		ExtraOptions: ivfNullCandidateUnionOption,
+	}, ctx), outputTag
+}
+
+// resultColumnSourceFromIvfNullCandidateUnion follows the exact base scan
+// projection. Both sides source non-score columns from the same table and
+// score has no storage-column lineage. Ordinary SQL unions do not promise
+// either property, so they must not inherit this metadata rule.
+func resultColumnSourceFromIvfNullCandidateUnion(query *plan.Query, node *plan.Node, ref *plan.ColRef, visited map[int32]bool) *res
```

**File**: `pkg/sql/plan/apply_indices_ivfflat_rounds_test.go` (modified, +174/-1)
```diff
@@ -24,7 +24,7 @@ import (
 	"github.com/stretchr/testify/require"
 )
 
-func ivfRoundsPlanFixture(t *testing.T, sql string) *plan.Query {
+func ivfRoundsPlanFixture(t *testing.T, sql string, configure ...func(*customMockCompilerContext, *plan.TableDef)) *plan.Query {
 	t.Helper()
 	ctx := newVectorJoinMockCtx(t)
 	table := newVectorJoinTableDef(false, true)
@@ -40,6 +40,9 @@ func ivfRoundsPlanFixture(t *testing.T, sql string) *plan.Query {
 		ctx.tables[def.IndexTableName] = &plan.TableDef{Name: def.IndexTableName, TblId: uint64(960 + len(table.Indexes))}
 		ctx.objects[def.IndexTableName] = &plan.ObjectRef{SchemaName: "tpch", ObjName: def.IndexTableName}
 	}
+	for _, setup := range configure {
+		setup(ctx, table)
+	}
 	ctx.tables[table.Name] = table
 	ctx.objects[table.Name] = &plan.ObjectRef{SchemaName: "tpch", ObjName: table.Name, Obj: int64(table.TblId)}
 	statements, err := mysql.Parse(ctx.GetContext(), sql, 1)
@@ -48,9 +51,179 @@ func ivfRoundsPlanFixture(t *testing.T, sql string) *plan.Query {
 	defer statements[0].Free()
 	p, err := BuildPlan(ctx, statements[0], false, nil)
 	require.NoError(t, err)
+	if prepared := p.GetDcl().GetPrepare(); prepared != nil {
+		return prepared.Plan.GetQuery()
+	}
 	return p.GetQuery()
 }
 
+func TestIvfflatAsyncPreparedNotNullVector(t *testing.T) {
+	q := ivfRoundsPlanFixture(t, `prepare p from 'select id from ivf_rounds
+		order by l2_distance(v,cast(? as vecf32(2))) limit 3'`, func(_ *customMockCompilerContext, table *plan.TableDef) {
+		for _, index := range table.Indexes {
+			index.IndexAlgoParams = `{"async":"true","max_bad_records":"2","op_type":"vector_l2_ops","lists":"4"}`
+		}
+	})
+	union := findNodeUnder(q, q.Steps[0], plan.Node_UNION_ALL)
+	require.NotNil(t, union, "a NULL binding must still admit eligible base rows")
+	require.NotNil(t, findNodeUnder(q, union.Children[0], plan.Node_INDEX_SEARCH_SCAN), "valid bindings retain IVF")
+	require.Nil(t, findReachableSemiJoin(q, union.Children[0]), "the NOT NULL schema already proves the branches are disjoint")
+}
+
+func TestIvfflatPreparedMembershipFallbackDomain(t *testing.T) {
+	const query = "select id from ivf_rounds where id in (select id from eligible) order by l2_distance(v,cast(? as vecf32(2))) limit 3"
+	for _, tc := range []struct {
+		name, params, rank string
+		guard              bool
+	}{
+		{"tolerant", `"async":"true","max_bad_records":"2",`, "", true},
+		{"strict", `"async":"true",`, "", false},
+		{"synchronous", "", "", false},
+		{"explicit force", `"async":"true","max_bad_records":"2",`, " by rank with option ''mode=force''", false},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			q := ivfRoundsPlanFixture(t, "prepare p from '"+query+tc.rank+"'", func(ctx *customMockCompilerContext, tbl *plan.TableDef) {
+				for _, index := range tbl.Indexes {
+					index.IndexAlgoParams = "{" + tc.params + `"op_type":"vector_l2_ops","lists":"4"}`
+				}
+				eligible := DeepCopyTableDef(tbl, true)
+				eligible.Name, eligible.TblId, eligible.Indexes = "eligible", 999, nil
+				ctx.tables[eligible.Name] = eligible
+				ctx.objects[eligible.Name] = &plan.ObjectRef{SchemaName: "tpch", ObjName: eligible.Name, Obj: 999}
+			})
+			var guardCount func(int32) int
+			guardCount = func(id int32) int {
+				n := q.Nodes[id]
+				count := countExprFunctionCalls(n.FilterList, "mo_ivf_exact_rankable") + countExprFunctionCalls(n.OnList, "mo_ivf_exact_rankable")
+				for _, child := range n.Children {
+					count += guardCount(child)
+				}
+				return count
+			}
+			require.Equal(t, tc.guard, guardCount(q.Steps[0]) > 0)
+		})
+	}
+}
+
+func TestIvfflatOrdinaryTopKPreservesNullableCandidates(t *testing.T) {
+	for _, tc := range []struct {
+		name, where, rank                                   string
+		pre, domain, nullable, nullBranch, useIndex, covers bool
+		asyncParams                                         string
+	}{
+		{name: "covering", nullable: true, nullBranch: true, useIndex: true, covers: true},
+		{name: "residual", where: "where category=1", domain: true, nullable: true, nullBranch: true, useIndex: true},
+		{name: "session prefilter", where: "where category=1", pre: true, domain: true, nullable: true, nullBranch: true, useIndex: true},
+		{name: "NULL excluded by predicate", where: "where v is not null", nullable: true, useIndex: true},
+		{name: "NULL excluded by comparison", where: "where l2_distance(v,'[0,0]')<5", nullable: true, useIndex: true},
+		{name: "NULL excluded by schema", useIndex: true, covers: true},
+		{name: "explicit rank", nullable: true, rank: "by rank with option 'mode=post'", useIndex: true},
+		{name: "volatile filter", where: "where rand()<0.5", nullable: true},
+		{name: "async nullable exact sort", nullable: true, asyncParams: `{"async":"true","op_type":"vector_l2_ops","lists":"4"}`},
+		{name: "async ignored records", nullable: true, nullBranch: true, domain: true, useIndex: true, asyncParams: `{"async":"true","max_bad_records":"2","op_type":"vector_l2_ops","lists":"
```

**File**: `pkg/sql/plan/apply_indices_scalar_vector.go` (modified, +12/-2)
```diff
@@ -36,7 +36,7 @@ func (builder *QueryBuilder) scalarVectorContext(proj *plan.Node) (*vectorSortCo
 	scan := builder.directScanWithVectorIndex(builder.qry.Nodes[join.Children[0]])
 	provider := builder.qry.Nodes[join.Children[1]]
 	if scan == nil || !builder.isSingleRowVectorProvider(provider) || !builder.scalarVectorProviderSafe(provider) ||
-		!builder.adaptiveVectorReplaySafe(proj.NodeId) {
+		!builder.vectorReplaySafe(proj.NodeId, true) {
 		return nil, nil
 	}
 	fn := sort.OrderBy[0].Expr.GetF()
@@ -58,6 +58,15 @@ func (builder *QueryBuilder) scalarVectorContext(proj *plan.Node) (*vectorSortCo
 	}, join
 }
 
+// INSERT SELECT can introduce cast_assign even for a constant output tag.
+// Only the DML owner's lossless integer literal proof is safe to replay;
+// do not waive assignment diagnostics for a parameter or an arbitrary row.
+func scalarVectorSafeAssignmentLiteral(e *plan.Expr) bool {
+	f := e.GetF()
+	return f != nil && f.Func.GetObjName() == "cast_assign" && len(f.Args) == 2 &&
+		f.Args[1].GetT() != nil && integerLiteralFitsAssignmentTarget(f.Args[0], e.Typ)
+}
+
 func (builder *QueryBuilder) scalarVectorProviderSafe(node *plan.Node) bool {
 	for _, expr := range node.FilterList {
 		if containsVolatileFunction(expr) {
@@ -191,7 +200,8 @@ func (builder *QueryBuilder) applyScalarVectorIndex(nodeID int32) (int32, error)
 
 func (builder *QueryBuilder) scalarVectorHasAccessPath(root int32) bool {
 	node := builder.qry.Nodes[root]
-	if node.NodeType == plan.Node_INDEX_SEARCH_SCAN || node.NodeType == plan.Node_FUNCTION_SCAN {
+	if node.NodeType == plan.Node_INDEX_SEARCH_SCAN || node.NodeType == plan.Node_FUNCTION_SCAN ||
+		(node.NodeType == plan.Node_FILTER && node.ExtraOptions == ivfGuardedExactFilter) {
 		return true
 	}
 	for _, child := range node.Children {
```

**File**: `pkg/sql/plan/apply_indices_scalar_vector_test.go` (modified, +32/-1)
```diff
@@ -27,12 +27,31 @@ import (
 	"github.com/stretchr/testify/require"
 )
 
+func TestScalarVectorAssignmentLiteral(t *testing.T) {
+	sourceType := plan.Type{Id: int32(types.T_int64)}
+	target := plan.Type{Id: int32(types.T_int8)}
+	for _, tc := range []struct {
+		source *plan.Expr
+		safe   bool
+	}{
+		{MakePlan2Int64ConstExprWithType(1), true},
+		{MakePlan2Int64ConstExprWithType(128), false},
+		{GetColExpr(sourceType, 1, 0), false},
+		{&plan.Expr{Typ: sourceType, Expr: &plan.Expr_P{P: &plan.ParamRef{Pos: 0}}}, false},
+	} {
+		cast, err := makePlan2CastExprWithName(context.Background(), tc.source, target, "cast_assign")
+		require.NoError(t, err)
+		require.True(t, ContainsVolatileFunction(cast), "keep general replay rules unchanged")
+		require.Equal(t, tc.safe, scalarVectorSafeAssignmentLiteral(cast))
+	}
+}
+
 func scalarVectorPlanFixture(t *testing.T, sql string) *plan.Query {
 	t.Helper()
 	return scalarVectorPlanFixtureForIndex(t, sql, false)
 }
 
-func scalarVectorPlanFixtureForIndex(t *testing.T, sql string, hnsw bool) *plan.Query {
+func scalarVectorPlanFixtureForIndex(t *testing.T, sql string, hnsw bool, indexParams ...string) *plan.Query {
 	t.Helper()
 	ctx := newVectorJoinMockCtx(t)
 	table := newVectorJoinTableDef(false, false)
@@ -41,6 +60,8 @@ func scalarVectorPlanFixtureForIndex(t *testing.T, sql string, hnsw bool) *plan.
 	table.Cols[0].Typ.Width = 255
 	table.Cols[0].Typ.NotNullable = true
 	table.Cols[1].Typ = plan.Type{Id: int32(types.T_array_float64), Width: 3}
+	table.Name2ColIndex["business"] = int32(len(table.Cols))
+	table.Cols = append(table.Cols, &plan.ColDef{Name: "business", Typ: plan.Type{Id: int32(types.T_int32)}})
 	index := newVectorJoinIvfIndex()
 	if hnsw {
 		table.Cols[0].Typ = plan.Type{Id: int32(types.T_int64), NotNullable: true}
@@ -51,6 +72,9 @@ func scalarVectorPlanFixtureForIndex(t *testing.T, sql string, hnsw bool) *plan.
 		def.TableExist = true
 		if !hnsw {
 			def.IndexAlgoParams = `{"op_type":"vector_l2_ops","lists":"1"}`
+			if len(indexParams) > 0 {
+				def.IndexAlgoParams = indexParams[0]
+			}
 		}
 		table.Indexes = append(table.Indexes, def)
 		ctx.tables[def.IndexTableName] = &plan.TableDef{Name: def.IndexTableName, TblId: uint64(910 + len(table.Indexes))}
@@ -102,6 +126,11 @@ func scalarVectorPlanHasIndex(q *plan.Query) bool {
 }
 
 func TestScalarVectorQueryIndexPublicPlan(t *testing.T) {
+	t.Run("residual_qualifies_before_limit", func(t *testing.T) {
+		q := scalarVectorPlanFixture(t, `select id from scalar_vector_items where business = 1 order by l2_distance(v,
+			(select v from scalar_vector_provider where id='ref')) limit 20`)
+		require.False(t, scalarVectorPlanHasIndex(q), "a bounded candidate prefix cannot qualify a residual after ranking")
+	})
 	t.Run("prepared_limit", func(t *testing.T) {
 		q := scalarVectorPlanFixture(t, `prepare p from 'select id from scalar_vector_items order by l2_distance(v,
 			(select v from scalar_vector_items ref where ref.id=?)) limit ?'`)
@@ -127,6 +156,8 @@ func TestScalarVectorQueryIndexPublicPlan(t *testing.T) {
 		root := q.Nodes[q.Steps[0]]
 		require.Equal(t, plan.Node_VECTOR_QUERY_TOP, root.NodeType)
 		require.Len(t, root.Children, 3)
+		require.NotNil(t, findNodeUnder(q, root.Children[1], plan.Node_UNION_ALL), "a bound non-NULL query vector still ranks eligible NULL source vectors")
+		require.Nil(t, findNodeUnder(q, root.Children[2], plan.Node_UNION_ALL), "a NULL or absent query vector retains the original exact ranking path")
 		require.Equal(t, int32(1), root.ProjectList[0].GetCol().RelPos)
 		copy := DeepCopyQuery(q)
 		require.Equal(t, root.VectorQuerySourceId, copy.Nodes[copy.Steps[0]].VectorQuerySourceId)
```

---

### Incident Patch 3: `18c31fcf` (2026-12-01)
**Commit Message**: fix: reconcile DML foreign key actions by row (#33601)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [x] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [x] Code Refactoring

## Which issue(s) this PR fixes:

Fixes #33595
Fixes #33572
Fixes #33535
Fixes #33513
Fixes #33500

## What this PR does / why we need it:

Multi-table DELETE skipped child actions by table ID. The recursive
planner could also generate competing writes for the same row, and
UPDATE IGNORE could send a candidate to FK actions before deciding
whether to skip it.

- Exclude the exact explicit child rows when checking RESTRICT or
finding additional CASCADE targets. Preserve affected-row counts for the
explicit writers.
- Resolve cascade deletes before building recursive updates. Filter rows
owned by a delete and merge overlapping ON DELETE SET NULL assignments
by row ID.
- Delete old regular index keys and build replacement keys from the
resolved row image. Retain NULL components in serialized secondary keys,
including keys with a primary key suffix.
- Bind UPDATE IGNORE foreign-key checks and actions to the rows each
writable target accepts after its primary and unique key checks.

#

**File**: `pkg/sql/plan/bind_replace.go` (modified, +0/-1)
```diff
@@ -1344,7 +1344,6 @@ func (builder *QueryBuilder) appendDedupAndMultiUpdateNodesForBindReplace(
 		delCtx.tableDef = actionTableDef
 		delCtx.sourceStep = actionStep
 		delCtx.rowIdPos = int(tableDef.Name2ColIndex[catalog.Row_ID])
-		delCtx.allDelTableIDs = map[uint64]struct{}{tableDef.TblId: {}}
 		delCtx.skipTargetDelete = true
 		err := buildDeletePlans(builder.compCtx, builder, bindCtx, delCtx)
 		putDmlPlanCtx(delCtx)
```

**File**: `pkg/sql/plan/bind_update.go` (modified, +46/-21)
```diff
@@ -457,22 +457,18 @@ func (builder *QueryBuilder) bindUpdate(stmt *tree.Update, bindCtx *BindContext,
 		return 0, err
 	}
 	targetAliases := make([]string, len(dmlCtx.tableDefs))
+	updatedTargetCount := 0
 	for i, updateCol2Expr := range dmlCtx.updateCol2Expr {
 		if len(updateCol2Expr) > 0 {
 			targetAliases[i] = dmlCtx.aliases[i]
+			updatedTargetCount++
 		}
 	}
 	if err = validateUpdateTargetSubqueries(
 		builder.compCtx, stmt, dmlCtx.objRefs, dmlCtx.tableDefs, targetAliases,
 	); err != nil {
 		return 0, err
 	}
-	updatedTargetCount := 0
-	for i := range dmlCtx.aliases {
-		if len(dmlCtx.updateCol2Expr[i]) > 0 {
-			updatedTargetCount++
-		}
-	}
 	if err = validateRepeatedPhysicalTargetPrimaryKeyUpdate(builder.GetContext(), dmlCtx); err != nil {
 		return 0, err
 	}
@@ -1377,23 +1373,40 @@ func (builder *QueryBuilder) bindUpdate(stmt *tree.Update, bindCtx *BindContext,
 		}
 	}
 
-	lastNodeID, selectNodeTag, selectNode, err = builder.appendUpdateForeignKeyChecks(
-		bindCtx,
-		dmlCtx,
-		lastNodeID,
-		selectNodeTag,
-		selectNode,
-		oldColName2Idx,
-		newColName2Idx,
-		targetRowNumberPos,
-		targetBranchActivePos,
-		physicalTargetActivePos,
-		deferRepeatedPhysicalTargetMerge,
-	)
+	foreignKeyChecksEnabled, err := IsForeignKeyChecksEnabled(builder.compCtx)
 	if err != nil {
 		return 0, err
 	}
+	// Each writable target has its own selected rows in the shared stream.
+	// Under IGNORE, use the rows that survive key admission for FK checks
+	// and actions as well as for the writer.
+	fkAfterDedup := stmt.Ignore && mayDependOnForeignKeys && foreignKeyChecksEnabled
+	appendForeignKeyChecks := func() error {
+		if !foreignKeyChecksEnabled {
+			return nil
+		}
+		var checkErr error
+		lastNodeID, selectNodeTag, selectNode, checkErr = builder.appendUpdateForeignKeyChecks(
+			bindCtx,
+			dmlCtx,
+			lastNodeID,
+			selectNodeTag,
+			selectNode,
+			oldColName2Idx,
+			newColName2Idx,
+			targetRowNumberPos,
+			targetBranchActivePos,
+			physicalTargetActivePos,
+			deferRepeatedPhysicalTargetMerge,
+		)
+		return checkErr
+	}
 
+	if !fkAfterDedup {
+		if err := appendForeignKeyChecks(); err != nil {
+			return 0, err
+		}
+	}
 	if stmt.HasReturning() {
 		tableDef := dmlCtx.tableDefs[0]
 		alias := dmlCtx.aliases[0]
@@ -1481,7 +1494,8 @@ func (builder *QueryBuilder) bindUpdate(stmt *tree.Update, bindCtx *BindContext,
 			Children:    []int32{lastNodeID},
 			BindingTags: []int32{newProjTag},
 		}
-		lastNodeID = builder.appendNode(newProjNode, bindCtx)
+		dedupInputID := builder.appendNode(newProjNode, bindCtx)
+		lastNodeID = dedupInputID
 
 		makeUpdateIndexPartExpr := func(colPos int32, partName string, prefixLengths map[string]int) (*plan.Expr, error) {
 			partName = catalog.ResolveAlias(partName)
@@ -1942,6 +1956,17 @@ func (builder *QueryBuilder) bindUpdate(stmt *tree.Update, bindCtx *BindContext,
 
 		selectNodeTag = newProjTag
 		selectNode = newProjNode
+		if fkAfterDedup && lastNodeID != dedupInputID {
+			// DEDUP preserves its input columns. Expose the layout at the
+			// final join for the FK planner, after all key columns are bound.
+			selectNode = builder.qry.Nodes[lastNodeID]
+			selectNode.ProjectList = getProjectionByLastNodeWithTag(builder, dedupInputID, newProjTag)
+		}
+	}
+	if fkAfterDedup {
+		if err := appendForeignKeyChecks(); err != nil {
+			return 0, err
+		}
 	}
 
 	if deferRepeatedPhysicalTargetMerge {
@@ -5495,7 +5520,7 @@ func lockTargetsCoverCompleteKeyspaces(lockTargets []*plan.LockTarget) bool {
 	return foundExclusive
 }
 
-func primaryKeyUpdated(tableDef *plan.TableDef, updateCols map[string]tree.Expr) bool {
+func primaryKeyUpdated[V any](tableDef *plan.TableDef, updateCols map[string]V) bool {
 	if tableDef == nil || tableDef.Pkey == nil || len(updateCols) == 0 {
 		return false
 	}
```

**File**: `pkg/sql/plan/bind_update_fk.go` (modified, +22/-70)
```diff
@@ -57,14 +57,6 @@ func (builder *QueryBuilder) appendUpdateForeignKeyChecks(
 	physicalTargetActivePos []int32,
 	deferRepeatedPhysicalTargetMerge bool,
 ) (int32, int32, *plan.Node, error) {
-	enabled, err := IsForeignKeyChecksEnabled(builder.compCtx)
-	if err != nil {
-		return 0, 0, nil, err
-	}
-	if !enabled {
-		return lastNodeID, selectNodeTag, selectNode, nil
-	}
-
 	targetCountByTableID := make(map[uint64]int)
 	for i, updateCols := range dmlCtx.updateCol2Expr {
 		if len(updateCols) > 0 {
@@ -91,6 +83,7 @@ func (builder *QueryBuilder) appendUpdateForeignKeyChecks(
 
 		alias := dmlCtx.aliases[i]
 		var targetSelected *plan.Expr
+		var err error
 		if canonicalRepeatedTarget {
 			var canonicalErr error
 			lastNodeID, selectNodeTag, selectNode, targetSelected, canonicalErr =
@@ -842,58 +835,6 @@ func (builder *QueryBuilder) validateDistinctUpdateForeignKeyMutationTargets(
 		}
 	}
 
-	collectAffected := func(
-		parentTableDef *plan.TableDef,
-		changedCols map[uint64]struct{},
-	) ([]updateParentForeignKey, error) {
-		if parentTableDef == nil || len(parentTableDef.RefChildTbls) == 0 || len(changedCols) == 0 {
-			return nil, nil
-		}
-		affected := make([]updateParentForeignKey, 0)
-		visitedChildren := make(map[uint64]struct{}, len(parentTableDef.RefChildTbls))
-		for _, childTableID := range parentTableDef.RefChildTbls {
-			if childTableID == 0 {
-				childTableID = parentTableDef.TblId
-			}
-			if _, visited := visitedChildren[childTableID]; visited {
-				continue
-			}
-			visitedChildren[childTableID] = struct{}{}
-			childObjRef, childTableDef, resolveErr := builder.compCtx.ResolveById(
-				childTableID, bindCtx.snapshot)
-			if resolveErr != nil {
-				return nil, resolveErr
-			}
-			if childTableDef == nil {
-				return nil, moerr.NewInternalErrorf(
-					builder.GetContext(), "foreign-key child table %d not found", childTableID)
-			}
-			for _, fk := range childTableDef.Fkeys {
-				referencesParent := fk.ForeignTbl == parentTableDef.TblId ||
-					(fk.ForeignTbl == 0 && childTableDef.TblId == parentTableDef.TblId)
-				if !referencesParent ||
-					(fk.OnUpdate != plan.ForeignKeyDef_CASCADE && fk.OnUpdate != plan.ForeignKeyDef_SET_NULL) {
-					continue
-				}
-				for _, parentColID := range fk.ForeignCols {
-					if _, changed := changedCols[parentColID]; changed {
-						affected = append(affected, updateParentForeignKey{
-							childObjRef: childObjRef, childTableDef: childTableDef, fk: fk,
-						})
-						break
-					}
-				}
-			}
-		}
-		sort.SliceStable(affected, func(i, j int) bool {
-			if affected[i].childTableDef.TblId != affected[j].childTableDef.TblId {
-				return affected[i].childTableDef.TblId < affected[j].childTableDef.TblId
-			}
-			return affected[i].fk.Name < affected[j].fk.Name
-		})
-		return affected, nil
-	}
-
 	multipleActionsError := func() error {
 		return newRejectedUpdatePlannerRouteError(
 			updateRouteReasonForeignKey,
@@ -908,7 +849,7 @@ func (builder *QueryBuilder) validateDistinctUpdateForeignKeyMutationTargets(
 	) error {
 		handledSelfEdges := make(map[updateForeignKeyActionEdgeKey]struct{})
 		for {
-			affected, collectErr := collectAffected(parentTableDef, changedCols)
+			affected, collectErr := builder.collectUpdateForeignKeyEdges(bindCtx, parentTableDef, changedCols, true)
 			if collectErr != nil {
 				return collectErr
 			}
@@ -938,7 +879,7 @@ func (builder *QueryBuilder) validateDistinctUpdateForeignKeyMutationTargets(
 			}
 		}
 
-		affected, collectErr := collectAffected(parentTableDef, changedCols)
+		affected, collectErr := builder.collectUpdateForeignKeyEdges(bindCtx, parentTableDef, changedCols, true)
 		if collectErr != nil {
 			return collectErr
 		}
@@ -1256,16 +1197,27 @@ func (builder *QueryBuilder) appendUpdateRetagProject(
 }
 
 func (builder *QueryBuilder) collectUpdateParentForeignKeys(
-	bindCtx *BindContext,
-	tableDef *plan.TableDef,
-	alias string,
-	newColName2Idx map[string]int32,
+	bindCtx *BindContext, tableDef *plan.TableDef, alias string, newColName2Idx map[string]int32,
 ) ([]updateParentForeignKey, error) {
-	parentColIDToName := make(map[uint64]string, len(tableDef.Cols))
+	changed := make(map[uint64]struct{})
 	for _, col := range tableDef.Cols {
-		parentColIDToName[col.ColId] = col.Name
+		if _, ok := newColName2Idx[alias+"."+col.Name]; ok {
+			changed[col.ColId] = struct{}{}
+		}
 	}
+	return builder.collectUpdateForeignKeyEdges(bindCtx, tableDef, changed, false)
+}
+
+func mutatesForeignKeyOnUpdate(fk *plan.ForeignKeyDef) bool {
+	return fk.OnUpdate == plan.ForeignKeyDef_CASCADE || fk.OnUpdate == plan.ForeignKeyDef_SET_NULL
+}
 
+func (builder *QueryBuilder) collectUpdateForeignKeyEdges(
+	bindCtx *BindContext, tableDef *plan.TableDef, changed map[uint64]struct{}, mutationsOnly bool,
+) ([]updateParentForeignKey, error) {
+	if tableDef == nil || len(tableDef.RefChildTbls) == 0 || len(changed) == 0 {
+		return nil, nil
+	}
 	affected := make([]updateParentForeignKey, 0)
 	visited := make(map
```

**File**: `pkg/sql/plan/build_delete.go` (modified, +19/-4)
```diff
@@ -17,6 +17,8 @@ package plan
 import (
 	"time"
 
+	"github.com/matrixorigin/matrixone/pkg/catalog"
+	"github.com/matrixorigin/matrixone/pkg/common/moerr"
 	"github.com/matrixorigin/matrixone/pkg/pb/plan"
 	"github.com/matrixorigin/matrixone/pkg/sql/parsers/tree"
 	v2 "github.com/matrixorigin/matrixone/pkg/util/metric/v2"
@@ -71,10 +73,19 @@ func buildDelete(stmt *tree.Delete, ctx CompilerContext, isPrepareStmt bool) (*P
 	// append sink node
 	lastNodeId = appendSinkNode(builder, queryBindCtx, lastNodeId)
 	sourceStep = builder.appendStep(lastNodeId)
-
-	allDelTableIDs := make(map[uint64]struct{})
 	for _, tableDef := range tblInfo.tableDefs {
-		allDelTableIDs[tableDef.TblId] = struct{}{}
+		if len(tableDef.RefChildTbls) == 0 {
+			continue
+		}
+		builder.deleteFKActions = &deleteForeignKeyActions{explicitStep: sourceStep, explicitRowIDs: make(map[uint64][]int32)}
+		for i, target := range tblInfo.tableDefs {
+			rowID, ok := colName2Idx[i][catalog.Row_ID]
+			if !ok {
+				return nil, moerr.NewInternalErrorf(builder.GetContext(), "DELETE target %s has no row id", target.Name)
+			}
+			builder.deleteFKActions.explicitRowIDs[target.TblId] = append(builder.deleteFKActions.explicitRowIDs[target.TblId], rowID)
+		}
+		break
 	}
 
 	// append delete plans
@@ -94,7 +105,6 @@ func buildDelete(stmt *tree.Delete, ctx CompilerContext, isPrepareStmt bool) (*P
 		delPlanCtx.needAggFilter = tblInfo.needAggFilter
 		delPlanCtx.updateColLength = 0
 		delPlanCtx.rowIdPos = getRowIdPos(tableDef)
-		delPlanCtx.allDelTableIDs = allDelTableIDs
 		delPlanCtx.lockTable = needLockTable
 		delPlanCtx.isUnrestrictedDelete = unrestrictedDelete
 
@@ -115,6 +125,11 @@ func buildDelete(stmt *tree.Delete, ctx CompilerContext, isPrepareStmt bool) (*P
 		putDmlPlanCtx(delPlanCtx)
 	}
 
+	if actions := builder.deleteFKActions; actions != nil {
+		if err = actions.buildSetNullUpdates(ctx, builder, queryBindCtx); err != nil {
+			return nil, err
+		}
+	}
 	builder.replaceLegacyDMLSourceStep(sourceOutputStep)
 	reduceSinkSinkScanNodes(query)
 	builder.tempOptimizeForDML()
```

**File**: `pkg/sql/plan/build_delete_fk.go` (added, +436/-0)
```diff
@@ -0,0 +1,436 @@
+// Copyright 2021 - 2022 Matrix Origin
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
+package plan
+
+import (
+	"slices"
+
+	"github.com/matrixorigin/matrixone/pkg/catalog"
+	"github.com/matrixorigin/matrixone/pkg/common/moerr"
+	"github.com/matrixorigin/matrixone/pkg/container/types"
+	"github.com/matrixorigin/matrixone/pkg/pb/plan"
+	"github.com/matrixorigin/matrixone/pkg/sql/plan/function"
+)
+
+type deleteSourceKey struct {
+	tableID uint64
+	cascade bool
+}
+
+// A DELETE first plans all row removals. Then it applies SET NULL to the
+// surviving rows, once per table, using the same image for checks and writes.
+type deleteForeignKeyActions struct {
+	explicitStep   int32
+	explicitRowIDs map[uint64][]int32
+	roots          []deleteSetNullRoot
+	targetIndex    map[uint64]int
+	setNullTargets []deleteSetNullTarget
+}
+
+type deleteSetNullTarget struct {
+	ref     *ObjectRef
+	table   *TableDef
+	matches []deleteSetNullMatch
+}
+
+type deleteSetNullMatch struct {
+	node    int32
+	columns []uint64
+}
+
+type deleteSetNullActionColumn struct {
+	edge   updateForeignKeyActionEdgeKey
+	column uint64
+}
+
+type deleteSetNullRoot struct {
+	ref   *ObjectRef
+	table *TableDef
+	match deleteSetNullMatch
+}
+
+func (actions *deleteForeignKeyActions) addSetNull(ref *ObjectRef, table *TableDef, node int32, fk *ForeignKeyDef) {
+	actions.roots = append(actions.roots, deleteSetNullRoot{ref, table, deleteSetNullMatch{node, fk.Cols}})
+}
+
+func (actions *deleteForeignKeyActions) addMatch(ref *ObjectRef, table *TableDef, match deleteSetNullMatch) {
+	i, ok := actions.targetIndex[table.TblId]
+	if !ok {
+		i = len(actions.setNullTargets)
+		actions.targetIndex[table.TblId] = i
+		actions.setNullTargets = append(actions.setNullTargets, deleteSetNullTarget{ref: ref, table: table})
+	}
+	target := &actions.setNullTargets[i]
+	target.matches = append(target.matches, match)
+}
+
+// The explicit rows are available during cascade discovery. Recursive updates
+// run after discovery and also exclude rows owned by a cascade delete.
+func (actions *deleteForeignKeyActions) excludeDeletedRows(
+	builder *QueryBuilder, bindCtx *BindContext, input int32, tableID uint64, rowIDPos int, includeCascades bool,
+) (int32, error) {
+	explicit := actions.explicitRowIDs[tableID]
+	cascadeStep, hasCascade := builder.deleteSteps[deleteSourceKey{tableID: tableID, cascade: true}]
+	hasCascade = includeCascades && hasCascade
+	if len(explicit) == 0 && !hasCascade {
+		return input, nil
+	}
+	project := getProjectionByLastNode(builder, input)
+	if rowIDPos < 0 || rowIDPos >= len(project) {
+		return 0, moerr.NewInternalErrorf(builder.GetContext(), "FK action source for table %d has no row id", tableID)
+	}
+	typ := project[rowIDPos].Typ
+	deleted := int32(-1)
+	addRows := func(step, pos int32) {
+		scan := appendSinkScanNode(builder, bindCtx, step)
+		rows := builder.appendNode(&plan.Node{
+			NodeType: plan.Node_PROJECT, Children: []int32{scan},
+			ProjectList: []*Expr{GetColExpr(typ, 0, pos)},
+		}, bindCtx)
+		deleted = appendDeleteActionUnion(builder, bindCtx, deleted, rows)
+	}
+	for _, pos := range explicit {
+		addRows(actions.explicitStep, pos)
+	}
+	if hasCascade {
+		addRows(cascadeStep, int32(rowIDPos))
+	}
+	match, err := BindFuncExprImplByPlanExpr(builder.GetContext(), "=", []*Expr{
+		GetColExpr(typ, 0, int32(rowIDPos)), GetColExpr(typ, 1, 0),
+	})
+	if err != nil {
+		return 0, err
+	}
+	return builder.appendNode(&plan.Node{
+		NodeType: plan.Node_JOIN, JoinType: plan.Node_ANTI,
+		Children: []int32{input, deleted}, OnList: []*Expr{match}, ProjectList: project,
+	}, bindCtx), nil
+}
+
+func appendDeleteActionUnion(builder *QueryBuilder, bindCtx *BindContext, left, right int32) int32 {
+	if left < 0 {
+		return right
+	}
+	return builder.appendNode(&plan.Node{
+		NodeType: plan.Node_UNION_ALL, Children: []int32{left, right},
+		ProjectList: getProjectionByLastNode(builder, left),
+	}, bindCtx)
+}
+
+func (actions *deleteForeignKeyActions) buildSetNullUpdates(ctx CompilerContext, builder *QueryBuilder, bindCtx *BindContext) error {
+	if len(actions.roots) == 0 {
+		return nil
+	}
+	actions.targetIndex = make(map[uint64]int, len(actions.roots))
+	path := make(map[deleteSetNullActionColumn]struct{})
+	for _, root := range actions.roots {
+		if err := actions.expandSetNull(builder, bindCtx, root.ref, root.table, root.match, path); err != nil {
+			return err
+		}
+	}
+	for _, target := range action
```

**File**: `pkg/sql/plan/build_dml_util.go` (modified, +253/-612)
```diff
@@ -107,7 +107,6 @@ type dmlPlanCtx struct {
 	rowIdPos              int
 	insertColPos          []int
 	updateColPosMap       map[string]int
-	allDelTableIDs        map[uint64]struct{}
 	skipForeignKeyActions map[*ForeignKeyDef]struct{}
 	isFkRecursionCall     bool //if update plan was recursion called by parent table( ref foreign key), we do not check parent's foreign key contraint
 	lockTable             bool //we need lock table in stmt: delete from tbl
@@ -125,19 +124,13 @@ type dmlPlanCtx struct {
 	// row of this recursive FK update source. An index representation that
 	// compacts NULL keys has no replacement row to insert.
 	fkSetNullColumns map[string]struct{}
-	// isConditionalFkSetNullAction marks a combined FK SET NULL update whose
-	// columns are NULL only on matching rows. Its hidden UNIQUE-index insert
-	// stream only preserves existing non-NULL keys; it cannot introduce a new
-	// non-NULL key that needs a duplicate-key check.
-	isConditionalFkSetNullAction bool
+	// fkSetNullOnly marks actions that only replace values with NULL.
+	fkSetNullOnly bool
 	// disjointFkSetNullAction marks a FK SET NULL update whose rows exclude every
 	// row a CASCADE action of the same parent delete removes.
 	disjointFkSetNullAction bool
-	// isPostCreateQueryFkSetNullAction marks the direct-DELETE action stream
-	// appended after the root plan's createQuery pass. Its hidden-index joins
-	// must use the local positional ABI; REPLACE keeps the shared tagged ABI.
-	isPostCreateQueryFkSetNullAction bool
-	ignoreCheckConstraint            bool
+
+	ignoreCheckConstraint bool
 }
 
 func cloneSkippedForeignKeyActions(
@@ -357,7 +350,8 @@ func buildUpdatePlans(ctx CompilerContext, builder *QueryBuilder, bindCtx *BindC
 			},
 		}
 	}
-	updatePlanCtx.tableDef.Cols = newCols
+	insertTable := CloneTableDefForPlan(updatePlanCtx.tableDef, false)
+	insertTable.Cols = newCols
 	projectList[insertColLength-1] = &plan.Expr{
 		Typ: lastNode.ProjectList[oldRowIdPos].Typ,
 		Expr: &plan.Expr_Col{
@@ -376,20 +370,20 @@ func buildUpdatePlans(ctx CompilerContext, builder *QueryBuilder, bindCtx *BindC
 	}
 	lastNodeId = builder.appendNode(projectNode, bindCtx)
 	//append preinsert node
-	lastNodeId = appendPreInsertNode(builder, bindCtx, updatePlanCtx.objRef, updatePlanCtx.tableDef, lastNodeId, true)
+	lastNodeId = appendPreInsertNode(builder, bindCtx, updatePlanCtx.objRef, insertTable, lastNodeId, true)
 	if updatePlanCtx.preserveUpdateSourceProjection {
 		if builder.preservePreInsertProjection == nil {
 			builder.preservePreInsertProjection = make(map[int32]struct{})
 		}
 		builder.preservePreInsertProjection[lastNodeId] = struct{}{}
 	}
 
-	asyncColumns, err := asyncDatalinkColumns(updatePlanCtx.tableDef)
+	asyncColumns, err := asyncDatalinkColumns(insertTable)
 	if err != nil {
 		return err
 	}
-	lastNodeId, err = appendAsyncDatalinkAdmission(builder, bindCtx, updatePlanCtx.tableDef, asyncColumns, lastNodeId, 0, func(name string) (int32, bool) {
-		for i, col := range updatePlanCtx.tableDef.Cols {
+	lastNodeId, err = appendAsyncDatalinkAdmission(builder, bindCtx, insertTable, asyncColumns, lastNodeId, 0, func(name string) (int32, bool) {
+		for i, col := range insertTable.Cols {
 			if col.Name == name {
 				return int32(i), true
 			}
@@ -413,7 +407,7 @@ func buildUpdatePlans(ctx CompilerContext, builder *QueryBuilder, bindCtx *BindC
 	ifNeedCheckPkDup := true
 	var indexSourceColTypes []*plan.Type
 	var fuzzymessage *OriginTableMessageForFuzzy
-	return buildInsertPlansWithRelatedHiddenTable(nil, ctx, builder, insertBindCtx, updatePlanCtx.objRef, updatePlanCtx.tableDef,
+	return buildInsertPlansWithRelatedHiddenTable(nil, ctx, builder, insertBindCtx, updatePlanCtx.objRef, insertTable,
 		updatePlanCtx.updateColLength, sourceStep, addAffectedRows, updatePlanCtx.isFkRecursionCall, updatePlanCtx.updatePkCol,
 		updatePlanCtx.pkFilterExprs, partitionExpr, ifExistAutoPkCol, ifNeedCheckPkDup, indexSourceColTypes, fuzzymessage, nil, nil,
 		updatePlanCtx.updateColPosMap, nil)
@@ -708,15 +702,6 @@ func bindSelfReferForeignKeyMatch(
 	return anyEdge, nil
 }
 
-func getStepByNodeId(builder *QueryBuilder, nodeId int32) int {
-	for step, stepNodeId := range builder.qry.Steps {
-		if stepNodeId == nodeId {
-			return step
-		}
-	}
-	return -1
-}
-
 // collectStepDependencyNodes returns every node needed to produce sourceStep,
 // including nodes reached through nested SINK_SCAN step dependencies.
 func collectStepDependencyNodes(builder *QueryBuilder, sourceStep int32) map[int32]struct{} {
@@ -1013,7 +998,10 @@ func buildDeletePlans(ctx CompilerContext, builder *QueryBuilder, bindCtx *BindC
 		}
 		return nodeID
 	}
-	if delCtx.isFkRecursionCall && len(delCtx.tableDef.RefChildTbls) > 0 {
+	// DELETE-driven updates lock their referenced keys during match discovery.
+	isUpdate := delCtx.updateColLength > 0
+	resolvedUpdate := isUpdate && builder.deleteFKActions != nil
+	if delCtx.isFkRecursionCall && len(delCtx.tableDef.RefChildTb
```

**File**: `pkg/sql/plan/build_test.go` (modified, +22/-30)
```diff
@@ -5364,37 +5364,29 @@ func TestPreparedForeignKeyActionsMarkQueryUncacheable(t *testing.T) {
 	})
 }
 
-func TestDeleteSetNullMaintainsCompositeSecondaryIndexEntry(t *testing.T) {
-	mock := NewMockOptimizer(true, newPlanTestProcess(t))
-	setMockEmpDeptForeignKeyAction(t, mock, plan.ForeignKeyDef_SET_NULL, plan.ForeignKeyDef_RESTRICT)
-
-	emp := mock.ctxt.tables["emp"]
-	require.Len(t, emp.Indexes, 2)
-	emp.Indexes = emp.Indexes[1:]
-	require.False(t, emp.Indexes[0].Unique)
-	emp.Indexes[0].Parts = []string{"deptno", "ename", catalog.AliasPrefix + "empno"}
-
-	logicPlan, err := runOneStmt(mock, t, "delete from dept where deptno = 10")
-	require.NoError(t, err)
-	query := logicPlan.GetQuery()
-	require.Equal(t, 1, countUpdateFkPlanNodes(query, plan.Node_PRE_INSERT_SK),
-		"a composite secondary index retains a row whose key has a NULL component")
-}
-
-func TestDeleteSetNullDropsSingleColumnSecondaryIndexEntry(t *testing.T) {
-	mock := NewMockOptimizer(true, newPlanTestProcess(t))
-	setMockEmpDeptForeignKeyAction(t, mock, plan.ForeignKeyDef_SET_NULL, plan.ForeignKeyDef_RESTRICT)
-
-	emp := mock.ctxt.tables["emp"]
-	require.Len(t, emp.Indexes, 2)
-	emp.Indexes = emp.Indexes[1:]
-	require.False(t, emp.Indexes[0].Unique)
-	emp.Indexes[0].Parts = []string{"deptno", catalog.AliasPrefix + "empno"}
+func TestDeleteSetNullMaintainsSerializedSecondaryIndexEntry(t *testing.T) {
+	for _, tc := range []struct {
+		name  string
+		parts []string
+	}{
+		{name: "one declared column", parts: []string{"deptno", catalog.CreateAlias("empno")}},
+		{name: "two declared columns", parts: []string{"deptno", "ename", catalog.CreateAlias("empno")}},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			mock := NewMockOptimizer(true, newPlanTestProcess(t))
+			setMockEmpDeptForeignKeyAction(t, mock, plan.ForeignKeyDef_SET_NULL, plan.ForeignKeyDef_RESTRICT)
+			emp := mock.ctxt.tables["emp"]
+			require.Len(t, emp.Indexes, 2)
+			emp.Indexes = emp.Indexes[1:]
+			require.False(t, emp.Indexes[0].Unique)
+			emp.Indexes[0].Parts = tc.parts
 
-	logicPlan, err := runOneStmt(mock, t, "delete from dept where deptno = 10")
-	require.NoError(t, err)
-	require.Zero(t, countUpdateFkPlanNodes(logicPlan.GetQuery(), plan.Node_PRE_INSERT_SK),
-		"a single-column secondary index compacts the NULL replacement key")
+			logicPlan, err := runOneStmt(mock, t, "delete from dept where deptno = 10")
+			require.NoError(t, err)
+			require.Equal(t, 1, countUpdateFkPlanNodes(logicPlan.GetQuery(), plan.Node_PRE_INSERT_SK),
+				"a serialized secondary key retains NULL parts")
+		})
+	}
 }
 
 func TestPreparedInsertForeignKeyPlansRemainSensitiveAcrossChecks(t *testing.T) {
```

**File**: `pkg/sql/plan/function/list_builtIn.go` (modified, +3/-0)
```diff
@@ -17181,6 +17181,9 @@ var supportedOthersBuiltIns = []FuncNew{
 						for i := uint64(0); i < uint64(length); i++ {
 							flag, isNull := checkFlags.GetValue(i)
 							if isNull || !flag {
+								if errType == "unsupported_dml" {
+									return moerr.NewUnsupportedDML(proc.Ctx, "%s", errMsg)
+								}
 								if errType == "odku_pk_mutation" {
 									return moerr.NewUnsupportedDML(proc.Ctx, "update primary key on duplicate")
 								}
```

#### Recent Merged Pull Requests:
- **PR #33685** (2026-12-02): [4.2-dev] Stabilize lock and clone race tests (@XuPeng-SH)
- **PR #33684** (2026-12-02): Stabilize the LogService bootstrap recovery race test (@XuPeng-SH)
- **PR #33674** (2026-12-02): Skip cloning all-no-op ODKU batches (@XuPeng-SH)
- **PR #33673** (2026-12-02): fix(sql): honor DELETE IGNORE in division diagnostics (@XuPeng-SH)
- **PR #33663** (2026-12-02): [4.2-dev] Reject invalid incoming CHECK values before duplicate-key updates (@LeftHandCold)
- **PR #33662** (closed): [4.2-dev] Document COMPRESS_V2 generated-column rollback to v4.2.9 (@LeftHandCold)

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

## X. merge): enforce aggregate TN-memory headroom at admission

**RULE**:
When implementing operations in `pkg/common/rscthrottler/admission_concurrency_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0f2e1996`: merge): enforce aggregate TN-memory headroom at admission. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/common/rscthrottler/admission_concurrency_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
			admissionAvailable := tc.avail
			if tc.merge {
				headroom := max(int64(0), tc.limit-tc.rss)
				admissionAvailable = max(int64(0), headroom/3*2+(headroom%3)*2/3-tc.reserved)
			}
			for _, ask := range []int64{0, max(0, admissionAvailable-1), admissionAvailable, admissionAvailable + 1} {
				if ask <= admissionAvailable {
					require.Equal(t, admissionAvailable-ask, left)
					require.Equal(t, admissionAvailable, left)
			initialAsk := int64(math.MaxInt64)
			if merge {
				initialAsk = initialAsk/3*2 + (initialAsk%3)*2/3
			}
			_, ok := m.Acquire(initialAsk)
				if ok || left != 0 || m.reserved.Load() != initialAsk {
			require.Zero(t, m.Release(initialAsk))
			if merge {
				// Two bytes of headroom admit one byte after the margin.
				m.rss.Store(98)
			} else {
				m.rss.Store(99)
			}
			wantAvailable := int64(1)
			if merge {
				wantAvailable = 2 // Available reports raw headroom, not admission margin.
			}
			require.Equal(t, wantAvailable, m.Release(2))
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
			for _, ask := range []int64{0, max(0, tc.avail-1), tc.avail, tc.avail + 1} {
				if ask <= tc.avail {
					require.Equal(t, tc.avail-ask, left)
					require.Equal(t, tc.avail, left)
			_, ok := m.Acquire(math.MaxInt64)
				if ok || left != 0 || m.reserved.Load() != math.MaxInt64 {
			require.Zero(t, m.Release(math.MaxInt64))
			m.rss.Store(99)
			require.Equal(t, int64(1), m.Release(2))
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0f2e1996` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
