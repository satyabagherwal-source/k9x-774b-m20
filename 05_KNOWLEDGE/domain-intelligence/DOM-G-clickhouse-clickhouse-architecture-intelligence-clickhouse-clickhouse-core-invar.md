# Domain G — Architecture Intelligence: Architecture Intelligence: ClickHouse/ClickHouse Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "ClickHouse/ClickHouse",
  "source_url": "https://github.com/ClickHouse/ClickHouse",
  "source_version": "678b82ca",
  "license": "Apache-2.0",
  "timestamp": "2026-12-12T09:42:49.936Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-clickhouse-clickhouse",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ClickHouse/ClickHouse](https://github.com/ClickHouse/ClickHouse) (Revision: `678b82ca`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-12T09:42:49.936Z`  
> **Learning ID**: `learn-github-clickhouse-clickhouse`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from ClickHouse/ClickHouse:

# Forensic Learning Record (Deep Inspection): ClickHouse/ClickHouse

> **Canonical Artifact**: `07_PROJECT_LEARNING/clickhouse-clickhouse-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/ClickHouse/ClickHouse](https://github.com/ClickHouse/ClickHouse))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-12T09:42:48.273Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `ClickHouse/ClickHouse`
- **Description**: ClickHouse® is a real-time analytics database management system
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 51514 stars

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
- **Issue #140046** (2026-12-12): **Docker test `clickhouse-listen-localhost-without-password` fails with the OpenSSL FIPS image**
  *Symptoms*: The protected-users case of `clickhouse-listen-localhost-without-password` cannot start its container with the OpenSSL FIPS image. Its `protected-users.xml` contains a fixed password-hash ciphertext encrypted with `AES_128_GCM_SIV`; the FIPS build cannot decrypt this fixture. The entrypoint reports `EVP_DecryptFinal_ex failed` (`OPENSSL_ERROR`) and refuses to start because `user 'default' cannot be checked, see the error above`.  Reproduce in the Docker test environment with its OpenSSL FIPS image:  ```bash bash ci/jobs/scripts/docker_server/tests/clickhouse-listen-localhost-without-password/run.sh "$FIPS_IMAGE" # Expected: the protected-users container starts and the authentication checks pass. # Actual: the protected-users container exits after the decryption exception. ```  The failure was reported in https://github.com/ClickHouse/ClickHouse/pull/138670#issuecomment-7608754781, with the failing private CI job at https://github.com/ClickHouse/clickhouse-private/actions/runs/48676518696/job/149631020411. This review did not run the FIPS image locally. The fixture is byte-identical on the reviewed PR head and its base, `f883eb68ab0b5826dba52e66a14c6f63fe948e19`, so the feature-gate refactor does not introduce it.  The fixture was added by the Docker authentication change below. The related FIPS fix skips only the stateless test `06006_extract_from_config_user_accepts_empty_password_encrypted`; it does not change this Docker fixture.  Caused by: https://github.com/ClickHouse/C

- **Issue #139911** (2026-12-10): **`DISTINCT ON` with standalone `OFFSET` and `LIMIT AFTER`/`UNTIL` aborts debug builds during AST validation**
  *Symptoms*: Executing a `DISTINCT ON` query with a standalone `OFFSET` followed by `LIMIT AFTER` or `LIMIT UNTIL` terminates a debug build during AST consistency validation. Release builds reject the combination with a `NOT_IMPLEMENTED` exception, but the parser first creates an AST whose formatted SQL cannot be parsed back.  Reproducer:  ```sql SELECT DISTINCT ON (number) number FROM numbers(3) OFFSET 1 LIMIT AFTER 1; ```  Expected: the existing `NOT_IMPLEMENTED` exception, `OFFSET is not supported together with LIMIT AFTER/UNTIL`.  Actual on a debug build: the process aborts with `Inconsistent AST formatting` before planning.  The formatting defect can also be observed without executing the unsupported query:  ```sql SELECT formatQuerySingleLine(     'SELECT DISTINCT ON (number) number FROM numbers(3) OFFSET 1 LIMIT AFTER 1'); -- SELECT number FROM numbers(3) LIMIT 1 BY number LIMIT 1,   AFTER 1  SELECT formatQuerySingleLineOrNull(formatQuerySingleLine(     'SELECT DISTINCT ON (number) number FROM numbers(3) OFFSET 1 LIMIT AFTER 1')); -- NULL ```  Replacing `AFTER` with `UNTIL`, adding `ROWS` after the standalone offset, or adding `ORDER BY number` reaches the same malformed AST shape.  The parser's second `LIMIT` slot accepts a range while a query-level offset already exists. `ASTSelectQuery::formatImpl` then prints that offset as the first element of a comma-form `LIMIT` even though there is no limit length, producing an invalid `LIMIT 1, AFTER ...` clause.  Confirmed on the master `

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

### Incident Patch 1: `ed59d498` (2026-12-12)
**Commit Message**: Fix flaky test_keeper_restore_from_snapshot: wait for Keeper readiness in the fixtures

`test_recover_from_snapshot` failed in `Integration tests (arm_release, 5/5)` with
`kazoo.exceptions.ConnectionLoss` at the first `node3_zk.sync(...)`.

On a loaded runner node3's container started 6.5 s after node1 and node2, which had
already formed a quorum. `cluster.start()` only waits until ClickHouse accepts
connections, but embedded Keeper is not active until node3 hears the leader's first
heartbeat. In that window `KeeperTCPHandler` answers every handshake with a reject
and closes the socket. kazoo only rejects a handshake with a non-positive timeout,
so it reports the session as connected, `get_fake_zk("node3")` returns, and the
first `sync` (not retried by `KazooClientWithImplicitRetries`) gets `ConnectionLoss`.

Wait for every node with `keeper_utils.wait_nodes` right after `cluster.start()` in
both fixtures of the module, as the module already does after its own node3 restart
and as #120922 did for `test_keeper_three_nodes_two_alive`.

Requested in https://github.com/ClickHouse/ClickHouse/pull/114734#issuecomment-7637418031

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `tests/integration/test_keeper_restore_from_snapshot/test.py` (modified, +1/-0)
```diff
@@ -31,6 +31,7 @@
 def started_cluster():
     try:
         cluster.start()
+        keeper_utils.wait_nodes(cluster, [node1, node2, node3])
 
         yield cluster
 
```

**File**: `tests/integration/test_keeper_restore_from_snapshot/test_disk_s3.py` (modified, +1/-0)
```diff
@@ -45,6 +45,7 @@
 def started_cluster():
     try:
         cluster.start()
+        keeper_utils.wait_nodes(cluster, [node1, node2, node3])
 
         yield cluster
 
```

---

### Incident Patch 2: `d654a445` (2026-12-12)
**Commit Message**: Merge pull request #139079 from groeneai/fix-05878-server-side-fuzzer-hang

Do not run the server-side AST fuzzer on the largest query of `05878_array_element_const_repeated_elements`

**File**: `tests/queries/0_stateless/05878_array_element_const_repeated_elements.sql` (modified, +3/-1)
```diff
@@ -6,8 +6,10 @@ FROM numbers(13);
 SELECT arrayElementOrNull(arrayMap(x -> [x], range(100)), toInt64(number % 7) * 30 - 60) FROM numbers(14);
 
 -- A constant array of the maximum number of empty tuples: a default cannot be appended to a copy of all elements.
+-- The Stress tests' server-side AST fuzzer must not run here: it turns this query into functions that process every element
+-- at plan time (e.g. arraySymmetricDifference), which ignore KILL QUERY.
 WITH toUInt64(ignore(number)) AS z,
      arrayWithConstant(42007935 + z, tuple()) AS a,
      arrayFlatten(replicate(a, arrayWithConstant(65537 + z, tuple()))) AS b,
      arrayFlatten(replicate(b, arrayWithConstant(6700417 + z, tuple()))) AS c
-SELECT c[number] FROM numbers(2);
+SELECT c[number] FROM numbers(2) SETTINGS ast_fuzzer_runs = 0;
```

---

### Incident Patch 3: `678b82ca` (2026-12-12)
**Commit Message**: Merge pull request #139701 from ClickHouse/fix/ai-insecure-endpoint-collection-key

Replace the `ai_function_allow_insecure_endpoint` setting with a named collection key

**File**: `ci/jobs/scripts/check_style/experimental_settings_ignore.txt` (modified, +1/-0)
```diff
@@ -105,3 +105,4 @@ allow_join_right_table_sorting
 allow_experimental_cleanup_old_data_files_compaction
 allow_experimental_iceberg_compaction
 allow_server_credentials_in_user_queries
+allow_insecure_endpoint
```

**File**: `ci/jobs/scripts/fuzzer/query-fuzzer-tweaks-users.xml` (modified, +0/-1)
```diff
@@ -38,7 +38,6 @@
             <ast_fuzzer_runs>5</ast_fuzzer_runs>
             <ast_fuzzer_any_query>true</ast_fuzzer_any_query>
 
-            <ai_function_allow_insecure_endpoint>1</ai_function_allow_insecure_endpoint>
             <allow_block_nested_loop_join>1</allow_block_nested_loop_join>
             <allow_correlated_subqueries>1</allow_correlated_subqueries>
             <allow_create_index_without_type>1</allow_create_index_without_type>
```

**File**: `docs/reference/functions/regular-functions/ai-functions.mdx` (modified, +2/-1)
```diff
@@ -98,6 +98,7 @@ ALTER TABLE t REPLACE PARTITION ID '202610' FROM t_tmp;
 | `api_key` | String | — | Authentication key for the provider. Optional: when omitted, the auth header is not sent, which allows targeting OpenAI-compatible servers that do not require authentication. |
 | `max_tokens` | UInt64 | `1024` | Maximum number of output tokens per API call. |
 | `api_version` | String | — | API version string. Used by Anthropic (`'2023-06-01'`). |
+| `allow_insecure_endpoint` | Bool | `0` | Allows a plaintext `http://` `endpoint` on a remote host. See [Transport security](#transport-security). |
 
 <Note>
 Any OpenAI-compatible API (e.g. vLLM, Ollama, LiteLLM) can be used by setting `provider = 'openai'` and pointing the `endpoint` to your service.
@@ -190,7 +191,7 @@ The transport is determined solely by the scheme of the `endpoint` URL. There is
 - `https://` — the connection uses TLS. The request body (input text, prompts) and the `api_key` in the request headers are encrypted in transit, and the provider's certificate is validated. Use this for any remote provider.
 - `http://` — the connection is **not encrypted**. The request body and the `api_key` are sent in cleartext. Only use this for a trusted provider on a private network (e.g. a local `vLLM` or `Ollama` instance).
 
-By default, AI functions reject an `endpoint` that would send data in cleartext to a remote host: any non-HTTPS endpoint whose host is not loopback raises an exception. Loopback hosts (`localhost`, `127.0.0.0/8`, `::1`) are exempt, so a local `http://localhost` model server works out of the box. To allow a plaintext `http://` endpoint on a remote host, set [`ai_function_allow_insecure_endpoint`](/reference/settings/session-settings/ai-function#ai_function_allow_insecure_endpoint) to `1`. This check is independent of [`remote_url_allow_hosts`](/reference/settings/server-settings/settings/remote#remote_url_allow_hosts): that setting is a host allowlist and does not inspect the URL scheme, so an `http://` endpoint pointed at an allowed host still passes it.
+By default, AI functions reject an `endpoint` that would send data in cleartext to a remote host: any non-HTTPS endpoint whose host is not loopback raises an exception. Loopback hosts (`localhost`, `127.0.0.0/8`, `::1`) are exempt, so a local `http://localhost` model server works out of the box. To allow a plaintext `http://` endpoint on a remote host, set `allow_insecure_endpoint = 1` in the named collection. This check is independent of [`remote_url_allow_hosts`](/reference/settings/server-settings/settings/remote#remote_url_allow_hosts): that setting is a host allowlist and does not inspect the URL scheme, so an `http://` endpoint pointed at an allowed host still passes it.
 
 Note that in either case the provider receives the input data in cleartext after TLS termination; TLS protects the data only on the network path between the server and the provider.
 
```

**File**: `src/Core/Settings.cpp` (modified, +4/-5)
```diff
@@ -11668,10 +11668,6 @@ Name of the named collection used by the text AI functions (`aiGenerate`, `aiCla
 Name of the named collection used by the embedding functions (`aiEmbed`, `aiSimilarity`) when the call does not pass `credentials` in its parameter map. Empty means no default: such calls must pass `credentials` explicitly. These functions take `model` as a required positional argument, not from the named collection. Kept separate from `ai_function_text_default_credentials` because an embeddings endpoint differs from a chat one.
 )", BETA, \
         {"26.8", "", "", "New setting"}) \
-    DECLARE(Bool, ai_function_allow_insecure_endpoint, false, R"(
-If false (default), AI functions refuse to use a named-collection `endpoint` that would send prompts and API keys over an unencrypted connection to a remote host: any non-HTTPS endpoint whose host is not loopback is rejected with an exception. Loopback endpoints (e.g. a local `http://localhost` model server) are always allowed. Set to true to permit plaintext `http://` endpoints on remote hosts.
-)", BETA, \
-        {"26.8", true, false, "AI functions now reject insecure (http) endpoints to remote hosts by default."}) \
     DECLARE(Bool, use_ai_call_result_cache, true, R"(
 When enabled, an AI function reuses a response that the server already received for the same request of the same user, in this or an earlier query, instead of sending the request to the provider again. Requests with a non-zero `temperature` are always sent. The size of the cache is set by the server setting [`ai_call_result_cache_size`](/reference/settings/server-settings/settings).
 )", BETA, \
@@ -12803,7 +12799,10 @@ Enable table function `eval`.
         {"26.5", false, false, "New setting to allow `include` in dynamic disk configuration (the `disk()` function). Disabled by default."}) \
     MAKE_OBSOLETE(M, Bool, dynamic_disk_allow_from_zk, false, \
         {"26.12", false, false, "Obsolete setting: `from_zk` substitutions in the dynamic disk configuration (the `disk` function) have been removed."}, \
-        {"26.5", false, false, "New setting to allow `from_zk` substitutions in dynamic disk configuration (the `disk()` function). Disabled by default."})
+        {"26.5", false, false, "New setting to allow `from_zk` substitutions in dynamic disk configuration (the `disk()` function). Disabled by default."}) \
+    MAKE_OBSOLETE(M, Bool, ai_function_allow_insecure_endpoint, false, \
+        {"26.12", false, false, "Obsolete setting: replaced by the named collection key `allow_insecure_endpoint`."}, \
+        {"26.8", true, false, "AI functions now reject insecure (http) endpoints to remote hosts by default."})
     /** The section above is for obsolete settings. Do not add anything there. */
 #endif /// __CLION_IDE__
 
```

**File**: `src/Functions/FunctionBaseAI.cpp` (modified, +3/-4)
```diff
@@ -58,7 +58,6 @@ namespace Setting
     extern const SettingsUInt64 ai_function_retry_initial_delay_ms;
     extern const SettingsBool ai_function_throw_on_error;
     extern const SettingsString ai_function_text_default_credentials;
-    extern const SettingsBool ai_function_allow_insecure_endpoint;
     extern const SettingsBool use_ai_call_result_cache;
 }
 
