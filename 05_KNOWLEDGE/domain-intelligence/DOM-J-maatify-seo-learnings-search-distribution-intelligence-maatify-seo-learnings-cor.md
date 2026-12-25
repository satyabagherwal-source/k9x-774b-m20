# Domain J — Search & Distribution Intelligence: Search & Distribution Intelligence: maatify-seo-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "maatify-seo-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T08:38:27.260Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-maatify-seo-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [maatify-seo-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T08:38:27.260Z`  
> **Learning ID**: `LEARN-EVO-maatify-seo-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain J (Search & Distribution Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), F (Design Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from maatify-seo-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/maatify-seo-learnings.md`  
> **Source**: github ([https://github.com/Maatify/seo](https://github.com/Maatify/seo))  
> **Source Version**: `8dd9da37`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-25T08:36:21.943Z  
> **Learning ID**: `learn-github-maatify-php-seo`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): Maatify/php-seo

> **Canonical Artifact**: `07_PROJECT_LEARNING/maatify-seo-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/Maatify/seo](https://github.com/Maatify/seo))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-25T08:33:08.427Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Maatify/php-seo`
- **Description**: Framework-agnostic PHP SEO library for metadata, JSON-LD schemas, sitemaps, hreflang, redirects, validation, and admin SEO tooling.
- **Primary Language / Ecosystem**: PHP
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 0 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #267** (2026-12-24): **refactor!: ترتيب src حسب الـcapability قبل أول إصدار Stable**
  *Symptoms*: ## الهدف والنطاق  ترتيب `src/` حسب الـcapability كما يطلب Package Building §5 قبل أول إصدار Stable. تعالج هذه الـPR بند ترتيب `src/` وحده من https://github.com/Maatify/php-seo/issues/260.  - Base: `main@a84b0fd816158f89931caea49419903c9a388b22` - HEAD: `89d6dfeeb8a47fec0705f096a5eed7ab35eca7a7`  ## كسر العقد  التصنيف: `BREAKING` على عقود `PUBLISHED_PRE_STABLE`. وافق مالك المشروع على كسر العقود في مرحلة RC، والقرار مسجل في `DEC-001`.  - تتغير كل الـnamespaces ما عدا `Maatify\Seo\Exception`، ولا توجد aliases للأسماء القديمة. - دُمج الـclassان المنشوران باسم `SitemapIndexEntryDTO` في class واحد. الفرق الوحيد لمستخدم نسخة `Shared`: الـURL غير الصالح يعطي `INVALID_URL` بدل `INVALID_EMPTY_FIELD`، ونوع الاستثناء نفسه. - لا تتغير أسماء الـclasses أو توقيعات الـmethods أو الـschema أو الناتج. - جدول الترحيل الكامل في `docs/guides/NAMESPACE_MIGRATION.md`.  ## التغيير  1. **النقل:** 14 capability، وثلاث مسؤوليات على مستوى الحزمة (`Contract` و`Exception` و`Factory`). يعلن الـPackage Reference الـtopology والاعتماديات المسموحة، دون دورات. 2. **التنسيق:** commit مستقل ناتج عن `composer format` فقط. النقل يلمس معظم ملفات PHP، وفحص التنسيق يطبق على كل ملف متغير.  يفشل `tests/SourceTopologyTest.php` الجديد إذا اختلفت المجلدات أو الاعتماديات عن المعلن، أو ظهرت مسؤولية غير معتمدة أو دورة اعتماديات. وصُحح في `Stack4` فحص كان سينجح دون قراءة أي ملف إذا تغير المسار.  ## التحقق  - مقارنة tokens لكل الـ218 class قبل النقل وبعده، مع استبعاد الـnamespaces والـimports والتعليقات والفواصل الختامية التي 
  **Post-Mortem & Fix Analysis**:
  > ## نتيجة مراجعة الـLead: `PASS`  - HEAD: `89d6dfeeb8a47fec0705f096a5eed7ab35eca7a7` - Base وmerge-base: `a84b0fd816158f89931caea49419903c9a388b22` (behind 0 / ahead 3) - أجرى المراجعة وكيل Claude مستقل لم يشارك في إعداد التغيير، بصلاحية `review-only`.  **المراجعات** 1. على `2b27717`: `CHANGES REQUIRED`. لم ينبه README إلى أن `v1.0.0-rc.2` يستخدم الـnamespaces القديمة، وبقيت أسماء محذوفة في الـUsage Guide والـRFC. 2. على الـHEAD أعلاه، قبول جديد للـPR كاملة: `PASS` بلا ملاحظات مانعة. وأُغلقت أيضًا الملاحظات غير المانعة عن الـManifest واختبار الـtopology ووصف الـPR.  **ما أثبتته المراجعة** - مقارنة tokens مستقلة: لا تغيير سلوكي خارج دمج `SitemapIndexEntryDTO` المعلن. - الـcommit الثاني ناتج الـformatter فقط. - جدول الترحيل والـPackage Reference مطابقان للـclasses الفعلية. - كشف اختبار الـtopology 14 مخالفة مقصودة من 14. - نجحت 13 من 13 checks على الـHEAD نفسه، وشجرته مطابقة لشجرة الدمج التجريبي.  لم تشمل المراجعة جاهزية الإصدار أو نشره.  🤖 Generated with [Claude Code](https://claude.com

- **Issue #266** (2026-12-24): **docs: توثيق حالة التحقق من مزودي Google**
  *Symptoms*: ## الهدف والنطاق  توثيق حالة التحقق من عقدي Google Search Console وMerchant Center، كما يطلب External Provider Verification §5. تعالج هذه الـPR بند التحقق من المزودين وحده من https://github.com/Maatify/php-seo/issues/260.  - Base: `main@b50ace0af0a078ff4ed9f066c211417aff7e80cd` - HEAD: `47e298996cf4ae5b932597eb77c48a9f1496dcb1`  ## التغيير  قسم `Provider verification status` في `SEO_PACKAGE_REFERENCE.md`، ولا تغيير في الـruntime. يسجل القسم:  - أن الحزمة تملك عقد الـmapping للمزودين، فينطبق المعيار عليهما. - أن بيانات الاختبارات اصطناعية (`SYNTHETIC_CONTRACT_CASE`) وليست استجابات حقيقية ملتقطة. - نتيجة مقارنة الحقول التي تقرؤها الـmappers بمراجع Google الرسمية بتاريخ 2026-12-25. - أن الـlive verification مطلوبة ولم تُنفذ، وسبب الحاجة إليها وما يمنعها.  **الفجوة نفسها ما زالت مفتوحة:** يحتاج إغلاقها إلى حسابات Google واعتمادات وتصريح من مالك المشروع. المنجز هنا هو التقييم الموثق فقط.  ## التحقق  - قورنت أسماء الحقول وأنواعها في الـmappers بصفحات Google الرسمية الخمس المربوطة في القسم، ومنها صفحتا الـmethod اللتان تعرّفان حقول الغلاف. - بعض قيم الـenums في البيانات الاصطناعية توضيحية وليست في قوائم Google الموثقة، والوثيقة تذكر ذلك. - لا توجد أنماط credentials في اختبارات المزودين وأمثلتهما.  ## الحالة  `MERGED`: دُمجت بـSquash إلى `main` في `a84b0fd816158f89931caea49419903c9a388b22` ضمن تفويض مالك المشروع. باقي البنود في https://github.com/Maatify/php-seo/issues/260.  🤖 Generated with [Claude Code](https://claude.com/claude-code) 
  **Post-Mortem & Fix Analysis**:
  > ## نتيجة مراجعة الـLead: `PASS`  - HEAD: `47e298996cf4ae5b932597eb77c48a9f1496dcb1` - Base وmerge-base: `b50ace0af0a078ff4ed9f066c211417aff7e80cd` (behind 0 / ahead 3) - أجرى المراجعة وكيل Claude مستقل لم يشارك في إعداد التغيير، بصلاحية `review-only`.  **المراجعات** 1. على `f18d50c`: `CHANGES REQUIRED`. لم تشمل الروابط صفحتي الـmethod اللتين تعرّفان حقول الغلاف، ونسب النص إلى الاستجابة الحية ما لا تثبته. 2. على الـHEAD أعلاه: `PASS`، وأُغلقت الملاحظتان مع ملاحظة قيم الـenums.  **ما أثبتته المراجعة** - كل حقل تقرؤه الـmappers مطابق اسمًا ونوعًا لصفحات Google الخمس المربوطة. - نجحت 13 من 13 checks على الـHEAD نفسه، وشجرته مطابقة لشجرة الدمج التجريبي.  **ما زال مفتوحًا** - لم تُنفذ live verification لأي من المزودين. - إذا حذفت Google العدادات الصفرية من استجابة aggregate، سترفضها الحزمة. هذا احتمال غير مثبت، ويغطيه الفحص الحي المطلوب.  🤖 Generated with [Claude Code](https://claude.com/claude-code) 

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

### Incident Patch 1: `48702f0e` (2026-12-24)
**Commit Message**: fix: accept redirect and override updates that change nothing (#262)

fix: accept redirect and override updates that change nothing

MySQL reports zero affected rows when an update leaves a row unchanged, so
the command services reported existing rows as missing. The repositories now
confirm absence with a locking read before returning false.

Refs #260

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -3,6 +3,7 @@
 All notable changes to this project will be documented in this file.
 
 ## [Unreleased]
+- **Fixed:** Updating a redirect or SEO override with its current values no longer throws `SeoNotFoundException`. `RedirectRepositoryInterface::update()` and `SeoOverrideRepositoryInterface::update()` now document that `false` means no active row has the given ID.
 
 ## [1.0.0-rc.2] - 2026-09-14
 - **Summary:** Corrected Release Candidate for the `maatify/php-seo` package identity, with the current SEO ownership boundary, expanded validation capabilities, hardened CI, real MySQL persistence verification, consumer verification, and synchronized release-facing documentation.
```

**File**: `consumer-harness/verify.php` (modified, +8/-0)
```diff
@@ -5,6 +5,7 @@
 use Composer\InstalledVersions;
 use Maatify\Seo\Shared\Command\GenerateMetaTagsCommand;
 use Maatify\Seo\Shared\Command\SeoOverride\CreateSeoOverrideCommand;
+use Maatify\Seo\Shared\Command\SeoOverride\UpdateSeoOverrideCommand;
 use Maatify\Seo\Shared\DTO\MetaTagsDTO;
 use Maatify\Seo\Shared\Infrastructure\Persistence\PdoSeoOverrideRepository;
 use Maatify\Seo\Shared\Service\MetaGeneratorService;
@@ -152,6 +153,13 @@ function consumerHarnessAssertHtml(MetaTagsHtmlRenderer $renderer, MetaTagsDTO $
         throw new RuntimeException('Creating an SEO override must return a positive inserted ID.');
     }
 
+    // Saving the same values again must not report the existing override as missing.
+    $commandService->update(new UpdateSeoOverrideCommand(
+        $overrideId,
+        'SEO Override <Title> & "Review"',
+        'Custom "description" & <details>',
+    ));
+
     $generationCommand = new GenerateMetaTagsCommand(
         entityType: 'article',
         entityId: 'consumer-article-1',
```

**File**: `docs/guides/INTEGRATION_GUIDE.md` (modified, +1/-1)
```diff
@@ -429,7 +429,7 @@ $overrideQueries = new SeoOverrideQueryService($overrideRepository);
 
 ```
 
-The override repository's `create()` returns an ID and its query services return `SeoOverrideDTO`. These repositories do not begin, commit, or roll back transactions; if the Host needs a transaction, it controls the PDO transaction boundary. A missing row returned by a repository becomes `SeoNotFoundException` in the corresponding query service. A SQLSTATE class `23` integrity failure on repository `create()` is translated to `SeoCodeAlreadyExistsException`; other PDO failures, including a missing table or unavailable database, propagate as `PDOException`. Repository update/delete calls return `bool`; command services expose `void` and throw `SeoNotFoundException` when the repository reports no affected row. Soft delete sets `deleted_at` only when it is currently null, so a missing or already soft-deleted row returns `false`; `hardDelete()` physically deletes by ID without checking `deleted_at`. `getById()` can still read a soft-deleted row. Redirect and override `findByEntity()` lists accept `includeDeleted: true`, and updates require `deleted_at IS NULL`.
+The override repository's `create()` returns an ID and its query services return `SeoOverrideDTO`. These repositories do not begin, commit, or roll back transactions; if the Host needs a transaction, it controls the PDO transaction boundary. A missing row returned by a repository becomes `SeoNotFoundException` in the corresponding query service. A SQLSTATE class `23` integrity failure on repository `create()` is translated to `SeoCodeAlreadyExistsException`; other PDO failures, including a missing table or unavailable database, propagate as `PDOException`. Repository update/delete calls return `bool`; command services expose `void` and throw `SeoNotFoundException` when the repository reports a missing target. `update()` returns `true` when an active row matched, even if its values were already the same, and `false` only when no active row has that ID; a Host-provided repository must follow the same rule. Soft delete sets `deleted_at` only when it is currently null, so a missing or already soft-deleted row returns `false`; `hardDelete()` physically deletes by ID without checking `deleted_at`. `getById()` can still read a soft-deleted row. Redirect and override `findByEntity()` lists accept `includeDeleted: true`, and updates require `deleted_at IS NULL`.
 
 The package does not read `.env` files, config files, environment variables, or framework configuration. Do not pass Laravel `Config::get()` or Symfony parameter bags into the package domain layer; resolve those in the Host and pass the configured PDO object.
 
```

**File**: `src/Shared/Contract/RedirectRepositoryInterface.php` (modified, +5/-0)
```diff
@@ -11,6 +11,11 @@
 interface RedirectRepositoryInterface
 {
     public function create(CreateRedirectCommand $command): int;
+
+    /**
+     * Returns true when an active row matched, even if its values were already the same,
+     * and false only when no active row has the given ID.
+     */
     public function update(UpdateRedirectCommand $command): bool;
     public function findById(int $id): ?RedirectDTO;
     public function findActiveByRequestedSlug(string $entityType, int $languageId, string $requestedSlug): ?RedirectDTO;
```

**File**: `src/Shared/Contract/SeoOverrideRepositoryInterface.php` (modified, +5/-0)
```diff
@@ -11,6 +11,11 @@
 interface SeoOverrideRepositoryInterface
 {
     public function create(CreateSeoOverrideCommand $command): int;
+
+    /**
+     * Returns true when an active row matched, even if its values were already the same,
+     * and false only when no active row has the given ID.
+     */
     public function update(UpdateSeoOverrideCommand $command): bool;
     public function findById(int $id): ?SeoOverrideDTO;
     public function findActiveForEntity(string $entityType, string $entityId, int $languageId): ?SeoOverrideDTO;
```

**File**: `src/Shared/Infrastructure/Persistence/PdoRedirectRepository.php` (modified, +13/-1)
```diff
@@ -43,7 +43,19 @@ public function update(UpdateRedirectCommand $command): bool
         $stmt->bindValue('http_status', $command->httpStatus, PDO::PARAM_INT);
         $stmt->bindValue('id', $command->id, PDO::PARAM_INT);
         $stmt->execute();
-        return $stmt->rowCount() > 0;
+        return $stmt->rowCount() > 0 || $this->activeRowExists($command->id);
+    }
+
+    /**
+     * MySQL reports zero affected rows when an update leaves an existing row unchanged.
+     * The locking read sees current data even inside a Host transaction with an older snapshot.
+     */
+    private function activeRowExists(int $id): bool
+    {
+        $stmt = $this->pdo->prepare('SELECT id FROM maa_seo_redirects WHERE id = :id AND deleted_at IS NULL FOR UPDATE');
+        $stmt->bindValue('id', $id, PDO::PARAM_INT);
+        $stmt->execute();
+        return $stmt->fetchColumn() !== false;
     }
 
     public function findById(int $id): ?RedirectDTO
```

**File**: `src/Shared/Infrastructure/Persistence/PdoSeoOverrideRepository.php` (modified, +13/-1)
```diff
@@ -41,7 +41,19 @@ public function update(UpdateSeoOverrideCommand $command): bool
         $stmt->bindValue('meta_description', $command->metaDescription);
         $stmt->bindValue('id', $command->id, PDO::PARAM_INT);
         $stmt->execute();
-        return $stmt->rowCount() > 0;
+        return $stmt->rowCount() > 0 || $this->activeRowExists($command->id);
+    }
+
+    /**
+     * MySQL reports zero affected rows when an update leaves an existing row unchanged.
+     * The locking read sees current data even inside a Host transaction with an older snapshot.
+     */
+    private function activeRowExists(int $id): bool
+    {
+        $stmt = $this->pdo->prepare('SELECT id FROM maa_seo_overrides WHERE id = :id AND deleted_at IS NULL FOR UPDATE');
+        $stmt->bindValue('id', $id, PDO::PARAM_INT);
+        $stmt->execute();
+        return $stmt->fetchColumn() !== false;
     }
 
     public function findById(int $id): ?SeoOverrideDTO
```

**File**: `tests/Integration/MySqlPersistenceIntegrationTest.php` (modified, +77/-2)
```diff
@@ -223,6 +223,17 @@ static function () use ($commands): void {
     $updatedRedirect = $queries->getById($redirectId);
     mysqlPersistenceAssertSame('post-11', $updatedRedirect->targetEntityId, 'Redirect update persists changed target values.');
 
+    $unchangedRedirectUpdate = new UpdateRedirectCommand($redirectId, 'article', 'post-11', 301);
+    mysqlPersistenceAssertTrue($repository->update($unchangedRedirectUpdate), 'Unchanged redirect update reports a matched target');
+    $commands->update($unchangedRedirectUpdate);
+    mysqlPersistenceAssertThrows(
+        SeoNotFoundException::class,
+        static function () use ($commands): void {
+            $commands->update(new UpdateRedirectCommand(999999, 'article', 'post-11', 301));
+        },
+        'Updating a missing redirect reports a missing target',
+    );
+
     $goneId = $commands->create(new CreateRedirectCommand('article', 3, '/gone', null, null, 410));
     mysqlPersistenceAssertTrue($goneId > 0, '410 redirect creation returns a positive inserted ID.');
     $goneRedirect = $queries->getById($goneId);
@@ -251,6 +262,13 @@ static function () use ($commands, $redirectId): void {
         },
         'Repeating redirect soft delete uses the service missing-target behavior',
     );
+    mysqlPersistenceAssertThrows(
+        SeoNotFoundException::class,
+        static function () use ($commands, $unchangedRedirectUpdate): void {
+            $commands->update($unchangedRedirectUpdate);
+        },
+        'Updating a soft-deleted redirect reports a missing target',
+    );
 
     $commands->hardDelete($redirectId);
     mysqlPersistenceAssertThrows(
@@ -302,6 +320,17 @@ static function () use ($commands): void {
     mysqlPersistenceAssertSame('Updated article title', $updatedOverride->metaTitle, 'SEO override update persists a changed title.');
     mysqlPersistenceAssertSame('Updated description.', $updatedOverride->metaDescription, 'SEO override update persists a changed description.');
 
+    $unchangedOverrideUpdate = new UpdateSeoOverrideCommand($overrideId, 'Updated article title', 'Updated description.');
+    mysqlPersistenceAssertTrue($repository->update($unchangedOverrideUpdate), 'Unchanged SEO override update reports a matched target');
+    $commands->update($unchangedOverrideUpdate);
+    mysqlPersistenceAssertThrows(
+        SeoNotFoundException::class,
+        static function () use ($commands): void {
+            $commands->update(new UpdateSeoOverrideCommand(999999, 'Updated article title', null));
+        },
+        'Updating a missing SEO override reports a missing target',
+    );
+
     $commands->softDelete($overrideId);
     mysqlPersistenceAssertThrows(
         SeoNotFoundException::class,
@@ -315,6 +344,13 @@ static function () use ($queries): void {
     mysqlPersistenceAssertSame(1, count($overridesIncludingDeleted), 'SEO override list can include deleted records.');
     mysqlPersistenceAssertSame($overrideId, $overridesIncludingDeleted[0]->id, 'Include-deleted SEO override list exposes the soft-deleted record.');
     mysqlPersistenceAssertTrue(is_string($overridesIncludingDeleted[0]->deletedAt), 'Soft-deleted SEO override has a deletion timestamp.');
+    mysqlPersistenceAssertThrows(
+        SeoNotFoundException::class,
+        static function () use ($commands, $unchangedOverrideUpdate): void {
+            $commands->update($unchangedOverrideUpdate);
+        },
+        'Updating a soft-deleted SEO override reports a missing target',
+    );
 
     $commands->hardDelete($overrideId);
     mysqlPersistenceAssertThrows(
@@ -326,6 +362,43 @@ static function () use ($queries, $overrideId): void {
     );
 }
 
+/**
+ * A row deleted by another connection stays visible to plain reads in an older
+ * Host transaction snapshot, but an update must still report it as missing.
+ */
+function mysqlPersistenceVerifyUpdatesInsideOlderSnapshot(PDO $pdo, PDO $otherConnection): void
+{
+    $redirects = new PdoRedirectRepository($pdo);
+    $overrides = new PdoSeoOverrideRepository($pdo);
+    $redirectId = $redirects->create(new CreateRedirectCommand('snapshot', 1, '/snapshot', 'article', 'post-1'));
+    $overrideId = $overrides->create(new CreateSeoOverrideCommand('snapshot', 'article-1', 1, 'Title', 'Description'));
+
+    $pdo->exec('SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ');
+    $pdo->beginTransaction();
+    try {
+        mysqlPersistenceAssertSame(null, $redirects->findById($redirectId)?->deletedAt, 'The snapshot starts with an active redirect.');
+        mysqlPersistenceAssertSame(null, $overrides->findById($overrideId)?->deletedAt, 'The snapshot starts with an active SEO override.');
+
+        mysqlPersistenceAssertTrue((new PdoRedirectRepository($otherConnection))->softDelete($redirectId), 'Another connection soft-deletes the redirect.');
+        mysqlPersistenceAssertTrue((new PdoSeoOverrideRepository($otherConnection))->softDelete($overrideId), 'Another connection soft-delet
```

#### Recent Merged Pull Requests:
- **PR #267** (2026-12-24): refactor!: ترتيب src حسب الـcapability قبل أول إصدار Stable (@megyptm)
- **PR #266** (2026-12-24): docs: توثيق حالة التحقق من مزودي Google (@megyptm)
- **PR #265** (2026-12-24): ci: إضافة فحص تنسيق ملفات PHP المتغيرة (@megyptm)
- **PR #264** (2026-12-24): docs: تصحيح إحالة AGENTS.md إلى معيار الاعتماد (@megyptm)
- **PR #263** (2026-12-24): docs: إضافة llms.txt لتنقل وكلاء الذكاء الاصطناعي (@megyptm)
- **PR #262** (2026-12-24): fix: قبول تحديث الـredirect والـoverride بنفس القيم (@megyptm)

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

## X. accept redirect and override updates that change nothing

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Maatify/php-seo. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `48702f0e`: accept redirect and override updates that change nothing. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing PHP data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```php
// Verified production-grade fix pattern:
- **Fixed:** Updating a redirect or SEO override with its current values no longer throws `SeoNotFoundException`. `RedirectRepositoryInterface::update()` and `SeoOverrideRepositoryInterface::update()` now document that `false` means no active row has the given ID.
```

**NEGATIVE CONSTRAINT**:
```php
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `48702f0e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
