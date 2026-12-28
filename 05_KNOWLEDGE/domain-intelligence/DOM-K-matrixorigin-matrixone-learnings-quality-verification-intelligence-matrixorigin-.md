# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: matrixorigin-matrixone-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin-matrixone-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T15:05:56.351Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-matrixorigin-matrixone-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin-matrixone-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T15:05:56.351Z`  
> **Learning ID**: `LEARN-EVO-matrixorigin-matrixone-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), J (Search & Distribution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin-matrixone-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source**: github ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Source Version**: `39f54eb5`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-28T15:05:43.778Z  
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
> **Harvest Timestamp**: 2026-12-28T15:05:43.772Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `matrixorigin/matrixone`
- **Description**: AI-native HTAP database with Git-for-Data and built-in vector search, serving as the data and memory backbone for intelligent agents and applications.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 2078 stars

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

    if not isinstance(filename, str) or not filename:
        raise ValueError('Stage filename must be a non-empty string')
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

### Core Architecture Module: `pkg/backup/utils.go`
```
// Copyright 2023 Matrix Origin
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//	http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package backup

import (
	"context"
	"strconv"
	"strings"

	"github.com/matrixorigin/matrixone/pkg/common/moerr"
	"github.com/matrixorigin/matrixone/pkg/sql/parsers/tree"
	"github.com/matrixorigin/matrixone/pkg/version"
)

func buildInfo() string {
	infos := []string{
		"GoVersion: " + version.GoVersion,
		"BranchName: " + version.BranchName,
		"CommitID: " + version.CommitID,
		"BuildTime: " + version.BuildTime,
		"Version: " + version.Version,
	}
	return strings.Join(infos, "|")
}

// SaveLaunchConfigPath saves all config file paths for the standalone config
func SaveLaunchConfigPath(typ string, paths []string) {
	launchConfigPaths[typ] = paths
}

func getS3Config(ctx context.Context, option []string) (*s3Config, error) {
	conf := &s3Config{}
	for i := 0; i < len(option); i += 2 {
		switch strings.ToLower(option[i]) {
		case "endpoint":
			conf.endpoint = option[i+1]
		case "region":
			conf.region = option[i+1]
		case "access_key_id":
			conf.accessKeyId = option[i+1]
		case "secret_access_key":
			conf.secretAccessKey = option[i+1]
		case "bucket":
			conf.bucket = option[i+1]
		case "filepath":
			conf.filepath = option[i+1]
		case "compression":
			conf.compression = option[i+1]
		case "provider":
			conf.provider = option[i+1]
		case "role_arn":
			conf.roleArn = option[i+1]
		case "external_id":
			conf.externalId = option[i+1]
		case "format":
			format := strings.ToLower(option[i+1])
			if format != tree.CSV && format != tree.JSONLINE {
				return nil, moerr.NewBadConfigf(ctx, "the format '%s' is not supported", format)
			}
			conf.format = format
		case "jsondata":
			jsondata := strings.ToLower(option[i+1])
			if jsondata != tree.OBJECT && jsondata != tree.ARRAY {
				return nil, moerr.NewBadConfigf(ctx, "the jsondata '%s' is not supported", jsondata)
			}
			conf.jsonData = jsondata
			conf.format = tree.JSONLINE
		case "is_minio":
			isMinioData := strings.ToLower(option[i+1])
			if isMinioData != "true" && isMinioData != "false" {
				return nil, moerr.NewBadConfigf(ctx, "the is_minio '%s' is not supported", isMinioData)
			}
			if isMinioData == "true" {
				conf.isMinio = true
			} else {
				conf.isMinio = false
			}
		case "parallelism":
			parallelismData := strings.ToLower(option[i+1])
			parall, err := strconv.ParseUint(parallelismData, 10, 16)
			if err != nil {
				return nil, moerr.NewBadConfigf(ctx, "the parallelism '%s' is invalid", parallelismData)
			}
			conf.parallelism = uint16(parall)
		default:
			return nil, moerr.NewBadConfigf(ctx, "the keyword '%s' is not support", strings.ToLower(option[i]))
		}
	}
	if conf.format == tree.JSONLINE && len(conf.jsonData) == 0 {
		return nil, moerr.NewBadConfig(ctx, "the jsondata must be specified")
	}
	if len(conf.format) == 0 {
		conf.format = tree.CSV
	}
	return conf, nil
}

```

### Core Architecture Module: `pkg/bootstrap/versions/utils.go`
```
// Copyright 2021 Matrix Origin
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//	http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package versions

import (
	"time"

	"github.com/matrixorigin/matrixone/pkg/common/pubsub"
	"github.com/matrixorigin/matrixone/pkg/container/types"
	"github.com/matrixorigin/matrixone/pkg/container/vector"
	"github.com/matrixorigin/matrixone/pkg/util/executor"
)

const (
	getPubInfosSql = "select pub_name, database_name, database_id, table_list, account_list, created_time, update_time, comment from mo_catalog.mo_pubs"
)

var GetPubInfos = func(txn executor.TxnExecutor, accountId uint32, accountName string) (pubInfos []*pubsub.PubInfo, err error) {
	var exist bool
	if exist, err = CheckTableDefinition(txn, accountId, "mo_catalog", "mo_pubs"); err != nil || !exist {
		return
	}

	// select from old mo_pubs table, which located in each account
	res, err := txn.Exec(getPubInfosSql, executor.StatementOption{}.WithAccountID(accountId))
	if err != nil {
		return
	}
	defer res.Close()

	res.ReadRows(func(rows int, cols []*vector.Vector) bool {
		for i := 0; i < rows; i++ {
			var pubInfo pubsub.PubInfo
			pubInfo.PubAccountName = accountName
			pubInfo.PubName = cols[0].GetStringAt(i)
			pubInfo.DbName = cols[1].GetStringAt(i)
			pubInfo.DbId = vector.GetFixedAtWithTypeCheck[uint64](cols[2], i)
			pubInfo.TablesStr = cols[3].GetStringAt(i)
			pubInfo.SubAccountsStr = cols[4].GetStringAt(i)
			pubInfo.CreateTime = vector.GetFixedAtWithTypeCheck[types.Timestamp](cols[5], i).String2(time.Local, cols[5].GetType().Scale)
			if !cols[6].IsNull(uint64(i)) {
				pubInfo.UpdateTime = vector.GetFixedAtWithTypeCheck[types.Timestamp](cols[6], i).String2(time.Local, cols[6].GetType().Scale)
			}
			pubInfo.Comment = cols[7].GetStringAt(i)
			pubInfos = append(pubInfos, &pubInfo)
		}
		return true
	})
	return
}

// GetAllPubInfos returns map[pubAccountName#pubName] -> pubInfo
var GetAllPubInfos = func(txn executor.TxnExecutor, accNameInfoMap map[string]*pubsub.AccountInfo) (map[string]*pubsub.PubInfo, error) {
	allPubInfos := make(map[string]*pubsub.PubInfo)
	for _, accountInfo := range accNameInfoMap {
		pubInfos, err := GetPubInfos(txn, uint32(accountInfo.Id), accountInfo.Name)
		if err != nil {
			return nil, err
		}

		for _, pubInfo := range pubInfos {
			allPubInfos[accountInfo.Name+"#"+pubInfo.PubName] = pubInfo
		}
	}
	return allPubInfos, nil
}

```

### Core Architecture Module: `pkg/catalog/secondary_index_utils.go`
```
// Copyright 2023 Matrix Origin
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

package catalog

import (
	"fmt"
	"sort"
	"strconv"
	"strings"

	"github.com/matrixorigin/matrixone/pkg/common/moerr"
	"github.com/matrixorigin/matrixone/pkg/sql/parsers/tree"
	"github.com/matrixorigin/matrixone/pkg/util/json"
	"github.com/matrixorigin/matrixone/pkg/vectorindex/metric"
)

// Index Algorithm names
const (
	MoIndexDefaultAlgo   = tree.INDEX_TYPE_INVALID   // used by UniqueIndex or default SecondaryIndex
	MoIndexBTreeAlgo     = tree.INDEX_TYPE_BTREE     // used for Mocking MySQL behaviour.
	MoIndexRTreeAlgo     = tree.INDEX_TYPE_RTREE     // used for Spatial Index on GEOMETRY columns
	MoIndexIvfFlatAlgo   = tree.INDEX_TYPE_IVFFLAT   // used for IVF flat index on Vector/Array columns
	MOIndexMasterAlgo    = tree.INDEX_TYPE_MASTER    // used for Master Index on VARCHAR columns
	MOIndexFullTextAlgo  = tree.INDEX_TYPE_FULLTEXT  // used for Fulltext Index on VARCHAR columns
	MoIndexHnswAlgo      = tree.INDEX_TYPE_HNSW      // used for HNSW Index on Vector/Array columns
	MoIndexCagraAlgo     = tree.INDEX_TYPE_CAGRA     // used for CAGRA Index on Vector/Array columns
	MoIndexIvfpqAlgo     = tree.INDEX_TYPE_IVFPQ     // used for IVFPQ Index on Vector/Array columns
	MoIndexFullText2Algo = tree.INDEX_TYPE_FULLTEXT2 // CREATE FULLTEXT2 INDEX: WAND positional engine on TEXT/VARCHAR columns
)

