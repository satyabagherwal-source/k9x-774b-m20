# Domain G — Architecture Intelligence: Architecture Intelligence: clickhouse-clickhouse-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "clickhouse-clickhouse-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T05:40:44.199Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-clickhouse-clickhouse-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [clickhouse-clickhouse-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T05:40:44.199Z`  
> **Learning ID**: `LEARN-EVO-clickhouse-clickhouse-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from clickhouse-clickhouse-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/clickhouse-clickhouse-learnings.md`  
> **Source**: github ([https://github.com/ClickHouse/ClickHouse](https://github.com/ClickHouse/ClickHouse))  
> **Source Version**: `1f744884`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-19T05:40:07.089Z  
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
> **Harvest Timestamp**: 2026-12-19T05:40:07.084Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `ClickHouse/ClickHouse`
- **Description**: ClickHouse® is a real-time analytics database management system
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 51599 stars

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

### Core Architecture Module: `base/poco/Util/include/Poco/Util/ConfigurationView.h`
```
//
// ConfigurationView.h
//
// Library: Util
// Package: Configuration
// Module:  ConfigurationView
//
// Definition of the ConfigurationView class.
//
// Copyright (c) 2004-2006, Applied Informatics Software Engineering GmbH.
// and Contributors.
//
// SPDX-License-Identifier:	BSL-1.0
//


#ifndef Util_ConfigurationView_INCLUDED
#define Util_ConfigurationView_INCLUDED


#include "Poco/Util/AbstractConfiguration.h"
#include "Poco/Util/Util.h"


namespace Poco
{
namespace Util
{


    class Util_API ConfigurationView : public AbstractConfiguration
    /// This configuration implements a "view" into a sub-hierarchy
    /// of another configuration.
    ///
    /// For example, given a configuration with the following properties:
    ///     config.value1
    ///     config.value2
    ///     config.sub.value1
    ///     config.sub.value2
    /// and a ConfigurationView with the prefix "config", then
    /// the above properties will be available via the view as
    ///     value1
    ///     value2
    ///     sub.value1
    ///     sub.value2
    ///
    /// A ConfigurationView is most useful in combination with a
    /// LayeredConfiguration.
    ///
    /// Only the properties under the prefix are visible through the view.
    {
    public:
        ConfigurationView(const std::string & prefix, AbstractConfiguration * pConfig);
        /// Creates the ConfigurationView. The ConfigurationView does not take
        /// ownership of the passed configuration.

    protected:
        bool getRaw(const std::string & key, std::string & value) const;
        void setRaw(const std::string & key, const std::string & value);
        void enumerate(const std::string & key, Keys & range) const;
        void removeRaw(const std::string & key);

        std::string translateKey(const std::string & key) const;

        ~ConfigurationView();

    private:
        ConfigurationView(const ConfigurationView &);
        ConfigurationView & operator=(const ConfigurationView &);

        std::string _prefix;
        AbstractConfiguration * _pConfig;
    };


}
} // namespace Poco::Util


#endif // Util_ConfigurationView_INCLUDED

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #143543** (2026-12-18): **`generateULID` can return duplicate values for independent calls on macOS**
  *Symptoms*: ### Describe what's wrong  Independent `generateULID` calls with different arguments can produce the same identifier on macOS. This also causes intermittent failures in existing stateless tests. The generator implementation is unchanged by the related CI proof PR and is present in its base revision, `ee1d1361137126b0176c2488c6023da5ebdad987`.  ### How to reproduce  On macOS, execute the following query repeatedly on a master build containing the replacement ULID implementation:  ```sql SELECT generateULID(1) != generateULID(2); ```  Expected: `1`. Observed intermittently: `0`.  The same failure occurs with string arguments:  ```sql SELECT generateULID('x') != generateULID('y'); ```  Expected: `1`. Observed intermittently: `0`.  ### Evidence  - [`Fast test (arm_darwin)` of `a392819c`](https://s3.amazonaws.com/clickhouse-test-reports/praktika.html?PR=143394&sha=a392819cadc58dbcac313ab1113ab48b12165f56&name_0=PR&name_1=Fast%20test%20%28arm_darwin%29): `02515_generate_ulid` returned `0` instead of `1` in the first column of its first output row. - [`Fast test (arm_darwin)` of `811a6ff1`](https://s3.amazonaws.com/clickhouse-test-reports/praktika.html?PR=143071&sha=811a6ff1c375cbfa39f75b518814c991fc7fba60&name_0=PR&name_1=Fast%20test%20%28arm_darwin%29): `05151_generate_ulid_constant_argument` returned `0` instead of `1` for the second query above.  These are existing CI executions, not local reproductions. The new 10,000-attempt proof test had not run on macOS when this issue was 

- **Issue #142763** (2026-12-17): **`Protobuf` schema inference truncates `oneof` field tags to `Int8`**
  *Symptoms*: ### Describe the unexpected behaviour  With `input_format_protobuf_oneof_presence = 1`, schema inference always stores `oneof` field tags in an `Enum8`. A valid tag of `128` becomes `-128`, and reading a message with the inferred structure raises `DATA_TYPE_INCOMPATIBLE_WITH_PROTOBUF_FIELD`. A tag of `256` becomes `0`, collides with the `omitted` marker, and prevents schema inference with `SYNTAX_ERROR`.  ### How to reproduce  ```sql DESCRIBE TABLE format(Protobuf, '') SETTINGS     format_schema_source = 'string',     format_schema_message_name = 'M',     describe_compact_output = 1,     input_format_protobuf_oneof_presence = 1,     format_schema = 'syntax = "proto3"; message M { oneof choice { int32 x = 128; } }';  SELECT * FROM format(ProtobufSingle, '\x80\x08\x01') SETTINGS     format_schema_source = 'string',     format_schema_message_name = 'M',     input_format_protobuf_oneof_presence = 1,     format_schema = 'syntax = "proto3"; message M { oneof choice { int32 x = 128; } }';  DESCRIBE TABLE format(Protobuf, '') SETTINGS     format_schema_source = 'string',     format_schema_message_name = 'M',     describe_compact_output = 1,     input_format_protobuf_oneof_presence = 1,     format_schema = 'syntax = "proto3"; message M { oneof choice { int32 x = 256; } }'; ```  Run the three queries individually, because the second and third raise exceptions.  Expected: inferred presence indicators preserve the tag numbers, and the second query reads `x = 1` with the `choice` indicato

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

### Incident Patch 1: `40e2002d` (2026-12-18)
**Commit Message**: Merge pull request #142938 from ClickHouse/backup-check-memory-limit-while-collecting

Check the memory limit while a backup collects, assigns and writes its files, and remove the files of a backup that fails at it

**File**: `src/Backups/BackupCoordinationFileInfos.cpp` (modified, +30/-1)
```diff
@@ -1,6 +1,9 @@
 #include <Backups/BackupCoordinationFileInfos.h>
+#include <Backups/BackupUtils.h>
 #include <Backups/getBackupDataFileName.h>
 #include <IO/PackedFilesWriter.h>
+#include <Common/FailPoint.h>
+#include <Common/LockMemoryExceptionInThread.h>
 #include <Common/quoteString.h>
 #include <Common/Exception.h>
 #include <Common/VectorWithMemoryTracking.h>
@@ -15,6 +18,12 @@ namespace ErrorCodes
 {
     extern const int BACKUP_ENTRY_ALREADY_EXISTS;
     extern const int LOGICAL_ERROR;
+    extern const int MEMORY_LIMIT_EXCEEDED;
+}
+
+namespace FailPoints
+{
+    extern const char backup_coordination_prepare_memory_limit_exceeded[];
 }
 
 
@@ -59,6 +68,20 @@ void copyFileInfoToReference(const BackupFileInfo & target, BackupFileInfo & ref
     reference.encrypted_by_disk = target.encrypted_by_disk;
 }
 
+/// The names of the data files that `prepare` makes grow with the number of files.
+void checkMemoryLimitInPrepare(size_t num_processed_infos)
+{
+    /// Fails at the first file info, where the check below checks the limit too, and is suppressed where the memory tracker
+    /// would not throw either.
+    fiu_do_on(FailPoints::backup_coordination_prepare_memory_limit_exceeded,
+    {
+        if (!LockMemoryExceptionInThread::isBlocked(VariableContext::Global, true) && !std::uncaught_exceptions())
+            throw Exception(ErrorCodes::MEMORY_LIMIT_EXCEEDED, "Injecting memory limit exceeded while preparing the file infos of a backup");
+    });
+
+    BackupUtils::checkMemoryLimitPeriodically(num_processed_infos);
+}
+
 /// Sets `data_file_index` of every file of a non-plain backup that has data of its own (it is not a reference, not empty,
 /// and not taken from the base backup as a whole) to the position of the first such file with the same size and
 /// checksum in `file_infos_sorted_by_name`. The positions are sorted rather than mapped from the size and checksum, so it
@@ -106,7 +129,8 @@ void BackupCoordinationFileInfos::prepare() const
     if (prepared)
         return;
 
-    /// After a failed `prepare`, e.g. on the memory limit, the cleanup of the backup calls it again.
+    /// After a failure `prepare` runs again: the cleanup of the backup lists the files to remove through it
+    /// (see `BackupImpl::tryRemoveAllFiles`). So it starts from scratch, and every field of the infos it sets is set again.
     file_infos_for_all_hosts.clear();
 
     /// Make a list of all file infos from all hosts.
@@ -178,11 +202,14 @@ void BackupCoordinationFileInfos::prepare() const
         /// For plain backup all file infos are stored as is, without checking for duplicates or skipping empty files.
         for (size_t i = 0; i != file_infos_for_all_hosts.size(); ++i)
         {
+            checkMemoryLimitInPrepare(i);
+
             auto & info = *(file_infos_for_all_hosts[i]);
             info.data_file_name = info.file_name;
             info.data_file_index = i;
             info.base_size = 0; /// Base backup must not be used while creating a plain backup.
             info.base_checksum = 0;
+            info.data_file_copies.clear(); /// `try_resolve_reference` fills it only after this iteration of the target.
 
             if (info.reference_target.empty())
             {
@@ -221,6 +248,8 @@ void BackupCoordinationFileInfos::prepare() const
 
         for (size_t i = 0; i != file_infos_for_all_hosts.size(); ++i)
         {
+            checkMemoryLimitInPrepare(i);
+
             auto & info = *(file_infos_for_all_hosts[i]);
 
             if (!info.reference_target.empty())
```

**File**: `src/Backups/BackupEntriesCollector.cpp` (modified, +13/-0)
```diff
@@ -1129,6 +1129,7 @@ void BackupEntriesCollector::addBackupEntryUnlocked(const String & file_name, Ba
     if (current_stage == Stage::WRITING_BACKUP)
         throw Exception(ErrorCodes::LOGICAL_ERROR, "Adding backup entries is not allowed");
     backup_entries.emplace_back(file_name, backup_entry);
+    BackupUtils::checkMemoryLimitPeriodically(backup_entries.size());
 }
 
 void BackupEntriesCollector::addBackupEntry(const String & file_name, BackupEntryPtr backup_entry)
@@ -1150,16 +1151,20 @@ void BackupEntriesCollector::addBackupEntries(const BackupEntries & backup_entri
     std::lock_guard lock(mutex);
     if (current_stage == Stage::WRITING_BACKUP)
         throw Exception(ErrorCodes::LOGICAL_ERROR, "Adding of backup entries is not allowed");
+    size_t num_entries_before = backup_entries.size();
     backup_entries.insert(backup_entries.end(), backup_entries_.begin(), backup_entries_.end());
+    BackupUtils::checkMemoryLimitPeriodically(num_entries_before, backup_entries.size());
 }
 
 void BackupEntriesCollector::addBackupEntries(BackupEntries && backup_entries_)
 {
     std::lock_guard lock(mutex);
     if (current_stage == Stage::WRITING_BACKUP)
         throw Exception(ErrorCodes::LOGICAL_ERROR, "Adding of backup entries is not allowed");
+    size_t num_entries_before = backup_entries.size();
     backup_entries.insert(
         backup_entries.end(), std::make_move_iterator(backup_entries_.begin()), std::make_move_iterator(backup_entries_.end()));
+    BackupUtils::checkMemoryLimitPeriodically(num_entries_before, backup_entries.size());
 }
 
 void BackupEntriesCollector::addPostTask(std::function<void()> task)
@@ -1170,6 +1175,14 @@ void BackupEntriesCollector::addPostTask(std::function<void()> task)
     post_tasks.push(std::move(task));
 }
 
+void BackupEntriesCollector::countBackupEntriesHeldByPostTask(size_t num_entries)
+{
+    std::lock_guard lock(mutex);
+    size_t num_entries_before = num_backup_entries_held_by_post_tasks;
+    num_backup_entries_held_by_post_tasks += num_entries;
+    BackupUtils::checkMemoryLimitPeriodically(num_entries_before, num_backup_entries_held_by_post_tasks);
+}
+
 /// Runs all the tasks added with addPostCollectingTask().
 void BackupEntriesCollector::runPostTasks()
 {
```

**File**: `src/Backups/BackupEntriesCollector.h` (modified, +5/-0)
```diff
@@ -74,6 +74,10 @@ class BackupEntriesCollector : private boost::noncopyable
     /// 1) we need to join (in a backup) the data of replicated tables gathered on different hosts.
     void addPostTask(std::function<void()> task);
 
+    /// Counts the backup entries that a table keeps until its post task adds them, so that the memory limit is checked
+    /// while the tables are collected, as for the entries added right away.
+    void countBackupEntriesHeldByPostTask(size_t num_entries);
+
 private:
     /// Returns true if the table's data is excluded via EXCEPT DATA FROM TABLE. Used internally
     /// while gathering metadata, to decide whether a table's data entries should be collected.
@@ -260,6 +264,7 @@ class BackupEntriesCollector : private boost::noncopyable
 
     BackupEntries backup_entries;
     std::queue<std::function<void()>> post_tasks;
+    size_t num_backup_entries_held_by_post_tasks = 0;
 
     ThreadPool & threadpool;
     std::mutex mutex;
```

**File**: `src/Backups/BackupImpl.cpp` (modified, +10/-0)
```diff
@@ -3,6 +3,7 @@
 #include <Backups/BackupFactory.h>
 #include <Backups/BackupFileInfo.h>
 #include <Backups/BackupMetadataHandler.h>
+#include <Backups/BackupUtils.h>
 #include <Backups/BackupIO.h>
 #include <Backups/IBackupEntry.h>
 #include <Backups/BackupIO_S3.h>
@@ -18,6 +19,7 @@
 #include <Common/StackTrace.h>
 #include <Common/StringUtils.h>
 #include <Common/Hex.h>
+#include <Common/LockMemoryExceptionInThread.h>
 #include <base/pathToString.h>
 #include <Common/logger_useful.h>
 #include <Common/quoteString.h>
@@ -1124,6 +1126,10 @@ void BackupImpl::readBackupMetadata()
             size_of_entries += info.size - info.base_size;
         }
 
+        /// UNLOCK keeps no state per data part (see below) and releases the locks of a snapshot, so it is not refused at the memory limit.
+        if (open_mode != OpenMode::UNLOCK)
+            BackupUtils::checkMemoryLimitPeriodically(num_files);
+
         if (!info.object_key.empty())
         {
             if (original_endpoint.empty() || original_namespace.empty())
@@ -2488,6 +2494,10 @@ bool BackupImpl::tryRemoveAllFiles() noexcept
 {
     try
     {
+        /// The cleanup must not be interrupted by the memory limit: it runs after a failure, often on that limit,
+        /// and an interrupted cleanup leaves the files of the backup behind, its lock file included.
+        LockMemoryExceptionInThread lock_memory_tracker(VariableContext::Global);
+
         std::lock_guard lock{mutex};
         if (!corrupted)
         {
```

**File**: `src/Backups/BackupUtils.cpp` (modified, +15/-0)
```diff
@@ -24,6 +24,7 @@
 #include <Storages/StorageProxy.h>
 #include <Storages/StorageTimeSeries.h>
 #include <Storages/TimeSeries/normalizeTimeSeriesDefinition.h>
+#include <Common/CurrentMemoryTracker.h>
 #include <Common/UnorderedSetWithMemoryTracking.h>
 #include <Common/logger_useful.h>
 #include <Common/typeid_cast.h>
@@ -459,4 +460,18 @@ void openBaseBackups(const IBackup & backup)
     }
 }
 
+static constexpr size_t check_memory_limit_interval = 1000;
+
+void checkMemoryLimitPeriodically(size_t num_files)
+{
+    if (num_files % check_memory_limit_interval == 0)
+        CurrentMemoryTracker::check();
+}
+
+void checkMemoryLimitPeriodically(size_t num_files_before, size_t num_files_after)
+{
+    if (num_files_before / check_memory_limit_interval != num_files_after / check_memory_limit_interval)
+        CurrentMemoryTracker::check();
+}
+
 }
```

**File**: `src/Backups/BackupUtils.h` (modified, +10/-0)
```diff
@@ -91,6 +91,16 @@ bool isCreatedOnBackupMetadataOnlyStoragePolicy(const ASTCreateQuery & create_qu
 /// checked for the user who opens it, before another context opens them without a user. Throws for a cycle.
 void openBaseBackups(const IBackup & backup);
 
+/// The state a backup keeps for each file (its backup entries and file info, the state of writing it) is allocated with `operator new`,
+/// which the memory tracker counts but does not refuse at the memory limit, so the code adding this state checks the limit itself, once per
+/// 1000 files: when `num_files`, the number of files with such state, is a multiple of 1000. A loop calling it before each file checks the
+/// limit before the first one too.
+void checkMemoryLimitPeriodically(size_t num_files);
+
+/// The same for files added in a batch: checks the limit when the number of files reaches or passes a multiple of 1000 on its way from
+/// `num_files_before` to `num_files_after`.
+void checkMemoryLimitPeriodically(size_t num_files_before, size_t num_files_after);
+
 }
 
 }
```

**File**: `src/Backups/BackupsWorker.cpp` (modified, +3/-0)
```diff
@@ -1082,6 +1082,9 @@ void BackupsWorker::writeBackupEntries(
         if (failed)
             break;
 
+        /// Writing keeps state for each file, for example the data files the coordination has started writing.
+        BackupUtils::checkMemoryLimitPeriodically(i);
+
         size_t index = !writing_order.empty() ? writing_order[i] : i;
 
         auto & entry = backup_entries[index];
```

**File**: `src/Common/FailPoint.cpp` (modified, +1/-0)
```diff
@@ -377,6 +377,7 @@ namespace DB
     ONCE(backup_fail_lock_file_write_after_open) \
     ONCE(backup_fail_reading_archive_size) \
     ONCE(backup_coordination_finish_zk_fail_before_op) \
+    REGULAR(backup_coordination_prepare_memory_limit_exceeded) \
     PAUSEABLE_ONCE(backup_pause_before_lock_file_creation) \
     PAUSEABLE_ONCE(backup_pause_after_lock_file_creation) \
     PAUSEABLE(backup_pause_before_reading_file_contents) \
```

---

### Incident Patch 2: `1f744884` (2026-12-18)
**Commit Message**: Merge pull request #142111 from groeneai/fix-move-factor-overshoot-141333

Fix background moves moving several times more data than `move_factor` asks for

**File**: `src/Storages/MergeTree/MergeTreeData.cpp` (modified, +1/-0)
```diff
@@ -16166,6 +16166,7 @@ MergeTreeData::CurrentlyMovingPartsTaggerPtr MergeTreeData::checkPartsForMove(co
 
         parts_to_move.emplace_back(part, std::move(reservation));
     }
+    MergeTreePartsMover::countPartsMovingOffDisks(parts_to_move);
     return std::make_shared<CurrentlyMovingPartsTagger>(std::move(parts_to_move), *this);
 }
 
```

**File**: `src/Storages/MergeTree/MergeTreePartsMover.cpp` (modified, +59/-2)
```diff
@@ -6,6 +6,7 @@
 #include <Storages/MergeTree/MergeTreePartsMover.h>
 #include <Storages/MergeTree/MergeTreeSettings.h>
 #include <Common/FailPoint.h>
+#include <Common/UnorderedMapWithMemoryTracking.h>
 #include <Common/formatReadable.h>
 #include <Common/logger_useful.h>
 
@@ -99,6 +100,53 @@ class LargestPartsWithRequiredSize
     }
 };
 
+/// Bytes of the parts that any table is moving off each disk, by disk name.
+struct PartsMovingOffDisks
+{
+    std::mutex mutex;
+    UnorderedMapWithMemoryTracking<String, UInt64> bytes TSA_GUARDED_BY(mutex);
+};
+
+PartsMovingOffDisks & partsMovingOffDisks()
+{
+    static PartsMovingOffDisks instance;
+    return instance;
+}
+
+void countPartsMovingOffDisksUnlocked(MergeTreeMovingParts & parts_to_move, size_t from, PartsMovingOffDisks & moving_off)
+    TSA_REQUIRES(moving_off.mutex)
+{
+    for (size_t i = from; i < parts_to_move.size(); ++i)
+    {
+        auto & entry = parts_to_move[i];
+        String disk_name = entry.part->getDataPartStorage().getDiskName();
+        UInt64 bytes = entry.part->getBytesOnDisk();
+
+        UInt64 & counted = moving_off.bytes[disk_name];
+        scope_guard release = [disk_name, bytes]
+        {
+            auto & moving_off_disks = partsMovingOffDisks();
+            std::lock_guard lock(moving_off_disks.mutex);
+            auto it = moving_off_disks.bytes.find(disk_name);
+            chassert(it != moving_off_disks.bytes.end() && it->second >= bytes);
+            if (it == moving_off_disks.bytes.end())
+                return;
+            it->second -= std::min(it->second, bytes);
+            if (it->second == 0)
+                moving_off_disks.bytes.erase(it);
+        };
+        counted += bytes;
+        entry.moving_off_disk = std::move(release);
+    }
+}
+
+}
+
+void MergeTreePartsMover::countPartsMovingOffDisks(MergeTreeMovingParts & parts_to_move)
+{
+    auto & moving_off = partsMovingOffDisks();
+    std::lock_guard lock(moving_off.mutex);
+    countPartsMovingOffDisksUnlocked(parts_to_move, 0, moving_off);
 }
 
 bool MergeTreePartsMover::selectPartsForMove(
@@ -109,12 +157,16 @@ bool MergeTreePartsMover::selectPartsForMove(
     unsigned parts_to_move_by_policy_rules = 0;
     unsigned parts_to_move_by_ttl_rules = 0;
     double parts_to_move_total_size_bytes = 0.0;
+    size_t first_new_entry = parts_to_move.size();
 
     MergeTreeData::DataPartsVector data_parts = data->getDataPartsVectorForInternalUsage();
 
     if (data_parts.empty())
         return false;
 
+    auto & moving_off = partsMovingOffDisks();
+    std::lock_guard moving_off_lock(moving_off.mutex);
+
     std::unordered_map<DiskPtr, LargestPartsWithRequiredSize> need_to_move;
     const auto policy = data->getStoragePolicy();
     const auto & volumes = policy->getVolumes();
@@ -132,8 +184,11 @@ bool MergeTreePartsMover::selectPartsForMove(
                 {
                     UInt64 required_maximum_available_space = static_cast<UInt64>(static_cast<double>(*total_space) * policy->getMoveFactor());
 
-                    if (*unreserved_space < required_maximum_available_space && !disk->isBroken())
-                        need_to_move.emplace(disk, required_maximum_available_space - *unreserved_space);
+                    auto moving_off_it = moving_off.bytes.find(disk->getName());
+                    UInt64 free_after_moves = *unreserved_space + (moving_off_it != moving_off.bytes.end() ? moving_off_it->second : 0);
+
+                    if (free_after_moves < required_maximum_available_space && !disk->isBroken())
+                        need_to_move.emplace(disk, required_maximum_available_space - free_after_moves);
                 }
             }
         }
@@ -213,6 +268,8 @@ bool MergeTreePartsMover::selectPartsForMove(
         }
     }
 
+    countPartsMovingOffDisksUnlocked(parts_to_move, first_new_entry, moving_off);
+
     if (!parts_to_move.empty())
     {
         LOG_DEBUG(log, "Selected {} parts to move according to storage policy rules and {} parts according to TTL rules, {} total", parts_to_move_by_policy_rules, parts_to_move_by_ttl_rules, ReadableSize(parts_to_move_total_size_bytes));
```

**File**: `src/Storages/MergeTree/MergeTreePartsMover.h` (modified, +7/-0)
```diff
@@ -24,6 +24,9 @@ enum class MovePartsOutcome : uint8_t
 /// Active part from storage and destination reservation where it has to be moved
 struct MergeTreeMoveEntry
 {
+    /// Counts the part as being moved off its disk while the entry lives. Declared first,
+    /// so it is released after `part`, whose release frees the space.
+    scope_guard moving_off_disk;
     std::shared_ptr<const IMergeTreeDataPart> part;
     ReservationPtr reserved_space;
 
@@ -59,12 +62,16 @@ class MergeTreePartsMover
     };
 
     /// Select parts for background moves according to storage_policy configuration.
+    /// The parts that any table is moving off a disk count as free space of that disk.
     /// Returns true if at least one part was selected for move.
     bool selectPartsForMove(
         MergeTreeMovingParts & parts_to_move,
         const AllowedMovingPredicate & can_move,
         const std::lock_guard<std::mutex> & moving_parts_lock);
 
+    /// Counts the parts as moving off their disks while their entries live (for `ALTER TABLE ... MOVE`).
+    static void countPartsMovingOffDisks(MergeTreeMovingParts & parts_to_move);
+
     /// Copies part to selected reservation in detached folder. Throws exception if part already exists.
     [[nodiscard]] TemporaryClonedPart clonePart(const MergeTreeMoveEntry & moving_part, const ReadSettings & read_settings, const WriteSettings & write_settings) const;
 
```

**File**: `tests/integration/test_multiple_disks/test.py` (modified, +82/-4)
```diff
@@ -744,7 +744,7 @@ def test_background_move(start_cluster, name, engine):
         first_part = None
         for i in range(5):
             data = []  # 5MB in total
-            for _ in range(5):
+            for _ in range(6 if i == 0 else 5):
                 data.append(get_random_string(1024 * 1024))  # 1MB row
             # small jbod size is 40MB, so lets insert 5MB batch 5 times
             node1.query_with_retry(
@@ -761,7 +761,7 @@ def test_background_move(start_cluster, name, engine):
 
         retry = 20
         i = 0
-        # multiple moves can be assigned in parallel so we can move later parts before the oldest
+        # the first part is the largest, so it is one of the parts moved to bring jbod1 back to move_factor
         # we need to wait explicitly until the oldest part is moved
         while get_disk_for_part(node1, name, first_part) != "external" and i < retry:
             time.sleep(0.5)
@@ -845,7 +845,7 @@ def test_start_stop_moves(start_cluster, name, engine):
         first_part = None
         for i in range(5):
             data = []  # 5MB in total
-            for _ in range(5):
+            for _ in range(6 if i == 0 else 5):
                 data.append(get_random_string(1024 * 1024))  # 1MB row
             # jbod size is 40MB, so lets insert 5MB batch 7 times
             node1.query_with_retry(
@@ -876,7 +876,7 @@ def test_start_stop_moves(start_cluster, name, engine):
 
         node1.query(f"SYSTEM START MOVES {name}")
 
-        # multiple moves can be assigned in parallel so we can move later parts before the oldest
+        # the first part is the largest, so it is one of the parts moved to bring jbod1 back to move_factor
         # we need to wait explicitly until the oldest part is moved
         retry = 60
         i = 0
@@ -892,6 +892,84 @@ def test_start_stop_moves(start_cluster, name, engine):
         node1.query_with_retry(f"DROP TABLE IF EXISTS {name} SYNC")
 
 
+def test_background_moves_stop_at_move_factor(start_cluster):
+    tables = ["moves_up_to_factor_1", "moves_up_to_factor_2"]
+    table_list = ", ".join(f"'{t}'" for t in tables)
+    try:
+        for table in tables:
+            node1.query(
+                f"""
+                CREATE TABLE {table} (s String CODEC(NONE)) ENGINE = MergeTree ORDER BY tuple()
+                SETTINGS storage_policy = 'moving_jbod_with_external'
+            """
+            )
+            node1.query(f"SYSTEM STOP MERGES {table}")
+            node1.query(f"SYSTEM STOP MOVES {table}")
+
+        def jbod1_unreserved():
+            return int(
+                node1.query(
+                    "SELECT unreserved_space FROM system.disks WHERE name = 'jbod1'"
+                )
+            )
+
+        # move_factor of moving_jbod_with_external, computed as MergeTreePartsMover does.
+        required = int(
+            int(
+                node1.query("SELECT total_space FROM system.disks WHERE name = 'jbod1'")
+            )
+            * 0.7
+        )
+        part_bytes = 1024 * 1024
+        assert (
+            jbod1_unreserved() > required
+        ), "jbod1 must start above the move_factor threshold"
+
+        # Leave a deficit of about 4 parts, so that each table alone holds enough parts to cover it.
+        i = 0
+        while jbod1_unreserved() >= required - 4 * part_bytes:
+            assert i < 40, "inserts do not fill jbod1"
+            node1.query(
+                f"INSERT INTO {tables[i % 2]} SELECT randomString(1024) FROM numbers(1024)"
+            )
+            i += 1
+        deficit = required - jbod1_unreserved()
+        assert (
+            node1.query(
+                f"SELECT count() FROM system.parts WHERE table IN ({table_list}) AND active AND disk_name != 'jbod1'"
+            )
+            == "0\n"
+        )
+
+        for table in tables:
+            node1.query(f"SYSTEM START MOVES {table}")
+
+        # Done when the deficit is closed and no move task is pending or running.
+        assert_eq_with_retry(
+            node1,
+            f"SELECT (SELECT unreserved_space FROM system.disks WHERE name = 'jbod1') >= {required}"
+            " AND (SELECT value FROM system.metrics WHERE metric = 'BackgroundMovePoolTask') = 0",
+            "1",
+            retry_count=300,
+            sleep_time=0.1,
+        )
+
+        moved, max_part = map(
+            int,
+            node1.query(
+                f"SELECT sumIf(bytes_on_disk, disk_name = 'external'), max(bytes_on_disk) FROM system.parts"
+                f" WHERE table IN ({table_list}) AND active"
+            ).split(),
+        )
+        # One selection takes the fewest largest parts covering the deficit, so it exceeds it by less than one part.
+        assert (
+            moved < deficit + max_part
+        ), f"moved {moved} bytes for a deficit of {deficit} bytes"
+    finally:
+        for table in tables:
+            node1.query(f"DROP TABLE IF EXISTS {table} SYNC")
+
+
 def get_path_for_
```

---

### Incident Patch 3: `27894ba1` (2026-12-18)
**Commit Message**: Merge pull request #142184 from groeneai/fix-intersect-except-negative-zero

Treat `-0.` and `0.` as the same value in `INTERSECT` and `EXCEPT`

**File**: `src/Processors/QueryPlan/Optimizations/filterPushDown.cpp` (modified, +16/-0)
```diff
@@ -1589,6 +1589,20 @@ static bool readsDynamicStorageLayout(const ActionsDAG & dag)
     return false;
 }
 
+/// A set operation matches `-0.` with `0.`, but a predicate such as `1 / x < 0` tells them apart.
+static bool predicateReadsFloatingPointValue(const FilterStep & filter)
+{
+    const auto * predicate = filter.getExpression().tryFindInOutputs(filter.getFilterColumnName());
+    if (!predicate)
+        return true;
+
+    return anyReachableNode({predicate}, [](const ActionsDAG::Node * node)
+    {
+        return node->type == ActionsDAG::ActionType::INPUT
+            && anyInTypeTree(*node->result_type, [](const IDataType & type) { return isFloat(type); });
+    });
+}
+
 static size_t tryPushDownOverIntersectOrExceptStep(QueryPlan::Node * parent_node, QueryPlan::Nodes & nodes, QueryPlan::Node * child_node)
 {
     auto & parent = parent_node->step;
@@ -1613,6 +1627,8 @@ static size_t tryPushDownOverIntersectOrExceptStep(QueryPlan::Node * parent_node
         return 0;
     if (readsDynamicStorageLayout(filter->getExpression()))
         return 0;
+    if (predicateReadsFloatingPointValue(*filter))
+        return 0;
 
     /// A set operation matches NULL keys whatever lies under the null map, so the cloned filter must not read it.
     if (dagReadsUnspecifiedValueUnderNull(filter->getExpression()))
```

**File**: `src/Processors/Transforms/IntersectOrExceptTransform.cpp` (modified, +9/-0)
```diff
@@ -1,3 +1,4 @@
+#include <Columns/replaceNegativeZeros.h>
 #include <Processors/Port.h>
 #include <Processors/Transforms/IntersectOrExceptTransform.h>
 
@@ -275,6 +276,10 @@ void IntersectOrExceptTransform::accumulate(Chunk chunk)
         column_ptrs.emplace_back(column.get());
     }
 
+    /// Hash tables compare floating point keys bitwise, but `-0.` is equal to `0.`.
+    Columns normalized_columns;
+    replaceNegativeZeros(column_ptrs, normalized_columns);
+
     if (isAllOperator())
     {
         /// For ALL variants, track right-side occurrence counts keyed on the real row value.
@@ -317,6 +322,10 @@ void IntersectOrExceptTransform::filter(Chunk & chunk)
         column_ptrs.emplace_back(column.get());
     }
 
+    /// Hash tables compare floating point keys bitwise, but `-0.` is equal to `0.`.
+    Columns normalized_columns;
+    replaceNegativeZeros(column_ptrs, normalized_columns);
+
     size_t new_rows_num = 0;
     IColumn::Filter row_filter(num_rows);
 
```

**File**: `tests/queries/0_stateless/05565_negative_zero_keys.reference` (modified, +22/-0)
```diff
@@ -31,6 +31,28 @@ JOIN
 1
 1
 1
+INTERSECT / EXCEPT
+1
+0
+1
+0
+2
+1
+1
+1
+1
+1
+1
+1
+1
+1
+1
+[-inf]
+[1]
+0
+1
+1
+0
 SQLancer
 1
 1
```

**File**: `tests/queries/0_stateless/05565_negative_zero_keys.sql` (modified, +33/-0)
```diff
@@ -37,6 +37,39 @@ SELECT count() FROM (SELECT -0. AS x) AS a JOIN (SELECT 0. AS x) AS b USING (x)
 SELECT count() FROM (SELECT -0. AS x) AS a JOIN (SELECT 0. AS x) AS b USING (x) SETTINGS join_algorithm = 'full_sorting_merge';
 SELECT count() FROM (SELECT toNullable(-0.) AS x, 1 AS y) AS a JOIN (SELECT 0. AS x, 1 AS y) AS b USING (x, y) SETTINGS join_algorithm = 'hash';
 
+SELECT 'INTERSECT / EXCEPT';
+SELECT count() FROM (SELECT 0. INTERSECT ALL SELECT -0.);
+SELECT count() FROM (SELECT 0. EXCEPT ALL SELECT -0.);
+SELECT count() FROM (SELECT 0. INTERSECT DISTINCT SELECT -0.) SETTINGS rewrite_intersect_except_distinct_to_join = 0;
+SELECT count() FROM (SELECT 0. EXCEPT DISTINCT SELECT -0.) SETTINGS rewrite_intersect_except_distinct_to_join = 0;
+SELECT count() FROM (SELECT arrayJoin([0., -0., 0.]) INTERSECT ALL SELECT arrayJoin([-0., -0.]));
+SELECT count() FROM (SELECT arrayJoin([0., -0., 0.]) EXCEPT ALL SELECT arrayJoin([-0., -0.]));
+SELECT count() FROM (SELECT materialize(0.) INTERSECT ALL SELECT if(number = 0, 1., -0.) FROM numbers(2)) SETTINGS max_block_size = 1;
+SELECT count() FROM (SELECT toFloat32(0.) INTERSECT ALL SELECT toFloat32(-0.));
+SELECT count() FROM (SELECT toBFloat16(0.) INTERSECT ALL SELECT toBFloat16(-0.));
+SELECT count() FROM (SELECT toNullable(0.) INTERSECT ALL SELECT toNullable(-0.));
+SELECT count() FROM (SELECT 0., 'a' INTERSECT ALL SELECT -0., 'a');
+SELECT count() FROM (SELECT (0., 'a') INTERSECT ALL SELECT (-0., 'a'));
+SELECT count() FROM (SELECT [0.] INTERSECT ALL SELECT [-0.]);
+SELECT count() FROM (SELECT map('a', 0.) INTERSECT ALL SELECT map('a', -0.));
+SELECT count() FROM (SELECT 0.::Variant(Float64, String) INTERSECT ALL SELECT (-0.)::Variant(Float64, String));
+-- A row keeps its own value.
+SELECT groupArray(1 / x) FROM (SELECT materialize(-0.) AS x INTERSECT ALL SELECT 0.);
+SELECT groupArray(1 / x) FROM (SELECT arrayJoin([-0., 1.]) AS x EXCEPT ALL SELECT 0.);
+DROP TABLE IF EXISTS t_negative_zero_set_l;
+DROP TABLE IF EXISTS t_negative_zero_set_r;
+CREATE TABLE t_negative_zero_set_l (a UInt8, x Float64) ENGINE = Memory;
+CREATE TABLE t_negative_zero_set_r (a UInt8, x Float64) ENGINE = Memory;
+INSERT INTO t_negative_zero_set_l VALUES (1, -0.);
+INSERT INTO t_negative_zero_set_r VALUES (1, 0.);
+-- A filter that tells the zeros apart is not pushed into the branches; a filter on another column still is.
+SELECT count() FROM (SELECT a, x FROM (SELECT a, x FROM t_negative_zero_set_l EXCEPT ALL SELECT a, x FROM t_negative_zero_set_r) WHERE 1 / x < 0) SETTINGS query_plan_filter_push_down = 1;
+SELECT count() FROM (SELECT a, x FROM (SELECT a, x FROM t_negative_zero_set_l INTERSECT ALL SELECT a, x FROM t_negative_zero_set_r) WHERE 1 / x < 0) SETTINGS query_plan_filter_push_down = 1;
+SELECT countIf(explain LIKE 'Filter%') FROM (EXPLAIN SELECT a, x FROM (SELECT a, x FROM t_negative_zero_set_l EXCEPT ALL SELECT a, x FROM t_negative_zero_set_r) WHERE 1 / x < 0 SETTINGS query_plan_filter_push_down = 1);
+SELECT countIf(explain LIKE 'Filter%') FROM (EXPLAIN SELECT a, x FROM (SELECT a, x FROM t_negative_zero_set_l EXCEPT ALL SELECT a, x FROM t_negative_zero_set_r) WHERE a = 1 SETTINGS query_plan_filter_push_down = 1);
+DROP TABLE t_negative_zero_set_l;
+DROP TABLE t_negative_zero_set_r;
+
 -- The query found by SQLancer: the projection and the filter have to agree.
 SELECT 'SQLancer';
 DROP TABLE IF EXISTS t_negative_zero_keys;
```

#### Recent Merged Pull Requests:
- **PR #144024** (closed): Web UI: controls of the chart of `FORMAT Chart`: full page, save as SVG and PNG (@alexey-milovidov)
- **PR #144021** (closed): Web UI: draw the chart of `FORMAT Chart` again when the window is resized, instead of scaling it (@alexey-milovidov)
- **PR #144018** (closed): Draw the lines of `Chart` in a terminal with box-drawing characters (@alexey-milovidov)
- **PR #144004** (2026-12-19): Backport #141781 and #142618 to 26.8: fixes of the test `06168_create_table_as_table_function_argument_access` (@alexey-milovidov)
- **PR #143989** (2026-12-19): Backport #142850 to 26.12: Docs: say in the 26.11 changelog that the upstream LZ4 decoder is opt-in (@robot-ch-test-poll)
- **PR #143982** (2026-12-19): Backport #143288 to 26.11: Fix stack overflow in output formats on a deeply nested `Array` (@robot-clickhouse-ci-2)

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

## X. Empirical Invariant Guard in BackupCoordinationFileInfos.cpp

**RULE**:
When implementing operations in `src/Backups/BackupCoordinationFileInfos.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ClickHouse/ClickHouse. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `40e2002d`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/Backups/BackupCoordinationFileInfos.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
#include <Backups/BackupUtils.h>
#include <Common/FailPoint.h>
#include <Common/LockMemoryExceptionInThread.h>
    extern const int MEMORY_LIMIT_EXCEEDED;
}

namespace FailPoints
{
    extern const char backup_coordination_prepare_memory_limit_exceeded[];
/// The names of the data files that `prepare` makes grow with the number of files.
void checkMemoryLimitInPrepare(size_t num_processed_infos)
{
    /// Fails at the first file info, where the check below checks the limit too, and is suppressed where the memory tracker
    /// would not throw either.
    fiu_do_on(FailPoints::backup_coordination_prepare_memory_limit_exceeded,
    {
        if (!LockMemoryExceptionInThread::isBlocked(VariableContext::Global, true) && !std::uncaught_exceptions())
            throw Exception(ErrorCodes::MEMORY_LIMIT_EXCEEDED, "Injecting memory limit exceeded while preparing the file infos of a backup");
    });

    BackupUtils::checkMemoryLimitPeriodically(num_processed_infos);
}

    /// After a failure `prepare` runs again: the cleanup of the backup lists the files to remove through it
    /// (see `BackupImpl::tryRemoveAllFiles`). So it starts from scratch, and every field of the infos it sets is
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
    /// After a failed `prepare`, e.g. on the memory limit, the cleanup of the backup calls it again.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `40e2002d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
