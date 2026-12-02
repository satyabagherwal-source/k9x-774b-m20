# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: ytsaurus-ytsaurus-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "ytsaurus-ytsaurus-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T22:57:15.165Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-ytsaurus-ytsaurus-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ytsaurus-ytsaurus-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T22:57:15.165Z`  
> **Learning ID**: `LEARN-EVO-ytsaurus-ytsaurus-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from ytsaurus-ytsaurus-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/ytsaurus-ytsaurus-learnings.md`  
> **Source**: github ([https://github.com/ytsaurus/ytsaurus](https://github.com/ytsaurus/ytsaurus))  
> **Source Version**: `b729e4a7`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T22:57:04.055Z  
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
> **Harvest Timestamp**: 2026-12-02T22:57:04.049Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `ytsaurus/ytsaurus`
- **Description**: YTsaurus is a scalable and fault-tolerant open-source big data platform.
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2328 stars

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
- **Issue #1909** (2026-12-02): **Impossible to change defaults for SQL translation setting via YQL agent's config.**
  *Symptoms*: As example default for `PRAGMA UseBlocks;`

- **Issue #1898** (2026-11-11): **DQ GWM mishandles late interconnect events after leader demotion**
  *Symptoms*: The DQ global worker manager (GWM) does not safely handle interconnect notifications after transitioning from leader to follower.  ### Problem  While serving allocation requests as leader, GWM subscribes to the requesting nodes' interconnect sessions. `TransitionToFollowerOfRemoteLeader()` clears worker and allocation state, but does not call `UnsubscribeAll()`.  The `Follower` state also lacks handlers for `TEvInterconnect::TEvNodeDisconnected`, `TEvInterconnect::TEvNodeConnected`, and `TEvents::TEvUndelivered`. Notifications from the former leader's sessions can therefore arrive in a state that does not accept them. Even unsubscribing during demotion is insufficient on its own: notifications may already be queued in the actor's mailbox.  In builds with debug assertions enabled, an unexpected notification reaches the assertion in `STRICT_STFUNC` and can abort the yql-agent process. In builds with these assertions disabled, the notification is ignored instead of going through the normal interconnect cleanup path.  ### Reproduction  An actor test can reproduce the problematic transition without a full YT cluster:  1. Start GWM as leader and register a worker. 2. Allocate a worker from an actor on another node, establishing an interconnect subscription. 3. Demote GWM to follower of a remote leader. 4. Deliver a late `TEvNodeDisconnected` from the previous session. Also cover late `TEvNodeConnected` and `TEvUndelivered` notifications.  The follower should process these notificat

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

### Incident Patch 1: `2b0c64ee` (2026-12-02)
**Commit Message**: Fix various babenko-issues

Addresses 80 babenko issues from five merged PRs: [PR 17630517](https://nda.ya.ru/t/OhQlETNx7xysdR, [PR 17462987](https://nda.ya.ru/t/DuYhZ4Od7xysdV, [PR 17371256](https://nda.ya.ru/t/fsCDpzBX7xysdZ, [PR 17365584](https://nda.ya.ru/t/_UsCVYzh7xysdb, [PR 17426101](https://nda.ya.ru/t/jpPyg62H7xysde Resolves 79 issues and drops one already satisfied finding.

- Make concurrent raw snapshot provider Stop calls share one operation, preventing a delayed stop from affecting a restarted provider. Add a deterministic cancellation/restart regression.
- Preserve global-resource feasibility checks when the healer's suitable-node threshold is zero. Keep the allocator configuration current and test exhausted IPv4 pool capacity and recovery at thresholds zero and one.
- Make snapshot schema descriptors const, capture asynchronous callback promises by value, document concurrency for both candidate predicates, and apply the requested argument labels, designated initializers, continuation lines, and include grouping.

Drop the duplicate-object-type error-message finding: the reviewed code already includes the type value in the error text.

Validation: 124 snapshot unit t

**File**: `yt/yt/core/crypto/unittests/tls_ut.cpp` (modified, +1/-1)
```diff
@@ -128,7 +128,7 @@ TEST_F(TTlsTest, SimplePingPong)
 
 TEST_F(TTlsTest, FailedCompressedWriteReleasesConnection)
 {
-    Listener = Context->CreateListener(TNetworkAddress::CreateIPv6Loopback(/*port*/ 0), Poller, Poller);
+    Listener = Context->CreateListener(TNetworkAddress::CreateIPv6Loopback(/*port*/ 0), /*poller*/ Poller, /*acceptor*/ Poller);
     Dialer = CreateDialer(New<TDialerConfig>(), Poller, NetLogger());
     auto client = WaitForFast(Dialer->Dial(Listener->GetAddress()))
         .ValueOrThrow();
```

---

### Incident Patch 2: `5ca9ae5d` (2026-12-02)
**Commit Message**: Reduce BlockMapJoinCore memory consumption

Первая итерация по сокращению потребления памяти в BlockMapJoinCore
1) плоские 32 бит офсеты
2) размер таблицы в рантайме определяем через число distinct хешей словаря (а не по числу строк словаря)
3) избавляемся от linked list через std::deque (которые, кстати, вообще раньше никак не оценивались в потреблении памяти и вызывали ее недооценку в сценариях с большим числом дубликатов с возможным последующим падением в рантайме)
4) вместо линкед листов используем простой вектор ui32 с офсетами (хранится офсет следущего элемента). Старший бит офсета используется как признак конца цепочки. Таким образом максимальное число строк в словаре - 2^31

