# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: matrixorigin-matrixone-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin-matrixone-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T04:59:10.654Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-matrixorigin-matrixone-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin-matrixone-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T04:59:10.654Z`  
> **Learning ID**: `LEARN-EVO-matrixorigin-matrixone-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin-matrixone-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source**: github ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Source Version**: `042dd57d`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-21T04:58:57.387Z  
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
> **Harvest Timestamp**: 2026-12-21T04:58:57.381Z  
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
- **Issue #35399** (2026-12-21): **perf: evaluate on the dictionary where the consumer reads DICT natively, and expand dense DICT selections faster (TPC-H Q1 -18%)**
  *Symptoms*: ## What type of PR is this?  - [ ] API-change - [ ] BUG - [x] Improvement - [ ] Documentation - [ ] Feature - [ ] Test and CI - [ ] Code Refactoring  ## Which issue(s) this PR fixes:  issue #35398  ## What this PR does / why we need it:  TPC-H Q1 got ~10% slower with #34117. The CPU scan expanded every DICT column back to plain values, and nothing downstream evaluated on the dictionary. This PR does two things.  ### 1. Faster DICT expansion (`pkg/container/vector/dict.go`)  With Q1's `l_shipdate` filter (keeps ~98% of rows, scattered holes), the mask branch of `dictGather` visited every selected row through its set bit. When at least half the rows are selected, `dictGatherDense` now writes each 64-row word without a branch per row: each row's value is stored at the next output slot and the slot advances by the row's mask bit. Full words take a plain loop; sparser selections keep the old loop.  | `BenchmarkDictUnionByMask` (8192-row int64, one A725 core) | 20% | 90% | 98% | 100% | |---|---:|---:|---:|---:| | before | 2.09 µs | 9.6 µs | 10.2 µs | 9.8 µs | | after | 2.09 µs | 6.6 µs | 6.3 µs | 5.0 µs |  ### 2. Evaluation on the dictionary, where the consumer reads DICT natively  The scan passes DICT columns up **coded** only when compile finds that the operator above it reads every codable column through the dictionary (`scope.go` `scanDictOutput` → `Group.ReadsDictInput`). Otherwise it expands them as before: a consumer that flattens per batch costs more than the scan's expansi

- **Issue #35396** (2026-12-21): **docs: keep the MatrixOne quickstart hostname stable across Compose recreations**
  *Symptoms*: ## What type of PR is this?  - [x] Documentation  ## Which issue(s) this PR fixes:  Refs #35331. Keep open for the replacement and readback test.  ## What this PR does / why we need it:  The [QA run](https://github.com/matrixorigin/motr/actions/runs/50640467840) covered all seven storage locations but the replacement container failed to bootstrap. The example now sets a stable hostname alongside the data mount, following [the LogService recovery guidance](https://github.com/matrixorigin/matrixone/issues/27335#issuecomment-5390090944). Existing installations must retain their original hostname, which may differ from their container name.  Base 224bd94896b96caad34d18e4e760b8aa9ee5f0b5, head e3e2d03f06e8e963ea10aae8547cfcc0f26ceb96. Parsed the documented YAML with PyYAML: the fixed-hostname assertion failed before and passed after; verified the mount and port are unchanged. Independent documentation review: Approve. Docker unavailable locally; no runtime recovery claim. Please test a fresh disposable volume, recreate with the same hostname and verify the committed rows before closing #35331.  核验、个人 fork 分支创建、提交、PR、指派及请求 XuPeng-SH 审阅：由 LW 授权的 ChatGPT Personal 智能体提交。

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

### Incident Patch 1: `21d2402a` (2026-12-21)
**Commit Message**: fix(proxy): close the admitted client socket only once (#35385)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Fixes #35378

## What this PR does / why we need it:

Proxy interrupts a blocked read by closing the client socket. Frontend
and Goetty cleanup can then close that same socket again, producing an
ERROR on a normal disconnect.

Guard the transport close with `sync.Once` in `connectionAdmissionConn`.
The first caller still receives the underlying error. Later callers wait
for that close and return nil. Lease handoff, worker shutdown and cache
reuse ordering stay unchanged.

**Validation**

- Reproduced the double close on the unpatched implementation. The TCP
regression waits for Goetty to finish session cleanup before checking
the logs. It passes with the cache enabled and disabled.
- Ran the full native CGO `./pkg/proxy` suite normally and with `-race`
(676 passes each), plus 100 race iterations of the focused close and
ownership tests.
- Verified login, an allowed query and an expected permission denial
through an isolated authenticated

**File**: `pkg/proxy/client_close_logging_test.go` (modified, +139/-0)
```diff
@@ -19,6 +19,7 @@ import (
 	"errors"
 	"io"
 	"net"
+	"sync"
 	"sync/atomic"
 	"syscall"
 	"testing"
@@ -119,3 +120,141 @@ func TestHandlerClientCloseReportsUnexpectedErrors(t *testing.T) {
 		})
 	}
 }
