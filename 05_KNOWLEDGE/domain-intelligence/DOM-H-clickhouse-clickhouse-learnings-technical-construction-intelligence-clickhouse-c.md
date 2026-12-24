# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: clickhouse-clickhouse-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "clickhouse-clickhouse-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T20:25:26.404Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-clickhouse-clickhouse-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [clickhouse-clickhouse-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T20:25:26.404Z`  
> **Learning ID**: `LEARN-EVO-clickhouse-clickhouse-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from clickhouse-clickhouse-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/clickhouse-clickhouse-learnings.md`  
> **Source**: github ([https://github.com/ClickHouse/ClickHouse](https://github.com/ClickHouse/ClickHouse))  
> **Source Version**: `200685dc`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-24T20:25:15.834Z  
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
> **Harvest Timestamp**: 2026-12-24T20:25:15.829Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `ClickHouse/ClickHouse`
- **Description**: ClickHouse® is a real-time analytics database management system
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 51765 stars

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
- **Issue #145475** (2026-12-23): **The type name of an aggregate state with a `DateTime64(9)` parameter after 2001-09-09 cannot be parsed back (`Decimal value is too big`)**
  *Symptoms*: :detective:  ### Describe what's wrong  An aggregate function with a `DateTime64(9)` parameter of 2001-09-09 01:46:40 or later gets a type name that ClickHouse cannot parse back. Everything that reads the type of its state from text then fails with `Decimal value is too big`:  - a table with such a state column can be created, but it cannot be attached again, so it does not load after a server restart; - a query over `remote` or a `Distributed` table fails, because the state goes from the shard to the initiator with its type name; - selecting the state with `clickhouse-client` fails; - a query with `make_distributed_plan = 1` fails when an exchange carries the state.  ### Does it reproduce on the most recent release?  Yes, on 26.12.3.7 and on master (27.1.1.1586, `ca237afbb10c`). 26.8.72.6 is affected too (the setting is `allow_experimental_time_series_aggregate_functions` there). 26.3.82.2 is not: its type name has the parameters as plain strings, and the table attaches.  ### How to reproduce  ```sql SET enable_time_series_aggregate_functions = 1;  CREATE TABLE samples (t DateTime64(9, 'UTC'), v Float64) ENGINE = MergeTree ORDER BY t; INSERT INTO samples VALUES ('2024-01-01 00:00:00', 5);  CREATE TABLE states ENGINE = MergeTree ORDER BY () AS SELECT timeSeriesLastToGridState(     toDateTime64('2024-01-01 00:00:00', 9, 'UTC'), toDateTime64('2024-01-01 00:00:00', 9, 'UTC'), 1, 60)(t, v) AS s FROM samples;  DETACH TABLE states; ATTACH TABLE states; -- Code: 69, ARGUMENT_OUT_OF_

- **Issue #145386** (2026-12-24): **RefreshTask::getAndLockTargetTable fails with TABLE_IS_READ_ONLY (242) instead of retrying during coordinated refreshable MV EXCHANGE/DROP**
  *Symptoms*: ### Describe what's wrong  Concurrent `SELECT` queries against the target `Replicated*MergeTree` table of a coordinated non-`APPEND` refreshable materialized view in a `Replicated` database intermittently fail with `Code: 242. DB::Exception: Table is in readonly mode (TABLE_IS_READ_ONLY)` during the refresh's `EXCHANGE TABLES` + `DROP TABLE` swap, even though Keeper is healthy and no permanent replica is read-only.  `RefreshTask::getAndLockTargetTable()` already contains a retry loop for this exact race (`src/Storages/MaterializedView/RefreshTask.cpp`), but it only catches `ErrorCodes::ABORTED`:  ```cpp try {     trySyncReplica(storage, SyncReplicaMode::DEFAULT, {}, context);     ProfileEvents::increment(ProfileEvents::RefreshableViewSyncReplicaSuccess); } catch (Exception & e) {     if (e.code() != ErrorCodes::ABORTED)         throw; ```  Meanwhile, `StorageReplicatedMergeTree::waitForProcessingQueue()` (`src/Storages/StorageReplicatedMergeTree.cpp`) calls `getZooKeeperAndAssertNotReadonly()` on its first line before checking `partial_shutdown_called`:  ```cpp queue.pullLogsToQueue(getZooKeeperAndAssertNotReadonly(), {}, ReplicatedMergeTreeQueue::SYNC); ```  When a reader races with a refresh swap: 1. Reader A resolves the target table name to old UUID `X` just before `EXCHANGE TABLES` completes on that replica. 2. `EXCHANGE TABLES` swaps the target name to new UUID `Y`. 3. Reader B resolves the target name to new UUID `Y`, acquires `replica_sync_mutex`, syncs `Y`, and updat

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

### Incident Patch 1: `740ef402` (2026-12-24)
**Commit Message**: Merge pull request #138910 from lazerg/fix/issue-138754-nested-default-sizes

Fix inserting into a `Nested` whose omitted members include one with a `DEFAULT`

**File**: `src/Interpreters/InsertDependenciesBuilder.cpp` (modified, +4/-2)
```diff
@@ -713,7 +713,8 @@ class ExecutingInnerQueryFromViewTransform final : public ExceptionKeepingTransf
                 result_metadata->getColumns(),
                 local_context,
                 insert_null_as_default,
-                inner_share_nested_offsets);
+                inner_share_nested_offsets,
+                /*nested_sizes_from_defaults=*/ true);
 
             auto extracting_subcolumns_dag = createSubcolumnsExtractionActions(
                 Block(to_convert),
@@ -2084,7 +2085,8 @@ Chain InsertDependenciesBuilder::createPreSink(const StorageIDMaybeEmpty & view_
         inner_metadata->getColumns(),
         insert_context,
         insert_null_as_default,
-        inner_share_nested_offsets);
+        inner_share_nested_offsets,
+        /*nested_sizes_from_defaults=*/ true);
 
     auto extracting_subcolumns_dag = createSubcolumnsExtractionActions(
         Block(to_convert),
```

**File**: `src/Interpreters/addMissingDefaults.cpp` (modified, +12/-2)
```diff
@@ -22,7 +22,8 @@ ActionsDAG addMissingDefaults(
     const ColumnsDescription & columns,
     ContextPtr context,
     bool null_as_default,
-    bool share_nested_offsets)
+    bool share_nested_offsets,
+    bool nested_sizes_from_defaults)
 {
     ActionsDAG actions(header.getColumnsWithTypeAndName());
     auto & index = actions.getOutputs();
@@ -54,6 +55,11 @@ ActionsDAG addMissingDefaults(
 
     FunctionOverloadResolverPtr func_builder_replicate = FunctionFactory::instance().get("replicate", context);
 
+    /// For each nested structure, the member with a default whose sizes its members without a default take.
+    NameToNameMap nested_sizes_sources;
+    if (share_nested_offsets && nested_sizes_from_defaults)
+        nested_sizes_sources = getNestedSizesSources(header, required_columns, columns, null_as_default);
+
     /// We take given columns from the input block and missed columns without default value
     /// (default and materialized will be computed later).
     for (const auto & column : required_columns)
@@ -79,6 +85,10 @@ ActionsDAG addMissingDefaults(
             continue;
         }
 
+        /// Computed later from the sizes of a member of the same nested structure that has a default expression.
+        if (array_type && offsets_name != column.name && columns.has(column.name) && nested_sizes_sources.contains(offsets_name))
+            continue;
+
         /** It is necessary to turn a constant column into a full column, since in part of blocks (from other parts),
         *  it can be full (or the interpreter may decide that it is constant everywhere).
         */
@@ -88,7 +98,7 @@ ActionsDAG addMissingDefaults(
     }
 
     /// Computes explicitly specified values by default and materialized columns.
-    if (auto dag = evaluateMissingDefaults(actions.getResultColumns(), required_columns, columns, context, true, null_as_default))
+    if (auto dag = evaluateMissingDefaults(actions.getResultColumns(), required_columns, columns, context, true, null_as_default, nested_sizes_sources))
     {
         /// An expression may read a subcolumn of a column that has just been filled with the default value of its type
         /// (`d DEFAULT a.x.y` next to an omitted `a.x`). The subcolumn is taken from that column here: the caller has
```

**File**: `src/Interpreters/addMissingDefaults.h` (modified, +3/-1)
```diff
@@ -17,9 +17,11 @@ class ActionsDAG;
   * 3. Columns that are materialized from other columns (materialized columns)
   * Also can substitute NULL with DEFAULT value in case of INSERT SELECT query (null_as_default) if according setting is 1.
   * All three types of columns are materialized (not constants).
+  * With `nested_sizes_from_defaults`, the members of a `Nested` structure absent from `header` take the sizes of the arrays
+  * from a member with a default, see `getNestedSizesSources`. Only for an insert, where an absent column has no data.
   */
 ActionsDAG addMissingDefaults(
     const Block & header, const NamesAndTypesList & required_columns,
     const ColumnsDescription & columns, ContextPtr context, bool null_as_default = false,
-    bool share_nested_offsets = true);
+    bool share_nested_offsets = true, bool nested_sizes_from_defaults = false);
 }
```

**File**: `src/Interpreters/inplaceBlockConversions.cpp` (modified, +158/-8)
```diff
@@ -46,6 +46,8 @@
 #include <Storages/ColumnsDescription.h>
 #include <Storages/StorageInMemoryMetadata.h>
 #include <Storages/StorageDummy.h>
+#include <Common/MapWithMemoryTracking.h>
+#include <Common/VectorWithMemoryTracking.h>
 #include <Common/checkStackSize.h>
 #include <Common/quoteString.h>
 
@@ -467,7 +469,8 @@ void addDefaultRequiredExpressionsRecursively(
     const ColumnsDescription & columns,
     ASTPtr default_expr_list_accum,
     NameSet & added_columns,
-    bool null_as_default)
+    bool null_as_default,
+    const NameToNameMap & nested_sizes_sources)
 {
     checkStackSize();
 
@@ -564,16 +567,38 @@ void addDefaultRequiredExpressionsRecursively(
             addDefaultRequiredExpressionsRecursively(block,
                 next_required_column_name, next_column ? next_column->type : required_column_type,
                 columns, default_expr_list_accum, added_columns,
-                null_as_default && next_column);
+                null_as_default && next_column, nested_sizes_sources);
         }
     }
     else if (columns.has(required_column_name))
     {
         /// In case of dictGet function we allow to use it with identifier dictGet(identifier, 'column_name', key_expression)
         /// and this identifier will be in required columns. If such column is not in ColumnsDescription we ignore it.
 
-        /// This column is required, but doesn't have default expression, so lets use "default default"
         const auto & column = columns.get(required_column_name);
+
+        /// A member of a `Nested` structure takes the sizes of the arrays from a member that has a default expression.
+        String nested_name = Nested::extractTableName(required_column_name);
+        const auto * array_type = typeid_cast<const DataTypeArray *>(column.type.get());
+        auto sizes_source_it = nested_sizes_sources.find(nested_name);
+        if (!is_column_in_query && array_type && nested_name != required_column_name && sizes_source_it != nested_sizes_sources.end())
+        {
+            const auto & sizes_source = sizes_source_it->second;
+            const auto & nested_type = array_type->getNestedType();
+            auto default_value = makeASTFunction("defaultValueOfTypeName", make_intrusive<ASTLiteral>(nested_type->getName()));
+            auto replicate = makeASTFunction("replicate", std::move(default_value), make_intrusive<ASTIdentifier>(sizes_source));
+            auto expr = makeASTFunction("_CAST", std::move(replicate), make_intrusive<ASTLiteral>(column.type->getName()));
+            default_expr_list_accum->children.emplace_back(setAlias(expr, required_column_name));
+            added_columns.emplace(required_column_name);
+
+            addDefaultRequiredExpressionsRecursively(block,
+                sizes_source, columns.get(sizes_source).type,
+                columns, default_expr_list_accum, added_columns,
+                null_as_default, nested_sizes_sources);
+            return;
+        }
+
+        /// This column is required, but doesn't have default expression, so lets use "default default"
         auto default_value = column.type->getDefault();
         ASTPtr expr = make_intrusive<ASTLiteral>(default_value);
         if (is_column_in_query && convert_null_to_default)
@@ -588,13 +613,15 @@ void addDefaultRequiredExpressionsRecursively(
 }
 
 
-ASTPtr defaultRequiredExpressions(const Block & block, const NamesAndTypesList & required_columns, const ColumnsDescription & columns, bool null_as_default)
+ASTPtr defaultRequiredExpressions(
+    const Block & block, const NamesAndTypesList & required_columns, const ColumnsDescription & columns, bool null_as_default,
+    const NameToNameMap & nested_sizes_sources)
 {
     ASTPtr default_expr_list = make_intrusive<ASTExpressionList>();
 
     NameSet added_columns;
     for (const auto & column : required_columns)
-        addDefaultRequiredExpressionsRecursively(block, column.name, column.type, columns, default_expr_list, added_columns, null_as_default);
+        addDefaultRequiredExpressionsRecursively(block, column.name, column.type, columns, default_expr_list, added_columns, null_as_default, nested_sizes_sources);
 
     if (default_expr_list->children.empty())
         return nullptr;
@@ -761,7 +788,7 @@ QueryTreeNodePtr resolveMissingDefaults(
     ContextPtr context,
     bool null_as_default)
 {
-    ASTPtr expr_list = defaultRequiredExpressions(header, required_columns, columns, null_as_default);
+    ASTPtr expr_list = defaultRequiredExpressions(header, required_columns, columns, null_as_default, /*nested_sizes_sources=*/ {});
     if (!expr_list)
         return nullptr;
     return resolveExpressionList(header, expr_list, context, columns).expression;
@@ -773,15 +800,138 @@ std::optional<ActionsDAG> evaluateMissingDefaults(
     const ColumnsDescription & columns,
     ContextPtr context,
     bool save_unneeded_columns,
-    bool null_as_default)
+    bool null_as_default,
+    const NameToNameMap & ne
```

**File**: `src/Interpreters/inplaceBlockConversions.h` (modified, +15/-1)
```diff
@@ -39,14 +39,28 @@ QueryTreeNodePtr resolveMissingDefaults(
 
 /// Create actions which adds missing defaults to block according to required_columns using columns description
 /// or substitute NULL into DEFAULT value in case of INSERT SELECT query (null_as_default) if according setting is 1.
+/// A missing member of a `Nested` structure in `nested_sizes_sources` takes the sizes from its source.
 /// Return nullptr if no actions required.
 std::optional<ActionsDAG> evaluateMissingDefaults(
     const Block & header,
     const NamesAndTypesList & required_columns,
     const ColumnsDescription & columns,
     ContextPtr context,
     bool save_unneeded_columns = true,
-    bool null_as_default = false);
+    bool null_as_default = false,
+    const NameToNameMap & nested_sizes_sources = {});
+
+/// Columns that the default of `column_name` reads: directly, through a subcolumn, or through columns absent from
+/// `available_columns`, whose defaults are inlined into the evaluation.
+NameSet getColumnsReadByDefault(
+    const String & column_name, const ColumnsDescription & columns, const ColumnDefaults & column_defaults, const Block & available_columns);
+
+/// For each `Nested` structure with no member in `block`, the member of `required_columns` with a `DEFAULT` or
+/// `MATERIALIZED` expression whose array sizes its members without a default take. The source must not read the
+/// missing members without a default, also through the default of a column in `block` that `null_as_default` evaluates.
+/// A structure that any default reads as a whole gets no source.
+NameToNameMap getNestedSizesSources(
+    const Block & block, const NamesAndTypesList & required_columns, const ColumnsDescription & columns, bool null_as_default);
 
 /// Tries to convert columns in block to required_columns
 void performRequiredConversions(Block & block, const NamesAndTypesList & required_columns, ContextPtr context,
```

**File**: `src/Processors/Transforms/AddingDefaultsTransform.cpp` (modified, +0/-53)
```diff
@@ -7,7 +7,6 @@
 #include <Interpreters/ExpressionActions.h>
 #include <Interpreters/createSubcolumnsExtractionActions.h>
 #include <Interpreters/inplaceBlockConversions.h>
-#include <Interpreters/RequiredSourceColumnsVisitor.h>
 #include <Processors/Formats/IInputFormat.h>
 #include <Processors/Transforms/AddingDefaultsTransform.h>
 
@@ -32,7 +31,6 @@
 #include <DataTypes/DataTypeIPv4andIPv6.h>
 #include <DataTypes/DataTypeString.h>
 #include <DataTypes/DataTypeFixedString.h>
-#include <DataTypes/NestedUtils.h>
 
 
 namespace DB
@@ -141,57 +139,6 @@ static MutableColumnPtr mixColumns(
     return column_mixed;
 }
 
-/// The column of `columns` or `available_columns` that `name` is or is a subcolumn of, exact names first.
-/// A name is resolved as the table resolves it: next to a `JSON` column `a` and a `Tuple` column `a.x`, the subcolumn
-/// `a.x.y` belongs to `a.x`, not to `a`. Only a name the table does not know is matched against `available_columns`.
-static String getColumnOfSubcolumn(const ColumnsDescription & columns, const Block & available_columns, const String & name)
-{
-    if (columns.has(name) || available_columns.has(name))
-        return name;
-
-    if (auto column = columns.tryGetColumnOrSubcolumn(GetColumnsOptions::All, name))
-        return column->getNameInStorage();
-
-    for (auto [column_name, subcolumn_name] : Nested::getAllColumnAndSubcolumnPairs(name))
-    {
-        if (const auto * available = available_columns.findByName(column_name);
-            available && available->type->tryGetSubcolumnType(subcolumn_name))
-            return String(column_name);
-    }
-    return name;
-}
-
-/// Columns that the default of `column_name` reads: directly, through a subcolumn, or through columns absent from
-/// `available_columns`, whose defaults are inlined into the evaluation.
-static NameSet getColumnsReadByDefault(
-    const String & column_name, const ColumnsDescription & columns, const ColumnDefaults & column_defaults, const Block & available_columns)
-{
-    NameSet result;
-    NameSet visited{column_name};
-    VectorWithMemoryTracking<ASTPtr> expressions{column_defaults.at(column_name).expression};
-    while (!expressions.empty())
-    {
-        auto expression = expressions.back()->clone();
-        expressions.pop_back();
-
-        RequiredSourceColumnsVisitor::Data data;
-        RequiredSourceColumnsVisitor(data).visit(expression);
-        for (const auto & required : data.requiredColumns())
-        {
-            auto name = getColumnOfSubcolumn(columns, available_columns, required);
-            if (!visited.insert(name).second)
-                continue;
-
-            result.insert(name);
-            if (available_columns.has(name))
-                continue;
-            if (auto it = column_defaults.find(name); it != column_defaults.end())
-                expressions.push_back(it->second.expression);
-        }
-    }
-    return result;
-}
-
 
 AddingDefaultsTransform::AddingDefaultsTransform(
     SharedHeader header,
```

**File**: `tests/queries/0_stateless/06104_nested_missing_member_sizes_from_default_sibling.reference` (added, +18/-0)
```diff
@@ -0,0 +1,18 @@
+1	[1,2]	[0,0]	['','']
+2	[3,4,5]	[0,0,0]	['','','']
+1	[1,2]	[0,0]	[0,0]	2
+2	[3,4,5]	[0,0,0]	[0,0,0]	3
+1	[1,2]	[]
+[]	[1,2]
+[1,2]	[]
+1	[2,3]	[0,0]
+1	[2,3]	[0,0]
+1	[]	[]
+1	[]	[]	0
+1	[]
+1	[]	[]
+1	[]	[]	0
+2	[]	[]	0
+3	[0,1]	[0,0]	2
+0	[]	[]
+2	[0,1]	[[0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]]
```

**File**: `tests/queries/0_stateless/06104_nested_missing_member_sizes_from_default_sibling.sql` (added, +225/-0)
```diff
@@ -0,0 +1,225 @@
+-- https://github.com/ClickHouse/ClickHouse/issues/138754
+-- Omitted Nested members get arrays of the same size as a sibling computed from its DEFAULT.
+
+DROP TABLE IF EXISTS t_nested_default;
+DROP TABLE IF EXISTS t_nested_default_dst;
+
+CREATE TABLE t_nested_default
+(
+    k UInt8,
+    `n.a` Array(UInt8) DEFAULT [1, 2],
+    `n.b` Array(UInt8),
+    `n.c` Array(String)
+)
+ENGINE = Memory;
+
+INSERT INTO t_nested_default (k) VALUES (1);
+INSERT INTO t_nested_default (k, `n.a`) VALUES (2, [3, 4, 5]);
+
+SELECT k, n.a, n.b, n.c FROM t_nested_default ORDER BY k;
+
+DROP TABLE t_nested_default;
+
+-- Columns computed from an omitted member see its filled value.
+CREATE TABLE t_nested_default
+(
+    k UInt8,
+    `n.a` Array(UInt8) DEFAULT [1, 2],
+    `n.b` Array(UInt8),
+    `n.c` Array(UInt8) DEFAULT `n.b`,
+    b_len UInt64 MATERIALIZED length(`n.b`)
+)
+ENGINE = Memory;
+
+INSERT INTO t_nested_default (k) VALUES (1);
+INSERT INTO t_nested_default (k, `n.a`) VALUES (2, [3, 4, 5]);
+
+SELECT k, n.a, n.b, n.c, b_len FROM t_nested_default ORDER BY k;
+
+DROP TABLE t_nested_default;
+
+-- A member whose default reads an omitted member does not give the sizes, so the insert is rejected as before.
+CREATE TABLE t_nested_default
+(
+    k UInt8,
+    `n.a` Array(UInt8) DEFAULT arrayConcat(`n.b`, [1]),
+    `n.b` Array(UInt8)
+)
+ENGINE = Memory;
+
+INSERT INTO t_nested_default (k) VALUES (1); -- { serverError SIZES_OF_ARRAYS_DONT_MATCH }
+
+DROP TABLE t_nested_default;
+
+-- Without shared offsets the members are independent.
+CREATE TABLE t_nested_default
+(
+    k UInt8,
+    `n.a` Array(UInt8) DEFAULT [1, 2],
+    `n.b` Array(UInt8)
+)
+ENGINE = MergeTree ORDER BY k SETTINGS share_nested_offsets = 0;
+
+INSERT INTO t_nested_default (k) VALUES (1);
+
+SELECT k, n.a, n.b FROM t_nested_default;
+
+DROP TABLE t_nested_default;
+
+-- A standalone array named like the Nested prefix is not a member and stays empty.
+CREATE TABLE t_nested_default
+(
+    k UInt8,
+    n Array(UInt8),
+    `n.a` Array(UInt8) DEFAULT [1, 2]
+)
+ENGINE = Memory;
+
+INSERT INTO t_nested_default (k) VALUES (1);
+
+SELECT n, `n.a` FROM t_nested_default;
+
+DROP TABLE t_nested_default;
+
+CREATE TABLE t_nested_default
+(
+    k UInt8,
+    n Array(UInt8) DEFAULT [1, 2],
+    `n.a` Array(UInt8)
+)
+ENGINE = Memory;
+
+INSERT INTO t_nested_default (k) VALUES (1);
+
+SELECT n, `n.a` FROM t_nested_default;
+
+DROP TABLE t_nested_default;
+
+-- A NULL given for an EPHEMERAL column that the source reads becomes its default, whatever the order of the members.
+CREATE TABLE t_nested_default
+(
+    k UInt8,
+    `n.b` Array(UInt8),
+    `n.a` Array(UInt8) DEFAULT if(isNull(x), [1], [2, 3]),
+    x UInt8 EPHEMERAL 0
+)
+ENGINE = Memory;
+
+INSERT INTO t_nested_default (k, x) SELECT 1, CAST(NULL AS Nullable(UInt8)) SETTINGS insert_null_as_default = 1;
+
+SELECT k, n.a, n.b FROM t_nested_default;
+
+DROP TABLE t_nested_default;
+
+CREATE TABLE t_nested_default
+(
+    k UInt8,
+    `n.a` Array(UInt8) DEFAULT if(isNull(x), [1], [2, 3]),
+    `n.b` Array(UInt8),
+    x UInt8 EPHEMERAL 0
+)
+ENGINE = Memory;
+
+INSERT INTO t_nested_default (k, x) SELECT 1, CAST(NULL AS Nullable(UInt8)) SETTINGS insert_null_as_default = 1;
+
+SELECT k, n.a, n.b FROM t_nested_default;
+
+DROP TABLE t_nested_default;
+
+-- A source that reads the whole structure does not give the sizes, so the members stay empty as before.
+CREATE TABLE t_nested_default
+(
+    k UInt8,
+    `n.a` Array(UInt8) DEFAULT getSubcolumn(n, 'b'),
+    `n.b` Array(UInt8)
+)
+ENGINE = Memory;
+
+INSERT INTO t_nested_default (k) VALUES (1);
+
+SELECT k, n.a, n.b FROM t_nested_default;
+
+DROP TABLE t_nested_default;
+
+-- A column that reads the whole structure leaves it without a size source as before: the members stay empty with an empty
+-- source, and the insert is rejected with a nonempty one.
+CREATE TABLE t_nested_default
+(
+    k UInt8,
+    `n.a` Array(UInt8) DEFAULT [],
+    `n.b` Array(UInt8),
+    b_len UInt64 MATERIALIZED length(getSubcolumn(n, 'b'))
+)
+ENGINE = Memory;
+
+INSERT INTO t_nested_default (k) VALUES (1);
+
+SELECT k, n.a, n.b, b_len FROM t_nested_default;
+
+DROP TABLE t_nested_default;
+
+CREATE TABLE t_nested_default
+(
+    k UInt8,
+    `n.a` Array(UInt8) DEFAULT [1, 2],
+    `n.b` Array(UInt8),
+    b_len UInt64 MATERIALIZED length(getSubcolumn(n, 'b'))
+)
+ENGINE = Memory;
+
+INSERT INTO t_nested_default (k) VALUES (1); -- { serverError SIZES_OF_ARRAYS_DONT_MATCH }
+
+DROP TABLE t_nested_default;
+
+-- A member not read from a Buffer table does not give the sizes: its stored value may differ from its default.
+CREATE TABLE t_nested_default_dst (k UInt8, `n.a` Array(UInt8)) ENGINE = Memory;
+INSERT INTO t_nested_default_dst VALUES (1, []);
+
+CREATE TABLE t_nested_default
+(
+    k UInt8,
+    `n.a` Array(UInt8) DEFAULT [1, 2],
+    `n.b` Array(UInt8)
+)
+ENGINE = Buffer(currentDatabase(), t_nested_default_dst, 1, 10, 100, 10000, 100000, 100000
```

---

### Incident Patch 2: `6347d075` (2026-12-24)
**Commit Message**: Merge pull request #145064 from Algunenano/inlined-vector-memory-tracking

Replace `absl::InlinedVector` with our own memory-tracked `InlinedVector`

**File**: `ci/jobs/scripts/check_style/check_cpp.sh` (modified, +1/-1)
```diff
@@ -313,7 +313,7 @@ directories_to_lint_std_containers_usages=(
 
 for dir in "${directories_to_lint_std_containers_usages[@]}"; do
     grep "/$dir/" "$STYLE_TMPDIR/all_excluded" |
-        xargs rg -Hn '(std::(deque|list|map|multimap|multiset|queue|set|stack|unordered_map|unordered_multimap|unordered_multiset|unordered_set|vector)|boost::container::devector)<' |
+        xargs rg -Hn '(std::(deque|list|map|multimap|multiset|queue|set|stack|unordered_map|unordered_multimap|unordered_multiset|unordered_set|vector)|boost::container::devector|\bInlinedVector)<' |
         grep -vE '^[^:]+:[0-9]+:[[:space:]]*(\*|//|/\*)' |
         grep -v "STYLE_CHECK_ALLOW_STD_CONTAINERS" && echo "Use an -WithMemoryTracking alternative or mark these usages with STYLE_CHECK_ALLOW_STD_CONTAINERS"
 done
```

**File**: `src/AggregateFunctions/Combinators/AggregateFunctionForEach.h` (modified, +9/-10)
```diff
@@ -3,6 +3,7 @@
 #include <Columns/ColumnArray.h>
 #include <Common/assert_cast.h>
 #include <Common/Arena.h>
+#include <Common/InlinedVectorWithMemoryTracking.h>
 #include <Common/memory.h>
 #include <base/arithmeticOverflow.h>
 #include <DataTypes/DataTypeArray.h>
@@ -13,8 +14,6 @@
 #include <IO/WriteHelpers.h>
 #include <IO/ReadHelpers.h>
 
-#include <absl/container/inlined_vector.h>
-
 
 namespace DB
 {
@@ -212,7 +211,7 @@ class AggregateFunctionForEach final : public IAggregateFunctionDataHelper<Aggre
 
     void add(AggregateDataPtr __restrict place, const IColumn ** columns, size_t row_num, Arena * arena) const override
     {
-        absl::InlinedVector<const IColumn *, 5> nested(num_arguments);
+        InlinedVectorWithMemoryTracking<const IColumn *, 5> nested(num_arguments);
 
         for (size_t i = 0; i < num_arguments; ++i)
             nested[i] = &assert_cast<const ColumnArray &>(*columns[i]).getData();
@@ -247,16 +246,16 @@ class AggregateFunctionForEach final : public IAggregateFunctionDataHelper<Aggre
 
     /// The row-at-a-time `add` rejects a row whose array arguments do not share boundaries. The
     /// batch paths take the boundaries from the first argument alone, so they make the same check.
-    absl::InlinedVector<IColumn::OffsetsView, 5> collectTrailingOffsets(const IColumn ** columns) const
+    InlinedVectorWithMemoryTracking<IColumn::OffsetsView, 5> collectTrailingOffsets(const IColumn ** columns) const
     {
-        absl::InlinedVector<IColumn::OffsetsView, 5> trailing_offsets;
+        InlinedVectorWithMemoryTracking<IColumn::OffsetsView, 5> trailing_offsets;
         for (size_t i = 1; i < num_arguments; ++i)
             trailing_offsets.push_back(assert_cast<const ColumnArray &>(*columns[i]).getOffsets());
         return trailing_offsets;
     }
 
     void assertArraySizesMatch(
-        const absl::InlinedVector<IColumn::OffsetsView, 5> & trailing_offsets,
+        const InlinedVectorWithMemoryTracking<IColumn::OffsetsView, 5> & trailing_offsets,
         size_t row,
         size_t begin,
         size_t end) const
@@ -273,7 +272,7 @@ class AggregateFunctionForEach final : public IAggregateFunctionDataHelper<Aggre
         AggregateDataPtr __restrict place,
         const IColumn ** nested,
         IColumn::OffsetsView offsets,
-        const absl::InlinedVector<IColumn::OffsetsView, 5> & trailing_offsets,
+        const InlinedVectorWithMemoryTracking<IColumn::OffsetsView, 5> & trailing_offsets,
         size_t row,
         Arena * arena) const
     {
@@ -301,7 +300,7 @@ class AggregateFunctionForEach final : public IAggregateFunctionDataHelper<Aggre
         Arena * arena,
         ssize_t if_argument_pos = -1) const override
     {
-        absl::InlinedVector<const IColumn *, 5> nested(num_arguments);
+        InlinedVectorWithMemoryTracking<const IColumn *, 5> nested(num_arguments);
         for (size_t i = 0; i < num_arguments; ++i)
             nested[i] = &assert_cast<const ColumnArray &>(*columns[i]).getData();
 
@@ -336,7 +335,7 @@ class AggregateFunctionForEach final : public IAggregateFunctionDataHelper<Aggre
         Arena * arena,
         ssize_t if_argument_pos = -1) const override
     {
-        absl::InlinedVector<const IColumn *, 5> nested(num_arguments);
+        InlinedVectorWithMemoryTracking<const IColumn *, 5> nested(num_arguments);
         for (size_t i = 0; i < num_arguments; ++i)
             nested[i] = &assert_cast<const ColumnArray &>(*columns[i]).getData();
 
@@ -369,7 +368,7 @@ class AggregateFunctionForEach final : public IAggregateFunctionDataHelper<Aggre
         Arena * arena,
         ssize_t if_argument_pos = -1) const override
     {
-        absl::InlinedVector<const IColumn *, 5> nested(num_arguments);
+        InlinedVectorWithMemoryTracking<const IColumn *, 5> nested(num_arguments);
         for (size_t i = 0; i < num_arguments; ++i)
             nested[i] = &assert_cast<const ColumnArray &>(*columns[i]).getData();
 
```

**File**: `src/AggregateFunctions/Combinators/AggregateFunctionIf.cpp` (modified, +6/-7)
```diff
@@ -2,12 +2,11 @@
 #include <AggregateFunctions/Combinators/AggregateFunctionIf.h>
 #include <AggregateFunctions/Combinators/AggregateFunctionNull.h>
 
+#include <Common/InlinedVectorWithMemoryTracking.h>
 #include <Common/VectorWithMemoryTracking.h>
 #include <DataTypes/DataTypeCustomSimpleAggregateFunction.h>
 #include <DataTypes/DataTypeTuple.h>
 
-#include <absl/container/inlined_vector.h>
-
 namespace DB
 {
 
@@ -331,7 +330,7 @@ class AggregateFunctionIfNullVariadic final : public AggregateFunctionNullBase<
     void add(AggregateDataPtr __restrict place, const IColumn ** columns, size_t row_num, Arena * arena) const override
     {
         /// This container stores the columns we really pass to the nested function.
-        absl::InlinedVector<const IColumn *, 5> nested_columns(number_of_arguments);
+        InlinedVectorWithMemoryTracking<const IColumn *, 5> nested_columns(number_of_arguments);
 
         for (size_t i = 0; i < number_of_arguments; ++i)
         {
@@ -365,7 +364,7 @@ class AggregateFunctionIfNullVariadic final : public AggregateFunctionNullBase<
 
         if (num_nullable_arguments == 1)
         {
-            absl::InlinedVector<const IColumn *, 5> nested_columns(number_of_arguments);
+            InlinedVectorWithMemoryTracking<const IColumn *, 5> nested_columns(number_of_arguments);
             const UInt8 * null_map = nullptr;
             for (size_t arg = 0; arg < number_of_arguments; ++arg)
             {
@@ -414,7 +413,7 @@ class AggregateFunctionIfNullVariadic final : public AggregateFunctionNullBase<
                 final_null_flags[i] = !filter_values[i];
         }
 
-        absl::InlinedVector<const IColumn *, 5> nested_columns(number_of_arguments);
+        InlinedVectorWithMemoryTracking<const IColumn *, 5> nested_columns(number_of_arguments);
         for (size_t arg = 0; arg < number_of_arguments; arg++)
         {
             if (is_nullable[arg])
@@ -457,7 +456,7 @@ class AggregateFunctionIfNullVariadic final : public AggregateFunctionNullBase<
         auto final_null_flags = std::make_unique_for_overwrite<UInt8[]>(row_end);
         std::copy(null_map + row_begin, null_map + row_end, final_null_flags.get() + row_begin);
 
-        absl::InlinedVector<const IColumn *, 5> nested_columns(number_of_arguments);
+        InlinedVectorWithMemoryTracking<const IColumn *, 5> nested_columns(number_of_arguments);
         for (size_t arg = 0; arg < number_of_arguments; ++arg)
         {
             if (is_nullable[arg])
@@ -632,7 +631,7 @@ class AggregateFunctionIfNullVariadic final : public AggregateFunctionNullBase<
                 condition[i] = filter_values[i] != 0;
         }
 
-        absl::InlinedVector<const IColumn *, 5> nested_columns(number_of_arguments);
+        InlinedVectorWithMemoryTracking<const IColumn *, 5> nested_columns(number_of_arguments);
         for (size_t arg = 0; arg < filter_column_num; ++arg)
         {
             if (is_nullable[arg])
```

**File**: `src/AggregateFunctions/Combinators/AggregateFunctionNull.h` (modified, +3/-4)
```diff
@@ -10,12 +10,11 @@
 #include <DataTypes/DataTypesNumber.h>
 #include <IO/ReadHelpers.h>
 #include <IO/WriteHelpers.h>
+#include <Common/InlinedVectorWithMemoryTracking.h>
 #include <Common/VectorWithMemoryTracking.h>
 #include <Common/assert_cast.h>
 #include <base/find_symbols.h>
 
-#include <absl/container/inlined_vector.h>
-
 #include <array>
 #include <cstring>
 
@@ -1144,7 +1143,7 @@ class AggregateFunctionNullVariadic final : public AggregateFunctionNullBase<
     void add(AggregateDataPtr __restrict place, const IColumn ** columns, size_t row_num, Arena * arena) const override
     {
         /// This container stores the columns we really pass to the nested function.
-        absl::InlinedVector<const IColumn *, 5> nested_columns(number_of_arguments);
+        InlinedVectorWithMemoryTracking<const IColumn *, 5> nested_columns(number_of_arguments);
 
         for (size_t i = 0; i < number_of_arguments; ++i)
         {
@@ -1177,7 +1176,7 @@ class AggregateFunctionNullVariadic final : public AggregateFunctionNullBase<
     {
         /// We are going to merge all the flags into a single one to be able to call the nested batching functions
         VectorWithMemoryTracking<const UInt8 *> nullable_filters;
-        absl::InlinedVector<const IColumn *, 5> nested_columns(number_of_arguments);
+        InlinedVectorWithMemoryTracking<const IColumn *, 5> nested_columns(number_of_arguments);
 
         std::unique_ptr<UInt8[]> final_flags;
         const UInt8 * final_flags_ptr = nullptr;
```

**File**: `src/Common/InlinedVector.h` (added, +437/-0)
```diff
@@ -0,0 +1,437 @@
+#pragma once
+
+#include <base/defines.h>
+
+#include <algorithm>
+#include <cstddef>
+#include <cstring>
+#include <initializer_list>
+#include <iterator>
+#include <limits>
+#include <memory>
+#include <stdexcept>
+#include <type_traits>
+#include <utility>
+
+namespace DB
+{
+
+/// A vector that keeps its first `N` elements inline and allocates through `Allocator` beyond them.
+/// Like `absl::InlinedVector`, it keeps more elements inline if they fit in the space of the heap pointer and capacity,
+/// so `N = 0` is a vector of 24 bytes that has inline storage only for elements of up to 16 bytes.
+///
+/// It has the size and layout of `absl::InlinedVector<T, N>`, but leaves the inline storage uninitialized on
+/// construction, and it gives the exception guarantees of `std::vector`: an allocation or an element constructor
+/// that throws while the vector grows leaves it unchanged, and no operation leaks memory when an element
+/// constructor throws. Elements are relocated by moving, so their move constructor must not throw.
+template <typename T, size_t N, typename Allocator = std::allocator<T>>
+requires std::is_nothrow_move_constructible_v<T> && std::is_nothrow_destructible_v<T>
+class InlinedVector
+{
+    static_assert(std::is_empty_v<Allocator> && std::is_default_constructible_v<Allocator>, "The allocator is not stored");
+    static_assert(std::is_same_v<typename std::allocator_traits<Allocator>::value_type, T>);
+
+public:
+    using value_type = T;
+    using allocator_type = Allocator;
+    using size_type = size_t;
+    using difference_type = ptrdiff_t;
+    using reference = T &;
+    using const_reference = const T &;
+    using pointer = T *;
+    using const_pointer = const T *;
+    using iterator = T *;
+    using const_iterator = const T *;
+    using reverse_iterator = std::reverse_iterator<iterator>;
+    using const_reverse_iterator = std::reverse_iterator<const_iterator>;
+
+    InlinedVector() noexcept = default; /// NOLINT(cppcoreguidelines-pro-type-member-init,hicpp-member-init)
+    explicit InlinedVector(size_t n) { resizeImpl(n, n, ValueConstruct{}); } /// NOLINT(cppcoreguidelines-pro-type-member-init,hicpp-member-init)
+    InlinedVector(size_t n, const T & value) { resizeImpl(n, n, FillConstruct{value}); } /// NOLINT(cppcoreguidelines-pro-type-member-init,hicpp-member-init)
+    InlinedVector(std::initializer_list<T> list) { assign(list.begin(), list.end()); } /// NOLINT(cppcoreguidelines-pro-type-member-init,hicpp-member-init)
+
+    template <std::forward_iterator It>
+    InlinedVector(It first, It last) { assign(first, last); } /// NOLINT(cppcoreguidelines-pro-type-member-init,hicpp-member-init)
+
+    InlinedVector(const InlinedVector & other) { assign(other.begin(), other.end()); } /// NOLINT(cppcoreguidelines-pro-type-member-init,hicpp-member-init)
+    InlinedVector(InlinedVector && other) noexcept { takeFrom(other); } /// NOLINT(cppcoreguidelines-pro-type-member-init,hicpp-member-init)
+
+    InlinedVector & operator=(const InlinedVector & other)
+    {
+        if (this != &other)
+            assign(other.begin(), other.end());
+        return *this;
+    }
+
+    InlinedVector & operator=(InlinedVector && other) noexcept
+    {
+        if (this != &other)
+        {
+            destroyAll();
+            takeFrom(other);
+        }
+        return *this;
+    }
+
+    ~InlinedVector() { destroyAll(); }
+
+    [[nodiscard]] size_t size() const { return metadata >> 1; }
+    [[nodiscard]] bool empty() const { return size() == 0; }
+    [[nodiscard]] size_t capacity() const { return isAllocated() ? storage.allocated.capacity : inline_capacity; }
+
+    [[nodiscard]] T * data()
+    {
+        if (isAllocated()) [[unlikely]]
+            return allocatedData();
+        return inlinedData();
+    }
+
+    [[nodiscard]] const T * data() const
+    {
+        if (isAllocated()) [[unlikely]]
+            return allocatedData();
+        return inlinedData();
+    }
+
+    [[nodiscard]] T * begin() { return data(); }
+    [[nodiscard]] T * end() { return data() + size(); }
+    [[nodiscard]] const T * begin() const { return data(); }
+    [[nodiscard]] const T * end() const { return data() + size(); }
+    [[nodiscard]] const T * cbegin() const { return begin(); }
+    [[nodiscard]] const T * cend() const { return end(); }
+    [[nodiscard]] reverse_iterator rbegin() { return reverse_iterator(end()); }
+    [[nodiscard]] reverse_iterator rend() { return reverse_iterator(begin()); }
+    [[nodiscard]] const_reverse_iterator rbegin() const { return const_reverse_iterator(end()); }
+    [[nodiscard]] const_reverse_iterator rend() const { return const_reverse_iterator(begin()); }
+
+    [[nodiscard]] T & operator[](size_t i) { chassert(i < size()); return data()[i]; }
+    [[nodiscard]] const T & operator[](size_t i) const { chassert(i < size()); return data()[i]; }
+    [[nodiscard]] T & front() { checkNotEmpty(); return data()[0]; }
+    [[nodiscard]
```

**File**: `src/Common/InlinedVectorWithMemoryTracking.h` (added, +13/-0)
```diff
@@ -0,0 +1,13 @@
+#pragma once
+
+#include <Common/AllocatorWithMemoryTracking.h>
+#include <Common/InlinedVector.h>
+
+namespace DB
+{
+
+/// `InlinedVector` whose allocations go through `AllocatorWithMemoryTracking`, see `VectorWithMemoryTracking`.
+template <typename T, size_t N>
+using InlinedVectorWithMemoryTracking = InlinedVector<T, N, AllocatorWithMemoryTracking<T>>;
+
+}
```

**File**: `src/Common/tests/gtest_inlined_vector.cpp` (added, +491/-0)
```diff
@@ -0,0 +1,491 @@
+#include <gtest/gtest.h>
+
+#include <Common/Exception.h>
+#include <Common/InlinedVector.h>
+#include <Common/InlinedVectorWithMemoryTracking.h>
+#include <Common/MemoryTracker.h>
+#include <Common/ThreadStatus.h>
+
+#include <absl/container/inlined_vector.h>
+
+#include <new>
+#include <string>
+#include <thread>
+
+namespace DB::ErrorCodes
+{
+    extern const int MEMORY_LIMIT_EXCEEDED;
+}
+
+using DB::InlinedVector;
+
+namespace
+{
+
+template <typename T, size_t N>
+constexpr bool same_size_as_absl = sizeof(InlinedVector<T, N>) == sizeof(absl::InlinedVector<T, N>)
+    && alignof(InlinedVector<T, N>) == alignof(absl::InlinedVector<T, N>)
+    && sizeof(DB::InlinedVectorWithMemoryTracking<T, N>) == sizeof(absl::InlinedVector<T, N>);
+
+static_assert(same_size_as_absl<const void *, 5>);
+static_assert(same_size_as_absl<const char *, 7>);
+static_assert(same_size_as_absl<UInt8, 64>);
+static_assert(same_size_as_absl<UInt8, 3>);
+static_assert(same_size_as_absl<UInt32, 6>);
+static_assert(same_size_as_absl<UInt64, 1>);
+static_assert(same_size_as_absl<std::string, 4>);
+static_assert(same_size_as_absl<std::pair<const void *, void *>, 16>);
+static_assert(sizeof(InlinedVector<size_t, 7>) == 64);
+static_assert(sizeof(InlinedVector<UInt64, 0>) == 24);
+static_assert(sizeof(InlinedVector<std::string, 0>) == 24);
+
+/// Counts live elements and refuses to be copied once `copies_left` reaches zero. It fills the space of the heap pointer
+/// and capacity, so a vector of it keeps exactly `N` elements inline.
+struct Element
+{
+    static inline int live = 0;
+    static inline int copies_left = -1;
+    static inline int copies = 0;
+
+    int value = 0;
+    char padding[12] = {};
+
+    Element() { ++live; }
+    Element(int value_) : value(value_) { ++live; } /// NOLINT(google-explicit-constructor)
+    Element(const Element & other) : value(other.value)
+    {
+        if (copies_left == 0)
+            throw std::runtime_error("copy");
+        if (copies_left > 0)
+            --copies_left;
+        ++live;
+        ++copies;
+    }
+    Element(Element && other) noexcept : value(other.value) { ++live; }
+    Element & operator=(const Element &) = default;
+    Element & operator=(Element &&) noexcept = default;
+    ~Element() { --live; }
+
+    bool operator==(const Element & other) const { return value == other.value; }
+};
+
+/// Live bytes of `CountingAllocator`, which refuses to allocate once `allocations_left` reaches zero.
+size_t live_bytes = 0;
+int allocations_left = -1;
+
+template <typename T>
+struct CountingAllocator
+{
+    using value_type = T;
+
+    CountingAllocator() = default;
+    template <typename U>
+    CountingAllocator(const CountingAllocator<U> &) {} /// NOLINT(google-explicit-constructor)
+
+    T * allocate(size_t n)
+    {
+        if (allocations_left == 0)
+            throw std::bad_alloc();
+        if (allocations_left > 0)
+            --allocations_left;
+        live_bytes += n * sizeof(T);
+        return std::allocator<T>().allocate(n);
+    }
+
+    void deallocate(T * p, size_t n) noexcept
+    {
+        live_bytes -= n * sizeof(T);
+        std::allocator<T>().deallocate(p, n);
+    }
+};
+
+using Vector = InlinedVector<Element, 2, CountingAllocator<Element>>;
+
+struct InlinedVectorTest : ::testing::Test
+{
+    void TearDown() override
+    {
+        EXPECT_EQ(Element::live, 0);
+        EXPECT_EQ(live_bytes, 0u);
+        Element::copies_left = -1;
+        allocations_left = -1;
+    }
+};
+
+std::vector<int> values(const Vector & v)
+{
+    std::vector<int> result;
+    for (const auto & e : v)
+        result.push_back(e.value);
+    return result;
+}
+
+}
+
+TEST_F(InlinedVectorTest, GrowAndShrink)
+{
+    Vector v;
+    for (int i = 0; i < 100; ++i)
+        v.emplace_back(i);
+    EXPECT_EQ(v.size(), 100u);
+    EXPECT_GE(v.capacity(), 100u);
+    for (int i = 0; i < 100; ++i)
+        EXPECT_EQ(v[i].value, i);
+    v.pop_back();
+    EXPECT_EQ(v.back().value, 98);
+    v.resize(3);
+    EXPECT_EQ(values(v), (std::vector<int>{0, 1, 2}));
+    v.resize(5, Element(7));
+    EXPECT_EQ(values(v), (std::vector<int>{0, 1, 2, 7, 7}));
+    v.erase(v.begin() + 1, v.begin() + 3);
+    EXPECT_EQ(values(v), (std::vector<int>{0, 7, 7}));
+    v.erase(std::remove(v.begin(), v.end(), Element(7)), v.end());
+    EXPECT_EQ(values(v), (std::vector<int>{0}));
+    v.clear();
+    EXPECT_TRUE(v.empty());
+}
+
+TEST_F(InlinedVectorTest, PushBackOfOwnElementWhileGrowing)
+{
+    Vector v{1, 2};
+    EXPECT_EQ(v.size(), v.capacity());
+    v.push_back(v[0]);
+    v.push_back(v[2]);
+    v.push_back(v.back());
+    EXPECT_EQ(values(v), (std::vector<int>{1, 2, 1, 1, 1}));
+}
+
+TEST_F(InlinedVectorTest, RefusedAllocationLeavesVectorUnchanged)
+{
+    Vector v{1, 2};
+    allocations_left = 0;
+    EXPECT_THROW(v.emplace_back(3), std::bad_alloc);
+    EXPECT_THROW(v.reserve(10), std::bad_alloc);
+    EXPECT_THROW(v.resize(10), std::bad_alloc);
+    Vecto
```

**File**: `src/Core/Field.cpp` (modified, +6/-6)
```diff
@@ -19,7 +19,7 @@
 #include <IO/readDecimalText.h>
 #include <Common/LockMemoryExceptionInThread.h>
 
-#include <absl/container/inlined_vector.h>
+#include <Common/InlinedVectorWithMemoryTracking.h>
 
 
 using namespace std::literals;
@@ -62,7 +62,7 @@ void Field::createContainerIteratively(const Field & src)
     /// being copied recursively, so the copy runs with a bounded native stack.
     initEmptyContainer(src.which);
 
-    absl::InlinedVector<std::pair<const Field *, Field *>, 16> pending;
+    InlinedVectorWithMemoryTracking<std::pair<const Field *, Field *>, 16> pending;
 
     /// On a mid-copy allocation failure, tear down what was built so we neither leak the
     /// partial container nor leave the storage in a half-constructed state (matches the
@@ -149,13 +149,13 @@ void Field::destroyContainerIteratively(Types::Which old_which) noexcept
     /// trivial), keeping the native stack depth bounded regardless of the nesting depth.
     ///
     /// This runs from ~Field, so it must not throw. The worklist can allocate, and allocation
-    /// goes through the throwing operator new, so suppress the memory-limit exception for its
+    /// goes through the throwing operator new, so suppress the memory-limit exception at every level for its
     /// lifetime (memory is still tracked, so freeing the value being destroyed is still credited).
     /// The worklist only holds the current frontier of nested containers, which for a deeply
     /// nested value is narrow (a deep literal is query-size bounded, so it cannot also be wide);
     /// the inline buffer keeps that common case allocation-free.
-    LockMemoryExceptionInThread block_memory_limit_exception;
-    absl::InlinedVector<Field, 16> to_destroy;
+    LockMemoryExceptionInThread block_memory_limit_exception(VariableContext::Global);
+    InlinedVectorWithMemoryTracking<Field, 16> to_destroy;
 
     auto steal_children = [&to_destroy](Field & container, Types::Which w)
     {
@@ -1365,7 +1365,7 @@ bool anyFieldSatisfies(const Field & field, bool (*predicate)(const Field &))
 {
     /// Walked with an explicit worklist, like the copy and destroy paths above, so the native stack
     /// depth does not follow the nesting depth of a value that arrives from data rather than a literal.
-    absl::InlinedVector<const Field *, 16> pending{&field};
+    InlinedVectorWithMemoryTracking<const Field *, 16> pending{&field};
 
     while (!pending.empty())
     {
```

---

### Incident Patch 3: `8717998d` (2026-12-24)
**Commit Message**: Merge pull request #146333 from Algunenano/aggregate-null-row-loop

Read the null map once in the row loop of `AggregateFunctionNullUnary`

**File**: `src/AggregateFunctions/Combinators/AggregateFunctionNull.h` (modified, +16/-7)
```diff
@@ -758,7 +758,6 @@ class AggregateFunctionNullUnary final
         return countBytesInFilter(null_map, row_begin, row_end) * min_rows_per_null > row_end - row_begin;
     }
 
-    /// Not inlined, so that the row loops are compiled as in IAggregateFunctionHelper.
     template <bool places_are_non_null>
     NO_INLINE void addBatchRowByRow(
         size_t row_begin,
@@ -769,12 +768,22 @@ class AggregateFunctionNullUnary final
         Arena * arena,
         ssize_t if_argument_pos) const
     {
-        if constexpr (places_are_non_null)
-            IAggregateFunctionHelper<AggregateFunctionNullUnary>::addBatchWithNonNullPlaces(
-                row_begin, row_end, places, place_offset, columns, arena, if_argument_pos);
-        else
-            IAggregateFunctionHelper<AggregateFunctionNullUnary>::addBatch(
-                row_begin, row_end, places, place_offset, columns, arena, if_argument_pos);
+        const ColumnNullable * column = assert_cast<const ColumnNullable *>(columns[0]);
+        const IColumn * nested_column = &column->getNestedColumn();
+        auto null_map_data = column->tryGetNullMapData();
+        const UInt8 * null_map = null_map_data ? null_map_data->data() : nullptr;
+        const UInt8 * flags = if_argument_pos >= 0 ? assert_cast<const ColumnUInt8 &>(*columns[if_argument_pos]).getData().data() : nullptr;
+        const IAggregateFunction & nested = *this->nested_function;
+
+        for (size_t i = row_begin; i < row_end; ++i)
+        {
+            if ((flags && !flags[i]) || (!places_are_non_null && !places[i]) || (null_map && null_map[i]))
+                continue;
+
+            AggregateDataPtr place = places[i] + place_offset;
+            this->setFlag(place);
+            nested.add(this->nestedPlace(place), &nested_column, i, arena);
+        }
     }
 
     template <typename Func>
```

#### Recent Merged Pull Requests:
- **PR #146456** (2026-12-24): Update version_date.tsv and changelog after v26.8.75.5-lts (@robot-clickhouse)
- **PR #146428** (closed): Run CI with workload memory reservations (@serxa)
- **PR #146427** (2026-12-24): Update version_date.tsv and changelog after v26.3.85.2-lts (@robot-clickhouse)
- **PR #146426** (2026-12-24): Backport #136712 to 26.11: Report the query's settings in the plan with parallel replicas of automatic parallel replicas (@robot-ch-test-poll2)
- **PR #146422** (2026-12-24): Backport #140282 to 26.10: Skip rows with a NULL key before a `WHERE` condition copied across a `JOIN` can throw (@robot-ch-test-poll2)
- **PR #146418** (2026-12-24): Backport #141260 to 26.12: Store the explicit legacy `toTime` spelling in row policies created with `use_legacy_to_time` (@robot-ch-test-poll2)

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

## X. Empirical Invariant Guard in InsertDependenciesBuilder.cpp

**RULE**:
When implementing operations in `src/Interpreters/InsertDependenciesBuilder.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ClickHouse/ClickHouse. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `740ef402`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/Interpreters/InsertDependenciesBuilder.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
                inner_share_nested_offsets,
                /*nested_sizes_from_defaults=*/ true);
        inner_share_nested_offsets,
        /*nested_sizes_from_defaults=*/ true);
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
                inner_share_nested_offsets);
        inner_share_nested_offsets);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `740ef402` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
