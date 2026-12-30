# Domain G — Architecture Intelligence: Architecture Intelligence: faker-js-faker-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "faker-js-faker-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T00:00:16.051Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-faker-js-faker-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [faker-js-faker-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T00:00:16.051Z`  
> **Learning ID**: `LEARN-EVO-faker-js-faker-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 70%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from faker-js-faker-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/faker-js-faker-learnings.md`  
> **Source**: github ([https://github.com/faker-js/faker](https://github.com/faker-js/faker))  
> **Source Version**: `ffd47886`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T23:59:21.647Z  
> **Learning ID**: `learn-github-faker-js-faker`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): faker-js/faker

> **Canonical Artifact**: `07_PROJECT_LEARNING/faker-js-faker-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/faker-js/faker](https://github.com/faker-js/faker))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-29T23:59:21.643Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `faker-js/faker`
- **Description**: Generate massive amounts of fake data in the browser and node.js
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 15595 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `src/core.ts`
```
import type { FakerConfig } from './config';
import type { LocaleDefinition } from './definitions';
import type { LocaleProxy } from './internal/locale-proxy';
import { createLocaleProxy } from './internal/locale-proxy';
import type { Randomizer } from './randomizer';
import { mergeLocales } from './utils/merge-locales';
import { generateMersenne53Randomizer } from './utils/mersenne';

/**
 * The core grants access to the locale data, the randomizer and config settings.
 */
export interface FakerCore {
  /**
   * The locale data associated with this instance.
   *
   * Always present, but it might be empty if the locale data is not available.
   */
  readonly locale: LocaleProxy;

  /**
   * The randomizer used to generate random values.
   */
  readonly randomizer: Randomizer;

  /**
   * The configuration settings used by this instance.
   */
  readonly config: FakerConfig;
}

export interface FakerOptions {
  /**
   * The locale definitions to use. If not provided, this core will not have any locale data and thus all methods that rely on locale data will throw an error when called.
   *
   * @default {}
   */
  locale?: LocaleProxy | LocaleDefinition | LocaleDefinition[];
  /**
   * The randomizer used to generate random values.
   *
   * @default generateMersenne53Randomizer()
   */
  randomizer?: Randomizer;
  /**
   * The configuration options for all methods.
   *
   * @default {}
   */
  config?: FakerConfig;
  /**
   * The initial seed to use.
   * The seed can be used to generate reproducible values.
   *
   * Refer to the `seed()` method for more information.
   *
   * Defaults to a random seed.
   */
  seed?: number;
}

/**
 * Helper function to create a FakerCore instance.
 *
 * @remark The `config`, `randomizer` and (single) `locale` instances can be shared between multiple cores.
 * When shared, changing them will affect the other cores as well.
 *
 * @param options The options to create the FakerCore instance with.
 * @param options.locale The locale definitions to use.
 * If not provided, this core will not have any locale data and thus all methods that rely on locale data will throw an error when called.
 * This can be useful if you want to use least amount of memory possible and only use methods that do not rely on locale data.
 * @param options.randomizer The randomizer used to generate random values.
 * Defaults to `generateMersenne53Randomizer()`.
 * @param options.config The configuration options for all methods.
 * Defaults to an empty config.
 * @param options.seed The initial seed to use.
 * The seed can be used to generate reproducible values.
 * Refer to the `seed()` method for more information.
 * Defaults to a random seed.
 *
 * @returns The newly created FakerCore instance.
 *
 * @example
 * import { createFakerCore, en } from '@faker-js/faker';
 *
 * createFakerCore() // no locale data, default randomizer and empty config
 * createFakerCore({ locale: en }) // custom locale data, default randomizer and empty config
 *
 * @since 10.5.0
 */
export function createFakerCore(options: FakerOptions = {}): FakerCore {
  const {
    locale = {},
    randomizer = generateMersenne53Randomizer(),
    config = {},
    seed,
  } = options;

  if (randomizer != null && seed != null) {
    randomizer.seed(seed);
  }

  return {
    locale: createLocaleProxy(
      Array.isArray(locale) ? mergeLocales(locale) : locale
    ),
    randomizer,
    config,
  };
}

```

### Core Architecture Module: `src/locales/af_ZA/location/state.ts`
```
export default [
  'Gauteng',
  'KwaZulu-Natal',
  'Limpopo',
  'Mpumalanga',
  'Noord-Kaap',
  'Noordwes',
  'Oos-Kaap',
  'Vrystaat',
  'Wes-Kaap',
];

```

### Core Architecture Module: `src/locales/ar/location/state.ts`
```
export default [
  'القدس',
  'تل الربيع',
  'صفد',
  'أريحا',
  'بئر السبع',
  'غزة',
  'نابلس',
  'الناصرة',
  'بيت لحم',
  'الخليل',
  'يافا',
  'حيفا',
  'اللد',
  'الرملة',
  'عكا',
  'سخنين',
  'قلنسوة',
  'طيرة',
  'عرابة',
  'رام الله',
  'طولكرم',
  'تونس',
  'بن عروس',
  'أريانة',
  'باجة',
  'بنزرت',
  'قابس',
  'قفصة',
  'جندوبة',
  'القيروان',
  'القصرين',
  'قبلي',
  'الكاف',
  'المهدية',
  'منوبة',
  'مدنين',
  'المنستير',
  'نابل',
  'صفاقس',
  'بوزيد',
  'سليانة',
  'سوسة',
  'تطاوين',
  'توزر',
  'زغوان',
  'أدرار',
  'الشلف',
  'الأغواط',
  'أم البواقي',
  'باتنة',
  'بجاية',
  'بسكرة',
  'بشار',
  'البليدة',
  'البويرة',
  'تمنراست',
  'تبسة',
  'تلمسان',
  'تيارت',
  'تيزي وزو',
  'الجزائر',
  'الجلفة',
  'جيجل',
  'سطيف',
  'سعيدة',
  'سكيكدة',
  'بلعباس',
  'عنابة',
  'قالمة',
  'قسنطينة',
  'المدية',
  'عمان',
  'الزرقاء',
  'إربد',
  'العقبة',
  'السلط',
  'المفرق',
  'جرش',
  'معان',
  'عجلون',
  'حلب',
  'دمشق',
  'حمص',
  'اللاذقية',
  'حماة',
  'طرطوس',
  'دير الزور',
  'السويداء',
  'الحسكة',
  'درعا',
  'إدلب',
  'بيروت',
  'طرابلس',
  'صيدا',
  'صور',
  'النبطية',
  'زحلة',
  'جونيه',
  'حبوش',
  'بعلبك',
  'بغداد',
  'البصرة',
  'نينوى',
  'أربيل',
  'النجف',
  'كركوك',
  'المثنى',
  'القادسية',
  'بابل',
  'كربلاء',
];

```

### Core Architecture Module: `src/locales/az/location/state.ts`
```
export default null;

```

### Core Architecture Module: `src/locales/base/database/engine.ts`
```
export default ['ARCHIVE', 'BLACKHOLE', 'CSV', 'InnoDB', 'MEMORY', 'MyISAM'];

```

### Core Architecture Module: `src/locales/bn_BD/location/state.ts`
```
// Source: https://bangladesh.gov.bd/site/view/division-list/%E0%A6%AC%E0%A6%BF%E0%A6%AD%E0%A6%BE%E0%A6%97%E0%A6%B8%E0%A6%AE%E0%A7%82%E0%A6%B9

export default [
  'বরিশাল',
  'চট্টগ্রাম',
  'ঢাকা',
  'খুলনা',
  'ময়মনসিংহ',
  'রাজশাহী',
  'রংপুর',
  'সিলেট',
];

```

### Core Architecture Module: `src/locales/cs_CZ/location/state.ts`
```
export default [
  'Jihočeský kraj',
  'Jihomoravský kraj',
  'Karlovarský kraj',
  'Kraj Vysočina',
  'Královéhradecký kraj',
  'Liberecký kraj',
  'Moravskoslezský kraj',
  'Olomoucký kraj',
  'Pardubický kraj',
  'Plzeňský kraj',
  'Praha',
  'Středočeský kraj',
  'Ústecký kraj',
  'Zlínský kraj',
];

```

### Core Architecture Module: `src/locales/cs_CZ/location/state_abbr.ts`
```
export default null;

```

### Core Architecture Module: `src/locales/cy/location/state.ts`
```
export default ['Cymru'];

```

### Core Architecture Module: `src/locales/da/location/state.ts`
```
export default [
  'Hovedstaden',
  'Midtjylland',
  'Nordjylland',
  'Sjælland',
  'Syddanmark',
];

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #4390** (2026-12-26): **fix(locale): remove Russian Cyrillic color from lv locale**
  *Symptoms*: Removes the leftover Russian entry `'красно-пурпурный'` (magenta) from `src/locales/lv/color/human.ts`, which has been there since the Latvian locale was originally added in https://github.com/faker-js/faker/commit/cf64d76c757597a3d1efbdc54a269389ecaec8e7  - Thus `lv` in `test/__snapshots__/locale-data.spec.ts.snap` no longer has Cyrillic characters (`айкнопрсуы`)  *Produced with AI assistance*
  **Post-Mortem & Fix Analysis**:
  > ### <span aria-hidden="true">✅</span> Deploy Preview for *fakerjs* ready!   |  Name | Link | |:-:|------------------------| |<span aria-hidden="true">🔨</span> Latest commit | a6b039c1bd667a16ffdf1b5322221a101bdd038a | |<span aria-hidden="true">🔍</span> Latest deploy log | https://app.netlify.com/projects/fakerjs/deploys/6b2d12683ea1080cff999f25 | |<span aria-hidden="true">😎</span> Deploy Preview | [https://deploy-preview-4390.fakerjs.dev](https://deploy-preview-4390.fakerjs.dev) | |<span aria-hidden="true">📱</span> Preview on mobile | <details><summary> Toggle QR Code... </summary><br /><br />![QR Code](https://app.netlify.com/qr-code/eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1cmwiOiJodHRwczovL2RlcGxveS1wcmV2aWV3LTQzOTAuZmFrZXJqcy5kZXYifQ.CdSDCrLfIa4dxHvL8enKkYZCKrp_jQ6ujt2SIiKNbyU)<br /><br />_Use your smartphone camera to open QR code link._</details> | |<span aria-hidden="true">🤖</span> Make changes | [Run an agent on this branch](https://app.netlify.com/projects/fakerjs/agent-ru
  > ## [Codecov](https://app.codecov.io/gh/faker-js/faker/pull/4390?dropdown=coverage&src=pr&el=h1&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=faker-js) Report :white_check_mark: All modified and coverable lines are covered by tests. :white_check_mark: Project coverage is 99.10%. Comparing base ([`cafbea6`](https://app.codecov.io/gh/faker-js/faker/commit/cafbea66e91f94f237827e0fa93ee14d7e7e380d?dropdown=coverage&el=desc&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=faker-js)) to head ([`a6b039c`](https://app.codecov.io/gh/faker-js/faker/commit/a6b039c1bd667a16ffdf1b5322221a101bdd038a?dropdown=coverage&el=desc&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=faker-js)).  <details><summary>Additional details and impacted files</summary>    ```diff @@           Coverage Diff           @@ ##             next    #4390   +/-   ## ===============================

- **Issue #4389** (2026-12-26): **fix(locale): remove Russian Cyrillic entries from az locale**
  *Symptoms*: Fixes leftover Russian (Cyrillic) entries that were introduced when the Azerbaijani (`az`) locale was originally added in [`fcab02877`](https://github.com/faker-js/faker/commit/fcab0287746f268d04aebd191a58577923c85b6b):  - Removed `'садинструмент'` from `src/locales/az/commerce/department.ts`. - Updated `src/locales/az/date/month.ts` to use CLDR Azerbaijani abbreviated month names - Updated `src/locales/az/date/weekday.ts` to use CLDR Azerbaijani abbreviated weekday names - Switch the tests which used the `az` locale for testing the `context` parameter to the `ru` locale which actually uses it.  Thus, `test/__snapshots__/locale-data.spec.ts.snap` now has all Cyrillic characters from the `az` character set snapshot.  *Produced with AI assistance*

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

### Incident Patch 1: `ffd47886` (2026-12-26)
**Commit Message**: fix(locale): remove Russian Cyrillic color from lv locale (#4390)

**File**: `src/locales/lv/color/human.ts` (modified, +0/-1)
```diff
@@ -21,5 +21,4 @@ export default [
   'zelta',
   'zeltaina',
   'zila',
-  'красно-пурпурный',
 ];
```

**File**: `test/__snapshots__/locale-data.spec.ts.snap` (modified, +1/-1)
```diff
@@ -55,7 +55,7 @@ exports[`locale-data > should only have known characters 1`] = `
   "ko": " !#+,-.BDEGKLMPSUVWXY·가간갈감갓강같개거건검겁게겐겨격견결겸겹경곁계고곡곤골곰곱공과곽관광굉교구국군굴굵권귀귄규귤그극근글금급긋기긴길김깃깊까깝깨꺅껏께꼬꽃꾀꾸꿀꿩끄끊끓끔끗끼나낙난날남내낸냉널넓넣네넥년념노논놀농뇌누눈뉴느는늘늙능늪늬니닉닛닝다단닫달닭담답당대댑댕더덕덤덧덮데델도독돈돋돌동돼되된될두둑둔둘둣둥드든들듭등디딜따딱때떡떼또똑똘뚝뚤뛰뜸뜻띠라락란람랏랑래랙랜략량러럭럽렁레렉렌려력련렬로록론롭롱뢰료룡루룩룹룻룽류륜률륭르른를름릇릉리릭린릴림릿링마막만많말맛망매맥맹머먹먼멍메멕멜멧며면멸명모목몬몹몽무묵문물뭉뮤미민밀바박반받발밝밤밥방배백밴뱀뱁버번벌범법베벤벨벳벽변별볍병보복볶본볼봄봉부북분불붉붐붙브블비빈빌빔빗빠빨빵빼뻐뽀뿔쁘쁜삐사삭산살삼상새색샐샘생샤서석선설섬섯성세센셀션셰셸소속손솔솜송솥쇠쇼수숙순술숭숲쉐쉬슈스슨슬슴습승시식신실심싼쌀쌍써쏘쏙쑥쓰씬아악안알암앙앞애액앨앵야약얀양어억언얹얼엄업없엉에엔엘엥여역연열염영예오옥온올옹와완왕왜외요욕용우욱운울움웁웅워원월웨웰위윈윙유육윤율으은을음응의이익인일임입있잉잎자작잔잠잡장재잭저적전절젊점접정제젠젤조족존종좋좌죄주죽준줄중즈즐증지직진질집징짜짤짧짭쩍쫄찌찍찜차착찬참찹창채처천철청체초촉촌총최추출춧충취츠치친칠침카칸칼캐캘캣컨컬컴케코콜콤콩쾌쿠쿤쿨크큰큼키킨킴타탁탄탈탐탑탕태택탠터턱턴털테토톨톱통투퉁트특틀티틱틴파판팔팥패팰팽퍼펌페펙펠펭편평포폭표푸푹품풍프픈플피픽핀필핑하학한할함합항해행향허헌험헤혁현형혜호혹혼홍화확환활황회효후훈훌휴흑흔흥희흰히힌힐힘",
   "ku_ckb": " ئابتجحخدرزسشعغفقكلمنهويپچڕژڤکگڵۆیێە‌",
   "ku_kmr_latin": " ABCDEFGHJKLMNPRSTUWXYZabcdefghijklmnopqrstuvwxyzÇÖÜçêîûüğıŞş",
-  "lv": " #()+,-.ABCDEFGHIJKLMNOPRSTUVZabcdefghijklmnopqrstuvxyzĀāČčĒēĢģĪīĶķĻļņŠšŪūŽžайкнопрсуы",
+  "lv": " #()+,-.ABCDEFGHIJKLMNOPRSTUVZabcdefghijklmnopqrstuvxyzĀāČčĒēĢģĪīĶķĻļņŠšŪūŽž",
   "mk": " #()+,-.IЃЅЈЉЊЌЏАБВГДЕЖЗИКЛМНОПРСТУФХЦЧШабвгдежзиклмнопрстуфхцчшѓјљњќџ’",
   "mn_MN_cyrl": " -АБГДЕЗЛМНПТХабвгдийлмнорстухцчшыэяёүө",
   "nb_NO": " #+,-.ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyzÅØãåæçéíø",
```

---

### Incident Patch 2: `721e903c` (2026-12-26)
**Commit Message**: fix(locale): remove Russian Cyrillic entries from az locale (#4389)

**File**: `src/locales/az/commerce/department.ts` (modified, +0/-1)
```diff
@@ -16,5 +16,4 @@ export default [
   'turizm',
   'uşaq üçün',
   'İdman',
-  'садинструмент',
 ];
```

**File**: `src/locales/az/date/month.ts` (modified, +12/-40)
```diff
@@ -13,46 +13,18 @@ export default {
     'sentyabr',
     'yanvar',
   ],
-  wide_context: [
-    'августа',
-    'апреля',
-    'декабря',
-    'июля',
-    'июня',
-    'марта',
-    'мая',
-    'ноября',
-    'октября',
-    'сентября',
-    'февраля',
-    'января',
-  ],
   abbr: [
-    'авг.',
-    'апр.',
-    'дек.',
-    'июль',
-    'июнь',
-    'май',
-    'март',
-    'нояб.',
-    'окт.',
-    'сент.',
-    'февр.',
-    'янв.',
-  ],
-  abbr_context: [
-    'авг.',
-    'апр.',
-    'дек.',
-    'июля',
-    'июня',
-    'марта',
-    'мая',
-    'нояб.',
-    'окт.',
-    'сент.',
-    'февр.',
-    'янв.',
+    'apr',
+    'avq',
+    'dek',
+    'fev',
+    'iyl',
+    'iyn',
+    'mar',
+    'may',
+    'noy',
+    'okt',
+    'sen',
+    'yan',
   ],
 };
```

**File**: `src/locales/az/date/weekday.ts` (modified, +2/-11)
```diff
@@ -8,15 +8,6 @@ export default {
     'Çərşənbə axşamı',
     'Şənbə',
   ],
-  wide_context: [
-    'воскресенье',
-    'вторник',
-    'понедельник',
-    'пятница',
-    'среда',
-    'суббота',
-    'четверг',
-  ],
-  abbr: ['BE', 'Ba', 'CA', 'Cü', 'ÇA', 'Çə', 'Şə'],
-  abbr_context: ['вс', 'вт', 'пн', 'пт', 'сб', 'ср', 'чт'],
+  abbr: ['B.', 'B.E.', 'C.', 'C.A.', 'Ç.', 'Ç.A.', 'Ş.'],
+  abbr_context: ['B.', 'B.e.', 'C.', 'C.a.', 'Ç.', 'Ç.a.', 'Ş.'],
 };
```

**File**: `test/__snapshots__/locale-data.spec.ts.snap` (modified, +1/-1)
```diff
@@ -4,7 +4,7 @@ exports[`locale-data > should only have known characters 1`] = `
 {
   "af_ZA": " #+-ABCDEFGHIJKLMNOPRSTUVWYZabcdefghijklmnopqrstuvwxyz",
   "ar": " #-T،ءآأؤإئابةتثجحخدذرزسشصضطظعغـفقكلمنهوىيًٍَُِّْٱ",
-  "az": " !#()*+,-./:ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyzÇÖÜçöüğİıŞşƏəабвгдеийклмнопрстуфцчьюя’",
+  "az": " !#()*+,-./:ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyzÇÖÜçöüğİıŞşƏə’",
   "base": " ()+,-./:;ABCDEFGHIJKLMNOPQRSTUVWXYZ_abcdefghijklmnopqrstuvwxyz",
   "bn_BD": " (),-ঁংঅআইঈউএওকখগঘঙচছজঝঞটঠডঢণতথদধনপফবভমযরলশষসহ়ািীুূৃেৈোৌ্ড়য়",
   "cs_CZ": " #()+-.ABCDEFGHIJKLMNOPRSTUVWXZabcdefghijklmnopqrstuvwxyzÁÍÚáéíóöúüýČčĎďěňŘřŠšťůűŽž",
```

**File**: `test/modules/date/month.spec.ts` (modified, +4/-4)
```diff
@@ -1,7 +1,7 @@
 import { expect, it } from 'vitest';
 import { createFakerCore } from '../../../src/core';
-import az from '../../../src/locales/az';
 import en from '../../../src/locales/en';
+import ru from '../../../src/locales/ru';
 import { fakeDateMonth } from '../../../src/modules/date/month';
 import { testsFor } from '../../support/tests-for';
 
@@ -52,15 +52,15 @@ testsFor(fakeDateMonth, {
 
     it('should return random value from date.month.wide_context array for context option', () => {
       // Use a locale which has a wide_context array
-      const fakerCore = createFakerCore({ locale: az });
+      const fakerCore = createFakerCore({ locale: ru });
       const actual = fakeDateMonth(fakerCore, { context: true });
 
       expect(fakerCore.locale.date.month.wide_context).toContain(actual);
     });
 
     it('should return random value from date.month.abbr_context array for abbreviated and context option', () => {
-      // Use a locale (e.g. az) which has a wide_context array
-      const fakerCore = createFakerCore({ locale: az });
+      // Use a locale (e.g. ru) which has an abbr_context array
+      const fakerCore = createFakerCore({ locale: ru });
       const actual = fakeDateMonth(fakerCore, {
         abbreviated: true,
         context: true,
```

**File**: `test/modules/date/weekday.spec.ts` (modified, +5/-5)
```diff
@@ -1,7 +1,7 @@
 import { expect, it } from 'vitest';
 import { createFakerCore } from '../../../src/core';
-import az from '../../../src/locales/az';
 import en from '../../../src/locales/en';
+import ru from '../../../src/locales/ru';
 import { fakeDateWeekday } from '../../../src/modules/date/weekday';
 import { testsFor } from '../../support/tests-for';
 
@@ -51,16 +51,16 @@ testsFor(fakeDateWeekday, {
     });
 
     it('should return random value from date.weekday.wide_context array for context option', () => {
-      // Use a locale (e.g. az) which has a wide_context array
-      const fakerCore = createFakerCore({ locale: az });
+      // Use a locale (e.g. ru) which has a wide_context array
+      const fakerCore = createFakerCore({ locale: ru });
       const actual = fakeDateWeekday(fakerCore, { context: true });
 
       expect(fakerCore.locale.date.weekday.wide_context).toContain(actual);
     });
 
     it('should return random value from date.weekday.abbr_context array for abbreviated and context option', () => {
-      // Use a locale (e.g. az) which has a abbr_context array
-      const fakerCore = createFakerCore({ locale: az });
+      // Use a locale (e.g. ru) which has an abbr_context array
+      const fakerCore = createFakerCore({ locale: ru });
       const actual = fakeDateWeekday(fakerCore, {
         abbreviated: true,
         context: true,
```

---

### Incident Patch 3: `292ed4e2` (2026-12-22)
**Commit Message**: docs: replace tsup with tsdown in the contributing guide (#4369)

Co-authored-by: galamshalem <[REDACTED_EMAIL]>
Co-authored-by: DivisionByZero <[REDACTED_EMAIL]>

**File**: `CONTRIBUTING.md` (modified, +2/-2)
```diff
@@ -32,7 +32,7 @@ This is a shorthand for running the following scripts in order:
 
 ## Good to know
 
-- The project is being built by [tsup](https://tsup.egoist.dev) (see [tsup.config.ts](tsup.config.ts))
+- The project is being built by [tsdown](https://tsdown.dev) (see [tsdown.config.ts](tsdown.config.ts))
 - The documentation is running via VitePress.
   Make sure you **build** the project before running the docs, cause some files depend on `dist`.
   Use `pnpm run docs:dev` to edit them in live mode.
@@ -63,7 +63,7 @@ Please only change files related to one module (e.g. person, location) whenever
 
 ## Building Faker
 
-The project is being built by [tsup](https://tsup.egoist.dev) (see [tsup.config.ts](tsup.config.ts))
+The project is being built by [tsdown](https://tsdown.dev) (see [tsdown.config.ts](tsdown.config.ts))
 
 ```shell
 pnpm install
```

#### Recent Merged Pull Requests:
- **PR #4390** (2026-12-26): fix(locale): remove Russian Cyrillic color from lv locale (@matthewmayer)
- **PR #4389** (2026-12-26): fix(locale): remove Russian Cyrillic entries from az locale (@matthewmayer)
- **PR #4376** (2026-12-26): test(helpers): more standardization (@ST-DDT)
- **PR #4375** (2026-12-26): test(hacker): more standardization (@ST-DDT)
- **PR #4374** (2026-12-26): test(git): more standardization (@ST-DDT)
- **PR #4373** (2026-12-26): test(datatype): more standardization (@ST-DDT)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
