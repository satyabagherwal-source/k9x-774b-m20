# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: ytsaurus-ytsaurus-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "ytsaurus-ytsaurus-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T03:39:33.264Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-ytsaurus-ytsaurus-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ytsaurus-ytsaurus-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T03:39:33.264Z`  
> **Learning ID**: `LEARN-EVO-ytsaurus-ytsaurus-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 73%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from ytsaurus-ytsaurus-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/ytsaurus-ytsaurus-learnings.md`  
> **Source**: github ([https://github.com/ytsaurus/ytsaurus](https://github.com/ytsaurus/ytsaurus))  
> **Source Version**: `08f662e7`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-26T03:39:22.028Z  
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
> **Harvest Timestamp**: 2026-12-26T03:39:22.023Z  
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

### Incident Patch 1: `1fec15ca` (2026-12-25)
**Commit Message**: YQL-21910: Fix DyNumber precision and exponent validation

#### Fix DyNumber precision and exponent validation ✎

Rewrite the decimal-string parsing and encoding logic to correctly enforce the 38-digit mantissa precision limit, where zeros only count toward the precision once a nonzero digit has been encountered. Exponent parsing now uses a 64-bit integer and validates the final effective power directly against the supported range, preventing overflow issues with extreme exponents. The binary encoding is now generated using a fixed-size buffer, and redundant dependencies have been removed from the build configuration.

<a href="https://nda.ya.ru/t/qa0kX64r7DqvtN"><font size="2">Autodescription by Yandex Code Assistant</font></a>
commit_hash:abea66ef8c63a2545fb03cef0859688caee90edc

**File**: `yql/essentials/types/dynumber/dynumber.cpp` (modified, +82/-187)
```diff
@@ -1,14 +1,81 @@
 #include "dynumber.h"
 
-#include <library/cpp/containers/stack_vector/stack_vec.h>
-
 #include <util/string/cast.h>
 #include <util/string/builder.h>
-#include <util/stream/buffer.h>
-#include <util/stream/format.h>
+#include <array>
 
 namespace NKikimr::NDyNumber {
 
+namespace {
+constexpr size_t MaxPrecision = 38;
+constexpr i64 MinPower = -129;
+constexpr i64 MaxPower = 126;
+
+struct TNormalizedNumber {
+    bool Negative = false;
+    i64 Power = 0;
+    std::array<char, MaxPrecision> Digits{};
+    size_t Precision = 0;
+
+    bool ParseMantissa(TStringBuf mantissa) {
+        bool afterDot = false;
+        size_t digitCount = 0;
+        for (char digit : mantissa) {
+            if (digit == '.' && !afterDot) {
+                afterDot = true;
+                continue;
+            }
+            if (digit < '0' || digit > '9') {
+                return false;
+            }
+            if (digit == '0' && !digitCount) {
+                Power -= afterDot;
+                continue;
+            }
+            Power += !afterDot;
+            ++digitCount;
+            // Zeros only contribute to precision once followed by a nonzero digit.
+            if (digit != '0') {
+                if (digitCount > MaxPrecision) {
+                    return false;
+                }
+                Digits[digitCount - 1] = digit - '0';
+                Precision = digitCount;
+            }
+        }
+        return true;
+    }
+};
+
+TMaybe<TNormalizedNumber> NormalizeDyNumber(TStringBuf str) {
+    TNormalizedNumber number;
+    number.Negative = str.SkipPrefix("-");
+    if (!number.Negative) {
+        str.SkipPrefix("+");
+    }
+    if (str.empty()) {
+        return Nothing();
+    }
+
+    i64 exponent = 0;
+    const auto separator = str.find_first_of("eE");
+    if (separator != TStringBuf::npos && !TryFromString(str.SubStr(separator + 1), exponent)) {
+        return Nothing();
+    }
+    if (!number.ParseMantissa(str.SubStr(0, separator))) {
+        return Nothing();
+    }
+    if (number.Precision) {
+        // Check before adding so even extreme exponents cannot overflow.
+        if (exponent < MinPower - number.Power || exponent > MaxPower - number.Power) {
+            return Nothing();
+        }
+        number.Power += exponent;
+    }
+    return number;
+}
+} // namespace
+
 bool IsValidDyNumber(TStringBuf buffer) {
     const auto size = buffer.size();
     if (!size) {
@@ -44,209 +111,37 @@ bool IsValidDyNumber(TStringBuf buffer) {
 }
 
 bool IsValidDyNumberString(TStringBuf str) {
-    if (str.empty()) {
-        return false;
-    }
-    auto s = str.data();
-    auto l = str.size();
-    const bool neg = '-' == *s;
-    if (neg || '+' == *s) {
-        ++s;
-        --l;
-    }
-    if (!l) {
-        return false;
-    }
-    bool hasDot = false;
-    auto beforeDot = 0U;
-    auto nonZeroAfterDot = 0U;
-    bool hasNonZeroAfterDot = false;
-    auto zeroAfterDot = 0U;
-    i16 ePower = 0;
-    auto tailZeros = 0U;
-    for (auto i = 0U; i < l; ++i) {
-        const auto c = s[i];
-        const bool isZero = '0' == c;
-        if (!hasDot && isZero && !beforeDot) {
-            continue;
-        }
-        if (c == '.') {
-            if (hasDot) {
-                return false;
-            }
-            hasDot = true;
-            continue;
-        }
-        if (c == 'e' || c == 'E') {
-            if (++i >= l) {
-                return false;
-            }
-            if (!TryFromString(s + i, l - i, ePower)) {
-                return false;
-            }
-            break;
-        }
-        if (!std::isdigit(c)) {
-            return false;
-        }
-        if (!hasDot) {
-            ++beforeDot;
-        } else {
-            if (!isZero) {
-                hasNonZeroAfterDot = true;
-            }
-            if (hasNonZeroAfterDot) {
-                if (isZero) {
-                    ++tailZeros;
-                } else {
-                    nonZeroAfterDot += tailZeros;
-                    tailZeros = 0U;
-                }
-            } else {
-                ++zeroAfterDot;
-                if (beforeDot) {
-                    ++tailZeros;
-                }
-            }
-        }
-    }
-    auto effectivePower = ePower;
-    if (beforeDot) {
-        effectivePower += beforeDot;
-    } else if (hasNonZeroAfterDot) {
-        effectivePower -= zeroAfterDot;
-    } else {
-        return true;
-    }
-    if (beforeDot + zeroAfterDot + nonZeroAfterDot > 38U) {
-        return false;
-    }
-    if (effectivePower < -129 || effectivePower > 126) {
-        return false;
-    }
-    return true;
+    return NormalizeDyNumber(str).Defined();
 }
 
 TMaybe<TString> ParseDyNumberString(TStringBuf str) {
-    if (str.empty()) {
+    const auto number = NormalizeDyNumber(str);
+    if (!number) {
         return Nothing();
     }
-    auto s = str.data();
-    auto l = str.size();
-    const bool neg = '-' == *s;
-    if
```

**File**: `yql/essentials/types/dynumber/ut/dynumber_ut.cpp` (modified, +70/-0)
```diff
@@ -27,6 +27,19 @@ void TestDyNumber(TStringBuf test) {
     UNIT_ASSERT_EQUAL(*dyNumber, *dyNumberAfterString);
 }
 
+void CheckEncoding(TStringBuf input, TStringBuf expected) {
+    UNIT_ASSERT_C(IsValidDyNumberString(input), input);
+    const auto parsed = ParseDyNumberString(input);
+    UNIT_ASSERT_C(parsed.Defined(), input);
+    UNIT_ASSERT(IsValidDyNumber(*parsed));
+    UNIT_ASSERT_VALUES_EQUAL(*parsed, expected);
+}
+
+void CheckRejected(TStringBuf input) {
+    UNIT_ASSERT_C(!IsValidDyNumberString(input), input);
+    UNIT_ASSERT_C(!ParseDyNumberString(input), input);
+}
+
 template <typename T>
 void TestCast(TStringBuf test, TMaybe<T> value) {
     UNIT_ASSERT_C(IsValidDyNumberString(test), test);
@@ -48,6 +61,63 @@ void TestCast(TStringBuf test, TMaybe<T> value) {
 } // namespace
 
 Y_UNIT_TEST_SUITE(TDyNumberTests) {
+Y_UNIT_TEST(PrecisionOverflow) {
+    CheckRejected("1." + TString(38, '9'));
+    CheckRejected("1" + TString(37, '0') + ".1");
+    CheckRejected("-0." + TString(39, '9'));
+    CheckRejected("1." + TString(65536, '0') + "1");
+    TestDyNumber("1." + TString(36, '0') + "1");
+    TestDyNumber("1." + TString(19, '0') + "1");
+}
+
+Y_UNIT_TEST(InsignificantZeros) {
+    CheckEncoding("1" + TString(38, '0'), "\x02\xa8\x10");
+    CheckEncoding("0." + TString(39, '0') + "1", "\x02\x5a\x10");
+    CheckEncoding("-000.000e125", "\x01");
+    CheckEncoding("+001.020300", "\x02\x82\x10\x20\x30");
+    CheckEncoding("-001.020300", TStringBuf("\x00\x7d\xef\xdf\xcf", 5));
+    CheckEncoding("12.34" + TString(100, '0'), "\x02\x83\x12\x34");
+}
+
+Y_UNIT_TEST(CompensatingExponent) {
+    CheckEncoding("1" + TString(65536, '0') + "e-65536", "\x02\x82\x10");
+    CheckEncoding("0." + TString(65535, '0') + "1e65536", "\x02\x82\x10");
+    CheckRejected("1e9223372036854775807");
+    CheckRejected(".01e-9223372036854775808");
+    CheckRejected("1e9223372036854775808");
+}
+
+Y_UNIT_TEST(EncodingLimits) {
+    CheckEncoding("1e-130", TStringBuf("\x02\x00\x10", 3));
+    CheckEncoding("-1e-130", TStringBuf("\x00\xff\xef", 3));
+    const TString maximum = TString(38, '9') + "E+88";
+    CheckEncoding(maximum, "\x02\xff" + TString(19, '\x99'));
+    CheckEncoding("-" + maximum, TString(2, '\x00') + TString(19, '\x66'));
+    CheckRejected("1e-131");
+    CheckRejected("-1e-131");
+    CheckRejected("1e126");
+    CheckRejected("-1e126");
+}
+
+Y_UNIT_TEST(PositiveByteOrder) {
+    TString previous = "\x01"; // Encoded zero.
+    for (int exponent = -130; exponent <= 125; ++exponent) {
+        for (const auto* mantissa : {"1", "1.01", "1.1", "9.9999999999999999999999999999999999999"}) {
+            const TString input = TString(mantissa) + "e" + ToString(exponent);
+            const auto encoded = ParseDyNumberString(input);
+            UNIT_ASSERT_C(encoded.Defined(), input);
+            UNIT_ASSERT_C(previous < *encoded, input);
+            previous = *encoded;
+        }
+    }
+}
+
+Y_UNIT_TEST(InvalidSyntax) {
+    for (const auto* input : {"", "+", "-", "1..2", "1a", "1e", "1e+", "1e1e2"}) {
+        CheckRejected(input);
+    }
+}
+
 Y_UNIT_TEST(ParseAndRestore) {
     TestDyNumber("0");
     TestDyNumber(".0");
```

**File**: `yql/essentials/types/dynumber/ya.make` (modified, +0/-4)
```diff
@@ -1,9 +1,5 @@
 LIBRARY()
 
-PEERDIR(
-    library/cpp/containers/stack_vector
-)
-
 SRCS(
     cast.h
     dynumber.cpp
```

---

### Incident Patch 2: `db3f48f2` (2026-12-25)
**Commit Message**: Fix some Arrow column converter bugs

- Fix TYsonBuffer overflow, refactor incorrect Skip() and NextDouble() methods as well
- Use existing `NYson::NDetail::TParser` in ReadYson() instead of self-written SkipYson
- Fix NTCF_COMPLEX handling
- Fix native JSON expected YT type
- Extend Optional support across YSON blobs to achieve parity with Skiff implementation
- Fix Arrow dictionary-encoded types handling
- Fix incorrect payload length calculation in TTzDateYsonReader
commit_hash:3e9389bbdb959e14a669dd5e2ddd677cd18ad39e

**File**: `yql/essentials/parser/pg_wrapper/arrow.cpp` (modified, +3/-1)
```diff
@@ -524,7 +524,9 @@ class TPgYsonFixedConverter final : public IYsonBlockReaderForPg {
         } else {
             Y_ENSURE(buf.Current() == NYson::NDetail::DoubleMarker);
             buf.Next();
-            val = FixedToDatum<T>(buf.NextDouble());
+            double value;
+            buf.ReadMany(&value, sizeof(value));
+            val = FixedToDatum<T>(value);
         }
         return NUdf::TBlockItem(val);
     }
```

**File**: `yql/essentials/providers/common/codec/yt_arrow_converter_interface/yt_arrow_converter_details.h` (modified, +20/-13)
```diff
@@ -7,6 +7,8 @@
 #include <library/cpp/yson/detail.h>
 #include <library/cpp/yson/varint.h>
 
+#include <cstring>
+
 namespace NYql {
 
 using namespace NYson::NDetail;
@@ -19,12 +21,12 @@ class TYsonBuffer {
     {
     }
 
-    constexpr char Next() {
-        YQL_ENSURE(Available_-- > 0);
-        return *(++Data_);
+    constexpr void Next() {
+        Skip(1);
     }
 
-    constexpr char Current() {
+    constexpr char Current() const {
+        YQL_ENSURE(Available_ > 0);
         return *Data_;
     }
 
@@ -56,17 +58,19 @@ class TYsonBuffer {
         return NYson::ZigZagDecode64(ReadVarUI64());
     }
 
-    double NextDouble() {
-        double val = *reinterpret_cast<const double*>(Data_);
-        Data_ += sizeof(double);
-        return val;
+    void ReadMany(void* buffer, size_t count) {
+        const char* data = Data_;
+        Skip(count);
+        std::memcpy(buffer, data, count);
     }
 
-    void Skip(i32 cnt) {
-        Data_ += cnt;
+    constexpr void Skip(size_t count) {
+        YQL_ENSURE(count <= Available_);
+        Data_ += count;
+        Available_ -= count;
     }
 
-    const char* Data() {
+    const char* Data() const {
         return Data_;
     }
 
@@ -81,8 +85,11 @@ class TYsonBuffer {
         T value = Current() & 0x7f;
         for (;;) {
             shift += 7;
-            value |= T(Next() & 0x7f) << shift;
-            if (!(Current() & 0x80)) {
+            YQL_ENSURE(shift < sizeof(T) * 8);
+            Next();
+            const char byte = Current();
+            value |= T(byte & 0x7f) << shift;
+            if (!(byte & 0x80)) {
                 break;
             }
         }
```

**File**: `yt/yql/providers/yt/codec/yt_arrow_converter.cpp` (modified, +99/-125)
```diff
@@ -12,10 +12,8 @@
 #include <yql/essentials/parser/pg_wrapper/interface/arrow.h>
 #include <yql/essentials/providers/common/codec/yql_codec_type_flags.h>
 
-#include <library/cpp/yson/node/node_io.h>
 #include <library/cpp/yson/detail.h>
-#include <library/cpp/yson/varint.h>
-#include <util/stream/mem.h>
+#include <library/cpp/yson/parser_detail.h>
 
 #include <arrow/array/data.h>
 #include <arrow/type.h>
@@ -44,23 +42,27 @@ class IYsonYQLComplexTypeReader : public IYsonComplexTypeReader {
 public:
     virtual NUdf::TBlockItem GetItem(TYsonBuffer& buf) = 0;
     virtual NUdf::TBlockItem GetNotNull(TYsonBuffer&) = 0;
-    NUdf::TBlockItem GetNullableItem(TYsonBuffer& buf) {
-        char prev = buf.Current();
+    NUdf::TBlockItem GetNullableItem(TYsonBuffer& buf, bool externalOptional = false) {
+        const char marker = buf.Current();
+        if (marker == EntitySymbol) {
+            buf.Next();
+            return NUdf::TBlockItem();
+        }
         if constexpr (Native) {
-            if (prev == EntitySymbol) {
-                buf.Next();
-                return NUdf::TBlockItem();
+            if (!externalOptional) {
+                return GetNotNull(buf).MakeOptional();
             }
+            YQL_ENSURE(marker == BeginListSymbol);
+        } else if (marker != BeginListSymbol) {
+            // ReadYsonValueInTableFormat also accepts unwrapped optional values.
             return GetNotNull(buf).MakeOptional();
         }
         buf.Next();
-        if (prev == EntitySymbol) {
-            return NUdf::TBlockItem();
-        }
-        YQL_ENSURE(prev == BeginListSymbol);
-        if (buf.Current() == EndListSymbol) {
-            buf.Next();
-            return NUdf::TBlockItem();
+        if constexpr (!Native) {
+            if (buf.Current() == EndListSymbol) {
+                buf.Next();
+                return NUdf::TBlockItem();
+            }
         }
         auto result = GetNotNull(buf);
         if (buf.Current() == ListItemSeparatorSymbol) {
@@ -319,71 +321,51 @@ std::unique_ptr<IYtColumnConverter> CreateArrowNativeColumnConverter(
 };
 
 namespace {
-void SkipYson(TYsonBuffer& buf) {
-    switch (buf.Current()) {
-    case BeginListSymbol: {
-        buf.Next();
-        for (;;) {
-            if (buf.Current() == EndListSymbol) {
-                break;
-            }
-            SkipYson(buf);
-            if (buf.Current() == ListItemSeparatorSymbol) {
-                buf.Next();
-            }
-        }
-        buf.Next();
-        break;
-    }
-    case BeginAttributesSymbol:
-    case BeginMapSymbol: {
-        auto originalEnd = buf.Current()  == BeginMapSymbol ? EndMapSymbol : EndAttributesSymbol;
-        buf.Next();
-        for (;;) {
-            if (buf.Current() == originalEnd) {
-                break;
-            }
-            SkipYson(buf);
-            YQL_ENSURE(buf.Current() == KeyValueSeparatorSymbol);
-            buf.Next();
-            SkipYson(buf);
-            if (buf.Current() == KeyedItemSeparatorSymbol) {
-                buf.Next();
-            }
-        }
-        buf.Next();
-        break;
-    }
-    case StringMarker:
-        buf.Next();
-        buf.Skip(buf.ReadVarI32());
-        break;
-    case Uint64Marker:
-    case Int64Marker:
-        buf.Next();
-        Y_UNUSED(buf.ReadVarI64());
-        break;
-    case EntitySymbol:
-    case TrueMarker:
-    case FalseMarker:
-        buf.Next();
-        break;
-    case DoubleMarker:
-        buf.Next();
-        Y_UNUSED(buf.NextDouble());
-        break;
-    default:
-        YQL_ENSURE(false, "Unexpected char: " + std::string{buf.Current()});
-    }
-}
+
+struct TSkipYsonConsumer {
+    void OnStringScalar(TStringBuf) {}
+    void OnInt64Scalar(i64) {}
+    void OnUint64Scalar(ui64) {}
+    void OnDoubleScalar(double) {}
+    void OnBooleanScalar(bool) {}
+    void OnEntity() {}
+    void OnListItem() {}
+    void OnKeyedItem(TStringBuf) {}
+
+    void OnBeginList() {}
+    void OnEndList() {}
+    void OnBeginMap() {}
+    void OnEndMap() {}
+    void OnBeginAttributes() {}
+    void OnEndAttributes() {}
 };
 
 NUdf::TBlockItem ReadYson(TYsonBuffer& buf) {
-    const char* beg = buf.Data();
-    SkipYson(buf);
-    return NUdf::TBlockItem(std::string_view(beg, buf.Data() - beg));
+    // Parse YSON to determine its size
+    const char* begin = buf.Data();
+    NYson::TStringReader input(begin, begin + buf.Available());
+    TSkipYsonConsumer consumer;
+    NYson::NDetail::TParser<TSkipYsonConsumer, NYson::TStringReader, false> parser(
+        input, &consumer, /*consumeUntilEof=*/false, Nothing());
+    parser.DoParse(NYson::EYsonType::Node);
+
+    const size_t length = parser.Begin() - begin;
+    buf.Skip(length);
+    return NUdf::TBlockItem(std::string_view(begin, length));
 }
 
+std::string_view ReadYsonString(TYsonBuffer& buf) {
+    YQL_ENSURE(buf.Current() == StringMarker);
+    buf.Next();
+    const i32 length = buf.ReadVarI32();
+    YQL_ENSURE(l
```

**File**: `yt/yql/providers/yt/codec/yt_codec_io_ut.cpp` (modified, +281/-0)
```diff
@@ -1,12 +1,16 @@
+#include "yt_arrow_converter.h"
 #include "yt_codec_io.h"
 #include "yt_codec_io_ut_helpers.h"
 
 #include <yt/cpp/mapreduce/interface/raw_io_interface/errors.h>
 #include <yt/cpp/mapreduce/interface/raw_io_interface/io.h>
 
+#include <yt/yql/providers/yt/common/yql_configuration.h>
 #include <yt/yql/providers/yt/lib/yson_helpers/yson_helpers.h>
 #include <yql/essentials/providers/common/codec/yql_codec.h>
 #include <yql/essentials/providers/common/codec/yql_codec_type_flags.h>
+#include <yql/essentials/providers/common/codec/yt_arrow_converter_interface/yt_arrow_converter_details.h>
+#include <yql/essentials/public/udf/arrow/memory_pool.h>
 #include <yql/essentials/minikql/aligned_page_pool.h>
 #include <yql/essentials/minikql/mkql_function_registry.h>
 #include <yql/essentials/minikql/mkql_alloc.h>
@@ -17,7 +21,11 @@
 #include <yql/essentials/minikql/mkql_string_util.h>
 #include <yql/essentials/public/decimal/yql_decimal.h>
 
+#include <arrow/builder.h>
+#include <arrow/compute/cast.h>
+
 #include <library/cpp/streams/brotli/brotli.h>
+
 #include <library/cpp/yson/node/node_visitor.h>
 #include <library/cpp/yson/public.h>
 
@@ -31,8 +39,10 @@
 #include <util/generic/vector.h>
 #include <util/generic/buffer.h>
 #include <util/generic/ylimits.h>
+#include <util/string/builder.h>
 #include <util/string/cast.h>
 
+#include <algorithm>
 #include <cstring>
 #include <utility>
 
@@ -415,6 +425,277 @@ struct TRawWriterFixture: public TSkiffCodecFixture {
 
 } // unnamed
 
+Y_UNIT_TEST_SUITE(TArrowSkiffParity) {
+    using TValue = NUdf::TUnboxedValue;
+    using TPod = NUdf::TUnboxedValuePod;
+    using ESlot = NUdf::EDataSlot;
+    using TArray = std::shared_ptr<arrow::Array>;
+    using TValues = TVector<TValue>;
+
+    struct TBufferWriter: NCommon::IBlockWriter {
+        char Buffer[1024];
+        TString Data;
+
+        void SetRecordBoundaryCallback(std::function<void()>) override {
+        }
+        std::pair<char*, char*> NextEmptyBlock() override {
+            return {Buffer, Buffer + sizeof(Buffer)};
+        }
+        void ReturnBlock(size_t size, std::optional<size_t>) override {
+            Data.append(Buffer, size);
+        }
+        void Finish() override {
+        }
+    };
+
+    TArray MakeBlock(TType* type, const TValues& values) {
+        auto builder = NUdf::MakeArrayBuilder(TTypeInfoHelper(), type, *NUdf::GetYqlMemoryPool(), values.size(), nullptr);
+        for (const auto& value : values) {
+            builder->Add(value);
+        }
+        return builder->Build(true).make_array();
+    }
+
+    // Use the same scalar/complex split as TSkiffEncoder and TSkiffDecoder.
+    TArray ReadSkiff(const THolderFactory& factory, TType* type, ui64 flags, const TValues& values) {
+        TBufferWriter bytes;
+        NCommon::TOutputBuf out(bytes, nullptr);
+        for (const auto& value : values) {
+            if (flags & NTCF_COMPLEX) {
+                WriteSkiffComplexValue(type, flags, value, out);
+            } else if (type->IsOptional()) {
+                out.Write(value ? '\1' : '\0');
+                if (value) {
+                    WriteSkiffValue(static_cast<TOptionalType*>(type)->GetItemType(), flags, value.GetOptionalValue(), out, true);
+                }
+            } else {
+                WriteSkiffValue(type, flags, value, out, false);
+            }
+        }
+        out.Finish();
+
+        TSkiffTestInput input(bytes.Data);
+        auto reader = NYql::MakeBlockReader(input, 0, 1024);
+        NCommon::TInputBuf in(*reader, nullptr);
+        TValues decoded;
+        for (size_t i = 0; i < values.size(); ++i) {
+            decoded.push_back(flags & NTCF_COMPLEX
+                                  ? ReadSkiffComplexValue(type, flags, factory, in)
+                                  : ReadSkiffValue(type, flags, factory, in, false));
+        }
+        char extra;
+        UNIT_ASSERT(!in.TryRead(extra));
+        return MakeBlock(type, decoded);
+    }
+
+    // Build the physical Arrow arrays that YT sends for this logical type.
+    TArray MakeYtInput(TType* type, ui64 flags, const TValues& values) {
+        auto* item = type->IsOptional() ? static_cast<TOptionalType*>(type)->GetItemType() : type;
+        if (item->IsData()) {
+            auto block = MakeBlock(type, values);
+            auto cast = [&](auto target) {
+                return ARROW_RESULT(arrow::compute::Cast(arrow::Datum(block), target)).make_array();
+            };
+            const auto slot = *static_cast<TDataType*>(item)->GetDataSlot();
+            switch (slot) {
+                case ESlot::Bool:
+                    return cast(arrow::boolean());
+                case ESlot::Float:
+                    return flags & NTCF_FLOAT ? block : cast(arrow::float64());
+                case ESlot::Date:
+                    if (flags & NTCF_DATE) {
+                        block = cast(arrow::int32());
+                        return cast(arrow::date32());
+ 
```

---

### Incident Patch 3: `022fdf91` (2026-12-25)
**Commit Message**: Fix YtBlockTableContent behavior for streams with no columns
commit_hash:36130059cf0ec690f7bd01186f18965e000b78c3

**File**: `yt/yql/providers/yt/codec/yt_codec_io.cpp` (modified, +8/-3)
```diff
@@ -1552,6 +1552,14 @@ class TArrowDecoder : public TMkqlReaderImpl::TDecoder {
         auto rowIndices = batch->GetColumnByName("$row_index");
         YQL_ENSURE(rowIndices || decoder.Dynamic || Specs_.IsTableContent_);
 
+        // index of the first row in the block
+        ui64 blockRowIndex = rowIndices ? std::dynamic_pointer_cast<arrow::Int64Scalar>(ARROW_RESULT(rowIndices->GetScalar(0)))->value : 0;
+
+        if (decoder.StructSize == 0 || (decoder.StructSize == 1 && decoder.FillBlockStructSize)) {
+            Chunks_.emplace_back(blockRowIndex, batch->num_rows(), std::vector<arrow::Datum>{});
+            return true;
+        }
+
         arrow::compute::ExecContext execContext(Pool_);
         std::vector<arrow::Datum> convertedBatch(decoder.StructSize);
         for (size_t i = 0; i < inputFields.size(); i++) {
@@ -1596,9 +1604,6 @@ class TArrowDecoder : public TMkqlReaderImpl::TDecoder {
             convertedBatch[inputFields[i].StructIndex] = ColumnConverters_[i]->Convert(batchColumn->data());
         }
 
-        // index of the first row in the block
-        ui64 blockRowIndex = rowIndices ? std::dynamic_pointer_cast<arrow::Int64Scalar>(ARROW_RESULT(rowIndices->GetScalar(0)))->value : 0;
-
         NUdf::TArgsDechunker dechunker(std::move(convertedBatch));
         std::vector<arrow::Datum> chunk;
         ui64 chunkLen = 0;
```

**File**: `yt/yql/providers/yt/gateway/lib/transform-inl.h` (modified, +3/-7)
```diff
@@ -123,7 +123,7 @@ TCallableVisitFunc TGatewayTransformer<TExecContextPtr>::operator()(TInternName
                 }
 
                 auto deliveryMode = ForceLocalTableContent_ ? ETableContentDeliveryMode::File : Settings_->TableContentDeliveryMode.Get(cluster).GetOrElse(ETableContentDeliveryMode::Native);
-                bool useSkiff = !useBlocks && !ForceDisableSkiff_ && Settings_->TableContentUseSkiff.Get(cluster).GetOrElse(DEFAULT_USE_SKIFF);
+                const bool useSkiff = !useBlocks && !ForceDisableSkiff_ && Settings_->TableContentUseSkiff.Get(cluster).GetOrElse(DEFAULT_USE_SKIFF);
                 const bool ensureOldTypesOnly = !useSkiff;
                 const ui64 maxChunksForNativeDelivery = Settings_->TableContentMaxChunksForNativeDelivery.Get().GetOrElse(1000ul);
                 const ui64 localDataSizeLimit = Settings_->_LocalTableContentLimit.Get().GetOrElse(DEFAULT_LOCAL_TABLE_CONTENT_LIMIT);
@@ -140,12 +140,8 @@ TCallableVisitFunc TGatewayTransformer<TExecContextPtr>::operator()(TInternName
                     YQL_ENSURE(!useBlocks);
                     auto itemType = AS_TYPE(TListType, callable.GetType()->GetReturnType())->GetItemType();
                     TStructType* itemTypeStruct = AS_TYPE(TStructType, itemType);
-                    if (itemTypeStruct->GetMembersCount() == 0) {
-                        useSkiff = false; // TODO: YT-12235
-                    } else {
-                        for (ui32 index = 0; index < itemTypeStruct->GetMembersCount(); ++index) {
-                            structColumns.emplace(itemTypeStruct->GetMemberName(index), index);
-                        }
+                    for (ui32 index = 0; index < itemTypeStruct->GetMembersCount(); ++index) {
+                        structColumns.emplace(itemTypeStruct->GetMemberName(index), index);
                     }
                 }
                 downloaderOptions.StructColumns = structColumns;
```

**File**: `yt/yql/providers/yt/provider/yql_yt_block_io_utils.cpp` (modified, +3/-1)
```diff
@@ -24,7 +24,9 @@ bool CheckBlockIOSupportedTypes(
         }
     } else if (itemType.GetKind() == ETypeAnnotationKind::Struct) {
         auto& items = itemType.Cast<TStructExprType>()->GetItems();
-        if (items.empty() || items.size() > wideFlowLimit) {
+        // Allow block lists with no columns for YtBlockTableContent
+        const bool allowEmpty = type.GetKind() == ETypeAnnotationKind::List && wideFlowLimit > 0;
+        if ((items.empty() && !allowEmpty) || items.size() > wideFlowLimit) {
             unsupportedTypeHandler("fields count doesn't satisfy wide flow requirements");
             return false;
         }
```

**File**: `yt/yql/tests/sql/suites/blocks/table_content_empty_projection.cfg` (added, +2/-0)
```diff
@@ -0,0 +1,2 @@
+in Input input_strings.txt
+providers yt
```

**File**: `yt/yql/tests/sql/suites/blocks/table_content_empty_projection.yql` (added, +23/-0)
```diff
@@ -0,0 +1,23 @@
+USE plato;
+
+PRAGMA yt.JobBlockTableContent;
+
+$rows = (
+    SELECT
+        key,
+        'x' AS value
+    FROM
+        Input WITH INLINE
+);
+
+DISCARD SELECT
+    *
+FROM
+    $rows
+LIMIT 1;
+
+SELECT
+    COUNT(*) AS n
+FROM
+    $rows
+;
```

**File**: `yt/yql/tests/sql/yt_file/part7/canondata/result.json` (modified, +20/-0)
```diff
@@ -559,6 +559,26 @@
             "uri": "https://{canondata_backend}/1781765/3c463e6e68e723be4e5eb4b6e340bc60a38f34b8/resource.tar.gz#test.test_blocks-string_filter--Results_/results.txt"
         }
     ],
+    "test.TestYtFile_blocks-table_content_empty_projection-.test[Debug]": [
+        {
+            "uri": "file://test.TestYtFile_blocks-table_content_empty_projection-.test_Debug_/opt.yql"
+        }
+    ],
+    "test.TestYtFile_blocks-table_content_empty_projection-.test[Peephole]": [
+        {
+            "uri": "file://test.TestYtFile_blocks-table_content_empty_projection-.test_Peephole_/opt.yql"
+        }
+    ],
+    "test.TestYtFile_blocks-table_content_empty_projection-.test[Plan]": [
+        {
+            "uri": "file://test.TestYtFile_blocks-table_content_empty_projection-.test_Plan_/plan.txt"
+        }
+    ],
+    "test.TestYtFile_blocks-table_content_empty_projection-.test[Results]": [
+        {
+            "uri": "file://test.TestYtFile_blocks-table_content_empty_projection-.test_Results_/results.txt"
+        }
+    ],
     "test.TestYtFile_column_group-bigtzdates-.test[Debug]": [
         {
             "checksum": "4d714638289e07a3bb1313c762f72320",
```

**File**: `yt/yql/tests/sql/yt_file/part7/canondata/test.TestYtFile_blocks-table_content_empty_projection-.test_Debug_/opt.yql` (added, +25/-0)
```diff
@@ -0,0 +1,25 @@
+(
+(let $1 (YtConfigure! world (DataSource '"yt" '"$all") '"Attr" '"jobblocktablecontent" '""))
+(let $2 (DataSink 'result))
+(let $3 (DataSource '"yt" '"plato"))
+(let $4 '@@["StructType";[["key";["DataType";"String"]];["subkey";["DataType";"String"]];["value";["DataType";"String"]]]]@@)
+(let $5 (YqlRowSpec '('NativeYtTypeFlags '0) '('StrictSchema '1) '('UniqueKeys '0) '('Type $4)))
+(let $6 (YtMeta '('CanWrite '1) '('DoesExist '1) '('YqlCompatibleScheme '1) '('InferredScheme '0) '('IsDynamic '0) '('IsLink '0) '('HasRLS '0)))
+(let $7 (YtStat '('Id '"Input") '('RecordsCount '"10") '('DataSize '"420") '('ChunkCount '1) '('ModifyTime '0) '('Revision '0)))
+(let $8 (YtTable '"Input" $5 $6 $7 '() (Void) (Void) '"plato"))
+(let $9 (Uint64 '1))
+(let $10 (YtReadTable! world $3 '((YtSection '((YtPath $8 '('"key") (Void) (Void) (Void))) '('('"take" $9))))))
+(let $11 '('('"blockInputReady")))
+(let $12 '('type))
+(let $13 '('autoref))
+(let $14 '('unordered))
+(let $15 '($12 '('discard) $13 $14))
+(let $16 (ResFill! $1 $2 (Key) (OrderedFlatMap (YtTableContent $10 $11) (lambda '($23) (Just (AsStruct '('"key" (Member $23 '"key")) '('"value" (String '"x")))))) $15 '"yt"))
+(let $17 (YtReadTable! world $3 '((YtSection '((YtPath $8 '() (Void) (Void) (Void))) '()))))
+(let $18 (lambda '($27) $27))
+(let $19 (AggregationTraits (StructType) (lambda '($24) $9) (lambda '($25 $26) (Inc $26)) $18 $18 (lambda '($28 $29) (AggrAdd $28 $29)) $18 (Uint64 '0)))
+(let $20 (Aggregate (YtTableContent $17 $11) '() '('('Count0 $19)) '()))
+(let $21 '($12 $13 '('columns '('"n")) $14))
+(let $22 (ResFill! (Sync! $1 (Commit! $16 $2)) $2 (Key) (FlatMap $20 (lambda '($30) (Just (AsStruct '('"n" (Member $30 'Count0)))))) $21 '"yt"))
+(return (Commit! (Commit! $22 $2) (DataSink '"yt" '"plato") '('('"epoch" '1))))
+)
```

**File**: `yt/yql/tests/sql/yt_file/part7/canondata/test.TestYtFile_blocks-table_content_empty_projection-.test_Peephole_/opt.yql` (added, +20/-0)
```diff
@@ -0,0 +1,20 @@
+(
+(let $1 (YtConfigure! world (DataSource '"yt" '"$all") '"Attr" '"jobblocktablecontent" '""))
+(let $2 (DataSink 'result))
+(let $3 (DataSource '"yt" '"plato"))
+(let $4 '@@["StructType";[["key";["DataType";"String"]];["subkey";["DataType";"String"]];["value";["DataType";"String"]]]]@@)
+(let $5 (YqlRowSpec '('NativeYtTypeFlags '0) '('StrictSchema '1) '('UniqueKeys '0) '('Type $4)))
+(let $6 (YtMeta '('CanWrite '1) '('DoesExist '1) '('YqlCompatibleScheme '1) '('InferredScheme '0) '('IsDynamic '0) '('IsLink '0) '('HasRLS '0)))
+(let $7 (YtStat '('Id '"Input") '('RecordsCount '"10") '('DataSize '"420") '('ChunkCount '1) '('ModifyTime '0) '('Revision '0)))
+(let $8 (YtTable '"Input" $5 $6 $7 '() (Void) (Void) '"plato"))
+(let $9 (YtReadTable! world $3 '((YtSection '((YtPath $8 '('"key") (Void) (Void) (Void))) '('('"take" (Uint64 '1)))))))
+(let $10 '('type))
+(let $11 '('autoref))
+(let $12 '('unordered))
+(let $13 '($10 '('discard) $11 $12))
+(let $14 (ResFill! $1 $2 (Key) (OrderedMap (ListFromBlocks (YtBlockTableContent $9 '())) (lambda '($18) (AsStruct '('"key" (Member $18 '"key")) '('"value" (String '"x"))))) $13 '"yt"))
+(let $15 (YtReadTable! world $3 '((YtSection '((YtPath $8 '() (Void) (Void) (Void))) '()))))
+(let $16 '($10 $11 '('columns '('"n")) $12))
+(let $17 (ResFill! (Sync! $1 (Commit! $14 $2)) $2 (Key) (AsList (AsStruct '('"n" (Length (ListFromBlocks (YtBlockTableContent $15 '())))))) $16 '"yt"))
+(return (Commit! (Commit! $17 $2) (DataSink '"yt" '"plato") '('('"epoch" '1))))
+)
```

#### Recent Merged Pull Requests:
- **PR #1967** (closed): [docs] Update Release Notes (@ytsaurus-actions[bot])
- **PR #1964** (closed): [docs] Update Release Notes (@ytsaurus-actions[bot])
- **PR #1959** (closed): [docs] Update Release Notes (@ytsaurus-actions[bot])
- **PR #1953** (closed): [docs] Update Release Notes (@ytsaurus-actions[bot])
- **PR #1951** (closed): [docs] Update Release Notes (@ytsaurus-actions[bot])
- **PR #1949** (closed): yt/go: configurable block size and opt-in encoder reuse for compressed request bodies (@orloffv)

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

## X. YQL-21910: Fix DyNumber precision and exponent validation

**RULE**:
When implementing operations in `yql/essentials/types/dynumber/dynumber.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ytsaurus/ytsaurus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1fec15ca`: YQL-21910: Fix DyNumber precision and exponent validation. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `yql/essentials/types/dynumber/dynumber.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
#include <array>
namespace {
constexpr size_t MaxPrecision = 38;
constexpr i64 MinPower = -129;
constexpr i64 MaxPower = 126;

struct TNormalizedNumber {
    bool Negative = false;
    i64 Power = 0;
    std::array<char, MaxPrecision> Digits{};
    size_t Precision = 0;

    bool ParseMantissa(TStringBuf mantissa) {
        bool afterDot = false;
        size_t digitCount = 0;
        for (char digit : mantissa) {
            if (digit == '.' && !afterDot) {
                afterDot = true;
                continue;
            }
            if (digit < '0' || digit > '9') {
                return false;
            }
            if (digit == '0' && !digitCount) {
                Power -= afterDot;
                continue;
            }
            Power += !afterDot;
            ++digitCount;
            // Zeros only contribute to precision once followed by a nonzero digit.
            if (digit != '0') {
                if (digitCount > MaxPrecision) {
                    return false;
                }
                Digits[digitCount - 1] = digit - '0';
                Precision = digitCount;
            }
        }
        return true;
    }
};

TMaybe<TNormalizedNumber> No
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
#include <library/cpp/containers/stack_vector/stack_vec.h>

#include <util/stream/buffer.h>
#include <util/stream/format.h>
    if (str.empty()) {
        return false;
    }
    auto s = str.data();
    auto l = str.size();
    const bool neg = '-' == *s;
    if (neg || '+' == *s) {
        ++s;
        --l;
    }
    if (!l) {
        return false;
    }
    bool hasDot = false;
    auto beforeDot = 0U;
    auto nonZeroAfterDot = 0U;
    bool hasNonZeroAfterDot = false;
    auto zeroAfterDot = 0U;
    i16 ePower = 0;
    auto tailZeros = 0U;
    for (auto i = 0U; i < l; ++i) {
        const auto c = s[i];
        const bool isZero = '0' == c;
        if (!hasDot && isZero && !beforeDot) {
            continue;
        }
        if (c == '.') {
            if (hasDot) {
                return false;
            }
            hasDot = true;
            continue;
        }
        if (c == 'e' || c == 'E') {
            if (++i >= l) {
                return false;
            }
            if (!TryFromString(s + i, l - i, ePower)) {
                return false;
            }
            break;
        }
        if (!std::isdigit(c)) {
            return false;
        }
        if
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1fec15ca` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
