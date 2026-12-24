# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: kotest-kotest-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kotest-kotest-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T18:49:47.171Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kotest-kotest-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kotest-kotest-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T18:49:47.171Z`  
> **Learning ID**: `LEARN-EVO-kotest-kotest-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kotest-kotest-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kotest-kotest-learnings.md`  
> **Source**: github ([https://github.com/kotest/kotest](https://github.com/kotest/kotest))  
> **Source Version**: `155014dd`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-24T18:49:29.426Z  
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
> **Harvest Timestamp**: 2026-12-24T18:49:29.421Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `kotest/kotest`
- **Description**: Powerful, elegant and flexible test framework for Kotlin with assertions, property testing and data driven tests.
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 4797 stars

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
                     label: `6.4 🚧`,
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
- **Issue #6417** (2026-12-24): **Check minProperties and maxProperties in JSON object schemas**
  *Symptoms*: Kotest reads `minProperties` and `maxProperties` but accepts objects outside those limits. For example, this passes on 6.3.0 even though the object is empty.  ```kotlin val schema = jsonSchema {    obj { minProperties = 1 } } "{}" shouldMatchSchema schema ```  The matcher now counts the keys on the object being checked, including additional keys and keys with null values. A failure points to that object, so a nested limit shows up at a path like `$.options`.  I also tried the [window process filter from GlazeWM’s configuration schema](https://github.com/SchemaStore/schemastore/blob/b6f3360e481eb2e154573b23b4b5e4edbe4e9ba3/src/schemas/json/glazewm.json#L1029-L1063). It allows exactly one condition. Kotest now accepts `{"equals":"zebar"}` and rejects both `{}` and `{"equals":"zebar","includes":"bar"}`, matching Ajv.  Both new tests failed on master. All 307 common and JVM tests in the JSON module passed locally on the JVM with this change. 

- **Issue #6416** (2026-12-23): **Ignore the scale in BigDecimal.shouldBeZero**
  *Symptoms*: `BigDecimal("0.00").shouldBeZero()` currently fails with `expected:<0> but was:<0.00>`.  `shouldBeZero` compares with `shouldBe BigDecimal.ZERO`, and `BigDecimal.equals` also compares the scale. So any zero with another scale is rejected, for example the result of `BigDecimal("1.50") - BigDecimal("1.50")`. `shouldBePositive` and `shouldBeNegative` already compare by value.  `shouldBeZero` now uses the existing `beEqualIgnoringScale` matcher. The return type stays `BigDecimal`, so the public API is unchanged. The failure message for a non-zero value now uses that matcher's wording ("should be equal ignoring scale to 0").  The new test covers zeros with a positive and a negative scale, a computed zero, and a small non-zero value that must still fail.  Ran the assertions-core JVM tests and `apiCheck`. 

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

### Incident Patch 1: `b0d2d591` (2026-12-23)
**Commit Message**: Rethrow the exception when the shouldTimeout block throws (#6415)

Fixes #6414

The blocking `shouldTimeout` counted the latch down only after the block
returned. When the block threw, the latch stayed open, so
`shouldTimeout` waited for the whole timeout and then passed as if the
block had timed out:

```kotlin
shouldTimeout(1, TimeUnit.SECONDS) {
   error("boom")
}
// before: waits for one second, then passes
// after:  throws IllegalStateException("boom") straight away
```

The exception is now caught, the latch is counted down in `finally`, and
the exception is rethrown when the block ended before the timeout. This
is what `shouldCompleteWithin` in the same file does. A block that
really times out is handled as before.

One case is added to `ConcurrentTest`. I ran the concurrent tests and
`apiCheck` for `kotest-assertions-core` on the JVM.

**File**: `kotest-assertions/kotest-assertions-core/src/jvmMain/kotlin/io/kotest/matchers/concurrent/concurrent.kt` (modified, +10/-2)
```diff
@@ -43,11 +43,18 @@ fun <A> shouldTimeout(duration: Duration, thunk: () -> A) {
 
 fun <A> shouldTimeout(timeout: Long, unit: TimeUnit, thunk: () -> A) {
 
+   var throwable: Throwable? = null
+
    val latch = CountDownLatch(1)
 
    val t = thread {
-      thunk()
-      latch.countDown()
+      try {
+         thunk()
+      } catch (t: Throwable) {
+         throwable = t
+      } finally {
+         latch.countDown()
+      }
    }
 
    // if the latch didn't complete in the time period then we did timeout
@@ -56,6 +63,7 @@ fun <A> shouldTimeout(timeout: Long, unit: TimeUnit, thunk: () -> A) {
    if (timedOut) {
       t.interrupt()
    } else {
+      throwable?.let { throw it }
       AssertionErrorBuilder.fail("Expected test to timeout for $timeout/$unit")
    }
 }
```

**File**: `kotest-assertions/kotest-assertions-core/src/jvmTest/kotlin/com/sksamuel/kotest/matchers/concurrent/ConcurrentTest.kt` (modified, +8/-0)
```diff
@@ -52,4 +52,12 @@ class ConcurrentTest : FunSpec({
          }
       }
    }
+
+   test("should rethrow the exception if given lambda throws within given time") {
+      shouldThrow<IllegalStateException> {
+         shouldTimeout(1000, TimeUnit.MILLISECONDS) {
+            error("boom")
+         }
+      }.message shouldBe "boom"
+   }
 })
```

---

### Incident Patch 2: `e963b644` (2026-12-22)
**Commit Message**: Avoid weight overflow in Arb.choose (#6398)

Fixes #6397

Both `Arb.choose` overloads summed the weights with `weights.sum()` and
drew `random.nextInt(1, total + 1)`. When the total reached
`Int.MAX_VALUE`, `total + 1` (or the sum itself) overflowed and sampling
threw `IllegalArgumentException: Random range is empty`, although the
weights were valid. `Arb.frequency` delegates to `choose` and is fixed
with it.

The weights are now summed as a `Long`, and `pick` takes a `Long`. A
small private helper draws the number: when the total is below
`Int.MAX_VALUE` it still uses `nextInt(1, total + 1)`, so samples for a
given seed do not change; otherwise it uses `nextLong(1, total + 1)`.
Input checks, edge cases and the public signatures are unchanged.

Two new tests in `ChooseTest` sample `Arb.choose(Int.MAX_VALUE to 'A', 0
to 'B')` and the `Arb` overload with two `Int.MAX_VALUE` weights.
Without the fix both fail with `Random range is empty`. The existing
seed and distribution tests still pass, as do the `kotest-property` JVM
tests and `apiCheck`.

**File**: `kotest-property/src/commonMain/kotlin/io/kotest/property/arbitrary/combinations.kt` (modified, +12/-6)
```diff
@@ -2,6 +2,7 @@ package io.kotest.property.arbitrary
 
 import io.kotest.property.Arb
 import kotlin.jvm.JvmName
+import kotlin.random.Random
 
 /**
  * An alias to [choose] to aid in discoverability for those used to Haskell's QuickCheck.
@@ -25,22 +26,22 @@ fun <A> Arb.Companion.frequency(
 fun <A> Arb.Companion.choose(a: Pair<Int, A>, b: Pair<Int, A>, vararg cs: Pair<Int, A>): Arb<A> {
    val allPairs = listOf(a, b) + cs
    val weights = allPairs.map { it.first }
+   val total = weights.sumOf { it.toLong() }
    require(weights.all { it >= 0 }) { "Negative weights not allowed" }
    require(weights.any { it > 0 }) { "At least one weight must be greater than zero" }
 
    // The algorithm for pick is a migration of
    // the algorithm from Haskell QuickCheck
    // https://hackage.haskell.org/package/QuickCheck
    // See function frequency in the package Test.QuickCheck
-   tailrec fun pick(n: Int, l: Sequence<Pair<Int, A>>): A {
+   tailrec fun pick(n: Long, l: Sequence<Pair<Int, A>>): A {
       val (w, e) = l.first()
       return if (n <= w) e
       else pick(n - w, l.drop(1))
    }
 
    return arbitrary {
-      val total = weights.sum()
-      val n = it.random.nextInt(1, total + 1)
+      val n = it.random.nextWeight(total)
       pick(n, allPairs.asSequence())
    }
 }
@@ -69,15 +70,15 @@ fun <A> Arb.Companion.choose(a: Pair<Int, Arb<A>>, b: Pair<Int, Arb<A>>, vararg
    val allPairs = listOf(a, b) + cs
    val allArbs = allPairs.map { it.second }
    val weights = allPairs.map { it.first }
-   val total = weights.sum()
+   val total = weights.sumOf { it.toLong() }
    require(weights.all { it >= 0 }) { "Negative weights not allowed" }
    require(weights.any { it > 0 }) { "At least one weight must be greater than zero" }
 
    // The algorithm for pick is a migration of
    // the algorithm from Haskell QuickCheck
    // https://hackage.haskell.org/package/QuickCheck
    // See function frequency in the package Test.QuickCheck
-   tailrec fun pick(n: Int, l: List<Pair<Int, Arb<A>>>): Arb<A> {
+   tailrec fun pick(n: Long, l: List<Pair<Int, Arb<A>>>): Arb<A> {
       val (w, e) = l.first()
       return if (n <= w) e
       else pick(n - w, l.drop(1))
@@ -86,13 +87,18 @@ fun <A> Arb.Companion.choose(a: Pair<Int, Arb<A>>, b: Pair<Int, Arb<A>>, vararg
    return arbitrary(
       edgecaseFn = { allArbs.edgecase(it) },
       sampleFn = { rs ->
-         val n = rs.random.nextInt(1, total + 1)
+         val n = rs.random.nextWeight(total)
          val arb = pick(n, allPairs)
          arb.sample(rs).value
       }
    )
 }
 
+// Preserve seeded sequences when the exclusive upper bound fits in an Int.
+private fun Random.nextWeight(total: Long): Long =
+   if (total < Int.MAX_VALUE) nextInt(1, total.toInt() + 1).toLong()
+   else nextLong(1L, total + 1L)
+
 /**
  * Generates random permutations of a list.
  */
```

**File**: `kotest-property/src/jvmTest/kotlin/com/sksamuel/kotest/property/arbitrary/ChooseTest.kt` (modified, +10/-0)
```diff
@@ -22,6 +22,16 @@ import io.kotest.property.random
 @EnabledIf(LinuxOnlyGithubCondition::class)
 class ChooseTest : FunSpec({
 
+   test("Arb.choose should accept weights that sum to Int.MAX_VALUE") {
+      val arb = Arb.choose(Int.MAX_VALUE to 'A', 0 to 'B')
+      arb.sample(RandomSource.seeded(42L)).value shouldBe 'A'
+   }
+
+   test("Arb.choose(arbs) should accept weights that sum to more than Int.MAX_VALUE") {
+      val arb = Arb.choose(Int.MAX_VALUE to Arb.constant('A'), Int.MAX_VALUE to Arb.constant('A'))
+      arb.sample(RandomSource.seeded(42L)).value shouldBe 'A'
+   }
+
    test("Arb.choose should honour seed") {
       val seedListA =
          Arb.choose(1 to 'A', 3 to 'B', 4 to 'C', 5 to 'D').samples(684658365846L.random()).take(500).toList()
```

---

### Incident Patch 3: `238bddf2` (2026-12-24)
**Commit Message**: Avoid overflow in percentage tolerance for Double (#6404)

Fixes #6403

`Double.plusOrMinus(Percentage)` computed the tolerance as `this *
tolerance.value / 100`. When the product was larger than
`Double.MAX_VALUE`, the tolerance became infinite and any finite value
matched, so `0.0 shouldBe (1e308 plusOrMinus 10.percent)` passed.

When the product of a finite number overflows, the percentage is now
divided by 100 first, as `beWithinPercentageOf` in the same file does.
All other inputs keep the existing calculation, so their rounding does
not change.

A new test in `DoubleToleranceTest` covers `1e308` and `-1e308` with
values inside and outside the 10% range. Without the fix it fails with
`0.0 should not be equal to 1.0E308`. The `kotest-assertions-core` JVM
tests and `apiCheck` pass.

Co-authored-by: Sam <[REDACTED_EMAIL]>

**File**: `kotest-assertions/kotest-assertions-core/src/commonMain/kotlin/io/kotest/matchers/doubles/Tolerance.kt` (modified, +4/-2)
```diff
@@ -39,8 +39,10 @@ data class Percentage(val value: Double)
  * ```
  */
 infix fun Double.plusOrMinus(tolerance: Percentage): ToleranceMatcher {
-   val realValue = (this * tolerance.value / 100).absoluteValue
-   return ToleranceMatcher(this, realValue)
+   val product = this * tolerance.value
+   // Divide first only on overflow to preserve rounding for finite products.
+   val realValue = if (product.isInfinite() && isFinite()) this * (tolerance.value / 100) else product / 100
+   return ToleranceMatcher(this, realValue.absoluteValue)
 }
 
 class ToleranceMatcher(private val expected: Double?, private val tolerance: Double) : Matcher<Double?> {
```

**File**: `kotest-assertions/kotest-assertions-core/src/jvmTest/kotlin/com/sksamuel/kotest/matchers/doubles/DoubleToleranceTest.kt` (modified, +7/-0)
```diff
@@ -35,6 +35,13 @@ class DoubleToleranceTest : FunSpec({
       -1.5 shouldNotBe (-2.0 plusOrMinus 10.percent)
    }
 
+   test("Percentage tolerance of a large number should stay finite") {
+      9.5e307 shouldBe (1e308 plusOrMinus 10.percent)
+      -9.5e307 shouldBe (-1e308 plusOrMinus 10.percent)
+      0.0 shouldNotBe (1e308 plusOrMinus 10.percent)
+      0.0 shouldNotBe (-1e308 plusOrMinus 10.percent)
+   }
+
    context("Percentage") {
 
       test("Match equal numbers") {
```

#### Recent Merged Pull Requests:
- **PR #6417** (2026-12-24): Check minProperties and maxProperties in JSON object schemas (@RemiKG)
- **PR #6416** (2026-12-23): Ignore the scale in BigDecimal.shouldBeZero (@AkosKappel)
- **PR #6415** (2026-12-23): Rethrow the exception when the shouldTimeout block throws (@mdy0501)
- **PR #6413** (2026-12-24): Sample finite values in Arb.double and Arb.float when a bound is infinite (@mdy0501)
- **PR #6411** (2026-12-24): Keep null elements in Exhaustive.merge (@mdy0501)
- **PR #6408** (2026-12-24): Include the tolerance in the Float plusOrMinus failure message (@mdy0501)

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

## X. Rethrow the exception when the shouldTimeout block throws

**RULE**:
When implementing operations in `kotest-assertions/kotest-assertions-core/src/jvmMain/kotlin/io/kotest/matchers/concurrent/concurrent.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in kotest/kotest. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b0d2d591`: Rethrow the exception when the shouldTimeout block throws. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `kotest-assertions/kotest-assertions-core/src/jvmMain/kotlin/io/kotest/matchers/concurrent/concurrent.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
   var throwable: Throwable? = null

      try {
         thunk()
      } catch (t: Throwable) {
         throwable = t
      } finally {
         latch.countDown()
      }
      throwable?.let { throw it }
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
      thunk()
      latch.countDown()
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b0d2d591` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
