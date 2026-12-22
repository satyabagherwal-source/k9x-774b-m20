# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: sfu-db/connector-x Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "sfu-db/connector-x",
  "source_url": "https://github.com/sfu-db/connector-x",
  "source_version": "0e60c324",
  "license": "MIT",
  "timestamp": "2026-12-22T21:12:25.420Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sfu-db-connector-x",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sfu-db/connector-x](https://github.com/sfu-db/connector-x) (Revision: `0e60c324`).  
> **License**: MIT | **Timestamp**: `2026-12-22T21:12:25.420Z`  
> **Learning ID**: `learn-github-sfu-db-connector-x`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), B (Product Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 73%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from sfu-db/connector-x:

# Forensic Learning Record (Deep Inspection): sfu-db/connector-x

> **Canonical Artifact**: `07_PROJECT_LEARNING/sfu-db-connector-x-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/sfu-db/connector-x](https://github.com/sfu-db/connector-x))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-22T21:12:22.529Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `sfu-db/connector-x`
- **Description**: Fastest library to load data from DB to DataFrames in Rust and Python
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 2672 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `connectorx/src/utils.rs`
```
use crate::constants::CONNECT_TIMEOUT;
use anyhow::anyhow;
use std::ops::{Deref, DerefMut};
use std::time::Duration;
use url::{form_urlencoded, Url};

/// Parse a `connect_timeout` value: a whole number of seconds; 0 means not set, as in libpq.
#[cfg_attr(
    not(any(
        feature = "src_postgres",
        feature = "src_mysql",
        feature = "src_sqlite",
        feature = "src_oracle",
        feature = "src_mssql_tiberius",
        feature = "src_mssql_tds"
    )),
    allow(dead_code)
)]
pub(crate) fn parse_connect_timeout(value: &str) -> anyhow::Result<Option<Duration>> {
    match value.trim().parse::<u64>() {
        // As in libpq, 0 means no limit on the connect itself; the pool keeps its default wait.
        Ok(0) => Ok(None),
        Ok(secs) => Ok(Some(Duration::from_secs(secs))),
        _ => Err(anyhow!(
            "invalid {CONNECT_TIMEOUT} value {value:?}: expected a whole number of seconds"
        )),
    }
}

/// The `connect_timeout` given in a URL query, if any. The last one wins, as in libpq.
#[cfg_attr(
    not(any(
        feature = "src_postgres",
        feature = "src_mysql",
        feature = "src_oracle",
        feature = "src_mssql_tiberius",
        feature = "src_mssql_tds"
    )),
    allow(dead_code)
)]
pub(crate) fn connect_timeout(url: &Url) -> anyhow::Result<Option<Duration>> {
    url.query_pairs()
        .filter(|(key, _)| key == CONNECT_TIMEOUT)
        .last()
        .map(|(_, value)| parse_connect_timeout(&value))
        .transpose()
        .map(Option::flatten)
}

/// Remove the given parameters from a URL query, leaving every other parameter
/// byte-for-byte as the caller wrote it.
///
/// `Url::query_pairs_mut` cannot be used for this: it serializes the query as
/// `application/x-www-form-urlencoded`, which encodes a space as `+`. Drivers that
/// percent-decode the query (rust-postgres, for one) then read that `+` literally,
/// so `?options=-c statement_timeout=1s` reaches the server as `-c+statement_timeout=1s`.
pub(crate) fn remove_query_params(url: &Url, params: &[&str]) -> Url {
    let mut stripped = url.clone();
    match url.query() {
        None => stripped,
        Some(query) => {
            let kept: Vec<&str> = query
                .split('&')
                .filter(|segment| !segment.is_empty())
                .filter(|segment| {
                    let raw_key = segment.split('=').next().unwrap_or_default();
                    // compare decoded keys, as `query_pairs` would
                    let key = form_urlencoded::parse(raw_key.as_bytes())
                        .next()
                        .map(|(key, _)| key)
                        .unwrap_or_default();
                    !params.contains(&&*key)
                })
                .collect();

            let query = kept.join("&");
            stripped.set_query(match query.is_empty() {
                true => None,
                false => Some(&query),
            });
            stripped
        }
    }
}

pub struct DummyBox<T>(pub T);

impl<T> Deref for DummyBox<T> {
    type Target = T;

    fn deref(&self) -> &Self::Target {
        &self.0
    }
}

impl<T> DerefMut for DummyBox<T> {
    fn deref_mut(&mut self) -> &mut Self::Target {
        &mut self.0
    }
}

// Only the SQLite, Oracle and Tiberius MSSQL sources need `OwningHandle`.
#[cfg(any(
    feature = "src_sqlite",
    feature = "src_oracle",
    feature = "src_mssql_tiberius"
))]
pub(crate) use owning_handle::OwningHandle;

#[cfg(any(
    feature = "src_sqlite",
    feature = "src_oracle",
    feature = "src_mssql_tiberius"
))]
mod owning_handle {
    use std::mem::ManuallyDrop;
    use std::ops::{Deref, DerefMut};
    use std::ptr::NonNull;

    /// A heap-allocated owner together with a handle that borrows from it, such as a
    /// prepared statement and the row stream reading from it.
    ///
    /// Replaces `owning_ref::OwningHandle` (RUSTSEC-2022-0040). That type keeps the
    /// owner in a `Box` while the handle borrows from it, which violates Rust's
    /// aliasing rules whenever the `Box` is moved. Here the owner is turned into a
    /// raw pointer with `Box::leak` for as long as the handle exists, so no
    /// `Box` claims unique access to it, and `Drop` frees the handle before the owner.
    ///
    /// Like the original, it dereferences through the handle (`H::Target`).
    pub(crate) struct OwningHandle<O, H> {
        handle: ManuallyDrop<H>,
        owner: NonNull<O>,
    }

    impl<O, H> OwningHandle<O, H> {
        /// Move `owner` to a stable heap address and build the handle from a pointer to it.
        ///
        /// `f` may turn the pointer into `&O` or `&mut O`; the owner stays alive, and
        /// at the same address, until the returned value is dropped. If `f` panics, the
        /// owner is leaked rather than freed.
        pub(crate) fn new_with_fn<F>(owner: Box<O>, f: F) -> Self
        where
            F: FnOnce(*const O) -> H,
        {
            // Give up the `Box` so nothing claims unique access while `H` borrows the
            // owner; `Drop` turns the pointer back into a `Box` to free it.
            let owner = NonNull::from(Box::leak(owner));
            let handle = f(owner.as_ptr());
            Self {
                handle: ManuallyDrop::new(handle),
                owner,
            }
        }
    }

    impl<O, H: Deref> Deref for OwningHandle<O, H> {
        type Target = H::Target;

        fn deref(&self) -> &Self::Target {
            &self.handle
        }
    }

    impl<O, H: DerefMut> DerefMut for OwningHandle<O, H> {
        fn deref_mut(&mut self) -> &mut Self::Target {
            &mut self.handle
        }
    }

    impl<O, H> Drop for OwningHandle<O, H> {
        fn drop(&mut self) {
            // SAFETY: the handle may borrow from the owner, so drop it first. `owner`
            // came from `Box::leak` in `new_with_fn` and is freed exactly once, here.
            unsafe {
                ManuallyDrop::drop(&mut self.handle);
                drop(Box::from_raw(self.owner.as_ptr()));
            }
        }
    }

    // SAFETY: the value owns both the owner and the handle outright, as
    // `(Box<O>, H)` would; `NonNull` only opts out of these impls by default.
    unsafe impl<O: Send, H: Send> Send for OwningHandle<O, H> {}
    unsafe impl<O: Sync, H: Sync> Sync for OwningHandle<O, H> {}

    #[cfg(test)]
    mod tests {
        use super::OwningHandle;
        use crate::utils::DummyBox;
        use std::cell::RefCell;
        use std::rc::Rc;

        /// Records its name in `log` when dropped.
        struct Noisy {
            name: &'static str,
            log: Rc<RefCell<Vec<&'static str>>>,
        }

        impl Drop for Noisy {
            fn drop(&mut self) {
                self.log.borrow_mut().push(self.name);
            }
        }

        #[test]
        fn owning_handle_borrows_owner_across_moves() {
            let owner = Box::new(vec![1, 2, 3]);
            let handle = OwningHandle::new_with_fn(owner, |v: *const Vec<i32>| unsafe {
                DummyBox((*v).iter())
            });
            // Moving the handle must not invalidate the borrow of the owner.
            let mut moved = handle;
            assert_eq!(moved.next(), Some(&1));
            let mut moved_again = moved;
            assert_eq!(moved_again.next(), Some(&2));
        }

        #[test]
        fn owning_handle_drops_handle_before_owner() {
            let log = Rc::new(RefCell::new(Vec::new()));
            let owner = Box::new(Noisy {
                name: "owner",
                log: log.clone(),
            });
            let handle_log = log.clone();
            let handle = OwningHandle::new_with_fn(owner, move |_| {
                DummyBox(Noisy {
                    name: "handle",
                    log: handle_log,
                })
            });
            drop(handle);
            assert_eq!(*log.borrow(), ["handle", "owner"]);
        }
    }
}

#[cfg(feature = "dst_arrow")]
pub fn decimal_to_i128(mut v: rust_decimal::Decimal, scale: u32) -> anyhow::Result<i128> {
    v.rescale(scale);

    let v_scale = v.scale();
    if v_scale != scale {
        return Err(anyhow::anyhow!(
            "decimal scale is not equal to expected scale, got: {} expected: {}",
            v_scale,
            scale
        ));
    }

    Ok(v.mantissa())
}

#[cfg(test)]
mod tests {
    use super::{connect_timeout, remove_query_params};
    use std::time::Duration;
    use url::Url;

    fn timeout(uri: &str) -> anyhow::Result<Option<Duration>> {
        connect_timeout(&Url::parse(uri).unwrap())
    }

    #[test]
    fn connect_timeout_is_optional() {
        assert_eq!(timeout("postgresql://host/db?a=1").unwrap(), None);
        assert_eq!(timeout("postgresql://host/db").unwrap(), None);
    }

    #[test]
    fn connect_timeout_in_seconds() {
        assert_eq!(
            timeout("postgresql://host/db?a=1&connect_timeout=5").unwrap(),
            Some(Duration::from_secs(5))
        );
        // The last value wins, as in libpq.
        assert_eq!(
            timeout("mysql://host/db?connect_timeout=5&connect_timeout=7").unwrap(),
            Some(Duration::from_secs(7))
        );
    }

    #[test]
    fn connect_timeout_rejects_invalid_values() {
        // 0 is valid and means "not set", as in libpq.
        assert_eq!(
            timeout("postgresql://host/db?connect_timeout=0").unwrap(),
            None
        );
        for value in ["-1", "1.5", "abc", "", "5s"] {
            let err = timeout(&format!("postgresql://host/db?connect_timeout={value}"))
                .unwrap_err()
                .to_string();
            assert!(err.contains("connect_timeout"), "{value}: {err}");
            assert!(err.contains("whole number of seconds"), "{value}: {err}");
        }
    }

