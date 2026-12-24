# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: matrixorigin-matrixone-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin-matrixone-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T03:04:35.548Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-matrixorigin-matrixone-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin-matrixone-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T03:04:35.548Z`  
> **Learning ID**: `LEARN-EVO-matrixorigin-matrixone-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin-matrixone-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source**: github ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Source Version**: `4e167906`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-24T03:04:28.753Z  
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
> **Harvest Timestamp**: 2026-12-24T03:04:28.748Z  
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
- **Issue #35886** (2026-12-23): **disttae: avoid scanning unrelated CN statistics on logtail unsubscribe [4.2-dev]**
  *Symptoms*: ## What type of PR is this?  - [ ] API-change - [x] BUG - [ ] Improvement - [ ] Documentation - [ ] Feature - [ ] Test and CI - [ ] Code Refactoring  ## Which issue(s) this PR fixes:  Related to #35881. Main counterpart #35884.  ## What this PR does / why we need it:  A logtail unsubscribe holds the subscription write lock through `GlobalStats.RemoveTid`. The former cleanup examined unrelated keys once per retired table. During a QA wave, all four consumers were in unsubscribe cleanup across six samples. One held the lock in map iteration while the others waited in four of those samples. The resulting queue also delayed callers waiting for a logtail timestamp.  Group cache entries by table ID, keeping the first full `StatsInfoKey` inline and allocating a secondary map only for additional keys of the same table. Lookups still compare the full key and distinguish a cached nil from a miss. Cleanup is independent of unrelated tables. No reverse index, asynchronous cleanup or new lock is needed.  On 4.2-dev, change only the published statistics cache. This branch has a separate lifetime for its scheduling records. Keep that lifetime, existing lock scope, and all waiter notifications intact.  This leaves the subscription protocol, timestamps, unsubscribe interval, transaction logic, and SQL semantics unchanged. Independent contention on application hot rows can still occur. No deployment or hotfix change is part of this PR.  ### Verification  - Ran the full `./pkg/vm/engine/disttae

- **Issue #35878** (2026-12-23): **[4.2-dev] test(iscp): wait for each async IVFFLAT index before checking top-k results**
  *Symptoms*: ## What type of PR is this?  - [ ] API-change - [ ] BUG - [ ] Improvement - [ ] Documentation - [ ] Feature - [x] Test and CI - [ ] Code Refactoring  ## Which issue(s) this PR fixes:  issue #35592  ## What this PR does / why we need it:  The original multi-CN PROXY run returned the old top three IDs on three tables after a 30-second wait. The logs showed zero rows affected when those jobs tried to record completion. An index write can become visible before the job records progress, so a fixed delay cannot establish that every index has caught up.  Both vector suites now wait for each of their four async IVFFLAT jobs to finish the initial snapshot and report a nonempty watermark. After INSERT and UPDATE, each test reads the actual commit timestamp for each table from `table_changes` and waits for the corresponding error-free job to reach it. A stalled job fails the bounded progress check. All 40 ordered top-k checks remain in place, including the change from `[1, 7, 2]` to `[7, 2, 3]` after UPDATE.  This PR adds regression coverage on `4.2-dev`, which already guards against missed completion writes. It changes only the two SQL cases and their expected results. It leaves scheduling, vector algorithms and the reported `4.2.9-hotfix` build unchanged.  QA required: yes  Please verify both cases through multi-CN PROXY on 4.2-dev with all four indexes active in each case. Confirm that every job advances through UPDATE and that row 1 leaves the low cluster. The same-instance runs bel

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