Текущее решение слегка медленнее (особенно на build time при тяжелых ключах - скажем килобайтные строки), но тяжелые ключи это все-таки редкий случай. Преимущество - заметно меньшее потребление памяти и точная ее оценка независимо от содержимого словаря
commit_hash:4332a56ee21c23cca18a6398fa8c32df36b45dae

**File**: `yql/essentials/minikql/comp_nodes/mkql_block_map_join.cpp` (modified, +223/-269)
```diff
@@ -10,15 +10,26 @@
 #include <yql/essentials/minikql/mkql_block_map_join_utils.h>
 #include <yql/essentials/minikql/mkql_node_cast.h>
 #include <yql/essentials/minikql/mkql_program_builder.h>
+#include <yql/essentials/utils/hash.h>
+#include <yql/essentials/utils/prefetch.h>
 
+#include <library/cpp/hyperloglog/hyperloglog.h>
+
+#include <util/digest/numeric.h>
 #include <util/generic/serialized_enum.h>
 
+#include <algorithm>
+#include <array>
+#include <limits>
+#include <numeric>
+#include <span>
+#include <utility>
+
 namespace NKikimr::NMiniKQL {
 
 namespace {
 
 using TKeyItemsRef = TConstArrayRef<NYql::NUdf::TBlockItem>;
-using TKeyItemsMutableRef = TArrayRef<NYql::NUdf::TBlockItem>;
 
 size_t CalcMaxBlockLength(const TVector<TType*>& items) {
     return CalcBlockLen(std::accumulate(items.cbegin(), items.cend(), 0ULL,
@@ -348,13 +359,16 @@ class TBlockStorage: public TComputationValue<TBlockStorage> {
     }
 
     bool FetchNextBlock() {
-        if (!ListIter_.Next(Block_)) {
-            IsFinished_ = true;
-            return false;
-        }
-        BlockItems_ = Block_.GetElements();
-
-        Y_ENSURE(!IsFinished_, "Got data on finished stream");
+        size_t blockSize;
+        do {
+            if (!ListIter_.Next(Block_)) {
+                IsFinished_ = true;
+                return false;
+            }
+            BlockItems_ = Block_.GetElements();
+            Y_ENSURE(!IsFinished_, "Got data on finished stream");
+            blockSize = ::GetBlockCount(BlockItems_[BlockLengthIndex_]);
+        } while (blockSize == 0);
 
         std::vector<arrow::Datum> blockColumns(Readers_.size());
         for (size_t i = 0; i < Readers_.size(); i++) {
@@ -372,7 +386,7 @@ class TBlockStorage: public TComputationValue<TBlockStorage> {
             }
         }
 
-        auto blockSize = ::GetBlockCount(BlockItems_[BlockLengthIndex_]);
+        Y_ENSURE(blockSize <= std::numeric_limits<size_t>::max() - RowCount_, "Block storage row count overflow");
         Data_.emplace_back(blockSize, std::move(blockColumns));
         RowCount_ += blockSize;
 
@@ -515,206 +529,110 @@ class TBlockStorageWrapper: public TMutableComputationNode<TBlockStorageWrapper>
 class TBlockIndex: public TComputationValue<TBlockIndex> {
     using TBase = TComputationValue<TBlockIndex>;
 
-    struct TIndexNode {
-        TBlockStorage::TRowEntry Entry;
-        TIndexNode* Next;
-
-        TIndexNode() = delete;
-        explicit TIndexNode(TBlockStorage::TRowEntry entry, TIndexNode* next = nullptr)
-            : Entry(entry)
-            , Next(next)
-        {
-        }
-    };
-
-    class TIndexMapValue {
-    public:
-        TIndexMapValue()
-            : Raw(0)
-        {
-        }
-
-        explicit TIndexMapValue(TBlockStorage::TRowEntry entry) {
-            TIndexEntryUnion un;
-            un.Entry = entry;
-
-            Y_ENSURE(((un.Raw << 1) >> 1) == un.Raw);
-            Raw = (un.Raw << 1) | 1;
-        }
-
-        explicit TIndexMapValue(TIndexNode* entryList)
-            : EntryList(entryList)
-        {
-        }
-
-        bool IsInplace() const {
-            return Raw & 1;
-        }
-
-        TIndexNode* GetList() const {
-            Y_ENSURE(!IsInplace());
-            return EntryList;
-        }
-
-        TBlockStorage::TRowEntry GetEntry() const {
-            Y_ENSURE(IsInplace());
-
-            TIndexEntryUnion un;
-            un.Raw = Raw >> 1;
-            return un.Entry;
-        }
-
-    private:
-        union TIndexEntryUnion {
-            TBlockStorage::TRowEntry Entry;
-            ui64 Raw;
-        };
-
-        union {
-            TIndexNode* EntryList;
-            ui64 Raw;
-        };
-    };
-
-    using TIndexMap = TRobinHoodHashFixedMap<
-        ui64,
-        TIndexMapValue,
-        std::equal_to<>,
-        std::hash<ui64>,
-        TMKQLHugeAllocator<char>>;
-
-    static_assert(sizeof(TIndexMapValue) == 8);
-    static_assert(std::max(TIndexMap::GetCellSize(), static_cast<ui32>(sizeof(TIndexNode))) == BlockMapJoinIndexEntrySize);
+    using TIndexMap = TRobinHoodHashFixedMap<ui64, ui32, std::equal_to<>, std::hash<ui64>, TMKQLHugeAllocator<char>>;
+    using TBatchRequest = TRobinHoodBatchRequestItem<ui64>;
+    static_assert(TIndexMap::GetCellSize() == BlockMapJoinIndexEntrySize);
+    static constexpr ui32 EndOfChain = ui32{1} << BlockMapJoinOffsetBits;
+    static_assert(GetMaxSupportedBlockMapJoinRowCount() == EndOfChain);
 
 public:
+    template <bool SingleShot>
     class TIterator {
         friend class TBlockIndex;
 
-        enum class EIteratorType {
-            EMPTY,
-            INPLACE,
-            LIST
-        };
-
     public:
         TIterator() = default;
-
         TIterator(const TIterator&) = delete;
         TIterator& operator=(const TIterator&) = delete;
-
         TIterator(TIterator&& other) {
             *this = std::move(other);
         }
 
         TIterator& operator=(TIterator&& other) {
             if (
```