+
+func TestConnectionAdmissionConnCloseOnce(t *testing.T) {
+	t.Run("unexpected first close remains visible", func(t *testing.T) {
+		local, peer := net.Pipe()
+		defer peer.Close()
+		closeErr := errors.New("injected admission transport close failure")
+		raw := &scriptedClientCloseConn{Conn: local, failAt: 1, err: closeErr}
+		limiter := newConnectionLimiter(1, 1)
+		lease, ok := limiter.acquire()
+		require.True(t, ok)
+		require.True(t, lease.bindTenant("tenant-a"))
+		conn := &connectionAdmissionConn{Conn: raw, lease: lease}
+
+		require.ErrorIs(t, conn.Close(), closeErr)
+		require.NoError(t, conn.Close())
+		require.Equal(t, int32(1), raw.closes.Load())
+		require.Equal(t, 0, limiter.total)
+		require.Empty(t, limiter.byTenant)
+	})
+
+	t.Run("concurrent closes execute transport close once", func(t *testing.T) {
+		const closerCount = 16
+		local, peer := net.Pipe()
+		defer peer.Close()
+		closeErr := errors.New("injected concurrent transport close failure")
+		raw := &scriptedClientCloseConn{Conn: local, failAt: 1, err: closeErr}
+		limiter := newConnectionLimiter(1, 1)
+		lease, ok := limiter.acquire()
+		require.True(t, ok)
+		conn := &connectionAdmissionConn{Conn: raw, lease: lease}
+
+		start := make(chan struct{})
+		errs := make(chan error, closerCount)
+		var wg sync.WaitGroup
+		wg.Add(closerCount)
+		for range closerCount {
+			go func() {
+				defer wg.Done()
+				<-start
+				errs <- conn.Close()
+			}()
+		}
+		close(start)
+		wg.Wait()
+		close(errs)
+
+		firstCloseErrors := 0
+		for err := range errs {
+			if errors.Is(err, closeErr) {
+				firstCloseErrors++
+			} else {
+				require.NoError(t, err)
+			}
+		}
+		require.Equal(t, 1, firstCloseErrors)
+		require.Equal(t, int32(1), raw.closes.Load())
+		require.Equal(t, 0, limiter.total)
+	})
+}
+
+func TestProxyNormalDisconnectWithTCP(t *testing.T) {
+	for _, tc := range []struct {
+		name         string
+		cacheEnabled bool
+	}{
+		{name: "cache disabled"},
+		{name: "cache enabled", cacheEnabled: true},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			core, logs := observer.New(zapcore.ErrorLevel)
+			logger := zap.New(core)
+			listener, err := newProxyListener("127.0.0.1:0")
+			require.NoError(t, err)
+			limiter := newConnectionLimiter(1, 1)
+			admissionListener := newConnectionAdmissionListener(listener, limiter, nil)
+			h := &handler{
+				ctx:               context.Background(),
+				config:            Config{ConnCacheEnabled: tc.cacheEnabled},
+				logger:            log.GetServiceLogger(logger, metadata.ServiceType_PROXY, ""),
+				counterSet:        newCounterSet(),
+				connectionLimiter: limiter,
+			}
+			if tc.cacheEnabled {
+				h.connCache = &mockConnCache{}
+			}
+			handlerDone := make(chan error, 1)
+			app, err := goetty.NewApplicationWithListeners([]net.Listener{admissionListener}, nil,
+				goetty.WithAppLogger(logger),
+				goetty.WithAppHandleSessionFunc(func(session goetty.IOSession) error {
+					err := h.handle(session)
+					handlerDone <- err
+					return err
+				}),
+				goetty.WithAppSessionOptions(
+					goetty.WithSessionCodec(WithProxyProtocolCodec(frontend.NewSqlCodec())),
+					goetty.WithSessionLogger(logger),
+				),
+			)
+			require.NoError(t, err)
+			stopAndWait := func() {
+				done := make(chan error, 1)
+				go func() { done <- app.StopAndWait() }()
+				select {
+				case err := <-done:
+					require.NoError(t, err)
+				case <-time.After(5 * time.Second):
+					t.Fatal("goetty application did not finish final session cleanup")
+				}
+			}
+			t.Cleanup(stopAndWait)
+			require.NoError(t, app.Start())
+
+			client, err := net.DialTimeout("tcp4", listener.Addr().String(), time.Second)
+			require.NoError(t, err)
+			t.Cleanup(func() { _ = client.Close() })
+			require.NoError(t, client.SetReadDeadline(time.Now().Add(5*time.Second)))
+			var header [4]byte
+			_, err = io.ReadFull(client, header[:])
+			require.NoError(t, err)
+			length := int(header[0]) | int(header[1])<<8 | int(header[2])<<16
+			_, err = io.ReadFull(client, make([]byte, length))
+			require.NoError(t, err)
+
+			// A normal client exit interrupts the pending handshake read. The proxy
+			// handler and goetty then converge on the same admitted TCP transport.
+			require.NoError(t, client.Close())
+			select {
+			case err = <-handlerDone:
+				require.NoError(t, err)
+			case <-time.After(5 * time.Second):
+				t.Fatal("proxy handler did not finish after client disconnect")
+			}
+			stopAndWait()
+			require.Empty(t, logs.FilterMessage("close conneciton failed").All())
+			require.Equal(t, 0, limiter.total)
+		})
+	}
+}
```

**File**: `pkg/proxy/connection_limit.go` (modified, +17/-8)
```diff
@@ -92,8 +92,9 @@ func (l *connectionAdmissionListener) Accept() (net.Conn, error) {
 // handler's existing defer is the sole release owner.
 type connectionAdmissionConn struct {
 	net.Conn
-	mu    sync.Mutex
-	lease *connectionLease
+	mu        sync.Mutex
+	lease     *connectionLease
+	closeOnce sync.Once
 }
 
 func (c *connectionAdmissionConn) takeAdmission() *connectionLease {
@@ -107,15 +108,23 @@ func (c *connectionAdmissionConn) takeAdmission() *connectionLease {
 	return lease
 }
 
+// Close executes the transport close at most once. Only the caller performing
+// that first close receives its error; repeated cleanup is an idempotent no-op.
 func (c *connectionAdmissionConn) Close() error {
-	lease := c.takeAdmission()
-	if lease != nil {
-		lease.release()
-	}
-	if c == nil || c.Conn == nil {
+	if c == nil {
 		return nil
 	}
-	return c.Conn.Close()
+	var closeErr error
+	c.closeOnce.Do(func() {
+		lease := c.takeAdmission()
+		if lease != nil {
+			lease.release()
+		}
+		if c.Conn != nil {
+			closeErr = c.Conn.Close()
+		}
+	})
+	return closeErr
 }
 
 func takeConnectionAdmission(conn net.Conn) (*connectionLease, bool) {
```

---

### Incident Patch 2: `59a6be44` (2026-12-20)
**Commit Message**: fix(plan): resolve the recursive CTE reference inside nested joins (#35328)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Fixes #35327

## What this PR does / why we need it:

A recursive CTE member that names the CTE without an alias inside nested
joins failed with `Unknown column 'r.d' in 'on clause'`. With a NATURAL
JOIN, or below an outer query with a table of the same name, it returned
wrong rows.

**Cause:** the reference was bound only in the context of the member's
query block. Each side of a join has a context of its own, which did not
see it.

**Fix**
- `bindRecursiveRef` makes the existing binding visible in the context
of the FROM item that names the reference.
- `bindingOfColumn` looks up unqualified columns of the reference, after
those of the other tables. Column references, USING and NATURAL use it.
- `mergeContexts` no longer sees a conflict between the block's binding
and the reference itself. Another table may have the name of the CTE
when the reference has an alias.
- `setRecursiveRef` keeps the alias authoritative for unqual

**File**: `pkg/sql/plan/base_binder.go` (modified, +2/-2)
```diff
@@ -951,7 +951,7 @@ func (b *baseBinder) baseBindColRef(astExpr *tree.UnresolvedName, depth int32, i
 		table = deferred.binding.table
 		col = deferred.binding.cols[colPos]
 	} else if len(table) == 0 {
-		if binding, ok := b.ctx.bindingByCol[col]; ok {
+		if binding, ok := b.ctx.bindingOfColumn(col); ok {
 			if binding != nil {
 				resolvedBinding = binding
 				relPos = binding.tag
@@ -2957,7 +2957,7 @@ func (b *baseBinder) numericColumnTypeInContext(
 	col := astExpr.ColName()
 	table := astExpr.TblName()
 	if table == "" {
-		if binding, ok := ctx.bindingByCol[col]; ok {
+		if binding, ok := ctx.bindingOfColumn(col); ok {
 			if binding == nil {
 				return Type{}, false, true
 			}
```

**File**: `pkg/sql/plan/bind_context.go` (modified, +80/-4)
```diff
@@ -466,6 +466,72 @@ func (bc *BindContext) recordViews(views []string) {
 	}
 }
 
+// bindRecursiveRef makes the recursive reference with the given tag visible in
+// bc, the context of the FROM item that names it without an alias.
+// bindRecursiveCte binds the reference only in the context of the member's
+// query block. That is bc itself when the reference is the whole FROM clause.
+// A join gives each of its sides a context of its own, whose ON, USING and
+// NATURAL conditions cannot see the block.
+func (bc *BindContext) bindRecursiveRef(tag int32) {
+	if bc.bindingByTag[tag] != nil {
+		return
+	}
+	for scope := bc.parent; scope != nil; scope = scope.parent {
+		binding := scope.bindingByTag[tag]
+		if binding == nil {
+			continue
+		}
+		bc.bindings = append(bc.bindings, binding)
+		bc.bindingByTag[tag] = binding
+		bc.bindingByTable[binding.table] = binding
+		bc.bindingTree = &BindingTreeNode{binding: binding}
+		bc.recursiveRef = binding
+		return
+	}
+}
+
+// bindingOfColumn returns the binding an unqualified column belongs to, or nil
+// if the column is ambiguous. The columns of the recursive reference come last:
+// another table of the FROM item with a column of the same name wins. That is
+// not an ambiguity error, as it is in MySQL, because recursive members have
+// always been accepted that way.
+func (bc *BindContext) bindingOfColumn(col string) (*Binding, bool) {
+	if binding, ok := bc.bindingByCol[col]; ok {
+		return binding, true
+	}
+	if bc.recursiveRef == nil {
+		return nil, false
+	}
+	pos, ok := bc.recursiveRef.colIdByName[col]
+	if !ok {
+		return nil, false
+	}
+	if pos == AmbiguousName {
+		return nil, true
+	}
+	return bc.recursiveRef, true
+}
+
+// setRecursiveRef makes binding the recursive reference of bc. The block of a
+// recursive member knows the columns of the reference under the name of the CTE
+// before its FROM clause is bound. They move to binding, because with an alias
+// for the reference that name can belong to another table.
+func (bc *BindContext) setRecursiveRef(binding *Binding) {
+	bc.recursiveRef = binding
+	for col, existing := range bc.bindingByCol {
+		if existing != nil && bc.hiddenByAlias(existing) {
+			bc.bindingByCol[col] = binding
+		}
+	}
+}
+
+// hiddenByAlias reports whether binding is the recursive reference under the
+// name of its CTE while the FROM clause gives it an alias. Another table may
+// then use that name.
+func (bc *BindContext) hiddenByAlias(binding *Binding) bool {
+	return bc.recursiveRef != nil && binding != bc.recursiveRef && binding.tag == bc.recursiveRef.tag
+}
+
 func (bc *BindContext) mergeContexts(ctx context.Context, left, right *BindContext) error {
 	left.parent = bc
 	right.parent = bc
@@ -476,14 +542,20 @@ func (bc *BindContext) mergeContexts(ctx context.Context, left, right *BindConte
 		bc.nullExtendedTags[tag] = true
 	}
 
+	if left.recursiveRef != nil {
+		bc.setRecursiveRef(left.recursiveRef)
+	} else if right.recursiveRef != nil {
+		bc.setRecursiveRef(right.recursiveRef)
+	}
+
 	for _, binding := range left.bindings {
 		bc.bindings = append(bc.bindings, binding)
 		bc.bindingByTag[binding.tag] = binding
 		bc.bindingByTable[binding.table] = binding
 	}
 
 	for _, binding := range right.bindings {
-		if _, ok := bc.bindingByTable[binding.table]; ok {
+		if existing, ok := bc.bindingByTable[binding.table]; ok && existing != binding && !bc.hiddenByAlias(existing) {
 			return moerr.NewInvalidInputf(ctx, "table '%s' specified more than once", binding.table)
 		}
 
@@ -497,7 +569,11 @@ func (bc *BindContext) mergeContexts(ctx context.Context, left, right *BindConte
 	}
 
 	for col, binding := range right.bindingByCol {
-		if _, ok := bc.bindingByCol[col]; ok {
+		// The block of a recursive member knows the columns of the recursive
+		// reference before its FROM clause is merged into it. They do not
+		// conflict with the same columns of the reference itself.
+		existing, ok := bc.bindingByCol[col]
+		if ok && (existing == nil || binding == nil || existing.tag != binding.tag) {
 			bc.bindingByCol[col] = nil
 		} else {
 			bc.bindingByCol[col] = binding
@@ -562,15 +638,15 @@ func (bc *BindContext) replaceBinding(oldBinding, newBinding *Binding) {
 }
 
 func (bc *BindContext) addUsingCol(col string, typ plan.Node_JoinType, left, right *BindContext) (*plan.Expr, error) {
-	leftBinding, ok := left.bindingByCol[col]
+	leftBinding, ok := left.bindingOfColumn(col)
 	if !ok {
 		return nil, moerr.NewBadFieldErrorf(bc.binder.GetContext(), "invalid input: column '%s' specified in USING clause does not exist in left table", col)
 	}
 	if leftBinding == nil {
 		return nil, moerr.NewInvalidInputf(bc.binder.GetContext(), "common column '%s' appears more than once in left table", col)
 	}
 
-	rightBinding, ok := right.bindingByCol[col]
+	rightBinding, ok := right.bindingOfColumn(col)
 	if !ok {
 		return nil, moerr.NewBadFieldErrorf(bc.binder.GetContext(), "invalid input: column '%s' specified in USING clause d
```

**File**: `pkg/sql/plan/query_builder.go` (modified, +9/-1)
```diff
@@ -18814,7 +18814,11 @@ func (builder *QueryBuilder) addBinding(nodeID int32, alias tree.AliasClause, ct
 			if node.NodeType == plan.Node_FUNCTION_SCAN {
 				return moerr.NewSyntaxError(builder.GetContext(), "Every table function must have an alias")
 			}
-			if node.NodeType == plan.Node_RECURSIVE_SCAN || node.NodeType == plan.Node_SINK_SCAN {
+			if node.NodeType == plan.Node_RECURSIVE_SCAN {
+				ctx.bindRecursiveRef(node.BindingTags[0])
+				return nil
+			}
+			if node.NodeType == plan.Node_SINK_SCAN {
 				return nil
 			}
 			table = tree.NewCStr(table, lower).Compare()
@@ -19002,6 +19006,10 @@ func (builder *QueryBuilder) addBinding(nodeID int32, alias tree.AliasClause, ct
 		}
 	}
 
+	if node.NodeType == plan.Node_RECURSIVE_SCAN {
+		ctx.setRecursiveRef(binding)
+	}
+
 	ctx.bindingTree = &BindingTreeNode{binding: binding}
 
 	return nil
```

**File**: `pkg/sql/plan/recursive_test.go` (modified, +164/-0)
```diff
@@ -17,6 +17,7 @@ package plan
 import (
 	"context"
 	"fmt"
+	"strings"
 	"testing"
 
 	"github.com/matrixorigin/matrixone/pkg/common/runtime"
@@ -661,3 +662,166 @@ func TestRecursiveCTEMemberLocalWithShadowsOuterName(t *testing.T) {
 		"with recursive t(n) as (select 1 union all (with u as (select 2) select n+1 from t where n < 3)) select n from t")
 	require.Len(t, members, 1, "a local WITH with a different name must not disable recursion")
 }
+
+// A recursive member over nation (n_nationkey, n_regionkey), region
+// (r_regionkey) and dept (deptno), with the reference at every place of a
+// join tree. No condition on the reference may be lost: that would leave a
+// cross join.
+func TestRecursiveCTEReferenceInNestedJoin(t *testing.T) {
+	const tail = " where r.n < 3"
+	const aliasTail = " where x.n < 3"
+	tests := []struct {
+		name   string
+		member string
+		joins  int
+	}{
+		{"comma form", "select b.r_regionkey, r.n + 1 from r, nation a, region b where r.d = a.n_nationkey and b.r_regionkey = a.n_regionkey and r.n < 3", 2},
+		{"first of three", "select b.r_regionkey, r.n + 1 from r join nation a on r.d = a.n_nationkey join region b on b.r_regionkey = a.n_regionkey" + tail, 2},
+		{"middle of three", "select b.r_regionkey, r.n + 1 from nation a join r on r.d = a.n_nationkey join region b on b.r_regionkey = a.n_regionkey" + tail, 2},
+		{"last of three", "select b.r_regionkey, r.n + 1 from nation a join region b on b.r_regionkey = a.n_regionkey join r on r.d = a.n_nationkey" + tail, 2},
+		{"first of four", "select b.r_regionkey, r.n + 1 from r join nation a on r.d = a.n_nationkey join region b on b.r_regionkey = a.n_regionkey join dept c on c.deptno = b.r_regionkey" + tail, 3},
+		{"third of four", "select b.r_regionkey, r.n + 1 from nation a join region b on b.r_regionkey = a.n_regionkey join r on r.d = a.n_nationkey join dept c on c.deptno = b.r_regionkey" + tail, 3},
+		{"parenthesized left side", "select b.r_regionkey, r.n + 1 from (r join nation a on r.d = a.n_nationkey) join region b on b.r_regionkey = a.n_regionkey" + tail, 2},
+		{"parenthesized right side", "select b.r_regionkey, r.n + 1 from region b join (nation a join r on r.d = a.n_nationkey) on b.r_regionkey = a.n_regionkey" + tail, 2},
+		{"join then comma", "select b.r_regionkey, r.n + 1 from r join nation a on r.d = a.n_nationkey, region b where b.r_regionkey = a.n_regionkey and r.n < 3", 2},
+		{"unqualified columns", "select r_regionkey, n + 1 from r join nation on d = n_nationkey join region on r_regionkey = n_regionkey where n < 3", 2},
+		{"alias", "select b.r_regionkey, x.n + 1 from r x join nation a on x.d = a.n_nationkey join region b on b.r_regionkey = a.n_regionkey" + aliasTail, 2},
+		{"alias and unqualified columns", "select r_regionkey, n + 1 from r x join nation on d = n_nationkey join region on r_regionkey = n_regionkey where n < 3", 2},
+		{"alias frees the name of the CTE", "select r.n_regionkey, x.n + 1 from r x join nation r on x.d = r.n_nationkey" + aliasTail, 1},
+		{"two members", "select b.r_regionkey, r.n + 1 from r join nation a on r.d = a.n_nationkey join region b on b.r_regionkey = a.n_regionkey" + tail +
+			" union select b.r_regionkey, r.n + 2 from nation a join r on r.d = a.n_regionkey join region b on b.r_regionkey = a.n_nationkey" + tail, 4},
+	}
+	for _, test := range tests {
+		for _, union := range []string{"union", "union all"} {
+			t.Run(test.name+"/"+union, func(t *testing.T) {
+				member := strings.ReplaceAll(test.member, " union ", " "+union+" ")
+				requireRecursiveMemberJoins(t, test.joins,
+					"with recursive r(d, n) as (select n_nationkey, 0 from nation "+union+" "+member+") select d, n from r")
+			})
+		}
+	}
+
+	for _, join := range []string{
+		"r join nation using (n_nationkey)",
+		"nation join r using (n_nationkey)",
+		"r x join nation using (n_nationkey)",
+		"r natural join nation",
+		"nation natural join r",
+		"r x natural join nation",
+	} {
+		t.Run(join, func(t *testing.T) {
+			requireRecursiveMemberJoins(t, 1,
+				"with recursive r(n_nationkey, n) as (select n_nationkey, 0 from nation union select n_regionkey, n + 1 from "+
+					join+" where n < 3) select * from r")
+			requireRecursiveMemberJoins(t, 2,
+				"with recursive r(n_nationkey, n) as (select n_nationkey, 0 from nation union select r_regionkey, n + 1 from ("+
+					join+") join region on r_regionkey = n_regionkey where n < 3) select * from r")
+		})
+	}
+}
+
+// An outer query may have a table, or a column, with the name that the
+// recursive reference has inside the member.
+func TestRecursiveCTEReferenceInNestedJoinHidesOuterQuery(t *testing.T) {
+	for _, key := range []string{"r.n_nationkey", "n_nationkey"} {
+		t.Run(key, func(t *testing.T) {
+			query := requireRecursiveMemberJoins(t, 2, `
+				select (with recursive r(n_nationkey, n) as (
+					select 1, 0
+					union
+					select b.r_regionkey, r.n + 1 from r
+					join dept a on `+key+` = a.deptno
+					join region b on b.r_regionkey = a.deptn
```

**File**: `pkg/sql/plan/types.go` (modified, +4/-0)
```diff
@@ -1337,6 +1337,10 @@ type BindContext struct {
 	bindingByTag   map[int32]*Binding //rel_pos
 	bindingByTable map[string]*Binding
 	bindingByCol   map[string]*Binding
+	// recursiveRef is the binding of the recursive CTE's reference to itself
+	// when the FROM item of this context contains it. Its columns are not in
+	// bindingByCol; see bindingOfColumn.
+	recursiveRef *Binding
 	// outerUsingCols maps an unqualified column name to the ordered list of
 	// leaf tables whose values must be COALESCEd to produce the merged value.
 	// Only populated when the column has been merged through at least one
```

**File**: `test/distributed/cases/recursive_cte/recursive_cte.result` (modified, +157/-0)
```diff
@@ -760,3 +760,160 @@ count(*)    sum(n)    min(n)    max(n)
 4    20    2    8
 drop table cte_26812_unfiltered_step;
 drop table cte_26812_seed_src;
+drop table if exists cte_join_person;
+drop table if exists cte_join_knows;
+create table cte_join_person(id bigint primary key, name varchar(16));
+create table cte_join_knows(d bigint, dst bigint, primary key(d, dst));
+insert into cte_join_person values (1, 'a'), (2, 'b'), (3, 'c'), (4, 'd'), (5, 'e'), (6, 'f');
+insert into cte_join_knows values (1, 2), (1, 3), (2, 4), (3, 4), (4, 5), (5, 6), (6, 1);
+with recursive r(d, n) as (select cast(1 as signed), 0 union select p.id, r.n + 1 from r, cte_join_knows k, cte_join_person p where r.d = k.d and p.id = k.dst and r.n < 3) select d, n from r order by n, d;
+➤ d[-5,64,0]  ¦  n[-5,64,0]  𝄀
+1  ¦  0  𝄀
+2  ¦  1  𝄀
+3  ¦  1  𝄀
+4  ¦  2  𝄀
+5  ¦  3
+with recursive r(d, n) as (select cast(1 as signed), 0 union all select p.id, r.n + 1 from r, cte_join_knows k, cte_join_person p where r.d = k.d and p.id = k.dst and r.n < 3) select d, n from r order by n, d;
+➤ d[-5,64,0]  ¦  n[-5,64,0]  𝄀
+1  ¦  0  𝄀
+2  ¦  1  𝄀
+3  ¦  1  𝄀
+4  ¦  2  𝄀
+4  ¦  2  𝄀
+5  ¦  3  𝄀
+5  ¦  3
+with recursive r(d, n) as (select cast(1 as signed), 0 union select p.id, r.n + 1 from r join cte_join_knows k on r.d = k.d join cte_join_person p on p.id = k.dst where r.n < 3) select d, n from r order by n, d;
+➤ d[-5,64,0]  ¦  n[-5,64,0]  𝄀
+1  ¦  0  𝄀
+2  ¦  1  𝄀
+3  ¦  1  𝄀
+4  ¦  2  𝄀
+5  ¦  3
+with recursive r(d, n) as (select cast(1 as signed), 0 union all select p.id, r.n + 1 from r join cte_join_knows k on r.d = k.d join cte_join_person p on p.id = k.dst where r.n < 3) select d, n from r order by n, d;
+➤ d[-5,64,0]  ¦  n[-5,64,0]  𝄀
+1  ¦  0  𝄀
+2  ¦  1  𝄀
+3  ¦  1  𝄀
+4  ¦  2  𝄀
+4  ¦  2  𝄀
+5  ¦  3  𝄀
+5  ¦  3
+with recursive r(d, n) as (select cast(1 as signed), 0 union select p.id, r.n + 1 from cte_join_knows k join r on r.d = k.d join cte_join_person p on p.id = k.dst where r.n < 3) select d, n from r order by n, d;
+➤ d[-5,64,0]  ¦  n[-5,64,0]  𝄀
+1  ¦  0  𝄀
+2  ¦  1  𝄀
+3  ¦  1  𝄀
+4  ¦  2  𝄀
+5  ¦  3
+with recursive r(d, n) as (select cast(1 as signed), 0 union select p.id, r.n + 1 from cte_join_knows k join cte_join_person p on p.id = k.dst join r on r.d = k.d where r.n < 3) select d, n from r order by n, d;
+➤ d[-5,64,0]  ¦  n[-5,64,0]  𝄀
+1  ¦  0  𝄀
+2  ¦  1  𝄀
+3  ¦  1  𝄀
+4  ¦  2  𝄀
+5  ¦  3
+with recursive r(d, n) as (select cast(1 as signed), 0 union select p.id, r.n + 1 from r join cte_join_knows k on r.d = k.d join cte_join_person p on p.id = k.dst join cte_join_person q on q.id = p.id where r.n < 3) select d, n from r order by n, d;
+➤ d[-5,64,0]  ¦  n[-5,64,0]  𝄀
+1  ¦  0  𝄀
+2  ¦  1  𝄀
+3  ¦  1  𝄀
+4  ¦  2  𝄀
+5  ¦  3
+with recursive r(d, n) as (select cast(1 as signed), 0 union select p.id, r.n + 1 from (r join cte_join_knows k on r.d = k.d) join cte_join_person p on p.id = k.dst where r.n < 3) select d, n from r order by n, d;
+➤ d[-5,64,0]  ¦  n[-5,64,0]  𝄀
+1  ¦  0  𝄀
+2  ¦  1  𝄀
+3  ¦  1  𝄀
+4  ¦  2  𝄀
+5  ¦  3
+with recursive r(d, n) as (select cast(1 as signed), 0 union select p.id, r.n + 1 from cte_join_person p join (cte_join_knows k join r on r.d = k.d) on p.id = k.dst where r.n < 3) select d, n from r order by n, d;
+➤ d[-5,64,0]  ¦  n[-5,64,0]  𝄀
+1  ¦  0  𝄀
+2  ¦  1  𝄀
+3  ¦  1  𝄀
+4  ¦  2  𝄀
+5  ¦  3
+with recursive r(d, n) as (select cast(1 as signed), 0 union select p.id, x.n + 1 from r x join cte_join_knows r on x.d = r.d join cte_join_person p on p.id = r.dst where x.n < 3) select d, n from r order by n, d;
+➤ d[-5,64,0]  ¦  n[-5,64,0]  𝄀
+1  ¦  0  𝄀
+2  ¦  1  𝄀
+3  ¦  1  𝄀
+4  ¦  2  𝄀
+5  ¦  3
+with recursive r(d, n) as (select id, 0 from cte_join_person where name = 'a' union select p.id, r.n + 1 from r join cte_join_knows k on r.d = k.d join cte_join_person p on p.id = k.dst where r.n < 3) select d, n from r order by n, d;
+➤ d[-5,64,0]  ¦  n[-5,64,0]  𝄀
+1  ¦  0  𝄀
+2  ¦  1  𝄀
+3  ¦  1  𝄀
+4  ¦  2  𝄀
+5  ¦  3
+with recursive r(d, n) as (select cast(1 as signed), 0 union select p.id, r.n + 1 from r, cte_join_knows k, cte_join_person p where r.d = k.d and p.id = k.dst and r.n < 2 union select p.id, r.n + 1 from r, cte_join_knows k, cte_join_person p where r.d = k.dst and p.id = k.d and r.n < 2) select d, n from r order by n, d;
+➤ d[-5,64,0]  ¦  n[-5,64,0]  𝄀
+1  ¦  0  𝄀
+2  ¦  1  𝄀
+3  ¦  1  𝄀
+6  ¦  1  𝄀
+1  ¦  2  𝄀
+4  ¦  2  𝄀
+5  ¦  2
+with recursive r(d, n) as (select cast(1 as signed), 0 union select p.id, r.n + 1 from r join cte_join_knows k on r.d = k.d join cte_join_person p on p.id = k.dst where r.n < 2 union select p.id, r.n + 1 from r join cte_join_knows k on r.d = k.dst join cte_join_person p on p.id = k.d where r.n < 2) select d, n from r order by n, d;
+➤ d[-5,64,0]  ¦  n[-5,64,0]  𝄀
+1  ¦  0  𝄀
+2  ¦  1  𝄀
+3  ¦  1  𝄀
+6  ¦  1  𝄀
+1  ¦  2  𝄀
+4  ¦  2  𝄀
+5  ¦  2
+with recursive r(d, n) as (select cast(1 as signe
```

**File**: `test/distributed/cases/recursive_cte/recursive_cte.sql` (modified, +50/-0)
```diff
@@ -87,3 +87,53 @@ with recursive base as (select n from cte_26812_unfiltered_step), r(n) as (selec
 with recursive base as (select id, n from cte_26812_seed_src), r(n) as (select n from base where id = 2 union all select r.n + base.n from r join base on base.id = 2 where r.n < 8) select count(*), sum(n), min(n), max(n) from r;
 drop table cte_26812_unfiltered_step;
 drop table cte_26812_seed_src;
+
+-- the recursive reference in a tree of explicit joins: every query of this
+-- section returns the rows of its comma form
+drop table if exists cte_join_person;
+drop table if exists cte_join_knows;
+create table cte_join_person(id bigint primary key, name varchar(16));
+create table cte_join_knows(d bigint, dst bigint, primary key(d, dst));
+insert into cte_join_person values (1, 'a'), (2, 'b'), (3, 'c'), (4, 'd'), (5, 'e'), (6, 'f');
+insert into cte_join_knows values (1, 2), (1, 3), (2, 4), (3, 4), (4, 5), (5, 6), (6, 1);
+
+-- comma form, UNION and UNION ALL
+with recursive r(d, n) as (select cast(1 as signed), 0 union select p.id, r.n + 1 from r, cte_join_knows k, cte_join_person p where r.d = k.d and p.id = k.dst and r.n < 3) select d, n from r order by n, d;
+with recursive r(d, n) as (select cast(1 as signed), 0 union all select p.id, r.n + 1 from r, cte_join_knows k, cte_join_person p where r.d = k.d and p.id = k.dst and r.n < 3) select d, n from r order by n, d;
+
+-- the reference as first, middle and last table of two joins
+with recursive r(d, n) as (select cast(1 as signed), 0 union select p.id, r.n + 1 from r join cte_join_knows k on r.d = k.d join cte_join_person p on p.id = k.dst where r.n < 3) select d, n from r order by n, d;
+with recursive r(d, n) as (select cast(1 as signed), 0 union all select p.id, r.n + 1 from r join cte_join_knows k on r.d = k.d join cte_join_person p on p.id = k.dst where r.n < 3) select d, n from r order by n, d;
+with recursive r(d, n) as (select cast(1 as signed), 0 union select p.id, r.n + 1 from cte_join_knows k join r on r.d = k.d join cte_join_person p on p.id = k.dst where r.n < 3) select d, n from r order by n, d;
+with recursive r(d, n) as (select cast(1 as signed), 0 union select p.id, r.n + 1 from cte_join_knows k join cte_join_person p on p.id = k.dst join r on r.d = k.d where r.n < 3) select d, n from r order by n, d;
+
+-- three joins, parentheses, an alias, a table in the anchor
+with recursive r(d, n) as (select cast(1 as signed), 0 union select p.id, r.n + 1 from r join cte_join_knows k on r.d = k.d join cte_join_person p on p.id = k.dst join cte_join_person q on q.id = p.id where r.n < 3) select d, n from r order by n, d;
+with recursive r(d, n) as (select cast(1 as signed), 0 union select p.id, r.n + 1 from (r join cte_join_knows k on r.d = k.d) join cte_join_person p on p.id = k.dst where r.n < 3) select d, n from r order by n, d;
+with recursive r(d, n) as (select cast(1 as signed), 0 union select p.id, r.n + 1 from cte_join_person p join (cte_join_knows k join r on r.d = k.d) on p.id = k.dst where r.n < 3) select d, n from r order by n, d;
+with recursive r(d, n) as (select cast(1 as signed), 0 union select p.id, x.n + 1 from r x join cte_join_knows r on x.d = r.d join cte_join_person p on p.id = r.dst where x.n < 3) select d, n from r order by n, d;
+with recursive r(d, n) as (select id, 0 from cte_join_person where name = 'a' union select p.id, r.n + 1 from r join cte_join_knows k on r.d = k.d join cte_join_person p on p.id = k.dst where r.n < 3) select d, n from r order by n, d;
+
+-- two recursive members: the comma form, then explicit joins
+with recursive r(d, n) as (select cast(1 as signed), 0 union select p.id, r.n + 1 from r, cte_join_knows k, cte_join_person p where r.d = k.d and p.id = k.dst and r.n < 2 union select p.id, r.n + 1 from r, cte_join_knows k, cte_join_person p where r.d = k.dst and p.id = k.d and r.n < 2) select d, n from r order by n, d;
+with recursive r(d, n) as (select cast(1 as signed), 0 union select p.id, r.n + 1 from r join cte_join_knows k on r.d = k.d join cte_join_person p on p.id = k.dst where r.n < 2 union select p.id, r.n + 1 from r join cte_join_knows k on r.d = k.dst join cte_join_person p on p.id = k.d where r.n < 2) select d, n from r order by n, d;
+
+-- USING and NATURAL joins compare the common column d
+with recursive r(d, n) as (select cast(1 as signed), 0 union select k.dst, r.n + 1 from r join cte_join_knows k using (d) where r.n < 3) select d, n from r order by n, d;
+with recursive r(d, n) as (select cast(1 as signed), 0 union select k.dst, r.n + 1 from r natural join cte_join_knows k where r.n < 3) select d, n from r order by n, d;
+with recursive r(d, n) as (select cast(1 as signed), 0 union select k.dst, r.n + 1 from cte_join_knows k natural join r where r.n < 3) select d, n from r order by n, d;
+with recursive r(d, n) as (select cast(1 as signed), 0 union select p.id, r.n + 1 from r natural join cte_join_knows k join cte_join_person p on p.id = k.dst where r.n < 3) select d, n from r order
```

---

### Incident Patch 3: `b301720c` (2026-12-21)
**Commit Message**: fix(hashjoin): count matched build rows against the statement's memory (#35387)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Fixes #35386

## What this PR does / why we need it:

A hash join that returns build rows (FULL OUTER JOIN, and right semi,
anti, single and outer joins) keeps a bitmap of matched build rows, as
large as the build, in each probe worker. It was allocated from
`proc.Mp()`, outside the statement's allocation account, so the
statement's memory limit did not see it.

- **Charged to the statement.** `newRightRowsMatched` allocates the
bitmap through the join's allocation account, at the site the hash join
already reserved for it (`hashJoinAllocationSiteMatchedRows`). The first
build and each spilled bucket both use it. The loop join does the same
since #35375.
- **Freed when the join stops.** Once the unmatched build rows are out,
the bitmap is freed instead of at the pipeline's reset, so a parent hash
build in the same pipeline does not see it as used. Joins that need the
bitmap always pass the bitmap sync before they stop. A 

**File**: `pkg/sql/colexec/hashjoin/exhaustion_test.go` (modified, +59/-0)
```diff
@@ -20,6 +20,7 @@ import (
 	"testing"
 
 	"github.com/matrixorigin/matrixone/pkg/common/hashmap"
+	"github.com/matrixorigin/matrixone/pkg/common/mpool"
 	"github.com/matrixorigin/matrixone/pkg/container/batch"
 	"github.com/matrixorigin/matrixone/pkg/container/types"
 	"github.com/matrixorigin/matrixone/pkg/container/vector"
@@ -359,3 +360,61 @@ func BenchmarkRightSemiProbeExhaustion(b *testing.B) {
 		})
 	}
 }
+
+// The bitmap of matched build rows counts against the statement's memory: each
+// probe worker has one, as large as the build.
+func TestRightJoinMatchedRowsUseAllocationAccount(t *testing.T) {
+	build := make([]int32, 3*colexec.DefaultBatchSize)
+	for i := range build {
+		build[i] = int32(i)
+	}
+	newCase := func(t *testing.T) joinTestCase {
+		mp := mpool.MustNewZero()
+		t.Cleanup(func() { mpool.DeleteMPool(mp) })
+		typ := types.T_int32.ToType()
+		tc := newTestCaseWithMPool(t, mp, []types.Type{typ}, nil, [][]*plan.Expr{{newExpr(0, typ)}, {newExpr(0, typ)}})
+		t.Cleanup(func() { freeRightExistentialExhaustion(tc) })
+		return tc
+	}
+	t.Run("charged", func(t *testing.T) {
+		tc := newCase(t)
+		account := tc.arg.allocationAccount
+		require.NotNil(t, account)
+		probe := newHashJoinScriptChild([]*batch.Batch{makeInt32Batch(tc.proc, []int32{0})})
+		prepareRightExistentialExhaustion(t, tc, plan.Node_SEMI, makeInt32Batch(tc.proc, build), probe, false)
+		require.NotNil(t, tc.arg.ctr.rightRowsMatched)
+		require.Same(t, account, tc.arg.ctr.rightRowsMatched.MPool().ViewAccount())
+		withBitmap := account.Snapshot().Used
+		// The join frees the bitmap when it stops, not only at Reset.
+		got, _, err := collectRightExistentialExhaustion(tc)
+		require.NoError(t, err)
+		require.Equal(t, []int32{0}, got)
+		require.Nil(t, tc.arg.ctr.rightRowsMatched)
+		// The result batch takes a few bytes; the bitmap had one bit per row.
+		after := account.Snapshot().Used
+		require.Less(t, after, withBitmap)
+		require.Greater(t, withBitmap-after, uint64(len(build)/16))
+	})
+	t.Run("over the limit", func(t *testing.T) {
+		tc := newCase(t)
+		registry, err := mpool.NewAllocationAccountRegistry(1, 16)
+		require.NoError(t, err)
+		account, err := registry.Open(64) // less than the bitmap
+		require.NoError(t, err)
+		require.NoError(t, tc.arg.ClearAllocationAccount(tc.arg.allocationAccount))
+		require.NoError(t, tc.arg.SetAllocationAccount(account))
+		tc.arg.JoinType = plan.Node_SEMI
+		tc.arg.IsRightJoin = true
+		tc.arg.ResultCols = []colexec.ResultPos{colexec.NewResultPos(1, 0)}
+		tc.arg.AppendChild(newHashJoinScriptChild(nil))
+		resetHashBuildChildrenWithBatch(tc.barg, makeInt32Batch(tc.proc, build))
+		require.NoError(t, tc.arg.Prepare(tc.proc))
+		require.NoError(t, tc.barg.Prepare(tc.proc))
+		_, err = vm.Exec(tc.barg, tc.proc)
+		require.NoError(t, err)
+		err = tc.arg.build(tc.arg.OpAnalyzer, tc.proc)
+		require.ErrorIs(t, err, mpool.ErrAllocationAccountCapacity)
+		require.Nil(t, tc.arg.ctr.rightRowsMatched)
+		require.Zero(t, account.Snapshot().Used)
+	})
+}
```

**File**: `pkg/sql/colexec/hashjoin/join.go` (modified, +7/-8)
```diff
@@ -448,12 +448,15 @@ func (hashJoin *HashJoin) Call(proc *process.Process) (vm.CallResult, error) {
 			return result, nil
 
 		default:
+			// The unmatched build rows have been emitted: the bitmap is no
+			// longer needed, and keeping it until Reset would hold its memory
+			// while a parent in the same pipeline builds its own hash table.
+			ctr.rightMatchedIter = nil
+			ctr.freeRightRowsMatched(proc)
 			// A local shuffle probe has consumed the last result, including
 			// unmatched build rows. Do not pin the build through a blocking
 			// parent (partition, sort or aggregation) until pipeline Reset.
 			if hashJoin.IsShuffle && hashJoin.NumCPU <= 1 && ctr.spillEngine == nil && !hashJoin.IsAsof() && ctr.mp != nil {
-				ctr.rightMatchedIter = nil
-				ctr.freeRightRowsMatched(proc)
 				ctr.cleanHashMap()
 			}
 			result.Batch = nil
@@ -635,9 +638,7 @@ func (hashJoin *HashJoin) build(analyzer process.Analyzer, proc *process.Process
 
 	if hashJoin.EmitUnmatchedBuild() {
 		if ctr.rightRowCnt > 0 {
-			ctr.rightRowsMatched.Free()
-			ctr.rightRowsMatched, err = colexec.NewRowBitmap(ctr.rightRowCnt, proc.Mp())
-			if err != nil {
+			if err = ctr.newRightRowsMatched(hashJoin, proc); err != nil {
 				return err
 			}
 		}
@@ -722,9 +723,7 @@ func (hashJoin *HashJoin) getSpilledInputBatch(proc *process.Process, analyzer p
 						ctr.rightRowCnt = jm.GetRowCount()
 						ctr.probeHashOnPK = hashJoin.HashOnPK || ctr.mp.HashOnUnique()
 						if hashJoin.EmitUnmatchedBuild() && ctr.rightRowCnt > 0 {
-							ctr.rightRowsMatched.Free()
-							ctr.rightRowsMatched, allocationErr =
-								colexec.NewRowBitmap(ctr.rightRowCnt, proc.Mp())
+							allocationErr = ctr.newRightRowsMatched(hashJoin, proc)
 							ctr.rightMatchedIter = nil
 						}
 					}
```

**File**: `pkg/sql/colexec/hashjoin/spill_integration_test.go` (modified, +9/-0)
```diff
@@ -16,6 +16,8 @@ package hashjoin
 
 import (
 	"slices"
+
+	"github.com/matrixorigin/matrixone/pkg/common/bitmap"
 	"testing"
 
 	"github.com/matrixorigin/matrixone/pkg/common/mpool"
@@ -476,16 +478,23 @@ func TestShuffleFullOuterSpillTracksBuildMatchesWithoutRightOrientation(t *testi
 	require.Nil(t, buildResult.Batch)
 
 	resultRows := 0
+	var bitmaps []*bitmap.Bitmap // each spilled bucket gets its own
 	for {
 		result, err := vm.Exec(tc.arg, tc.proc)
 		require.NoError(t, err)
 		if result.Batch != nil {
 			resultRows += result.Batch.RowCount()
 		}
+		if m := tc.arg.ctr.rightRowsMatched; m != nil && !slices.Contains(bitmaps, m) {
+			bitmaps = append(bitmaps, m)
+			// The bitmap counts against the statement's memory.
+			require.Same(t, tc.arg.allocationAccount, m.MPool().ViewAccount())
+		}
 		if result.Status == vm.ExecStop {
 			break
 		}
 	}
+	require.Greater(t, len(bitmaps), 1, "the bitmaps of the spilled buckets")
 
 	// Half of each side overlaps: left-only + matched + right-only.
 	require.Equal(t, rows+rows/2, resultRows)
```

**File**: `pkg/sql/colexec/hashjoin/types.go` (modified, +23/-0)
```diff
@@ -589,6 +589,29 @@ func (ctr *container) cleanBatch(proc *process.Process) {
 	ctr.freeRightRowsMatched(proc)
 }
 
+// newRightRowsMatched replaces the bitmap of matched build rows with an empty
+// one for the current build. Each probe worker keeps its own, as large as the
+// build, and those of workers that are done wait for the merger: they count
+// against the statement's memory.
+func (ctr *container) newRightRowsMatched(hashJoin *HashJoin, proc *process.Process) (err error) {
+	ctr.rightRowsMatched.Free()
+	ctr.rightRowsMatched = nil
+	mp := proc.Mp()
+	if hashJoin.allocationAccount != nil {
+		mp, err = mp.WithAccount(
+			hashJoin.allocationAccount,
+			mpool.AllocationOwnerHashBuild,
+			hashJoinAllocationSiteMatchedRows,
+			mpool.AllocationCapacityClassDefault,
+		)
+		if err != nil {
+			return err
+		}
+	}
+	ctr.rightRowsMatched, err = colexec.NewRowBitmap(ctr.rightRowCnt, mp)
+	return err
+}
+
 func (ctr *container) freeRightRowsMatched(proc *process.Process) {
 	ctr.rightRowsMatched.Free()
 	ctr.rightRowsMatched = nil
```

#### Recent Merged Pull Requests:
- **PR #35399** (2026-12-21): perf: evaluate on the dictionary where the consumer reads DICT natively, and expand dense DICT selections faster (TPC-H Q1 -18%) (@fengttt)
- **PR #35396** (2026-12-21): docs: keep the MatrixOne quickstart hostname stable across Compose recreations (@MatrixAdventurer)
- **PR #35393** (2026-12-21): test(issues): wait for cross-CN catalog replay in the query publication lock test (@XuPeng-SH)
- **PR #35387** (2026-12-21): fix(hashjoin): count matched build rows against the statement's memory (@zuyu)
- **PR #35385** (2026-12-21): fix(proxy): close the admitted client socket only once (@aptend)
- **PR #35384** (2026-12-21): perf(mergecte): deduplicate keys of several integers without strings (@zuyu)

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

## X. proxy): close the admitted client socket only once

**RULE**:
When implementing operations in `pkg/proxy/client_close_logging_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `21d2402a`: proxy): close the admitted client socket only once. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/proxy/client_close_logging_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"sync"

func TestConnectionAdmissionConnCloseOnce(t *testing.T) {
	t.Run("unexpected first close remains visible", func(t *testing.T) {
		local, peer := net.Pipe()
		defer peer.Close()
		closeErr := errors.New("injected admission transport close failure")
		raw := &scriptedClientCloseConn{Conn: local, failAt: 1, err: closeErr}
		limiter := newConnectionLimiter(1, 1)
		lease, ok := limiter.acquire()
		require.True(t, ok)
		require.True(t, lease.bindTenant("tenant-a"))
		conn := &connectionAdmissionConn{Conn: raw, lease: lease}

		require.ErrorIs(t, conn.Close(), closeErr)
		require.NoError(t, conn.Close())
		require.Equal(t, int32(1), raw.closes.Load())
		require.Equal(t, 0, limiter.total)
		require.Empty(t, limiter.byTenant)
	})

	t.Run("concurrent closes execute transport close once", func(t *testing.T) {
		const closerCount = 16
		local, peer := net.Pipe()
		defer peer.Close()
		closeErr := errors.New("injected concurrent transport close failure")
		raw := &scriptedClientCloseConn{Conn: local, failAt: 1, err: closeErr}
		limiter := newConnectionLimiter(1, 1)
		lease, ok := limiter.acquire()
		require.True(t, ok)
		conn := &connectionAdmissionConn{Conn: raw, lease: lease}

		star
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `21d2402a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
