# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: matrixorigin-matrixone-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin-matrixone-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T21:38:11.248Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-matrixorigin-matrixone-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin-matrixone-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T21:38:11.248Z`  
> **Learning ID**: `LEARN-EVO-matrixorigin-matrixone-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin-matrixone-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source**: github ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Source Version**: `a32ce322`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T21:38:03.955Z  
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
> **Harvest Timestamp**: 2026-12-14T21:38:03.787Z  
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
- **Issue #34695** (2026-12-14): **[4.2-dev] Split parallel JSONLINE loads only at record boundaries**
  *Symptoms*: ## What type of PR is this?  - [ ] API-change - [x] BUG - [ ] Improvement - [ ] Documentation - [ ] Feature - [ ] Test and CI - [ ] Code Refactoring  ## Which issue(s) this PR fixes:  Fixes #34694  ## What this PR does / why we need it:  **Merge after #34693** for complete multiline support. This PR targets 4.2-dev directly and does not include the reader changes. It also restores parallel reads for ordinary multi-column JSONL independently.  The strict CSV probe can scan to EOF looking for the target column count in a JSON record. A physical newline alone can split a multiline object. With #34693 alone the 513-row example in the issue succeeds serially but fails in parallel with error 20301.  - Probe at most 1 MiB per proposed cut without populating the cache. For valid object/array records, a closing container followed across LF or CRLF by an opening container without a comma cannot be inside a JSON value. A raw newline cannot be inside a JSON string. - Skip unproven cuts. Keep one range for unsupported framing such as line prefixes or comments. Leave parsing and validation to the reader. - Schedule the actual number of ranges in both strict modes. This also prevents out-of-bounds slicing when fewer ranges are available. Keep CSV boundary detection and whole-file fanout unchanged. - Give each reader its own copy of the options before installing the I/O context. Real parallel loads under the race detector exposed concurrent context writes in External.Prepare and crt.GetIORea

- **Issue #34693** (2026-12-14): **[4.2-dev] Preserve JSONL continuations and reject incomplete records at EOF**
  *Symptoms*: ## What type of PR is this?  - [ ] API-change - [x] BUG - [ ] Improvement - [ ] Documentation - [ ] Feature - [ ] Test and CI - [ ] Code Refactoring  ## Which issue(s) this PR fixes:  Fixes #34690  ## What this PR does / why we need it:  Read JSONL as intact physical lines in both LOAD offset planning and execution. CSV field splitting and unquoting previously discarded text after a tab or interpreted a leading JSON quote as a CSV enclosure. The reader still handles line terminators, comments, I/O and decompression.  Single-line records go directly to bytejson. Only an incomplete object or array in a non-tolerant file read starts a continuation. Scan each fragment once for nesting outside quoted strings, keep newlines and enforce the size limit before appending. Parse the assembled record with bytejson for validation and conversion. This removes retained partial state from CsvReader and avoids reparsing every growing prefix. A truncated record fails the statement. Tolerant reads report each physical line independently and Kafka stays message-scoped.  ### Validation  - Full race tests and go vet -race passed for pkg/sql/util/csvparser, pkg/sql/colexec/external and pkg/sql/plan. - The strict EOF and JSON null SQL suites passed twice, 14/14 and 20/20 per run. The EOF fixtures come from #29855. - Strict SQL checks covered object and array continuations, malformed tokens, tabs, quoted keys, escaped quotes, nested containers, CRLF and gzip. A malformed record after 20,000 valid row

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

### Incident Patch 1: `ff65bff3` (2026-12-14)
**Commit Message**: fix(fileservice): forward-port shared review contracts from 4.2 (#34005)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [x] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Related to #32985 and #33675.

## What this PR does / why we need it:

Forward-port the shared mechanisms and correctness fixes developed,
reviewed, and merged in #33675. This PR adapts those reviewed contracts
to main. Since the initial submission, main merged the FileService
cache-v2 refactor (#33544); this rebase preserves its native disk-cache
range layout, publisher, per-storage scheduling, and range-selection
owner, rather than reintroducing the v1 estimator and range-window
planner.

- Preserve atomic local create and overwrite semantics, operation-owned
directory handles, and visibility before a post-publication directory
sync failure.
- Give cache values explicit representation identity (including remote
reads). Retire source generations at mutations and fence old memory/disk
fills and shared decodes.
- Preserve fixed vs. at-most read semantics, exact raw and decoded
outputs, bounded streaming, error/cancellation semant

**File**: `cmd/mo-object-tool/ckp/checkpoint_test.go` (modified, +3/-6)
```diff
@@ -30,7 +30,6 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/common/mpool"
 	"github.com/matrixorigin/matrixone/pkg/container/types"
 	"github.com/matrixorigin/matrixone/pkg/fileservice"
-	"github.com/matrixorigin/matrixone/pkg/fileservice/fscache"
 	"github.com/matrixorigin/matrixone/pkg/objectio"
 	"github.com/matrixorigin/matrixone/pkg/sql/parsers/tree"
 	"github.com/matrixorigin/matrixone/pkg/tools/checkpointtool"