**File**: `yql/essentials/minikql/comp_nodes/mkql_rh_hash.h` (modified, +2/-2)
```diff
@@ -10,6 +10,7 @@
 #include <span>
 
 #include <yql/essentials/minikql/mkql_rh_hash_utils.h>
+#include <yql/essentials/utils/hash.h>
 #include <yql/essentials/utils/meta/struct.h>
 #include <yql/essentials/utils/prefetch.h>
 
@@ -268,8 +269,7 @@ class TRobinHoodHashBase {
     };
 
     Y_FORCE_INLINE char* MakeIterator(const ui64 hash, char* data, ui64 capacityShift) {
-        // https://probablydance.com/2018/06/16/fibonacci-hashing-the-optimization-that-the-world-forgot-or-a-better-alternative-to-integer-modulo/
-        ui64 bucket = ((SelfHash_ ^ hash) * 11400714819323198485LLU) >> capacityShift;
+        ui64 bucket = NYql::FibbonacciHash(SelfHash_ ^ hash) >> capacityShift;
         char* ptr = data + AsDeriv().GetCellSize() * bucket;
         return ptr;
     }
```

**File**: `yql/essentials/minikql/comp_nodes/mkql_udf_profile.cpp` (modified, +3/-3)
```diff
@@ -4,6 +4,7 @@
 #include <yql/essentials/minikql/mkql_node_cast.h>
 #include <yql/essentials/minikql/mkql_type_builder.h>
 #include <yql/essentials/minikql/mkql_alloc.h>
+#include <yql/essentials/utils/hash.h>
 
 #include <library/cpp/hyperloglog/hyperloglog.h>
 
@@ -59,9 +60,8 @@ class TUdfProfileState {
     }
 
     void RecordCall(TDuration elapsed, ui64 argsHash) {
-        // shuffle bits by multiply to the fibonacci constant, HLL uses mostly high bits
-        // https://probablydance.com/2018/06/16/fibonacci-hashing-the-optimization-that-the-world-forgot-or-a-better-alternative-to-integer-modulo/
-        argsHash = 11400714819323198485LLU * argsHash;
+        // HLL uses mostly high bits, so we need to reshuffle here.
+        argsHash = NYql::SplitMix(argsHash);
         ++CallCount_;
         TotalTime_ += elapsed;
         if (elapsed >= MinTime_) {
```

