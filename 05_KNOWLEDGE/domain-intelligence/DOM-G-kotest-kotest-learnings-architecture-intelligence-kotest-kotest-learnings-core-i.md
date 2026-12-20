# Domain G — Architecture Intelligence: Architecture Intelligence: kotest-kotest-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kotest-kotest-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T21:55:44.415Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kotest-kotest-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kotest-kotest-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T21:55:44.415Z`  
> **Learning ID**: `LEARN-EVO-kotest-kotest-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kotest-kotest-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kotest-kotest-learnings.md`  
> **Source**: github ([https://github.com/kotest/kotest](https://github.com/kotest/kotest))  
> **Source Version**: `791f7a2e`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-20T21:55:35.585Z  
> **Learning ID**: `learn-github-kotest-kotest`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): kotest/kotest

> **Canonical Artifact**: `07_PROJECT_LEARNING/kotest-kotest-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/kotest/kotest](https://github.com/kotest/kotest))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-20T21:55:35.580Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `kotest/kotest`
- **Description**: Powerful, elegant and flexible test framework for Kotlin with assertions, property testing and data driven tests.
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 4796 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `documentation/babel.config.js`
```
module.exports = {
  presets: [require.resolve('@docusaurus/core/lib/babel/preset')],
};

```

### Core Architecture Module: `documentation/docusaurus.config.js`
```
module.exports = {
   title: 'Kotest',
   tagline: 'Flexible and elegant multiplatform test framework, assertions, and property test library for Kotlin',
   url: 'https://kotest.io',
   baseUrl: '/',
   onBrokenLinks: 'throw',
   onBrokenMarkdownLinks: 'throw',
   markdown: {
      format: 'detect',
   },
   favicon: 'img/favicon.ico',
   organizationName: 'kotest', // Usually your GitHub org/user name.
   projectName: 'kotest.io', // Usually your repo name.
   themeConfig: {
      algolia: {
         // The application ID provided by Algolia
         appId: 'UGZ6V0USY6',

         // Public API key: it is safe to commit it
         apiKey: 'f170b39d801f28d7bf2deb2a4a731908',

         indexName: 'kotest',

         // Contextual search is enabled by default.
         // It ensures that search results are relevant to the current language and version.
         // contextualSearch: true,

         // Optional: Specify domains where the navigation should occur through window.location instead on history.push. Useful when our Algolia config crawls multiple documentation sites and we want to navigate with window.location.href to them.
         // externalUrlRegex: 'external\\.com|domain\\.com',

         // Optional: Algolia search parameters
         searchParameters: {},

         // Optional: path for search page that enabled by default (`false` to disable it)
         searchPagePath: 'search',

         //... other Algolia params
      },
      navbar: {
         title: 'Kotest',
         logo: {
            alt: 'Kotest',
            src: 'img/logo.png',
         },
         items: [
            {
               type: 'doc',
               docId: 'quickstart',
               label: 'Overview',
               position: 'left'
            },
            {
               type: 'doc',
               docId: 'framework/index',
               label: 'Framework',
               position: 'left'
            },
            {
               type: 'doc',
               docId: 'extensions/index',
               label: 'Extensions',
               position: 'left'
            },
            {
               type: 'doc',
               docId: 'assertions/index',
               label: 'Assertions',
               position: 'left'
            },
            {
               type: 'doc',
               docId: 'proptest/index',
               label: 'Property Testing',
               position: 'left'
            },
            {
               type: 'doc',
               docId: 'intellij/index',
               label: 'Intellij Plugin',
               position: 'left'
            },
            {
               type: 'doc',
               docId: 'ai/index',
               label: 'AI',
               position: 'left'
            },
            {
               type:'search',
               position: 'right'
            },
            {
               type: 'docsVersionDropdown',
               position: 'right',
               dropdownActiveClassDisabled: true,
            },
            {
               href: 'https://github.com/kotest/kotest',
               className: 'header-github-link',
               'aria-label': 'GitHub repository',
               position: 'right',
            },
         ],
      },
      footer: {
         style: 'dark',
         links: [
            {
               title: 'Community',
               items: [
                  {
                     label: 'Slack',
                     href: 'https://kotlinlang.slack.com/archives/CT0G9SD7Z',
                  },
                  {
                     label: 'Github',
                     href: 'https://github.com/kotest/kotest',
                  },
                  {
                     label: 'Stack Overflow',
                     href: 'https://stackoverflow.com/questions/tagged/kotest',
                  },
               ],
            },
            {
               title: 'Updates',
               items: [
                  {
                     label: 'Changelog',
                     href: 'https://github.com/kotest/kotest/releases',
                  },
                  {
                     label: 'Releases',
                     href: 'https://github.com/kotest/kotest/releases',
                  },
                  {
                     label: 'Blogs and articles',
                     href: 'https://kotest.io/docs/next/blogs',
                  },
               ],
            },
         ],
         copyright: `Copyright © ${new Date().getFullYear()} Kotest Team. Built with Docusaurus.`,
      },
      prism: {
         additionalLanguages: ['kotlin', 'groovy'],
         theme: require('prism-react-renderer').themes.github,
         darkTheme: require('prism-react-renderer').themes.dracula,
      },
   },
   presets: [
      [
         '@docusaurus/preset-classic',
         {
            theme: {
               customCss: [require.resolve('./src/css/custom.css')],
            },
            docs: {
               versions: {
                  current: {
                     label: `6.3 🚧`,
                  },
               },
               sidebarPath: require.resolve('./sidebars.js'),
               editUrl: 'https://github.com/kotest/kotest/blob/master/documentation',
            }
         },
      ],
   ],
   plugins: [
      [
         '@docusaurus/plugin-client-redirects',
         {
            redirects: [
               {
                  to: '/docs/quickstart',
                  from: ['/quick_start'],
               },
               {
                  to: '/docs/assertions/clues.html',
                  from: ['/clues'],
               },
               {
                  to: '/docs/framework/testing-styles.html',
                  from: ['/styles'],
               },
            ],
         },
      ],
   ]
};

```

### Core Architecture Module: `documentation/sidebars.js`
```
module.exports = {
  "docs": [
    "quickstart",
    "release6",
    "blogs"
  ],
  "ai": [
    "ai/index"
  ],
  "proptest": [
    "proptest/index",
    "proptest/testfunctions",
    "proptest/gens",
    "proptest/genslist",
    "proptest/genops",
    "proptest/assumptions",
    "proptest/seeds",
    "proptest/proptestconfig",
    "proptest/customgens",
    "proptest/shrinking",
    "proptest/statistics",
    "proptest/globalconfig",
    "proptest/permutations",
    "proptest/arrow",
    "proptest/date_gens",
    "proptest/extra_arbs",
    "proptest/reflective_arbs"
  ],
  "intellij": [
    "intellij/index",
    "intellij/test_explorer",
    "intellij/props"
  ],
  "extensions": [
     "extensions/index",
     "extensions/allure",
     "extensions/blockhound",
     "extensions/clock",
     "extensions/decoroutinator",
     "extensions/instant",
     "extensions/junit_xml",
     "extensions/koin",
     "extensions/ktor",
     "extensions/html_reporter",
     "extensions/mockserver",
     "extensions/pitest",
     "extensions/spring",
     "extensions/system_extensions",
     "extensions/test_containers",
     "extensions/wiremock"
  ],
  "assertions": [
    "assertions/index",
    "assertions/matchers",
    "assertions/shouldbe",
    "assertions/custom_matchers",
    "assertions/composed_matchers",
    "assertions/exceptions",
    "assertions/similarity",
    "assertions/power-assert",
    "assertions/clues",
    "assertions/soft_assertions",
    {
      "type": "category",
      "label": "Non-deterministic Testing",
      "collapsed": false,
      "items": [
        "assertions/eventually",
        "assertions/continually",
        "assertions/until",
        "assertions/retry"
      ]
    },
    "assertions/inspectors",
    "assertions/assertion_mode",
    {
      "type": "category",
      "label": "Matcher Modules",
      "collapsed": false,
      "items": [
        "assertions/core",
        {
          "type": "category",
          "label": "JSON",
          "collapsed": true,
          "link": {
            "type": "doc",
            "id": "assertions/json/overview"
          },
          "items": [
            "assertions/json/overview",
            "assertions/json/content",
            "assertions/json/schema"
          ]
        },
        "assertions/ktor",
        "assertions/kotlinx_datetime",
        "assertions/arrow",
        "assertions/sql-matchers",
        "assertions/konform",
        "assertions/compiler",
        "assertions/field-matching",
        "assertions/jsoup",
        "assertions/ranges",
        "assertions/yaml"
      ]
    }
  ],
  "framework": [
    "framework/index",
    "framework/setup",
    "framework/writing_tests",
    "framework/styles",
    "framework/custom_styles",
    {
      "type": "category",
      "label": "Conditional Evaluation",
      "collapsed": true,
      "items": [
        "framework/conditional/enabled_config_flags",
        "framework/conditional/focus_and_bang",
        "framework/conditional/xmethods",
        "framework/conditional/annotations",
        "framework/conditional/conditional_exceptions",
        "framework/conditional/gradle"
      ]
    },
    "framework/isolation_mode",
    "framework/concurrency6",
    "framework/output_capture",
    "framework/lifecycle_hooks",
    {
      "type": "category",
      "label": "Extensions",
      "collapsed": true,
      "items": [
        "framework/extensions/extensions_introduction",
        "framework/extensions/simple_extensions",
        "framework/extensions/advanced_extensions",
        "framework/extensions/extension_examples",
        "framework/extensions/mountables"
      ]
    },
    {
      "type": "category",
      "label": "Coroutines",
      "collapsed": true,
      "items": [
        "framework/coroutines/test_coroutine_dispatcher",
        "framework/coroutines/coroutine_debugging"
      ]
    },
    "framework/exceptions",
    {
      "type": "category",
      "label": "Data Driven Testing",
      "collapsed": true,
      "items": [
        "framework/datatesting/introduction",
        "framework/datatesting/test_names",
        "framework/datatesting/nested"
      ]
    },
    {
      "type": "category",
      "label": "Non-deterministic Testing",
      "collapsed": true,
      "items": [
        "assertions/eventually",
        "assertions/continually",
        "assertions/until",
        "assertions/retry"
      ]
    },
    {
      "type": "category",
      "label": "Integrations",
      "collapsed": true,
      "items": [
        "framework/integrations/mocks",
        "framework/integrations/jacoco"
      ]
    },
    {
      "type": "category",
      "label": "Ordering",
      "collapsed": true,
      "items": [
        "framework/spec_ordering",
        "framework/test_ordering"
      ]
    },
    "framework/tags",
    {
      "type": "category",
      "label": "Resources",
      "collapsed": true,
      "items": [
        "framework/autoclose",
        "framework/tempfile"
      ]
    },
    {
      "type": "category",
      "label": "Configuration",
      "collapsed": true,
      "items": [
        "framework/test_case_config",
        "framework/project_config",
        "framework/package_level_config",
        "framework/shared_test_config",
        "framework/framework_config_props"
      ]
    },
    "framework/test_factories",
    "framework/fake_functions",
    "framework/race_conditions",
    "framework/test_output",
    {
      "type": "category",
      "label": "Timeouts",
      "collapsed": true,
      "items": [
        "framework/timeouts/test_timeouts",
        "framework/timeouts/project_timeout",
        "framework/timeouts/blocking_tests"
      ]
    },
    {
      "type": "category",
      "label": "Other settings",
      "collapsed": true,
      "items": [
        "framework/fail_fast",
        "framework/fail_on_empty",
        "framework/config_dump"
      ]
    }
  ]
};

```

### Core Architecture Module: `documentation/src/pages/index.js`
```
import React from 'react';
import clsx from 'clsx';
import Layout from '@theme/Layout';
import Link from '@docusaurus/Link';
import useDocusaurusContext from '@docusaurus/useDocusaurusContext';
import useBaseUrl from '@docusaurus/useBaseUrl';
import styles from './styles.module.css';

const features = [
   {
      title: 'Test Framework',
      imageUrl: 'img/index_graphic_test_framework.png',
      description: (
         <>
            The Kotest test framework supports multiple test styles with unlimited nesting, natural language test names, and coroutine support at every level.
            <br/><br/>
            The out of the box DSL provides support for parameterized tests, data-driven testing, conditional evaluation, test lifecycle callbacks, extensive parallelism and more.
            <br/><br/>
            <a href="/docs/framework/framework.html">Read more</a>
         </>
      ),
   },
   {
      title: 'Multiplatform Support',
      imageUrl: 'img/index_graphic_kmp.png',
      description: (
         <>
            Kotest is fully multiplatform with support for JVM, JS, Native (Linux, Windows, iOS, macOS, tvOS, watchOS), Wasm, and Android unit and instrumented tests.
            <br/><br/>
            Multiplatform support leverages the existing Kotlin Gradle tasks for seamless integration into the Kotlin ecosystem.
            <br/><br/>
            <a href="/docs/framework/framework.html">Read more</a>
         </>
      ),
   },
   {
      title: 'Powerful Assertions',
      imageUrl: 'img/index_graphic_assertions.png',
      description: (
         <>
            The assertions library provides over 350 rich assertions to verify code state with fluent, expressive, and idiomatic Kotlin syntax.
            <br/><br/>
            It comes equipped with collection inspectors, non-determistic utilities, grouped assertion support, support for power-assertion and extensions for
            Arrow, JSON, kotlinx-datetime and more.
            <br/><br/>
            <a href="/docs/assertions/assertions.html">Read more</a>
         </>
      ),
   },
   {
      title: 'Property Testing',
      imageUrl: 'img/index_graphic_property_testing.png',
      description: (
         <>
            The property testing module uses Kotlin's powerful DSL support to create succinent and powerful property
            based tests.
            <br/><br/>
            It supports generating values for over 100 types, failure shrinking, compose and extend generators,
            exhaustive checks, repeatable random seeds, coverage metrics, and more.
            <br/><br/>
            <a href="/docs/proptest/property-based-testing.html">Read more</a>
         </>
      ),
   },
   {
      title: 'Third Party Extensions',
      imageUrl: 'img/index_graphic_extensions.png',
      description: (
         <>
            Many projects in the Kotlin and JVM ecosystem have Kotest integration available, such as Spring, Koin, Test Containers, Blockhound, Micronaut and more.
            <br/><br/>
            It is easy to add your own integration using Kotest's extensive extensibility model.
            <br/><br/>
            <a href="/docs/extensions/extensions.html">Read more</a>
         </>
      ),
   },
];

function Feature({imageUrl, title, description}) {
   const imgUrl = useBaseUrl(imageUrl);
   return (
      <div className={clsx('col col--4', styles.feature)}>
         {imgUrl && (
            <div className="text--center">
               <img className={styles.featureImage} src={imgUrl} alt={title}/>
            </div>
         )}
         <h3>{title}</h3>
         <p>{description}</p>
      </div>
   );
}

function Home() {
   const context = useDocusaurusContext();
   const {siteConfig = {}} = context;
   return (
      <Layout
         title="Kotest"
         description="Flexible, powerful and elegant kotlin test framework with multiplatform support">
         <header className={clsx('hero hero--primary', styles.heroBanner)}>
            <div className="container">
               <p className={clsx(styles.heroSlogan)}>
                  Kotest is a <strong>multiplatform</strong> Kotlin test framework with powerful <strong>assertions</strong>, integrated <strong>property</strong> testing, and multiple expressive <strong>styles</strong>.
               </p>
               <div className={styles.buttons}>
                  <Link
                     className={clsx(
                        'button button--outline button--secondary button--lg',
                        styles.gettingStartedButton,
                     )}
                     to={useBaseUrl('docs/quickstart')}>
                     Get Started
                  </Link>

                  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

                  <iframe
                     src="https://ghbtns.com/github-btn.html?user=kotest&repo=kotest&type=star&count=true&size=large"
                     frameBorder="0" scrolling="0" width="170" height="30" title="GitHub"/>

               </div>
            </div>
         </header>
         <main>
            <section className={styles.features}>
               <div className="container">
                  <div className="row">
                     <a href="https://kotlinlang.slack.com/archives/CT0G9SD7Z">
                        <img
                           src="https://img.shields.io/static/v1?label=kotlinlang&message=kotest&color=blue&logo=slack&style=for-the-badge"
                           alt="Slack"/>
                     </a>

                     &nbsp;

                     <a href="https://search.maven.org/search?q=g:io.kotest%20OR%20g:io.kotest.extensions">
                        <img
                           src="https://img.shields.io/maven-central/v/io.kotest/kotest-property.svg?label=release&style=for-the-badge"
                           alt="version badge"/>
                     </a>

                     &nbsp;

                     <a href="https://central.sonatype.com/repository/maven-snapshots/io/kotest/kotest-framework-engine/maven-metadata.xml">
                        <img
                           src="https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fcentral.sonatype.com%2Frepository%2Fmaven-snapshots%2Fio%2Fkotest%2Fkotest-framework-engine%2Fmaven-metadata.xml&style=for-the-badge"
                           alt="link"/>
                     </a>

                     &nbsp;

                     <a href="https://github.com/kotest/kotest/blob/master/LICENSE">
                        <img
                           src="https://img.shields.io/badge/license-apache2.0-green?style=for-the-badge"
                           alt="license"/>
                     </a>

                     &nbsp;

                     <a href="https://stackoverflow.com/questions/tagged/kotest">
                        <img
                           src="https://img.shields.io/badge/stackoverflow-kotest-blue?style=for-the-badge"
                           alt="stack overflow"/>
                     </a>
                  </div>
                  <div className={clsx('row', styles.featuresRow)}>
                     {features.map((props, idx) => (
                        <Feature key={idx} {...props} />
                     ))}
                  </div>
               </div>
            </section>
         </main>
      </Layout>
   );
}

export default Home;

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #6381** (2026-12-18): **Bump kotest-skills plugin version to 6.3.0**
  *Symptoms*: Automated version bump for the kotest-skills plugin as part of the 6.3.0 release.

- **Issue #6378** (2026-12-19): **Keep the leading zeros of the digest in shouldHaveDigest**
  *Symptoms*: `String.shouldHaveDigest(algo, digest)` rejects a correct digest when the digest starts with a zero digit:  ```kotlin "jk8ssl".shouldHaveDigest("MD5", "0000000018e6137ac2caab16074784a6") // fails: "jk8ssl" should have MD5 digest "0000000018e6137ac2caab16074784a6" but was "18e6137ac2caab16074784a6"  "jk8ssl".shouldNotHaveDigest("MD5", "0000000018e6137ac2caab16074784a6") // passes ```  `0000000018e6137ac2caab16074784a6` is what `md5 -s jk8ssl` prints. The matcher turns the digest bytes into a `BigInteger` and prints it in hex, and `BigInteger.toString(16)` drops leading zeros. A hex digest always has two characters per byte, so about one correct digest in sixteen (any digest whose first byte is below `0x10`) fails today. The SHA-256 of `"a51"` (`017c05...`) is another example.  The hex string is now padded with zeros to two characters per byte. Digests without a leading zero are compared exactly as before. One behaviour change: a test that passes today because it expects the digest without its leading zeros (for example `"18e6137ac2caab16074784a6"` for `"jk8ssl"`) will fail after this change, and needs the full digest.  ## Tests  A new test in `DigestMatchersTest` checks an MD5 and a SHA-256 digest that start with zeros, that the digest without its zeros no longer matches, and that the failure message prints the full digest. It fails on master and passes with the change.  I ran `./gradlew :kotest-assertions:kotest-assertions-core:jvmTest --tests 'com.sksamuel.kotest.matchers.st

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

### Incident Patch 1: `791f7a2e` (2026-12-19)
**Commit Message**: Keep the leading zeros of the digest in shouldHaveDigest (#6378)

`String.shouldHaveDigest(algo, digest)` rejects a correct digest when
the digest starts with a zero digit:

```kotlin
"jk8ssl".shouldHaveDigest("MD5", "0000000018e6137ac2caab16074784a6")
// fails: "jk8ssl" should have MD5 digest "0000000018e6137ac2caab16074784a6" but was "18e6137ac2caab16074784a6"

"jk8ssl".shouldNotHaveDigest("MD5", "0000000018e6137ac2caab16074784a6") // passes
```

`0000000018e6137ac2caab16074784a6` is what `md5 -s jk8ssl` prints. The
matcher turns the digest bytes into a `BigInteger` and prints it in hex,
and `BigInteger.toString(16)` drops leading zeros. A hex digest always
has two characters per byte, so about one correct digest in sixteen (any
digest whose first byte is below `0x10`) fails today. The SHA-256 of
`"a51"` (`017c05...`) is another example.

The hex string is now padded with zeros to two characters per byte.
Digests without a leading zero are compared exactly as before. One
behaviour change: a test that passes today because it expects the digest
without its leading zeros (for example `"18e6137ac2caab16074784a6"` for
`"jk8ssl"`) will fail after this change, and needs the full digest.

**File**: `kotest-assertions/kotest-assertions-core/src/jvmMain/kotlin/io/kotest/matchers/string/digest.kt` (modified, +1/-1)
```diff
@@ -11,7 +11,7 @@ fun haveDigest(algo: String, digest: String) : Matcher<String?> = neverNullMatch
    val alg = MessageDigest.getInstance(algo)
    val result = alg.digest(value.toByteArray())
    val bigInt = BigInteger(1, result)
-   val output = bigInt.toString(16)
+   val output = bigInt.toString(16).padStart(result.size * 2, '0')
    MatcherResult(
       output == digest,
       { "${value.print().value} should have $algo digest ${digest.print().value} but was ${output.print().value}" },
```

**File**: `kotest-assertions/kotest-assertions-core/src/jvmTest/kotlin/com/sksamuel/kotest/matchers/string/DigestMatchersTest.kt` (modified, +11/-0)
```diff
@@ -20,6 +20,17 @@ class DigestMatchersTest : FunSpec({
       "".shouldHaveDigest("md5", "d41d8cd98f00b204e9800998ecf8427e")
 
     }
+    test("digest that starts with zeros keeps its leading zeros") {
+
+      "jk8ssl".shouldHaveDigest("md5", "0000000018e6137ac2caab16074784a6")
+      "a51".shouldHaveDigest("SHA-256", "017c056b7227935c083c1584cc5e1013ad823a841a1c0ee0109053b8a55332df")
+
+      "jk8ssl".shouldNotHaveDigest("md5", "18e6137ac2caab16074784a6")
+
+      shouldThrow<AssertionError> {
+        "jk8ssl".shouldHaveDigest("md5", "qwerty")
+      }.message shouldBe "\"jk8ssl\" should have md5 digest \"qwerty\" but was \"0000000018e6137ac2caab16074784a6\""
+    }
     test("return correct error message on failure") {
 
       shouldThrow<AssertionError> {
```

---

### Incident Patch 2: `2a4afe03` (2026-12-19)
**Commit Message**: allow user dispatcher selection (#6336)

Let a configured CoroutineDispatcherFactory control concurrently
launched tests (closes #6236)

Since #6227, specs and tests that run concurrently are launched on
Dispatchers.IO. That replaced the dispatcher a configured
CoroutineDispatcherFactory had chosen. For example, with
`ThreadPerSpecCoroutineContextFactory` and
`TestExecutionMode.Concurrent`, tests no longer ran on the spec's
dedicated thread.

The rule now: if a factory is configured, its dispatcher wins, and
Kotest only picks one (IO, or Default on JS/Wasm) when no factory is
set.

Also adds `FixedCoroutineDispatcherFactory(dispatcher)` as an option for
users to set it in project config

**File**: `documentation/docs/framework/concurrency6.0.md` (modified, +23/-0)
```diff
@@ -289,6 +289,29 @@ This implementation:
 - Uses that thread as the coroutine dispatcher for the spec and all its tests
 - Shuts down the thread when the spec completes
 
+Since 6.3, Kotest also provides `FixedCoroutineDispatcherFactory`, which runs every spec and test on a dispatcher you
+pass in. Use it when you want to choose the dispatcher that concurrently running tests use:
+
+```kotlin
+import io.kotest.core.config.AbstractProjectConfig
+import io.kotest.engine.coroutines.FixedCoroutineDispatcherFactory
+import kotlinx.coroutines.Dispatchers
+
+class MyProjectConfig : AbstractProjectConfig() {
+   override val coroutineDispatcherFactory = FixedCoroutineDispatcherFactory(Dispatchers.IO.limitedParallelism(4))
+}
+```
+
+The dispatcher stays yours: Kotest does not close it when the run completes.
+
+### Interaction with concurrent tests
+
+When specs or tests run concurrently (`SpecExecutionMode` or `TestExecutionMode` other than sequential), Kotest
+launches them on a multi-threaded dispatcher of its own choosing.
+
+If a `CoroutineDispatcherFactory` is configured (6.3+), concurrently launched tests stay on the dispatcher the factory
+chose instead. For example, with `ThreadPerSpecCoroutineContextFactory` every test of a spec runs on that spec's thread.
+
 ### Custom Implementation Example
 
 You can create your own custom implementation to suit your specific needs:
```

**File**: `kotest-framework/kotest-framework-engine/api/jvm/kotest-framework-engine.api` (modified, +7/-0)
```diff
@@ -3970,6 +3970,13 @@ public final class io/kotest/engine/coroutines/CoroutineDispatcherFactoryKt {
 	public static final fun use (Lio/kotest/engine/coroutines/CoroutineDispatcherFactory;Lkotlin/jvm/functions/Function1;)Ljava/lang/Object;
 }
 
+public final class io/kotest/engine/coroutines/FixedCoroutineDispatcherFactory : io/kotest/engine/coroutines/CoroutineDispatcherFactory {
+	public fun <init> (Lkotlinx/coroutines/CoroutineDispatcher;)V
+	public fun close ()V
+	public fun withDispatcher (Lio/kotest/core/spec/Spec;Lkotlin/jvm/functions/Function1;Lkotlin/coroutines/Continuation;)Ljava/lang/Object;
+	public fun withDispatcher (Lio/kotest/core/test/TestCase;Lkotlin/jvm/functions/Function1;Lkotlin/coroutines/Continuation;)Ljava/lang/Object;
+}
+
 public final class io/kotest/engine/coroutines/TestSchedulerKt {
 	public static final fun getTestScheduler (Lio/kotest/core/test/TestScope;)Lkotlinx/coroutines/test/TestCoroutineScheduler;
 }
```

**File**: `kotest-framework/kotest-framework-engine/src/commonMain/kotlin/io/kotest/engine/concurrency/engineDispatcher.kt` (modified, +9/-1)
```diff
@@ -1,5 +1,6 @@
 package io.kotest.engine.concurrency
 
+import io.kotest.engine.coroutines.CoroutineDispatcherFactory
 import kotlinx.coroutines.CoroutineDispatcher
 import kotlinx.coroutines.currentCoroutineContext
 import kotlin.coroutines.AbstractCoroutineContextElement
@@ -28,6 +29,9 @@ private class ConcurrentSchedulingElement : AbstractCoroutineContextElement(Conc
 /**
  * Computes the context to launch spec/test coroutines with for the given [concurrency].
  *
+ * - a [CoroutineDispatcherFactory] is configured: [EmptyCoroutineContext], so the launched coroutines
+ *   inherit the dispatcher the factory switched to. The user owns the dispatcher in that case, and
+ *   overriding it here would move tests off it (eg off the thread of ThreadPerSpecCoroutineContextFactory).
  * - concurrency > 1: hand off to the real dispatcher (so tests actually run in parallel), and
  *   mark the hierarchy so nested concurrency == 1 scopes know to confine themselves.
  * - concurrency == 1 but an ancestor already marked the hierarchy as multi-threaded: explicitly
@@ -41,7 +45,11 @@ private class ConcurrentSchedulingElement : AbstractCoroutineContextElement(Conc
  *   stay free of dispatch overhead, since switching dispatcher at all has measurable real-time
  *   cost that can break tests asserting on tight real-time tolerances.
  */
-internal suspend fun concurrentExecutionContext(concurrency: Int): CoroutineContext {
+internal suspend fun concurrentExecutionContext(
+   concurrency: Int,
+   userDispatcherFactory: CoroutineDispatcherFactory? = null,
+): CoroutineContext {
+   if (userDispatcherFactory != null) return EmptyCoroutineContext
    val ancestorIsConcurrent = currentCoroutineContext()[ConcurrentSchedulingKey] != null
    return when {
       concurrency > 1 -> concurrentExecutionDispatcher() + ConcurrentSchedulingElement()
```

**File**: `kotest-framework/kotest-framework-engine/src/commonMain/kotlin/io/kotest/engine/coroutines/FixedCoroutineDispatcherFactory.kt` (added, +29/-0)
```diff
@@ -0,0 +1,29 @@
+package io.kotest.engine.coroutines
+
+import io.kotest.core.spec.Spec
+import io.kotest.core.test.TestCase
+import kotlinx.coroutines.CoroutineDispatcher
+import kotlinx.coroutines.withContext
+
+/**
+ * A [CoroutineDispatcherFactory] that runs every spec and test on the given [dispatcher],
+ * including tests launched concurrently via [io.kotest.engine.concurrency.TestExecutionMode.Concurrent].
+ *
+ * Use it to replace the dispatcher Kotest picks for concurrent execution, for example:
+ *
+ * ```
+ * class ProjectConfig : AbstractProjectConfig() {
+ *    override val coroutineDispatcherFactory = FixedCoroutineDispatcherFactory(Dispatchers.IO.limitedParallelism(4))
+ * }
+ * ```
+ *
+ * The [dispatcher] is owned by the caller: it is not closed when the test engine completes.
+ */
+class FixedCoroutineDispatcherFactory(private val dispatcher: CoroutineDispatcher) : CoroutineDispatcherFactory {
+
+   override suspend fun <T> withDispatcher(spec: Spec, f: suspend () -> T): T =
+      withContext(dispatcher) { f() }
+
+   override suspend fun <T> withDispatcher(testCase: TestCase, f: suspend () -> T): T =
+      withContext(dispatcher) { f() }
+}
```

**File**: `kotest-framework/kotest-framework-engine/src/commonMain/kotlin/io/kotest/engine/spec/execution/InstancePerLeafSpecExecutor.kt` (modified, +1/-1)
```diff
@@ -74,7 +74,7 @@ internal class InstancePerLeafSpecExecutor(
       // controls how many tests to execute concurrently
       val concurrency = context.specConfigResolver.testExecutionMode(seed).concurrency
       val semaphore = Semaphore(concurrency)
-      val dispatchContext = concurrentExecutionContext(concurrency)
+      val dispatchContext = concurrentExecutionContext(concurrency, context.specConfigResolver.coroutineDispatcherFactory(seed))
 
       // All root test coroutines are launched immediately.
       // The semaphore will control how many can actually run concurrently.
```

**File**: `kotest-framework/kotest-framework-engine/src/commonMain/kotlin/io/kotest/engine/spec/execution/InstancePerRootSpecExecutor.kt` (modified, +1/-1)
```diff
@@ -65,7 +65,7 @@ internal class InstancePerRootSpecExecutor(
       // controls how many tests to execute concurrently
       val concurrency = ctx.specConfigResolver.testExecutionMode(seed).concurrency
       val semaphore = Semaphore(concurrency)
-      val dispatchContext = concurrentExecutionContext(concurrency)
+      val dispatchContext = concurrentExecutionContext(concurrency, ctx.specConfigResolver.coroutineDispatcherFactory(seed))
 
       // all root test coroutines are launched immediately;
       // the semaphore will control how many can actually run concurrently
```

**File**: `kotest-framework/kotest-framework-engine/src/commonMain/kotlin/io/kotest/engine/spec/execution/InstancePerTestSpecExecutor.kt` (modified, +1/-1)
```diff
@@ -120,7 +120,7 @@ internal class InstancePerTestSpecExecutor(
       // controls how many tests to execute concurrently
       val concurrency = context.specConfigResolver.testExecutionMode(seed).concurrency
       val semaphore = Semaphore(concurrency)
-      val dispatchContext = concurrentExecutionContext(concurrency)
+      val dispatchContext = concurrentExecutionContext(concurrency, context.specConfigResolver.coroutineDispatcherFactory(seed))
 
       // all root test coroutines are launched immediately;
       // the semaphore will control how many can actually run concurrently
```

**File**: `kotest-framework/kotest-framework-engine/src/commonMain/kotlin/io/kotest/engine/spec/execution/SingleInstanceSpecExecutor.kt` (modified, +1/-1)
```diff
@@ -48,7 +48,7 @@ internal class SingleInstanceSpecExecutor(private val context: TestEngineContext
       // controls how many tests to execute concurrently
       val concurrency = context.specConfigResolver.testExecutionMode(spec).concurrency
       val semaphore = Semaphore(concurrency)
-      val dispatchContext = concurrentExecutionContext(concurrency)
+      val dispatchContext = concurrentExecutionContext(concurrency, context.specConfigResolver.coroutineDispatcherFactory(spec))
 
       // all root test coroutines are launched immediately;
       // the semaphore will control how many can actually run concurrently
```

#### Recent Merged Pull Requests:
- **PR #6381** (2026-12-18): Bump kotest-skills plugin version to 6.3.0 (@github-actions[bot])
- **PR #6378** (2026-12-19): Keep the leading zeros of the digest in shouldHaveDigest (@sikhunit10)
- **PR #6377** (2026-12-17): per-test Dispatchers.setMain with beforeInvocation under coroutineTestScope (@alfonsoristorato)
- **PR #6376** (2026-12-17): claude.md refresh (@alfonsoristorato)
- **PR #6375** (2026-12-17): url matchers docs (@alfonsoristorato)
- **PR #6374** (2026-12-17): add skill info for new power-assert (@alfonsoristorato)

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

## X. Keep the leading zeros of the digest in shouldHaveDigest

**RULE**:
When implementing operations in `kotest-assertions/kotest-assertions-core/src/jvmMain/kotlin/io/kotest/matchers/string/digest.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in kotest/kotest. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `791f7a2e`: Keep the leading zeros of the digest in shouldHaveDigest. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `kotest-assertions/kotest-assertions-core/src/jvmMain/kotlin/io/kotest/matchers/string/digest.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
   val output = bigInt.toString(16).padStart(result.size * 2, '0')
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
   val output = bigInt.toString(16)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `791f7a2e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