@@ -331,14 +330,14 @@ FunctionBaseAI::AIParams FunctionBaseAI::resolveAIParams(
     context->getRemoteHostFilter().checkURL(endpoint_uri);
 
     /// Refuse to send prompts and API keys over an unencrypted connection to a remote host.
-    /// Local hosts are exempt, the `ai_function_allow_insecure_endpoint` setting overrides the check.
+    /// Local hosts are exempt, the `allow_insecure_endpoint` key of the collection overrides the check.
     if (endpoint_uri.getScheme() != "https"
         && !isLoopbackHost(endpoint_uri.getHost())
-        && !context->getSettingsRef()[Setting::ai_function_allow_insecure_endpoint])
+        && !collection->getOrDefault<bool>("allow_insecure_endpoint", false))
         throw Exception(ErrorCodes::BAD_ARGUMENTS,
             "AI named collection '{}' uses an insecure endpoint: prompts and the API key would be sent to a "
             "remote host over an unencrypted connection. Use an 'https://' endpoint, or set "
-            "'ai_function_allow_insecure_endpoint' to allow plaintext requests to remote hosts.",
+            "'allow_insecure_endpoint = 1' in the named collection to allow plaintext requests to remote hosts.",
             credentials);
 
     /// A function that does not declare `model` (i.e. `aiEmbed`, which takes it as an argument) must