// ToLower is used for before comparing AlgoType and IndexAlgoParamOpType. Reason why they are strings
//  1. Changing AlgoType from string to Enum will break the backward compatibility.
//     "panic: Unable to find target column from predefined table columns"
//  2. IndexAlgoParamOpType is serialized and stored in the mo_indexes as JSON string.
func ToLower(str string) string {
	return strings.ToLower(strings.TrimSpace(str))
}

// IsNullIndexAlgo is used to skip printing the default "" index algo in the restoreDDL and buildShowCreateTable
func IsNullIndexAlgo(algo string) bool {
	_algo := ToLower(algo)
	return _algo == MoIndexDefaultAlgo.ToString()
}

// IsRegularIndexAlgo are indexes which will be handled by regular index flow, ie the one where
// we have one hidden table.
func IsRegularIndexAlgo(algo string) bool {
	_algo := ToLower(algo)
	return _algo == MoIndexDefaultAlgo.ToString() || _algo == MoIndexBTreeAlgo.ToString() || _algo == MoIndexRTreeAlgo.ToString()
}

func IsRTreeIndexAlgo(algo string) bool {
	_algo := ToLower(algo)
	return _algo == MoIndexRTreeAlgo.ToString()
}

func IsIvfIndexAlgo(algo string) bool {
	_algo := ToLower(algo)
	return _algo == MoIndexIvfFlatAlgo.ToString()
}

func IsMasterIndexAlgo(algo string) bool {
	_algo := ToLower(algo)
	return _algo == MOIndexMasterAlgo.ToString()
}

func IsFullTextIndexAlgo(algo string) bool {
	_algo := ToLower(algo)
	return _algo == MOIndexFullTextAlgo.ToString()
}

// IsFullText2IndexAlgo reports the distinct WAND positional fulltext engine
// (CREATE FULLTEXT2 INDEX). It is a separate algo from classic fulltext so its
// plugin hooks stay static; query routing / MATCH detection treat both.
func IsFullText2IndexAlgo(algo string) bool {
	_algo := ToLower(algo)
	return _algo == MoIndexFullText2Algo.ToString()
}

// ------------------------[START] IndexAlgoParams------------------------
const (
	MaxIVFProbeLimit        = 80000
	IndexAlgoParamLists     = "lists"
	IndexAlgoParamOpType    = "op_type"
	HnswM                   = "m"
	HnswEfConstruction      = "ef_construction"
	HnswEfSearch            = "ef_search"
	Async                   = "async"
	AutoUpdate              = "auto_update"
	Day                     = "day"
	Hour                    = "hour"
	Second                  = "second"
	DistributionMode        = "distribution_mode"
	Quantization            = "quantization"
	BitsPerCode             = "bits_per_code"
	IntermediateGraphDegree = "intermediate_graph_degree"
	GraphDegree             = "graph_degree"
	ITopkSize               = "itopk_size"
	// IncludedColumns persists INCLUDE metadata inside algo_params. Consumers
	// prefer plan.IndexDef.IncludedColumns when present and fall back to this key
	// for catalog-loaded definitions.
	IncludedColumns = "included_columns"

	// Index-defining build params, settable as CREATE INDEX options (parsed by
	// each plugin's ParamsFromTree). Written into flat algo_params only when
	// explicitly specified, read back by the build path (table functions /
	// sync), and rendered by IndexParamsToStringList for SHOW CREATE.
	IndexAlgoParamKmeansTrainPercent  = "kmeans_train_percent"
	IndexAlgoParamKmeansMaxIteration  = "kmeans_max_iteration"
	IndexAlgoParamMaxIndexCapacity    = "max_index_capacity"
	IndexAlgoParamQuantizerTrainLimit = "quantizer_train_limit"

	// IndexAlgoParamMaxBadRecords is the number of source rows an index may leave out because
	// it cannot store them. Recorded only when specified; absence means 0.
	IndexAlgoParamMaxBadRecords = "max_bad_records"

	// IndexAlgoParamMaxPostingsCapacity (fulltext2): max postings (term occurrences)
	// per built segment. Bounds per-segment build memory regardless of doc size —
	// max_index_capacity (docs) is a poor memory proxy since a doc can hold one token
	// or tens of thousands. A segment seals on whichever cap (docs OR postings) is hit
	// first. Recorded only when explicitly specified; absence ⇒ DefaultPostingCapacity.
	IndexAlgoParamMaxPostingsCapacity = "max_postings_capacity"

	// IndexAlgoParamJSONIncludeKeys (fulltext2, parser=json): "false" ⇒ index leaf
	// VALUES only, the pre-tuple behaviour. Absent ⇒ "true": the json word breaker
	// indexes each leaf as a (tag, value) tuple so a key/value association is one
	// searchable term.
	IndexAlgoParamJSONIncludeKeys = "include_keys"

	// IndexAlgoParamPositionFree (fulltext2): "true" ⇒ build a position-free index
	// (bag-of-words retrieval only, ~half the footprint; the FST term dict is kept).
	// Recorded only when POSITION_FREE=TRUE; absence ⇒ positional (phrase-capable).
	IndexAlgoParamPositionFree = "position_free"

	// IndexAlgoParamTokenFilter (fulltext2): the comma-separated token_filter analyzer
	// chain (currently only "stop"), applied symmetrically at build/CDC/query so a
	// dropped token (stopword) never breaks a query for it. Recorded only when set.
	IndexAlgoParamTokenFilter = "token_filter"

	IndexAlgoParamKeyPartOrder = "key_part_order"
	// IndexAlgoParamPrefixLengths is the legacy, delimiter-separated encoding.
	// It remains readable for metadata written by older versions.
	IndexAlgoParamPrefixLengths = "prefix_lengths"
	// IndexAlgoParamPrefixLengthsV2 stores a JSON object in a string value.
	// Unlike the legacy colon/comma-separated value, it can represent every
	// legal quoted column name without ambiguity.
	IndexAlgoParamPrefixLengthsV2 = "prefix_lengths_v2"

	// IndexAlgoParamVersion selects the index engine version. Currently fulltext
	// only: unset/1 = classic SQL engine, 2 = WAND-based fulltext v2. The fulltext
	// plugin routes each hook to the matching engine by this value.
	IndexAlgoParamVersion = "version"
)

func ParseIncludeColumnsValue(raw string) ([]string, error) {
	raw = strings.TrimSpace(raw)
	if raw == "" {
		return nil, nil
	}

	if strings.HasPrefix(raw, "[") {
		var cols []string
		if err := json.Unmarshal([]byte(raw), &cols); err == nil {
			return cols, nil
		}
	}

	parts := strings.Split(raw, ",")
	cols := make([]string, 0, len(parts))
	for _, part := range parts {
		part = strings.TrimSpace(part)
		if part == "" {
			continue
		}
		cols = append(cols, part)
	}
	if len(cols) == 0 {
		return nil, nil
	}
	return cols, nil
}

// IncludeColumnsFromIndexParams returns the INCLUDE columns of an index's algo-params
// JSON (the IncludedColumns key, or the historical "include_columns").
func IncludeColumnsFromIndexParams(indexParams string) ([]string, error) {
	if indexParams == "" {
		return nil, nil
	}
	var params map[string]json.RawMessage
	if err := json.Unmarshal([]byte(indexParams), &params); err != nil {
		return nil, err
	}
	value, ok := params[IncludedColumns]
	if !ok {
		value, ok = params["include_columns"]
	}
	if !ok {
		return nil, nil
	}
	var raw string
	if err := json.Unmarshal(value, &raw); err != nil {
		return nil, err
	}
	return ParseIncludeColumnsValue(raw)
}

// MarshalIncludeColumnsValue encodes INCLUDE column names without losing
// commas or leading/trailing whitespace that are valid inside quoted SQL
// identifiers. ParseIncludeColumnsValue retains support for the historical
// comma-separated representation when catalog metadata is reloaded.
func MarshalIncludeColumnsValue(cols []string) (string, error) {
	if len(cols) == 0 {
		return "", nil
	}
	encoded, err := json.Marshal(cols)
	if err != nil {
		return "", err
	}
	return string(encoded), nil
}

/* 1. ToString Functions */

