# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: matrixorigin-matrixone-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin-matrixone-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T14:35:32.075Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-matrixorigin-matrixone-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin-matrixone-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T14:35:32.075Z`  
> **Learning ID**: `LEARN-EVO-matrixorigin-matrixone-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from matrixorigin-matrixone-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/matrixorigin-matrixone-learnings.md`  
> **Source**: github ([https://github.com/matrixorigin/matrixone](https://github.com/matrixorigin/matrixone))  
> **Source Version**: `69bf822f`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T14:35:21.576Z  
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
> **Harvest Timestamp**: 2026-12-31T14:35:21.570Z  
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

### Incident Patch 1: `c27fbd86` (2026-12-31)
**Commit Message**: fix(fileservice): prevent MemCache callback deadlocks during path deletion (#36424)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Fixes #36335

## What this PR does / why we need it:

A PostSet callback that deleted its own path could wait for itself. A
PostEvict callback reading the same range could also join an in-flight
read that was waiting for the callback to finish.

Keep the public CacheCallbacks API so consumers can continue using it.
The in-tree remote-cache hooks only enqueue gossip hints. I found no
production use requiring recursive access. Callbacks must stay short and
must not call into the file service or its caches.

Use 256 shards to serialize delivery per exact key. No callback runs
with a shard locked. A concurrent insert records only its sequence and
returns, allowing merged reads to finish even when both callbacks are
installed. The previous owner can announce a replacement only if it is
still current. The cache retains it for delivery without recording a
hit. Removed generations do not accumulate. A self-delete defers
evict

**File**: `docs/design/20261126-fileservice-cache-v2.md` (modified, +33/-3)
```diff
@@ -573,9 +573,39 @@ its leader's caller code ends with its own context.
   bf8b28a928, a `Read` served whole by the memory cache (4 KiB entries, 256 objects or one,
   1 to 12 CPUs, 6 runs each, Apple M2 Max) took about 1% longer. A slow read delays only
   the completion of deletes of its own object. Memory-cache callbacks (`PostSet`,
-  `PostEvict`) run under per-key callback locks, as on main: a callback that deletes an
-  object whose removal notifies under the lock it holds waits for itself. No caller in
-  the repository sets these callbacks. Not taken: `Delete` waiting for the reads (a cache
+  `PostEvict`) are serialized per exact key only while that key is active. With no
+  `PostSet`, insertion returns immediately and never waits for an eviction callback.
+  With both callbacks, waiting for an earlier notification during insertion
+  would let a nested read wait on the very I/O merge whose leader is publishing
+  the value. This also affects followers that joined before the cache update.
+  Instead, 256 shards track active keys. The owner runs callbacks outside the
+  shard lock. A concurrent insertion records only its sequence and returns,
+  leaving the leader free to complete the merge. At handoff the owner retains
+  the replacement under the cache index lock only if that sequence is current.
+  It releases that reference after notification. This lookup does not affect
+  admission or eviction priority. Superseded values cannot build up a backlog.
+  Removing the generation being announced marks it for eviction after the
+  last set callback, unless the key has since been replaced. The initial
+  notification borrows the caller's reference. Eviction-only removals retain
+  synchronous backpressure. The last owner clears the state and wakes any
+  waiters, including during panic or `Goexit`.
+  Callbacks must be short and must not call back into the file service or
+  its caches. The self-delete and nested-read tests defend against specific
+  cycles, not arbitrary reentrancy (for example, recursively removing the
+  same key from an eviction-only callback can still wait on itself).
+  `CacheConfig.SetRemoteCacheCallback` does nothing unless `RemoteCacheEnabled` is true
+  and `KeyRouterFactory` is non-nil. When enabled, it initializes the key router once and
+  appends two routing callbacks: `PostSet` queues `gossip.Operation_Set`, and `PostEvict`
+  queues `gossip.Operation_Delete`; neither callback reads the file service. `KeyRouter`
+  appends these notices to a local queue and the gossip worker forwards them later, so the
+  route is an asynchronous hint rather than an ordering or durability guarantee. A full
+  queue can drop a notice; a stale route, miss, error, or timeout only loses the remote-cache
+  shortcut and the reader falls back to storage. A nil router returned by the factory queues
+  nothing. `createFileServiceWithCreator` in `cmd/mo-service/config.go` and
+  `createFileService` in `pkg/embed/config.go` invoke this setup for every configured file
+  service before constructing it. These built-in callbacks do not recursively mutate the
+  local cache.
+  Not taken: `Delete` waiting for the reads (a cache
   callback that deletes the same object would wait for the read that runs it; reviewed
   2026-12-04), and a generation check under the memory cache's own lock (a change to
   s3fifo's insert path; reviewed 2026-12-04).
```

**File**: `pkg/fileservice/cache.go` (modified, +4/-0)
```diff
@@ -337,6 +337,10 @@ func ServiceMetricScope(serviceType, nodeUUID string) string {
 	return serviceType + "/" + nodeUUID
 }
 
+// CacheCallbacks are short-lived notifications. Callbacks must not call
+// into the file service or its caches, or wait for other I/O. Queue work
+// elsewhere. Data is borrowed for the duration of each callback. A concurrent
+// replacement may return before its PostSet runs and is skipped if superseded.
 type CacheCallbacks struct {
 	PostGet   []CacheCallbackFunc
 	PostSet   []CacheCallbackFunc
```

**File**: `pkg/fileservice/mem_cache.go` (modified, +148/-29)
```diff
@@ -42,11 +42,11 @@ type memoryCacheBacking interface {
 }
 
 type MemCache struct {
-	reads       cacheReads
-	cache       memoryCacheBacking
-	counterSets []*perfcounter.CounterSet
-	callbacksMu [256]sync.Mutex
-	postGet     []CacheCallbackFunc
+	reads          cacheReads
+	cache          memoryCacheBacking
+	counterSets    []*perfcounter.CounterSet
+	callbackShards [256]memCacheCallbackShard
+	postGet        []CacheCallbackFunc
 
 	// allocator is dedicated to this cache. Do not use DefaultCacheDataAllocator
 	// here: that would merge unrelated FileService caches into one allocator
@@ -158,8 +158,6 @@ type memoryCacheMetricKey struct {
 	name  string
 }
 
-var memCacheCallbackSeed = maphash.MakeSeed()
-
 var (
 	memCachePressureMu        sync.Mutex
 	memCachePressureTargets   = make(map[string]memCachePressureTargetState)
@@ -273,8 +271,147 @@ func recomputeMemoryCachePressureTargetLocked(now int64) (int64, int64) {
 	return percent, deadline
 }
 
-func (m *MemCache) callbacksLock(key fscache.CacheKey) *sync.Mutex {
-	return &m.callbacksMu[maphash.Comparable(memCacheCallbackSeed, key)%uint64(len(m.callbacksMu))]
+var memCacheCallbackSeed = maphash.MakeSeed()
+
+type memCacheCallbackShard struct {
+	sync.Mutex
+	active map[fscache.CacheKey]memCacheCallbackState
+}
+
+// A map entry designates one owner for this key. Only the newest replacement
+// can still be present after that owner returns. Remember its sequence, never
+// the buffer: a slow callback must not keep evicted replacements alive.
+type memCacheCallbackState struct {
+	setSeq  uint64 // zero during PostEvict
+	removed bool
+	pending uint64
+	done    chan struct{} // only for contended, eviction-only notifications
+}
+
+func (m *MemCache) callbackShard(key fscache.CacheKey) *memCacheCallbackShard {
+	return &m.callbackShards[maphash.Comparable(memCacheCallbackSeed, key)%uint64(len(m.callbackShards))]
+}
+
+func (m *MemCache) notifyPostSet(cache *s3fifo.DataCache, callbacks *CacheCallbacks, key fscache.CacheKey, value fscache.Data, seq uint64) {
+	shard := m.callbackShard(key)
+	shard.Lock()
+	if current, ok := cache.CurrentSeq(key); !ok || current != seq {
+		shard.Unlock()
+		return
+	}
+	if s, busy := shard.active[key]; busy {
+		// Never block the read publishing this value. A callback may
+		// already be waiting on that read's I/O merge generation.
+		s.pending = seq
+		shard.active[key] = s
+		shard.Unlock()
+		return
+	}
+	if shard.active == nil {
+		shard.active = make(map[fscache.CacheKey]memCacheCallbackState)
+	}
+	shard.active[key] = memCacheCallbackState{setSeq: seq}
+	shard.Unlock()
+	shard.deliver(cache, callbacks, key, value, true)
+}
+
+func (m *MemCache) notifyPostEvict(cache *s3fifo.DataCache, callbacks *CacheCallbacks, key fscache.CacheKey, value fscache.Data, seq uint64) {
+	shard := m.callbackShard(key)
+	shard.Lock()
+	for {
+		s, busy := shard.active[key]
+		if !busy {
+			break
+		}
+		if len(callbacks.PostSet) > 0 {
+			// An unannounced replacement needs no eviction. Its sequence
+			// will fail the owner's check at handoff.
+			if seq == s.setSeq {
+				s.removed = true
+				shard.active[key] = s
+			}
+			shard.Unlock()
+			return
+		}
+		// Eviction-only callbacks receive synchronous backpressure.
+		if s.done == nil {
+			s.done = make(chan struct{})
+			shard.active[key] = s
+		}
+		shard.Unlock()
+		<-s.done
+		shard.Lock()
+	}
+	if current, ok := cache.CurrentSeq(key); ok && current != seq {
+		shard.Unlock()
+		return
+	}
+	if shard.active == nil {
+		shard.active = make(map[fscache.CacheKey]memCacheCallbackState)
+	}
+	shard.active[key] = memCacheCallbackState{}
+	shard.Unlock()
+	shard.deliver(cache, callbacks, key, value, false)
+}
+
+// The initial value is borrowed from OnInsert or OnRemove. Subsequent
+// values are retained at handoff. Drain iteratively even under heavy churn.
+func (shard *memCacheCallbackShard) deliver(cache *s3fifo.DataCache, callbacks *CacheCallbacks, key fscache.CacheKey, value fscache.Data, set bool) {
+	retained := false
+	for value != nil {
+		value = shard.deliverOne(cache, callbacks, key, value, set, retained)
+		set, retained = true, true
+	}
+}
+
+func (shard *memCacheCallbackShard) deliverOne(cache *s3fifo.DataCache, callbacks *CacheCallbacks, key fscache.CacheKey, value fscache.Data, set, retained bool) (next fscache.Data) {
+	if retained {
+		defer value.Release()
+	}
+	// A callback may panic or call Goexit. Always complete the handoff,
+	// including a self-delete. A replacement has its own reference.
+	returned := false
+	defer func() {
+		next = shard.handoff(cache, callbacks, key, value)
+		if !returned && next != nil {
+			defer next.Release()
+			shard.deliver(cache, callbacks, key, next, true)
+		}
+	}()
+	fns := callbacks.PostEvict
+	if set {
+		fns = callbacks.PostSet
+	}
+	for _, fn := range fns {
+		fn(key, value)
+	}
+	returned = true
+	return nil
+}
+
+func (shard *memCacheCallbackShard) handoff(cache *s3fifo.DataCache, callbacks *CacheCallbacks, key fsc
```

**File**: `pkg/fileservice/mem_cache_callbacks_test.go` (added, +658/-0)
```diff
@@ -0,0 +1,658 @@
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
+package fileservice
+
+import (
+	"context"
+	"fmt"
+	"hash/maphash"
+	"runtime"
+	"sync"
+	"sync/atomic"
+	"testing"
+	"time"
+
+	"github.com/matrixorigin/matrixone/pkg/fileservice/fscache"
+	"github.com/matrixorigin/matrixone/pkg/fileservice/s3fifo"
+	"github.com/stretchr/testify/require"
+)
+
+func newCallbackTestVector(cache *MemCache, path, text string) *IOVector {
+	return &IOVector{FilePath: path, Entries: []IOEntry{{
+		Size: int64(len(text)), CachedData: cache.CopyToCacheData(context.Background(), []byte(text)),
+	}}}
+}
+
+func TestMemCachePostEvictOnly(t *testing.T) {
+	ctx := context.Background()
+	var events []string
+	cache := NewMemCache(fscache.ConstCapacity(1024), &CacheCallbacks{
+		PostEvict: []CacheCallbackFunc{func(_ fscache.CacheKey, value fscache.Data) {
+			require.Equal(t, int32(2), value.(*Bytes).refs.Load())
+			events = append(events, "evict:"+string(value.Bytes()))
+		}},
+	}, nil, "")
+	defer cache.Close(ctx)
+	v := newCallbackTestVector(cache, "object", "x")
+	defer v.Release()
+	require.NoError(t, cache.Update(ctx, v, false))
+	require.Empty(t, events)
+	require.NoError(t, cache.DeletePaths(ctx, []string{"object"}))
+	require.Equal(t, []string{"evict:x"}, events)
+	require.Equal(t, int32(1), v.Entries[0].CachedData.(*Bytes).refs.Load())
+}
+
+func TestMemCacheCallbackSelfDelete(t *testing.T) {
+	for _, tc := range []struct {
+		name           string
+		withPostEvict  bool
+		emptyPostEvict bool
+	}{
+		{name: "post_set_only"},
+		{name: "post_set_and_evict", withPostEvict: true},
+		{name: "empty_post_evict", withPostEvict: true, emptyPostEvict: true},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			ctx := context.Background()
+			var events []string
+			var data *Bytes
+			var cache *MemCache
+			callbacks := &CacheCallbacks{PostSet: []CacheCallbackFunc{func(k fscache.CacheKey, _ fscache.Data) {
+				events = append(events, "set:start")
+				require.NoError(t, cache.DeletePaths(ctx, []string{k.Path}))
+				require.Equal(t, int32(1), data.refs.Load())
+				events = append(events, "set:end")
+			}}}
+			if tc.withPostEvict {
+				callbacks.PostEvict = []CacheCallbackFunc{func(_ fscache.CacheKey, value fscache.Data) {
+					if tc.emptyPostEvict {
+						return
+					}
+					require.Same(t, data, value)
+					require.Equal(t, int32(1), data.refs.Load())
+					require.Equal(t, []byte("x"), value.Bytes())
+					events = append(events, "evict")
+				}}
+			}
+			cache = NewMemCache(fscache.ConstCapacity(1024), callbacks, nil, "")
+			defer cache.Close(ctx)
+			v := newCallbackTestVector(cache, "object", "x")
+			data = v.Entries[0].CachedData.(*Bytes)
+			released := false
+			defer func() {
+				if !released {
+					v.Release()
+				}
+			}()
+			require.NoError(t, cache.Update(ctx, v, false))
+			wantEvents := []string{"set:start", "set:end"}
+			if tc.withPostEvict && !tc.emptyPostEvict {
+				wantEvents = append(wantEvents, "evict")
+			}
+			require.Equal(t, wantEvents, events)
+			require.Equal(t, int32(1), data.refs.Load())
+			v.Release()
+			released = true
+			require.Zero(t, data.refs.Load())
+		})
+	}
+}
+
+func TestMemCacheCallbackPanicReleasesPending(t *testing.T) {
+	for _, tc := range []struct {
+		name             string
+		panicInPostSet   bool
+		panicInPostEvict bool
+		goexit           bool
+	}{
+		{name: "post_set", panicInPostSet: true},
+		{name: "post_set_goexit", panicInPostSet: true, goexit: true},
+		{name: "post_evict", panicInPostEvict: true},
+		{name: "post_set_and_post_evict", panicInPostSet: true, panicInPostEvict: true},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			ctx := context.Background()
+			var cache *MemCache
+			var events []string
+			postSetArmed := true
+			postEvictArmed := true
+			cache = NewMemCache(fscache.ConstCapacity(1024), &CacheCallbacks{
+				PostSet: []CacheCallbackFunc{func(k fscache.CacheKey, _ fscache.Data) {
+					if k.Path != "object" || !postSetArmed {
+						return
+					}
+					postSetArmed = false
+					require.NoError(t, cache.DeletePaths(ctx, []string{k.Path, "other"}))
+					if tc.panicInPostSet {
+						if tc.goexit {
+							runtime.Goexit()
+						}
+						panic("post-set panic")
+					}
+				}},
+				PostEvict: []CacheCallbackFunc{func(k fscache.CacheKey, _ fscache.Data) {
+					events = append(events, "evict:"+k.Path)
+					if k.Path == "object" && tc.panicInPostEvict && postEvictArmed {
+	
```

**File**: `pkg/fileservice/mem_cache_test.go` (modified, +57/-46)
```diff
@@ -1109,58 +1109,59 @@ func TestMemCacheSkipsStalePostEvictAfterReinsert(t *testing.T) {
 	}
 }
 
-// A removal notified after its key was set again is stale and not passed on: the key's
-// notification lock is held while the removal and the reinsert both happen, so the removal is
-// delivered after the reinsert is cached.
+// Removing the active PostSet generation defers its eviction. A replacement
+// published before handoff makes that deferred eviction stale.
 func TestMemCacheSuppressesStaleEvictNotice(t *testing.T) {
-	ctx := context.Background()
-	var mu sync.Mutex
-	events := make(map[fscache.CacheKey][]string)
-	record := func(event string) CacheCallbackFunc {
-		return func(key fscache.CacheKey, _ fscache.Data) {
-			mu.Lock()
-			events[key] = append(events[key], event)
-			mu.Unlock()
-		}
-	}
-	cache := NewMemCache(
+	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
+	defer cancel()
+	key := fscache.CacheKey{Path: "foo", Offset: 0, Sz: 1}
+	events := make(chan string, 4)
+	var workers sync.WaitGroup
+	secondSetDone := make(chan error, 1)
+	var firstSet atomic.Bool
+	var cache *MemCache
+	cache = NewMemCache(
 		fscache.ConstCapacity(1<<20),
 		&CacheCallbacks{
-			PostSet:   []CacheCallbackFunc{record("set")},
-			PostEvict: []CacheCallbackFunc{record("evict")},
+			PostSet: []CacheCallbackFunc{func(key fscache.CacheKey, _ fscache.Data) {
+				events <- "set"
+				if !firstSet.CompareAndSwap(false, true) {
+					return
+				}
+				cache.cache.DeletePaths(ctx, []string{key.Path})
+				workers.Go(func() {
+					_, err := cache.cache.Set(ctx, key, staticTestData([]byte("c")))
+					secondSetDone <- err
+				})
+				require.Eventually(t, func() bool {
+					_, cached := cache.cache.(*s3fifo.DataCache).CurrentSeq(key)
+					return cached
+				}, 5*time.Second, time.Millisecond, "key set again")
+			}},
+			PostEvict: []CacheCallbackFunc{func(fscache.CacheKey, fscache.Data) {
+				events <- "evict"
+			}},
 		},
 		nil,
 		"",
 	)
 	defer cache.Close(ctx)
-
-	key := fscache.CacheKey{Path: "foo", Offset: 0, Sz: 1}
+	defer workers.Wait()
 	requireDataCacheSet(t, cache.cache, ctx, key, staticTestData([]byte("a")))
-	cached := func() bool {
-		_, ok := cache.cache.(*s3fifo.DataCache).CurrentSeq(key)
-		return ok
+	select {
+	case err := <-secondSetDone:
+		require.NoError(t, err)
+	case <-ctx.Done():
+		t.Fatal("replacement Set did not finish")
+	}
+	require.Len(t, events, 2)
+	require.Equal(t, "set", <-events)
+	require.Equal(t, "set", <-events)
+	select {
+	case event := <-events:
+		t.Fatalf("stale eviction was delivered: %s", event)
+	default:
 	}
-
-	lock := cache.callbacksLock(key)
-	lock.Lock()
-	var wg sync.WaitGroup
-	wg.Add(2)
-	go func() {
-		defer wg.Done()
-		cache.cache.DeletePaths(ctx, []string{key.Path})
-	}()
-	require.Eventually(t, func() bool { return !cached() }, 5*time.Second, time.Millisecond, "key removed")
-	go func() {
-		defer wg.Done()
-		_, _ = cache.cache.Set(ctx, key, staticTestData([]byte("c")))
-	}()
-	require.Eventually(t, cached, 5*time.Second, time.Millisecond, "key set again")
-	lock.Unlock()
-	wg.Wait()
-
-	mu.Lock()
-	defer mu.Unlock()
-	assert.Equal(t, []string{"set", "set"}, events[key], "the stale removal is not passed on")
 }
 
 func TestMemCacheSerializesSameKeyCallbacks(t *testing.T) {
@@ -1220,22 +1221,32 @@ func TestMemCacheSerializesSameKeyCallbacks(t *testing.T) {
 	}()
 
 	<-evictStarted
+	// Make the replacement win admission. The cache can now evict
+	// unannounced replacements before the original callback returns.
+	for range 10 {
+		if d, ok := cache.cache.Get(ctx, key1); ok {
+			d.Release()
+		}
+	}
 	secondSetDone := make(chan error, 1)
 	go func() {
 		_, err := cache.cache.Set(ctx, key1, staticTestData([]byte("c")))
 		secondSetDone <- err
 	}()
 
+	// The publisher must be free to finish its I/O merge, but its
+	// notification must still follow the in-progress eviction.
 	select {
 	case err := <-secondSetDone:
 		assert.NoError(t, err)
-		t.Fatal("same-key post-set callback was not serialized behind post-evict")
-	default:
+	case <-time.After(5 * time.Second):
+		close(evictUnblock)
+		t.Fatal("same-key publication waited for PostEvict")
 	}
-
+	assert.Empty(t, events)
 	close(evictUnblock)
 	assert.NoError(t, <-firstSetDone)
-	assert.NoError(t, <-secondSetDone)
+	require.Len(t, events, 2)
 	assert.Equal(t, "evict", <-events)
 	assert.Equal(t, "set", <-events)
 }
```

**File**: `pkg/fileservice/post_evict_nested_read_test.go` (added, +259/-0)
```diff
@@ -0,0 +1,259 @@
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
+package fileservice
+
+import (
+	"bytes"
+	"context"
+	"io"
+	"sync"
+	"sync/atomic"
+	"testing"
+	"time"
+
+	"github.com/matrixorigin/matrixone/pkg/fileservice/fscache"
+	"github.com/matrixorigin/matrixone/pkg/util/toml"
+	"github.com/stretchr/testify/require"
+)
+
+const evictNestedReadPolicy = SkipFullFilePreloads | SkipMemoryCacheReads
+
+func newEvictNestedVector(cached bool) *IOVector {
+	entry := IOEntry{Offset: 1, Size: 2}
+	if cached {
+		entry.ToCacheData = CacheOriginalData
+	}
+	return &IOVector{FilePath: "object", Policy: evictNestedReadPolicy, Entries: []IOEntry{entry}}
+}
+
+func evictNestedCached(ctx context.Context, fs FileService) bool {
+	probe := &IOVector{FilePath: "object", Entries: []IOEntry{{Offset: 1, Size: 2}}}
+	defer probe.Release()
+	return TryReadMemoryCache(ctx, fs, probe)
+}
+
+type evictNestedResult struct {
+	err    error
+	data   []byte
+	cached bool
+}
+
+func awaitEvictNested[T any](t *testing.T, ctx context.Context, done <-chan T) T {
+	t.Helper()
+	select {
+	case result := <-done:
+		return result
+	case <-ctx.Done():
+		t.Fatalf("nested-read scenario did not reach its next transition: %v", ctx.Err())
+		var zero T
+		return zero
+	}
+}
+
+func TestLocalFSPostEvictNestedReadDuringUpdate(t *testing.T) {
+	testPostEvictRead(t, true, false, false)
+}
+
+func TestS3FSPostEvictNestedReadJoinedBeforeUpdate(t *testing.T) {
+	testPostEvictRead(t, false, true, false)
+}
+
+func TestMemoryCachePostEvictOnlyCallbackReadDoesNotJoinCacheUpdate(t *testing.T) {
+	testPostEvictRead(t, false, false, false)
+}
+
+func TestLocalFSPostEvictNestedReadWithPostSet(t *testing.T) {
+	testPostEvictRead(t, true, false, true)
+}
+
+func TestS3FSPostEvictNestedReadWithPostSet(t *testing.T) {
+	testPostEvictRead(t, false, true, true)
+}
+
+// In the pre-publication case the callback must join the merge before the
+// leader can update the cache. In the other cases it starts after publication.
+func testPostEvictRead(t *testing.T, local, beforeUpdate, withPostSet bool) {
+	ctx, cancel := context.WithTimeout(context.Background(), 15*time.Second)
+	defer cancel()
+	callbackStarted := make(chan struct{})
+	startNested := make(chan struct{})
+	nestedDone := make(chan evictNestedResult, 1)
+	outerDone := make(chan error, 1)
+	evictDone := make(chan error, 1)
+	nestedWait := WithEventLogger(ctx)
+	var callbackOnce sync.Once
+	var fs FileService
+	callbacks := CacheCallbacks{PostEvict: []CacheCallbackFunc{func(fscache.CacheKey, fscache.Data) {
+		callbackOnce.Do(func() {
+			close(callbackStarted)
+			select {
+			case <-startNested:
+			case <-ctx.Done():
+				nestedDone <- evictNestedResult{err: ctx.Err()}
+				return
+			}
+			nestedCtx, nestedCancel := context.WithTimeout(nestedWait, 8*time.Second)
+			defer nestedCancel()
+
+			vector := newEvictNestedVector(false)
+			err := fs.Read(nestedCtx, vector)
+			result := evictNestedResult{err: err, cached: vector.Entries[0].CachedData != nil}
+			if result.cached {
+				result.data = bytes.Clone(vector.Entries[0].CachedData.Bytes())
+			} else {
+				result.data = bytes.Clone(vector.Entries[0].Data)
+			}
+			vector.Release()
+			nestedDone <- result
+		})
+	}}}
+	var sets atomic.Int32
+	if withPostSet {
+		callbacks.PostSet = []CacheCallbackFunc{func(fscache.CacheKey, fscache.Data) { sets.Add(1) }}
+	}
+	var mem *MemCache
+	gate := &evictReadStorage{outerStarted: make(chan struct{}), releaseOuter: make(chan struct{})}
+	release := sync.OnceFunc(func() { close(gate.releaseOuter) })
+	if local {
+		l, err := NewLocalFS(ctx, "local", t.TempDir(), CacheConfig{MemoryCapacity: ptrTo(toml.ByteSize(64 << 20)), CacheCallbacks: callbacks}, nil)
+		require.NoError(t, err)
+		fs, mem = l, l.memCache
+	} else {
+		f, err := NewS3FS(ctx, ObjectStorageArguments{Name: "s3", Endpoint: "disk", Bucket: t.TempDir()}, CacheConfig{
+			DiskCapacity: ptrTo[toml.ByteSize](0), MemoryCapacity: ptrTo(toml.ByteSize(64 << 20)), CacheCallbacks: callbacks,
+		}, nil, false, false)
+		require.NoError(t, err)
+		fs, mem = f, f.memCache
+	}
+	start := sync.OnceFunc(func() { close(startNested) })
+	var workers sync.WaitGroup
+	var outer, warm *IOVector
+	outerReleased := false
+	warmReleased := false
+	t.Cleanup(func() {
+		start()
+		release()
+		cancel()
+		done := make(chan struct{})
+		go func() {
+			workers.Wait()
+			close(done)
+		}()
+		select {
+		case <-done:
+			
```

**File**: `pkg/fileservice/s3_fs_test.go` (modified, +20/-10)
```diff
@@ -2630,6 +2630,21 @@ func TestNewS3NoDefaultCredential(t *testing.T) {
 	assert.True(t, strings.Contains(err.Error(), "no valid credentials"))
 }
 
+func loggedMergeWait(ctx context.Context) bool {
+	waiterLogger := ctx.Value(EventLoggerKey).(*eventLogger)
+	waiterLogger.mu.Lock()
+	defer waiterLogger.mu.Unlock()
+	if waiterLogger.events == nil {
+		return false
+	}
+	for _, ev := range *waiterLogger.events {
+		if ev.ev == str_ioMerger_Merge_wait {
+			return true
+		}
+	}
+	return false
+}
+
 func TestS3FSIOMerger(t *testing.T) {
 	ctx := context.Background()
 
@@ -2738,16 +2753,8 @@ func TestS3FSIOMerger(t *testing.T) {
 
 	waiterCtx := WithEventLogger(readCtx)
 	startRead(waiterCtx)
-	waiterLogger := waiterCtx.Value(EventLoggerKey).(*eventLogger)
 	require.Eventually(t, func() bool {
-		waiterLogger.mu.Lock()
-		defer waiterLogger.mu.Unlock()
-		for _, ev := range *waiterLogger.events {
-			if ev.ev == str_ioMerger_Merge_wait {
-				return true
-			}
-		}
-		return false
+		return loggedMergeWait(waiterCtx)
 	}, 5*time.Second, time.Millisecond)
 
 	releaseUpdate()
@@ -6376,7 +6383,10 @@ func TestMemoryCacheCallbackCanDeleteItsObject(t *testing.T) {
 			fs, err = NewS3FS(ctx, ObjectStorageArguments{Name: "s3", Endpoint: "disk", Bucket: t.TempDir()}, CacheConfig{
 				DiskCapacity:   ptrTo[toml.ByteSize](0),
 				MemoryCapacity: ptrTo[toml.ByteSize](64 << 20),
-				CacheCallbacks: CacheCallbacks{PostSet: []CacheCallbackFunc{callback}},
+				CacheCallbacks: CacheCallbacks{
+					PostSet:   []CacheCallbackFunc{callback},
+					PostEvict: []CacheCallbackFunc{func(fscache.CacheKey, fscache.Data) {}},
+				},
 			}, nil, false, false)
 			require.NoError(t, err)
 			defer fs.Close(ctx)
```

**File**: `pkg/fileservice/s3fifo/data_cache.go` (modified, +15/-0)
```diff
@@ -105,6 +105,21 @@ func (d *DataCache) Used() int64 { return d.c.Used() }
 
 func (d *DataCache) Available() int64 { return max(d.c.Capacity()-d.c.Used(), 0) }
 
+// RetainIfCurrent borrows a specific insertion for a deferred notification
+// without recording a cache hit or changing its eviction priority. The caller
+// must release a non-nil result.
+func (d *DataCache) RetainIfCurrent(key fscache.CacheKey, seq uint64) fscache.Data {
+	hash := d.c.opts.Hash(key)
+	ix := d.c.indexOf(hash)
+	ix.mu.Lock()
+	defer ix.mu.Unlock()
+	if e := ix.lookup(hash, key); e != nil && e.seq == seq {
+		e.value.Retain()
+		return e.value.Data
+	}
+	return nil
+}
+
 // CurrentSeq returns the sequence number of key's cached data.
 func (d *DataCache) CurrentSeq(key fscache.CacheKey) (uint64, bool) { return d.c.CurrentSeq(key) }
 
```

---

### Incident Patch 2: `2b31afcf` (2026-12-31)
**Commit Message**: fix(colexec): exclude NULL slots from reused hash-build filters (#37140)

## What type of PR is this?

- [ ] API-change
- [x] BUG
- [ ] Improvement
- [ ] Documentation
- [ ] Feature
- [ ] Test and CI
- [ ] Code Refactoring

## Which issue(s) this PR fixes:

Fixes #37116.

## What this PR does / why we need it:

Reusing a prepared join can leave old group IDs in the hash iterator's
NULL slots. The non-primary-key runtime-filter collector could select
one of those slots and advance its last-seen group ID, omitting a valid
key that is present in the JoinMap. A subsequent outer join then loses a
real match; predicates on the resulting NULL can also make UPDATE,
DELETE, and INSERT SELECT affect an extra row.

Require the current insertion's validity mask before selecting a
representative row or advancing the group ID. This preserves iterator
reuse, primary-key paths, and existing filter limits without adding
allocations. Add operator regressions for repeated builds, NULL
positions, all-NULL recovery, duplicate and string keys, and
insertion-unit boundaries. The prepared-statement SQL regression checks
reads, affected-row counts, rollback, commit, and visibility from an
independent conne

**File**: `pkg/sql/colexec/hashbuild/build_test.go` (modified, +169/-0)
```diff
@@ -44,6 +44,7 @@ import (
 	"github.com/matrixorigin/matrixone/pkg/vm/engine/tae/index"
 	"github.com/matrixorigin/matrixone/pkg/vm/message"
 	"github.com/matrixorigin/matrixone/pkg/vm/process"
+	"github.com/stretchr/testify/assert"
 	"github.com/stretchr/testify/require"
 )
 
@@ -847,6 +848,174 @@ func TestHashBuildRuntimeFilterLimitFailsOpenWithoutLosingJoinKeys(
 	require.Zero(t, tc.proc.Mp().CurrNB())
 }
 
+func TestHashBuildRuntimeFilterReuseSkipsNullGroups(t *testing.T) {
+	type generation struct {
+		name   string
+		keys   []int32
+		nulls  []uint64
+		filter []int32
+	}
+
+	distinct := make([]int32, hashmap.UnitLimit)
+	for i := range distinct {
+		distinct[i] = int32(i + 1)
+	}
+	acrossUnits := make([]int32, hashmap.UnitLimit+2)
+	for i := range acrossUnits {
+		acrossUnits[i] = 2
+	}
+	acrossUnits[0], acrossUnits[hashmap.UnitLimit], acrossUnits[hashmap.UnitLimit+1] = -1, -1, 9
+
+	first := generation{name: "first", keys: []int32{2, 9}, filter: []int32{2, 9}}
+	leading := generation{name: "leading null", keys: []int32{2, 9}, nulls: []uint64{0}, filter: []int32{9}}
+	for _, scenario := range []struct {
+		name        string
+		typ         types.Type
+		generations []generation
+	}{
+		{"reuse", types.T_int32.ToType(), []generation{
+			first, leading,
+			{name: "repeat leading null", keys: leading.keys, nulls: leading.nulls, filter: leading.filter},
+			{name: "restore", keys: first.keys, filter: first.filter},
+		}},
+		{"fresh leading null", types.T_int32.ToType(), []generation{leading}},
+		{"all null and recover", types.T_int32.ToType(), []generation{
+			first,
+			{name: "all null", keys: []int32{2, 9}, nulls: []uint64{0, 1}},
+			{name: "duplicate after null", keys: []int32{7, 7}, filter: []int32{7}},
+		}},
+		{"middle and trailing nulls", types.T_int32.ToType(), []generation{
+			{name: "distinct", keys: []int32{2, 9, 5, 6}, filter: []int32{2, 9, 5, 6}},
+			{name: "middle null", keys: []int32{2, 9, 5, 5}, nulls: []uint64{1}, filter: []int32{2, 5}},
+			{name: "restore distinct", keys: []int32{2, 9, 5, 6}, filter: []int32{2, 9, 5, 6}},
+			{name: "trailing null", keys: []int32{2, 5, 5, 6}, nulls: []uint64{3}, filter: []int32{2, 5}},
+		}},
+		{"varchar reuse", types.T_varchar.ToType(), []generation{first, leading}},
+		{"unit boundary", types.T_int32.ToType(), []generation{
+			{name: "distinct first unit", keys: distinct, filter: distinct},
+			{name: "null in each unit", keys: acrossUnits, nulls: []uint64{0, hashmap.UnitLimit}, filter: []int32{2, 9}},
+		}},
+	} {
+		t.Run(scenario.name, func(t *testing.T) {
+			typ := scenario.typ
+			tc := newTestCase(t, []types.Type{typ}, []*plan.Expr{newExpr(0, typ)})
+			pool := tc.proc.Mp()
+			t.Cleanup(func() {
+				tc.arg.Free(tc.proc, false, nil)
+				tc.proc.Free()
+				require.Zero(t, pool.CurrNB())
+			})
+			tc.arg.NeedBatches = true
+			tc.arg.NeedAllocateSels = true
+			tc.arg.RuntimeFilterSpec = rawRuntimeFilterSpec(tc.arg.JoinMapTag+1, 2*hashmap.UnitLimit, typ)
+
+			stringKeys := func(keys []int32) []string {
+				result := make([]string, len(keys))
+				for i, key := range keys {
+					result[i] = fmt.Sprint(key)
+				}
+				return result
+			}
+			makeKeys := func(keys []int32, nulls []uint64) *vector.Vector {
+				if typ.Oid == types.T_varchar {
+					return testutil.MakeVarcharVector(stringKeys(keys), nulls, pool)
+				}
+				return testutil.MakeInt32Vector(keys, nulls, pool)
+			}
+
+			var cached hashmap.Iterator
+			for _, run := range scenario.generations {
+				t.Run(run.name, func(t *testing.T) {
+					board := tc.proc.GetMessageBoard()
+					board.BeforeRunonce()
+					defer func() { tc.proc.SetMessageBoard(board.Reset()) }()
+					input := batch.NewWithSize(1)
+					input.Vecs[0] = makeKeys(run.keys, run.nulls)
+					input.SetRowCount(len(run.keys))
+					mock := colexec.NewMockOperator().WithBatchs([]*batch.Batch{input})
+					defer mock.Free(tc.proc, false, nil)
+					tc.arg.SetChildren([]vm.Operator{mock})
+					defer tc.arg.Reset(tc.proc, false, nil)
+					require.NoError(t, tc.arg.Prepare(tc.proc))
+					result, err := vm.Exec(tc.arg, tc.proc)
+					require.NoError(t, err)
+					require.Equal(t, vm.ExecStop, result.Status)
+
+					builder := &tc.arg.ctr.hashmapBuilder
+					iter := builder.cachedIntIterator
+					if typ.Oid == types.T_varchar {
+						iter = builder.cachedStrIterator
+					}
+					require.NotNil(t, iter)
+					if cached != nil {
+						require.Same(t, cached, iter)
+					}
+					cached = iter
+
+					// Verify the actual hash table independently of the optional filter.
+					receiver := message.NewMessageReceiver([]int32{tc.arg.JoinMapTag}, message.AddrBroadCastOnCurrentCN(), board)
+					msgs, done, err := receiver.ReceiveMessage(false, tc.proc.Ctx)
+					require.NoError(t, err)
+					require.False(t, done)
+					require.Len(t, msgs, 1)
+					join := msgs[0].(message.JoinMapMsg).Result
+					require.True(t, join.IsSuccess())
+					joinMap := join.JoinMap()
+					require.NotNil(t, joinMap)
+					defe
```

**File**: `pkg/sql/colexec/hashbuild/hashmap.go` (modified, +2/-1)
```diff
@@ -1116,7 +1116,8 @@ buildUnits:
 				}
 				newSels := hb.uniqueSels[:0]
 				for j, v := range vals[:n] {
-					if v > vOld {
+					// NULL rows can retain group IDs from a previous insert.
+					if zvals[j] != 0 && v > vOld {
 						newSels = append(newSels, int64(vecIdx2+j))
 						vOld = v
 					}
```

**File**: `test/distributed/cases/prepare/prepared_left_join_runtime_filter.result` (added, +159/-0)
```diff
@@ -0,0 +1,159 @@
+DROP DATABASE IF EXISTS prepared_left_join_runtime_filter;
+CREATE DATABASE prepared_left_join_runtime_filter;
+USE prepared_left_join_runtime_filter;
+CREATE TABLE a(i INT PRIMARY KEY, k INT, v INT);
+CREATE TABLE b(j INT PRIMARY KEY, l INT);
+CREATE TABLE c(m INT);
+CREATE TABLE dest(i INT,j INT,m INT);
+INSERT INTO a VALUES (1,1,0),(5,2,0);
+INSERT INTO b VALUES (2,1),(9,2);
+INSERT INTO c VALUES (5),(6),(9);
+PREPARE st FROM 'SELECT a.i,b.j,c.m FROM a LEFT JOIN b ON a.k=b.l AND b.j>? LEFT JOIN c ON b.j=c.m ORDER BY a.i';
+SET @x=0;
+EXECUTE st USING @x;
+➤ i[4,32,0]  ¦  j[4,32,0]  ¦  m[4,32,0]  𝄀
+1  ¦  2  ¦  null  𝄀
+5  ¦  9  ¦  9
+SET @x=3;
+EXECUTE st USING @x;
+➤ i[4,32,0]  ¦  j[4,32,0]  ¦  m[4,32,0]  𝄀
+1  ¦  null  ¦  null  𝄀
+5  ¦  9  ¦  9
+SET @x=3;
+EXECUTE st USING @x;
+➤ i[4,32,0]  ¦  j[4,32,0]  ¦  m[4,32,0]  𝄀
+1  ¦  null  ¦  null  𝄀
+5  ¦  9  ¦  9
+SET @x=0;
+EXECUTE st USING @x;
+➤ i[4,32,0]  ¦  j[4,32,0]  ¦  m[4,32,0]  𝄀
+1  ¦  2  ¦  null  𝄀
+5  ¦  9  ¦  9
+SET @x=9;
+EXECUTE st USING @x;
+➤ i[4,32,0]  ¦  j[4,32,0]  ¦  m[4,32,0]  𝄀
+1  ¦  null  ¦  null  𝄀
+5  ¦  null  ¦  null
+SET @x=3;
+EXECUTE st USING @x;
+➤ i[4,32,0]  ¦  j[4,32,0]  ¦  m[4,32,0]  𝄀
+1  ¦  null  ¦  null  𝄀
+5  ¦  9  ¦  9
+DEALLOCATE PREPARE st;
+SELECT a.i,b.j,c.m FROM a LEFT JOIN b ON a.k=b.l AND b.j>3 LEFT JOIN c ON b.j=c.m ORDER BY a.i;
+➤ i[4,32,0]  ¦  j[4,32,0]  ¦  m[4,32,0]  𝄀
+1  ¦  null  ¦  null  𝄀
+5  ¦  9  ¦  9
+PREPARE st FROM 'SELECT a.i,b.j,c.m FROM a LEFT JOIN b ON a.k=b.l AND b.j>? LEFT JOIN c ON b.j=c.m ORDER BY a.i';
+SET @x=3;
+EXECUTE st USING @x;
+➤ i[4,32,0]  ¦  j[4,32,0]  ¦  m[4,32,0]  𝄀
+1  ¦  null  ¦  null  𝄀
+5  ¦  9  ¦  9
+DEALLOCATE PREPARE st;
+PREPARE st FROM 'SELECT COUNT(c.m) FROM a LEFT JOIN b ON a.k=b.l AND b.j>? LEFT JOIN c ON b.j=c.m';
+SET @x=0;
+EXECUTE st USING @x;
+➤ COUNT(c.m)[-5,64,0]  𝄀
+1
+SET @x=3;
+EXECUTE st USING @x;
+➤ COUNT(c.m)[-5,64,0]  𝄀
+1
+SET @x=3;
+EXECUTE st USING @x;
+➤ COUNT(c.m)[-5,64,0]  𝄀
+1
+SET @x=0;
+EXECUTE st USING @x;
+➤ COUNT(c.m)[-5,64,0]  𝄀
+1
+SET @x=9;
+EXECUTE st USING @x;
+➤ COUNT(c.m)[-5,64,0]  𝄀
+0
+SET @x=3;
+EXECUTE st USING @x;
+➤ COUNT(c.m)[-5,64,0]  𝄀
+1
+DEALLOCATE PREPARE st;
+PREPARE st FROM 'INSERT INTO dest SELECT a.i,b.j,c.m FROM a LEFT JOIN b ON a.k=b.l AND b.j>? LEFT JOIN c ON b.j=c.m WHERE c.m IS NULL';
+BEGIN;
+SET @x=0;
+EXECUTE st USING @x;
+SELECT ROW_COUNT();
+➤ ROW_COUNT()[-5,64,0]  𝄀
+1
+ROLLBACK;
+USE prepared_left_join_runtime_filter;
+SELECT * FROM a ORDER BY i;
+➤ i[4,32,0]  ¦  k[4,32,0]  ¦  v[4,32,0]  𝄀
+1  ¦  1  ¦  0  𝄀
+5  ¦  2  ¦  0
+SELECT * FROM dest ORDER BY i;
+➤ i[4,32,0]  ¦  j[4,32,0]  ¦  m[4,32,0]
+BEGIN;
+SET @x=3;
+EXECUTE st USING @x;
+SELECT ROW_COUNT();
+➤ ROW_COUNT()[-5,64,0]  𝄀
+1
+COMMIT;
+DEALLOCATE PREPARE st;
+USE prepared_left_join_runtime_filter;
+SELECT * FROM dest ORDER BY i;
+➤ i[4,32,0]  ¦  j[4,32,0]  ¦  m[4,32,0]  𝄀
+1  ¦  null  ¦  null
+PREPARE st FROM 'UPDATE a LEFT JOIN b ON a.k=b.l AND b.j>? LEFT JOIN c ON b.j=c.m SET a.v=a.v+1 WHERE c.m IS NULL';
+BEGIN;
+SET @x=0;
+EXECUTE st USING @x;
+SELECT ROW_COUNT();
+➤ ROW_COUNT()[-5,64,0]  𝄀
+1
+ROLLBACK;
+USE prepared_left_join_runtime_filter;
+SELECT * FROM a ORDER BY i;
+➤ i[4,32,0]  ¦  k[4,32,0]  ¦  v[4,32,0]  𝄀
+1  ¦  1  ¦  0  𝄀
+5  ¦  2  ¦  0
+BEGIN;
+SET @x=3;
+EXECUTE st USING @x;
+SELECT ROW_COUNT();
+➤ ROW_COUNT()[-5,64,0]  𝄀
+1
+COMMIT;
+DEALLOCATE PREPARE st;
+USE prepared_left_join_runtime_filter;
+SELECT * FROM a ORDER BY i;
+➤ i[4,32,0]  ¦  k[4,32,0]  ¦  v[4,32,0]  𝄀
+1  ¦  1  ¦  1  𝄀
+5  ¦  2  ¦  0
+UPDATE a SET v=0 WHERE i=1;
+PREPARE st FROM 'DELETE a FROM a LEFT JOIN b ON a.k=b.l AND b.j>? LEFT JOIN c ON b.j=c.m WHERE c.m IS NULL';
+BEGIN;
+SET @x=0;
+EXECUTE st USING @x;
+SELECT ROW_COUNT();
+➤ ROW_COUNT()[-5,64,0]  𝄀
+1
+ROLLBACK;
+USE prepared_left_join_runtime_filter;
+SELECT * FROM a ORDER BY i;
+➤ i[4,32,0]  ¦  k[4,32,0]  ¦  v[4,32,0]  𝄀
+1  ¦  1  ¦  0  𝄀
+5  ¦  2  ¦  0
+BEGIN;
+SET @x=3;
+EXECUTE st USING @x;
+SELECT ROW_COUNT();
+➤ ROW_COUNT()[-5,64,0]  𝄀
+1
+COMMIT;
+DEALLOCATE PREPARE st;
+USE prepared_left_join_runtime_filter;
+SELECT * FROM a ORDER BY i;
+➤ i[4,32,0]  ¦  k[4,32,0]  ¦  v[4,32,0]  𝄀
+5  ¦  2  ¦  0
+DROP DATABASE prepared_left_join_runtime_filter;
```

**File**: `test/distributed/cases/prepare/prepared_left_join_runtime_filter.sql` (added, +117/-0)
```diff
@@ -0,0 +1,117 @@
+DROP DATABASE IF EXISTS prepared_left_join_runtime_filter;
+CREATE DATABASE prepared_left_join_runtime_filter;
+USE prepared_left_join_runtime_filter;
+CREATE TABLE a(i INT PRIMARY KEY, k INT, v INT);
+CREATE TABLE b(j INT PRIMARY KEY, l INT);
+CREATE TABLE c(m INT);
+CREATE TABLE dest(i INT,j INT,m INT);
+INSERT INTO a VALUES (1,1,0),(5,2,0);
+INSERT INTO b VALUES (2,1),(9,2);
+INSERT INTO c VALUES (5),(6),(9);
+
+-- Reuse one statement across matched, unmatched, and recovered inputs.
+PREPARE st FROM 'SELECT a.i,b.j,c.m FROM a LEFT JOIN b ON a.k=b.l AND b.j>? LEFT JOIN c ON b.j=c.m ORDER BY a.i';
+SET @x=0;
+EXECUTE st USING @x;
+SET @x=3;
+EXECUTE st USING @x;
+SET @x=3;
+EXECUTE st USING @x;
+SET @x=0;
+EXECUTE st USING @x;
+SET @x=9;
+EXECUTE st USING @x;
+SET @x=3;
+EXECUTE st USING @x;
+DEALLOCATE PREPARE st;
+SELECT a.i,b.j,c.m FROM a LEFT JOIN b ON a.k=b.l AND b.j>3 LEFT JOIN c ON b.j=c.m ORDER BY a.i;
+PREPARE st FROM 'SELECT a.i,b.j,c.m FROM a LEFT JOIN b ON a.k=b.l AND b.j>? LEFT JOIN c ON b.j=c.m ORDER BY a.i';
+SET @x=3;
+EXECUTE st USING @x;
+DEALLOCATE PREPARE st;
+
+-- Check the joined column through an independent aggregate.
+PREPARE st FROM 'SELECT COUNT(c.m) FROM a LEFT JOIN b ON a.k=b.l AND b.j>? LEFT JOIN c ON b.j=c.m';
+SET @x=0;
+EXECUTE st USING @x;
+SET @x=3;
+EXECUTE st USING @x;
+SET @x=3;
+EXECUTE st USING @x;
+SET @x=0;
+EXECUTE st USING @x;
+SET @x=9;
+EXECUTE st USING @x;
+SET @x=3;
+EXECUTE st USING @x;
+DEALLOCATE PREPARE st;
+
+-- INSERT SELECT reuses the same statement after rollback. A separate session reads the results.
+PREPARE st FROM 'INSERT INTO dest SELECT a.i,b.j,c.m FROM a LEFT JOIN b ON a.k=b.l AND b.j>? LEFT JOIN c ON b.j=c.m WHERE c.m IS NULL';
+BEGIN;
+SET @x=0;
+EXECUTE st USING @x;
+SELECT ROW_COUNT();
+ROLLBACK;
+-- @session:id=1{
+USE prepared_left_join_runtime_filter;
+SELECT * FROM a ORDER BY i;
+SELECT * FROM dest ORDER BY i;
+-- @session}
+BEGIN;
+SET @x=3;
+EXECUTE st USING @x;
+SELECT ROW_COUNT();
+COMMIT;
+DEALLOCATE PREPARE st;
+-- @session:id=1{
+USE prepared_left_join_runtime_filter;
+SELECT * FROM dest ORDER BY i;
+-- @session}
+
+-- UPDATE reuses the same statement after rollback. A separate session reads the results.
+PREPARE st FROM 'UPDATE a LEFT JOIN b ON a.k=b.l AND b.j>? LEFT JOIN c ON b.j=c.m SET a.v=a.v+1 WHERE c.m IS NULL';
+BEGIN;
+SET @x=0;
+EXECUTE st USING @x;
+SELECT ROW_COUNT();
+ROLLBACK;
+-- @session:id=2{
+USE prepared_left_join_runtime_filter;
+SELECT * FROM a ORDER BY i;
+-- @session}
+BEGIN;
+SET @x=3;
+EXECUTE st USING @x;
+SELECT ROW_COUNT();
+COMMIT;
+DEALLOCATE PREPARE st;
+-- @session:id=2{
+USE prepared_left_join_runtime_filter;
+SELECT * FROM a ORDER BY i;
+-- @session}
+UPDATE a SET v=0 WHERE i=1;
+
+-- DELETE reuses the same statement after rollback. A separate session reads the results.
+PREPARE st FROM 'DELETE a FROM a LEFT JOIN b ON a.k=b.l AND b.j>? LEFT JOIN c ON b.j=c.m WHERE c.m IS NULL';
+BEGIN;
+SET @x=0;
+EXECUTE st USING @x;
+SELECT ROW_COUNT();
+ROLLBACK;
+-- @session:id=3{
+USE prepared_left_join_runtime_filter;
+SELECT * FROM a ORDER BY i;
+-- @session}
+BEGIN;
+SET @x=3;
+EXECUTE st USING @x;
+SELECT ROW_COUNT();
+COMMIT;
+DEALLOCATE PREPARE st;
+-- @session:id=3{
+USE prepared_left_join_runtime_filter;
+SELECT * FROM a ORDER BY i;
+-- @session}
+
+DROP DATABASE prepared_left_join_runtime_filter;
```

---

### Incident Patch 3: `7c313373` (2026-12-31)
**Commit Message**: fix(sql): require COPY for ADD FOREIGN KEY and align legacy DML column order on evolved tables (#37132)

## What type of PR is this?

- [x] BUG

## Which issue(s) this PR fixes:

issue #33035

## What this PR does / why we need it:

Follow-up fix to `#36522` and `#37117` addressing two related
schema-evolution defects surfaced by deep audit on tables where Instant
`ADD COLUMN` places new visible columns after hidden key/cluster columns
(`__mo_cpkey_col`, `__mo_cluster_by`):

1. **Schema-evolved `ALTER TABLE ... ADD FOREIGN KEY` guard
(`pkg/sql/plan/build_alter_table.go`, `pkg/sql/compile/ddl.go`)**:
- `resolveAlterTableAlgorithm` classified `*tree.ForeignKey` as
`AlterTable_INPLACE` even on schema-evolved tables, and
`compile/ddl.go`'s `AlterTable_Action_AddFk` lacked a live-relation
`SchemaEvolved` guard. An evolved table could acquire a foreign key
in-place while retaining non-canonical column order, violating v1's
scope boundary and triggering legacy FK action column-order mismatches.
- Fix: require `plan.AlterTable_COPY` for `*tree.ForeignKey` in
`resolveAlterTableAlgorithm` when
`features.IsSchemaEvolved(tableDef.FeatureFlag)` (automatically
rebuilding to canonical layout and 

**File**: `pkg/sql/compile/alter_test.go` (modified, +1/-0)
```diff
@@ -1362,6 +1362,7 @@ func TestAlterTableInplacePersistsAddFkBindingToDurableRelationRequest(t *testin
 		db.EXPECT().GetDatabaseId(gomock.Any()).Return("1").AnyTimes()
 		rel.EXPECT().GetTableID(gomock.Any()).Return(uint64(100)).AnyTimes()
 		rel.EXPECT().GetExtraInfo().Return(&api.SchemaExtra{}).AnyTimes()
+		rel.EXPECT().GetTableDef(gomock.Any()).Return(nil).AnyTimes()
 		// The in-place consumer resolves the relation's owning database for
 		// the durable request identity before assembling UpdateConstraint.
 		rel.EXPECT().GetDBID(gomock.Any()).Return(uint64(1)).AnyTimes()
```

**File**: `pkg/sql/compile/ddl.go` (modified, +25/-0)
```diff
@@ -1390,6 +1390,9 @@ func (s *Scope) alterTableInplace(c *Compile, cleanup *alterAutoIncrementResetCl
 				extra.IndexTables = newIndexes
 			}
 		case *plan.AlterTable_Action_AddFk:
+			if err := checkLiveRelationSchemaEvolvedAddFkAllowed(c.proc.Ctx, rel, oTableDef); err != nil {
+				return err
+			}
 			hasUpdateConstraints = true
 			oTableDef.Fkeys = append(oTableDef.Fkeys, nil)
 			copy(oTableDef.Fkeys[addedForeignKeyCount+1:], oTableDef.Fkeys[addedForeignKeyCount:])
@@ -5618,6 +5621,28 @@ func WithRestoreCloneReceipt(ctx context.Context, receipt *RestoreCloneReceipt)
 	return context.WithValue(ctx, restoreCloneReceiptKey{}, receipt)
 }
 
+func checkLiveRelationSchemaEvolvedAddFkAllowed(
+	ctx context.Context,
+	rel engine.Relation,
+	tableDef *plan.TableDef,
+) error {
+	if !isRelationSchemaEvolved(ctx, rel, tableDef) {
+		return nil
+	}
+	name := ""
+	if tableDef != nil {
+		name = tableDef.Name
+	}
+	if name == "" && rel != nil {
+		name = rel.GetTableName()
+	}
+	return moerr.NewNotSupportedf(
+		ctx,
+		"adding foreign key in-place on schema-evolved table %q is not supported in v1 (run ALTER TABLE %s ALGORITHM=COPY first)",
+		name, name,
+	)
+}
+
 func checkLiveRelationSchemaEvolvedAddIndexAllowed(
 	ctx context.Context,
 	rel engine.Relation,
```

**File**: `pkg/sql/compile/schema_evolution_pr2b1_test.go` (modified, +20/-0)
```diff
@@ -74,3 +74,23 @@ func TestCheckLiveRelationSchemaEvolvedAddIndexAllowed(t *testing.T) {
 		require.NoError(t, checkLiveRelationSchemaEvolvedAddIndexAllowed(ctx, livePlainRel, stalePlanDef, idx))
 	}
 }
+
+func TestCheckLiveRelationSchemaEvolvedAddFkAllowed(t *testing.T) {
+	ctx := context.Background()
+	stalePlanDef := &plan.TableDef{Name: "t_live_evolved"}
+	liveEvolvedRel := &stubEvolvedIndexRelation{
+		name:  "t_live_evolved",
+		extra: &api.SchemaExtra{FeatureFlag: features.SchemaEvolved},
+		def:   &plan.TableDef{Name: "t_live_evolved", FeatureFlag: features.SchemaEvolved},
+	}
+	livePlainRel := &stubEvolvedIndexRelation{
+		name:  "t_live_plain",
+		extra: &api.SchemaExtra{},
+		def:   &plan.TableDef{Name: "t_live_plain"},
+	}
+
+	err := checkLiveRelationSchemaEvolvedAddFkAllowed(ctx, liveEvolvedRel, stalePlanDef)
+	require.Error(t, err)
+	require.ErrorContains(t, err, "ALGORITHM=COPY")
+	require.NoError(t, checkLiveRelationSchemaEvolvedAddFkAllowed(ctx, livePlainRel, stalePlanDef))
+}
```

**File**: `pkg/sql/plan/build_alter_table.go` (modified, +5/-1)
```diff
@@ -1952,7 +1952,11 @@ Loop:
 			case *tree.PrimaryKeyIndex:
 				algorithm = plan.AlterTable_COPY
 			case *tree.ForeignKey:
-				algorithm = plan.AlterTable_INPLACE
+				if tableDef != nil && features.IsSchemaEvolved(tableDef.FeatureFlag) {
+					algorithm = plan.AlterTable_COPY
+				} else {
+					algorithm = plan.AlterTable_INPLACE
+				}
 			case *tree.UniqueIndex:
 				algorithm = plan.AlterTable_INPLACE
 			case *tree.Index:
```

**File**: `pkg/sql/plan/build_delete_fk.go` (modified, +2/-2)
```diff
@@ -559,7 +559,7 @@ func (target *deleteSetNullTarget) buildUpdate(
 			update.updateColPosMap[col.Name] = pos
 			projection = append(projection, value)
 		}
-		if col.Name != catalog.Row_ID && col.Name != catalog.CPrimaryKeyColName {
+		if !isLegacyUpdateExcludedHiddenCol(col) {
 			update.insertColPos = append(update.insertColPos, pos)
 		}
 	}
@@ -847,7 +847,7 @@ func appendRecomputeGeneratedColumnsProject(
 func rebuildInsertColPos(table *TableDef, updateColPosMap map[string]int) []int {
 	insertColPos := make([]int, 0, len(table.Cols))
 	for i, col := range table.Cols {
-		if col.Name == catalog.Row_ID || col.Name == catalog.CPrimaryKeyColName {
+		if isLegacyUpdateExcludedHiddenCol(col) {
 			continue
 		}
 		if pos, ok := updateColPosMap[col.Name]; ok {
```

**File**: `pkg/sql/plan/build_dml_util.go` (modified, +149/-9)
```diff
@@ -187,6 +187,7 @@ func buildInsertPlans(
 	insertWithoutUniqueKeyMap map[string]bool,
 	ifInsertFromUniqueColMap map[string]bool,
 	loadConstraintIgnore bool,
+	catalogCols []*ColDef,
 ) error {
 
 	var err error
@@ -211,7 +212,7 @@ func buildInsertPlans(
 	}
 
 	// add plan: -> preinsert -> sink
-	lastNodeId = appendPreInsertNode(builder, bindCtx, objRef, tableDef, lastNodeId, false)
+	lastNodeId, _ = appendPreInsertNode(builder, bindCtx, objRef, tableDef, lastNodeId, false, catalogCols)
 	asyncColumns, err := asyncDatalinkColumns(tableDef)
 	if err != nil {
 		return err
@@ -337,7 +338,7 @@ func buildUpdatePlans(ctx CompilerContext, builder *QueryBuilder, bindCtx *BindC
 	newCols := make([]*ColDef, 0, len(updatePlanCtx.tableDef.Cols))
 	oldRowIdPos := len(updatePlanCtx.tableDef.Cols) - 1
 	for _, col := range updatePlanCtx.tableDef.Cols {
-		if col.Hidden && col.Name != catalog.FakePrimaryKeyColName && !isFunctionalColumn(col) {
+		if isLegacyUpdateExcludedHiddenCol(col) {
 			continue
 		}
 		newCols = append(newCols, col)
@@ -363,12 +364,13 @@ func buildUpdatePlans(ctx CompilerContext, builder *QueryBuilder, bindCtx *BindC
 	}
 	lastNodeId = builder.appendNode(projectNode, bindCtx)
 	//append preinsert node
-	lastNodeId = appendPreInsertNode(builder, bindCtx, updatePlanCtx.objRef, insertTable, lastNodeId, true)
+	var preInsertNodeId int32
+	lastNodeId, preInsertNodeId = appendPreInsertNode(builder, bindCtx, updatePlanCtx.objRef, insertTable, lastNodeId, true, updatePlanCtx.tableDef.Cols)
 	if updatePlanCtx.preserveUpdateSourceProjection {
 		if builder.preservePreInsertProjection == nil {
 			builder.preservePreInsertProjection = make(map[int32]struct{})
 		}
-		builder.preservePreInsertProjection[lastNodeId] = struct{}{}
+		builder.preservePreInsertProjection[preInsertNodeId] = struct{}{}
 	}
 
 	asyncColumns, err := asyncDatalinkColumns(insertTable)
@@ -612,7 +614,7 @@ func appendSelfReferOnUpdateCascadeRoots(
 
 	visiblePos := 0
 	for oldPos, col := range tableDef.Cols {
-		if col.Hidden && col.Name != catalog.FakePrimaryKeyColName && !isFunctionalColumn(col) {
+		if isLegacyUpdateExcludedHiddenCol(col) {
 			continue
 		}
 		if pos, updated := updatePlanCtx.updateColPosMap[col.Name]; updated {
@@ -1604,7 +1606,7 @@ func buildDeletePlans(ctx CompilerContext, builder *QueryBuilder, bindCtx *BindC
 					}
 
 					for idx, col := range childTableDef.Cols {
-						if col.Name != catalog.Row_ID && col.Name != catalog.CPrimaryKeyColName {
+						if !isLegacyUpdateExcludedHiddenCol(col) {
 							if pos, ok := updateChildColPosMap[col.Name]; ok {
 								insertColPos = append(insertColPos, pos)
 							} else {
@@ -3511,10 +3513,18 @@ func makeClusterByExpr(tableDef *plan.TableDef, name2ColIndex map[string]int32)
 	}
 }
 
+// isLegacyUpdateExcludedHiddenCol reports whether col is omitted from the
+// pre-insert input of legacy buildUpdatePlans (synthetic hidden keys such as
+// __mo_cpkey_col and __mo_cluster_by, and __mo_rowid). Fake primary keys and
+// hidden functional-index backing columns remain in the input stream.
+func isLegacyUpdateExcludedHiddenCol(col *ColDef) bool {
+	return col.Hidden && col.Name != catalog.FakePrimaryKeyColName && !isFunctionalColumn(col)
+}
+
 // appendPreInsertNode  append preinsert node
 func appendPreInsertNode(builder *QueryBuilder, bindCtx *BindContext,
 	objRef *ObjectRef, tableDef *TableDef,
-	lastNodeId int32, isUpdate bool) int32 {
+	lastNodeId int32, isUpdate bool, catalogCols []*ColDef) (int32, int32) {
 
 	preInsertProjection := getProjectionByLastNode(builder, lastNodeId)
 	hiddenColumnTyp, hiddenColumnName := getHiddenColumnForPreInsert(tableDef)
@@ -3560,7 +3570,9 @@ func appendPreInsertNode(builder *QueryBuilder, bindCtx *BindContext,
 			ClusterByExpr: makeClusterByExpr(tableDef, name2ColIndex),
 		},
 	}
-	lastNodeId = builder.appendNode(preInsertNode, bindCtx)
+	preInsertColCount := len(tableDef.Cols)
+	preInsertNodeId := builder.appendNode(preInsertNode, bindCtx)
+	lastNodeId = preInsertNodeId
 
 	// append hidden column to tableDef
 	if tableDef.Pkey != nil && tableDef.Pkey.PkeyColName == catalog.CPrimaryKeyColName {
@@ -3570,6 +3582,13 @@ func appendPreInsertNode(builder *QueryBuilder, bindCtx *BindContext,
 		tableDef.Cols = append(tableDef.Cols, tableDef.ClusterBy.CompCbkeyCol)
 	}
 
+	// On schema-evolved tables, hidden key/cluster columns can precede newly
+	// instant-added visible columns in catalog order, whereas PRE_INSERT always
+	// appends synthesized cpkey/cbkey columns at the tail of its output batch.
+	// Project back into physical catalog order when they differ so downstream
+	// lock, index, insert, and S3-writer nodes stay aligned with TN.
+	lastNodeId = reorderLegacyPreInsertCols(builder, bindCtx, tableDef, lastNodeId, preInsertColCount, preInsertProjection, isUpdate, catalogCols)
+
 	if !isUpdate {
 		if lockNodeId, ok := appendLockNode(
 			builder,
@@ -3584,7 +3603,128 @@ func appendPreInsertNode(builder *QueryBuilder, bindCtx *B
```

**File**: `pkg/sql/plan/build_insert.go` (modified, +5/-1)
```diff
@@ -208,7 +208,11 @@ func buildInsert(stmt *tree.Insert, ctx CompilerContext, isReplace bool, isPrepa
 		}
 		query.StmtType = plan.Query_INSERT
 	} else {
-		err = buildInsertPlans(ctx, builder, bindCtx, stmt, objRef, tableDef, rewriteInfo.rootId, ifExistAutoPkCol, insertWithoutUniqueKeyMap, ifInsertFromUniqueColMap, false)
+		var rawCols []*ColDef
+		if len(tblInfo.rawCols) > 0 {
+			rawCols = tblInfo.rawCols[0]
+		}
+		err = buildInsertPlans(ctx, builder, bindCtx, stmt, objRef, tableDef, rewriteInfo.rootId, ifExistAutoPkCol, insertWithoutUniqueKeyMap, ifInsertFromUniqueColMap, false, rawCols)
 		if err != nil {
 			return nil, err
 		}
```

**File**: `pkg/sql/plan/build_load.go` (modified, +1/-1)
```diff
@@ -839,7 +839,7 @@ func buildLoad(stmt *tree.Load, ctx CompilerContext, isPrepareStmt bool) (*Plan,
 			return nil, err
 		}
 	} else {
-		err = buildInsertPlans(ctx, builder, bindCtx, nil, objRef, newTableDef, lastNodeId, ifExistAutoPkCol, nil, nil, tree.IsIgnoreStatement(stmt))
+		err = buildInsertPlans(ctx, builder, bindCtx, nil, objRef, newTableDef, lastNodeId, ifExistAutoPkCol, nil, nil, tree.IsIgnoreStatement(stmt), rawTableDef.Cols)
 		if err != nil {
 			return nil, err
 		}
```

#### Recent Merged Pull Requests:
- **PR #37142** (2026-12-31): test: release read vectors in spill and mixed stream tests (@XuPeng-SH)
- **PR #37140** (2026-12-31): fix(colexec): exclude NULL slots from reused hash-build filters (@ck89119)
- **PR #37137** (2026-12-31): docs(colexec): explain when ARM64 scans probe four Bloom keys at a time (@zuyu)
- **PR #37134** (2026-12-31): test(dml): isolate checkpoint merge scenario and cleanup deadlines (@XuPeng-SH)
- **PR #37133** (2026-12-31): test(cdc): arm rollback failure before starting the change stream on 4.2-dev (@XuPeng-SH)
- **PR #37132** (2026-12-31): fix(sql): require COPY for ADD FOREIGN KEY and align legacy DML column order on evolved tables (@VioletQwQ-0)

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

## X. fileservice): prevent MemCache callback deadlocks during path deletion

**RULE**:
When implementing operations in `docs/design/20261126-fileservice-cache-v2.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c27fbd86`: fileservice): prevent MemCache callback deadlocks during path deletion. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/design/20261126-fileservice-cache-v2.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
  `PostEvict`) are serialized per exact key only while that key is active. With no
  `PostSet`, insertion returns immediately and never waits for an eviction callback.
  With both callbacks, waiting for an earlier notification during insertion
  would let a nested read wait on the very I/O merge whose leader is publishing
  the value. This also affects followers that joined before the cache update.
  Instead, 256 shards track active keys. The owner runs callbacks outside the
  shard lock. A concurrent insertion records only its sequence and returns,
  leaving the leader free to complete the merge. At handoff the owner retains
  the replacement under the cache index lock only if that sequence is current.
  It releases that reference after notification. This lookup does not affect
  admission or eviction priority. Superseded values cannot build up a backlog.
  Removing the generation being announced marks it for eviction after the
  last set callback, unless the key has since been replaced. The initial
  notification borrows the caller's reference. Eviction-only removals retain
  synchronous backpressure. The last owner clears the state and wakes any
  waiters, including during panic
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
  `PostEvict`) run under per-key callback locks, as on main: a callback that deletes an
  object whose removal notifies under the lock it holds waits for itself. No caller in
  the repository sets these callbacks. Not taken: `Delete` waiting for the reads (a cache
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c27fbd86` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
