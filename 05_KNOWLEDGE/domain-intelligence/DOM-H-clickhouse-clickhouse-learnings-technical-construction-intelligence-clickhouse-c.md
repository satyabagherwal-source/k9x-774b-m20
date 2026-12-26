# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: clickhouse-clickhouse-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "clickhouse-clickhouse-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T06:26:06.581Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-clickhouse-clickhouse-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [clickhouse-clickhouse-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T06:26:06.581Z`  
> **Learning ID**: `LEARN-EVO-clickhouse-clickhouse-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from clickhouse-clickhouse-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/clickhouse-clickhouse-learnings.md`  
> **Source**: github ([https://github.com/ClickHouse/ClickHouse](https://github.com/ClickHouse/ClickHouse))  
> **Source Version**: `b014e72f`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-26T06:25:56.987Z  
> **Learning ID**: `learn-github-clickhouse-clickhouse`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): ClickHouse/ClickHouse

> **Canonical Artifact**: `07_PROJECT_LEARNING/clickhouse-clickhouse-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/ClickHouse/ClickHouse](https://github.com/ClickHouse/ClickHouse))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-26T06:25:56.850Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `ClickHouse/ClickHouse`
- **Description**: ClickHouse® is a real-time analytics database management system
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 51772 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `.claude/hooks/allow_investigate_cmds.py`
```
#!/usr/bin/env python3
"""PreToolUse hook for the investigate-ci reduced-prompt profile.

Auto-approves ONLY the exact safe command shapes the skill runs every time, so
they need no allow-list entry (whose wildcard tail cannot be constrained) and no
prompt. Three families:

  1. The play.clickhouse.com read-only SELECT history query.
  2. node .claude/tools/fetch_ci_report.js against known CI-report hosts, with
     only read/report flags (NO file-writing forms).
  3. mkdir -p tmp/investigate/<sha> where <sha> is 7-40 lowercase hex chars only
     (no path separators, no traversal, no shell composition).

The hook never auto-approves a write: --download-logs and stdout redirection are
deliberately excluded, because a string-pinned path cannot be made symlink-safe
(a planted tmp/investigate symlink would redirect the write outside). Those write
forms, and everything else, fall through to the normal permission prompt -- this
is an allowlist (default-deny). Both families also reject shell composition/
substitution, so the dangerous variants (curl --data-binary @<file>, $(...), a
second piped command, an arbitrary URL/host) prompt instead of running.

Output contract: print a PreToolUse "allow" decision only on a match; otherwise
print nothing and exit 0 so normal handling (the prompt) runs. Never emits "deny".
"""
import json
import re
import sys

# --- Family 1: the play.clickhouse.com read-only SELECT query -----------------
# Quote-delimited body that must start with SELECT and contain no " $ ` -- so
# @file, a second --data-binary, and $(...)/backtick substitution all fail.
PLAY = re.compile(
    r"""curl -sS 'https://play\.clickhouse\.com/\?user=play' --data-binary "\s*SELECT[^"$`]*\""""
)

# --- Family 2: fetch_ci_report.js against known CI-report hosts ---------------
# Full-match allowlist. The URL is quote-delimited and excludes " $ ` so it
# cannot break out or inject substitution, even though it may contain & ? = (a
# query string). Flags are an allowlist; --download-logs and stdout redirect are
# pinned to tmp/investigate. Anything outside this exact structure -- chaining,
# pipes, extra redirects, other hosts/flags -- fails to match and prompts.
FETCH = re.compile(
    r"node \.claude/tools/fetch_ci_report\.js "
    r'"(?:https://s3\.amazonaws\.com/clickhouse-test-reports/'
    r"|https://d1k2gkhrlfqv31\.cloudfront\.net/clickhouse-test-reports-private/"
    r'|https://github\.com/ClickHouse/ClickHouse/(?:pull|issues)/)[^"$`]*"'
    r"(?: (?:--failed|--cidb|--all|--links|--binary"
    r"|--report [0-9]+"
    r"|--credentials [^\s\"$`;|&<>]+))*"
    r"(?: 2>&1| 2>/dev/null)?"
)


def play_ok(command: str) -> bool:
    return bool(PLAY.fullmatch(command))


def fetch_ok(command: str) -> bool:
    # Reject path traversal: the tmp/investigate path class permits '.', so '..'
    # would otherwise let --download-logs / > escape the scratch dir. Legit fetch
    # commands (URL + flags + tmp paths) never contain '..'.
    if ".." in command:
        return False
    return bool(FETCH.fullmatch(command))


# --- Family 3: mkdir for SHA working subdirectory ---
# Accepts only mkdir -p tmp/investigate/<7-40 lowercase hex chars>. The hex
# character class structurally excludes '/' and '.', so path traversal and nested
# subdirs are impossible to match. The end anchor blocks shell composition.
MKDIR_SHA = re.compile(r"mkdir -p tmp/investigate/[0-9a-f]{7,40}$")


def mkdir_sha_ok(command: str) -> bool:
    return bool(MKDIR_SHA.fullmatch(command))


def main() -> None:
    try:
        data = json.load(sys.stdin)
    except Exception:
        return  # malformed input -> no decision -> prompt

    if data.get("tool_name") != "Bash":
        return

    command = data.get("tool_input", {}).get("command", "").strip()
    if play_ok(command) or fetch_ok(command) or mkdir_sha_ok(command):
        print(
            json.dumps(
                {
                    "hookSpecificOutput": {
                        "hookEventName": "PreToolUse",
                        "permissionDecision": "allow",
                        "permissionDecisionReason": "exact read-only investigate-ci command shape",
                    }
                }
            )
        )


if __name__ == "__main__":
    main()

```

### Core Architecture Module: `base/libcxx-external-threading/StdMutexHooks.h`
```
#pragma once

struct StdMutexHooks
{
    void (*before_lock)();
    void (*after_lock)();
    void (*before_unlock)();
    void (*after_unlock)();
};

void setStdMutexHooks(const StdMutexHooks * hooks);

```

### Core Architecture Module: `base/poco/Foundation/include/Poco/NotificationQueue.h`
```
//
// NotificationQueue.h
//
// Library: Foundation
// Package: Notifications
// Module:  NotificationQueue
//
// Definition of the NotificationQueue class.
//
// Copyright (c) 2004-2006, Applied Informatics Software Engineering GmbH.
// and Contributors.
//
// SPDX-License-Identifier:	BSL-1.0
//


#ifndef Foundation_NotificationQueue_INCLUDED
#define Foundation_NotificationQueue_INCLUDED


#include <deque>
#include "Poco/Event.h"
#include "Poco/Foundation.h"
#include "Poco/Mutex.h"
#include "Poco/Notification.h"


namespace Poco
{


class NotificationCenter;


class Foundation_API NotificationQueue
/// A NotificationQueue object provides a way to implement asynchronous
/// notifications. This is especially useful for sending notifications
/// from one thread to another, for example from a background thread to
/// the main (user interface) thread.
///
/// The NotificationQueue can also be used to distribute work from
/// a controlling thread to one or more worker threads. Each worker thread
/// repeatedly calls waitDequeueNotification() and processes the
/// returned notification. Special care must be taken when shutting
/// down a queue with worker threads waiting for notifications.
/// The recommended sequence to shut down and destroy the queue is to
///   1. set a termination flag for every worker thread
///   2. call the wakeUpAll() method
///   3. join each worker thread
///   4. destroy the notification queue.
{
public:
    using NfQueue = std::deque<Notification::Ptr>;

    NotificationQueue();
    /// Creates the NotificationQueue.

    ~NotificationQueue();
    /// Destroys the NotificationQueue.

    void enqueueNotification(Notification::Ptr pNotification);
    /// Enqueues the given notification by adding it to
    /// the end of the queue (FIFO).
    /// The queue takes ownership of the notification, thus
    /// a call like
    ///     notificationQueue.enqueueNotification(new MyNotification);
    /// does not result in a memory leak.

    void enqueueUrgentNotification(Notification::Ptr pNotification);
    /// Enqueues the given notification by adding it to
    /// the front of the queue (LIFO). The event therefore gets processed
    /// before all other events already in the queue.
    /// The queue takes ownership of the notification, thus
    /// a call like
    ///     notificationQueue.enqueueUrgentNotification(new MyNotification);
    /// does not result in a memory leak.

    Notification * dequeueNotification();
    /// Dequeues the next pending notification.
    /// Returns 0 (null) if no notification is available.
    /// The caller gains ownership of the notification and
    /// is expected to release it when done with it.
    ///
    /// It is highly recommended that the result is immediately
    /// assigned to a Notification::Ptr, to avoid potential
    /// memory management issues.

    Notification * waitDequeueNotification();
    /// Dequeues the next pending notification.
    /// If no notification is available, waits for a notification
    /// to be enqueued.
    /// The caller gains ownership of the notification and
    /// is expected to release it when done with it.
    /// This method returns 0 (null) if wakeUpWaitingThreads()
    /// has been called by another thread.
    ///
    /// It is highly recommended that the result is immediately
    /// assigned to a Notification::Ptr, to avoid potential
    /// memory management issues.

    Notification * waitDequeueNotification(long milliseconds);
    /// Dequeues the next pending notification.
    /// If no notification is available, waits for a notification
    /// to be enqueued up to the specified time.
    /// Returns 0 (null) if no notification is available.
    /// The caller gains ownership of the notification and
    /// is expected to release it when done with it.
    ///
    /// It is highly recommended that the result is immediately
    /// assigned to a Notification::Ptr, to avoid potential
    /// memory management issues.

    void dispatch(NotificationCenter & notificationCenter);
    /// Dispatches all queued notifications to the given
    /// notification center.

    void wakeUpAll();
    /// Wakes up all threads that wait for a notification.

    bool empty() const;
    /// Returns true iff the queue is empty.

    int size() const;
    /// Returns the number of notifications in the queue.

    void clear();
    /// Removes all notifications from the queue.

    NfQueue getCurrentQueueAndClear();

    bool hasIdleThreads() const;
    /// Returns true if the queue has at least one thread waiting
    /// for a notification.

    static NotificationQueue & defaultQueue();
    /// Returns a reference to the default
    /// NotificationQueue.

protected:
    Notification::Ptr dequeueOne();

private:
    struct WaitInfo
    {
        Notification::Ptr pNf;
        Event nfAvailable;
    };
    typedef std::deque<WaitInfo *> WaitQueue;

    NfQueue _nfQueue;
    WaitQueue _waitQueue;
    mutable FastMutex _mutex;
};


} // namespace Poco


#endif // Foundation_NotificationQueue_INCLUDED

```

### Core Architecture Module: `base/poco/Foundation/include/Poco/StreamUtil.h`
```
//
// StreamUtil.h
//
// Library: Foundation
// Package: Streams
// Module:  StreamUtil
//
// Stream implementation support.
//
// Copyright (c) 2005-2006, Applied Informatics Software Engineering GmbH.
// and Contributors.
//
// SPDX-License-Identifier:	BSL-1.0
//


#ifndef Foundation_StreamUtil_INCLUDED
#define Foundation_StreamUtil_INCLUDED


#include "Poco/Foundation.h"


// poco_ios_init
//
// This is a workaround for a bug in the Dinkumware
// implementation of iostreams.
//
// Calling basic_ios::init() multiple times for the
// same basic_ios instance results in a memory leak
// caused by the ios' locale being allocated more than
// once, each time overwriting the old pointer.
// This usually occurs in the following scenario:
//
// class MyStreamBuf: public std::streambuf
// {
//     ...
// };
//
// class MyIOS: public virtual std::ios
// {
// public:
//     MyIOS()
//     {
//         init(&_buf);
//     }
// protected:
//     MyStreamBuf _buf;
// };
//
// class MyIStream: public MyIOS, public std::istream
// {
//     ...
// };
//
// In this scenario, std::ios::init() is called twice
// (the first time by the MyIOS constructor, the second
// time by the std::istream constructor), resulting in
// two locale objects being allocated, the pointer second
// one overwriting the pointer to the first one and thus
// causing a memory leak.
//
// The workaround is to call init() only once for each
// stream object - by the istream, ostream or iostream
// constructor, and not calling init() in ios-derived
// base classes.
//
// Some stream implementations, however, require that
// init() is called in the MyIOS constructor.
// Therefore we replace each call to init() with
// the poco_ios_init macro defined below.
//
// Also this macro will adjust exceptions() flags, since by default std::ios
// will hide exceptions, while in ClickHouse it is better to pass them through.


#if !defined(POCO_IOS_INIT_HACK)
// Microsoft Visual Studio with Dinkumware STL (but not STLport)
#endif


#if defined(POCO_IOS_INIT_HACK)
#    define poco_ios_init(buf)
#else
#    define poco_ios_init(buf) do {                         \
    init(buf);                                              \
    this->exceptions(std::ios::badbit);                     \
} while (0)
#endif