// IndexParamsToStringList used by buildShowCreateTable and restoreDDL
// Eg:- "LIST = 10 op_type 'vector_l2_ops'"
// NOTE: don't set default values here as it is used by SHOW and RESTORE DDL.
func IndexParamsToStringList(indexParams string) (string, error) {
	result, err := IndexParamsStringToMap(indexParams)
	if err != nil {
		return "", err
	}

	res := ""
	if val, ok := result[IndexAlgoParamLists]; ok {
		res += fmt.Sprintf(" %s = %s ", IndexAlgoParamLists, val)
	}

	if val, ok := result[HnswM]; ok {
		res += fmt.Sprintf(" %s = %s ", HnswM, val)
	}

	if val, ok := result[HnswEfConstruction]; ok {
		res += fmt.Sprintf(" %s = %s ", HnswEfConstruction, val)
	}

	if val, ok := result[HnswEfSea
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #36072** (2026-12-25): **mo-diag show_table_stats undercounts NULL cells for multi-column objects**
  *Symptoms*: ## Actual behavior The CLI `show_table_stats` hierarchical detail and physical-index summary paths scan per-column object metadata, then retain only the first column per object. This correctly avoids double-counting object rows and bytes but discards later columns' NULL counts. Main tables, tombstones, and physical index entries can therefore report smaller counts than the SDK's correctly aggregated metadata results.  ## Verified ordinary business scenario With controlled catalog rows for a table's two-column objects, actual CLI output is 1 NULL cell instead of 6 for the main table, 1 instead of 5 for the physical index, and 0 instead of 2 for each tombstone source. Each source includes an object with the same name; row counts and sizes must still be counted once per object, independently per source.  ## Expected / acceptance Correct per-column NULL sums in detailed object lines and summary modes (`-a -d`, `-a`, `-i ix -t`), without double-counting rows or bytes; preserve single-column controls. This is a CLI presentation aggregation issue, distinct from the correctly aggregated SDK API covered in #36056 and the server metadata issue #31045.  Reproduced via actual CLI and MetadataManager with controlled DBAPI/catalog rows on main `32b2e1cd`: 3 new multi-column assertions fail, 3 controls pass; simple local fix yields 17/17 relevant tests including clean replay. No live MatrixOne instance or full CI tested locally.  LW授权的智能体Aurora

- **Issue #35993** (2026-12-24): **[Bug]: Nested query observer callbacks overwrite outer SDK execution timing**
  *Symptoms*: ## Problem When an SDK query has an active measurement and a nested client query invokes a query-observer callback, a further query made by that callback is intentionally not observed recursively. However, its engine timing listeners can still update the outer active measurement. This overwrites the outer query phase timing, reporting materially incorrect latency to the application observer.  ## Reproduction and expected behavior Use two independent temporary SQLite engines and actual `Client.execute` SELECT entry points under a deterministic clock. Client A's engine callback executes Client B's query; B's observer executes another query. The outer measurement should reflect the full elapsed 28 time units, not the nested callback's 3; both normal and raising observer callbacks should preserve outer timing, suppress recursive observation, and leave subsequent independent queries with clean timing. Database result values should be unchanged.  ## Verification On exact main `e72a5f5292ac705c3ae154494607d946b6d912aa`, two new regressions fail (3 vs 28). Candidate isolates callback work from the outer measurement context and restores it in `finally`; both pass and independent replay passes. Eight related tests pass, existing async cancellation scenario separately passed. Local tests use actual SDK execute logic with SQLite, not a live MatrixOne server or full SDK CI. Checked 90 open PR file lists, no source/test overlap. Related original functionality #30068; exact source/test owne
  **Post-Mortem & Fix Analysis**:
  > Closure verification: #36004 merged to `main` at `6af24c820054a1e31531c2c16fc1bb068a36f871` (final head `facd51b51bb932083017c54bba56d0f5550bd5aa`). Current/merged `_telemetry.py` `6303713f50c699d4891e5add1d25fe86302a8b1b` and `test_telemetry_outcomes.py` `3a22ef4e00948f9691bfc63c11d5a6e2e68af035` are byte-identical to the original tested #35995. Its two SQLite/deterministic-clock regressions pass (normal and raising nested observers, 28 time units, result and clean scope preserved), with clean replay and eight related tests. Maintainer replayed original SDK tests on both SQLAlchemy versions; final official eight offline compatibility jobs and Required passed, including all `tests/offline` contracts. Original acceptance uses local SQLite, not live MatrixOne. Closing as completed.  LW授权的智能体Aurora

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

### Incident Patch 1: `102895e3` (2026-12-28)
**Commit Message**: fix(txn): refresh admission cutoff after abort barrier and install barrier synchronously (#36548)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

issue #36529
Related to #35405, #35481, #36486, #36487

## What this PR does / why we need it:

### Root Cause
In [CI run 52157218578 / job
161281582125](https://github.com/matrixorigin/matrixone/actions/runs/52157218578/job/161281582125)
(`TestIssue35405LockserviceFencingIsolation`), the recovery transaction
failed inside `txnClient.New()` with `cannot commit a orphan transaction
on invalid cn` joined with `transaction error: update txn snapshot`,
even though it waited behind `waitMarkAllActiveAbortedC` until
`service.Resume()` completed and Round 2 logged `abortedCount: 0`:
1. **Stale pre-barrier `createAt` self-aborts post-`Resume`
transactions**: `newTxnOperator` / `initForRestart`
(`pkg/txn/client/operator.go`) stamped `op.reset.createAt = time.Now()`
before `doCreateTxn` waited on `waitMarkAllActiveAbortedC` (or
`pausedC`). When a concurrent in-flight commit from the same fence wave
(`delete from m

**File**: `pkg/tests/issues/issue_test.go` (modified, +0/-6)
```diff
@@ -1009,12 +1009,6 @@ func TestIssue35405LockserviceFencingIsolation(t *testing.T) {
 		require.ErrorAs(t, longErr, &longCodeErr, "long SQL returned %v", longErr)
 		require.Equal(t, moerr.ErrCannotCommitOnInvalidCN, longCodeErr.ErrorCode())
 
-		// The abort worker can cancel SQL while pending commits still keep the
-		// CN fenced. Wait for TN to clear the fence before starting a new txn.
-		require.Eventually(t, func() bool {
-			return !allocator.HasInvalidService(lockSID)
-		}, 10*time.Second, 10*time.Millisecond, "TN did not clear the fence for %s", lockSID)
-
 		// Post-Resume admission must succeed, and re-inserting key 0 proves the
 		// interrupted long txn rolled back its workspace and released its row lock.
 		err = exec.ExecTxn(ctx, func(txn executor.TxnExecutor) error {
```

**File**: `pkg/txn/client/client.go` (modified, +179/-81)
```diff
@@ -229,9 +229,10 @@ type txnClientLifecycle struct {
 // txnOperator pointers are reused by RestartTxn, so a pointer alone is not a
 // sufficient identity for work that is collected now and applied later.
 type activeTxnGeneration struct {
-	op       *txnOperator
-	txnID    string
-	createAt time.Time
+	op         *txnOperator
+	generation uint64
+	txnID      string
+	createAt   time.Time
 }
 
 func (g activeTxnGeneration) tryMarkAborted(reason error) (marked, retry bool) {
@@ -241,7 +242,7 @@ func (g activeTxnGeneration) tryMarkAborted(reason error) (marked, retry bool) {
 		// and needs the invalid-service fence to remain in effect.
 		return false, true
 	}
-	return g.op.markAbortedAndUnlock(g.txnID, g.createAt, reason), false
+	return g.op.markAbortedAndUnlock(g.generation, g.txnID, g.createAt, reason), false
 }
 
 type abortObservation struct {
@@ -310,6 +311,13 @@ type txnClient struct {
 		// FIFO queue for ready to active txn
 		waitActiveTxns            activeTxnQueue
 		waitMarkAllActiveAbortedC chan struct{}
+		// Monotonic admission/abort cutoffs guarded by client.mu so that
+		// transactions admitted after an abort barrier clears never compare
+		// older than pre-Resume observations, and transactions admitted before
+		// a barrier is installed always compare older than that observation.
+		lastAdmittedAt  time.Time
+		lastAbortCutoff time.Time
+		handledAbortAt  time.Time
 	}
 
 	// abortC only carries wakeups. latestAbortObservation retains the newest invalid-CN
@@ -350,7 +358,7 @@ func (client *txnClient) addActiveTxn(op *txnOperator) {
 // latestAbortObservation is already visible here and the creator marks op itself.
 func (client *txnClient) markTxnAbortedIfObserved(op *txnOperator) {
 	if observation := client.atomic.latestAbortObservation.Load(); observation != nil &&
-		op.reset.createAt.Before(observation.at) {
+		op.reset.admittedAt.Before(observation.at) {
 		op.markAbortedIfGeneration(string(op.reset.txnID), op.reset.createAt, observation.err)
 	}
 }
@@ -425,11 +433,12 @@ func (client *txnClient) collectActiveTxnGenerationsBefore(
 		shard := &client.activeTxns[i]
 		shard.RLock()
 		for txnID, op := range shard.txns {
-			if op.reset.createAt.Before(cutoff) {
+			if op.reset.admittedAt.Before(cutoff) {
 				generations = append(generations, activeTxnGeneration{
-					op:       op,
-					txnID:    txnID,
-					createAt: op.reset.createAt,
+					op:         op,
+					generation: op.generation.Load(),
+					txnID:      txnID,
+					createAt:   op.reset.createAt,
 				})
 			}
 		}
@@ -1179,6 +1188,11 @@ func (client *txnClient) waitForReadyLocked(
 			case <-pausedC:
 			}
 			client.mu.Lock()
+			// A fence may have appeared while paused. Waiting for it can
+			// drop client.mu again, so the loop must also recheck pause.
+			if err := client.waitMarkAllActiveAbortedLocked(ctx); err != nil {
+				return err
+			}
 			client.logger.Warn("txn client is in ready state",
 				zap.String("txn ID", hex.EncodeToString(txnID)))
 		}
@@ -1233,6 +1247,14 @@ func (client *txnClient) tryOpenAdmittedTxn(ctx context.Context, op *txnOperator
 // openReadyTxnLocked consumes client.mu and performs the sole admission
 // transition, shared by ordinary creation and the proven non-waiting path.
 func (client *txnClient) openReadyTxnLocked(op *txnOperator) {
+	now := time.Now()
+	if !client.mu.lastAbortCutoff.IsZero() && !now.After(client.mu.lastAbortCutoff) {
+		now = client.mu.lastAbortCutoff.Add(time.Nanosecond)
+	}
+	op.reset.admittedAt = now
+	if now.After(client.mu.lastAdmittedAt) {
+		client.mu.lastAdmittedAt = now
+	}
 
 	if !op.opts.options.UserTxn() ||
 		client.mu.users < client.maxActiveTxn {
@@ -1262,14 +1284,11 @@ func (client *txnClient) closeTxn(ctx context.Context, txnOp TxnOperator, event
 	txn := event.Txn
 	key := string(txn.ID)
 
-	// markAllActiveTxnAborted only sends a non-blocking signal to abortC and
-	// does not touch client.mu, so no need to hold the lock here. Holding it
-	// on every close caused heavy mutex contention under high-concurrency
-	// autocommit workloads (sysbench point_select 1000vu). Preserve the
-	// original signal-before-remove ordering. The abort signal is
-	// asynchronous, so correctness does not rely on the closing txn being
-	// observed by the later active-txn traversal. removeActiveTxn uses its
-	// own sharded lock.
+	// Normal closes skip client.mu here to avoid hot-path contention under
+	// high-concurrency autocommit workloads. Only a genuine non-locally-aborted
+	// invalid-CN commit enters markAllActiveTxnAborted, which installs the
+	// admission barrier under client.mu before removing the trigger txn from
+	// activeTxns so new admissions cannot slip past the fence before Resume.
 	if moerr.IsMoErrCode(event.Err, moerr.ErrCannotCommitOnInvalidCN) &&
 		!event.LocallyAborted {
 		serviceID := txn.LockService
@@ -1367,10 +1386,13 @@ func (client *txnClient) releaseUserTxnLocked() []*txnOperator {
 	if client.mu.users < 0 {
 		panic("BUG: 
```

**File**: `pkg/txn/client/client_test.go` (modified, +492/-14)
```diff
@@ -1433,7 +1433,7 @@ func TestAbortScanDoesNotCancelCommittedSQL(t *testing.T) {
 
 				// The scan observes a live transaction, but delivers the fence
 				// after commit and before the frontend releases its own token.
-				cutoff := op.(*txnOperator).reset.createAt.Add(time.Nanosecond)
+				cutoff := op.(*txnOperator).reset.admittedAt.Add(time.Nanosecond)
 				collected := client.collectActiveTxnGenerationsBefore(cutoff)
 				require.Len(t, collected, 1)
 				commitCtx := WithRunSQLSkipToken(sqlCtx, token)
@@ -1471,7 +1471,7 @@ func TestAbortScanDoesNotMarkRestartedGeneration(t *testing.T) {
 		// generation, then delay the mutation until the same operator pointer has
 		// been reused by RestartTxn.
 		collected := client.collectActiveTxnGenerationsBefore(
-			old.reset.createAt.Add(time.Nanosecond))
+			old.reset.admittedAt.Add(time.Nanosecond))
 		require.Len(t, collected, 1)
 		require.Same(t, old, collected[0].op)
 
@@ -2843,7 +2843,199 @@ func TestWaitAbortMarked(t *testing.T) {
 	require.NoError(t, tc.openTxn(context.Background(), op))
 }
 
+type fixedTxnIDGenerator struct {
+	id []byte
+}
+
+func (g fixedTxnIDGenerator) Generate() []byte {
+	return append([]byte(nil), g.id...)
+}
+
 func TestDirectAdmissionPublishedAfterAbortScanIsMarked(t *testing.T) {
+	runtime.SetupServiceBasedRuntime("", runtime.DefaultRuntime())
+	targetID := []byte("direct-admission-race-txn")
+	tc := NewTxnClient("", newTestTxnSender())
+	defer func() { require.NoError(t, tc.Close()) }()
+	tc.Resume()
+	client := tc.(*txnClient)
+	client.generator = fixedTxnIDGenerator{id: targetID}
+
+	// Park the creator strictly between openReadyTxnLocked (which releases
+	// client.mu and records the admission cutoff) and addActiveTxn (which
+	// publishes op into its shard). Storing latestAbortObservation while the
+	// shard is locked without waking the worker isolates the creator-side
+	// markTxnAbortedIfObserved handshake.
+	targetShard := client.getActiveTxnShard(string(targetID))
+	targetShard.Lock()
+	unlocked := false
+	defer func() {
+		if !unlocked {
+			targetShard.Unlock()
+		}
+	}()
+
+	resultC := make(chan txnCreateResult, 1)
+	go func() {
+		created, err := tc.New(context.Background(), timestamp.Timestamp{}, WithUserTxn())
+		resultC <- txnCreateResult{op: created, err: err}
+	}()
+
+	require.Eventually(t, func() bool {
+		client.mu.RLock()
+		defer client.mu.RUnlock()
+		return client.mu.users == 1
+	}, 5*time.Second, time.Millisecond)
+
+	reason := moerr.NewCannotCommitOnInvalidCNNoCtx()
+	client.mu.RLock()
+	cutoff := client.mu.lastAdmittedAt.Add(time.Nanosecond)
+	client.mu.RUnlock()
+	client.atomic.latestAbortObservation.Store(&abortObservation{
+		at:  cutoff,
+		err: reason,
+	})
+
+	targetShard.Unlock()
+	unlocked = true
+
+	var result txnCreateResult
+	select {
+	case result = <-resultC:
+	case <-time.After(5 * time.Second):
+		t.Fatal("direct admission did not finish after shard unlock")
+	}
+	require.Error(t, result.err)
+	var abortErr *moerr.Error
+	require.ErrorAs(t, result.err, &abortErr)
+	require.Equal(t, moerr.ErrCannotCommitOnInvalidCN, abortErr.ErrorCode())
+	require.Nil(t, result.op)
+	require.Zero(t, client.atomic.activeTxnCount.Load())
+	client.mu.RLock()
+	users := client.mu.users
+	client.mu.RUnlock()
+	require.Zero(t, users)
+}
+
+type admissionWaitContext struct {
+	context.Context
+	waits chan struct{}
+}
+
+func (c *admissionWaitContext) Done() <-chan struct{} {
+	select {
+	case c.waits <- struct{}{}:
+	default:
+	}
+	return c.Context.Done()
+}
+
+func TestPausedAdmissionRechecksAbortBarrier(t *testing.T) {
+	for _, entry := range []string{"New", "RestartTxn", "GetLatestSnapshot"} {
+		t.Run(entry, func(t *testing.T) {
+			RunTxnTests(func(tc TxnClient, _ rpc.TxnSender) {
+				ctx, cancel := context.WithTimeout(t.Context(), 5*time.Second)
+				defer cancel()
+				client := tc.(*txnClient)
+				var reusable TxnOperator
+				if entry == "RestartTxn" {
+					var err error
+					reusable, err = client.New(ctx, timestamp.Timestamp{})
+					require.NoError(t, err)
+					require.NoError(t, reusable.Rollback(ctx))
+				}
+				service := &blockingResumeLockService{entered: make(chan struct{}), release: make(chan struct{})}
+				release := sync.OnceFunc(func() { close(service.release) })
+				defer release()
+				client.lockService = service
+				client.Pause()
+				waitCtx := &admissionWaitContext{Context: ctx, waits: make(chan struct{}, 1)}
+				done := make(chan txnCreateResult, 1)
+				go func() {
+					var op TxnOperator
+					var err error
+					switch entry {
+					case "New":
+						op, err = client.New(waitCtx, timestamp.Timestamp{}, WithTxnMode(txn.TxnMode_Optimistic))
+					case "RestartTxn":
+						op, err = client.RestartTxn(waitCtx, reusable, timestamp.Timestamp{}, WithTxnMode(txn.TxnMode_Optimistic))
+					case "GetLatestSnapshot":
+						_, err = client.GetLatestSnapshot(waitCtx, timestamp.Timestamp{})
+					}
+					done <- txnCreateResult{op: op, err: err}
+				}()
+				select {
+			
```

**File**: `pkg/txn/client/operator.go` (modified, +16/-5)
```diff
@@ -270,6 +270,7 @@ type txnOperator struct {
 	lockService         lockservice.LockService
 	timestampWaiter     TimestampWaiter
 	terminalCall        atomic.Uint32
+	generation          atomic.Uint64
 	catalogReadRevision atomic.Uint64
 
 	// Published snapshot writes hold both mu and snapshotMu. GC reads
@@ -305,6 +306,7 @@ type txnOperator struct {
 		waiter                             *activeTxnWaiter
 		waitActiveCost                     time.Duration
 		createAt                           time.Time
+		admittedAt                         time.Time // Abort cutoff set under client.mu before queue or shard publication.
 		commitAt                           time.Time
 		createTs                           timestamp.Timestamp
 		cannotCleanWorkspace               atomic.Bool
@@ -745,6 +747,7 @@ func (tc *txnOperator) initWithRunSQLGate(
 
 	tc.initReset(sealRunSQL)
 	tc.initProtectedFields(sealRunSQL)
+	tc.generation.Add(1)
 	tc.catalogReadRevision.Add(1)
 
 	tc.mu.txn = txnMeta
@@ -771,6 +774,7 @@ func (tc *txnOperator) initReset(sealRunSQL bool) {
 	tc.reset.waiter = nil
 	tc.reset.waitActiveCost = 0
 	tc.reset.createAt = time.Time{}
+	tc.reset.admittedAt = time.Time{}
 	tc.reset.commitAt = time.Time{}
 	tc.reset.createTs = timestamp.Timestamp{}
 	tc.reset.cannotCleanWorkspace.Store(false)
@@ -2710,14 +2714,21 @@ func (tc *txnOperator) markAbortedIfGeneration(
 	reason error,
 ) bool {
 	tc.mu.Lock()
-	return tc.markAbortedAndUnlock(txnID, createAt, reason)
+	return tc.markAbortedAndUnlock(tc.generation.Load(), txnID, createAt, reason)
 }
 
-func (tc *txnOperator) markAbortedAndUnlock(txnID string, createAt time.Time, reason error) bool {
+func (tc *txnOperator) markAbortedAndUnlock(
+	generation uint64,
+	txnID string,
+	createAt time.Time,
+	reason error,
+) bool {
 	// A skipped SQL token can outlive commit. A delayed scan must not
-	// cancel that statement after the transaction has closed.
-	if tc.mu.closed || tc.opts.options.ReadOnly() || string(tc.reset.txnID) != txnID ||
-		!tc.reset.createAt.Equal(createAt) {
+	// cancel that statement after the transaction has closed. Checking
+	// generation under tc.mu first also prevents a stale worker from reading
+	// reset fields of a restarted generation before openReadyTxnLocked finishes.
+	if tc.mu.closed || tc.opts.options.ReadOnly() || tc.generation.Load() != generation ||
+		string(tc.reset.txnID) != txnID || !tc.reset.createAt.Equal(createAt) {
 		tc.mu.Unlock()
 		return false
 	}
```

---

### Incident Patch 2: `5ab8a9e3` (2026-12-28)
**Commit Message**: [main] fix(disttae): publish oversized table inserts as block-local workspace entries (#36531)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Refs #36369, #36221

## What this PR does / why we need it:

An ordered UPDATE of 8,193 rows followed by INSERT INTO audit_rows
SELECT * FROM t in the same transaction persisted just 8,192 rows on
main de6410b288. The missing ID was 1. An in-memory entry could span two
blocks and reuse row offset zero.

Split oversized table inserts into owned block-sized workspace entries
using main's workspace pool. Prepare the entire set before publishing
under the transaction lock. Leave ordinary single-block writes on their
existing path. No change to the persistent format.

On a local build including the other independent forward ports, the
in-transaction read and the committed audit table both had 8,193 rows,
8,193 distinct IDs, range 1 to 8,193, sum of IDs 33,566,721 and sum of v
8,193. The mo-tester case passed twice using main's integer SUM
metadata. Focused tests covered offset uniqueness, cancellation, failed
pr

**File**: `pkg/vm/engine/disttae/txn.go` (modified, +106/-39)
```diff
@@ -712,43 +712,125 @@ func (txn *Transaction) writeBatchWithAutoIncrEpochKnown(
 	})
 }
 
+// writeMultiBlockInsert borrows the table input. In-memory scans and deletes
+// index each entry by a block-local row offset. A multi-block batch would
+// reuse offset zero in the same entry. Prepare every part before publishing.
+func (txn *Transaction) writeMultiBlockInsert(ctx context.Context, e Entry) error {
+	if ctx == nil {
+		return moerr.NewInvalidInputNoCtx("disttae workspace write context is nil")
+	}
+	if err := ctx.Err(); err != nil {
+		return err
+	}
+	txn.beginCatalogMutation()
+	defer txn.endCatalogMutation()
+	if err := txn.requireAutoIncrEpochFenceCommit(e.autoIncrEpoch, e.autoIncrEpochKnown); err != nil {
+		return err
+	}
+	// Resolve before taking txn.Lock: catalog lookups can reenter the transaction.
+	pos, ready, err := txn.resolvePKCheckPosForWrite(ctx, INSERT, e.accountId, e.databaseName, e.tableName, e.tableId, e.bat, e.attrs)
+	if err != nil {
+		return err
+	}
+	if pos >= 0 {
+		pos++ // rowid is prepended below
+	}
+	e.pkCheckPos, e.pkCheckReady = pos, ready
+	const limit = options.DefaultBlockMaxRows
+	src := e.bat
+	parts := make([]Entry, 0, (src.RowCount()+limit-1)/limit)
+	defer func() {
+		for _, part := range parts {
+			txn.takeWorkspaceCopy(part.bat)
+			part.bat.Clean(txn.workspaceMP())
+		}
+	}()
+	for start := 0; start < src.RowCount(); start += limit {
+		if err := ctx.Err(); err != nil {
+			return err
+		}
+		window, err := src.Window(start, min(start+limit, src.RowCount()))
+		if err != nil {
+			return err
+		}
+		owned, err := txn.copyWorkspaceBatchForTable(window, e.databaseName)
+		window.FreeWindow()
+		if err != nil {
+			return err
+		}
+		part := e
+		part.bat = owned
+		part.attrs = slices.Clone(e.attrs)
+		parts = append(parts, part)
+	}
+	txn.Lock()
+	defer txn.Unlock()
+	for i := range parts {
+		if err := ctx.Err(); err != nil {
+			return err
+		}
+		if _, err := txn.prepareInsertLocked(&parts[i]); err != nil {
+			return err
+		}
+	}
+	if err := ctx.Err(); err != nil {
+		return err
+	}
+	txn.readOnly.Store(false)
+	for _, part := range parts {
+		txn.publishBatchLocked(part)
+	}
+	parts = nil
+	return nil
+}
+
 // appendBatchLocked publishes an already workspace-owned batch. The caller
 // holds txn.Lock; table-create catalog pairs use the same append path atomically.
 func (txn *Transaction) appendBatchLocked(e Entry) (genRowidVec *vector.Vector, err error) {
 	typ, bat := e.typ, e.bat
-	attrs := e.attrs
-	databaseName, tableName := e.databaseName, e.tableName
-	// generate rowid for insert
-	// TODO(aptend): move this outside WriteBatch? Call twice for the same batch will generate different rowid
 	if typ == INSERT {
-		if bat.Vecs[0].GetType().Oid == types.T_Rowid {
-			panic("rowid should not be generated in Insert WriteBatch")
-		}
-
-		ll := bat.RowCount()
-		rowIdVec, err := txn.batchAllocNewRowIds(ll)
-		defer func() {
-			if rowIdVec != nil {
-				rowIdVec.Free(txn.workspaceMP())
-			}
-		}()
-
+		genRowidVec, err = txn.prepareInsertLocked(&e)
 		if err != nil {
 			return nil, err
 		}
+	}
+	if typ == DELETE && !catalog.IsSystemTable(e.tableId) &&
+		bat != nil && bat.RowCount() > 1 {
 
-		// The batch is a workspace copy (caller batches were copied above):
-		// adopt the generated rowids, which share its pool.
-		if !txn.takeWorkspaceCopy(bat) {
-			return nil, moerr.NewInternalErrorNoCtx("workspace insert batch is not a workspace copy")
+		// attr: row_id, pk
+		if err = mergeutil.SortColumnsByIndex(bat.Vecs, 0, txn.workspaceMP()); err != nil {
+			return nil, err
 		}
-		genRowidVec = rowIdVec
-		bat.InsertVector(0, genRowidVec)
-		attrs = slices.Insert(attrs, 0, objectio.PhysicalAddr_Attr)
-		rowIdVec = nil // the batch is now the sole release owner
 
+		bat.Vecs[0].SetSorted(true)
+		bat.Vecs[1].SetSorted(true)
+	}
+
+	txn.publishBatchLocked(e)
+	return genRowidVec, nil
+}
+
+func (txn *Transaction) prepareInsertLocked(e *Entry) (*vector.Vector, error) {
+	bat := e.bat
+	if bat.Vecs[0].GetType().Oid == types.T_Rowid {
+		panic("rowid should not be generated in Insert WriteBatch")
+	}
+	rowIDs, err := txn.batchAllocNewRowIds(bat.RowCount())
+	if err != nil {
+		return nil, err
+	}
+	if !txn.takeWorkspaceCopy(bat) {
+		rowIDs.Free(txn.workspaceMP())
+		return nil, moerr.NewInternalErrorNoCtx("workspace insert batch is not a workspace copy")
 	}
+	bat.InsertVector(0, rowIDs)
+	e.attrs = slices.Insert(e.attrs, 0, objectio.PhysicalAddr_Attr)
+	return rowIDs, nil
+}
 
+func (txn *Transaction) publishBatchLocked(e Entry) {
+	typ, bat := e.typ, e.bat
+	databaseName, tableName := e.databaseName, e.tableName
 	if injected, logLevel := objectio.LogWorkspaceInjected(
 		databaseName, tableName,
 	); injected {
@@ -787,24 +869,9 @@ func (txn *Transaction) appendBatchLocked(e Entry) (genRowidVec *vector.Vector,
 		}
 	}
 
-	if typ == DELETE && !catalog.IsSystemTable(e.tableId) &&
-		bat != nil && bat.RowCount() > 1 {
-
-		// attr: row_id, pk
-		if err 
```

**File**: `pkg/vm/engine/disttae/txn_table.go` (modified, +36/-23)
```diff
@@ -61,6 +61,7 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/vm/engine/shuffle"
 	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/blockio"
 	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/index"
+	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/options"
 	"github.com/matrixorigin/matrixone/pkg/vm/process"
 	"go.uber.org/zap"
 )
@@ -2493,30 +2494,42 @@ func (tbl *txnTable) Write(ctx context.Context, bat *batch.Batch, attrs []string
 			attrs,
 			tbl.getTxn().tnStores[0], tbl.extraInfo.AutoIncrEpoch)
 	}
-	ibat, err := tbl.getTxn().copyWorkspaceBatchForTable(bat, tbl.db.databaseName)
-	if err != nil {
-		return err
-	}
-	tableName := tbl.writeTableName(ctx)
-	if _, err := tbl.getTxn().writeBatchWithAutoIncrEpoch(
-		ctx,
-		INSERT,
-		"",
-		tbl.accountId,
-		tbl.db.databaseId,
-		tbl.tableId,
-		tbl.db.databaseName,
-		tableName,
-		ibat,
-		attrs,
-		tbl.getTxn().tnStores[0],
-		tbl.extraInfo.AutoIncrEpoch,
-	); err != nil {
-		tbl.getTxn().takeWorkspaceCopy(ibat)
-		ibat.Clean(tbl.getTxn().workspaceMP())
-		return err
-	}
 	txn := tbl.getTxn()
+	if bat.RowCount() > options.DefaultBlockMaxRows {
+		err := txn.writeMultiBlockInsert(ctx, Entry{
+			typ: INSERT, bat: bat, attrs: attrs,
+			accountId: tbl.accountId, databaseId: tbl.db.databaseId, tableId: tbl.tableId,
+			databaseName: tbl.db.databaseName, tableName: tbl.writeTableName(ctx),
+			tnStore: txn.tnStores[0], autoIncrEpoch: tbl.extraInfo.AutoIncrEpoch, autoIncrEpochKnown: true,
+		})
+		if err != nil {
+			return err
+		}
+	} else {
+		ibat, err := txn.copyWorkspaceBatchForTable(bat, tbl.db.databaseName)
+		if err != nil {
+			return err
+		}
+		tableName := tbl.writeTableName(ctx)
+		if _, err := txn.writeBatchWithAutoIncrEpoch(
+			ctx,
+			INSERT,
+			"",
+			tbl.accountId,
+			tbl.db.databaseId,
+			tbl.tableId,
+			tbl.db.databaseName,
+			tableName,
+			ibat,
+			attrs,
+			txn.tnStores[0],
+			tbl.extraInfo.AutoIncrEpoch,
+		); err != nil {
+			txn.takeWorkspaceCopy(ibat)
+			ibat.Clean(txn.workspaceMP())
+			return err
+		}
+	}
 	if err := txn.dumpBatch(ctx, txn.GetSnapshotWriteOffset()); err != nil {
 		return err
 	}
```

**File**: `pkg/vm/engine/disttae/txn_test.go` (modified, +66/-0)
```diff
@@ -2538,3 +2538,69 @@ func TestAlterTransferPreservesPartialDeletes(t *testing.T) {
 	require.NotNil(t, bat)
 	require.Equal(t, []int64{7, 9}, vector.MustFixedColWithTypeCheck[int64](bat.Vecs[1]))
 }
+
+func TestTableWriteKeepsWorkspaceRowOffsetsBlockLocal(t *testing.T) {
+	txn := newTransactionWithActivePKTableForTest(t, "pk")
+	defer txn.closeWorkspaceAllocation()
+	const n = options.DefaultBlockMaxRows*2 + 3
+	values := make([]int64, n)
+	for i := range values {
+		values[i] = int64(i + 1)
+	}
+	input := newInt64BatchForTest(t, txn.proc, []string{"pk"}, values)
+	input.Vecs = append(input.Vecs, vector.NewConstNull(types.T_varchar.ToType(), n, txn.proc.Mp()))
+	defer func() {
+		for _, e := range txn.writes {
+			e.bat.Clean(txn.workspaceMP())
+		}
+	}()
+	entry := Entry{typ: INSERT, bat: input, attrs: []string{"pk", "nullable"}, accountId: 1, databaseId: 7, tableId: 42, databaseName: "db", tableName: "tbl", autoIncrEpochKnown: true}
+	ctx, cancel := context.WithCancel(t.Context())
+	cancel()
+	require.ErrorIs(t, txn.writeMultiBlockInsert(ctx, entry), context.Canceled)
+	require.Empty(t, txn.writes)
+	require.Empty(t, txn.workspaceCopies)
+	err := txn.writeMultiBlockInsert(t.Context(), entry)
+	input.Clean(txn.proc.Mp())
+	require.NoError(t, err)
+	require.Len(t, txn.writes, 3)
+	require.Equal(t, n, txn.pkCount)
+	var prev types.Blockid
+	base := 0
+	for _, e := range txn.writes {
+		require.True(t, e.autoIncrEpochKnown)
+		require.True(t, e.pkCheckReady)
+		require.Equal(t, 1, e.pkCheckPos)
+		b := e.bat
+		require.Equal(t, min(n-base, options.DefaultBlockMaxRows), b.RowCount())
+		rows := vector.MustFixedColNoTypeCheck[types.Rowid](b.Vecs[0])
+		block := *rows[0].BorrowBlockID()
+		require.NotEqual(t, prev, block)
+		prev = block
+		require.Equal(t, values[base:base+b.RowCount()], vector.MustFixedColNoTypeCheck[int64](b.Vecs[1]))
+		for i := range rows {
+			require.Equal(t, block, *rows[i].BorrowBlockID())
+			require.Equal(t, i, int(rows[i].GetRowOffset()))
+			require.True(t, b.Vecs[2].GetNulls().Contains(uint64(i)))
+		}
+		base += b.RowCount()
+	}
+}
+
+func TestTableWriteDoesNotPublishPartialBlocks(t *testing.T) {
+	txn := newTransactionWithActivePKTableForTest(t, "pk")
+	defer txn.closeWorkspaceAllocation()
+	// Exactly one block ID remains. Building the second block must fail
+	// without making any rows visible or retaining the temporary copies.
+	txn.currentRowId.SetObjOffset(math.MaxUint16)
+	txn.currentRowId.SetBlkOffset(math.MaxUint16 - 1)
+	input := newInt64BatchForTest(t, txn.proc, []string{"pk"}, make([]int64, options.DefaultBlockMaxRows+1))
+	defer input.Clean(txn.proc.Mp())
+	entry := Entry{typ: INSERT, bat: input, attrs: []string{"pk"}, accountId: 1, databaseId: 7, tableId: 42, databaseName: "db", tableName: "tbl", autoIncrEpochKnown: true}
+	before := txn.workspaceMP().CurrNB()
+	require.ErrorContains(t, txn.writeMultiBlockInsert(t.Context(), entry), "rowId object offset overflow")
+	require.Empty(t, txn.writes)
+	require.Empty(t, txn.workspaceCopies)
+	require.Zero(t, txn.pkCount)
+	require.Equal(t, before, txn.workspaceMP().CurrNB())
+}
```

**File**: `test/distributed/cases/dml/update/update_workspace_block.result` (added, +17/-0)
```diff
@@ -0,0 +1,17 @@
+drop database if exists update_workspace_block;
+create database update_workspace_block;
+use update_workspace_block;
+create table t(id int primary key, k int unique, v int not null);
+create table audit_rows(id int, k int, v int);
+insert into t select result,result,0 from generate_series(1,8193) g;
+begin;
+update t set v=v+1 order by id desc limit 8193;
+select count(*),count(distinct id),min(id),max(id),sum(id),sum(v) from t;
+➤ count(*)[-5,64,0]  ¦  count(distinct id)[-5,64,0]  ¦  min(id)[4,32,0]  ¦  max(id)[4,32,0]  ¦  sum(id)[3,32,0]  ¦  sum(v)[3,32,0]  𝄀
+8193  ¦  8193  ¦  1  ¦  8193  ¦  33566721  ¦  8193
+insert into audit_rows select * from t;
+commit;
+select count(*),count(distinct id),min(id),max(id),sum(id),sum(v) from audit_rows;
+➤ count(*)[-5,64,0]  ¦  count(distinct id)[-5,64,0]  ¦  min(id)[4,32,0]  ¦  max(id)[4,32,0]  ¦  sum(id)[3,32,0]  ¦  sum(v)[3,32,0]  𝄀
+8193  ¦  8193  ¦  1  ¦  8193  ¦  33566721  ¦  8193
+drop database update_workspace_block;
```

**File**: `test/distributed/cases/dml/update/update_workspace_block.sql` (added, +15/-0)
```diff
@@ -0,0 +1,15 @@
+-- #36221. A single ordered update can produce a workspace batch spanning
+-- two blocks. A wrong pre-commit scan also affects INSERT SELECT.
+drop database if exists update_workspace_block;
+create database update_workspace_block;
+use update_workspace_block;
+create table t(id int primary key, k int unique, v int not null);
+create table audit_rows(id int, k int, v int);
+insert into t select result,result,0 from generate_series(1,8193) g;
+begin;
+update t set v=v+1 order by id desc limit 8193;
+select count(*),count(distinct id),min(id),max(id),sum(id),sum(v) from t;
+insert into audit_rows select * from t;
+commit;
+select count(*),count(distinct id),min(id),max(id),sum(id),sum(v) from audit_rows;
+drop database update_workspace_block;
```

---

### Incident Patch 3: `a18d45cb` (2026-12-28)
**Commit Message**: fix(hnsw): return enough rows for filtered auto searches with identical vectors (#36518)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

issue #36281

## What this PR does / why we need it:

With identical vectors, a filtered HNSW graph search can exhaust its
candidate budget while missing eligible keys. In the SQL regression,
both explicit and default `auto` returned 544 of 4,096 eligible keys.

Preserve the choice of `auto` when planning a filtered iterative search.
If its final graph round still falls short of the requested count
bounded by membership size, replace that result with one exact search
over the same index snapshot and membership. This also works without
table statistics. Explicit `iterative` keeps its cap. Full pages take
the existing path. The retry does not read the base table or change
index freshness, tie ordering, or other index algorithms.

QA required: yes

The change affects SQL result counts. After merge, please repeat the
issue's identical-vector queries on main with explicit and default
`auto`. Check distinct eligible ID

**File**: `docs/design/20261012-filtered-vector-search.md` (modified, +4/-2)
```diff
@@ -205,8 +205,10 @@ indexed rows (hnsw) or `n_lists` lists (ivfflat).
 - `auto` (and a query without `BY RANK` while `enable_vector_auto_mode_by_default` is on):
   with a filter or a membership join, `iterative`: the PRE plan, which searches the membership
   keys exactly when at most `vector_membership_ratio` (default 0.01) of the table's rows pass
-  (2026-12-11) and otherwise widens
-  the filtered graph search. Without a filter, or with a filter the PRE scans cannot both
+  (2026-12-11) and otherwise widens the filtered graph search. If the final round still
+  returns fewer than `min(LIMIT, |S|)` keys, `auto` replaces it with one exact membership
+  search in the same index, even when table statistics are unavailable. Explicit
+  `iterative` stops at its cap. Without a filter, or with a filter the PRE scans cannot both
   evaluate, one index search. It never runs `force`: the index is maintained asynchronously, and only an explicit
   `mode=force` reads the table (#29889) (2026-12-09 decision: no `ADAPTIVE_TOP`).
   `enable_vector_prefilter_by_default` applies to ivfflat only.
```

**File**: `pkg/sql/plan/apply_indices_hnsw.go` (modified, +8/-5)
```diff
@@ -198,7 +198,8 @@ func (builder *QueryBuilder) applyIndicesForSortUsingHnswWithColRefCnt(nodeID in
 	if err != nil || hnswCtx == nil {
 		return nodeID, err
 	}
-	if builder.ivfAutoRequested(vecCtx) {
+	auto := builder.ivfAutoRequested(vecCtx)
+	if auto {
 		// auto: a filtered search runs iterative PRE, which searches the membership keys
 		// exactly up to its exact threshold and widens the graph search above.
 		// Without a filter, or with a filter the PRE scans cannot both evaluate, it runs the
@@ -226,10 +227,12 @@ func (builder *QueryBuilder) applyIndicesForSortUsingHnswWithColRefCnt(nodeID in
 			return 0, err
 		}
 	}
+	iterative := usePreFilter && vectorRankMode(vecCtx) == "iterative"
 	algoOptions, err := hnswplan.EncodeScanOptions(hnswplan.ScanOptions{
-		ThreadsSearch:           hnswCtx.nThread,
-		Iterative:               usePreFilter && vectorRankMode(vecCtx) == "iterative",
-		PrefilterExactThreshold: exactThreshold,
+		ThreadsSearch:            hnswCtx.nThread,
+		Iterative:                iterative,
+		ExactFallbackOnShortPage: auto && iterative,
+		PrefilterExactThreshold:  exactThreshold,
 	})
 	if err != nil {
 		return 0, err
@@ -477,7 +480,7 @@ func (builder *QueryBuilder) getArgsFromDistFnForJoin(
 }
 
 // hnswExactThreshold returns the largest membership a prefiltered search of scanNode scans
-// exactly: vector_membership_ratio of the table's rows; 0, no exact search, when the ratio
+// exactly: vector_membership_ratio of the table's rows; 0, no initial exact search, when the ratio
 // is 0 or the table's rows are unknown.
 func (builder *QueryBuilder) hnswExactThreshold(scanNode *plan.Node) (int64, error) {
 	ratio, err := builder.resolveFloat64Variable("vector_membership_ratio", 0.01)
```

**File**: `pkg/sql/plan/apply_indices_hnsw_test.go` (modified, +4/-1)
```diff
@@ -1011,7 +1011,7 @@ func TestOneVisibleColumnKeepsWholeObjectPolicy(t *testing.T) {
 }
 
 // The exact threshold is vector_membership_ratio of the table's rows; a ratio of 0 or
-// unknown table rows turn exact search off.
+// unknown table rows disable the initial exact search.
 func TestHnswExactThreshold(t *testing.T) {
 	for _, tc := range []struct {
 		name  string
@@ -1034,6 +1034,9 @@ func TestHnswExactThreshold(t *testing.T) {
 				return nil, nil
 			}
 			builder := NewQueryBuilder(plan.Query_SELECT, ctx, false, true)
+			threshold, err := builder.hnswExactThreshold(&plan.Node{})
+			require.NoError(t, err)
+			require.Zero(t, threshold, "nil statistics disable only the initial exact search")
 			got, err := builder.hnswExactThreshold(&plan.Node{Stats: &plan.Stats{TableCnt: tc.rows}})
 			require.NoError(t, err)
 			require.Equal(t, tc.want, got)
```

**File**: `pkg/sql/plan/apply_indices_vector_modes_test.go` (modified, +2/-0)
```diff
@@ -107,6 +107,7 @@ func TestHnswAutoRunsIterativePre(t *testing.T) {
 			search := findNodeOfType(query, plan.Node_INDEX_SEARCH_SCAN)
 			opts, err := hnswplan.DecodeScanOptions(search.IndexSearchScan.AlgoOptions)
 			require.NoError(t, err)
+			require.Equal(t, tc.iterative, opts.ExactFallbackOnShortPage)
 			require.Equal(t, tc.iterative, opts.Iterative)
 			require.Equal(t, tc.semi, findReachableSemiJoin(query, query.Steps[0]) != nil)
 			require.False(t, search.IndexSearchScan.PostFilterOverFetch)
@@ -158,6 +159,7 @@ func TestHnswIterativeWidens(t *testing.T) {
 			opts, err := hnswplan.DecodeScanOptions(search.IndexSearchScan.AlgoOptions)
 			require.NoError(t, err)
 			require.Equal(t, tc.iterative, opts.Iterative)
+			require.False(t, opts.ExactFallbackOnShortPage)
 			require.Equal(t, tc.exact, opts.PrefilterExactThreshold, "only a prefiltered search scans a small membership")
 			require.Equal(t, tc.semi, findNodeOfType(query, plan.Node_JOIN) != nil && findSemiJoin(query) != nil)
 		})
```

**File**: `pkg/vectorindex/hnsw/iterative.go` (modified, +17/-7)
```diff
@@ -43,17 +43,21 @@ func (IterativeSearch) StartRound(_ *plan.IndexSearchScan, req searchplugin.Requ
 
 // NextRound returns the round after prev, which returned got rows.
 func (IterativeSearch) NextRound(_ *plan.IndexSearchScan, req searchplugin.Request, stats searchplugin.SearchStats, prev searchplugin.Round, got uint64) (searchplugin.Round, bool) {
-	target := max(req.ResultLimit, 1)
-	if stats.Members != 0 {
-		target = min(target, stats.Members)
-	}
 	capITopK := iterativeCap(req, stats)
-	if got >= target || prev.ITopK >= capITopK {
+	if got >= iterativeTarget(req, stats) || prev.ITopK >= capITopK {
 		return prev, false
 	}
 	return searchplugin.Round{ITopK: min(vectorindex.SaturatingAddUint64(prev.ITopK, prev.ITopK), capITopK)}, true
 }
 
+func iterativeTarget(req searchplugin.Request, stats searchplugin.SearchStats) uint64 {
+	target := max(req.ResultLimit, 1)
+	if stats.Members != 0 {
+		target = min(target, stats.Members)
+	}
+	return target
+}
+
 // iterativeCap is the largest ITopK of a round: max_itopk (DefaultMaxInternalTopK when
 // unset), never below the candidate budget, at most the indexed rows when known.
 func iterativeCap(req searchplugin.Request, stats searchplugin.SearchStats) uint64 {
@@ -97,14 +101,20 @@ func (s *HnswSearch[T]) searchIterative(
 			return nil, nil, err
 		}
 		next, more := policy.NextRound(nil, req, stats, round, uint64(len(keys)))
-		if !more {
+		if !more && (!rt.ExactFallbackOnShortPage || uint64(len(keys)) >= iterativeTarget(req, stats)) {
 			return keys, distances, nil
 		}
-		round = next
 		if sqlproc != nil {
 			if ctx := sqlproc.GetContext(); ctx != nil && ctx.Err() != nil {
 				return nil, nil, ctx.Err()
 			}
 		}
+		if !more {
+			// Even a graph search requesting every row can miss disconnected
+			// members (e.g. identical vectors). Replace the short page once,
+			// using the same index snapshot and membership, never the base table.
+			return s.searchOnce(sqlproc, query, indexCounts, rt.Limit, rt.Membership, true, rt.OrigFuncName)
+		}
+		round = next
 	}
 }
```

**File**: `pkg/vectorindex/hnsw/plugin/plan/scan_options.go` (modified, +4/-2)
```diff
@@ -28,10 +28,12 @@ import (
 // algo_options.
 type ScanOptions struct {
 	ThreadsSearch int64 `json:"threads_search,omitempty"`
-	// Iterative is set for mode=iterative: a membership search widens in rounds.
+	// Iterative widens a membership search in rounds for iterative and filtered auto.
 	Iterative bool `json:"iterative,omitempty"`
+	// Only auto retries a short final round within the index.
+	ExactFallbackOnShortPage bool `json:"exact_fallback_on_short_page,omitempty"`
 	// PrefilterExactThreshold is the largest membership a prefiltered search scans
-	// instead of traversing the graph; 0 always traverses the graph.
+	// instead of traversing the graph; 0 starts with the graph.
 	PrefilterExactThreshold int64 `json:"prefilter_exact_threshold,omitempty"`
 }
 
```

**File**: `pkg/vectorindex/hnsw/plugin/search/search.go` (modified, +25/-22)
```diff
@@ -114,12 +114,13 @@ type searcher struct {
 	limit    uint64
 	snapshot *plan.Snapshot
 
-	// iterative is set for mode=iterative: a membership search widens in rounds.
+	// iterative widens a membership search in rounds.
 	// resultLimit is the row count of the query and maxLimit caps limit while it
 	// widens.
-	iterative   bool
-	resultLimit uint64
-	maxLimit    uint64
+	iterative                bool
+	exactFallbackOnShortPage bool
+	resultLimit              uint64
+	maxLimit                 uint64
 	// exactThreshold is the largest membership searched by scanning its vectors.
 	exactThreshold uint64
 	// queryType is the vector type of the query, searched as it is.
@@ -183,16 +184,17 @@ func newSearcher(proc *process.Process, spec *plan.IndexSearchScan, req searchpl
 		}
 	}
 	s := &searcher{
-		proc:        proc,
-		idxcfg:      idxcfg,
-		tblcfg:      tblcfg,
-		query:       req.QueryPayload,
-		limit:       max(req.CandidateBudget, 1),
-		snapshot:    spec.ScanSnapshot,
-		resultLimit: req.ResultLimit,
-		maxLimit:    req.MaxInternalTopK,
-		iterative:   opts.Iterative,
-		queryType:   req.QueryType.Id,
+		proc:                     proc,
+		idxcfg:                   idxcfg,
+		tblcfg:                   tblcfg,
+		query:                    req.QueryPayload,
+		limit:                    max(req.CandidateBudget, 1),
+		snapshot:                 spec.ScanSnapshot,
+		resultLimit:              req.ResultLimit,
+		maxLimit:                 req.MaxInternalTopK,
+		iterative:                opts.Iterative,
+		exactFallbackOnShortPage: opts.ExactFallbackOnShortPage,
+		queryType:                req.QueryType.Id,
 	}
 	if opts.PrefilterExactThreshold > 0 {
 		s.exactThreshold = uint64(opts.PrefilterExactThreshold)
@@ -267,14 +269,15 @@ func search[T types.ArrayElement](s *searcher) ([]int64, []float64, error) {
 		cacheKey = veccache.SnapshotKey(s.tblcfg.IndexTable, *ets)
 	}
 	rt := vectorindex.RuntimeConfig{
-		Limit:           uint(s.limit),
-		OrigFuncName:    s.tblcfg.OrigFuncName,
-		Membership:      s.membership,
-		MembershipCount: s.membershipCount,
-		Iterative:       s.iterative,
-		ExactThreshold:  s.exactThreshold,
-		ResultLimit:     uint(s.resultLimit),
-		MaxLimit:        uint(s.maxLimit),
+		Limit:                    uint(s.limit),
+		OrigFuncName:             s.tblcfg.OrigFuncName,
+		Membership:               s.membership,
+		MembershipCount:          s.membershipCount,
+		Iterative:                s.iterative,
+		ExactFallbackOnShortPage: s.exactFallbackOnShortPage,
+		ExactThreshold:           s.exactThreshold,
+		ResultLimit:              uint(s.resultLimit),
+		MaxLimit:                 uint(s.maxLimit),
 	}
 	keys, distances, err := veccache.Cache.Search(sp, cacheKey, newAlgo(s.idxcfg, s.tblcfg, s.queryType), query, rt)
 	if err != nil {
```

**File**: `pkg/vectorindex/hnsw/search_test.go` (modified, +63/-0)
```diff
@@ -800,9 +800,72 @@ func TestHnswSearchMembershipExactThreshold(t *testing.T) {
 
 		graph := search(query, uint64(len(keys))-1, false)
 		require.Equal(t, graph, search(query, 0, false))
+		if len(graph) == limit {
+			// A full page stays approximate even when the exact threshold is zero.
+			got, _, err := s.Search(sqlproc, query, vectorindex.RuntimeConfig{
+				Limit: limit, ResultLimit: limit, OrigFuncName: metric.DistFn_L2Distance,
+				Membership: membership, MembershipCount: uint64(len(keys)),
+				Iterative: true, ExactFallbackOnShortPage: true,
+			})
+			require.NoError(t, err)
+			require.Equal(t, graph, got)
+		}
 		if !slices.Equal(truth, graph) {
 			traversalMissed = true
 		}
 	}
 	require.True(t, traversalMissed, "the sparse graph must make the traversal miss neighbors the scan finds")
 }
+
+// On a graph of equal-distance vectors even a search requesting every
+// indexed row may miss members. Only auto retries the short page exactly.
+func TestHnswAutoShortPage(t *testing.T) {
+	const n = 8192
+	m := mpool.MustNewZero()
+	proc := sqlexec.NewSqlProcess(testutil.NewProcessWithOwnedMPool(t, "", m))
+	cfg := vectorindex.IndexConfig{Type: "hnsw", Usearch: usearch.DefaultConfig(2)}
+	cfg.Usearch.Metric = usearch.L2sq
+	idx, err := usearch.NewIndex(cfg.Usearch)
+	require.NoError(t, err)
+	defer idx.Destroy()
+	require.NoError(t, idx.Reserve(n))
+	query := []float32{1, 1}
+	members := vector.NewVec(types.T_int64.ToType(), m)
+	defer members.Free(m)
+	for i := 1; i <= n; i++ {
+		require.NoError(t, idx.Add(usearch.Key(i), query))
+		if i <= n/2 {
+			require.NoError(t, vector.AppendFixed(members, int64(i), false, m))
+		}
+	}
+	filter, err := docfilter.NewForC(members, nil)
+	require.NoError(t, err)
+	defer filter.Free()
+	s := NewHnswSearch[float32](cfg, vectorindex.IndexTableConfig{})
+	s.Indexes = []*HnswModel[float32]{{Index: idx}}
+	rt := vectorindex.RuntimeConfig{
+		Limit: n / 2, ResultLimit: n / 2, MaxLimit: n / 2,
+		Membership: filter, MembershipCount: n / 2, Iterative: true,
+		OrigFuncName: metric.DistFn_L2Distance,
+	}
+	graph, _, err := s.Search(proc, query, rt)
+	require.NoError(t, err)
+	oneRound, _, err := s.searchOnce(proc, query, []uint{n}, rt.MaxLimit, filter, false, rt.OrigFuncName)
+	require.NoError(t, err)
+	require.Equal(t, oneRound, graph, "explicit iterative stops at its cap")
+
+	rt.ExactFallbackOnShortPage = true
+	for _, limit := range []uint{n / 2, n} {
+		rt.Limit, rt.ResultLimit = limit, limit
+		got, distances, err := s.Search(proc, query, rt)
+		require.NoError(t, err)
+		keys := got.([]int64)
+		require.Len(t, keys, n/2)
+		require.Len(t, distances, n/2)
+		slices.Sort(keys)
+		for i, key := range keys {
+			require.Equal(t, int64(i+1), key)
+			require.Zero(t, distances[i])
+		}
+	}
+}
```

#### Recent Merged Pull Requests:
- **PR #36582** (2026-12-28): [4.2.9-hotfix] test(fileservice): wait for disk cache fills before fixture teardown (@XuPeng-SH)
- **PR #36580** (2026-12-28): perf(plan): skip unused columns in grouped outer join counts (TPC-H Q13 -5.6%) (@zuyu)
- **PR #36577** (2026-12-28): [4.2-dev] fix(json): preserve prepared scalar types in JSON constructors and document edits (@XuPeng-SH)
- **PR #36574** (2026-12-28): ci: run maintainer branches directly and reserve approvals for outside contributions (@XuPeng-SH)
- **PR #36573** (2026-12-28): fix(disttae): keep read barriers waiting across Logtail stream disconnects (@VioletQwQ-0)
- **PR #36571** (2026-12-28): fix(frontend, proxy): retry transient pre-authentication failures on a healthy CN (@VioletQwQ-0)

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
