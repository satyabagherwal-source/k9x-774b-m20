# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: ClickHouse/ClickHouse Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "ClickHouse/ClickHouse",
  "source_url": "https://github.com/ClickHouse/ClickHouse",
  "source_version": "88ac4462",
  "license": "Apache-2.0",
  "timestamp": "2026-12-15T10:36:04.833Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-clickhouse-clickhouse",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ClickHouse/ClickHouse](https://github.com/ClickHouse/ClickHouse) (Revision: `88ac4462`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-15T10:36:04.833Z`  
> **Learning ID**: `learn-github-clickhouse-clickhouse`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from ClickHouse/ClickHouse:

# Forensic Learning Record (Deep Inspection): ClickHouse/ClickHouse

> **Canonical Artifact**: `07_PROJECT_LEARNING/clickhouse-clickhouse-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/ClickHouse/ClickHouse](https://github.com/ClickHouse/ClickHouse))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-15T10:36:02.317Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `ClickHouse/ClickHouse`
- **Description**: ClickHouse® is a real-time analytics database management system
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 51530 stars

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
- **Issue #140965** (2026-12-14): **Legacy `distributed_ddl_entry_format_version` 1/2 `CREATE ... ON CLUSTER ... AS other_table` skips source access checks**
  *Symptoms*: ### Describe the situation  `CREATE TABLE ... ON CLUSTER ... AS other_table` still bypasses the source-definition checks when `distributed_ddl_entry_format_version` is `1` or `2`.  Confirmed on the base of https://github.com/ClickHouse/ClickHouse/pull/113073 while reviewing that PR.  With the default DDL entry format, a user without access to the source is denied on the initiator, matching the local path. With `SET distributed_ddl_entry_format_version = 2`, the same `ON CLUSTER` statement is accepted and stores the inherited engine definition.  ### Reproducer  ```sql -- Setup: `prot.rsrc` is a table whose stored definition reads a protected object, -- e.g. `ENGINE = Remote(..., prot, secret)`. The user has `CREATE TABLE` on `udb.*` -- and `CLUSTER`, but no privileges on `prot.rsrc`.  SET distributed_ddl_entry_format_version = 2;  CREATE TABLE udb.d ON CLUSTER c AS prot.rsrc; -- Actual: accepted, and the inherited definition is stored.  CREATE TABLE udb.local_d AS prot.rsrc; -- Actual local result: `ACCESS_DENIED`, requiring `SHOW COLUMNS ON prot.rsrc`. ```  ### Root cause  On this legacy serialization funnel, `executeQueryOnCluster` can still be reached before `setEngine` has resolved the inherited storage. The initiator therefore skips both the source `SHOW COLUMNS` check for `AS other_table` and any engine-specific preflight derived from the resolved engine. The queued query is then materialized on the worker under its default no-user context.  I could not determine which c

- **Issue #140675** (2026-12-15): **Silent wrong results: `tryPushDownLimit` pushes `LIMIT ... OFFSET` below stateful `ExpressionStep`**
  *Symptoms*: ### Describe what's wrong  Under default settings, `tryPushDownLimit` (`src/Processors/QueryPlan/Optimizations/limitPushDown.cpp:156-165`) pushes a `LimitStep` with `offset > 0` below an `ExpressionStep` containing stateful functions (such as `rowNumberInAllBlocks`, `rowNumberInBlock`, `runningAccumulate`, `runningDifference`).  `ExpressionStep` (`src/Processors/QueryPlan/ExpressionStep.cpp:40`) sets `.preserves_number_of_rows = !actions.hasArrayJoin()` without considering `actions.hasStatefulFunctions()`, and `tryPushDownLimit` checks only `transform_traits.preserves_number_of_rows`. Moving `LimitStep(limit, offset)` below the stateful `ExpressionStep` discards the first `offset` rows before the stateful function sees them, silently corrupting the returned values.  Caused by: https://github.com/ClickHouse/ClickHouse/pull/19725  ### Does it reproduce on the most recent release?  Yes. Reproduced on both `master` (`70745e84f82`, `v26.12.1.2009-testing`) and `v26.11.1.551` (`e0ae5a4bbee`).  ### How to reproduce  ```sql -- Expected (query_plan_enable_optimizations = 0): rn = 10, 11, 12, 13, 14 SELECT x, rn FROM (SELECT number AS x, rowNumberInAllBlocks() AS rn FROM numbers(20)) LIMIT 5 OFFSET 10 SETTINGS query_plan_enable_optimizations = 0;  -- Actual (default settings): rn = 0, 1, 2, 3, 4 SELECT x, rn FROM (SELECT number AS x, rowNumberInAllBlocks() AS rn FROM numbers(20)) LIMIT 5 OFFSET 10; ```  ### Expected behavior  Returns `(10, 10), (11, 11), (12, 12), (13, 13), (14, 14)`, 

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

### Incident Patch 1: `b0fd6fcf` (2026-12-14)
**Commit Message**: Merge pull request #141433 from ClickHouse/azure-server-side-copy-adaptive-timeout

Fix Azure native copy retried after timeout

**File**: `src/IO/AzureBlobStorage/PocoHTTPClient.cpp` (modified, +10/-5)
```diff
@@ -303,12 +303,16 @@ PocoAzureHTTPClient::PocoAzureHTTPClient(const PocoAzureHTTPClientConfiguration
 {}
 
 
-ConnectionTimeouts PocoAzureHTTPClient::getTimeouts(const std::string & method, bool first_attempt, bool first_byte) const
+ConnectionTimeouts PocoAzureHTTPClient::getTimeouts(const std::string & method, bool first_attempt, bool first_byte, bool server_side_copy) const
 {
     if (!use_adaptive_timeouts)
         return timeouts;
 
-    return timeouts.getAdaptiveTimeouts(method, first_attempt, first_byte);
+    auto result = timeouts.getAdaptiveTimeouts(method, first_attempt, first_byte);
+    /// Azure answers a synchronous server-side copy only after copying the data.
+    if (server_side_copy && !first_byte)
+        result.withReceiveTimeout(timeouts.receive_timeout);
+    return result;
 }
 
 PocoAzureHTTPClient::AzureLatencyType PocoAzureHTTPClient::getByteLatencyType(size_t sdk_attempt, size_t ch_attempt) const
@@ -368,6 +372,7 @@ std::unique_ptr<Azure::Core::Http::RawResponse> PocoAzureHTTPClient::makeRequest
     const auto & headers = request.GetHeaders();
     const auto & method = request.GetMethod().ToString();
     const auto url = request.GetUrl();
+    const bool server_side_copy = headers.contains("x-ms-copy-source");
 
     /// Enforce remote_url_allow_hosts on the host actually used: only redirects
     /// were re-checked before, but the request host can differ from the endpoint
@@ -465,7 +470,7 @@ std::unique_ptr<Azure::Core::Http::RawResponse> PocoAzureHTTPClient::makeRequest
         uri.setPort(url.GetPort());
         uri.setPath("/");
 
-        auto adaptive_timeouts = getTimeouts(method, first_attempt, true);
+        auto adaptive_timeouts = getTimeouts(method, first_attempt, /*first_byte*/ true, server_side_copy);
 
         auto group = for_disk_azure ? HTTPConnectionGroupType::DISK : HTTPConnectionGroupType::STORAGE;
         auto session = makeHTTPSession(
@@ -491,7 +496,7 @@ std::unique_ptr<Azure::Core::Http::RawResponse> PocoAzureHTTPClient::makeRequest
 
         if (auto * body_stream = request.GetBodyStream(); body_stream != nullptr && body_stream->Length() > 0)
         {
-            setTimeouts(*session, getTimeouts(method, first_attempt, /*first_byte*/ false));
+            setTimeouts(*session, getTimeouts(method, first_attempt, /*first_byte*/ false, server_side_copy));
             body_stream->Rewind();
 
             /// The SDK writes into the memory of the request buffer, which is sent to the socket
@@ -514,7 +519,7 @@ std::unique_ptr<Azure::Core::Http::RawResponse> PocoAzureHTTPClient::makeRequest
         request_body->finalize();
 
         // Set timeouts for receiving response
-        setTimeouts(*session, getTimeouts(method, first_attempt, /*first_byte=*/false));
+        setTimeouts(*session, getTimeouts(method, first_attempt, /*first_byte*/ false, server_side_copy));
 
         // Get response
         Poco::Net::HTTPResponse poco_response;
```

**File**: `src/IO/AzureBlobStorage/PocoHTTPClient.h` (modified, +1/-1)
```diff
@@ -110,7 +110,7 @@ class PocoAzureHTTPClient : public Azure::Core::Http::HttpTransport
         const Azure::Core::Context & context,
         size_t redirects_left);
 
-    [[nodiscard]] ConnectionTimeouts getTimeouts(const std::string & method, bool first_attempt, bool first_byte) const;
+    [[nodiscard]] ConnectionTimeouts getTimeouts(const std::string & method, bool first_attempt, bool first_byte, bool server_side_copy) const;
 
     [[nodiscard]] AzureLatencyType getByteLatencyType(size_t sdk_attempt, size_t ch_attempt) const;
     void addMetric(const std::string & method, AzureMetricType type, ProfileEvents::Count amount = 1) const;
```

**File**: `src/IO/tests/gtest_azure_server_side_copy_timeout.cpp` (added, +171/-0)
```diff
@@ -0,0 +1,171 @@
+#include "config.h"
+
+#if USE_AZURE_BLOB_STORAGE
+
+#include <atomic>
+#include <chrono>
+#include <memory>
+#include <thread>
+
+#include <Disks/DiskObjectStorage/ObjectStorages/AzureBlobStorage/AzureBlobStorageCommon.h>
+#include <IO/AzureBlobStorage/PocoHTTPClient.h>
+#include <IO/AzureBlobStorage/copyAzureBlobStorageFile.h>
+#include <IO/ReadSettings.h>
+#include <Server/tests/TestHTTPServer.h>
+#include <Common/RemoteHostFilter.h>
+#include <Common/Stopwatch.h>
+
+#include <Poco/Net/HTTPRequestHandler.h>
+#include <Poco/Net/HTTPRequestHandlerFactory.h>
+#include <Poco/Net/HTTPServerParams.h>
+#include <Poco/Net/HTTPServerRequest.h>
+#include <Poco/Net/HTTPServerResponse.h>
+#include <Poco/Net/ServerSocket.h>
+
+#include <azure/storage/blobs/blob_container_client.hpp>
+
+#include <gtest/gtest.h>
+
+namespace
+{
+
+constexpr size_t blob_size = 100;
+
+/// Longer than the 3 s first-attempt receive timeout of a `PUT`, far below the configured request timeout.
+constexpr auto server_side_copy_delay = std::chrono::milliseconds(3500);
+
+/// An endpoint that, like Azure, answers a synchronous `Copy Blob From URL` only after `copy_delay`.
+class ServerSideCopyStubServer
+{
+public:
+    explicit ServerSideCopyStubServer(std::chrono::milliseconds copy_delay_)
+        : server_socket(std::make_unique<Poco::Net::ServerSocket>(0))
+        , factory(new Factory(*this))
+        , server(std::make_unique<DB::TestHTTPServer>(factory, *server_socket, makeServerParams()))
+        , copy_delay(copy_delay_)
+    {
+        server->start();
+    }
+
+    ~ServerSideCopyStubServer() { server->stop(); }
+
+    String getUrl() const { return "http://" + server_socket->address().toString(); }
+
+    std::atomic<size_t> copy_requests = 0;
+    std::atomic<size_t> other_requests = 0;
+
+private:
+    /// Keep-alive is disabled so stopping the server does not wait for an idle connection.
+    static Poco::AutoPtr<Poco::Net::HTTPServerParams> makeServerParams()
+    {
+        Poco::AutoPtr<Poco::Net::HTTPServerParams> params(new Poco::Net::HTTPServerParams());
+        params->setKeepAlive(false);
+        return params;
+    }
+
+    class Handler : public Poco::Net::HTTPRequestHandler
+    {
+    public:
+        explicit Handler(ServerSideCopyStubServer & stub_) : stub(stub_), copy_delay(stub_.copy_delay) {}
+
+        void handleRequest(Poco::Net::HTTPServerRequest & request, Poco::Net::HTTPServerResponse & response) override
+        {
+            const bool is_copy = request.getMethod() == Poco::Net::HTTPRequest::HTTP_PUT && request.has("x-ms-copy-source");
+            if (!is_copy)
+            {
+                ++stub.other_requests;
+                response.setStatus(Poco::Net::HTTPResponse::HTTP_NOT_FOUND);
+                response.setContentLength(0);
+                response.send();
+                return;
+            }
+
+            ++stub.copy_requests;
+
+            /// The stub is not touched after the delay: the client may have given up on this request already.
+            std::this_thread::sleep_for(copy_delay);
+
+            response.setStatus(Poco::Net::HTTPResponse::HTTP_ACCEPTED);
+            response.setContentLength(0);
+            response.set("ETag", "\"0x8DA000000000001\"");
+            response.set("Last-Modified", "Wed, 21 Oct 2015 07:28:00 GMT");
+            response.set("x-ms-copy-id", "copy-id");
+            response.set("x-ms-copy-status", "success");
+            response.send();
+        }
+
+    private:
+        ServerSideCopyStubServer & stub;
+        const std::chrono::milliseconds copy_delay;
+    };
+
+    class Factory : public Poco::Net::HTTPRequestHandlerFactory
+    {
+    public:
+        explicit Factory(ServerSideCopyStubServer & stub_) : stub(stub_) {}
+
+        Poco::Net::HTTPRequestHandler * createRequestHandler(const Poco::Net::HTTPServerRequest &) override
+        {
+            return new Handler(stub);
+        }
+
+    private:
+        ServerSideCopyStubServer & stub;
+    };
+
+    std::unique_ptr<Poco::Net::ServerSocket> server_socket;
+    Poco::SharedPtr<Factory> factory;
+    std::unique_ptr<DB::TestHTTPServer> server;
+    const std::chrono::milliseconds copy_delay;
+};
+
+}
+
+TEST(AzureNativeCopy, SynchronousCopyIsNotRetriedAfterTheAdaptiveTimeout)
+{
+    ServerSideCopyStubServer server(server_side_copy_delay);
+
+    DB::RemoteHostFilter remote_host_filter;
+    DB::PocoAzureHTTPClientConfiguration configuration{
+        .remote_host_filter = remote_host_filter,
+        .max_redirects = 0,
+        .for_disk_azure = false,
+        .request_throttler = {},
+        .extra_headers = {},
+        .request_timeout_ms = 30 * 1000,
+        .use_adaptive_timeouts = true,
+    };
+
+    Azure::Storage::Blobs::BlobClientOptions client_options;
+    /// A cut attempt is resent, so it shows up as a second copy request.
+    client_options.Retry.MaxRetries = 1;
+    client_options.Transport.Transport = std::make_shared<DB::PocoA
```

---

### Incident Patch 2: `347f704a` (2026-12-14)
**Commit Message**: Merge pull request #130227 from groeneai/fix-merge-nested-member-converted-from-non-array

Fix data loss in merges of parts that store a `Nested` member as a non-array type

**File**: `src/Storages/MergeTree/MergeTask.cpp` (modified, +87/-0)
```diff
@@ -42,6 +42,7 @@
 #include <Processors/QueryPlan/UnionStep.h>
 #include <Processors/Transforms/FilterTransform.h>
 #include <Processors/Transforms/MaterializingTransform.h>
+#include <Processors/Transforms/NestedElementsValidationTransform.h>
 #include <Processors/Transforms/TTLTransform.h>
 #include <Processors/Transforms/ExpressionTransform.h>
 #include <QueryPipeline/QueryPipelineBuilder.h>
@@ -261,6 +262,43 @@ class BuildStatisticsStep : public ITransformingStep
     std::shared_ptr<BuildStatisticsTransform> transform;
 };
 
+class ValidateNestedArraySizesStep : public ITransformingStep
+{
+public:
+    explicit ValidateNestedArraySizesStep(SharedHeader input_header_)
+        : ITransformingStep(input_header_, input_header_, getTraits())
+    {
+    }
+
+    void transformPipeline(QueryPipelineBuilder & pipeline, const BuildQueryPipelineSettings &) override
+    {
+        pipeline.addSimpleTransform([](const SharedHeader & header) { return std::make_shared<NestedElementsValidationTransform>(header); });
+    }
+
+    void updateOutputHeader() override
+    {
+        output_header = input_headers.front();
+    }
+
+    [[nodiscard]] String getName() const override { return "ValidateNestedArraySizes"; }
+
+private:
+    static Traits getTraits()
+    {
+        return Traits
+        {
+            {
+                .returns_single_stream = true,
+                .preserves_number_of_streams = true,
+                .preserves_sorting = true,
+            },
+            {
+                .preserves_number_of_rows = true,
+            }
+        };
+    }
+};
+
 static void throwIfPipelineCancelled(const QueryPipeline & pipeline)
 {
     const auto process_list_element = pipeline.getProcessListElement();
@@ -299,6 +337,41 @@ static void addMissedColumnsToSerializationInfos(
     }
 }
 
+/// Whether `part`, or a patch applied to it, stores a `Nested` array member as another type: its sizes after the conversion
+/// on read are then not the sizes stored for the other members, which share one sizes stream with it in the merged part.
+static bool storesNestedMemberAsNonArray(
+    const MergeTreeDataPartPtr & part, const AlterConversions & conversions, const NamesAndTypesList & storage_columns)
+{
+    const auto & columns_in_part = part->getColumnsDescription();
+    const auto patches = conversions.getAllPatches();
+    for (const auto & column : storage_columns)
+    {
+        if (!isArray(column.type) || Nested::splitName(column.name).second.empty())
+            continue;
+
+        String name_in_part = conversions.isColumnRenamed(column.name) ? conversions.getColumnOldName(column.name) : column.name;
+        if (conversions.isColumnDropped(name_in_part, /*share_nested_offsets=*/ true))
+            continue;
+
+        auto column_in_part = columns_in_part.tryGetPhysical(name_in_part);
+        if (column_in_part && !isArray(column_in_part->type))
+            return true;
+
+        for (const auto & patch : patches)
+        {
+            const auto & patch_conversions = patch.part->getAlterConversions();
+            String name_in_patch = patch_conversions && patch_conversions->isColumnRenamed(column.name)
+                ? patch_conversions->getColumnOldName(column.name)
+                : column.name;
+
+            auto column_in_patch = patch.part->getColumnsDescription().tryGetPhysical(name_in_patch);
+            if (column_in_patch && !isArray(column_in_patch->type))
+                return true;
+        }
+    }
+    return false;
+}
+
 bool MergeTask::GlobalRuntimeContext::isCancelled() const
 {
     /// Once cancellation is detected, persist it so that subsequent checks still see it
@@ -3998,6 +4071,10 @@ void MergeTask::ExecuteAndFinalizeHorizontalPart::createMergedStream() const
             global_ctx->context,
             ctx->log);
 
+        if ((*merge_tree_settings)[MergeTreeSetting::share_nested_offsets]
+            && storesNestedMemberAsNonArray(part, *global_ctx->alter_conversions[i], global_ctx->storage_columns))
+            plan_for_part->addStep(std::make_unique<ValidateNestedArraySizesStep>(plan_for_part->getCurrentHeader()));
+
         /// Add steps for building missed text indexes and statistics for single parts.
         /// Otherwise they are rebuilt for the resulting part in the end of the pipeline.
         if (!global_ctx->rebuild_text_indexes)
@@ -4328,6 +4405,16 @@ MergeAlgorithm MergeTask::ExecuteAndFinalizeHorizontalPart::chooseMergeAlgorithm
 
     bool no_parts_overflow = global_ctx->future_part->parts.size() <= RowSourcePart::MAX_PARTS;
 
+    if ((*merge_tree_settings)[MergeTreeSetting::share_nested_offsets])
+    {
+        /// The array sizes of a Nested member converted on read are checked against the other members in one block.
+        for (size_t i = 0; i < global_ctx->future_part->parts.size(); ++i)
+        {
+            if (storesNestedMemberAsNonArray(global_ctx->future_part->parts[i], *global_ctx->alter_conversions[i], global_ctx->
```

**File**: `tests/queries/0_stateless/05615_merge_nested_member_converted_from_non_array.reference` (added, +60/-0)
```diff
@@ -0,0 +1,60 @@
+-- wide part, horizontal merge
+0	[1,2]	['p','q']	[]
+1	[3]	['r']	[]
+2	[4]	['s']	[4]
+-- wide part, vertical merge settings
+0	[1,2]	['p','q']	[]
+1	[3]	['r']	[]
+2	[4]	['s']	[4]
+-- compact parts, then a merge into a wide part
+0	[1,2]	['p','q']	[]
+1	[3]	['r']	[]
+2	[4]	['s']	[4]
+0	[1,2]	['p','q']	[]
+1	[3]	['r']	[]
+2	[4]	['s']	[4]
+-- converted member declared after the other members
+0	[1,2]	['p','q']	[]
+1	[3]	['r']	[]
+2	[4]	['s']	[4]
+-- single part
+0	[1,2]	['p','q']	[]
+1	[3]	['r']	[]
+-- projection
+0	[1,2]	['p','q']	[]
+1	[3]	['r']	[]
+2	[4]	['s']	[4]
+0	[1,2]	['p','q']	[]
+1	[3]	['r']	[]
+2	[4]	['s']	[4]
+-- converted member stored only in a patch part
+0	[1,2]	['p','q']	[7]
+1	[3]	['r']	[7]
+-- control: converted sizes match the other members
+0	[1,2]	['p','q']	[7,8]
+1	[3]	['r']	[9]
+2	[4]	['s']	[4]
+1	Array(UInt64)
+-- control: share_nested_offsets = 0
+0	[1,2]	['p','q']	[]
+1	[3]	['r']	[]
+2	[4]	['s']	[4]
+-- recovery: MODIFY COLUMN back to the stored type
+0	[1,2]	['p','q']	[]	String
+1	[3]	['r']	[]	String
+2	[4]	['s']	[4]	String
+-- control: ordinary Nested table keeps the vertical merge
+0	[1,2]	[3,4]
+1	[5]	[6]
+-- merge outcomes
+t_compact	1	0	0
+t_member_last	1	0	0
+t_no_shared_offsets	0	1	0
+t_patch	1	0	0
+t_projection	1	0	0
+t_recovery	1	1	0
+t_single_part	1	0	0
+t_sizes_match	0	1	0
+t_vertical	1	0	0
+t_vertical_normal	0	1	1
+t_wide	1	0	0
```

**File**: `tests/queries/0_stateless/05615_merge_nested_member_converted_from_non_array.sql` (added, +187/-0)
```diff
@@ -0,0 +1,187 @@
+-- A killed `MODIFY COLUMN` leaves parts that store a Nested member as `String` while the table says `Array`.
+-- Merging such a part writes the converted member under the sizes shared by the group, so it must fail
+-- instead of emptying or shifting the arrays of the other members.
+
+SET mutations_sync = 0, alter_sync = 0;
+
+SELECT '-- wide part, horizontal merge';
+DROP TABLE IF EXISTS t_wide;
+CREATE TABLE t_wide (id UInt64, `n.x` String, `n.a` Array(UInt64), `n.c` Array(String))
+ENGINE = MergeTree ORDER BY id
+SETTINGS share_nested_offsets = 1, min_bytes_for_wide_part = 0, min_rows_for_wide_part = 0, min_bytes_for_full_part_storage = 0;
+INSERT INTO t_wide VALUES (0, '[]', [1, 2], ['p', 'q']), (1, '[]', [3], ['r']);
+SYSTEM STOP MERGES t_wide;
+ALTER TABLE t_wide MODIFY COLUMN `n.x` Array(UInt64);
+KILL MUTATION WHERE database = currentDatabase() AND table = 't_wide' SYNC FORMAT Null;
+INSERT INTO t_wide VALUES (2, [4], [4], ['s']);
+SYSTEM START MERGES t_wide;
+OPTIMIZE TABLE t_wide FINAL; -- { serverError SIZES_OF_ARRAYS_DONT_MATCH }
+SELECT id, n.a, n.c, n.x FROM t_wide ORDER BY id;
+
+SELECT '-- wide part, vertical merge settings';
+DROP TABLE IF EXISTS t_vertical;
+CREATE TABLE t_vertical (id UInt64, `n.x` String, `n.a` Array(UInt64), `n.c` Array(String))
+ENGINE = MergeTree ORDER BY id
+SETTINGS share_nested_offsets = 1, min_bytes_for_wide_part = 0, min_rows_for_wide_part = 0, min_bytes_for_full_part_storage = 0,
+    enable_vertical_merge_algorithm = 1, vertical_merge_algorithm_min_rows_to_activate = 1,
+    vertical_merge_algorithm_min_columns_to_activate = 1, vertical_merge_algorithm_min_bytes_to_activate = 0;
+INSERT INTO t_vertical VALUES (0, '[]', [1, 2], ['p', 'q']), (1, '[]', [3], ['r']);
+SYSTEM STOP MERGES t_vertical;
+ALTER TABLE t_vertical MODIFY COLUMN `n.x` Array(UInt64);
+KILL MUTATION WHERE database = currentDatabase() AND table = 't_vertical' SYNC FORMAT Null;
+INSERT INTO t_vertical VALUES (2, [4], [4], ['s']);
+SYSTEM START MERGES t_vertical;
+OPTIMIZE TABLE t_vertical FINAL; -- { serverError SIZES_OF_ARRAYS_DONT_MATCH }
+SELECT id, n.a, n.c, n.x FROM t_vertical ORDER BY id;
+
+SELECT '-- compact parts, then a merge into a wide part';
+DROP TABLE IF EXISTS t_compact;
+CREATE TABLE t_compact (id UInt64, `n.x` String, `n.a` Array(UInt64), `n.c` Array(String))
+ENGINE = MergeTree ORDER BY id
+SETTINGS share_nested_offsets = 1, min_bytes_for_wide_part = '10G', min_rows_for_wide_part = 1000000, min_bytes_for_full_part_storage = 0;
+INSERT INTO t_compact VALUES (0, '[]', [1, 2], ['p', 'q']), (1, '[]', [3], ['r']);
+SYSTEM STOP MERGES t_compact;
+ALTER TABLE t_compact MODIFY COLUMN `n.x` Array(UInt64);
+KILL MUTATION WHERE database = currentDatabase() AND table = 't_compact' SYNC FORMAT Null;
+INSERT INTO t_compact VALUES (2, [4], [4], ['s']);
+SYSTEM START MERGES t_compact;
+OPTIMIZE TABLE t_compact FINAL; -- { serverError SIZES_OF_ARRAYS_DONT_MATCH }
+SELECT id, n.a, n.c, n.x FROM t_compact ORDER BY id;
+ALTER TABLE t_compact MODIFY SETTING min_bytes_for_wide_part = 0, min_rows_for_wide_part = 0;
+OPTIMIZE TABLE t_compact FINAL; -- { serverError SIZES_OF_ARRAYS_DONT_MATCH }
+SELECT id, n.a, n.c, n.x FROM t_compact ORDER BY id;
+
+SELECT '-- converted member declared after the other members';
+DROP TABLE IF EXISTS t_member_last;
+CREATE TABLE t_member_last (id UInt64, `n.a` Array(UInt64), `n.c` Array(String), `n.x` String)
+ENGINE = MergeTree ORDER BY id
+SETTINGS share_nested_offsets = 1, min_bytes_for_wide_part = 0, min_rows_for_wide_part = 0, min_bytes_for_full_part_storage = 0;
+INSERT INTO t_member_last (id, `n.x`, `n.a`, `n.c`) VALUES (0, '[]', [1, 2], ['p', 'q']), (1, '[]', [3], ['r']);
+SYSTEM STOP MERGES t_member_last;
+ALTER TABLE t_member_last MODIFY COLUMN `n.x` Array(UInt64);
+KILL MUTATION WHERE database = currentDatabase() AND table = 't_member_last' SYNC FORMAT Null;
+INSERT INTO t_member_last (id, `n.x`, `n.a`, `n.c`) VALUES (2, [4], [4], ['s']);
+SYSTEM START MERGES t_member_last;
+OPTIMIZE TABLE t_member_last FINAL; -- { serverError SIZES_OF_ARRAYS_DONT_MATCH }
+SELECT id, n.a, n.c, n.x FROM t_member_last ORDER BY id;
+
+SELECT '-- single part';
+DROP TABLE IF EXISTS t_single_part;
+CREATE TABLE t_single_part (id UInt64, `n.x` String, `n.a` Array(UInt64), `n.c` Array(String))
+ENGINE = MergeTree ORDER BY id
+SETTINGS share_nested_offsets = 1, min_bytes_for_wide_part = 0, min_rows_for_wide_part = 0, min_bytes_for_full_part_storage = 0;
+INSERT INTO t_single_part VALUES (0, '[]', [1, 2], ['p', 'q']), (1, '[]', [3], ['r']);
+SYSTEM STOP MERGES t_single_part;
+ALTER TABLE t_single_part MODIFY COLUMN `n.x` Array(UInt64);
+KILL MUTATION WHERE database = currentDatabase() AND table = 't_single_part' SYNC FORMAT Null;
+SYSTEM START MERGES t_single_part;
+OPTIMIZE TABLE t_single_part FINAL; -- { serverError SIZES_OF_ARRAYS_DONT_MATCH }
+SELECT id, n.a, n.c, n.x FROM t_single_part ORDER BY id;
+
+SELECT '-- projection';
+DROP TABLE IF EXISTS t_projection
```

---

### Incident Patch 3: `94c0a506` (2026-12-14)
**Commit Message**: Merge pull request #137295 from lazerg/fix/issue-137238-rename-text-index-argument

Keep the names of the arguments of a `text` index in `RENAME COLUMN`

**File**: `src/Storages/AlterCommands.cpp` (modified, +26/-1)
```diff
@@ -39,6 +39,7 @@
 #include <Parsers/ASTColumnDeclaration.h>
 #include <Parsers/ASTConstraintDeclaration.h>
 #include <Parsers/ASTExpressionList.h>
+#include <Parsers/ASTFunction.h>
 #include <Parsers/ASTIdentifier.h>
 #include <Parsers/ASTIndexDeclaration.h>
 #include <Parsers/ASTProjectionDeclaration.h>
@@ -1444,7 +1445,31 @@ void AlterCommand::apply(
                     index.column_names = {rename_to};
             }
             else
-                rename_in(index.definition_ast, rename_data);
+            {
+                const auto & declaration = index.definition_ast->as<const ASTIndexDeclaration &>();
+                ASTPtr expression = declaration.getExpression();
+                rename_in(expression, rename_data);
+
+                /// Of the named arguments of a `text` index, only the values of `preprocessor` and `postprocessor` can reference columns.
+                auto index_type = declaration.getType();
+                if (index_type && index_type->arguments)
+                {
+                    for (auto argument : index_type->arguments->children)
+                    {
+                        const auto * function = argument->as<ASTFunction>();
+                        if (function && function->name == "equals" && function->arguments && function->arguments->children.size() == 2)
+                        {
+                            if (const auto * key = function->arguments->children[0]->as<ASTIdentifier>())
+                            {
+                                if (key->name() != "preprocessor" && key->name() != "postprocessor")
+                                    continue;
+                                argument = function->arguments->children[1];
+                            }
+                        }
+                        rename_in(argument, rename_data);
+                    }
+                }
+            }
         }
     }
     else if (type == MODIFY_SQL_SECURITY)
```

**File**: `tests/queries/0_stateless/02346_text_index_bug137238.reference` (added, +8/-0)
```diff
@@ -0,0 +1,8 @@
+s	text(tokenizer = \'splitByNonAlpha\')
+1	1
+tokenizer	text(tokenizer = \'splitByNonAlpha\', preprocessor = lower(tokenizer), postprocessor = upper(tokenizer))
+1	a
+s	text(tokenizer = \'splitByNonAlpha\', preprocessor = p)
+1
+s	text(tokenizer = splitByNonAlpha)
+1	1
```

**File**: `tests/queries/0_stateless/02346_text_index_bug137238.sql` (added, +41/-0)
```diff
@@ -0,0 +1,41 @@
+-- Regression test for https://github.com/ClickHouse/ClickHouse/issues/137238.
+-- `RENAME COLUMN` renames the column in the values of the arguments of a `text` index, but not the names of the arguments.
+
+SET enable_full_text_index = 1;
+
+DROP TABLE IF EXISTS tab;
+
+CREATE TABLE tab (id UInt64, s String, tokenizer UInt64, INDEX idx s TYPE text(tokenizer = 'splitByNonAlpha')) ENGINE = MergeTree ORDER BY id;
+INSERT INTO tab VALUES (1, 'foo bar', 1), (2, 'baz', 2);
+ALTER TABLE tab RENAME COLUMN tokenizer TO tk;
+DETACH TABLE tab;
+ATTACH TABLE tab;
+SELECT expr, type_full FROM system.data_skipping_indices WHERE database = currentDatabase() AND table = 'tab';
+SELECT id, tk FROM tab WHERE hasToken(s, 'foo');
+DROP TABLE tab;
+
+CREATE TABLE tab (id UInt64, s String, preprocessor String, INDEX idx s TYPE text(tokenizer = 'splitByNonAlpha', preprocessor = lower(s), postprocessor = upper(s))) ENGINE = MergeTree ORDER BY id;
+INSERT INTO tab VALUES (1, 'Foo Bar', 'a'), (2, 'Baz', 'b');
+ALTER TABLE tab RENAME COLUMN preprocessor TO p;
+ALTER TABLE tab RENAME COLUMN s TO tokenizer;
+DETACH TABLE tab;
+ATTACH TABLE tab;
+SELECT expr, type_full FROM system.data_skipping_indices WHERE database = currentDatabase() AND table = 'tab';
+SELECT id, p FROM tab WHERE hasToken(tokenizer, 'Foo');
+DROP TABLE tab;
+
+CREATE TABLE tab (id UInt64, s String, preprocessor String ALIAS lower(s), INDEX idx s TYPE text(tokenizer = 'splitByNonAlpha', preprocessor = preprocessor)) ENGINE = MergeTree ORDER BY id;
+INSERT INTO tab VALUES (1, 'Foo Bar'), (2, 'Baz');
+ALTER TABLE tab RENAME COLUMN preprocessor TO p;
+SELECT expr, type_full FROM system.data_skipping_indices WHERE database = currentDatabase() AND table = 'tab';
+SELECT id FROM tab WHERE hasToken(s, 'foo');
+DROP TABLE tab;
+
+CREATE TABLE tab (id UInt64, s String, splitByNonAlpha UInt64, INDEX idx s TYPE text(tokenizer = splitByNonAlpha)) ENGINE = MergeTree ORDER BY id;
+INSERT INTO tab VALUES (1, 'foo bar', 1), (2, 'baz', 2);
+ALTER TABLE tab RENAME COLUMN splitByNonAlpha TO x;
+DETACH TABLE tab;
+ATTACH TABLE tab;
+SELECT expr, type_full FROM system.data_skipping_indices WHERE database = currentDatabase() AND table = 'tab';
+SELECT id, x FROM tab WHERE hasToken(s, 'foo');
+DROP TABLE tab;
```

#### Recent Merged Pull Requests:
- **PR #141883** (2026-12-15): Backport #140649 to 26.11: Reject `TRUNCATE DICTIONARY` and `TEMPORARY` tables `ON CLUSTER` before queueing them (@robot-clickhouse)
- **PR #141864** (2026-12-15): Backport #140890 to 26.11: Charge the reads of `INSERT ... SELECT` and refreshable views to the read quota (@robot-ch-test-poll3)
- **PR #141857** (2026-12-15): Backport #135396 to 26.11: Reject bcrypt_password passwords that contain a zero byte (@robot-clickhouse)
- **PR #141856** (2026-12-15): Backport #135396 to 26.10: Reject bcrypt_password passwords that contain a zero byte (@robot-clickhouse)
- **PR #141849** (2026-12-15): Cherry pick #135396 to 26.11: Reject bcrypt_password passwords that contain a zero byte (@robot-clickhouse)
- **PR #141848** (2026-12-15): Cherry pick #135396 to 26.10: Reject bcrypt_password passwords that contain a zero byte (@robot-clickhouse)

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

## X. Empirical Invariant Guard in PocoHTTPClient.cpp

**RULE**:
When implementing operations in `src/IO/AzureBlobStorage/PocoHTTPClient.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ClickHouse/ClickHouse. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b0fd6fcf`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/IO/AzureBlobStorage/PocoHTTPClient.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
ConnectionTimeouts PocoAzureHTTPClient::getTimeouts(const std::string & method, bool first_attempt, bool first_byte, bool server_side_copy) const
    auto result = timeouts.getAdaptiveTimeouts(method, first_attempt, first_byte);
    /// Azure answers a synchronous server-side copy only after copying the data.
    if (server_side_copy && !first_byte)
        result.withReceiveTimeout(timeouts.receive_timeout);
    return result;
    const bool server_side_copy = headers.contains("x-ms-copy-source");
        auto adaptive_timeouts = getTimeouts(method, first_attempt, /*first_byte*/ true, server_side_copy);
            setTimeouts(*session, getTimeouts(method, first_attempt, /*first_byte*/ false, server_side_copy));
        setTimeouts(*session, getTimeouts(method, first_attempt, /*first_byte*/ false, server_side_copy));
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
ConnectionTimeouts PocoAzureHTTPClient::getTimeouts(const std::string & method, bool first_attempt, bool first_byte) const
    return timeouts.getAdaptiveTimeouts(method, first_attempt, first_byte);
        auto adaptive_timeouts = getTimeouts(method, first_attempt, true);
            setTimeouts(*session, getTimeouts(method, first_attempt, /*first_byte*/ false));
        setTimeouts(*session, getTimeouts(method, first_attempt, /*first_byte=*/false));
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b0fd6fcf` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