#endif // Foundation_StreamUtil_INCLUDED

```

### Core Architecture Module: `base/poco/Foundation/src/NotificationQueue.cpp`
```
//
// NotificationQueue.cpp
//
// Library: Foundation
// Package: Notifications
// Module:  NotificationQueue
//
// Copyright (c) 2004-2006, Applied Informatics Software Engineering GmbH.
// and Contributors.
//
// SPDX-License-Identifier:	BSL-1.0
//


#include "Poco/NotificationQueue.h"
#include "Poco/NotificationCenter.h"
#include "Poco/Notification.h"
#include "Poco/SingletonHolder.h"


namespace Poco {


NotificationQueue::NotificationQueue()
{
}


NotificationQueue::~NotificationQueue()
{
	try
	{
		clear();
	}
	catch (...)
	{
		poco_unexpected();
	}
}


void NotificationQueue::enqueueNotification(Notification::Ptr pNotification)
{
	poco_check_ptr (pNotification);
	FastMutex::ScopedLock lock(_mutex);
	if (_waitQueue.empty())
	{
		_nfQueue.push_back(pNotification);
	}
	else
	{
		WaitInfo* pWI = _waitQueue.front();
		_waitQueue.pop_front();
		pWI->pNf = pNotification;
		pWI->nfAvailable.set();
	}	
}


void NotificationQueue::enqueueUrgentNotification(Notification::Ptr pNotification)
{
	poco_check_ptr (pNotification);
	FastMutex::ScopedLock lock(_mutex);
	if (_waitQueue.empty())
	{
		_nfQueue.push_front(pNotification);
	}
	else
	{
		WaitInfo* pWI = _waitQueue.front();
		_waitQueue.pop_front();
		pWI->pNf = pNotification;
		pWI->nfAvailable.set();
	}	
}


Notification* NotificationQueue::dequeueNotification()
{
	FastMutex::ScopedLock lock(_mutex);
	return dequeueOne().duplicate();
}


Notification* NotificationQueue::waitDequeueNotification()
{
	Notification::Ptr pNf;
	WaitInfo* pWI = 0;
	{
		FastMutex::ScopedLock lock(_mutex);
		pNf = dequeueOne();
		if (pNf) return pNf.duplicate();
		pWI = new WaitInfo;
		_waitQueue.push_back(pWI);
	}
	pWI->nfAvailable.wait();
	pNf = pWI->pNf;
	delete pWI;
	return pNf.duplicate();
}


Notification* NotificationQueue::waitDequeueNotification(long milliseconds)
{
	Notification::Ptr pNf;
	WaitInfo* pWI = 0;
	{
		FastMutex::ScopedLock lock(_mutex);
		pNf = dequeueOne();
		if (pNf) return pNf.duplicate();
		pWI = new WaitInfo;
		_waitQueue.push_back(pWI);
	}
	if (pWI->nfAvailable.tryWait(milliseconds))
	{
		pNf = pWI->pNf;
	}
	else
	{
		FastMutex::ScopedLock lock(_mutex);
		pNf = pWI->pNf;
		for (WaitQueue::iterator it = _waitQueue.begin(); it != _waitQueue.end(); ++it)
		{
			if (*it == pWI)
			{
				_waitQueue.erase(it);
				break;
			}
		}
	}
	delete pWI;
	return pNf.duplicate();
}


void NotificationQueue::dispatch(NotificationCenter& notificationCenter)
{
	FastMutex::ScopedLock lock(_mutex);
	Notification::Ptr pNf = dequeueOne();
	while (pNf)
	{
		notificationCenter.postNotification(pNf);
		pNf = dequeueOne();
	}
}


void NotificationQueue::wakeUpAll()
{
	FastMutex::ScopedLock lock(_mutex);
	for (WaitQueue::iterator it = _waitQueue.begin(); it != _waitQueue.end(); ++it)
	{
		(*it)->nfAvailable.set();
	}
	_waitQueue.clear();
}


bool NotificationQueue::empty() const
{
	FastMutex::ScopedLock lock(_mutex);
	return _nfQueue.empty();
}

	
int NotificationQueue::size() const
{
	FastMutex::ScopedLock lock(_mutex);
	return static_cast<int>(_nfQueue.size());
}


void NotificationQueue::clear()
{
	FastMutex::ScopedLock lock(_mutex);
	_nfQueue.clear();	
}

NotificationQueue::NfQueue NotificationQueue::getCurrentQueueAndClear()
{
    FastMutex::ScopedLock lock(_mutex);
    NfQueue nf;
    std::swap(_nfQueue, nf);
    return nf;
}

bool NotificationQueue::hasIdleThreads() const
{
	FastMutex::ScopedLock lock(_mutex);
	return !_waitQueue.empty();
}


Notification::Ptr NotificationQueue::dequeueOne()
{
	Notification::Ptr pNf;
	if (!_nfQueue.empty())
	{
		pNf = _nfQueue.front();
		_nfQueue.pop_front();
	}
	return pNf;
}


namespace
{
	static SingletonHolder<NotificationQueue> sh;
}


NotificationQueue& NotificationQueue::defaultQueue()
{
	return *sh.get();
}


} // namespace Poco

```

### Core Architecture Module: `base/poco/Foundation/src/pcre_string_utils.c`
```
/*************************************************
*      Perl-Compatible Regular Expressions       *
*************************************************/

/* PCRE is a library of functions to support regular expressions whose syntax
and semantics are as close as possible to those of the Perl 5 language.

                       Written by Philip Hazel
           Copyright (c) 1997-2014 University of Cambridge

-----------------------------------------------------------------------------
Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

    * Redistributions of source code must retain the above copyright notice,
      this list of conditions and the following disclaimer.

    * Redistributions in binary form must reproduce the above copyright
      notice, this list of conditions and the following disclaimer in the
      documentation and/or other materials provided with the distribution.

    * Neither the name of the University of Cambridge nor the names of its
      contributors may be used to endorse or promote products derived from
      this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE
LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.
-----------------------------------------------------------------------------
*/


/* This module contains internal functions for comparing and finding the length
of strings for different data item sizes. */

#include "pcre_config.h"
#include "pcre_internal.h"

#ifndef COMPILE_PCRE8

/*************************************************
*           Compare string utilities             *
*************************************************/

/* The following two functions compares two strings. Basically a strcmp
for non 8 bit characters.

Arguments:
  str1        first string
  str2        second string

Returns:      0 if both string are equal (like strcmp), 1 otherwise
*/

int
PRIV(strcmp_uc_uc)(const pcre_uchar *str1, const pcre_uchar *str2)
{
pcre_uchar c1;
pcre_uchar c2;

while (*str1 != '\0' || *str2 != '\0')
  {
  c1 = *str1++;
  c2 = *str2++;
  if (c1 != c2)
    return ((c1 > c2) << 1) - 1;
  }
/* Both length and characters must be equal. */
return 0;
}

#ifdef COMPILE_PCRE32