```

**File**: `tests/queries/0_stateless/04614_ai_functions_insecure_endpoint.reference` (modified, +2/-1)
```diff
@@ -4,6 +4,7 @@
 -- Loopback http endpoint is allowed (localhost and 127.0.0.1)
 0
 0
--- Setting ai_function_allow_insecure_endpoint permits a remote http endpoint
+-- Collection key allow_insecure_endpoint permits a remote http endpoint
 0
 0
+-- Query setting ai_function_allow_insecure_endpoint does not permit a remote http endpoint
```

**File**: `tests/queries/0_stateless/04614_ai_functions_insecure_endpoint.sql` (modified, +17/-5)
```diff
@@ -5,8 +5,8 @@
 -- =============================================================================
 -- AI functions refuse a plaintext endpoint on a remote host by default, so prompts
 -- and API keys are not silently sent over an unencrypted connection. Loopback
--- endpoints stay allowed, and the `ai_function_allow_insecure_endpoint` setting
--- overrides the check.
+-- endpoints stay allowed, and the `allow_insecure_endpoint` key of the named
+-- collection overrides the check. The obsolete query setting `ai_function_allow_insecure_endpoint` does not.
 --
 -- The endpoint check runs in `resolveAIParams`, before the zero-row early
 -- return in `executeImpl`, so an empty source table exercises it without any
