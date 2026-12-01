# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: matrixorigin-matrixone-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin-matrixone-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T04:49:19.520Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-matrixorigin-matrixone-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin-matrixone-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T04:49:19.520Z`  
> **Learning ID**: `LEARN-EVO-matrixorigin-matrixone-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin-matrixone-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source**: github ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Source Version**: `ba6081a1`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T04:49:14.317Z  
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
> **Harvest Timestamp**: 2026-12-01T04:49:14.179Z  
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
- **Issue #33551** (2026-12-01): **[4.2-dev] Avoid SQL literal expansion for exact IVF PRE**
  *Symptoms*: ## What type of PR is this?  - [x] BUG - [x] Improvement  ## Which issue(s) this PR fixes:  issue #33549  ## What this PR does / why we need it:  #33514 established exact IVF PRE membership before ranking. On wide VARCHAR primary keys, it also expanded complete typed key vectors into SQL literals and ran the optimizer and entries scan for every list of literals. The optimizer accounted for 54% of sampled CPU in the 8,193-key reproduction. The inner executor also returned all matching entries before the Go merge took the Top-K.  - Send bounded primary-key vectors through prepared parameters. Evaluate exact membership before the SQL Top-K, then merge up to LIMIT + OFFSET candidates per chunk across all lists. - Bind compact, sorted key sets through the existing typed IN expression when the column's equality and ZoneMap ordering support it. Preserve pruning on selective queries. - Keep the caller's statement snapshot and observe pipeline cancellation. Publish the merged keys and aligned INCLUDE values after all chunks succeed. Remove the superseded literal conversion and predicate batching.  ### Validation  Local Linux amd64 measurements against `34b63d7261`, two runs per side, eight timed samples per mode and key count per run. Each query returned the expected Top-10. Values are ranges of the run medians in milliseconds.  | Eligible 1,021-byte keys | Base PRE | PR PRE | | ---: | ---: | ---: | | 8,192 | 231–260 | 30–32 | | 8,193 | 242–276 | 22.8–23.2 |  FORCE remained in the 1.4

- **Issue #33550** (2026-12-01): **[4.2-dev] fix(plan): evaluate volatile index prefilters once per row**
  *Symptoms*: ## What type of PR is this?  - [x] BUG  ## Which issue does this PR fix?  Fixes #33531 on `4.2-dev`.  ## What changed  IVF PRE filters base rows to build its exact primary-key domain. After IVF selects the top K, another scan fetches the matching rows. Both scans inherited the original scalar predicate. In the reported query the first scan sampled with `RAND()`, IVF returned ten keys, and the fetch discarded seven of them on a second draw. The full-text prefilter uses the same join structure and can execute a side effect twice.  The qualifying scan now owns volatile conditions, with its own column bindings and the source snapshot. The row fetch joins on the qualified keys and can still use stable conjuncts for secondary-index access and block pruning. IVF also keeps volatile expressions in the user query when all referenced columns happen to be available in the index. Predicate serialization now returns the residuals directly, removing a second coverage pass and a temporary map. The existing key join establishes exact membership even when full-text search uses a Bloom filter to prune candidates.  ## Verification  - Reproduced the original 2,400-row query at `34b63d7261`. With all four lists probed and 401 rows guaranteed to qualify, all 20 PRE requests were short (3–8 rows). The patched build returned ten rows in all 20 requests. The exact-scan control returned ten in every run on both builds. `EXPLAIN ANALYZE` shows one volatile filter and a ten-row fetch on the patched PRE 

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

### Incident Patch 1: `b70fa4b8` (2026-11-30)
**Commit Message**: test: stabilize shutdown and embedded UT fixtures (#33492)

## What type of PR is this?

- [ ] API-change
- [ ] BUG
- [x] Improvement
- [ ] Documentation
- [ ] Feature
- [x] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Related to #33454, #33369, #33476, and #33474.

## What this PR does / why we need it:

The PR addresses timing and ownership in five test packages. The
underlying Linux CI reports remain linked for full-workload validation.

- Keep an admitted GC producer parked across multiple real drain
iterations on the virtual clock. Check that Close waits, the file is
deleted and the queue is empty on return.
- Exercise a real HAKeeper A→B→A transfer. Give each state read its own
bounded context after election and verify the returning leader gets a
fresh bootstrap budget.
- Reuse the serialized partition cluster and one ordinary tenant for DDL
and DML. Arm bounded account cleanup before CREATE. Both system and
ordinary tenants now use the same physical and logical count checks,
with the same 8 common scenarios and the additional system-only
varchar-key case. Batching the count queries reduces their transactions
from 76 to 34 across both tests.
- Keep in

**File**: `optools/ut_embedded_schedule_test.go` (modified, +14/-19)
```diff
@@ -114,16 +114,7 @@ if [[ " $* " == *' -c '* ]]; then
   trap 'touch "$CASE_DIR/stopped-$leaf"; exit 143' TERM
   printf '%s\n' "$$" > "$CASE_DIR/pid-$leaf"
   printf 'ready\n' >&8
-  if [[ "$MODE" == build-cancel && -n "${RUNNER_PID:-}" ]]; then
-   while :; do
-    if [[ -e "$CASE_DIR/join-waiting" ]]; then
-     if mkdir "$CASE_DIR/term-sent" 2>/dev/null; then kill -TERM "$RUNNER_PID"; fi
-    fi
-    read -r -t 1 _ <&9 || true
-   done
-  else
-   read -r _ <&9
-  fi
+  read -r _ <&9
  fi
  if [[ "$MODE" == reclaim ]]; then
   if [[ "$leaf" == a ]]; then read -r _ <&7; fi
