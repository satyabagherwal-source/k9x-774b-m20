# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: matrixorigin-matrixone-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin-matrixone-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T19:03:38.788Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-matrixorigin-matrixone-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin-matrixone-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T19:03:38.788Z`  
> **Learning ID**: `LEARN-EVO-matrixorigin-matrixone-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin-matrixone-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source**: github ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Source Version**: `29c7cc2c`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-08T19:03:28.646Z  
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
> **Harvest Timestamp**: 2026-12-08T19:03:28.640Z  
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
- **Issue #34105** (2026-12-08): **ci: roll out coverage selector liveness fix**
  *Symptoms*: ## What type of PR is this?  - [x] Test and CI  ## Which issue(s) this PR fixes:  matrixorigin/CI#531  ## What this PR does / why we need it:  Roll out matrixorigin/CI#530, merged as `7fd858f2c3cd75bf896c5836644cb7d1bec57ee1`. GitHub can report a parent run as queued or expose incomplete selector steps while its Coverage selector is already running. The fix avoids failing that selector solely because its own job metadata is late.  All selector, worker, merge and identity-contract pins move together to the merged CI commit. Workers still require the matching grant, current PR authorization and positive final selector/parent evidence before running PR code. If selector evidence remains incomplete, an assigned worker can wait longer than before, within its existing 19-minute admission budget. The `main` pull-request-target entrypoint serves eligible PRs targeting both `main` and `4.2-dev`.  ## Validation  - Confirmed the merged CI commit has the same tree as the reviewed and tested #530 head. - Passed the pinned cross-repository dispatch, retry and cleanup contract against the merged commit. - Passed the nine Coverage identity metadata contract tests, actionlint for the changed workflows, and `git diff --check`. - The merged CI code passed its GitHub workflow checks and 240 related Linux tests.  The Coverage jobs triggered by this PR use the base branch's existing workflow pins. Verify an actual selector and worker run after this rollout is merged. 

- **Issue #34101** (2026-12-08): **test: avoid disk-bound metric collector drain timeout**
  *Symptoms*: ## What type of PR is this?  - [ ] API-change - [ ] BUG - [x] Improvement - [ ] Documentation - [ ] Feature - [x] Test and CI - [ ] Code Refactoring  ## Which issue(s) this PR fixes:  Related to #33256.  ## What this PR does / why we need it:  The saturated metric collector test creates hundreds of local files and requires all uploads to drain in three seconds. Under race and disk contention the test can time out while writes are still making progress, as in [CI run 48064994168](https://github.com/matrixorigin/matrixone/actions/runs/48064994168/job/147475913001).  Use the existing in-memory file service for this queue-isolation test and make its waits bounded hang guards. Keep the saturation, CU isolation, recovery, original-key, and persisted-content assertions. The existing pending-upload recovery tests continue to exercise LocalETLFS.  Validation on macOS/arm64, Go 1.27.1: - Target test: `-race -count=30` passed; about 0.32s per run. - Both LocalETLFS pending-upload tests and the slow-upload drain test passed with `-race -count=1`. - Incremental golangci-lint for `pkg/util/metric/mometric`: 0 issues; `git diff --check` passed.  The baseline test timed out twice in 10 locally instrumented race runs while file creation and directory sync were still active. Linux CI validation remains pending. 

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

### Incident Patch 1: `ef189645` (2026-12-08)
**Commit Message**: fix(export): make metric batch replay idempotent (#33327)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

issue #33256

## What this PR does / why we need it:

When a metric write commits but its response is lost, the producer can
publish the same payload as a fallback CSV. Replaying that file can
duplicate rows in system_metrics.metric and
system_metrics.sql_statement_cu.

Assign each batch one UUID. The first write and CSV replay insert its
receipt and data in the same transaction. Replay records the delivered
publication and retires the UUID receipt before deleting a sequenced
file. Different UUIDs can store identical samples. During a stopped
upgrade, the importer can replay a verified undelivered legacy CSV at
its original key using a sibling approval bound to its content digest.
Files with ambiguous delivery stay available for reconciliation. The
catalog bootstrap and 4.0.7 upgrade create the receipt and file-progress
tables.

Replay sizes LOAD statements for the current connection and keeps all
chunks in the same transaction. Wide rows use 

**File**: `docs/design/20261028-catalog-upgrade-407.md` (modified, +1/-1)
```diff
@@ -6,7 +6,7 @@ Status: design reviewed; validation is required for the final change before deli
 
 The original #31490 design considered stopped, intact 4.1 and 4.2 deployments. For the #32278 follow-up, the supported source is a stopped 4.2 release upgraded directly to current main; intermediate main versions, mixed-version operation and downgrade are out of scope. References to a 4.1 source below describe the earlier design, not an additional acceptance target for this follow-up. This boundary does not erase older data: a 4.2 source can contain snapshots created before that release. The migration must preserve data, existing snapshot records and retention. Ambiguous historical snapshot ownership must follow the user's explicit decision: pause and obtain administrator confirmation by snapshot UUID; do not guess from the snapshot name alone.
 
-The target catalog version is `4.0.7`, above published 4.2's `4.0.6/5`; its offset follows the existing handler metadata contract and is fixed when the final entry set is frozen. Freeze the released 4.0.6 effects; place necessary subsequent effects in 4.0.7, using the version/tenant task and startup reconciliation owners described below. Do not register unpublished 4.0.8–4.0.19 identities as new upgrade steps. Before release, fold the later COLUMNS and prefix-aware STATISTICS refreshes into the existing 4.0.7 entries: 27 tenant entries and 17 cluster entries, offset 44 after the three SQL-task ownership entries. COLUMNS uses the current declared-type definition; STATISTICS uses the current numeric prefix-length projection, with SQL NULL for whole-column indexes. This explicitly supersedes the previous assumption that main's unreleased 4.0.7 was already frozen. Its identity becomes immutable when released, not merely when merged into main. Preserve unrelated current-main behavior.
+The target catalog version is `4.0.7`, above published 4.2's `4.0.6/5`; its offset follows the existing handler metadata contract and is fixed when the final entry set is frozen. Freeze the released 4.0.6 effects; place necessary subsequent effects in 4.0.7, using the version/tenant task and startup reconciliation owners described below. Do not register unpublished 4.0.8–4.0.19 identities as new upgrade steps. Before release, fold the later COLUMNS and prefix-aware STATISTICS refreshes into the existing 4.0.7 entries: 36 tenant entries and 19 cluster entries, offset 55 including the metric batch receipt and file progress entries. COLUMNS uses the current declared-type definition; STATISTICS uses the current numeric prefix-length projection, with SQL NULL for whole-column indexes. This explicitly supersedes the previous assumption that main's unreleased 4.0.7 was already frozen. Its identity becomes immutable when released, not merely when merged into main. Preserve unrelated current-main behavior.
 
 On a v4.2.6 source, unmodified main reached 4.0.17 and retained the sampled user rows, but lacked foreign-key metadata columns and UDF `arg_types`: main had appended them to the already-consumed 4.0.6 handler. On a freshly initialized v4.1.0 source, first startup on PR head timed out waiting for query-ready CN inventory while the older upgrade route had not yet created `mo_view_refresh`. On one unmodified restart, the route created that table and the CN appeared in query-ready inventory about two seconds later. The source fixture had working indexed/FK tables, a function, a procedure and account snapshots. After the resumed upgrade, table/tenant rows and FK enforcement remained, but the function, procedure and restoring the 4.1 account snapshot all failed because `sql_mode` was missing; historical table reads still worked.
 