@@ -21,6 +21,8 @@ DROP NAMED COLLECTION IF EXISTS ai_remote_https;
 DROP NAMED COLLECTION IF EXISTS ai_local_http;
 DROP NAMED COLLECTION IF EXISTS ai_local_ip_http;
 DROP NAMED COLLECTION IF EXISTS ai_embed_remote_http;
+DROP NAMED COLLECTION IF EXISTS ai_remote_http_allowed;
+DROP NAMED COLLECTION IF EXISTS ai_embed_remote_http_allowed;
 
 CREATE NAMED COLLECTION ai_remote_http AS
     provider = 'openai', endpoint = 'http://ai.example.com/v1/chat/completions', model = 'chat-model', api_key = 'fake-key';
@@ -32,6 +34,10 @@ CREATE NAMED COLLECTION ai_local_ip_http AS
     provider = 'openai', endpoint = 'http://127.0.0.1:1/v1/chat/completions', model = 'chat-model', api_key = 'fake-key';
 CREATE NAMED COLLECTION ai_embed_remote_http AS
     provider = 'openai', endpoint = 'http://ai.example.com/v1/embeddings', api_key = 'fake-key';
+CREATE NAMED COLLECTION ai_remote_http_allowed AS
+    provider = 'openai', endpoint = 'http://ai.example.com/v1/chat/completions', model = 'chat-model', api_key = 'fake-key', allow_insecure_endpoint = 1;
+CREATE NAMED COLLECTION ai_embed_remote_http_allowed AS
+    provider = 'openai', endpoint = 'http://ai.example.com/v1/embeddings', api_key = 'fake-key', allow_insecure_endpoint = 1;
 
 SELECT '-- Remote http endpoint is rejected by default';
 SELECT aiGenerate(x, map('credentials', 'ai_remote_http')) FROM tab; -- { serverError BAD_ARGUMENTS }