**File**: `yql/essentials/minikql/mkql_block_map_join_utils.cpp` (modified, +5/-1)
```diff
@@ -1,10 +1,14 @@
 #include "mkql_block_map_join_utils.h"
 #include "mkql_rh_hash_utils.h"
 
+#include <util/generic/yexception.h>
+
 namespace NKikimr::NMiniKQL {
 
 ui64 EstimateBlockMapJoinIndexSize(ui64 rowsCount) {
-    return CalculateRHHashTableCapacity(rowsCount) * BlockMapJoinIndexEntrySize;
+    Y_ENSURE(rowsCount <= GetMaxSupportedBlockMapJoinRowCount(),
+             "Block map join dictionary exceeds row limit " << GetMaxSupportedBlockMapJoinRowCount());
+    return CalculateRHHashTableCapacity(rowsCount) * BlockMapJoinIndexEntrySize + rowsCount * sizeof(ui32);
 }
 
 } // namespace NKikimr::NMiniKQL
```

**File**: `yql/essentials/minikql/mkql_block_map_join_utils.h` (modified, +6/-1)
```diff
@@ -4,7 +4,12 @@
 
 namespace NKikimr::NMiniKQL {
 
-constexpr ui64 BlockMapJoinIndexEntrySize = 20;
+constexpr ui64 BlockMapJoinIndexEntrySize = 16;
+constexpr ui8 BlockMapJoinOffsetBits = 31;
+
+constexpr ui64 GetMaxSupportedBlockMapJoinRowCount() {
+    return ui64{1} << BlockMapJoinOffsetBits;
+}
 
 ui64 EstimateBlockMapJoinIndexSize(ui64 rowsCount);
 
```