```

**File**: `docs/design/20261126-metric-batch-delivery.md` (added, +184/-0)
```diff
@@ -0,0 +1,184 @@
+# Metric batch delivery after an unknown commit outcome
+
+The metrics exporter can receive a MySQL error or lose its connection after
+sending a write. The TN may still commit that write. The exporter then saves
+the same CSV payload, and the ETL job can insert the batch again. Both metric
+tables accept duplicate rows. The problem affects the initial SQL write and
+every subsequent attempt to replay a retained file.
+[Issue #33256](https://github.com/matrixorigin/matrixone/issues/33256)
+
+## Batch identity and transaction
+
+The writer factory assigns one random UUID to a batch for either
+system_metrics.metric or system_metrics.sql_statement_cu. The SQL writer and
+the CSV filename carry this UUID. SQL-disabled writers also name their CSV
+with a batch UUID. The table directory and CSV body layout stay the same.
+New files use `@<uuid>.csv`, with the full 16-byte UUID encoded as 22
+unpadded URL-safe Base64 characters. The 27-byte name avoids growing the
+object key and leaves room for the disk-cache suffix. Each new file starts
+with a 16-byte publisher UUID and an 8-byte big-endian sequence, followed
+by the original CSV. The publisher assigns a positive sequence when it
+takes ownership of the upload, including in file-only mode. It admits up to three
+first writes or confirmations and one retry per account and table.
+After the publisher admits a collector CSV, it owns a copy of the payload
+and the collector worker can take another batch. Other write callers and
+receipt confirmations wait for the result. Concurrent callers for the same
+key join the existing upload. The storage call keeps ownership of the key,
+capacity, and payload until it returns, even when the backend ignores
+cancellation. A retry reuses the original key, sequence, and bytes. An
+existing object at that key also acknowledges the upload.
+
+The pending queue holds up to 16 files and 4 MiB of payload per account and
+table, with an exception for one oversized batch. A queued upload continues
+to count toward this limit while in flight. In normal operation the publisher
+schedules retries in its reserved slot, including when no new batches arrive.
+The ten-second retry deadline applies during normal operation. At shutdown,
+the drain watchdog takes over for queued and already-running collector uploads.
+If a new upload fails while the queue is full, it retains its
+key, sequence, and buffer while retrying or until cancellation. Other keys
+can use the remaining in-flight capacity.
+
+The collector gives each table at least two workers, an independent queue
+for 256 metric families, and two constructed batches. Each batch holds
+up to 64 families, with the existing row-based flush thresholds still applied.
+A full family queue rejects new families for that table and counts the drops.
+The other table continues accepting families.
+
+On graceful shutdown, each table stops accepting metrics and hands the
+remaining batches to the pending queue, including fallbacks from in-flight
+SQL. The drain uses all free upload slots. Each table has a ten-second
+inactivity window while there are uploads to finish. A successful upload
+renews it, so slow storage can drain across multiple windows. If the window
+expires, the collector logs the stalled drain and cancels that table's
+workers and uploads. A storage call
+that ignores cancellation retains ownership until it returns.
+Each writer factory uses a separate publisher identity per account and
+table. A restart uses a new identity, and a missing upload can leave
+a gap in the retired publisher's delivered ranges.
+
+Both write paths insert the UUID into the primary key of
+system_metrics.metric_batch_receipt and load the rows in the same transaction.
+Replay splits LOAD statements at CSV record boundaries using the connection's
+packet limit. A record too wide for a single inline LOAD uses a prepared
+INSERT in that same transaction. Large field values are split at UTF-8
+boundaries and concatenated in SQL when a single parameter would exceed
+the connection limit. Inline LOAD encodes backslashes according to the
+writer connection's SQL mode. Replay reads that mode with the packet
+limit and uses it to size each statement. Partial loads are rolled back
+with the receipt.
+Replay observes task cancellation throughout the transaction. CN discovery,
+connection acquisition, each SQL statement and COMMIT each get a fresh
+10-second deadline, so a large file can finish while its statements make
+progress. Each exporter process admits one file replay at a time and allows
+two connections in its shared pool, leaving capacity for foreground writes.
+The synchronous first write retains its 10-second total budget.
+An interrupted COMMIT leaves the file available for receipt-based
+adjudication. A connection error, operation timeout or rolling-restart
+refusal marks the pool for CN reselection even if the next replay runs
+minutes later.
+A rollback removes both effects. When the
```

**File**: `docs/guides/upgrade-4.2-to-main.md` (modified, +18/-2)
```diff
@@ -22,8 +22,9 @@ own account and run `DROP CDC TASK <name>` there; a system-account session does
 not drop another account's task. `DROP CDC` removes task metadata and
 watermarks. Return to the system account and confirm the query above is empty.
 Complete the snapshot preflight below while the 4.2 system account is still
-accessible, then stop and drain every old CN and take a verified backup of the
-complete stopped deployment before starting the new version. Recreate CDC after upgrading against a clean or independent
+accessible. Then stop and drain every old CN, complete the legacy metric CSV
+preflight below, and take a verified backup of the complete stopped deployment
+before starting the new version. Recreate CDC after upgrading against a clean or independent
 target; the old watermark does not prove that target is safe to resume.
 
 Enable automatic catalog upgrade for this stopped migration. If it was disabled,
@@ -59,6 +60,21 @@ any commits with an unknown outcome have resolved; a network error can leave a
 remote commit pending after its local operation exits. Do not treat an empty
 metadata or job table as proof that remote writes have finished.
 
+## Legacy metric CSV preflight
+
+After stopping the 4.2 metric importer and draining the old producers, record
+the storage keys and SHA-256 digests of the remaining legacy metric CSV files.
+Keep this inventory with the stopped deployment backup. Check whether each file
+was already imported. A file produced after an uncertain SQL outcome, or left
+behind after a failed deletion, may already be present in the database.
+
+For every file verified as undelivered, place a digest-bound replay approval
+beside the original object using the
+[legacy metric CSV recovery procedure](../design/20261126-metric-batch-delivery.md#legacy-csv-during-a-shutdown-upgrade).
+Keep files with uncertain delivery outcomes and their inventory entries for
+reconciliation. The upgraded importer retains legacy CSV files without a
+matching approval. Use the original key and bytes for approved replays.
+
 ## Floating-point `BIT_COUNT` after upgrade
 
 Existing generated columns keep their v4.2.8 `BIT_COUNT` bindings on later
```

**File**: `pkg/bootstrap/versions/v4_0_7/catalog_upgrade_entries_test.go` (modified, +44/-2)
```diff
@@ -28,15 +28,16 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/container/types"
 	"github.com/matrixorigin/matrixone/pkg/defines"
 	"github.com/matrixorigin/matrixone/pkg/util/executor"
+	dbholder "github.com/matrixorigin/matrixone/pkg/util/export/etl/db"
 	"github.com/matrixorigin/matrixone/pkg/util/sysview"
 	"github.com/stretchr/testify/require"
 )
 
 func TestConsolidatedTenantEntriesKeepWriterProtocolGates(t *testing.T) {
 	require.Equal(t, "4.0.7", Handler.Metadata().Version)
-	require.Equal(t, uint32(53), Handler.Metadata().VersionOffset)
+	require.Equal(t, uint32(55), Handler.Metadata().VersionOffset)
 	require.Len(t, tenantUpgEntries, 36)
-	require.Len(t, clusterUpgEntries, 17)
+	require.Len(t, clusterUpgEntries, 19)
 	require.Contains(t, upgradeInformationSchemaStatistics().UpgSql, "sub_part")
 	for _, tc := range []struct {
 		table   string
@@ -1249,3 +1250,44 @@ func TestCleanupLegacyOrphanSQLTaskChildren(t *testing.T) {
 		}, executed)
 	})
 }
+
+func TestMetricBatchReceiptUpgradeIsIdempotent(t *testing.T) {
+	for _, tc := range []struct{ table, ddl string }{
+		{dbholder.MetricBatchReceiptTable, dbholder.CreateMetricBatchReceipt},
+		{dbholder.MetricFileProgressTable, dbholder.CreateMetricFileProgress},
+	} {
+		t.Run(tc.table, func(t *testing.T) {
+			testMetricTableUpgrade(t, tc.table, tc.ddl)
+		})
+	}
+}
+
+func testMetricTableUpgrade(t *testing.T, table, ddl string) {
+	t.Helper()
+	var receiptEntry *versions.UpgradeEntry
+	for i := range clusterUpgEntries {
+		if clusterUpgEntries[i].TableName == table {
+			receiptEntry = &clusterUpgEntries[i]
+			break
+		}
+	}
+	require.NotNil(t, receiptEntry)
+	require.Equal(t, int64(0), receiptEntry.RequiredProtocolVersion)
+	created := false
+	ddlCount := 0
+	txn := newVersionTxnExecutor(t, func(sql string) (executor.Result, error) {
+		if sql == ddl {
+			created = true
+			ddlCount++
+			return executor.Result{}, nil
+		}
+		require.Contains(t, sql, table)
+		if created {
+			return newProtocolVersionResultValue(t, table), nil
+		}
+		return executor.Result{}, nil
+	})
+	require.NoError(t, receiptEntry.Upgrade(txn, catalog.System_Account))
+	require.NoError(t, receiptEntry.Upgrade(txn, catalog.System_Account))
+	require.Equal(t, 1, ddlCount)
+}
```

**File**: `pkg/bootstrap/versions/v4_0_7/cluster_upgrade_list.go` (modified, +19/-0)
```diff
@@ -20,6 +20,7 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/defines"
 	"github.com/matrixorigin/matrixone/pkg/frontend"
 	"github.com/matrixorigin/matrixone/pkg/util/executor"
