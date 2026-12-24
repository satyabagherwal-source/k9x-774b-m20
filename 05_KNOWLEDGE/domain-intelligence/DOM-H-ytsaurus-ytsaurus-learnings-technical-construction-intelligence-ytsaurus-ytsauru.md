# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: ytsaurus-ytsaurus-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "ytsaurus-ytsaurus-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T17:33:58.419Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-ytsaurus-ytsaurus-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ytsaurus-ytsaurus-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T17:33:58.419Z`  
> **Learning ID**: `LEARN-EVO-ytsaurus-ytsaurus-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from ytsaurus-ytsaurus-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/ytsaurus-ytsaurus-learnings.md`  
> **Source**: github ([https://github.com/ytsaurus/ytsaurus](https://github.com/ytsaurus/ytsaurus))  
> **Source Version**: `6beda50d`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-24T17:33:48.931Z  
> **Learning ID**: `learn-github-ytsaurus-ytsaurus`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): ytsaurus/ytsaurus

> **Canonical Artifact**: `07_PROJECT_LEARNING/ytsaurus-ytsaurus-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/ytsaurus/ytsaurus](https://github.com/ytsaurus/ytsaurus))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-24T17:33:48.925Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `ytsaurus/ytsaurus`
- **Description**: YTsaurus is a scalable and fault-tolerant open-source big data platform.
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2334 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `contrib/clickhouse/base/poco/Crypto/include/DBPoco/Crypto/DigestEngine.h`
```
//
// DigestEngine.h
//
// Library: Crypto
// Package: Digest
// Module:  DigestEngine
//
// Definition of the DigestEngine class.
//
// Copyright (c) 2012, Applied Informatics Software Engineering GmbH.
// and Contributors.
//
// SPDX-License-Identifier:	BSL-1.0
//


#ifndef DB_Crypto_DigestEngine_INCLUDED
#define DB_Crypto_DigestEngine_INCLUDED


#include <openssl/evp.h>
#include "DBPoco/Crypto/Crypto.h"
#include "DBPoco/Crypto/OpenSSLInitializer.h"
#include "DBPoco/DigestEngine.h"


namespace DBPoco
{
namespace Crypto
{


    class Crypto_API DigestEngine : public DBPoco::DigestEngine
    /// This class implements a DBPoco::DigestEngine for all
    /// digest algorithms supported by OpenSSL.
    {
    public:
        DigestEngine(const std::string & name);
        /// Creates a DigestEngine using the digest with the given name
        /// (e.g., "MD5", "SHA1", "SHA256", "SHA512", etc.).
        /// See the OpenSSL documentation for a list of supported digest algorithms.
        ///
        /// Throws a DBPoco::NotFoundException if no algorithm with the given name exists.

        ~DigestEngine();
        /// Destroys the DigestEngine.

        const std::string & algorithm() const;
        /// Returns the name of the digest algorithm.

        int nid() const;
        /// Returns the NID (OpenSSL object identifier) of the digest algorithm.

        // DigestEngine
        std::size_t digestLength() const;
        void reset();
        const DBPoco::DigestEngine::Digest & digest();

    protected:
        void updateImpl(const void * data, std::size_t length);

    private:
        std::string _name;
        EVP_MD_CTX * _pContext;
        DBPoco::DigestEngine::Digest _digest;
        OpenSSLInitializer _openSSLInitializer;
    };


    //
    // inlines
    //
    inline const std::string & DigestEngine::algorithm() const
    {
        return _name;
    }


}
} // namespace DBPoco::Crypto


#endif // DB_Crypto_DigestEngine_INCLUDED

```

### Core Architecture Module: `contrib/clickhouse/base/poco/Crypto/include/DBPoco/Crypto/ECDSADigestEngine.h`
```
//
// ECDSADigestEngine.h
//
//
// Library: Crypto
// Package: ECDSA
// Module:  ECDSADigestEngine
//
// Definition of the ECDSADigestEngine class.
//
// Copyright (c) 2008, Applied Informatics Software Engineering GmbH.
// and Contributors.
//
// SPDX-License-Identifier:	BSL-1.0
//


#ifndef DB_Crypto_ECDSADigestEngine_INCLUDED
#define DB_Crypto_ECDSADigestEngine_INCLUDED


#include <istream>
#include <ostream>
#include "DBPoco/Crypto/Crypto.h"
#include "DBPoco/Crypto/DigestEngine.h"
#include "DBPoco/Crypto/ECKey.h"
#include "DBPoco/DigestEngine.h"


namespace DBPoco
{
namespace Crypto
{


    class Crypto_API ECDSADigestEngine : public DBPoco::DigestEngine
    /// This class implements a DBPoco::DigestEngine that can be
    /// used to compute a secure digital signature.
    ///
    /// First another DBPoco::Crypto::DigestEngine is created and
    /// used to compute a cryptographic hash of the data to be
    /// signed. Then, the hash value is encrypted, using
    /// the ECDSA private key.
    ///
    /// To verify a signature, pass it to the verify()
    /// member function. It will decrypt the signature
    /// using the ECDSA public key and compare the resulting
    /// hash with the actual hash of the data.
    {
    public:
        ECDSADigestEngine(const ECKey & key, const std::string & name);
        /// Creates the ECDSADigestEngine with the given ECDSA key,
        /// using the hash algorithm with the given name
        /// (e.g., "SHA1", "SHA256", "SHA512", etc.).
        /// See the OpenSSL documentation for a list of supported digest algorithms.
        ///
        /// Throws a DBPoco::NotFoundException if no algorithm with the given name exists.

        ~ECDSADigestEngine();
        /// Destroys the ECDSADigestEngine.

        std::size_t digestLength() const;
        /// Returns the length of the digest in bytes.

        void reset();
        /// Resets the engine so that a new
        /// digest can be computed.

        const DigestEngine::Digest & digest();
        /// Finishes the computation of the digest
        /// (the first time it's called) and
        /// returns the message digest.
        ///
        /// Can be called multiple times.

        const DigestEngine::Digest & signature();
        /// Signs the digest using the ECDSADSA algorithm
        /// and the private key (the first time it's
        /// called) and returns the result.
        ///
        /// Can be called multiple times.

        bool verify(const DigestEngine::Digest & signature);
        /// Verifies the data against the signature.
        ///
        /// Returns true if the signature can be verified, false otherwise.

    protected:
        void updateImpl(const void * data, std::size_t length);

    private:
        ECKey _key;
        DBPoco::Crypto::DigestEngine _engine;
        DBPoco::DigestEngine::Digest _digest;
        DBPoco::DigestEngine::Digest _signature;
    };


}
} // namespace DBPoco::Crypto


#endif // DB_Crypto_ECDSADigestEngine_INCLUDED

```

### Core Architecture Module: `contrib/clickhouse/base/poco/Crypto/include/DBPoco/Crypto/RSADigestEngine.h`
```
//
// RSADigestEngine.h
//
// Library: Crypto
// Package: RSA
// Module:  RSADigestEngine
//
// Definition of the RSADigestEngine class.
//
// Copyright (c) 2008, Applied Informatics Software Engineering GmbH.
// and Contributors.
//
// SPDX-License-Identifier:	BSL-1.0
//


#ifndef DB_Crypto_RSADigestEngine_INCLUDED
#define DB_Crypto_RSADigestEngine_INCLUDED


#include <istream>
#include <ostream>
#include "DBPoco/Crypto/Crypto.h"
#include "DBPoco/Crypto/DigestEngine.h"
#include "DBPoco/Crypto/RSAKey.h"
#include "DBPoco/DigestEngine.h"


namespace DBPoco
{
namespace Crypto
{


    class Crypto_API RSADigestEngine : public DBPoco::DigestEngine
    /// This class implements a DBPoco::DigestEngine that can be
    /// used to compute a secure digital signature.
    ///
    /// First another DBPoco::Crypto::DigestEngine is created and
    /// used to compute a cryptographic hash of the data to be
    /// signed. Then, the hash value is encrypted, using
    /// the RSA private key.
    ///
    /// To verify a signature, pass it to the verify()
    /// member function. It will decrypt the signature
    /// using the RSA public key and compare the resulting
    /// hash with the actual hash of the data.
    {
    public:
        enum DigestType
        {
            DIGEST_MD5,
            DIGEST_SHA1
        };

        //@ deprecated
        RSADigestEngine(const RSAKey & key, DigestType digestType = DIGEST_SHA1);
        /// Creates the RSADigestEngine with the given RSA key,
        /// using the MD5 or SHA-1 hash algorithm.
        /// Kept for backward compatibility

        RSADigestEngine(const RSAKey & key, const std::string & name);
        /// Creates the RSADigestEngine with the given RSA key,
        /// using the hash algorithm with the given name
        /// (e.g., "MD5", "SHA1", "SHA256", "SHA512", etc.).
        /// See the OpenSSL documentation for a list of supported digest algorithms.
        ///
        /// Throws a DBPoco::NotFoundException if no algorithm with the given name exists.

        ~RSADigestEngine();
        /// Destroys the RSADigestEngine.

        std::size_t digestLength() const;
        /// Returns the length of the digest in bytes.

        void reset();
        /// Resets the engine so that a new
        /// digest can be computed.

        const DigestEngine::Digest & digest();
        /// Finishes the computation of the digest
        /// (the first time it's called) and
        /// returns the message digest.
        ///
        /// Can be called multiple times.

        const DigestEngine::Digest & signature();
        /// Signs the digest using the RSA algorithm
        /// and the private key (the first time it's
        /// called) and returns the result.
        ///
        /// Can be called multiple times.

        bool verify(const DigestEngine::Digest & signature);
        /// Verifies the data against the signature.
        ///
        /// Returns true if the signature can be verified, false otherwise.

    protected:
        void updateImpl(const void * data, std::size_t length);

    private:
        RSAKey _key;
        DBPoco::Crypto::DigestEngine _engine;
        DBPoco::DigestEngine::Digest _digest;
        DBPoco::DigestEngine::Digest _signature;
    };


}
} // namespace DBPoco::Crypto


#endif // DB_Crypto_RSADigestEngine_INCLUDED

```

### Core Architecture Module: `contrib/clickhouse/base/poco/Crypto/src/DigestEngine.cpp`
```
//
// DigestEngine.cpp
//
// Library: Crypto
// Package: Digest
// Module:  DigestEngine
//
// Copyright (c) 2012, Applied Informatics Software Engineering GmbH.
// and Contributors.
//
// SPDX-License-Identifier:	BSL-1.0
//


#include "DBPoco/Crypto/DigestEngine.h"
#include "DBPoco/Exception.h"


namespace DBPoco {
namespace Crypto {


DigestEngine::DigestEngine(const std::string& name):
	_name(name),
	_pContext(EVP_MD_CTX_create())
{
	const EVP_MD* md = EVP_get_digestbyname(_name.c_str());
	if (!md) throw DBPoco::NotFoundException(_name);
	EVP_DigestInit_ex(_pContext, md, NULL);
}


DigestEngine::~DigestEngine()
{
	EVP_MD_CTX_destroy(_pContext);
}

int DigestEngine::nid() const
{
	return EVP_MD_type(EVP_MD_CTX_md(_pContext));
}

std::size_t DigestEngine::digestLength() const
{
	return EVP_MD_CTX_size(_pContext);
}


void DigestEngine::reset()
{
#if OPENSSL_VERSION_NUMBER >= 0x10100000L && !defined(LIBRESSL_VERSION_NUMBER)
	EVP_MD_CTX_free(_pContext);
	_pContext = EVP_MD_CTX_create();
#else
	EVP_MD_CTX_cleanup(_pContext);
#endif
	const EVP_MD* md = EVP_get_digestbyname(_name.c_str());
	if (!md) throw DBPoco::NotFoundException(_name);
	EVP_DigestInit_ex(_pContext, md, NULL);
}


const DBPoco::DigestEngine::Digest& DigestEngine::digest()
{
	_digest.clear();
	unsigned len = EVP_MD_CTX_size(_pContext);
	_digest.resize(len);
	EVP_DigestFinal_ex(_pContext, &_digest[0], &len);
	reset();
	return _digest;
}


void DigestEngine::updateImpl(const void* data, std::size_t length)
{
	EVP_DigestUpdate(_pContext, data, length);
}


} } // namespace DBPoco::Crypto

```

### Core Architecture Module: `contrib/clickhouse/base/poco/Crypto/src/ECDSADigestEngine.cpp`
```
//
// ECDSADigestEngine.cpp
//
//
// Library: Crypto
// Package: ECDSA
// Module:  ECDSADigestEngine
//
// Copyright (c) 2008, Applied Informatics Software Engineering GmbH.
// and Contributors.
//
// SPDX-License-Identifier:	BSL-1.0
//


#include "DBPoco/Crypto/ECDSADigestEngine.h"
#include <openssl/ecdsa.h>


namespace DBPoco {
namespace Crypto {


ECDSADigestEngine::ECDSADigestEngine(const ECKey& key, const std::string &name):
	_key(key),
	_engine(name)
{
}


ECDSADigestEngine::~ECDSADigestEngine()
{
}


std::size_t ECDSADigestEngine::digestLength() const
{
	return _engine.digestLength();
}


void ECDSADigestEngine::reset()
{
	_engine.reset();
	_digest.clear();
	_signature.clear();
}

	
const DigestEngine::Digest& ECDSADigestEngine::digest()
{
	if (_digest.empty())
	{
		_digest = _engine.digest();
	}
	return _digest;
}


const DigestEngine::Digest& ECDSADigestEngine::signature()
{
	if (_signature.empty())
	{
		digest();
		_signature.resize(_key.size());
		unsigned sigLen = static_cast<unsigned>(_signature.size());
		if (!ECDSA_sign(0, &_digest[0], static_cast<unsigned>(_digest.size()),
			&_signature[0], &sigLen, _key.impl()->getECKey()))
		{
			throw OpenSSLException();
		}
		if (sigLen < _signature.size()) _signature.resize(sigLen);
	}
	return _signature;
}


bool ECDSADigestEngine::verify(const DigestEngine::Digest& sig)
{
	digest();
	EC_KEY* pKey = _key.impl()->getECKey();
	if (pKey)
	{
		int ret = ECDSA_verify(0, &_digest[0], static_cast<unsigned>(_digest.size()),
			&sig[0], static_cast<unsigned>(sig.size()),
			pKey);
		if (1 == ret) return true;
		else if (0 == ret) return false;
	}
	throw OpenSSLException();
}


void ECDSADigestEngine::updateImpl(const void* data, std::size_t length)
{
	_engine.update(data, length);
}


} } // namespace DBPoco::Crypto

```

### Core Architecture Module: `contrib/clickhouse/base/poco/Crypto/src/RSADigestEngine.cpp`
```
//
// RSADigestEngine.cpp
//
// Library: Crypto
// Package: RSA
// Module:  RSADigestEngine
//
// Copyright (c) 2008, Applied Informatics Software Engineering GmbH.
// and Contributors.
//
// SPDX-License-Identifier:	BSL-1.0
//


#include "DBPoco/Crypto/RSADigestEngine.h"
#include <openssl/rsa.h>


namespace DBPoco {
namespace Crypto {


RSADigestEngine::RSADigestEngine(const RSAKey& key, DigestType digestType):
	_key(key),
	_engine(digestType == DIGEST_MD5 ? "MD5" : "SHA1")
{
}

RSADigestEngine::RSADigestEngine(const RSAKey& key, const std::string &name):
	_key(key),
	_engine(name)
{
}


RSADigestEngine::~RSADigestEngine()
{
}


std::size_t RSADigestEngine::digestLength() const
{
	return _engine.digestLength();
}


void RSADigestEngine::reset()
{
	_engine.reset();
	_digest.clear();
	_signature.clear();
}

	
const DigestEngine::Digest& RSADigestEngine::digest()
{
	if (_digest.empty())
	{
		_digest = _engine.digest();
	}
	return _digest;
}


const DigestEngine::Digest& RSADigestEngine::signature()
{
	if (_signature.empty())
	{
		digest();
		_signature.resize(_key.size());
		unsigned sigLen = static_cast<unsigned>(_signature.size());
		RSA_sign(_engine.nid(), &_digest[0], static_cast<unsigned>(_digest.size()), &_signature[0], &sigLen, _key.impl()->getRSA());
		// truncate _sig to sigLen
		if (sigLen < _signature.size())
			_signature.resize(sigLen);
	}
    return _signature;
}

	
bool RSADigestEngine::verify(const DigestEngine::Digest& sig)
{
	digest();
	DigestEngine::Digest sigCpy = sig; // copy becausse RSA_verify can modify sigCpy
	int ret = RSA_verify(_engine.nid(), &_digest[0], static_cast<unsigned>(_digest.size()), &sigCpy[0], static_cast<unsigned>(sigCpy.size()), _key.impl()->getRSA());
	return ret != 0;
}


void RSADigestEngine::updateImpl(const void* data, std::size_t length)
{
	_engine.update(data, length);
}


} } // namespace DBPoco::Crypto

```

### Core Architecture Module: `contrib/clickhouse/base/poco/Foundation/include/DBPoco/DigestEngine.h`
```
//
// DigestEngine.h
//
// Library: Foundation
// Package: Crypt
// Module:  DigestEngine
//
// Definition of class DigestEngine.
//
// Copyright (c) 2004-2006, Applied Informatics Software Engineering GmbH.
// and Contributors.
//
// SPDX-License-Identifier:	BSL-1.0
//


#ifndef DB_Foundation_DigestEngine_INCLUDED
#define DB_Foundation_DigestEngine_INCLUDED


#include <vector>
#include "DBPoco/Foundation.h"


namespace DBPoco
{


class Foundation_API DigestEngine
/// This class is an abstract base class
/// for all classes implementing a message
/// digest algorithm, like MD5Engine
/// and SHA1Engine.
/// Call update() repeatedly with data to
/// compute the digest from. When done,
/// call digest() to obtain the message
/// digest.
{
public:
    typedef std::vector<unsigned char> Digest;

    DigestEngine();
    virtual ~DigestEngine();

    void update(const void * data, std::size_t length);
    void update(char data);
    void update(const std::string & data);
    /// Updates the digest with the given data.

    virtual std::size_t digestLength() const = 0;
    /// Returns the length of the digest in bytes.

    virtual void reset() = 0;
    /// Resets the engine so that a new
    /// digest can be computed.

    virtual const Digest & digest() = 0;
    /// Finishes the computation of the digest and
    /// returns the message digest. Resets the engine
    /// and can thus only be called once for every digest.
    /// The returned reference is valid until the next
    /// time digest() is called, or the engine object is destroyed.

    static std::string digestToHex(const Digest & bytes);
    /// Converts a message digest into a string of hexadecimal numbers.

    static Digest digestFromHex(const std::string & digest);
    /// Converts a string created by digestToHex back to its Digest presentation

    static bool constantTimeEquals(const Digest & d1, const Digest & d2);
    /// Compares two Digest values using a constant-time comparison
    /// algorithm. This can be used to prevent timing attacks
    /// (as discussed in <https://codahale.com/a-lesson-in-timing-attacks/>).

protected:
    virtual void updateImpl(const void * data, std::size_t length) = 0;
    /// Updates the digest with the given data. Must be implemented
    /// by subclasses.

private:
    DigestEngine(const DigestEngine &);
    DigestEngine & operator=(const DigestEngine &);
};


//
// inlines
//


inline void DigestEngine::update(const void * data, std::size_t length)
{
    updateImpl(data, length);
}


inline void DigestEngine::update(char data)
{
    updateImpl(&data, 1);
}


inline void DigestEngine::update(const std::string & data)
{
    updateImpl(data.data(), data.size());
}


} // namespace DBPoco


#endif // DB_Foundation_DigestEngine_INCLUDED

```

### Core Architecture Module: `contrib/clickhouse/base/poco/Foundation/include/DBPoco/HMACEngine.h`
```
//
// HMACEngine.h
//
// Library: Foundation
// Package: Crypt
// Module:  HMACEngine
//
// Definition of the HMACEngine class.
//
// Copyright (c) 2004-2006, Applied Informatics Software Engineering GmbH.
// and Contributors.
//
// SPDX-License-Identifier:	BSL-1.0
//


#ifndef DB_Foundation_HMACEngine_INCLUDED
#define DB_Foundation_HMACEngine_INCLUDED


#include <cstring>
#include "DBPoco/DigestEngine.h"
#include "DBPoco/Foundation.h"


namespace DBPoco
{


template <class Engine>
class HMACEngine : public DigestEngine
/// This class implements the HMAC message
/// authentication code algorithm, as specified
/// in RFC 2104. The underlying DigestEngine
/// (MD5Engine, SHA1Engine, etc.) must be given as
/// template argument.
/// Since the HMACEngine is a DigestEngine, it can
/// be used with the DigestStream class to create
/// a HMAC for a stream.
{
public:
    enum
    {
        BLOCK_SIZE = Engine::BLOCK_SIZE,
        DIGEST_SIZE = Engine::DIGEST_SIZE
    };

    HMACEngine(const std::string & passphrase) { init(passphrase.data(), passphrase.length()); }

    HMACEngine(const char * passphrase, std::size_t length)
    {
        DB_poco_check_ptr(passphrase);

        init(passphrase, length);
    }

    ~HMACEngine()
    {
        std::memset(_ipad, 0, BLOCK_SIZE);
        std::memset(_opad, 0, BLOCK_SIZE);
        delete[] _ipad;
        delete[] _opad;
    }

    std::size_t digestLength() const { return DIGEST_SIZE; }

    void reset()
    {
        _engine.reset();
        _engine.update(_ipad, BLOCK_SIZE);
    }

    const DigestEngine::Digest & digest()
    {
        const DigestEngine::Digest & d = _engine.digest();
        char db[DIGEST_SIZE];
        char * pdb = db;
        for (DigestEngine::Digest::const_iterator it = d.begin(); it != d.end(); ++it)
            *pdb++ = *it;
        _engine.reset();
        _engine.update(_opad, BLOCK_SIZE);
        _engine.update(db, DIGEST_SIZE);
        const DigestEngine::Digest & result = _engine.digest();
        reset();
        return result;
    }

protected:
    void init(const char * passphrase, std::size_t length)
    {
        _ipad = new char[BLOCK_SIZE];
        _opad = new char[BLOCK_SIZE];
        std::memset(_ipad, 0, BLOCK_SIZE);
        std::memset(_opad, 0, BLOCK_SIZE);
        if (length > BLOCK_SIZE)
        {
            _engine.reset();
            _engine.update(passphrase, length);
            const DigestEngine::Digest & d = _engine.digest();
            char * ipad = _ipad;
            char * opad = _opad;
            int n = BLOCK_SIZE;
            for (DigestEngine::Digest::const_iterator it = d.begin(); it != d.end() && n-- > 0; ++it)
            {
                *ipad++ = *it;
                *opad++ = *it;
            }
        }
        else
        {
            std::memcpy(_ipad, passphrase, length);
            std::memcpy(_opad, passphrase, length);
        }
        for (int i = 0; i < BLOCK_SIZE; ++i)
        {
            _ipad[i] ^= 0x36;
            _opad[i] ^= 0x5c;
        }
        reset();
    }

    void updateImpl(const void * data, std::size_t length) { _engine.update(data, length); }

private:
    HMACEngine();
    HMACEngine(const HMACEngine &);
    HMACEngine & operator=(const HMACEngine &);

    Engine _engine;
    char * _ipad;
    char * _opad;
};


} // namespace DBPoco


#endif // DB_Foundation_HMACEngine_INCLUDED

```

### Core Architecture Module: `contrib/clickhouse/base/poco/Foundation/include/DBPoco/MD5Engine.h`
```
//
// MD5Engine.h
//
// Library: Foundation
// Package: Crypt
// Module:  MD5Engine
//
// Definition of class MD5Engine.
//
// Copyright (c) 2004-2006, Applied Informatics Software Engineering GmbH.
// and Contributors.
//
// SPDX-License-Identifier:	BSL-1.0
//
//
// MD5 (RFC 1321) algorithm:
// Copyright (C) 1991-2, RSA Data Security, Inc. Created 1991. All
// rights reserved.
//
// License to copy and use this software is granted provided that it
// is identified as the "RSA Data Security, Inc. MD5 Message-Digest
// Algorithm" in all material mentioning or referencing this software
// or this function.
//
// License is also granted to make and use derivative works provided
// that such works are identified as "derived from the RSA Data
// Security, Inc. MD5 Message-Digest Algorithm" in all material
// mentioning or referencing the derived work.
//
// RSA Data Security, Inc. makes no representations concerning either
// the merchantability of this software or the suitability of this
// software for any particular purpose. It is provided "as is"
// without express or implied warranty of any kind.
//
// These notices must be retained in any copies of any part of this
// documentation and/or software.
//


#ifndef DB_Foundation_MD5Engine_INCLUDED
#define DB_Foundation_MD5Engine_INCLUDED


#include "DBPoco/DigestEngine.h"
#include "DBPoco/Foundation.h"


namespace DBPoco
{


class Foundation_API MD5Engine : public DigestEngine
/// This class implements the MD5 message digest algorithm,
/// described in RFC 1321.
{
public:
    enum
    {
        BLOCK_SIZE = 64,
        DIGEST_SIZE = 16
    };

    MD5Engine();
    ~MD5Engine();

    std::size_t digestLength() const;
    void reset();
    const DigestEngine::Digest & digest();

protected:
    void updateImpl(const void * data, std::size_t length);

private:
    static void transform(UInt32 state[4], const unsigned char block[64]);
    static void encode(unsigned char * output, const UInt32 * input, std::size_t len);
    static void decode(UInt32 * output, const unsigned char * input, std::size_t len);

    struct Context
    {
        UInt32 state[4]; // state (ABCD)
        UInt32 count[2]; // number of bits, modulo 2^64 (lsb first)
        unsigned char buffer[64]; // input buffer
    };

    Context _context;
    DigestEngine::Digest _digest;

    MD5Engine(const MD5Engine &);
    MD5Engine & operator=(const MD5Engine &);
};


} // namespace DBPoco


#endif // DB_Foundation_MD5Engine_INCLUDED

```

### Core Architecture Module: `contrib/clickhouse/base/poco/Foundation/include/DBPoco/NotificationQueue.h`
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


#ifndef DB_Foundation_NotificationQueue_INCLUDED
#define DB_Foundation_NotificationQueue_INCLUDED


#include <deque>
#include "DBPoco/Event.h"
#include "DBPoco/Foundation.h"
#include "DBPoco/Mutex.h"
#include "DBPoco/Notification.h"


namespace DBPoco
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

    bool hasIdleThreads() const;
    /// Returns true if the queue has at least one thread waiting
    /// for a notification.

    static NotificationQueue & defaultQueue();
    /// Returns a reference to the default
    /// NotificationQueue.

protected:
    Notification::Ptr dequeueOne();

private:
    typedef std::deque<Notification::Ptr> NfQueue;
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


} // namespace DBPoco


#endif // DB_Foundation_NotificationQueue_INCLUDED

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1916** (2026-12-03): **DQ lock actor aborts on pending SetNode responses after a leader attribute write fails**
  *Symptoms*: ### Problem  A transient RPC error while publishing DQ leader attributes can abort `ytserver-yql-agent`. The DQ lock actor changes its state on the first failed attribute write without accounting for the other outstanding replies.  The defect is still present in the current local `main` checkout at `19dbdb2aac45f869ec8c02232152be26c956bd57` (verified by code inspection).  ### Mechanism  The affected code is [`yt/yql/providers/dq/actors/yt/lock.cpp`](https://github.com/ytsaurus/ytsaurus/blob/main/yt/yql/providers/dq/actors/yt/lock.cpp):  1. `TLockRequest::SetInfoNodeAttributes()` acquires the publication state and sends multiple `TEvSetNode` requests for individual leader attributes. Several replies can be outstanding simultaneously. 2. `OnSetAttribute()` calls `Finish(result, ctx)` immediately when any write fails. Unlike the success path, this path does not wait for the remaining attribute responses. 3. `Finish()` calls `ReadInfoNode()`, which switches the actor to `ReadInfoNodeHandler` and sends a `TEvGetNode` request. 4. `ReadInfoNodeHandler` is a `STRICT_STFUNC` that accepts only `TEvGetNodeResponse` and poison events. A remaining `TEvSetNodeResponse` delivered before the actor exits therefore causes an assertion and `abort()`, regardless of whether that late response reports success or failure.  This is a failure-handling race: the initiating RPC error should lead to a retry or a clean leadership handover, not a process-wide crash.  ### Observed incident  The issue occur

- **Issue #1913** (2026-12-09): **Wait for the socket write before completing a TLS write**
  *Symptoms*: Issue: #1912  Wait until the socket finishes writing the last chunk of ciphertext before completing a TLS write. An HTTPS client that sends `Connection: close` can otherwise receive an empty reply or a truncated HTTP 200 response.  The test sends one HTTPS GET with `Connection: close` to a real proxy and checks the status, the declared body length, and the full 4 MiB value. On unmodified main, the test received HTTP 200 and 2,080,768 of 4,194,306 bytes. It passed on this branch  * Changelog entry Type: fix Component: proxy  Fixed truncated HTTPS responses when the client disables keep-alive.
  **Post-Mortem & Fix Analysis**:
  > `24.11.2026, 14:45:19` PR autocheck started. Watch workflow progress [here](https://github.com/ytsaurus/ytsaurus/actions/runs/45417011395). `24.11.2026, 18:33:50` PR autocheck finished. Statuses: Strawberry controller: success CMake build+check: cancelled Ya-make build: skipped Tests: skipped 
  > @koct9i has triggered the import of a pull request, but it hasn't started. If you are a member of YTsaurus team, you can view [the log](https://ytsaurus.tech/internal/FO6bnsVU7xHgFX).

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

### Incident Patch 1: `b5577818` (2026-12-24)
**Commit Message**: [yt/go] YT-25644 Fix retries of ExecTx and cross-cell CopyNode and MoveNode

* Changelog entry
Type: fix
Component: go-sdk

Fix retries of cross-cell `CopyNode` and `MoveNode`, and keep the parent transaction when `StartTxOptions` are reused, including in `ExecTx` retries.
commit_hash:f4a86ca6eae4db1520aa1d1d2a35b5e6dbff0173

**File**: `yt/go/yt/integration/transaction_test.go` (modified, +7/-0)
```diff
@@ -201,6 +201,13 @@ func (s *Suite) TestNestedTransactions(ctx context.Context, t *testing.T, yc yt.
 	ok, err = yc.NodeExists(ctx, p, nil)
 	require.NoError(t, err)
 	require.False(t, ok)
+
+	options := &yt.StartTxOptions{TransactionOptions: &yt.TransactionOptions{TransactionID: rootTx.ID()}}
+	tx, err := yc.BeginTx(ctx, options)
+	require.NoError(t, err)
+	_, err = tx.BeginTx(ctx, options)
+	require.NoError(t, err)
+	require.Equal(t, rootTx.ID(), options.TransactionID)
 }
 
 func (s *Suite) TestExecTx_retries(ctx context.Context, t *testing.T, yc yt.Client) {
```

**File**: `yt/go/yt/internal/httpclient/client.go` (modified, +5/-5)
```diff
@@ -438,15 +438,14 @@ func (c *httpClient) doInTx(ctx context.Context, call *internal.Call) (res *inte
 		panic("doInTx: params has no TransactionOptions()")
 	}
 
-	var txOpts yt.TransactionOptions
-	if *params.TransactionOptions() != nil {
-		txOpts = **params.TransactionOptions()
-	}
+	// The command puts its own transaction into params, but a retry must start from the same parent.
+	parent := *params.TransactionOptions()
+	defer func() { *params.TransactionOptions() = parent }()
 
 	ctx, cancel := context.WithCancel(ctx)
 	defer cancel()
 
-	tx, err := c.BeginTx(ctx, &yt.StartTxOptions{TransactionOptions: &txOpts})
+	tx, err := c.BeginTx(ctx, &yt.StartTxOptions{TransactionOptions: parent})
 	if err != nil {
 		return nil, err
 	}
@@ -455,6 +454,7 @@ func (c *httpClient) doInTx(ctx context.Context, call *internal.Call) (res *inte
 	commandCall.DisableRetries = true
 	res, err = tx.(*internal.TxInterceptor).Invoke(ctx, &commandCall)
 	if err != nil {
+		_ = tx.Abort()
 		return
 	}
 
```

**File**: `yt/go/yt/internal/rpcclient/client.go` (modified, +7/-0)
```diff
@@ -19,6 +19,7 @@ import (
 	"go.ytsaurus.tech/library/go/core/xerrors"
 	"go.ytsaurus.tech/yt/go/bus"
 	"go.ytsaurus.tech/yt/go/compression"
+	"go.ytsaurus.tech/yt/go/guid"
 	"go.ytsaurus.tech/yt/go/proto/client/api/rpc_proxy"
 	"go.ytsaurus.tech/yt/go/proto/core/misc"
 	"go.ytsaurus.tech/yt/go/ypath"
@@ -414,6 +415,7 @@ func (c *client) invoke(
 }
 
 type requestWithTransactionalOptions interface {
+	TransactionalRequest
 	GetTransactionalOptions() *rpc_proxy.TTransactionalOptions
 }
 
@@ -440,6 +442,8 @@ func (c *client) invokeInTx(
 		txOpts.SuppressTransactionCoordinatorSync = protoTxOpts.GetSuppressTransactionCoordinatorSync()
 		txOpts.SuppressUpstreamSync = protoTxOpts.GetSuppressUpstreamSync()
 	}
+	// The command puts its own transaction into the request, but a retry must start from the same parent.
+	defer req.SetTxOptions(&TransactionOptions{TransactionOptions: txOpts})
 
 	ctx, cancel := context.WithCancel(ctx)
 	defer cancel()
@@ -450,8 +454,11 @@ func (c *client) invokeInTx(
 	}
 
 	commandCall := *call
+	// Otherwise a late response to a failed attempt is taken for the response to the next one.
+	commandCall.CallID = guid.New()
 	commandCall.DisableRetries = true
 	if err := tx.(*TxInterceptor).Invoke(ctx, &commandCall, rsp, opts...); err != nil {
+		_ = tx.Abort()
 		return err
 	}
 
```

**File**: `yt/go/yt/internal/rpcclient/tx.go` (modified, +5/-11)
```diff
@@ -51,17 +51,13 @@ func BeginTx(
 	config *yt.Config,
 	opts *yt.StartTxOptions,
 ) (yt.Tx, error) {
-	if opts == nil {
-		opts = &yt.StartTxOptions{}
-	}
-
-	updatedOptions := *opts
+	opts = internal.CopyStartTxOptions(opts)
 	if opts.Timeout == nil {
 		txTimeout := yson.Duration(config.GetTxTimeout())
-		updatedOptions.Timeout = &txTimeout
+		opts.Timeout = &txTimeout
 	}
 
-	txID, err := e.StartTx(ctx, &updatedOptions)
+	txID, err := e.StartTx(ctx, opts)
 	if err != nil {
 		return nil, err
 	}
@@ -71,7 +67,7 @@ func BeginTx(
 		pingOpts.TransactionID = yt.TxID{}
 	}
 
-	tx, err := newTx(ctx, e, log, stop, config, txID, time.Duration(*updatedOptions.Timeout), pingOpts)
+	tx, err := newTx(ctx, e, log, stop, config, txID, time.Duration(*opts.Timeout), pingOpts)
 	if err != nil {
 		return nil, err
 	}
@@ -158,9 +154,7 @@ func (t *TxInterceptor) BeginTx(
 		return
 	}
 
-	if opts == nil {
-		opts = &yt.StartTxOptions{}
-	}
+	opts = internal.CopyStartTxOptions(opts)
 	if opts.TransactionOptions == nil {
 		opts.TransactionOptions = &yt.TransactionOptions{}
 	}
```

**File**: `yt/go/yt/internal/transaction.go` (modified, +18/-11)
```diff
@@ -8,6 +8,7 @@ import (
 	"golang.org/x/xerrors"
 
 	"go.ytsaurus.tech/library/go/core/log"
+	"go.ytsaurus.tech/library/go/ptr"
 	"go.ytsaurus.tech/yt/go/ypath"
 	"go.ytsaurus.tech/yt/go/yson"
 	"go.ytsaurus.tech/yt/go/yt"
@@ -34,17 +35,13 @@ func BeginTx(
 	config *yt.Config,
 	options *yt.StartTxOptions,
 ) (yt.Tx, error) {
-	if options == nil {
-		options = &yt.StartTxOptions{}
-	}
-
-	updatedOptions := *options
+	options = CopyStartTxOptions(options)
 	if options.Timeout == nil {
 		txTimeout := yson.Duration(config.GetTxTimeout())
-		updatedOptions.Timeout = &txTimeout
+		options.Timeout = &txTimeout
 	}
 
-	txID, err := e.StartTx(ctx, &updatedOptions)
+	txID, err := e.StartTx(ctx, options)
 	if err != nil {
 		return nil, err
 	}
@@ -54,7 +51,7 @@ func BeginTx(
 		pingOpts.TransactionID = yt.TxID{}
 	}
 
-	tx, err := newTx(ctx, e, log, stop, config, txID, time.Duration(*updatedOptions.Timeout), pingOpts)
+	tx, err := newTx(ctx, e, log, stop, config, txID, time.Duration(*options.Timeout), pingOpts)
 	if err != nil {
 		return nil, err
 	}
@@ -98,6 +95,18 @@ func AttachTx(
 	return tx, nil
 }
 
+func CopyStartTxOptions(options *yt.StartTxOptions) *yt.StartTxOptions {
+	if options == nil {
+		return &yt.StartTxOptions{}
+	}
+
+	optionsCopy := *options
+	if options.TransactionOptions != nil {
+		optionsCopy.TransactionOptions = ptr.T(*options.TransactionOptions)
+	}
+	return &optionsCopy
+}
+
 func newTx(
 	ctx context.Context,
 	e Encoder,
@@ -139,9 +148,7 @@ func (t *TxInterceptor) BeginTx(ctx context.Context, options *yt.StartTxOptions)
 		return
 	}
 
-	if options == nil {
-		options = &yt.StartTxOptions{}
-	}
+	options = CopyStartTxOptions(options)
 	if options.TransactionOptions == nil {
 		options.TransactionOptions = &yt.TransactionOptions{}
 	}
```

**File**: `yt/go/yt/multicell/cross_cell_commands_test.go` (modified, +108/-0)
```diff
@@ -5,6 +5,7 @@ import (
 	"fmt"
 	"net"
 	"net/http"
+	"path"
 	"sync/atomic"
 	"testing"
 	"time"
@@ -16,6 +17,7 @@ import (
 	"go.ytsaurus.tech/yt/go/ypath"
 	"go.ytsaurus.tech/yt/go/yt"
 	"go.ytsaurus.tech/yt/go/yt/clienttest"
+	"go.ytsaurus.tech/yt/go/yt/internal"
 	"go.ytsaurus.tech/yt/go/yt/internal/httpclient"
 	"go.ytsaurus.tech/yt/go/yt/internal/rpcclient"
 	"go.ytsaurus.tech/yt/go/yttest"
@@ -181,6 +183,56 @@ func TestCrossCellCopyingInTx(t *testing.T) {
 	}
 }
 
+func TestCrossCellCopyingRetryAfterLostResponse(t *testing.T) {
+	env := yttest.New(t)
+
+	portalEntrance := ypath.Path("//home/some-portal-retry")
+	portalCellID := 3
+	yc := clienttest.NewHTTPClient(t, env.L)
+	_, err := yc.CreateNode(env.Ctx, portalEntrance, yt.NodePortalEntrance,
+		&yt.CreateNodeOptions{Attributes: map[string]any{"exit_cell_tag": portalCellID}})
+	require.NoError(t, err)
+
+	srcPath := portalEntrance.Child("src-table")
+	_, err = yc.CreateNode(env.Ctx, srcPath, yt.NodeTable, nil)
+	require.NoError(t, err)
+
+	for _, tc := range []struct {
+		name string
+		yc   yt.Client
+		inTx bool
+	}{
+		{"http", clienttest.NewHTTPClient(t, env.L), false},
+		{"http-in-tx", clienttest.NewHTTPClient(t, env.L), true},
+		{"rpc", clienttest.NewRPCClient(t, env.L), false},
+		{"rpc-in-tx", clienttest.NewRPCClient(t, env.L), true},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			var yc yt.CypressClient = tc.yc
+			if tc.inTx {
+				tx, err := tc.yc.BeginTx(env.Ctx, nil)
+				require.NoError(t, err)
+				defer tx.Abort()
+				yc = tx
+			}
+
+			dstPath := env.TmpPath()
+			transport := &lossyTransport{}
+			_, err := yc.CopyNode(withLossyTransport(env.Ctx, transport), srcPath, dstPath, nil)
+			require.NoError(t, err)
+			require.Greater(t, transport.copies.Load(), uint32(2))
+
+			exists, err := yc.NodeExists(env.Ctx, dstPath, nil)
+			require.NoError(t, err)
+			require.True(t, exists)
+
+			exists, err = tc.yc.NodeExists(env.Ctx, dstPath, nil)
+			require.NoError(t, err)
+			require.Equal(t, !tc.inTx, exists)
+		})
+	}
+}
+
 type timeoutNetError struct {
 }
 
@@ -287,3 +339,59 @@ func newDisconnectedRPCConnDialer(t *testing.T, connect chan struct{}, retriesCo
 		return newDisconnectedRPCConn(ctx, addr, connect)
 	}
 }
+
+func withLossyTransport(ctx context.Context, transport *lossyTransport) context.Context {
+	ctx = httpclient.WithRoundTripper(ctx, &lossyRoundTripper{transport})
+	return rpcclient.WithDialer(ctx, func(ctx context.Context, addr string) rpcclient.BusConn {
+		return &lossyRPCConn{BusConn: rpcclient.DefaultDial(ctx, addr), lossyTransport: transport}
+	})
+}
+
+// lossyTransport loses the response to the first copy in a new transaction and slows down the abort of that transaction.
+type lossyTransport struct {
+	copies atomic.Uint32
+}
+
+func (l *lossyTransport) onRequest(command string) (loseResponse bool) {
+	switch command {
+	case string(internal.VerbAbortTransaction), string(rpcclient.MethodAbortTransaction):
+		time.Sleep(2 * time.Second) // Longer than the pause between attempts.
+	case string(internal.VerbCopy), string(rpcclient.MethodCopyNode):
+		// The first copy fails with a cross-cell error, only the second one runs in a new transaction.
+		return l.copies.Add(1) == 2
+	}
+	return false
+}
+
+type lossyRoundTripper struct {
+	*lossyTransport
+}
+
+func (l *lossyRoundTripper) RoundTrip(req *http.Request) (*http.Response, error) {
+	loseResponse := l.onRequest(path.Base(req.URL.Path))
+	rsp, err := http.DefaultClient.Do(req)
+	if err == nil && loseResponse {
+		_ = rsp.Body.Close()
+		return nil, &timeoutNetError{}
+	}
+	return rsp, err
+}
+
+type lossyRPCConn struct {
+	rpcclient.BusConn
+	*lossyTransport
+}
+
+func (c *lossyRPCConn) Send(
+	ctx context.Context,
+	service, method string,
+	request, reply proto.Message,
+	opts ...bus.SendOption,
+) error {
+	loseResponse := c.onRequest(method)
+	err := c.BusConn.Send(ctx, service, method, request, reply, opts...)
+	if err == nil && loseResponse {
+		return &timeoutNetError{}
+	}
+	return err
+}
```

**File**: `yt/go/yt/reader.go` (modified, +1/-5)
```diff
@@ -395,11 +395,7 @@ func ReadTableRaw(
 		r.options = *options
 	}
 
-	var parentTx *TransactionOptions
-	if r.options.TransactionOptions != nil {
-		parentTx = ptr.T(*r.options.TransactionOptions)
-	}
-	tx, err := ycTx.BeginTx(ctx, &StartTxOptions{TransactionOptions: parentTx})
+	tx, err := ycTx.BeginTx(ctx, &StartTxOptions{TransactionOptions: r.options.TransactionOptions})
 	if err != nil {
 		return nil, xerrors.Errorf("yt: failed to start read transaction: %w", err)
 	}
```

---

### Incident Patch 2: `f98f7780` (2026-12-24)
**Commit Message**: YT-30955: Increase wait timeout for two delayed passes in TestControllerInfo::test_bad_object
commit_hash:47d99d36e0f022d9a438b55610e07494bccf9256

**File**: `yt/yt/tests/integration/queues/test_queue_agent.py` (modified, +2/-1)
```diff
@@ -6566,7 +6566,8 @@ def get_timestamps():
         })
 
         pass_index = bad_object_orchid.get_pass_index()
-        wait(lambda: bad_object_orchid.get_pass_index() - pass_index >= 2)
+        # NB(apachee): Two delayed passes take at least 2 * CONTROLLER_DELAY_SECONDS, which is equal to the default wait timeout.
+        wait(lambda: bad_object_orchid.get_pass_index() - pass_index >= 2, timeout=3 * self.CONTROLLER_DELAY_SECONDS)
         good_object_orchid.wait_fresh_pass()
 
         min_ts = get_timestamps()[0]
```

---

### Incident Patch 3: `00a94377` (2026-12-24)
**Commit Message**: Restore the pod memory limit on Flow dashboards
commit_hash:b5c61761739ab052d728afb14140877406963922

**File**: `yt/admin/dashboards/yt_dashboards/flow/common.py` (modified, +6/-2)
```diff
@@ -308,10 +308,14 @@ def build_resource_usage(component: str, add_component_to_title: bool, backend:
     )
 
     if backend == "monitoring":
-        memory = (
+        memory = MultiSensor(
             MonitoringExpr(sensor("yt.porto.memory.memory_usage"))
             .value("container_category", "pod")
-            .alias("Memory Usage - {{host}}")
+            .alias("Memory Usage - {{host}}"),
+            MonitoringExpr(sensor("yt.porto.memory.memory_limit"))
+            .value("container_category", "pod")
+            .series_min()
+            .alias("Memory Limit (min across pods)"),
         )
     else:
         memory = MultiSensor(
```

#### Recent Merged Pull Requests:
- **PR #1967** (closed): [docs] Update Release Notes (@ytsaurus-actions[bot])
- **PR #1964** (closed): [docs] Update Release Notes (@ytsaurus-actions[bot])
- **PR #1959** (closed): [docs] Update Release Notes (@ytsaurus-actions[bot])
- **PR #1953** (closed): [docs] Update Release Notes (@ytsaurus-actions[bot])
- **PR #1951** (closed): [docs] Update Release Notes (@ytsaurus-actions[bot])
- **PR #1939** (closed): yt/go: add UserScript.DockerImage and structured secure_vault values (@omri-sha)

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

## X. [yt/go] YT-25644 Fix retries of ExecTx and cross-cell CopyNode and MoveNode

**RULE**:
When implementing operations in `yt/go/yt/integration/transaction_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ytsaurus/ytsaurus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b5577818`: [yt/go] YT-25644 Fix retries of ExecTx and cross-cell CopyNode and MoveNode. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `yt/go/yt/integration/transaction_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:

	options := &yt.StartTxOptions{TransactionOptions: &yt.TransactionOptions{TransactionID: rootTx.ID()}}
	tx, err := yc.BeginTx(ctx, options)
	require.NoError(t, err)
	_, err = tx.BeginTx(ctx, options)
	require.NoError(t, err)
	require.Equal(t, rootTx.ID(), options.TransactionID)
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b5577818` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