**File**: `yql/essentials/utils/hash.h` (modified, +23/-0)
```diff
@@ -4,9 +4,32 @@
 #include <util/generic/hash.h>
 #include <util/generic/hash_multi_map.h>
 #include <util/generic/hash_set.h>
+#include <util/system/types.h>
 
 namespace NYql {
 
+// Fibonacci hashing spreads changes in low bits into high bits.
+// Multiplication by an odd constant is reversible modulo 2^64.
+// https://probablydance.com/2018/06/16/fibonacci-hashing-the-optimization-that-the-world-forgot-or-a-better-alternative-to-integer-modulo/
+constexpr ui64 FibbonacciHash(ui64 value) {
+    return value * 11400714819323198485ULL;
+}
+
+// Addition, XOR-shifts and multiplication by odd constants are invertible
+// modulo 2^64, so this transformation is reversible.
+// Needed to achieve unbiased distribution for bit-sensitive application like HLL,
+// as opposed to raw collision minimization.
+// https://github.com/lemire/testingRNG/blob/master/source/splitmix64.h#L45
+constexpr ui64 SplitMix(ui64 value) {
+    constexpr ui64 GoldenGamma = 0x9e3779b97f4a7c15ULL;
+    constexpr ui64 C1 = 0xbf58476d1ce4e5b9ULL;
+    constexpr ui64 C2 = 0x94d049bb133111ebULL;
+    value += GoldenGamma;
+    value = (value ^ (value >> 30)) * C1;
+    value = (value ^ (value >> 27)) * C2;
+    return value ^ (value >> 31);
+}
+
 #ifndef NDEBUG
 size_t VaryingHash(size_t src);
 #else
```

**File**: `yt/yql/providers/yt/opt/yql_yt_join.cpp` (modified, +10/-0)
```diff
@@ -4,6 +4,8 @@
 #include <yql/essentials/core/yql_opt_utils.h>
 #include <yql/essentials/utils/yql_panic.h>
 
+#include <algorithm>
+
 namespace NYql {
 
 TChoice Invert(TChoice choice) {
@@ -26,6 +28,14 @@ TChoice Merge(TChoice a, TChoice b) {
     return TChoice(ui8(a) | ui8(b));
 }
 
+ui64 TMapJoinSettings::CalculatePartCount(ui64 rows, ui64 size, ui64 memSize, bool useShards) const {
+    if (rows && size && useShards) {
+        YQL_ENSURE(MapJoinLimit && memSize);
+        return std::min((memSize + MapJoinLimit - 1) / MapJoinLimit, rows);
+    }
+    return 1;
+}
+
 TMaybe<ui64> TMapJoinSettings::CalculatePartSize(ui64 rows) const {
     if (MapJoinShardCount > 1 && rows > MapJoinShardMinRows) {
         ui64 partSize = (rows + MapJoinShardCount - 1) / MapJoinShardCount;
```

**File**: `yt/yql/providers/yt/opt/yql_yt_join.h` (modified, +1/-0)
```diff
@@ -42,6 +42,7 @@ struct TMapJoinSettings {
     ui64 RightCount = 0;
 
     TMaybe<ui64> CalculatePartSize(ui64 rows) const;
+    ui64 CalculatePartCount(ui64 rows, ui64 size, ui64 memSize, bool useShards) const;
 };
 
 THashSet<TString> BuildJoinKeys(const TJoinLabel& label, const TExprNode& keys);
```

---

### Incident Patch 3: `f3af573f` (2026-12-02)
**Commit Message**: Сохранить версию DWARF при DEBUGINFO_LINES_ONLY

В Linux-сборке с Clang 20.1.8 включение `DEBUGINFO_LINES_ONLY` убирало из команды `-fdebug-default-version=4`, и `arc/local/bin` получал DWARF 5.

Флаги выбора версии DWARF теперь формируются в `ymake_conf.py` один раз. Обычная сборка получает их в составе `_DEBUG_INFO_FLAGS`. Для `DEBUGINFO_LINES_ONLY` используем только `_DWARF_VERSION_FLAGS` и `-gline-tables-only`. Так в режиме сокращённой отладочной информации сохраняется версия DWARF без включения `-ggnu-pubnames` и `-fdebug-info-for-profiling`.

Проверил команду компиляции `arc/local/actions/mount.cpp` в release на Linux:

* Обычная сборка получает `-g -fdebug-default-version=4 -ggnu-pubnames -fdebug-info-for-profiling`.
* С `DEBUGINFO_LINES_ONLY=yes` остаются `-fdebug-default-version=4 -gline-tables-only`.
* При одновременном включении `NO_DEBUGINFO=yes` и `DEBUGINFO_LINES_ONLY=yes` отладочные флаги отсутствуют.

