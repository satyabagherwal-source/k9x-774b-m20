# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: matrixorigin-matrixone-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin-matrixone-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T11:24:24.206Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-matrixorigin-matrixone-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin-matrixone-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T11:24:24.206Z`  
> **Learning ID**: `LEARN-EVO-matrixorigin-matrixone-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin-matrixone-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source**: github ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Source Version**: `6f47e854`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T11:24:14.573Z  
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
> **Harvest Timestamp**: 2026-12-03T11:24:14.564Z  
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
- **Issue #33764** (2026-12-03): **Improve exact VARCHAR membership lookups for filtered IVF Top-K**
  *Symptoms*: ## What type of PR is this?  - [x] Improvement  ## Which issue(s) this PR fixes:  Refs #33720 (partial performance improvement; keep the issue open). Preserves the eligibility and ranking behavior from #33597 and #33610.  ## What this PR does / why we need it:  Ordinary filtered IVF Top-K can build an exact set of many VARCHAR primary keys before ranking. A sort, run merge, or binary search used to fetch and decode the complete key even when its first bytes already decide the comparison. This speeds up the existing set; it does **not** replace PRE with POST or change the set of qualifying rows.  For bytewise VARCHAR only, use the upper 32 bits of each existing 64-bit row address for a big-endian, zero-padded four-byte prefix when all chunk addresses fit in the lower 32 bits. Unequal prefixes determine byte order; equal prefixes still compare the full bytes, also distinguishing a short key from its zero extension. Sparse or oversized chunk directories retain the original representation. CHAR padding, native Unicode collation, and float row identity retain their original comparator. No additional per-key storage, new cache, on-disk format, or planner change.  ### Verification  - Same tests on baseline and candidate, full `pkg/common/docfilter`, candidate `-race` and `go vet`. Tests exercise mixed short chunks, duplicate keys, NUL and empty strings, non-ASCII raw bytes, long identical prefixes, CHAR padding, Unicode-equivalent probes, and existing signed-zero/NaN identity tests.

- **Issue #33763** (2026-12-03): **[CI policy probe] temporary verification — do not merge**
  *Symptoms*: ## Which issue(s) this PR fixes:  No issue; temporary CI policy verification.  ## What this PR does / why we need it:  Exercise Mergify-triggered workflow startup. This draft is intentionally invalid and must not be merged. 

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

### Incident Patch 1: `36b63db6` (2026-12-03)
**Commit Message**: ci: bound SCA package builds and reduce PR cache pressure (#33690)

## What type of PR is this?

- [ ] API-change
- [ ] BUG
- [x] Improvement
- [ ] Documentation
- [ ] Feature
- [x] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Related to #31428

## What this PR does / why we need it:

The ARM64 SCA runner for the previous revision of this PR was OOMKilled
during Static Code Analysis. The job already sets a 5 GiB Go memory
target and runs one golangci-lint worker. Go package loading and
compilation start child processes with a separate package concurrency
setting. [Failed 4-core, 8 GiB SCA
run](https://github.com/matrixorigin/matrixone/actions/runs/46927926831/job/143628266719)

Bounded GitHub Actions SCA uses `GOFLAGS=-p=2` for package discovery and
both analyzers. The golangci-lint analysis worker count is configured
separately and is currently one. Molint and its Go children use a
per-process `GOMEMLIMIT=2GiB`. The standalone analysis-cache producer
uses one Go package build on the 8 GiB runner.

Move the COS LOAD regression coverage to its owning packages. The
fileservice test exercises the real S3FS and COS streaming response, and
the SQL scan test chec

**File**: `.github/ci/static-analysis.test.cjs` (modified, +16/-5)
```diff
@@ -176,8 +176,10 @@ test('real Make consumer shares selection, keeps full override, and propagates a
   const realGo = execFileSync('which', ['go'], { encoding: 'utf8' }).trim();
   const tools = {
     go: '#!/bin/sh\nexec "$REAL_GO" "$@"\n',
-    'golangci-lint': '#!/bin/sh\nprintf "lint %s\\n" "$*" >> "$COMMAND_LOG"\nexit "${FAIL_LINT:-0}"\n',
-    molint: '#!/bin/sh\nprintf "molint %s\\n" "$*" >> "$COMMAND_LOG"\nexit "${FAIL_MOLINT:-0}"\n',
+    'golangci-lint': '#!/bin/sh\nprintf "lint %s %s\\n" "$GOFLAGS" "$*" >> "$COMMAND_LOG"\n' +
+      '[ -z "$EXPECT_LINT_GOMEMLIMIT" ] || [ "$GOMEMLIMIT" = "$EXPECT_LINT_GOMEMLIMIT" ] || exit 90\nexit "${FAIL_LINT:-0}"\n',
+    molint: '#!/bin/sh\nprintf "molint %s %s\\n" "$GOFLAGS" "$*" >> "$COMMAND_LOG"\n' +
+      '[ -z "$EXPECT_MOLINT_GOMEMLIMIT" ] || [ "$GOMEMLIMIT" = "$EXPECT_MOLINT_GOMEMLIMIT" ] || exit 90\nexit "${FAIL_MOLINT:-0}"\n',
   };
   for (const [name, contents] of Object.entries(tools)) fs.writeFileSync(path.join(bin, name), contents, { mode: 0o755 });
   const env = { ...process.env, PATH: `${bin}:${process.env.PATH}`, REAL_GO: realGo, COMMAND_LOG: log,
@@ -189,13 +191,21 @@ test('real Make consumer shares selection, keeps full override, and propagates a
       { cwd: repo, env: { ...env, ...extra }, encoding: 'utf8', timeout: 60000 });
     return { result, commands: fs.readFileSync(log, 'utf8').trim().split('\n').filter(Boolean) };
   }
-  const first = run();
+  const goenv = path.join(dir, 'go.env');
+  const savedFlags = '-trimpath -gcflags=all=-l';
+  fs.writeFileSync(goenv, `GOFLAGS=${savedFlags}\n`);
+  const first = run({ GOENV: goenv, GOMEMLIMIT: '5GiB', EXPECT_MOLINT_GOMEMLIMIT: '2GiB', EXPECT_LINT_GOMEMLIMIT: '5GiB' });
   assert.equal(first.result.status, 0, first.result.stderr + first.result.stdout);
   assert.equal(first.commands.length, 2);
-  assert.ok(first.commands[0].startsWith('molint check -mod=readonly '));
+  const ciFlags = `-gcflags=github.com/matrixorigin/matrixone/...=-dwarf=false ${savedFlags}`;
+  assert.ok(first.commands[0].startsWith(`molint ${ciFlags} -p=2 check -mod=readonly `));
+  assert.ok(first.commands[1].startsWith(`lint ${ciFlags} -p=2 run `));
   assert.match(first.result.stderr, /SCA selection: 3\/8 packages/);
   for (const command of first.commands) assert.ok(command.endsWith('./pkg/a ./pkg/b ./pkg/c'), command);
   assert.ok(first.commands[1].includes('--concurrency 1'));
+  const warmer = run({ GOENV: goenv }, ['static-check-golangci']);
+  assert.equal(warmer.result.status, 0, warmer.result.stderr + warmer.result.stdout);
+  assert.deepEqual(warmer.commands, [`lint ${ciFlags} -p=1 run -v --concurrency 1 -c .golangci.yml ./...`]);
   const ignored = path.join(repo, 'pkg/h/ignored.go');
   fs.writeFileSync(ignored, 'package h\nvar GeneratedInput = 1\n');
   const generated = run();
@@ -230,9 +240,10 @@ test('real Make consumer shares selection, keeps full override, and propagates a
   const missingNodeLintFailure = run({ PATH: noNode, FAIL_LINT: '9' });
   assert.notEqual(missingNodeLintFailure.result.status, 0);
   assert.equal(missingNodeLintFailure.commands.length, 2);
-  const local = run({ PATH: noNode, GITHUB_ACTIONS: 'false' });
+  const local = run({ PATH: noNode, GITHUB_ACTIONS: 'false', GOENV: goenv });
   assert.equal(local.result.status, 0, local.result.stderr);
   assert.match(local.result.stderr, /full graph \(local invocation\)/);
+  assert.ok(local.commands[0].startsWith(`molint ${savedFlags} -p=1 check `));
   assert.ok(local.commands.every(command => command.endsWith('./...')));
   const localEnv = { GITHUB_ACTIONS: 'false' };
   const changed = run(localEnv, ['static-check-changed', `STATIC_CHECK_BASE=${base}`]);
```

**File**: `.github/workflows/iceberg-connector.yml` (modified, +2/-3)
```diff
@@ -40,9 +40,8 @@ jobs:
       - uses: actions/setup-go@v5
         with:
           go-version-file: go.mod
-          cache-dependency-path: |
-            go.sum
-            pkg/iceberg/adapter/iceberggo/go.sum
+          # PR-scoped module copies compete with the trusted SCA cache.
+          cache: false
 
       - name: Verify nested adapter module is in sync
         working-directory: pkg/iceberg/adapter/iceberggo
```

**File**: `Makefile` (modified, +19/-4)
```diff
@@ -1593,9 +1593,22 @@ generate-frontend-mocks: cgo
 .PHONY: static-check static-check-analysis static-check-golangci
 GOLANGCI_LINT_CONCURRENCY ?=
 GOLANGCI_LINT_CONCURRENCY_FLAG := $(if $(strip $(GOLANGCI_LINT_CONCURRENCY)),--concurrency $(strip $(GOLANGCI_LINT_CONCURRENCY)))
+STATIC_CHECK_ENV = $(CGO_OPTS)
+STATIC_CHECK_GO_CONCURRENCY := $(strip $(GOLANGCI_LINT_CONCURRENCY))
+ifneq ($(filter-out 0,$(strip $(GOLANGCI_LINT_CONCURRENCY))),)
+ifeq ($(GITHUB_ACTIONS),true)
+# Bound package builds independently of golangci-lint analysis workers.
+STATIC_CHECK_GO_CONCURRENCY := 2
+# molint and its compiler children inherit this per-process soft target.
+STATIC_CHECK_MOLINT_ENV := GOMEMLIMIT=2GiB
+# The analyzers read Go export data. CI can omit DWARF from MatrixOne archives.
+STATIC_CHECK_CI_GCFLAGS := -gcflags=github.com/matrixorigin/matrixone/...=-dwarf=false
+endif
+STATIC_CHECK_ENV += GOFLAGS="$(strip $(STATIC_CHECK_CI_GCFLAGS) $$(go env GOFLAGS) -p=$(STATIC_CHECK_GO_CONCURRENCY))"
+endif
 STATIC_CHECK_PACKAGES ?= ./...
-STATIC_CHECK_MOLINT = $(CGO_OPTS) molint check $(GO_MODULE_MODE) $(STATIC_CHECK_PACKAGES)
-STATIC_CHECK_GOLANGCI = $(CGO_OPTS) golangci-lint run -v $(GOLANGCI_LINT_CONCURRENCY_FLAG) -c .golangci.yml $(STATIC_CHECK_PACKAGES)
+STATIC_CHECK_MOLINT = $(STATIC_CHECK_MOLINT_ENV) $(STATIC_CHECK_ENV) molint check $(GO_MODULE_MODE) $(STATIC_CHECK_PACKAGES)
+STATIC_CHECK_GOLANGCI = $(STATIC_CHECK_ENV) golangci-lint run -v $(GOLANGCI_LINT_CONCURRENCY_FLAG) -c .golangci.yml $(STATIC_CHECK_PACKAGES)
 static-check: override STATIC_CHECK_PACKAGES = ./...
 static-check: config err-check
 	$(STATIC_CHECK_MOLINT)
@@ -1609,7 +1622,7 @@ static-check: config err-check
 static-check-analysis: err-check
 	@set -e; packages='./...'; \
 	if [ "$${GITHUB_ACTIONS:-}" = true ] && command -v node >/dev/null 2>&1; then \
-		packages=$$($(CGO_OPTS) node .github/ci/static-analysis.cjs); \
+		packages=$$($(STATIC_CHECK_ENV) node .github/ci/static-analysis.cjs); \
 	else \
 		if [ "$${GITHUB_ACTIONS:-}" = true ]; then \
 			echo "SCA selection: full graph (Node unavailable on PATH in CI)" >&2; \
@@ -1631,13 +1644,15 @@ static-check-selected:
 STATIC_CHECK_BASE ?= $(shell git rev-parse --verify -q upstream/main >/dev/null && echo upstream/main || echo origin/main)
 .PHONY: static-check-changed
 static-check-changed: err-check
-	@set -e; packages=$$(SCA_LOCAL_BASE='$(STATIC_CHECK_BASE)' $(CGO_OPTS) node .github/ci/static-analysis.cjs); \
+	@set -e; packages=$$(SCA_LOCAL_BASE='$(STATIC_CHECK_BASE)' $(STATIC_CHECK_ENV) node .github/ci/static-analysis.cjs); \
 	$(MAKE) --no-print-directory static-check-selected STATIC_CHECK_PACKAGES="$$packages"
 
 # Trusted cache producers only need to populate golangci-lint's analysis
 # cache. This is not a reduced validation gate; PR and local SCA continue to
 # use static-check-analysis or static-check above.
 static-check-golangci: override STATIC_CHECK_PACKAGES = ./...
+# The standalone cache producer builds the whole graph from an empty Go cache.
+static-check-golangci: STATIC_CHECK_GO_CONCURRENCY = $(strip $(GOLANGCI_LINT_CONCURRENCY))
 static-check-golangci:
 	$(STATIC_CHECK_GOLANGCI)
 
```

**File**: `pkg/fileservice/qcloud_load_close_test.go` (removed, +0/-159)
```diff
@@ -1,159 +0,0 @@
-// Copyright 2026 Matrix Origin
-//
-// Licensed under the Apache License, Version 2.0 (the "License");
-// you may not use this file except in compliance with the License.
-// You may obtain a copy of the License at
-//
-//     http://www.apache.org/licenses/LICENSE-2.0
-//
-// Unless required by applicable law or agreed to in writing, software
-// distributed under the License is distributed on an "AS IS" BASIS,
-// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
-// See the License for the specific language governing permissions and
-// limitations under the License.
-
-package fileservice_test
-
-import (
-	"context"
-	"encoding/csv"
-	"fmt"
-	"io"
-	"net/http"
-	"strconv"
-	"strings"
-	"sync/atomic"
-	"testing"
-
-	"github.com/matrixorigin/matrixone/pkg/fileservice"
-	"github.com/matrixorigin/matrixone/pkg/sql/colexec/external"
-	"github.com/matrixorigin/matrixone/pkg/sql/parsers/tree"
-	"github.com/stretchr/testify/require"
-)
-
-type cosProbeTransport func(*http.Request) (*http.Response, error)
-
-func (f cosProbeTransport) RoundTrip(req *http.Request) (*http.Response, error) { return f(req) }
-
-type cosProbeBody struct {
-	io.Reader
-	reads, bytes int
-	size         int
-	closed       atomic.Bool // S3FS also retains a finalizer as a cleanup fallback.
-}
-
-func (b *cosProbeBody) Read(p []byte) (int, error) {
-	b.reads++
-	n, err := b.Reader.Read(p)
-	b.bytes += n
-	return n, err
-}
-
-func (b *cosProbeBody) Close() error { b.closed.Store(true); return nil }
-
-type cosProbeFS struct {
-	*fileservice.S3FS
-	t      *testing.T
-	bodies *[]*cosProbeBody
-}
-
-func (fs *cosProbeFS) Read(ctx context.Context, vec *fileservice.IOVector) error {
-	for _, body := range *fs.bodies {
-		require.True(fs.t, body.closed.Load(), "previous probe must close before the next opens")
-	}
-	if err := fs.S3FS.Read(ctx, vec); err != nil {
-		return err
-	}
-	require.Len(fs.t, vec.Entries, 1)
-	ptr := vec.Entries[0].ReadCloserForRead
-	*ptr = &cosProbeCloser{ReadCloser: *ptr, body: (*fs.bodies)[len(*fs.bodies)-1], t: fs.t}
-	return nil
-}
-
-type cosProbeCloser struct {
-	io.ReadCloser
-	body *cosProbeBody
-	t    *testing.T
-}
-
-func (r *cosProbeCloser) Close() error {
-	reads, consumed := r.body.reads, r.body.bytes
-	// The fixture must actually leave a tail; otherwise a draining Close passes.
-	require.Less(r.t, consumed, r.body.size)
-	err := r.ReadCloser.Close()
-	require.Equal(r.t, reads, r.body.reads, "probe Close must not read the COS response")
-	require.Equal(r.t, consumed, r.body.bytes, "probe Close must not download the tail")
-	require.True(r.t, r.body.closed.Load())
-	return err
-}
-
-func TestReadFileOffsetCOSCloseDoesNotReadTail(t *testing.T) {
-	for _, strict := range []bool{false, true} {
-		for _, term := range []string{"\n", "||"} {
-			t.Run(fmt.Sprintf("strict=%v/term=%q", strict, term), func(t *testing.T) {
-				// Leave more than the parser's 320 KiB read-ahead after every guess.
-				// Unique IDs make independent partition parsing detect lost/repeated rows.
-				const rows = 12288
-				payload := strings.Repeat("x", 120)
-				var content strings.Builder
-				for i := 0; i < rows; i++ {
-					fmt.Fprintf(&content, "%06d,%s%s", i, payload, term)
-				}
-				data := content.String()
-				var bodies []*cosProbeBody
-				fs := fileservice.NewQCloudFileServiceWithTransportForTest(cosProbeTransport(func(req *http.Request) (*http.Response, error) {
-					rang := strings.TrimPrefix(req.Header.Get("Range"), "bytes=")
-					start, end, ok := strings.Cut(rang, "-")
-					require.True(t, ok)
-					require.Empty(t, end, "probe retains its unbounded range semantics")
-					offset, err := strconv.Atoi(start)
-					require.NoError(t, err)
-					body := &cosProbeBody{Reader: strings.NewReader(data[offset:]), size: len(data) - offset}
-					bodies = append(bodies, body)
-					t.Cleanup(func() { _ = body.Close() })
-					return &http.Response{StatusCode: http.StatusPartialContent,
-						Header:        http.Header{"Content-Length": {strconv.Itoa(body.size)}},
-						ContentLength: int64(body.size), Body: body, Request: req}, nil
-				}))
-				ctx := fileservice.WithSQLFileAccess(t.Context(), "sys", "moadmin")
-				t.Cleanup(func() { fs.Close(ctx) })
-				param := &tree.ExternParam{
-					ExParamConst: tree.ExParamConst{Filepath: "etl:/probe.csv", Format: tree.CSV, ScanType: tree.INFILE,
-						CompressType: tree.NOCOMPRESS, Tail: &tree.TailParameter{Lines: tree.NewLines("", term)}},
-					ExParam: tree.ExParam{Ctx: ctx, FileService: &cosProbeFS{S3FS: fs, t: t, bodies: &bodies}, Strict: strict},
-				}
-				offsets, err := external.ReadFileOffset(param, 4, int64(len(data)), nil)
-				require.NoError(t, err)
-				rowSize := int64(6 + 1 + len(payload) + len(term))
-				var want []int64
-				start := int64(0)
-				for i := 0; i < 3; i++ {
-					next := start + int64(len(data))/4
-					if strict {
-						next += rowSize // strict probing reads the row starting at guess.
-					}
```

**File**: `pkg/fileservice/qcloud_sdk_close_test.go` (modified, +51/-12)
```diff
@@ -24,6 +24,7 @@ import (
 	"net/url"
 	"strconv"
 	"strings"
+	"sync/atomic"
 	"testing"
 	"testing/iotest"
 	"time"
@@ -32,22 +33,14 @@ import (
 	cos "github.com/tencentyun/cos-go-sdk-v5"
 )
 
-// NewQCloudSDKWithTransportForTest is test-only so an external test package can
-// exercise a real LOAD consumer without a fileservice -> external import cycle.
-func NewQCloudSDKWithTransportForTest(transport http.RoundTripper) *QCloudSDK {
+func newQCloudSDKWithTransport(transport http.RoundTripper) *QCloudSDK {
 	client := cos.NewClient(&cos.BaseURL{BucketURL: &url.URL{Scheme: "https", Host: "cos.invalid"}},
 		&http.Client{Transport: transport})
 	client.Conf.EnableCRC = false
 	client.Conf.RetryOpt.Count = 0
 	return &QCloudSDK{name: "cos-close-test", client: client}
 }
 
-// NewQCloudFileServiceWithTransportForTest supplies the real cache-free S3FS
-// stream wrappers as well as the COS adapter to the external consumer test.
-func NewQCloudFileServiceWithTransportForTest(transport http.RoundTripper) *S3FS {
-	return &S3FS{name: "etl", storage: NewQCloudSDKWithTransportForTest(transport), ioMerger: NewIOMerger()}
-}
-
 type qcloudCloseBody struct {
 	io.Reader
 	reads, bytes, closes int
@@ -122,7 +115,7 @@ func TestQCloudSDKCloseDoesNotReadResponse(t *testing.T) {
 			}
 			body := newQCloudCloseBody(t, strings.NewReader(payload))
 			body.closeErr = tc.closeErr
-			sdk := NewQCloudSDKWithTransportForTest(roundTripperFunc(func(req *http.Request) (*http.Response, error) {
+			sdk := newQCloudSDKWithTransport(roundTripperFunc(func(req *http.Request) (*http.Response, error) {
 				require.Equal(t, wantRange, req.Header.Get("Range"))
 				if tc.identity == "etag" {
 					require.Equal(t, `"etag"`, req.Header.Get("If-Match"))
@@ -190,7 +183,7 @@ func TestQCloudSDKReadErrorClose(t *testing.T) {
 				source = qcloudCloseContextReader{ctx: ctx, Reader: strings.NewReader("unread tail")}
 			}
 			body := newQCloudCloseBody(t, source)
-			sdk := NewQCloudSDKWithTransportForTest(roundTripperFunc(func(req *http.Request) (*http.Response, error) {
+			sdk := newQCloudSDKWithTransport(roundTripperFunc(func(req *http.Request) (*http.Response, error) {
 				return qcloudCloseResponse(req, body, 16), nil
 			}))
 			reader, err := sdk.Read(ctx, "object", nil, nil)
@@ -244,7 +237,7 @@ func TestQCloudSDKRetryCloseDoesNotReadResponse(t *testing.T) {
 			first := newQCloudCloseBody(t, io.MultiReader(strings.NewReader("bc"), &qcloudCloseRetryError{}, strings.NewReader("defgh")))
 			second := newQCloudCloseBody(t, strings.NewReader("defgh"))
 			var ranges []string
-			sdk := NewQCloudSDKWithTransportForTest(roundTripperFunc(func(req *http.Request) (*http.Response, error) {
+			sdk := newQCloudSDKWithTransport(roundTripperFunc(func(req *http.Request) (*http.Response, error) {
 				ranges = append(ranges, req.Header.Get("Range"))
 				if len(ranges) == 1 {
 					return qcloudCloseResponse(req, first, 7), nil
@@ -292,6 +285,52 @@ func TestQCloudSDKRetryCloseDoesNotReadResponse(t *testing.T) {
 	}
 }
 
+func TestS3FSReadCOSStreamCloseDoesNotDrain(t *testing.T) {
+	const content = "row,value\nremaining data\n"
+	const offset = 3
+	body := &qcloudCloseBody{Reader: strings.NewReader(content[offset:])}
+	var closed atomic.Bool // S3FS may also close the response in a finalizer.
+	gets := 0
+	sdk := newQCloudSDKWithTransport(roundTripperFunc(func(req *http.Request) (*http.Response, error) {
+		gets++
+		require.Equal(t, "bytes=3-", req.Header.Get("Range"))
+		responseBody := &readCloser{
+			r: body,
+			closeFunc: func() error {
+				closed.Store(true)
+				return nil
+			},
+		}
+		return qcloudCloseResponse(req, responseBody, len(content)-offset), nil
+	}))
+	ctx := t.Context()
+	fs := &S3FS{name: "etl", storage: sdk, ioMerger: NewIOMerger()}
+	t.Cleanup(func() { fs.Close(ctx) })
+	var stream io.ReadCloser
+	defer func() {
+		if stream != nil && !closed.Load() {
+			_ = stream.Close()
+		}
+	}()
+	require.NoError(t, fs.Read(ctx, &IOVector{
+		FilePath: "etl:/probe.csv", Policy: SkipAllCache,
+		Entries: []IOEntry{{Offset: offset, Size: -1, ReadCloserForRead: &stream}},
+	}))
+	require.NotNil(t, stream)
+	got := make([]byte, 2)
+	_, err := io.ReadFull(stream, got)
+	require.NoError(t, err)
+	require.Equal(t, content[offset:offset+len(got)], string(got))
+	require.Equal(t, len(got), body.bytes, "the probe must leave an unread tail")
+	require.False(t, closed.Load())
+	reads := body.reads
+	require.NoError(t, stream.Close())
+	require.True(t, closed.Load())
+	require.Equal(t, 1, gets)
+	require.Equal(t, reads, body.reads, "close must not read the COS response")
+	require.Equal(t, len(got), body.bytes)
+}
+
 func TestQCloudSDKCloseReleasesUnfinishedHTTPResponse(t *testing.T) {
 	const prefix = "prefix"
 	prefixSent, requestEnded, releaseTail := make(chan struct{}), make(chan struct{}), make(chan struct{})
```

**File**: `pkg/iceberg/adapter/iceberggo/go.sum` (modified, +0/-88)
```diff
@@ -62,8 +62,6 @@ github.com/Joker/hpp v1.0.0/go.mod h1:8x5n+M1Hp5hC0g8okX3sR3vFQwynaX/UgSOM9MeBKz
 github.com/Joker/jade v1.0.1-0.20190614124447-d475f43051e7/go.mod h1:6E6s8o2AE4KhCrqr6GRJjdC/gNfTdxkIXvuGZZda2VM=
 github.com/KimMachineGun/automemlimit v0.6.0 h1:p/BXkH+K40Hax+PuWWPQ478hPjsp9h1CPDhLlA3Z37E=
 github.com/KimMachineGun/automemlimit v0.6.0/go.mod h1:T7xYht7B8r6AG/AqFcUdc7fzd2bIdBKmepfP2S1svPY=
-github.com/Masterminds/semver/v3 v3.4.0 h1:Zog+i5UMtVoCU8oKka5P7i9q9HgrJeGzI9SA1Xbatp0=
-github.com/Masterminds/semver/v3 v3.4.0/go.mod h1:4V+yj/TJE1HU9XfppCwVMZq3I84lprf4nC11bSS5beM=
 github.com/QcloudApi/qcloud_sign_golang v0.0.0-20141224014652-e4130a326409/go.mod h1:1pk82RBxDY/JZnPQrtqHlUFfCctgdorsd9M06fMynOM=
 github.com/RoaringBitmap/roaring/v2 v2.16.0 h1:Kys1UNf49d5W8Tq3bpuAhIr/Z8/yPB+59CO8A6c/BbE=
 github.com/RoaringBitmap/roaring/v2 v2.16.0/go.mod h1:eq4wdNXxtJIS/oikeCzdX1rBzek7ANzbth041hrU8Q4=
@@ -89,8 +87,6 @@ github.com/aliyun/credentials-go v1.3.10 h1:45Xxrae/evfzQL9V10zL3xX31eqgLWEaIdCo
 github.com/aliyun/credentials-go v1.3.10/go.mod h1:Jm6d+xIgwJVLVWT561vy67ZRP4lPTQxMbEYRuT2Ti1U=
 github.com/andybalholm/brotli v1.2.2 h1:HzTuoo2ErYQqf5qvcJInB8uvqSVxRttzkFexPWtnceM=
 github.com/andybalholm/brotli v1.2.2/go.mod h1:rzTDkvFWvIrjDXZHkuS16NPggd91W3kUSvPlQ1pLaKY=
-github.com/apache/arrow-go/v18 v18.7.0 h1:Vw/i+cJyebUofT7JlqFpe65LrmwxULn166jjwStM4HY=
-github.com/apache/arrow-go/v18 v18.7.0/go.mod h1:PM6IigLJkdMwIpeHXnymo+xZ52f42a9EYiLtRel4p/A=
 github.com/apache/iceberg-go v0.5.0 h1:wQj4CK5YiXZcB+tj19gWG+Jf1I6MiORQ/StSL/E5gGQ=
 github.com/apache/iceberg-go v0.5.0/go.mod h1:F/rdP1yZmnO4mQ0Qew2HTGdc+ZV57cRfxbbq/uJm1eM=
 github.com/armon/consul-api v0.0.0-20180202201655-eb2c6b5be1b6/go.mod h1:grANhF5doyWs3UAsr3K4I6qtAmlQcZDesFNEHPZAzj8=
@@ -148,10 +144,6 @@ github.com/beorn7/perks v1.0.1 h1:VlbKKnNfV8bJzeqoa4cOKqO6bYr3WgKZxO8Z16+hsOM=
 github.com/beorn7/perks v1.0.1/go.mod h1:G2ZrVWU2WbWT9wwq4/hrbKbnv/1ERSJQ0ibhJ6rlkpw=
 github.com/bits-and-blooms/bitset v1.24.2 h1:M7/NzVbsytmtfHbumG+K2bremQPMJuqv1JD3vOaFxp0=
 github.com/bits-and-blooms/bitset v1.24.2/go.mod h1:7hO7Gc7Pp1vODcmWvKMRA9BNmbv6a/7QIWpPxHddWR8=
-github.com/blevesearch/mmap-go v1.2.0 h1:l33nNKPFcBjJUMwem6sAYJPUzhUCABoK9FxZDGiFNBI=
-github.com/blevesearch/mmap-go v1.2.0/go.mod h1:Vd6+20GBhEdwJnU1Xohgt88XCD/CTWcqbCNxkZpyBo0=
-github.com/blevesearch/vellum v1.2.0 h1:xkDiOEsHc2t3Cp0NsNZZ36pvc130sCzcGKOPMzXe+e0=
-github.com/blevesearch/vellum v1.2.0/go.mod h1:uEcfBJz7mAOf0Kvq6qoEKQQkLODBF46SINYNkZNae4k=
 github.com/bytedance/gopkg v0.1.3 h1:TPBSwH8RsouGCBcMBktLt1AymVo2TVsBVCY4b6TnZ/M=
 github.com/bytedance/gopkg v0.1.3/go.mod h1:576VvJ+eJgyCzdjS+c4+77QF3p7ubbtiKARP3TxducM=
 github.com/bytedance/sonic v1.15.5 h1:gKWTBfYCIQpQHZ7LpwGf9Gj3N88ZN0G/GaB3EQhiGXE=
@@ -169,8 +161,6 @@ github.com/circonus-labs/circonusllhist v0.1.3/go.mod h1:kMXHVDlOchFAehlya5ePtbp
 github.com/clbanning/mxj v1.8.4 h1:HuhwZtbyvyOw+3Z1AowPkU87JkJUSv751ELWaiTpj8I=
 github.com/clbanning/mxj v1.8.4/go.mod h1:BVjHeAH+rl9rs6f+QIpeRl0tfu10SXn1pUSa5PVGJng=
 github.com/client9/misspell v0.3.4/go.mod h1:qj6jICC3Q7zFZvVWo7KLAzC3yx5G7kyvSDkc90ppPyw=
-github.com/clipperhouse/uax29/v2 v2.7.0 h1:+gs4oBZ2gPfVrKPthwbMzWZDaAFPGYK72F0NJv2v7Vk=
-github.com/clipperhouse/uax29/v2 v2.7.0/go.mod h1:EFJ2TJMRUaplDxHKj1qAEhCtQPW2tJSwu5BF98AuoVM=
 github.com/cloudwego/base64x v0.1.6 h1:t11wG9AECkCDk5fMSoxmufanudBtJ+/HemLstXDLI2M=
 github.com/cloudwego/base64x v0.1.6/go.mod h1:OFcloc187FXDaYHvrNIjxSe8ncn0OOM8gEHfghB2IPU=
 github.com/cncf/udpa/go v0.0.0-20191209042840-269d4d468f6f/go.mod h1:M8M6+tZqaGXZJjfX53e64911xZQV5JYwmTeXPW+k8Sc=
@@ -206,8 +196,6 @@ github.com/coreos/go-etcd v2.0.0+incompatible/go.mod h1:Jez6KQU2B/sWsbdaef3ED8Nz
 github.com/coreos/go-semver v0.2.0/go.mod h1:nnelYz7RCh+5ahJtPPxZlU+153eP4D4r3EedlOD2RNk=
 github.com/coreos/go-systemd/v22 v22.7.0 h1:LAEzFkke61DFROc7zNLX/WA2i5J8gYqe0rSj9KI28KA=
 github.com/coreos/go-systemd/v22 v22.7.0/go.mod h1:xNUYtjHu2EDXbsxz1i41wouACIwT7Ybq9o0BQhMwD0w=
-github.com/cpegeric/pdftotext-go v0.0.0-20241112123704-49cb86a3790e h1:tQSCiEjYPRU+AuuVR+zd+xYVOsEqX1clPhmIAM6FCHU=
-github.com/cpegeric/pdftotext-go v0.0.0-20241112123704-49cb86a3790e/go.mod h1:zt7uTOYu0EEeKatGaTi9JiP0I9ePHpDvjAwpfPXh/N0=
 github.com/cpegeric/usearch/golang v0.0.0-20261026183644-b1f5768c8466 h1:5iYxnHNPn2mzsUZIJ6jAGJtvurVbvPQ26gNDxc4gYbE=
 github.com/cpegeric/usearch/golang v0.0.0-20261026183644-b1f5768c8466/go.mod h1:Yiy8rpzXHNHsn6DdcHk5cJyNRUBcQIsUjcugeiFuM6I=
 github.com/cpuguy83/go-md2man v1.0.10/go.mod h1:SmD6nW6nTyfqj6ABTjUi3V3JVMnlJmwcJI5acqYI6dE=
@@ -216,29 +204,17 @@ github.com/davecgh/go-spew v1.1.0/go.mod h1:J7Y8YcW2NihsgmVo/mv3lAwl/skON4iLHjSs
 github.com/davecgh/go-spew v1.1.1/go.mod h1:J7Y8YcW2NihsgmVo/mv3lAwl/skON4iLHjSsI+c5H38=
 github.com/davecgh/go-spew v1.1.2-0.20180830191138-d8f796af33cc h1:U9qPSI2PIWSS1VwoXQT9A3Wy9MM3WgvqSxFWenqJduM=
 github.com/davecgh/go-spew v1.1.2-0.20180830191138-d8f796af33cc/go.mod h1:J7Y8YcW2NihsgmVo/mv3lAwl/skON4iLHjSsI+c5H38=
-github.com/
```

**File**: `pkg/sql/colexec/external/line_terminator_boundary_test.go` (modified, +81/-0)
```diff
@@ -17,6 +17,7 @@ package external
 import (
 	"bytes"
 	"context"
+	"encoding/csv"
 	"errors"
 	"fmt"
 	"io"
@@ -185,6 +186,86 @@ func TestReadFileOffsetNonStrictLineTerminators(t *testing.T) {
 	}
 }
 
+func TestReadFileOffsetClosesPartialCSVProbes(t *testing.T) {
+	for _, strict := range []bool{false, true} {
+		for _, term := range []string{"\n", "||"} {
+			t.Run(fmt.Sprintf("strict=%v/term=%q", strict, term), func(t *testing.T) {
+				// Leave an unread tail beyond the parser's read-ahead in each probe.
+				const rows, readers = 12288, 4
+				payload := strings.Repeat("x", 120)
+				var content strings.Builder
+				for i := range rows {
+					fmt.Fprintf(&content, "%06d,%s%s", i, payload, term)
+				}
+				data := content.String()
+				starts := make([]int64, 0, readers-1)
+				closed := 0
+				fs := boundaryTestFS{read: func(_ context.Context, v *fileservice.IOVector) error {
+					require.Equal(t, len(starts), closed, "close the previous probe before opening another")
+					require.Len(t, v.Entries, 1)
+					entry := v.Entries[0]
+					require.Equal(t, int64(-1), entry.Size)
+					require.True(t, v.Policy&fileservice.SkipAllCache == fileservice.SkipAllCache, "probe skips all caches")
+					require.NotNil(t, entry.ReadCloserForRead)
+					require.GreaterOrEqual(t, entry.Offset, int64(0))
+					require.Less(t, entry.Offset, int64(len(data)))
+					starts = append(starts, entry.Offset)
+					input := strings.NewReader(data[entry.Offset:])
+					*entry.ReadCloserForRead = boundaryTestReader{
+						Reader: input,
+						close: func() {
+							require.Positive(t, input.Len(), "a split probe must leave some data unread")
+							closed++
+						},
+					}
+					return nil
+				}}
+				ctx := fileservice.WithSQLFileAccess(t.Context(), "sys", "moadmin")
+				param := &tree.ExternParam{
+					ExParamConst: tree.ExParamConst{Filepath: "etl:/probe.csv", Format: tree.CSV, ScanType: tree.INFILE,
+						CompressType: tree.NOCOMPRESS, Tail: &tree.TailParameter{Lines: tree.NewLines("", term)}},
+					ExParam: tree.ExParam{Ctx: ctx, FileService: fs, Strict: strict},
+				}
+				offsets, err := ReadFileOffset(param, readers, int64(len(data)), nil)
+				require.NoError(t, err)
+				rowSize := int64(6 + 1 + len(payload) + len(term))
+				wantOffsets := make([]int64, 0, 2*readers)
+				wantStarts := make([]int64, 0, readers-1)
+				start := int64(0)
+				for range readers - 1 {
+					next := start + int64(len(data))/readers
+					probe := start
+					if strict {
+						probe = next
+						next += rowSize
+					}
+					wantStarts = append(wantStarts, probe)
+					wantOffsets = append(wantOffsets, start, next)
+					start = next
+				}
+				require.Equal(t, wantStarts, starts)
+				require.Equal(t, readers-1, closed)
+				require.Equal(t, append(wantOffsets, start, -1), offsets)
+				id := 0
+				for i := 0; i < len(offsets); i += 2 {
+					end := offsets[i+1]
+					if end < 0 {
+						end = int64(len(data))
+					}
+					partition := strings.ReplaceAll(data[offsets[i]:end], term, "\n")
+					parsed, err := csv.NewReader(strings.NewReader(partition)).ReadAll()
+					require.NoError(t, err)
+					for _, row := range parsed {
+						require.Equal(t, []string{fmt.Sprintf("%06d", id), payload}, row)
+						id++
+					}
+				}
+				require.Equal(t, rows, id)
+			})
+		}
+	}
+}
+
 // A match may overlap the delimiter that ends the preceding record. Checking
 // only that a range ends in the delimiter cannot detect this corruption.
 func TestReadFileOffsetNonStrictOverlappingBoundary(t *testing.T) {
```

---

### Incident Patch 2: `6f47e854` (2026-12-03)
**Commit Message**: fix: stabilize floating BIT_COUNT conversion across plans and upgrades (#32920)

## What type of PR is this?

- [x] BUG

## Which issue(s) this PR fixes:

Fixes #32506
Fixes #32924

Related: #33036

## What this PR does / why we need it:

`BIT_COUNT` now distinguishes a FLOAT/DOUBLE field from an explicit
floating CAST and ordinary floating arithmetic. For example, a stored `d
= 3.9` produces 1 while `CAST(d AS DOUBLE)` produces 2. The conversion
is retained through filters, CTAS, grouping, prepared statements and
supported scalar subqueries. Direct `IF`/`CASE` uses the selected arm's
conversion without evaluating masked arms. DOUBLE field overflow
diagnostics are emitted for the selected rows.

Safe grouped string predicates retain the selected arm using the
existing representative row, and repeated predicates share a nullable
boolean input. Exact group expressions remain legal under
`ONLY_FULL_GROUP_BY` even when their source columns cannot be replayed.
Unsafe or volatile selectors, and strict selectors whose inputs are not
group-determined, use the grouped value's conversion and can differ from
the ungrouped expression. A same-domain floating unary plus in a
transparent nested s

**File**: `docs/guides/upgrade-4.2-to-main.md` (modified, +102/-0)
```diff
@@ -59,6 +59,108 @@ any commits with an unknown outcome have resolved; a network error can leave a
 remote commit pending after its local operation exits. Do not treat an empty
 metadata or job table as proof that remote writes have finished.
 
+## Floating-point `BIT_COUNT` after upgrade
+
+Existing generated columns keep their v4.2.8 `BIT_COUNT` bindings on later
+reads and writes. New expressions use the conversion of their operand: a
+FLOAT or DOUBLE field and a real literal round to even, while an explicit
+floating cast truncates. Other floating arithmetic uses signed integer
+conversion and reports an out-of-range error. Floating casts retain the
+existing MatrixOne saturation behavior outside their integer range; MySQL can
+report an error for those values. A direct `IF` or `CASE` uses the selected
+arm's conversion.
+When a grouped selector cannot be safely replayed, such as a volatile or
+warning-producing condition, `BIT_COUNT` instead uses the grouped value's
+conversion. The same applies in `ONLY_FULL_GROUP_BY` when the selector's
+source columns are not group-determined.
+
+New generated columns may persist floating `BIT_COUNT` overloads that v4.2.8
+cannot execute. Returning to v4.2.8 requires restoring the complete pre-upgrade
+backup; restoring it discards all changes made after that backup.
+
+A floating `IF` or `CASE` exposed as a derived-table column is read as a
+field, even if the optimizer removes that projection. For example, with two
+rows `(id, d) = (1, 3.9), (2, 3.9)`, the direct expression
+`BIT_COUNT(IF(id=1,d,CAST(d AS DOUBLE)))` returns `1, 2`; selecting the same
+`IF` as `x` in a derived table and evaluating `BIT_COUNT(x)` returns `1, 1`.
+MySQL can use different conversion semantics when it implicitly merges or
+materializes a derived table. Explicit materialization boundaries such as
+`LIMIT` also expose a field. The no-op `OFFSET 0` is normalized away and does
+not create a materialization boundary.
+
+## Restore a verified v4.2 physical table dump
+
+A physical v1 table dump records schema and object checksums. It omits the
+source build and executable expression bindings. Use your source records to
+establish that the archive and affected expressions were authored by a GA
+release from `v4.2.0` through `v4.2.9` or by one of the verified hotfixes
+listed below. Obtain the SHA-256 of the original `manifest.json` from your
+verified backup records. The checksum identifies the archived bytes. The
+source records establish their provenance.
+
+| GA family | Verified exact hotfix labels |
+| --- | --- |
+| `v4.2.1` | `v4.2.1-hotfix-20260902`, `v4.2.1-hotfix-20260909`, `v4.2.1-hotfix-20260916`, `v4.2.1-hotfix-20261025`, `v4.2.1-hotfix-20261026`, `v4.2.1-hotfix-20261029`, `v4.2.1-hotfix-20261030`, `v4.2.1-hotfix-20261103`, `v4.2.1-hotfix-20261115`, `v4.2.1-hotfix-20261117` |
+| `v4.2.6` | `v4.2.6-hotfix-20261021`, `v4.2.6-hotfix-20261025` |
+| `v4.2.8` | `v4.2.8-hotfix-20261114`, `v4.2.8-hotfix-20261119`, `v4.2.8-hotfix-20261124` |
+
+Use the recorded hotfix label for these archives. The source-only
+`v4.2.1-hotfix-20261104` tag lacks a verified release artifact. The
+`v4.2.8-hotfix-20261126` and `v4.2.8-hotfix-20261127` releases added an explicit
+column charset marker to their v1 fingerprints. For archives outside the
+verified families, recover the original source and re-export a bound dump.
+
+Run as a restore administrator with the exact source release label. The
+target must be empty if it exists. With a verified manifest, LOAD can also
+recreate the target from the source definition.
+
+```sql
+LOAD TABLE restored FROM '/archive/table'
+  WITH RELEASE 'v4.2.8' CHECKSUM '<manifest-sha256>';
+```
+
+This option verifies the released schema fingerprint and each object
+checksum. It can recover `BIT_COUNT` on a FLOAT or DOUBLE column, including
+unary plus and minus on floating operands, or on explicit FLOAT and DOUBLE
+casts of supported numeric operands. In generated columns and CHECK
+comparison operands, addition, subtraction and multiplication of verified
+counts and nonnegative integer literals are supported when every intermediate
+result is nonnegative and exactly representable in DOUBLE. CHECK predicates
+can combine verified comparisons, BETWEEN predicates and boolean constants
+using AND, OR, XOR and NOT. An anonymous CHECK uses its released name only
+for matching the archive fingerprint. A supported folded numeric DEFAULT
+retains the value produced by the released binding.
+
+A matching target can contain numeric columns and supported native types,
+including BOOLEAN, DATE, TIME, DATETIME, TIMESTAMP, YEAR, UUID, BINARY,
+VARBINARY, JSON, VECF32 and VECF64. Schemas with these additional native
+types must be collation-independent. JSON and vector columns can carry data
+and have a NULL default. Persisted expressions that depend on their
+conversion or comparison are outside the verified scope. A verified v1
+archive can also contain a legacy bytewise VARCHAR payl
```

**File**: `pkg/frontend/table_dump.go` (modified, +293/-78)
```diff
@@ -321,22 +321,30 @@ func tableSchemaHashWithResolver(
 	def *plan.TableDef,
 	resolve sqlplan.LegacyTinyTextTableResolver,
 ) (string, error) {
-	return tableSchemaHashWithOptions(ctx, def, resolve, false)
+	return tableSchemaHashWithOptions(ctx, def, resolve, tableDumpSchemaCurrent)
 }
 
 func tableLogicalSchemaHashWithResolver(
 	ctx context.Context,
 	def *plan.TableDef,
 	resolve sqlplan.LegacyTinyTextTableResolver,
 ) (string, error) {
-	return tableSchemaHashWithOptions(ctx, def, resolve, true)
+	return tableSchemaHashWithOptions(ctx, def, resolve, tableDumpSchemaLogicalIndex)
 }
 
+type tableDumpSchemaFormat uint8
+
+const (
+	tableDumpSchemaCurrent tableDumpSchemaFormat = iota
+	tableDumpSchemaLogicalIndex
+	tableDumpSchemaReleasedV1
+)
+
 func tableSchemaHashWithOptions(
 	ctx context.Context,
 	def *plan.TableDef,
 	resolve sqlplan.LegacyTinyTextTableResolver,
-	logicalIndexSchema bool,
+	format tableDumpSchemaFormat,
 ) (string, error) {
 	if def == nil {
 		return "", moerr.NewInternalErrorNoCtx("table definition is unavailable")
@@ -354,7 +362,7 @@ func tableSchemaHashWithOptions(
 	// different catalog-only defaults and CREATE SQL provenance. Normalize those
 	// identities for the new index hash without changing the engine-owned catalog
 	// definition. Keep the legacy hash above for old manifest compatibility.
-	if logicalIndexSchema {
+	if format == tableDumpSchemaLogicalIndex {
 		normalizeTableDumpIndexSchema(def)
 		// Programmatically created index relations can have no Createsql, while
 		// the same relations recreated from SHOW CREATE retain one. Use the
@@ -364,21 +372,24 @@ func tableSchemaHashWithOptions(
 	} else if tableDumpHasLegacyTextMetadata(def) {
 		normalizeTableDumpLegacyTextMetadata(def)
 	}
-	return tableSchemaFingerprint(def)
+	return tableSchemaFingerprint(def, format)
 }
 
-func tableSchemaFingerprint(def *plan.TableDef) (string, error) {
+func tableSchemaFingerprint(def *plan.TableDef, format tableDumpSchemaFormat) (string, error) {
 	// For ordinary tables, reconstruct the DDL from the expanded TableDef. This
 	// makes CREATE TABLE ... LIKE ... compare equal to an equivalent explicit
 	// CREATE TABLE statement stored by another cluster.
 	if canReconstructTableSchema(def) {
-		canonical, err := tableDumpCanonicalCreate(def)
+		canonical, err := tableDumpCanonicalCreate(def, format)
 		if err != nil {
 			return "", moerr.NewInternalErrorNoCtxf("cannot reconstruct table schema: %v", err)
 		}
 		sum := sha256.Sum256([]byte(canonical))
 		return hex.EncodeToString(sum[:]), nil
 	}
+	if format == tableDumpSchemaReleasedV1 {
+		return "", moerr.NewInvalidInputNoCtx("cannot verify released v1 table dump schema")
+	}
 	// CREATE SQL is catalog-normalized and deliberately excludes physical table,
 	// database, column and constraint IDs, which differ between clusters.
 	if createSQL := strings.TrimSpace(def.Createsql); createSQL != "" {
@@ -420,12 +431,15 @@ func tableSchemaFingerprint(def *plan.TableDef) (string, error) {
 	return hex.EncodeToString(sum[:]), nil
 }
 
-func tableDumpCanonicalCreate(def *plan.TableDef) (string, error) {
+func tableDumpCanonicalCreate(def *plan.TableDef, format tableDumpSchemaFormat) (string, error) {
 	clone := *def
 	clone.Name = "__table_dump_target__"
 	clone.DbName = ""
 	clone.Createsql = ""
 	// Keep the historical comment and default bytes in persisted fingerprints.
+	if format == tableDumpSchemaReleasedV1 {
+		return sqlplan.ConstructCreateTableSQLForReleasedV1DumpHash(&clone)
+	}
 	return sqlplan.ConstructCreateTableSQLForSchemaHash(&clone)
 }
 
@@ -881,7 +895,7 @@ func writeTableDumpJSON(ctx context.Context, fs fileservice.FileService, name st
 	})
 }
 
-func readTableDumpManifest(ctx context.Context, fs fileservice.FileService) (*tableDumpManifest, error) {
+func readTableDumpManifest(ctx context.Context, fs fileservice.FileService, checksum string) (*tableDumpManifest, error) {
 	entry, err := fs.StatFile(ctx, tableDumpManifestName)
 	if err != nil {
 		return nil, err
@@ -895,7 +909,14 @@ func readTableDumpManifest(ctx context.Context, fs fileservice.FileService) (*ta
 	if err = fs.Read(ctx, vec); err != nil {
 		return nil, err
 	}
-	manifest, err := decodeTableDumpManifest(vec.Entries[0].Data)
+	data := vec.Entries[0].Data
+	if checksum != "" {
+		sum := sha256.Sum256(data)
+		if !strings.EqualFold(hex.EncodeToString(sum[:]), checksum) {
+			return nil, moerr.NewInvalidInputNoCtx("table dump manifest checksum does not match")
+		}
+	}
+	manifest, err := decodeTableDumpManifest(data)
 	if err != nil {
 		return nil, moerr.NewInvalidInputNoCtxf("invalid table dump manifest: %v", err)
 	}
@@ -1424,35 +1445,34 @@ func verifyTableDumpObject(ctx context.Context, fs fileservice.FileService, name
 		}
 		return nil
 	}
-	var reader io.ReadCloser
-	if err := fs.Read(ctx, &fileservice.IOVector{
-		FilePath: name, Entries: []fileservice.IOEntry{{Offset: 0, Size: -1, ReadCloserForRead: &reader}}, Policy: fileservice.SkipAllCache,
-
```

**File**: `pkg/frontend/table_dump_test.go` (modified, +29/-19)
```diff
@@ -986,7 +986,7 @@ func TestHandleDumpTable(t *testing.T) {
 	require.NoError(t, handleDumpTable(context.Background(), ses, stmt))
 	dumpFS, err := fileservice.NewLocalETLFS("dump", dumpRoot)
 	require.NoError(t, err)
-	manifest, err := readTableDumpManifest(context.Background(), dumpFS)
+	manifest, err := readTableDumpManifest(context.Background(), dumpFS, "")
 	require.NoError(t, err)
 	require.NotContains(t, strings.ToUpper(manifest.CreateSQL), "CHECK")
 	liveHash, err := tableSchemaHash(def)
@@ -1074,7 +1074,7 @@ func TestDumpLoadLegacyTinyTextUpgrade(t *testing.T) {
 
 	dumpFS, err := fileservice.NewLocalETLFS("dump", dumpRoot)
 	require.NoError(t, err)
-	manifest, err := readTableDumpManifest(ctx, dumpFS)
+	manifest, err := readTableDumpManifest(ctx, dumpFS, "")
 	require.NoError(t, err)
 	require.Contains(t, manifest.CreateSQL, "COLLATE=utf8mb4_bin")
 
@@ -1268,22 +1268,22 @@ func TestTableDumpManifestAndCopy(t *testing.T) {
 		}},
 	}}}
 	require.NoError(t, writeTableDumpJSON(ctx, fixture, tableDumpManifestName, manifest))
-	read, err := readTableDumpManifest(ctx, fixture)
+	read, err := readTableDumpManifest(ctx, fixture, "")
 	require.NoError(t, err)
 	require.Equal(t, manifest.Relations, read.Relations)
-	created, err := installTableDumpObject(ctx, fixture, dst, read.Relations[0].Objects[0])
+	created, err := installTableDumpObject(ctx, fixture, dst, read.Relations[0].Objects[0], false)
 	require.NoError(t, err)
 	require.True(t, created)
 	require.NoError(t, verifyTableDumpObject(ctx, dst, "obj", size, hash))
-	created, err = installTableDumpObject(ctx, fixture, dst, read.Relations[0].Objects[0])
+	created, err = installTableDumpObject(ctx, fixture, dst, read.Relations[0].Objects[0], false)
 	require.NoError(t, err)
 	require.False(t, created)
 
 	streamDst, err := fileservice.NewLocalETLFS("stream-dst", t.TempDir())
 	require.NoError(t, err)
 	wrongChecksum := read.Relations[0].Objects[0]
 	wrongChecksum.SHA256 = strings.Repeat("0", sha256.Size*2)
-	created, err = installTableDumpObject(ctx, fixture, streamDst, wrongChecksum)
+	created, err = installTableDumpObject(ctx, fixture, streamDst, wrongChecksum, false)
 	require.Error(t, err)
 	require.True(t, created)
 
@@ -1294,38 +1294,48 @@ func TestTableDumpManifestAndCopy(t *testing.T) {
 		data:        content,
 		rejectRead:  true,
 	}
-	created, err = installTableDumpObject(ctx, fixture, serverSideCopier, read.Relations[0].Objects[0])
+	created, err = installTableDumpObject(ctx, fixture, serverSideCopier, read.Relations[0].Objects[0], false)
 	require.NoError(t, err)
 	require.True(t, created)
 	require.NoError(t, verifyTableDumpObject(ctx, serverSideDst, "obj", size, hash))
 
 	badDst, err := fileservice.NewLocalETLFS("bad-dst", t.TempDir())
 	require.NoError(t, err)
 	badCopier := &testTableDumpObjectCopier{FileService: badDst, data: []byte("corrupt object byte")}
-	created, err = installTableDumpObject(ctx, fixture, badCopier, read.Relations[0].Objects[0])
+	created, err = installTableDumpObject(ctx, fixture, badCopier, read.Relations[0].Objects[0], false)
 	require.NoError(t, err)
 	require.True(t, created)
 	_, err = badDst.StatFile(ctx, "obj")
 	require.NoError(t, err)
+
+	verifiedDst, err := fileservice.NewLocalETLFS("verified-dst", t.TempDir())
+	require.NoError(t, err)
+	sameSizeCorruption := &testTableDumpObjectCopier{
+		FileService: verifiedDst,
+		data:        []byte(strings.Repeat("x", len(content))),
+	}
+	created, err = installTableDumpObject(ctx, fixture, sameSizeCorruption, read.Relations[0].Objects[0], true)
+	require.ErrorContains(t, err, "does not match manifest checksum")
+	require.True(t, created)
 }
 
 func TestReadTableDumpManifestRejectsInvalidInput(t *testing.T) {
 	ctx := context.Background()
 	fs, err := fileservice.NewLocalETLFS("fixture", t.TempDir())
 	require.NoError(t, err)
-	_, err = readTableDumpManifest(ctx, fs)
+	_, err = readTableDumpManifest(ctx, fs, "")
 	require.Error(t, err)
 
 	require.NoError(t, fs.Write(ctx, fileservice.IOVector{
 		FilePath: tableDumpManifestName,
 		Entries:  []fileservice.IOEntry{{Offset: 0, Size: 1, Data: []byte("{")}},
 	}))
-	_, err = readTableDumpManifest(ctx, fs)
+	_, err = readTableDumpManifest(ctx, fs, "")
 	require.Error(t, err)
 	require.NoError(t, fs.Delete(ctx, tableDumpManifestName))
 
 	require.NoError(t, writeTableDumpJSON(ctx, fs, tableDumpManifestName, &tableDumpManifest{Version: tableDumpFormatVersion + 1}))
-	_, err = readTableDumpManifest(ctx, fs)
+	_, err = readTableDumpManifest(ctx, fs, "")
 	require.Error(t, err)
 	require.Error(t, writeTableDumpJSON(ctx, fs, "bad.json", make(chan int)))
 }
@@ -1650,7 +1660,7 @@ func TestInstallTableDumpObjectsUsesBoundedConcurrency(t *testing.T) {
 	go func() {
 		resultCh <- installTableDumpObjects(ctx, fixture, copier, objects, func(string) {
 			tracked.Add(1)
-		})
+		}, false)
 	}()
 	require.Eventually(t, func() bool {
 		return copier.maximum.Load() == fileservice.DefaultObjectCopyConcurrency
@@ -1693,7 +1703,7 @@ 
```

**File**: `pkg/pb/api/api.pb.go` (modified, +175/-176)
```diff
@@ -2339,185 +2339,184 @@ func init() {
 func init() { proto.RegisterFile("api.proto", fileDescriptor_00212fb1f9d3bf1c) }
 
 var fileDescriptor_00212fb1f9d3bf1c = []byte{
-	// 2845 bytes of a gzipped FileDescriptorProto
+	// 2832 bytes of a gzipped FileDescriptorProto
 	0x1f, 0x8b, 0x08, 0x00, 0x00, 0x00, 0x00, 0x00, 0x02, 0xff, 0xac, 0x58, 0xdd, 0x6f, 0x1c, 0xc7,
-	0x91, 0xe7, 0x72, 0xbf, 0x6b, 0xbf, 0x86, 0x4d, 0x52, 0x5a, 0xeb, 0x6c, 0x89, 0xde, 0x93, 0x65,
-	0x5a, 0x3e, 0x51, 0x30, 0xed, 0xbb, 0xb3, 0x0d, 0xe1, 0x0c, 0x71, 0x29, 0x89, 0x6b, 0x4b, 0x5a,
-	0xde, 0x90, 0xb2, 0x01, 0xe3, 0x80, 0x41, 0xef, 0x4c, 0x73, 0x39, 0xda, 0x99, 0xee, 0x51, 0x4f,
-	0xaf, 0x48, 0xfa, 0xf5, 0xfe, 0x82, 0xe4, 0x21, 0x40, 0xde, 0xec, 0xf7, 0x3c, 0xfa, 0x3f, 0x08,
+	0x91, 0xe7, 0x72, 0xbf, 0x6b, 0xbf, 0x86, 0x4d, 0x52, 0x5a, 0xeb, 0x6c, 0x89, 0xde, 0xd3, 0xc9,
+	0xb4, 0x7c, 0xa2, 0x60, 0xda, 0x77, 0xe7, 0x33, 0x8c, 0x33, 0xc4, 0xa5, 0x24, 0xae, 0x2d, 0x69,
+	0x79, 0x43, 0xca, 0x06, 0x8c, 0x00, 0x83, 0xde, 0x99, 0xe6, 0x72, 0xb4, 0x33, 0xdd, 0xa3, 0x9e,
+	0x5e, 0x91, 0xf4, 0x6b, 0xfe, 0x82, 0xe4, 0x21, 0x40, 0xde, 0xec, 0xf7, 0x3c, 0xfa, 0x3f, 0x08,
 	0x10, 0xf8, 0xd1, 0x41, 0x9c, 0x2f, 0x27, 0x71, 0x1c, 0xe5, 0x25, 0x09, 0x90, 0xff, 0x21, 0xe8,
-	0xea, 0x9e, 0xdd, 0x21, 0x25, 0x3b, 0x71, 0x90, 0x07, 0x12, 0xd3, 0xbf, 0xfa, 0xe8, 0xaa, 0xea,
-	0xda, 0xaa, 0xea, 0x86, 0x3a, 0x4d, 0xc2, 0x8d, 0x44, 0x0a, 0x25, 0x48, 0x91, 0x26, 0xe1, 0x85,
-	0x6b, 0xe3, 0x50, 0x1d, 0x4e, 0x47, 0x1b, 0xbe, 0x88, 0xaf, 0x8f, 0xc5, 0x58, 0x5c, 0x47, 0xda,
-	0x68, 0x7a, 0x80, 0x2b, 0x5c, 0xe0, 0x97, 0x91, 0xb9, 0xd0, 0x51, 0x61, 0xcc, 0x52, 0x45, 0xe3,
-	0xc4, 0x02, 0x90, 0x44, 0x94, 0x9b, 0xef, 0xde, 0x7f, 0x43, 0x6b, 0xff, 0xfe, 0x6e, 0xc8, 0xc7,
-	0x2e, 0x7b, 0x34, 0x65, 0xa9, 0x22, 0xcf, 0x43, 0x3d, 0xa1, 0x92, 0xc6, 0x4c, 0x31, 0xd9, 0x2d,
-	0xac, 0x15, 0xd6, 0xeb, 0xee, 0x1c, 0x78, 0xbb, 0xf6, 0xf1, 0x27, 0x97, 0x0a, 0x5f, 0x7f, 0x72,
-	0x69, 0xa1, 0xf7, 0x69, 0x01, 0xda, 0x99, 0x64, 0x9a, 0x08, 0x9e, 0x32, 0xd2, 0x85, 0x6a, 0xaa,
-	0x84, 0x64, 0x83, 0x6d, 0x2b, 0x98, 0x2d, 0xc9, 0x15, 0x68, 0xa7, 0x4c, 0x3e, 0x0e, 0x7d, 0x76,
-	0x33, 0x08, 0x24, 0x4b, 0xd3, 0xee, 0x22, 0x32, 0x9c, 0x41, 0x51, 0xc3, 0x21, 0x95, 0xc1, 0x60,
-	0xbb, 0x5b, 0x5c, 0x2b, 0xac, 0x97, 0xdc, 0x6c, 0xa9, 0xcd, 0x92, 0x2c, 0x89, 0x42, 0x9f, 0x0e,
-	0xb6, 0xbb, 0x25, 0xa4, 0xcd, 0x01, 0x72, 0x11, 0x20, 0x12, 0xe3, 0x3d, 0x2b, 0x5a, 0x46, 0x72,
-	0x0e, 0xc9, 0x99, 0xfd, 0x36, 0x38, 0xfb, 0xf7, 0xf7, 0x94, 0xcc, 0xdb, 0x8d, 0xba, 0xd5, 0x54,
-	0xf2, 0x3d, 0x35, 0x73, 0x79, 0x06, 0xe4, 0x64, 0x7f, 0x52, 0x80, 0xea, 0x3e, 0x1d, 0x45, 0xda,
-	0xa3, 0x65, 0x28, 0x07, 0x23, 0x2f, 0x0c, 0x90, 0xbf, 0xe4, 0x96, 0x82, 0xd1, 0x20, 0xd0, 0xa0,
-	0x42, 0x70, 0xd1, 0x80, 0x4a, 0x83, 0x2f, 0x42, 0x33, 0xa1, 0x52, 0x85, 0x2a, 0x14, 0x5c, 0xd3,
-	0x8c, 0x63, 0x8d, 0x19, 0x36, 0x08, 0xc8, 0x2a, 0x54, 0xa8, 0xef, 0x6b, 0xa2, 0xf6, 0xac, 0xe5,
-	0x96, 0xa9, 0xef, 0x0f, 0x02, 0x72, 0x1e, 0xaa, 0xc1, 0xc8, 0xe3, 0x34, 0x66, 0xe8, 0x52, 0xdd,
-	0xad, 0x04, 0xa3, 0xfb, 0x34, 0x66, 0x9a, 0xa0, 0x2c, 0xa1, 0x62, 0x08, 0xca, 0x10, 0x5e, 0x82,
-	0x76, 0x22, 0xc3, 0x98, 0xca, 0x13, 0x2f, 0x65, 0x8f, 0xf8, 0x34, 0xee, 0x56, 0x51, 0x61, 0xcb,
-	0xa2, 0x7b, 0x08, 0xf6, 0xbe, 0x5f, 0x80, 0xf6, 0xde, 0x09, 0xf7, 0xef, 0x8a, 0xf1, 0x3e, 0x0d,
-	0x23, 0x97, 0x3d, 0x22, 0xd7, 0xa0, 0xea, 0x73, 0xef, 0x90, 0x3e, 0x66, 0xe8, 0x51, 0x63, 0x73,
-	0x65, 0x63, 0x9e, 0x36, 0xfb, 0xd9, 0x97, 0x5b, 0xf1, 0xf9, 0x0e, 0x7d, 0xcc, 0x2c, 0xfb, 0x11,
-	0xe5, 0x0a, 0x7d, 0xfd, 0x16, 0xf6, 0x0f, 0x28, 0x57, 0xa4, 0x07, 0x65, 0xa5, 0x03, 0x87, 0xce,
-	0x37, 0x36, 0x9b, 0x1b, 0x3a, 0xa3, 0x6d, 0x28, 0x5d, 0x43, 0xea, 0xfd, 0x1f, 0x74, 0x4e, 0xd9,
-	0x94, 0x26, 0x3a, 0x74, 0xfe, 0x24, 0xf1, 0x22, 0xe1, 0x53, 0x1d, 0x29, 0x7b, 0x36, 0x0d, 0x7f,
-	0x92, 0xdc, 0xb5, 0x10, 0xb9, 0x02, 0x35, 0x5f, 0xc4, 0x31, 0xe5, 0x81, 0xce, 0xa9, 0xe2, 0x7a,
-	0x63, 0x13, 0x50, 0xf9, 0x2d, 0xae, 0xe4, 0x89, 0x3b, 0xa3, 0xf5, 0x52, 0x58, 0xda, 0x95, 0x4c,
-	0x2f, 0x43, 0xf5, 0x81, 0x0c, 0x15, 0xeb, 0xc7, 0x01, 0x79, 0x05, 0x80, 0x69, 0x3e, 0x2f, 0x0a,
-	0x53, 0xd5, 0x2d, 0x3c, 0x25, 0x5e, 0x47, 0xea, 0xdd, 0x30, 0x55, 0xe4, 0x75, 0x38, 0x97, 0x9e,
-	0x70, 0xdf, 0xd3, 0xbf, 0x1a, 0xe6, 0xe3, 0x59, 0x3e, 0x14, 0xb3, 0xb3, 0xae, 0xbb, 0xcb, 0x9a,
-	0xba, 0x3b, 0x23, 0xbe, 0x2b, 0x46, 0x83, 0xa0, 0xf7, 0xbd, 0x12, 0x94, 0x51, 0x13, 0x79, 0x3d,
-	0xdb, 0x49, 0x9d, 0x24, 0x26, 0xc2, 0xed, 0xcd, 0x95, 0xf9, 0x4e, 0xe6, 0xff, 0xfe, 0x49, 0xc2,
-	0xec, 0x9e, 0xfa, 0x93, 0x3c, 0x07, 0x35, 0x0c, 0xcd, 0x3c, 0xa3, 0xaa, 0xb8, 0x1e, 0x04, 0xe4,
-	0x12, 0x34, 0x02, 0xaa, 0xe8, 0x88, 0xa6, 0x6c, 0x9e, 0x53, 0x90, 0x41, 0x83, 0x80, 0xbc, 0x00,
-	0x60, 0x64, 0x31, 0x4b, 0x4a, 0x26, 0xa9, 0x11, 0xc1, 0x44, 0xf9, 0x77, 0x68, 0xcd, 0xe4, 0x73,
-	0x09, 0xd6, 0xcc, 0x40, 0x64, 0xfa, 0x37, 0xa8, 0x1f, 0x84, 0x99, 0x0a, 0x93, 0x68, 0x35, 0x0d,
-	0x58, 0x0d, 0xed, 0x64, 0xe2, 0xf9, 0x87, 0xcc, 0x9f, 0x78, 0xa3, 0x13, 0x4f, 0xf1, 0x6e, 0x6d,
-	0xad, 0xb0, 0x5e, 0x76, 0
```

**File**: `pkg/sql/parsers/dialect/mysql/mysql_sql.y` (modified, +4/-0)
```diff
@@ -2177,6 +2177,10 @@ load_table_stmt:
     {
         $$ = &tree.LoadTable{Table: $3, Path: $5}
     }
+|   LOAD TABLE table_name FROM STRING WITH RELEASE STRING CHECKSUM STRING
+    {
+        $$ = &tree.LoadTable{Table: $3, Path: $5, Source: &tree.TableDumpSource{Release: $8, Checksum: $10}}
+    }
 
 load_extension_stmt:
     LOAD extension_name
```

**File**: `pkg/sql/parsers/dialect/mysql/mysql_sql_test.go` (modified, +10/-0)
```diff
@@ -2102,6 +2102,16 @@ func TestTableDumpAndLoadParse(t *testing.T) {
 				load.Free()
 			},
 		},
+		{
+			sql: "load table t1 from '/tmp/owner''s' with release 'v4.2.8' checksum 'abc'",
+			check: func(t *testing.T, stmt tree.Statement) {
+				load, ok := stmt.(*tree.LoadTable)
+				require.True(t, ok)
+				require.Equal(t, "/tmp/owner's", load.Path)
+				require.Equal(t, &tree.TableDumpSource{Release: "v4.2.8", Checksum: "abc"}, load.Source)
+				require.Equal(t, "load table t1 from '/tmp/owner''s' with release 'v4.2.8' checksum 'abc'", tree.String(load, dialect.MYSQL))
+			},
+		},
 	}
 	for _, test := range tests {
 		t.Run(test.sql, func(t *testing.T) {
```

**File**: `pkg/sql/parsers/tree/format.go` (modified, +13/-0)
```diff
@@ -281,6 +281,19 @@ func (ctx *FmtCtx) PrintExpr(currentExpr Expr, expr Expr, left bool) {
 	}
 }
 
+func formatSQLTextLiteral(ctx *FmtCtx, value string) {
+	// Some grammar positions require text literals, not expressions. In particular,
+	// mode-independent NumVal formatting may emit CAST, which is not legal in
+	// this grammar. Always quote these literals and honor the reparse SQL mode.
+	literalCtx := *ctx
+	literalCtx.quoteString = false
+	literalCtx.singleQuoteString = true
+	if !ctx.NoBackslashEscape() {
+		value = strings.ReplaceAll(value, "\\", "\\\\")
+	}
+	literalCtx.WriteValue(P_char, value)
+}
+
 func (ctx *FmtCtx) WriteValue(t P_TYPE, v string) (int, error) {
 	start := ctx.Len()
 	var n int
```

**File**: `pkg/sql/parsers/tree/table_dump.go` (modified, +17/-5)
```diff
@@ -45,16 +45,28 @@ func (node *DumpTable) String() string           { return node.GetStatementType(
 // table from the dump definition in the same transaction.
 type LoadTable struct {
 	statementImpl
-	Table *TableName
-	Path  string
+	Table  *TableName
+	Path   string
+	Source *TableDumpSource
+}
+
+// TableDumpSource describes an independently identified legacy archive.
+type TableDumpSource struct {
+	Release  string
+	Checksum string
 }
 
 func (node *LoadTable) Format(ctx *FmtCtx) {
 	ctx.WriteString("load table ")
 	node.Table.Format(ctx)
-	ctx.WriteString(" from '")
-	ctx.WriteString(node.Path)
-	ctx.WriteByte('\'')
+	ctx.WriteString(" from ")
+	formatSQLTextLiteral(ctx, node.Path)
+	if node.Source != nil {
+		ctx.WriteString(" with release ")
+		formatSQLTextLiteral(ctx, node.Source.Release)
+		ctx.WriteString(" checksum ")
+		formatSQLTextLiteral(ctx, node.Source.Checksum)
+	}
 }
 
 func (node *LoadTable) StmtKind() StmtKind       { return frontendStatusTyp }
```

---

### Incident Patch 3: `461c848d` (2026-12-03)
**Commit Message**: fix: harden HA deployment self-checks (#33671)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Related to #30524

## What this PR does / why we need it:

The HA deployment check could report success when Pacemaker or DRBD
state was incomplete, unrecognized, misplaced, unmanaged, or still
unable to provide HA. Some malformed or oscillating states could also
bypass failure detection, and a single hung status query could prevent
the check from producing a summary.

This PR makes the check fail closed when it cannot verify HA readiness.

### Changes

- Require complete, recognizable PCS output, including the daemon-status
section, before accepting resource or failure status.
- Validate that `DRBD_VOLUME` is a block device and require established
replication with both sides `UpToDate` before reporting consistency.
- Verify per-node fencing coverage from Pacemaker candidates, including
dynamically discovered SBD devices.
- Validate resource placement from one PCS snapshot. Require both
configured nodes online, one DRBD Promoted node, a managed standby, 

**File**: `docs/mo-ha-deploy/README.md` (modified, +7/-3)
```diff
@@ -46,11 +46,15 @@ sudo ./mo-ha-deploy.sh --config node1.env --bootstrap --format-drbd --yes
 sudo ./mo-ha-deploy.sh --config node1.env --stages check --yes
 ```
 
-双端一致只在 `drbdadm status` 同时出现 `replication:Established`、本端 `disk:UpToDate` 和对端 `peer-disk:UpToDate` 时记为 PASS。对端 `connection:Connecting`、状态缺失或查询失败记为 FAIL：本机可能仍在单端服务，但没有双副本保护，不能把这次检查当成部署通过。
+check 要求 `DRBD_VOLUME` 为块设备，且 `drbdadm status` 确认 `replication:Established`、本端 `disk:UpToDate` 和对端 `peer-disk:UpToDate`。设备或状态缺失、查询失败、对端未连接均记为 FAIL。
 
-正在同步时，check 会一直读取 `done:` 和 `out-of-sync:`，结果里持续显示 `[SYNC] DRBD 同步进度`。只有同步结束，并且状态变成 `replication:Established`、双方 `UpToDate` 之后，同一次检查才显示双端一致和「部署检查通过」。默认每 5 秒采样一次，可用 `DRBD_SYNC_INTERVAL` 调整。对端断开或状态查询失败会停止等待并记为 FAIL。
+同步期间默认每 5 秒采样一次并显示 `[SYNC] DRBD 同步进度`，连续 300 秒无进展记为 FAIL。待同步量低于此前最低值时重置计时。待同步量缺失时，以完成百分比超过此前最高值为准。可通过 `DRBD_SYNC_INTERVAL` 和 `DRBD_SYNC_STALL_TIMEOUT` 调整。
 
-`Failed Actions`、`Failed Resource Actions` 和 `Failed Fencing Actions` 都是历史失败记录。资源或 fencing 设备当前已经 Started 时，检查仍会 FAIL；读不到 `pcs status` 时不会报告“无失败”。
+历史失败和资源就绪检查都要求 `pcs status` 包含资源列表（可以明确为空）以及随后的 `Daemon Status:`。出现 `Failed Actions`、`Failed Resource Actions` 或 `Failed Fencing Actions` 时，即使相关设备当前已 Started，检查仍记为 FAIL。
+
+每个节点须至少有一台 Started 的 fencing 候选设备，支持 Pacemaker 动态发现的 SBD。资源就绪以同一份 PCS 状态为准。两个节点须同时 Online，`p_drbd-clone` 须有唯一 Promoted 节点及受管备端（Unpromoted，旧版为 Slave），`p_fs` 和启用的 `p_mo`、`p_vip` 须在 Promoted 节点 Started。维护模式或资源脱离管理时立即记为 FAIL。
+
+单次查询使用 coreutils 的 `timeout`，默认 10 秒，可通过 `CHECK_QUERY_TIMEOUT` 调整。资源就绪轮询至少有 180 秒，窗口内会重试单次 PCS 查询超时。启用 MatrixOne 时可通过 `CHECK_MO_WAIT` 延长窗口。
 
 `pkg` 阶段在两台节点安装随包提供的 MatrixOne 资源代理和 Python 3。已有集群如果已具备 Python 3 和支持 `config --format json` 的 Docker Compose 插件，可以在两台节点的部署目录单独安装代理。
 
```

**File**: `docs/mo-ha-deploy/deploy.env.example` (modified, +4/-1)
```diff
@@ -69,7 +69,10 @@ HACLUSTER_PW="change-me"        # 必填（无默认值），两台一致；仅
 PULL_IMAGE="1"                  # 1=预拉 MO 镜像，失败即退出；0=显式跳过预拉(需自行保证镜像可用)
 # MO_START_TIMEOUT="600"        # p_mo start 操作超时(秒)
 # CHECK_SETTLE_SEC="180"        # check 前等待资源稳态(秒)
-# CHECK_MO_WAIT="300"           # check 等待 p_mo Started(秒)
+# CHECK_MO_WAIT="300"           # 启用 MO 时 check 等待资源同侧就绪的窗口(最少 180 秒)
+# CHECK_QUERY_TIMEOUT="10"     # check 单次状态查询超时(秒)；资源就绪轮询会在窗口内重试
+# DRBD_SYNC_INTERVAL="5"       # check 读取 DRBD 同步进度的间隔(秒)
+# DRBD_SYNC_STALL_TIMEOUT="300" # check 允许 DRBD 同步无新进展的最长时间(秒)
 # STAGES="pre,pkg,docker,moconf,drbd,cluster,fence,resources,check"
 # FORMAT_DRBD="1"               # 仅首次部署在 bootstrap 节点使用
 # DRBD9_QUORUM="1"
```

**File**: `docs/mo-ha-deploy/mo-ha-deploy.sh` (modified, +281/-119)
```diff
@@ -68,8 +68,10 @@ PULL_IMAGE="${PULL_IMAGE:-1}"
 MO_START_TIMEOUT="${MO_START_TIMEOUT:-600}"
 # check 阶段：等待资源稳态、以及等待 MO 可用的上限（秒）
 CHECK_SETTLE_SEC="${CHECK_SETTLE_SEC:-180}"; CHECK_MO_WAIT="${CHECK_MO_WAIT:-300}"
-# DRBD 仍在同步时，按这个间隔重复读取进度，直到同步结束才继续判定检查结果。
+CHECK_QUERY_TIMEOUT="${CHECK_QUERY_TIMEOUT:-10}"
+# DRBD 同步期间按间隔读取进度，超过停滞时限则检查失败。
 DRBD_SYNC_INTERVAL="${DRBD_SYNC_INTERVAL:-5}"
+DRBD_SYNC_STALL_TIMEOUT="${DRBD_SYNC_STALL_TIMEOUT:-300}"
 DRBD9_QUORUM="${DRBD9_QUORUM:-0}"; FORMAT_DRBD="${FORMAT_DRBD:-0}"
 BOOTSTRAP="${BOOTSTRAP:-0}"; DRY_RUN="${DRY_RUN:-0}"; ASSUME_YES="${ASSUME_YES:-0}"
 HACLUSTER_PW="${HACLUSTER_PW:-}"; OPEN_PORTS="${OPEN_PORTS:-1}"
@@ -1210,172 +1212,339 @@ stage_teardown(){
 }
 
 # ----------------------------- 阶段 check ----------------------------------
-get_crm_prop(){ crm_attribute --type crm_config --query --name "$1" 2>/dev/null | sed -n 's/.*value=\(.*\)/\1/p' | tail -1; }
-
-# 历史失败记录和“资源当前已停止”是两件事。pcs 2.1 的标题可能是
-# “Failed Resource Actions”或“Failed Fencing Actions”，旧版是 “Failed Actions”。
-# 只匹配最后一种时，前两种都会被写成没有失败。读不到状态同样不能记成通过。
-check_failed_resource_actions(){
-  local xml="" xrc=0 text="" trc=0 n=0
-  xml="$(pcs status xml 2>/dev/null)" || xrc=$?
-  if [ "$xrc" = 0 ] && printf '%s\n' "$xml" | grep -q '<'; then
-    n="$(printf '%s\n' "$xml" | grep -cE '<failure[[:space:]/>]' || true)"
-    if [ "${n:-0}" -gt 0 ]; then
-      bad "存在 ${n} 条 Failed Resource Actions（历史失败记录；不表示资源当前已停止，需 pcs resource cleanup 后复查）"
-      return
-    fi
-  fi
-  text="$(pcs status 2>&1)" || trc=$?
-  if [ "$trc" != 0 ]; then
-    bad "不能确认 Failed Actions：pcs status 退出码 ${trc}，读不到状态不能当成没有失败"
-    return
-  fi
-  if printf '%s\n' "$text" | grep -qiE '^[[:space:]]*Failed Fencing Actions:[[:space:]]*$'; then
-    bad "存在 Failed Fencing Actions（历史隔离失败记录；不表示 fencing 设备当前已停止）"
+check_query(){ LC_ALL=C timeout -k 1 "$CHECK_QUERY_TIMEOUT" "$@"; }
+check_crm_prop(){
+  local name="$1" expected="$2" mismatch="$3" value
+  if ! value="$(check_query crm_attribute --type crm_config --query --name "$name" \
+    --default "$expected" --quiet 2>/dev/null)" || [ -z "$value" ]; then
+    bad "$name 查询失败或超时"
     return
   fi
-  if printf '%s\n' "$text" | grep -qiE '^[[:space:]]*Failed (Resource )?Actions:[[:space:]]*$'; then
-    bad "存在 Failed Resource Actions（历史失败记录；不表示资源当前已停止，需 pcs resource cleanup 后复查）"
-    return
-  fi
-  # 结构化结果和文本标题都没有失败记录，才报告没有失败。
-  ok "无 Failed Actions"
+  if [ "$value" = "$expected" ]; then ok "$name=$value"; else "$mismatch" "$name=$value"; fi
 }
 
-# 只有连接已建立且双方都能核对为 UpToDate，才是双副本一致。
-# “没看到正在同步”包含对端 Connecting、状态缺失和查询失败，那些都不是一致。
-drbd_is_syncing(){
-  printf '%s\n' "$1" | grep -qE 'replication:Sync(Source|Target)|replication:(StartingSync|PausedSync|WFBitMap)|peer-disk:Inconsistent|out-of-sync:[[:space:]]*[1-9]|oos:[[:space:]]*[1-9]'
-}
-drbd_sync_progress(){
-  local stat="$1" pct="" oos="" msg=""
-  pct="$(printf '%s\n' "$stat" | sed -n 's/.*done:\([0-9][0-9.]*\).*/\1/p' | head -1)"
-  oos="$(printf '%s\n' "$stat" | sed -n -E 's/.*(out-of-sync:[[:space:]]*[0-9]+|oos:[[:space:]]*[0-9]+).*/\1/p' | head -1)"
-  if [ -n "$pct" ]; then msg="DRBD 同步进度 ${pct}%"; else msg="DRBD 同步进度未知"; fi
-  if [ -n "$oos" ]; then msg="${msg}（待同步 ${oos}）"; fi
-  printf '%s' "$msg"
+drbd_check_sample(){
+  awk -v best_pct="$2" -v best_pending="$3" '
+    /connection:(Connecting|StandAlone|Disconnecting|Unconnected|Timeout|BrokenPipe|NetworkFailure|ProtocolError|TearDown|WFConnection|WFReportParams)/ { down = 1 }
+    /replication:(SyncSource|SyncTarget|StartingSync|PausedSync|WFBitMap|WFSyncUUID)|peer-disk:Inconsistent|(out-of-sync|oos):[[:space:]]*[1-9]/ { syncing = 1 }
+    /(^|[[:space:]])disk:UpToDate/ { local_ok = 1 }
+    /peer-disk:UpToDate/ { peer_ok = 1 }
+    /replication:Established/ { established = 1 }
+    pct == "" && match($0, /(^|[[:space:]])done:[[:space:]]*[0-9]+([.][0-9]+)?/) {
+      pct = substr($0, RSTART, RLENGTH)
+      sub(/^[^:]*:[[:space:]]*/, "", pct)
+    }
+    pending == "" && match($0, /(^|[[:space:]])(out-of-sync|oos):[[:space:]]*[0-9]+/) {
+      pending = substr($0, RSTART, RLENGTH)
+      sub(/^[^:]*:[[:space:]]*/, "", pending)
+    }
+    END {
+      if (down) { print "incomplete"; exit }
+      if (!syncing) {
+        print (local_ok && peer_ok && established ? "consistent" : "incomplete")
+        exit
+      }
+      # 只提高最佳进度，回退或恢复到旧值均不重置计时。待同步量优先。
+      progress = 0
+      if (pending != "" && (best_pending == "-" || pending + 0 < best_pending + 0)) {
+        best_pending = pending
+        progress = 1
+      }
+      if (pct != "" && (best_pct == "-" || pct + 0 > best_pct + 0)) {
+        best_pct = pct
+        if (pending == "") progress = 1
+      }
+      message = (pct == "" ? "DRBD 同步进度未知" : "DRBD 同步进度 " pct "%")
+      if (pending != "") message = message "（待同步 " pending "）"
+      print "sync", progress, best_pct, best_pending, message
+    }
+  ' <<< "$1"
 }
 check_drbd_consistency(){
-  local step="$DRBD_SYNC_INTERVAL" shown=0
-  case "$step" in ''|*
```

#### Recent Merged Pull Requests:
- **PR #33764** (closed): Improve exact VARCHAR membership lookups for filtered IVF Top-K (@LeftHandCold)
- **PR #33763** (closed): [CI policy probe] temporary verification — do not merge (@XuPeng-SH)
- **PR #33760** (2026-12-03): [4.2-dev] Return the SQL VECF32 L2 distance after IVFFlat ranking (@LeftHandCold)
- **PR #33758** (closed): feat(collation): add a constant-space rune LIKE matcher (@VioletQwQ-0)
- **PR #33751** (2026-12-03): ci: roll out Coverage worker failure diagnostics (@XuPeng-SH)
- **PR #33750** (2026-12-03): Skip exhausted row-mask scans in ordinary CASE branches (@aptend)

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

## X. ci: bound SCA package builds and reduce PR cache pressure

**RULE**:
When implementing operations in `.github/ci/static-analysis.test.cjs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `36b63db6`: ci: bound SCA package builds and reduce PR cache pressure. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/ci/static-analysis.test.cjs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
    'golangci-lint': '#!/bin/sh\nprintf "lint %s %s\\n" "$GOFLAGS" "$*" >> "$COMMAND_LOG"\n' +
      '[ -z "$EXPECT_LINT_GOMEMLIMIT" ] || [ "$GOMEMLIMIT" = "$EXPECT_LINT_GOMEMLIMIT" ] || exit 90\nexit "${FAIL_LINT:-0}"\n',
    molint: '#!/bin/sh\nprintf "molint %s %s\\n" "$GOFLAGS" "$*" >> "$COMMAND_LOG"\n' +
      '[ -z "$EXPECT_MOLINT_GOMEMLIMIT" ] || [ "$GOMEMLIMIT" = "$EXPECT_MOLINT_GOMEMLIMIT" ] || exit 90\nexit "${FAIL_MOLINT:-0}"\n',
  const goenv = path.join(dir, 'go.env');
  const savedFlags = '-trimpath -gcflags=all=-l';
  fs.writeFileSync(goenv, `GOFLAGS=${savedFlags}\n`);
  const first = run({ GOENV: goenv, GOMEMLIMIT: '5GiB', EXPECT_MOLINT_GOMEMLIMIT: '2GiB', EXPECT_LINT_GOMEMLIMIT: '5GiB' });
  const ciFlags = `-gcflags=github.com/matrixorigin/matrixone/...=-dwarf=false ${savedFlags}`;
  assert.ok(first.commands[0].startsWith(`molint ${ciFlags} -p=2 check -mod=readonly `));
  assert.ok(first.commands[1].startsWith(`lint ${ciFlags} -p=2 run `));
  const warmer = run({ GOENV: goenv }, ['static-check-golangci']);
  assert.equal(warmer.result.status, 0, warmer.result.stderr + warmer.result.stdout);
  assert.deepEqual(warmer.commands, [`lint ${ciFlags} -p=1 run -v --concur
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
    'golangci-lint': '#!/bin/sh\nprintf "lint %s\\n" "$*" >> "$COMMAND_LOG"\nexit "${FAIL_LINT:-0}"\n',
    molint: '#!/bin/sh\nprintf "molint %s\\n" "$*" >> "$COMMAND_LOG"\nexit "${FAIL_MOLINT:-0}"\n',
  const first = run();
  assert.ok(first.commands[0].startsWith('molint check -mod=readonly '));
  const local = run({ PATH: noNode, GITHUB_ACTIONS: 'false' });
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `36b63db6` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