int
PRIV(strcmp_uc_uc_utf)(const pcre_uchar *str1, const pcre_uchar *str2)
{
pcre_uchar c1;
pcre_uchar c2;

while (*str1 != '\0' || *str2 != '\0')
  {
  c1 = UCHAR21INC(str1);
  c2 = UCHAR21INC(str2);
  if (c1 != c2)
    return ((c1 > c2) << 1) - 1;
  }
/* Both length and characters must be equal. */
return 0;
}

#endif /* COMPILE_PCRE32 */

int
PRIV(strcmp_uc_c8)(const pcre_uchar *str1, const char *str2)
{
const pcre_uint8 *ustr2 = (pcre_uint8 *)str2;
pcre_uchar c1;
pcre_uchar c2;

while (*str1 != '\0' || *ustr2 != '\0')
  {
  c1 = *str1++;
  c2 = (pcre_uchar)*ustr2++;
  if (c1 != c2)
    return ((c1 > c2) << 1) - 1;
  }
/* Both length and characters must be equal. */
return 0;
}

#ifdef COMPILE_PCRE32

int
PRIV(strcmp_uc_c8_utf)(const pcre_uchar *str1, const char *str2)
{
const pcre_uint8 *ustr2 = (pcre_uint8 *)str2;
pcre_uchar c1;
pcre_uchar c2;

while (*str1 != '\0' || *ustr2 != '\0')
  {
  c1 = UCHAR21INC(str1);
  c2 = (pcre_uchar)*ustr2++;
  if (c1 != c2)
    return ((c1 > c2) << 1) - 1;
  }
/* Both length and characters must be equal. */
return 0;
}

#endif /* COMPILE_PCRE32 */

/* The following two functions compares two, fixed length
strings. Basically an strncmp for non 8 bit characters.

Arguments:
  str1        first string
  str2        second string
  num         size of the string

Returns:      0 if both string are equal (like strcmp), 1 otherwise
*/

int
PRIV(strncmp_uc_uc)(const pcre_uchar *str1, const pcre_uchar *str2, unsigned int num)
{
pcre_uchar c1;
pcre_uchar c2;

while (num-- > 0)
  {
  c1 = *str1++;
  c2 = *str2++;
  if (c1 != c2)
    return ((c1 > c2) << 1) - 1;
  }
/* Both length and characters must be equal. */
return 0;
}

int
PRIV(strncmp_uc_c8)(const pcre_uchar *str1, const char *str2, unsigned int num)
{
const pcre_uint8 *ustr2 = (pcre_uint8 *)str2;
pcre_uchar c1;
pcre_uchar c2;

while (num-- > 0)
  {
  c1 = *str1++;
  c2 = (pcre_uchar)*ustr2++;
  if (c1 != c2)
    return ((c1 > c2) << 1) - 1;
  }
/* Both length and characters must be equal. */
return 0;
}

/* The following function returns with the length of
a zero terminated string. Basically an strlen for non 8 bit characters.

Arguments:
  str         string

Returns:      length of the string
*/

unsigned int
PRIV(strlen_uc)(const pcre_uchar *str)
{
unsigned int len = 0;
while (*str++ != 0)
  len++;
return len;
}

#endif /* !COMPILE_PCRE8 */

/* End of pcre_string_utils.c */

```

### Core Architecture Module: `base/poco/NetSSL_OpenSSL/include/Poco/Net/Utility.h`
```
//
// Utility.h
//
// Library: NetSSL_OpenSSL
// Package: SSLCore
// Module:  Utility
//
// Definition of the Utility class.
//
// Copyright (c) 2006-2009, Applied Informatics Software Engineering GmbH.
// and Contributors.
//
// SPDX-License-Identifier:	BSL-1.0
//


#ifndef NetSSL_Utility_INCLUDED
#define NetSSL_Utility_INCLUDED


#include "Poco/Net/Context.h"
#include "Poco/Net/NetSSL.h"


namespace Poco
{
namespace Net
{


    class NetSSL_API Utility
    /// This class provides various helper functions for working
    /// with the OpenSSL library.
    {
    public:
        static Context::VerificationMode convertVerificationMode(const std::string & verMode);
        /// Non-case sensitive conversion of a string to a VerificationMode enum.
        /// If verMode is illegal an InvalidArgumentException is thrown.

        static std::string convertCertificateError(long errCode);
        /// Converts an SSL certificate handling error code into an error message.

        static std::string getLastError();
        /// Returns the last error from the error stack

        static void clearErrorStack();
        /// Clears the error stack
    };


}
} // namespace Poco::Net


#endif // NetSSL_Utility_INCLUDED

```

### Core Architecture Module: `base/poco/NetSSL_OpenSSL/src/Utility.cpp`
```
//
// Utility.cpp
//
// Library: NetSSL_OpenSSL
// Package: SSLCore
// Module:  Utility
//
// Copyright (c) 2006-2009, Applied Informatics Software Engineering GmbH.
// and Contributors.
//
// SPDX-License-Identifier:	BSL-1.0
//


#include "Poco/Net/Utility.h"
#include "Poco/String.h"
#include "Poco/Util/OptionException.h"
#include <openssl/err.h>


namespace Poco {
namespace Net {


Context::VerificationMode Utility::convertVerificationMode(const std::string& vMode)
{
	std::string mode = Poco::toLower(vMode);
	Context::VerificationMode verMode = Context::VERIFY_STRICT;

	if (mode == "none")
		verMode = Context::VERIFY_NONE;
	else if (mode == "relaxed")
		verMode = Context::VERIFY_RELAXED;
	else if (mode == "strict")
		verMode = Context::VERIFY_STRICT;
	else if (mode == "once")
		verMode = Context::VERIFY_ONCE;
	else
		throw Poco::InvalidArgumentException("Invalid verification mode. Should be relaxed, strict or once but got", vMode);

	return verMode;
}


std::string Utility::convertCertificateError(long errCode)
{
	std::string errMsg(X509_verify_cert_error_string(errCode));
	return errMsg;
}


std::string Utility::getLastError()
{
	unsigned long errCode = ERR_get_error();
	if (errCode != 0)
	{
		char buffer[256];
		ERR_error_string_n(errCode, buffer, sizeof(buffer));
		return std::string(buffer);
	}
	else return "No error";
}


void Utility::clearErrorStack()
{
	ERR_clear_error();
}


} } // namespace Poco::Net

```

### Core Architecture Module: `base/poco/Util/include/Poco/Util/AbstractConfiguration.h`
```
//
// AbstractConfiguration.h
//
// Library: Util
// Package: Configuration
// Module:  AbstractConfiguration
//
// Definition of the AbstractConfiguration class.
//
// Copyright (c) 2004-2006, Applied Informatics Software Engineering GmbH.
// and Contributors.
//
// SPDX-License-Identifier:	BSL-1.0
//


#ifndef Util_AbstractConfiguration_INCLUDED
#define Util_AbstractConfiguration_INCLUDED


#include <vector>
#include "Poco/BasicEvent.h"
#include "Poco/Mutex.h"
#include "Poco/RefCountedObject.h"
#include "Poco/Util/Util.h"


namespace Poco
{
namespace Util
{