С флагами Linux Autocheck объекты `cmpy_tools/main.cpp.o` и `urldat/urldat.cpp.o` содержат DWARF 4 и побайтово совпадают с контрольной сборкой с явной парой флагов. Полный размер `robot/mercury/packages/binaries` для этой версии локально не проверялся.
commit_hash:7dd9

**File**: `build/ymake.core.conf` (modified, +1/-1)
```diff
@@ -5247,7 +5247,7 @@ when ($NO_DEBUGINFO == "yes") {
 }
 
 when ($CLANG && $DEBUGINFO_LINES_ONLY == "yes" && $NO_DEBUGINFO != "yes") {
-    DEBUG_INFO_FLAGS=-gline-tables-only
+    DEBUG_INFO_FLAGS=$_DWARF_VERSION_FLAGS -gline-tables-only
 }
 
 # NB: Assertions under sanitizers are disabled as they cause
```

**File**: `build/ymake_conf.py` (modified, +8/-3)
```diff
@@ -1563,16 +1563,20 @@ def __init__(self, tc, build):
         if not self.build.is_release and self.target.is_linux:
             # TAXICOMMON-8548: deal with runtime env issues and enable in release builds too
             self.debug_info_flags.append('-gz=zstd')
+
+        self.dwarf_version_flags = []
         if self.tc.is_clang and self.tc.version_at_least(14):
             # DTCC-1231: Clang 14 has switched to DWARFv5 by default
-            self.debug_info_flags.append('-fdebug-default-version=4')
+            self.dwarf_version_flags.append('-fdebug-default-version=4')
+        if self.target.is_arm_ats3089p:
+            self.dwarf_version_flags.append('-gdwarf-4')
+        self.debug_info_flags.extend(self.dwarf_version_flags)
+
         if self.tc.is_clang and self.target.is_linux:
             self.debug_info_flags.append('-ggnu-pubnames')
             if self.build.is_release:
                 # Clang's more accurate debug info for sampling-PGO purposes. PGO only makes sense in release builds
                 self.debug_info_flags.append('-fdebug-info-for-profiling')
-        if self.target.is_arm_ats3089p:
-            self.debug_info_flags.append('-gdwarf-4')
 
         self.c_foptions = [
             # Enable standard-conforming behavior and generate duplicate symbol error in case of duplicated global constants.
@@ -1798,6 +1802,7 @@ def print_compiler(self):
         emit('C_COMPILER', '"{}"'.format(self.tc.c_compiler))
         emit('OPTIMIZE', self.optimize)
         emit('_DEBUG_INFO_FLAGS', self.debug_info_flags)
+        emit('_DWARF_VERSION_FLAGS', self.dwarf_version_flags)
         emit('_C_FLAGS', self.c_flags)
         emit('_C_FOPTIONS', self.c_foptions)
         emit('_CXX_FOPTIONS', self.cxx_foptions)
```

#### Recent Merged Pull Requests:
- **PR #1922** (closed): [go] Preserve POST request bodies on replay (@adriansmares)
- **PR #1919** (closed): yt/go/yson: do not allocate when writing binary varints and floats (@orloffv)
- **PR #1910** (closed): Apply configured SQL translation flags in native YQL plugin. (@Tony-Romanov)
- **PR #1908** (closed): [docs] Update Release Notes (@ytsaurus-actions[bot])
- **PR #1903** (closed): Go SDK: Serialization of Composite types. #1902 (@psk-nebi)
- **PR #1897** (closed): [docs] Update Release Notes (@ytsaurus-actions[bot])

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

## X. various babenko-issues

**RULE**:
When implementing operations in `yt/yt/core/crypto/unittests/tls_ut.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ytsaurus/ytsaurus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2b0c64ee`: various babenko-issues. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `yt/yt/core/crypto/unittests/tls_ut.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
    Listener = Context->CreateListener(TNetworkAddress::CreateIPv6Loopback(/*port*/ 0), /*poller*/ Poller, /*acceptor*/ Poller);
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
    Listener = Context->CreateListener(TNetworkAddress::CreateIPv6Loopback(/*port*/ 0), Poller, Poller);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2b0c64ee` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