@@ -488,6 +479,10 @@ exit 125
 
 func TestEmbeddedPrebuildCancellation(t *testing.T) {
 	t.Parallel()
+	// The runner can spend 15 seconds waiting for the prebuild owner after
+	// TERM. Leave room for fixture startup, escalation and the other owner
+	// in the join case before the harness itself cancels.
+	const timeout = 30 * time.Second
 	for _, phase := range []string{"build", "launch"} {
 		t.Run(phase, func(t *testing.T) {
 			script := embeddedSetup + `
@@ -529,7 +524,7 @@ kill -TERM "$$"
 					return strings.Replace(text, anchor, "    ut_test_prebuild_spawned\n"+anchor, 1)
 				}
 			}
-			out, err := scheduleHarnessWithMockTransform(t, script, embeddedGoMock, transform, "MODE=build-cancel", "UT_PREBUILD_EMBEDDED=1", "UT_HARD_TIMEOUT=")
+			out, err := scheduleHarnessWithMockTimeout(t, timeout, script, embeddedGoMock, transform, "MODE=build-cancel", "UT_PREBUILD_EMBEDDED=1", "UT_HARD_TIMEOUT=")
 			exit, ok := err.(*exec.ExitError)
 			if !ok || exit.ExitCode() != 143 || !strings.Contains(string(out), "CANCELLED 143") {
 				t.Fatalf("embedded cancellation %s: %v\n%s", phase, err, out)
@@ -592,7 +587,6 @@ cleanup_check() {
  exit "$status"
 }
 trap cleanup_check EXIT
-export RUNNER_PID=$$
 start_embedded_prebuild "$scope" 2
 artifact_dir=$CLUSTER_PREBUILD_DIR
 [[ -n "$CLUSTER_PREBUILD_JOB_PID" && -d "$artifact_dir" ]] || exit 96
@@ -605,15 +599,16 @@ start_ut_command serial issues bash -c '
 '
 issues_pid=$CURRENT_UT_PID
 while [[ ! -e "$CASE_DIR/issues-active" ]]; do sleep 0.01; done
+# Signal the parent after join_ut_owner has installed its TERM trap.
+wait() {
+ if (( $# == 1 && UT_TERMINATING == 0 )) && [[ "$1" == "$CLUSTER_PREBUILD_JOB_PID" ]]; then
+  kill -TERM "$$"
+ fi
+ builtin wait "$@"
+}
 run_embedded_tests "$scope"
 `
 		joinCancelTransform := func(text string) string {
-			const anchor = `    join_ut_owner CLUSTER_PREBUILD_JOB_PID CLUSTER_PREBUILD_DRAIN_FAILED || prebuild_status=$?
-`
-			if strings.Count(text, anchor) != 1 {
-				t.Fatalf("missing unique embedded prebuild join wait")
-			}
-			text = strings.Replace(text, anchor, "    : > \"$CASE_DIR/join-waiting\"\n"+anchor, 1)
 			const completion = `        wait 2>/dev/null || true
         publish_ut_helper_completion 143 || exit 125
         exit 143
@@ -634,7 +629,7 @@ run_embedded_tests "$scope"
 `
 			return strings.Replace(text, completion, barrier, 1)
 		}
-		out, err := scheduleHarnessWithMockTransform(t, joinCancelScript, embeddedGoMock, joinCancelTransform, "MODE=build-cancel", "UT_PREBUILD_EMBEDDED=1", "UT_HARD_TIMEOUT=")
+		out, err := scheduleHarnessWithMockTimeout(t, timeout, joinCancelScript, embeddedGoMock, joinCancelTransform, "MODE=build-cancel", "UT_PREBUILD_EMBEDDED=1", "UT_HARD_TIMEOUT=")
 		exit, ok := err.(*exec.ExitError)
 		if !ok || exit.ExitCode() != 143 || !strings.Contains(string(out), "JOIN_CANCELLED 143") || !strings.Contains(string(out), "JOIN_STATE status=143 drain=0 ack=yes retained=no") {
 			t.Fatalf("embedded prebuild join cancellation: %v\n%s", err, out)
```

**File**: `pkg/logservice/issue32667_regression_test.go` (modified, +83/-75)
```diff
@@ -25,80 +25,88 @@ import (
 )
 
 func TestBootstrapLeaderRetakeStartsNewTermBudget(t *testing.T) {
-	for _, tc := range []struct {
-		name          string
-		interval      time.Duration
-		beforeB       time.Duration
-		arrivalMargin time.Duration
-	}{
-		{name: "short", interval: 30 * time.Millisecond, beforeB: time.Second, arrivalMargin: 50 * time.Millisecond},
-	} {
-		t.Run(tc.name, func(t *testing.T) {
-			runHAKeeperClusterTest(t, func(t *testing.T, services []*Service) {
-				stores := []*store{services[0].store, services[1].store, services[2].store}
-				for _, s := range stores {
-					s.cfg.HAKeeperCheckInterval.Duration = tc.interval
-				}
-				require.NoError(t, stores[0].setInitialClusterInfo(1, 1, 3, hakeeper.K8SIDRangeEnd+10, nil, nil))
-				ctx, cancel := context.WithTimeout(context.Background(), 15*time.Second)
-				defer cancel()
-				for _, s := range stores {
-					_, err := s.addLogStoreHeartbeat(ctx, s.getHeartbeatMessage())
-					require.NoError(t, err)
-				}
-				_, err := stores[0].addTNStoreHeartbeat(ctx, pb.TNStoreHeartbeat{UUID: "retake-diagnostic-tn"})
-				require.NoError(t, err)
-				first := -1
-				var term uint64
-				for i, s := range stores {
-					ok, currentTerm, err := s.isLeaderHAKeeper()
-					require.NoError(t, err)
-					if ok {
-						first, term = i, currentTerm
-						break
-					}
-				}
-				require.NotEqual(t, -1, first)
-				a := stores[first]
-				second := (first + 1) % len(stores)
-				b := stores[second]
-				state, err := a.getCheckerState()
-				require.NoError(t, err)
-				require.NoError(t, a.bootstrap(term, state))
-				state, err = a.getCheckerState()
-				require.NoError(t, err)
-				require.Equal(t, pb.HAKeeperBootstrapCommandsReceived, state.State)
-				originalDeadline := a.bootstrapCheckDeadline
-				require.False(t, originalDeadline.IsZero())
-				a.hakeeperCheck()
-				require.Equal(t, originalDeadline, a.bootstrapCheckDeadline)
-				t.Logf("A deadline=%s, interval=%s", originalDeadline.Format(time.RFC3339Nano), tc.interval)
-				time.Sleep(tc.beforeB)
-				require.NoError(t, a.requestLeaderTransfer(hakeeper.DefaultHAKeeperShardID, uint64(second+1)))
-				require.Eventually(t, func() bool { ok, _, err := b.isLeaderHAKeeper(); return err == nil && ok }, 10*time.Second, 20*time.Millisecond)
-				state, err = b.getCheckerState()
-				require.NoError(t, err)
-				require.Equal(t, pb.HAKeeperBootstrapCommandsReceived, state.State)
-				require.NoError(t, b.checkBootstrap(state))
-				bDeadline := b.bootstrapCheckDeadline
-				require.True(t, bDeadline.After(originalDeadline))
-				t.Logf("B deadline=%s", bDeadline.Format(time.RFC3339Nano))
-				if wait := time.Until(originalDeadline.Add(tc.arrivalMargin)); wait > 0 {
-					time.Sleep(wait)
+	runHAKeeperClusterTest(t, func(t *testing.T, services []*Service) {
+		stores := []*store{services[0].store, services[1].store, services[2].store}
+		for _, s := range stores {
+			s.cfg.HAKeeperCheckInterval.Duration = time.Second
+		}
+		require.NoError(t, stores[0].setInitialClusterInfo(1, 1, 3, hakeeper.K8SIDRangeEnd+10, nil, nil))
+		ctx, cancel := context.WithTimeout(t.Context(), 15*time.Second)
+		defer cancel()
+		for _, s := range stores {
+			_, err := s.addLogStoreHeartbeat(ctx, s.getHeartbeatMessage())
+			require.NoError(t, err)
+		}
+		_, err := stores[0].addTNStoreHeartbeat(ctx, pb.TNStoreHeartbeat{UUID: "retake-diagnostic-tn"})
+		require.NoError(t, err)
+
+		first := -1
+		var termA uint64
+		for i, s := range stores {
+			ok, term, err := s.isLeaderHAKeeper()
+			require.NoError(t, err)
+			if ok {
+				first, termA = i, term
+				break
+			}
+		}
+		require.NotEqual(t, -1, first)
+		a := stores[first]
+		second := (first + 1) % len(stores)
+		b := stores[second]
+		readState := func(s *store) *pb.CheckerState {
+			t.Helper()
+			ctx, cancel := context.WithTimeout(t.Context(), 10*time.Second)
+			defer cancel()
+			state, err := s.getCheckerStateWithContext(ctx)
+			require.NoError(t, err)
+			return state
+		}
+		require.NoError(t, a.bootstrap(termA, readState(a)))
+		initialDeadline := a.bootstrapCheckDeadline
+		require.False(t, initialDeadline.IsZero())
+		checkTerm := func(term uint64) {
+			t.Helper()
+			state := a.hakeeperCheck()
+			require.NotNil(t, state)
+			require.Equal(t, pb.HAKeeperBootstrapCommandsReceived, state.State)
+			require.Equal(t, term, a.bootstrapCheckTerm)
+		}
+		checkTerm(termA)
+		require.Equal(t, initialDeadline, a.bootstrapCheckDeadline)
+
+		transfer := func(from *store, target int, previousTerm uint64) uint64 {
+			t.Helper()
+			require.NoError(t, from.requestLeaderTransfer(hakeeper.DefaultHAKeeperShardID, uint64(target+1)))
+			var term uint64
+			require.Eventually(t, func() bool {
+				leader, currentTerm, err := stores[target].isLeaderHAKeeper()
+				if err != nil || !leader {
+					return false
 				}
-				require.True(t, time.Now().Before(bDeadline), "B's budget must still be live")
-				require.NoError(t, b.requestLeaderTransfer(hakeeper.Defau
```

**File**: `pkg/tests/issues/authenticated_cluster_test.go` (modified, +69/-67)
```diff
@@ -39,76 +39,72 @@ func runAuthenticatedClusterTest(t *testing.T, fn func(embed.Cluster)) {
 
 func TestAuthenticatedTestsReuseBaseCluster(t *testing.T) {
 	var baseCluster embed.Cluster
-	var authenticatedCluster embed.Cluster
 
 	embed.RunBaseClusterTests(t, func(c embed.Cluster) {
 		baseCluster = c
 	})
-	runAuthenticatedClusterTest(t, func(c embed.Cluster) {
-		authenticatedCluster = c
-	})
-
-	require.Same(t, baseCluster, authenticatedCluster)
+	runAuthenticatedClusterTest(t, func(authenticatedCluster embed.Cluster) {
+		require.Same(t, baseCluster, authenticatedCluster)
 
-	// Validate the real bootstrap/catalog boundary before other shared scenarios
-	// can modify grants. Reuse this fixture for a fresh ordinary account too.
-	t.Run("initial privilege catalogs", func(t *testing.T) {
-		checkInitialPrivilegeCatalogs(t, authenticatedCluster)
-	})
+		// Validate the real bootstrap/catalog boundary before other shared scenarios
+		// can modify grants. Reuse this fixture for a fresh ordinary account too.
+		t.Run("initial privilege catalogs", func(t *testing.T) {
+			checkInitialPrivilegeCatalogs(t, authenticatedCluster)
+		})
 
-	var cnCount, tnCount, logCount int
-	authenticatedCluster.ForeachServices(func(svc embed.ServiceOperator) bool {
-		cfg := svc.GetServiceConfig()
-		require.Equal(t, authenticatedClusterBackendTimeout,
-			cfg.HAKeeperClient.BackendReadTimeout.Duration)
-		switch svc.ServiceType() {
-		case metadata.ServiceType_CN:
-			cnCount++
-			require.False(t, cfg.CN.Frontend.SkipCheckUser)
-			require.Equal(t, authenticatedClusterHeartbeatTimeout,
-				cfg.CN.HAKeeper.HeatbeatTimeout.Duration)
-			require.Less(t, cfg.CN.HAKeeper.HeatbeatTimeout.Duration,
-				cfg.HAKeeperClient.BackendReadTimeout.Duration)
-		case metadata.ServiceType_TN:
-			tnCount++
-			require.NotNil(t, cfg.TN_please_use_getTNServiceConfig)
-			require.Equal(t, authenticatedClusterHeartbeatTimeout,
-				cfg.TN_please_use_getTNServiceConfig.HAKeeper.HeatbeatTimeout.Duration)
-			require.Less(t,
-				cfg.TN_please_use_getTNServiceConfig.HAKeeper.HeatbeatTimeout.Duration,
+		var cnCount, tnCount, logCount int
+		authenticatedCluster.ForeachServices(func(svc embed.ServiceOperator) bool {
+			cfg := svc.GetServiceConfig()
+			require.Equal(t, authenticatedClusterBackendTimeout,
 				cfg.HAKeeperClient.BackendReadTimeout.Duration)
-		case metadata.ServiceType_LOG:
-			logCount++
-			require.Equal(
-				t,
-				authenticatedClusterStoreTimeout,
-				cfg.LogService.HAKeeperConfig.TNStoreTimeout.Duration,
-			)
-			require.Equal(
-				t,
-				authenticatedClusterStoreTimeout,
-				cfg.LogService.HAKeeperConfig.CNStoreTimeout.Duration,
-			)
-			require.Less(t, authenticatedClusterHeartbeatTimeout,
-				cfg.LogService.HAKeeperConfig.TNStoreTimeout.Duration)
-			require.Less(t, authenticatedClusterHeartbeatTimeout,
-				cfg.LogService.HAKeeperConfig.CNStoreTimeout.Duration)
-			require.Less(t, cfg.HAKeeperClient.BackendReadTimeout.Duration,
-				cfg.LogService.HAKeeperConfig.TNStoreTimeout.Duration)
-		}
-		return true
+			switch svc.ServiceType() {
+			case metadata.ServiceType_CN:
+				cnCount++
+				require.False(t, cfg.CN.Frontend.SkipCheckUser)
+				require.Equal(t, authenticatedClusterHeartbeatTimeout,
+					cfg.CN.HAKeeper.HeatbeatTimeout.Duration)
+				require.Less(t, cfg.CN.HAKeeper.HeatbeatTimeout.Duration,
+					cfg.HAKeeperClient.BackendReadTimeout.Duration)
+			case metadata.ServiceType_TN:
+				tnCount++
+				require.NotNil(t, cfg.TN_please_use_getTNServiceConfig)
+				require.Equal(t, authenticatedClusterHeartbeatTimeout,
+					cfg.TN_please_use_getTNServiceConfig.HAKeeper.HeatbeatTimeout.Duration)
+				require.Less(t,
+					cfg.TN_please_use_getTNServiceConfig.HAKeeper.HeatbeatTimeout.Duration,
+					cfg.HAKeeperClient.BackendReadTimeout.Duration)
+			case metadata.ServiceType_LOG:
+				logCount++
+				require.Equal(
+					t,
+					authenticatedClusterStoreTimeout,
+					cfg.LogService.HAKeeperConfig.TNStoreTimeout.Duration,
+				)
+				require.Equal(
+					t,
+					authenticatedClusterStoreTimeout,
+					cfg.LogService.HAKeeperConfig.CNStoreTimeout.Duration,
+				)
+				require.Less(t, authenticatedClusterHeartbeatTimeout,
+					cfg.LogService.HAKeeperConfig.TNStoreTimeout.Duration)
+				require.Less(t, authenticatedClusterHeartbeatTimeout,
+					cfg.LogService.HAKeeperConfig.CNStoreTimeout.Duration)
+				require.Less(t, cfg.HAKeeperClient.BackendReadTimeout.Duration,
+					cfg.LogService.HAKeeperConfig.TNStoreTimeout.Duration)
+			}
+			return true
+		})
+		// The shared base cluster keeps two CNs; dedicated topology tests opt into
+		// three CNs explicitly when that topology is part of the contract.
+		require.Equal(t, 2, cnCount)
+		require.Equal(t, 1, tnCount)
+		require.Equal(t, 1, logCount)
 	})
-	// The shared base cluster keeps two CNs; dedicated topology tests opt into
-	// three CNs explicitly when that topology is part of the contract.
-	require.Equal(t, 2, cnCount)
-	require.Equal(t, 1, tnCount)

```

**File**: `pkg/tests/partition/alter_parittion_test.go` (modified, +0/-9)
```diff
@@ -32,7 +32,6 @@ import (
 func TestAlterTableDropPartition(t *testing.T) {
 	runPartitionTableCreateAndDeleteTestsWithAware(
 		t,
-		func(c embed.Cluster) int32 { return 0 },
 		"create table %s (c int comment 'abc', b int) partition by list (c) (partition p0 values in (1, 2), partition p1 values in (3, 4), partition p2 values in (5, 6))",
 		partition.PartitionMethod_List,
 		func(idx int, p partition.Partition) {
@@ -104,7 +103,6 @@ func TestAlterTableDropPartition(t *testing.T) {
 func TestAlterTableTruncatePartition(t *testing.T) {
 	runPartitionTableCreateAndDeleteTestsWithAware(
 		t,
-		func(c embed.Cluster) int32 { return 0 },
 		"create table %s (c int comment 'abc', b int) partition by list (c) (partition p0 values in (1, 2), partition p1 values in (3, 4), partition p2 values in (5, 6))",
 		partition.PartitionMethod_List,
 		func(idx int, p partition.Partition) {
@@ -190,7 +188,6 @@ func TestAlterTableTruncatePartition(t *testing.T) {
 func TestAlterTableAddPartition(t *testing.T) {
 	runPartitionTableCreateAndDeleteTestsWithAware(
 		t,
-		func(c embed.Cluster) int32 { return 0 },
 		"create table %s (c int comment 'abc', b int) partition by list (c) (partition p0 values in (1, 2), partition p1 values in (3, 4))",
 		partition.PartitionMethod_List,
 		func(idx int, p partition.Partition) {
@@ -263,7 +260,6 @@ func TestAlterTableAddPartition(t *testing.T) {
 func TestAlterTableAddPartition_List_OverlapShouldFail(t *testing.T) {
 	runPartitionTableCreateAndDeleteTestsWithAware(
 		t,
-		func(c embed.Cluster) int32 { return 0 },
 		"create table %s (c int comment 'abc', b int) partition by list (c) (partition p0 values in (1, 2), partition p1 values in (3))",
 		partition.PartitionMethod_List,
 		func(idx int, p partition.Partition) {},
@@ -294,7 +290,6 @@ func TestAlterTableAddPartition_List_OverlapShouldFail(t *testing.T) {
 func TestAlterTableAddPartition_List_DuplicateWithinNewPartitionShouldFail(t *testing.T) {
 	runPartitionTableCreateAndDeleteTestsWithAware(
 		t,
-		func(c embed.Cluster) int32 { return 0 },
 		"create table %s (c int comment 'abc', b int) partition by list (c) (partition p0 values in (1))",
 		partition.PartitionMethod_List,
 		func(idx int, p partition.Partition) {},
@@ -324,7 +319,6 @@ func TestAlterTableAddPartition_List_DuplicateWithinNewPartitionShouldFail(t *te
 func TestAlterTableAddPartition_Range_Success(t *testing.T) {
 	runPartitionTableCreateAndDeleteTestsWithAware(
 		t,
-		func(c embed.Cluster) int32 { return 0 },
 		"create table %s (c int comment 'abc', b int) partition by range columns(c) (partition p0 values less than (10), partition p1 values less than (20))",
 		partition.PartitionMethod_Range,
 		func(idx int, p partition.Partition) {},
@@ -348,7 +342,6 @@ func TestAlterTableAddPartition_Range_Success(t *testing.T) {
 func TestAlterTableAddPartition_Range_InvalidOrderShouldFail(t *testing.T) {
 	runPartitionTableCreateAndDeleteTestsWithAware(
 		t,
-		func(c embed.Cluster) int32 { return 0 },
 		"create table %s (c int comment 'abc', b int) partition by range columns(c) (partition p0 values less than (10), partition p1 values less than (20))",
 		partition.PartitionMethod_Range,
 		func(idx int, p partition.Partition) {},
@@ -378,7 +371,6 @@ func TestAlterTableAddPartition_Range_InvalidOrderShouldFail(t *testing.T) {
 func TestAlterTableAddPartition_Hash_ShouldFail(t *testing.T) {
 	runPartitionTableCreateAndDeleteTestsWithAware(
 		t,
-		func(c embed.Cluster) int32 { return 0 },
 		"create table %s (c int comment 'abc', b int) partition by hash(c) partitions 2",
 		partition.PartitionMethod_Hash,
 		func(idx int, p partition.Partition) {},
@@ -408,7 +400,6 @@ func TestAlterTableAddPartition_Hash_ShouldFail(t *testing.T) {
 func TestAlterTablePartitionBy(t *testing.T) {
 	runPartitionTableCreateAndDeleteTestsWithAware(
 		t,
-		func(c embed.Cluster) int32 { return 0 },
 		"create table %s (c int comment 'abc', b int) partition by hash(c) partitions 2",
 		partition.PartitionMethod_Hash,
 		func(idx int, p partition.Partition) {
```

**File**: `pkg/tests/partition/alter_table_test.go` (modified, +0/-4)
```diff
@@ -33,7 +33,6 @@ import (
 func TestAlterPartitionTableWithAddColumn(t *testing.T) {
 	runPartitionTableCreateAndDeleteTestsWithAware(
 		t,
-		func(c embed.Cluster) int32 { return 0 },
 		"create table %s (c int comment 'abc', b int) partition by hash(c) partitions 2",
 		partition.PartitionMethod_Hash,
 		func(idx int, p partition.Partition) {
@@ -97,7 +96,6 @@ func TestAlterPartitionTableWithAddColumn(t *testing.T) {
 func TestAlterPartitionTableWithDropColumn(t *testing.T) {
 	runPartitionTableCreateAndDeleteTestsWithAware(
 		t,
-		func(c embed.Cluster) int32 { return 0 },
 		"create table %s (c int comment 'abc', b int) partition by hash(c) partitions 2",
 		partition.PartitionMethod_Hash,
 		func(idx int, p partition.Partition) {
@@ -159,7 +157,6 @@ func TestAlterPartitionTableWithAddIndex(t *testing.T) {
 	var indexes []uint64
 	runPartitionTableCreateAndDeleteTestsWithAware(
 		t,
-		func(c embed.Cluster) int32 { return 0 },
 		"create table %s (c int comment 'abc', b int) partition by hash(c) partitions 2",
 		partition.PartitionMethod_Hash,
 		func(idx int, p partition.Partition) {
@@ -229,7 +226,6 @@ func TestAlterPartitionTableWithDropIndex(t *testing.T) {
 	var indexes []uint64
 	runPartitionTableCreateAndDeleteTestsWithAware(
 		t,
-		func(c embed.Cluster) int32 { return 0 },
 		"create table %s (c int comment 'abc', b int) partition by hash(c) partitions 2",
 		partition.PartitionMethod_Hash,
 		func(idx int, p partition.Partition) {
```

**File**: `pkg/tests/partition/create_hash_test.go` (modified, +120/-326)
```diff
@@ -16,6 +16,7 @@ package partition
 
 import (
 	"context"
+	"database/sql"
 	"fmt"
 	"testing"
 	"time"
@@ -40,21 +41,39 @@ func TestCreateAndDeleteHashBased(t *testing.T) {
 	)
 }
 
-func TestCreateAndDeleteHashBasedWithAccount(t *testing.T) {
-	runPartitionTableCreateAndDeleteTestsWithPrepare(
-		t,
-		func(c embed.Cluster) int32 {
-			return testutils.CreateAccount(
-				t,
-				c,
-				"TestCreateAndDeleteHashBasedWithAccount",
-				"123",
+func TestPartitionWithAccount(t *testing.T) {
+	runPartitionClusterTest(t, func(c embed.Cluster) {
+		cn, err := c.GetCNService(0)
+		require.NoError(t, err)
+		const accountName = "partition_hash_test"
+		// Hold the fixture through DROP, including when account creation
+		// commits and a later setup assertion fails.
+		defer func() {
+			sys, err := sql.Open("mysql", fmt.Sprintf("dump:111@tcp(127.0.0.1:%d)/", cn.GetServiceConfig().CN.Frontend.Port))
+			require.NoError(t, err)
+			defer sys.Close()
+			const drop = "drop account if exists " + accountName
+			ctx, cancel := context.WithTimeout(context.Background(), testutils.SQLCleanupTimeout(drop))
+			defer cancel()
+			_, err = sys.ExecContext(ctx, drop)
+			require.NoError(t, err)
+		}()
+		account := testutils.CreateAccount(t, c, accountName, "123")
+		const db = "hash_partitions"
+		testutils.ExecSQLWithAccount(t, account, "", cn, "create database "+db)
+		testutils.WaitDatabaseCreatedWithAccount(t, account, db, cn)
+
+		t.Run("create_and_drop", func(t *testing.T) {
+			checkPartitionTableCreateAndDelete(
+				t, cn, account, db, "hash_ddl",
+				"create table %s (c int comment 'abc') partition by hash(c) partitions 2",
+				partition.PartitionMethod_Hash, nil, nil, nil,
 			)
-		},
-		"create table %s (c int comment 'abc') partition by hash(c) partitions 2",
-		partition.PartitionMethod_Hash,
-		func(idx int, p partition.Partition) {},
-	)
+		})
+		t.Run("insert_and_delete", func(t *testing.T) {
+			checkPartitionInsertAndDelete(t, cn, account, db)
+		})
+	})
 }
 
 func TestCreateAndDeleteLinearHashBased(t *testing.T) {
@@ -67,327 +86,102 @@ func TestCreateAndDeleteLinearHashBased(t *testing.T) {
 }
 
 func TestInsertAndDeleteHashBased(t *testing.T) {
-	creates := []string{
-		"create table %s (c int) partition by hash(c) partitions 2",
-		"create table %s (c int, b vecf32(2)) partition by hash(c) partitions 2",
-		"create table %s (c int, b vecf32(2)) partition by hash(c) partitions 3",
-		"create table %s (c int primary key) partition by range columns(c) (partition p0 values less than (1), partition p1 values less than (5))",
-		"create table %s (c int primary key) partition by list (c) (partition p0 values in (1, 2), partition p1 values in (3, 4))",
-		"create table %s (a int unsigned, c int) partition by range columns(c) (partition p0 values less than (1), partition p1 values less than (5))",
-		"create table %s (b vecf32(2), c int) partition by hash(c) partitions 2",
-		"create table %s (c datetime) partition by hash(year(c)) partitions 2",
-		"create table %s(col1 int,col2 varchar(25),col3 decimal(6,2))partition by key(col2)partitions 4",
-	}
-	inserts := []string{
-		"insert into %s values(1)",
-		"insert into %s values(1, '[1.1, 2.2]')",
-		"insert into %s values(1, '[1.1, 2.2]'), (2, '[1.1, 2.2]'), (3, '[1.1, 2.2]')",
-		"insert into %s values(1), (2), (3), (4)",
-		"insert into %s values(1), (2), (3), (4)",
-		"insert into %s values(1, 1), (2,2), (3,3), (6,4)",
-		"insert into %s values('[1.1, 2.2]', 1), ('[1.1, 2.2]', 2), ('[1.1, 2.2]', 3)",
-		"insert into %s values('1996-01-01'), ('1997-01-01'), ('1998-01-01'), ('1999-01-01')",
-		"insert into %s values (1,'mod',78.9),(2,'proto',0.34),(3,'mod',6.5),(4,'mode',9.0),(5,'make',662.9),(6,'io',88.92)",
-	}
-	deletes := []string{
-		"delete from %s where c = 1",
-		"delete from %s where c = 1",
-		"delete from %s where c > 0",
-		"delete from %s where c > 0",
-		"delete from %s where c > 0",
-		"delete from %s where c > 0",
-		"delete from %s where c > 0",
-		"delete from %s where c > '1995-01-01'",
-		"delete from %s where col1 > 3",
-	}
-
-	partitionCount := []int{
-		2,
-		2,
-		3,
-		2,
-		2,
-		2,
-		2,
-		2,
-		4,
-	}
-
-	results := [][]int{
-		{1, 0},
-		{1, 0},
-		{3, 0},
-		{4, 0},
-		{4, 0},
-		{4, 0},
-		{3, 0},
-		{4, 0},
-		{6, 3},
-	}
-
-	runPartitionClusterTest(
-		t,
-		func(c embed.Cluster) {
-			cn, err := c.GetCNService(0)
-			require.NoError(t, err)
-
-			db := testutils.GetDatabaseName(t)
-			testutils.CreateTestDatabase(t, db, cn)
-
-			for idx := range creates {
-				table := fmt.Sprintf("%s_%d", t.Name(), idx)
-				create := fmt.Sprintf(creates[idx], table)
-				insert := fmt.Sprintf(inserts[idx], table)
-				delete := fmt.Sprintf(deletes[idx], table)
-
-				testutils.ExecSQL(
-					t,
-					db,
-					cn,
-					create,
-				)
-
-				fn := func() int64 {
-					n := int64(0)
-					for i := 0; i < partitionCount[idx]; i++ {
-						testutils.ExecSQLWithReadResult(
-							t,
-							db,
-							cn,
-							func(i int, s string, r 
```

**File**: `pkg/tests/partition/create_index_test.go` (modified, +0/-2)
```diff
@@ -35,7 +35,6 @@ func TestCreatePartitionIndexes(t *testing.T) {
 	var indexes []uint64
 	runPartitionTableCreateAndDeleteTestsWithAware(
 		t,
-		func(c embed.Cluster) int32 { return 0 },
 		"create table %s (c int comment 'abc', b int) partition by hash(c) partitions 2",
 		partition.PartitionMethod_Hash,
 		func(idx int, p partition.Partition) {
@@ -117,7 +116,6 @@ func TestCreatePartitionIndexes(t *testing.T) {
 func TestPartitionIndexCanWorkWithCreateIndex(t *testing.T) {
 	runPartitionTableCreateAndDeleteTestsWithAware(
 		t,
-		func(c embed.Cluster) int32 { return 0 },
 		"create table %s (c int primary key, b int) partition by list (c) (partition p0 values in (1, 3), partition p1 values in (2, 4))",
 		partition.PartitionMethod_List,
 		func(idx int, p partition.Partition) {
```

**File**: `pkg/tests/partition/partition_test.go` (modified, +80/-118)
```diff
@@ -16,6 +16,7 @@ package partition
 
 import (
 	"fmt"
+	"os"
 	"testing"
 	"time"
 
@@ -24,15 +25,22 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/partitionservice"
 	"github.com/matrixorigin/matrixone/pkg/pb/partition"
 	"github.com/matrixorigin/matrixone/pkg/tests/testutils"
-	"github.com/matrixorigin/matrixone/pkg/util/executor"
 	"github.com/stretchr/testify/require"
 )
 
 var sharedCluster embed.SharedTestCluster
 
+func TestMain(m *testing.M) {
+	code := m.Run()
+	if err := sharedCluster.Close(); err != nil {
+		fmt.Fprintf(os.Stderr, "close partition test cluster: %v\n", err)
+		code = 1
+	}
+	os.Exit(code)
+}
+
 func runPartitionTableCreateAndDeleteTestsWithAware(
 	t *testing.T,
-	prepare func(c embed.Cluster) int32,
 	sql string,
 	method partition.PartitionMethod,
 	validPartition func(idx int, p partition.Partition),
@@ -42,140 +50,106 @@ func runPartitionTableCreateAndDeleteTestsWithAware(
 	runPartitionClusterTest(
 		t,
 		func(c embed.Cluster) {
-			account := prepare(c)
-
 			cn, err := c.GetCNService(0)
 			require.NoError(t, err)
 
 			db := testutils.GetDatabaseName(t)
-			testutils.CreateTestDatabaseWithAccount(t, account, db, cn)
-
-			testutils.ExecSQLWithReadResultAndAccount(
-				t,
-				account,
-				db,
-				cn,
-				func(i int, s string, r executor.Result) {
-
-				},
-				fmt.Sprintf(sql, t.Name()),
-			)
-
-			metadata := getMetadata(
-				t,
-				uint32(account),
-				db,
-				t.Name(),
-				cn,
-			)
-			require.NotEqual(t, 0, len(metadata.Partitions))
-			require.Equal(t, method, metadata.Method)
-
-			tables := make([]string, 0, len(metadata.Partitions))
-			for idx, p := range metadata.Partitions {
-				tables = append(tables, p.PartitionTableName)
-				require.NotEqual(t, uint64(0), p.PartitionID)
-				require.Equal(t, metadata.TableID, p.PrimaryTableID)
-				require.Equal(t, uint32(idx), p.Position)
-				require.Equal(t, partitionservice.GetPartitionTableName(metadata.TableName, p.Name), p.PartitionTableName)
-				validPartition(idx, p)
-			}
-
-			beforeDrop(db, t.Name(), cn, metadata)
-
-			testutils.ExecSQLWithAccount(
-				t,
-				account,
-				db,
-				cn,
-				fmt.Sprintf("drop table %s", t.Name()),
-			)
-			metadata = getMetadata(
-				t,
-				uint32(account),
-				db,
-				t.Name(),
-				cn,
-			)
-			require.Equal(t, partition.PartitionMetadata{}, metadata)
-
-			for _, name := range tables {
-				require.False(t, testutils.TableExistsWithAccount(t, account, db, name, cn))
-			}
+			testutils.CreateTestDatabase(t, db, cn)
 
-			afterDrop(cn, metadata)
+			checkPartitionTableCreateAndDelete(t, cn, 0, db, t.Name(), sql, method, validPartition, beforeDrop, afterDrop)
 		},
 	)
 }
 
-func runPartitionTableCreateAndDeleteTests(
+func checkPartitionTableCreateAndDelete(
 	t *testing.T,
-	sql string,
+	cn embed.ServiceOperator,
+	account int32,
+	db, table, sql string,
 	method partition.PartitionMethod,
 	validPartition func(idx int, p partition.Partition),
+	beforeDrop func(string, string, embed.ServiceOperator, partition.PartitionMetadata),
+	afterDrop func(embed.ServiceOperator, partition.PartitionMetadata),
 ) {
-	runPartitionTableCreateAndDeleteTestsWithPrepare(
+	t.Helper()
+
+	testutils.ExecSQLWithAccount(t, account, db, cn, fmt.Sprintf(sql, table))
+
+	metadata := getMetadata(
 		t,
-		func(c embed.Cluster) int32 { return 0 },
-		sql,
-		method,
-		validPartition,
+		uint32(account),
+		db,
+		table,
+		cn,
+	)
+	require.NotEqual(t, 0, len(metadata.Partitions))
+	require.Equal(t, method, metadata.Method)
+
+	tables := make([]string, 0, len(metadata.Partitions))
+	for idx, p := range metadata.Partitions {
+		tables = append(tables, p.PartitionTableName)
+		require.NotEqual(t, uint64(0), p.PartitionID)
+		require.Equal(t, metadata.TableID, p.PrimaryTableID)
+		require.Equal(t, uint32(idx), p.Position)
+		require.Equal(t, partitionservice.GetPartitionTableName(metadata.TableName, p.Name), p.PartitionTableName)
+		if validPartition != nil {
+			validPartition(idx, p)
+		}
+	}
+
+	if beforeDrop != nil {
+		beforeDrop(db, table, cn, metadata)
+	}
+
+	testutils.ExecSQLWithAccount(
+		t,
+		account,
+		db,
+		cn,
+		fmt.Sprintf("drop table %s", table),
+	)
+	metadata = getMetadata(
+		t,
+		uint32(account),
+		db,
+		table,
+		cn,
 	)
+	require.Equal(t, partition.PartitionMetadata{}, metadata)
+
+	for _, name := range tables {
+		require.False(t, testutils.TableExistsWithAccount(t, account, db, name, cn))
+	}
+
+	if afterDrop != nil {
+		afterDrop(cn, metadata)
+	}
 }
 
-func runPartitionTableCreateAndDeleteTestsWithPrepare(
+func runPartitionTableCreateAndDeleteTests(
 	t *testing.T,
-	prepare func(c embed.Cluster) int32,
 	sql string,
 	method partition.PartitionMethod,
 	validPartition func(idx int, p partition.Partition),
 ) {
 	runPartitionTableCreateAndDeleteTestsWithAware(
 		t,
-		prepare,
 		sql,
 		method,
 		validPartition,
-		func(string, string, embed.ServiceOperator, partition.PartitionMetadata) {},
-		func(embed.ServiceOperator, partition.Part
```

---

### Incident Patch 2: `ba6081a1` (2026-12-01)
**Commit Message**: fix(plan): finalize irregular delete runtime filters (#33497)

## What type of PR is this?

- [x] BUG

## Which issue(s) this PR fixes

Fixes #33471

## What this PR does / why we need it

Irregular-index UPDATE/DELETE planning installs an exact runtime-filter pair before the late DML shuffle and CN-placement passes. Those passes can clear the hidden scan's `ForceOneCN` while the INNER join policy does not restore local delivery. Runtime-filter generation then sees the existing build spec and skips regenerating the pair, leaving a scan on a remote CN waiting for a producer on another CN's local message board.

Track each helper-owned scan/join/tag pair and finalize it after late placement. Preserve exact filtering only when local placement remains possible; remove its scan consumer for shuffle/forced-multi-CN paths and let the normal pass install the shuffle dependency where needed. Join predicates continue to determine correctness.

## Validation

- Focused `TestIrregularDeleteRuntimeFilterFinalizesAfterShufflePlacement` passed on rebased `upstream/main@247e104aab` (all four placement branches).
- Full `pkg/sql/plan` package passed on that base.
- The legacy multi-target DELETE pa

**File**: `pkg/sql/plan/bind_insert.go` (modified, +58/-1)
```diff
@@ -1142,6 +1142,12 @@ func (builder *QueryBuilder) deletePkColExpr(relPos, sourceStep int32) *plan.Exp
 // appendIrregularDeleteRuntimeFilter limits the hidden-table scan of a
 // delete-by-key join to the keys of the build side. scanKey is the scan's
 // origin-key column and deleteKey the build-side key column.
+type irregularDeleteRuntimeFilter struct {
+	scanID int32
+	joinID int32
+	tag    int32
+}
+
 func (builder *QueryBuilder) appendIrregularDeleteRuntimeFilter(scanID, joinID int32, scanKey, deleteKey *plan.Expr) {
 	buildKey := deleteKey.GetCol()
 	if buildKey == nil {
@@ -1160,8 +1166,9 @@ func (builder *QueryBuilder) appendIrregularDeleteRuntimeFilter(scanID, joinID i
 	}
 	scan := builder.qry.Nodes[scanID]
 	scan.RuntimeFilterProbeList = []*plan.RuntimeFilterSpec{probeSpec}
-	scan.Stats.ForceOneCN = true
 	builder.qry.Nodes[joinID].RuntimeFilterBuildList = []*plan.RuntimeFilterSpec{buildSpec}
+	builder.irregularDeleteRuntimeFilters = append(builder.irregularDeleteRuntimeFilters,
+		irregularDeleteRuntimeFilter{scanID: scanID, joinID: joinID, tag: buildSpec.Tag})
 }
 
 // buildIrregularIvfDeleteByPk drops the stale IVF entries keyed by the recorded PK
@@ -1483,6 +1490,7 @@ func (builder *QueryBuilder) determineShuffleForDMLSteps() {
 		determineShuffleMethod2(rootID, -1, builder)
 		builder.forceJoinOnOneCN(rootID, false)
 	}
+	builder.finalizeIrregularDeleteRuntimeFilters()
 
 	// createQuery generates runtime filters after the final shuffle decision.
 	// Repeat that pass only after every late DML step has finalized shuffle:
@@ -1493,6 +1501,55 @@ func (builder *QueryBuilder) determineShuffleForDMLSteps() {
 	}
 }
 
+// The late placement pass overwrites scan-local ForceOneCN flags. Restore the
+// locality of a preinstalled exact filter only after its join is known to be
+// broadcast. A shuffle build publishes PASS, so its old exact scan filter
+// cannot prune anything and must not leave a remote scan waiting for a local
+// message. Preserve the hash-build dependency with a PASS-only spec instead.
+func (builder *QueryBuilder) finalizeIrregularDeleteRuntimeFilters() {
+	for _, pair := range builder.irregularDeleteRuntimeFilters {
+		join := builder.qry.Nodes[pair.joinID]
+		scan := builder.qry.Nodes[pair.scanID]
+		shuffle := join.Stats != nil && join.Stats.HashmapStats != nil && join.Stats.HashmapStats.Shuffle
+		noLocalPlacement := GetForceScanOnMultiCN() ||
+			builder.optimizerHints != nil && builder.optimizerHints.forceOneCN != 0
+		if shuffle || noLocalPlacement {
+			join.RuntimeFilterBuildList = slices.DeleteFunc(join.RuntimeFilterBuildList, func(spec *plan.RuntimeFilterSpec) bool {
+				return spec != nil && spec.Tag == pair.tag
+			})
+			scan.RuntimeFilterProbeList = slices.DeleteFunc(scan.RuntimeFilterProbeList, func(spec *plan.RuntimeFilterSpec) bool {
+				return spec != nil && spec.Tag == pair.tag
+			})
+			if shuffle {
+				// Let the ordinary pass add the correct shuffle dependency.
+				continue
+			}
+			// Keep a PASS-only build spec to suppress regeneration of an optional
+			// scan filter whose consumer could run on another CN.
+			join.RuntimeFilterBuildList = append(join.RuntimeFilterBuildList,
+				&plan.RuntimeFilterSpec{Tag: pair.tag})
+			continue
+		}
+		// GetExecType observes this final flag and runs both sides on one CN.
+		placementForceOneCN := scan.Stats.ForceOneCN
+		scan.Stats.ForceOneCN = true
+		if GetExecType(builder.qry, false, false) == ExecTypeAP_MULTICN {
+			// Placement exceptions (for example distributed IVF PRE) can keep
+			// this scan distributed even with ForceOneCN. Do not leave a local
+			// message dependency in that case.
+			join.RuntimeFilterBuildList = slices.DeleteFunc(join.RuntimeFilterBuildList, func(spec *plan.RuntimeFilterSpec) bool {
+				return spec != nil && spec.Tag == pair.tag
+			})
+			scan.RuntimeFilterProbeList = slices.DeleteFunc(scan.RuntimeFilterProbeList, func(spec *plan.RuntimeFilterSpec) bool {
+				return spec != nil && spec.Tag == pair.tag
+			})
+			scan.Stats.ForceOneCN = placementForceOneCN
+			join.RuntimeFilterBuildList = append(join.RuntimeFilterBuildList,
+				&plan.RuntimeFilterSpec{Tag: pair.tag})
+		}
+	}
+}
+
 // buildOnDupTargetPkResolution builds the ordered conflict-resolution subgraph
 // for INSERT ... ON DUPLICATE KEY UPDATE. Treating a real PRIMARY as constraint
 // zero, it probes every constraint against the pre-statement snapshot, then a
```

**File**: `pkg/sql/plan/build_delete.go` (modified, +6/-0)
```diff
@@ -118,6 +118,12 @@ func buildDelete(stmt *tree.Delete, ctx CompilerContext, isPrepareStmt bool) (*P
 	builder.replaceLegacyDMLSourceStep(sourceOutputStep)
 	reduceSinkSinkScanNodes(query)
 	builder.tempOptimizeForDML()
+	if len(builder.irregularDeleteRuntimeFilters) > 0 {
+		// Legacy multi-target DELETE appends irregular-index maintenance after
+		// createQuery as well. Finalize its late scan filters only after the
+		// maintenance joins have their final statistics and placement.
+		builder.determineShuffleForDMLSteps()
+	}
 	applyLockTableFallback(builder)
 	if err = builder.refreshCorrelationBindings(); err != nil {
 		return nil, err
```

**File**: `pkg/sql/plan/delete_scope_test.go` (modified, +47/-0)
```diff
@@ -22,6 +22,7 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/common/moerr"
 	"github.com/matrixorigin/matrixone/pkg/container/types"
 	planpb "github.com/matrixorigin/matrixone/pkg/pb/plan"
+	statsinfo "github.com/matrixorigin/matrixone/pkg/pb/statsinfo"
 	"github.com/matrixorigin/matrixone/pkg/sql/parsers/dialect/mysql"
 	"github.com/matrixorigin/matrixone/pkg/sql/parsers/tree"
 	"github.com/stretchr/testify/require"
@@ -427,6 +428,52 @@ func TestIrregularIndexDeleteJoinIsRowScoped(t *testing.T) {
 	require.True(t, fulltextScanFiltered, "the fulltext index scan must be limited to the deleted keys")
 }
 
+func TestLegacyMultiTargetDeleteKeepsIrregularFilterLocal(t *testing.T) {
+	mock := NewMockOptimizer(true, newPlanTestProcess(t))
+	ctx := &updateIndexBuildTestContext{
+		MockCompilerContext: &mock.ctxt,
+		statsCache:          NewStatsCache(),
+		statsByID:           make(map[uint64]*statsinfo.StatsInfo),
+	}
+	for _, name := range []string{"docs_ft", "dept", catalog.FullTextIndexTableNamePrefix + "docs_ft_body"} {
+		table := mock.ctxt.tables[name]
+		require.NotNil(t, table)
+		stats := NewStatsInfo()
+		stats.TableCnt = 10_000_000
+		stats.BlockNumber = 2_048
+		for _, col := range table.Cols {
+			stats.NdvMap[col.Name] = stats.TableCnt
+			stats.SizeMap[col.Name] = uint64(stats.TableCnt * 32)
+		}
+		ctx.statsByID[table.TblId] = stats
+		ctx.statsCache.Set(table.TblId, stats)
+	}
+	stmt, err := mysql.ParseOne(t.Context(),
+		"delete d,s from constraint_test.docs_ft d join constraint_test.dept s on d.id = s.deptno", 1)
+	require.NoError(t, err)
+	t.Cleanup(stmt.Free)
+	logicPlan, err := BuildPlan(ctx, stmt, false, nil)
+	require.NoError(t, err)
+	query := logicPlan.GetQuery()
+	require.NotNil(t, query)
+
+	var hidden *planpb.Node
+	for id := range cteReachablePlanNodes(query) {
+		node := query.Nodes[id]
+		if node.NodeType == planpb.Node_TABLE_SCAN && node.TableDef != nil &&
+			node.TableDef.Name == catalog.FullTextIndexTableNamePrefix+"docs_ft_body" {
+			hidden = node
+			break
+		}
+	}
+	require.NotNil(t, hidden, "the legacy path must maintain the synchronous fulltext index")
+	if len(hidden.RuntimeFilterProbeList) > 0 {
+		require.True(t, hidden.Stats.ForceOneCN,
+			"a scan consuming an exact current-CN filter must run beside its producer")
+		require.NotEqual(t, ExecTypeAP_MULTICN, GetExecType(query, false, false))
+	}
+}
+
 func TestLegacyMultiTableDeleteNormalizesSpecialOldValues(t *testing.T) {
 	mock := NewMockOptimizer(true, newPlanTestProcess(t))
 	dept := mock.ctxt.tables["dept"]
```

**File**: `pkg/sql/plan/runtime_filter_test.go` (modified, +117/-0)
```diff
@@ -294,6 +294,123 @@ func TestRightSingleRuntimeFilterSemanticAndDeliveryContract(t *testing.T) {
 	})
 }
 
+func TestIrregularDeleteRuntimeFilterFinalizesAfterShufflePlacement(t *testing.T) {
+	t.Run("broadcast keeps producer and scan colocated", func(t *testing.T) {
+		builder := newRuntimeFilterSingleTestBuilder(t, false)
+		builder.qry.Steps = []int32{2}
+		join, scan := builder.qry.Nodes[2], builder.qry.Nodes[0]
+		join.JoinType = planpb.Node_INNER
+		join.RuntimeFilterBuildList = []*planpb.RuntimeFilterSpec{{Tag: 42, Expr: GetColExpr(scan.TableDef.Cols[0].Typ, 2, 0)}}
+		scan.RuntimeFilterProbeList = []*planpb.RuntimeFilterSpec{{Tag: 42, Expr: GetColExpr(scan.TableDef.Cols[0].Typ, 1, 0)}}
+		builder.irregularDeleteRuntimeFilters = []irregularDeleteRuntimeFilter{{scanID: 0, joinID: 2, tag: 42}}
+
+		builder.forceJoinOnOneCN(2, false)
+		builder.finalizeIrregularDeleteRuntimeFilters()
+
+		require.True(t, scan.Stats.ForceOneCN)
+		require.Len(t, scan.RuntimeFilterProbeList, 1)
+		require.Len(t, join.RuntimeFilterBuildList, 1)
+		require.NotEqual(t, ExecTypeAP_MULTICN, GetExecType(builder.qry, false, false))
+	})
+
+	t.Run("shuffle replaces scan filter with shuffle dependency", func(t *testing.T) {
+		builder := newRuntimeFilterSingleTestBuilder(t, false)
+		join, scan := builder.qry.Nodes[2], builder.qry.Nodes[0]
+		join.JoinType = planpb.Node_INNER
+		join.Stats.HashmapStats.Shuffle = true
+		join.RuntimeFilterBuildList = []*planpb.RuntimeFilterSpec{{Tag: 42}}
+		scan.RuntimeFilterProbeList = []*planpb.RuntimeFilterSpec{{Tag: 42}}
+		builder.irregularDeleteRuntimeFilters = []irregularDeleteRuntimeFilter{{scanID: 0, joinID: 2, tag: 42}}
+
+		builder.forceJoinOnOneCN(2, false)
+		builder.finalizeIrregularDeleteRuntimeFilters()
+		builder.generateRuntimeFilters(2)
+
+		require.Empty(t, scan.RuntimeFilterProbeList)
+		require.Len(t, join.RuntimeFilterBuildList, 1)
+		require.NotEqual(t, int32(42), join.RuntimeFilterBuildList[0].Tag)
+		require.Len(t, join.RuntimeFilterProbeList, 1)
+		require.Equal(t, join.RuntimeFilterBuildList[0].Tag, join.RuntimeFilterProbeList[0].Tag)
+	})
+
+	t.Run("forced multi-CN drops the scan consumer", func(t *testing.T) {
+		builder := newRuntimeFilterSingleTestBuilder(t, false)
+		join, scan := builder.qry.Nodes[2], builder.qry.Nodes[0]
+		join.JoinType = planpb.Node_INNER
+		join.RuntimeFilterBuildList = []*planpb.RuntimeFilterSpec{{Tag: 42}}
+		scan.RuntimeFilterProbeList = []*planpb.RuntimeFilterSpec{{Tag: 42}}
+		builder.irregularDeleteRuntimeFilters = []irregularDeleteRuntimeFilter{{scanID: 0, joinID: 2, tag: 42}}
+		builder.optimizerHints = &OptimizerHints{forceOneCN: 1}
+
+		builder.finalizeIrregularDeleteRuntimeFilters()
+
+		require.Empty(t, scan.RuntimeFilterProbeList)
+		require.Len(t, join.RuntimeFilterBuildList, 1)
+		require.False(t, scan.Stats.ForceOneCN)
+		require.Nil(t, join.RuntimeFilterBuildList[0].Expr)
+		require.Nil(t, join.RuntimeFilterBuildList[0].BuildExpr)
+	})
+
+	t.Run("global force multi-CN drops the scan consumer", func(t *testing.T) {
+		old := GetForceScanOnMultiCN()
+		SetForceScanOnMultiCN(true)
+		t.Cleanup(func() { SetForceScanOnMultiCN(old) })
+
+		builder := newRuntimeFilterSingleTestBuilder(t, false)
+		join, scan := builder.qry.Nodes[2], builder.qry.Nodes[0]
+		join.JoinType = planpb.Node_INNER
+		join.RuntimeFilterBuildList = []*planpb.RuntimeFilterSpec{{Tag: 42}}
+		scan.RuntimeFilterProbeList = []*planpb.RuntimeFilterSpec{{Tag: 42}}
+		builder.irregularDeleteRuntimeFilters = []irregularDeleteRuntimeFilter{{scanID: 0, joinID: 2, tag: 42}}
+
+		builder.forceJoinOnOneCN(2, false)
+		builder.finalizeIrregularDeleteRuntimeFilters()
+
+		require.Empty(t, scan.RuntimeFilterProbeList)
+		require.Len(t, join.RuntimeFilterBuildList, 1)
+		require.False(t, scan.Stats.ForceOneCN)
+		require.Equal(t, ExecTypeAP_MULTICN, GetExecType(builder.qry, false, false))
+	})
+}
+
+func TestIrregularDeleteRuntimeFilterDropsLocalConsumerForDistributedIVF(t *testing.T) {
+	query := requiredIVFPlacementPlan()
+	// Put the exact filter on an INDEX-local scan. That scan may be scheduled
+	// locally while the surrounding scalar PRE still requires multiple CNs.
+	const tag int32 = 42
+	localScan := &planpb.Node{
+		NodeId: 5, NodeType: planpb.Node_TABLE_SCAN,
+		ObjRef: query.Nodes[0].ObjRef, TableDef: query.Nodes[0].TableDef,
+		ProjectList: query.Nodes[0].ProjectList, Stats: &planpb.Stats{},
+		RuntimeFilterProbeList: []*planpb.RuntimeFilterSpec{{Tag: tag}},
+	}
+	indexJoin := &planpb.Node{
+		NodeId: 6, NodeType: planpb.Node_JOIN, JoinType: planpb.Node_INDEX,
+		Children: []int32{0, 5}, OnList: query.Nodes[4].OnList,
+		ProjectList: query.Nodes[4].ProjectList, Stats: &planpb.Stats{},
+		RuntimeFilterBuildList: []*planpb.RuntimeFilterSpec{{Tag: tag}},
+	}
+	query.Nodes = append(query.Nodes, localScan, indexJoin)
+	query.Nodes[4].Children[0] = 6
+	localScan.Stats.ForceOneCN = true
+	_, _, localScans, eligible := RequiredIVFPlacement(query)
+	require.True(t, eligi
```

**File**: `pkg/sql/plan/types.go` (modified, +3/-0)
```diff
@@ -686,6 +686,9 @@ type QueryBuilder struct {
 	irregularMaintObjRef                  *plan.ObjectRef
 	irregularMaintSkipInsert              bool
 	irregularUpdateMaints                 []irregularUpdateMaintenance
+	// These exact filters are attached before late DML shuffle/placement passes.
+	// Finalize their delivery after those passes have made the physical decision.
+	irregularDeleteRuntimeFilters []irregularDeleteRuntimeFilter
 	// queryCreated is set once createQuery has run. Irregular-index
 	// maintenance planned before it is queued for finishIrregularIndexMaintenance.
 	queryCreated bool
```

---

### Incident Patch 3: `1dfcb9cf` (2026-11-30)
**Commit Message**: fix(sql): preserve accepted INSERT IGNORE rows across constraint failures (#33528)

## What type of PR is this?

- [x] BUG
- [x] Improvement

## Which issue(s) this PR fixes:

Fixes #33521
Fixes #33522
Fixes #33523

Related to #28159 and #28238. Main already accepts the combined syntax
through #28482. #28349 fixed the original duplicate-only generated-ID
example. This PR also addresses accepted-row ID assignment for plain
`INSERT IGNORE` when an independent CHECK or FK rejects input.

## What this PR does / why we need it:

Each ignored action must either publish one valid result or leave the
last accepted row, its keys and counters intact. Previously plain insert
could omit warning 1452, an orphan could abort valid siblings, and a
failed duplicate-update CHECK could still write the rejected value.

- Evaluate the offered CHECK before arbitration. Evaluate affected
constraints on the completed, left-to-right UPDATE assignment before
publishing that image. A later proposal sees the last accepted image.
- Use the existing DEDUP operator for a primary-key-only target. The
first accepted input seeds a fresh group. Where several UNIQUE keys
compete, the existing ordered arbiter checks t

**File**: `docs/design/20260906-ordered-odku-semantics.md` (modified, +22/-1)
```diff
@@ -61,7 +61,7 @@ replays it against a stable row image and emits:
 - when action validation is required, an action-final marker and constraint
   eligibility markers.
 
-Action validation is enabled only when a changed target (including its
+For strict ODKU, action validation is enabled only when a changed target (including its
 generated-column closure) can affect CHECK, FK, or NOT NULL semantics.
 CHECK/FK/NOT NULL assertions are barriered before the action-final filter. The
 filter then reduces each key group to its final row. Constraints independent of
@@ -77,6 +77,27 @@ disabled; those states must never manufacture or consume FK metadata.
 marker uniformly to base, regular-index, irregular-index, partition, direct,
 and S3 writers.
 
+With `INSERT IGNORE`, CHECK first evaluates the offered row. On a duplicate,
+the replay operator evaluates affected CHECKs on the completed left-to-right
+assignment image. A rejected proposal leaves the preceding accepted row and
+its counters intact. A later input for the same target sees that accepted row.
+A new row publishes its unique keys only after its parent references pass.
+
+On a primary-key-only target, DEDUP already distinguishes existing rows from
+fresh groups. Only a fresh group checks offered FKs and takes its first valid
+row as the INSERT. A duplicate checks a non-null FK only when its assignment
+changes that tuple. With competing UNIQUE keys, the ordered arbiter checks the
+offered FK before publishing a fresh identity. An existing target skips that
+check, including when only a secondary UNIQUE key identified the target.
+
+For a directly comparable scalar parent primary key, the first lookup for a
+distinct tuple opens a filtered reader at the current statement snapshot and
+transaction write offset. A bounded per-execution memo retains hits and
+misses. Once the memo fills, further distinct demand builds one accounted
+parent membership set. Key representations that require canonical comparison
+use that set on first demand. The final accepted change still takes the parent
+witness lock and revalidates before storage.
+
 For tables with secondary UNIQUE constraints, the planner also emits one
 ordered target-arbitration stage before DEDUP. Each constraint contributes its
 incoming key and nullable pre-statement target identity. The stage owns one
```

**File**: `pkg/common/hashmap/iterator.go` (modified, +9/-3)
```diff
@@ -61,6 +61,14 @@ func rowHasNull(vecs []*vector.Vector, row int) bool {
 	return false
 }
 
+// KeyNeedsNaNCheck reports whether SQL equality must exclude NaN from a hash key.
+func KeyNeedsNaNCheck(oid types.T) bool {
+	// typeswitch:partial Only FLOAT, DOUBLE and these four vector encodings carry NaNs handled by the join iterator.
+	return oid == types.T_float32 || oid == types.T_float64 ||
+		oid == types.T_array_float32 || oid == types.T_array_float64 ||
+		oid == types.T_array_bf16 || oid == types.T_array_float16
+}
+
 // markNonMatchingNaNs removes non-reflexive FLOAT keys from an equality
 // hashmap without conflating them with SQL NULL. The underlying map sees a
 // zero ring value; finishNonMatchingKeys restores the non-NULL state with no
@@ -80,9 +88,7 @@ func markNonMatchingNaNs(
 			continue
 		}
 		oid := vec.GetType().Oid
-		if oid != types.T_float32 && oid != types.T_float64 &&
-			oid != types.T_array_float32 && oid != types.T_array_float64 &&
-			oid != types.T_array_bf16 && oid != types.T_array_float16 {
+		if !KeyNeedsNaNCheck(oid) {
 			continue
 		}
 
```

**File**: `pkg/container/types/testdata/typeswitch_baseline.txt` (modified, +0/-4)
```diff
@@ -2,9 +2,7 @@
 # file	function	family	count	members they miss. Fix or tag an entry, then regenerate; never add one.
 pkg/cdc/sinker_v2.go	cdcTargetColumnTypeMatches	float chain	1	T_bf16,T_float16,T_float4,T_float8
 pkg/common/hashmap/iterator.go	markNonMatchingNaNs	float	1	T_bf16,T_float16,T_float4,T_float8
-pkg/common/hashmap/iterator.go	markNonMatchingNaNs	float chain	1	T_bf16,T_float16,T_float4,T_float8
 pkg/common/hashmap/iterator.go	markNonMatchingNaNs	vector	1	T_array_float4,T_array_float8,T_array_int8,T_array_uint8
-pkg/common/hashmap/iterator.go	markNonMatchingNaNs	vector chain	1	T_array_float4,T_array_float8,T_array_int8,T_array_uint8
 pkg/common/hashmap/keycodec/keycodec.go	AppendCanonicalValue	float	1	T_bf16,T_float16,T_float4,T_float8
 pkg/common/hashmap/keycodec/keycodec.go	AppendCanonicalValue	vector	1	T_array_int8,T_array_uint8
 pkg/common/hashmap/keycodec/keycodec.go	CanonicalBytesAt	float	1	T_bf16,T_float16,T_float4,T_float8
@@ -176,8 +174,6 @@ pkg/sql/colexec/fill/fill.go	setLinearInterpolatedValue	float	1	T_bf16,T_float16
 pkg/sql/colexec/fill/fill.go	setValue	float	1	T_bf16,T_float16,T_float4,T_float8
 pkg/sql/colexec/fill/fill.go	setValue	temporal	1	T_year
 pkg/sql/colexec/group/exec2.go	GetKeyWidth	vector chain	1	T_array_float32,T_array_float4,T_array_float64,T_array_float8,T_array_int8,T_array_uint8
-pkg/sql/colexec/hashbuild/hashmap.go	hasNonReflexiveFloatKey	float chain	1	T_bf16,T_float16,T_float4,T_float8
-pkg/sql/colexec/hashbuild/hashmap.go	hasNonReflexiveFloatKey	vector chain	1	T_array_float4,T_array_float8,T_array_int8,T_array_uint8
 pkg/sql/colexec/hashjoin/join.go	asofTemporalValue	temporal	1	T_year
 pkg/sql/colexec/hashjoin/join.go	isAsofTemporalType	temporal	1	T_year
 pkg/sql/colexec/lock_range.go	SupportsTotalLockTableRange	float	1	T_bf16,T_float16,T_float4,T_float8
```

**File**: `pkg/pb/plan/collation_admission.pb.go` (modified, +48/-0)
```diff
@@ -172,6 +172,8 @@ func (v *legacyCollationVisitor) typed(owner any) (bool, error) {
 		return true, v.walkMongoScan(p)
 	case *Node:
 		return true, v.walkNode(p)
+	case *ODKUForeignKeyCheck:
+		return true, v.walkODKUForeignKeyCheck(p)
 	case *OnUpdate:
 		return true, v.walkOnUpdate(p)
 	case *OrderBySpec:
@@ -723,11 +725,24 @@ func (v *legacyCollationVisitor) walkDedupJoinCtx(p *DedupJoinCtx) error {
 	if p == nil {
 		return nil
 	}
+	if v.visited(p) {
+		return nil
+	}
 	for _, item0 := range p.UpdateColExprList {
 		if err := v.walkExpr(item0); err != nil {
 			return err
 		}
 	}
+	for _, item0 := range p.ForeignKeyChecks {
+		if err := v.walkODKUForeignKeyCheck(&item0); err != nil {
+			return err
+		}
+	}
+	for _, item0 := range p.UpdateRowChecks {
+		if err := v.walkExpr(item0); err != nil {
+			return err
+		}
+	}
 	return nil
 }
 func (v *legacyCollationVisitor) walkDefault(p *Default) error {
@@ -1102,6 +1117,9 @@ func (v *legacyCollationVisitor) walkNode(p *Node) error {
 	if p == nil {
 		return nil
 	}
+	if v.visited(p) {
+		return nil
+	}
 	for _, item0 := range p.ProjectList {
 		if err := v.walkExpr(item0); err != nil {
 			return err
@@ -1259,6 +1277,28 @@ func (v *legacyCollationVisitor) walkNode(p *Node) error {
 	}
 	return nil
 }
+func (v *legacyCollationVisitor) walkODKUForeignKeyCheck(p *ODKUForeignKeyCheck) error {
+	if p == nil {
+		return nil
+	}
+	if v.visited(p) {
+		return nil
+	}
+	if err := v.walkNode(p.ParentScan); err != nil {
+		return err
+	}
+	for _, item0 := range p.ParentKeys {
+		if err := v.walkExpr(item0); err != nil {
+			return err
+		}
+	}
+	for _, item0 := range p.ChildKeys {
+		if err := v.walkExpr(item0); err != nil {
+			return err
+		}
+	}
+	return nil
+}
 func (v *legacyCollationVisitor) walkOnUpdate(p *OnUpdate) error {
 	if p == nil {
 		return nil
@@ -1377,6 +1417,9 @@ func (v *legacyCollationVisitor) walkPreInsertUkCtx(p *PreInsertUkCtx) error {
 	if p == nil {
 		return nil
 	}
+	if v.visited(p) {
+		return nil
+	}
 	if err := v.walkType(&p.PkType); err != nil {
 		return err
 	}
@@ -1393,6 +1436,11 @@ func (v *legacyCollationVisitor) walkPreInsertUkCtx(p *PreInsertUkCtx) error {
 			return err
 		}
 	}
+	for _, item0 := range p.InsertForeignKeys {
+		if err := v.walkODKUForeignKeyCheck(&item0); err != nil {
+			return err
+		}
+	}
 	return nil
 }
 func (v *legacyCollationVisitor) walkPrepare(p *Prepare) error {
```

**File**: `pkg/sql/colexec/dedupjoin/join.go` (modified, +197/-192)
```diff
@@ -29,6 +29,7 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/container/vector"
 	"github.com/matrixorigin/matrixone/pkg/pb/plan"
 	"github.com/matrixorigin/matrixone/pkg/sql/colexec"
+	"github.com/matrixorigin/matrixone/pkg/sql/colexec/fklookup"
 	"github.com/matrixorigin/matrixone/pkg/sql/colexec/hashbuild"
 	"github.com/matrixorigin/matrixone/pkg/sql/colexec/spillutil"
 	"github.com/matrixorigin/matrixone/pkg/util/resource"
@@ -266,39 +267,39 @@ func (dedupJoin *DedupJoin) Prepare(proc *process.Process) (err error) {
 	}
 	dedupJoin.ctr.autoSpill = dedupJoin.SpillThreshold == 0
 	dedupJoin.ctr.spillThreshold = colexec.ResolveSpillThreshold(dedupJoin.SpillThreshold)
-	newEvalVectors := len(dedupJoin.ctr.vecs) == 0
-	newUpdateExecs := dedupJoin.UpdateExpressions == nil && len(dedupJoin.ctr.exprExecs) == 0 && len(dedupJoin.UpdateColExprList) > 0
-	var evalExecs, updateExecs []colexec.ExpressionExecutor
-	if newEvalVectors {
-		evalExecs, err = hashbuild.NewExpressionExecutors(
-			proc,
-			dedupJoin.Conditions[0],
-			dedupJoin.allocationAccount,
-		)
+	if len(dedupJoin.ctr.evecs) == 0 {
+		dedupJoin.ctr.evecs, err = hashbuild.NewExpressionExecutors(proc, dedupJoin.Conditions[0], dedupJoin.allocationAccount)
 		if err != nil {
 			return err
 		}
+		dedupJoin.ctr.vecs = make([]*vector.Vector, len(dedupJoin.ctr.evecs))
 	}
-	if newUpdateExecs {
-		updateExecs, err = hashbuild.NewExpressionExecutors(
-			proc,
-			dedupJoin.UpdateColExprList,
-			dedupJoin.allocationAccount,
-		)
+	if dedupJoin.UpdateExpressions == nil && len(dedupJoin.ctr.exprExecs) == 0 && len(dedupJoin.UpdateColExprList) > 0 {
+		dedupJoin.ctr.exprExecs, err = hashbuild.NewExpressionExecutors(proc, dedupJoin.UpdateColExprList, dedupJoin.allocationAccount)
 		if err != nil {
-			for _, exec := range evalExecs {
-				exec.Free()
-			}
+			dedupJoin.ctr.cleanEvalVectors()
 			return err
 		}
 	}
-	if newEvalVectors {
-		dedupJoin.ctr.vecs = make([]*vector.Vector, len(evalExecs))
-		dedupJoin.ctr.evecs = evalExecs
+	if len(dedupJoin.ctr.rowChecks) == 0 && len(dedupJoin.UpdateRowChecks) > 0 {
+		dedupJoin.ctr.rowChecks, err = hashbuild.NewExpressionExecutors(proc, dedupJoin.UpdateRowChecks, dedupJoin.allocationAccount)
+		if err != nil {
+			dedupJoin.ctr.cleanEvalVectors()
+			dedupJoin.ctr.cleanExprExecutor()
+			return err
+		}
+	}
+	if dedupJoin.CheckInsertFK && len(dedupJoin.Parents) == 0 {
+		return moerr.NewInternalError(proc.Ctx, "missing INSERT foreign-key checks")
 	}
-	if newUpdateExecs {
-		dedupJoin.ctr.exprExecs = updateExecs
+	if len(dedupJoin.Parents) > 0 && len(dedupJoin.ctr.parentChecks) == 0 {
+		mp, err := dedupJoin.stateMP(proc)
+		if err != nil {
+			return err
+		}
+		dedupJoin.ctr.parentChecks = fklookup.Bind(dedupJoin.Parents, mp, dedupJoin.allocationAccount)
 	}
+
 	return err
 }
 func (dedupJoin *DedupJoin) Call(proc *process.Process) (vm.CallResult, error) {
@@ -380,7 +381,7 @@ func (dedupJoin *DedupJoin) Call(proc *process.Process) (vm.CallResult, error) {
 				}
 			}
 			if dedupJoin.ctr.lastPos >= len(dedupJoin.ctr.buf) {
-				if dedupJoin.EmitActionRows && !ctr.finalizeDone {
+				if dedupJoin.replaysUnmatchedGroups() && !ctr.finalizeDone {
 					ctr.cleanBuf(proc)
 					ctr.lastPos = 0
 					continue
@@ -619,6 +620,32 @@ func (ctr *container) appendBuildSelectionRow(
 	return nil
 }
 
+func (dedupJoin *DedupJoin) replaysUnmatchedGroups() bool {
+	return dedupJoin.EmitActionRows || dedupJoin.CheckInsertFK
+}
+
+// Only INSERT proposals can establish a new PK group. Once a row is admitted
+// the remaining offers are duplicate updates against its accepted image.
+func (ctr *container) admitInsert(ap *DedupJoin, proc *process.Process, sel int32) (bool, error) {
+	if !ap.CheckInsertFK {
+		return true, nil
+	}
+	bat, row := ctr.batches[sel/colexec.DefaultBatchSize], int(sel%colexec.DefaultBatchSize)
+	ok, err := fklookup.Admit(ctr.parentChecks, proc, bat, row)
+	if err == nil && !ok {
+		warnMissingParent(proc)
+	}
+	return ok, err
+}
+
+func warnMissingParent(proc *process.Process) {
+	var warning process.WarningAccumulator
+	warning.SetWarningRetentionForProcess(proc)
+	warning.Add(moerr.ER_NO_REFERENCED_ROW_2, moerr.MessageOf(moerr.ErrFKNoReferencedRow2))
+	warning.Flush(proc)
+	warning.Reset()
+}
+
 // finalizeODKUActionRows emits at most one bounded batch. finalizeGroup and
 // finalizeActionIdx are the durable cursor; result rows themselves are released
 // on the next Call and are never retained for the whole build bucket.
@@ -639,13 +666,20 @@ func (ctr *container) finalizeODKUActionRows(
 	zeroSels := ctr.mp.GetSels(0)
 	for ctr.finalizeZeroIdx < len(zeroSels) {
 		sel := zeroSels[ctr.finalizeZeroIdx]
+		ctr.finalizeZeroIdx++
+		ok, err := ctr.admitInsert(ap, proc, sel)
+		if err != nil {
+			return err
+		}
+		if !ok {
+			continue
+		}
 		if err := ctr.appendBuildSelectionRow(
 			ap, ctr.rbat, sel, proc); err != nil {
 			return err
 		}
 		idx1, idx2 := sel/colexec.DefaultBatchSize, sel%colexec.
```

**File**: `pkg/sql/colexec/dedupjoin/odku_semantics_test.go` (modified, +13/-9)
```diff
@@ -25,13 +25,15 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/pb/plan"
 	"github.com/matrixorigin/matrixone/pkg/sql/colexec"
 	"github.com/matrixorigin/matrixone/pkg/testutil"
+	"github.com/matrixorigin/matrixone/pkg/vm/process"
 	"github.com/stretchr/testify/require"
 )
 
 func TestODKUAffectedRowsRules(t *testing.T) {
-	require.EqualValues(t, 2, odkuAffectedRows(true, false))
-	require.EqualValues(t, 0, odkuAffectedRows(false, false))
-	require.EqualValues(t, 1, odkuAffectedRows(false, true))
+	require.EqualValues(t, 2, updateChanged.affectedRows(false))
+	require.EqualValues(t, 0, updateUnchanged.affectedRows(false))
+	require.EqualValues(t, 1, updateUnchanged.affectedRows(true))
+	require.EqualValues(t, 0, updateRejected.affectedRows(true))
 }
 
 func TestODKUResultTrackingRecordsGeneratedAndPerActionValidity(t *testing.T) {
@@ -62,9 +64,11 @@ func TestODKUResultTrackingRecordsGeneratedAndPerActionValidity(t *testing.T) {
 		ODKUTargetAutoIncrementCol:    0,
 	}
 	ctr := &container{}
+	ctr.recordODKUAction(ap, input, 0, target, 0, updateRejected, proc)
+	require.Equal(t, process.ODKUResultSummary{}, ctr.odkuSummary)
 	ctr.recordODKUGenerated(ap, input, 0, proc)
-	ctr.recordODKUAction(ap, input, 0, target, 0, true, proc)
-	ctr.recordODKUAction(ap, input, 0, target, 0, false, proc)
+	ctr.recordODKUAction(ap, input, 0, target, 0, updateChanged, proc)
+	ctr.recordODKUAction(ap, input, 0, target, 0, updateUnchanged, proc)
 	ctr.flushODKUResult(proc)
 
 	summary := proc.GetODKUResultSummary()
@@ -408,7 +412,7 @@ func TestODKUNoOpActionRestoresImplicitColumnsImmediately(t *testing.T) {
 			defer ctr.cleanStableUpdateVecs(proc)
 			changed, err := ctr.applyUpdateExpressions(proc, []int32{0, 1}, []int32{0})
 			require.NoError(t, err)
-			require.Equal(t, tc.changed, changed)
+			require.Equal(t, tc.changed, changed == updateChanged)
 			if !tc.changed {
 				require.Same(t, storedValue, ctr.joinBat1.Vecs[0])
 				require.Same(t, storedTimestamp, ctr.joinBat1.Vecs[1], "no-op must restore implicit values immediately")
@@ -589,7 +593,7 @@ func TestODKUSequentialValuesSurviveProbeAdvance(t *testing.T) {
 
 	changed, err := ctr.applyUpdateExpressions(proc, []int32{0}, []int32{0})
 	require.NoError(t, err)
-	require.True(t, changed)
+	require.Equal(t, updateChanged, changed)
 	require.Equal(t, int32(11), vector.GetFixedAtNoTypeCheck[int32](ctr.joinBat1.Vecs[0], 0))
 	require.NotSame(t, rightValue, ctr.joinBat1.Vecs[0],
 		"the current row must not alias the next incoming VALUES vector")
@@ -600,15 +604,15 @@ func TestODKUSequentialValuesSurviveProbeAdvance(t *testing.T) {
 		"advancing the probe row must not mutate the prior logical result")
 	changed, err = ctr.applyUpdateExpressions(proc, []int32{0}, []int32{0})
 	require.NoError(t, err)
-	require.True(t, changed)
+	require.Equal(t, updateChanged, changed)
 	require.Equal(t, int32(12), vector.GetFixedAtNoTypeCheck[int32](ctr.joinBat1.Vecs[0], 0))
 
 	for value := int32(13); value < 100; value++ {
 		rightValue.CleanOnlyData()
 		require.NoError(t, vector.AppendFixed(rightValue, value, false, proc.Mp()))
 		changed, err = ctr.applyUpdateExpressions(proc, []int32{0}, []int32{0})
 		require.NoError(t, err)
-		require.True(t, changed)
+		require.Equal(t, updateChanged, changed)
 	}
 	require.LessOrEqual(t, len(ctr.stableUpdateVecs[0]), 2,
 		"replaying an arbitrarily long duplicate group must use bounded scratch vectors")
```

**File**: `pkg/sql/colexec/dedupjoin/types.go` (modified, +15/-1)
```diff
@@ -28,6 +28,7 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/container/vector"
 	"github.com/matrixorigin/matrixone/pkg/pb/plan"
 	"github.com/matrixorigin/matrixone/pkg/sql/colexec"
+	"github.com/matrixorigin/matrixone/pkg/sql/colexec/fklookup"
 	"github.com/matrixorigin/matrixone/pkg/sql/colexec/spillutil"
 	"github.com/matrixorigin/matrixone/pkg/vm"
 	"github.com/matrixorigin/matrixone/pkg/vm/message"
@@ -267,6 +268,8 @@ type container struct {
 	batchRowCount int64
 
 	exprExecs         []colexec.ExpressionExecutor
+	rowChecks         []colexec.ExpressionExecutor
+	parentChecks      []fklookup.Membership
 	updateExpressions func(*process.Process, *batch.Batch, *batch.Batch) ([]*vector.Vector, error)
 	updateSuspended   bool
 
@@ -356,6 +359,9 @@ type DedupJoin struct {
 	DedupDeleteKeepColIdxList []int32
 	UpdateColIdxList          []int32
 	UpdateColExprList         []*plan.Expr
+	UpdateRowChecks           []*plan.Expr
+	Parents                   []fklookup.Constraint
+	CheckInsertFK             bool
 	// UpdateExpressions evaluates one ordered action against its current row
 	// image. A nil result requests ExecYield without publishing that action.
 	// Results remain borrowed until the next invocation or operator cleanup.
@@ -439,7 +445,7 @@ func (dedupJoin *DedupJoin) ClearAllocationAccount(
 		return mpool.ErrAllocationAccountMismatch
 	}
 	if dedupJoin.ctr.mp != nil || dedupJoin.ctr.spillEngine != nil ||
-		len(dedupJoin.ctr.evecs) != 0 || len(dedupJoin.ctr.exprExecs) != 0 ||
+		len(dedupJoin.ctr.evecs) != 0 || len(dedupJoin.ctr.exprExecs) != 0 || len(dedupJoin.ctr.rowChecks) != 0 || len(dedupJoin.ctr.parentChecks) != 0 ||
 		dedupJoin.ctr.matched != nil || dedupJoin.ctr.captured != nil ||
 		len(dedupJoin.ctr.capturedVecs) != 0 || dedupJoin.ctr.rbat != nil ||
 		len(dedupJoin.ctr.buf) != 0 {
@@ -563,6 +569,14 @@ func (ctr *container) cleanExprExecutor() {
 		}
 	}
 	ctr.exprExecs = nil
+	for _, check := range ctr.rowChecks {
+		check.Free()
+	}
+	ctr.rowChecks = nil
+	for i := range ctr.parentChecks {
+		ctr.parentChecks[i].Free()
+	}
+	ctr.parentChecks = nil
 }
 
 func (ctr *container) cleanStableUpdateVecs(proc *process.Process) {
```

**File**: `pkg/sql/colexec/fklookup/membership.go` (added, +244/-0)
```diff
@@ -0,0 +1,244 @@
+// Copyright 2021 Matrix Origin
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
+package fklookup
+
+import (
+	"bytes"
+	"context"
+
+	"github.com/matrixorigin/matrixone/pkg/common/hashmap"
+	"github.com/matrixorigin/matrixone/pkg/common/mpool"
+	"github.com/matrixorigin/matrixone/pkg/container/batch"
+	"github.com/matrixorigin/matrixone/pkg/container/types"
+	"github.com/matrixorigin/matrixone/pkg/container/vector"
+	"github.com/matrixorigin/matrixone/pkg/pb/plan"
+	"github.com/matrixorigin/matrixone/pkg/sql/colexec"
+	"github.com/matrixorigin/matrixone/pkg/sql/colexec/hashbuild"
+	"github.com/matrixorigin/matrixone/pkg/vm/message"
+	"github.com/matrixorigin/matrixone/pkg/vm/process"
+)
+
+// Constraint is immutable across executions. Visit opens a projected
+// reader in the current transaction and releases it before returning.
+type Constraint struct {
+	Index                 int
+	Cols                  []int32
+	OfferedCols           []int32
+	ParentKeys, ChildKeys []*plan.Expr
+	PointLookup           bool
+	// A nil key visits all projected parent rows. A point visit returns at
+	// most one nonempty batch after verifying the predicate on visible rows.
+	Visit func(*process.Process, *mpool.MPool, *mpool.AllocationAccount, *vector.Vector, func(*batch.Batch) error) error
+}
+
+type Membership struct {
+	*Constraint
+	account    *mpool.AllocationAccount
+	allocation *mpool.MPool
+	index      *message.JoinMap
+	iter       hashmap.Iterator
+	child      []colexec.ExpressionExecutor
+	vecs       []*vector.Vector
+	keyRow     *batch.Batch
+	pointKeys  *vector.Vector
+	pointHits  uint64
+}
+
+// Bind creates per-statement state. Readers and indexes are opened on first demand.
+func Bind(constraints []Constraint, allocation *mpool.MPool, account *mpool.AllocationAccount) []Membership {
+	if len(constraints) == 0 {
+		return nil
+	}
+	checks := make([]Membership, len(constraints))
+	for i := range constraints {
+		checks[i] = Membership{Constraint: &constraints[i], allocation: allocation, account: account}
+	}
+	return checks
+}
+
+// Admit tests the offered tuple before a new row claims its unique keys.
+func Admit(checks []Membership, proc *process.Process, bat *batch.Batch, row int) (bool, error) {
+	for i := range checks {
+		if ok, err := checks[i].Lookup(proc, bat, row, checks[i].OfferedCols); err != nil || !ok {
+			return ok, err
+		}
+	}
+	return true, nil
+}
+
+func (p *Membership) Free() {
+	for _, e := range p.child {
+		e.Free()
+	}
+	if p.iter != nil {
+		hashmap.IteratorClearOwner(p.iter)
+	}
+	if p.index != nil {
+		p.index.Free()
+	}
+	if p.pointKeys != nil {
+		p.pointKeys.Free(p.allocation)
+	}
+	p.child, p.index, p.iter, p.vecs, p.keyRow, p.pointKeys = nil, nil, nil, nil, nil, nil
+	p.pointHits = 0
+}
+
+func (p *Membership) Lookup(proc *process.Process, bat *batch.Batch, row int, cols []int32) (bool, error) {
+	if err := context.Cause(proc.Ctx); err != nil {
+		return false, err
+	}
+	for _, pos := range cols {
+		if bat.Vecs[pos].IsNull(uint64(row)) {
+			return true, nil // MATCH SIMPLE
+		}
+	}
+	if p.index == nil && p.PointLookup {
+		key := bat.Vecs[cols[0]]
+		if p.pointKeys == nil {
+			p.pointKeys = vector.NewVec(*key.GetType(), p.allocation)
+		}
+		n := p.pointKeys.Length()
+		raw := key.GetRawBytesAt(row)
+		for i := 0; i < n; i++ {
+			if bytes.Equal(raw, p.pointKeys.GetRawBytesAt(i)) {
+				return p.pointHits&(uint64(1)<<i) != 0, nil
+			}
+		}
+		// One bit per distinct positive or negative lookup. Beyond this bounded
+		// number of storage reads a bulk statement builds the parent set once.
+		if n < 64 {
+			view, err := key.WindowByLogicalRows(row, row+1)
+			if err != nil {
+				return false, err
+			}
+			if key.GetType().IsVarlen() {
+				// Borrowed string windows retain the source batch's entire area.
+				// Serialize only this key into the storage predicate.
+				view, err = view.CloneWindow(0, 1, p.allocation)
+				if err != nil {
+					return false, err
+				}
+				defer view.Free(p.allocation)
+			}
+			found := false
+			err = p.Visit(proc, p.allocation, p.account, view, func(*batch.Batch) error {
+				found = true
+				return nil
+			})
+			if err != nil {
+				return false, err
+			}
+			if err = p.pointKeys.UnionOne(key, int64(row), p.allocation); err != nil {
+				return false, err
+			}
+			if found {
+				p.pointHits |= uint64(1) << n
+			}
+			return found, nil
+		}
+		p.pointKeys.Free(p.allocation)
+		p.pointKeys, p.pointH
```

#### Recent Merged Pull Requests:
- **PR #33551** (2026-12-01): [4.2-dev] Avoid SQL literal expansion for exact IVF PRE (@XuPeng-SH)
- **PR #33550** (2026-12-01): [4.2-dev] fix(plan): evaluate volatile index prefilters once per row (@XuPeng-SH)
- **PR #33542** (2026-11-30): ci: roll out merge-base S3 fixture checks for UT Coverage (@XuPeng-SH)
- **PR #33541** (2026-11-30): refactor(tae): replace containers.Batch with batch.BatchWithDeletes (#33337) (@fengttt)
- **PR #33540** (2026-11-30): refactor(storage): remove containers.Vectors, fastrand and mock (#33539) (@fengttt)
- **PR #33532** (2026-11-30): [4.2-dev] perf(sql): use covering index order for bounded scans (@XuPeng-SH)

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

## X. test: stabilize shutdown and embedded UT fixtures

**RULE**:
When implementing operations in `optools/ut_embedded_schedule_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b70fa4b8`: test: stabilize shutdown and embedded UT fixtures. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `optools/ut_embedded_schedule_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
  read -r _ <&9
	// The runner can spend 15 seconds waiting for the prebuild owner after
	// TERM. Leave room for fixture startup, escalation and the other owner
	// in the join case before the harness itself cancels.
	const timeout = 30 * time.Second
			out, err := scheduleHarnessWithMockTimeout(t, timeout, script, embeddedGoMock, transform, "MODE=build-cancel", "UT_PREBUILD_EMBEDDED=1", "UT_HARD_TIMEOUT=")
# Signal the parent after join_ut_owner has installed its TERM trap.
wait() {
 if (( $# == 1 && UT_TERMINATING == 0 )) && [[ "$1" == "$CLUSTER_PREBUILD_JOB_PID" ]]; then
  kill -TERM "$$"
 fi
 builtin wait "$@"
}
		out, err := scheduleHarnessWithMockTimeout(t, timeout, joinCancelScript, embeddedGoMock, joinCancelTransform, "MODE=build-cancel", "UT_PREBUILD_EMBEDDED=1", "UT_HARD_TIMEOUT=")
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
  if [[ "$MODE" == build-cancel && -n "${RUNNER_PID:-}" ]]; then
   while :; do
    if [[ -e "$CASE_DIR/join-waiting" ]]; then
     if mkdir "$CASE_DIR/term-sent" 2>/dev/null; then kill -TERM "$RUNNER_PID"; fi
    fi
    read -r -t 1 _ <&9 || true
   done
  else
   read -r _ <&9
  fi
			out, err := scheduleHarnessWithMockTransform(t, script, embeddedGoMock, transform, "MODE=build-cancel", "UT_PREBUILD_EMBEDDED=1", "UT_HARD_TIMEOUT=")
export RUNNER_PID=$$
			const anchor = `    join_ut_owner CLUSTER_PREBUILD_JOB_PID CLUSTER_PREBUILD_DRAIN_FAILED || prebuild_status=$?
`
			if strings.Count(text, anchor) != 1 {
				t.Fatalf("missing unique embedded prebuild join wait")
			}
			text = strings.Replace(text, anchor, "    : > \"$CASE_DIR/join-waiting\"\n"+anchor, 1)
		out, err := scheduleHarnessWithMockTransform(t, joinCancelScript, embeddedGoMock, joinCancelTransform, "MODE=build-cancel", "UT_PREBUILD_EMBEDDED=1", "UT_HARD_TIMEOUT=")
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b70fa4b8` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