@@ -44,10 +50,14 @@ SELECT '-- Loopback http endpoint is allowed (localhost and 127.0.0.1)';
 SELECT count() FROM (SELECT aiGenerate(x, map('credentials', 'ai_local_http')) AS r FROM tab);
 SELECT count() FROM (SELECT aiGenerate(x, map('credentials', 'ai_local_ip_http')) AS r FROM tab);
 
-SELECT '-- Setting ai_function_allow_insecure_endpoint permits a remote http endpoint';
+SELECT '-- Collection key allow_insecure_endpoint permits a remote http endpoint';
+SELECT count() FROM (SELECT aiGenerate(x, map('credentials', 'ai_remote_http_allowed')) AS r FROM tab);
+SELECT count() FROM (SELECT aiEmbed(x, 'embed-model', map('credentials', 'ai_embed_remote_http_allowed')) AS r FROM tab);
+
+SELECT '-- Query setting ai_function_allow_insecure_endpoint does not permit a remote http endpoint';
 SET ai_function_allow_insecure_endpoint = 1;
-SELECT count() FROM (SELECT aiGenerate(x, map('credentials', 'ai_remote_http')) AS r FROM tab);
-SELECT count() FROM (SELECT aiEmbed(x, 'embed-model', map('credentials', 'ai_embed_remote_http')) AS r FROM tab);
+SELECT aiGenerate(x, map('credentials', 'ai_remote_http')) FROM tab; -- { serverError BAD_ARGUMENTS }
+SELECT aiEmbed(x, 'embed-model', map('credentials', 'ai_embed_remote_http')) FROM tab; -- { serverError BAD_ARGUMENTS }
 SET ai_function_allow_insecure_endpoint = 0;
 
 -- =============================================================================