+	dbholder "github.com/matrixorigin/matrixone/pkg/util/export/etl/db"
 )
 
 var clusterUpgEntries = []versions.UpgradeEntry{
@@ -40,6 +41,24 @@ var clusterUpgEntries = []versions.UpgradeEntry{
 	addSQLTaskRunClaim,
 	addSQLTaskScheduleGeneration,
 	addSQLTaskRunningIndex,
+	{
+		Schema:    "system_metrics",
+		TableName: dbholder.MetricBatchReceiptTable,
+		UpgType:   versions.CREATE_NEW_TABLE,
+		UpgSql:    dbholder.CreateMetricBatchReceipt,
+		CheckFunc: func(txn executor.TxnExecutor, accountID uint32) (bool, error) {
+			return versions.CheckTableDefinition(txn, accountID, "system_metrics", dbholder.MetricBatchReceiptTable)
+		},
+	},
+	{
+		Schema:    "system_metrics",
+		TableName: dbholder.MetricFileProgressTable,
+		UpgType:   versions.CREATE_NEW_TABLE,
+		UpgSql:    dbholder.CreateMetricFileProgress,
+		CheckFunc: func(txn executor.TxnExecutor, accountID uint32) (bool, error) {
+			return versions.CheckTableDefinition(txn, accountID, "system_metrics", dbholder.MetricFileProgressTable)
+		},
+	},
 }
 
 // EnsureViewMetadataCatalogs prepares the metadata required by CN admission.
```

**File**: `pkg/embed/metric_batch_receipt_test.go` (added, +785/-0)
```diff
@@ -0,0 +1,785 @@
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
+package embed
+
+import (
+	"bytes"
+	"context"
+	"crypto/sha256"
+	"database/sql"
+	"encoding/base64"
+	"encoding/binary"
+	"encoding/hex"
+	"fmt"
+	"math"
+	"os"
+	"path"
+	"regexp"
+	"strings"
+	"sync"
+	"testing"
+	"time"
+
+	"github.com/DATA-DOG/go-sqlmock"
+	"github.com/go-sql-driver/mysql"
+	"github.com/google/uuid"
+	"github.com/stretchr/testify/require"
+
+	"github.com/matrixorigin/matrixone/pkg/common/moerr"
+	"github.com/matrixorigin/matrixone/pkg/container/types"
+	"github.com/matrixorigin/matrixone/pkg/fileservice"
+	"github.com/matrixorigin/matrixone/pkg/lockservice"
+	"github.com/matrixorigin/matrixone/pkg/pb/lock"
+	"github.com/matrixorigin/matrixone/pkg/pb/metadata"
+	"github.com/matrixorigin/matrixone/pkg/pb/txn"
+	"github.com/matrixorigin/matrixone/pkg/util/export"
+	"github.com/matrixorigin/matrixone/pkg/util/export/etl"
+	dbholder "github.com/matrixorigin/matrixone/pkg/util/export/etl/db"
+	"github.com/matrixorigin/matrixone/pkg/util/export/table"
+	"github.com/matrixorigin/matrixone/pkg/util/metric/mometric"
+)
+
+func TestMetricBatchReceiptSQL(t *testing.T) {
+	RunSingleCNBaseClusterTests(t, func(cluster Cluster) {
+		ctx, cancel := context.WithTimeoutCause(context.Background(), 45*time.Second, moerr.CauseWriteRowRecords)
+		defer cancel()
+		cn, err := cluster.GetCNService(0)
+		require.NoError(t, err)
+		user, err := dbholder.GetSQLWriterDBUser()
+		require.NoError(t, err)
+		require.Equal(t, dbholder.MOLoggerUser, user.UserName)
+		cfg := mysql.NewConfig()
+		cfg.User = user.UserName
+		cfg.Passwd = user.Password
+		cfg.Net = "tcp"
+		cfg.Addr = fmt.Sprintf("127.0.0.1:%d", cn.GetServiceConfig().CN.Frontend.Port)
+		pool, err := sql.Open("mysql", cfg.FormatDSN())
+		require.NoError(t, err)
+		defer pool.Close()
+
+		var receiptTableID uint64
+		require.NoError(t, pool.QueryRowContext(ctx, "select rel_id from mo_catalog.mo_tables where account_id=0 and reldatabase='system_metrics' and relname='metric_batch_receipt'").Scan(&receiptTableID))
+		locks := lockservice.GetLockServiceByServiceID(cn.ServiceID())
+		require.NotNil(t, locks)
+
+		for _, fixture := range []struct {
+			name string
+			csv  func(string) string
+		}{
+			{"metric", func(node string) string {
+				return fmt.Sprintf("test_receipt,2026-11-25 09:36:01.123456,1,%s,CN,sys,0,select\n"+
+					"test_receipt,2026-11-25 09:36:01.123456,2,%s,TN,tenant,1,insert\n", node, node)
+			}},
+			{"sql_statement_cu", func(node string) string {
+				return fmt.Sprintf("sys,2026-11-25 09:36:01.123456,1,%s,CN,internal_sql\n"+
+					"sys,2026-11-25 09:36:01.123456,2,%s,TN,external_sql\n", node, node)
+			}},
+		} {
+			t.Run(fixture.name, func(t *testing.T) {
+				relation := "system_metrics." + fixture.name
+				node := uuid.NewString()
+				batchID := uuid.New()
+				otherID := uuid.New()
+				packer := types.NewPacker()
+				packer.EncodeStringType([]byte(batchID.String()))
+				receiptKey := bytes.Clone(packer.Bytes())
+				packer.Close()
+				t.Cleanup(func() {
+					cleanup, stop := context.WithTimeoutCause(context.Background(), 5*time.Second, moerr.CauseWriteRowRecords)
+					defer stop()
+					_, err := pool.ExecContext(cleanup, "delete from "+relation+" where node = ?", node)
+					require.NoError(t, err)
+					for _, id := range []uuid.UUID{batchID, otherID} {
+						require.NoError(t, dbholder.DeleteMetricBatchReceipt(cleanup, pool, id))
+					}
+				})
+				loadSQL := fmt.Sprintf("LOAD DATA INLINE FORMAT='csv', DATA='%s' INTO TABLE %s FIELDS TERMINATED BY ','", fixture.csv(node), relation)
+				load := func(query string) func(*sql.Conn) error {
+					return func(conn *sql.Conn) error {
+						_, err := conn.ExecContext(ctx, query)
+						return err
+					}
+				}
+				count := func(want int) {
+					t.Helper()
+					var rows int
+					require.NoError(t, pool.QueryRowContext(ctx, "select count(*) from "+relation+" where node = ?", node).Scan(&rows))
+					require.Equal(t, want, rows)
+				}
+
+				// A failed LOAD must roll back its receipt as well.
+				require.Error(t, dbholder.CommitMetricBatch(ctx, pool, batchID, load("LOAD DATA bad syntax")))
+				count(0)
+				var receiptCount int
+				require.NoError(t, pool.QueryRowContext(ctx, "select count(*) from system_metrics.metric_batch_receipt where batch_id = ?", batchID.String()).Scan(&receiptCount))
+				require.Zero(t, receiptCount)
+
+				// Hold a real first
```

**File**: `pkg/embed/sql_task_ownership_upgrade_test.go` (modified, +3/-2)
```diff
@@ -165,7 +165,8 @@ func TestSQLTaskOwnershipUpgradeFromReleasedCatalog(t *testing.T) {
 			return err
 		}, executor.Options{}.WithDatabase(catalog.MO_CATALOG).WithWaitCommittedLogApplied())
 	}
-	ownershipStart := v4_0_7.Handler.ClusterUpgradeEntryCount() - 3
+	// The 4.0.7 cluster upgrade list assigns entries 14 through 16 to task ownership.
+	const ownershipStart, ownershipEnd = 14, 17
 	_, err = taskDB.ExecContext(ctx, "alter table mo_task.sql_task add column schedule_generation bigint not null default 2")
 	require.NoError(t, err)
 	require.ErrorContains(t, applyEntry(ownershipStart+1), "incompatible definition")
@@ -196,7 +197,7 @@ func TestSQLTaskOwnershipUpgradeFromReleasedCatalog(t *testing.T) {
 		require.Equal(t, "4.0.6", steps[0].FromVersion)
 		require.Equal(t, "4.0.7", steps[0].ToVersion)
 		require.Equal(t, versions.StateReady, steps[0].State)
-		for index := ownershipStart; index < v4_0_7.Handler.ClusterUpgradeEntryCount(); index++ {
+		for index := ownershipStart; index < ownershipEnd; index++ {
 			require.NoError(t, applyEntry(index), "replaying a completed migration must be idempotent")
 		}
 
```

**File**: `pkg/util/batchpipe/batch_pipe.go` (modified, +37/-11)
```diff
@@ -30,6 +30,8 @@ import (
 
 const chanCapConst = 10000
 
+var ErrItemQueueFull = moerr.NewInvalidStateNoCtx("collector item queue is full")
+
 // HasName decides which table the owner will go to
 type HasName interface {
 	GetName() string
@@ -147,7 +149,9 @@ type baseBatchPipeOpts struct {
 	// the number of goroutines to merge items into a buffer, default is 1
 	BufferWorkerNum int
 	// ItemNameFormatter
-	ItemNameFormatter func(HasName) string
+	ItemNameFormatter  func(HasName) string
+	ItemQueueCapacity  int
+	BatchQueueCapacity int
 }
 
 type BaseBatchPipeOpt interface {
@@ -172,6 +176,16 @@ func (x PipeWithItemNameFormatter) ApplyTo(o *baseBatchPipeOpts) {
 	o.ItemNameFormatter = x
 }
 
+// PipeWithBoundedQueues caps both stages and reports rejected items to the sender.
+type PipeWithBoundedQueues struct {
+	Items, Batches int
+}
+
+func (x PipeWithBoundedQueues) ApplyTo(o *baseBatchPipeOpts) {
+	o.ItemQueueCapacity = x.Items
+	o.BatchQueueCapacity = x.Batches
+}
+
 func defaultBaseBatchPipeOpts() baseBatchPipeOpts {
 	return baseBatchPipeOpts{
 		BatchWorkerNum:  runtime.NumCPU(),
@@ -199,26 +213,34 @@ func NewBaseBatchPipe[T HasName, B any](impl PipeImpl[T, B], opts ...BaseBatchPi
 	for _, o := range opts {
 		o.ApplyTo(&initOpts)
 	}
+	itemCapacity, batchCapacity := chanCapConst, chanCapConst
+	if initOpts.ItemQueueCapacity > 0 {
+		itemCapacity, batchCapacity = initOpts.ItemQueueCapacity, initOpts.BatchQueueCapacity
+	}
 	return &BaseBatchPipe[T, B]{
 		impl:    impl,
 		opts:    initOpts,
-		itemCh:  make(chan T, chanCapConst),
-		batchCh: make(chan B, chanCapConst),
+		itemCh:  make(chan T, itemCapacity),
+		batchCh: make(chan B, batchCapacity),
 	}
 }
 
-// SendItem returns error when pipe is closed
+// SendItem reports a closed pipe or overflow on a bounded pipe. On overflow,
+// items before the first rejected item have already been queued.
 func (bc *BaseBatchPipe[T, B]) SendItem(ctx context.Context, items ...T) error {
+	// Recheck while holding the lock shared with channel closure.
+	bc.sendingLock.RLock()
+	defer bc.sendingLock.RUnlock()
 	if atomic.LoadInt32(&bc.isRunning) == 0 {
 		return moerr.NewWarn(ctx, "Collector has been stopped")
 	}
-	// avoid data race on itemCh between concurrent sending and closing
-	bc.sendingLock.RLock()
-	defer bc.sendingLock.RUnlock()
 	for _, item := range items {
 		select {
 		case bc.itemCh <- item:
 		default:
+			if bc.opts.ItemQueueCapacity > 0 {
+				return ErrItemQueueFull
+			}
 		}
 	}
 	return nil
@@ -235,7 +257,8 @@ func (bc *BaseBatchPipe[T, B]) Start(ctx context.Context) bool {
 }
 
 // Stop terminates all workers. If graceful asked, wait until all items are processed,
-// otherwise, quit immediately. Caller can use the returned channel to wait Stop finish
+// unless the context passed to Start is canceled. A non-graceful stop cancels
+// workers immediately. The returned channel closes after the workers exit.
 func (bc *BaseBatchPipe[T, B]) Stop(graceful bool) (<-chan struct{}, bool) {
 	if atomic.SwapInt32(&bc.isRunning, 0) == 0 {
 		return nil, false
@@ -325,8 +348,11 @@ func (bc *BaseBatchPipe[T, B]) mergeWorker(ctx context.Context) {
 
 	doFlush := func(name string, itembuf ItemBuffer[T, B]) {
 		batch := itembuf.GetBatch(ctx, batchbuf)
-		bc.batchCh <- batch
-		v2.TraceCollectorMetricQueueLength.Set(float64(len(bc.batchCh)))
+		select {
+		case bc.batchCh <- batch:
+			v2.TraceCollectorMetricQueueLength.Set(float64(len(bc.batchCh)))
+		case <-ctx.Done():
+		}
 		itembuf.Reset()
 		itembuf.RemindReset()
 		registry.Reset(name, itembuf.RemindNextAfter())
@@ -340,7 +366,7 @@ func (bc *BaseBatchPipe[T, B]) mergeWorker(ctx context.Context) {
 		case item, ok := <-bc.itemCh:
 			if !ok {
 				for name, buf := range bufByNames {
-					if !buf.IsEmpty() {
+					if ctx.Err() == nil && !buf.IsEmpty() {
 						doFlush(name, buf)
 					}
 				}
```

---

### Incident Patch 2: `4ff99d78` (2026-12-08)
**Commit Message**: fix(aggexec): return the error when AVG's NULL bitmap cannot grow (#34048)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Fixes #34047

## What this PR does / why we need it:

This addresses a review finding on the derived-AVG change (commit
2a479c1c14), raised after that change merged.

`aggexec.AvgFromSum` finishes AVG from SUM and COUNT. A group with no
values is NULL, and `avgFromSumRows` marked it with `GetNulls().Add(i)`.
That call grows the NULL bitmap and panics when the memory pool refuses
the allocation. On the new-result path it also left the already
allocated result outside the error cleanup.

NULLs are now marked with `Vector.TrySetNull`, which grows the bitmap
and returns the pool's error (it also refuses a read-only vector). On
that error:
- a new result is freed;
- a reused SUM vector is left to the caller, as `AvgFromSum` documents.

`GroupAggregates.Outputs` and the group operator's final flush already
free everything when this function returns an error
(`TestGroupOutputsFreesEverythingOnError`).

Cost: one pool check and one bo

**File**: `pkg/sql/colexec/aggexec/avg_finish.go` (modified, +8/-2)
```diff
@@ -183,7 +183,10 @@ func avgFromSumRows[S, R any](
 		// A failure leaves some rows finished; the caller frees the vector.
 		for i, sum := range sumValues {
 			if counts[i] == 0 {
-				sums.GetNulls().Add(uint64(i))
+				// Growing the NULL bitmap can be refused by the pool.
+				if err := sums.TrySetNull(uint64(i)); err != nil {
+					return nil, err
+				}
 				continue
 			}
 			var err error
@@ -203,7 +206,10 @@ func avgFromSumRows[S, R any](
 	values := vector.MustFixedColNoTypeCheck[R](result)
 	for i, sum := range sumValues {
 		if counts[i] == 0 {
-			result.GetNulls().Add(uint64(i))
+			if err := result.TrySetNull(uint64(i)); err != nil {
+				result.Free(mp)
+				return nil, err
+			}
 			continue
 		}
 		var err error
```

**File**: `pkg/sql/colexec/aggexec/avg_finish_alloc_test.go` (added, +119/-0)
```diff
@@ -0,0 +1,119 @@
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
+package aggexec
+
+import (
+	"fmt"
+	"testing"
+
+	"github.com/matrixorigin/matrixone/pkg/common/mpool"
+	"github.com/matrixorigin/matrixone/pkg/container/types"
+	"github.com/matrixorigin/matrixone/pkg/container/vector"
+	"github.com/stretchr/testify/require"
+)
+
+const (
+	avgNullBitmapPool    = "avg-null-bitmap"
+	avgNullBitmapSumPool = "avg-null-bitmap-sums"
+)
+
+// TestAvgFromSumNullBitmapRefused: a group with no values is NULL, and
+// marking it can need a larger NULL bitmap. When the pool refuses that
+// allocation, AvgFromSum returns the error, never panics, and leaves nothing
+// behind: a new result is freed, a reused SUM vector stays the caller's. The
+// SUM vector nearly fills a 1 MiB pool, and the pool's cap grows in steps
+// until the bitmap fits, so the steps cover a refused bitmap after the values
+// were placed.
+//
+// The pools are NoLock pools, whose deletion frees every block still
+// allocated from them and returns it to the global accounting. A panic or a
+// failed assertion therefore leaks nothing past the step, while the CurrNB
+// checks, made before the pools are deleted, still catch a leak in AvgFromSum.
+func TestAvgFromSumNullBitmapRefused(t *testing.T) {
+	const capacity = 1 << 20
+	// Every pool the test makes is deleted again.
+	defer func() {
+		for _, tag := range []string{avgNullBitmapPool, avgNullBitmapSumPool} {
+			require.Equal(t, "[]", mpool.ReportMemUsage(tag), "pools tagged %s left behind", tag)
+		}
+	}()
+	arg := types.T_float64.ToType()
+	for _, reuse := range []bool{false, true} {
+		t.Run(fmt.Sprintf("reuse=%v", reuse), func(t *testing.T) {
+			// float64 values, 8 bytes a row, leave 4 KiB of the pool for the
+			// NULL bitmap, which needs 1 bit a row. AVG is as wide as SUM, so
+			// with reuse it is written over the sums.
+			rows := (capacity - 4096) / 8
+			counts := make([]int64, rows)
+			for i := range counts {
+				if i%2 == 1 {
+					counts[i] = 1
+				}
+			}
+			refused, finished := 0, 0
+			// step runs one cap. Its pools are deleted on every exit, a panic
+			// or an assertion failure included, and deleting them frees what
+			// is still allocated.
+			step := func(extra int64) {
+				// The capped pool takes the result, and with reuse the SUM
+				// vector too. Without reuse the SUM vector comes from a pool
+				// of its own, made only for that case.
+				pool, err := mpool.NewMPool(avgNullBitmapPool, capacity+extra, mpool.NoLock)
+				require.NoError(t, err)
+				defer mpool.DeleteMPool(pool)
+				sumPool := pool
+				if !reuse {
+					sumPool, err = mpool.NewMPool(avgNullBitmapSumPool, 0, mpool.NoLock)
+					require.NoError(t, err)
+					defer mpool.DeleteMPool(sumPool)
+				}
+				sums := vector.NewVec(arg, sumPool)
+				if err := sums.PreExtend(rows, sumPool); err != nil {
+					sums.Free(sumPool)
+					return
+				}
+				sums.SetLength(rows)
+				var avg *vector.Vector
+				require.NotPanics(t, func() {
+					avg, err = AvgFromSum(pool, arg, sums, counts, reuse)
+				})
+				if err != nil {
+					refused++
+					// The caller still owns sums; nothing else is left.
+					sums.Free(sumPool)
+					require.Zero(t, pool.CurrNB(), "cap +%d", extra)
+				} else {
+					finished++
+					require.Equal(t, rows, avg.Length())
+					require.True(t, avg.IsNull(0))
+					require.False(t, avg.IsNull(1))
+					avg.Free(pool)
+					if !reuse {
+						sums.Free(sumPool)
+					}
+					require.Zero(t, pool.CurrNB())
+				}
+				require.Zero(t, sumPool.CurrNB())
+			}
+			for extra := int64(0); extra <= 64<<10 && finished == 0; extra += 256 {
+				step(extra)
+			}
+			// Some caps refused the bitmap after placing the values, and a
+			// larger one finished.
+			require.Positive(t, refused)
+			require.Positive(t, finished)
+		})
+	}
+}
```

---

### Incident Patch 3: `ee9a904d` (2026-12-08)
**Commit Message**: fix(cdc): preserve generated column values in SQL sinks (#33252)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Fixes #33138

## What this PR does / why we need it:

SQL CDC now copies the source materialized value when the target column
is writable. It omits a generated target column only when guarded
metadata proves compatible generation and the expression can be
reproduced without writer-session state. Unverifiable or incompatible
mappings fail before writing or acknowledging the affected range.
Ordinary MatrixOne targets retain guarded admission, including
mixed-case field names. Generated target primary keys are now rejected
at guarded admission if they would need recomputation, before any row
writes or range acknowledgement. Pre-created ordinary writable targets
can still receive a source-generated key. Mappings with any recomputed
target generated column are also rejected if a source secondary unique
index selects REPLACE, regardless of which column is indexed. The
original issue's generated non-key case remains supported with a
writable p

**File**: `pkg/cdc/enum_sink_integration_test.go` (modified, +3/-3)
```diff
@@ -67,7 +67,7 @@ func TestCDCEnumSinkIntegration(t *testing.T) {
 		},
 		Pkey: &plan.PrimaryKeyDef{Names: []string{"id"}}, Name2ColIndex: map[string]int32{"id": 0},
 	}
-	builder, err := NewCDCStatementBuilder(database, name, def, 4096, false)
+	builder, err := NewCDCStatementBuilder(database, name, def, 4096, false, omitGeneratedContractFor(def))
 	require.NoError(t, err)
 	info := &DbTableInfo{SinkDbName: database, SinkTblName: name, SourceTblId: 1}
 	sinkType := CDCSinkType_MySQL
@@ -222,7 +222,7 @@ func TestCDCEnumSinkIntegration(t *testing.T) {
 		Cols: []*plan.ColDef{{Name: "e", Typ: enumType([]string{"", "a"})}},
 		Pkey: &plan.PrimaryKeyDef{Names: []string{"e"}}, Name2ColIndex: map[string]int32{"e": 0},
 	}
-	pkBuilder, err := NewCDCStatementBuilder(database, "cdc_enum_pk_test", pkDef, 4096, false)
+	pkBuilder, err := NewCDCStatementBuilder(database, "cdc_enum_pk_test", pkDef, 4096, false, omitGeneratedContractFor(pkDef))
 	require.NoError(t, err)
 	key, err := pkBuilder.formatDeleteRow(ctx, types.Enum(0))
 	require.NoError(t, err)
@@ -284,7 +284,7 @@ func TestCDCEnumSinkNonStrictRestrictedUser(t *testing.T) {
 		},
 		Pkey: &plan.PrimaryKeyDef{Names: []string{"id"}}, Name2ColIndex: map[string]int32{"id": 0},
 	}
-	builder, err := NewCDCStatementBuilder(database, "cdc_enum_restricted_test", def, 4096, false)
+	builder, err := NewCDCStatementBuilder(database, "cdc_enum_restricted_test", def, 4096, false, omitGeneratedContractFor(def))
 	require.NoError(t, err)
 	mp, err := mpool.NewMPool("cdc-enum-restricted", 0, mpool.NoFixed)
 	require.NoError(t, err)
```

**File**: `pkg/cdc/generation_revalidation_retry_test.go` (added, +104/-0)
```diff
@@ -0,0 +1,104 @@
+// Copyright 2024 Matrix Origin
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
+package cdc
+
+import (
+	"context"
+	"database/sql"
+	"errors"
+	"testing"
+
+	"github.com/DATA-DOG/go-sqlmock"
+	"github.com/go-sql-driver/mysql"
+	"github.com/matrixorigin/matrixone/pkg/common/moerr"
+	"github.com/matrixorigin/matrixone/pkg/pb/plan"
+	"github.com/stretchr/testify/require"
+)
+
+// TestCDCRevalidationWrapsPreserveTransientCause proves the generation
+// revalidation error wraps keep the typed backend cause discoverable: an
+// injected MO transient (txn-need-retry) and a MySQL deadlock stay retryable
+// through ClassifyRetryableError, while the permission-equivalent MySQL code
+// stays classified and non-retryable. Losing the cause would flip a
+// replayable unacknowledged range into a permanent stream stop.
+func TestCDCRevalidationWrapsPreserveTransientCause(t *testing.T) {
+	tblDef := &plan.TableDef{Cols: []*plan.ColDef{{Name: "id"}, {Name: "a"}}}
+	contract := CDCOmitGeneratedContractFor(tblDef)
+	// The revalidation fence short-circuits contracts that are provably not
+	// projection-sensitive (no generated slot on either side), so the oracle
+	// pins a projection-sensitive mapping: one omitted generated column.
+	contract.Copy = []bool{true, false}
+	contract.GeneratedOrdinals = []int32{1}
+	contract.ProjectionSensitive = true
+	info := &DbTableInfo{
+		SinkDbName:         "d",
+		SinkTblName:        "t",
+		TargetSinkType:     CDCSinkType_MO,
+		GenerationContract: contract,
+	}
+	ctx := context.Background()
+
+	newMockTx := func(t *testing.T) (*sql.Tx, sqlmock.Sqlmock) {
+		db, mock, err := sqlmock.New()
+		require.NoError(t, err)
+		t.Cleanup(func() { _ = db.Close() })
+		mock.ExpectBegin()
+		tx, err := db.BeginTx(ctx, nil)
+		require.NoError(t, err)
+		return tx, mock
+	}
+
+	// MO native transient: the wrapped error must stay classified retryable.
+	tx, mock := newMockTx(t)
+	mock.ExpectQuery("mo_cdc_target_generation_signature").WillReturnError(moerr.NewTxnNeedRetryNoCtx())
+	err := revalidateCDCTargetGeneration(ctx, tx, info)
+	require.Error(t, err, "a transient revalidation failure must return an error, not a silent pass")
+	require.Contains(t, err.Error(), "generation signature revalidation failed", "the wrap keeps its operator context")
+	var native *moerr.Error
+	require.True(t, errors.As(err, &native), "the MO typed cause survives the wrap")
+	nativeRetryable, nativeClassified := ClassifyRetryableError(err)
+	require.True(t, nativeClassified, "the wrapped MO error stays classified by the retry policy")
+	require.True(t, nativeRetryable, "an MO txn-need-retry transient must replay the unacknowledged range")
+	mock.ExpectRollback()
+	require.NoError(t, tx.Rollback())
+	require.NoError(t, mock.ExpectationsWereMet())
+
+	// MySQL backend transient: the same contract across the wire protocol.
+	tx, mock = newMockTx(t)
+	mock.ExpectQuery("mo_cdc_target_generation_signature").WillReturnError(
+		&mysql.MySQLError{Number: 1213, Message: "Deadlock found when trying to get lock"})
+	err = revalidateCDCTargetGeneration(ctx, tx, info)
+	require.Error(t, err)
+	var wireErr *mysql.MySQLError
+	require.True(t, errors.As(err, &wireErr), "the MySQL typed cause survives the wrap")
+	wireRetryable, wireClassified := ClassifyRetryableError(err)
+	require.True(t, wireClassified, "the wrapped MySQL error stays classified by the retry policy")
+	require.True(t, wireRetryable, "a MySQL deadlock transient must replay the unacknowledged range")
+	mock.ExpectRollback()
+	require.NoError(t, tx.Rollback())
+	require.NoError(t, mock.ExpectationsWereMet())
+
+	// Non-retryable permission code: typed, classified, and never replayed.
+	tx, mock = newMockTx(t)
+	mock.ExpectQuery("mo_cdc_target_generation_signature").WillReturnError(
+		&mysql.MySQLError{Number: 1142, Message: "SELECT command denied"})
+	err = revalidateCDCTargetGeneration(ctx, tx, info)
+	permRetryable, permClassified := ClassifyRetryableError(err)
+	require.True(t, permClassified, "a permission denial is classified")
+	require.False(t, permRetryable, "a permission denial must never replay")
+	mock.ExpectRollback()
+	require.NoError(t, tx.Rollback())
+	require.NoError(t, mock.ExpectationsWereMet())
+}
```

**File**: `pkg/cdc/generation_signature.go` (added, +783/-0)
```diff
@@ -0,0 +1,783 @@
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
+package cdc
+
+import (
+	"context"
+	"database/sql"
+	"encoding/binary"
+	"fmt"
+	"hash/fnv"
+	"reflect"
+	"sort"
+	"strings"
+
+	"github.com/matrixorigin/matrixone/pkg/catalog"
+	"github.com/matrixorigin/matrixone/pkg/common/moerr"
+	"github.com/matrixorigin/matrixone/pkg/container/types"
+	"github.com/matrixorigin/matrixone/pkg/pb/plan"
+)
+
+// CDC generation classification for one visible target column. The stored
+// variants never expose the bound expression: the CALL handlers digest the
+// typed tree and return only the classification plus the digest, so an
+// INSERT-only role learns whether a column is writable (ordinary) or
+// generated, and - for generated columns - only a fully canonical digest of
+// the value-relevant typed semantics.
+const (
+	CDCColumnOrdinary        byte = 'O'
+	CDCColumnGeneratedStored byte = 'S'
+	CDCColumnGeneratedVirt   byte = 'V'
+)
+
+// CDCGenerationColumnSignature is the minimal scoped classification row the
+// guarded metadata call returns per visible ordinal column.
+type CDCGenerationColumnSignature struct {
+	Ordinal             int32
+	Class               byte
+	NullabilityMismatch bool
+	TypedDigest         uint64
+	SrcDigest           uint64 // digest of the raw types.Type for the column
+}
+
+// safeFunctionNames lists the resolved overload names the CDC generated
+// recompute admission may trust: session-context-free, server-implementation
+// proven in review 6058670243. Anything not listed is unknown and therefore
+// rejected before acknowledgement. This set is positively proved: DATE in any
+// overload, FROM_UNIXTIME, CONVERT_TZ and all clock/env/session readers are
+// deliberately absent (see design-v3 section 2).
+var safeFunctionNames = map[string]struct{}{
+	"+":               {},
+	"-":               {},
+	"*":               {},
+	"~":               {}, // unary int minus
+	"abs":             {},
+	"st_geomfromtext": {},
+}
+
+// intFamily reports whether the encoded type is an integer family value the
+// int arithmetic path has proven session-free (and that integer scaling casts
+// cannot observe session context). Time-derived decimal/dates are excluded.
+func intFamily(t types.T) bool {
+	switch t {
+	case types.T_int8, types.T_int16, types.T_int32, types.T_int64,
+		types.T_uint8, types.T_uint16, types.T_uint32, types.T_uint64:
+		return true
+	}
+	return false
+}
+
+// geometryFamily reports the only non-int stored result admitted for
+// recompute: the constant-WKT geometry constructor case pinned by the
+// committed fixture (ST_GeomFromText over a literal).
+func geometryFamily(t types.T) bool {
+	return t == types.T_geometry
+}
+
+// literalExpr extracts a constant literal, or nil when the node is not a
+// compile-time constant.
+func literalExpr(e *plan.Expr) (interface{}, bool) {
+	if e == nil || e.Expr == nil {
+		return nil, false
+	}
+	switch n := e.Expr.(type) {
+	case *plan.Expr_Lit:
+		if n == nil || n.Lit == nil || n.Lit.GetIsnull() {
+			return nil, false
+		}
+		switch v := n.Lit.Value.(type) {
+		case *plan.Literal_I64Val:
+			return v.I64Val, true
+		case *plan.Literal_U64Val:
+			return v.U64Val, true
+		case *plan.Literal_I32Val:
+			return v.I32Val, true
+		case *plan.Literal_U32Val:
+			return v.U32Val, true
+		case *plan.Literal_Sval:
+			return v.Sval, true
+		default:
+			return nil, true // constant, but not one of the trusted shapes
+		}
+	case *plan.Expr_F:
+		if n == nil || n.F.Func == nil {
+			return nil, false
+		}
+		name := strings.ToLower(n.F.Func.GetObjName())
+		// Fold-stage constants: trust an explicit constant fold of an int
+		// literal only. St_ct functions inside vector overlays keep the
+		// signature walk bounded: anything else is rejected.
+		if name == "cast" || name == "decimal" {
+			return nil, false
+		}
+	}
+	return nil, false
+}
+
+// columnOrdinalOf returns the absolute ordinal referenced by a column expr.
+func columnOrdinalOf(e *plan.Expr) (int32, string, bool) {
+	if e == nil || e.Expr == nil {
+		return 0, "", false
+	}
+	if c, ok := e.Expr.(*plan.Expr_Col); ok && c != nil && c.Col != nil {
+		return c.Col.GetColPos(), c.Col.GetName(), true
+	}
+	return 0, "", false
+}
+
+// safeGeneratedExpr walks the typed bound expression tree and verifies the
+// session-free closure: each node must be one of the allowed function
+// overloads, a reference to an ordinary repl
```

**File**: `pkg/cdc/generation_signature_oracle_test.go` (added, +1281/-0)
```diff
@@ -0,0 +1,1281 @@
+// Copyright 2025 MatrixOne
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
+package cdc
+
+import (
+	"context"
+	"database/sql"
+	"regexp"
+	"strings"
+	"testing"
+
+	sqlmock "github.com/DATA-DOG/go-sqlmock"
+	"github.com/go-sql-driver/mysql"
+	"github.com/matrixorigin/matrixone/pkg/common/moerr"
+	"github.com/matrixorigin/matrixone/pkg/container/types"
+	"github.com/matrixorigin/matrixone/pkg/pb/plan"
+	"github.com/stretchr/testify/require"
+)
+
+// --------------------------------------------------------------------------------
+// Bound-tree builders matching the persisted generated-expression shapes that
+// the real binder produces (proven by the instrumented e2e fence dump):
+//
+//	int g AS (a + 1):
+//	  Cast(result=int32, funcid-cast, argc=2) {
+//	    Plus(result=int64, funcid-+, argc=2) {
+//	      Cast(result=int64) { ColRef(pos of a, typ=int32) ; Expr_T(typ=int64) }
+//	    ,
+//	      Lit(I64Val 1, typ=int64) ... wrapped entries below follow the same shapes }
+//	    , Expr_T(typ=int32) }
+//
+// The positive pins here keep the real persisted layout: explicit cast nodes,
+// pos-only column references (empty names), int64 literals and Expr_T markers.
+// --------------------------------------------------------------------------------
+
+func genSigColRef(pos int32, typ int32) *plan.Expr {
+	return &plan.Expr{
+		Expr: &plan.Expr_Col{
+			Col: &plan.ColRef{ColPos: pos},
+		},
+		Typ: plan.Type{Id: typ},
+	}
+}
+
+func genSigI64(v int64) *plan.Expr {
+	return &plan.Expr{
+		Expr: &plan.Expr_Lit{
+			Lit: &plan.Literal{
+				Value: &plan.Literal_I64Val{I64Val: v},
+			},
+		},
+		Typ: plan.Type{Id: int32(types.T_int64)},
+	}
+}
+
+func genSigTargetType(typ int32) *plan.Expr {
+	return &plan.Expr{
+		Expr: &plan.Expr_T{T: &plan.TargetType{}},
+		Typ:  plan.Type{Id: typ},
+	}
+}
+
+func genSigCast(resultTyp int32, args ...*plan.Expr) *plan.Expr {
+	return &plan.Expr{
+		Expr: &plan.Expr_F{
+			F: &plan.Function{
+				Func: &plan.ObjectRef{ObjName: "cast", Obj: 90194313216},
+				Args: args,
+			},
+		},
+		Typ: plan.Type{Id: resultTyp},
+	}
+}
+
+func genSigFunc(name string, resultTyp int32, args ...*plan.Expr) *plan.Expr {
+	return &plan.Expr{
+		Expr: &plan.Expr_F{
+			F: &plan.Function{
+				Func: &plan.ObjectRef{ObjName: name},
+				Args: args,
+			},
+		},
+		Typ: plan.Type{Id: resultTyp},
+	}
+}
+
+func genSigStrLit(v string, typ int32) *plan.Expr {
+	return &plan.Expr{
+		Expr: &plan.Expr_Lit{
+			Lit: &plan.Literal{
+				Value: &plan.Literal_Sval{Sval: v},
+			},
+		},
+		Typ: plan.Type{Id: typ},
+	}
+}
+
+// genSigOrdinaryBelow is the actual-class predicate for a layout whose
+// ordinary replicated base columns are exactly the ordinals below the first
+// generated column: every ordinal at or past it is a generated slot.
+func genSigOrdinaryBelow(firstGenerated int32) func(int32) bool {
+	return func(ordinal int32) bool { return ordinal >= 0 && ordinal < firstGenerated }
+}
+
+// genSigOrdinaryAt is the actual-class predicate for a concrete visible
+// layout: exactly the listed ordinals are ordinary replicated base columns,
+// at any position - including ordinary columns declared AFTER the first
+// generated column (MatrixOne supports forward references to them).
+func genSigOrdinaryAt(ordinary ...int32) func(int32) bool {
+	return func(ordinal int32) bool {
+		for _, o := range ordinary {
+			if ordinal == o {
+				return true
+			}
+		}
+		return false
+	}
+}
+
+// genSigOrdinaryAll is the actual-class predicate for a generated-free
+// visible layout: every visible ordinal is an ordinary replicated base
+// column.
+func genSigOrdinaryAll() func(int32) bool {
+	return func(ordinal int32) bool { return ordinal >= 0 }
+}
+
+// genSigPersistedAPlusOne reproduces the persisted shape of int g AS (a+1).
+func genSigPersistedAPlusOne(aPos int32) *plan.Expr {
+	innerPlus := genSigFunc("+", int32(types.T_int64),
+		genSigCast(int32(types.T_int64), genSigColRef(aPos, int32(types.T_int32)), genSigTargetType(int32(types.T_int64))),
+		genSigI64(1))
+	return genSigCast(int32(types.T_int32), innerPlus, genSigTargetType(int32(types.T_int32)))
+}
+
+func TestCDCGeneratedExprSafePersistedShapes(t *testing.T) {
+	int32ID := int32(types.T_int32)
+	int64ID := int32(types.T_int64)
+
+	// Positive: persisted int arithmetic (a + 1)Stored real layout.
+	require.True(t, CDCGeneratedExprSafe(
+		&plan.GeneratedCol{Expr: genSigPersistedAPlusOne(1), IsStored: true},
+		genS
```

**File**: `pkg/cdc/lowprec_float_test.go` (modified, +23/-1)
```diff
@@ -57,10 +57,32 @@ func TestLowPrecisionFloatColumnSQL(t *testing.T) {
 			row := make([]any, 1)
 			require.NoError(t, extractRowFromVector(ctx, vec, 0, row, r))
 			require.Equal(t, []any{vector.GetAny(vec, r, false)}, row, oid.String())
-			sql, err := convertColIntoSql(ctx, row[0], vec.GetType(), nil)
+			sql, err := convertColIntoSql(ctx, row[0], vec.GetType(), nil, false)
 			require.NoError(t, err)
 			require.Equal(t, want, string(sql), oid.String())
 		}
 		vec.Free(mp)
 	}
 }
+
+// TestCopyDecodePinsTheWholeFloatFamily records the admission pin's float
+// family truth table: every member of the family the type-switch auditor
+// guards is decodable for replication by the proven pipeline above, while
+// the fence stays closed for types outside the supported set.
+func TestCopyDecodePinsTheWholeFloatFamily(t *testing.T) {
+	for _, oid := range append([]types.T{types.T_float32, types.T_float64,
+		types.T_binary, types.T_varbinary, types.T_blob, types.T_time, types.T_enum}, lowPrecTypes...) {
+		require.True(t, CopyDecodeSupported(oid),
+			"%s is decoded and rendered by the CDC copy pipeline and must stay admitted", oid)
+	}
+	for _, unsupported := range []types.T{
+		types.T_geometry,
+		types.T_json,
+		types.T_array_float32,
+		types.T_decimal256,
+		types.T_year,
+	} {
+		require.False(t, CopyDecodeSupported(unsupported),
+			"%s still fails closed at admission", unsupported)
+	}
+}
```

**File**: `pkg/cdc/mysql_target_keys_test.go` (added, +275/-0)
```diff
@@ -0,0 +1,275 @@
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
+package cdc
+
+import (
+	"context"
+	"database/sql"
+	"database/sql/driver"
+	"os"
+	"testing"
+	"time"
+
+	"github.com/DATA-DOG/go-sqlmock"
+	gomysql "github.com/go-sql-driver/mysql"
+	"github.com/matrixorigin/matrixone/pkg/container/batch"
+	"github.com/matrixorigin/matrixone/pkg/container/types"
+	"github.com/matrixorigin/matrixone/pkg/container/vector"
+	"github.com/matrixorigin/matrixone/pkg/pb/plan"
+	mysql "github.com/matrixorigin/mysql"
+	"github.com/stretchr/testify/require"
+)
+
+func TestCDCTargetKeyRevalidation(t *testing.T) {
+	pk := func(column string, seq int64) []driver.Value {
+		return []driver.Value{"PRIMARY", int64(0), seq, column, nil}
+	}
+	uk := func(name, column string, seq int64) []driver.Value {
+		return []driver.Value{name, int64(0), seq, column, nil}
+	}
+	primary := [][]driver.Value{pk("id", 1), pk("part", 2)}
+	original := append(append([][]driver.Value{}, primary...), uk("u", "g", 1), uk("u", "part", 2))
+	for _, tc := range []struct {
+		name     string
+		keys     [][]driver.Value
+		queryErr error
+		rowErr   error
+		wantErr  string
+		retry    bool
+	}{
+		{name: "same", keys: original},
+		{name: "rename and ordinary index", keys: append(append([][]driver.Value{}, primary...), uk("renamed", "g", 1), uk("renamed", "part", 2), []driver.Value{"nonunique", int64(1), int64(1), "g", nil})},
+		{name: "removed primary part", keys: original[1:], wantErr: "primary key order is invalid"},
+		{name: "reordered primary", keys: append([][]driver.Value{pk("part", 1), pk("id", 2)}, original[2:]...), wantErr: "changed key definition"},
+		{name: "missing unique", keys: primary, wantErr: "changed key definition"},
+		{name: "additional unique", keys: append(append([][]driver.Value{}, original...), uk("extra", "g", 1)), wantErr: "changed key definition"},
+		{name: "duplicate unique definition", keys: append(append([][]driver.Value{}, original...), uk("extra", "g", 1), uk("extra", "part", 2)), wantErr: "changed key definition"},
+		{name: "different unique order", keys: append(append([][]driver.Value{}, primary...), uk("u", "part", 1), uk("u", "g", 2)), wantErr: "changed key definition"},
+		{name: "prefix", keys: append(append([][]driver.Value{}, primary...), []driver.Value{"u", int64(0), int64(1), "g", int64(1)}), wantErr: "prefix unique key"},
+		{name: "unavailable keys", wantErr: "changed key definition"},
+		{name: "query denied", queryErr: &gomysql.MySQLError{Number: 1142}, wantErr: "key definition revalidation failed"},
+		{name: "query transient", queryErr: &gomysql.MySQLError{Number: 1213}, wantErr: "key definition revalidation failed", retry: true},
+		{name: "row transient", keys: original, rowErr: &gomysql.MySQLError{Number: 1213}, wantErr: "key definition revalidation failed", retry: true},
+	} {
+		for _, sinkType := range []string{CDCSinkType_MO, CDCSinkType_MySQL} {
+			t.Run(sinkType+"/"+tc.name, func(t *testing.T) {
+				ctx := t.Context()
+				db, mock, err := sqlmock.New()
+				require.NoError(t, err)
+				defer db.Close()
+				info := &DbTableInfo{SinkDbName: "dst", SinkTblName: "t", TargetSinkType: sinkType,
+					GenerationContract: &CDCTargetGenerationContract{
+						Copy: []bool{true, true, true}, TargetNames: []string{"id", "part", "g"},
+						TargetClass:         []byte{CDCColumnOrdinary, CDCColumnOrdinary, CDCColumnOrdinary},
+						TargetDigest:        []uint64{7, 8, 9},
+						ProjectionSensitive: true,
+						targetKeys:          &cdcTargetKeys{primary: []string{"id", "part"}, unique: map[string]int{"g\x00part": 1}},
+					}}
+				mock.ExpectBegin()
+				tx, err := db.BeginTx(ctx, nil)
+				require.NoError(t, err)
+				if sinkType == CDCSinkType_MO {
+					mock.ExpectQuery("CALL mo_cdc_target_generation_signature").WillReturnRows(
+						sqlmock.NewRows([]string{"column_ordinal", "column_name", "generation_class", "not_null", "typed_digest"}).
+							AddRow(0, "id", "O", 1, 7).AddRow(1, "part", "O", 1, 8).AddRow(2, "g", "O", 0, 9))
+				} else {
+					mock.ExpectQuery("SELECT column_name, extra FROM information_schema.columns").WithArgs("dst", "t").
+						WillReturnRows(sqlmock.NewRows([]string{"column_name", "extra"}).AddRow("id", "").AddRow("part", "").AddRow("g", ""))
+				}
+
+				var q *sqlmock.ExpectedQuery
+				headers := []string{"index_name", "non_unique", "seq_in_index", "column_name", "sub_part"}
+				if sinkType == CDCSinkType
```

**File**: `pkg/cdc/reader_v2_txn_manager_test.go` (modified, +5/-0)
```diff
@@ -212,6 +212,8 @@ type mockWatermarkUpdater struct {
 	updateOwnerFence       *OwnerFence
 	updateSourceGeneration uint64
 	getFromCacheErr        error
+
+	onPublish func()
 }
 
 func newMockWatermarkUpdater() *mockWatermarkUpdater {
@@ -256,6 +258,9 @@ func (m *mockWatermarkUpdater) UpdateWatermarkOnly(ctx context.Context, key *Wat
 	m.updateOwnerFence, _ = ctx.Value(watermarkOwnerFenceContextKey{}).(*OwnerFence)
 	m.updateSourceGeneration, _ = ctx.Value(watermarkSourceTableIDContextKey{}).(uint64)
 	m.watermarks[m.keyString(key)] = *watermark
+	if m.onPublish != nil {
+		m.onPublish()
+	}
 	return nil
 }
 
```

**File**: `pkg/cdc/sinker_v2.go` (modified, +715/-51)
```diff
@@ -19,7 +19,9 @@ import (
 	"database/sql"
 	"errors"
 	"fmt"
+	"maps"
 	"regexp"
+	"slices"
 	"strings"
 	"sync"
 	"sync/atomic"
@@ -296,9 +298,25 @@ func createMysqlSinker2(
 				executor.Close()
 				return nil, rollbackErr
 			}
-		} else if err = verifyCDCTargetTable(ctx, executor, dbTblInfo, tableDef, sinkUri.SinkTyp); err != nil {
-			executor.Close()
-			return nil, err
+		} else {
+			// The guarded metadata reads - including the generation
+			// signature call - require an explicit transaction on the lock
+			// connection, never an autocommit pool.
+			verifyTx, beginErr := executor.targetLockConn.BeginTx(ctx, nil)
+			if beginErr != nil {
+				executor.Close()
+				return nil, beginErr
+			}
+			err = verifyCDCTargetTableWithQuery(ctx, verifyTx, dbTblInfo, tableDef, sinkUri.SinkTyp)
+			verifyRollbackErr := verifyTx.Rollback()
+			if err != nil {
+				executor.Close()
+				return nil, err
+			}
+			if verifyRollbackErr != nil {
+				executor.Close()
+				return nil, verifyRollbackErr
+			}
 		}
 	}
 
@@ -339,10 +357,21 @@ func createMysqlSinker2(
 			}
 		}
 		if ownerFence != nil && dbTblInfo.targetIdentityAck == nil {
-			if err = verifyCDCTargetTable(ctx, executor, dbTblInfo, tableDef, sinkUri.SinkTyp); err != nil {
+			verifyTx, beginErr := executor.targetLockConn.BeginTx(ctx, nil)
+			if beginErr != nil {
+				executor.Close()
+				return nil, beginErr
+			}
+			err = verifyCDCTargetTableWithQuery(ctx, verifyTx, dbTblInfo, tableDef, sinkUri.SinkTyp)
+			verifyRollbackErr := verifyTx.Rollback()
+			if err != nil {
 				executor.Close()
 				return nil, err
 			}
+			if verifyRollbackErr != nil {
+				executor.Close()
+				return nil, verifyRollbackErr
+			}
 		}
 		if dbTblInfo.targetIdentityAck != nil {
 			guardTx, beginErr := executor.targetLockConn.BeginTx(ctx, nil)
@@ -380,12 +409,27 @@ func createMysqlSinker2(
 	}
 
 	// 4. Create SQL Statement Builder
+	builderContract := dbTblInfo.GenerationContract
+	if builderContract == nil {
+		// Legacy unverified creation may proceed without a target observation
+		// only when the projection provably uses no generated source slot. An
+		// unobserved generated slot has no value-copy proof and fails closed
+		// before any write or acknowledgement, never silently omitted.
+		if CDCSourceHasGeneratedColumn(tableDef.Cols) {
+			executor.Close()
+			return nil, moerr.NewInternalErrorf(ctx,
+				"CDC target %s.%s has no observed generation contract while the source defines generated columns: explicit target verification or a generated-free mapping is required",
+				dbTblInfo.SinkDbName, dbTblInfo.SinkTblName)
+		}
+		builderContract = CDCOmitGeneratedContractFor(tableDef)
+	}
 	builder, err := NewCDCStatementBuilder(
 		dbTblInfo.SinkDbName,
 		dbTblInfo.SinkTblName,
 		tableDef,
 		maxSqlLength,
 		sinkUri.SinkTyp == CDCSinkType_MO,
+		builderContract,
 	)
 	if err != nil {
 		executor.Close()
@@ -421,6 +465,503 @@ func createMysqlSinker2(
 	return sinker, nil
 }
 
+// CopyDecodeSupported pins the typed conversions the row extractor and SQL
+// renderer supports for a replicated source value written into an ordinary
+// writable target column. Generated slots outside this type set are fenced
+// at admission. Value-dependent domains are checked by the SQL writer:
+// non-finite FLOAT/DOUBLE are copied only to MatrixOne non-key columns;
+// portable targets, key values and narrow-float values must remain finite.
+func CopyDecodeSupported(t types.T) bool {
+	// typeswitch:partial T_decimal256 and T_year stay fenced at admission.
+	// The admitted conversions are covered by CDC copy-decode oracles.
+	switch t {
+	case types.T_int8, types.T_int16, types.T_int32, types.T_int64,
+		types.T_uint8, types.T_uint16, types.T_uint32, types.T_uint64,
+		types.T_decimal64, types.T_decimal128,
+		types.T_bool, types.T_enum,
+		types.T_char, types.T_varchar, types.T_text,
+		types.T_date, types.T_time, types.T_datetime, types.T_timestamp:
+		return true
+	// The binary-string family is named explicitly: extractRowFromEveryVector
+	// decodes all of it through vec.GetBytesAt and convertColIntoSql renders
+	// it as a hexadecimal literal, so a generated payload of any of these
+	// types copies byte-exactly (proven by the NoFull VARBINARY fixture).
+	// Naming the whole family keeps a later binary type from hiding behind
+	// another entry here.
+	case types.T_binary, types.T_varbinary, types.T_blob:
+		return true
+	// The whole float family is named explicitly. The low-precision members
+	// complete the same proven pipeline the ordinary floats use: the row
+	// extractor exports their physical scalar types, and the SQL renderer
+	// emits their exact finite float text, both witnessed by
+	// TestLowPrecisionFloatColumnSQL. Given the last member its own case
+	// keeps a later float type from being read as another entry here.
+	case types.T_float32, types.T_float64,
+		types.T_bf16, types.T_float16, types.T_float8:
+		return true
+	case types.T_float4:
+		retu
```

#### Recent Merged Pull Requests:
- **PR #34105** (2026-12-08): ci: roll out coverage selector liveness fix (@XuPeng-SH)
- **PR #34101** (2026-12-08): test: avoid disk-bound metric collector drain timeout (@XuPeng-SH)
- **PR #34098** (2026-12-08): perf(plan): remove derived DISTINCT below scalar MIN/MAX (@XuPeng-SH)
- **PR #34088** (2026-12-08): [4.2-dev] fix(malloc): aggregate shared offheap inuse gauge with signed deltas (@VioletQwQ-0)
- **PR #34085** (2026-12-08): fix: avoid restore cancellation factory race (@XuPeng-SH)
- **PR #34084** (2026-12-08): perf(group): count the rows once for two or more COUNTs (@zuyu)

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

## X. export): make metric batch replay idempotent

**RULE**:
When implementing operations in `docs/design/20261028-catalog-upgrade-407.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ef189645`: export): make metric batch replay idempotent. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/design/20261028-catalog-upgrade-407.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
The target catalog version is `4.0.7`, above published 4.2's `4.0.6/5`; its offset follows the existing handler metadata contract and is fixed when the final entry set is frozen. Freeze the released 4.0.6 effects; place necessary subsequent effects in 4.0.7, using the version/tenant task and startup reconciliation owners described below. Do not register unpublished 4.0.8–4.0.19 identities as new upgrade steps. Before release, fold the later COLUMNS and prefix-aware STATISTICS refreshes into the existing 4.0.7 entries: 36 tenant entries and 19 cluster entries, offset 55 including the metric batch receipt and file progress entries. COLUMNS uses the current declared-type definition; STATISTICS uses the current numeric prefix-length projection, with SQL NULL for whole-column indexes. This explicitly supersedes the previous assumption that main's unreleased 4.0.7 was already frozen. Its identity becomes immutable when released, not merely when merged into main. Preserve unrelated current-main behavior.
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
The target catalog version is `4.0.7`, above published 4.2's `4.0.6/5`; its offset follows the existing handler metadata contract and is fixed when the final entry set is frozen. Freeze the released 4.0.6 effects; place necessary subsequent effects in 4.0.7, using the version/tenant task and startup reconciliation owners described below. Do not register unpublished 4.0.8–4.0.19 identities as new upgrade steps. Before release, fold the later COLUMNS and prefix-aware STATISTICS refreshes into the existing 4.0.7 entries: 27 tenant entries and 17 cluster entries, offset 44 after the three SQL-task ownership entries. COLUMNS uses the current declared-type definition; STATISTICS uses the current numeric prefix-length projection, with SQL NULL for whole-column indexes. This explicitly supersedes the previous assumption that main's unreleased 4.0.7 was already frozen. Its identity becomes immutable when released, not merely when merged into main. Preserve unrelated current-main behavior.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ef189645` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