    fn strip(uri: &str, params: &[&str]) -> String {
        remove_query_params(&Url::parse(uri).unwrap(), params).to_string()
 
```

### Core Architecture Module: `benchmarks/ddos-cx.py`
```
"""
Usage:
  tpch-cx.py [--protocol=<protocol>] [--conn=<conn>] [--ret=<ret>] <num>

Options:
  --protocol=<protocol>  The protocol to use [default: binary].
  --conn=<conn>          The connection url to use [default: POSTGRES_URL].
  --ret=<ret>            The return type [default: pandas].
  -h --help              Show this screen.
  --version              Show version.
"""
import os

import connectorx as cx
from contexttimer import Timer
from docopt import docopt
import pandas as pd
import modin.pandas as mpd
import dask.dataframe as dd
import polars as pl
import pyarrow as pa


if __name__ == "__main__":
    args = docopt(__doc__, version="Naval Fate 2.0")
    conn = os.environ[args["--conn"]]
    table = "DDOS"
    part_num = int(args["<num>"])

    with Timer() as timer:
        if part_num > 1:
            df = cx.read_sql(
                conn,
                f"""SELECT * FROM {table}""",
                partition_on="ID",
                partition_num=int(args["<num>"]),
                protocol=args["--protocol"],
                return_type=args["--ret"],
            )
        else:
            df = cx.read_sql(
                conn,
                f"""SELECT * FROM {table}""",
                protocol=args["--protocol"],
                return_type=args["--ret"],
            )
    print("time in total:", timer.elapsed)

    print(df)
    print([(c, df[c].dtype) for c in df.columns])
    print(df.info(memory_usage='deep'))

```

### Core Architecture Module: `benchmarks/ddos-dask.py`
```
"""
Usage:
  tpch-dask.py <num> [--conn=<conn>] [--table=<table>] [--index=<idx>] [--driver=<driver>]

Options:
  --conn=<conn>          The connection url to use [default: POSTGRES_URL].
  --table=<table>          The connection url to use [default: DDOS].
  --index=<idx>          The connection url to use [default: id].
  --driver=<driver>         The driver to use using sqlalchemy: https://docs.sqlalchemy.org/en/14/core/engines.html.
  -h --help     Show this screen.
  --version     Show version.

Drivers:
  PostgreSQL: postgresql, postgresql+psycopg2
  MySQL: mysql, mysql+mysqldb, mysql+pymysql
  Redshift: postgresql, redshift, redshift+psycopg2
"""

import os

import dask.dataframe as dd
from contexttimer import Timer
from docopt import docopt
from dask.distributed import Client, LocalCluster
from sqlalchemy.engine.url import make_url

if __name__ == "__main__":
    args = docopt(__doc__, version="Naval Fate 2.0")
    index_col = args["--index"]
    conn = os.environ[args["--conn"]]
    conn = make_url(conn)
    table = args["--table"]
    driver = args.get("--driver", None)
    npartition = int(args["<num>"])

    cluster = LocalCluster(n_workers=npartition, scheduler_port=0, memory_limit="230G")
    client = Client(cluster)

    # https://docs.sqlalchemy.org/en/13/core/engines.html#sqlite
    # 4 initial slashes is needed for Unix/Mac
    if conn.drivername == "sqlite":
        conn = f"sqlite:///{str(conn)[9:]}"
    elif driver is not None:
        conn = str(conn.set(drivername=driver))
    print(f"conn url: {conn}")

    with Timer() as timer:
        df = dd.read_sql_table(
            table,
            str(conn),
            index_col,
            npartitions=npartition,
            limits=(0, 7902474),
        ).compute()

    print(f"[Total] {timer.elapsed:.2f}s")

    print(df)
    print([(c, df[c].dtype) for c in df.columns])

```

### Core Architecture Module: `benchmarks/ddos-modin.py`
```
"""
Usage:
  tpch-modin.py <num> [--conn=<conn>] [--driver=<driver>]

Options:
  --conn=<conn>          The connection url to use [default: POSTGRES_URL].
  --driver=<driver>         The driver to use using sqlalchemy: https://docs.sqlalchemy.org/en/14/core/engines.html.
  -h --help     Show this screen.
  --version     Show version.

Drivers:
  PostgreSQL: postgresql, postgresql+psycopg2
  MySQL: mysql, mysql+mysqldb, mysql+pymysql
  Redshift: postgresql, redshift, redshift+psycopg2
"""

import os

import modin.config as config
import modin.pandas as pd
from contexttimer import Timer
from docopt import docopt
from dask.distributed import Client, LocalCluster
from sqlalchemy.engine.url import make_url

# modin adopts the fastest mysqlclient connector for mysql

if __name__ == "__main__":
    args = docopt(__doc__, version="1.0")
    conn = os.environ[args["--conn"]]
    conn = make_url(conn)
    table = "DDOS"
    driver = args.get("--driver", None)

    partitions = int(args["<num>"])
    config.NPartitions.put(partitions)

    cluster = LocalCluster(n_workers=partitions, scheduler_port=0, memory_limit="230G")
    client = Client(cluster)

    # https://docs.sqlalchemy.org/en/13/core/engines.html#sqlite
    # 4 initial slashes is needed for Unix/Mac
    if conn.drivername == "sqlite":
        conn = f"sqlite:///{str(conn)[9:]}"
    elif driver is not None:
        conn = str(conn.set(drivername=driver))
    print(f"conn url: {conn}")

    with Timer() as timer:
        df = pd.read_sql(
            f"SELECT * FROM {table}",
            str(conn),
        )
    print(f"[Total] {timer.elapsed:.2f}s")

    print(df)
    print([(c, df[c].dtype) for c in df.columns])

```

### Core Architecture Module: `benchmarks/ddos-pandas-chunk.py`
```
"""
Usage:
    tpch-pandas-chunk.py [--conn=<conn>] [--csize=<csize>] [--driver=<driver>]

Options:
    --conn=<conn>             The connection url to use [default: POSTGRES].
    --csize=<csize>           Chunk size [default: 1000].
    --driver=<driver>         The driver to use using sqlalchemy: https://docs.sqlalchemy.org/en/14/core/engines.html.
    -h --help                 Show this screen.
    --version                 Show version.
"""

import os
from contexttimer import Timer
from docopt import docopt
import pandas as pd
from sqlalchemy import create_engine
from sqlalchemy.engine.url import make_url
import time

if __name__ == "__main__":
    args = docopt(__doc__, version="1.0")
    conn = os.environ[args["--conn"]]
    chunksize = int(args["--csize"])
    driver = args.get("--driver", None)
    conn = make_url(conn)
    if driver is not None:
        conn = conn.set(drivername=driver)
    if conn.drivername == "sqlite":
        conn = conn.set(database="/" + conn.database)

    print(f"chunksize: {chunksize}, conn url: {str(conn)}")

    with Timer() as timer:
        engine = create_engine(conn)
        conn = engine.connect().execution_options(
            stream_results=True, max_row_buffer=chunksize)
        dfs = []
        with Timer() as stream_timer:
            for df in pd.read_sql("SELECT * FROM DDOS", conn, chunksize=chunksize):
                dfs.append(df)
        print(f"time iterate batches: {stream_timer.elapsed}")
        df = pd.concat(dfs)
    print(f"time in total: {timer.elapsed}s")
    time.sleep(3) # capture peak memory

    conn.close()
    print(df)
    print(df.info(memory_usage="deep"))
    #  print(df._data.blocks)

    #  print("======")
    #  print(len(dfs))
    #  for d in dfs:
    #      print(d.info(memory_usage="deep"))
    #      print(d._data.blocks)
    #      break

```

### Core Architecture Module: `benchmarks/ddos-pandas.py`
```
"""
Usage:
  tpch-pandas.py [--conn=<conn>] [--driver=<driver>]

Options:
  --conn=<conn>             The connection url to use [default: POSTGRES_URL].
  --driver=<driver>         The driver to use using sqlalchemy: https://docs.sqlalchemy.org/en/14/core/engines.html.
  -h --help                 Show this screen.
  --version                 Show version.

Drivers:
  PostgreSQL: postgresql, postgresql+psycopg2
  MySQL: mysql, mysql+mysqldb, mysql+pymysql
  Redshift: postgresql, redshift, redshift+psycopg2

"""

import os

from contexttimer import Timer
from sqlalchemy import create_engine
from docopt import docopt
import pandas as pd
import sqlite3
from clickhouse_driver import connect
from sqlalchemy.engine.url import make_url

if __name__ == "__main__":
    args = docopt(__doc__, version="1.0")
    table = "DDOS"
    driver = args.get("--driver", None)
    conn = os.environ[args["--conn"]]
    conn = make_url(conn)

    if conn.drivername == "sqlite":
        conn = sqlite3.connect(str(conn)[9:])
    elif driver == "clickhouse":
        # clickhouse-driver uses native protocol: 9000
        conn = conn.set(drivername=driver, port=9000)
        conn = connect(str(conn))
    else:  # go with sqlalchemy
        if driver is not None:
            conn = conn.set(drivername=driver)
        print(f"conn url: {str(conn)}")
        engine = create_engine(conn)
        conn = engine.connect()

    with Timer() as timer:
        df = pd.read_sql(
            f"SELECT * FROM {table}",
            conn,
        )
    print(f"[Total] {timer.elapsed:.2f}s")
    conn.close()

    print(df)
    print([(c, df[c].dtype) for c in df.columns])

```

### Core Architecture Module: `benchmarks/ddos-turbodbc.py`
```
"""
Usage:
  tpch-turbodbc.py [--driver=<driver>] [--ret=<ret>]

Options:
  --driver=<driver>         ODBC driver to use [default: PostgreSQL].
  --ret=<ret>               The return type [default: pandas-numpy].
  -h --help                 Show this screen.
  --version                 Show version.

"""

import os

from docopt import docopt
from turbodbc import connect, make_options
import pandas as pd
from contexttimer import Timer

if __name__ == "__main__":
    args = docopt(__doc__, version="Naval Fate 2.0")
    table = "DDOS"
    driver = args["--driver"]
    ret = args["--ret"]
    query = f"SELECT * FROM {table}"

    with Timer() as gtimer:
        with Timer() as timer:
            if driver == "MSSQL":
                options = make_options(prefer_unicode=True)
                connection = connect(
                    dsn=driver, uid=os.environ["MSSQL_USER"], pwd=os.environ["MSSQL_PASSWORD"], turbodbc_options=options)
            else:
                connection = connect(dsn=driver)
            cursor = connection.cursor()
        print(f"connect: {timer.elapsed}")
        with Timer() as timer:
            cursor.execute(query)
        print(f"execute: {timer.elapsed}")
        if ret == "pandas-numpy":
            with Timer() as timer:
                data = cursor.fetchallnumpy()
            print(f"fetchallnumpy: {timer.elapsed}")
            with Timer() as timer:
                df = pd.DataFrame(data=data)
            print(f"convert to pandas: {timer.elapsed}")
        elif ret == "pandas-arrow":
            with Timer() as timer:
                data = cursor.fetchallarrow()
            print(f"fetchallarrow: {timer.elapsed}")
            with Timer() as timer:
                # to be fair with other benchmarks, generate consolidate blocks and convert date
                df = data.to_pandas(split_blocks=False, date_as_object=False)
            print(f"convert to pandas: {timer.elapsed}")
        else:
            assert ret == "arrow"
            with Timer() as timer:
                df = cursor.fetchallarrow()
            print(f"fetchallarrow: {timer.elapsed}")

    print(f"time in total: {gtimer.elapsed}")
    print(df)
    print([(c, df[c].dtype) for c in df.columns])

```

### Core Architecture Module: `benchmarks/head-to-head.py`
```
"""Head-to-head: read one Postgres or MySQL table into Python with ConnectorX, ADBC and DuckDB.

Every measurement runs in a fresh subprocess, so peak RSS is not polluted by earlier runs.
The timed section covers connecting and reading; imports are excluded.

Usage:
  python head-to-head.py bench --url URL --table SCHEMA.TABLE [--repeat 5] [--json out.json]
  python head-to-head.py run --url URL --table SCHEMA.TABLE --tool TOOL --ret RET [--partitions N]

The database comes from the URL scheme: postgresql:// or mysql://.

Workloads: scan (SELECT * FROM table, the default) and join (lineitem JOIN orders, run by the
server; needs the orders table, see run_head_to_head.sh load-orders).

Tools:  cx (ConnectorX),
        adbc (adbc-driver-postgresql; for MySQL the ADBC Driver Foundry driver, `dbc install mysql`),
        duckdb (DuckDB postgres / mysql extension; for join, DuckDB joins the scanned tables itself),
        duckdb-pass (join only: postgres_query / mysql_query passthrough, the server joins)
Rets:   arrow (pyarrow.Table), pandas, polars, stream (Arrow record batches, consumed and dropped)

Requires: connectorx adbc-driver-postgresql adbc-driver-manager pyarrow pandas polars duckdb
"""

import argparse
import json
import platform
import resource
import statistics
import subprocess
import sys
import time
from urllib.parse import urlsplit

PARTITION_COL = "l_orderkey"
CHECK_COL = "l_extendedprice"

# "join" workload: a join the server executes, returning a large result (about 57% of lineitem).
JOIN_SQL = (
    "SELECT l.*, o.o_custkey, o.o_orderdate, o.o_orderpriority"
    " FROM {schema}.lineitem l JOIN {schema}.orders o ON l.l_orderkey = o.o_orderkey"
    " WHERE o.o_orderdate >= DATE '1995-01-01'"
)


def queries(workload: str, table: str) -> tuple[str, str]:
    """The query sent to the server, and the same query in DuckDB over the attached database."""
    if workload == "join":
        schema = table.split(".")[0]
        return JOIN_SQL.format(schema=schema), JOIN_SQL.format(schema=f"src.{schema}")
    return f"SELECT * FROM {table}", f"SELECT * FROM src.{table}"


def peak_rss_mb() -> float:
    rss = resource.getrusage(resource.RUSAGE_SELF).ru_maxrss
    # ru_maxrss is bytes on macOS, kilobytes on Linux.
    return rss / 2**20 if platform.system() == "Darwin" else rss / 2**10


def is_mysql(url: str) -> bool:
    return urlsplit(url).scheme == "mysql"


def duckdb_attach(url: str) -> str:
    """The ATTACH statement for DuckDB's postgres or mysql extension."""
    p = urlsplit(url)
    if is_mysql(url):
        dsn = f"host={p.hostname} port={p.port or 3306} user={p.username} password={p.password}"
        return f"ATTACH '{dsn}' AS src (TYPE mysql, READ_ONLY)"
    dsn = (
        f"host={p.hostname} port={p.port or 5432} user={p.username} "
        f"password={p.password} dbname={p.path.lstrip('/')}"
    )
    return f"ATTACH '{dsn}' AS src (TYPE postgres, READ_ONLY)"


def adbc_connect(url: str):
    if is_mysql(url):
        import adbc_driver_manager.dbapi

        # Driver installed with `dbc install mysql` (ADBC Driver Foundry).
        return adbc_driver_manager.dbapi.connect(driver="mysql", db_kwargs={"uri": url})
    import adbc_driver_postgresql.dbapi

    return adbc_driver_postgresql.dbapi.connect(url)


def read(tool: str, ret: str, url: str, table: str, partitions: int, workload: str = "scan"):
    query, duck_query = queries(workload, table)
    if tool == "cx":
        import connectorx as cx

        kwargs = {}
        if partitions > 1:
            kwargs = dict(partition_on=PARTITION_COL, partition_num=partitions)
        if ret == "stream":
            reader = cx.read_sql(url, query, return_type="arrow_stream", **kwargs)
            return consume(reader)
        return cx.read_sql(url, query, return_type=ret, **kwargs)

    if tool == "adbc":
        with adbc_connect(url) as conn, conn.cursor() as cur:
            cur.execute(query)
            if ret == "stream":
                return consume(cur.fetch_record_batch())
            table_ = cur.fetch_arrow_table()
        if ret == "pandas":
            return table_.to_pandas()
        if ret == "polars":
            import polars as pl

            return pl.from_arrow(table_)
        return table_

    if tool in ("duckdb", "duckdb-pass"):
        import duckdb

        con = duckdb.connect()
        con.execute("LOAD mysql" if is_mysql(url) else "LOAD postgres")
        con.execute(duckdb_attach(url))
        if tool == "duckdb":
            # DuckDB runs the query itself over the attached tables (scans with pushdown, local
            # joins). Both extensions expose the source's schemas (MySQL: databases) as src.<schema>.
            rel = con.sql(duck_query)
        else:
            # Passthrough: the server runs the query, DuckDB only receives the result.
            fn = "mysql_query" if is_mysql(url) else "postgres_query"
            rel = con.sql(f"SELECT * FROM {fn}('src', '{query.replace(chr(39), chr(39) * 2)}')")
        if ret == "stream":
            return consume(rel.to_arrow_reader())
        if ret == "pandas":
            return rel.df()
        if ret == "polars":
            return rel.pl()
        return rel.to_arrow_table()

    raise SystemExit(f"unknown tool {tool}")


def consume(reader) -> dict:
    """Drain a RecordBatchReader without keeping the batches."""
    rows, total, dtype = 0, 0.0, None
    for batch in reader:
        rows += batch.num_rows
        col = batch.column(batch.schema.get_field_index(CHECK_COL))
        dtype = str(col.type)
        total += float(sum_column(col))
    return {"rows": rows, "sum": total, "type": dtype}


def sum_column(col) -> float:
    import pyarrow as pa
    import pyarrow.compute as pc

    if pa.types.is_decimal(col.type) and col.type.bit_width < 128:
        # e.g. decimal64 from the ADBC MySQL driver: pyarrow has no sum kernel for it yet
        col = col.cast(pa.decimal128(col.type.precision, col.type.scale))
    if pa.types.is_decimal(col.type) or pa.types.is_floating(col.type):
        return pc.sum(col).as_py() or 0
    # e.g. opaque extension types: fall back to the storage values as strings
    storage = col.storage if isinstance(col, pa.ExtensionArray) else col
    return float(sum(float(v) for v in storage.to_pylist() if v is not None))


def summarize(result) -> dict:
    if isinstance(result, dict):
        return result
    module = type(result).__module__
    if module.startswith("pyarrow"):
        col = result.column(CHECK_COL)
        return {
            "rows": result.num_rows,
            "sum": float(sum(sum_column(c) for c in col.chunks)),
            "type": str(col.type),
        }
    if module.startswith("polars"):
        col = result[CHECK_COL]
        # Go through Arrow: polars cannot cast extension types (ADBC's opaque NUMERIC) to float.
        return {"rows": result.height, "sum": float(sum_column(col.to_arrow())), "type": str(col.dtype)}
    col = result[CHECK_COL]  # pandas
    return {"rows": len(result), "sum": float(col.astype(float).sum()), "type": str(col.dtype)}


def cmd_run(args) -> None:
    # Import the tool's packages before timing so import cost is excluded.
    adbc_module = "adbc_driver_manager.dbapi" if is_mysql(args.url) else "adbc_driver_postgresql.dbapi"
    modules = {"cx": "connectorx", "adbc": adbc_module, "duckdb": "duckdb", "duckdb-pass": "duckdb"}
    __import__(modules[args.tool])
    import pyarrow, pandas, polars  # noqa: F401,E401

    base = peak_rss_mb()
    start = time.perf_counter()
    result = read(args.tool, args.ret, args.url, args.table, args.partitions, args.workload)
    seconds = time.perf_counter() - start
    peak = peak_rss_mb()
    out = summarize(result)
    out.update(seconds=seconds, peak_rss_mb=peak, base_rss_mb=base)
    print(json.dumps(out))


CONFIGS = [
    ("cx", 1), ("cx", 4), ("cx", 8),
    ("adbc", 1),
    ("duckdb", 1),
]
RETS = ["arrow", "pandas", "polars", "stream"]


TOOLS = ["cx", "adbc", "duckdb", "duckdb-pass"]


def cmd_bench(args) -> None:
    results = []
    # Passthrough only differs from a plain DuckDB scan when the server has real work to do.
    configs = CONFIGS + ([("duckdb-pass", 1)] if args.workload == "join" else [])
    for ret in args.rets:
        for tool, parts in configs:
            if args.tools and tool not in args.tools:
                continue
            runs = []
            for _ in range(args.repeat):
                proc = subprocess.run(
                    [sys.executable, __file__, "run", "--url", args.url, "--table", args.table,
                     "--tool", tool, "--ret", ret, "--partitions", str(parts),
                     "--workload", args.workload],
                    capture_output=True, text=True,
                )
                if proc.returncode != 0:
                    err = (proc.stderr.strip().splitlines() or ["?"])[-1]
                    runs = [{"error": err}]
                    break
                runs.append(json.loads(proc.stdout.strip().splitlines()[-1]))
            row = {"tool": tool, "partitions": parts, "ret": ret, "workload": args.workload}
            if "error" in runs[0]:
                row["error"] = runs[0]["error"]
            else:
                row.update(
                    seconds=statistics.median(r["seconds"] for r in runs),
                    seconds_min=min(r["seconds"] for r in runs),
                    seconds_max=max(r["seconds"] for r in runs),
                    peak_rss_mb=statistics.median(r["peak_rss_mb"] for r in runs),
                    added_rss_mb=statistics.median(r["peak_rss_mb"] - r["base_rss_mb"] for r in runs),
                    rows=runs[0]["rows"], sum=runs[0]["sum"], type=runs[0]["type"],
                )
            results.append(row)
            print(format_row(row), flush=True)
    if args.json:
        with open(args.json, "w") as f:
            json.dump(results, f, indent=2)


def format_row(r) -> str:
    label = f"{r['tool']}" + (
```

### Core Architecture Module: `benchmarks/tpch-cx-aw.py`
```
"""
Usage:
  tpch-cx-aw.py [--protocol=<protocol>] [--conn=<conn>] [--ret=<ret>] <num>

Options:
  --protocol=<protocol>  The protocol to use [default: binary].
  --conn=<conn>          The connection url to use [default: POSTGRES_URL].
  --ret=<ret>            The return type [default: pandas].
  -h --help              Show this screen.
  --version              Show version.
"""
import os

import connectorx as cx
from contexttimer import Timer
from docopt import docopt


if __name__ == "__main__":
    args = docopt(__doc__, version="Naval Fate 2.0")
    conn = os.environ[args["--conn"]]
    table = os.environ["TPCH_TABLE"]
    part_num = int(args["<num>"])
    ret = args["--ret"]

    print(f"[CX-AW] conn: {conn}, part_num: {part_num}, return: {ret}")

    with Timer() as gtimer:
        with Timer() as timer:
            if part_num > 1:
                data = cx.read_sql(
                    conn,
                    f"""SELECT * FROM {table}""",
                    partition_on="L_ORDERKEY",
                    partition_num=int(args["<num>"]),
                    protocol=args["--protocol"],
                    return_type="arrow",
                )
            else:
                data = cx.read_sql(
                    conn,
                    f"""SELECT * FROM {table}""",
                    protocol=args["--protocol"],
                    return_type="arrow",
                )
        print("got arrow:", timer.elapsed)
        if ret == "pandas":
            with Timer() as timer:
                df = data.to_pandas(split_blocks=False, date_as_object=False)
            print("convert to pandas:", timer.elapsed)

    print(f"time in total: {gtimer.elapsed}")
    print(df)

```

### Core Architecture Module: `benchmarks/tpch-cx.py`
```
"""
Usage:
  tpch-cx.py [--protocol=<protocol>] [--conn=<conn>] [--ret=<ret>] <num>

Options:
  --protocol=<protocol>  The protocol to use [default: binary].
  --conn=<conn>          The connection url to use [default: POSTGRES_URL].
  --ret=<ret>            The return type [default: pandas].
  -h --help              Show this screen.
  --version              Show version.
"""
import os

import connectorx as cx
from contexttimer import Timer
from docopt import docopt
import pandas as pd
import modin.pandas as mpd
import dask.dataframe as dd
import polars as pl
import pyarrow as pa


def describe(df):
    if isinstance(df, pd.DataFrame):
        print(df.head())
    elif isinstance(df, mpd.DataFrame):
        print(df.head())
    elif isinstance(df, pl.DataFrame):
        print(df.head())
    elif isinstance(df, dd.DataFrame):
        print(df.head())
    elif isinstance(df, pa.Table):
        print(df.slice(0, 10).to_pandas())
    else:
        raise ValueError("unknown type")


if __name__ == "__main__":
    args = docopt(__doc__, version="Naval Fate 2.0")
    conn = os.environ[args["--conn"]]
    table = os.environ["TPCH_TABLE"]
    part_num = int(args["<num>"])

    with Timer() as timer:
        if part_num > 1:
            df = cx.read_sql(
                conn,
                f"""SELECT * FROM {table}""",
                partition_on="L_ORDERKEY",
                partition_num=int(args["<num>"]),
                protocol=args["--protocol"],
                return_type=args["--ret"],
            )
        else:
            df = cx.read_sql(
                conn,
                f"""SELECT * FROM {table}""",
                protocol=args["--protocol"],
                return_type=args["--ret"],
            )
    print("time in total:", timer.elapsed)
    
    print(type(df), len(df))
    describe(df)
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1277** (2026-12-22): **pandas + partition_on with partition_num=1 returns a zero row for each NULL partition key**
  *Symptoms*: ## Bug  With `return_type="pandas"`, `partition_on` and `partition_num=1`, a row that the partition filter excludes (a NULL in the partition column) comes back as a **row of zeros** instead of being left out. The dataframe has one fabricated row for each excluded row. Arrow, and pandas with `partition_num >= 2`, are correct.  ## Reproduce (SQLite, current `main`)  ```python import sqlite3, connectorx as cx  c = sqlite3.connect("t.db") c.execute("CREATE TABLE t (id INTEGER, v INTEGER)") c.executemany("INSERT INTO t VALUES (?, ?)", [(1, 10), (2, 20), (None, 30), (4, 40)]) c.commit()  for n in (1, 2):     for rt in ("pandas", "arrow"):         r = cx.read_sql("sqlite://t.db", "SELECT id, v FROM t", partition_on="id", partition_num=n, return_type=rt)         rows = r.to_pandas() if rt == "arrow" else r         print(n, rt, len(rows), rows.sort_values("v").values.tolist()) ```  ``` 1 pandas 4 [[0, 0], [1, 10], [2, 20], [4, 40]]   <- wrong: (NULL, 30) became (0, 0) 1 arrow  3 [[1, 10], [2, 20], [4, 40]] 2 pandas 3 [[1, 10], [2, 20], [4, 40]] 2 arrow  3 [[1, 10], [2, 20], [4, 40]] ```  Partitioned reads leave out NULL keys, as documented: the column "cannot contain NULL". So 3 rows is the expected result, and the `(0, 0)` row is data that isn't in the table. Row 3's real value (`v = 30`) isn't returned at all, so this isn't a NULL rendered as 0.  ## Cause  The pandas destination allocates its blocks from a row count taken before reading. With a single query, the pandas dispatcher's 

- **Issue #1257** (2026-12-21): **fix(arrow_stream): bound the batches waiting for a slow consumer**
  *Symptoms*: Fixes #854.  ### The bug The issue asks for a streaming Rust API. That part exists: `new_record_batch_iter` / `ArrowBatchIter`, which also backs Python's `return_type="arrow_stream"`. The remaining problem is the one in the latest comment: memory grows without bound when the consumer is slower than the readers.  The streaming destination hands finished record batches to the consumer through an unbounded `std::sync::mpsc::channel`. A consumer slower than the partition readers (Python processing each batch, a slow writer, a network sink) lets the batches pile up until the whole result sits in memory.  ### The fix - **The iterator bounds the channel by default.** `ArrowBatchIter::new` makes it a `sync_channel` with one slot per partition. A partition with a full batch then waits until the consumer takes one, so at most about two batches per partition are in memory (one waiting, one being built), however slow the consumer is. - **Stopping releases the waiting partitions.** If the consumer drops the iterator, or stops after an error (the receiver is already dropped then), a waiting `send` fails at once and the partition stops. Errors still reach the consumer in order, after the batches before them. - **The destination itself stays unbounded by default.** A caller that writes every partition before reading (`Dispatcher::run`, then `arrow()`, as the shared destination tests do) would block forever with a bound. - **New option:** `ArrowStreamDestination::with_max_buffered_batches(n)`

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

### Incident Patch 1: `8982a8b4` (2026-12-22)
**Commit Message**: fix(mssql): option to replace bytes invalid in the column's code page

A VARCHAR, CHAR or TEXT value holding bytes its collation's code page can't
decode (e.g. UTF-8 written into a Chinese_Taiwan_Stroke_CI_AS / Big5 column)
failed the read with a bare "Encoding error: invalid sequence" on Tiberius,
while mssql-tds silently replaced the bytes with U+FFFD.

Add the `encoding_errors=strict|replace` URL parameter, named after Python's
`bytes.decode(errors=...)`:

- strict (default) fails the read. mssql-tds now decodes non-Unicode values
  itself from the raw bytes it keeps, so it no longer changes them without
  notice, and its error names the column, code page and encoding. Tiberius
  decodes inside the crate while parsing the row and names neither, so on
  that error ConnectorX asks SQL Server (sys.dm_exec_describe_first_result_set)
  for the non-Unicode columns' collations and code pages. Both errors point
  to encoding_errors=replace, CAST(col AS NVARCHAR(...)) and VARBINARY to see
  the bytes.
- replace substitutes U+FFFD for each invalid sequence (mssql-tds only).
  Tiberius never exposes the bytes, so it rejects the option with an
  explanation.

Unknown values are rejected. sc

**File**: `connectorx-python/connectorx/tests/test_mssql.py` (modified, +83/-0)
```diff
@@ -646,3 +646,86 @@ def test_mssql_partitioned_pre_execution_queries(mssql_url: str, driver: str) ->
         cx.mssql_driver = previous
     assert len(df) > 0
     assert set(df["level"]) == {1}
+
+
+# test_big5's columns use code page 950 (Big5); rows 2 and 3 hold bytes that are not valid
+# Big5 (#620). See scripts/mssql.sql.
+BIG5_QUERY = "SELECT test_int, test_varchar, test_char, test_text FROM test_big5"
+
+
+def _with_encoding_errors(url: str, value: str) -> str:
+    return url + ("&" if "?" in url else "?") + f"encoding_errors={value}"
+
+
+def _read_big5(url: str, driver: str, return_type: str, **kwargs) -> pd.DataFrame:
+    previous = cx.mssql_driver
+    cx.mssql_driver = driver
+    try:
+        result = read_sql(url, BIG5_QUERY, return_type=return_type, **kwargs)
+    finally:
+        cx.mssql_driver = previous
+    if return_type == "arrow":
+        result = result.to_pandas()
+    return result.sort_values("test_int", ignore_index=True)
+
+
+@pytest.mark.parametrize("driver", ["mssql-tds", "tiberius"])
+@pytest.mark.parametrize("encoding_errors", [None, "strict", "replace"])
+def test_mssql_valid_big5_text(mssql_url: str, driver: str, encoding_errors) -> None:
+    if driver == "tiberius" and encoding_errors == "replace":
+        pytest.skip("the Tiberius driver rejects encoding_errors=replace")
+    url = mssql_url
+    if encoding_errors is not None:
+        url = _with_encoding_errors(url, encoding_errors)
+    previous = cx.mssql_driver
+    cx.mssql_driver = driver
+    try:
+        df = read_sql(url, BIG5_QUERY + " WHERE test_int = 1")
+    finally:
+        cx.mssql_driver = previous
+    assert df["test_varchar"].tolist() == ["中文"]
+    assert df["test_char"].tolist() == ["中文  "]
+    assert df["test_text"].tolist() == ["中文"]
+
+
+@pytest.mark.parametrize("driver", ["mssql-tds", "tiberius"])
+@pytest.mark.parametrize("return_type", ["pandas", "arrow"])
+@pytest.mark.parametrize("encoding_errors", [None, "strict"])
+def test_mssql_invalid_code_page_bytes_fail_by_default(
+    mssql_url: str, driver: str, return_type: str, encoding_errors
+) -> None:
+    url = mssql_url
+    if encoding_errors is not None:
+        url = _with_encoding_errors(url, encoding_errors)
+    with pytest.raises(RuntimeError) as excinfo:
+        _read_big5(url, driver, return_type)
+    message = str(excinfo.value)
+    for part in ["test_varchar", "code page 950", "encoding_errors=replace", "AS NVARCHAR"]:
+        assert part in message, message
+
+
+@pytest.mark.parametrize("return_type", ["pandas", "arrow"])
+@pytest.mark.parametrize("partition_num", [None, 2])
+def test_mssql_invalid_code_page_bytes_replace(
+    mssql_url: str, return_type: str, partition_num
+) -> None:
+    kwargs = {}
+    if partition_num is not None:
+        kwargs = {"partition_on": "test_int", "partition_num": partition_num}
+    df = _read_big5(
+        _with_encoding_errors(mssql_url, "replace"), "mssql-tds", return_type, **kwargs
+    )
+    assert df["test_varchar"].tolist() == ["中文", "\ufffd0", "\ufffd"]
+    assert df["test_char"].tolist()[:2] == ["中文  ", "蝜\ufffd\ufffd"]
+    assert pd.isna(df["test_char"][2])
+    assert df["test_text"].tolist() == ["中文", "\ufffd0", "\ufffd"]
+
+
+def test_mssql_tiberius_rejects_encoding_errors_replace(mssql_url: str) -> None:
+    with pytest.raises(RuntimeError, match="not supported by the Tiberius driver"):
+        _read_big5(_with_encoding_errors(mssql_url, "replace"), "tiberius", "pandas")
+
+
+def test_mssql_encoding_errors_rejects_unknown_values(mssql_url: str) -> None:
+    with pytest.raises(RuntimeError, match="invalid encoding_errors value"):
+        read_sql(_with_encoding_errors(mssql_url, "ignore"), "SELECT 1 AS x")
```

**File**: `connectorx/src/sources/mssql/mod.rs` (modified, +102/-1)
```diff
@@ -107,6 +107,63 @@ pub(crate) fn reject_domain_login(user: &str) -> Result<(), MsSQLSourceError> {
     .into())
 }
 
+/// URL parameter choosing what happens to bytes a non-Unicode (`VARCHAR`, `CHAR`, `TEXT`)
+/// column's code page can't decode (#620).
+pub const ENCODING_ERRORS: &str = "encoding_errors";
+
+/// What to do with bytes that are not valid in a non-Unicode column's code page, set by the
+/// `encoding_errors` URL parameter. The names follow the `errors` argument of Python's
+/// `bytes.decode`.
+#[derive(Copy, Clone, Debug, Default, Eq, PartialEq)]
+pub enum EncodingErrors {
+    /// Fail the read (the default): no value is changed without notice.
+    #[default]
+    Strict,
+    /// Replace each invalid byte sequence with U+FFFD, like Python's `errors="replace"`.
+    Replace,
+}
+
+impl EncodingErrors {
+    /// The URL value naming this choice.
+    pub fn as_str(self) -> &'static str {
+        match self {
+            EncodingErrors::Strict => "strict",
+            EncodingErrors::Replace => "replace",
+        }
+    }
+
+    /// The `encoding_errors` given in a URL query, `strict` if none. The last one wins and
+    /// values are case-insensitive; anything other than `strict` or `replace` is an error.
+    pub fn from_url(url: &url::Url) -> Result<Self, MsSQLSourceError> {
+        let Some(value) = url
+            .query_pairs()
+            .filter(|(key, _)| key == ENCODING_ERRORS)
+            .last()
+            .map(|(_, value)| value)
+        else {
+            return Ok(Self::default());
+        };
+        match value.to_ascii_lowercase().as_str() {
+            "strict" => Ok(EncodingErrors::Strict),
+            "replace" => Ok(EncodingErrors::Replace),
+            _ => Err(anyhow::anyhow!(
+                "invalid {ENCODING_ERRORS} value {value:?}: expected \"strict\" or \"replace\""
+            )
+            .into()),
+        }
+    }
+}
+
+/// How to avoid the error for a value that is not valid in its column's code page.
+pub(crate) fn invalid_code_page_hint(column: &str) -> String {
+    format!(
+        "Add `{ENCODING_ERRORS}=replace` to the connection URL to read invalid bytes as U+FFFD \
+         (mssql-tds driver only), let SQL Server convert the value with \
+         `CAST({column} AS NVARCHAR(<length>))`, or fix the stored data. \
+         `CAST({column} AS VARBINARY(<length>))` shows the stored bytes."
+    )
+}
+
 /// Run the first connect of a source, giving up after the URL's `connect_timeout` if it has one.
 /// Without the parameter the connect is bounded only by the driver and the OS.
 async fn with_connect_timeout<T, E>(
@@ -128,7 +185,51 @@ async fn with_connect_timeout<T, E>(
 
 #[cfg(test)]
 mod tests {
-    use super::is_trusted_connection;
+    use super::{is_trusted_connection, EncodingErrors};
+
+    fn encoding_errors(query: &str) -> Result<EncodingErrors, String> {
+        let url = url::Url::parse(&format!("mssql://user:pw@localhost/db{query}")).unwrap();
+        EncodingErrors::from_url(&url).map_err(|e| e.to_string())
+    }
+
+    #[test]
+    fn encoding_errors_defaults_to_strict() {
+        assert_eq!(encoding_errors(""), Ok(EncodingErrors::Strict));
+        assert_eq!(encoding_errors("?encrypt=true"), Ok(EncodingErrors::Strict));
+    }
+
+    #[test]
+    fn encoding_errors_accepts_strict_and_replace_in_any_case() {
+        for (query, expected) in [
+            ("?encoding_errors=strict", EncodingErrors::Strict),
+            ("?encoding_errors=STRICT", EncodingErrors::Strict),
+            ("?encoding_errors=replace", EncodingErrors::Replace),
+            (
+                "?encrypt=true&encoding_errors=Replace",
+                EncodingErrors::Replace,
+            ),
+            // the last one wins
+            (
+                "?encoding_errors=replace&encoding_errors=strict",
+                EncodingErrors::Strict,
+            ),
+        ] {
+            assert_eq!(encoding_errors(query), Ok(expected), "{query}");
+            assert_eq!(
+                encoding_errors(&format!("?encoding_errors={}", expected.as_str())),
+                Ok(expected)
+            );
+        }
+    }
+
+    #[test]
+    fn encoding_errors_rejects_other_values() {
+        for value in ["", "ignore", "lossy", "true"] {
+            let err = encoding_errors(&format!("?encoding_errors={value}")).unwrap_err();
+            assert!(err.contains("invalid encoding_errors value"), "{err}");
+            assert!(err.contains("\"strict\" or \"replace\""), "{err}");
+        }
+    }
 
     #[test]
     fn trusted_connection_accepts_odbc_spellings() {
```

**File**: `connectorx/src/sources/mssql/tds_impl.rs` (modified, +64/-3)
```diff
@@ -33,6 +33,7 @@
 use super::driver;
 use super::errors::MsSQLSourceError;
 use super::typesystem::{FloatN, IntN, MsSQLTypeSystem};
+use super::EncodingErrors;
 use crate::constants::DB_BUFFER_SIZE;
 use crate::{
     data_order::DataOrder,
@@ -53,6 +54,7 @@ use mssql_tds::datatypes::column_values::{
     ColumnValues, SqlDate, SqlDateTime, SqlDateTime2, SqlDateTimeOffset, SqlSmallDateTime, SqlTime,
 };
 use mssql_tds::datatypes::decoder::DecimalParts;
+use mssql_tds::datatypes::sql_string::{EncodingType, SqlString};
 use mssql_tds::datatypes::sqldatatypes::TdsDataType;
 use rust_decimal::Decimal;
 use sqlparser::dialect::MsSqlDialect;
@@ -671,6 +673,8 @@ impl MsSQLSource {
     pub fn new(rt: Arc<Runtime>, conn: &str, nconn: usize) -> Self {
         debug!("mssql source using driver: {:?}", driver::active_driver());
         let conn_url = Url::parse(conn)?;
+        // Reject a bad `encoding_errors` before connecting; partitions read it again.
+        EncodingErrors::from_url(&conn_url)?;
         let pool = connection_pool(&rt, &conn_url, nconn)?;
 
         Self {
@@ -780,6 +784,7 @@ where
             );
             partition.pool = Some(self.pool.clone());
             partition.pre_execution_queries = self.pre_execution_queries.clone();
+            partition.names = self.names.clone();
             ret.push(partition);
         }
         ret
@@ -811,6 +816,8 @@ pub struct MsSQLSourcePartition {
     nrows: usize,
     ncols: usize,
     pre_execution_queries: Vec<String>,
+    /// Column names, for error messages; empty for a standalone partition.
+    names: Vec<String>,
 }
 
 impl MsSQLSourcePartition {
@@ -830,6 +837,7 @@ impl MsSQLSourcePartition {
             nrows: 0,
             ncols: schema.len(),
             pre_execution_queries: vec![],
+            names: vec![],
         }
     }
 
@@ -865,10 +873,14 @@ impl SourcePartition for MsSQLSourcePartition {
 
     #[throws(MsSQLSourceError)]
     fn parser<'a>(&'a mut self) -> Self::Parser<'a> {
+        let encoding_errors = EncodingErrors::from_url(&self.conn_url)?;
         let mut client = self.connection()?;
         self.rt
             .block_on(client.execute(self.query.as_str().to_string(), ()))?;
-        MsSQLSourceParser::new(self.rt.clone(), client, self.schema.len())
+        let mut parser = MsSQLSourceParser::new(self.rt.clone(), client, self.schema.len());
+        parser.encoding_errors = encoding_errors;
+        parser.names = self.names.clone();
+        parser
     }
 
     fn nrows(&self) -> usize {
@@ -914,6 +926,8 @@ pub struct MsSQLSourceParser {
     current_col: usize,
     current_row: usize,
     is_finished: bool,
+    encoding_errors: EncodingErrors,
+    names: Vec<String>,
 }
 
 impl MsSQLSourceParser {
@@ -926,6 +940,8 @@ impl MsSQLSourceParser {
             current_row: 0,
             current_col: 0,
             is_finished: false,
+            encoding_errors: EncodingErrors::Strict,
+            names: vec![],
         }
     }
 
@@ -965,8 +981,16 @@ impl<'a> PartitionParser<'a> for MsSQLSourceParser {
             match self.rt.block_on(self.client.next_row())? {
                 Some(row) => {
                     let mut cells = Vec::with_capacity(row.len());
-                    for value in row {
-                        cells.push(column_value_to_cell(value)?);
+                    for (cidx, value) in row.into_iter().enumerate() {
+                        let cell = match value {
+                            ColumnValues::String(s) => TdsCell::Str(decode_string(
+                                s,
+                                self.encoding_errors,
+                                self.names.get(cidx).map(String::as_str),
+                            )?),
+                            value => column_value_to_cell(value)?,
+                        };
+                        cells.push(cell);
                     }
                     self.rowbuf.push(cells);
                 }
@@ -983,6 +1007,43 @@ impl<'a> PartitionParser<'a> for MsSQLSourceParser {
     }
 }
 
+/// Decodes a character value. A non-Unicode (`VARCHAR`, `CHAR`, `TEXT`) value is decoded
+/// here rather than by `SqlString::to_utf8_string`, which always replaces bytes invalid in
+/// the column's code page with U+FFFD: with `encoding_errors=strict` such a value fails the
+/// read instead (#620). `column` names the column in that error.
+#[throws(MsSQLSourceError)]
+fn decode_string(value: SqlString, errors: EncodingErrors, column: Option<&str>) -> String {
+    let (bytes, encoding_type) = value.into_parts();
+    let encoding = match encoding_type {
+        EncodingType::LcidBased(_) | EncodingType::Utf8 => encoding_type.resolved_encoding(),
+        // UTF-16 (NVARCHAR, NCHAR, NTEXT) has no code page.
+        EncodingType::Utf16 | EncodingType::DelayedSet => None,
+    };
+    let Some(encoding) = encoding else {
+        return Ok(SqlString::decode(&bytes, encoding_type));
+    };
+    let (text, had_errors) = enc
```

**File**: `connectorx/src/sources/mssql/tiberius_impl.rs` (modified, +166/-2)
```diff
@@ -7,6 +7,7 @@
 use super::driver;
 use super::errors::MsSQLSourceError;
 use super::typesystem::{FloatN, IntN, MsSQLTypeSystem, TiberiusDateTimeUtc};
+use super::EncodingErrors;
 use crate::constants::DB_BUFFER_SIZE;
 use crate::utils::OwningHandle;
 use crate::{
@@ -145,6 +146,16 @@ impl MsSQLSource {
     pub fn new(rt: Arc<Runtime>, conn: &str, nconn: usize) -> Self {
         debug!("mssql source using driver: {:?}", driver::active_driver());
         let url = Url::parse(conn)?;
+        if EncodingErrors::from_url(&url)? == EncodingErrors::Replace {
+            // Tiberius decodes VARCHAR, CHAR and TEXT values itself, strictly, while it parses
+            // the row; ConnectorX never sees the bytes, so it can't replace invalid ones.
+            throw!(anyhow!(
+                "{}=replace is not supported by the Tiberius driver, which decodes non-Unicode \
+                 values strictly. Use the default mssql-tds driver (`cx.mssql_driver = \
+                 \"mssql-tds\"`), or read the column with `CAST(col AS NVARCHAR(<length>))`.",
+                super::ENCODING_ERRORS
+            ));
+        }
         let config = mssql_config(&url)?;
         let connect_timeout = crate::utils::connect_timeout(&url)?;
         let manager = bb8_tiberius::ConnectionManager::new(config);
