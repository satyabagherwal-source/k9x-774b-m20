# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: ytsaurus-ytsaurus-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "ytsaurus-ytsaurus-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T17:12:24.553Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-ytsaurus-ytsaurus-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ytsaurus-ytsaurus-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T17:12:24.553Z`  
> **Learning ID**: `LEARN-EVO-ytsaurus-ytsaurus-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from ytsaurus-ytsaurus-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/ytsaurus-ytsaurus-learnings.md`  
> **Source**: github ([https://github.com/ytsaurus/ytsaurus](https://github.com/ytsaurus/ytsaurus))  
> **Source Version**: `8e47f2de`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T17:12:12.877Z  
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
> **Harvest Timestamp**: 2026-12-30T17:12:12.870Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `ytsaurus/ytsaurus`
- **Description**: YTsaurus is a scalable and fault-tolerant open-source big data platform.
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2335 stars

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

### Incident Patch 1: `5b7b7429` (2026-12-30)
**Commit Message**: YT-30940: Crash on unhandled exceptions in TFairThrottler::UpdateLimits.

If an exception derived from `std::exception` escapes the quota update logic, `TFairThrottler::UpdateLimits` now logs the error and aborts the process. Fiber cancellation still propagates normally. Previously, the leader could keep the lock without scheduling the next update, leaving all queues without new quota indefinitely.

Death tests cover a missing leader file and file descriptor exhaustion while listing buckets. A regression test verifies that the leader still distributes quota to other buckets when one bucket is unreadable and retries the skipped bucket on the next update.

* Changelog entry
Type: fix
Component: misc-server

Fixed an issue where an unhandled exception during a FairThrottler quota update could permanently stop quota distribution. The process now aborts so another process can take over as leader.
commit_hash:e4ace2d4dd62fe0b61a244d22fa031073a80543a

**File**: `yt/yt/core/concurrency/fair_throttler.cpp` (modified, +11/-0)
```diff
@@ -853,6 +853,17 @@ class TFairThrottler
     }
 
     void UpdateLimits(TInstant at)
+    {
+        try {
+            DoUpdateLimits(at);
+        } catch (const std::exception& ex) {
+            // A failed update can leave the leader holding the lock without ever distributing quota again.
+            YT_TLOG_FATAL("Failed to update fair throttler limits")
+                .With("Exception", ex.what());
+        }
+    }
+
+    void DoUpdateLimits(TInstant at)
     {
         auto guard = Guard(Lock_);
 
```

**File**: `yt/yt/core/concurrency/unittests/fair_throttler_ipc_ut.cpp` (modified, +139/-0)
```diff
@@ -1,16 +1,155 @@
 #include <yt/yt/core/test_framework/framework.h>
 
+#include <yt/yt/core/actions/invoker_detail.h>
+#include <yt/yt/core/actions/invoker_util.h>
+
+#include <yt/yt/core/concurrency/fair_throttler.h>
 #include <yt/yt/core/concurrency/fair_throttler_ipc.h>
+#include <yt/yt/core/concurrency/nonblocking_queue.h>
 
 #include <library/cpp/testing/common/env.h>
 
+#include <util/folder/tempdir.h>
+
+#include <algorithm>
+#include <vector>
+
+#include <sys/resource.h>
+
 namespace NYT::NConcurrency {
 namespace {
 
 ////////////////////////////////////////////////////////////////////////////////
 
 static const NLogging::TLogger Logger("Test");
 
+////////////////////////////////////////////////////////////////////////////////
+
+// Run each scheduled update on the test thread after setting up the failure.
+class TUpdateInvoker
+    : public TInvokerWrapper<false>
+{
+public:
+    TUpdateInvoker()
+        : TInvokerWrapper(GetSyncInvoker())
+    { }
+
+    using TInvokerWrapper::Invoke;
+
+    void Invoke(TClosure callback) override
+    {
+        Updates_.Enqueue(std::move(callback));
+    }
+
+    TClosure GetNextUpdate()
+    {
+        auto update = Updates_.Dequeue();
+        YT_VERIFY(update.BlockingWait(TDuration::Seconds(5)));
+        return update.GetOrCrash().Value();
+    }
+
+private:
+    TNonblockingQueue<TClosure> Updates_;
+};
+
+////////////////////////////////////////////////////////////////////////////////
+
+class TFairThrottlerIpcDeathTest
+    : public ::testing::Test
+{
+protected:
+    // The test subprocess is re-executed. Give the parent the same path so it can clean up after Fatal.
+    const TTempDir Directory_ = [] {
+        auto root = GetOutputPath();
+        root.MkDirs();
+        auto name = ::testing::UnitTest::GetInstance()->current_test_info()->name();
+        return TTempDir((root / Format("fair-throttler-%v", name)).GetPath());
+    }();
+    const std::string Path_ = std::string(Directory_.Name());
+    const TIntrusivePtr<TUpdateInvoker> Invoker_ = New<TUpdateInvoker>();
+
+    IFairThrottlerPtr Throttler_;
+
+    void SetUp() override
+    {
+        GTEST_FLAG_SET(death_test_style, "threadsafe");
+
+        auto config = New<TFairThrottlerConfig>();
+        config->IpcPath = Path_;
+        Throttler_ = CreateFairThrottler(std::move(config), Logger, NProfiling::TProfiler{}, Invoker_);
+    }
+};
+
+TEST_F(TFairThrottlerIpcDeathTest, MissingLeaderFile)
+{
+    EXPECT_DEATH({
+        (Directory_.Path() / "shared.v1").DeleteIfExists();
+        Invoker_->GetNextUpdate().Run();
+    }, "YT_LOG_FATAL.*Failed to update fair throttler limits.*can't open.*/shared[.]v1");
+}
+
+TEST_F(TFairThrottlerIpcDeathTest, DescriptorLimitWhileListingBuckets)
+{
+    EXPECT_DEATH({
+        Invoker_->GetNextUpdate().Run();
+        auto update = Invoker_->GetNextUpdate();
+
+        // The leader already holds both lock files. The next update needs a descriptor for opendir.
+        rlimit limit = {};
+        YT_VERIFY(::setrlimit(RLIMIT_NOFILE, &limit) == 0);
+        update();
+    }, "YT_LOG_FATAL.*Failed to update fair throttler limits.*opendir.*/buckets[.]v1");
+}
+
+TEST_F(TFairThrottlerIpcDeathTest, RetryUnreadableBucketOnNextUpdate)
+{
+    auto owner = CreateFairThrottlerFileIpc(Path_, Logger);
+    auto directory = Directory_.Path() / "buckets.v1";
+
+    auto first = owner->CreateBucket();
+    TVector<TString> firstFiles;
+    directory.ListNames(firstFiles);
+
+    auto second = owner->CreateBucket();
+    TVector<TString> lockNames;
+    directory.ListNames(lockNames);
+    std::erase_if(lockNames, [] (const auto& name) { return !name.EndsWith(".lock"); });
+    ASSERT_EQ(2u, lockNames.size());
+
+    for (auto* state : {first->GetState(), second->GetState()}) {
+        state->Weight = 1;
+        state->Limit = -1;
+        state->Demand = 1;
+    }
+
+    // The scan order is unspecified. Make each bucket unreadable in turn without moving the data files.
+    for (const auto& name : lockNames) {
+        auto* unreadable = first->GetState();
+        auto* healthy = second->GetState();
+        if (std::ranges::find(firstFiles, name) == firstFiles.end()) {
+            std::swap(unreadable, healthy);
+        }
+
+        // Opening a directory for writing fails with EISDIR.
+        auto lockPath = directory / name;
+        auto savedLock = Directory_.Path() / "saved.lock";
+        lockPath.RenameTo(savedLock);
+        lockPath.MkDir();
+
+        Invoker_->GetNextUpdate().Run();
+        EXPECT_EQ(0, unreadable->InFlow.exchange(0));
+        EXPECT_GT(healthy->InFlow.exchange(0), 0);
+
+        lockPath.DeleteIfExists();
+        savedLock.RenameTo(lockPath);
+        Invoker_->GetNextUpdate().Run();
+        EXPECT_GT(unreadable->InFlow.exchange(0), 0);
+        EXPECT_GT(healthy->InFlow.exchange(0), 0);
+    }
+}
+
+////////////////////////////////////////////////////////////////////////////////
+
 TEST(TFairThrottlerIpcTest, ShareBuckets)

```

---

### Incident Patch 2: `9d4963c8` (2026-12-30)
**Commit Message**: Fix mixed atomic and plain accesses in TOneOneQueue

### Why this change is needed

`CompleteWrite` read `chunk->Count` directly while a `std::atomic_ref` to the same object was alive. Moving the read before the producer creates its reference would not fix the problem: the consumer could still hold an `atomic_ref` to `Count`. The [C++ standard](https://eel.is/c++draft/atomics.ref.generic.general#3) requires all accesses to go through `atomic_ref` while any such reference exists.

### Changes

- Use `std::atomic` for both `Count` and `Next`. This removes the need for a custom `atomic_ref` fallback on older standard libraries.
- The single producer loads `Count` once with `memory_order_relaxed`. `PrepareWrite` returns a slot containing the chunk pointer and index. After constructing the element and, for `TManyOneQueue`, writing its tag, `Publish` stores `index + 1` with `memory_order_release`. This avoids a second load and an atomic read-modify-write operation.
- The consumer caches the number of published entries observed by an acquire load. It refreshes that count only when it has consumed those entries or moved to the next chunk, reducing traffic on the shared cache line.

### Tes

**File**: `library/cpp/threading/chunk_queue/queue.h` (modified, +50/-187)
```diff
@@ -14,10 +14,6 @@
 #include <type_traits>
 #include <utility>
 
-#if defined(_MSC_VER) && !defined(__clang__)
-    #include <intrin.h>
-#endif
-
 namespace NThreading {
     ////////////////////////////////////////////////////////////////////////////////
     // Platform helpers
@@ -127,143 +123,13 @@ namespace NThreading {
 
         using TChunkPool = std::conditional_t<MaxSpareChunks == 1, TSingleChunkPool, TChunkRingPool<MaxSpareChunks>>;
 
-        // std::atomic_ref, or a minimal fallback for toolchains whose STL
-        // lacks it (e.g. CUDA builds with old libc++)
-#if defined(__cpp_lib_atomic_ref) && __cpp_lib_atomic_ref >= 201806L
-        template <typename TT>
-        using TAtomicRef = std::atomic_ref<TT>;
-#else
-        template <typename TT>
-        class TAtomicRef {
-            static_assert(std::is_trivially_copyable<TT>::value, "TAtomicRef requires a trivially copyable type");
-            static_assert(std::atomic<TT>::is_always_lock_free, "TAtomicRef requires a lock-free std::atomic<TT>");
-            static_assert(
-                !std::is_const<TT>::value && !std::is_volatile<TT>::value,
-                "TAtomicRef cannot be used with cv-qualified types");
-            static_assert(alignof(TT) == sizeof(TT), "TT must have natural alignment");
-            static_assert(
-                (sizeof(TT) == 1) || (sizeof(TT) == 2) || (sizeof(TT) == 4) || (sizeof(TT) == 8),
-                "sizeof(TT) different from 1, 2, 4 or 8 is not supported");
-    #if !defined(_MSC_VER) || defined(__clang__)
-            static_assert(static_cast<int>(std::memory_order_release) == __ATOMIC_RELEASE);
-            static_assert(static_cast<int>(std::memory_order_acquire) == __ATOMIC_ACQUIRE);
-            static_assert(static_cast<int>(std::memory_order_relaxed) == __ATOMIC_RELAXED);
-    #endif
-
-        public:
-            explicit TAtomicRef(TT& obj) noexcept
-                : Obj_(&obj)
-            {
-                Y_ASSERT(reinterpret_cast<uintptr_t>(Obj_) % alignof(TT) == 0);
-            }
-
-            TT load(std::memory_order order) const noexcept {
-    #if defined(_MSC_VER) && !defined(__clang__)
-                Y_ABORT_IF(
-                    order == std::memory_order_acq_rel || order == std::memory_order_release,
-                    "load: Invalid memory order");
-
-                if (order == std::memory_order_seq_cst) {
-                    if constexpr (sizeof(TT) == 1) {
-                        return (TT)_InterlockedCompareExchange8((volatile char*)Obj_, 0, 0);
-                    } else if constexpr (sizeof(TT) == 2) {
-                        return (TT)_InterlockedCompareExchange16((volatile short*)Obj_, 0, 0);
-                    } else if constexpr (sizeof(TT) == 4) {
-                        return (TT)_InterlockedCompareExchange((volatile long*)Obj_, 0, 0);
-                    } else if constexpr (sizeof(TT) == 8) {
-                        return (TT)_InterlockedCompareExchange64((volatile __int64*)Obj_, 0, 0);
-                    }
-                }
-
-        #if defined(_M_ARM64)
-                if (order == std::memory_order_relaxed) {
-                    // Plain load is atomic if aligned and size ≤ 8
-                    return *(volatile TT*)Obj_;
-                } else if (order == std::memory_order_acquire || order == std::memory_order_consume) {
-                    if constexpr (sizeof(TT) == 1) {
-                        return (TT)_InterlockedCompareExchange8_acq((volatile char*)Obj_, 0, 0);
-                    } else if constexpr (sizeof(TT) == 2) {
-                        return (TT)_InterlockedCompareExchange16_acq((volatile short*)Obj_, 0, 0);
-                    } else if constexpr (sizeof(TT) == 4) {
-                        return (TT)_InterlockedCompareExchange_acq((volatile long*)Obj_, 0, 0);
-                    } else if constexpr (sizeof(TT) == 8) {
-                        return (TT)_InterlockedCompareExchange64_acq((volatile __int64*)Obj_, 0, 0);
-                    }
-                }
-                Y_UNREACHABLE();
-        #else // x86_64
-                std::atomic_signal_fence(std::memory_order_seq_cst);
-                TT val = *(volatile TT*)Obj_;
-                std::atomic_signal_fence(std::memory_order_seq_cst);
-                return val;
-        #endif
-
-    #else
-                return __atomic_load_n(Obj_, static_cast<int>(order));
-    #endif
-            }
-
-            void store(TT desired, std::memory_order order) noexcept {
-    #if defined(_MSC_VER) && !defined(__clang__)
-                Y_ABORT_IF(
-                    order == std::memory_order_acq_rel || order == std::memory_order_consume || order == std::memory_order_acquire,
-                    "store: Invalid memory order");
-
-                if (order == std::memory_order_seq_cst) {
-                    if constexpr (sizeof(TT) == 1) {
-                        _InterlockedExchange8((char volatile*)Obj_, (char)desired);
-  
```

---

### Incident Patch 3: `39354505` (2026-12-30)
**Commit Message**: Give YT Flow lambda files new names on each spec build

The static pipeline spec references lambda files by name. Reusing the same names can leave the spec unchanged even when the lambda code changes.

Rebuilding a spec that includes lambdas now gives the lambda files new names even if the SQL stays the same. Restarting workers with the existing spec preserves the names.

By default, the YQL gateway generates one UUID per spec build and appends it to every lambda file name. The spec and the computation pattern resources use the resulting names. The corresponding files have the same names with `.yqls` appended.

SQL tests that compare the spec with reference output use the internal gateway setting `_LambdaFileNameSuffix`. An empty value preserves the original file names. One test sets the suffix to `"test"` to check that the spec and its computation pattern resources use the same names. Unit tests check that rebuilding the spec generates a new UUID by default.

* Changelog entry
* Type: feature
* Component: flow

Unicalize YQL lambda file names as mentioned in spec in order to make spec version reflect actual program version
commit_hash:bb445c05102eb98683dc162f793673b8973596ed

**File**: `yt/yql/providers/ytflow/gateway/ut/yql_ytflow_pipeline_spec_ut.cpp` (modified, +112/-7)
```diff
@@ -40,6 +40,8 @@
 
 #include <google/protobuf/any.pb.h>
 
+#include <util/generic/guid.h>
+
 #include <utility>
 
 namespace NYql::NYtflow::NPrivate {
@@ -302,7 +304,7 @@ class TPipelineStreamsTest : public testing::Test {
             .Done().Ptr();
     }
 
-    NYT::NFlow::TPipelineSpecPtr BuildSpec(TExprNode::TListType roots)
+    TBuildPipelineSpecResult BuildSpecWithFiles(TExprNode::TListType roots)
     {
         TTypeAnnotationContext types;
         types.RuntimeSettings = MakeRuntimeSettings();
@@ -329,13 +331,16 @@ class TPipelineStreamsTest : public testing::Test {
         TUserDataTable userDataBlocks;
         TBuildPipelineSpecContext buildCtx(prepareCtx, computationCounters, registry.Get(), userDataBlocks, {});
 
-        auto spec = BuildPipelineSpec(
+        auto result = BuildPipelineSpec(
             Ctx_.NewList(Pos_, std::move(roots)),
-            buildCtx).PipelineSpec;
-
-        spec->Postprocess();
+            buildCtx);
+        result.PipelineSpec->Postprocess();
+        return result;
+    }
 
-        return spec;
+    NYT::NFlow::TPipelineSpecPtr BuildSpec(TExprNode::TListType roots)
+    {
+        return BuildSpecWithFiles(std::move(roots)).PipelineSpec;
     }
 
     TString BuildSpecError(TExprNode::TListType roots)
@@ -917,6 +922,106 @@ TEST_F(TPipelineStreamsTest, SharedOutputCreatesOneStreamForTwoConsumers)
     AssertSharedStream(BuildSpec({first, second}));
 }
 
+TEST_F(TPipelineStreamsTest, LambdaFilesShareOneTagPerDeployment)
+{
+    auto source = MakeSourceMap("primary", "//tmp/consumer");
+    auto session = MakeSession(MakeOutput(source));
+    auto sink = MakeQueueSink(MakeOutput(session), "primary", "");
+    auto first = BuildSpecWithFiles({sink});
+    auto second = BuildSpecWithFiles({sink});
+
+    ASSERT_EQ(2u, first.PipelineSpec->Computations.size());
+    ASSERT_EQ(6u, first.Files.size());
+    THashSet<TString> files;
+    for (const auto& file : first.Files) {
+        EXPECT_TRUE(files.insert(file.Name).second);
+    }
+
+    TString tag;
+    for (const auto& [id, computation] : first.PipelineSpec->Computations) {
+        const auto it = second.PipelineSpec->Computations.find(id);
+        ASSERT_NE(second.PipelineSpec->Computations.end(), it) << id.Underlying();
+        const auto& next = it->second;
+        for (const auto* key : {"lambda_file", "update_state_lambda_file", "postprocess_lambda_file"}) {
+            auto node = computation->Parameters->FindChild(key);
+            if (!node) {
+                continue;
+            }
+
+            const auto name = node->GetValue<TString>();
+            EXPECT_NE(name, next->Parameters->GetChildValueOrThrow<TString>(key));
+            EXPECT_EQ(1u, files.erase(name));
+            EXPECT_EQ(1u, files.erase(name + ".yqls"));
+            const auto suffix = TStringBuf(name).RAfter('.');
+            if (tag.empty()) {
+                TGUID uuid;
+                ASSERT_TRUE(GetUuid(suffix, uuid));
+                tag = suffix;
+            }
+            EXPECT_EQ(tag, suffix);
+        }
+    }
+    EXPECT_TRUE(files.empty());
+}
+
+TEST_F(TPipelineStreamsTest, LambdaFileNameSuffixCanBeFixedOrEmpty)
+{
+    for (const TString& suffix : {TString("test_1-a"), TString()}) {
+        SCOPED_TRACE(suffix);
+        TYtflowGatewayConfig config;
+        auto* setting = config.AddDefaultSettings();
+        setting->SetName("_LambdaFileNameSuffix");
+        setting->SetValue(suffix);
+        Configuration_->Init(config);
+
+        auto result = BuildSpecWithFiles({MakeSourceMap()});
+        const TString expected = suffix.empty()
+            ? "computation_YtflowSourceMap_0_lambda"
+            : "computation_YtflowSourceMap_0_lambda.test_1-a";
+        ASSERT_EQ(2u, result.Files.size());
+        EXPECT_EQ(result.Files[0].Name, expected);
+        EXPECT_EQ(result.Files[1].Name, expected + ".yqls");
+        ASSERT_EQ(1u, result.PipelineSpec->Computations.size());
+        const auto& parameters = result.PipelineSpec->Computations.begin()->second->Parameters;
+        EXPECT_EQ(parameters->GetChildValueOrThrow<TString>("lambda_file"), expected);
+    }
+}
+
+TEST_F(TPipelineStreamsTest, RejectsInvalidLambdaFileNameSuffix)
+{
+    for (const TString& suffix : {TString("../file"), TString("a/b"), TString(37, 'x')}) {
+        SCOPED_TRACE(suffix);
+        EXPECT_FALSE(Configuration_->Dispatch(
+            NCommon::ALL_CLUSTERS,
+            "_LambdaFileNameSuffix",
+            suffix,
+            NCommon::ISettingDispatcher::EStage::CONFIG,
+            [] (const TString&, bool) {
+                return false;
+            }));
+    }
+}
+
+TEST_F(TPipelineStreamsTest, LongComputationPrefixFitsInLambdaFileNames)
+{
+    auto source = WithSourcePrefix(MakeSourceMap(), TString(220, 'x'));
+    auto result = BuildSpecWithFiles({source});
+    ASSERT_EQ(2u, result.Files.size());
+    ASSERT_EQ(1u, result.PipelineSpec->Computations.size());
+    const auto& parameters = result.Pipeline
```

**File**: `yt/yql/providers/ytflow/gateway/yql_ytflow_pipeline_spec.cpp` (modified, +26/-3)
```diff
@@ -35,6 +35,7 @@
 #include <yt/yql/providers/ytflow/job/yql_ytflow_source_transformer.h>
 
 #include <util/generic/algorithm.h>
+#include <util/generic/guid.h>
 #include <util/generic/queue.h>
 #include <util/generic/yexception.h>
 #include <util/stream/str.h>
@@ -64,6 +65,17 @@ constexpr const char* FunctionRegistryResourceClassName =
 constexpr int ComputationPatternResourceRecipeVersion = 1;
 constexpr int FunctionRegistryResourceRecipeVersion = 1;
 
+TString MakeLambdaFileNameSuffix(const TYtflowSettings& settings)
+{
+    if (auto suffix = settings._LambdaFileNameSuffix.Get()) {
+        return suffix->empty() ? TString() : "." + *suffix;
+    }
+
+    // The static spec references files by name. Give each build its own suffix
+    // so even a redeploy of the same SQL changes the spec.
+    return "." + TGUID::Create().AsUuidString();
+}
+
 TString PrettyPrintLambda(
     const TExprNode& lambdaNode,
     TExprContext& ctx)
@@ -86,7 +98,7 @@ TString PrettyPrintLambda(
 
 void AddLambdaFiles(
     TStringBuf parameterName,
-    const TString& fileName,
+    const TString& baseName,
     TCoLambda lambda,
     const TVector<TLambdaArgument>& arguments,
     TYtflowLambdaBuilder& lambdaBuilder,
@@ -102,8 +114,18 @@ void AddLambdaFiles(
         ctx.RunOptions.Types()->LangVer,
         ctx.RunOptions.Types()->RuntimeSettings);
 
+    constexpr TStringBuf SourceFileExtension = ".yqls";
+    constexpr size_t MaxFileNameLength = 255;
+
+    // Both files must fit the sandbox file name limit, including the source extension.
+    auto fileName = baseName + ctx.LambdaFileNameSuffix;
+    if (fileName.size() + SourceFileExtension.size() > MaxFileNameLength) {
+        fileName = TStringBuilder() << "lambda_" << ctx.Files.size() << ctx.LambdaFileNameSuffix;
+    }
+
     computationSpec->Parameters->AddChild(
-        parameterName, NYT::NYTree::ConvertToNode(fileName));
+        parameterName,
+        NYT::NYTree::ConvertToNode(fileName));
 
     ctx.Files.push_back({
         .Name = fileName,
@@ -112,7 +134,7 @@ void AddLambdaFiles(
     });
 
     ctx.Files.push_back({
-        .Name = fileName + ".yqls",
+        .Name = fileName + SourceFileExtension,
         .Content = PrettyPrintLambda(lambda.Ref(), ctx.ExprContext),
         .Disposition = EFileDisposition::InlineData
     });
@@ -1476,6 +1498,7 @@ TBuildPipelineSpecContext::TBuildPipelineSpecContext(
     , EnableComputationPatternResources(
         prepareCtx.RunOptions.Config()->GetEnableComputationPatternResources())
     , OptLLVM(prepareCtx.RunOptions.Types()->OptLLVM.GetOrElse(TString()))
+    , LambdaFileNameSuffix(NPrivate::MakeLambdaFileNameSuffix(*prepareCtx.RunOptions.Config()))
 { }
 
 TBuildPipelineSpecResult BuildPipelineSpec(
```

**File**: `yt/yql/providers/ytflow/gateway/yql_ytflow_pipeline_spec.h` (modified, +1/-0)
```diff
@@ -49,6 +49,7 @@ struct TBuildPipelineSpecContext: public NPrepare::TContext
     THashMap<TString, TString> SecureParams;
     bool EnableComputationPatternResources;
     const TString OptLLVM;
+    const TString LambdaFileNameSuffix;
     TVector<TFile> Files;
     THashMap<TString, ui32> StreamCounters;
     // Intermediate streams use (operation, output index); persistent streams use (source/sink, 0).
```

**File**: `yt/yql/providers/ytflow/provider/yql_ytflow_configuration.cpp` (modified, +17/-0)
```diff
@@ -5,6 +5,10 @@
 #include <yql/essentials/ast/yql_expr.h>
 #include <yql/essentials/utils/yql_panic.h>
 
+#include <util/generic/algorithm.h>
+#include <util/generic/yexception.h>
+
+#include <util/string/ascii.h>
 #include <util/string/cast.h>
 #include <util/string/join.h>
 #include <util/string/split.h>
@@ -397,6 +401,19 @@ TYtflowConfiguration::TYtflowConfiguration()
     REGISTER_SETTING(*this, _ResultCleanupBackoffMultiplier);
     REGISTER_SETTING(*this, _ResultCleanupBackoffJitter);
 
+    REGISTER_SETTING(*this, _LambdaFileNameSuffix)
+        .Validator([] (const TYtflowSettings&, const TString&, const TString& value) {
+            // Limit test suffixes to the length of the default UUID.
+            constexpr size_t MaxSuffixLength = 36;
+            const auto isValidChar = [] (char c) {
+                return IsAsciiAlnum(c) || c == '-' || c == '_';
+            };
+
+            if (value.size() > MaxSuffixLength || !AllOf(value, isValidChar)) {
+                ythrow yexception() << "Expected at most " << MaxSuffixLength
+                    << " ASCII letters, digits, hyphens or underscores";
+            }
+        });
     REGISTER_SETTING(*this, _DumpPipelineSpecToDirectory);
 }
 
```

**File**: `yt/yql/providers/ytflow/provider/yql_ytflow_configuration.h` (modified, +2/-0)
```diff
@@ -184,6 +184,8 @@ struct TYtflowSettings
     NCommon::TConfSetting<TDuration, Static> _ResultCleanupBackoffMax;
     NCommon::TConfSetting<double, Static> _ResultCleanupBackoffMultiplier;
     NCommon::TConfSetting<double, Static> _ResultCleanupBackoffJitter;
+    // Tests can fix the suffix or set it to an empty string to keep the original file names.
+    NCommon::TConfSetting<TString, Static> _LambdaFileNameSuffix;
     NCommon::TConfSetting<TString, Static> _DumpPipelineSpecToDirectory;
 
 public:
```

**File**: `yt/yql/tests/sql/runners/ytflow_interaction.py` (modified, +5/-0)
```diff
@@ -225,6 +225,11 @@ def build_extra_gateway_config(yt):
         Value: "%s"
     }
 
+    DefaultSettings {
+        Name: "_LambdaFileNameSuffix"
+        Value: ""
+    }
+
     DefaultSettings {
         Name: "_DumpPipelineSpecToDirectory"
         Value: "%s"
```

**File**: `yt/yql/tests/sql/suites/ytflow/computation_pattern_source_map-enabled.cfg` (modified, +1/-0)
```diff
@@ -4,5 +4,6 @@ providers ytflow
 file custom_string_udf.so yql/essentials/udfs/common/string/libstring_udf.so
 file file.txt file.txt
 res ../ytflow_logs/pipeline_spec.yson
+gateway_cfg_patch fixed_lambda_file_suffix.conf
 pragma Ytflow.EnableComputationPatternResources = "true"
 
```

**File**: `yt/yql/tests/sql/suites/ytflow/fixed_lambda_file_suffix.conf` (added, +6/-0)
```diff
@@ -0,0 +1,6 @@
+Ytflow {
+    DefaultSettings {
+        Name: "_LambdaFileNameSuffix"
+        Value: "test"
+    }
+}
```

#### Recent Merged Pull Requests:
- **PR #1973** (closed): [docs] Update Release Notes (@ytsaurus-actions[bot])
- **PR #1969** (closed): [docs] Update Release Notes (@ytsaurus-actions[bot])
- **PR #1967** (closed): [docs] Update Release Notes (@ytsaurus-actions[bot])
- **PR #1964** (closed): [docs] Update Release Notes (@ytsaurus-actions[bot])
- **PR #1959** (closed): [docs] Update Release Notes (@ytsaurus-actions[bot])
- **PR #1958** (closed): Document HTTP proxy protocol for user impersonation and update command get_current_user (closes #1720) (@AbhijitK20)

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

## X. YT-30940: Crash on unhandled exceptions in TFairThrottler::UpdateLimits.

**RULE**:
When implementing operations in `yt/yt/core/concurrency/fair_throttler.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ytsaurus/ytsaurus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5b7b7429`: YT-30940: Crash on unhandled exceptions in TFairThrottler::UpdateLimits.. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `yt/yt/core/concurrency/fair_throttler.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
    {
        try {
            DoUpdateLimits(at);
        } catch (const std::exception& ex) {
            // A failed update can leave the leader holding the lock without ever distributing quota again.
            YT_TLOG_FATAL("Failed to update fair throttler limits")
                .With("Exception", ex.what());
        }
    }

    void DoUpdateLimits(TInstant at)
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5b7b7429` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