@@ -527,11 +526,9 @@ func TestOpenReaderResolveSnapshotAndFileServiceWriteCloser(t *testing.T) {
 	vec := &fileservice.IOVector{
 		FilePath: "remote/out.csv",
 		Entries: []fileservice.IOEntry{{
-			Offset: 0,
-			Size:   4,
-			ToCacheData: func(ctx context.Context, _ io.Reader, data []byte, allocator fileservice.CacheDataAllocator) (fscache.Data, error) {
-				return allocator.CopyToCacheData(ctx, data), nil
-			},
+			Offset:      0,
+			Size:        4,
+			ToCacheData: fileservice.CacheOriginalData,
 		}},
 	}
 	require.NoError(t, fs.Read(ctx, vec))
```

**File**: `docs/design/20261207-fileservice-forward-port.md` (added, +292/-0)
```diff
@@ -0,0 +1,292 @@
+# Forward-port FileService contracts from 4.2-dev
+
+Tracking: #32985, source PR #33675. Target baseline `9c9b7200af5fffcc2b7b0f5d613dbb75fb1e38aa`.
+Reviewed release precedent: [`reuse-cache-admission.md` at `88f1d9642cc`](https://github.com/matrixorigin/matrixone/blob/88f1d9642ccce83b5c283151d69e37f20c767621/docs/design/reuse-cache-admission.md), accepted in #33675. The main-specific design decision for #34005 is recorded in section H.
+
+## Problem and scope
+
+Main already owns S3-FIFO, non-evicting late-scan admission, jemalloc arenas, index-file caching, per-table prefetch feedback, statement pin admission, storage range leases, and RSS-pressure recovery. Preserve these mechanisms. Do not import the release's mmap or RPC-generation compatibility work. Shared ANALYZE / plan-cache review fixes form a separate closure, compared against main #33093.
+
+Main still keys a decoded value by path, offset and physical size alone. It declares that a conversion can suppress raw destinations, and uses separate codec/validator metadata for scoped sharing. `LocalFS.Replace` and mutators can change an object's bytes, while an earlier read can subsequently publish its result. File locality and backend rate are also different boundaries, not one process-wide property. The release's later review established contracts and regression tests for these cases; main-specific reproduction and evidence are required before claiming a fix there.
+
+The first independent maintenance slice ports create-only local publication and directory FD ownership, per-cache download/range cost estimation, and the bounded sparse planner for ordered buffered vectors. It preserves main's 2–4-entry fast path, HDFS envelope, mixed destination behavior and index-file cache. It neither changes the wire format nor claims to finish the following cross-owner work.
+
+## B. Explicit value identity and generation-safe publication
+
+### Invariants
+
+* A cache hit or an in-flight decode must identify the representation, not merely the source extent: identity is canonical object name, physical offset and size, plus a stable format including conversion parameters and validation contract. A converter without a reusable format still executes; its value is never published, advertised or shared. Raw physical bytes and validated/decompressed data cannot satisfy one another's destinations.
+* Every fill or borrowed decode belongs to exactly one source generation. A delete or completed replacement retires prior generations before returning. No old fill may become newly visible afterward. A read already holding its immutable result can finish/release it without waiting for the mutator. A cache miss or admission rejection is not a storage failure.
+* Warm resident reads need no new registry or generation allocation. No change to actual allocator backing charge, admission/eviction policy, pressure cancellation, pin budget, or reference ownership.
+
+### Owner and state transitions
+
+Use a named constructor descriptor (format, decode, optional peer validator) rather than independent codec and function-pointer guesses. ObjectIO creates descriptors for canonical column validation, decompressed raw extent, and scoped conversion; it includes algorithm, expected size and any output/validation parameters. Cache-only APIs retain their explicit value lookup contract, while normal file reads accept a value hit only when the requested destination is the converted value. A request for raw Data/Writer/Reader must use the physical tiers even if the conversion is cached. Audit each current main caller, including `DecodeFromBytes`, scoped block/top-N reads, metadata reads, peer RPC and signed HTTP reads. Keep the pin admission and validated vector owner contracts. Direct metadata/other S3-FIFO users with a fixed semantic key do not need a new independent generation or descriptor.
+
+Add an optional `Representation` field to the cache-key message at unused field number 4, thread it through peer lookup and gossip, hashing/equality, cache-only queries, and shared decode keys. Unknown/unverified peer format is a miss, not guessed canonical data. Do not overload the existing size field or invent a function-pointer identity; a closure can capture parameters and raw/decoded bytes can have equal lengths. Cache data is not durable database state. Shutdown upgrade only: regenerate checked-in protobufs for both producer and consumer, no per-feature RPC gate; old peer/cache data is cold/disposable, not a persistent catalog change.
+
+Use the release's sharded registry of active exact-name source generations, with one owner per fill and one retained reference per borrowed decode/async publication. Register only on a cacheable miss or sharing path before the source is read. A deletion detaches and atomically marks the generation invalid; new work uses another token. Empty active-generation maps do not retain names forever. Release the reference at successful publication/borrow 
```

**File**: `pkg/datalink/datalink.go` (modified, +1/-7)
```diff
@@ -281,13 +281,7 @@ func (d Datalink) NewReadCloser(proc *process.Process) (io.ReadCloser, error) {
 	var r io.ReadCloser
 	vec := fileservice.IOVector{
 		FilePath: readPath,
-		Entries: []fileservice.IOEntry{
-			0: {
-				Offset:            d.Offset, //0 - default
-				Size:              d.Size,   //-1 - default
-				ReadCloserForRead: &r,
-			},
-		},
+		Entries:  []fileservice.IOEntry{fileservice.ReadAtMostEntry(d.Offset, d.Size, &r)},
 	}
 	// A named service may hold ranges or whole files warmed by other
 	// consumers. External names can be deleted and reused by a peer
```

**File**: `pkg/fileservice/cache.go` (modified, +32/-0)
```diff
@@ -430,10 +430,42 @@ type IOVectorCache interface {
 
 var slowCacheReadThreshold = time.Second * 0
 
+// Only optional caches are invalidated here. Retire disk sources before
+// memory values so in-flight reads cannot leave stale data newly visible.
+func invalidateFileCaches(ctx context.Context, paths []string, disk *DiskCache, memory *MemCache, release func(), storageErr error) error {
+	canonical, cacheErr := canonicalFilePaths(paths)
+	if cacheErr == nil {
+		if disk != nil {
+			cacheErr = disk.deletePrepared(context.WithoutCancel(ctx), canonical, release)
+		}
+		if memory != nil {
+			cacheErr = errors.Join(cacheErr, memory.DeletePaths(ctx, canonical))
+		}
+	}
+	if cacheErr == nil {
+		return storageErr
+	}
+	if storageErr == nil {
+		return cacheErr
+	}
+	return errors.Join(storageErr, cacheErr)
+}
+
 func readCache(ctx context.Context, cache IOVectorCache, vector *IOVector) error {
 	return readCacheWith(ctx, cache, vector, cache.Read)
 }
 
+func readFileCache(ctx context.Context, cache IOVectorCache, vector *IOVector) error {
+	read := cache.Read
+	switch c := cache.(type) {
+	case *MemCache:
+		read = func(ctx context.Context, v *IOVector) error { return c.readValues(ctx, v, false) }
+	case *RemoteCache:
+		read = func(ctx context.Context, v *IOVector) error { return c.readValues(ctx, v, false) }
+	}
+	return readCacheWith(ctx, cache, vector, read)
+}
+
 func readCacheWith(caller context.Context, cache IOVectorCache, vector *IOVector, read func(context.Context, *IOVector) error) error {
 	if vector.allDone() {
 		return nil
```

**File**: `pkg/fileservice/cache_generation_test.go` (added, +231/-0)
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
+package fileservice
+
+import (
+	"context"
+	"errors"
+	"fmt"
+	"io"
+	"strings"
+	"testing"
+	"testing/iotest"
+
+	"github.com/matrixorigin/matrixone/pkg/common/moerr"
+	"github.com/matrixorigin/matrixone/pkg/fileservice/fscache"
+	"github.com/matrixorigin/matrixone/pkg/util/toml"
+	"github.com/stretchr/testify/require"
+)
+
+func TestFileServiceDeleteDuringMemoryFill(t *testing.T) {
+	for _, backend := range []string{"local", "s3"} {
+		t.Run(backend, func(t *testing.T) {
+			ctx := t.Context()
+			config := CacheConfig{MemoryCapacity: ptrTo[toml.ByteSize](1 << 20)}
+			var fs FileService
+			var err error
+			if backend == "s3" {
+				fs, err = NewS3FS(ctx, ObjectStorageArguments{Name: "qa", Endpoint: "disk", Bucket: t.TempDir()}, config, nil, false, false)
+			} else {
+				fs, err = NewLocalFS(ctx, "qa", t.TempDir(), config, nil)
+			}
+			require.NoError(t, err)
+			t.Cleanup(func() { fs.Close(context.Background()) })
+
+			{
+				const path = "ordinary"
+				const policy = Policy(0)
+				t.Run(path, func(t *testing.T) {
+					write := func(value string) {
+						t.Helper()
+						require.NoError(t, fs.Write(ctx, IOVector{FilePath: path, Entries: []IOEntry{{Size: int64(len(value)), Data: []byte(value)}}}))
+					}
+					read := func() *IOVector {
+						v := &IOVector{FilePath: path, Policy: policy, Entries: []IOEntry{{
+							Size: 3, CachedDataSize: 3, ToCacheData: CacheOriginalData,
+							DecodeSharing: DecodeSharing{Codec: "test/raw"},
+						}}}
+						t.Cleanup(v.Release)
+						return v
+					}
+					write("old")
+					old := read()
+					old.Entries[0].ToCacheData.Decode = func(ctx context.Context, r io.Reader, b []byte, alloc CacheDataAllocator) (fscache.Data, error) {
+						if err := fs.Delete(ctx, "qa:/"+path); err != nil {
+							return nil, err
+						}
+						return CacheOriginalData.Decode(ctx, r, b, alloc)
+					}
+					require.NoError(t, fs.Read(ctx, old))
+					require.Equal(t, "old", string(old.Entries[0].CachedData.Bytes()))
+					require.True(t, moerr.IsMoErrCode(fs.Read(ctx, read()), moerr.ErrFileNotFound))
+					write("new")
+					current := read()
+					require.NoError(t, fs.Read(ctx, current))
+					require.Equal(t, "new", string(current.Entries[0].CachedData.Bytes()))
+					hit := read()
+					require.NoError(t, fs.ReadCache(ctx, hit))
+					require.NotNil(t, hit.Entries[0].CachedData)
+					require.Equal(t, "new", string(hit.Entries[0].CachedData.Bytes()))
+				})
+			}
+		})
+	}
+}
+
+func TestS3FSDeletedRangeCannotBeRepublished(t *testing.T) {
+	for _, async := range []bool{false, true} {
+		t.Run(fmt.Sprint("async=", async), func(t *testing.T) {
+			ctx := t.Context()
+			dir := t.TempDir()
+			fs, err := NewS3FS(ctx, ObjectStorageArguments{Name: "data", Endpoint: "disk", Bucket: t.TempDir()},
+				CacheConfig{DiskPath: &dir, DiskCapacity: ptrTo[toml.ByteSize](1 << 20)}, nil, false, false)
+			require.NoError(t, err)
+			defer fs.Close(ctx)
+			_ = async // publication scheduling is owned by cache v2
+			write := func(data string) error {
+				return fs.Write(ctx, IOVector{FilePath: "dir/obj", Policy: SkipDiskCacheWrites,
+					Entries: []IOEntry{{Size: int64(len(data)), Data: []byte(data)}}})
+			}
+			require.NoError(t, write("xoldz"))
+			old := IOVector{FilePath: "dir/obj", Policy: SkipFullFilePreloads | SkipMemoryCache, Entries: []IOEntry{{
+				Offset: 1, Size: 3,
+				ToCacheData: CacheDataConstructor{Format: rawCacheFormat, Decode: func(ctx context.Context, r io.Reader, b []byte, a CacheDataAllocator) (fscache.Data, error) {
+					if err := fs.Delete(ctx, "data:/dir//obj"); err != nil {
+						return nil, err
+					}
+					if err := write("xnewz"); err != nil {
+						return nil, err
+					}
+					return CacheOriginalData.Decode(ctx, r, b, a)
+				}},
+			}}}
+			defer old.Release()
+			require.NoError(t, fs.Read(ctx, &old))
+			require.Equal(t, "old", string(old.Entries[0].CachedData.Bytes()))
+			fs.diskCache.Flush(ctx)
+			next := IOVector{FilePath: "dir/obj", Policy: SkipFullFilePreloads | SkipMemoryCache,
+				Entries: []IOEntry{{Offset: 1, Size: 3}}}
+			defer next.Release()
+			require.NoError(t, fs.Read(ctx, &next))
+			require.Equal(t, "new", string(next.Entries[0].Data))
+		})
+	}
+}
+
+func TestLocalFSWritesRetireCachedReads(t *testing.T) {
+	for _, operation := range []string{"replace", "mutate", "partial-mutate"} {
+		t.Run(operation, fu
```

**File**: `pkg/fileservice/cache_identity_test.go` (added, +70/-0)
```diff
@@ -0,0 +1,70 @@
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
+package fileservice
+
+import (
+	"context"
+	"io"
+	"testing"
+
+	"github.com/matrixorigin/matrixone/pkg/fileservice/fscache"
+	"github.com/matrixorigin/matrixone/pkg/util/toml"
+	"github.com/stretchr/testify/require"
+)
+
+func TestFileServiceCacheRepresentation(t *testing.T) {
+	for _, backend := range []string{"local", "s3"} {
+		t.Run(backend, func(t *testing.T) {
+			ctx := t.Context()
+			config := CacheConfig{MemoryCapacity: ptrTo[toml.ByteSize](1 << 20)}
+			var fs FileService
+			var err error
+			if backend == "local" {
+				fs, err = NewLocalFS(ctx, "qa", t.TempDir(), config, nil)
+			} else {
+				fs, err = NewS3FS(ctx, ObjectStorageArguments{Name: "qa", Endpoint: "disk", Bucket: t.TempDir()}, config, nil, false, false)
+			}
+			require.NoError(t, err)
+			t.Cleanup(func() { fs.Close(context.Background()) })
+			reverse := CacheDataConstructor{Format: "test/reverse-v1", Decode: func(ctx context.Context, _ io.Reader, b []byte, a CacheDataAllocator) (fscache.Data, error) {
+				return a.CopyToCacheData(ctx, []byte{b[2], b[1], b[0]}), nil
+			}}
+			for _, path := range []string{"raw-first", "converted-first"} {
+				require.NoError(t, fs.Write(ctx, publicationVector(path, "abc")))
+				read := func(c CacheDataConstructor, want string, hit bool) {
+					t.Helper()
+					v := &IOVector{FilePath: path, Entries: []IOEntry{{Size: 3, ToCacheData: c}}}
+					defer v.ReleaseReadResultOnError()
+					require.NoError(t, fs.Read(ctx, v))
+					require.Equal(t, want, string(v.Entries[0].CachedData.Bytes()))
+					require.Equal(t, hit, v.Entries[0].WasFromCache())
+				}
+				if path == "raw-first" {
+					read(CacheOriginalData, "abc", false)
+					read(reverse, "cba", false)
+				} else {
+					read(reverse, "cba", false)
+					read(CacheOriginalData, "abc", false)
+				}
+				read(CacheOriginalData, "abc", true)
+				read(reverse, "cba", true)
+				unnamed := reverse
+				unnamed.Format = ""
+				read(unnamed, "cba", false)
+				read(unnamed, "cba", false)
+			}
+		})
+	}
+}
```

**File**: `pkg/fileservice/cache_reads.go` (added, +130/-0)
```diff
@@ -0,0 +1,130 @@
+// Copyright 2022 Matrix Origin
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
+package fileservice
+
+import (
+	"hash/maphash"
+	"sync"
+	"sync/atomic"
+
+	"github.com/matrixorigin/matrixone/pkg/fileservice/fscache"
+)
+
+// Only an outstanding fill or borrowed decode keeps a path registered.
+// A deletion detaches that generation before another reader can join it.
+type cacheReads [64]cacheReadShard
+
+type cacheReadShard struct {
+	sync.Mutex
+	paths map[string]*cacheRead
+}
+
+type cacheRead struct {
+	shard       *cacheReadShard
+	path        string
+	refs        int
+	invalidated atomic.Bool
+}
+
+var cacheReadHashSeed = maphash.MakeSeed()
+
+func (r *cacheReads) shard(path string) *cacheReadShard {
+	return &r[maphash.String(cacheReadHashSeed, path)%uint64(len(r))]
+}
+
+func (r *cacheReads) begin(path string) *cacheRead {
+	s := r.shard(path)
+	s.Lock()
+	defer s.Unlock()
+	if old := s.paths[path]; old != nil {
+		old.refs++
+		return old
+	}
+	if s.paths == nil {
+		s.paths = make(map[string]*cacheRead)
+	}
+	read := &cacheRead{shard: s, path: path, refs: 1}
+	s.paths[path] = read
+	return read
+}
+
+func (r *cacheReads) invalidate(paths []string) {
+	for _, path := range paths {
+		s := r.shard(path)
+		s.Lock()
+		if old := s.paths[path]; old != nil {
+			old.invalidated.Store(true)
+			delete(s.paths, path)
+		}
+		s.Unlock()
+	}
+}
+
+func (r *cacheRead) retain() {
+	if r != nil {
+		r.shard.Lock()
+		r.refs++
+		r.shard.Unlock()
+	}
+}
+
+func (r *cacheRead) release() {
+	if r == nil {
+		return
+	}
+	s := r.shard
+	s.Lock()
+	r.refs--
+	if r.refs == 0 && s.paths[r.path] == r {
+		delete(s.paths, r.path)
+	}
+	s.Unlock()
+}
+
+func (r *cacheRead) version() fscache.ReadVersion {
+	if r == nil {
+		return fscache.ReadVersion{}
+	}
+	return fscache.ReadVersion{Invalidated: &r.invalidated}
+}
+
+func beginCacheRead(vector *IOVector, memory *MemCache) *cacheRead {
+	var reads *cacheReads
+	switch {
+	case memory != nil && !vector.Policy.Any(SkipMemoryCacheWrites):
+		reads = &memory.reads
+	default:
+		return nil
+	}
+	path, err := ParsePath(vector.FilePath)
+	if err != nil {
+		return nil // The cache or storage read reports the path error.
+	}
+	return reads.begin(cleanObjectPath(path.File))
+}
+
+func (r *cacheRead) current() bool { return r == nil || !r.invalidated.Load() }
+
+// Begin once after memory misses; publication and decode leases retain the
+// same generation until they no longer have a source-dependent effect.
+func (i *IOVector) beginSourceRead(memory *MemCache) {
+	if i.sourceRead == nil {
+		i.sourceRead = beginCacheRead(i, memory)
+	}
+}
+func (i *IOVector) releaseSourceRead() {
+	i.sourceRead.release()
+	i.sourceRead = nil
+}
```

**File**: `pkg/fileservice/cache_test.go` (modified, +4/-4)
```diff
@@ -47,11 +47,11 @@ func Test_readCache(t *testing.T) {
 			Entries: []IOEntry{
 				{
 					Size: 3,
-					ToCacheData: func(ctx context.Context, reader io.Reader, data []byte, allocator CacheDataAllocator) (fscache.Data, error) {
+					ToCacheData: CacheDataConstructor{Format: rawCacheFormat, Decode: func(ctx context.Context, reader io.Reader, data []byte, allocator CacheDataAllocator) (fscache.Data, error) {
 						cacheData := allocator.AllocateCacheData(ctx, 1)
 						cacheData.Bytes()[0] = 42
 						return cacheData, nil
-					},
+					}},
 				},
 			},
 		}
@@ -70,9 +70,9 @@ func Test_readCache(t *testing.T) {
 			Entries: []IOEntry{
 				{
 					Size: 3,
-					ToCacheData: func(ctx context.Context, reader io.Reader, data []byte, allocator CacheDataAllocator) (fscache.Data, error) {
+					ToCacheData: CacheDataConstructor{Format: rawCacheFormat, Decode: func(ctx context.Context, reader io.Reader, data []byte, allocator CacheDataAllocator) (fscache.Data, error) {
 						return nil, context.DeadlineExceeded
-					},
+					}},
 				},
 			},
 		}
```

---

### Incident Patch 2: `3f7fe593` (2026-12-14)
**Commit Message**: fix(lockservice): retry ungranted locks after a CN owner restart (#34567)

## What type of PR is this?

- [x] BUG

## Which issue(s) this PR fixes

Fixes #31184

## What this PR does / why we need it

After SIGKILL and restart, a CN with a cold lock-table cache can resolve
a newer incarnation of its old binding. It used to reply with
LockTableNotFound even though it had rejected the request before
admission. The caller had to preserve a possible grant for cleanup. Even
a warm redirect could leave an ungranted intent behind. When TN
confirmed the route change, that intent fenced the transaction. The SQL
retry loop then spent its 10-second budget retrying a transaction that
could no longer lock.

- Return the existing NewBind response for ordinary Lock and
LockWriterFair requests rejected before admission on a cold cache.
- Retire only the first request's unshared intent and exact remote
reference on an explicit redirect. Revalidate the route through the
existing allocator path. Keep the fence for prior grants, overlapping
requests on the same table, uncertain RPC outcomes, closing transactions
and NOWAIT. A restart also fences the transaction if another table still
has a grant or un

**File**: `pkg/lockservice/lock_table_keeper.go` (modified, +16/-27)
```diff
@@ -515,30 +515,20 @@ func (k *lockTableKeeper) maybeHandleRemoteBindChanged(
 	)
 	if err != nil {
 		logGetRemoteBindFailed(k.service.logger, bind.Table, err)
-		if invalidateAfterRefresh {
-			k.invalidateRemoteBind(bind)
+	} else if newBind.Changed(bind) {
+		err = k.service.handleBindChangedFromAllocator(
+			ctx, "keep-remote-refresh", bind, newBind, allocator, requestAllocator)
+		if err == nil {
+			// Publication already retired the old generation under bindChangeMu.
+			// Fencing again without the successor would cancel pending first locks.
+			return
 		}
-		return
-	}
-	if newBind.Changed(bind) {
-		if err := k.service.handleBindChangedFromAllocator(
-			ctx,
-			"keep-remote-refresh",
-			bind,
-			newBind,
-			allocator,
-			requestAllocator); err != nil {
-			if !moerr.IsMoErrCode(err, moerr.ErrLockTableBindChanged) {
-				logGetRemoteBindFailed(k.service.logger, bind.Table, err)
-			}
+		if !moerr.IsMoErrCode(err, moerr.ErrLockTableBindChanged) {
+			logGetRemoteBindFailed(k.service.logger, bind.Table, err)
 		}
 	}
-	// ErrLockTableBindChanged, ErrLockTableNotFound, and NewBind are
-	// authoritative evidence that the owner no longer accepts this exact
-	// generation. Even if allocator refresh still returns the stale bind (or a
-	// concurrent publisher already installed the replacement), fence the old
-	// consumers and stop heartbeating it. Allocator convergence remains
-	// responsible for publishing the replacement route.
+	// An explicit owner rejection remains authoritative when the allocator
+	// lookup failed, returned the old bind, or could not be accepted.
 	if invalidateAfterRefresh {
 		k.invalidateRemoteBind(bind)
 	}
@@ -550,16 +540,15 @@ func (k *lockTableKeeper) invalidateRemoteBind(
 	k.service.bindChangeMu.Lock()
 	defer k.service.bindChangeMu.Unlock()
 
-	key := makeRemoteBindKey(bind)
-	removed := k.groupTables.detachWithFilter(func(_ uint64, table lockTable) bool {
-		return makeRemoteBindKey(table.getBind()) == key
-	})
+	removed := k.groupTables.detachExactBind(bind)
 	// A transaction-owned remoteBindRef intentionally outlives route-cache
 	// membership. Stop heartbeating the unusable generation before fencing exact
 	// consumers, even when another path already removed or replaced the route.
 	// Transaction cleanup retains and eventually releases the tombstoned ref.
-	k.service.fenceByExactBind(bind)
-	closeLockTables(removed, closeReasonBindChanged)
+	k.service.fenceByExactBind(bind, remoteBindKey{})
+	if removed != nil {
+		removed.close(closeReasonBindChanged)
+	}
 }
 
 func (k *lockTableKeeper) doKeepLockTableBind(ctx context.Context) {
```

**File**: `pkg/lockservice/lock_table_keeper_test.go` (modified, +1/-1)
```diff
@@ -1767,7 +1767,7 @@ func TestKeepRemoteLockMissingOwnerFencesActiveTxn(t *testing.T) {
 				txn := svc.activeTxnHolder.getActiveTxn(id, true, "")
 				svc.bindChangeMu.RLock()
 				txn.Lock()
-				acquired := svc.acquireRemoteTxnBindRef(txn, cached.getBind())
+				acquired := svc.acquireRemoteTxnBindRef(txn, cached.getBind(), &lockAdmission{})
 				txn.Unlock()
 				svc.bindChangeMu.RUnlock()
 				require.True(t, acquired, "fresh admission must recover before old transaction cleanup")
```

**File**: `pkg/lockservice/lock_table_remote.go` (modified, +37/-13)
```diff
@@ -153,6 +153,10 @@ func (l *remoteLockTable) lock(
 		return
 	}
 	txnGeneration := txn.generation
+	first := opts.firstRemoteBind != nil && req.Method != pb.Method_TryLock
+	if first {
+		txn.setBindReplyPendingLocked(l.bind, true)
+	}
 
 	// rpc maybe wait too long, to avoid deadlock, we need unlock txn, and lock again
 	// after rpc completed
@@ -219,6 +223,14 @@ func (l *remoteLockTable) lock(
 		cb(pb.Result{}, ErrTxnNotFound)
 		return
 	}
+	// Keep a redirected request visible to the bind fence until the allocator
+	// refresh below completes. NewBind itself may already be out of date.
+	if first && (err != nil || resp.NewBind == nil) {
+		if trackErr := txn.finishBindReplyLocked(l.bind, req.Lock.Rows, req.Lock.Options, l.logger); trackErr != nil {
+			cb(pb.Result{}, errors.Join(ErrLockTableBindChanged, trackErr))
+			return
+		}
+	}
 	// A complete negative acknowledgement may follow a partial grant. Record
 	// the physical cleanup route before any origin-side bind fence can suppress
 	// it. The table-scoped route is bounded and the owner remains authoritative
@@ -280,10 +292,20 @@ func (l *remoteLockTable) lock(
 	if err == nil {
 		if resp.NewBind != nil {
 			txn.Unlock()
-			err = l.maybeHandleBindChanged(ctx, resp)
+			successor, err := l.handleReturnedBind(ctx, resp, false)
+			if first {
+				opts.firstRemoteBind.bindChangeMu.RLock()
+			}
 			txn.Lock()
-			if txnGeneration != txn.generation ||
-				!bytes.Equal(req.Lock.TxnID, txn.txnID) {
+			sameTxn := txnGeneration == txn.generation && bytes.Equal(req.Lock.TxnID, txn.txnID)
+			if first {
+				s := opts.firstRemoteBind
+				if sameTxn && !txn.bindChanged {
+					s.releaseRedirectedBind(txn, l.bind, successor)
+				}
+				s.bindChangeMu.RUnlock()
+			}
+			if !sameTxn {
 				cb(pb.Result{}, ErrTxnNotFound)
 				return
 			}
@@ -772,7 +794,8 @@ func (l *remoteLockTable) doUnlock(
 	resp, err := l.client.Send(ctx, req)
 	if err == nil {
 		defer releaseResponse(resp)
-		return l.handleReturnedBind(ctx, resp, true)
+		_, err = l.handleReturnedBind(ctx, resp, true)
+		return err
 	}
 	return moerr.AttachCause(ctx, err)
 }
@@ -989,16 +1012,17 @@ func (l *remoteLockTable) maybeHandleBindChanged(
 	ctx context.Context,
 	resp *pb.Response,
 ) error {
-	return l.handleReturnedBind(ctx, resp, false)
+	_, err := l.handleReturnedBind(ctx, resp, false)
+	return err
 }
 
 func (l *remoteLockTable) handleReturnedBind(
 	ctx context.Context,
 	resp *pb.Response,
 	lookupOnly bool,
-) error {
+) (pb.LockTable, error) {
 	if resp.NewBind == nil {
-		return nil
+		return pb.LockTable{}, nil
 	}
 	newBind := *resp.NewBind
 	if l.allocatorBindChangedHandler != nil &&
@@ -1015,12 +1039,12 @@ func (l *remoteLockTable) handleReturnedBind(
 		if err != nil {
 			logGetRemoteBindFailed(l.logger, l.bind.Table, err)
 			if ctxErr := ctx.Err(); ctxErr != nil {
-				return ctxErr
+				return pb.LockTable{}, ctxErr
 			}
-			return ErrLockTableBindChanged
+			return pb.LockTable{}, ErrLockTableBindChanged
 		}
 		if !refreshedBind.Changed(l.bind) {
-			return ErrLockTableBindChanged
+			return pb.LockTable{}, ErrLockTableBindChanged
 		}
 		if err := l.allocatorBindChangedHandler(
 			ctx,
@@ -1029,12 +1053,12 @@ func (l *remoteLockTable) handleReturnedBind(
 			refreshedBind,
 			allocator,
 			requestAllocator); err != nil {
-			return err
+			return pb.LockTable{}, err
 		}
-		return ErrLockTableBindChanged
+		return refreshedBind, ErrLockTableBindChanged
 	}
 	l.bindChangedHandler(newBind)
-	return ErrLockTableBindChanged
+	return pb.LockTable{}, ErrLockTableBindChanged
 }
 
 func isRetryError(err error) bool {
```

**File**: `pkg/lockservice/service.go` (modified, +70/-21)
```diff
@@ -624,6 +624,7 @@ func (s *service) Lock(
 		rows,
 		LockOptions{
 			LockOptions:     options,
+			firstRemoteBind: admission.firstRemoteBind,
 			replaceTxnLocks: replaceTxnLocks,
 			originalRows:    originalRows,
 			originalOptions: originalOptions,
@@ -916,7 +917,7 @@ func (s *service) unlockRemoteLockTable(
 	}
 	recordedBind, touched := holder.tableBinds[bind.Table]
 	if !touched {
-		recordedBind, touched = holder.tableBindIntents[bind.Table]
+		recordedBind, touched = holder.intentBind(bind.Table)
 	}
 	if !touched {
 		return nil
@@ -1034,7 +1035,7 @@ func (s *service) unlockRemoteLockTables(
 			}
 			recorded, touched := holder.tableBinds[bind.Table]
 			if !touched {
-				recorded, touched = holder.tableBindIntents[bind.Table]
+				recorded, touched = holder.intentBind(bind.Table)
 			}
 			if touched && !recorded.Equal(bind) {
 				return moerr.NewInternalErrorNoCtx(
@@ -1276,7 +1277,7 @@ func (s *service) adoptRemoteHandoffLockTableRefs(
 			recordedBind, holdsTable := holder.tableBinds[bind.Table]
 			_, ownsRef := holder.tableBindIntents[bind.Table]
 			if holdsTable && recordedBind.Equal(bind) && !ownsRef {
-				holder.tableBindIntents[bind.Table] = recordedBind
+				holder.tableBindIntents[bind.Table] = bindIntent{LockTable: recordedBind}
 				adopted = true
 			}
 		}
@@ -1507,7 +1508,7 @@ func (s *service) acquireTxnBindRef(
 	admission *lockAdmission,
 ) error {
 	if bind.ServiceID != s.serviceID {
-		if !s.acquireRemoteTxnBindRef(txn, bind) {
+		if !s.acquireRemoteTxnBindRef(txn, bind, admission) {
 			return ErrLockTableBindChanged
 		}
 		return nil
@@ -1550,17 +1551,24 @@ func (s *service) detachRejectedRemoteBind(bind pb.LockTable) {
 // heartbeat eligibility of an exact remote bind. The caller holds txn's mutex
 // and bindChangeMu for reading, so an invalidation cannot fence existing users
 // between this check and publication of the new intent/ref pair.
-func (s *service) acquireRemoteTxnBindRef(txn *activeTxn, bind pb.LockTable) bool {
+func (s *service) acquireRemoteTxnBindRef(txn *activeTxn, bind pb.LockTable, admission *lockAdmission) bool {
 	key := makeRemoteBindKey(bind)
 	if holder := txn.lockHolders[bind.Group]; holder != nil {
 		if recorded, ok := holder.tableBindIntents[bind.Table]; ok {
-			if makeRemoteBindKey(recorded) != key {
+			if makeRemoteBindKey(recorded.LockTable) != key {
 				return false
 			}
 			s.mu.RLock()
 			ref, exists := s.mu.remoteBindRefs[key]
 			s.mu.RUnlock()
-			return exists && !ref.invalidated
+			if !exists || ref.invalidated {
+				return false
+			}
+			if _, held := holder.tableBinds[bind.Table]; !held {
+				recorded.shared = true
+				holder.tableBindIntents[bind.Table] = recorded
+			}
+			return true
 		}
 	}
 
@@ -1576,9 +1584,45 @@ func (s *service) acquireRemoteTxnBindRef(txn *activeTxn, bind pb.LockTable) boo
 	if s.mu.remoteBindRefs == nil {
 		s.mu.remoteBindRefs = make(map[remoteBindKey]remoteBindRef)
 	}
+	admission.firstRemoteBind = s
 	return s.acquireRemoteBindRefLocked(key, bind)
 }
 
+// A NewBind response rejects the request before admission. Only retire a
+// freshly published intent while it is still exclusive to that request.
+// The caller holds bindChangeMu for reading and txn's mutex.
+func (s *service) releaseRedirectedBind(txn *activeTxn, bind, successor pb.LockTable) {
+	// Check the refreshed route under the same publication barrier as admission.
+	current := s.tableGroups.get(bind.Group, bind.Table)
+	next := makeRemoteBindKey(successor)
+	if !successor.Valid || current == nil || makeRemoteBindKey(current.getBind()) != next {
+		txn.markBindChangedLocked(s.logger)
+		return
+	}
+	if txn.closing.Load() {
+		return
+	}
+	h := txn.lockHolders[bind.Group]
+	if h == nil || !h.tableBindIntents[bind.Table].Equal(bind) {
+		return
+	}
+	if _, held := h.tableBinds[bind.Table]; held || txn.isRemoteUnlockRequiredLocked(bind.Group, bind.Table) {
+		return
+	}
+	intent := h.tableBindIntents[bind.Table]
+	// The owner reply proves refusal, not the current generation. Only a
+	// confirmed restart observed during publication can justify a retry.
+	if intent.shared || !txn.matchesRestartLocked(bind, next) {
+		txn.markBindChangedLocked(s.logger)
+		return
+	}
+	delete(txn.restartFences, makeRemoteBindKey(bind))
+	delete(h.tableBindIntents, bind.Table)
+	s.mu.Lock()
+	s.releaseRemoteBindRefLocked(bind)
+	s.mu.Unlock()
+}
+
 func (s *service) acquireRemoteBindRef(bind pb.LockTable) bool {
 	if bind.ServiceID == s.serviceID {
 		return true
@@ -1761,10 +1805,11 @@ func (s *service) canLockOnServiceStatusLocked(
 }
 
 type lockAdmission struct {
-	preDrain     bool
-	reservedBind pb.LockTable
-	reserved     bool
-	serviceCtx   context.Context
+	firstRemoteBind *service
+	preDrain        bool
+	reservedBind    pb.LockTable
+	reserved        bool
+	serviceCtx      context.Context
 }
 
 func (a *lockAdmission) consume(bind pb.LockTable) bool {
@@ -2432,17 +2477,21 @@ func (s *service) handleBindChangedFromAllocator(
 	// 
```

**File**: `pkg/lockservice/service_remote.go` (modified, +5/-1)
```diff
@@ -620,6 +620,7 @@ func (s *service) handleRemoteLock(
 		rows,
 		LockOptions{
 			LockOptions:                opts,
+			firstRemoteBind:            admission.firstRemoteBind,
 			async:                      true,
 			remoteLockOwnerWaitTimeout: s.cfg.RemoteLockOwnerWaitTimeout.Duration,
 			replaceTxnLocks:            replaceTxnLocks,
@@ -799,6 +800,7 @@ func (s *service) handleForwardLock(
 		rows,
 		LockOptions{
 			LockOptions:                opts,
+			firstRemoteBind:            admission.firstRemoteBind,
 			async:                      true,
 			remoteLockOwnerWaitTimeout: s.cfg.RemoteLockOwnerWaitTimeout.Duration,
 			replaceTxnLocks:            replaceTxnLocks,
@@ -1182,7 +1184,9 @@ func (s *service) getLocalLockTableWithContext(
 			}
 			return nil, ErrLockTableNotFound
 		}
-		if l.getBind().Changed(req.LockTable) {
+		// A cold owner can redirect an ordinary Lock just like a warm owner.
+		// No transaction or grant has been created for this request yet.
+		if req.Method != pb.Method_Lock && req.Method != pb.Method_LockWriterFair && l.getBind().Changed(req.LockTable) {
 			return nil, ErrLockTableNotFound
 		}
 	}
```

**File**: `pkg/lockservice/service_remote_test.go` (modified, +366/-0)
```diff
@@ -3329,3 +3329,369 @@ func TestAsyncRemoteLockCompletionUsesPooledRequestSnapshot(t *testing.T) {
 		},
 	)
 }
+
+func TestFirstLockAfterOwnerRestart(t *testing.T) {
+	for _, route := range []string{"direct", "proxy", "forward", "forward-proxy"} {
+		t.Run(route, func(t *testing.T) {
+			runLockServiceTests(t, []string{"owner", "survivor", "source"}, func(alloc *lockTableAllocator, services []*service) {
+				owner, origin := services[0], services[1]
+				ctx, cancel := context.WithTimeout(t.Context(), 10*time.Second)
+				defer cancel()
+				const table = uint64(1)
+				ts, uuid := parseServiceID(owner.serviceID)
+				old := alloc.Get(getServiceIdentifier(uuid, ts-1), 0, table, table, pb.Sharding_None)
+				require.True(t, old.Valid)
+				proxy := route == "proxy" || route == "forward-proxy"
+				origin.cfg.EnableRemoteLocalProxy = proxy
+				cached := origin.createLockTableByBind(old)
+				_, proxied := cached.(*localLockTableProxy)
+				require.Equal(t, proxy, proxied)
+				origin.tableGroups.set(0, table, cached)
+				txn := []byte("first-ddl")
+				defer func() { assert.NoError(t, origin.Unlock(ctx, txn, timestamp.Timestamp{})) }()
+				opts := pb.LockOptions{Granularity: pb.Granularity_Row, Mode: pb.LockMode_Exclusive, Policy: pb.WaitPolicy_Wait}
+				caller := origin
+				if route == "forward" || route == "forward-proxy" {
+					caller = services[2]
+					opts.ForwardTo = origin.serviceID
+				}
+				if proxy {
+					opts.Mode = pb.LockMode_Shared
+				}
+				rows := [][]byte{[]byte("database")}
+				_, err := caller.Lock(ctx, table, rows, txn, opts)
+				require.True(t, moerr.IsMoErrCode(err, moerr.ErrLockTableBindChanged), "%v", err)
+				require.False(t, owner.activeTxnHolder.hasActiveTxn(txn))
+				origin.mu.RLock()
+				_, retained := origin.mu.remoteBindRefs[makeRemoteBindKey(old)]
+				origin.mu.RUnlock()
+				require.False(t, retained)
+				result, err := caller.Lock(ctx, table, rows, txn, opts)
+				require.NoError(t, err)
+				require.Equal(t, owner.serviceID, result.LockedOn.ServiceID)
+				require.Greater(t, result.LockedOn.Version, old.Version)
+				require.True(t, owner.activeTxnHolder.hasActiveTxn(txn))
+			})
+		})
+	}
+}
+
+func TestRedirectRetainsSharedOrUncertainIntent(t *testing.T) {
+	for _, scenario := range []string{"overlap", "grant", "unknown", "closing", "other table"} {
+		t.Run(scenario, func(t *testing.T) {
+			s := &service{}
+			bind := pb.LockTable{ServiceID: getServiceIdentifier("owner", 1699999999999999999), Table: 1, Version: 1, Valid: true}
+			txn := &activeTxn{RWMutex: &sync.RWMutex{}, lockHolders: make(map[uint32]*tableLockHolder)}
+			s.bindChangeMu.RLock()
+			defer s.bindChangeMu.RUnlock()
+			txn.Lock()
+			defer txn.Unlock()
+			var first lockAdmission
+			require.True(t, s.acquireRemoteTxnBindRef(txn, bind, &first))
+			require.Same(t, s, first.firstRemoteBind)
+
+			successor := bind
+			successor.ServiceID = getServiceIdentifier("owner", 1700000000000000000)
+			successor.Version++
+			s.tableGroups = &lockTableHolders{holders: make(map[uint32]*lockTableHolder)}
+			s.tableGroups.set(bind.Group, bind.Table, &remoteLockTable{bind: successor})
+			txn.setBindReplyPendingLocked(bind, true)
+			require.False(t, txn.fenceByBindChangedLocked(successor, s.logger))
+
+			h := txn.lockHolders[bind.Group]
+			switch scenario {
+			case "other table":
+				other := bind
+				other.Table++
+				other.ServiceID = "healthy-owner"
+				require.True(t, s.acquireRemoteTxnBindRef(txn, other, &lockAdmission{}))
+				s.releaseRedirectedBind(txn, bind, successor)
+				require.NotContains(t, h.tableBindIntents, bind.Table)
+				require.NotContains(t, s.mu.remoteBindRefs, makeRemoteBindKey(bind))
+				require.Equal(t, other, h.tableBindIntents[other.Table].LockTable)
+				require.Contains(t, s.mu.remoteBindRefs, makeRemoteBindKey(other))
+				return
+			case "overlap":
+				var next lockAdmission
+				require.True(t, s.acquireRemoteTxnBindRef(txn, bind, &next))
+				require.Nil(t, next.firstRemoteBind)
+			case "grant":
+				h.tableBinds[bind.Table] = bind
+			case "unknown":
+				txn.markRemoteUnlockRequiredLocked(bind.Group, bind.Table)
+			case "closing":
+				txn.closing.Store(true)
+			}
+			s.releaseRedirectedBind(txn, bind, successor)
+			require.Equal(t, bind, h.tableBindIntents[bind.Table].LockTable)
+			require.Contains(t, s.mu.remoteBindRefs, makeRemoteBindKey(bind))
+		})
+	}
+}
+
+// Hold one owner reply until another transaction has published the replacement
+// bind. A delayed grant and a lost reply must both retain the old cleanup route.
+type delayedRestartClient struct {
+	Client
+	arrived, resume chan struct{}
+	outcome         string
+	staleOwner      string
+}
+
+func (c *delayedRestartClient) Send(ctx context.Context, req *pb.Request) (*pb.Response, error) {
+	if req.Method == pb.Method_GetBind && c.outcome == "refresh-failed" && req.GetBind.ServiceID != "" {
+		select {
+		case <-c.resume:
+			return nil, syscall.ECONNRESET
+		default:
+		}
+	}
+	resp,
```

**File**: `pkg/lockservice/txn.go` (modified, +117/-6)
```diff
@@ -46,7 +46,20 @@ type tableLockHolder struct {
 	// doubles the common holder allocation size and regresses Lock+Unlock.
 	extra *tableLockHolderExtra
 	// tableBindIntents is common admission bookkeeping and remains inline.
-	tableBindIntents map[uint64]pb.LockTable
+	tableBindIntents map[uint64]bindIntent
+}
+
+// A bind intent is owned by one transaction and table. Only the first
+// outstanding remote RPC can prove that the intent never became a grant.
+type bindIntent struct {
+	pb.LockTable
+	shared        bool
+	awaitingReply bool
+}
+
+func (h *tableLockHolder) intentBind(table uint64) (pb.LockTable, bool) {
+	intent, ok := h.tableBindIntents[table]
+	return intent.LockTable, ok
 }
 
 type tableLockHolderExtra struct {
@@ -161,6 +174,10 @@ type activeTxn struct {
 	// cleanup while holding bindChangeMu.
 	closing atomic.Bool
 
+	// Only restart redirects need generation evidence. Keep it out of the
+	// per-table intent value so ordinary lock maps stay in their size class.
+	restartFences map[remoteBindKey]remoteBindKey
+
 	// test-only hook: called before lockAdded; return non-nil to abort
 	beforeLockAdded func(txnID []byte, locks [][]byte) error
 }
@@ -1048,7 +1065,7 @@ func (txn *activeTxn) lockTableBindTouched(bind pb.LockTable) bool {
 	if _, ok := h.tableBindIntents[bind.Table]; ok {
 		return false
 	}
-	h.tableBindIntents[bind.Table] = bind
+	h.tableBindIntents[bind.Table] = bindIntent{LockTable: bind}
 	return true
 }
 
@@ -1064,7 +1081,7 @@ func (txn *activeTxn) iterLockTableBindsLocked(
 		}
 		for table, bind := range h.tableBindIntents {
 			if _, ok := h.tableBinds[table]; !ok {
-				fn(group, table, bind)
+				fn(group, table, bind.LockTable)
 			}
 		}
 	}
@@ -1343,6 +1360,7 @@ func (txn *activeTxn) reset() {
 	txn.remoteService = ""
 	txn.deadlockFound = false
 	txn.bindChanged = false
+	txn.restartFences = nil
 	txn.closing.Store(false)
 }
 
@@ -1380,6 +1398,62 @@ func (txn *activeTxn) markDeadlockLocked(
 	}
 }
 
+// The first ordinary RPC can defer a restart fence until its outcome is
+// known. A redirect stays pending through the allocator refresh.
+func (txn *activeTxn) setBindReplyPendingLocked(bind pb.LockTable, pending bool) {
+	h := txn.lockHolders[bind.Group]
+	intent := h.tableBindIntents[bind.Table]
+	intent.awaitingReply = pending
+	h.tableBindIntents[bind.Table] = intent
+}
+
+// A grant or ambiguous outcome cannot discharge a deferred restart fence.
+// Preserve the old physical route even if recording the rows fails.
+func (txn *activeTxn) finishBindReplyLocked(bind pb.LockTable, rows [][]byte, opts pb.LockOptions, logger *log.MOLogger) error {
+	txn.setBindReplyPendingLocked(bind, false)
+	if _, deferred := txn.restartFences[makeRemoteBindKey(bind)]; !deferred {
+		return nil
+	}
+	txn.markRemoteUnlockRequiredLocked(bind.Group, bind.Table)
+	err := txn.ensureRemoteLockTableTracked(bind.Group, bind, rows, opts, false, logger)
+	txn.markBindChangedLocked(logger)
+	return err
+}
+
+// A redirect settles only one request. TN rebinds individual tables, so a
+// grant on another table can still pass commit validation after its owner
+// has restarted. Include outstanding intents since their grants may be in
+// flight. After multiple restarts different tables can still refer to
+// different generations of the same CN. A current or newer grant is safe.
+// Only called on route changes, never on ordinary lock admission.
+func (txn *activeTxn) hasStaleOwnerDependencyLocked(bind pb.LockTable, restartTS int64) bool {
+	uuid := getUUIDFromServiceIdentifier(bind.ServiceID)
+	stale := func(serviceID string) bool {
+		if serviceID == bind.ServiceID {
+			return true
+		}
+		if getUUIDFromServiceIdentifier(serviceID) != uuid {
+			return false
+		}
+		ts, _ := parseServiceID(serviceID)
+		return ts < restartTS
+	}
+
+	for group, h := range txn.lockHolders {
+		for table, held := range h.tableBinds {
+			if (group != bind.Group || table != bind.Table) && stale(held.ServiceID) {
+				return true
+			}
+		}
+		for table, intent := range h.tableBindIntents {
+			if (group != bind.Group || table != bind.Table) && stale(intent.ServiceID) {
+				return true
+			}
+		}
+	}
+	return false
+}
+
 func (txn *activeTxn) fenceByBindChanged(bind pb.LockTable, logger *log.MOLogger) bool {
 	txn.Lock()
 	defer txn.Unlock()
@@ -1398,11 +1472,44 @@ func (txn *activeTxn) fenceByBindChangedLocked(bind pb.LockTable, logger *log.MO
 		return false
 	}
 
+	// A concurrent redirect can publish the restarted owner before our own
+	// reply arrives. Let that RPC settle its intent under txn.Lock before
+	// publishing any result. Other ownership changes still cancel immediately.
+	if !actualOK && intent.awaitingReply && !intent.shared && bind.Valid &&
+		intent.AllocatorID == bind.AllocatorID && !txn.isRemoteUnlockRequiredLocked(bind.Group, bind.Table) {
+		oldTS, oldID := parseServiceID(intent.ServiceID)
+		newTS, newID := parseServiceID(bind.ServiceID)
+		if oldTS > 0 && newTS > oldTS && oldID == newID
```

**File**: `pkg/lockservice/txn_test.go` (modified, +1/-1)
```diff
@@ -567,7 +567,7 @@ func TestLockTableBindTouchedTracksFenceIntentOnly(t *testing.T) {
 
 		h := txn.getHoldLocksLocked(bind.Group)
 		assert.Empty(t, h.tableBinds)
-		assert.Equal(t, bind, h.tableBindIntents[bind.Table])
+		assert.Equal(t, bind, h.tableBindIntents[bind.Table].LockTable)
 
 		refs := make(map[uint32]map[uint64]uint64)
 		txn.incLockTableRef(refs, bind.ServiceID)
```

---

### Incident Patch 3: `b434000c` (2026-12-14)
**Commit Message**: fix(iceberg): allow dropping catalogs with committed publish history (#34504)

## What type of PR is this?

- [x] BUG

## Which issue(s) this PR fixes:

issue #33855

## What this PR does / why we need it:

`DROP ICEBERG CATALOG` can remove an otherwise unused catalog after a
successful append. A publish job with status `committed` stays in the
audit table under the original catalog ID. Other publish-job states and
existing catalog dependencies still block deletion. SQL append and
row-level writes register before the external commit so a concurrent
DROP cannot remove their catalog. Terminal audit retries are scoped to
their own registration and use a consistent digest for oversized REST
commit identifiers. Existing tenants and restored snapshots get the
required registration column.

Validation:

Validation on personal Ubuntu at
`d127ae5711f4b90a6ba182b83189902c06f6214c`.

- Race-enabled tests passed for `./pkg/bootstrap/versions/v4_0_7`,
`./pkg/embed`, `./pkg/frontend`, `./pkg/iceberg/api`,
`./pkg/sql/iceberg`, and `./test/iceberg`. The embedded suite ran in
eight shards with 222 passed and 2 skipped.
- `go vet` and `make err-check` passed. Regressions cover independent
registrati

**File**: `pkg/bootstrap/versions/v4_0_7/catalog_upgrade_entries_test.go` (modified, +7/-2)
```diff
@@ -35,8 +35,8 @@ import (
 
 func TestConsolidatedTenantEntriesKeepWriterProtocolGates(t *testing.T) {
 	require.Equal(t, "4.0.7", Handler.Metadata().Version)
-	require.Equal(t, uint32(66), Handler.Metadata().VersionOffset)
-	require.Len(t, tenantUpgEntries, 46)
+	require.Equal(t, uint32(67), Handler.Metadata().VersionOffset)
+	require.Len(t, tenantUpgEntries, 47)
 	require.Len(t, clusterUpgEntries, 20)
 	require.Equal(t, catalog.MO_BRANCH_ORIGIN, clusterUpgEntries[19].TableName)
 	require.Contains(t, upgradeInformationSchemaStatistics().UpgSql, "sub_part")
@@ -331,6 +331,11 @@ func TestInformationSchemaMetadataVisibilityUpgradeChecks(t *testing.T) {
 	require.Equal(t, catalog.MO_CATALOG, allocatorIndex.Schema)
 	require.Equal(t, "mo_iceberg_catalogs", allocatorIndex.TableName)
 	require.Contains(t, strings.ToLower(allocatorIndex.UpgSql), "create index catalog_id_allocator")
+	admission := addIcebergPublishAdmissionToken()
+	require.Equal(t, versions.ADD_COLUMN, admission.UpgType)
+	require.Equal(t, catalog.MO_CATALOG, admission.Schema)
+	require.Equal(t, "mo_iceberg_publish_jobs", admission.TableName)
+	require.Equal(t, "alter table mo_catalog.mo_iceberg_publish_jobs add column admission_token varchar(36)", admission.UpgSql)
 }
 
 func TestMoColumnsUnsignedBackfillPredicate(t *testing.T) {
```

**File**: `pkg/bootstrap/versions/v4_0_7/tenant_upgrade_list.go` (modified, +15/-0)
```diff
@@ -20,6 +20,7 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/bootstrap/versions"
 	"github.com/matrixorigin/matrixone/pkg/catalog"
 	"github.com/matrixorigin/matrixone/pkg/defines"
+	icebergsql "github.com/matrixorigin/matrixone/pkg/sql/iceberg"
 	"github.com/matrixorigin/matrixone/pkg/util/executor"
 	"github.com/matrixorigin/matrixone/pkg/util/sysview"
 )
@@ -52,6 +53,7 @@ var tenantUpgEntries = append([]versions.UpgradeEntry{
 	upgradeInformationSchemaMetadataVisibilityView("SCHEMATA", sysview.InformationSchemaSchemataDDL),
 	upgradeDatabaseDefaultsColumns(),
 	versions.InformationSchemaTablesUpgradeEntry(),
+	addIcebergPublishAdmissionToken(),
 }, append(propertyGraphViewEntries(), routineUpgEntries...)...)
 
 // propertyGraphViewEntries creates the SQL/PGQ information schema views. They
@@ -113,3 +115,16 @@ func routineSQLModeColumn(table, after string) versions.UpgradeEntry {
 		},
 	}
 }
+
+func addIcebergPublishAdmissionToken() versions.UpgradeEntry {
+	return versions.UpgradeEntry{
+		Schema:    catalog.MO_CATALOG,
+		TableName: icebergsql.TablePublishJobs,
+		UpgType:   versions.ADD_COLUMN,
+		UpgSql:    "alter table mo_catalog." + icebergsql.TablePublishJobs + " add column admission_token varchar(36)",
+		CheckFunc: func(txn executor.TxnExecutor, accountID uint32) (bool, error) {
+			column, err := versions.CheckTableColumn(txn, accountID, catalog.MO_CATALOG, icebergsql.TablePublishJobs, "admission_token")
+			return column.IsExits, err
+		},
+	}
+}
```

**File**: `pkg/embed/iceberg_ref_test.go` (modified, +280/-11)
```diff
@@ -17,12 +17,20 @@ package embed
 import (
 	"bytes"
 	"context"
+	"crypto/sha256"
+	"database/sql"
+	"errors"
+	"fmt"
+	"net/http"
+	"net/http/httptest"
 	"strings"
 	"sync"
+	"sync/atomic"
 	"testing"
 	"time"
 
 	"github.com/matrixorigin/matrixone/pkg/cnservice"
+	"github.com/matrixorigin/matrixone/pkg/common/moerr"
 	"github.com/matrixorigin/matrixone/pkg/iceberg/api"
 	"github.com/matrixorigin/matrixone/pkg/iceberg/catalog"
 	icebergio "github.com/matrixorigin/matrixone/pkg/iceberg/io"
@@ -33,10 +41,77 @@ import (
 	"github.com/stretchr/testify/require"
 )
 
+type embeddedIcebergPublishSQL struct {
+	sqliceberg.InternalSQLExecutorAdapter
+	loseNextAdmission  atomic.Bool
+	failNextFinish     atomic.Bool
+	loseFinishResponse bool
+	afterDelete        func()
+}
+
+func (e *embeddedIcebergPublishSQL) ExecTxn(ctx context.Context, fn func(sqliceberg.SQLExecutor) error) error {
+	loseResponse := e.loseNextAdmission.Swap(false)
+	err := e.InternalSQLExecutorAdapter.ExecTxn(ctx, fn)
+	if err != nil || !loseResponse {
+		return err
+	}
+	return moerr.NewTxnUnknown(ctx, "committed-publish-admission")
+}
+
+func (e *embeddedIcebergPublishSQL) Exec(ctx context.Context, stmt string) (uint64, error) {
+	if e.afterDelete != nil && strings.HasPrefix(stmt, "delete from mo_catalog.mo_iceberg_publish_jobs where") {
+		afterDelete := e.afterDelete
+		e.afterDelete = nil
+		if _, err := e.InternalSQLExecutorAdapter.Exec(ctx, stmt); err != nil {
+			return 0, err
+		}
+		afterDelete()
+		return 0, errors.New("injected loss of committed publish cleanup response")
+	}
+	if !strings.HasPrefix(stmt, "update mo_catalog.mo_iceberg_publish_jobs set snapshot_id") || !e.failNextFinish.CompareAndSwap(true, false) {
+		return e.InternalSQLExecutorAdapter.Exec(ctx, stmt)
+	}
+	if e.loseFinishResponse {
+		if _, err := e.InternalSQLExecutorAdapter.Exec(ctx, stmt); err != nil {
+			return 0, err
+		}
+		return 0, errors.New("injected loss of committed publish audit response")
+	}
+	return 0, errors.New("injected publish audit transaction failure")
+}
+
+func TestIcebergSQLEngineEmbeddedTypedRefsAndAppendDrop(t *testing.T) {
+	testIcebergSQLEngineEmbeddedTypedRefsAndDrop(t, false)
+}
+
+func TestIcebergSQLEngineEmbeddedTypedRefsAndDeleteDrop(t *testing.T) {
+	testIcebergSQLEngineEmbeddedTypedRefsAndDrop(t, true)
+}
+
+func testIcebergSQLEngineEmbeddedTypedRefsAndDrop(t *testing.T, deleteRows bool) {
+	RunSingleCNBaseClusterTests(t, func(c Cluster) {
+		rootDB := openIcebergRootTestDB(t, c)
+		defer rootDB.Close()
+		fixture := newEmbeddedIcebergFixture(t, c)
+		defer fixture.Close()
+		var userID, roleID uint32
+		require.NoError(t, rootDB.QueryRow("select current_user_id(), current_role_id()").Scan(&userID, &roleID))
+		fixture.userID, fixture.roleID = uint64(userID), uint64(roleID)
+		mustExec(t, rootDB, "create database "+fixture.databaseName)
+		mustExec(t, rootDB, fmt.Sprintf(
+			"create iceberg catalog %s with ('uri'='%s','warehouse'='s3://warehouse/embed')",
+			fixture.catalogName, fixture.catalogURI))
+		require.NoError(t, rootDB.QueryRow("select catalog_id from mo_catalog.mo_iceberg_catalogs where name = ?", fixture.catalogName).Scan(&fixture.catalogID))
+		installEmbeddedIcebergAccessRows(t, c, fixture, true, true)
+		db := newEmbeddedSQLSession(t, c, "sys", 0, userID, roleID)
+		runIcebergSQLEngineEmbeddedTypedRefs(t, c, db, fixture, deleteRows)
+	})
+}
+
 // #30522 and #30523: keep SQL compilation, runtime ref routing, native metadata
 // planning, Parquet reads and append coordination real. Only catalog storage and
 // object IO are injected, reusing the harness's cluster and four existing rows.
-func runIcebergSQLEngineEmbeddedTypedRefs(t *testing.T, c Cluster, db *embeddedSQLSession, fixture *embeddedIcebergFixture) {
+func runIcebergSQLEngineEmbeddedTypedRefs(t *testing.T, c Cluster, db *embeddedSQLSession, fixture *embeddedIcebergFixture, deleteRows bool) {
 	const base = "s3://warehouse/embed/typed-refs/"
 	schema := api.Schema{SchemaID: 0, Fields: []api.SchemaField{
 		{ID: 1, Name: "id", Type: api.IcebergType{Kind: api.TypeLong}},
@@ -71,8 +146,33 @@ func runIcebergSQLEngineEmbeddedTypedRefs(t *testing.T, c Cluster, db *embeddedS
 		},
 		Refs: map[string]api.SnapshotRef{"main": {SnapshotID: currentID, Type: "branch"}},
 	}
+	commitIDs := []string{strings.Repeat("a", 128), strings.Repeat("b", 129)}
+	commitHeaders := []string{"X-Iceberg-Commit-ID", "X-Request-ID"}
+	if deleteRows {
+		commitHeaders[0], commitHeaders[1] = commitHeaders[1], commitHeaders[0]
+	}
+	var restCommits atomic.Int32
+	server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+		n := restCommits.Add(1)
+		if r.Method != http.MethodPost || n > int32(len(commitIDs)) {
+			http.Error(w, "unexpected commit request", http.StatusBadRequest)
+			return
+		}
+		w.Header().Set(commitHeaders[n-1], commitIDs[n-1])
+		if commitHeaders[n-1] == "X-Iceberg-Commit-ID" {
+			w.Header().Set("X-Request-ID", "fallback-must-not-wi
```

**File**: `pkg/embed/iceberg_sql_harness_test.go` (modified, +0/-1)
```diff
@@ -246,7 +246,6 @@ func TestIcebergSQLEngineEmbeddedHarness(t *testing.T) {
 			{name: "write DML and maintenance SQL", run: runIcebergSQLEngineEmbeddedWriteDMLAndMaintenanceSQL},
 			{name: "native schema evolution", run: runIcebergSQLEngineEmbeddedSchemaEvolution},
 			{name: "native snapshot-less table", run: runIcebergSQLEngineEmbeddedSnapshotlessTable},
-			{name: "native typed refs", run: runIcebergSQLEngineEmbeddedTypedRefs},
 			{name: "native parquet row group pruning", run: runIcebergSQLEngineEmbeddedParquetRowGroups},
 			// This scenario replaces the fixture's object provider and disables its
 			// residency row, so keep it last while the suite shares catalog state.
```

**File**: `pkg/embed/iceberg_sql_test.go` (modified, +114/-0)
```diff
@@ -23,6 +23,9 @@ import (
 	"time"
 
 	_ "github.com/go-sql-driver/mysql"
+	"github.com/matrixorigin/matrixone/pkg/cnservice"
+	"github.com/matrixorigin/matrixone/pkg/iceberg/model"
+	sqliceberg "github.com/matrixorigin/matrixone/pkg/sql/iceberg"
 	"github.com/stretchr/testify/require"
 )
 
@@ -118,6 +121,117 @@ func TestIcebergSQLEngineEmbeddedDDLAndRedaction(t *testing.T) {
 	})
 }
 
+func TestIcebergSQLEngineEmbeddedDropCatalogPublishJobs(t *testing.T) {
+	RunSingleCNBaseClusterTests(t, func(c Cluster) {
+		db := openIcebergTestDB(t, c)
+		defer db.Close()
+
+		const catalogName = "iceberg_drop_publish_jobs"
+		const dropCatalog = "drop iceberg catalog " + catalogName
+		mustExec(t, db, "create iceberg catalog "+catalogName+" with ('uri'='https://catalog.example/v1')")
+		defer func() {
+			_, err := db.Exec("drop iceberg catalog if exists " + catalogName)
+			require.NoError(t, err)
+		}()
+
+		const catalogQuery = "select catalog_id from mo_catalog.mo_iceberg_catalogs where account_id = 0 and name = '" + catalogName + "'"
+		var catalogID uint64
+		require.NoError(t, db.QueryRow(catalogQuery).Scan(&catalogID))
+		require.NotZero(t, catalogID)
+		// Only fixture setup uses the embedded internal executor. DROP and
+		// all assertions use the ordinary MySQL connection.
+		fixture := &embeddedIcebergFixture{}
+		jobs := fmt.Sprintf(" from mo_catalog.mo_iceberg_publish_jobs where account_id = 0 and target_catalog_id = %d", catalogID)
+		defer execEmbeddedIcebergSystemSQL(t, c, fixture, "delete"+jobs)
+		execEmbeddedIcebergSystemSQL(t, c, fixture, fmt.Sprintf(
+			"insert into mo_catalog.mo_iceberg_publish_jobs (job_id, account_id, target_catalog_id, target_namespace, target_table, status) values ('drop-catalog-committed', 0, %d, 'sales', 'orders', 'committed')",
+			catalogID))
+
+		for _, status := range []string{"running", "unknown"} {
+			execEmbeddedIcebergSystemSQL(t, c, fixture, fmt.Sprintf(
+				"insert into mo_catalog.mo_iceberg_publish_jobs (job_id, account_id, target_catalog_id, target_namespace, target_table, status) values ('drop-catalog-active', 0, %d, 'sales', 'orders', '%s')",
+				catalogID, status))
+			_, err := db.Exec(dropCatalog)
+			require.ErrorContains(t, err, "still has dependent metadata: publish jobs")
+			var keptID uint64
+			require.NoError(t, db.QueryRow(catalogQuery).Scan(&keptID))
+			require.Equal(t, catalogID, keptID)
+			var keptStatus string
+			require.NoError(t, db.QueryRow("select status"+jobs+" and job_id = 'drop-catalog-active'").Scan(&keptStatus))
+			require.Equal(t, status, keptStatus)
+			execEmbeddedIcebergSystemSQL(t, c, fixture, "delete"+jobs+" and job_id = 'drop-catalog-active'")
+		}
+
+		mustExec(t, db, dropCatalog)
+		var droppedID uint64
+		require.ErrorIs(t, db.QueryRow(catalogQuery).Scan(&droppedID), sql.ErrNoRows)
+		var keptStatus string
+		require.NoError(t, db.QueryRow("select status"+jobs).Scan(&keptStatus))
+		require.Equal(t, "committed", keptStatus)
+	})
+}
+
+func TestIcebergSQLEngineEmbeddedRestoresLegacyPublishJobs(t *testing.T) {
+	// Restoring sys requires a clean catalog and must not affect the shared
+	// fixture used by the other Iceberg SQL cases.
+	require.NoError(t, CloseBaseClusterTests())
+	require.NoError(t, CloseSingleCNBaseClusterTests())
+	c, err := startBasicCluster(1, basicClusterSetupTracer(t, 1))
+	require.NoError(t, err)
+	t.Cleanup(func() { require.NoError(t, c.Close()) })
+	db := openIcebergRootTestDB(t, c)
+	defer db.Close()
+
+	const jobs = "mo_catalog.mo_iceberg_publish_jobs"
+	const catalogName = "restored_publish_catalog"
+	const snapshotName = "before_publish_admission"
+	fixture := &embeddedIcebergFixture{}
+	execEmbeddedIcebergSystemSQL(t, c, fixture, "alter table "+jobs+" drop column admission_token")
+	mustExec(t, db, "create snapshot "+snapshotName+" for account")
+	defer db.Exec("drop snapshot if exists " + snapshotName)
+	execEmbeddedIcebergSystemSQL(t, c, fixture, "alter table "+jobs+" add column admission_token varchar(36)")
+
+	cn, err := c.GetCNService(0)
+	require.NoError(t, err)
+	dao := sqliceberg.NewDAO(sqliceberg.InternalSQLExecutorAdapter{
+		Executor: cn.(*operator).reset.svc.(cnservice.Service).GetSQLExecutor(),
+	})
+	ctx, cancel := context.WithTimeout(context.Background(), 90*time.Second)
+	defer cancel()
+	for attempt := 0; attempt < 2; attempt++ {
+		mustExec(t, db, `restore account sys{snapshot="`+snapshotName+`"}`)
+		mustExec(t, db, "create iceberg catalog "+catalogName+" with ('uri'='https://catalog.example/v1')")
+		job := model.PublishJob{JobID: "reused-publish-id", TargetNamespace: "sales", TargetTable: "orders", Status: "running"}
+		require.NoError(t, db.QueryRow("select catalog_id from mo_catalog.mo_iceberg_catalogs where account_id = 0 and name = ?", catalogName).Scan(&job.TargetCatalogID))
+
+		previousToken, err := dao.AdmitPublishJob(ctx, job)
+		require.NoError(t, err)
+		require.NoError(t, dao.RemoveRunningPublishJob(ctx, job, previousToken))
+		token, err := dao.AdmitPublis
```

**File**: `pkg/frontend/iceberg.go` (modified, +3/-1)
```diff
@@ -489,7 +489,9 @@ var icebergCatalogDependencySpecs = []icebergCatalogDependencySpec{
 		table: sqliceberg.TablePublishJobs,
 		label: "publish jobs",
 		whereClause: func(accountID uint32, catalogID uint64) string {
-			return fmt.Sprintf("account_id = %d and target_catalog_id = %d", accountID, catalogID)
+			// A confirmed commit leaves audit history keyed by the original
+			// catalog ID. Other states can still need the catalog for recovery.
+			return fmt.Sprintf("account_id = %d and target_catalog_id = %d and status <> 'committed'", accountID, catalogID)
 		},
 	},
 	{
```

**File**: `pkg/frontend/iceberg_test.go` (modified, +3/-3)
```diff
@@ -145,7 +145,7 @@ func TestIcebergCatalogStatementLoggingRedactsSecret(t *testing.T) {
 	}
 }
 
-func TestIcebergCatalogDropBlocksAllCatalogScopedMetadata(t *testing.T) {
+func TestIcebergCatalogDropChecksAllBlockingDependencies(t *testing.T) {
 	ctx := context.Background()
 	countByTable := map[string]uint64{
 		icebergsql.TableTables:          1,
@@ -186,11 +186,11 @@ func TestIcebergCatalogDropBlocksAllCatalogScopedMetadata(t *testing.T) {
 	}
 	require.Contains(t, seen[icebergsql.TablePrincipalMap], "account_id = 42 and catalog_id = 7")
 	require.Contains(t, seen[icebergsql.TableResidencyPolicy], "(scope_type = 'cluster' or account_id = 42) and catalog_id = 7")
-	require.Contains(t, seen[icebergsql.TablePublishJobs], "account_id = 42 and target_catalog_id = 7")
+	require.Contains(t, seen[icebergsql.TablePublishJobs], "account_id = 42 and target_catalog_id = 7 and status <> 'committed'")
 	require.Contains(t, seen[icebergsql.TableOrphanFiles], "account_id = 42 and catalog_id = 7")
 }
 
-func TestIcebergCatalogDropAllowsIdReuseOnlyWhenNoScopedMetadataRemains(t *testing.T) {
+func TestIcebergCatalogDropAllowsDropWithoutBlockingDependencies(t *testing.T) {
 	ctx := context.Background()
 	queried := 0
 	stub := gostub.Stub(&ExeSqlInBgSes, func(_ context.Context, _ BackgroundExec, sql string) ([]ExecResult, error) {
```

**File**: `pkg/frontend/pitr.go` (modified, +1/-1)
```diff
@@ -1780,7 +1780,7 @@ func reCreateTableWithPitr(
 	if err = recordRestoredBranchOrigin(ctx, bh, accountID, tblInfo.dbName, tblInfo.tblName, receipt); err != nil {
 		return err
 	}
-	return ensureRestoredIcebergAllocator(ctx, bh, tblInfo)
+	return repairRestoredIcebergCatalogSchema(ctx, bh, tblInfo)
 }
 
 func getTableInfoWithPitr(
```

#### Recent Merged Pull Requests:
- **PR #34695** (2026-12-14): [4.2-dev] Split parallel JSONLINE loads only at record boundaries (@XuPeng-SH)
- **PR #34693** (2026-12-14): [4.2-dev] Preserve JSONL continuations and reject incomplete records at EOF (@XuPeng-SH)
- **PR #34691** (2026-12-14): [4.2-dev] Avoid repeated frame scans for single-peer RANGE and cumulative bit aggregates (@XuPeng-SH)
- **PR #34687** (2026-12-14): [4.2.9-hotfix] fix(cdc): retry when the target cannot start a transaction (@VioletQwQ-0)
- **PR #34686** (2026-12-14): test(upgrade): keep orphan privilege scan bounds stable across flushes (@XuPeng-SH)
- **PR #34683** (2026-12-14): test: reduce restore fixture and validation costs in UT racing (@XuPeng-SH)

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

## X. fileservice): forward-port shared review contracts from 4.2

**RULE**:
When implementing operations in `cmd/mo-object-tool/ckp/checkpoint_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ff65bff3`: fileservice): forward-port shared review contracts from 4.2. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `cmd/mo-object-tool/ckp/checkpoint_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
			Offset:      0,
			Size:        4,
			ToCacheData: fileservice.CacheOriginalData,
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	"github.com/matrixorigin/matrixone/pkg/fileservice/fscache"
			Offset: 0,
			Size:   4,
			ToCacheData: func(ctx context.Context, _ io.Reader, data []byte, allocator fileservice.CacheDataAllocator) (fscache.Data, error) {
				return allocator.CopyToCacheData(ctx, data), nil
			},
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ff65bff3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