    class Util_API AbstractConfiguration : public Poco::RefCountedObject
    /// AbstractConfiguration is an abstract base class for different
    /// kinds of configuration data, such as INI files, property files,
    /// XML configuration files or the Windows Registry.
    ///
    /// Configuration property keys have a hierarchical format, consisting
    /// of names separated by periods. The exact interpretation of key names
    /// is up to the actual subclass implementation of AbstractConfiguration.
    /// Keys are case sensitive.
    ///
    /// A value is never expanded: `${...}` in a value is plain text and not a reference to another property
    /// or to an environment variable.
    ///
    /// All public methods are synchronized, so the class is safe for multithreaded use.
    /// AbstractConfiguration implements reference counting based garbage collection.
    ///
    /// Subclasses must override the getRaw(), setRaw() and enumerate() methods.
    {
    public:
        typedef std::vector<std::string> Keys;

        class KeyValue
        /// A key-value pair, used as event argument.
        {
        public:
            KeyValue(const std::string & key, std::string & value) : _key(key), _value(value) { }

            const std::string & key() const { return _key; }

            const std::string & value() const { return _value; }

            std::string & value() { return _value; }

        private:
            const std::string & _key;
            std::string & _value;
        };

        Poco::BasicEvent<KeyValue> propertyChanging;
        /// Fired before a property value is changed or
        /// a new property is created.
        ///
        /// Can be used to check or fix a property value,
        /// or to cancel the change by throwing an exception.
        ///
        /// The event delegate can use one of the get...() functions
        /// to obtain the current property value.

        Poco::BasicEvent<const KeyValue> propertyChanged;
        /// Fired after a property value has been changed
        /// or a property has been created.

        Poco::BasicEvent<const std::string> propertyRemoving;
        /// Fired before a property is removed by a
        /// call to remove().
        ///
        /// Note: This will even be fired if the key
        /// does not exist and the remove operation will
        /// fail with an exception.

        Poco::BasicEvent<const std::string> propertyRemoved;
        /// Fired after a property has been removed by
        /// a call to remove().

        AbstractConfiguration();
        /// Creates the AbstractConfiguration.

        bool hasProperty(const std::string & key) const;
        /// Returns true iff the property with the given key exists.

        bool hasOption(const std::string & key) const;
        /// Returns true iff the property with the given key exists.
        ///
        /// Same as hasProperty().

        bool has(const std::string & key) const;
        /// Returns true iff the property with the given key exists.
        ///
        /// Same as hasProperty().

        std::string getString(const std::string & key) const;
        /// Returns the string value of the property with the given name.
        /// Throws a NotFoundException if the key does not exist.

        std::string getString(const std::string & key, const std::string & defaultValue) const;
        /// If a property with the given key exists, returns the property's string value,
        /// otherwise returns the given default value.

        int getInt(const std::string & key) const;
        /// Returns the int value of the property with the given name.
        /// Throws a NotFoundException if the key does not exist.
        /// Throws a SyntaxException if the property can not be converted
        /// to an int.
        /// Numbers starting with 0x are treated as hexadecimal.

        unsigned int getUInt(const std::string & key) const;
        /// Returns the unsigned int value of the property with the given name.
        /// Throws a NotFoundException if the key does not exist.
        /// Throws a SyntaxException if the property can not be converted
        /// to an unsigned int.
        /// Numbers starting with 0x are treated as hexadecimal.

        int getInt(const std::string & key, int defaultValue) const;
        /// If a property with the given key exists, returns the property's int value,
        /// otherwise returns the given default value.
        /// Throws a SyntaxException if the property can not be converted
        /// to an int.
        /// Numbers starting with 0x are treated as hexadecimal.

        unsigned int getUInt(const std::string & key, unsigned int defaultValue) const;
        /// If a property with the given key exists, returns the property's unsigned int
        /// value, otherwise returns the given default value.
        /// Throws a SyntaxException if the property can not be converted
        /// to an unsigned int.
        /// Numbers starting with 0x are treated as hexadecimal.


        Int64 getInt64(const std::string & key) const;
        /// Returns the Int64 value of the property with the given name.
        /// Throws a NotFoundException if the key does not exist.
        /// Throws a SyntaxException if the property can not be converted
        /// to an Int64.
        /// Numbers starting with 0x are treated as hexadecimal.

        UInt64 getUInt64(const std::string & key) const;
        /// Returns the UInt64 value of the property with the given name.
        /// Throws a NotFoundException if the key does not exist.
        /// Throws a SyntaxException if the property can not be converted
        /// to an UInt64.
        /// Numbers starting with 0x are treated as hexadecimal.

        Int64 getInt64(const std::string & key, Int64 defaultValue) const;
        /// If a property with the given key exists, returns the property's Int64 value,
        /// otherwise returns the given default value.
        /// Throws a SyntaxException if the property can not be converted
        /// to an Int64.
        /// Numbers starting with 0x are treated as hexadecimal.

        UInt64 getUInt64(const std::string & key, UInt64 defaultValue) const;
        /// If a property with the given key exists, returns the property's UInt64
        /// value, otherwise returns the given default value.
        /// Throws a SyntaxException if the property can not be converted
        /// to an UInt64.
        /// Numbers starting with 0x are treated as hexadecimal.


        double getDouble(const std::string & key) const;
        /// Returns the double value of the property with the given name.
        /// Throws a NotFoundException if the key does not exist.
        /// Throws a SyntaxException if the property can not be converted
        /// to a double.

        double getDouble(const std::string & key, double defaultValue) const;
        /// If a property with the given key exists, returns the property's double value,
        /// otherwise returns the given default value.
        /// Throws a SyntaxException if the property can not be converted
        /// to an double.

        bool getBool(const std::string & key) const;
        /// Returns the boolean value of the property with the given name.
        /// Throws a NotFoundException if the key does not exist.
        /// Throws a SyntaxException if the property can not be converted
        /// to a boolean.

        bool getBool(const std::string & key, bool defaultValue) const;
        /// If a property with the given key exists, returns the property's boolean value,
        /// otherwise returns the given default value.
        /// Throws a SyntaxException if the property can not be converted
        /// to a boolean.
        /// The following string values can be converted into a boolean:
        ///   - numerical values: non zero becomes true, zero becomes false
        ///   - strings: true, yes, on become true, false, no, off become false
        /// Case does not matter.

        std::string getHost(const std::string & key) const;
        /// Returns the string value of the host property with the given name.
        /// Throws a NotFoundException if the key does not exist.
        /// Throws a SyntaxException if the property is not a valid host (IP address or domain).

        std::string getHost(const std::string & key, const std::string & defaultValue) const;
        /// If a property with the given key exists, returns the host property's string value,
        /// otherwise returns the given default value.
        /// Throws a SyntaxException if the property is not a valid host (IP address or domain).

        virtual void setString(const std::string & key, const std::string & value);
        /// Sets the property with the given key to the given value.
        /// An already existing value for the key is overwritten.

        virtual void setInt(const std::string & key, int value);
        /// Sets the property with the given key to the given value.
        /// An already existing value for the key is overwritten.

        virtual void setUInt(const std::string & key, unsigned int value);
        /// Sets the property with the given key to the given value.
        /// An already existing value for the key is overwritten.


        virtual void setInt64(const std::string & key, Int64 value);
        /// Sets the property with th
```

### Core Architecture Module: `base/poco/Util/include/Poco/Util/Application.h`
```
//
// Application.h
//
// Library: Util
// Package: Application
// Module:  Application
//
// Definition of the Application class.
//
// Copyright (c) 2004-2006, Applied Informatics Software Engineering GmbH.
// and Contributors.
//
// SPDX-License-Identifier:	BSL-1.0
//


#ifndef Util_Application_INCLUDED
#define Util_Application_INCLUDED


#include "Poco/AutoPtr.h"
#include "Poco/Logger.h"
#include "Poco/Path.h"
#include "Poco/Timespan.h"
#include "Poco/Timestamp.h"
#include "Poco/Util/LayeredConfiguration.h"
#include "Poco/Util/OptionSet.h"
#include "Poco/Util/Subsystem.h"
#include "Poco/Util/Util.h"
#include <typeinfo>
#include <vector>


namespace Poco
{
namespace Util
{


    class OptionSet;


    class Util_API Application : public Subsystem
    /// The Application class implements the main subsystem
    /// in a process. The application class is responsible for
    /// initializing all its subsystems.
    ///
    /// Subclasses can and should override the following virtual methods:
    ///   - initialize() (the one-argument, protected variant)
    ///   - uninitialize()
    ///   - reinitialize()
    ///   - defineOptions()
    ///   - handleOption()
    ///   - main()
    ///
    /// The application's main logic should be implemented in
    /// the main() method.
    ///
    /// There may be at most one instance of the Application class
    /// in a process.
    ///
    /// The Application class maintains a LayeredConfiguration (available
    /// via the config() member function) consisting of:
    ///   - a MapConfiguration (priority -100) storing application-specific
    ///     properties, as well as properties from bound command line arguments.
    ///   - the configurations loaded with loadConfiguration().
    ///
    /// The Application class sets a few default properties in
    /// its configuration. These are:
    ///   - application.path: the absolute path to application executable
    ///   - application.name: the file name of the application executable
    ///   - application.baseName: the file name (excluding extension) of the application executable
    ///   - application.dir: the path to the directory where the application executable resides
    ///   - application.configDir: the path to the directory where user specific configuration files of the application should be stored.
    ///   - application.cacheDir: the path to the directory where user specific non-essential data files of the application should be stored.
    ///   - application.dataDir: the path to the directory where user specific data files of the application should be stored.
    ///   - application.tempDir: the path to the directory where user specific temporary files and other file objects of the application should be stored.
    ///
    /// If loadConfiguration() has never been called, application.configDir will be equal to application.dir.
    ///
    /// The POCO_APP_MAIN macro can be used to implement main(argc, argv).
    /// If POCO has been built with POCO_WIN32_UTF8, POCO_APP_MAIN supports
    /// Unicode command line arguments.
    {
    public:
        typedef std::vector<std::string> ArgVec;
        typedef Poco::AutoPtr<Subsystem> SubsystemPtr;
        typedef std::vector<SubsystemPtr> SubsystemVec;

        enum ExitCode
        /// Commonly used exit status codes.
        /// Based on the definitions in the 4.3BSD <sysexits.h> header file.
        {
            EXIT_OK = 0, /// successful termination
            EXIT_USAGE = 64, /// command line usage error
            EXIT_DATAERR = 65, /// data format error
            EXIT_NOINPUT = 66, /// cannot open input
            EXIT_NOUSER = 67, /// addressee unknown
            EXIT_NOHOST = 68, /// host name unknown
            EXIT_UNAVAILABLE = 69, /// service unavailable
            EXIT_SOFTWARE = 70, /// internal software error
            EXIT_OSERR = 71, /// system error (e.g., can't fork)
            EXIT_OSFILE = 72, /// critical OS file missing
            EXIT_CANTCREAT = 73, /// can't create (user) output file
            EXIT_IOERR = 74, /// input/output error
            EXIT_TEMPFAIL = 75, /// temp failure; user is invited to retry
            EXIT_PROTOCOL = 76, /// remote error in protocol
            EXIT_NOPERM = 77, /// permission denied
            EXIT_CONFIG = 78 /// configuration error
        };

        enum ConfigPriority
        {
            PRIO_APPLICATION = -100,
            PRIO_DEFAULT = 0
        };

        Application();
        /// Creates the Application.

        Application(int argc, char * argv[]);
        /// Creates the Application and calls init(argc, argv).

        void addSubsystem(Subsystem * pSubsystem);
        /// Adds a new subsystem to the application. The
        /// application immediately takes ownership of it, so that a
        /// call in the form
        ///     Application::instance().addSubsystem(new MySubsystem);
        /// is okay.

        void init(int argc, char * argv[]);
        /// Processes the application's command line arguments
        /// and sets the application's properties (e.g.,
        /// "application.path", "application.name", etc.).
        ///
        /// Note that as of release 1.3.7, init() no longer
        /// calls initialize(). This is now called from run().


        void init(const ArgVec & args);
        /// Processes the application's command line arguments
        /// and sets the application's properties (e.g.,
        /// "application.path", "application.name", etc.).
        ///
        /// Note that as of release 1.3.7, init() no longer
        /// calls initialize(). This is now called from run().

        bool initialized() const;
        /// Returns true iff the application is in initialized state
        /// (that means, has been initialized but not yet uninitialized).

        void setUnixOptions(bool flag);
        /// Specify whether command line option handling is Unix-style
        /// (flag == true; default) or Windows/OpenVMS-style (flag == false).
        ///
        /// This member function should be called from the constructor of
        /// a subclass to be effective.

        int loadConfiguration(int priority = PRIO_DEFAULT);
        /// Loads configuration information from a default location.
        ///
        /// The configuration(s) will be added to the application's
        /// LayeredConfiguration with the given priority.
        ///
        /// The configuration file(s) must be located in the same directory
        /// as the executable or a parent directory of it, and must have the
        /// same base name as the executable, with one of the following extensions:
        /// .properties, .ini or .xml.
        ///
        /// The .properties file, if it exists, is loaded first, followed
        /// by the .ini file and the .xml file.
        ///
        /// If the application is built in debug mode (the _DEBUG preprocessor
        /// macro is defined) and the base name of the application executable
        /// ends with a 'd', a config file without the 'd' ending its base name is
        /// also found.
        ///
        /// Example: Given the application "SampleAppd.exe", built in debug mode.
        /// Then loadConfiguration() will automatically find a configuration file
        /// named "SampleApp.properties" if it exists and if "SampleAppd.properties"
        /// cannot be found.
        ///
        /// Returns the number of configuration files loaded, which may be zero.
        ///
        /// This method must not be called before init(argc, argv)
        /// has been called.

        void loadConfiguration(const std::string & path, int priority = PRIO_DEFAULT);
        /// Loads configuration information from the file specified by
        /// the given path. The file type is determined by the file
        /// extension. The following extensions are supported:
        ///   - .properties - properties file (PropertyFileConfiguration)
        ///   - .ini        - initialization file (IniFileConfiguration)
        ///   - .xml        - XML file (XMLConfiguration)
        ///
        /// Extensions are not case sensitive.
        ///
        /// The configuration will be added to the application's
        /// LayeredConfiguration with the given priority.

        template <class C>
        C & getSubsystem() const;
        /// Returns a reference to the subsystem of the class
        /// given as template argument.
        ///
        /// Throws a NotFoundException if such a subsystem has
        /// not been registered.

        SubsystemVec & subsystems();
        /// Returns a reference to the subsystem list

        virtual int run();
        /// Runs the application by performing additional (un)initializations
        /// and calling the main() method.
        ///
        /// First calls initialize(), then calls main(), and
        /// finally calls uninitialize(). The latter will be called
        /// even if main() throws an exception. If initialize() throws
        /// an exception, main() will not be called and the exception
        /// will be propagated to the caller. If uninitialize() throws
        /// an exception, the exception will be propagated to the caller.

        std::string commandName() const;
        /// Returns the command name used to invoke the application.

        std::string commandPath() const;
        /// Returns the full command path used to invoke the application.

        LayeredConfiguration & config() const;
        /// Returns the application's configuration.

        Poco::Logger & logger() const;
        /// Returns the application's logger.
        ///
        /// Before the logging subsystem has been initialized, the
        /// application's logger is "ApplicationStartup", which is
        /// connected to a ConsoleChannel.
        ///
        /// After the logging subsystem has been initialized, which
        /// usually happens as the first action in Application::initialize(),
     
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #146693** (2026-12-25): **`DirectKeyValueJoin::convertBlockStructure` skips `applyNegatedNullMap` for `LowCardinality(Nullable(T))`, returning `''`/`0` instead of `NULL` on `LEFT JOIN` with `join_use_nulls = 1`**
  *Symptoms*: ### Describe what's wrong  In `DirectKeyValueJoin`, a `LEFT JOIN` with `join_use_nulls = 1` silently returns the type's non-`NULL` default value (`''`, `0`, etc., with `isNull = 0`) instead of `NULL` for `LowCardinality(T)` columns on unmatched rows.  This affects `EmbeddedRocksDB` under the default `join_algorithm = 'default'` (which selects `DirectKeyValueJoin`), as well as `MergeTree` with `join_algorithm = 'direct'` (`DirectJoinMergeTreeEntity`), `KeeperMap`, and `Redis`.  ### Root cause  In `src/Interpreters/DirectJoin.cpp`, `convertBlockStructure` casts storage columns to the joined output type (converting `LowCardinality(T)` to `LowCardinality(Nullable(T))` when `join_use_nulls = 1`), and then checks:  ```cpp if (result_columns.back()->isNullable()) {     assert_cast<ColumnNullable *>(result_columns.back().get())->applyNegatedNullMap(null_map); } ```  `ColumnLowCardinality::isNullable` returns `false` even when the dictionary is `Nullable` (`LowCardinality(Nullable(T))`). As a result, `applyNegatedNullMap` is skipped and unmatched rows keep the storage's non-`NULL` default value instead of `NULL`.  ### How to reproduce  ```sql CREATE TABLE rdb (id UInt64, v LowCardinality(String)) ENGINE = EmbeddedRocksDB PRIMARY KEY id; INSERT INTO rdb VALUES (1, 'one');  CREATE TABLE l (id UInt64) ENGINE = Memory; INSERT INTO l VALUES (1), (2);  -- DirectKeyValueJoin (default join_algorithm): SELECT l.id, rdb.v, isNull(rdb.v) FROM l LEFT JOIN rdb ON l.id = rdb.id ORDER BY l.id SETTIN

- **Issue #146573** (2026-12-25): **`StorageBuffer::writeBlockToDestination` silently drops destination `EPHEMERAL` columns on flush, causing silent `DEFAULT` corruption or 100% row loss**
  *Symptoms*: ### Describe the bug  When a `Buffer` table flushes rows to a destination table that defines `EPHEMERAL` columns, `StorageBuffer::writeBlockToDestination` silently strips those `EPHEMERAL` columns from the flushed block: - If other non-ephemeral columns exist, destination `DEFAULT`/`MATERIALIZED` columns derived from the `EPHEMERAL` column silently evaluate against its zero/empty default (silent data corruption). - If the destination table is fed only via `EPHEMERAL` columns, the flushed block becomes empty (`block_to_write.columns() == 0`) and **100% of flushed rows are silently discarded**.  ### How to reproduce  Tested with default settings on `v26.11.1.551` and current `master` (`39694e5bb19fe3a6c6dcf321fa42774f6cc6a27a`):  ```sql -- Case A: silent corruption of DEFAULT derived from EPHEMERAL CREATE TABLE dst_eph (id UInt64, e String EPHEMERAL, h UInt64 DEFAULT length(e)) ENGINE = MergeTree ORDER BY id; CREATE TABLE buf_eph (id UInt64, e String)     ENGINE = Buffer(currentDatabase(), dst_eph, 1, 100, 100, 10000, 10000, 1000000, 1000000); INSERT INTO buf_eph (id, e) VALUES (1, 'hello_world'); OPTIMIZE TABLE buf_eph; SELECT 'CASE_A', id, h FROM dst_eph;  -- Case B: 100% silent data loss CREATE TABLE dst_eph2 (e String EPHEMERAL, h UInt64 DEFAULT length(e)) ENGINE = MergeTree ORDER BY h; CREATE TABLE buf_eph2 (e String)     ENGINE = Buffer(currentDatabase(), dst_eph2, 1, 100, 100, 10000, 10000, 1000000, 1000000); INSERT INTO buf_eph2 (e) VALUES ('hello_world'); OPTIMIZE TABL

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

### Incident Patch 1: `2da68c49` (2026-12-26)
**Commit Message**: Merge pull request #146614 from groeneai/fix-orc-filter-push-down-wide-conjunction

Fix stack overflow in ORC filter push down with thousands of conditions

**File**: `src/Processors/Formats/Impl/NativeORCBlockInputFormat.cpp` (modified, +23/-11)
```diff
@@ -772,6 +772,8 @@ static void buildORCSearchArgumentImpl(
     /// True under an odd number of NOTs.
     bool negated)
 {
+    checkStackSize();
+
     if (rpn_stack.empty())
         throw Exception(ErrorCodes::LOGICAL_ERROR, "Empty rpn stack in buildORCSearchArgumentImpl");
 
@@ -1057,20 +1059,30 @@ static void buildORCSearchArgumentImpl(
             break;
         }
         case KeyCondition::RPNElement::FUNCTION_AND:
-        {
-            builder.startAnd();
-            rpn_stack.pop_back();
-            buildORCSearchArgumentImpl(key_condition, header, schema, rpn_stack, builder, format_settings, negated);
-            buildORCSearchArgumentImpl(key_condition, header, schema, rpn_stack, builder, format_settings, negated);
-            builder.end();
-            break;
-        }
         case KeyCondition::RPNElement::FUNCTION_OR:
         {
-            builder.startOr();
+            const auto function = curr.function;
+            if (function == KeyCondition::RPNElement::FUNCTION_AND)
+                builder.startAnd();
+            else
+                builder.startOr();
             rpn_stack.pop_back();
-            buildORCSearchArgumentImpl(key_condition, header, schema, rpn_stack, builder, format_settings, negated);
-            buildORCSearchArgumentImpl(key_condition, header, schema, rpn_stack, builder, format_settings, negated);
+
+            /// In the RPN, `and(x1, ..., xn)` is n - 1 nested binary operators, so its depth grows with n.
+            size_t operands = 2;
+            while (operands > 0)
+            {
+                if (!rpn_stack.empty() && rpn_stack.back().function == function)
+                {
+                    rpn_stack.pop_back();
+                    ++operands;
+                }
+                else
+                {
+                    buildORCSearchArgumentImpl(key_condition, header, schema, rpn_stack, builder, format_settings, negated);
+                    --operands;
+                }
+            }
             builder.end();
             break;
         }
```

**File**: `tests/queries/0_stateless/06442_orc_filter_push_down_wide_conjunction.reference` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+2000
+5000
+3000
```

**File**: `tests/queries/0_stateless/06442_orc_filter_push_down_wide_conjunction.sh` (added, +27/-0)
```diff
@@ -0,0 +1,27 @@
+#!/usr/bin/env bash
+# Tags: no-fasttest
+# - no-fasttest: ORC is not built in fasttest
+
+CUR_DIR=$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)
+# shellcheck source=../shell_config.sh
+. "$CUR_DIR"/../shell_config.sh
+
+# Filter push down of a condition with thousands of operands: https://github.com/ClickHouse/ClickHouse/issues/146047
+# `count()` under `indexHint` is the number of rows read, 1000 per row group.
+
+DATA_FILE="${CLICKHOUSE_TMP}/${CLICKHOUSE_TEST_UNIQUE_NAME}.orc"
+trap 'rm -f "${DATA_FILE}"' EXIT
+
+$CLICKHOUSE_LOCAL -q "
+    INSERT INTO FUNCTION file('${DATA_FILE}', ORC) SELECT number::Int64 AS x FROM numbers(10000)
+    SETTINGS output_format_orc_row_index_stride = 1000, engine_file_truncate_on_insert = 1, max_insert_threads = 1"
+
+# The query is passed to stdin, as the length of one command line argument is limited.
+function rows_read()
+{
+    echo "SELECT count() FROM file('${DATA_FILE}', ORC, 'x Nullable(Int64)') WHERE indexHint($1) SETTINGS input_format_orc_filter_push_down = 1" | $CLICKHOUSE_LOCAL
+}
+
+rows_read "and(x < 1500, $(seq -s ', ' -f 'sin(x) < %.0f' 1 5000))"
+rows_read "or($(seq -s ', ' -f 'x < %.0f' 1 5000))"
+rows_read "(x < 500 AND sin(x) < 1) OR x = 4200 OR (x >= 9500 AND (sin(x) < 1 OR sin(x) < 2))"
```

---

### Incident Patch 2: `da56f949` (2026-12-26)
**Commit Message**: Merge pull request #123694 from groeneai/fix-refused-drop-database-keeps-tables

Keep the tables and the replication usable when `DROP DATABASE` is refused

**File**: `src/Interpreters/Context.cpp` (modified, +15/-2)
```diff
@@ -9577,6 +9577,13 @@ const AzureSettingsByEndpoint & Context::getStorageAzureSettings() const
     return *shared->storage_azure_settings;
 }
 
+static thread_local size_t force_drop_flag_consumptions_in_current_thread = 0;
+
+size_t Context::getForceDropFlagConsumptionsInCurrentThread()
+{
+    return force_drop_flag_consumptions_in_current_thread;
+}
+
 void Context::checkCanBeDropped(const String & database, const String & table, const size_t & size, const size_t & max_size_to_drop) const
 {
     if (!max_size_to_drop || size <= max_size_to_drop)
@@ -9589,8 +9596,14 @@ void Context::checkCanBeDropped(const String & database, const String & table, c
     {
         try
         {
-            fs::remove(force_file);
-            return;
+            /// The flag permits a single drop: only the check that actually removed the file may pass.
+            if (fs::remove(force_file))
+            {
+                ++force_drop_flag_consumptions_in_current_thread;
+                return;
+            }
+            /// A concurrent check has consumed the flag.
+            force_file_exists = false;
         }
         catch (...)
         {
```

**File**: `src/Interpreters/Context.h` (modified, +3/-0)
```diff
@@ -2223,6 +2223,9 @@ class Context: public ContextData, public std::enable_shared_from_this<Context>
     size_t getMaxPartitionSizeToDrop() const;
     void checkPartitionCanBeDropped(const String & database, const String & table, const size_t & partition_size) const;
     void checkPartitionCanBeDropped(const String & database, const String & table, const size_t & partition_size, const size_t & max_partition_size_to_drop) const;
+    /// How many size checks on the current thread have passed by consuming the `force_drop_table` flag.
+    /// Comparing the value before and after a check tells whether that particular check consumed the flag.
+    static size_t getForceDropFlagConsumptionsInCurrentThread();
     /// Only for system.server_settings, actual value is stored in ConfigReloader
     void setConfigReloaderInterval(size_t value_ms);
     size_t getConfigReloaderInterval() const;
```

**File**: `src/Interpreters/InterpreterDropQuery.cpp` (modified, +107/-33)
```diff
@@ -16,6 +16,7 @@
 #include <Parsers/ASTIdentifier.h>
 #include <Parsers/ASTSetQuery.h>
 #include <Storages/IStorage.h>
+#include <Storages/MaterializedView/RefreshSet.h>
 #include <Storages/MergeTree/MergeTreeSettings.h>
 #include <Storages/MergeTree/MergeTreeSettingsDisks.h>
 #include <Storages/StorageFactory.h>
@@ -33,6 +34,8 @@
 #include <Common/re2.h>
 #include <Common/setThreadName.h>
 #include <Common/threadPoolCallbackRunner.h>
+#include <Common/UnorderedSetWithMemoryTracking.h>
+#include <Common/VectorWithMemoryTracking.h>
 #include <Common/ZooKeeper/KeeperException.h>
 #include <Core/Settings.h>
 #include <Core/UUID.h>
@@ -232,6 +235,15 @@ BlockIO InterpreterDropQuery::executeToTable(ASTDropQuery & query)
     return res;
 }
 
+static AccessType getDropAccessType(const IStorage & table)
+{
+    if (table.isView())
+        return AccessType::DROP_VIEW;
+    if (table.isDictionary())
+        return AccessType::DROP_DICTIONARY;
+    return AccessType::DROP_TABLE;
+}
+
 static void checkTableIsEmpty(const StoragePtr & table, const String & table_name, const ContextPtr & context)
 {
     auto rows = table->totalRows(context);
@@ -333,14 +345,7 @@ BlockIO InterpreterDropQuery::executeToTableImpl(
         if (query.if_empty)
             checkTableIsEmpty(table, table_id.table_name, getContext());
 
-        AccessFlags drop_storage;
-
-        if (table->isView())
-            drop_storage = AccessType::DROP_VIEW;
-        else if (table->isDictionary())
-            drop_storage = AccessType::DROP_DICTIONARY;
-        else
-            drop_storage = AccessType::DROP_TABLE;
+        AccessFlags drop_storage = getDropAccessType(*table);
 
         /// Authorize before asking whether the table supports transactions: for a lazily loaded table
         /// (see the `lazy_load_tables` database setting) that loads the table and reveals its engine.
@@ -555,7 +560,7 @@ BlockIO InterpreterDropQuery::executeToTableImpl(
                 if (!query.is_dictionary)
                     table->checkTableCanBeDropped(context_);
             }
-            else
+            else if (!tables_with_checked_size.contains(resolveStorageProxy(table)))
                 table->checkTableCanBeDropped(context_);
 
             /// Check dependencies before shutting table down
@@ -862,6 +867,8 @@ BlockIO InterpreterDropQuery::executeToDatabaseImpl(const ASTDropQuery & query,
 
     bool drop = query.kind == ASTDropQuery::Kind::Drop;
     bool truncate = query.kind == ASTDropQuery::Kind::Truncate;
+    /// Stopped below after `check_tables`, so that a refused drop leaves the replication running.
+    bool stop_replication = false;
 
     getContext()->checkAccess(AccessType::DROP_DATABASE, database_name);
 
@@ -895,23 +902,7 @@ BlockIO InterpreterDropQuery::executeToDatabaseImpl(const ASTDropQuery & query,
 
     getContext()->onQueryExecutionStarted();
     if (!truncate && database->hasReplicationThread())
-    {
-        try
-        {
-            database->stopReplication();
-        }
-        catch (Coordination::Exception & e)
-        {
-            /// A DROP does not need replication stopped cleanly: the database is going away, and the
-            /// ephemeral nodes it holds are released when the Keeper session expires. A DETACH keeps
-            /// the database on disk to be reattached, so there the error still matters.
-            if (!drop || !Coordination::isHardwareError(e.code))
-                throw;
-            tryLogCurrentException(
-                getLogger("InterpreterDropQuery"),
-                fmt::format("Failed to stop replication of database {} before dropping it", backQuoteIfNeed(database_name)));
-        }
-    }
+        stop_replication = true;
 
     if (database->shouldBeEmptyOnDetach())
     {
@@ -995,19 +986,100 @@ BlockIO InterpreterDropQuery::executeToDatabaseImpl(const ASTDropQuery & query,
                 tables.clear(); // don't hold extra shared pointers
             };
 
-            collect_tables();
+            /// Preparing a table for shutdown cannot be undone, so every check that can refuse the drop runs for all tables first.
+            auto check_tables = [&](const UnorderedSetWithMemoryTracking<String> & skip_size_check)
+            {
+                const auto & settings = getContext()->getSettingsRef();
+                bool check_ref_deps = settings[Setting::check_referential_table_dependencies];
+                bool check_loading_deps = !check_ref_deps && settings[Setting::check_table_dependencies];
+                VectorWithMemoryTracking<StoragePtr> tables_to_check_size;
+                for (const auto & [table_id, _] : tables_to_drop)
+                {
+                    /// Not `DatabaseCatalog::tryGetTable`: it would pin the name to this storage for the rest of the query.
+                    auto table = database->tryGetTable(table_id.table_name, table_context);
+                    if (!table)
+                        continue;
+               
```

**File**: `src/Interpreters/InterpreterDropQuery.h` (modified, +5/-1)
```diff
@@ -1,13 +1,14 @@
 #pragma once
 
+#include <Common/SetWithMemoryTracking.h>
 #include <Databases/IDatabase.h>
 #include <Interpreters/IInterpreter.h>
 #include <Parsers/ASTDropQuery.h>
 #include <Parsers/IAST_fwd.h>
 
+#include <memory>
 #include <unordered_set>
 
-
 namespace DB
 {
 class Context;
@@ -56,6 +57,9 @@ class InterpreterDropQuery : public IInterpreter, WithMutableContext
     ASTPtr current_query_ptr;
     /// Is this a step of another statement rather than a DROP the user issued.
     bool internal = false;
+    /// Storages whose size check in `executeToDatabaseImpl` consumed `force_drop_table`; a second check would fail without the flag.
+    /// Keyed by `resolveStorageProxy`: the database replaces a loaded lazy proxy by its storage.
+    SetWithMemoryTracking<std::weak_ptr<IStorage>, std::owner_less<>> tables_with_checked_size;
 
     BlockIO executeSingleDropQuery(const ASTPtr & drop_query_ptr);
     BlockIO executeToDatabase(const ASTDropQuery & query);
```

**File**: `src/Storages/MaterializedView/RefreshTask.cpp` (modified, +3/-0)
```diff
@@ -1693,6 +1693,7 @@ std::optional<UUID> RefreshTask::executeRefreshUnlocked(int32_t root_znode_versi
     ContextMutablePtr refresh_context = view->getContext();
     ProcessList::EntryPtr process_list_entry;
     std::optional<StorageID> table_to_drop;
+    SCOPE_EXIT({ execution.temp_table_created.store(false); });
     auto new_table_id = StorageID::createEmpty();
 
     std::optional<QueryLogElement> query_log_elem;
@@ -1752,6 +1753,8 @@ std::optional<UUID> RefreshTask::executeRefreshUnlocked(int32_t root_znode_versi
             QueryScope query_scope;
             std::tie(refresh_query, query_scope) = view->prepareRefresh(refresh_mode, refresh_context, table_to_drop, stream_cursor);
             new_table_id = refresh_query->table_id;
+            if (table_to_drop.has_value())
+                execution.temp_table_created.store(true);
 
             /// Add the query to system.processes and allow it to be killed with KILL QUERY.
             query_for_logging = refresh_query->formatForLogging(
```

**File**: `src/Storages/MaterializedView/RefreshTask.h` (modified, +3/-0)
```diff
@@ -188,6 +188,8 @@ class RefreshTask : public std::enable_shared_from_this<RefreshTask>
     bool isAppend() const { return refresh_mode != RefreshMode::Replace; }
 
     bool canCreateOrDropOtherTables() const;
+    /// Whether the refresh in progress has created its temporary table, which it drops itself, also when interrupted.
+    bool hasRefreshTemporaryTable() const { return execution.temp_table_created.load(); }
 
     /// Methods to pause/unpause refreshing on this replica or all replicas.
     /// The per-replica pause and global pause are two separate flags; if either of them is set,
@@ -344,6 +346,7 @@ class RefreshTask : public std::enable_shared_from_this<RefreshTask>
         /// Should be writtent to zookeeper only if the refresh succeeds.
         AllDependenciesInfo dependencies;
         bool out_of_schedule = false;
+        std::atomic_bool temp_table_created {false};
     };
 
     struct SchedulingState
```

**File**: `src/Storages/NATS/StorageNATS.h` (modified, +1/-1)
```diff
@@ -139,7 +139,7 @@ class StorageNATS final : public IStreamingStorage, WithContext
     /// and claimed via the CAS overload of `StreamingBackgroundControl::claimCycle`.
     std::atomic<UInt64> last_seen_refresh_epoch = 0;
 
-    mutable bool drop_table = false;
+    mutable std::atomic<bool> drop_table = false;
     bool throw_on_startup_failure;
     bool fresh_definition;
 
```

**File**: `src/Storages/RabbitMQ/StorageRabbitMQ.h` (modified, +1/-1)
```diff
@@ -148,7 +148,7 @@ class StorageRabbitMQ final: public IStreamingStorage, WithContext
     void scheduleStreamingTasksImpl() override;
 
     size_t read_attempts = 0;
-    mutable bool drop_table = false;
+    mutable std::atomic<bool> drop_table = false;
 
     RabbitMQConsumerPtr createConsumer();
     std::atomic<bool> initialized = false;
```

---

### Incident Patch 3: `ae988d93` (2026-12-26)
**Commit Message**: Merge pull request #146177 from murphy-4o/unique-key/fix/ignore-insert-visibility

UNIQUE KEY: fix INSERTs that return too early or are wrongly deduplicated

**File**: `src/Common/FailPoint.cpp` (modified, +1/-0)
```diff
@@ -545,6 +545,7 @@ namespace DB
     PAUSEABLE_ONCE(smt_check_part_pause_after_check_data) \
     PAUSEABLE_ONCE(smt_check_part_pause_in_check_data) \
     REGULAR(transaction_force_unknown_state_after_commit) \
+    REGULAR(transaction_hold_snapshot) \
     REGULAR(transaction_hold_unknown_state) \
     PAUSEABLE_ONCE(unique_key_delete_pause_before_commit) \
     PAUSEABLE_ONCE(unique_key_insert_pause_before_commit) \
```

**File**: `src/Interpreters/TransactionManager.cpp` (modified, +5/-0)
```diff
@@ -52,6 +52,7 @@ namespace FailPoints
     extern const char transaction_force_unknown_state_after_commit[];
     extern const char smt_force_txn_rollback_invalidation[];
     extern const char transaction_hold_unknown_state[];
+    extern const char transaction_hold_snapshot[];
 }
 
 static void tryWriteEventToSystemLog(LoggerPtr log, ContextPtr context,
@@ -215,6 +216,10 @@ void TransactionManager::publishLoadedSnapshot(std::optional<CSN> new_snapshot)
 {
     if (!new_snapshot)
         return;
+
+    /// Test-only: commits stay invisible until one lands after its release. No pause: lost replies must still resolve.
+    fiu_do_on(FailPoints::transaction_hold_snapshot, { return; });
+
     std::lock_guard lock{running_list_mutex};
     txn_log.publishSnapshot(*new_snapshot);
     local_tid_counter = Tx::MaxReservedLocalTID;
```

**File**: `src/Storages/MergeTree/MergeTreeData.cpp` (modified, +5/-4)
```diff
@@ -3995,7 +3995,7 @@ static bool isCreationRolledBack(IMergeTreeDataPart & part, LoggerPtr log)
     }
 }
 
-void MergeTreeData::loadDataParts(bool skip_sanity_checks, std::optional<std::unordered_set<std::string>> expected_parts)
+MergeTreeData::MutableDataPartsVector MergeTreeData::loadDataParts(bool skip_sanity_checks, std::optional<std::unordered_set<std::string>> expected_parts)
 {
     auto component_guard = Coordination::setCurrentComponent("MergeTreeData::loadDataParts");
     Stopwatch watch;
@@ -4138,6 +4138,7 @@ void MergeTreeData::loadDataParts(bool skip_sanity_checks, std::optional<std::un
 
     MutableDataPartsVector broken_parts_to_detach;
     MutableDataPartsVector duplicate_parts_to_remove;
+    MutableDataPartsVector broken_rolled_back_parts;
 
     size_t suspicious_broken_parts = 0;
     size_t suspicious_broken_parts_bytes = 0;
@@ -4164,9 +4165,7 @@ void MergeTreeData::loadDataParts(bool skip_sanity_checks, std::optional<std::un
                 const bool part_storage_is_writable = !is_static_storage && !is_table_readonly && !res.part->isStoredOnReadonlyDisk();
                 if (hasUniqueKey() && part_storage_is_writable && isCreationRolledBack(*res.part, log.load()))
                 {
-                    LOG_WARNING(log, "Removing broken part {}, which a transaction that did not commit created",
-                        res.part->getDataPartStorage().getFullPath());
-                    res.part->remove();
+                    broken_rolled_back_parts.push_back(res.part);
                     continue;
                 }
 
@@ -4421,6 +4420,8 @@ void MergeTreeData::loadDataParts(bool skip_sanity_checks, std::optional<std::un
         if (!leader_election_follower_refresh)
             refresh_parts_task->scheduleAfter(refresh_parts_interval);
     }
+
+    return broken_rolled_back_parts;
 }
 
 bool MergeTreeData::mayRetirePartsFromMemory(bool strict_takeover) const
```

**File**: `src/Storages/MergeTree/MergeTreeData.h` (modified, +2/-1)
```diff
@@ -818,7 +818,8 @@ class MergeTreeData : public WithMutableContext, public IStorage, public IBackgr
     void discardSharedStorageSnapshot(const ContextPtr & query_context) const;
 
     /// Load the set of data parts from disk. Call once - immediately after the object is created.
-    void loadDataParts(bool skip_sanity_checks, std::optional<std::unordered_set<std::string>> expected_parts);
+    /// Returns the broken parts of rolled back transactions: the caller removes them, after their deduplication entries.
+    MutableDataPartsVector loadDataParts(bool skip_sanity_checks, std::optional<std::unordered_set<std::string>> expected_parts);
 
     /// Check the set of data parts on disk and load if needed, assuming the data on disk can change under the hood.
     /// This method allows read-only replicas of tables on a shared storage.
```

**File**: `src/Storages/MergeTree/UniqueKey/BlockAllocation.cpp` (modified, +21/-16)
```diff
@@ -1,5 +1,6 @@
 #include <Storages/MergeTree/UniqueKey/BlockAllocation.h>
 
+#include <Interpreters/MergeTreeTransaction.h>
 #include <Storages/MergeTree/IMergeTreeDataPart.h>
 #include <Storages/MergeTree/MergeTreeDeduplicationLog.h>
 #include <Common/Exception.h>
@@ -8,6 +9,11 @@
 namespace DB
 {
 
+namespace ErrorCodes
+{
+    extern const int LOGICAL_ERROR;
+}
+
 BlockAllocation::BlockAllocation(
     LoggerPtr log,
     std::unique_ptr<PlainCommittingBlockHolder> block_holder_,
@@ -16,39 +22,38 @@ BlockAllocation::BlockAllocation(
     const std::vector<DeduplicationHash> & deduplication_hashes)
     : block_holder(std::move(block_holder_))
     , deduplication_log(deduplication_log_)
+    , block_ids(getDeduplicationBlockIds(deduplication_hashes))
 {
     part.info.min_block = block_holder->block.number;
     part.info.max_block = block_holder->block.number;
     part.setName(part.getNewName(part.info));
     part_info = part.info;
 
-    if (deduplication_hashes.empty())
+    if (block_ids.empty())
         return;
 
     chassert(deduplication_log);
-    auto result = deduplication_log->addPart(getDeduplicationBlockIds(deduplication_hashes), part_info);
-    for (const auto & res : result)
+    for (const auto & block_id : block_ids)
     {
-        LOG_INFO(log, "Block with ID {} already exists as part {}; ignoring it",
-            res.block_id, res.part_info.getPartNameForLogs());
-        dedup_conflicts.push_back(res.block_id);
+        if (!deduplication_log->containsAny({block_id}))
+            continue;
+        LOG_INFO(log, "Block with ID {} already exists; ignoring it", block_id);
+        dedup_conflicts.push_back(block_id);
     }
-    registered = dedup_conflicts.empty();
 }
 
-BlockAllocation::~BlockAllocation()
+void BlockAllocation::registerBlock(const MergeTreeTransactionPtr & txn)
 {
-    if (!registered || committed)
+    if (block_ids.empty())
         return;
 
-    try
-    {
+    if (!deduplication_log->addPart(block_ids, part_info).empty())
+        throw Exception(ErrorCodes::LOGICAL_ERROR,
+            "UNIQUE KEY INSERT: the block of part {} was deduplicated after its lookup", part_info.getPartNameForLogs());
+
+    /// A rollback from outside may have run before the ids were added.
+    if (txn->getState() == MergeTreeTransaction::ROLLED_BACK)
         deduplication_log->dropPart(part_info);
-    }
-    catch (...)
-    {
-        tryLogCurrentException(__PRETTY_FUNCTION__);
-    }
 }
 
 }
```

**File**: `src/Storages/MergeTree/UniqueKey/BlockAllocation.h` (modified, +3/-6)
```diff
@@ -1,6 +1,7 @@
 #pragma once
 
 #include <Interpreters/InsertDeduplication.h>
+#include <Interpreters/MergeTreeTransactionHolder.h>
 #include <Storages/MergeTree/MergeTreeCommittingBlock.h>
 #include <Storages/MergeTree/MergeTreePartInfo.h>
 #include <Common/Logger.h>
@@ -15,7 +16,6 @@ namespace DB
 class IMergeTreeDataPart;
 class MergeTreeDeduplicationLog;
 
-/// An INSERT's block number and its entry in the dedup log, from allocation until the part commits.
 class BlockAllocation
 {
 public:
@@ -26,20 +26,17 @@ class BlockAllocation
         IMergeTreeDataPart & part,
         const std::vector<DeduplicationHash> & deduplication_hashes);
 
-    ~BlockAllocation();
-
     /// Block ids already in the dedup log: the block is a replay, and nothing is published.
     [[nodiscard]] const std::vector<std::string> & dedupConflicts() const { return dedup_conflicts; }
 
-    void commit() { committed = true; }
+    void registerBlock(const MergeTreeTransactionPtr & txn);
 
 private:
     std::unique_ptr<PlainCommittingBlockHolder> block_holder;
     MergeTreeDeduplicationLog * deduplication_log;
     MergeTreePartInfo part_info;
+    std::vector<std::string> block_ids;
     std::vector<std::string> dedup_conflicts;
-    bool registered = false;
-    bool committed = false;
 };
 
 }
```

**File**: `src/Storages/MergeTree/UniqueKey/UniqueKeyTxn.cpp` (modified, +23/-0)
```diff
@@ -33,6 +33,7 @@ namespace ErrorCodes
     extern const int ABORTED;
     extern const int SUPPORT_IS_DISABLED;
     extern const int UNKNOWN_STATUS_OF_TRANSACTION;
+    extern const int VIOLATED_CONSTRAINT;
 }
 
 class PartitionWriteGuard
@@ -144,6 +145,9 @@ CSN UniqueKeyTxnManager::commitTransaction(
             LOG_DEBUG(log, "UNIQUE KEY {} (partition {}): staged nothing, rolling back tid {}",
                 kind, partition_id, txn->tid);
             rollbackTransaction(txn);
+
+            /// The rows this write lost to, or the block it repeats, may be committed but not visible yet.
+            waitForCommittedPartsVisible(partition_id, write_guard);
             return INVALID_CSN;
         }
 
@@ -187,6 +191,10 @@ CSN UniqueKeyTxnManager::commitTransaction(
         if (registered_holder && txn && txn->getState() == MergeTreeTransaction::ROLLED_BACK)
             deleteBitmapStore().removeStagedBitmaps(*registered_holder, staged->allTargets());
 
+        /// `abort` refused a key: the client must be able to read it, as above.
+        if (getCurrentExceptionCode() == ErrorCodes::VIOLATED_CONSTRAINT)
+            waitForCommittedPartsVisible(partition_id, write_guard);
+
         throw;
     }
 
@@ -210,4 +218,19 @@ void UniqueKeyTxnManager::throwIfUnresolvedPart(const String & partition_id, std
             "UNIQUE KEY {} (partition {}): part {} has no creation csn yet; retry the query", kind, partition_id, (*it)->name);
 }
 
+void UniqueKeyTxnManager::waitForCommittedPartsVisible(
+    const String & partition_id, std::optional<PartitionWriteGuard> & write_guard) const
+{
+    CSN newest = Tx::NonTransactionalCSN;
+    for (const auto & part : data.getDataPartsVectorInPartitionForInternalUsage(MergeTreeData::DataPartState::Active, partition_id))
+    {
+        const CSN csn = part->version->getInfo().creation_csn;
+        if (csn != Tx::UnknownCSN && csn != Tx::RolledBackCSN)
+            newest = std::max(newest, csn);
+    }
+
+    write_guard.reset();
+    TransactionManager::instance().waitForCSNLoaded(newest);
+}
+
 }
```

**File**: `src/Storages/MergeTree/UniqueKey/UniqueKeyTxn.h` (modified, +6/-1)
```diff
@@ -36,7 +36,8 @@ class PartitionWriteGuard;
 ///      committing transaction, so this precedes the commit;
 ///   4. commit. A lost Keeper reply is waited out here, so the next writer never stages beside a part that
 ///      may be live.
-/// Then wait for `latest_snapshot` to reach the csn, so the writer reads its own write.
+/// Then wait for `latest_snapshot` to reach the csn, so the writer reads its own write. A write that staged nothing, or
+/// that `abort` refused, waits for the newest committed part instead, so it reads the rows it lost to.
 /// A throw at any step rolls the transaction back. `UniqueKeyTxnManager` drives the steps; the implementation supplies
 /// `stage` and `publish`, and optionally `prepare`.
 class IUniqueKeyCommit
@@ -112,6 +113,10 @@ class UniqueKeyTxnManager
     /// Throws ABORTED if an Active part in @partition_id is unresolved
     void throwIfUnresolvedPart(const String & partition_id, std::string_view kind) const;
 
+    /// Waits until the committed Active parts are visible. Their csn is read under the guard, as a merge in flight could hide
+    /// the winner's part afterwards; the wait is outside it, so it blocks no other writer.
+    void waitForCommittedPartsVisible(const String & partition_id, std::optional<PartitionWriteGuard> & write_guard) const;
+
     /// The pessimistic write lock for a partition
     std::mutex & partitionLock(const String & partition_id);
 
```

#### Recent Merged Pull Requests:
- **PR #146975** (2026-12-26): Backport #136880 to 26.11: Fix hangs and extra evictions in memory reservation scheduling (@robot-clickhouse)
- **PR #146950** (2026-12-26): Pin the part layout of the `group_by_multi_low_cardinality` performance test (@groeneai)
- **PR #146945** (2026-12-26): Backport #136880 to 26.10: Fix hangs and extra evictions in memory reservation scheduling (@robot-clickhouse)
- **PR #146935** (2026-12-26): Backport #136926 to 26.12: Fix a crash in the workload scheduler after changing workload priorities (@robot-ch-test-poll)
- **PR #146934** (2026-12-26): Backport #136926 to 26.11: Fix a crash in the workload scheduler after changing workload priorities (@robot-ch-test-poll)
- **PR #146932** (2026-12-26): Cherry pick #136926 to 26.8: Fix a crash in the workload scheduler after changing workload priorities (@robot-ch-test-poll)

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

## X. Empirical Invariant Guard in NativeORCBlockInputFormat.cpp

**RULE**:
When implementing operations in `src/Processors/Formats/Impl/NativeORCBlockInputFormat.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ClickHouse/ClickHouse. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2da68c49`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/Processors/Formats/Impl/NativeORCBlockInputFormat.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
    checkStackSize();

            const auto function = curr.function;
            if (function == KeyCondition::RPNElement::FUNCTION_AND)
                builder.startAnd();
            else
                builder.startOr();

            /// In the RPN, `and(x1, ..., xn)` is n - 1 nested binary operators, so its depth grows with n.
            size_t operands = 2;
            while (operands > 0)
            {
                if (!rpn_stack.empty() && rpn_stack.back().function == function)
                {
                    rpn_stack.pop_back();
                    ++operands;
                }
                else
                {
                    buildORCSearchArgumentImpl(key_condition, header, schema, rpn_stack, builder, format_settings, negated);
                    --operands;
                }
            }
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
        {
            builder.startAnd();
            rpn_stack.pop_back();
            buildORCSearchArgumentImpl(key_condition, header, schema, rpn_stack, builder, format_settings, negated);
            buildORCSearchArgumentImpl(key_condition, header, schema, rpn_stack, builder, format_settings, negated);
            builder.end();
            break;
        }
            builder.startOr();
            buildORCSearchArgumentImpl(key_condition, header, schema, rpn_stack, builder, format_settings, negated);
            buildORCSearchArgumentImpl(key_condition, header, schema, rpn_stack, builder, format_settings, negated);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2da68c49` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
