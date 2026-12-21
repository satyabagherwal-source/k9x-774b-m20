# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: sfu-db/connector-x Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "sfu-db/connector-x",
  "source_url": "https://github.com/sfu-db/connector-x",
  "source_version": "f9edf33d",
  "license": "MIT",
  "timestamp": "2026-12-21T13:41:56.323Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sfu-db-connector-x",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sfu-db/connector-x](https://github.com/sfu-db/connector-x) (Revision: `f9edf33d`).  
> **License**: MIT | **Timestamp**: `2026-12-21T13:41:56.323Z`  
> **Learning ID**: `learn-github-sfu-db-connector-x`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), B (Product Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 80%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from sfu-db/connector-x:

# Forensic Learning Record (Deep Inspection): sfu-db/connector-x

> **Canonical Artifact**: `07_PROJECT_LEARNING/sfu-db-connector-x-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/sfu-db/connector-x](https://github.com/sfu-db/connector-x))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-21T13:41:54.481Z  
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
use std::ops::{Deref, DerefMut};
use url::{form_urlencoded, Url};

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
    use super::remove_query_params;
    use url::Url;

    fn strip(uri: &str, params: &[&str]) -> String {
        remove_query_params(&Url::parse(uri).unwrap(), params).to_string()
    }

    #[test]
    fn preserves_spaces_in_values() {
        assert_eq!(
            strip(
                "postgresql://u:p@host/db?options=-c%20statement_timeout%3D1s&cxprotocol=binary",
                &["cxprotocol"]
            ),
            "postgresql://u:p@host/db?options=-c%20statement_timeout%3D1s"
        );
    }

    #[test]
    fn does_not_reencode_remaining_params() {
        assert_eq!(
            strip("mysql://host/db?a=x+y&b=%2Fz&flag", &["nothing"]),
            "mysql://host/db?a=x+y&b=%2Fz&flag"
        );
    }

    #[test]
    fn removes_every_requested_param() {
        assert_eq!(
            strip(
                "postgresql://host/db?sslcert=a&keep=1&sslkey=b&sslrootcert=c",
                &["sslcert", "sslkey", "sslrootcert"]
            ),
            "postgresql://host/db?keep=1"
        );
    }

    #[test]
    fn drops_the_query_when_nothing_is_left() {
        assert_eq!(
            strip("postgresql://host/db?cxprotocol=binary", &["cxprotocol"]),
            "postgresql://host/db"
        );
    }

    #[test]
    fn handles_a_missing_query() {
        assert_eq!(
            strip("postgresql://host/db", &["cxprotocol"]),
            "postgresql://host/db"
        );
    }

    #[test]
    fn matches_percent_encoded_keys() {
        assert_eq!(
            strip(
                "postgresql://host/db?cx%70rotocol=binary&a=1",
                &["cxprotocol"]
            ),
            "postgresql://host/db?a=1"
        );
    }

    #[test]
    fn keeps_duplicate_keys_that_are_not_removed() {
        assert_eq!(
            strip("mysql://host/db?a=1&a=2&cxprotocol=text", &["cxprotocol"]),
            "mysql://host/db?a=1&a=2"
        );
    }
}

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
- **Issue #1246** (2026-12-21): **fix: rebuild ConnectorX's thread pools in forked child processes**
  *Symptoms*: Fixes #123. Likely fixes #814.  ### The hang After a process has read anything with ConnectorX, every `read_sql` in a child it **forks** hangs forever at 0% CPU, and no error is raised. A reproducer with SQLite, no server needed:  ```python import multiprocessing as mp, connectorx as cx cx.read_sql(url, "SELECT * FROM t", return_type="arrow")              # parent: fine with mp.get_context("fork").Pool(2) as p:     p.map(lambda _: len(cx.read_sql(url, "SELECT * FROM t")), range(4))  # hangs ```  It hangs for `arrow` and `pandas`, partitioned or not. Without the parent's first read, the children work.  This matches the reports: - #123: "CPU usage drops to 0 when the execution flow reaches `_read_sql`", hanging after "Start writing". - @da730 there, and #814: MySQL in `multiprocessing`, "after running for a period of time".  Anything that forks after importing and using ConnectorX hits it. That includes `multiprocessing` with `fork` (the default on Linux before Python 3.14), pre-forking servers (gunicorn `--preload`, uvicorn workers), Celery's prefork pool, and Airflow/Dask workers.  ### Cause `fork()` copies the parent's memory, including ConnectorX's thread pools, but none of their threads. Two pools were process-wide: - **rayon's global pool:** every dispatcher (pandas, Arrow, `arrow_stream`, federation) runs its partitions there, even when there's only one partition. In the child, the work is queued for workers that don't exist. - **r2d2's shared worker pool** (`sources/poo

- **Issue #927** (2026-08-28): **Trino: partition queries ignore verify=false and connection URL parameters are not forwarded to client**
  *Symptoms*: #### What language are you using?  Rust and Python (via `polars.read_database_uri`)  #### What version are you using?  ConnectorX 0.4.6 (current main branch)  #### What database are you using?  Trino  #### What dataframe are you using?  Arrow / Polars  #### Can you describe your bug?  The Trino source does not propagate URL query parameters to the `prusto` ClientBuilder. Specifically:  1. **`verify=false` is ignored in partition queries** — `trino_get_partition_range()` in `partition.rs` creates its own client without passing `no_verify`, causing TLS certificate errors on self-signed clusters when using `partition_on`.  2. **Session properties, extra credentials, and other Trino protocol headers are silently dropped** — the `prusto` ClientBuilder supports `.properties()`, `.extra_credentials()`, `.source()`, `.schema()`, `.client_tags()`, `.trace_token()`, and `.client_info()`, but ConnectorX never reads these from the connection URL.  This makes it impossible to set query timeouts, pass connector credentials (e.g. S3 tokens via `extra_credential`), route queries to resource groups (via `client_tags`), or set a default schema without qualifying every table name.  #### What are the steps to reproduce the behavior?  ##### Example query / code  ```python import polars as pl  # Bug 1: verify=false ignored on partition query (TLS error on self-signed cluster) df = pl.read_database_uri(     "SELECT * FROM schema.table",     "trino+https://user:pass@trino-selfsigned:443/hive?verify=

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

### Incident Patch 1: `6a28888f` (2026-12-21)
**Commit Message**: fix: rebuild ConnectorX's thread pools in forked child processes

A child created by fork() inherits the parent's thread pools without
their threads. After the parent had read anything, every read_sql in the
child queued work on rayon's global pool (and r2d2's shared worker pool)
and waited for it forever at 0% CPU: multiprocessing with the fork start
method, pre-forking servers (#123, #814).

ConnectorX now reads on its own rayon pool and keeps both pools with the
id of the process that built them, building new ones when it changes.
set_global_num_thread sets that pool's size and no longer panics when
called twice.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `connectorx-python/connectorx/tests/mssql-test.sql` (removed, +0/-78)
```diff
@@ -1,78 +0,0 @@
-DROP TABLE IF EXISTS test_table;
-
-CREATE TABLE test_table(
-    test_int INTEGER NOT NULL,
-    test_nullint INTEGER,
-    test_str VARCHAR(128),
-    test_float FLOAT(53),
-    test_bool BIT
-);
-
-
-INSERT INTO test_table VALUES (1, 3, 'str1', NULL, 1);
-INSERT INTO test_table VALUES (2, NULL, 'str2', 2.2, 0);
-INSERT INTO test_table VALUES (0, 5, 'a', 3.1, NULL);
-INSERT INTO test_table VALUES (3, 7, 'b', 3, 0);
-INSERT INTO test_table VALUES (4, 9, 'c', 7.8, NULL);
-INSERT INTO test_table VALUES (1314, 2, NULL, -10, 1);
-
-DROP TABLE IF EXISTS test_str;
-CREATE TABLE test_str(
-    id INTEGER NOT NULL,
-    test_language NVARCHAR(max),
-    test_hello NVARCHAR(max),
-);
-
-INSERT INTO test_str VALUES (0, N'English', N'Hello');
-INSERT INTO test_str VALUES (1, N'中文', N'你好');
-INSERT INTO test_str VALUES (2, N'日本語', N'こんにちは');
-INSERT INTO test_str VALUES (3, N'русский', N'Здра́вствуйте');
-INSERT INTO test_str VALUES (4, N'Emoji', N'😁😂😜');
-INSERT INTO test_str VALUES (5, N'Latin1', N'¥§¤®ð');
-INSERT INTO test_str VALUES (6, N'Extra', N'y̆');
-INSERT INTO test_str VALUES (7, N'Mixed', N'Ha好ち😁ðy̆');
-INSERT INTO test_str VALUES (8, N'', NULL);
-
-
-DROP TABLE IF EXISTS test_types;
-
-CREATE TABLE test_types(
-    test_int1 TINYINT,
-​    test_int2 SMALLINT,
-​    test_int4 INT,
-​    test_int8 BIGINT,
-​    test_float24 REAL,
-​    test_float53 DOUBLE PRECISION,
-​    test_floatn FLOAT(18),
-    test_date DATE,
-    test_time TIME,
-    test_datetime DATETIMEOFFSET,
-    test_smalldatetime SMALLDATETIME,
-​    test_naivedatetime DATETIME,
-​    test_naivedatetime2 DATETIME2,
-    test_new_decimal NUMERIC(5, 2),
-    test_decimal DECIMAL,
-    test_varchar VARCHAR(15),
-    test_char CHAR(10),
-    test_varbinary VARBINARY(10),
-    test_binary BINARY(5),
-    test_nchar NCHAR(4),
-    test_text TEXT,
-    test_ntext NTEXT,
-    test_uuid UNIQUEIDENTIFIER,
-    test_money MONEY,
-    test_smallmoney SMALLMONEY
-);
-
-INSERT INTO test_types VALUES (0, -32768, -2147483648, -9223372036854775808, NULL, NULL, NULL, '1999-07-25', '00:00:00', NULL, '1990-01-01 10:00:00', '1753-01-01 12:00:00', '1900-01-01 12:00:00.12345', 1.1, 1, NULL, NULL, NULL, NULL, '1234', 'text', 'ntext', '86b494cc-96b2-11eb-9298-3e22fbb9fe9d', NULL, NULL);
-INSERT INTO test_types VALUES (255, 32767, 2147483647, 9223372036854775807, -1.18E-38, -2.23E-308, 0, NULL, '23:59:59', '2020-12-31 23:59:59 +00:00', NULL, '2038-12-31 01:00:00', NULl, 2.2, 2, 'varchar2', 'char2', CONVERT(VARBINARY(10), '1234'), CONVERT(BINARY(5), '12'), NULL, 't', 'nt', NULL, 922337203685477.5807, 214748.3647);
-INSERT INTO test_types VALUES (NULL, NULL, NULL, NULL, 3.40E+38, 1.79E+308, 123.1234567, '9999-12-31', NULL, '2021-01-28 12:30:30 +01:00', '2079-06-05 23:00:00', NULL, '9999-12-31 14:30:30.54321', NULL, NULL, 'varchar3', 'char3', CONVERT(VARBINARY(10), ''), CONVERT(BINARY(5), ''), '12', NULL, NULL, '86b49b84-96b2-11eb-9298-3e22fbb9fe9d', -922337203685477.5808, -214748.3648);
-
-GO
-
-CREATE FUNCTION increment(@val int)  
-RETURNS int   
-AS   
-BEGIN  
-    RETURN @val + 1;  
-END;
\ No newline at end of file
```

**File**: `connectorx-python/connectorx/tests/test_fork.py` (added, +54/-0)
```diff
@@ -0,0 +1,54 @@
+"""read_sql in processes forked after the parent used ConnectorX (#123, #814).
+
+A forked child inherits ConnectorX's thread pools without their threads. Before the pools were
+rebuilt per process, any read in such a child waited for them forever.
+"""
+
+import multiprocessing as mp
+import sqlite3
+import sys
+import warnings
+from pathlib import Path
+
+import pytest
+
+from .. import read_sql
+
+pytestmark = pytest.mark.skipif(
+    sys.platform == "win32", reason="fork is not available on Windows"
+)
+
+
+@pytest.fixture(scope="module")
+def sqlite_url(tmp_path_factory: pytest.TempPathFactory) -> str:
+    db = tmp_path_factory.mktemp("fork") / "t.db"
+    conn = sqlite3.connect(db)
+    conn.execute("CREATE TABLE t (id INTEGER, v TEXT)")
+    conn.executemany("INSERT INTO t VALUES (?, ?)", [(i, str(i)) for i in range(1000)])
+    conn.commit()
+    conn.close()
+    return "sqlite://" + str(Path(db))
+
+
+def _read(args: tuple[str, str, int]) -> int:
+    url, return_type, partitions = args
+    kwargs = {"partition_on": "id", "partition_num": partitions} if partitions > 1 else {}
+    return len(read_sql(url, "SELECT * FROM t", return_type=return_type, **kwargs))
+
+
+# Not "polars": Polars' own thread pool doesn't survive a fork either, with or without
+# ConnectorX, and Polars recommends the "spawn" start method.
+@pytest.mark.parametrize("return_type", ["arrow", "pandas"])
+@pytest.mark.parametrize("partitions", [1, 2])
+def test_read_sql_in_forked_children(
+    sqlite_url: str, return_type: str, partitions: int
+) -> None:
+    args = (sqlite_url, return_type, partitions)
+    assert _read(args) == 1000  # starts ConnectorX's pools in the parent
+    with warnings.catch_warnings():
+        # Python 3.12+ warns that forking a multi-threaded process may deadlock: the very
+        # case this test checks ConnectorX handles.
+        warnings.simplefilter("ignore", DeprecationWarning)
+        with mp.get_context("fork").Pool(2) as pool:
+            result = pool.map_async(_read, [args] * 4)
+            assert result.get(timeout=60) == [1000] * 4
```

**File**: `connectorx-python/src/pandas/dispatcher.rs` (modified, +9/-5)
```diff
@@ -76,9 +76,11 @@ where
         if self.dst.needs_count() && total_rows.is_none() {
             debug!("Manually count rows of each partitioned query and sum up");
             // run queries
-            src_partitions
-                .par_iter_mut()
-                .try_for_each(|partition| -> Result<(), S::Error> { partition.result_rows() })?;
+            connectorx::thread_pool::install(|| {
+                src_partitions
+                    .par_iter_mut()
+                    .try_for_each(|partition| -> Result<(), S::Error> { partition.result_rows() })
+            })?;
 
             // get number of row of each partition from the source
             let part_rows: Vec<usize> = src_partitions
@@ -114,7 +116,8 @@ where
 
         // release GIL
         py.detach(move || -> Result<(), TP::Error> {
-            // parse and write
+            // parse and write, on ConnectorX's own pool (see `connectorx::thread_pool`)
+            connectorx::thread_pool::install(|| {
             dst_partitions
                 .into_par_iter()
                 .zip_eq(src_partitions)
@@ -175,7 +178,8 @@ where
                     dst.finalize()?;
                     debug!("Partition {} finished", i);
                     Ok(())
-                })?;
+                })
+            })?;
             Ok(())
         })?;
         debug!("Writing finished");
```

**File**: `connectorx/src/arrow_batch_iter.rs` (modified, +64/-62)
```diff
@@ -6,12 +6,12 @@ use log::debug;
 use rayon::prelude::*;
 use std::marker::PhantomData;
 
-/// Set the number of threads in rayon's global thread pool. Panics if the global pool was already built.
+/// Set how many threads read partitions in parallel, for reads started afterwards.
+///
+/// ConnectorX reads on its own rayon pool rather than rayon's global one (see
+/// [`crate::thread_pool`]), so this sets that pool's size. It no longer panics when called twice.
 pub fn set_global_num_thread(num: usize) {
-    rayon::ThreadPoolBuilder::new()
-        .num_threads(num)
-        .build_global()
-        .unwrap();
+    crate::thread_pool::set_num_threads(num);
 }
 
 /// The iterator that returns arrow in `RecordBatch`
@@ -94,72 +94,74 @@ where
             // channel (see `ArrowPartitionWriter::send_error`), so the consumer
             // learns about it without joining this thread. `Err(())` only tells
             // rayon to stop scheduling the remaining partitions.
-            let _ = dst_partitions
-                .into_par_iter()
-                .zip_eq(src_partitions)
-                .enumerate()
-                .try_for_each(|(i, (mut dst, mut src))| -> Result<(), ()> {
-                    let mut parser = match src.parser() {
-                        Ok(parser) => parser,
-                        Err(e) => {
-                            dst.send_error(TP::Error::from(e).into());
-                            return Err(());
-                        }
-                    };
+            let _ = crate::thread_pool::install(|| {
+                dst_partitions
+                    .into_par_iter()
+                    .zip_eq(src_partitions)
+                    .enumerate()
+                    .try_for_each(|(i, (mut dst, mut src))| -> Result<(), ()> {
+                        let mut parser = match src.parser() {
+                            Ok(parser) => parser,
+                            Err(e) => {
+                                dst.send_error(TP::Error::from(e).into());
+                                return Err(());
+                            }
+                        };
 
-                    let result = (|| -> Result<(), TP::Error> {
-                        match dorder {
-                            DataOrder::RowMajor => loop {
-                                let (n, is_last) = parser.fetch_next()?;
-                                dst.aquire_row(n)?;
-                                for _ in 0..n {
+                        let result = (|| -> Result<(), TP::Error> {
+                            match dorder {
+                                DataOrder::RowMajor => loop {
+                                    let (n, is_last) = parser.fetch_next()?;
+                                    dst.aquire_row(n)?;
+                                    for _ in 0..n {
+                                        #[allow(clippy::needless_range_loop)]
+                                        for col in 0..dst.ncols() {
+                                            {
+                                                let (s1, s2) = schemas[col];
+                                                TP::process(s1, s2, &mut parser, &mut dst)?;
+                                            }
+                                        }
+                                    }
+                                    if is_last {
+                                        break;
+                                    }
+                                },
+                                DataOrder::ColumnMajor => loop {
+                                    let (n, is_last) = parser.fetch_next()?;
+                                    dst.aquire_row(n)?;
                                     #[allow(clippy::needless_range_loop)]
                                     for col in 0..dst.ncols() {
-                                        {
-                                            let (s1, s2) = schemas[col];
-                                            TP::process(s1, s2, &mut parser, &mut dst)?;
+                                        for _ in 0..n {
+                                            {
+                                                let (s1, s2) = schemas[col];
+                                                TP::process(s1, s2, &mut parser, &mut dst)?;
+                                            }
                                         }
                                     }
-                                }
-                                if is_last {
-                                    break;
-                                }
-                            },
-                            DataOrder::ColumnMajor => loop {
-                                let (n, is_last) = parser.fetch_next()?;
-                                dst.aquire_row(n)?;
-                                #[allow(clippy::needless_range_loop)]
-                                for col in 0..dst.ncols() {
-                      
```

**File**: `connectorx/src/dispatcher.rs` (modified, +64/-60)
```diff
@@ -87,9 +87,11 @@ where
         if self.dst.needs_count() && total_rows.is_none() {
             debug!("Manually count rows of each partitioned query and sum up");
             // run queries
-            src_partitions
-                .par_iter_mut()
-                .try_for_each(|partition| -> Result<(), S::Error> { partition.result_rows() })?;
+            crate::thread_pool::install(|| {
+                src_partitions
+                    .par_iter_mut()
+                    .try_for_each(|partition| -> Result<(), S::Error> { partition.result_rows() })
+            })?;
 
             // get number of row of each partition from the source
             let part_rows: Vec<usize> = src_partitions
@@ -135,68 +137,70 @@ where
             .collect();
 
         debug!("Start writing");
-        // parse and write
-        dst_partitions
-            .into_par_iter()
-            .zip_eq(src_partitions)
-            .enumerate()
-            .try_for_each(|(i, (mut dst, mut src))| -> Result<(), TP::Error> {
-                #[cfg(feature = "fptr")]
-                let f: Vec<_> = src_schema
-                    .iter()
-                    .zip_eq(&dst_schema)
-                    .map(|(&src_ty, &dst_ty)| TP::processor(src_ty, dst_ty))
-                    .collect::<CXResult<Vec<_>>>()?;
-
-                let mut parser = src.parser()?;
-
-                match dorder {
-                    DataOrder::RowMajor => loop {
-                        let (n, is_last) = parser.fetch_next()?;
-                        dst.aquire_row(n)?;
-                        for _ in 0..n {
+        // parse and write, on ConnectorX's own pool (see `crate::thread_pool`)
+        crate::thread_pool::install(|| {
+            dst_partitions
+                .into_par_iter()
+                .zip_eq(src_partitions)
+                .enumerate()
+                .try_for_each(|(i, (mut dst, mut src))| -> Result<(), TP::Error> {
+                    #[cfg(feature = "fptr")]
+                    let f: Vec<_> = src_schema
+                        .iter()
+                        .zip_eq(&dst_schema)
+                        .map(|(&src_ty, &dst_ty)| TP::processor(src_ty, dst_ty))
+                        .collect::<CXResult<Vec<_>>>()?;
+
+                    let mut parser = src.parser()?;
+
+                    match dorder {
+                        DataOrder::RowMajor => loop {
+                            let (n, is_last) = parser.fetch_next()?;
+                            dst.aquire_row(n)?;
+                            for _ in 0..n {
+                                #[allow(clippy::needless_range_loop)]
+                                for col in 0..dst.ncols() {
+                                    #[cfg(feature = "fptr")]
+                                    f[col](&mut parser, &mut dst)?;
+
+                                    #[cfg(feature = "branch")]
+                                    {
+                                        let (s1, s2) = schemas[col];
+                                        TP::process(s1, s2, &mut parser, &mut dst)?;
+                                    }
+                                }
+                            }
+                            if is_last {
+                                break;
+                            }
+                        },
+                        DataOrder::ColumnMajor => loop {
+                            let (n, is_last) = parser.fetch_next()?;
+                            dst.aquire_row(n)?;
                             #[allow(clippy::needless_range_loop)]
                             for col in 0..dst.ncols() {
-                                #[cfg(feature = "fptr")]
-                                f[col](&mut parser, &mut dst)?;
-
-                                #[cfg(feature = "branch")]
-                                {
-                                    let (s1, s2) = schemas[col];
-                                    TP::process(s1, s2, &mut parser, &mut dst)?;
+                                for _ in 0..n {
+                                    #[cfg(feature = "fptr")]
+                                    f[col](&mut parser, &mut dst)?;
+                                    #[cfg(feature = "branch")]
+                                    {
+                                        let (s1, s2) = schemas[col];
+                                        TP::process(s1, s2, &mut parser, &mut dst)?;
+                                    }
                                 }
                             }
-                        }
-                        if is_last {
-                            break;
-                        }
-                    },
-                    DataOrder::ColumnMajor => loop {
-                        let (n, is_last) = parser.fetch_next()?;
-                        dst.aquire_row(n)?;
-                        #[allow(clippy::needless_range_loop)]
-                        for col in 0..dst.ncols() {
-              
```

**File**: `connectorx/src/fed_dispatcher.rs` (modified, +29/-27)
```diff
@@ -34,36 +34,38 @@ pub fn run(
 
     debug!("fetch queries from remote");
     let (sender, receiver) = channel();
-    fed_plan.into_par_iter().enumerate().try_for_each_with(
-        sender,
-        |s, (i, p)| -> Result<(), ConnectorXOutError> {
-            match p.db_name.as_str() {
-                "LOCAL" => {
-                    s.send((p.sql, None)).expect("send error local");
-                }
-                _ => {
-                    debug!("start query {}: {}", i, p.sql);
-                    let mut queries = vec![];
-                    p.sql.split(';').for_each(|ss| {
-                        queries.push(CXQuery::naked(ss));
-                    });
-                    let source_conn = &db_conn_map[p.db_name.as_str()]
-                        .conn_str_info
-                        .as_ref()
-                        .unwrap();
+    crate::thread_pool::install(|| {
+        fed_plan.into_par_iter().enumerate().try_for_each_with(
+            sender,
+            |s, (i, p)| -> Result<(), ConnectorXOutError> {
+                match p.db_name.as_str() {
+                    "LOCAL" => {
+                        s.send((p.sql, None)).expect("send error local");
+                    }
+                    _ => {
+                        debug!("start query {}: {}", i, p.sql);
+                        let mut queries = vec![];
+                        p.sql.split(';').for_each(|ss| {
+                            queries.push(CXQuery::naked(ss));
+                        });
+                        let source_conn = &db_conn_map[p.db_name.as_str()]
+                            .conn_str_info
+                            .as_ref()
+                            .unwrap();
 
-                    let destination = get_arrow(source_conn, None, queries.as_slice(), None)?;
-                    let rbs = destination.arrow()?;
+                        let destination = get_arrow(source_conn, None, queries.as_slice(), None)?;
+                        let rbs = destination.arrow()?;
 
-                    let provider = MemTable::try_new(rbs[0].schema(), vec![rbs])?;
-                    s.send((p.db_alias, Some(Arc::new(provider))))
-                        .unwrap_or_else(|_| panic!("send error {}", i));
-                    debug!("query {} finished", i);
+                        let provider = MemTable::try_new(rbs[0].schema(), vec![rbs])?;
+                        s.send((p.db_alias, Some(Arc::new(provider))))
+                            .unwrap_or_else(|_| panic!("send error {}", i));
+                        debug!("query {} finished", i);
+                    }
                 }
-            }
-            Ok(())
-        },
-    )?;
+                Ok(())
+            },
+        )
+    })?;
 
     let ctx = SessionContext::new();
     let mut alias_names: Vec<String> = vec![];
```

**File**: `connectorx/src/lib.rs` (modified, +1/-0)
```diff
@@ -180,6 +180,7 @@ pub mod source_router;
 pub mod sources;
 #[doc(hidden)]
 pub mod sql;
+pub mod thread_pool;
 pub mod transports;
 #[doc(hidden)]
 pub mod utils;
```

**File**: `connectorx/src/sources/pool.rs` (modified, +11/-10)
```diff
@@ -1,30 +1,31 @@
 //! Shared settings for the r2d2 connection pools of the blocking sources.
 
+use crate::thread_pool::PerProcess;
 use r2d2::ManageConnection;
 use scheduled_thread_pool::ScheduledThreadPool;
-use std::sync::{Arc, OnceLock};
+use std::sync::Arc;
 
 /// The worker threads every r2d2 pool hands its connection jobs to.
 ///
 /// Without this, each pool, and so each `read_sql` call, spawns three threads of its own. They
 /// exit only after the pool is dropped, so calling `read_sql` in a tight loop could pile up
 /// threads until spawning one failed and `scheduled-thread-pool` panicked with `WouldBlock`
 /// ("Resource temporarily unavailable", #421).
+///
+/// One per process: a forked child gets its own, since the parent's threads don't exist there
+/// and r2d2 would wait for them to open connections (#123).
 fn shared_thread_pool() -> Arc<ScheduledThreadPool> {
-    static POOL: OnceLock<Arc<ScheduledThreadPool>> = OnceLock::new();
-    POOL.get_or_init(|| {
+    static POOL: PerProcess<ScheduledThreadPool> = PerProcess::new();
+    POOL.get(|| {
         let threads = std::thread::available_parallelism()
             .map(usize::from)
             .unwrap_or(1)
             .max(3);
-        Arc::new(
-            ScheduledThreadPool::builder()
-                .num_threads(threads)
-                .thread_name_pattern("cx-r2d2-worker-{}")
-                .build(),
-        )
+        ScheduledThreadPool::builder()
+            .num_threads(threads)
+            .thread_name_pattern("cx-r2d2-worker-{}")
+            .build()
     })
-    .clone()
 }
 
 /// An r2d2 pool builder for a source: up to `max_size` connections, on the shared worker threads.
```

---

### Incident Patch 2: `549e423b` (2026-12-21)
**Commit Message**: Merge pull request #1246 from tschm/fix/fork-safe-pools

fix: rebuild ConnectorX's thread pools in forked child processes

**File**: `connectorx-python/connectorx/tests/mssql-test.sql` (removed, +0/-78)
```diff
@@ -1,78 +0,0 @@
-DROP TABLE IF EXISTS test_table;
-
-CREATE TABLE test_table(
-    test_int INTEGER NOT NULL,
-    test_nullint INTEGER,
-    test_str VARCHAR(128),
-    test_float FLOAT(53),
-    test_bool BIT
-);
-
-
-INSERT INTO test_table VALUES (1, 3, 'str1', NULL, 1);
-INSERT INTO test_table VALUES (2, NULL, 'str2', 2.2, 0);
-INSERT INTO test_table VALUES (0, 5, 'a', 3.1, NULL);
-INSERT INTO test_table VALUES (3, 7, 'b', 3, 0);
-INSERT INTO test_table VALUES (4, 9, 'c', 7.8, NULL);
-INSERT INTO test_table VALUES (1314, 2, NULL, -10, 1);
-
-DROP TABLE IF EXISTS test_str;
-CREATE TABLE test_str(
-    id INTEGER NOT NULL,
-    test_language NVARCHAR(max),
-    test_hello NVARCHAR(max),
-);
-
-INSERT INTO test_str VALUES (0, N'English', N'Hello');
-INSERT INTO test_str VALUES (1, N'中文', N'你好');
-INSERT INTO test_str VALUES (2, N'日本語', N'こんにちは');
-INSERT INTO test_str VALUES (3, N'русский', N'Здра́вствуйте');
-INSERT INTO test_str VALUES (4, N'Emoji', N'😁😂😜');
-INSERT INTO test_str VALUES (5, N'Latin1', N'¥§¤®ð');
-INSERT INTO test_str VALUES (6, N'Extra', N'y̆');
-INSERT INTO test_str VALUES (7, N'Mixed', N'Ha好ち😁ðy̆');
-INSERT INTO test_str VALUES (8, N'', NULL);
-
-
-DROP TABLE IF EXISTS test_types;
-
-CREATE TABLE test_types(
-    test_int1 TINYINT,
-​    test_int2 SMALLINT,
-​    test_int4 INT,
-​    test_int8 BIGINT,
-​    test_float24 REAL,
-​    test_float53 DOUBLE PRECISION,
-​    test_floatn FLOAT(18),
-    test_date DATE,
-    test_time TIME,
-    test_datetime DATETIMEOFFSET,
-    test_smalldatetime SMALLDATETIME,
-​    test_naivedatetime DATETIME,
-​    test_naivedatetime2 DATETIME2,
-    test_new_decimal NUMERIC(5, 2),
-    test_decimal DECIMAL,
-    test_varchar VARCHAR(15),
-    test_char CHAR(10),
-    test_varbinary VARBINARY(10),
-    test_binary BINARY(5),
-    test_nchar NCHAR(4),
-    test_text TEXT,
-    test_ntext NTEXT,
-    test_uuid UNIQUEIDENTIFIER,
-    test_money MONEY,
-    test_smallmoney SMALLMONEY
-);
-
-INSERT INTO test_types VALUES (0, -32768, -2147483648, -9223372036854775808, NULL, NULL, NULL, '1999-07-25', '00:00:00', NULL, '1990-01-01 10:00:00', '1753-01-01 12:00:00', '1900-01-01 12:00:00.12345', 1.1, 1, NULL, NULL, NULL, NULL, '1234', 'text', 'ntext', '86b494cc-96b2-11eb-9298-3e22fbb9fe9d', NULL, NULL);
-INSERT INTO test_types VALUES (255, 32767, 2147483647, 9223372036854775807, -1.18E-38, -2.23E-308, 0, NULL, '23:59:59', '2020-12-31 23:59:59 +00:00', NULL, '2038-12-31 01:00:00', NULl, 2.2, 2, 'varchar2', 'char2', CONVERT(VARBINARY(10), '1234'), CONVERT(BINARY(5), '12'), NULL, 't', 'nt', NULL, 922337203685477.5807, 214748.3647);
-INSERT INTO test_types VALUES (NULL, NULL, NULL, NULL, 3.40E+38, 1.79E+308, 123.1234567, '9999-12-31', NULL, '2021-01-28 12:30:30 +01:00', '2079-06-05 23:00:00', NULL, '9999-12-31 14:30:30.54321', NULL, NULL, 'varchar3', 'char3', CONVERT(VARBINARY(10), ''), CONVERT(BINARY(5), ''), '12', NULL, NULL, '86b49b84-96b2-11eb-9298-3e22fbb9fe9d', -922337203685477.5808, -214748.3648);
-
-GO
-
-CREATE FUNCTION increment(@val int)  
-RETURNS int   
-AS   
-BEGIN  
-    RETURN @val + 1;  
-END;
\ No newline at end of file
```

**File**: `connectorx-python/connectorx/tests/test_fork.py` (added, +54/-0)
```diff
@@ -0,0 +1,54 @@
+"""read_sql in processes forked after the parent used ConnectorX (#123, #814).
+
+A forked child inherits ConnectorX's thread pools without their threads. Before the pools were
+rebuilt per process, any read in such a child waited for them forever.
+"""
+
+import multiprocessing as mp
+import sqlite3
+import sys
+import warnings
+from pathlib import Path
+
+import pytest
+
+from .. import read_sql
+
+pytestmark = pytest.mark.skipif(
+    sys.platform == "win32", reason="fork is not available on Windows"
+)
+
+
+@pytest.fixture(scope="module")
+def sqlite_url(tmp_path_factory: pytest.TempPathFactory) -> str:
+    db = tmp_path_factory.mktemp("fork") / "t.db"
+    conn = sqlite3.connect(db)
+    conn.execute("CREATE TABLE t (id INTEGER, v TEXT)")
+    conn.executemany("INSERT INTO t VALUES (?, ?)", [(i, str(i)) for i in range(1000)])
+    conn.commit()
+    conn.close()
+    return "sqlite://" + str(Path(db))
+
+
+def _read(args: tuple[str, str, int]) -> int:
+    url, return_type, partitions = args
+    kwargs = {"partition_on": "id", "partition_num": partitions} if partitions > 1 else {}
+    return len(read_sql(url, "SELECT * FROM t", return_type=return_type, **kwargs))
+
+
+# Not "polars": Polars' own thread pool doesn't survive a fork either, with or without
+# ConnectorX, and Polars recommends the "spawn" start method.
+@pytest.mark.parametrize("return_type", ["arrow", "pandas"])
+@pytest.mark.parametrize("partitions", [1, 2])
+def test_read_sql_in_forked_children(
+    sqlite_url: str, return_type: str, partitions: int
+) -> None:
+    args = (sqlite_url, return_type, partitions)
+    assert _read(args) == 1000  # starts ConnectorX's pools in the parent
+    with warnings.catch_warnings():
+        # Python 3.12+ warns that forking a multi-threaded process may deadlock: the very
+        # case this test checks ConnectorX handles.
+        warnings.simplefilter("ignore", DeprecationWarning)
+        with mp.get_context("fork").Pool(2) as pool:
+            result = pool.map_async(_read, [args] * 4)
+            assert result.get(timeout=60) == [1000] * 4
```

**File**: `connectorx-python/src/pandas/dispatcher.rs` (modified, +9/-5)
```diff
@@ -76,9 +76,11 @@ where
         if self.dst.needs_count() && total_rows.is_none() {
             debug!("Manually count rows of each partitioned query and sum up");
             // run queries
-            src_partitions
-                .par_iter_mut()
-                .try_for_each(|partition| -> Result<(), S::Error> { partition.result_rows() })?;
+            connectorx::thread_pool::install(|| {
+                src_partitions
+                    .par_iter_mut()
+                    .try_for_each(|partition| -> Result<(), S::Error> { partition.result_rows() })
+            })?;
 
             // get number of row of each partition from the source
             let part_rows: Vec<usize> = src_partitions
@@ -114,7 +116,8 @@ where
 
         // release GIL
         py.detach(move || -> Result<(), TP::Error> {
-            // parse and write
+            // parse and write, on ConnectorX's own pool (see `connectorx::thread_pool`)
+            connectorx::thread_pool::install(|| {
             dst_partitions
                 .into_par_iter()
                 .zip_eq(src_partitions)
@@ -175,7 +178,8 @@ where
                     dst.finalize()?;
                     debug!("Partition {} finished", i);
                     Ok(())
-                })?;
+                })
+            })?;
             Ok(())
         })?;
         debug!("Writing finished");
```

**File**: `connectorx/src/arrow_batch_iter.rs` (modified, +64/-62)
```diff
@@ -6,12 +6,12 @@ use log::debug;
 use rayon::prelude::*;
 use std::marker::PhantomData;
 
-/// Set the number of threads in rayon's global thread pool. Panics if the global pool was already built.
+/// Set how many threads read partitions in parallel, for reads started afterwards.
+///
+/// ConnectorX reads on its own rayon pool rather than rayon's global one (see
+/// [`crate::thread_pool`]), so this sets that pool's size. It no longer panics when called twice.
 pub fn set_global_num_thread(num: usize) {
-    rayon::ThreadPoolBuilder::new()
-        .num_threads(num)
-        .build_global()
-        .unwrap();
+    crate::thread_pool::set_num_threads(num);
 }
 
 /// The iterator that returns arrow in `RecordBatch`
@@ -94,72 +94,74 @@ where
             // channel (see `ArrowPartitionWriter::send_error`), so the consumer
             // learns about it without joining this thread. `Err(())` only tells
             // rayon to stop scheduling the remaining partitions.
-            let _ = dst_partitions
-                .into_par_iter()
-                .zip_eq(src_partitions)
-                .enumerate()
-                .try_for_each(|(i, (mut dst, mut src))| -> Result<(), ()> {
-                    let mut parser = match src.parser() {
-                        Ok(parser) => parser,
-                        Err(e) => {
-                            dst.send_error(TP::Error::from(e).into());
-                            return Err(());
-                        }
-                    };
+            let _ = crate::thread_pool::install(|| {
+                dst_partitions
+                    .into_par_iter()
+                    .zip_eq(src_partitions)
+                    .enumerate()
+                    .try_for_each(|(i, (mut dst, mut src))| -> Result<(), ()> {
+                        let mut parser = match src.parser() {
+                            Ok(parser) => parser,
+                            Err(e) => {
+                                dst.send_error(TP::Error::from(e).into());
+                                return Err(());
+                            }
+                        };
 
-                    let result = (|| -> Result<(), TP::Error> {
-                        match dorder {
-                            DataOrder::RowMajor => loop {
-                                let (n, is_last) = parser.fetch_next()?;
-                                dst.aquire_row(n)?;
-                                for _ in 0..n {
+                        let result = (|| -> Result<(), TP::Error> {
+                            match dorder {
+                                DataOrder::RowMajor => loop {
+                                    let (n, is_last) = parser.fetch_next()?;
+                                    dst.aquire_row(n)?;
+                                    for _ in 0..n {
+                                        #[allow(clippy::needless_range_loop)]
+                                        for col in 0..dst.ncols() {
+                                            {
+                                                let (s1, s2) = schemas[col];
+                                                TP::process(s1, s2, &mut parser, &mut dst)?;
+                                            }
+                                        }
+                                    }
+                                    if is_last {
+                                        break;
+                                    }
+                                },
+                                DataOrder::ColumnMajor => loop {
+                                    let (n, is_last) = parser.fetch_next()?;
+                                    dst.aquire_row(n)?;
                                     #[allow(clippy::needless_range_loop)]
                                     for col in 0..dst.ncols() {
-                                        {
-                                            let (s1, s2) = schemas[col];
-                                            TP::process(s1, s2, &mut parser, &mut dst)?;
+                                        for _ in 0..n {
+                                            {
+                                                let (s1, s2) = schemas[col];
+                                                TP::process(s1, s2, &mut parser, &mut dst)?;
+                                            }
                                         }
                                     }
-                                }
-                                if is_last {
-                                    break;
-                                }
-                            },
-                            DataOrder::ColumnMajor => loop {
-                                let (n, is_last) = parser.fetch_next()?;
-                                dst.aquire_row(n)?;
-                                #[allow(clippy::needless_range_loop)]
-                                for col in 0..dst.ncols() {
-                      
```

**File**: `connectorx/src/dispatcher.rs` (modified, +64/-60)
```diff
@@ -87,9 +87,11 @@ where
         if self.dst.needs_count() && total_rows.is_none() {
             debug!("Manually count rows of each partitioned query and sum up");
             // run queries
-            src_partitions
-                .par_iter_mut()
-                .try_for_each(|partition| -> Result<(), S::Error> { partition.result_rows() })?;
+            crate::thread_pool::install(|| {
+                src_partitions
+                    .par_iter_mut()
+                    .try_for_each(|partition| -> Result<(), S::Error> { partition.result_rows() })
+            })?;
 
             // get number of row of each partition from the source
             let part_rows: Vec<usize> = src_partitions
@@ -135,68 +137,70 @@ where
             .collect();
 
         debug!("Start writing");
-        // parse and write
-        dst_partitions
-            .into_par_iter()
-            .zip_eq(src_partitions)
-            .enumerate()
-            .try_for_each(|(i, (mut dst, mut src))| -> Result<(), TP::Error> {
-                #[cfg(feature = "fptr")]
-                let f: Vec<_> = src_schema
-                    .iter()
-                    .zip_eq(&dst_schema)
-                    .map(|(&src_ty, &dst_ty)| TP::processor(src_ty, dst_ty))
-                    .collect::<CXResult<Vec<_>>>()?;
-
-                let mut parser = src.parser()?;
-
-                match dorder {
-                    DataOrder::RowMajor => loop {
-                        let (n, is_last) = parser.fetch_next()?;
-                        dst.aquire_row(n)?;
-                        for _ in 0..n {
+        // parse and write, on ConnectorX's own pool (see `crate::thread_pool`)
+        crate::thread_pool::install(|| {
+            dst_partitions
+                .into_par_iter()
+                .zip_eq(src_partitions)
+                .enumerate()
+                .try_for_each(|(i, (mut dst, mut src))| -> Result<(), TP::Error> {
+                    #[cfg(feature = "fptr")]
+                    let f: Vec<_> = src_schema
+                        .iter()
+                        .zip_eq(&dst_schema)
+                        .map(|(&src_ty, &dst_ty)| TP::processor(src_ty, dst_ty))
+                        .collect::<CXResult<Vec<_>>>()?;
+
+                    let mut parser = src.parser()?;
+
+                    match dorder {
+                        DataOrder::RowMajor => loop {
+                            let (n, is_last) = parser.fetch_next()?;
+                            dst.aquire_row(n)?;
+                            for _ in 0..n {
+                                #[allow(clippy::needless_range_loop)]
+                                for col in 0..dst.ncols() {
+                                    #[cfg(feature = "fptr")]
+                                    f[col](&mut parser, &mut dst)?;
+
+                                    #[cfg(feature = "branch")]
+                                    {
+                                        let (s1, s2) = schemas[col];
+                                        TP::process(s1, s2, &mut parser, &mut dst)?;
+                                    }
+                                }
+                            }
+                            if is_last {
+                                break;
+                            }
+                        },
+                        DataOrder::ColumnMajor => loop {
+                            let (n, is_last) = parser.fetch_next()?;
+                            dst.aquire_row(n)?;
                             #[allow(clippy::needless_range_loop)]
                             for col in 0..dst.ncols() {
-                                #[cfg(feature = "fptr")]
-                                f[col](&mut parser, &mut dst)?;
-
-                                #[cfg(feature = "branch")]
-                                {
-                                    let (s1, s2) = schemas[col];
-                                    TP::process(s1, s2, &mut parser, &mut dst)?;
+                                for _ in 0..n {
+                                    #[cfg(feature = "fptr")]
+                                    f[col](&mut parser, &mut dst)?;
+                                    #[cfg(feature = "branch")]
+                                    {
+                                        let (s1, s2) = schemas[col];
+                                        TP::process(s1, s2, &mut parser, &mut dst)?;
+                                    }
                                 }
                             }
-                        }
-                        if is_last {
-                            break;
-                        }
-                    },
-                    DataOrder::ColumnMajor => loop {
-                        let (n, is_last) = parser.fetch_next()?;
-                        dst.aquire_row(n)?;
-                        #[allow(clippy::needless_range_loop)]
-                        for col in 0..dst.ncols() {
-              
```

**File**: `connectorx/src/fed_dispatcher.rs` (modified, +29/-27)
```diff
@@ -34,36 +34,38 @@ pub fn run(
 
     debug!("fetch queries from remote");
     let (sender, receiver) = channel();
-    fed_plan.into_par_iter().enumerate().try_for_each_with(
-        sender,
-        |s, (i, p)| -> Result<(), ConnectorXOutError> {
-            match p.db_name.as_str() {
-                "LOCAL" => {
-                    s.send((p.sql, None)).expect("send error local");
-                }
-                _ => {
-                    debug!("start query {}: {}", i, p.sql);
-                    let mut queries = vec![];
-                    p.sql.split(';').for_each(|ss| {
-                        queries.push(CXQuery::naked(ss));
-                    });
-                    let source_conn = &db_conn_map[p.db_name.as_str()]
-                        .conn_str_info
-                        .as_ref()
-                        .unwrap();
+    crate::thread_pool::install(|| {
+        fed_plan.into_par_iter().enumerate().try_for_each_with(
+            sender,
+            |s, (i, p)| -> Result<(), ConnectorXOutError> {
+                match p.db_name.as_str() {
+                    "LOCAL" => {
+                        s.send((p.sql, None)).expect("send error local");
+                    }
+                    _ => {
+                        debug!("start query {}: {}", i, p.sql);
+                        let mut queries = vec![];
+                        p.sql.split(';').for_each(|ss| {
+                            queries.push(CXQuery::naked(ss));
+                        });
+                        let source_conn = &db_conn_map[p.db_name.as_str()]
+                            .conn_str_info
+                            .as_ref()
+                            .unwrap();
 
-                    let destination = get_arrow(source_conn, None, queries.as_slice(), None)?;
-                    let rbs = destination.arrow()?;
+                        let destination = get_arrow(source_conn, None, queries.as_slice(), None)?;
+                        let rbs = destination.arrow()?;
 
-                    let provider = MemTable::try_new(rbs[0].schema(), vec![rbs])?;
-                    s.send((p.db_alias, Some(Arc::new(provider))))
-                        .unwrap_or_else(|_| panic!("send error {}", i));
-                    debug!("query {} finished", i);
+                        let provider = MemTable::try_new(rbs[0].schema(), vec![rbs])?;
+                        s.send((p.db_alias, Some(Arc::new(provider))))
+                            .unwrap_or_else(|_| panic!("send error {}", i));
+                        debug!("query {} finished", i);
+                    }
                 }
-            }
-            Ok(())
-        },
-    )?;
+                Ok(())
+            },
+        )
+    })?;
 
     let ctx = SessionContext::new();
     let mut alias_names: Vec<String> = vec![];
```

**File**: `connectorx/src/lib.rs` (modified, +1/-0)
```diff
@@ -180,6 +180,7 @@ pub mod source_router;
 pub mod sources;
 #[doc(hidden)]
 pub mod sql;
+pub mod thread_pool;
 pub mod transports;
 #[doc(hidden)]
 pub mod utils;
```

**File**: `connectorx/src/sources/pool.rs` (modified, +11/-10)
```diff
@@ -1,30 +1,31 @@
 //! Shared settings for the r2d2 connection pools of the blocking sources.
 
+use crate::thread_pool::PerProcess;
 use r2d2::ManageConnection;
 use scheduled_thread_pool::ScheduledThreadPool;
-use std::sync::{Arc, OnceLock};
+use std::sync::Arc;
 
 /// The worker threads every r2d2 pool hands its connection jobs to.
 ///
 /// Without this, each pool, and so each `read_sql` call, spawns three threads of its own. They
 /// exit only after the pool is dropped, so calling `read_sql` in a tight loop could pile up
 /// threads until spawning one failed and `scheduled-thread-pool` panicked with `WouldBlock`
 /// ("Resource temporarily unavailable", #421).
+///
+/// One per process: a forked child gets its own, since the parent's threads don't exist there
+/// and r2d2 would wait for them to open connections (#123).
 fn shared_thread_pool() -> Arc<ScheduledThreadPool> {
-    static POOL: OnceLock<Arc<ScheduledThreadPool>> = OnceLock::new();
-    POOL.get_or_init(|| {
+    static POOL: PerProcess<ScheduledThreadPool> = PerProcess::new();
+    POOL.get(|| {
         let threads = std::thread::available_parallelism()
             .map(usize::from)
             .unwrap_or(1)
             .max(3);
-        Arc::new(
-            ScheduledThreadPool::builder()
-                .num_threads(threads)
-                .thread_name_pattern("cx-r2d2-worker-{}")
-                .build(),
-        )
+        ScheduledThreadPool::builder()
+            .num_threads(threads)
+            .thread_name_pattern("cx-r2d2-worker-{}")
+            .build()
     })
-    .clone()
 }
 
 /// An r2d2 pool builder for a source: up to `max_size` connections, on the shared worker threads.
```

---

### Incident Patch 3: `5525c21c` (2026-12-21)
**Commit Message**: Merge pull request #1229 from tschm/fix/pandas-fixes

fix(pandas): GIL lock order, row bounds, out-of-range datetimes, PyASCIIObject layout check, MySQL uint64

**File**: `connectorx-python/connectorx/tests/test_mysql.py` (modified, +33/-6)
```diff
@@ -305,7 +305,7 @@ def test_mysql_types_binary(mysql_url: str) -> None:
             "test_int24_unsigned": pd.Series([None, 16777215, 0], dtype="Int64"),
             "test_long_unsigned": pd.Series([None, 4294967295, 0], dtype="Int64"),
             "test_longlong_unsigned": pd.Series(
-                [None, 18446744070000001024.0, 0.0], dtype="float"
+                [None, 18446744073709551615, 0], dtype="UInt64"
             ),
             "test_long_notnull": pd.Series([1, 2147483647, -2147483648], dtype="int64"),
             "test_short_unsigned_notnull": pd.Series([1, 65535, 0], dtype="int64"),
@@ -385,7 +385,7 @@ def test_mysql_types_text(mysql_url: str) -> None:
             "test_int24_unsigned": pd.Series([None, 16777215, 0], dtype="Int64"),
             "test_long_unsigned": pd.Series([None, 4294967295, 0], dtype="Int64"),
             "test_longlong_unsigned": pd.Series(
-                [None, 18446744070000001024.0, 0.0], dtype="float"
+                [None, 18446744073709551615, 0], dtype="UInt64"
             ),
             "test_long_notnull": pd.Series([1, 2147483647, -2147483648], dtype="int64"),
             "test_short_unsigned_notnull": pd.Series([1, 65535, 0], dtype="int64"),
@@ -431,6 +431,33 @@ def test_mysql_types_text(mysql_url: str) -> None:
     assert_frame_equal(df, expected, check_names=True)
 
 
+@pytest.mark.parametrize("protocol", ["binary", "text"])
+@pytest.mark.parametrize("partition", [False, True])
+def test_mysql_bigint_unsigned_not_null(mysql_url: str, protocol: str, partition: bool) -> None:
+    # COALESCE with a non-NULL fallback makes MySQL report the column NOT NULL, so this
+    # takes the plain numpy uint64 path rather than the masked UInt64 one.
+    query = (
+        "SELECT test_int, CAST(18446744073709551615 - COALESCE(test_int, 0) AS UNSIGNED)"
+        " AS test_u64 FROM test_table"
+    )
+    kwargs = (
+        {"partition_on": "test_int", "partition_range": (0, 10), "partition_num": 3}
+        if partition
+        else {}
+    )
+    df = read_sql(mysql_url, query, protocol=protocol, **kwargs)
+    df.sort_values(by="test_int", inplace=True, ignore_index=True)
+    expected = pd.DataFrame(
+        data={
+            "test_int": pd.Series([1, 2, 3, 4, 5, 6], dtype="Int64"),
+            "test_u64": pd.Series(
+                [18446744073709551615 - i for i in range(1, 7)], dtype="uint64"
+            ),
+        },
+    )
+    assert_frame_equal(df, expected, check_names=True)
+
+
 def test_empty_result(mysql_url: str) -> None:
     query = "SELECT * FROM test_table where test_int < -100"
     df = read_sql(mysql_url, query)
@@ -500,7 +527,7 @@ def test_mysql_single_pre_execution_queries(mysql_url: str) -> None:
     expected = pd.DataFrame(
         index=range(1),
         data={
-            "max_execution_time": pd.Series([2151], dtype="float64")
+            "max_execution_time": pd.Series([2151], dtype="UInt64")
         },
     )
     assert_frame_equal(df, expected, check_names=True)
@@ -516,8 +543,8 @@ def test_mysql_multiple_pre_execution_queries(mysql_url: str) -> None:
     expected = pd.DataFrame(
         index=range(1),
         data={
-            "max_execution_time": pd.Series([2151], dtype="float64"),
-            "wait_timeout": pd.Series([2252], dtype="float64")
+            "max_execution_time": pd.Series([2151], dtype="UInt64"),
+            "wait_timeout": pd.Series([2252], dtype="UInt64")
         },
     )
     assert_frame_equal(df, expected, check_names=True)
@@ -536,7 +563,7 @@ def test_mysql_partitioned_pre_execution_queries(mysql_url: str) -> None:
         index=range(2),
         data={
             "name": pd.Series(["max_execution_time", "wait_timeout"], dtype="object"),
-            "setting": pd.Series([2151, 2252], dtype="float64"),
+            "setting": pd.Series([2151, 2252], dtype="UInt64"),
         },
     ).sort_values(by=['name']).reset_index(drop=True)
 
```

**File**: `connectorx-python/connectorx/tests/test_oracle.py` (modified, +7/-0)
```diff
@@ -298,6 +298,13 @@ def test_oracle_types(oracle_url: str) -> None:
     assert_frame_equal(df, expected, check_names=True)
 
 
+def test_oracle_nano_timestamp_out_of_pandas_range(oracle_url: str) -> None:
+    # TIMESTAMP(9) maps to datetime64[ns], which ends in 2262; this used to panic (#886).
+    query = "SELECT CAST(TIMESTAMP '2300-01-01 00:00:00.123456789' AS TIMESTAMP(9)) AS TEST_TS FROM dual"
+    with pytest.raises(RuntimeError, match=r"datetime64\[ns\]"):
+        read_sql(oracle_url, query)
+
+
 def test_oracle_empty_result(oracle_url: str) -> None:
     query = "SELECT * FROM test_table where test_int < -100"
     df = read_sql(oracle_url, query)
```

**File**: `connectorx-python/src/pandas/destination.rs` (modified, +60/-1)
```diff
@@ -2,6 +2,7 @@ use super::{
     pandas_columns::{
         ArrayBlock, BooleanBlock, BytesBlock, DateTimeBlock, ExtractBlockFromBound, Float64Block,
         HasPandasColumn, Int64Block, PandasColumn, PandasColumnObject, PyBytes, StringBlock,
+        UInt64Block,
     },
     pystring::PyString,
     typesystem::{PandasArrayType, PandasBlockType, PandasTypeSystem},
@@ -160,6 +161,12 @@ impl<'py> PandasDestination<'py> {
                 PandasBlockType::Int64(false) => {
                     self.allocate_array::<i64>(py, dt, placement)?;
                 }
+                PandasBlockType::UInt64(true) => {
+                    self.allocate_masked_array::<u64>(py, dt, placement)?;
+                }
+                PandasBlockType::UInt64(false) => {
+                    self.allocate_array::<u64>(py, dt, placement)?;
+                }
                 PandasBlockType::Float64 => {
                     self.allocate_array::<f64>(py, dt, placement)?;
                 }
@@ -289,6 +296,17 @@ impl<'py> Destination for PandasDestination<'py> {
                             .collect()
                     }
                 }
+                PandasBlockType::UInt64(_) => {
+                    let ublock = UInt64Block::extract_block(buf)?;
+                    let ucols = ublock.split()?;
+                    for (&cid, ucol) in block.cids.iter().zip_eq(ucols) {
+                        partitioned_columns[cid] = ucol
+                            .partition(counts)
+                            .into_iter()
+                            .map(|c| Box::new(c) as _)
+                            .collect()
+                    }
+                }
                 PandasBlockType::String => {
                     let sblock = StringBlock::extract_block(buf)?;
                     let scols = sblock.split()?;
@@ -352,6 +370,7 @@ impl<'py> Destination for PandasDestination<'py> {
                 columns,
                 &self.schema[..],
                 Arc::clone(&glob_row),
+                self.nrow,
             ));
         }
 
@@ -368,20 +387,24 @@ pub struct PandasPartitionDestination<'py> {
     seq: usize,
     glob_row: Arc<AtomicUsize>,
     cur_row: usize,
+    /// Rows allocated in the pandas arrays, shared by all partitions.
+    nrow: usize,
 }
 
 impl<'py> PandasPartitionDestination<'py> {
     fn new(
         columns: Vec<Box<dyn PandasColumnObject + 'py>>,
         schema: &'py [PandasTypeSystem],
         glob_row: Arc<AtomicUsize>,
+        nrow: usize,
     ) -> Self {
         Self {
             columns,
             schema,
             seq: 0,
             glob_row,
             cur_row: 0,
+            nrow,
         }
     }
 
@@ -395,6 +418,21 @@ impl<'py> PandasPartitionDestination<'py> {
     }
 }
 
+/// Checks that rows `start..start + n` fit in the `nrow` rows allocated from the count query.
+///
+/// The pandas arrays are sized up front, so a source that returns more rows than it counted (the
+/// data changed between the count and the fetch, or the count query is wrong) would otherwise
+/// write past the end of the numpy buffers (#1116).
+#[throws(ConnectorXPythonError)]
+fn check_rows_fit(start: usize, n: usize, nrow: usize) {
+    if start.checked_add(n).is_none_or(|end| end > nrow) {
+        throw!(anyhow!(
+            "the source returned more rows than its count query reported ({nrow}); \
+             the data may have changed while it was read"
+        ));
+    }
+}
+
 impl<'py> DestinationPartition<'py> for PandasPartitionDestination<'py> {
     type TypeSystem = PandasTypeSystem;
     type Error = ConnectorXPythonError;
@@ -415,7 +453,9 @@ impl<'py> DestinationPartition<'py> for PandasPartitionDestination<'py> {
         if n == 0 {
             return self.cur_row;
         }
-        self.cur_row = self.glob_row.fetch_add(n, Ordering::Relaxed);
+        let start = self.glob_row.fetch_add(n, Ordering::Relaxed);
+        check_rows_fit(start, n, self.nrow)?;
+        self.cur_row = start;
         self.seq = 0;
         self.cur_row
     }
@@ -439,3 +479,22 @@ where
         column.write(value, row)
     }
 }
+
+#[cfg(test)]
+mod tests {
+    use super::check_rows_fit;
+
+    #[test]
+    fn rows_within_the_count_fit() {
+        assert!(check_rows_fit(0, 2, 2).is_ok());
+        assert!(check_rows_fit(1, 1, 2).is_ok());
+        assert!(check_rows_fit(2, 0, 2).is_ok());
+    }
+
+    #[test]
+    fn rows_past_the_count_are_an_error() {
+        assert!(check_rows_fit(2, 1, 2).is_err());
+        assert!(check_rows_fit(0, 3, 2).is_err());
+        assert!(check_rows_fit(usize::MAX, 1, 2).is_err());
+    }
+}
```

**File**: `connectorx-python/src/pandas/pandas_columns/datetime.rs` (modified, +83/-12)
```diff
@@ -68,29 +68,37 @@ impl PandasColumnObject for DateTimeColumn {
     }
 }
 
+/// Nanoseconds since the epoch, as a `datetime64[ns]` column stores them.
+///
+/// That covers only 1677-09-21 to 2262-04-11. A value outside it used to panic; it is now an
+/// error the caller can catch (#886).
+#[throws(ConnectorXPythonError)]
+fn to_nanos(val: DateTime<Utc>) -> i64 {
+    val.timestamp_nanos_opt().ok_or_else(|| {
+        anyhow!(
+            "datetime {val} is outside the range of pandas datetime64[ns] \
+             (1677-09-21 to 2262-04-11); return_type=\"arrow\" or \"polars\" keeps it"
+        )
+    })?
+}
+
 impl PandasColumn<DateTime<Utc>> for DateTimeColumn {
     #[throws(ConnectorXPythonError)]
     fn write(&mut self, val: DateTime<Utc>, row: usize) {
-        unsafe {
-            *self.data.add(row) = val
-                .timestamp_nanos_opt()
-                .unwrap_or_else(|| panic!("out of range DateTime"))
-        };
+        let nanos = to_nanos(val)?;
+        unsafe { *self.data.add(row) = nanos };
     }
 }
 
 impl PandasColumn<Option<DateTime<Utc>>> for DateTimeColumn {
     #[throws(ConnectorXPythonError)]
     fn write(&mut self, val: Option<DateTime<Utc>>, row: usize) {
         // numpy use i64::MIN as NaT
-        unsafe {
-            *self.data.add(row) = val
-                .map(|t| {
-                    t.timestamp_nanos_opt()
-                        .unwrap_or_else(|| panic!("out of range DateTime"))
-                })
-                .unwrap_or(i64::MIN);
+        let nanos = match val {
+            Some(t) => to_nanos(t)?,
+            None => i64::MIN,
         };
+        unsafe { *self.data.add(row) = nanos };
     }
 }
 
@@ -139,3 +147,66 @@ impl DateTimeColumn {
         partitions
     }
 }
+
+#[cfg(test)]
+mod tests {
+    use super::{to_nanos, DateTimeColumn};
+    use crate::pandas::pandas_columns::PandasColumn;
+    use crate::pandas::typesystem::DateTimeWrapperMicro;
+    use chrono::{DateTime, TimeZone, Utc};
+
+    #[test]
+    fn in_range_datetimes_convert() {
+        let t = Utc.with_ymd_and_hms(2021, 1, 28, 10, 30, 30).unwrap();
+        assert_eq!(to_nanos(t).unwrap(), 1_611_829_830_000_000_000);
+    }
+
+    #[test]
+    fn out_of_range_datetimes_are_errors() {
+        for year in [1, 1600, 2300, 9999] {
+            let t = Utc.with_ymd_and_hms(year, 1, 1, 0, 0, 0).unwrap();
+            let err = to_nanos(t).unwrap_err().to_string();
+            assert!(err.contains("datetime64[ns]"), "{err}");
+        }
+    }
+
+    /// Writes go through the same checks as `to_nanos`; a failed write leaves the slot untouched.
+    #[test]
+    fn writes_nanos_nat_and_rejects_out_of_range_values() {
+        let mut data = [0_i64; 4];
+        let mut col = DateTimeColumn {
+            data: data.as_mut_ptr(),
+        };
+        let t = Utc.with_ymd_and_hms(2021, 1, 28, 10, 30, 30).unwrap();
+        let far = Utc.with_ymd_and_hms(2300, 1, 1, 0, 0, 0).unwrap();
+
+        PandasColumn::<DateTime<Utc>>::write(&mut col, t, 0).unwrap();
+        PandasColumn::<Option<DateTime<Utc>>>::write(&mut col, None, 1).unwrap();
+        assert!(PandasColumn::<DateTime<Utc>>::write(&mut col, far, 2).is_err());
+        assert!(PandasColumn::<Option<DateTime<Utc>>>::write(&mut col, Some(far), 3).is_err());
+        assert_eq!(data, [1_611_829_830_000_000_000, i64::MIN, 0, 0]);
+    }
+
+    /// Microsecond writes (used for `datetime64[us]`) cover the whole chrono range.
+    #[test]
+    fn writes_micros_without_range_checks() {
+        let mut data = [0_i64; 3];
+        let mut col = DateTimeColumn {
+            data: data.as_mut_ptr(),
+        };
+        let far = Utc.with_ymd_and_hms(2300, 1, 1, 0, 0, 0).unwrap();
+        PandasColumn::<DateTimeWrapperMicro>::write(&mut col, DateTimeWrapperMicro(far), 0)
+            .unwrap();
+        PandasColumn::<Option<DateTimeWrapperMicro>>::write(&mut col, None, 1).unwrap();
+        PandasColumn::<Option<DateTimeWrapperMicro>>::write(
+            &mut col,
+            Some(DateTimeWrapperMicro(far)),
+            2,
+        )
+        .unwrap();
+        assert_eq!(
+            data,
+            [far.timestamp_micros(), i64::MIN, far.timestamp_micros()]
+        );
+    }
+}
```

**File**: `connectorx-python/src/pandas/pandas_columns/mod.rs` (modified, +2/-0)
```diff
@@ -5,6 +5,7 @@ mod datetime;
 mod float64;
 mod int64;
 mod string;
+mod uint64;
 // TODO: use macro for integers
 
 use crate::errors::Result;
@@ -19,6 +20,7 @@ use pyo3::{exceptions::PyRuntimeError, intern, types::PyAnyMethods, PyAny, PyRes
 use std::any::TypeId;
 use std::sync::Mutex;
 pub use string::StringBlock;
+pub use uint64::UInt64Block;
 
 // A global GIL lock for Python object allocations like string, bytes and list
 lazy_static! {
```

**File**: `connectorx-python/src/pandas/pandas_columns/string.rs` (modified, +20/-16)
```diff
@@ -258,21 +258,24 @@ impl StringColumn {
             return;
         }
 
-        let guard = if force {
-            GIL_MUTEX
-                .lock()
-                .map_err(|e| anyhow!("mutex poisoned {}", e))?
-        } else {
-            match GIL_MUTEX.try_lock() {
-                Ok(guard) => guard,
-                Err(_) => return,
-            }
-        };
-
         // NOTE: from Python 3.12, we have to allocate the string with a real Python<'py> token
         // previous `let py = unsafe { Python::assume_gil_acquired() }` approach will lead to segment fault when partition is enabled
         let mut string_infos = Vec::with_capacity(self.string_lengths.len());
-        Python::attach(|py| {
+        // Attach to the interpreter first and take GIL_MUTEX inside, the same order as the bytes
+        // and array columns. Taking the mutex first could deadlock against a thread that holds
+        // the GIL and waits for the mutex (#1117).
+        let flushed = Python::attach(|py| -> Result<bool, ConnectorXPythonError> {
+            let _guard = if force {
+                GIL_MUTEX
+                    .lock()
+                    .map_err(|e| anyhow!("mutex poisoned {}", e))?
+            } else {
+                match GIL_MUTEX.try_lock() {
+                    Ok(guard) => guard,
+                    Err(_) => return Ok(false),
+                }
+            };
+
             let mut start = 0;
             for (i, &len) in self.string_lengths.iter().enumerate() {
                 if len != usize::MAX {
@@ -291,10 +294,11 @@ impl StringColumn {
                     unsafe { *self.data.add(self.row_idx[i]) = PyString::none(py) };
                 }
             }
-        });
-
-        // unlock GIL
-        std::mem::drop(guard);
+            Ok(true)
+        })?;
+        if !flushed {
+            return;
+        }
 
         if !string_infos.is_empty() {
             let mut start = 0;
```

**File**: `connectorx-python/src/pandas/pandas_columns/uint64.rs` (added, +148/-0)
```diff
@@ -0,0 +1,148 @@
+use super::{
+    check_dtype, ExtractBlockFromBound, HasPandasColumn, PandasColumn, PandasColumnObject,
+};
+use crate::errors::ConnectorXPythonError;
+use anyhow::anyhow;
+use fehler::throws;
+use ndarray::{ArrayViewMut1, ArrayViewMut2, Axis, Ix2};
+use numpy::{PyArray, PyArray1, PyArrayMethods};
+use pyo3::{
+    types::{PyTuple, PyTupleMethods},
+    PyAny, PyResult,
+};
+use std::any::TypeId;
+
+pub enum UInt64Block<'a> {
+    NumPy(ArrayViewMut2<'a, u64>),
+    Extention(ArrayViewMut1<'a, u64>, ArrayViewMut1<'a, bool>),
+}
+
+impl<'a> ExtractBlockFromBound<'a> for UInt64Block<'a> {
+    fn extract_block<'b: 'a>(ob: &'b pyo3::Bound<'a, PyAny>) -> PyResult<Self> {
+        if let Ok(array) = ob.cast::<PyArray<u64, Ix2>>() {
+            check_dtype(ob, "uint64")?;
+            let data = unsafe { array.as_array_mut() };
+            Ok(UInt64Block::NumPy(data))
+        } else {
+            let tuple = ob.cast::<PyTuple>()?;
+            // let data = tuple.get_borrowed_item(0)?;
+            let data = &tuple.as_slice()[0];
+            let mask = &tuple.as_slice()[1];
+            check_dtype(data, "uint64")?;
+            check_dtype(mask, "bool")?;
+            Ok(UInt64Block::Extention(
+                unsafe { data.cast::<PyArray1<u64>>()?.as_array_mut() },
+                unsafe { mask.cast::<PyArray1<bool>>()?.as_array_mut() },
+            ))
+        }
+    }
+}
+
+impl<'a> UInt64Block<'a> {
+    #[throws(ConnectorXPythonError)]
+    pub fn split(self) -> Vec<UInt64Column> {
+        let mut ret = vec![];
+        match self {
+            UInt64Block::Extention(data, mask) => ret.push(UInt64Column {
+                data: data
+                    .into_slice()
+                    .ok_or_else(|| anyhow!("get None for UInt64 data"))?
+                    .as_mut_ptr(),
+                mask: Some(
+                    mask.into_slice()
+                        .ok_or_else(|| anyhow!("get None for UInt64 mask"))?
+                        .as_mut_ptr(),
+                ),
+            }),
+            UInt64Block::NumPy(mut view) => {
+                let nrows = view.ncols();
+                while view.nrows() > 0 {
+                    let (col, rest) = view.split_at(Axis(0), 1);
+                    view = rest;
+                    ret.push(UInt64Column {
+                        data: col
+                            .into_shape_with_order(nrows)?
+                            .into_slice()
+                            .ok_or_else(|| anyhow!("get None for splitted UInt64 data"))?
+                            .as_mut_ptr(),
+                        mask: None,
+                    })
+                }
+            }
+        }
+        ret
+    }
+}
+
+/// A pandas column of `u64` values: a NumPy `uint64` block, or a masked `UInt64` extension array.
+pub struct UInt64Column {
+    data: *mut u64,
+    mask: Option<*mut bool>,
+}
+
+unsafe impl Send for UInt64Column {}
+unsafe impl Sync for UInt64Column {}
+
+impl PandasColumnObject for UInt64Column {
+    fn typecheck(&self, id: TypeId) -> bool {
+        id == TypeId::of::<u64>() || id == TypeId::of::<Option<u64>>()
+    }
+
+    fn typename(&self) -> &'static str {
+        std::any::type_name::<u64>()
+    }
+}
+
+impl PandasColumn<u64> for UInt64Column {
+    #[throws(ConnectorXPythonError)]
+    fn write(&mut self, val: u64, row: usize) {
+        unsafe { *self.data.add(row) = val };
+        if let Some(mask) = self.mask.as_mut() {
+            unsafe { *mask.add(row) = false };
+        }
+    }
+}
+
+impl PandasColumn<Option<u64>> for UInt64Column {
+    #[throws(ConnectorXPythonError)]
+    fn write(&mut self, val: Option<u64>, row: usize) {
+        match val {
+            Some(val) => {
+                unsafe { *self.data.add(row) = val };
+                if let Some(mask) = self.mask.as_mut() {
+                    unsafe { *mask.add(row) = false };
+                }
+            }
+            None => {
+                if let Some(mask) = self.mask.as_mut() {
+                    unsafe { *mask.add(row) = true };
+                } else {
+                    panic!("Writing null u64 to not null pandas array")
+                }
+            }
+        }
+    }
+}
+
+impl HasPandasColumn for u64 {
+    type PandasColumn<'a> = UInt64Column;
+}
+
+impl HasPandasColumn for Option<u64> {
+    type PandasColumn<'a> = UInt64Column;
+}
+
+impl UInt64Column {
+    pub fn partition(self, counts: usize) -> Vec<UInt64Column> {
+        let mut partitions = vec![];
+
+        for _ in 0..counts {
+            partitions.push(UInt64Column {
+                data: self.data,
+                mask: self.mask,
+            });
+        }
+
+        partitions
+    }
+}
```

**File**: `connectorx-python/src/pandas/pystring.rs` (modified, +22/-0)
```diff
@@ -174,6 +174,28 @@ pub struct PyCompactUnicodeObject {
     // python string stores data right after all the fields
 }
 
+// The structs above mirror CPython's private string layout so that string data can be written in
+// place right after them (`offset(1)`). Check them against pyo3-ffi's definitions for the Python
+// being built against, so a layout change in a new CPython version fails the build instead of
+// corrupting memory at runtime (#22).
+const _: () = {
+    use std::mem::{align_of, offset_of, size_of};
+    assert!(size_of::<PyASCIIObject>() == size_of::<ffi::PyASCIIObject>());
+    assert!(align_of::<PyASCIIObject>() == align_of::<ffi::PyASCIIObject>());
+    assert!(offset_of!(PyASCIIObject, length) == offset_of!(ffi::PyASCIIObject, length));
+    assert!(offset_of!(PyASCIIObject, hash) == offset_of!(ffi::PyASCIIObject, hash));
+    assert!(offset_of!(PyASCIIObject, state) == offset_of!(ffi::PyASCIIObject, state));
+    assert!(size_of::<PyCompactUnicodeObject>() == size_of::<ffi::PyCompactUnicodeObject>());
+    assert!(align_of::<PyCompactUnicodeObject>() == align_of::<ffi::PyCompactUnicodeObject>());
+    assert!(
+        offset_of!(PyCompactUnicodeObject, utf8_length)
+            == offset_of!(ffi::PyCompactUnicodeObject, utf8_length)
+    );
+    assert!(
+        offset_of!(PyCompactUnicodeObject, utf8) == offset_of!(ffi::PyCompactUnicodeObject, utf8)
+    );
+};
+
 impl PyCompactUnicodeObject {
     pub unsafe fn from_mut_ref(obj: &mut Py<pyo3::types::PyString>) -> &mut Self {
         let unicode: &mut &mut PyCompactUnicodeObject = std::mem::transmute(obj);
```

#### Recent Merged Pull Requests:
- **PR #1248** (closed): perf(postgres): faster binary COPY decoding into Arrow (@tschm)
- **PR #1246** (2026-12-21): fix: rebuild ConnectorX's thread pools in forked child processes (@tschm)
- **PR #1245** (closed): perf: skip the whole-query MIN/MAX and COUNT pre-queries where possible (@tschm)
- **PR #1244** (2026-12-21): perf(mysql): open one connection for the partition range query (@tschm)
- **PR #1243** (closed): feat(postgres): ctid partitioning, a shared snapshot, and ranges from pg_stats (@tschm)
- **PR #1241** (2026-12-21): ci: drop the packages.microsoft.com apt source before apt-get update (@tschm)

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
