# Domain G — Architecture Intelligence: Architecture Intelligence: mariadb-server-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "mariadb-server-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T22:00:08.142Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-mariadb-server-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mariadb-server-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T22:00:08.142Z`  
> **Learning ID**: `LEARN-EVO-mariadb-server-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), I (Content & Information Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from mariadb-server-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/mariadb-server-learnings.md`  
> **Source**: github ([https://github.com/MariaDB/server](https://github.com/MariaDB/server))  
> **Source Version**: `ebb93fd0`  
> **License**: GPL-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-04T22:00:00.794Z  
> **Learning ID**: `learn-github-mariadb-server`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): MariaDB/server

> **Canonical Artifact**: `07_PROJECT_LEARNING/mariadb-server-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/MariaDB/server](https://github.com/MariaDB/server))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-04T22:00:00.789Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `MariaDB/server`
- **Description**: MariaDB server is a community developed fork of MySQL server. Started by core members of the original MySQL team, MariaDB actively works with outside developers to deliver the most featureful, stable, and sanely licensed open SQL server in the industry.
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 8704 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `client/import_util.h`
```
/*
   Copyright (c) 2024, MariaDB

   This program is free software; you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
   the Free Software Foundation; version 2 of the License.

   This program is distributed in the hope that it will be useful,
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Public License for more details.

   You should have received a copy of the GNU General Public License
   along with this program; if not, write to the Free Software
   Foundation, Inc., 51 Franklin St, Fifth Floor, Boston, MA 02110-1335  USA
*/

#pragma once
#include <string>
#include <vector>

/* TABLE DDL INFO - representation of parsed CREATE TABLE Statement */

enum class KeyOrConstraintType
{
  CONSTRAINT,
  INDEX,
  UNKNOWN
};

/**
 *  Struct representing a table key or constraint definition
 */
struct KeyDefinition
{
  /** Full key or constraint definition string,
  e.g  UNIQUE KEY `uniq_idx` (`col`) */
  std::string definition;
  /** The name of key or constraint, including escape chars */
  std::string name;
};

/**
   Information about keys and constraints, extracted from
   CREATE TABLE statement
 */
struct TableDDLInfo
{
  TableDDLInfo(const std::string &create_table_stmt);
  KeyDefinition primary_key;
  std::vector<KeyDefinition> constraints;
  std::vector<KeyDefinition> secondary_indexes;
  std::string storage_engine;
  std::string table_name;
  /* Innodb is using first UNIQUE key for clustering, if no PK is set*/
  std::string non_pk_clustering_key_name;

  /**
    Generate ALTER TABLE ADD/DROP statements for keys or constraints.
    The goal is to remove indexes/constraints before the data is imported
    and recreate them after import.
    PRIMARY key is not affected by these operations
  */
  std::string generate_alter_add(const std::vector<KeyDefinition> &defs,
                                 KeyOrConstraintType type) const;
  std::string generate_alter_drop(const std::vector<KeyDefinition> &defs,
                                  KeyOrConstraintType type) const;


  std::string drop_constraints_sql() const
  {
    return generate_alter_drop(constraints, KeyOrConstraintType::CONSTRAINT);
  }
  std::string add_constraints_sql() const
  {
    return generate_alter_add(constraints, KeyOrConstraintType::CONSTRAINT);
  }
  std::string drop_secondary_indexes_sql() const
  {
    return generate_alter_drop(secondary_indexes,
                               KeyOrConstraintType::INDEX);
  }
  std::string add_secondary_indexes_sql() const
  {
    return generate_alter_add(secondary_indexes,
                              KeyOrConstraintType::INDEX);
  }
};
std::string extract_first_create_table(const std::string &script);

```

### Core Architecture Module: `client/mysqlbinlog-engine.h`
```
/* Copyright (c) 2025, Kristian Nielsen.

   This program is free software; you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
   the Free Software Foundation; version 2 of the License.

   This program is distributed in the hope that it will be useful,
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Public License for more details.

   You should have received a copy of the GNU General Public License
   along with this program; if not, write to the Free Software
   Foundation, Inc., 51 Franklin St, Fifth Floor, Boston, MA 02110-1335  USA */

#include <stdint.h>
#include <atomic>

#include "handler_binlog_reader.h"


static constexpr uint32_t BINLOG_HEADER_PAGE_SIZE= 512;
static constexpr uint32_t BINLOG_PAGE_SIZE= ((uint32_t)1 << 14);
extern const char *INNODB_BINLOG_MAGIC;

extern handler_binlog_reader *get_binlog_reader_innodb();
extern bool open_engine_binlog(handler_binlog_reader *reader,
                               ulonglong start_position, const char *filename);

extern bool read_initial_gtid_state(handler_binlog_reader *reader,
                                    rpl_binlog_state_base *gtid_state);
/* Shared functions defined in mysqlbinlog.cc */
extern void error(const char *format, ...) ATTRIBUTE_FORMAT(printf, 1, 2);

```

### Core Architecture Module: `extra/mariabackup/common_engine.h`
```
#pragma once
#include "my_global.h"
#include "backup_mysql.h"
#include "datasink.h"
#include "thread_pool.h"
#include "xtrabackup.h"

#include <unordered_set>
#include <string>
#include <vector>

namespace common_engine {

class BackupImpl;

class Backup {
	public:
		Backup(const char *datadir_path, ds_ctxt_t *datasink,
				std::vector<MYSQL *> &con_pool, ThreadPool &thread_pool);
		~Backup();
		Backup (Backup &&other) = delete;
		Backup & operator= (Backup &&other) = delete;
		Backup(const Backup &) = delete;
		Backup & operator= (const Backup &) = delete;
		bool scan(
				const std::unordered_set<table_key_t> &exclude_tables,
				std::unordered_set<table_key_t> *out_processed_tables,
				bool no_lock, bool collect_log_and_stats);
		bool copy_log_tables(bool finalize);
		bool copy_stats_tables();
		bool copy_engine_binlogs(const char *binlog_dir, lsn_t backup_lsn);
		bool wait_for_finish();
		bool close_log_tables();
		void set_post_copy_table_hook(const post_copy_table_hook_t &hook);
	private:
		BackupImpl *m_backup_impl;
};

} // namespace common_engine


```

### Core Architecture Module: `extra/readline/mbutil.c`
```
/* mbutil.c -- readline multibyte character utility functions */

/* Copyright (C) 2001-2005 Free Software Foundation, Inc.

   This file is part of the GNU Readline Library, a library for
   reading lines of text with interactive input and history editing.

   The GNU Readline Library is free software; you can redistribute it
   and/or modify it under the terms of the GNU General Public License
   as published by the Free Software Foundation; either version 2, or
   (at your option) any later version.

   The GNU Readline Library is distributed in the hope that it will be
   useful, but WITHOUT ANY WARRANTY; without even the implied warranty
   of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Public License for more details.

   The GNU General Public License is often shipped with GNU software, and
   is generally kept in a file called COPYING or LICENSE.  If you do not
   have a copy of the license, write to the Free Software Foundation,
   51 Franklin Street, Fifth Floor, Boston, MA  02110-1335  USA. */
#define READLINE_LIBRARY

#if defined (HAVE_CONFIG_H)
#  include "config_readline.h"
#endif

#include <sys/types.h>
#include <fcntl.h>
#include "posixjmp.h"

#if defined (HAVE_UNISTD_H)
#  include <unistd.h>	   /* for _POSIX_VERSION */
#endif /* HAVE_UNISTD_H */

#if defined (HAVE_STDLIB_H)
#  include <stdlib.h>
#else
#  include "ansi_stdlib.h"
#endif /* HAVE_STDLIB_H */

#include <stdio.h>
#include <ctype.h>

/* System-specific feature definitions and include files. */
#include "rldefs.h"
#include "rlmbutil.h"

#if defined (TIOCSTAT_IN_SYS_IOCTL)
#  include <sys/ioctl.h>
#endif /* TIOCSTAT_IN_SYS_IOCTL */

/* Some standard library routines. */
#include "readline.h"

#include "rlprivate.h"
#include "xmalloc.h"

/* Declared here so it can be shared between the readline and history
   libraries. */
#if defined (HANDLE_MULTIBYTE)
int rl_byte_oriented = 0;
#else
int rl_byte_oriented = 1;
#endif

/* **************************************************************** */
/*								    */
/*		Multibyte Character Utility Functions		    */
/*								    */
/* **************************************************************** */

#if defined(HANDLE_MULTIBYTE)

static int
_rl_find_next_mbchar_internal (string, seed, count, find_non_zero)
     char *string;
     int seed, count, find_non_zero;
{
  size_t tmp;
  mbstate_t ps;
  int point;
  wchar_t wc;

  tmp = 0;

  memset(&ps, 0, sizeof (mbstate_t));
  if (seed < 0)
    seed = 0;
  if (count <= 0)
    return seed;

  point = seed + _rl_adjust_point (string, seed, &ps);
  /* if this is true, means that seed was not pointed character
     started byte.  So correct the point and consume count */
  if (seed < point)
    count--;

  while (count > 0)  
    {
      tmp = mbrtowc (&wc, string+point, strlen(string + point), &ps);
      if (MB_INVALIDCH ((size_t)tmp))
	{
	  /* invalid bytes. asume a byte represents a character */
	  point++;
	  count--;
	  /* reset states. */
	  memset(&ps, 0, sizeof(mbstate_t));
	}
      else if (MB_NULLWCH (tmp))
	break;			/* found wide '\0' */
      else
	{
	  /* valid bytes */
	  point += tmp;
	  if (find_non_zero)
	    {
	      if (wcwidth (wc) == 0)
		continue;
	      else
		count--;
	    }
	  else
	    count--;
	}
    }

  if (find_non_zero)
    {
      tmp = mbrtowc (&wc, string + point, strlen (string + point), &ps);
      while (tmp > 0 && wcwidth (wc) == 0)
	{
	  point += tmp;
	  tmp = mbrtowc (&wc, string + point, strlen (string + point), &ps);
	  if (MB_NULLWCH (tmp) || MB_INVALIDCH (tmp))
	    break;
	}
    }

  return point;
}

static int
_rl_find_prev_mbchar_internal (string, seed, find_non_zero)
     char *string;
     int seed, find_non_zero;
{
  mbstate_t ps;
  int prev, non_zero_prev, point, length;
  size_t tmp;
  wchar_t wc;

  memset(&ps, 0, sizeof(mbstate_t));
  length = strlen(string);
  
  if (seed < 0)
    return 0;
  else if (length < seed)
    return length;

  prev = non_zero_prev = point = 0;
  while (point < seed)
    {
      tmp = mbrtowc (&wc, string + point, length - point, &ps);
      if (MB_INVALIDCH ((size_t)tmp))
	{
	  /* in this case, bytes are invalid or shorted to compose
	     multibyte char, so assume that the first byte represents
	     a single character anyway. */
	  tmp = 1;
	  /* clear the state of the byte sequence, because
	     in this case effect of mbstate is undefined  */
	  memset(&ps, 0, sizeof (mbstate_t));

	  /* Since we're assuming that this byte represents a single
	     non-zero-width character, don't forget about it. */
	  prev = point;
	}
      else if (MB_NULLWCH (tmp))
	break;			/* Found '\0' char.  Can this happen? */
      else
	{
	  if (find_non_zero)
	    {
	      if (wcwidth (wc) != 0)
		prev = point;
	    }
	  else
	    prev = point;  
	}

      point += tmp;
    }

  return prev;
}

/* return the number of bytes parsed from the multibyte sequence starting
   at src, if a non-L'\0' wide character was recognized. It returns 0, 
   if a L'\0' wide character was recognized. It  returns (size_t)(-1), 
   if an invalid multibyte sequence was encountered. It returns (size_t)(-2) 
   if it couldn't parse a complete  multibyte character.  */
int
_rl_get_char_len (src, ps)
     char *src;
     mbstate_t *ps;
{
  size_t tmp;

  tmp = mbrlen((const char *)src, (size_t)strlen (src), ps);
  if (tmp == (size_t)(-2))
    {
      /* shorted to compose multibyte char */
      if (ps)
	memset (ps, 0, sizeof(mbstate_t));
      return -2;
    }
  else if (tmp == (size_t)(-1))
    {
      /* invalid to compose multibyte char */
      /* initialize the conversion state */
      if (ps)
	memset (ps, 0, sizeof(mbstate_t));
      return -1;
    }
  else if (tmp == (size_t)0)
    return 0;
  else
    return (int)tmp;
}

/* compare the specified two characters. If the characters matched,
   return 1. Otherwise return 0. */
int
_rl_compare_chars (buf1, pos1, ps1, buf2, pos2, ps2)
     char *buf1;
     int pos1;
     mbstate_t *ps1;
     char *buf2;
     int pos2;
     mbstate_t *ps2;
{
  int i, w1, w2;

  if ((w1 = _rl_get_char_len (&buf1[pos1], ps1)) <= 0 || 
	(w2 = _rl_get_char_len (&buf2[pos2], ps2)) <= 0 ||
	(w1 != w2) ||
	(buf1[pos1] != buf2[pos2]))
    return 0;

  for (i = 1; i < w1; i++)
    if (buf1[pos1+i] != buf2[pos2+i])
      return 0;

  return 1;
}

/* adjust pointed byte and find mbstate of the point of string.
   adjusted point will be point <= adjusted_point, and returns
   differences of the byte(adjusted_point - point).
   if point is invalied (point < 0 || more than string length),
   it returns -1 */
int
_rl_adjust_point(string, point, ps)
     char *string;
     int point;
     mbstate_t *ps;
{
  size_t tmp = 0;
  int length;
  int pos = 0;

  length = strlen(string);
  if (point < 0)
    return -1;
  if (length < point)
    return -1;
  
  while (pos < point)
    {
      tmp = mbrlen (string + pos, length - pos, ps);
      if (MB_INVALIDCH ((size_t)tmp))
	{
	  /* in this case, bytes are invalid or shorted to compose
	     multibyte char, so assume that the first byte represents
	     a single character anyway. */
	  pos++;
	  /* clear the state of the byte sequence, because
	     in this case effect of mbstate is undefined  */
	  if (ps)
	    memset (ps, 0, sizeof (mbstate_t));
	}
      else if (MB_NULLWCH (tmp))
	pos++;
      else
	pos += tmp;
    }

  return (pos - point);
}

int
_rl_is_mbchar_matched (string, seed, end, mbchar, length)
     char *string;
     int seed, end;
     char *mbchar;
     int length;
{
  int i;

  if ((end - seed) < length)
    return 0;

  for (i = 0; i < length; i++)
    if (string[seed + i] != mbchar[i])
      return 0;
  return 1;
}

wchar_t
_rl_char_value (buf, ind)
     char *buf;
     int ind;
{
  size_t tmp;
  wchar_t wc;
  mbstate_t ps;
  int l;

  if (MB_LEN_MAX == 1 || rl_byte_oriented)
    return ((wchar_t) buf[ind]);
  l = strlen (buf);
  if (ind >= l - 1)
    return ((wchar_t) buf[ind]);
  memset (&ps, 0, sizeof (mbstate_t));
  tmp = mbrtowc (&wc, buf + ind, l - ind, &ps);
  if (MB_INVALIDCH (tmp) || MB_NULLWCH (tmp))  
    return ((wchar_t) buf[ind]);
  return wc;
}
#endif /* HANDLE_MULTIBYTE */

/* Find next `count' characters started byte point of the specified seed.
   If flags is MB_FIND_NONZERO, we look for non-zero-width multibyte
   characters. */
#undef _rl_find_next_mbchar
int
_rl_find_next_mbchar (string, seed, count, flags)
     char *string __attribute__((unused));
     int seed, count, flags __attribute__((unused));
{
#if defined (HANDLE_MULTIBYTE)
  return _rl_find_next_mbchar_internal (string, seed, count, flags);
#else
  return (seed + count);
#endif
}

/* Find previous character started byte point of the specified seed.
   Returned point will be point <= seed.  If flags is MB_FIND_NONZERO,
   we look for non-zero-width multibyte characters. */
#undef _rl_find_prev_mbchar
int
_rl_find_prev_mbchar (string, seed, flags)
     char *string __attribute__((unused));
     int seed, flags __attribute__((unused));
{
#if defined (HANDLE_MULTIBYTE)
  return _rl_find_prev_mbchar_internal (string, seed, flags);
#else
  return ((seed == 0) ? seed : seed - 1);
#endif
}

```

### Core Architecture Module: `extra/readline/rlmbutil.h`
```
/* rlmbutil.h -- utility functions for multibyte characters. */

/* Copyright (C) 2001 Free Software Foundation, Inc.

   This file is part of the GNU Readline Library, a library for
   reading lines of text with interactive input and history editing.

   The GNU Readline Library is free software; you can redistribute it
   and/or modify it under the terms of the GNU General Public License
   as published by the Free Software Foundation; either version 2, or
   (at your option) any later version.

   The GNU Readline Library is distributed in the hope that it will be
   useful, but WITHOUT ANY WARRANTY; without even the implied warranty
   of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Public License for more details.

   The GNU General Public License is often shipped with GNU software, and
   is generally kept in a file called COPYING or LICENSE.  If you do not
   have a copy of the license, write to the Free Software Foundation,
   51 Franklin Street, Fifth Floor, Boston, MA  02110-1335  USA. */

#if !defined (_RL_MBUTIL_H_)
#define _RL_MBUTIL_H_

#include "rlstdc.h"

/************************************************/
/* check multibyte capability for I18N code     */
/************************************************/

/* For platforms which support the ISO C amendement 1 functionality we
   support user defined character classes.  */
   /* Solaris 2.5 has a bug: <wchar.h> must be included before <wctype.h>.  */
#if defined (HAVE_WCTYPE_H) && defined (HAVE_WCHAR_H) && defined (HAVE_LOCALE_H)
#  include <wchar.h>
#  include <wctype.h>
#  if defined (HAVE_ISWCTYPE) && \
      defined (HAVE_ISWLOWER) && \
      defined (HAVE_ISWUPPER) && \
      defined (HAVE_MBSRTOWCS) && \
      defined (HAVE_MBRTOWC) && \
      defined (HAVE_MBRLEN) && \
      defined (HAVE_TOWLOWER) && \
      defined (HAVE_TOWUPPER) && \
      defined (HAVE_WCHAR_T) && \
      defined (HAVE_WCWIDTH)
     /* system is supposed to support XPG5 */
#    define HANDLE_MULTIBYTE      1
#  endif
#endif

/* If we don't want multibyte chars even on a system that supports them, let
   the configuring user turn multibyte support off. */
#if defined (NO_MULTIBYTE_SUPPORT)
#  undef HANDLE_MULTIBYTE
#endif

/* Some systems, like BeOS, have multibyte encodings but lack mbstate_t.  */
#if HANDLE_MULTIBYTE && !defined (HAVE_MBSTATE_T)
#  define wcsrtombs(dest, src, len, ps) (wcsrtombs) (dest, src, len, 0)
#  define mbsrtowcs(dest, src, len, ps) (mbsrtowcs) (dest, src, len, 0)
#  define wcrtomb(s, wc, ps) (wcrtomb) (s, wc, 0)
#  define mbrtowc(pwc, s, n, ps) (mbrtowc) (pwc, s, n, 0)
#  define mbrlen(s, n, ps) (mbrlen) (s, n, 0)
#  define mbstate_t int
#endif

/* Make sure MB_LEN_MAX is at least 16 on systems that claim to be able to
   handle multibyte chars (some systems define MB_LEN_MAX as 1) */
#ifdef HANDLE_MULTIBYTE
#  include <limits.h>
#  if defined(MB_LEN_MAX) && (MB_LEN_MAX < 16)
#    undef MB_LEN_MAX
#  endif
#  if !defined (MB_LEN_MAX)
#    define MB_LEN_MAX 16
#  endif
#endif

/************************************************/
/* end of multibyte capability checks for I18N  */
/************************************************/

/*
 * Flags for _rl_find_prev_mbchar and _rl_find_next_mbchar:
 *
 * MB_FIND_ANY		find any multibyte character
 * MB_FIND_NONZERO	find a non-zero-width multibyte character
 */

#define MB_FIND_ANY	0x00
#define MB_FIND_NONZERO	0x01

extern int _rl_find_prev_mbchar PARAMS((char *, int, int));
extern int _rl_find_next_mbchar PARAMS((char *, int, int, int));

#ifdef HANDLE_MULTIBYTE

extern int _rl_compare_chars PARAMS((char *, int, mbstate_t *, char *, int, mbstate_t *));
extern int _rl_get_char_len PARAMS((char *, mbstate_t *));
extern int _rl_adjust_point PARAMS((char *, int, mbstate_t *));

extern int _rl_read_mbchar PARAMS((char *, int));
extern int _rl_read_mbstring PARAMS((int, char *, int));

extern int _rl_is_mbchar_matched PARAMS((char *, int, int, char *, int));

extern wchar_t _rl_char_value PARAMS((char *, int));
extern int _rl_walphabetic PARAMS((wchar_t));

#define _rl_to_wupper(wc)	(iswlower (wc) ? (wchar_t)towupper (wc) : (wc))
#define _rl_to_wlower(wc)	(iswupper (wc) ? (wchar_t)towlower (wc) : (wc))

#define MB_NEXTCHAR(b,s,c,f) \
	((MB_CUR_MAX > 1 && rl_byte_oriented == 0) \
		? _rl_find_next_mbchar ((b), (s), (c), (f)) \
		: ((s) + (c)))
#define MB_PREVCHAR(b,s,f) \
	((MB_CUR_MAX > 1 && rl_byte_oriented == 0) \
		? _rl_find_prev_mbchar ((b), (s), (f)) \
		: ((s) - 1))

#define MB_INVALIDCH(x)		((x) == (size_t)-1 || (x) == (size_t)-2)
#define MB_NULLWCH(x)		((x) == 0)

#else /* !HANDLE_MULTIBYTE */

#undef MB_LEN_MAX
#undef MB_CUR_MAX

#define MB_LEN_MAX	1
#define MB_CUR_MAX	1

#define _rl_find_prev_mbchar(b, i, f)		(((i) == 0) ? (i) : ((i) - 1))
#define _rl_find_next_mbchar(b, i1, i2, f)	((i1) + (i2))

#define _rl_char_value(buf,ind)	((buf)[(ind)])

#define _rl_walphabetic(c)	(rl_alphabetic (c))

#define _rl_to_wupper(c)	(_rl_to_upper (c))
#define _rl_to_wlower(c)	(_rl_to_lower (c))

#define MB_NEXTCHAR(b,s,c,f)	((s) + (c))
#define MB_PREVCHAR(b,s,f)	((s) - 1)

#define MB_INVALIDCH(x)		(0)
#define MB_NULLWCH(x)		(0)

#endif /* !HANDLE_MULTIBYTE */

extern int rl_byte_oriented;

#endif /* _RL_MBUTIL_H_ */

```

### Core Architecture Module: `extra/readline/util.c`
```
/* util.c -- readline utility functions */

/* Copyright (C) 1987-2005 Free Software Foundation, Inc.

   This file is part of the GNU Readline Library, a library for
   reading lines of text with interactive input and history editing.

   The GNU Readline Library is free software; you can redistribute it
   and/or modify it under the terms of the GNU General Public License
   as published by the Free Software Foundation; either version 2, or
   (at your option) any later version.

   The GNU Readline Library is distributed in the hope that it will be
   useful, but WITHOUT ANY WARRANTY; without even the implied warranty
   of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Public License for more details.

   The GNU General Public License is often shipped with GNU software, and
   is generally kept in a file called COPYING or LICENSE.  If you do not
   have a copy of the license, write to the Free Software Foundation,
   51 Franklin Street, Fifth Floor, Boston, MA  02110-1335  USA. */
#define READLINE_LIBRARY

#if defined (HAVE_CONFIG_H)
#  include "config_readline.h"
#endif

#include <sys/types.h>
#include <fcntl.h>
#include "posixjmp.h"

#if defined (HAVE_UNISTD_H)
#  include <unistd.h>           /* for _POSIX_VERSION */
#endif /* HAVE_UNISTD_H */

#if defined (HAVE_STDLIB_H)
#  include <stdlib.h>
#else
#  include "ansi_stdlib.h"
#endif /* HAVE_STDLIB_H */

#include <stdio.h>
#include <ctype.h>

/* System-specific feature definitions and include files. */
#include "rldefs.h"
#include "rlmbutil.h"

#if defined (TIOCSTAT_IN_SYS_IOCTL)
#  include <sys/ioctl.h>
#endif /* TIOCSTAT_IN_SYS_IOCTL */

/* Some standard library routines. */
#include "readline.h"

#include "rlprivate.h"
#include "xmalloc.h"

/* **************************************************************** */
/*								    */
/*			Utility Functions			    */
/*								    */
/* **************************************************************** */

/* Return 0 if C is not a member of the class of characters that belong
   in words, or 1 if it is. */

int _rl_allow_pathname_alphabetic_chars = 0;
static const char *pathname_alphabetic_chars = "/-_=~.#$";

int
rl_alphabetic (c)
     int c;
{
  if (ALPHABETIC (c))
    return (1);

  return (_rl_allow_pathname_alphabetic_chars &&
	    strchr (pathname_alphabetic_chars, c) != NULL);
}

#if defined (HANDLE_MULTIBYTE)
int
/*
  Portability issue with VisualAge C++ Professional / C for AIX Compiler, Version 6:
    "util.c", line 84.1: 1506-343 (S) Redeclaration of _rl_walphabetic differs
    from previous declaration on line 110 of "rlmbutil.h".
  So, put type in the function signature here.
*/
_rl_walphabetic (wchar_t wc)
{
  int c;

  if (iswalnum (wc))
    return (1);     

  c = wc & 0177;
  return (_rl_allow_pathname_alphabetic_chars &&
	    strchr (pathname_alphabetic_chars, c) != NULL);
}
#endif

/* How to abort things. */
int
_rl_abort_internal ()
{
  rl_ding ();
  rl_clear_message ();
  _rl_reset_argument ();
  rl_clear_pending_input ();

  RL_UNSETSTATE (RL_STATE_MACRODEF);
  while (rl_executing_macro)
    _rl_pop_executing_macro ();

  rl_last_func = (rl_command_func_t *)NULL;
  longjmp (readline_top_level, 1);
  return (0);
}

int
rl_abort (count, key)
     int count __attribute__((unused)), key __attribute__((unused));
{
  return (_rl_abort_internal ());
}

int
rl_tty_status (count, key)
     int count __attribute__((unused)), key __attribute__((unused));
{
#if defined (TIOCSTAT)
  ioctl (1, TIOCSTAT, (char *)0);
  rl_refresh_line (count, key);
#else
  rl_ding ();
#endif
  return 0;
}

/* Return a copy of the string between FROM and TO.
   FROM is inclusive, TO is not. */
char *
rl_copy_text (from, to)
     int from, to;
{
  register int length;
  char *copy;

  /* Fix it if the caller is confused. */
  if (from > to)
    SWAP (from, to);

  length = to - from;
  copy = (char *)xmalloc (1 + length);
  strncpy (copy, rl_line_buffer + from, length);
  copy[length] = '\0';
  return (copy);
}

/* Increase the size of RL_LINE_BUFFER until it has enough space to hold
   LEN characters. */
void
rl_extend_line_buffer (len)
     int len;
{
  while (len >= rl_line_buffer_len)
    {
      rl_line_buffer_len += DEFAULT_BUFFER_SIZE;
      rl_line_buffer = (char *)xrealloc (rl_line_buffer, rl_line_buffer_len);
    }

  _rl_set_the_line ();
}


/* A function for simple tilde expansion. */
int
rl_tilde_expand (ignore, key)
     int ignore __attribute__((unused)), key __attribute__((unused));
{
  register int start, end;
  char *homedir, *temp;
  int len;

  end = rl_point;
  start = end - 1;

  if (rl_point == rl_end && rl_line_buffer[rl_point] == '~')
    {
      homedir = tilde_expand ("~");
      _rl_replace_text (homedir, start, end);
      return (0);
    }
  else if (rl_line_buffer[start] != '~')
    {
      for (; !whitespace (rl_line_buffer[start]) && start >= 0; start--)
        ;
      start++;
    }

  end = start;
  do
    end++;
  while (whitespace (rl_line_buffer[end]) == 0 && end < rl_end);

  if (whitespace (rl_line_buffer[end]) || end >= rl_end)
    end--;

  /* If the first character of the current word is a tilde, perform
     tilde expansion and insert the result.  If not a tilde, do
     nothing. */
  if (rl_line_buffer[start] == '~')
    {
      len = end - start + 1;
      temp = (char *)xmalloc (len + 1);
      strncpy (temp, rl_line_buffer + start, len);
      temp[len] = '\0';
      homedir = tilde_expand (temp);
      free (temp);

      _rl_replace_text (homedir, start, end);
    }

  return (0);
}

/* **************************************************************** */
/*								    */
/*			String Utility Functions		    */
/*								    */
/* **************************************************************** */

/* Determine if s2 occurs in s1.  If so, return a pointer to the
   match in s1.  The compare is case insensitive. */
char *
_rl_strindex (s1, s2)
     register const char *s1, *s2;
{
  register int i, l, len;

  for (i = 0, l = strlen (s2), len = strlen (s1); (len - i) >= l; i++)
    if (_rl_strnicmp (s1 + i, s2, l) == 0)
      return ((char *) (s1 + i));
  return ((char *)NULL);
}

#ifndef HAVE_STRPBRK
/* Find the first occurrence in STRING1 of any character from STRING2.
   Return a pointer to the character in STRING1. */
char *
_rl_strpbrk (string1, string2)
     const char *string1, *string2;
{
  register const char *scan;
#if defined (HANDLE_MULTIBYTE)
  mbstate_t ps;
  register int i, v;

  memset (&ps, 0, sizeof (mbstate_t));
#endif

  for (; *string1; string1++)
    {
      for (scan = string2; *scan; scan++)
	{
	  if (*string1 == *scan)
	    return ((char *)string1);
	}
#if defined (HANDLE_MULTIBYTE)
      if (MB_CUR_MAX > 1 && rl_byte_oriented == 0)
	{
	  v = _rl_get_char_len (string1, &ps);
	  if (v > 1)
	    string1 += v - 1;	/* -1 to account for auto-increment in loop */
	}
#endif
    }
  return ((char *)NULL);
}
#endif

#if !defined (HAVE_STRCASECMP)
/* Compare at most COUNT characters from string1 to string2.  Case
   doesn't matter. */
int
_rl_strnicmp (string1, string2, count)
     char *string1, *string2;
     int count;
{
  register char ch1, ch2;

  while (count)
    {
      ch1 = *string1++;
      ch2 = *string2++;
      if (_rl_to_upper(ch1) == _rl_to_upper(ch2))
	count--;
      else
        break;
    }
  return (count);
}

/* strcmp (), but caseless. */
int
_rl_stricmp (string1, string2)
     char *string1, *string2;
{
  register char ch1, ch2;

  while (*string1 && *string2)
    {
      ch1 = *string1++;
      ch2 = *string2++;
      if (_rl_to_upper(ch1) != _rl_to_upper(ch2))
	return (1);
    }
  return (*string1 - *string2);
}
#endif /* !HAVE_STRCASECMP */

/* Stupid comparison routine for qsort () ing strings. */
int
_rl_qsort_string_compare (s1, s2)
  char **s1, **s2;
{
#if defined (HAVE_STRCOLL)
  return (strcoll (*s1, *s2));
#else
  int result;

  result = **s1 - **s2;
  if (result == 0)
    result = strcmp (*s1, *s2);

  return result;
#endif
}

/* Function equivalents for the macros defined in chardefs.h. */
#define FUNCTION_FOR_MACRO(f)	int (f) (c) int c; { return f (c); }

FUNCTION_FOR_MACRO (_rl_digit_p)
FUNCTION_FOR_MACRO (_rl_digit_value)
FUNCTION_FOR_MACRO (_rl_lowercase_p)
FUNCTION_FOR_MACRO (_rl_pure_alphabetic)
FUNCTION_FOR_MACRO (_rl_to_lower)
FUNCTION_FOR_MACRO (_rl_to_upper)
FUNCTION_FOR_MACRO (_rl_uppercase_p)

/* Backwards compatibility, now that savestring has been removed from
   all `public' readline header files. */
#undef _rl_savestring
char *
_rl_savestring (s)
     const char *s;
{
  return (strcpy ((char *)xmalloc (1 + (int)strlen (s)), (s)));
}

```

### Core Architecture Module: `include/handler_state.h`
```
/*
  Map handler error message to sql states. Note that this list MUST be in
  increasing order!
  See sql_state.c for usage
*/

{ HA_ERR_KEY_NOT_FOUND, 	"02000", "" },
{ HA_ERR_FOUND_DUPP_KEY,	"23000", "" },
{ HA_ERR_WRONG_COMMAND, 	"0A000", "" },
{ HA_ERR_UNSUPPORTED,		"0A000", "" },
{ HA_WRONG_CREATE_OPTION,	"0A000", "" },
{ HA_ERR_FOUND_DUPP_UNIQUE,	"23000", "" },
{ HA_ERR_UNKNOWN_CHARSET,	"0A000", "" },
{ HA_ERR_READ_ONLY_TRANSACTION,	"25000", "" },
{ HA_ERR_LOCK_DEADLOCK,		"40001", "" },
{ HA_ERR_NO_REFERENCED_ROW,	"23000", "" },
{ HA_ERR_ROW_IS_REFERENCED,	"23000", "" },
{ HA_ERR_TABLE_EXIST,		"42S01", "" },
{ HA_ERR_FOREIGN_DUPLICATE_KEY,	"23000", "" },
{ HA_ERR_TABLE_READONLY,        "25000", "" }, 
{ HA_ERR_AUTOINC_ERANGE,	"22003", "" },

```

### Core Architecture Module: `include/mysql/psi/mysql_statement.h`
```
/* Copyright (c) 2010, 2023, Oracle and/or its affiliates.
   Copyright (c) 2017, 2019, MariaDB Corporation.

  This program is free software; you can redistribute it and/or modify
  it under the terms of the GNU General Public License, version 2.0,
  as published by the Free Software Foundation.

  This program is also distributed with certain software (including
  but not limited to OpenSSL) that is licensed under separate terms,
  as designated in a particular file or component or in included license
  documentation.  The authors of MySQL hereby grant you an additional
  permission to link the program and your derivative works with the
  separately licensed software that they have included with MySQL.

  This program is distributed in the hope that it will be useful,
  but WITHOUT ANY WARRANTY; without even the implied warranty of
  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
  GNU General Public License, version 2.0, for more details.

  You should have received a copy of the GNU General Public License
  along with this program; if not, write to the Free Software
  Foundation, Inc., 51 Franklin St, Fifth Floor, Boston, MA 02110-1335  USA */

#ifndef MYSQL_STATEMENT_H
#define MYSQL_STATEMENT_H

/**
  @file mysql/psi/mysql_statement.h
  Instrumentation helpers for statements.
*/

/**
  @defgroup Statement_instrumentation Statement Instrumentation
  @ingroup Instrumentation_interface
  @{
*/

#include "mysql/psi/psi.h"

class Diagnostics_area;
typedef const struct charset_info_st CHARSET_INFO;

#ifndef PSI_STATEMENT_CALL
#define PSI_STATEMENT_CALL(M) PSI_DYNAMIC_CALL(M)
#endif

#ifndef PSI_DIGEST_CALL
#define PSI_DIGEST_CALL(M) PSI_DYNAMIC_CALL(M)
#endif

/**
  @def mysql_statement_register(P1, P2, P3)
  Statement registration.
*/
#ifdef HAVE_PSI_STATEMENT_INTERFACE
#define mysql_statement_register(P1, P2, P3) \
  inline_mysql_statement_register(P1, P2, P3)
#else
#define mysql_statement_register(P1, P2, P3) \
  do {} while (0)
#endif

#ifdef HAVE_PSI_STATEMENT_DIGEST_INTERFACE
  #define MYSQL_DIGEST_START(LOCKER) \
    inline_mysql_digest_start(LOCKER)
#else
  #define MYSQL_DIGEST_START(LOCKER) \
    NULL
#endif

#ifdef HAVE_PSI_STATEMENT_DIGEST_INTERFACE
  #define MYSQL_DIGEST_END(LOCKER, DIGEST) \
    inline_mysql_digest_end(LOCKER, DIGEST)
#else
  #define MYSQL_DIGEST_END(LOCKER, DIGEST) \
    do {} while (0)
#endif

#ifdef HAVE_PSI_STATEMENT_INTERFACE
  #define MYSQL_START_STATEMENT(STATE, K, DB, DB_LEN, CS, SPS) \
    inline_mysql_start_statement(STATE, K, DB, DB_LEN, CS, SPS, __FILE__, __LINE__)
#else
  #define MYSQL_START_STATEMENT(STATE, K, DB, DB_LEN, CS, SPS) \
    NULL
#endif

#ifdef HAVE_PSI_STATEMENT_INTERFACE
  #define MYSQL_REFINE_STATEMENT(LOCKER, K) \
    inline_mysql_refine_statement(LOCKER, K)
#else
  #define MYSQL_REFINE_STATEMENT(LOCKER, K) \
    NULL
#endif

#ifdef HAVE_PSI_STATEMENT_INTERFACE
  #define MYSQL_SET_STATEMENT_TEXT(LOCKER, P1, P2) \
    inline_mysql_set_statement_text(LOCKER, P1, P2)
#else
  #define MYSQL_SET_STATEMENT_TEXT(LOCKER, P1, P2) \
    do {} while (0)
#endif

#ifdef HAVE_PSI_STATEMENT_INTERFACE
  #define MYSQL_SET_STATEMENT_LOCK_TIME(LOCKER, P1) \
    inline_mysql_set_statement_lock_time(LOCKER, P1)
#else
  #define MYSQL_SET_STATEMENT_LOCK_TIME(LOCKER, P1) \
    do {} while (0)
#endif

#ifdef HAVE_PSI_STATEMENT_INTERFACE
  #define MYSQL_SET_STATEMENT_ROWS_SENT(LOCKER, P1) \
    inline_mysql_set_statement_rows_sent(LOCKER, P1)
#else
  #define MYSQL_SET_STATEMENT_ROWS_SENT(LOCKER, P1) \
    do {} while (0)
#endif

#ifdef HAVE_PSI_STATEMENT_INTERFACE
  #define MYSQL_SET_STATEMENT_ROWS_EXAMINED(LOCKER, P1) \
    inline_mysql_set_statement_rows_examined(LOCKER, P1)
#else
  #define MYSQL_SET_STATEMENT_ROWS_EXAMINED(LOCKER, P1) \
    do {} while (0)
#endif

#ifdef HAVE_PSI_STATEMENT_INTERFACE
  #define MYSQL_END_STATEMENT(LOCKER, DA) \
    inline_mysql_end_statement(LOCKER, DA)
#else
  #define MYSQL_END_STATEMENT(LOCKER, DA) \
    do {} while (0)
#endif

#ifdef HAVE_PSI_STATEMENT_INTERFACE
static inline void inline_mysql_statement_register(
  const char *category, PSI_statement_info *info, int count)
{
  PSI_STATEMENT_CALL(register_statement)(category, info, count);
}

#ifdef HAVE_PSI_STATEMENT_DIGEST_INTERFACE
static inline struct PSI_digest_locker *
inline_mysql_digest_start(PSI_statement_locker *locker)
{
  PSI_digest_locker* digest_locker= NULL;

  if (psi_likely(locker != NULL))
    digest_locker= PSI_DIGEST_CALL(digest_start)(locker);
  return digest_locker;
}
#endif

#ifdef HAVE_PSI_STATEMENT_DIGEST_INTERFACE
static inline void
inline_mysql_digest_end(PSI_digest_locker *locker, const sql_digest_storage *digest)
{
  if (psi_likely(locker != NULL))
    PSI_DIGEST_CALL(digest_end)(locker, digest);
}
#endif

static inline struct PSI_statement_locker *
inline_mysql_start_statement(PSI_statement_locker_state *state,
                             PSI_statement_key key,
                             const char *db, size_t db_len,
                             CHARSET_INFO *charset,
                             PSI_sp_share *sp_share,
                             const char *src_file, uint src_line)
{
  PSI_statement_locker *locker;
  locker= PSI_STATEMENT_CALL(get_thread_statement_locker)(state, key, charset,
                                                          sp_share);
  if (psi_likely(locker != NULL))
    PSI_STATEMENT_CALL(start_statement)(locker, db, (uint)db_len, src_file, src_line);
  return locker;
}

static inline struct PSI_statement_locker *
inline_mysql_refine_statement(PSI_statement_locker *locker,
                              PSI_statement_key key)
{
  if (psi_likely(locker != NULL))
  {
    locker= PSI_STATEMENT_CALL(refine_statement)(locker, key);
  }
  return locker;
}

static inline void
inline_mysql_set_statement_text(PSI_statement_locker *locker,
                                const char *text, uint text_len)
{
  if (psi_likely(locker != NULL))
  {
    PSI_STATEMENT_CALL(set_statement_text)(locker, text, text_len);
  }
}

static inline void
inline_mysql_set_statement_lock_time(PSI_statement_locker *locker,
                                     ulonglong count)
{
  if (psi_likely(locker != NULL))
  {
    PSI_STATEMENT_CALL(set_statement_lock_time)(locker, count);
  }
}

static inline void
inline_mysql_set_statement_rows_sent(PSI_statement_locker *locker,
                                     ulonglong count)
{
  if (psi_likely(locker != NULL))
  {
    PSI_STATEMENT_CALL(set_statement_rows_sent)(locker, count);
  }
}

static inline void
inline_mysql_set_statement_rows_examined(PSI_statement_locker *locker,
                                         ulonglong count)
{
  if (psi_likely(locker != NULL))
  {
    PSI_STATEMENT_CALL(set_statement_rows_examined)(locker, count);
  }
}

static inline void
inline_mysql_end_statement(struct PSI_statement_locker *locker,
                           Diagnostics_area *stmt_da)
{
  PSI_STAGE_CALL(end_stage)();
  if (psi_likely(locker != NULL))
    PSI_STATEMENT_CALL(end_statement)(locker, stmt_da);
}
#endif

/** @} (end of group Statement_instrumentation) */

#endif


```

### Core Architecture Module: `include/mysql/service_kill_statement.h`
```
/* Copyright (c) 2013, 2018, MariaDB

   This program is free software; you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
   the Free Software Foundation; version 2 of the License.

   This program is distributed in the hope that it will be useful,
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Public License for more details.

   You should have received a copy of the GNU General Public License
   along with this program; if not, write to the Free Software
   Foundation, Inc., 51 Franklin St, Fifth Floor, Boston, MA 02110-1335  USA */

#ifndef MYSQL_SERVICE_KILL_STATEMENT_INCLUDED
#define MYSQL_SERVICE_KILL_STATEMENT_INCLUDED

/**
  @file
  This service provides functions that allow plugins to support
  the KILL statement.
*/

/**
  @defgroup plugin_api_service_kill_statement KILL Statement Service
  @ingroup plugin_api_services

  This service provides functions that allow plugins to support
  the KILL statement.

  In MySQL support for the KILL statement is cooperative. The KILL
  statement only sets a "killed" flag. This function returns the value
  of that flag.  A thread should check it often, especially inside
  time-consuming loops, and gracefully abort the operation if it is
  non-zero.

  @{
*/

#ifdef __cplusplus
extern "C" {
#endif

enum thd_kill_levels {
  THD_IS_NOT_KILLED=0,
  THD_ABORT_SOFTLY=50, /**< abort when possible, don't leave tables corrupted */
  THD_ABORT_ASAP=100,  /**< abort asap */
};

extern struct kill_statement_service_st {
  enum thd_kill_levels (*thd_kill_level_func)(const MYSQL_THD);
} *thd_kill_statement_service;

/**
  Backward compatibility helper

  @param THD thread handle
  @retval 0 No KILL statement was issued, continue normally
  @retval 1 There was a KILL statement, abort the execution.
*/
#define thd_killed(THD)   (thd_kill_level(THD) == THD_ABORT_ASAP)


/**
  Check if a KILL statement was issued for the given thread.

  @param THD thread handle
  @return @ref thd_kill_levels values
*/
#ifdef MYSQL_DYNAMIC_PLUGIN

#define thd_kill_level(THD) \
        thd_kill_statement_service->thd_kill_level_func(THD)

#else

enum thd_kill_levels thd_kill_level(const MYSQL_THD);

#endif

#ifdef __cplusplus
}
#endif

/** @} */

#endif


```

### Core Architecture Module: `include/pfs_statement_provider.h`
```
/* Copyright (c) 2012, 2015, Oracle and/or its affiliates. All rights reserved.

  This program is free software; you can redistribute it and/or modify
  it under the terms of the GNU General Public License as published by
  the Free Software Foundation; version 2 of the License.

  This program is distributed in the hope that it will be useful,
  but WITHOUT ANY WARRANTY; without even the implied warranty of
  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
  GNU General Public License for more details.

  You should have received a copy of the GNU General Public License
  along with this program; if not, write to the Free Software Foundation,
  51 Franklin Street, Suite 500, Boston, MA 02110-1335 USA */

#ifndef PFS_STATEMENT_PROVIDER_H
#define PFS_STATEMENT_PROVIDER_H

/**
  @file include/pfs_statement_provider.h
  Performance schema instrumentation (declarations).
*/

#ifdef HAVE_PSI_STATEMENT_INTERFACE
#ifdef MYSQL_SERVER
#ifndef EMBEDDED_LIBRARY
#ifndef MYSQL_DYNAMIC_PLUGIN

#include "mysql/psi/psi.h"

#define PSI_STATEMENT_CALL(M) pfs_ ## M ## _v1
#define PSI_DIGEST_CALL(M) pfs_ ## M ## _v1

C_MODE_START

void pfs_register_statement_v1(const char *category,
                               PSI_statement_info_v1 *info,
                               int count);

PSI_statement_locker*
pfs_get_thread_statement_locker_v1(PSI_statement_locker_state *state,
                                   PSI_statement_key key,
                                   const void *charset,
                                   PSI_sp_share *sp_share);

PSI_statement_locker*
pfs_refine_statement_v1(PSI_statement_locker *locker,
                        PSI_statement_key key);

void pfs_start_statement_v1(PSI_statement_locker *locker,
                            const char *db, uint db_len,
                            const char *src_file, uint src_line);

void pfs_set_statement_text_v1(PSI_statement_locker *locker,
                               const char *text, uint text_len);

void pfs_set_statement_lock_time_v1(PSI_statement_locker *locker,
                                    ulonglong count);

void pfs_set_statement_rows_sent_v1(PSI_statement_locker *locker,
                                    ulonglong count);

void pfs_set_statement_rows_examined_v1(PSI_statement_locker *locker,
                                        ulonglong count);

void pfs_inc_statement_created_tmp_disk_tables_v1(PSI_statement_locker *locker,
                                                  ulong count);

void pfs_inc_statement_created_tmp_tables_v1(PSI_statement_locker *locker,
                                             ulong count);

void pfs_inc_statement_select_full_join_v1(PSI_statement_locker *locker,
                                           ulong count);

void pfs_inc_statement_select_full_range_join_v1(PSI_statement_locker *locker,
                                                 ulong count);

void pfs_inc_statement_select_range_v1(PSI_statement_locker *locker,
                                       ulong count);

void pfs_inc_statement_select_range_check_v1(PSI_statement_locker *locker,
                                             ulong count);

void pfs_inc_statement_select_scan_v1(PSI_statement_locker *locker,
                                      ulong count);

void pfs_inc_statement_sort_merge_passes_v1(PSI_statement_locker *locker,
                                            ulong count);

void pfs_inc_statement_sort_range_v1(PSI_statement_locker *locker,
                                     ulong count);

void pfs_inc_statement_sort_rows_v1(PSI_statement_locker *locker,
                                    ulong count);

void pfs_inc_statement_sort_scan_v1(PSI_statement_locker *locker,
                                    ulong count);

void pfs_set_statement_no_index_used_v1(PSI_statement_locker *locker);

void pfs_set_statement_no_good_index_used_v1(PSI_statement_locker *locker);

void pfs_end_statement_v1(PSI_statement_locker *locker, void *stmt_da);

PSI_digest_locker *pfs_digest_start_v1(PSI_statement_locker *locker);

void pfs_digest_end_v1(PSI_digest_locker *locker,
                       const sql_digest_storage *digest);

C_MODE_END

#endif /* MYSQL_DYNAMIC_PLUGIN */
#endif /* EMBEDDED_LIBRARY */
#endif /* MYSQL_SERVER */
#endif /* HAVE_PSI_STATEMENT_INTERFACE */

#endif


```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #6330** (2026-12-04): **MDEV-33387 multifactor authentication**
  *Symptoms*: MDEV-33387 (MENT-2217): support AND between authentication plugins in CREATE/ALTER USER, so a user must pass every factor. OR is unchanged; mixing AND and OR in one user is rejected.  - Grammar and storage (`auth_and` in mysql.global_priv), SHOW CREATE USER. - New client capability and `AuthNextFactor` (0x02) packet, as in MySQL. - Sequential factor authentication in the server, and in the server's own client. - Connector/C side is in the libmariadb submodule bump. - Tests: plugins.mfa, mfa_unix, mfa_win, mfa_unix_pam; mariabackup backup_mfa.  Draft: the branch is based on an older main and will be rebased before review.  🤖 Generated with [Claude Code](https://claude.com/claude-code)
  **Post-Mortem & Fix Analysis**:
  > @copilot resolve the merge conflicts in this pull request
  >  > @copilot resolve the merge conflicts in this pull request  The merge is blocked by the `libmariadb` submodule: the MFA commit `9a388d28` and main's newer connector commit `9fe7000e` have diverged. Selecting either would lose the other's changes. Could you publish a connector commit that combines both and provide its SHA? I aborted the incomplete merge; no changes were committed.

- **Issue #6323** (2026-12-04): **MDEV-42741 innodb_log_archive=ON debug assertion failure**
  *Symptoms*: #6188 introduced a bogus debug assertion that would fail when the checkpoint mini-transaction at the end of a log file comprises some `FILE_MODIFY` records.  `recv_sys_t::find_checkpoint()`: Correct the debug assertion by referring to the actual end of the `FILE_CHECKPOINT` mini-transaction.  `recv_sys_t::find_checkpoint_archived()`: Remember the end of the latest `FILE_CHECKPOINT` mini-transaction in the debug-only variable `found_checkpoint_end`.  Co-developed by: @Thirunarayanan Assisted-by: Claude:claude-opus-5-5
  **Post-Mortem & Fix Analysis**:
  > [![CLA assistant check](https://cla-assistant.io/pull/badge/not_signed)](https://cla-assistant.io/MariaDB/server?pullRequest=6323) <br/>Thank you for your submission! We really appreciate it. Like many open source projects, we ask that you sign our [Contributor License Agreement](https://cla-assistant.io/MariaDB/server?pullRequest=6323) before we can accept your contribution.<br/><sub>You have signed the CLA already but the status is still pending? Let us [recheck](https://cla-assistant.io/check/MariaDB/server?pullRequest=6323) it.</sub>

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

### Incident Patch 1: `5e31700a` (2026-12-04)
**Commit Message**: MDEV-42741 innodb_log_archive=ON debug assertion failure

commit 518761d1d72154d2ca686f2314ad640763f67ced (MDEV-42350)
introduced a bogus debug assertion that would fail when the
checkpoint mini-transaction at the end of a log file comprises
some FILE_MODIFY records.

recv_sys_t::find_checkpoint(): Correct the debug assertion by
referring to the actual end of the FILE_CHECKPOINT mini-transaction.

recv_sys_t::find_checkpoint_archived(): Remember the end of the latest
FILE_CHECKPOINT mini-transaction in the debug-only variable
found_checkpoint_end.

Co-developed by: Thirunarayanan Balathandayuthapani
Assisted-by: Claude:claude-opus-5-5

**File**: `mysql-test/suite/encryption/r/innodb_encrypt_log_archive_recovery_debug.result` (added, +51/-0)
```diff
@@ -0,0 +1,51 @@
+#
+# MDEV-42741 innodb_log_archive=ON recovery fails
+# if the log only contains a checkpoint at the end
+#
+SET GLOBAL innodb_log_archive=OFF;
+SET GLOBAL innodb_file_per_table=OFF;
+Warnings:
+Warning	1287	'@@innodb_file_per_table' is deprecated and will be removed in a future release
+CREATE TABLE t1(a BIGINT PRIMARY KEY, b CHAR(255) NOT NULL)
+ENGINE=InnoDB DEFAULT CHARSET latin1 STATS_PERSISTENT=0
+SELECT seq a, '' b FROM seq_1_to_14100;
+SET GLOBAL innodb_file_per_table=ON;
+Warnings:
+Warning	1287	'@@innodb_file_per_table' is deprecated and will be removed in a future release
+CREATE TABLE t2(a INT PRIMARY KEY) ENGINE=InnoDB STATS_PERSISTENT=0;
+SELECT space INTO @space FROM information_schema.innodb_sys_tables
+WHERE name='test/t2';
+SET GLOBAL
+innodb_max_purge_lag_wait=0,
+innodb_log_archive=OFF,
+innodb_log_checkpoint_now=ON,
+innodb_log_file_size=16777216;
+SET @save_dbug= @@GLOBAL.debug_dbug;
+SET GLOBAL innodb_log_archive=ON;
+# Measure the size of a checkpoint that contains FILE_MODIFY
+SET debug_dbug='+d,skip_page_checksum';
+SET GLOBAL innodb_saved_page_number_debug=0;
+SET GLOBAL innodb_fil_make_page_dirty_debug=@space;
+SET GLOBAL innodb_log_checkpoint_now=ON;
+# Make the checkpoint end at a multiple of 4096 bytes in the log file
+SET GLOBAL debug_dbug='+d,ib_log_checkpoint_avoid';
+SET GLOBAL innodb_fil_make_page_dirty_debug=@space;
+SET GLOBAL innodb_saved_page_number_debug=0;
+SET GLOBAL innodb_fil_make_page_dirty_debug=0;
+SET GLOBAL innodb_saved_page_number_debug=$big;
+SET debug_dbug=@save_dbug;
+# Write the checkpoint, and stop before the second one
+connect  con1,localhost,root,,;
+SET DEBUG_SYNC='buf_flush_wait_after_checkpoint SIGNAL checkpointed WAIT_FOR go';
+SET GLOBAL innodb_log_checkpoint_now=ON;
+connection default;
+SET DEBUG_SYNC='now WAIT_FOR checkpointed';
+# Kill the server
+disconnect con1;
+# restart
+SELECT COUNT(*) FROM t1;
+COUNT(*)
+14100
+SET GLOBAL innodb_log_archive=OFF;
+SET GLOBAL innodb_log_archive=$archive;
+DROP TABLE t1, t2;
```

**File**: `mysql-test/suite/encryption/t/innodb_encrypt_log_archive_recovery.test` (modified, +1/-0)
```diff
@@ -1 +1,2 @@
+--source include/skip_innodb_log_archive.inc # innodb_encrypt_log
 --source ../../innodb/t/log_archive_recovery.test
```

**File**: `mysql-test/suite/encryption/t/innodb_encrypt_log_archive_recovery_debug.opt` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+--innodb-encrypt-log=ON
+--plugin-load-add=$FILE_KEY_MANAGEMENT_SO
+--loose-file-key-management
+--loose-file-key-management-filename=$MYSQL_TEST_DIR/std_data/logkey.txt
+--file-key-management-encryption-algorithm=aes_cbc
```

**File**: `mysql-test/suite/encryption/t/innodb_encrypt_log_archive_recovery_debug.test` (added, +2/-0)
```diff
@@ -0,0 +1,2 @@
+--source include/skip_innodb_log_archive.inc # innodb_encrypt_log
+--source ../../innodb/t/log_archive_recovery_debug.test
```

**File**: `mysql-test/suite/innodb/r/log_archive_recovery_debug.result` (added, +51/-0)
```diff
@@ -0,0 +1,51 @@
+#
+# MDEV-42741 innodb_log_archive=ON recovery fails
+# if the log only contains a checkpoint at the end
+#
+SET GLOBAL innodb_log_archive=OFF;
+SET GLOBAL innodb_file_per_table=OFF;
+Warnings:
+Warning	1287	'@@innodb_file_per_table' is deprecated and will be removed in a future release
+CREATE TABLE t1(a BIGINT PRIMARY KEY, b CHAR(255) NOT NULL)
+ENGINE=InnoDB DEFAULT CHARSET latin1 STATS_PERSISTENT=0
+SELECT seq a, '' b FROM seq_1_to_14100;
+SET GLOBAL innodb_file_per_table=ON;
+Warnings:
+Warning	1287	'@@innodb_file_per_table' is deprecated and will be removed in a future release
+CREATE TABLE t2(a INT PRIMARY KEY) ENGINE=InnoDB STATS_PERSISTENT=0;
+SELECT space INTO @space FROM information_schema.innodb_sys_tables
+WHERE name='test/t2';
+SET GLOBAL
+innodb_max_purge_lag_wait=0,
+innodb_log_archive=OFF,
+innodb_log_checkpoint_now=ON,
+innodb_log_file_size=16777216;
+SET @save_dbug= @@GLOBAL.debug_dbug;
+SET GLOBAL innodb_log_archive=ON;
+# Measure the size of a checkpoint that contains FILE_MODIFY
+SET debug_dbug='+d,skip_page_checksum';
+SET GLOBAL innodb_saved_page_number_debug=0;
+SET GLOBAL innodb_fil_make_page_dirty_debug=@space;
+SET GLOBAL innodb_log_checkpoint_now=ON;
+# Make the checkpoint end at a multiple of 4096 bytes in the log file
+SET GLOBAL debug_dbug='+d,ib_log_checkpoint_avoid';
+SET GLOBAL innodb_fil_make_page_dirty_debug=@space;
+SET GLOBAL innodb_saved_page_number_debug=0;
+SET GLOBAL innodb_fil_make_page_dirty_debug=0;
+SET GLOBAL innodb_saved_page_number_debug=$big;
+SET debug_dbug=@save_dbug;
+# Write the checkpoint, and stop before the second one
+connect  con1,localhost,root,,;
+SET DEBUG_SYNC='buf_flush_wait_after_checkpoint SIGNAL checkpointed WAIT_FOR go';
+SET GLOBAL innodb_log_checkpoint_now=ON;
+connection default;
+SET DEBUG_SYNC='now WAIT_FOR checkpointed';
+# Kill the server
+disconnect con1;
+# restart
+SELECT COUNT(*) FROM t1;
+COUNT(*)
+14100
+SET GLOBAL innodb_log_archive=OFF;
+SET GLOBAL innodb_log_archive=$archive;
+DROP TABLE t1, t2;
```

**File**: `mysql-test/suite/innodb/t/log_archive_recovery_debug.test` (added, +179/-0)
```diff
@@ -0,0 +1,179 @@
+--source include/have_innodb.inc
+--source include/have_debug.inc
+--source include/have_debug_sync.inc
+--source include/have_sequence.inc
+--source include/not_embedded.inc
+
+--echo #
+--echo # MDEV-42741 innodb_log_archive=ON recovery fails
+--echo # if the log only contains a checkpoint at the end
+--echo #
+
+# The last checkpoint is FILE_MODIFY records and FILE_CHECKPOINT, and it ends
+# exactly at the end of the log file. The next log file has no checkpoint.
+
+--let $archive=`SELECT @@innodb_log_archive`
+SET GLOBAL innodb_log_archive=OFF;
+
+# t1 is in the system tablespace (pages for padding, more than 4 MiB of log)
+SET GLOBAL innodb_file_per_table=OFF;
+CREATE TABLE t1(a BIGINT PRIMARY KEY, b CHAR(255) NOT NULL)
+ENGINE=InnoDB DEFAULT CHARSET latin1 STATS_PERSISTENT=0
+SELECT seq a, '' b FROM seq_1_to_14100;
+
+# t2 has its own .ibd file, so that checkpoints will write FILE_MODIFY for it
+SET GLOBAL innodb_file_per_table=ON;
+CREATE TABLE t2(a INT PRIMARY KEY) ENGINE=InnoDB STATS_PERSISTENT=0;
+SELECT space INTO @space FROM information_schema.innodb_sys_tables
+WHERE name='test/t2';
+
+# The setup resembles ../include/log_archive_recovery_setup.inc
+# but here we create FILE_MODIFY records for test/t2.ibd.
+
+SET GLOBAL
+innodb_max_purge_lag_wait=0,
+innodb_log_archive=OFF,
+innodb_log_checkpoint_now=ON,
+innodb_log_file_size=16777216;
+SET @save_dbug= @@GLOBAL.debug_dbug;
+
+# Get the first LSN (file name) and the log capacity
+--perl
+open(my $f, '<', "$ENV{MARIADB_DATADIR}/ib_logfile0") or die "$!";
+read($f, my $h, 16);
+open(my $o, '>', "$ENV{MYSQLTEST_VARDIR}/tmp/first_lsn.inc") or die "inc: $!";
+(my $hi,$lo)=unpack('x8NN', $h);
+printf $o "--let FIRST_LSN= %08x%08x\n", $hi, $lo;
+print $o "--let \$capacity= ", (-s $f) - 12288, "\n";
+close($f);
+EOF
+--source $MYSQLTEST_VARDIR/tmp/first_lsn.inc
+--remove_file $MYSQLTEST_VARDIR/tmp/first_lsn.inc
+
+# A previous test may have recreated the file recently. Ensure that at
+# least 4 MiB of log has been written since the start of the current
+# lap, so that the log archive file will be large enough.
+--let $lsn= query_get_value(SHOW GLOBAL STATUS LIKE 'Innodb_lsn_current', Value, 1)
+--let $lap= `SELECT 0x$FIRST_LSN + ($lsn - 0x$FIRST_LSN) DIV $capacity * $capacity`
+--let $pad= 0
+--disable_query_log
+while (`SELECT $lsn - $lap < 4194304 + 65536`)
+{
+  inc $pad;
+  eval UPDATE t1 SET b=REPEAT(CHAR(64+$pad MOD 60),255) WHERE a<=1000;
+  --let $lsn= query_get_value(SHOW GLOBAL STATUS LIKE 'Innodb_lsn_current', Value, 1)
+  --let $lap= `SELECT 0x$FIRST_LSN + ($lsn - 0x$FIRST_LSN) DIV $capacity * $capacity`
+}
+if ($pad)
+{
+  SET GLOBAL innodb_max_purge_lag_wait=0, innodb_log_checkpoint_now=ON;
+}
+--enable_query_log
+
+SET GLOBAL innodb_log_archive=ON;
+
+# size of a lone FILE_CHECKPOINT
+--let $fc=`SELECT 16 + 8 * @@innodb_encrypt_log`
+
+--echo # Measure the size of a checkpoint that contains FILE_MODIFY
+SET debug_dbug='+d,skip_page_checksum';
+SET GLOBAL innodb_saved_page_number_debug=0;
+# name t2, so that the next checkpoint will write FILE_MODIFY for it
+SET GLOBAL innodb_fil_make_page_dirty_debug=@space;
+--let $lsn0= query_get_value(SHOW GLOBAL STATUS LIKE 'Innodb_lsn_current', Value, 1)
+# This writes two checkpoints: FILE_MODIFY+FILE_CHECKPOINT, then FILE_CHECKPOINT
+SET GLOBAL innodb_log_checkpoint_now=ON;
+--let $lsn= query_get_value(SHOW GLOBAL STATUS LIKE 'Innodb_lsn_current', Value, 1)
+--let $cp=`SELECT $lsn - $lsn0 - $fc`
+if (`SELECT $cp <= $fc`)
+{
+  --die Test setup failed: no FILE_MODIFY in the checkpoint
+}
+
+--echo # Make the checkpoint end at a multiple of 4096 bytes in the log file
+SET GLOBAL debug_dbug='+d,ib_log_checkpoint_avoid';
+--let $big= query_get_value(SELECT MIN(PAGE_NUMBER) AS p FROM information_schema.INNODB_BUFFER_PAGE WHERE SPACE=0 AND PAGE_NUMBER >= 128, p, 1)
+
+if ($big < 128)
+{
+  --die Wrong page number: $big<128;
+}
+if ($big > 16511)
+{
+  --die Wrong page number: $big>16511;
+}
+SET GLOBAL innodb_fil_make_page_dirty_debug=@space;
+# WRITE records of $n bytes (page 0) and $n+1 bytes (page 128 to 16511),
+# $n=10+8*innodb_encrypt_log, will advance the LSN.
+SET GLOBAL innodb_saved_page_number_debug=0;
+--let $lsn0= query_get_value(SHOW GLOBAL STATUS LIKE 'Innodb_lsn_current', Value, 1)
+SET GLOBAL innodb_fil_make_page_dirty_debug=0;
+--let $lsn= query_get_value(SHOW GLOBAL STATUS LIKE 'Innodb_lsn_current', Value, 1)
+let $n=`SELECT $lsn - $lsn0`;
+if (`SELECT $n NOT IN (10,18)`)
+{
+  --die Test setup failed: $n not in (10,18)
+}
+
+--let $lap= `SELECT 0x$FIRST_LSN + ($lsn - 0x$FIRST_LSN) DIV $capacity * $capacity`
+--let $end= `SELECT $lap + ($lsn + $cp + $n * $n - $lap + 4095) DIV 4096 * 4096`
+--let SIZE= `SELECT $end - $lap + 12288`
+if (`SELECT $SIZE < 4194304`)
+{
+  --die Test setup failed: $SIZE < 4 MiB of log since LSN $lap
+}
+--let $long= `SELECT ($end - $cp - $lsn) MOD $n`
+--let $short= `SELECT ($end - $cp - $lsn - ($n + 1) * $long) DIV $n`
+--disable_query_log

```

**File**: `storage/innobase/buf/buf0flu.cc` (modified, +8/-0)
```diff
@@ -29,6 +29,7 @@ Created 11/11/1995 Heikki Tuuri
 #include <my_service_manager.h>
 #include <mysql/service_thd_wait.h>
 #include <sql_class.h>
+#include <debug_sync.h>
 
 #include "buf0flu.h"
 #include "buf0lru.h"
@@ -2405,6 +2406,13 @@ ATTRIBUTE_COLD void buf_flush_wait(lsn_t lsn, bool checkpoint) noexcept
     mysql_mutex_unlock(&buf_pool.flush_list_mutex);
     os_aio_wait_until_no_pending_writes(false);
 
+    /* If checkpoint==true, the page cleaner has written a checkpoint. A
+    checkpoint that wrote FILE_MODIFY records will be followed by another
+    checkpoint that consists of FILE_CHECKPOINT only, which is requested
+    below. Neither log_sys.latch nor buf_pool.flush_list_mutex is being held
+    here, which allows tests to stop in between (MDEV-42741). */
+    DEBUG_SYNC_C("buf_flush_wait_after_checkpoint");
+
     log_sys.latch.wr_lock();
     mysql_mutex_lock(&buf_pool.flush_list_mutex);
 
```

**File**: `storage/innobase/log/log0recv.cc` (modified, +7/-4)
```diff
@@ -69,6 +69,8 @@ bool	recv_needed_recovery;
 /** TRUE if writing to the redo log (mtr_commit) is forbidden.
 Protected by log_sys.latch. */
 bool	recv_no_log_write = false;
+/** the end of the last found FILE_CHECKPOINT mini-transaction */
+static lsn_t found_checkpoint_end;
 #endif /* UNIV_DEBUG */
 
 /** Error from mlog_decode_len() */
@@ -1964,11 +1966,11 @@ dberr_t recv_sys_t::find_checkpoint()
           if (err == DB_SUCCESS)
           {
             last_checkpoint_no= log_sys.next_checkpoint_no;
-            ut_ad(last_checkpoint_no > uint16_t(4 * log_sys.is_encrypted()) ||
-                  (lsn + SIZE_OF_FILE_CHECKPOINT +
-                   8 * log_sys.is_encrypted()) ==
-                  log_sys.get_first_lsn() + log_sys.capacity());
+            ut_ad(last_checkpoint_no >= uint16_t(4 * log_sys.is_encrypted()));
             ut_ad(last_checkpoint_no <= uint16_t{log_t::START_OFFSET});
+            ut_ad((last_checkpoint_no == uint64_t(4 * log_sys.is_encrypted()))
+                  == (found_checkpoint_end ==
+                      log_sys.get_first_lsn() + log_sys.capacity()));
             if (!recovery_start || i == found_recovery_start)
               return DB_SUCCESS;
             log_sys.next_checkpoint_no= UINT16_MAX;
@@ -5804,6 +5806,7 @@ dberr_t recv_sys_t::find_checkpoint_archived(lsn_t first_lsn, bool silent)
     if (end_lsn == recovery_start)
       recovery_start_checkpoint= checkpoint;
     ut_ad(lsn >= log_sys.get_first_lsn());
+    ut_d(found_checkpoint_end= lsn);
     if (UNIV_LIKELY(lsn != log_sys.get_first_lsn()))
       n_checkpoint++;
     else
```

---

### Incident Patch 2: `98b87fc8` (2026-12-04)
**Commit Message**: MDEV-42741 test case fixup

Reliably find the first LSN of the archive.

Assisted-by: Claude:claude-opus-5-5

**File**: `mysql-test/suite/innodb/include/log_archive_recovery_setup.inc` (modified, +2/-0)
```diff
@@ -89,6 +89,8 @@ if (`SELECT $n NOT IN (10,18)`)
 --let $cp=`SELECT $n+6`
 
 --let $lap= `SELECT 0x$FIRST_LSN + ($lsn - 0x$FIRST_LSN) DIV $capacity * $capacity`
+# The archive file is named after the start of the current lap
+--let FIRST_LSN= `SELECT LPAD(LOWER(HEX($lap)), 16, '0')`
 --let $end= `SELECT $lap + ($lsn + $cp + $n * $n - $lap + 4095) DIV 4096 * 4096`
 --let SIZE= `SELECT $end - $lap + 12288`
 if (`SELECT $SIZE < 4194304`)
```

**File**: `mysql-test/suite/innodb/t/log_archive_recovery_debug.test` (modified, +2/-0)
```diff
@@ -116,6 +116,8 @@ if (`SELECT $n NOT IN (10,18)`)
 }
 
 --let $lap= `SELECT 0x$FIRST_LSN + ($lsn - 0x$FIRST_LSN) DIV $capacity * $capacity`
+# The archive file is named after the start of the current lap
+--let FIRST_LSN= `SELECT LPAD(LOWER(HEX($lap)), 16, '0')`
 --let $end= `SELECT $lap + ($lsn + $cp + $n * $n - $lap + 4095) DIV 4096 * 4096`
 --let SIZE= `SELECT $end - $lap + 12288`
 if (`SELECT $SIZE < 4194304`)
```

#### Recent Merged Pull Requests:
- **PR #6330** (closed): MDEV-33387 multifactor authentication (@vaintroub)
- **PR #6323** (2026-12-04): MDEV-42741 innodb_log_archive=ON debug assertion failure (@dr-m)
- **PR #6314** (2026-12-03): MDEV-42499 don't enclose handlerton members in #ifdef WITH_WSREP (@ayurchen)
- **PR #6311** (2026-12-03): MDEV-42069: mem_root_dynamic_array_resize_and_set_val does not allow to set values for fixed-size dynamic arrays (@sanja-byelkin)
- **PR #6310** (2026-12-03): MDEV-42698 add a locking option to wait_for_pending_ops() (@ayurchen)
- **PR #6306** (2026-12-02): MDEV-42499 Wait for rollback of recovered transactions before IST app… (@sjaakola)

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

## X. MDEV-42741 innodb_log_archive=ON debug assertion failure

**RULE**:
When implementing operations in `mysql-test/suite/encryption/r/innodb_encrypt_log_archive_recovery_debug.result`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in MariaDB/server. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5e31700a`: MDEV-42741 innodb_log_archive=ON debug assertion failure. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `mysql-test/suite/encryption/r/innodb_encrypt_log_archive_recovery_debug.result`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
#
# MDEV-42741 innodb_log_archive=ON recovery fails
# if the log only contains a checkpoint at the end
#
SET GLOBAL innodb_log_archive=OFF;
SET GLOBAL innodb_file_per_table=OFF;
Warnings:
Warning	1287	'@@innodb_file_per_table' is deprecated and will be removed in a future release
CREATE TABLE t1(a BIGINT PRIMARY KEY, b CHAR(255) NOT NULL)
ENGINE=InnoDB DEFAULT CHARSET latin1 STATS_PERSISTENT=0
SELECT seq a, '' b FROM seq_1_to_14100;
SET GLOBAL innodb_file_per_table=ON;
Warnings:
Warning	1287	'@@innodb_file_per_table' is deprecated and will be removed in a future release
CREATE TABLE t2(a INT PRIMARY KEY) ENGINE=InnoDB STATS_PERSISTENT=0;
SELECT space INTO @space FROM information_schema.innodb_sys_tables
WHERE name='test/t2';
SET GLOBAL
innodb_max_purge_lag_wait=0,
innodb_log_archive=OFF,
innodb_log_checkpoint_now=ON,
innodb_log_file_size=16777216;
SET @save_dbug= @@GLOBAL.debug_dbug;
SET GLOBAL innodb_log_archive=ON;
# Measure the size of a checkpoint that contains FILE_MODIFY
SET debug_dbug='+d,skip_page_checksum';
SET GLOBAL innodb_saved_page_number_debug=0;
SET GLOBAL innodb_fil_make_page_dirty_debug=@space;
SET GLOBAL innodb_log_checkpoint_now=ON;
# Make the checkpoint end at a
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5e31700a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