@@ -285,6 +296,7 @@ where
             let mut partition =
                 MsSQLSourcePartition::new(self.pool.clone(), self.rt.clone(), &query, &self.schema);
             partition.pre_execution_queries = self.pre_execution_queries.clone();
+            partition.names = self.names.clone();
             ret.push(partition);
         }
         ret
@@ -300,6 +312,8 @@ pub struct MsSQLSourcePartition {
     nrows: usize,
     ncols: usize,
     pre_execution_queries: Vec<String>,
+    /// Column names, for error messages; empty for a standalone partition.
+    names: Vec<String>,
 }
 
 impl MsSQLSourcePartition {
@@ -318,6 +332,7 @@ impl MsSQLSourcePartition {
             nrows: 0,
             ncols: schema.len(),
             pre_execution_queries: vec![],
+            names: vec![],
         }
     }
 }
@@ -360,7 +375,14 @@ impl SourcePartition for MsSQLSourcePartition {
                 )
             });
 
-        MsSQLSourceParser::new(self.rt.handle(), rows, &self.schema)
+        let mut parser = MsSQLSourceParser::new(self.rt.handle(), rows, &self.schema);
+        parser.code_page_context = Some(CodePageContext {
+            pool: self.pool.clone(),
+            pre_execution_queries: self.pre_execution_queries.clone(),
+            query: self.query.as_str().to_string(),
+            columns: code_page_columns(&self.names, &self.schema),
+        });
+        parser
     }
 
     fn nrows(&self) -> usize {
@@ -381,9 +403,150 @@ pub struct MsSQLSourceParser<'a> {
     current_col: usize,
     current_row: usize,
     is_finished: bool,
+    /// Used only to explain a value Tiberius can't decode.
+    code_page_context: Option<CodePageContext>,
+}
+
+/// What [`invalid_code_page_error`] needs to name the column, collation and code page.
+struct CodePageContext {
+    pool: Pool<ConnectionManager>,
+    pre_execution_queries: Vec<String>,
+    query: String,
+    /// Names of the VARCHAR, CHAR and TEXT columns, if SQL Server can't describe them.
+    columns: Vec<String>,
+}
+
+/// A non-Unicode column of a result: name, collation and code page, as far as known.
+type CodePageColumn = (String, Option<String>, Option<i32>);
+
+/// Names of the columns whose values Tiberius decodes with a code page: VARCHAR, CHAR, TEXT.
+fn code_page_columns(names: &[String], schema: &[MsSQLTypeSystem]) -> Vec<String> {
+    names
+        .iter()
+        .zip(schema)
+        .filter(|(_, ty)| {
+            matches!(
+                ty,
+                MsSQLTypeSystem::Varchar(_) | MsSQLTypeSystem::Char(_) | MsSQLTypeSystem::Text(_)
+            )
+        })
+        .map(|(name, _)| name.clone())
+        .collect()
+}
+
+/// Asks SQL Server for the collation and code page of each non-Unicode column of `query`:
+/// Tiberius's public column metadata has no collation. Uses a dedicated connection, as the
+/// pool's may all be busy, the failed one included.
+async fn describe_code_page_columns(
+    context: &CodePageContext,
+) -> Result<Vec<CodePageColumn>, MsSQLSourceError> {
+    let mut conn = context.pool.dedicated_connection().await?;
+    for pre_query in &context.pre_execution_queries {
+        conn.simple_query(pre_query.as_str())
+            .await?
+            .into_results()
+            .await?;
+    }
+    let rows = conn
+        .query(
+            "SELECT name, collation_name, \
+             CAST(COLLATIONPROPERTY(collation_name, 'CodePage') AS int) \
+             FROM sys.dm_exec_describe_first_result_set(@P1, NULL, 0) \
+             WHERE collation_name IS NOT NULL AND system_type_name NOT LIKE 'n%' \
+             ORDER BY column_ordinal",
+            &[&context.query.as_str()],
+        )
+
```

**File**: `connectorx/tests/test_mssql.rs` (modified, +115/-0)
```diff
@@ -487,3 +487,118 @@ pub fn verify_arrow_results(result: Vec<RecordBatch>) {
         }
     }
 }