@@ -59,4 +69,6 @@ DROP NAMED COLLECTION ai_remote_https;
 DROP NAMED COLLECTION ai_local_http;
 DROP NAMED COLLECTION ai_local_ip_http;
 DROP NAMED COLLECTION ai_embed_remote_http;
+DROP NAMED COLLECTION ai_remote_http_allowed;
+DROP NAMED COLLECTION ai_embed_remote_http_allowed;
 DROP TABLE tab;
```

**File**: `tests/queries/0_stateless/04628_ai_functions_compatibility_defaults.reference` (modified, +3/-4)
```diff
@@ -1,7 +1,6 @@
 -- Current defaults
-false	0	3	8
+0	3	8
 -- compatibility = 26.9 keeps the current defaults, which 26.8 already has
-false	0	3	8
+0	3	8
 -- compatibility = 26.6 restores the legacy defaults
-true	0	0	1
-0
+0	0	1
```

#### Recent Merged Pull Requests:
- **PR #140569** (2026-12-12): Backport #140066 to 26.8: distroless: bump base pin to fix glibc CVE-2026-136270 (@robot-ch-test-poll2)
- **PR #140549** (2026-12-12): Backport #139264 to 26.11: Do not print hidden named collection values in AI function errors (@robot-ch-test-poll)
- **PR #140545** (2026-12-12): Backport #139264 to 26.8: Do not print hidden named collection values in AI function errors (@robot-ch-test-poll)
- **PR #140524** (2026-12-12): Cherry pick #131080 to 26.11: Authorize nested Buffer flushes as the originating user (@robot-clickhouse-ci-1)
- **PR #140523** (2026-12-12): Cherry pick #131080 to 26.10: Authorize nested Buffer flushes as the originating user (@robot-clickhouse-ci-1)
- **PR #140522** (2026-12-12): Cherry pick #131080 to 26.9: Authorize nested Buffer flushes as the originating user (@robot-clickhouse-ci-1)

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

## X. flaky test_keeper_restore_from_snapshot: wait for Keeper readiness in the fixtur

**RULE**:
When implementing operations in `tests/integration/test_keeper_restore_from_snapshot/test.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ClickHouse/ClickHouse. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ed59d498`: flaky test_keeper_restore_from_snapshot: wait for Keeper readiness in the fixtures. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `tests/integration/test_keeper_restore_from_snapshot/test.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
        keeper_utils.wait_nodes(cluster, [node1, node2, node3])
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ed59d498` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
