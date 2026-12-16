# Domain G — Architecture Intelligence: Architecture Intelligence: ClickHouse/ClickHouse Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "ClickHouse/ClickHouse",
  "source_url": "https://github.com/ClickHouse/ClickHouse",
  "source_version": "d6555ae3",
  "license": "Apache-2.0",
  "timestamp": "2026-12-16T18:14:19.742Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-clickhouse-clickhouse",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ClickHouse/ClickHouse](https://github.com/ClickHouse/ClickHouse) (Revision: `d6555ae3`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-16T18:14:19.742Z`  
> **Learning ID**: `learn-github-clickhouse-clickhouse`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from ClickHouse/ClickHouse:

# Forensic Learning Record (Deep Inspection): ClickHouse/ClickHouse

> **Canonical Artifact**: `07_PROJECT_LEARNING/clickhouse-clickhouse-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/ClickHouse/ClickHouse](https://github.com/ClickHouse/ClickHouse))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-16T18:14:17.748Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `ClickHouse/ClickHouse`
- **Description**: ClickHouse® is a real-time analytics database management system
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 51559 stars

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
- **Issue #142392** (2026-12-16): **`nonNegativeDerivative` loses sub-microsecond precision on `DateTime64(9)` by casting `Int64` ticks to `Float64` before subtracting**
  *Symptoms*: ### Describe the bug  The `nonNegativeDerivative` window function converts `DateTime64(9)` timestamps (64-bit integer nanoseconds since epoch, `~1.7e18`, which exceeds `Float64`'s 53-bit significand) directly to `Float64` before computing `curr_t - prev_t`. As a result, sub-microsecond timestamp deltas are rounded to zero or quantized to multiples of 256 ns, producing wrong derivatives (`0` or `390625000` instead of `1000000000`).  ### How to reproduce  Tested with default settings on `v26.11.1.551` and `v26.12.1.2009-testing` (`70745e84f82916c54e1229f60a91988137c0a6b9`):  ```sql SELECT ts, v, nonNegativeDerivative(v, ts) OVER (ORDER BY ts) AS deriv FROM VALUES(     'ts DateTime64(9), v Float64',     ('2024-01-01 00:00:00.000000000', 100),     ('2024-01-01 00:00:00.000000100', 200),     ('2024-01-01 00:00:00.000000200', 300) ); ```  ### Actual behavior  ```text 2024-01-01 00:00:00.000000000	100	0 2024-01-01 00:00:00.000000100	200	0 2024-01-01 00:00:00.000000200	300	390625000 ```  ### Expected behavior  With `dv = 100` over `dt = 100 ns = 1e-7 s`, the derivative is `100 / 1e-7 = 1000000000` for both steps:  ```text 2024-01-01 00:00:00.000000000	100	0 2024-01-01 00:00:00.000000100	200	1000000000 2024-01-01 00:00:00.000000200	300	1000000000 ```  ### Root cause  In `src/Processors/Transforms/WindowFunctions/WindowFunctionNonNegativeDerivative.cpp` (lines 27–31 and 109–116), timestamps are read with `getFloat64` (losing the bottom ~11 bits of `DateTime64(9)` epoch nanoseconds) bef

- **Issue #142081** (2026-12-15): **Silent wrong results: Text index `Exact` direct read on `Nullable(String)` turns `NULL` into `0`, making `NOT hasAnyTokens(...)` return `NULL` rows**
  *Symptoms*: ### Describe what's wrong  Under default settings (`query_plan_direct_read_from_text_index = 1`), `Exact` direct read from a `text` index on a `Nullable(String)` (or `LowCardinality(Nullable(String))`) column silently converts `NULL` predicate results into non-null `0`. As a result, `WHERE NOT hasAnyTokens(s, 'hello')` evaluates `NOT 0 = 1` instead of `NOT NULL = NULL` and silently returns `NULL` rows.  Root cause: - `MergeTreeIndexConditionText::getDirectReadMode` (`src/Storages/MergeTree/MergeTreeIndexConditionText.cpp:467-490`) returns `TextIndexDirectReadMode::Exact` for `hasToken`, `hasAnyTokens`, `hasAllTokens`, `hasPhrase`, and `equals` (with `tokenizer = array`) without checking whether the indexed column is nullable. - In `optimizeDirectReadFromTextIndex` (`src/Processors/QueryPlan/Optimizations/optimizeDirectReadFromTextIndex.cpp:1023-1058`), `Hint` mode preserves `NULL`s via `nullIf(hint, 0)`, but `Exact` mode replaces the function with the `UInt8` virtual column and casts it to `Nullable(UInt8)`, turning `0` into non-null `0` rather than `NULL`.  Caused by: https://github.com/ClickHouse/ClickHouse/pull/88550  ### Does it reproduce on the most recent release?  Yes. Reproduced on both `master` (`70745e84f82`, `v26.12.1.2009-testing`) and `v26.11.1.551` (`e0ae5a4bbee`).  ### How to reproduce  ```sql CREATE TABLE t_txt (     id UInt64,     s Nullable(String),     INDEX idx s TYPE text(tokenizer = splitByNonAlpha) ) ENGINE = MergeTree ORDER BY id;  INSERT INTO t_txt VA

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

### Incident Patch 1: `6e02d07e` (2026-12-16)
**Commit Message**: Merge pull request #142265 from ClickHouse/fix-rabbitmq-publisher-pool-cleanup-race

Do not open an extra RabbitMQ producer connection during the idle cleanup

**File**: `src/Storages/RabbitMQ/RabbitMQPublisherPool.cpp` (modified, +65/-35)
```diff
@@ -1,9 +1,9 @@
 #include <Storages/RabbitMQ/RabbitMQPublisherPool.h>
 
 #include <Common/logger_useful.h>
+#include <base/scope_guard.h>
 
 #include <algorithm>
-#include <iterator>
 
 
 namespace DB
@@ -53,7 +53,10 @@ void RabbitMQPublisherPool::release(RabbitMQPublisherPtr publisher)
         std::lock_guard lock(mutex);
         if (!is_shutdown && idle_publishers.size() < max_idle_publishers)
         {
-            idle_publishers.push_back({std::move(publisher), std::chrono::steady_clock::now()});
+            idle_publishers.push_back({std::move(publisher), std::chrono::steady_clock::now(), {}});
+
+            /// `acquire` may be waiting for a publisher that is being checked, and can take this one instead.
+            pool_changed.notify_one();
             return;
         }
     }
@@ -77,58 +80,85 @@ void RabbitMQPublisherPool::shutdown()
 
 void RabbitMQPublisherPool::cleanupIdlePublishers()
 {
-    std::vector<IdlePublisher> publishers_to_check;
-    {
-        std::lock_guard lock(mutex);
-        publishers_to_check.swap(idle_publishers);
-    }
+    /// The publishers released after this moment have just been used, so they are not checked.
+    const auto cleanup_start = std::chrono::steady_clock::now();
 
-    std::vector<IdlePublisher> usable_publishers;
+    /// Closing a connection may take a while, so it is done at the end.
+    std::vector<IdlePublisher> publishers_to_disconnect;
     size_t num_discarded = 0;
-    for (auto & idle : publishers_to_check)
+
+    while (true)
     {
-        if (!idle.publisher->isReusable())
+        /// Only one publisher at a time is taken out of the pool: an `INSERT` can use the other ones meanwhile,
+        /// and waits for this one only if there are no other ones.
+        std::optional<IdlePublisher> idle;
         {
-            idle.publisher->disconnect();
-            ++num_discarded;
+            std::lock_guard lock(mutex);
+            auto it = std::find_if(idle_publishers.begin(), idle_publishers.end(), [&](const IdlePublisher & candidate)
+            {
+                return candidate.released_at < cleanup_start && candidate.checked_at < cleanup_start;
+            });
+            if (it == idle_publishers.end())
+                break;
+
+            idle.emplace(std::move(*it));
+            idle_publishers.erase(it);
+            ++num_publishers_being_checked;
         }
-        else
-            usable_publishers.push_back(std::move(idle));
-    }
 
-    if (num_discarded)
-        LOG_DEBUG(log, "Discarded {} idle producer connections, which are no longer usable", num_discarded);
+        /// `acquire` may be waiting for this publisher, so it must be told that the check is over,
+        /// also if it ends with an exception. The publisher is put back before that.
+        SCOPE_EXIT({
+            {
+                std::lock_guard lock(mutex);
+                --num_publishers_being_checked;
+            }
+            pool_changed.notify_all();
+        });
+
+        const bool is_usable = idle->publisher->isReusable();
 
-    std::vector<IdlePublisher> excess_publishers;
-    {
         std::lock_guard lock(mutex);
-        if (is_shutdown)
+        if (is_usable && !is_shutdown)
         {
-            excess_publishers.swap(usable_publishers);
-        }
-        else
-        {
-            /// Publishers released in the meantime are more recent, so the checked ones go to the front.
-            idle_publishers.insert(
-                idle_publishers.begin(), std::make_move_iterator(usable_publishers.begin()), std::make_move_iterator(usable_publishers.end()));
+            idle->checked_at = std::chrono::steady_clock::now();
+
+            /// The pool is ordered by the time of release, and publishers may have been released in the meantime.
+            auto position = std::upper_bound(
+                idle_publishers.begin(), idle_publishers.end(), idle->released_at,
+                [](const auto & released_at, const IdlePublisher & other) { return released_at < other.released_at; });
+            idle_publishers.insert(position, std::move(*idle));
 
-            /// The released ones may have filled the pool while it was being checked, then the oldest ones are closed.
-            if (idle_publishers.size() > max_idle_publishers)
+            /// They may also have filled the pool, then the oldest publisher is closed.
+            while (idle_publishers.size() > max_idle_publishers)
             {
-                const auto num_excess = idle_publishers.size() - max_idle_publishers;
-                std::move(idle_publishers.begin(), idle_publishers.begin() + num_excess, std::back_inserter(excess_publishers));
-                idle_publishers.erase(idle_publishers.begin(), idle_publishers.begin() + num_excess);
+                publishers_to_disconnect.push_back(std::move(idle_publishers.front()));
+                idle_publishers.erase(idle_publishers.begin());
             }
         }
+        else
+        
```

**File**: `src/Storages/RabbitMQ/RabbitMQPublisherPool.h` (modified, +12/-0)
```diff
@@ -4,6 +4,7 @@
 
 #include <atomic>
 #include <chrono>
+#include <condition_variable>
 #include <mutex>
 #include <optional>
 #include <vector>
@@ -41,6 +42,8 @@ class RabbitMQPublisherPool
     {
         RabbitMQPublisherPtr publisher;
         std::chrono::steady_clock::time_point released_at;
+        /// When `cleanupIdlePublishers` has last found it usable.
+        std::chrono::steady_clock::time_point checked_at;
     };
 
     /// Pops the most recently released publisher.
@@ -59,9 +62,18 @@ class RabbitMQPublisherPool
 
     /// The network is only touched outside of the mutex. Therefore publishers are taken out of `idle_publishers`
     /// before they are checked or disconnected, also in `cleanupIdlePublishers`.
+    /// The publishers are ordered by the time of release.
     std::mutex mutex;
     std::vector<IdlePublisher> idle_publishers;
     bool is_shutdown = false;
+
+    /// A publisher that `cleanupIdlePublishers` has taken out is still idle and comes back as soon as it is checked.
+    /// If there are no other idle publishers, `acquire` waits for it: otherwise an `INSERT` that coincides with
+    /// the cleanup would find the pool empty and open one more connection.
+    size_t num_publishers_being_checked = 0;
+
+    /// Notified when a publisher comes into `idle_publishers` and when a check is over.
+    std::condition_variable pool_changed;
 };
 
 using RabbitMQPublisherPoolPtr = std::shared_ptr<RabbitMQPublisherPool>;
```

---

### Incident Patch 2: `753bb1a0` (2026-12-16)
**Commit Message**: Merge pull request #142230 from groeneai/fix-quantile-tdigest-float64-ranks-139721

Fix quantileTDigest returning nan or the maximum for tail levels past 2^24 total weight

**File**: `src/AggregateFunctions/QuantileTDigest.h` (modified, +18/-12)
```diff
@@ -101,7 +101,9 @@ class QuantileTDigest
     size_t unmerged = 0;
 
     /// Linear interpolation at the point x on the line (x1, y1)..(x2, y2)
-    static Value interpolate(Value x, Value x1, Value y1, Value x2, Value y2)
+    /// `X` is `Float64` for ranks, which `Float32` cannot tell apart past 2^24.
+    template <typename X>
+    static Value interpolate(X x, X x1, Value y1, X x2, Value y2)
     {
         /// Symmetric interpolation for better results with infinities.
         double k = static_cast<double>(x - x1) / static_cast<double>(x2 - x1);
@@ -419,16 +421,20 @@ class QuantileTDigest
 
         Float64 x = level * count;
         Float64 prev_x = 0;
-        Count sum = 0;
+        BetterFloat sum = 0;
         Value prev_mean = centroids.front().mean;
         Count prev_count = centroids.front().count;
 
         for (const auto & c : centroids)
         {
-            Float64 current_x = static_cast<Float64>(sum) + static_cast<Float64>(c.count) * 0.5;
+            Float64 current_x = sum + static_cast<Float64>(c.count) * 0.5;
 
             if (current_x >= x)
             {
+                /// Level 1 is the last centroid: past 2^53 the rank of an earlier one can round up to `count`.
+                if (x >= count)
+                    return checkOverflow<ResultType>(centroids.back().mean);
+
                 /// Special handling of singletons.
                 Float64 left = prev_x + 0.5 * (prev_count == 1);
                 Float64 right = current_x - 0.5 * (c.count == 1);
@@ -437,11 +443,10 @@ class QuantileTDigest
                     return checkOverflow<ResultType>(prev_mean);
                 if (x >= right)
                     return checkOverflow<ResultType>(c.mean);
-                return checkOverflow<ResultType>(
-                    interpolate(static_cast<Value>(x), static_cast<Value>(left), prev_mean, static_cast<Value>(right), c.mean));
+                return checkOverflow<ResultType>(interpolate(x, left, prev_mean, right, c.mean));
             }
 
-            sum += c.count;
+            sum += static_cast<BetterFloat>(c.count);
             prev_mean = c.mean;
             prev_count = c.count;
             prev_x = current_x;
@@ -481,14 +486,14 @@ class QuantileTDigest
 
         Float64 x = levels[levels_permutation[0]] * count;
         Float64 prev_x = 0;
-        Count sum = 0;
+        BetterFloat sum = 0;
         Value prev_mean = centroids.front().mean;
         Count prev_count = centroids.front().count;
 
         size_t result_num = 0;
         for (const auto & c : centroids)
         {
-            Float64 current_x = static_cast<Float64>(sum) + static_cast<Float64>(c.count) * 0.5;
+            Float64 current_x = sum + static_cast<Float64>(c.count) * 0.5;
 
             if (current_x >= x)
             {
@@ -498,13 +503,14 @@ class QuantileTDigest
 
                 while (current_x >= x)
                 {
-                    if (x <= left)
+                    if (x >= count)
+                        result[levels_permutation[result_num]] = checkOverflow<ResultType>(centroids.back().mean);
+                    else if (x <= left)
                         result[levels_permutation[result_num]] = checkOverflow<ResultType>(prev_mean);
                     else if (x >= right)
                         result[levels_permutation[result_num]] = checkOverflow<ResultType>(c.mean);
                     else
-                        result[levels_permutation[result_num]] = checkOverflow<ResultType>(interpolate(
-                            static_cast<Value>(x), static_cast<Value>(left), prev_mean, static_cast<Value>(right), c.mean));
+                        result[levels_permutation[result_num]] = checkOverflow<ResultType>(interpolate(x, left, prev_mean, right, c.mean));
 
                     ++result_num;
                     if (result_num >= size)
@@ -514,7 +520,7 @@ class QuantileTDigest
                 }
             }
 
-            sum += c.count;
+            sum += static_cast<BetterFloat>(c.count);
             prev_mean = c.mean;
             prev_count = c.count;
             prev_x = current_x;
```

**File**: `tests/queries/0_stateless/06192_quantile_tdigest_large_total_weight.reference` (added, +6/-0)
```diff
@@ -0,0 +1,6 @@
+1	[1]
+2020-01-01	['2020-01-01']
+2020-01-01 00:00:00	['2020-01-01 00:00:00']
+167	[167,184]
+150	[150]
+100	[100,0,100]	100
```

**File**: `tests/queries/0_stateless/06192_quantile_tdigest_large_total_weight.sql` (added, +16/-0)
```diff
@@ -0,0 +1,16 @@
+-- The quantile of a column holding one value is that value, also past 2^24 total weight (was nan; DECIMAL_OVERFLOW for Date/DateTime).
+SELECT quantileTDigestWeighted(0.9999999)(1, w), quantilesTDigestWeighted(0.9999999)(1, w) FROM values('w UInt64', 16777218, 2, 2);
+SELECT quantileTDigestWeighted(0.9999999)(toDate('2020-01-01'), w), quantilesTDigestWeighted(0.9999999)(toDate('2020-01-01'), w) FROM values('w UInt64', 16777218, 2, 2);
+SELECT quantileTDigestWeighted(0.9999999)(toDateTime('2020-01-01 00:00:00', 'UTC'), w), quantilesTDigestWeighted(0.9999999)(toDateTime('2020-01-01 00:00:00', 'UTC'), w) FROM values('w UInt64', 16777218, 2, 2);
+
+-- Tail ranks past 2^24: one value of weight 2^24, then 1..200 of weight 1. The tail quantiles are not the maximum.
+SELECT quantileTDigestWeighted(0.999998)(x, w), quantilesTDigestWeighted(0.999998, 0.999999)(x, w)
+FROM (SELECT arrayJoin(arrayConcat([(0, 16777216)], arrayMap(i -> (i, 1), range(1, 201)))) AS t, t.1 AS x, t.2 AS w);
+
+-- Interpolation between two distinct values past 2^24 total weight (was nan): the rank is halfway between 100 and 200.
+SELECT quantileTDigestWeighted(16777219.5 / 16777221)(x, w), quantilesTDigestWeighted(16777219.5 / 16777221)(x, w)
+FROM values('x UInt64, w UInt64', (0, 16777218), (100, 2), (200, 1));
+
+-- Level 1 past 2^53 total weight: the rank of the centroid at 2 rounds up to the total, the result is still the maximum.
+SELECT quantileTDigestWeighted(1)(x, w), quantilesTDigestWeighted(1, 0, 1)(x, w), max(x)
+FROM values('x UInt64, w UInt64', (0, 9007199254740992), (1, 4), (2, 1), (100, 1));
```

---

### Incident Patch 3: `4d4a3cdb` (2026-12-16)
**Commit Message**: Merge pull request #141453 from udiz/http-cancel-check-throttle

Throttle the HTTP client-close check to once per `interactive_delay`

**File**: `src/Server/HTTPHandler.cpp` (modified, +24/-1)
```diff
@@ -46,6 +46,7 @@
 #include <Common/logger_useful.h>
 #include <Common/maskSensitiveQueryParameters.h>
 #include <Common/SettingsChanges.h>
+#include <Common/Stopwatch.h>
 #include <Common/StringUtils.h>
 #include <Common/scope_guard_safe.h>
 #include <Common/setThreadName.h>
@@ -71,6 +72,7 @@
 #include <Poco/Util/LayeredConfiguration.h>
 
 #include <algorithm>
+#include <atomic>
 #include <boost/algorithm/string/predicate.hpp>
 #include <boost/algorithm/string/trim.hpp>
 #include <format>
@@ -93,6 +95,7 @@ namespace Setting
     extern const SettingsUInt64 http_max_request_param_data_size;
     extern const SettingsBool http_native_compression_disable_checksumming_on_decompress;
     extern const SettingsUInt64 http_response_buffer_size;
+    extern const SettingsUInt64 interactive_delay;
     extern const SettingsBool http_wait_end_of_query;
     extern const SettingsBool http_write_exception_in_output_format;
     extern const SettingsInt64 http_zlib_compression_level;
@@ -1279,8 +1282,28 @@ void HTTPHandler::processQuery(
         /// should be true for read-only queries.
         auto client_connected = [&request] { return request.checkPeerConnected(); };
         context->setClientConnectedCallback(client_connected);
-        append_callback([&context, client_connected](const Progress &)
+        /// Called for every block read: check the socket (a syscall) at most once per `interactive_delay`, like `TCPHandler`.
+        /// Read the setting at call time, so that the `SETTINGS` clause of the query (applied later in `executeQuery`) takes effect.
+        /// The first call always checks, so that a client that is already gone is noticed even if the query reads
+        /// all its data within the first interval and then spends a long time in processing without further callbacks.
+        struct PeerCheckThrottle
         {
+            AtomicStopwatch last_check;
+            std::atomic<bool> checked_once{false};
+        };
+        auto peer_check_throttle = std::make_shared<PeerCheckThrottle>();
+        append_callback([&context, client_connected, peer_check_throttle](const Progress &)
+        {
+            if (peer_check_throttle->checked_once.exchange(true, std::memory_order_relaxed))
+            {
+                const double peer_check_interval_seconds = static_cast<double>(context->getSettingsRef()[Setting::interactive_delay]) / 1'000'000;
+                if (!peer_check_throttle->last_check.compareAndRestart(peer_check_interval_seconds))
+                    return;
+            }
+            else
+            {
+                peer_check_throttle->last_check.restart();
+            }
             if (!client_connected())
                 context->killCurrentQuery();
         });
```

**File**: `tests/queries/0_stateless/06191_http_cancel_readonly_on_client_close_interval.reference` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+1
+settings clause: cancelled
+first check: cancelled
```

**File**: `tests/queries/0_stateless/06191_http_cancel_readonly_on_client_close_interval.sh` (added, +50/-0)
```diff
@@ -0,0 +1,50 @@
+#!/usr/bin/env bash
+
+# With `cancel_http_readonly_queries_on_client_close = 1`, `HTTPHandler` checks the client connection
+# at most once per `interactive_delay`. Check that:
+# - the `interactive_delay` from the `SETTINGS` clause of the query is used, not only the one from the URL;
+# - a client that disconnects before the first read is noticed on the first check,
+#   even if the query has no further reads after it.
+
+CUR_DIR=$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)
+# shellcheck source=../shell_config.sh
+. "$CUR_DIR"/../shell_config.sh
+
+# Waits until the query is finished and prints its duration.
+function query_duration_ms()
+{
+    local query_id=$1
+    for _ in {1..600}
+    do
+        ${CLICKHOUSE_CURL} -sS "${CLICKHOUSE_URL}" --data-binary "SYSTEM FLUSH LOGS query_log"
+        local duration
+        duration=$(${CLICKHOUSE_CURL} -sS "${CLICKHOUSE_URL}" --data-binary "
+            SELECT query_duration_ms FROM system.query_log
+            WHERE event_date >= yesterday() AND current_database = currentDatabase() AND query_id = '${query_id}' AND type != 'QueryStart'")
+        [[ -n $duration ]] && echo "$duration" && return
+        sleep 0.2
+    done
+}
+
+# The URL sets a one minute interval, the query sets 1 ms. The client disconnects after one second.
+query_id_settings="${CLICKHOUSE_DATABASE}_settings_clause"
+${CLICKHOUSE_CURL} --max-time 1 -sS -G "${CLICKHOUSE_URL}&query_id=${query_id_settings}&log_queries=1&log_queries_min_query_duration_ms=0&readonly=2&cancel_http_readonly_queries_on_client_close=1&interactive_delay=60000000" \
+    --data-urlencode "query=SELECT count() FROM system.numbers SETTINGS interactive_delay = 1000, max_rows_to_read = 0, max_execution_time = 0" 2>&1 | grep -cF 'curl: (28)'
+duration=$(query_duration_ms "${query_id_settings}")
+[[ -n $duration && $duration -lt 30000 ]] && echo "settings clause: cancelled" || echo "settings clause: cancelled after ${duration} ms"
+
+# The client closes the connection right after sending the request. The query reads its only row
+# at the start and then sleeps for three seconds without further reads, so the first check must notice it.
+query_id_first="${CLICKHOUSE_DATABASE}_first_check"
+python3 - "${CLICKHOUSE_URL}&query_id=${query_id_first}&log_queries=1&log_queries_min_query_duration_ms=0&readonly=2&cancel_http_readonly_queries_on_client_close=1&interactive_delay=100000" <<'EOF'
+import socket
+import sys
+import urllib.parse
+
+url = urllib.parse.urlsplit(sys.argv[1])
+params = url.query + '&' + urllib.parse.urlencode({'query': 'SELECT sum(sleep(3)) FROM numbers(1) SETTINGS max_threads = 1'})
+with socket.create_connection((url.hostname, url.port)) as sock:
+    sock.sendall(f'GET {url.path or "/"}?{params} HTTP/1.1\r\nHost: {url.hostname}\r\nConnection: close\r\n\r\n'.encode())
+EOF
+duration=$(query_duration_ms "${query_id_first}")
+[[ -n $duration && $duration -lt 2500 ]] && echo "first check: cancelled" || echo "first check: cancelled after ${duration} ms"
```

#### Recent Merged Pull Requests:
- **PR #142705** (2026-12-16): Backport #142093 to 26.3: Fix use-after-free, `BAD_GET` and lost rows in `PruneArrayJoinColumnsPass` (@robot-clickhouse-ci-2)
- **PR #142696** (2026-12-16): Docs: regenerate reference documentation from source (@clickhouse-gh[bot])
- **PR #142695** (2026-12-16): Backport #141433 to 26.9: Fix Azure native copy retried after timeout (@robot-ch-test-poll4)
- **PR #142694** (2026-12-16): Backport #141433 to 26.8: Fix Azure native copy retried after timeout (@robot-ch-test-poll4)
- **PR #142676** (2026-12-16): Backport #141433 to 26.10: Fix Azure native copy retried after timeout (@robot-ch-test-poll3)
- **PR #142672** (2026-12-16): Backport #140693 to 26.11: Check the Read ACL in Keeper exists requests (@robot-clickhouse-ci-2)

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

## X. Empirical Invariant Guard in RabbitMQPublisherPool.cpp

**RULE**:
When implementing operations in `src/Storages/RabbitMQ/RabbitMQPublisherPool.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ClickHouse/ClickHouse. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6e02d07e`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/Storages/RabbitMQ/RabbitMQPublisherPool.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
#include <base/scope_guard.h>
            idle_publishers.push_back({std::move(publisher), std::chrono::steady_clock::now(), {}});

            /// `acquire` may be waiting for a publisher that is being checked, and can take this one instead.
            pool_changed.notify_one();
    /// The publishers released after this moment have just been used, so they are not checked.
    const auto cleanup_start = std::chrono::steady_clock::now();
    /// Closing a connection may take a while, so it is done at the end.
    std::vector<IdlePublisher> publishers_to_disconnect;

    while (true)
        /// Only one publisher at a time is taken out of the pool: an `INSERT` can use the other ones meanwhile,
        /// and waits for this one only if there are no other ones.
        std::optional<IdlePublisher> idle;
            std::lock_guard lock(mutex);
            auto it = std::find_if(idle_publishers.begin(), idle_publishers.end(), [&](const IdlePublisher & candidate)
            {
                return candidate.released_at < cleanup_start && candidate.checked_at < cleanup_start;
            });
            if (it == idle_publishers.end())
                break;

            idle.emplac
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
#include <iterator>
            idle_publishers.push_back({std::move(publisher), std::chrono::steady_clock::now()});
    std::vector<IdlePublisher> publishers_to_check;
    {
        std::lock_guard lock(mutex);
        publishers_to_check.swap(idle_publishers);
    }
    std::vector<IdlePublisher> usable_publishers;
    for (auto & idle : publishers_to_check)
        if (!idle.publisher->isReusable())
            idle.publisher->disconnect();
            ++num_discarded;
        else
            usable_publishers.push_back(std::move(idle));
    }
    if (num_discarded)
        LOG_DEBUG(log, "Discarded {} idle producer connections, which are no longer usable", num_discarded);
    std::vector<IdlePublisher> excess_publishers;
    {
        if (is_shutdown)
            excess_publishers.swap(usable_publishers);
        }
        else
        {
            /// Publishers released in the meantime are more recent, so the checked ones go to the front.
            idle_publishers.insert(
                idle_publishers.begin(), std::make_move_iterator(usable_publishers.begin()), std::make_move_iterator(usable_publishers.end()));
            /// The released ones may have filled the pool 
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6e02d07e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