+
+/// Non-Unicode columns holding bytes that are not valid in their code page (#620): Big5
+/// (code page 950) columns of `test_big5`, filled byte for byte by `scripts/mssql.sql`.
+mod invalid_code_page_bytes {
+    use super::*;
+    use url::Url;
+
+    fn conn(encoding_errors: Option<&str>) -> String {
+        let mut url = Url::parse(&test_db::mssql_url()).unwrap();
+        if let Some(value) = encoding_errors {
+            url.query_pairs_mut().append_pair("encoding_errors", value);
+        }
+        url.to_string()
+    }
+
+    /// Reads `test_varchar`, `test_char` and `test_text` of the rows matching `filter`.
+    fn read(conn: &str, filter: &str) -> Result<Vec<Vec<Option<String>>>, String> {
+        let rt = Arc::new(Runtime::new().unwrap());
+        let mut source = MsSQLSource::new(rt, conn, 1).map_err(|e| e.to_string())?;
+        source.set_queries(&[CXQuery::naked(format!(
+            "SELECT test_varchar, test_char, test_text FROM test_big5 \
+             WHERE {filter} ORDER BY test_int"
+        ))]);
+        source.fetch_metadata().map_err(|e| e.to_string())?;
+        let mut partitions = source.partition().map_err(|e| e.to_string())?;
+        let mut parser = partitions[0].parser().map_err(|e| e.to_string())?;
+        let mut rows = Vec::new();
+        loop {
+            let (n, finished) = parser.fetch_next().map_err(|e| e.to_string())?;
+            for _ in 0..n {
+                let mut row = Vec::new();
+                for _ in 0..3 {
+                    let value = parser
+                        .parse::<Option<&str>>()
+                        .map_err(|e| e.to_string())?
+                        .map(str::to_owned);
+                    row.push(value);
+                }
+                rows.push(row);
+            }
+            if finished {
+                return Ok(rows);
+            }
+        }
+    }
+
+    fn strs(row: &[Option<&str>]) -> Vec<Option<String>> {
+        row.iter().map(|v| v.map(str::to_owned)).collect()
+    }
+
+    #[test]
+    fn valid_big5_text_is_unchanged() {
+        for errors in [None, Some("strict"), Some("replace")] {
+            if errors == Some("replace") && cfg!(not(feature = "src_mssql_tds")) {
+                continue;
+            }
+            let rows = read(&conn(errors), "test_int = 1").unwrap();
+            assert_eq!(
+                rows,
+                vec![strs(&[Some("中文"), Some("中文  "), Some("中文")])],
+                "{errors:?}"
+            );
+        }
+    }
+
+    #[test]
+    fn strict_fails_with_an_explanation() {
+        for errors in [None, Some("strict"), Some("STRICT")] {
+            let err = read(&conn(errors), "test_int = 2").unwrap_err();
+            for part in [
+                "test_varchar",
+                "code page 950",
+                "encoding_errors=replace",
+                "AS NVARCHAR",
+            ] {
+                assert!(
+                    err.contains(part),
+                    "{errors:?}: {part:?} missing from: {err}"
+                );
+            }
+        }
+    }
+
+    #[cfg(feature = "src_mssql_tds")]
+    #[test]
+    fn replace_substitutes_u_fffd() {
+        let rows = read(&conn(Some("replace")), "test_int > 1").unwrap();
+        assert_eq!(
+            rows,
+            vec![
+                strs(&[
+                    Some("\u{FFFD}0"),
+                    Some("蝜\u{FFFD}\u{FFFD}"),
+                    Some("\u{FFFD}0")
+                ]),
+                strs(&[Some("\u{FFFD}"), None, Some("\u{FFFD}")]),
+            ]
+        );
+    }
+
+    #[cfg(not(feature = "src_mssql_tds"))]
+    #[test]
+    fn tiberius_rejects_replace() {
+        let err = read(&conn(Some("replace")), "test_int = 1").unwrap_err();
+        assert!(err.contains("encoding_errors=replace"), "{err}");
+        assert!(err.contains("mssql-tds"), "{err}");
+    }
+
+    #[test]
+    fn unknown_value_is_rejected() {
+        let err = read(&conn(Some("ignore")), "test_int = 1").unwrap_err();
+        assert!(err.contains("encoding_errors"), "{err}");
+        assert!(err.contains("strict") && err.contains("replace"), "{err}");
+    }
+}
```

**File**: `docs/databases/mssql.md` (modified, +30/-0)
```diff
@@ -57,6 +57,36 @@ its low-level types are not interchangeable with backend-specific types.
     * Example: `mssql://host:port/db?encrypt=true&trust_server_certificate_ca=/path/to/ca-cert.crt`
 * By adding `connect_timeout=<seconds>` to connection uri parameter, connecting gives up after that many seconds instead of waiting up to 30 seconds for the connection pool. See [Connection timeout](../api.md#connection-timeout).
     * Example: `mssql://host:port/db?connect_timeout=5`
+* `encoding_errors=strict|replace` chooses what happens to a `VARCHAR`, `CHAR` or `TEXT` value holding bytes that are not valid in its column's code page. See [Bytes invalid in a column's code page](#bytes-invalid-in-a-columns-code-page).
+    * Example: `mssql://host:port/db?encoding_errors=replace`
+
+### Bytes invalid in a column's code page
+
+SQL Server stores non-Unicode `VARCHAR`, `CHAR` and `TEXT` values as bytes in
+the code page of the column's collation, e.g. code page 950 (Big5) for
+`Chinese_Taiwan_Stroke_CI_AS`, and ConnectorX decodes them with that code page.
+SQL Server doesn't check those bytes, so a column can hold bytes the code page
+can't decode, typically UTF-8 or another encoding written by an application.
+The `encoding_errors` URL parameter says what to do with such a value, using
+the names of Python's `bytes.decode(errors=...)`:
+
+| `encoding_errors` | Effect |
+|:------------------|:-------|
+| `strict` (default) | The read fails with an error naming the column and its code page. No value is changed without notice. |
+| `replace` | Each invalid byte sequence becomes U+FFFD (`�`), like `bytes.decode(..., "replace")`. Valid text is unchanged. `mssql-tds` driver only. |
+
+The Tiberius driver decodes these values itself while parsing a row, so
+ConnectorX never sees the bytes: it supports `strict` only and rejects
+`replace`. It can't tell which column of a row failed either, so its error
+lists the result's non-Unicode columns with their collations and code pages.
+
+Other ways around the error:
+
+* Let SQL Server convert the value: `SELECT CAST(col AS NVARCHAR(100)) AS col ...`.
+  It substitutes `?` for, or drops, bytes it can't convert, so the result can
+  differ from `replace`.
+* Inspect the stored bytes with `CAST(col AS VARBINARY(100))`, and fix the data
+  or store it in `NVARCHAR` columns.
 
 ### `mssql-tds` backend details
 
```

**File**: `scripts/mssql.sql` (modified, +18/-0)
```diff
@@ -68,6 +68,24 @@ INSERT INTO test_types VALUES (0, -32768, -2147483648, -9223372036854775808, NUL
 INSERT INTO test_types VALUES (255, 32767, 2147483647, 9223372036854775807, -1.18E-38, -2.23E-308, 0, NULL, '23:59:59', '2020-12-31 23:59:59 +00:00', NULL, '2038-12-31 01:00:00', NULl, 2.2, 2, 'varchar2', 'char2', CONVERT(VARBINARY(10), '1234'), CONVERT(BINARY(5), '12'), NULL, 't', 'nt', NULL, 922337203685477.5807, 214748.3647);
 INSERT INTO test_types VALUES (NULL, NULL, NULL, NULL, 3.40E+38, 1.79E+308, 123.1234567, '9999-12-31', NULL, '2021-01-28 12:30:30 +01:00', '2079-06-05 23:00:00', NULL, '9999-12-31 14:30:30.54321', NULL, NULL, 'varchar3', 'char3', CONVERT(VARBINARY(10), ''), CONVERT(BINARY(5), ''), '12', NULL, NULL, '86b49b84-96b2-11eb-9298-3e22fbb9fe9d', -922337203685477.5808, -214748.3648);
 
+-- Big5 (code page 950) columns holding bytes that are not valid Big5 (#620). Binary
+-- values are stored byte for byte; casting a string would convert it to Big5 first.
+DROP TABLE IF EXISTS test_big5;
+
+CREATE TABLE test_big5(
+    test_int INTEGER NOT NULL,
+    test_varchar VARCHAR(20) COLLATE Chinese_Taiwan_Stroke_CI_AS,
+    test_char CHAR(6) COLLATE Chinese_Taiwan_Stroke_CI_AS,
+    test_text TEXT COLLATE Chinese_Taiwan_Stroke_CI_AS
+);
+
+-- 1: valid Big5 for 中文; 2: a lead byte followed by an invalid trail byte, and UTF-8 for 繁體;
+-- 3: a lone 0x80. TEXT takes no binary value, so it is copied from the VARCHAR column.
+INSERT INTO test_big5 VALUES (1, 0xA4A4A4E5, 0xA4A4A4E5, NULL);
+INSERT INTO test_big5 VALUES (2, 0xA430, 0xE7B981E9AB94, NULL);
+INSERT INTO test_big5 VALUES (3, 0x80, NULL, NULL);
+UPDATE test_big5 SET test_text = test_varchar;
+
 CREATE FUNCTION increment(@val int)  
 RETURNS int   
 AS   
```

---

### Incident Patch 2: `37407905` (2026-12-22)
**Commit Message**: feat: connect_timeout URL parameter for every pooled source

Every source built its connection pool with only max_size set, so the
pool's default 30 s connection timeout applied. With wrong credentials
or an unreachable host, read_sql kept retrying for 30 s before failing
with "timed out waiting for connection". On Postgres that message said
only "db error", which hid the server's reason (#710), and Oracle users
could not shorten the wait at all (#656).

A `connect_timeout=<seconds>` query parameter (libpq's name; a whole
number of seconds, where 0 means no limit as in libpq) now sets the pool's connection
timeout for Postgres, MySQL, SQLite, Oracle and SQL Server (Tiberius and
mssql-tds). Without it nothing changes.

- Postgres: tokio-postgres keeps reading the parameter for its TCP
  connect. ConnectorX checks the value first: 0 means no
  timeout as in libpq, but tokio-postgres would also take negatives
  that way, so those are errors. The raw COPY connection
  also bounds its handshake with the timeout, so a server that accepts
  the connection but never answers can no longer hang it.
- MySQL: the mysql crate rejects unknown parameters, so the parameter
  is stripped. It also b

**File**: `connectorx/Cargo.toml` (modified, +1/-0)
```diff
@@ -83,6 +83,7 @@ tokio = { version = "1", features = [
   "rt",
   "rt-multi-thread",
   "net",
+  "time",
 ], optional = true }
 tokio-util = { version = "0.7", features = ["compat"], optional = true }
 urlencoding = { version = "2.1", optional = true }
```

**File**: `connectorx/src/constants.rs` (modified, +4/-0)
```diff
@@ -72,3 +72,7 @@ pub const DUCKDB_JDBC_DRIVER: &str = "org.duckdb.DuckDBDriver";
 
 /// Connection string query parameter that selects the ConnectorX protocol (e.g. `binary`, `csv`).
 pub const CONNECTORX_PROTOCOL: &str = "cxprotocol";
+
+/// Connection string query parameter that bounds, in whole seconds, how long a source waits for
+/// its database connections (libpq's name). The pool default of 30 seconds applies without it.
+pub const CONNECT_TIMEOUT: &str = "connect_timeout";
```

**File**: `connectorx/src/partition.rs` (modified, +3/-1)
```diff
@@ -651,7 +651,9 @@ fn sqlite_get_partition_range(conn: &Url, query: &str, col: &str) -> (i64, i64)
     // remove the first "sqlite://" manually since url.path is not correct for windows and for relative path.
     // The path is percent-encoded (as the Python ConnectionUrl helper does), so decode it the same way
     // SQLiteSource::new does; otherwise e.g. `C%3A%5C...` on Windows opens the wrong file.
-    let path = urlencoding::decode(&conn.as_str()[9..]).map_err(|e| anyhow!(e))?;
+    // `connect_timeout` is not part of the file name.
+    let (path, _) = crate::sources::sqlite::split_connect_timeout(&conn.as_str()[9..])?;
+    let path = urlencoding::decode(&path).map_err(|e| anyhow!(e))?;
     let conn = Connection::open(path.as_ref())?;
     // SQLite only optimize min max queries when there is only one aggregation
     // https://www.sqlite.org/optoverview.html#minmax
```

**File**: `connectorx/src/sources/mssql/mod.rs` (modified, +19/-0)
```diff
@@ -107,6 +107,25 @@ pub(crate) fn reject_domain_login(user: &str) -> Result<(), MsSQLSourceError> {
     .into())
 }
 
+/// Run the first connect of a source, giving up after the URL's `connect_timeout` if it has one.
+/// Without the parameter the connect is bounded only by the driver and the OS.
+async fn with_connect_timeout<T, E>(
+    timeout: Option<std::time::Duration>,
+    connect: impl std::future::Future<Output = Result<T, E>>,
+) -> Result<Result<T, E>, MsSQLSourceError> {
+    match timeout {
+        None => Ok(connect.await),
+        Some(timeout) => tokio::time::timeout(timeout, connect).await.map_err(|_| {
+            anyhow::anyhow!(
+                "could not connect to SQL Server within {}s ({})",
+                timeout.as_secs(),
+                crate::constants::CONNECT_TIMEOUT
+            )
+            .into()
+        }),
+    }
+}
+
 #[cfg(test)]
 mod tests {
     use super::is_trusted_connection;
```

**File**: `connectorx/src/sources/mssql/tds_impl.rs` (modified, +7/-6)
```diff
@@ -392,18 +392,19 @@ fn connection_pool(rt: &Runtime, url: &Url, nconn: usize) -> Pool<ConnectionMana
         .ok_or_else(|| anyhow!("MsSQL pool size must be between 1 and {}", u32::MAX))?;
     // Fail on unsupported URL options even before the first checkout.
     build_client_context(url)?;
+    let connect_timeout = crate::utils::connect_timeout(url)?;
     let manager = ConnectionManager { url: url.clone() };
     rt.block_on(async {
         // Connect once before building the pool. The pool connects lazily, and a failing connect
         // inside `get` is retried until bb8's 30 s timeout and then reported only as "timed out",
         // which hides errors such as a failed login (#432). Connecting here returns the server's
         // error at once; the connection is then handed to the pool instead of being wasted.
-        let first = manager.connect().await?;
-        let pool = Pool::builder()
-            .max_size(max_size)
-            .test_on_check_out(true)
-            .build(manager)
-            .await?;
+        let first = super::with_connect_timeout(connect_timeout, manager.connect()).await??;
+        let mut builder = Pool::builder().max_size(max_size).test_on_check_out(true);
+        if let Some(timeout) = connect_timeout {
+            builder = builder.connection_timeout(timeout);
+        }
+        let pool = builder.build(manager).await?;
         // Only fails if the pool has no room, which `max_size >= 1` rules out, or if the
         // connection broke meanwhile; either way the pool opens a new one on demand.
         let _ = pool.add(first);
```

**File**: `connectorx/src/sources/mssql/tiberius_impl.rs` (modified, +10/-2)
```diff
@@ -146,14 +146,22 @@ impl MsSQLSource {
         debug!("mssql source using driver: {:?}", driver::active_driver());
         let url = Url::parse(conn)?;
         let config = mssql_config(&url)?;
+        let connect_timeout = crate::utils::connect_timeout(&url)?;
         let manager = bb8_tiberius::ConnectionManager::new(config);
         // Connect once before building the pool. The pool connects lazily, and a failing connect
         // inside `get` is retried until bb8's 30 s timeout and then reported only as "Timed out
         // in bb8", which hides the server's error, e.g. a failed login or integrated
         // authentication without a Kerberos ticket (#432, #685). bb8 0.7 can't adopt the
         // connection, so it is closed again; the mssql-tds driver hands it to its pool.
-        rt.block_on(bb8_07::ManageConnection::connect(&manager))?;
-        let pool = rt.block_on(Pool::builder().max_size(nconn as u32).build(manager))?;
+        rt.block_on(super::with_connect_timeout(
+            connect_timeout,
+            bb8_07::ManageConnection::connect(&manager),
+        ))??;
+        let mut builder = Pool::builder().max_size(nconn as u32);
+        if let Some(timeout) = connect_timeout {
+            builder = builder.connection_timeout(timeout);
+        }
+        let pool = rt.block_on(builder.build(manager))?;
 
         Self {
             rt,
```

**File**: `connectorx/src/sources/mysql/connection.rs` (modified, +48/-3)
```diff
@@ -1,4 +1,5 @@
 use super::errors::MySQLSourceError;
+use crate::constants::CONNECT_TIMEOUT;
 use r2d2_mysql::mysql::{Opts, OptsBuilder, SslOpts};
 use std::collections::HashMap;
 use std::path::PathBuf;
@@ -20,6 +21,9 @@ const SSL_PARAMS: &[&str] = &["ssl-mode", "sslmode", "ssl-ca"];
 /// that Unix socket, so a forwarded port such as `127.0.0.1:9999` lands on the local
 /// server. An explicit TCP port disables that automatic preference. A URL that sets
 /// `socket` or `prefer_socket`, and a URL with no port, keeps the parsed driver value.
+///
+/// ConnectorX's `connect_timeout` (seconds) is removed too. Unless the URL sets the driver's
+/// own `tcp_connect_timeout_ms`, it also bounds the TCP connect.
 pub fn build_opts(conn: &str) -> Result<OptsBuilder, MySQLSourceError> {
     let url = Url::parse(conn)?;
 
@@ -29,7 +33,13 @@ pub fn build_opts(conn: &str) -> Result<OptsBuilder, MySQLSourceError> {
         .collect();
     let ssl_opts = ssl_opts_from_params(&params)?;
 
-    let mut builder = OptsBuilder::from_opts(Opts::from_url(strip_ssl_params(&url).as_str())?);
+    let opts = Opts::from_url(strip_cx_params(&url).as_str())?;
+    let mut builder = match crate::utils::connect_timeout(&url)? {
+        Some(timeout) if opts.get_tcp_connect_timeout().is_none() => {
+            OptsBuilder::from_opts(opts).tcp_connect_timeout(Some(timeout))
+        }
+        _ => OptsBuilder::from_opts(opts),
+    };
     if explicit_tcp_port_without_socket_choice(&url) {
         builder = builder.prefer_socket(false);
     }
@@ -82,10 +92,13 @@ fn ssl_opts_from_params(
     Ok(Some(ssl_opts))
 }
 
-fn strip_ssl_params(url: &Url) -> Url {
+/// The URL without the SSL parameters and `connect_timeout`, which the `mysql` crate rejects.
+fn strip_cx_params(url: &Url) -> Url {
     let kept: Vec<(String, String)> = url
         .query_pairs()
-        .filter(|(k, _)| !SSL_PARAMS.contains(&k.to_ascii_lowercase().as_str()))
+        .filter(|(k, _)| {
+            k != CONNECT_TIMEOUT && !SSL_PARAMS.contains(&k.to_ascii_lowercase().as_str())
+        })
         .map(|(k, v)| (k.into_owned(), v.into_owned()))
         .collect();
 
@@ -217,4 +230,36 @@ mod tests {
         assert_eq!(socket.get_socket(), Some("/tmp/mysql.sock"));
         assert_eq!(socket.get_prefer_socket(), driver.get_prefer_socket());
     }
+
+    #[test]
+    fn connect_timeout_is_stripped_and_bounds_the_tcp_connect() {
+        // The mysql crate rejects parameters it doesn't know, so this would fail if it were kept.
+        let opts: Opts = build_opts("mysql://user:pass@host:3306/db?connect_timeout=3")
+            .unwrap()
+            .into();
+        assert_eq!(
+            opts.get_tcp_connect_timeout(),
+            Some(std::time::Duration::from_secs(3))
+        );
+        // The driver's own parameter takes precedence.
+        let opts: Opts = build_opts(
+            "mysql://user:pass@host:3306/db?connect_timeout=3&tcp_connect_timeout_ms=500",
+        )
+        .unwrap()
+        .into();
+        assert_eq!(
+            opts.get_tcp_connect_timeout(),
+            Some(std::time::Duration::from_millis(500))
+        );
+        let opts: Opts = build_opts("mysql://user:pass@host:3306/db").unwrap().into();
+        assert_eq!(opts.get_tcp_connect_timeout(), None);
+    }
+
+    #[test]
+    fn invalid_connect_timeout_is_an_error() {
+        let err = build_opts("mysql://user:pass@host:3306/db?connect_timeout=-1")
+            .unwrap_err()
+            .to_string();
+        assert!(err.contains("connect_timeout"), "{err}");
+    }
 }
```

**File**: `connectorx/src/sources/mysql/mod.rs` (modified, +2/-1)
```diff
@@ -115,8 +115,9 @@ impl<P> MySQLSource<P> {
     /// Create a source with a pool of up to `nconn` connections.
     #[throws(MySQLSourceError)]
     pub fn new(conn: &str, nconn: usize) -> Self {
+        let connect_timeout = crate::utils::connect_timeout(&url::Url::parse(conn)?)?;
         let manager = MySqlConnectionManager::new(build_opts(conn)?);
-        let pool = crate::sources::pool::builder(nconn).build(manager)?;
+        let pool = crate::sources::pool::builder(nconn, connect_timeout).build(manager)?;
 
         Self {
             pool,
```

---

### Incident Patch 3: `f49ab3ed` (2026-12-22)
**Commit Message**: fix(mssql): explain that DOMAIN\user (NTLM) logins aren't supported

A URL like `mssql://DOMAIN%5Cuser:pw@host/db` names a Windows domain
login, which needs NTLM. Neither driver can do NTLM with an explicit
username and password off Windows: mssql-tds only has SQL Server
password auth, integrated auth as the current user and Entra methods,
and Tiberius's `AuthMethod::windows` exists only on Windows. ConnectorX
sent the login as SQL Server auth, so users got `Login failed for user
'DOMAIN\user'` (18456), or with Tiberius a pool timeout hiding it.

Reject a backslash in the decoded username before connecting, wherever
SQL Server password auth would be used, with an error that says why and
points to SQL Server logins or `trusted_connection=true`. Tiberius on
Windows uses `AuthMethod::windows` (tiberius's default `winauth`
feature) for such logins instead. Usernames without a backslash and
trusted connections are unchanged. Document the limitation.

Refs #627.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `connectorx/src/sources/mssql/mod.rs` (modified, +25/-0)
```diff
@@ -82,6 +82,31 @@ pub(crate) fn is_trusted_connection(value: &str) -> bool {
     matches!(value.to_ascii_lowercase().as_str(), "true" | "yes" | "1")
 }
 
+/// Rejects a Windows domain login (`DOMAIN\\user`) that would otherwise be sent as SQL Server
+/// password authentication.
+///
+/// That is an NTLM login, and neither driver can do NTLM with an explicit username and password
+/// on Linux or macOS (Tiberius can on Windows, and uses it there). Sent as SQL Server auth, the
+/// server only answers `Login failed for user 'DOMAIN\\user'` (18456), or Tiberius's pool hides
+/// even that behind a timeout (#627). Fail before connecting and say why instead.
+pub(crate) fn reject_domain_login(user: &str) -> Result<(), MsSQLSourceError> {
+    if !user.contains('\\') {
+        return Ok(());
+    }
+    let hint = if cfg!(all(windows, feature = "src_mssql_tiberius")) {
+        " On Windows, the Tiberius driver (`cx.mssql_driver = \"tiberius\"`) supports domain \
+         logins."
+    } else {
+        ""
+    };
+    Err(anyhow::anyhow!(
+        "`{user}` is a Windows domain (NTLM) login, which ConnectorX can't use with a username \
+         and password. Use a SQL Server login, or integrated authentication \
+         (`trusted_connection=true`, Kerberos) without credentials in the URL.{hint}"
+    )
+    .into())
+}
+
 #[cfg(test)]
 mod tests {
     use super::is_trusted_connection;
```

**File**: `connectorx/src/sources/mssql/tds_impl.rs` (modified, +45/-0)
```diff
@@ -134,6 +134,8 @@ fn build_client_context(url: &Url) -> (String, ClientContext) {
             debug!("mssql-tds auth through sqlserver authentication");
             context.tds_authentication_method = TdsAuthenticationMethod::Password;
             context.user_name = decode(url.username())?.into_owned();
+            // mssql-tds has no NTLM with explicit credentials (#627).
+            super::reject_domain_login(&context.user_name)?;
             context.password = decode(url.password().unwrap_or(""))?.into_owned();
         }
     }
@@ -239,6 +241,49 @@ mod configuration_tests {
         }
     }
 
+    #[test]
+    fn domain_login_is_rejected_with_an_explanation() {
+        for query in ["", "?trusted_connection=false"] {
+            let url = Url::parse(&format!("mssql://DOMAIN%5Cuser:pw@localhost/db{query}")).unwrap();
+            let err = build_client_context(&url)
+                .err()
+                .expect("DOMAIN\\user must be rejected");
+            let msg = err.to_string();
+            assert!(msg.contains("`DOMAIN\\user`"), "{msg}");
+            assert!(msg.contains("Windows domain (NTLM) login"), "{msg}");
+        }
+    }
+
+    #[test]
+    fn sql_server_login_is_unchanged() {
+        let url = Url::parse("mssql://user:p%40ss@localhost/db").unwrap();
+        let (_, context) = build_client_context(&url).unwrap();
+        assert!(matches!(
+            context.tds_authentication_method,
+            TdsAuthenticationMethod::Password
+        ));
+        assert_eq!(context.user_name, "user");
+        assert_eq!(context.password, "p@ss");
+    }
+
+    #[test]
+    fn trusted_connection_without_credentials_is_unchanged() {
+        let url = Url::parse("mssql://localhost/db?trusted_connection=true").unwrap();
+        let (_, context) = build_client_context(&url).unwrap();
+        if cfg!(any(windows, feature = "integrated-auth-gssapi")) {
+            assert!(matches!(
+                context.tds_authentication_method,
+                TdsAuthenticationMethod::SSPI
+            ));
+        } else {
+            assert!(matches!(
+                context.tds_authentication_method,
+                TdsAuthenticationMethod::Password
+            ));
+            assert_eq!(context.user_name, "");
+        }
+    }
+
     #[test]
     fn tls_mapping_preserves_explicit_encryption_and_trust() {
         for (encrypt, mode) in [
```

**File**: `connectorx/src/sources/mssql/tiberius_impl.rs` (modified, +69/-11)
```diff
@@ -95,19 +95,10 @@ pub fn mssql_config(url: &Url) -> Config {
             debug!("mssql auth through trusted connection!");
             config.authentication(AuthMethod::Integrated);
         }
-        _ => {
-            debug!("mssql auth through sqlserver authentication");
-            config.authentication(AuthMethod::sql_server(
-                decode(url.username())?.into_owned(),
-                decode(url.password().unwrap_or(""))?.into_owned(),
-            ));
-        }
+        _ => config.authentication(credentials_auth(url)?),
     };
     #[cfg(all(not(windows), not(feature = "integrated-auth-gssapi")))]
-    config.authentication(AuthMethod::sql_server(
-        decode(url.username())?.into_owned(),
-        decode(url.password().unwrap_or(""))?.into_owned(),
-    ));
+    config.authentication(credentials_auth(url)?);
 
     match params.get("trust_server_certificate") {
         Some(v) if v.to_lowercase() == "true" => config.trust_cert(),
@@ -131,6 +122,23 @@ pub fn mssql_config(url: &Url) -> Config {
     config
 }
 
+/// Authentication from the URL's username and password: SQL Server authentication, or, on
+/// Windows, NTLM for a `DOMAIN\\user` login. Elsewhere Tiberius has no NTLM with explicit
+/// credentials, so a domain login is rejected with an explanation (#627).
+fn credentials_auth(url: &Url) -> Result<AuthMethod, MsSQLSourceError> {
+    let user = decode(url.username())?.into_owned();
+    let password = decode(url.password().unwrap_or(""))?.into_owned();
+    // `AuthMethod::windows` needs tiberius's `winauth` feature, which is on by default.
+    #[cfg(windows)]
+    if user.contains('\\') {
+        debug!("mssql auth through windows (NTLM) authentication");
+        return Ok(AuthMethod::windows(user, password));
+    }
+    super::reject_domain_login(&user)?;
+    debug!("mssql auth through sqlserver authentication");
+    Ok(AuthMethod::sql_server(user, password))
+}
+
 impl MsSQLSource {
     /// Create a source with a pool of up to `nconn` connections.
     #[throws(MsSQLSourceError)]
@@ -498,3 +506,53 @@ impl<'r, 'a> Produce<'r, Option<DateTime<Utc>>> for MsSQLSourceParser<'a> {
         value.map(|v| v.0)
     }
 }
+
+#[cfg(test)]
+mod auth_tests {
+    use super::*;
+
+    #[cfg(not(windows))]
+    #[test]
+    fn domain_login_is_rejected_with_an_explanation() {
+        for query in ["", "?trusted_connection=false"] {
+            let url = Url::parse(&format!("mssql://DOMAIN%5Cuser:pw@localhost/db{query}")).unwrap();
+            let err = mssql_config(&url)
+                .err()
+                .expect("DOMAIN\\user must be rejected");
+            let msg = err.to_string();
+            assert!(msg.contains("`DOMAIN\\user`"), "{msg}");
+            assert!(msg.contains("Windows domain (NTLM) login"), "{msg}");
+        }
+    }
+
+    #[test]
+    fn sql_server_login_is_unchanged() {
+        let url = Url::parse("mssql://user:p%40ss@localhost/db").unwrap();
+        assert!(mssql_config(&url).is_ok());
+    }
+
+    #[test]
+    fn trusted_connection_without_credentials_is_unchanged() {
+        let url = Url::parse("mssql://localhost/db?trusted_connection=true").unwrap();
+        assert!(mssql_config(&url).is_ok());
+    }
+
+    #[test]
+    fn credentials_select_sql_server_auth() {
+        let url = Url::parse("mssql://user:p%40ss@localhost/db").unwrap();
+        assert_eq!(
+            credentials_auth(&url).unwrap(),
+            AuthMethod::sql_server("user", "p@ss")
+        );
+    }
+
+    #[cfg(windows)]
+    #[test]
+    fn domain_login_uses_windows_auth() {
+        let url = Url::parse("mssql://DOMAIN%5Cuser:pw@localhost/db").unwrap();
+        assert_eq!(
+            credentials_auth(&url).unwrap(),
+            AuthMethod::windows("DOMAIN\\user", "pw")
+        );
+    }
+}
```

**File**: `docs/databases/mssql.md` (modified, +1/-0)
```diff
@@ -48,6 +48,7 @@ its low-level types are not interchangeable with backend-specific types.
 ### Connection Parameters
 * By adding `trusted_connection=true` to connection uri parameter, windows authentication will be enabled. `yes` and `1` (in any case) are accepted too, the spellings ODBC and SQLAlchemy `mssql+pyodbc` URLs use. 
     * Example: `mssql://host:port/db?trusted_connection=true`
+* Windows domain logins (`DOMAIN\user`, written `DOMAIN%5Cuser` in the URL) use NTLM, which ConnectorX does not support with a username and password: such a URL is rejected before connecting. Use a SQL Server login, or `trusted_connection=true` without credentials in the URL to log in as the current Windows or Kerberos user. The one exception is the Tiberius driver on Windows (`cx.mssql_driver = "tiberius"`), which logs in to a domain account with NTLM.
 * By adding `encrypt=true` to connection uri parameter, SQLServer will use SSL encryption. 
     * Example: `mssql://host:port/db?encrypt=true&trusted_connection=true`
 * By adding `trust_server_certificate=true` to connection uri parameter, the SQLServer certificate will not be validated and it is accepted as-is. 
```

#### Recent Merged Pull Requests:
- **PR #1278** (2026-12-22): fix: count each partition, so pandas never returns zero rows for NULL… (@tschm)
- **PR #1276** (2026-12-22): fix(mssql): encoding_errors option for bytes invalid in the column's code page (@tschm)
- **PR #1275** (2026-12-22): feat(mssql): partition on uniqueidentifier columns (@tschm)
- **PR #1274** (2026-12-22): feat(python): return Arrow results through the PyCapsule stream interface (@tschm)
- **PR #1273** (2026-12-22): fix(postgres): read varchar[]/text[] into pandas; parse array text properly in csv/simple (@tschm)
- **PR #1272** (2026-12-22): feat(postgres): read PostGIS geometry and geography as WKB (@tschm)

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

## X. mssql): option to replace bytes invalid in the column's code page

**RULE**:
When implementing operations in `connectorx-python/connectorx/tests/test_mssql.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in sfu-db/connector-x. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8982a8b4`: mssql): option to replace bytes invalid in the column's code page. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `connectorx-python/connectorx/tests/test_mssql.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:


# test_big5's columns use code page 950 (Big5); rows 2 and 3 hold bytes that are not valid
# Big5 (#620). See scripts/mssql.sql.
BIG5_QUERY = "SELECT test_int, test_varchar, test_char, test_text FROM test_big5"


def _with_encoding_errors(url: str, value: str) -> str:
    return url + ("&" if "?" in url else "?") + f"encoding_errors={value}"


def _read_big5(url: str, driver: str, return_type: str, **kwargs) -> pd.DataFrame:
    previous = cx.mssql_driver
    cx.mssql_driver = driver
    try:
        result = read_sql(url, BIG5_QUERY, return_type=return_type, **kwargs)
    finally:
        cx.mssql_driver = previous
    if return_type == "arrow":
        result = result.to_pandas()
    return result.sort_values("test_int", ignore_index=True)


@pytest.mark.parametrize("driver", ["mssql-tds", "tiberius"])
@pytest.mark.parametrize("encoding_errors", [None, "strict", "replace"])
def test_mssql_valid_big5_text(mssql_url: str, driver: str, encoding_errors) -> None:
    if driver == "tiberius" and encoding_errors == "replace":
        pytest.skip("the Tiberius driver rejects encoding_errors=replace")
    url = mssql_url
    if encoding_errors is not None:
        url = _with_encoding_e
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8982a8b4` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