### Incident Patch 1: `4c1422a3` (2026-12-23)
**Commit Message**: fix(sql): prevent a filter from failing on rows that other filters drop (#35795)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Fixes #35574

## What this PR does / why we need it:

The filters of one scan or filter step run in the order of their
estimated cost. If the first one fails on a row (integer overflow, a bad
cast, a bad regular expression), the query fails, even if another filter
of the same step drops that row:

```sql
create table t (id bigint, v bigint);
insert into t values (1, 1), (2, 9223372036854775807);
select id from t where v + 1 > 0 and id <> 2;   -- could fail with an overflow; now: 1
```

**Change.** A filter that fails on a row's value moves behind the other
filters of its step and is evaluated again on the rows they leave. A
single failing filter then fails the query only for a row that passes
all the others. It stays behind for the later batches. The plan does not
change.

**Errors.** If a batch fails after all, the query reports the first
error of that batch. Up to there the filters run in their given order,
as on main,

**File**: `pkg/sql/colexec/filter/filter.go` (modified, +20/-3)
```diff
@@ -98,11 +98,12 @@ func (filter *Filter) Prepare(proc *process.Process) (err error) {
 
 	filter.ctr.allExecutors = append(filter.ctr.allExecutors, filter.ctr.runtimeExecutors...)
 	filter.ctr.allExecutors = append(filter.ctr.allExecutors, filter.ctr.executors...)
+	filter.ctr.retry.Reset()
 
 	return
 }
 
-func (filter *Filter) Call(proc *process.Process) (vm.CallResult, error) {
+func (filter *Filter) Call(proc *process.Process) (_ vm.CallResult, err error) {
 	analyzer := filter.OpAnalyzer
 	if filter.ctr.rejectWithoutInput {
 		filter.ctr.subjectReuseAdmissionDone = true
@@ -142,11 +143,14 @@ func (filter *Filter) Call(proc *process.Process) (vm.CallResult, error) {
 	rows := filter.ctr.predBitmap(proc)
 	firstInvocation := !filter.ctr.subjectReuseAdmissionDone
 	filter.ctr.subjectReuseAdmissionDone = true
-	for i := range filter.ctr.allExecutors {
+	order := filter.ctr.retry.Begin(len(filter.ctr.allExecutors))
+	defer filter.ctr.retry.FirstError(&err)
+	for pos := 0; pos < len(order); pos++ {
+		i := order[pos]
 		if filterBat.IsEmpty() {
 			break
 		}
-		if firstInvocation && !filter.OwnsConstantCastWarnings && i >= len(filter.ctr.runtimeExecutors) {
+		if firstInvocation && !filter.OwnsConstantCastWarnings && i >= len(filter.ctr.runtimeExecutors) && !filter.ctr.retry.Retried(i) {
 			staticIndex := i - len(filter.ctr.runtimeExecutors)
 			executor := colexec.ReuseFilterExpressionExecutor(filter.FilterExprs[staticIndex], filter.ctr.executors[staticIndex], filterBat.RowCount())
 			filter.ctr.executors[staticIndex] = executor
@@ -156,6 +160,10 @@ func (filter *Filter) Call(proc *process.Process) (vm.CallResult, error) {
 		var vec *vector.Vector
 		vec, err = filter.ctr.allExecutors[i].Eval(proc, []*batch.Batch{filterBat}, nil)
 		if err != nil {
+			if filter.postpone(proc, pos, i, err, filterBat, nil) {
+				pos--
+				continue
+			}
 			return vm.CancelResult, err
 		}
 
@@ -213,6 +221,15 @@ func (filter *Filter) Call(proc *process.Process) (vm.CallResult, error) {
 	return result, nil
 }
 
+// postpone moves filter i, which failed at position pos, behind the others if
+// they may drop the row it failed on. An assertion reports its violation as an
+// error and is never postponed.
+func (filter *Filter) postpone(proc *process.Process, pos, i int, err error, bat *batch.Batch, mask *bitmap.Bitmap) bool {
+	static := i - len(filter.ctr.runtimeExecutors)
+	return static >= 0 && !filter.IsAssert &&
+		filter.ctr.retry.Postpone(proc, pos, err, filter.FilterExprs, len(filter.ctr.runtimeExecutors), filter.ctr.allExecutors[i], bat, mask)
+}
+
 // predBitmap returns the filter's scratch bitmap for one predicate's TRUE
 // rows, owned by the filter's pool; a pool change (a new execution) releases
 // the old words.
```

**File**: `pkg/sql/colexec/filter/filter_retry_test.go` (added, +221/-0)
```diff
@@ -0,0 +1,221 @@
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
+package filter
+
+import (
+	"math"
+	"math/rand"
+	"strconv"
+	"testing"
+
+	"github.com/matrixorigin/matrixone/pkg/common/bitmap"
+	"github.com/matrixorigin/matrixone/pkg/common/mpool"
+	"github.com/matrixorigin/matrixone/pkg/container/batch"
+	"github.com/matrixorigin/matrixone/pkg/container/types"
+	"github.com/matrixorigin/matrixone/pkg/container/vector"
+	"github.com/matrixorigin/matrixone/pkg/pb/plan"
+	"github.com/matrixorigin/matrixone/pkg/sql/colexec"
+	"github.com/matrixorigin/matrixone/pkg/testutil"
+	"github.com/matrixorigin/matrixone/pkg/vm"
+	"github.com/matrixorigin/matrixone/pkg/vm/process"
+	"github.com/stretchr/testify/require"
+)
+
+// big is the largest BIGINT, on which v + 1 overflows.
+const big = math.MaxInt64
+
+func retryTestExprs(t *testing.T, proc *process.Process) (overflowV, overflowW, idNot2, idNot3, idOver9, constant, fixed *plan.Expr) {
+	bigint := types.T_int64.ToType().PlanType()
+	col := func(pos int32) *plan.Expr {
+		return &plan.Expr{Typ: bigint, Expr: &plan.Expr_Col{Col: &plan.ColRef{ColPos: pos}}}
+	}
+	lit := func(v int64) *plan.Expr {
+		return &plan.Expr{Typ: bigint, Expr: &plan.Expr_Lit{Lit: &plan.Literal{Value: &plan.Literal_I64Val{I64Val: v}}}}
+	}
+	overflow := func(arg *plan.Expr) *plan.Expr {
+		return orLikeOperatorBind(t, proc, ">", orLikeOperatorBind(t, proc, "+", arg, lit(1)), lit(0))
+	}
+	return overflow(col(1)), overflow(col(2)), orLikeOperatorBind(t, proc, "<>", col(0), lit(2)),
+		orLikeOperatorBind(t, proc, "<>", col(0), lit(3)), orLikeOperatorBind(t, proc, ">", col(0), lit(9)), overflow(lit(big)),
+		orLikeOperatorBind(t, proc, "<", col(0), orLikeOperatorBind(t, proc, "+", lit(big), lit(1)))
+}
+
+func retryTestBatch(t *testing.T, mp *mpool.MPool, rows [][3]int64) *batch.Batch {
+	bat := batch.NewWithSize(3)
+	for i := range bat.Vecs {
+		bat.Vecs[i] = vector.NewVec(types.T_int64.ToType(), mp)
+		for _, row := range rows {
+			require.NoError(t, vector.AppendFixed(bat.Vecs[i], row[i], false, mp))
+		}
+	}
+	bat.SetRowCount(len(rows))
+	return bat
+}
+
+type retryTestCase struct {
+	name    string
+	filters []*plan.Expr
+	blocks  [][][3]int64
+	want    [][]int64 // the ids kept per block; nil: the query fails
+}
+
+func retryTestCases(t *testing.T, proc *process.Process) []retryTestCase {
+	v, w, not2, not3, over9, constant, fixed := retryTestExprs(t, proc)
+	bad2 := [][3]int64{{1, 1, 1}, {2, big, 1}, {3, 1, 1}, {4, 1, 1}}
+	bad23 := [][3]int64{{1, 1, 1}, {2, big, 1}, {3, 1, big}, {4, 1, 1}}
+	good := [][3]int64{{2, 5, 5}, {5, 5, 5}}
+	return []retryTestCase{
+		{"no row fails", []*plan.Expr{v, not2}, [][][3]int64{good}, [][]int64{{5}}},
+		{"a later filter drops the row", []*plan.Expr{v, not2}, [][][3]int64{bad2, good, bad2}, [][]int64{{1, 3, 4}, {5}, {1, 3, 4}}},
+		{"the last of three drops the row", []*plan.Expr{v, not3, not2}, [][][3]int64{bad2}, [][]int64{{1, 4}}},
+		{"in the middle", []*plan.Expr{not3, v, not2}, [][][3]int64{bad2}, [][]int64{{1, 4}}},
+		{"two filters fail", []*plan.Expr{v, w, not2, not3}, [][][3]int64{bad23, good}, [][]int64{{1, 4}, {5}}},
+		{"no row is left", []*plan.Expr{v, over9}, [][][3]int64{bad2, bad2}, [][]int64{{}, {}}},
+		{"the row passes the others", []*plan.Expr{v, not3}, [][][3]int64{bad2}, nil},
+		{"the others drop nothing", []*plan.Expr{v, over9}, [][][3]int64{{{10, big, 1}}}, nil},
+		{"one of two rows stays", []*plan.Expr{v, w, not2}, [][][3]int64{bad23}, nil},
+		{"alone", []*plan.Expr{v}, [][][3]int64{bad2}, nil},
+		{"a fixed part fails", []*plan.Expr{fixed, not2}, [][][3]int64{{{2, 1, 1}}}, nil},
+		{"no column", []*plan.Expr{constant, not2}, [][][3]int64{bad2}, nil},
+	}
+}
+
+// A filter fails the query only for a row that passes all other filters.
+func TestFilterRetriesFailedFilter(t *testing.T) {
+	for _, selected := range []bool{false, true} {
+		proc := testutil.NewProc(t)
+		for _, tc := range retryTestCases(t, proc) {
+			name := tc.name + map[bool]string{false: ", compacted", true: ", selected"}[selected]
+			t.Run(name, func(t *testing.T) {
+				inputs := make([]*batch.Batch, len(tc.blocks))
+				for i, rows := range tc.blocks {
+					inputs[i] = retryTestBatch(t, proc.Mp(), rows)
+				}
+				arg := &Filter{FilterExprs: tc.filters}
+				// Twice: a second execution starts with the given order again.
+				for range 2 {
+					arg.Children = nil
+					arg.AppendChild(colexec.NewM
```

**File**: `pkg/sql/colexec/filter/selection.go` (modified, +10/-3)
```diff
@@ -50,7 +50,7 @@ func (filter *Filter) SetSelectionOutput(allowed bool) { filter.ctr.selection.ou
 // is ANDed into the selection bitmap. The result is the input itself, an
 // empty batch, a selected view (when the parent accepts it) or a compacted
 // copy.
-func (filter *Filter) selectionCall(proc *process.Process, input *batch.Batch) (*batch.Batch, error) {
+func (filter *Filter) selectionCall(proc *process.Process, input *batch.Batch) (_ *batch.Batch, err error) {
 	analyzer := filter.OpAnalyzer
 	s := &filter.ctr.selection
 	input.PhysicalView(&s.physical)
@@ -78,8 +78,11 @@ func (filter *Filter) selectionCall(proc *process.Process, input *batch.Batch) (
 	filter.ctr.picks.NewBatch()
 	firstInvocation := !filter.ctr.subjectReuseAdmissionDone
 	filter.ctr.subjectReuseAdmissionDone = true
-	for i := range filter.ctr.allExecutors {
-		if firstInvocation && !filter.OwnsConstantCastWarnings && i >= len(filter.ctr.runtimeExecutors) {
+	order := filter.ctr.retry.Begin(len(filter.ctr.allExecutors))
+	defer filter.ctr.retry.FirstError(&err)
+	for pos := 0; pos < len(order); pos++ {
+		i := order[pos]
+		if firstInvocation && !filter.OwnsConstantCastWarnings && i >= len(filter.ctr.runtimeExecutors) && !filter.ctr.retry.Retried(i) {
 			staticIndex := i - len(filter.ctr.runtimeExecutors)
 			executor := colexec.ReuseFilterExpressionExecutor(filter.FilterExprs[staticIndex], filter.ctr.executors[staticIndex], physicalRows)
 			filter.ctr.executors[staticIndex] = executor
@@ -93,6 +96,10 @@ func (filter *Filter) selectionCall(proc *process.Process, input *batch.Batch) (
 		}
 		vec, err := filter.ctr.allExecutors[i].Eval(proc, []*batch.Batch{physical}, mask)
 		if err != nil {
+			if filter.postpone(proc, pos, i, err, physical, mask) {
+				pos--
+				continue
+			}
 			return nil, err
 		}
 		if proc.OperatorOutofMemory(int64(vec.Size())) {
```

**File**: `pkg/sql/colexec/filter/types.go` (modified, +1/-0)
```diff
@@ -75,6 +75,7 @@ type container struct {
 	buf                       *batch.Batch
 	executors                 []colexec.ExpressionExecutor
 	picks                     *colexec.ValuePicks // the value picks executors share
+	retry                     colexec.FilterRetry
 	runtimeExecutors          []colexec.ExpressionExecutor
 	allExecutors              []colexec.ExpressionExecutor // = executors + runtimeExecutor, do not free this executors
 	subjectReuseAdmissionDone bool
```

**File**: `pkg/sql/colexec/filter_retry.go` (added, +203/-0)
```diff
@@ -0,0 +1,203 @@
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
+package colexec
+
+import (
+	"errors"
+	"regexp/syntax"
+	"slices"
+
+	"github.com/matrixorigin/matrixone/pkg/common/bitmap"
+	"github.com/matrixorigin/matrixone/pkg/common/moerr"
+	"github.com/matrixorigin/matrixone/pkg/container/batch"
+	"github.com/matrixorigin/matrixone/pkg/pb/plan"
+	"github.com/matrixorigin/matrixone/pkg/sql/plan/function"
+	"github.com/matrixorigin/matrixone/pkg/vm/process"
+)
+
+// FilterRetry is the evaluation order of an operator's filters. The order is
+// the given one until a filter fails on a row's value. That filter then moves
+// behind the others and is evaluated again on the rows they leave. So a single
+// failing filter fails the query only for a row that passes all others. If
+// several fail, each on a row that only another failing one would drop, the
+// query fails, as it does in any order. A failed filter stays behind for the
+// later batches, which likely hold such rows too.
+//
+// If the batch fails after all, its error is the first one (FirstError). Up to
+// there every filter ran in the given order, so the retry changes no error of the
+// first batch that has one.
+//
+// The operator must narrow the batch only after a successful evaluation.
+type FilterRetry struct {
+	order []int
+	// failedAt[i] is the number of rows filter i last failed on in this
+	// batch, or -1.
+	failedAt []int
+	// first is the first error of this batch, set once a filter has failed.
+	first error
+}
+
+// Reset restores the given order, for the operator's next execution.
+func (r *FilterRetry) Reset() { r.order = r.order[:0] }
+
+// Begin starts a batch and returns the order of the n filters. Postpone
+// changes the returned slice.
+func (r *FilterRetry) Begin(n int) []int {
+	if len(r.order) != n {
+		r.order, r.failedAt = slices.Grow(r.order[:0], n)[:n], slices.Grow(r.failedAt[:0], n)[:n]
+		for i := range n {
+			r.order[i], r.failedAt[i] = i, -1
+		}
+	} else if r.first != nil {
+		for i := range r.failedAt {
+			r.failedAt[i] = -1
+		}
+	}
+	r.first = nil
+	return r.order
+}
+
+// FirstError replaces *err, with which the operator ends a batch, by the first
+// error of the batch if a filter was postponed. Begin must have started the batch.
+func (r *FilterRetry) FirstError(err *error) {
+	if *err != nil && r.first != nil {
+		*err = r.first
+	}
+}
+
+// Retried reports whether filter i has failed in this batch.
+func (r *FilterRetry) Retried(i int) bool { return r.failedAt[i] >= 0 }
+
+// Postpone moves the filter at pos, which failed with err on bat's rows (those
+// mask selects), behind the others. It reports whether it did: position pos
+// then holds the next filter to evaluate. If not, the batch fails.
+// exprs are the expressions of the filters from first on.
+func (r *FilterRetry) Postpone(
+	proc *process.Process, pos int, err error, exprs []*plan.Expr, first int,
+	executor ExpressionExecutor, bat *batch.Batch, mask *bitmap.Bitmap,
+) bool {
+	i := r.order[pos]
+	rows := bat.RowCount()
+	if mask != nil {
+		rows = mask.Count()
+	}
+	// Another filter can only help if it has not failed on these rows itself.
+	if r.failedAt[i] == rows || !isRowValueError(err) ||
+		!slices.ContainsFunc(r.order[pos+1:], func(j int) bool { return r.failedAt[j] != rows }) {
+		return false
+	}
+	if reads, again := canEvaluateAgain(exprs[i-first]); !reads || !again {
+		return false
+	}
+	// The filters behind it now run although this one failed. One with an effect
+	// must not: the query may still fail, and the effect would remain.
+	for _, j := range r.order[pos+1:] {
+		if _, again := canEvaluateAgain(exprs[j-first]); !again {
+			return false
+		}
+	}
+	// The failed evaluation may have left warnings with the statement, and the
+	// next one would add them again: see whether it has any.
+	probe := &process.WarningProbe{}
+	child := proc.NewNoContextChildProc(0)
+	child.Ctx = proc.Ctx
+	child.WarningSink = probe
+	if _, again := executor.Eval(child, []*batch.Batch{bat}, mask); !isRowValueError(again) || probe.Warned() ||
+		fixedPartFails(child, exprs[i-first]) {
+		return false
+	}
+	if r.first == nil {
+		r.first = err
+	}
+	r.failedAt[i] = rows
+	copy(r.order[pos:], r.order[pos+1:])
+	r.order[len(r.order)-1] = i
+	return true
+}
+
+// fixedPartFails reports whether a part of expr that reads no column fails, such
+// as an overflow between literals. Such an error is 
```

**File**: `pkg/sql/colexec/filter_retry_test.go` (added, +206/-0)
```diff
@@ -0,0 +1,206 @@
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
+package colexec
+
+import (
+	"cmp"
+	"math"
+	"regexp"
+	"testing"
+
+	"github.com/matrixorigin/matrixone/pkg/common/bitmap"
+	"github.com/matrixorigin/matrixone/pkg/common/moerr"
+	"github.com/matrixorigin/matrixone/pkg/container/batch"
+	"github.com/matrixorigin/matrixone/pkg/container/types"
+	"github.com/matrixorigin/matrixone/pkg/container/vector"
+	"github.com/matrixorigin/matrixone/pkg/pb/plan"
+	"github.com/matrixorigin/matrixone/pkg/sql/plan/function"
+	"github.com/matrixorigin/matrixone/pkg/testutil"
+	"github.com/matrixorigin/matrixone/pkg/vm/process"
+	"github.com/stretchr/testify/require"
+)
+
+// failingExecutor is a filter that fails with err and may warn.
+type failingExecutor struct {
+	ExpressionExecutor
+	err   error
+	warns bool
+	calls int
+}
+
+func (e *failingExecutor) Eval(proc *process.Process, _ []*batch.Batch, _ *bitmap.Bitmap) (*vector.Vector, error) {
+	e.calls++
+	if e.warns {
+		proc.GetWarningSink().(interface{ AppendWarningCount(uint64) }).AppendWarningCount(1)
+	}
+	return nil, e.err
+}
+
+func retryTestCall(t *testing.T, proc *process.Process, name string, args ...*plan.Expr) *plan.Expr {
+	argTypes := make([]types.Type, len(args))
+	for i, arg := range args {
+		argTypes[i] = types.MustTypeFromPlan(arg.Typ)
+	}
+	f, err := function.GetFunctionByName(proc.Ctx, name, argTypes)
+	require.NoError(t, err)
+	ret := f.GetReturnType()
+	return &plan.Expr{Typ: ret.PlanType(), Expr: &plan.Expr_F{F: &plan.Function{
+		Func: &plan.ObjectRef{Obj: f.GetEncodedOverloadID(), ObjName: name}, Args: args}}}
+}
+
+func TestFilterRetry(t *testing.T) {
+	proc := testutil.NewProc(t)
+	outer := &process.WarningProbe{}
+	proc.WarningSink = outer
+	column := &plan.Expr{Typ: types.T_int64.ToType().PlanType(), Expr: &plan.Expr_Col{Col: &plan.ColRef{}}}
+	rowError := moerr.NewOutOfRangeNoCtx("int", "")
+	rows := func(n int) *batch.Batch {
+		bat := batch.NewWithSize(0)
+		bat.SetRowCount(n)
+		return bat
+	}
+	columns := []*plan.Expr{column, column, column}
+	executor := &failingExecutor{err: rowError}
+	postpone := func(r *FilterRetry, pos, n int) bool {
+		return r.Postpone(proc, pos, rowError, columns, 0, executor, rows(n), nil)
+	}
+
+	t.Run("one filter fails", func(t *testing.T) {
+		var r FilterRetry
+		order := r.Begin(3)
+		require.Equal(t, []int{0, 1, 2}, order)
+		require.True(t, postpone(&r, 0, 10))
+		require.Equal(t, []int{1, 2, 0}, order)
+		require.True(t, r.Retried(0))
+		require.False(t, r.Retried(1))
+		require.False(t, postpone(&r, 2, 5), "no filter is left to drop the row")
+		require.Equal(t, []int{1, 2, 0}, r.Begin(3), "it stays behind for the next batch")
+		require.False(t, r.Retried(0))
+		r.Reset()
+		require.Equal(t, []int{0, 1, 2}, r.Begin(3))
+		require.Equal(t, []int{0, 1}, r.Begin(2))
+	})
+	t.Run("two filters fail", func(t *testing.T) {
+		var r FilterRetry
+		order := r.Begin(3)
+		require.True(t, postpone(&r, 0, 10))
+		require.True(t, postpone(&r, 0, 10))
+		require.Equal(t, []int{2, 0, 1}, order)
+		// Filter 2 dropped rows: 0 fails again, and 1 may drop its row.
+		require.True(t, postpone(&r, 1, 6))
+		require.Equal(t, []int{2, 1, 0}, order)
+		require.False(t, postpone(&r, 1, 6), "all others failed on the same rows")
+	})
+	t.Run("the rest dropped no row", func(t *testing.T) {
+		var r FilterRetry
+		r.Begin(2)
+		require.True(t, postpone(&r, 0, 10))
+		require.False(t, postpone(&r, 1, 10))
+	})
+	t.Run("the first error of a batch", func(t *testing.T) {
+		result := func(r *FilterRetry, err error) error {
+			r.FirstError(&err)
+			return err
+		}
+		later := moerr.NewQueryInterrupted(proc.Ctx)
+		var r FilterRetry
+		r.Begin(2)
+		require.Equal(t, later, result(&r, later), "no filter was postponed")
+		require.True(t, postpone(&r, 0, 10))
+		require.NoError(t, result(&r, nil))
+		require.Equal(t, rowError, result(&r, later))
+		r.Begin(2)
+		require.Equal(t, later, result(&r, later), "another batch")
+		require.True(t, postpone(&r, 0, 10))
+		r.Reset()
+		r.Begin(2)
+		require.Equal(t, later, result(&r, later), "another execution")
+	})
+	t.Run("a mask selects the rows", func(t *testing.T) {
+		mask := &bitmap.Bitmap{}
+		mask.InitWithSize(10, proc.Mp())
+		defer mask.Free()
+		mask.AddRange(0, 4)
+		var r FilterRetry
+		r.Begin(2)
+		require.True(t, r.Postpone(proc, 0, rowError, columns, 0, executor, rows(10), mask))
+		require.Equal(t, 4, r.fail
```

**File**: `pkg/sql/colexec/table_scan/filter_retry_test.go` (added, +220/-0)
```diff
@@ -0,0 +1,220 @@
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
+package table_scan
+
+import (
+	"math"
+	"math/rand"
+	"strconv"
+	"testing"
+
+	"github.com/matrixorigin/matrixone/pkg/common/mpool"
+	"github.com/matrixorigin/matrixone/pkg/container/batch"
+	"github.com/matrixorigin/matrixone/pkg/container/types"
+	"github.com/matrixorigin/matrixone/pkg/container/vector"
+	"github.com/matrixorigin/matrixone/pkg/pb/plan"
+	"github.com/matrixorigin/matrixone/pkg/testutil"
+	"github.com/matrixorigin/matrixone/pkg/vm/engine"
+	"github.com/matrixorigin/matrixone/pkg/vm/process"
+	"github.com/stretchr/testify/require"
+)
+
+// big is the largest BIGINT, on which v + 1 overflows.
+const big = math.MaxInt64
+
+func retryTestExprs(t *testing.T, proc *process.Process) (overflowV, overflowW, idNot2, idNot3, idOver9, constant, fixed *plan.Expr) {
+	bigint := types.T_int64.ToType().PlanType()
+	col := func(pos int32) *plan.Expr {
+		return &plan.Expr{Typ: bigint, Expr: &plan.Expr_Col{Col: &plan.ColRef{ColPos: pos}}}
+	}
+	lit := func(v int64) *plan.Expr {
+		return &plan.Expr{Typ: bigint, Expr: &plan.Expr_Lit{Lit: &plan.Literal{Value: &plan.Literal_I64Val{I64Val: v}}}}
+	}
+	overflow := func(arg *plan.Expr) *plan.Expr {
+		return orLikeOperatorBind(t, proc, ">", orLikeOperatorBind(t, proc, "+", arg, lit(1)), lit(0))
+	}
+	return overflow(col(1)), overflow(col(2)), orLikeOperatorBind(t, proc, "<>", col(0), lit(2)),
+		orLikeOperatorBind(t, proc, "<>", col(0), lit(3)), orLikeOperatorBind(t, proc, ">", col(0), lit(9)), overflow(lit(big)),
+		orLikeOperatorBind(t, proc, "<", col(0), orLikeOperatorBind(t, proc, "+", lit(big), lit(1)))
+}
+
+func retryTestBatch(t *testing.T, mp *mpool.MPool, rows [][3]int64) *batch.Batch {
+	bat := batch.NewWithSize(3)
+	for i := range bat.Vecs {
+		bat.Vecs[i] = vector.NewVec(types.T_int64.ToType(), mp)
+		for _, row := range rows {
+			require.NoError(t, vector.AppendFixed(bat.Vecs[i], row[i], false, mp))
+		}
+	}
+	bat.SetRowCount(len(rows))
+	return bat
+}
+
+type retryTestCase struct {
+	name    string
+	filters []*plan.Expr
+	blocks  [][][3]int64
+	want    [][]int64 // the ids kept per block; nil: the query fails
+}
+
+func retryTestCases(t *testing.T, proc *process.Process) []retryTestCase {
+	v, w, not2, not3, over9, constant, fixed := retryTestExprs(t, proc)
+	bad2 := [][3]int64{{1, 1, 1}, {2, big, 1}, {3, 1, 1}, {4, 1, 1}}
+	bad23 := [][3]int64{{1, 1, 1}, {2, big, 1}, {3, 1, big}, {4, 1, 1}}
+	good := [][3]int64{{2, 5, 5}, {5, 5, 5}}
+	return []retryTestCase{
+		{"no row fails", []*plan.Expr{v, not2}, [][][3]int64{good}, [][]int64{{5}}},
+		{"a later filter drops the row", []*plan.Expr{v, not2}, [][][3]int64{bad2, good, bad2}, [][]int64{{1, 3, 4}, {5}, {1, 3, 4}}},
+		{"the last of three drops the row", []*plan.Expr{v, not3, not2}, [][][3]int64{bad2}, [][]int64{{1, 4}}},
+		{"in the middle", []*plan.Expr{not3, v, not2}, [][][3]int64{bad2}, [][]int64{{1, 4}}},
+		{"two filters fail", []*plan.Expr{v, w, not2, not3}, [][][3]int64{bad23, good}, [][]int64{{1, 4}, {5}}},
+		{"no row is left", []*plan.Expr{v, over9}, [][][3]int64{bad2, bad2}, [][]int64{{}, {}}},
+		{"the row passes the others", []*plan.Expr{v, not3}, [][][3]int64{bad2}, nil},
+		{"the others drop nothing", []*plan.Expr{v, over9}, [][][3]int64{{{10, big, 1}}}, nil},
+		{"one of two rows stays", []*plan.Expr{v, w, not2}, [][][3]int64{bad23}, nil},
+		{"alone", []*plan.Expr{v}, [][][3]int64{bad2}, nil},
+		{"a fixed part fails", []*plan.Expr{fixed, not2}, [][][3]int64{{{2, 1, 1}}}, nil},
+		{"no column", []*plan.Expr{constant, not2}, [][][3]int64{bad2}, nil},
+	}
+}
+
+// A filter fails the query only for a row that passes all other filters, in
+// each way a scan evaluates its filters.
+func TestTableScanRetriesFailedFilter(t *testing.T) {
+	bigint := types.T_int64.ToType().PlanType()
+	for _, mode := range []string{"eager", "late", "select"} {
+		proc := testutil.NewProc(t)
+		for _, tc := range retryTestCases(t, proc) {
+			t.Run(tc.name+", "+mode, func(t *testing.T) {
+				scan := &TableScan{Attrs: []string{"id", "v", "w"}, Types: []plan.Type{bigint, bigint, bigint}, FilterExprs: tc.filters}
+				for range 2 {
+					require.NoError(t, scan.Prepare(proc))
+					for i, rows := range tc.blocks {
+						bat := retryTestBatch(t, scan.mp(proc), rows)
+						var res engine.ReaderFilterResult
+						var err error
+						switch mode {
+						case "eager":
+							_, err = scan.eva
```

**File**: `pkg/sql/colexec/table_scan/reader_selection.go` (modified, +11/-4)
```diff
@@ -38,7 +38,7 @@ func (tableScan *TableScan) selectReaderFilter(proc *process.Process, bat *batch
 // first partial selection is evaluated only over the surviving rows, gathered
 // into a private flat batch, and its result is composed back onto the
 // block's rows with InitDeposit. No row list is built.
-func (tableScan *TableScan) selectPredicateMask(proc *process.Process, input *batch.Batch, loaded []int) (engine.ReaderFilterResult, error) {
+func (tableScan *TableScan) selectPredicateMask(proc *process.Process, input *batch.Batch, loaded []int) (_ engine.ReaderFilterResult, err error) {
 	executors := tableScan.ctr.allFilterExecutors
 	first := !tableScan.ctr.subjectReuseAdmissionDone
 	tableScan.ctr.subjectReuseAdmissionDone = true
@@ -74,15 +74,22 @@ func (tableScan *TableScan) selectPredicateMask(proc *process.Process, input *ba
 
 	current := input
 	selected := false
-	for i := range executors {
-		if first && i >= len(tableScan.ctr.runtimeFilterExecutors) {
+	order := tableScan.ctr.filterRetry.Begin(len(executors))
+	defer tableScan.ctr.filterRetry.FirstError(&err)
+	for at := 0; at < len(order); at++ {
+		i := order[at]
+		if first && i >= len(tableScan.ctr.runtimeFilterExecutors) && !tableScan.ctr.filterRetry.Retried(i) {
 			index := i - len(tableScan.ctr.runtimeFilterExecutors)
 			executor := colexec.ReuseFilterExpressionExecutor(tableScan.FilterExprs[index], tableScan.ctr.filterExecutors[index], current.RowCount())
 			tableScan.ctr.filterExecutors[index] = executor
 			tableScan.ctr.allFilterExecutors[i] = executor
 		}
 		value, err := executors[i].Eval(proc, []*batch.Batch{current}, nil)
 		if err != nil {
+			if tableScan.postponeFilter(proc, at, i, err, current) {
+				at--
+				continue
+			}
 			return engine.ReaderFilterResult{}, err
 		}
 		if !value.GetType().IsBoolean() {
@@ -135,7 +142,7 @@ func (tableScan *TableScan) selectPredicateMask(proc *process.Process, input *ba
 		if keep.IsEmpty() {
 			return engine.ReaderFilterResult{Mask: keep}, nil
 		}
-		if i+1 < len(executors) {
+		if at+1 < len(order) {
 			// The survivors are gathered from input by keep, so they may be
 			// refilled while current still names them: value, the only
 			// thing read from current, has been consumed into keep.
```

---

### Incident Patch 2: `8f00e3d5` (2026-12-23)
**Commit Message**: fix(sql): reject DECIMAL foreign-key matches across packed lengths (#34473)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

issue #33574

## What this PR does / why we need it:

A non-NULL child `DECIMAL(10,3)` value could reference a `DECIMAL(10,2)`
parent with the same numeric value. MySQL 8.0.46 rejects that write when
the declarations have different packed index lengths.

Extend the planner's existing TIME foreign-key check to DECIMAL for
cross-table child writes, existing-row validation during ALTER, and
parent UPDATE and DELETE actions. Keep schema creation, scalar DECIMAL
equality, and the composite-key NULL exemption. Equal packed lengths,
self-references, and declarations outside MySQL's DECIMAL limits retain
their existing MatrixOne semantics.

Legacy catalog entries that encode a self-reference with the table ID
now retain numeric DECIMAL matching for row-level checks. The
zero-sentinel form continues to use statement-level FK validation.

For `INSERT IGNORE ... ON DUPLICATE KEY UPDATE`, exempt rows with any
NULL foreign-key component f

**File**: `pkg/sql/colexec/fklookup/membership.go` (modified, +4/-0)
```diff
@@ -38,6 +38,7 @@ type Constraint struct {
 	OfferedCols           []int32
 	ParentKeys, ChildKeys []*plan.Expr
 	PointLookup           bool
+	EmptyParent           bool // planner proved that no parent key can match
 	// A nil key visits all projected parent rows. A point visit returns at
 	// most one nonempty batch after verifying the predicate on visible rows.
 	Visit func(*process.Process, *mpool.MPool, *mpool.AllocationAccount, *vector.Vector, func(*batch.Batch) error) error
@@ -104,6 +105,9 @@ func (p *Membership) Lookup(proc *process.Process, bat *batch.Batch, row int, co
 			return true, nil // MATCH SIMPLE
 		}
 	}
+	if p.EmptyParent {
+		return false, nil // avoid opening the parent or evaluating comparison casts
+	}
 	if p.index == nil && p.PointLookup {
 		key := bat.Vecs[cols[0]]
 		if p.pointKeys == nil {
```

**File**: `pkg/sql/compile/odku_parent.go` (modified, +8/-6)
```diff
@@ -44,21 +44,23 @@ func (c *Compile) compileODKUParents(checks []plan.ODKUForeignKeyCheck) []fklook
 		if check.ParentScan == nil {
 			continue
 		}
-		emptyParent := slices.ContainsFunc(check.ParentScan.FilterList, plan2.IsFalseExpr)
-		sourceFactory := c.compileTableSource(check.ParentScan)
 		input := make([]int32, len(check.OfferedCols))
 		for j, ref := range check.OfferedCols {
 			input[j] = ref.ColPos
 		}
+		if slices.ContainsFunc(check.ParentScan.FilterList, plan2.IsFalseExpr) {
+			parents = append(parents, fklookup.Constraint{
+				Index: i, Cols: check.ColIdxList, OfferedCols: input, EmptyParent: true,
+			})
+			continue
+		}
+		sourceFactory := c.compileTableSource(check.ParentScan)
 		parents = append(parents, fklookup.Constraint{
 			Index: i, Cols: check.ColIdxList,
 			OfferedCols: input,
 			ParentKeys:  check.ParentKeys, ChildKeys: check.ChildKeys,
-			PointLookup: !emptyParent && canProbeODKUParentKey(check),
+			PointLookup: canProbeODKUParentKey(check),
 			Visit: func(proc *process.Process, mp *mpool.MPool, account *mpool.AllocationAccount, key *vector.Vector, visit func(*batch.Batch) error) (err error) {
-				if emptyParent {
-					return nil
-				}
 				var filter *plan.Expr
 				if key != nil {
 					filter, err = readutil.ConstructInExpr(proc.Ctx, check.ParentScan.TableDef.Cols[0].Name, key)
```

**File**: `pkg/sql/plan/bind_insert.go` (modified, +3/-3)
```diff
@@ -2379,7 +2379,7 @@ func (builder *QueryBuilder) appendModernChildFkMarkOks(
 					return 0, nil, moerr.NewInternalErrorf(builder.GetContext(),
 						"foreign-key parent column %s not found", referencedNames[i])
 				}
-				if !foreignKeyTimeTypesCanMatch(declaredChildType, parentCol.Typ) {
+				if !foreignKeyTypesCanMatch(declaredChildType, parentCol.Typ, fk.ForeignTbl == tableDef.TblId) {
 					// No parent key can match. Keep row validation without
 					// casting or locking a key that cannot reference a parent.
 					continue lockFK
@@ -2548,7 +2548,7 @@ func (builder *QueryBuilder) appendModernChildFkMarkOks(
 			}
 			parentPos := parentColId2Pos[fk.ForeignCols[k]]
 			parentTyp := parentTableDef.Cols[parentPos].Typ
-			canMatch = canMatch && foreignKeyTimeTypesCanMatch(childDef.Typ, parentTyp)
+			canMatch = canMatch && foreignKeyTypesCanMatch(childDef.Typ, parentTyp, fk.ForeignTbl == tableDef.TblId)
 
 			childExpr := &plan.Expr{Typ: childTyp, Expr: &plan.Expr_Col{Col: &plan.ColRef{RelPos: selectTag, ColPos: int32(childPos)}}}
 			// Under statement IGNORE a NULL in this column never reaches the write:
@@ -2762,7 +2762,7 @@ func (builder *QueryBuilder) bindODKUForeignKey(bindCtx *BindContext, child *pla
 		col := parent.Cols[idx]
 		projection.Cols = append(projection.Cols, col)
 		childPos := check.ColIdxList[i]
-		if !foreignKeyTimeTypesCanMatch(child.Cols[childPos].Typ, col.Typ) {
+		if !foreignKeyTypesCanMatch(child.Cols[childPos].Typ, col.Typ, fk.ForeignTbl == child.TblId) {
 			check.ParentScan.FilterList = []*plan.Expr{MakeFalseExpr()}
 		}
 		equal, err := BindFuncExprImplByPlanExpr(builder.GetContext(), "=", []*plan.Expr{
```

**File**: `pkg/sql/plan/build_delete_fk.go` (modified, +2/-2)
```diff
@@ -1024,7 +1024,7 @@ func buildGeneratedFkSharedLockTarget(
 			return nil, nil, nil, plan.Type{}, false, false, moerr.NewInternalErrorf(
 				builder.GetContext(), "missing foreign-key column for %s", fk.Name)
 		}
-		if !isSelfRef && !foreignKeyTimeTypesCanMatch(cCol.Typ, pCol.Typ) {
+		if !foreignKeyTypesCanMatch(cCol.Typ, pCol.Typ, isSelfRef) {
 			return nil, nil, nil, plan.Type{}, false, false, nil
 		}
 		referencedNames[i] = pCol.Name
@@ -1465,7 +1465,7 @@ func appendRecomputedGeneratedParentFkCheck(
 				lExpr := GetColExpr(cCol.Typ, leftRelPos, posByID[childColID])
 				rExpr := GetColExpr(pCol.Typ, rightKeyRelPos, int32(i))
 				lExpr.GetCol().Name, rExpr.GetCol().Name = cCol.Name, pCol.Name
-				if !isSelfRef && !foreignKeyTimeTypesCanMatch(cCol.Typ, pCol.Typ) {
+				if !foreignKeyTypesCanMatch(cCol.Typ, pCol.Typ, isSelfRef) {
 					joinConds[i] = MakeFalseExpr()
 					continue
 				}
```

**File**: `pkg/sql/plan/build_dml_util.go` (modified, +1/-1)
```diff
@@ -3516,7 +3516,7 @@ func appendJoinNodeForParentFkCheck(builder *QueryBuilder, bindCtx *BindContext,
 
 				parentColumnName := col.Name
 				childColumnName := id2name[fk.Cols[fkIdx]]
-				if !foreignKeyTimeTypesCanMatch(typMap[childColumnName], col.Typ) {
+				if !foreignKeyTypesCanMatch(typMap[childColumnName], col.Typ, fk.ForeignTbl == tableDef.TblId) {
 					parentFilters = []*plan.Expr{MakeFalseExpr()}
 				}
 
```

**File**: `pkg/sql/plan/build_test.go` (modified, +39/-0)
```diff
@@ -8767,6 +8767,45 @@ func TestChildInsertLockKeyUsesParentDecimalType(t *testing.T) {
 	t.Fatal("decimal parent shared lock not found")
 }
 
+func TestInsertDecimalSelfForeignKeyCatalogEncodings(t *testing.T) {
+	for _, encoding := range []string{"zero_sentinel", "physical_table_id", "external_table_id"} {
+		t.Run(encoding, func(t *testing.T) {
+			mock := NewMockOptimizer(true, newPlanTestProcess(t))
+			table := mock.ctxt.tables["replace_fk_c"]
+			table.Cols[0].Typ = plan.Type{Id: int32(types.T_decimal64), Width: 10, Scale: 2}
+			table.Cols[1].Typ = plan.Type{Id: int32(types.T_decimal64), Width: 10, Scale: 3}
+			fk := DeepCopyFkey(table.Fkeys[0])
+			switch encoding {
+			case "zero_sentinel":
+				fk.ForeignTbl = 0
+			case "physical_table_id":
+				fk.ForeignTbl = table.TblId
+			case "external_table_id":
+				mock.ctxt.tables["replace_fk_p"].Cols[0].Typ = table.Cols[0].Typ
+			}
+			table.Fkeys = []*plan.ForeignKeyDef{fk}
+
+			pl, err := runOneStmt(mock, t, "INSERT INTO replace_fk_c VALUES (2.00, 1.000)")
+			require.NoError(t, err)
+			query := pl.GetQuery()
+			parentLookup := slices.ContainsFunc(query.Nodes, func(node *plan.Node) bool {
+				return node.NodeType == plan.Node_JOIN && node.JoinType == plan.Node_MARK
+			})
+			assert.Equal(t, encoding == "physical_table_id", parentLookup, "row-level FK parent lookup")
+			if encoding == "zero_sentinel" {
+				require.NotEmpty(t, query.DetectSqls)
+				require.Contains(t, query.DetectSqls[0], "except select distinct")
+			} else {
+				require.Empty(t, query.DetectSqls)
+				builder := NewQueryBuilder(plan.Query_INSERT, mock.CurrentContext(), false, true)
+				check, err := builder.bindODKUForeignKey(NewBindContext(builder, nil), table, fk, 0, nil, true)
+				require.NoError(t, err)
+				require.Equal(t, encoding == "external_table_id", slices.ContainsFunc(check.ParentScan.FilterList, IsFalseExpr))
+			}
+		})
+	}
+}
+
 func TestChildInsertChainsMultipleForeignKeyLocks(t *testing.T) {
 	mock := NewMockOptimizer(true, newPlanTestProcess(t))
 	child := mock.ctxt.tables["replace_fk_c"]
```

**File**: `pkg/sql/plan/build_util.go` (modified, +45/-20)
```diff
@@ -3661,17 +3661,41 @@ func makeForeignKeyLockExpr(ctx context.Context, child *Expr, parent plan.Type,
 	return expr, false, err
 }
 
-// InnoDB matches TIME foreign keys using the packed index value, which has
-// zero, one, two or three fractional bytes for precisions 0, 1–2, 3–4 and 5–6.
-// Different lengths cannot match. Within a length, the encoding represents
-// the same value on both sides and the ordinary TIME comparison suffices.
-func foreignKeyTimeTypesCanMatch(child, parent plan.Type) bool {
-	return child.Id != int32(types.T_time) || parent.Id != int32(types.T_time) ||
-		(child.Scale+1)/2 == (parent.Scale+1)/2
+// InnoDB compares packed index values in foreign key lookups. TIME and
+// cross-table DECIMAL keys with different packed lengths cannot match.
+func foreignKeyTypesCanMatch(child, parent plan.Type, selfReference bool) bool {
+	if child.Id != parent.Id {
+		return true
+	}
+	if selfReference {
+		return true
+	}
+	oid := types.T(child.Id)
+	if oid == types.T_time {
+		// Precisions 0, 1–2, 3–4 and 5–6 use 0, 1, 2 and 3 fractional bytes.
+		return (child.Scale+1)/2 == (parent.Scale+1)/2
+	}
+	// Legacy self FKs can reach row-level validation with the physical table ID.
+	// Keep the existing numeric DECIMAL comparison for those checks.
+	if !oid.IsDecimal() || child.Width == parent.Width && child.Scale == parent.Scale {
+		return true
+	}
+	childBytes, parentBytes := mysqlDecimalPackedBytes(child), mysqlDecimalPackedBytes(parent)
+	return childBytes == 0 || parentBytes == 0 || childBytes == parentBytes
+}
+
+// mysqlDecimalPackedBytes returns zero for declarations outside MySQL's range.
+// The integer and fractional parts are each packed in nine-digit groups.
+func mysqlDecimalPackedBytes(typ plan.Type) int32 {
+	if typ.Width < 1 || typ.Width > 65 || typ.Scale < 0 || typ.Scale > 30 || typ.Scale > typ.Width {
+		return 0
+	}
+	integerDigits := typ.Width - typ.Scale
+	return 4*(integerDigits/9+typ.Scale/9) + (integerDigits%9+1)/2 + (typ.Scale%9+1)/2
 }
 
-// A cross-table FK with different packed TIME widths cannot identify any
-// child rows for a parent action. Self references retain their existing rules.
+// An external FK whose packed lengths differ cannot identify any child rows
+// for a parent action. Self references retain their existing rules.
 func foreignKeyReferencesMatchableParent(fk *plan.ForeignKeyDef, child, parent *plan.TableDef) bool {
 	if child.TblId == parent.TblId {
 		return fk.ForeignTbl == 0 || fk.ForeignTbl == parent.TblId
@@ -3680,16 +3704,17 @@ func foreignKeyReferencesMatchableParent(fk *plan.ForeignKeyDef, child, parent *
 		return false
 	}
 	for i, id := range fk.Cols {
-		for _, col := range child.Cols {
-			if col.ColId != id || col.Typ.Id != int32(types.T_time) {
-				continue
-			}
-			for _, refCol := range parent.Cols {
-				if refCol.ColId == fk.ForeignCols[i] && !foreignKeyTimeTypesCanMatch(col.Typ, refCol.Typ) {
-					return false
-				}
-			}
-			break
+		col := FindColumnByColId(child.Cols, id)
+		if col == nil {
+			continue
+		}
+		oid := types.T(col.Typ.Id)
+		if oid != types.T_time && !oid.IsDecimal() {
+			continue
+		}
+		refCol := FindColumnByColId(parent.Cols, fk.ForeignCols[i])
+		if refCol != nil && !foreignKeyTypesCanMatch(col.Typ, refCol.Typ, false) {
+			return false
 		}
 	}
 	return true
@@ -3743,7 +3768,7 @@ func genSqlForCheckFKConstraints(ctx context.Context,
 		for i, childID := range fkey.Cols {
 			child := FindColumnByColId(colsOfChild, childID)
 			parent := FindColumnByColId(colsOfParent, fkey.ForeignCols[i])
-			if !foreignKeyTimeTypesCanMatch(child.Typ, parent.Typ) {
+			if !foreignKeyTypesCanMatch(child.Typ, parent.Typ, false) {
 				// A composite foreign key with any NULL is exempt under MATCH SIMPLE.
 				return fmt.Sprintf("select count(*) = 0 from %s %s", childTableClause, where), nil
 			}
```

**File**: `pkg/sql/plan/build_util_test.go` (modified, +61/-0)
```diff
@@ -2115,3 +2115,64 @@ func TestExternalRoutineTypeRejectsUnrepresentableDecimalAttributes(t *testing.T
 		})
 	}
 }
+
+func TestMySQLDecimalPackedBytes(t *testing.T) {
+	tests := []struct {
+		name         string
+		width, scale int32
+		bytes        int32
+	}{
+		{"eight_integer_digits", 8, 0, 4},
+		{"nine_integer_digits", 9, 0, 4},
+		{"ten_integer_digits", 10, 0, 5},
+		{"eight_fractional_digits", 8, 8, 4},
+		{"nine_fractional_digits", 9, 9, 4},
+		{"ten_fractional_digits", 10, 10, 5},
+		{"separate_integer_and_fractional_groups", 18, 8, 9},
+		{"maximum_precision", 65, 0, 29},
+		{"maximum_precision_and_scale", 65, 30, 30},
+		{"precision_above_limit", 66, 0, 0},
+		{"scale_above_limit", 65, 31, 0},
+		{"scale_above_precision", 8, 9, 0},
+		{"zero_precision", 0, 0, 0},
+		{"negative_scale", 9, -1, 0},
+	}
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			typ := plan.Type{Id: int32(types.T_decimal256), Width: tt.width, Scale: tt.scale}
+			require.Equal(t, tt.bytes, mysqlDecimalPackedBytes(typ))
+		})
+	}
+}
+
+func TestForeignKeyDecimalTypesCanMatch(t *testing.T) {
+	decimal := func(width, scale int32) plan.Type {
+		return plan.Type{Id: int32(types.T_decimal256), Width: width, Scale: scale}
+	}
+	tests := []struct {
+		name          string
+		child, parent plan.Type
+		canMatch      bool
+	}{
+		{"same_declaration", decimal(65, 30), decimal(65, 30), true},
+		{"same_length", decimal(62, 0), decimal(63, 0), true},
+		{"different_length", decimal(65, 0), decimal(65, 30), false},
+		{"different_precision", decimal(63, 30), decimal(65, 30), false},
+		{"precision_fallback", decimal(66, 0), decimal(65, 30), true},
+		{"scale_fallback", decimal(65, 31), decimal(65, 30), true},
+	}
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			require.Equal(t, tt.canMatch, foreignKeyTypesCanMatch(tt.child, tt.parent, false))
+			require.Equal(t, tt.canMatch, foreignKeyTypesCanMatch(tt.parent, tt.child, false))
+		})
+	}
+}
+
+func TestForeignKeySelfReferenceCanMatchDifferentPackedWidths(t *testing.T) {
+	child := plan.Type{Id: int32(types.T_time), Scale: 3}
+	parent := plan.Type{Id: int32(types.T_time), Scale: 0}
+
+	require.True(t, foreignKeyTypesCanMatch(child, parent, true))
+	require.False(t, foreignKeyTypesCanMatch(child, parent, false))
+}
```

---

### Incident Patch 3: `e038b8dd` (2026-12-23)
**Commit Message**: fix(plan): resolve mixed JSON results in IFNULL, IF and CASE (#35864)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

issue #31544

## What this PR does / why we need it:

In MySQL mode, `IFNULL(JSON_EXTRACT(doc, '$.a'), 'x')` failed during type resolution even when the path existed. The binder lowers `IFNULL` to `CASE`, so the planner must resolve the JSON value and the fallback before it can select a branch.

Share the existing `COALESCE` result-type rules with `IF` and `CASE`. JSON mixed with character or numeric values uses unbounded `TEXT`. JSON with only JSON or untyped NULL peers stays JSON. Binary peers still produce an error. Condition evaluation and native-mode rules are unchanged.

QA required: yes

Please verify the user-visible SQL results in MySQL mode after merge. A JSON null should render as `null`, a present number as `7`, and a missing path should select `x`. The reported JSON-null condition already returned `n` on the target base and remains covered as a control.

### Validation

- On base `1ecfdd9d822e`, all three reported `IFN

**File**: `pkg/sql/plan/function/func_binary.go` (modified, +17/-10)
```diff
@@ -1303,9 +1303,10 @@ func coalesceBinaryStringReturnType(resultOID types.T, parameters []types.Type)
 	return resultOID.ToType()
 }
 
-// coalesceJSONResult must run before the generic string-numeric rule. It scans
-// every branch so a numeric argument cannot hide a bounded or binary JSON cast.
-func coalesceJSONResult(overloads []overload, inputs []types.Type) (checkResult, bool) {
+// conditionalJSONType checks all value branches before the generic string/numeric
+// rule can select a bounded VARCHAR or hide a binary peer. JSON with only JSON
+// or untyped NULL peers stays on the ordinary JSON resolution path.
+func conditionalJSONType(inputs []types.Type) (target types.Type, handled, valid bool) {
 	hasJSON := false
 	hasCharacter := false
 	hasNumeric := false
@@ -1328,19 +1329,25 @@ func coalesceJSONResult(overloads []overload, inputs []types.Type) (checkResult,
 		}
 	}
 	if !hasJSON {
-		return checkResult{}, false
+		return types.Type{}, false, true
 	}
 	if hasBinary {
-		return newCheckResultWithFailure(failedFunctionParametersWrong), true
+		return types.Type{}, true, false
 	}
-	if hasOther && !hasNumeric {
-		return checkResult{}, false
+	if !hasNumeric && (hasOther || !hasCharacter) {
+		return types.Type{}, false, true
 	}
-	if !hasCharacter && !hasNumeric {
+	return commonConditionalStringType(types.T_text.ToType(), inputs), true, true
+}
+
+func coalesceJSONResult(overloads []overload, inputs []types.Type) (checkResult, bool) {
+	target, handled, valid := conditionalJSONType(inputs)
+	if !handled {
 		return checkResult{}, false
 	}
-
-	target := commonConditionalStringType(types.T_text.ToType(), inputs)
+	if !valid {
+		return newCheckResultWithFailure(failedFunctionParametersWrong), true
+	}
 	for i, over := range overloads {
 		if len(over.args) != 1 || over.args[0] != target.Oid {
 			continue
```

**File**: `pkg/sql/plan/function/operatorSet.go` (modified, +20/-0)
```diff
@@ -923,6 +923,20 @@ func caseCheckTypes(_ []overload, inputs []types.Type) checkResult {
 			return newCheckResultWithCast(0, finalTypes)
 		}
 
+		if retType, handled, valid := conditionalJSONType(source); handled {
+			if !valid {
+				return newCheckResultWithFailure(failedFunctionParametersWrong)
+			}
+			finalTypes := make([]types.Type, l)
+			for i := range finalTypes {
+				if isValue(i) {
+					finalTypes[i] = retType
+				} else {
+					finalTypes[i] = caseConditionFinalType(inputs, i)
+				}
+			}
+			return newCheckResultWithCast(0, finalTypes)
+		}
 		if retType, ok := binaryStringCommonType(source); ok {
 			finalTypes := make([]types.Type, len(inputs))
 			for i := range finalTypes {
@@ -1399,6 +1413,12 @@ func iffCheckTypes(_ []overload, inputs []types.Type) checkResult {
 				return newCheckResultWithCast(0, finalTypes)
 			}
 		}
+		if retType, handled, valid := conditionalJSONType(source); handled {
+			if !valid {
+				return newCheckResultWithFailure(failedFunctionParametersWrong)
+			}
+			return newCheckResultWithCast(0, []types.Type{conditionType, retType, retType})
+		}
 		if retType, ok := binaryStringCommonType(source); ok {
 			return newCheckResultWithCast(0, []types.Type{conditionType, retType, retType})
 		}
```

**File**: `pkg/sql/plan/function/operatorSet_test.go` (modified, +55/-0)
```diff
@@ -2600,6 +2600,61 @@ func TestCoalesceBoundedStringBranchesKeepTheirDomain(t *testing.T) {
 	}
 }
 
+func TestConditionalJSONResultBranches(t *testing.T) {
+	ctx := context.Background()
+	j, b, n := types.T_json.ToType(), types.T_bool.ToType(), types.T_int64.ToType()
+	v, null := types.New(types.T_varchar, 1, 0), types.T_any.ToType()
+
+	for _, tt := range []struct {
+		name   string
+		fn     string
+		inputs []types.Type
+		want   []types.T
+	}{
+		{"ifnull lowering", "case", []types.Type{b, v, j}, []types.T{types.T_bool, types.T_text, types.T_text}},
+		{"if JSON condition", "if", []types.Type{j, j, v}, []types.T{types.T_json, types.T_text, types.T_text}},
+		{"if null condition", "if", []types.Type{null, types.T_char.ToType(), j}, []types.T{types.T_bool, types.T_text, types.T_text}},
+		{"if numeric peer", "if", []types.Type{n, j, n}, []types.T{types.T_int64, types.T_text, types.T_text}},
+		{"case without else", "case", []types.Type{n, j, j, types.T_text.ToType()}, []types.T{types.T_bool, types.T_text, types.T_json, types.T_text}},
+		{"late JSON after numeric", "case", []types.Type{b, v, b, n, b, null, j}, []types.T{types.T_bool, types.T_text, types.T_bool, types.T_text, types.T_bool, types.T_text, types.T_text}},
+	} {
+		t.Run(tt.name, func(t *testing.T) {
+			res, err := GetFunctionByName(ctx, tt.fn, tt.inputs)
+			require.NoError(t, err)
+			require.Equal(t, types.T_text, res.GetReturnType().Oid)
+			require.Zero(t, res.GetReturnType().Width)
+			casts, ok := res.ShouldDoImplicitTypeCast()
+			require.True(t, ok)
+			require.Len(t, casts, len(tt.want))
+			for i, oid := range tt.want {
+				require.Equal(t, oid, casts[i].Oid)
+				if oid == types.T_text {
+					require.Zero(t, casts[i].Width)
+				}
+			}
+		})
+	}
+
+	for _, fn := range []string{"case", "if"} {
+		for _, peer := range []types.Type{j, null} {
+			res, err := GetFunctionByName(ctx, fn, []types.Type{b, j, peer})
+			require.NoError(t, err)
+			require.Equal(t, types.T_json, res.GetReturnType().Oid)
+		}
+		for _, binary := range []types.T{types.T_binary, types.T_varbinary, types.T_blob} {
+			_, err := GetFunctionByName(ctx, fn, []types.Type{b, j, binary.ToType()})
+			require.Error(t, err)
+		}
+		native := WithMySQLConditionalBooleanContracts(ctx, false)
+		_, err := GetFunctionByName(native, fn, []types.Type{b, v, j})
+		require.Error(t, err)
+	}
+	for _, binary := range []types.T{types.T_binary, types.T_varbinary, types.T_blob} {
+		_, err := GetFunctionByName(ctx, "case", []types.Type{b, n, b, binary.ToType(), j})
+		require.Error(t, err)
+	}
+}
+
 func Test_CoalesceCheck_JSONCharacterResolution(t *testing.T) {
 	proc := testutil.NewProcess(t)
 
```

**File**: `test/distributed/cases/function/conditional_json_branch.result` (added, +33/-0)
```diff
@@ -0,0 +1,33 @@
+select ifnull(json_extract('{"a":null}', '$.a'), 'x') as json_null, ifnull(json_extract('{"a":7}', '$.a'), 'x') as present_value, ifnull(json_extract('{"a":1}', '$.zz'), 'x') as missing_value, if(json_extract('{"a":null}', '$.a'), 'y', 'n') as truth_value;
+json_null    present_value    missing_value    truth_value
+null    7    x    n
+select coalesce(json_extract('{"a":null}', '$.a'), 'x') as coalesced, nullif(json_extract('{"a":null}', '$.a'), 'x') as compared, ifnull(null, 'x') as sql_null, ifnull('n', 'x') as plain_text;
+coalesced    compared    sql_null    plain_text
+null    null    x    n
+drop database if exists issue31544_json_branches;
+create database issue31544_json_branches;
+use issue31544_json_branches;
+create table docs (id int primary key, doc json);
+insert into docs values (1, '{"a":null}'), (2, '{"a":7}'), (3, '{}'), (4, null), (5, '{"a":"abc"}');
+select id, ifnull(json_extract(doc, '$.a'), 'x') as val, ifnull(json_extract(doc, '$.a'), 'x') is null as is_sql_null from docs order by id;
+id    val    is_sql_null
+1    null    0
+2    7    0
+3    x    0
+4    x    0
+5    abc    0
+select id, if(id = 2, json_extract(doc, '$.a'), 'x') as picked, case when id = 1 then 'x' when id = 2 then 0 else json_extract(doc, '$.a') end as mixed from docs order by id;
+id    picked    mixed
+1    x    x
+2    7    0
+3    x    null
+4    x    null
+5    x    abc
+select length(ifnull(cast(json_quote(repeat('a', 66560)) as json), 'x')) as json_bytes;
+json_bytes
+66560
+select if(true, cast('7' as json), cast('x' as binary(1)));
+invalid argument function if, bad value [BOOL JSON BINARY]
+select case when true then cast('7' as json) when false then 0 else cast('x' as binary(1)) end;
+invalid argument operator case, bad value [BOOL JSON BOOL BIGINT BINARY]
+drop database issue31544_json_branches;
```

**File**: `test/distributed/cases/function/conditional_json_branch.sql` (added, +16/-0)
```diff
@@ -0,0 +1,16 @@
+-- Issue #31544. JSON null is a value, while a missing path is SQL NULL.
+select ifnull(json_extract('{"a":null}', '$.a'), 'x') as json_null, ifnull(json_extract('{"a":7}', '$.a'), 'x') as present_value, ifnull(json_extract('{"a":1}', '$.zz'), 'x') as missing_value, if(json_extract('{"a":null}', '$.a'), 'y', 'n') as truth_value;
+select coalesce(json_extract('{"a":null}', '$.a'), 'x') as coalesced, nullif(json_extract('{"a":null}', '$.a'), 'x') as compared, ifnull(null, 'x') as sql_null, ifnull('n', 'x') as plain_text;
+
+drop database if exists issue31544_json_branches;
+create database issue31544_json_branches;
+use issue31544_json_branches;
+create table docs (id int primary key, doc json);
+insert into docs values (1, '{"a":null}'), (2, '{"a":7}'), (3, '{}'), (4, null), (5, '{"a":"abc"}');
+select id, ifnull(json_extract(doc, '$.a'), 'x') as val, ifnull(json_extract(doc, '$.a'), 'x') is null as is_sql_null from docs order by id;
+select id, if(id = 2, json_extract(doc, '$.a'), 'x') as picked, case when id = 1 then 'x' when id = 2 then 0 else json_extract(doc, '$.a') end as mixed from docs order by id;
+-- Implicit JSON-to-text casts return the unquoted payload, even above 64 KiB.
+select length(ifnull(cast(json_quote(repeat('a', 66560)) as json), 'x')) as json_bytes;
+select if(true, cast('7' as json), cast('x' as binary(1)));
+select case when true then cast('7' as json) when false then 0 else cast('x' as binary(1)) end;
+drop database issue31544_json_branches;
```

#### Recent Merged Pull Requests:
- **PR #35886** (2026-12-23): disttae: avoid scanning unrelated CN statistics on logtail unsubscribe [4.2-dev] (@LeftHandCold)
- **PR #35878** (2026-12-23): [4.2-dev] test(iscp): wait for each async IVFFLAT index before checking top-k results (@VioletQwQ-0)
- **PR #35876** (2026-12-24): sql: support JSON_MEMBER_OF, JSON_GROUP_ARRAY and JSON_GROUP_OBJECT aliases (@VioletQwQ-0)
- **PR #35867** (2026-12-23): fix(fulltext): prevent stale matches after early updates to async clones (@VioletQwQ-0)
- **PR #35864** (2026-12-23): fix(plan): resolve mixed JSON results in IFNULL, IF and CASE (@VioletQwQ-0)
- **PR #35862** (2026-12-23): docs: explain FULLTEXT and FULLTEXT2 relevance scoring and session settings (@VioletQwQ-0)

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

## X. sql): prevent a filter from failing on rows that other filters drop

**RULE**:
When implementing operations in `pkg/sql/colexec/filter/filter.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4c1422a3`: sql): prevent a filter from failing on rows that other filters drop. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/sql/colexec/filter/filter.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	filter.ctr.retry.Reset()
func (filter *Filter) Call(proc *process.Process) (_ vm.CallResult, err error) {
	order := filter.ctr.retry.Begin(len(filter.ctr.allExecutors))
	defer filter.ctr.retry.FirstError(&err)
	for pos := 0; pos < len(order); pos++ {
		i := order[pos]
		if firstInvocation && !filter.OwnsConstantCastWarnings && i >= len(filter.ctr.runtimeExecutors) && !filter.ctr.retry.Retried(i) {
			if filter.postpone(proc, pos, i, err, filterBat, nil) {
				pos--
				continue
			}
// postpone moves filter i, which failed at position pos, behind the others if
// they may drop the row it failed on. An assertion reports its violation as an
// error and is never postponed.
func (filter *Filter) postpone(proc *process.Process, pos, i int, err error, bat *batch.Batch, mask *bitmap.Bitmap) bool {
	static := i - len(filter.ctr.runtimeExecutors)
	return static >= 0 && !filter.IsAssert &&
		filter.ctr.retry.Postpone(proc, pos, err, filter.FilterExprs, len(filter.ctr.runtimeExecutors), filter.ctr.allExecutors[i], bat, mask)
}

```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
func (filter *Filter) Call(proc *process.Process) (vm.CallResult, error) {
	for i := range filter.ctr.allExecutors {
		if firstInvocation && !filter.OwnsConstantCastWarnings && i >= len(filter.ctr.runtimeExecutors) {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4c1422a3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
