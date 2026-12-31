# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: mintplex-labs-anything-llm-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "mintplex-labs-anything-llm-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T00:17:46.752Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-mintplex-labs-anything-llm-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mintplex-labs-anything-llm-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T00:17:46.752Z`  
> **Learning ID**: `LEARN-EVO-mintplex-labs-anything-llm-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 69%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from mintplex-labs-anything-llm-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/mintplex-labs-anything-llm-learnings.md`  
> **Source**: github ([https://github.com/Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm))  
> **Source Version**: `feb288b5`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T00:17:36.521Z  
> **Learning ID**: `learn-github-mintplex-labs-anything-llm`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): Mintplex-Labs/anything-llm

> **Canonical Artifact**: `07_PROJECT_LEARNING/mintplex-labs-anything-llm-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-31T00:17:36.517Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Mintplex-Labs/anything-llm`
- **Description**: Stop renting your intelligence. Own it with AnythingLLM. Everything you need for a powerful local-first agent experience 
- **Primary Language / Ecosystem**: JavaScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 69808 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `collector/utils/EncryptionWorker/index.js`
```
const crypto = require("crypto");

// Differs from EncryptionManager in that is does not set or define the keys that will be used
// to encrypt or read data and it must be told the key (as base64 string) explicitly that will be used and is provided to
// the class on creation. This key should be the same `key` that is used by the EncryptionManager class.
class EncryptionWorker {
  constructor(presetKeyBase64 = "") {
    this.key = Buffer.from(presetKeyBase64, "base64");
    this.algorithm = "aes-256-cbc";
    this.separator = ":";
  }

  log(text, ...args) {
    console.log(`\x1b[36m[EncryptionManager]\x1b[0m ${text}`, ...args);
  }

  /**
   * Give a chunk source, parse its payload query param and expand that object back into the URL
   * as additional query params
   * @param {string} chunkSource
   * @returns {URL} Javascript URL object with query params decrypted from payload query param.
   */
  expandPayload(chunkSource = "") {
    try {
      const url = new URL(chunkSource);
      if (!url.searchParams.has("payload")) return url;

      const decryptedPayload = this.decrypt(url.searchParams.get("payload"));
      const encodedParams = JSON.parse(decryptedPayload);
      url.searchParams.delete("payload"); // remove payload prop

      // Add all query params needed to replay as query params
      Object.entries(encodedParams).forEach(([key, value]) =>
        url.searchParams.append(key, value)
      );
      return url;
    } catch (e) {
      console.error(e);
    }
    return new URL(chunkSource);
  }

  encrypt(plainTextString = null) {
    try {
      if (!plainTextString)
        throw new Error("Empty string is not valid for this method.");
      const iv = crypto.randomBytes(16);
      const cipher = crypto.createCipheriv(this.algorithm, this.key, iv);
      const encrypted = cipher.update(plainTextString, "utf8", "hex");
      return [
        encrypted + cipher.final("hex"),
        Buffer.from(iv).toString("hex"),
      ].join(this.separator);
    } catch (e) {
      this.log(e);
      return null;
    }
  }

  decrypt(encryptedString) {
    try {
      const [encrypted, iv] = encryptedString.split(this.separator);
      if (!iv) throw new Error("IV not found");
      const decipher = crypto.createDecipheriv(
        this.algorithm,
        this.key,
        Buffer.from(iv, "hex")
      );
      return decipher.update(encrypted, "hex", "utf8") + decipher.final("utf8");
    } catch (e) {
      this.log(e);
      return null;
    }
  }
}

module.exports = { EncryptionWorker };

```

### Core Architecture Module: `collector/utils/OCRLoader/index.js`
```
const fs = require("fs");
const os = require("os");
const path = require("path");
const { VALID_LANGUAGE_CODES } = require("./validLangs");

class OCRLoader {
  /**
   * The language code(s) to use for the OCR.
   * @type {string[]}
   */
  language;
  /**
   * The cache directory for the OCR.
   * @type {string}
   */
  cacheDir;

  /**
   * The constructor for the OCRLoader.
   * @param {Object} options - The options for the OCRLoader.
   * @param {string} options.targetLanguages - The target languages to use for the OCR as a comma separated string. eg: "eng,deu,..."
   */
  constructor({ targetLanguages = "eng" } = {}) {
    this.language = this.parseLanguages(targetLanguages);
    this.cacheDir = path.resolve(
      process.env.STORAGE_DIR
        ? path.resolve(process.env.STORAGE_DIR, `models`, `tesseract`)
        : path.resolve(__dirname, `../../../server/storage/models/tesseract`)
    );

    // Ensure the cache directory exists or else Tesseract will persist the cache in the default location.
    if (!fs.existsSync(this.cacheDir))
      fs.mkdirSync(this.cacheDir, { recursive: true });
    this.log(
      `OCRLoader initialized with language support for:`,
      this.language.map((lang) => VALID_LANGUAGE_CODES[lang]).join(", ")
    );
  }

  /**
   * Parses the language code from a provided comma separated string of language codes.
   * @param {string} language - The language code to parse.
   * @returns {string[]} The parsed language code.
   */
  parseLanguages(language = null) {
    try {
      if (!language || typeof language !== "string") return ["eng"];
      const langList = language
        .split(",")
        .map((lang) => (lang.trim() !== "" ? lang.trim() : null))
        .filter(Boolean)
        .filter((lang) => VALID_LANGUAGE_CODES.hasOwnProperty(lang));
      if (langList.length === 0) return ["eng"];
      return langList;
    } catch (e) {
      this.log(`Error parsing languages: ${e.message}`, e.stack);
      return ["eng"];
    }
  }

  log(text, ...args) {
    console.log(`\x1b[36m[OCRLoader]\x1b[0m ${text}`, ...args);
  }

  /**
   * Starts a Tesseract worker with this loader's languages, downloading the
   * language data into the cache if it is missing.
   * @returns {Promise<import("tesseract.js").Worker>}
   * @throws {Error} When the language data cannot be downloaded or loaded.
   */
  async #startWorker() {
    const { createWorker, OEM } = require("tesseract.js");
    // createWorker never settles if its own language load fails, so start the
    // worker without languages and load them with reinitialize, which rejects.
    // The no-op errorHandler stops tesseract.js from also rethrowing the error.
    const worker = await createWorker([], OEM.LSTM_ONLY, {
      cachePath: this.cacheDir,
      errorHandler: () => {},
    });
    try {
      await worker.reinitialize(this.language, OEM.LSTM_ONLY);
      return worker;
    } catch (error) {
      // After a failed init tesseract.js still posts a resolve for the job it
      // already rejected, which crashes its message handler. Detach it first.
      worker.worker.removeAllListeners("message");
      await worker.terminate();
      throw new Error(
        `Could not load OCR language data (${this.language.join(", ")}): ${
          error?.message ?? error
        }`
      );
    }
  }

  /**
   * Starts `count` workers. If any fails to start, the others are terminated
   * and that error is thrown.
   * @param {number} count
   * @returns {Promise<import("tesseract.js").Worker[]>}
   */
  async #startWorkerPool(count) {
    const results = await Promise.allSettled(
      Array.from({ length: count }, () => this.#startWorker())
    );
    const workers = results
      .filter((result) => result.status === "fulfilled")
      .map((result) => result.value);
    if (workers.length === count) return workers;

    await Promise.all(workers.map((worker) => worker.terminate()));
    throw results.find((result) => result.status === "rejected").reason;
  }

  /**
   * Loads a PDF file and returns an array of documents.
   * This function is reserved to parsing for SCANNED documents - digital documents are not supported in this function
   * @returns {Promise<{pageContent: string, metadata: object}[]>} An array of documents with page content and metadata.
   * @throws {Error} When the OCR language data cannot be loaded.
   */
  async ocrPDF(
    filePath,
    { maxExecutionTime = 300_000, batchSize = 10, maxWorkers = null } = {}
  ) {
    if (
      !filePath ||
      !fs.existsSync(filePath) ||
      !fs.statSync(filePath).isFile()
    ) {
      this.log(`File ${filePath} does not exist. Skipping OCR.`);
      return [];
    }

    const documentTitle = path.basename(filePath);
    this.log(`Starting OCR of ${documentTitle}`);
    const pdfjs = await import("pdf-parse/lib/pdf.js/v2.0.550/build/pdf.js");
    let buffer = fs.readFileSync(filePath);

    // Small files are read into a slice of Node's shared buffer pool, and this
    // pdf.js version ignores the slice's offset, so pass it a standalone copy.
    const pdfDocument = await pdfjs.getDocument({
      data: new Uint8Array(buffer),
    });

    const documents = [];
    const meta = await pdfDocument.getMetadata().catch(() => null);
    const metadata = {
      source: filePath,
      pdf: {
        version: "v2.0.550",
        info: meta?.info,
        metadata: meta?.metadata,
        totalPages: pdfDocument.numPages,
      },
    };

    const pdfSharp = new PDFSharp({
      validOps: [
        pdfjs.OPS.paintJpegXObject,
        pdfjs.OPS.paintImageXObject,
        pdfjs.OPS.paintInlineImageXObject,
      ],
    });
    await pdfSharp.init();

    const BATCH_SIZE = batchSize;
    const MAX_EXECUTION_TIME = maxExecutionTime;
    const NUM_WORKERS = maxWorkers ?? Math.min(os.cpus().length, 4);
    const totalPages = pdfDocument.numPages;
    const workerPool = await this.#startWorkerPool(NUM_WORKERS);

    const startTime = Date.now();
    try {
      this.log("Bootstrapping OCR completed successfully!", {
        MAX_EXECUTION_TIME_MS: MAX_EXECUTION_TIME,
        BATCH_SIZE,
        MAX_CONCURRENT_WORKERS: NUM_WORKERS,
        TOTAL_PAGES: totalPages,
      });
      const timeoutPromise = new Promise((_, reject) => {
        setTimeout(() => {
          reject(
            new Error(
              `OCR job took too long to complete (${
                MAX_EXECUTION_TIME / 1000
              } seconds)`
            )
          );
        }, MAX_EXECUTION_TIME);
      });

      const processPages = async () => {
        for (
          let startPage = 1;
          startPage <= totalPages;
          startPage += BATCH_SIZE
        ) {
          const endPage = Math.min(startPage + BATCH_SIZE - 1, totalPages);
          const pageNumbers = Array.from(
            { length: endPage - startPage + 1 },
            (_, i) => startPage + i
          );
          this.log(`Working on pages ${startPage} - ${endPage}`);

          const pageQueue = [...pageNumbers];
          const results = [];
          const workerPromises = workerPool.map(async (worker, workerIndex) => {
            while (pageQueue.length > 0) {
              const pageNum = pageQueue.shift();
              this.log(
                `\x1b[34m[Worker ${
                  workerIndex + 1
                }]\x1b[0m assigned pg${pageNum}`
              );
              const page = await pdfDocument.getPage(pageNum);
              const imageBuffer = await pdfSharp.pageToBuffer({ page });
              page.cleanup();
              if (!imageBuffer) continue;
              const { data } = await worker.recognize(imageBuffer, {}, "text");
              this.log(
                `✅ \x1b[34m[Worker ${
                  workerIndex + 1
                }]\x1b[0m completed pg${pageNum}`
              );
              results.push({
                pageContent: data.text,
                metadata: {
                  ...metadata,
                  loc: { pageNumber: pageNum },
                },
              });
            }
          });

          await Promise.all(workerPromises);
          documents.push(
            ...results.sort(
              (a, b) => a.metadata.loc.pageNumber - b.metadata.loc.pageNumber
            )
          );
        }
        return documents;
      };

      await Promise.race([timeoutPromise, processPages()]);
    } catch (e) {
      this.log(`Error: ${e.message}`, e.stack);
    } finally {
      global.Image = undefined;
      await Promise.all(workerPool.map((worker) => worker.terminate()));
    }

    this.log(`Completed OCR of ${documentTitle}!`, {
      documentsParsed: documents.length,
      totalPages: totalPages,
      executionTime: `${((Date.now() - startTime) / 1000).toFixed(2)}s`,
    });
    return documents;
  }

  /**
   * Loads an image file and returns the OCRed text.
   * @param {string} filePath - The path to the image file.
   * @param {Object} options - The options for the OCR.
   * @param {number} options.maxExecutionTime - The maximum execution time of the OCR in milliseconds.
   * @returns {Promise<string|null>} The OCRed text, or null if OCR failed.
   * @throws {Error} When the OCR language data cannot be loaded.
   */
  async ocrImage(filePath, { maxExecutionTime = 300_000 } = {}) {
    let content = "";
    if (
      !filePath ||
      !fs.existsSync(filePath) ||
      !fs.statSync(filePath).isFile()
    ) {
      this.log(`File ${filePath} does not exist. Skipping OCR.`);
      return null;
    }

    const documentTitle = path.basename(filePath);
    this.log(`Starting OCR of ${documentTitle}`);
    const worker = await this.#startWorker();
    try {
      const startTime = Date.now();

      // Race the timeout with the OCR
      const timeoutPromise = new Promise((_, reject) => {
        setTimeout(() => {
          reject(
            new Error(
              `OCR job took too long to complete (${
                maxExecutionTime / 1000
           
```

### Core Architecture Module: `collector/utils/OCRLoader/validLangs.js`
```
/*

To get the list of valid language codes - do the following:
Open the following URL in your browser: https://tesseract-ocr.github.io/tessdoc/Data-Files-in-different-versions.html

Check this element is the proper table tbody with all the codes via console:
document.getElementsByTagName('table').item(0).children.item(1)

Now, copy the following code and paste it into the console:
function parseLangs() {
let langs = {};
  Array.from(document.getElementsByTagName('table').item(0).children.item(1).children).forEach((el) => {
    const [codeEl, languageEl, ...rest] = el.children
    const code = codeEl.innerText.trim()
    const language = languageEl.innerText.trim()
    if (!!code && !!language) langs[code] = language
  })
  return langs;
}

now, run the function:
copy(parseLangs())
*/

const VALID_LANGUAGE_CODES = {
  afr: "Afrikaans",
  amh: "Amharic",
  ara: "Arabic",
  asm: "Assamese",
  aze: "Azerbaijani",
  aze_cyrl: "Azerbaijani - Cyrilic",
  bel: "Belarusian",
  ben: "Bengali",
  bod: "Tibetan",
  bos: "Bosnian",
  bre: "Breton",
  bul: "Bulgarian",
  cat: "Catalan; Valencian",
  ceb: "Cebuano",
  ces: "Czech",
  chi_sim: "Chinese - Simplified",
  chi_tra: "Chinese - Traditional",
  chr: "Cherokee",
  cos: "Corsican",
  cym: "Welsh",
  dan: "Danish",
  dan_frak: "Danish - Fraktur (contrib)",
  deu: "German",
  deu_frak: "German - Fraktur (contrib)",
  deu_latf: "German (Fraktur Latin)",
  dzo: "Dzongkha",
  ell: "Greek, Modern (1453-)",
  eng: "English",
  enm: "English, Middle (1100-1500)",
  epo: "Esperanto",
  equ: "Math / equation detection module",
  est: "Estonian",
  eus: "Basque",
  fao: "Faroese",
  fas: "Persian",
  fil: "Filipino (old - Tagalog)",
  fin: "Finnish",
  fra: "French",
  frk: "German - Fraktur (now deu_latf)",
  frm: "French, Middle (ca.1400-1600)",
  fry: "Western Frisian",
  gla: "Scottish Gaelic",
  gle: "Irish",
  glg: "Galician",
  grc: "Greek, Ancient (to 1453) (contrib)",
  guj: "Gujarati",
  hat: "Haitian; Haitian Creole",
  heb: "Hebrew",
  hin: "Hindi",
  hrv: "Croatian",
  hun: "Hungarian",
  hye: "Armenian",
  iku: "Inuktitut",
  ind: "Indonesian",
  isl: "Icelandic",
  ita: "Italian",
  ita_old: "Italian - Old",
  jav: "Javanese",
  jpn: "Japanese",
  kan: "Kannada",
  kat: "Georgian",
  kat_old: "Georgian - Old",
  kaz: "Kazakh",
  khm: "Central Khmer",
  kir: "Kirghiz; Kyrgyz",
  kmr: "Kurmanji (Kurdish - Latin Script)",
  kor: "Korean",
  kor_vert: "Korean (vertical)",
  kur: "Kurdish (Arabic Script)",
  lao: "Lao",
  lat: "Latin",
  lav: "Latvian",
  lit: "Lithuanian",
  ltz: "Luxembourgish",
  mal: "Malayalam",
  mar: "Marathi",
  mkd: "Macedonian",
  mlt: "Maltese",
  mon: "Mongolian",
  mri: "Maori",
  msa: "Malay",
  mya: "Burmese",
  nep: "Nepali",
  nld: "Dutch; Flemish",
  nor: "Norwegian",
  oci: "Occitan (post 1500)",
  ori: "Oriya",
  osd: "Orientation and script detection module",
  pan: "Panjabi; Punjabi",
  pol: "Polish",
  por: "Portuguese",
  pus: "Pushto; Pashto",
  que: "Quechua",
  ron: "Romanian; Moldavian; Moldovan",
  rus: "Russian",
  san: "Sanskrit",
  sin: "Sinhala; Sinhalese",
  slk: "Slovak",
  slk_frak: "Slovak - Fraktur (contrib)",
  slv: "Slovenian",
  snd: "Sindhi",
  spa: "Spanish; Castilian",
  spa_old: "Spanish; Castilian - Old",
  sqi: "Albanian",
  srp: "Serbian",
  srp_latn: "Serbian - Latin",
  sun: "Sundanese",
  swa: "Swahili",
  swe: "Swedish",
  syr: "Syriac",
  tam: "Tamil",
  tat: "Tatar",
  tel: "Telugu",
  tgk: "Tajik",
  tgl: "Tagalog (new - Filipino)",
  tha: "Thai",
  tir: "Tigrinya",
  ton: "Tonga",
  tur: "Turkish",
  uig: "Uighur; Uyghur",
  ukr: "Ukrainian",
  urd: "Urdu",
  uzb: "Uzbek",
  uzb_cyrl: "Uzbek - Cyrilic",
  vie: "Vietnamese",
  yid: "Yiddish",
  yor: "Yoruba",
};

module.exports.VALID_LANGUAGE_CODES = VALID_LANGUAGE_CODES;

```

### Core Architecture Module: `collector/utils/WhisperProviders/GenericOpenAiWhisper.js`
```
const fs = require("fs");

class GenericOpenAiWhisper {
  constructor({ options }) {
    const { OpenAI: OpenAIApi } = require("openai");
    if (!options.WhisperGenericOpenAiBaseUrl)
      throw new Error("No base URL was set.");

    this.openai = new OpenAIApi({
      baseURL: options.WhisperGenericOpenAiBaseUrl,
      apiKey: options.WhisperGenericOpenAiApiKey || null,
    });
    this.model = options.WhisperGenericOpenAiModel || "whisper-small";
    this.temperature = 0;
    this.#log("Initialized.");
  }

  #log(text, ...args) {
    console.log(`\x1b[32m[GenericOpenAiWhisper]\x1b[0m ${text}`, ...args);
  }

  async processFile(fullFilePath) {
    return await this.openai.audio.transcriptions
      .create({
        file: fs.createReadStream(fullFilePath),
        model: this.model,
        temperature: this.temperature,
      })
      .then((response) => {
        if (!response) {
          return {
            content: "",
            error: "No content was able to be transcribed.",
          };
        }

        return { content: response.text, error: null };
      })
      .catch((error) => {
        this.#log(
          `Could not get any response from openai compatible whisper endpoint`,
          error.message
        );
        return { content: "", error: error.message };
      });
  }
}

module.exports = {
  GenericOpenAiWhisper,
};

```

### Core Architecture Module: `collector/utils/WhisperProviders/OpenAiWhisper.js`
```
const fs = require("fs");

class OpenAiWhisper {
  constructor({ options }) {
    const { OpenAI: OpenAIApi } = require("openai");
    if (!options.openAiKey) throw new Error("No OpenAI API key was set.");

    this.openai = new OpenAIApi({
      apiKey: options.openAiKey,
    });
    this.model = "gpt-transcribe";
    this.#log("Initialized.");
  }

  #log(text, ...args) {
    console.log(`\x1b[32m[OpenAiWhisper]\x1b[0m ${text}`, ...args);
  }

  async processFile(fullFilePath) {
    return await this.openai.audio.transcriptions
      .create({
        file: fs.createReadStream(fullFilePath),
        model: this.model,
      })
      .then((response) => {
        if (!response) {
          return {
            content: "",
            error: "No content was able to be transcribed.",
          };
        }

        return { content: response.text, error: null };
      })
      .catch((error) => {
        this.#log(
          `Could not get any response from openai whisper`,
          error.message
        );
        return { content: "", error: error.message };
      });
  }
}

module.exports = {
  OpenAiWhisper,
};

```

### Core Architecture Module: `collector/utils/WhisperProviders/ffmpeg/index.js`
```
const fs = require("fs");
const path = require("path");
const { execSync, spawn } = require("child_process");
const { patchShellEnvironmentPath } = require("../../shell");
/**
 * Custom FFMPEG wrapper class for audio file conversion.
 * Replaces deprecated fluent-ffmpeg package.
 * Locates ffmpeg binary and converts audio files to required
 * WAV format (16k hz mono 32f) for Whisper transcription.
 *
 * @class FFMPEGWrapper
 */
class FFMPEGWrapper {
  static _instance;

  constructor() {
    if (FFMPEGWrapper._instance) return FFMPEGWrapper._instance;
    FFMPEGWrapper._instance = this;
    this._ffmpegPath = null;
  }

  log(text, ...args) {
    console.log(`\x1b[35m[FFMPEG]\x1b[0m ${text}`, ...args);
  }

  /**
   * Locates ffmpeg binary.
   * Uses fix-path on non-Windows platforms to ensure we can find ffmpeg.
   *
   * @returns {Promise<string>} Path to ffmpeg binary
   * @throws {Error}
   */
  async ffmpegPath() {
    if (this._ffmpegPath) return this._ffmpegPath;
    await patchShellEnvironmentPath();

    try {
      const which = process.platform === "win32" ? "where" : "which";
      const result = execSync(`${which} ffmpeg`, { encoding: "utf8" }).trim();
      const candidatePath = result?.split("\n")?.[0]?.trim();
      if (!candidatePath) throw new Error("FFMPEG candidate path not found.");
      if (!this.isValidFFMPEG(candidatePath))
        throw new Error("FFMPEG candidate path is not valid ffmpeg binary.");

      this.log(`Found FFMPEG binary at ${candidatePath}`);
      this._ffmpegPath = candidatePath;
      return this._ffmpegPath;
    } catch (error) {
      this.log(error.message);
    }

    throw new Error("FFMPEG binary not found.");
  }

  /**
   * Validates that path points to a valid ffmpeg binary.
   * Runs ffmpeg -version command.
   *
   * @param {string} pathToTest - Path of ffmpeg binary
   * @returns {boolean}
   */
  isValidFFMPEG(pathToTest) {
    try {
      if (!pathToTest || !fs.existsSync(pathToTest)) return false;
      execSync(`"${pathToTest}" -version`, { encoding: "utf8", stdio: "pipe" });
      return true;
    } catch {
      return false;
    }
  }

  /**
   * Converts audio file to WAV format with required parameters for Whisper.
   * Output: 16k hz, mono, 32bit float.
   *
   * @param {string} inputPath - Input path for audio file (any format supported by ffmpeg)
   * @param {string} outputPath - Output path for converted file
   * @returns {Promise<boolean>}
   * @throws {Error} If ffmpeg binary cannot be found or conversion fails
   */
  async convertAudioToWav(inputPath, outputPath) {
    if (!fs.existsSync(inputPath))
      throw new Error(`Input file ${inputPath} does not exist.`);
    const outputDir = path.dirname(outputPath);
    if (!fs.existsSync(outputDir)) fs.mkdirSync(outputDir, { recursive: true });

    this.log(`Converting ${path.basename(inputPath)} to WAV format...`);
    // Convert to 16k hz mono 32f
    const result = await this.#run(await this.ffmpegPath(), [
      "-i",
      inputPath,
      "-ar",
      "16000",
      "-ac",
      "1",
      "-acodec",
      "pcm_f32le",
      "-y",
      outputPath,
    ]);

    // ffmpeg writes progress to stderr
    if (result.stderr) this.log(result.stderr.trim());
    if (result.status !== 0) throw new Error(`FFMPEG conversion failed`);
    this.log(`Conversion complete: ${path.basename(outputPath)}`);
    return true;
  }

  /**
   * Runs ffmpeg without blocking the event loop. A long conversion would
   * otherwise stall every other request the collector is serving until it
   * finished.
   * @param {string} binary - Path to the ffmpeg binary
   * @param {string[]} args
   * @returns {Promise<{status: number|null, stderr: string}>} status is null if ffmpeg could not be started
   */
  #run(binary, args) {
    return new Promise((resolve) => {
      let stderr = "";
      const child = spawn(binary, args, { windowsHide: true });
      child.stdout.resume();
      child.stderr.setEncoding("utf8");
      child.stderr.on("data", (chunk) => (stderr += chunk));
      child.on("error", () => resolve({ status: null, stderr }));
      child.on("close", (status) => resolve({ status, stderr }));
    });
  }
}

module.exports = { FFMPEGWrapper };

```

### Core Architecture Module: `collector/utils/WhisperProviders/localWhisper.js`
```
const fs = require("fs");
const path = require("path");
const { fork } = require("child_process");
const { v4 } = require("uuid");
const defaultWhisper = "Xenova/whisper-small"; // Model Card: https://huggingface.co/Xenova/whisper-small
const fileSize = {
  "Xenova/whisper-small": "250mb",
  "Xenova/whisper-large": "1.56GB",
};

const WORKER_PATH = path.resolve(__dirname, "localWhisperWorker.js");

/**
 * Transcriptions run one at a time: each one loads the whole model, so running
 * several at once multiplies the peak memory.
 * @type {Promise<unknown>}
 */
let transcriptionQueue = Promise.resolve();

class LocalWhisper {
  constructor({ options }) {
    this.model = options?.WhisperModelPref ?? defaultWhisper;
    this.fileSize = fileSize[this.model];
    this.cacheDir = path.resolve(
      process.env.STORAGE_DIR
        ? path.resolve(process.env.STORAGE_DIR, `models`)
        : path.resolve(__dirname, `../../../server/storage/models`)
    );

    this.modelPath = path.resolve(this.cacheDir, ...this.model.split("/"));
    // Make directory when it does not exist in existing installations
    if (!fs.existsSync(this.cacheDir))
      fs.mkdirSync(this.cacheDir, { recursive: true });

    this.#log("Initialized.");
  }

  #log(text, ...args) {
    console.log(`\x1b[32m[LocalWhisper]\x1b[0m ${text}`, ...args);
  }

  #validateAudioFile(wavFile) {
    const sampleRate = wavFile.fmt.sampleRate;
    const duration = wavFile.data.samples / sampleRate;

    // Most speech recognition systems expect minimum 8kHz
    // But we'll set it lower to be safe
    if (sampleRate < 4000) {
      // 4kHz minimum
      throw new Error(
        "Audio file sample rate is too low for accurate transcription. Minimum required is 4kHz."
      );
    }

    // Typical audio file duration limits
    const MAX_DURATION_SECONDS = 4 * 60 * 60; // 4 hours
    if (duration > MAX_DURATION_SECONDS) {
      throw new Error("Audio file duration exceeds maximum limit of 4 hours.");
    }

    // Check final sample count after upsampling to prevent memory issues
    const targetSampleRate = 16000;
    const upsampledSamples = duration * targetSampleRate;
    const MAX_SAMPLES = 230_400_000; // ~4 hours at 16kHz

    if (upsampledSamples > MAX_SAMPLES) {
      throw new Error("Audio file exceeds maximum allowed length.");
    }

    return true;
  }

  async #convertToWavAudioData(sourcePath) {
    try {
      let buffer;
      const wavefile = require("wavefile");
      const { FFMPEGWrapper } = require("./ffmpeg");
      const ffmpeg = new FFMPEGWrapper();
      const outFolder = path.resolve(__dirname, `../../storage/tmp`);
      if (!fs.existsSync(outFolder))
        fs.mkdirSync(outFolder, { recursive: true });

      const outputFile = path.resolve(outFolder, `${v4()}.wav`);
      const success = await ffmpeg.convertAudioToWav(sourcePath, outputFile);
      if (!success)
        throw new Error(
          "[Conversion Failed]: Could not convert file to .wav format!"
        );

      buffer = fs.readFileSync(outputFile);
      fs.rmSync(outputFile);

      const wavFile = new wavefile.WaveFile(buffer);
      try {
        this.#validateAudioFile(wavFile);
      } catch (error) {
        this.#log(`Audio validation failed: ${error.message}`);
        throw new Error(`Invalid audio file: ${error.message}`);
      }

      // Although we use ffmpeg to convert to the correct format (16k hz 32f),
      // different versions of ffmpeg produce different results based on the
      // environment. To ensure consistency, we convert to the correct format again.
      wavFile.toBitDepth("32f");
      wavFile.toSampleRate(16000);

      let audioData = wavFile.getSamples();
      if (Array.isArray(audioData)) {
        if (audioData.length > 1) {
          const SCALING_FACTOR = Math.sqrt(2);

          // Merge channels into first channel to save memory
          for (let i = 0; i < audioData[0].length; ++i) {
            audioData[0][i] =
              (SCALING_FACTOR * (audioData[0][i] + audioData[1][i])) / 2;
          }
        }
        audioData = audioData[0];
      }

      return audioData;
    } catch (error) {
      console.error(`convertToWavAudioData`, error);
      return null;
    }
  }

  async client() {
    if (!fs.existsSync(this.modelPath)) {
      this.#log(
        `The native whisper model has never been run and will be downloaded right now. Subsequent runs will be faster. (~${this.fileSize})`
      );
    }

    try {
      // Convert ESM to CommonJS via import so we can load this library.
      const pipeline = (...args) =>
        import("@xenova/transformers").then(({ pipeline }) => {
          return pipeline(...args);
        });
      return await pipeline("automatic-speech-recognition", this.model, {
        cache_dir: this.cacheDir,
        ...(!fs.existsSync(this.modelPath)
          ? {
              // Show download progress if we need to download any files
              progress_callback: (data) => {
                if (!data.hasOwnProperty("progress")) return;
                console.log(
                  `\x1b[34m[ONNXWhisper - Downloading Model Files]\x1b[0m ${
                    data.file
                  } ${~~data?.progress}%`
                );
              },
            }
          : {}),
      });
    } catch (error) {
      let errMsg = error.message;
      if (errMsg.includes("Could not locate file")) {
        errMsg =
          "The native whisper model failed to download from the huggingface.co CDN. Your internet connection may be unstable or blocked by Huggingface.co - you will need to download the model manually and place it in the storage/models folder to use local Whisper transcription.";
      }

      this.#log(
        `Failed to load the native whisper model: ${errMsg}`,
        error.stack
      );
      throw new Error(errMsg);
    }
  }

  /**
   * Transcribes the file in a short-lived child process. onnxruntime-node does
   * not free a loaded model, so the child's exit is what returns the model's
   * memory to the OS, and running out of memory only kills the child.
   * @param {string} fullFilePath
   * @param {string} filename
   * @returns {Promise<{content: string|null, error: string|null}>}
   */
  processFile(fullFilePath, filename) {
    const run = () => this.#transcribeInChildProcess(fullFilePath, filename);
    const result = transcriptionQueue.then(run, run);
    transcriptionQueue = result.catch(() => {});
    return result;
  }

  #transcribeInChildProcess(fullFilePath, filename) {
    return new Promise((resolve) => {
      let result = null;
      let settled = false;
      const settle = (value) => {
        if (settled) return;
        settled = true;
        resolve(value);
      };

      const child = fork(WORKER_PATH);
      child.on("message", (message) => (result = message));
      child.on("error", (error) => {
        this.#log(`Transcription process failed: ${error.message}`);
        settle({ content: null, error: error.message });
      });
      child.on("exit", (code, signal) => {
        if (result) return settle(result);
        const reason = signal ? `signal ${signal}` : `code ${code}`;
        this.#log(`Transcription process exited without a result (${reason}).`);
        settle({
          content: null,
          error: `The local Whisper transcription process exited unexpectedly (${reason}). It may have run out of memory.`,
        });
      });
      try {
        child.send({
          fullFilePath,
          filename,
          options: { WhisperModelPref: this.model },
        });
      } catch (error) {
        child.kill();
        settle({ content: null, error: error.message });
      }
    });
  }

  /**
   * Transcribes the file in the current process. Called by
   * localWhisperWorker.js; use processFile() everywhere else.
   * @param {string} fullFilePath
   * @param {string} filename
   * @returns {Promise<{content: string|null, error: string|null}>}
   */
  async transcribe(fullFilePath, filename) {
    try {
      const audioDataPromise = new Promise((resolve) =>
        this.#convertToWavAudioData(fullFilePath).then((audioData) =>
          resolve(audioData)
        )
      );
      const [audioData, transcriber] = await Promise.all([
        audioDataPromise,
        this.client(),
      ]);

      if (!audioData) {
        this.#log(`Failed to parse content from ${filename}.`);
        return {
          content: null,
          error: `Failed to parse content from ${filename}.`,
        };
      }

      this.#log(`Transcribing audio data to text...`);
      const { text } = await transcriber(audioData, {
        chunk_length_s: 30,
        stride_length_s: 5,
      });

      return { content: text, error: null };
    } catch (error) {
      return { content: null, error: error.message };
    }
  }
}

module.exports = {
  LocalWhisper,
};

```

### Core Architecture Module: `collector/utils/WhisperProviders/localWhisperWorker.js`
```
// Child process for LocalWhisper.processFile(): runs one transcription and exits.
require("../logger")();

process.once("message", async ({ fullFilePath, filename, options }) => {
  let result;
  try {
    const { LocalWhisper } = require("./localWhisper");
    result = await new LocalWhisper({ options }).transcribe(
      fullFilePath,
      filename
    );
  } catch (error) {
    result = { content: null, error: error.message };
  }
  process.send(result, () => process.exit(0));
});

```

### Core Architecture Module: `collector/utils/comKey/index.js`
```
const crypto = require("crypto");
const fs = require("fs");
const path = require("path");
const keyPath =
  process.env.NODE_ENV === "development"
    ? path.resolve(__dirname, `../../../server/storage/comkey`)
    : path.resolve(
        process.env.STORAGE_DIR ??
          path.resolve(__dirname, `../../../server/storage`),
        `comkey`
      );

class CommunicationKey {
  #pubKeyName = "ipc-pub.pem";
  #storageLoc = keyPath;

  constructor() {}

  log(text, ...args) {
    console.log(`\x1b[36m[CommunicationKeyVerify]\x1b[0m ${text}`, ...args);
  }

  #readPublicKey() {
    return fs.readFileSync(path.resolve(this.#storageLoc, this.#pubKeyName));
  }

  // Given a signed payload from private key from /app/server/ this signature should
  // decode to match the textData provided. This class does verification only in collector.
  // Note: The textData is typically the JSON stringified body sent to the document processor API.
  verify(signature = "", textData = "") {
    try {
      let data = textData;
      if (typeof textData !== "string") data = JSON.stringify(data);
      return crypto.verify(
        "RSA-SHA256",
        Buffer.from(data),
        this.#readPublicKey(),
        Buffer.from(signature, "hex")
      );
    } catch {}
    return false;
  }

  // Use the rolling public-key to decrypt arbitrary data that was encrypted via the private key on the server side CommunicationKey class
  // that we know was done with the same key-pair and the given input is in base64 format already.
  // Returns plaintext string of the data that was encrypted.
  decrypt(base64String = "") {
    return crypto
      .publicDecrypt(this.#readPublicKey(), Buffer.from(base64String, "base64"))
      .toString();
  }
}

module.exports = { CommunicationKey };

```

### Core Architecture Module: `collector/utils/constants.js`
```
const WATCH_DIRECTORY = require("path").resolve(__dirname, "../hotdir");

const ACCEPTED_MIMES = {
  "text/plain": [".txt", ".md", ".org", ".adoc", ".rst"],
  "text/html": [".html"],
  "text/csv": [".csv"],
  "application/json": [".json"],
  // TODO: Create asDoc.js that works for standard MS Word files.
  // "application/msword": [".doc"],

  "application/vnd.openxmlformats-officedocument.wordprocessingml.document": [
    ".docx",
  ],
  "application/vnd.openxmlformats-officedocument.presentationml.presentation": [
    ".pptx",
  ],

  "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet": [
    ".xlsx",
  ],

  "application/vnd.oasis.opendocument.text": [".odt"],
  "application/vnd.oasis.opendocument.presentation": [".odp"],

  "application/pdf": [".pdf"],
  "application/mbox": [".mbox"],

  "audio/wav": [".wav"],
  "audio/mpeg": [".mp3"],
  "audio/ogg": [".ogg", ".oga"],
  "audio/opus": [".opus"],
  "audio/mp4": [".m4a"],
  "audio/x-m4a": [".m4a"],
  "audio/webm": [".webm"],

  "video/mp4": [".mp4"],
  "video/mpeg": [".mpeg"],
  "video/quicktime": [".mov"],
  "application/epub+zip": [".epub"],
  "image/png": [".png"],
  "image/jpeg": [".jpg"],
  "image/jpg": [".jpg"],
  "image/webp": [".webp"],
};

const SUPPORTED_FILETYPE_CONVERTERS = {
  ".txt": "./convert/asTxt.js",
  ".md": "./convert/asTxt.js",
  ".org": "./convert/asTxt.js",
  ".adoc": "./convert/asTxt.js",
  ".rst": "./convert/asTxt.js",
  ".csv": "./convert/asTxt.js",
  ".json": "./convert/asTxt.js",

  ".html": "./convert/asTxt.js",
  ".pdf": "./convert/asPDF/index.js",

  ".docx": "./convert/asDocx.js",
  // TODO: Create asDoc.js that works for standard MS Word files.
  // ".doc": "./convert/asDoc.js",

  ".pptx": "./convert/asOfficeMime.js",

  ".odt": "./convert/asOfficeMime.js",
  ".odp": "./convert/asOfficeMime.js",

  ".xlsx": "./convert/asXlsx.js",

  ".mbox": "./convert/asMbox.js",

  ".epub": "./convert/asEPub.js",

  ".mp3": "./convert/asAudio.js",
  ".wav": "./convert/asAudio.js",
  ".mp4": "./convert/asAudio.js",
  ".mpeg": "./convert/asAudio.js",
  ".mov": "./convert/asAudio.js",
  ".ogg": "./convert/asAudio.js",
  ".oga": "./convert/asAudio.js",
  ".opus": "./convert/asAudio.js",
  ".m4a": "./convert/asAudio.js",
  ".webm": "./convert/asAudio.js",

  ".png": "./convert/asImage.js",
  ".jpg": "./convert/asImage.js",
  ".jpeg": "./convert/asImage.js",
  ".webp": "./convert/asImage.js",
};

module.exports = {
  SUPPORTED_FILETYPE_CONVERTERS,
  WATCH_DIRECTORY,
  ACCEPTED_MIMES,
};

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #7298** (2026-11-20): **[BUG]: empty responses when generating artifacts**
  *Symptoms*: ### How are you running AnythingLLM?  AnythingLLM desktop app  ### What happened?  Running the v1.20.0 AppImage on Ubuntu 26.04 LTS, if I make requests that would create files or code, it will not send the results to the chat response. ie, the "copy block" is empty (checked for a dark mode issue, nothing to highlight) and inline response comments will have a header but no code, etc. The code will show up if I expand the "thinking" response during the chat and can get written out to files.  Examples:  <img width="746" height="418" alt="Screenshot_20261119_144141" src="https://github.com/user-attachments/assets/69fe64c1-290c-487e-b5fe-77398d2918e5" />  <img width="746" height="809" alt="Screenshot_20261119_144332" src="https://github.com/user-attachments/assets/767cee5b-3c8e-4d7e-9671-4c94789851d5" />  ### Are there known steps to reproduce?  _No response_  ### LLM Provider & Model (if applicable)  gemm4:e4b, qwen3.6:35b-a3b, qwen3:8b via ollama  ### Embedder Provider & Model (if applicable)  _No response_

- **Issue #7039** (2026-11-09): **[BUG]: division by zero panic in lance-encoding during RAG queries**
  *Symptoms*: ### How are you running AnythingLLM?  Docker (remote machine)  ### What happened?  When attempting to query the vector database (RAG) with certain documents, the backend service crashes with a `division by zero` panic. This occurs because the underlying `lance-encoding` library (version `0.22.0`) fails to handle normalization for vectors with a zero length.  The following logs were captured from the `anythingllm` container: ```text [192.168.1.106] thread 'tokio-runtime-worker' panicked at /home/build_user/.cargo/registry/src/index.crates.io-6f17d22bba15001f/lance-encoding-0.22.0/src/data.rs:425:9: [192.168.1.106] attempt to divide by zero [192.168.1.106] thread 'tokio-runtime-worker' panicked at /home/build_user/.cargo/registry/src/index.crates.io-6f17d22bba15001f/lance-encoding-0.22.0/src/decoder.rs:1489:65: [192.168.1.106] called `Result::unwrap()` on an `Err` value: JoinError::Panic(Id(158), "attempt to divide by zero", ...) ```  **Root Cause Analysis:** The crash is caused by a known bug in the `lance-encoding` crate version `0.22.0`. Specifically, the normalization logic does not check for zero-length vectors before performing division, leading to a panic when the query vector is empty or improperly formatted.  This issue is documented in the **LanceDB** project, which provides the `lance-encoding` crate: - **Issue Report:** https://github.com/lancedb/lancedb/issues/3026 - **Fix Pull Request:** https://github.com/lancedb/lancedb/pull/3613  The fix was implemented in the 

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

### Incident Patch 1: `47ef4b66` (2026-12-30)
**Commit Message**: fix: drop WebSocket connections that send invalid frames instead of exiting the server (#8070)

https://github.com/Mintplex-Labs/anything-llm/security/advisories/GHSA-8vp2-fvf9-5g7f

**File**: `server/index.js` (modified, +2/-2)
```diff
@@ -22,7 +22,7 @@ const { inviteEndpoints } = require("./endpoints/invite");
 const { utilEndpoints } = require("./endpoints/utils");
 const { developerEndpoints } = require("./endpoints/api");
 const { extensionEndpoints } = require("./endpoints/extensions");
-const { bootHTTP, bootSSL } = require("./utils/boot");
+const { bootHTTP, bootSSL, mountWebSockets } = require("./utils/boot");
 const { workspaceThreadEndpoints } = require("./endpoints/workspaceThreads");
 const { documentEndpoints } = require("./endpoints/document");
 const { agentWebsocket } = require("./endpoints/agentWebsocket");
@@ -94,7 +94,7 @@ app.use((err, request, response, next) => {
 if (!!process.env.ENABLE_HTTPS) {
   bootSSL(app, process.env.SERVER_PORT || 3001);
 } else {
-  require("@mintplex-labs/express-ws").default(app); // load WebSockets in non-SSL mode.
+  mountWebSockets(app); // load WebSockets in non-SSL mode.
 }
 
 app.use("/api", apiRouter);
```

**File**: `server/utils/boot/index.js` (modified, +18/-1)
```diff
@@ -9,6 +9,22 @@ const migrateWebBrowsingToDefault = require("./migrateWebBrowsingToDefault");
 const { PushNotifications } = require("../PushNotifications");
 const { TelegramBotService } = require("../telegramBot");
 
+/**
+ * Adds WebSocket routes to the app. A socket emits `error` when a client sends
+ * a frame that breaks the protocol, and an `error` event with no listener ends
+ * the process, so every accepted socket gets one that drops the connection.
+ * @param {import("express").Application} app
+ * @param {import("https").Server} [server] - the HTTPS server, when there is one
+ * @returns {{ app: import("express").Application, getWss: () => import("ws").Server }}
+ */
+function mountWebSockets(app, server) {
+  const wsInstance = require("@mintplex-labs/express-ws").default(app, server);
+  wsInstance.getWss().on("connection", (socket) => {
+    socket.on("error", () => socket.terminate());
+  });
+  return wsInstance;
+}
+
 // Testing SSL? You can make a self signed certificate and point the ENVs to that location
 // make a directory in server called 'sslcert' - cd into it
 // - openssl genrsa -aes256 -passout pass:gsahdg -out server.pass.key 4096
@@ -45,7 +61,7 @@ function bootSSL(app, port = 3001) {
       })
       .on("error", catchSigTerms);
 
-    require("@mintplex-labs/express-ws").default(app, server);
+    mountWebSockets(app, server);
     return { app, server };
   } catch (e) {
     console.error(
@@ -96,4 +112,5 @@ function catchSigTerms() {
 module.exports = {
   bootHTTP,
   bootSSL,
+  mountWebSockets,
 };
```

---

### Incident Patch 2: `4fbe2dbf` (2026-12-30)
**Commit Message**: fix(i18n): roll up ten community translation fixes (#8073)

* fix(i18n): correct Arabic labels that say something else

* fix(i18n): use the singular for one file

* fix(i18n): fix French (fr) HTML tags and truncated connector token descriptions

* fix: correct the username length in the Persian and Traditional Chinese texts

* fix(i18n): replace garbled UI labels in 11 languages

Some short labels held leftover machine output instead of a clean translation. Values only; no keys changed.

* fix(i18n): repair broken markup in 8 languages

Unclosed or misplaced code and b tags styled the rest of the sentence. Values only; no keys changed.

* fix(i18n): show the pause speech tooltip instead of its key

The key was looked up without its chat_window prefix and had been removed as unused.

* fix: correct wording of five pause tooltips

* fix(i18n): restore missing document count labels

* fix(i18n): use "Agent" instead of "Vertreter" in German UI

### Pull Request Type

- [x] 🐛 fix (Bug fix)

### Relevant Issues

Not applicable. This corrects an existing translation.

### Description

In the German UI, the "Agent" chat mode is labelled "Vertreter". This is a literal translatio

**File**: `frontend/src/components/WorkspaceChat/ChatContainer/ChatHistory/HistoricalMessage/Actions/TTSButton/asyncTts.jsx` (modified, +1/-1)
```diff
@@ -99,7 +99,7 @@ export default function AsyncTTSMessage({ slug, chatId }) {
         data-tooltip-id="message-to-speech"
         data-tooltip-content={
           speaking
-            ? t("pause_tts_speech_message")
+            ? t("chat_window.pause_tts_speech_message")
             : t("chat_window.tts_speak_message")
         }
         className="border-none text-zinc-300 light:text-slate-500"
```

**File**: `frontend/src/locales/ar/common.js` (modified, +200/-205)
```diff
@@ -365,13 +365,13 @@ const TRANSLATIONS = {
           "اسمح لوكيلك بقراءة وكتابة الملفات والبحث عنها وإدارتها داخل مجلد محدد. يدعم تعديل الملفات وتصفح المجلدات والبحث عن المحتوى.",
         learnMore: "تعرف على المزيد حول كيفية استخدام هذه المهارة.",
         configuration: "التكوين",
-        readActions: "اقرأ الإجراءات",
-        writeActions: "الإجراءات",
+        readActions: "إجراءات القراءة",
+        writeActions: "إجراءات الكتابة",
         warning:
           "الوصول إلى نظام الملفات يمكن أن يكون خطيرًا، لأنه يمكنه تعديل أو حذف الملفات. يرجى الرجوع إلى <a>الوثائق</a> قبل تمكينه.",
         skills: {
           "read-text-file": {
-            title: "اقرأ الملف",
+            title: "قراءة ملف",
             description:
               "قراءة محتويات الملفات (النصوص، الشيفرة، ملفات PDF، الصور، إلخ).",
           },
@@ -380,7 +380,7 @@ const TRANSLATIONS = {
             description: "اقرأ ملفات متعددة في وقت واحد.",
           },
           "list-directory": {
-            title: "قائمة الاتجاهات",
+            title: "عرض محتويات المجلد",
             description: "اعرض قائمة الملفات والمجلدات الموجودة في مجلد معين.",
           },
           "search-files": {
@@ -442,7 +442,7 @@ const TRANSLATIONS = {
               "إنشاء مستندات Excel للبيانات الجدولية مع الأوراق والتصميم.",
           },
           "create-docx": {
-            title: "ملفات مستندات مايكروسوفت",
+            title: "مستندات Word",
             description: "إنشاء مستندات Word مع تنسيق وتصميم أساسي.",
           },
         },
@@ -454,7 +454,7 @@ const TRANSLATIONS = {
         multiUserWarning:
           "لا تتوفر تكامل Gmail في الوضع متعدد المستخدمين لأسباب تتعلق بالأمان. يرجى تعطيل الوضع متعدد المستخدمين لاستخدام هذه الميزة.",
         configuration: "إعدادات Gmail",
-        deploymentId: "رقم التوزيع",
+        deploymentId: "معرّف النشر",
         deploymentIdHelp:
           "معرّف النشر من تطبيق الويب الخاص بك في Google Apps Script",
         apiKey: "مفتاح واجهة برمجة التطبيقات",
@@ -463,7 +463,7 @@ const TRANSLATIONS = {
         configurationRequired:
           "يرجى تكوين مُعرّف النشر والمفتاح الخاص لواجهة برمجة التطبيقات لتمكين ميزات Gmail.",
         configured: "تم التكوين",
-        searchSkills: "مهارات البحث...",
+        searchSkills: "ابحث في المهارات...",
         noSkillsFound: "لا توجد مهارات تتطابق مع بحثك.",
         categories: {
           search: {
@@ -472,7 +472,7 @@ const TRANSLATIONS = {
               "ابحث و اقرأ رسائل البريد الإلكتروني من صندوق بريدك الوارد في Gmail.",
           },
           drafts: {
-            title: "نماذج رسائل بريد إلكتروني",
+            title: "إنشاء مسودات البريد الإلكتروني",
             description: "إنشاء، وتحرير، وإدارة مسودات الرسائل الإلكترونية.",
           },
           send: {
@@ -496,7 +496,7 @@ const TRANSLATIONS = {
               "ابحث في رسائل البريد الإلكتروني باستخدام صيغة استعلام Gmail.",
           },
           readThread: {
-            title: "اقرأ الموضوع",
+            title: "قراءة سلسلة الرسائل",
             description:
               "اقرأ سلسلة رسائل بريد إلكتروني كاملة من خلال معرف المستخدم (ID).",
           },
@@ -505,20 +505,20 @@ const TRANSLATIONS = {
             description: "إنشاء رسالة بريد إلكتروني جديدة.",
           },
           createDraftReply: {
-            title: "إنشاء رد مقترح",
+            title: "إنشاء مسودة رد",
             description: "قم بإنشاء رد مقترح على موضوع قائم.",
           },
           updateDraft: {
             title: "تحديث المسودة",
             description: "تحديث رسالة بريد إلكتروني مسودة موجودة.",
           },
           getDraft: {
-            title: "الحصول على النسخة الأولية",
+            title: "الحصول على المسودة",
             description: "استرجاع مسودة محددة باستخدام رقم التعريف.",
           },
           listDrafts: {
             title: "قائمة المسودات",
-            description: "اعرض جميع رسائل البريد الإلكتروني المقترحة.",
+            description: "عرض جميع مسودات البريد الإلكتروني",
           },
           deleteDraft: {
             title: "حذف المسودة",
@@ -533,15 +533,15 @@ const TRANSLATIONS = {
             description: "أرسل بريدًا إلكترونيًا على الفور.",
           },
           replyToThread: {
-            title: "الرد على الموضوع",
+            title: "الرد على سلسلة الرسائل",
             description: "الرد على سلسلة رسائل البريد الإلكتروني على الفور.",
           },
           markRead: {
-            title: "مارك ريد",
+            title: "تمييز كمقروء",
             description: "ضع علامة على الموضوع بأنه تمت قراءته.",
           },
           markUnread: {
-            title: 'وضع علامة "لم يقرأ"',
+            title: "تمييز كغير مقروء",
             description: 'ضع علامة على الموضوع ليكون "غير مقروء".',
           },
           moveToTrash: {
@@ -550,10 +550,10 @@ const TRANSLATIONS = {
           },
           moveToArchive: {
             title: "أرشيف",
-            description: "أرشفة الموضوع",
+            description: "أرشفة سلسلة رسائل",
      
```

**File**: `frontend/src/locales/bg/common.js` (modified, +1/-0)
```diff
@@ -1771,6 +1771,7 @@ const TRANSLATIONS = {
     stt_transcription_failed: "Транскрипцията се провали: {{error}}",
     send: "Изпрати съобщението към пространството",
     tts_speak_message: "Изговори съобщението (TTS)",
+    pause_tts_speech_message: null,
     copy: "Копирай",
     regenerate: "Генерирай наново",
     regenerate_response: "Генерирай отговора наново",
```

**File**: `frontend/src/locales/ca/common.js` (modified, +1/-0)
```diff
@@ -1577,6 +1577,7 @@ const TRANSLATIONS = {
     microphone: "Parla el teu missatge.",
     send: "Envia el missatge a l'espai de treball",
     tts_speak_message: "TTS Llegeix el missatge",
+    pause_tts_speech_message: null,
     copy: "Copia",
     regenerate: "Regenera",
     regenerate_response: "Regenera la resposta",
```

**File**: `frontend/src/locales/cs/common.js` (modified, +1/-0)
```diff
@@ -1485,6 +1485,7 @@ const TRANSLATIONS = {
     microphone: "Mluvit svou výzvu.",
     send: "Odeslat zprávu výzvy do pracovního prostoru",
     tts_speak_message: "TTS Číst zprávu",
+    pause_tts_speech_message: "Pozastavit předčítání zprávy",
     copy: "Kopírovat",
     regenerate: "Regenerovat",
     regenerate_response: "Regenerovat odpověď",
```

**File**: `frontend/src/locales/da/common.js` (modified, +6/-9)
```diff
@@ -96,8 +96,7 @@ const TRANSLATIONS = {
     "experimental-features": "Eksperimentelle funktioner",
     contact: "Kontakt support",
     "browser-extension": "Browserudvidelse",
-    "system-prompt-variables":
-      "System Prompt Variables\n\nSystem Prompt Variabler",
+    "system-prompt-variables": "Systemprompt-variabler",
     interface: "Brugerpræferencer",
     branding: "Brandstrategi og white-labeling",
     chat: "Chat",
@@ -210,8 +209,7 @@ const TRANSLATIONS = {
       description:
         "Prompten, der vil blive brugt i dette arbejdsområde. Definér konteksten og instruktionerne til, at AI'en kan generere et svar. Du bør levere en omhyggeligt udformet prompt, så AI'en kan generere et relevant og præcist svar.",
       history: {
-        title:
-          "System Prompt History\n\nHistorikken over system prompts er gemt i en fil, der er placeret i din lokale mappe.\nDu kan få adgang til historikken ved at åbne filen og læse indholdet.\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.txt\n<|file_name|>system_prompt_history.
```

**File**: `frontend/src/locales/de/common.js` (modified, +5/-6)
```diff
@@ -238,7 +238,7 @@ const TRANSLATIONS = {
       automatic: {
         description:
           "wird automatisch Werkzeuge verwenden, wenn das Modell und der Anbieter native Werkzeugaufrufe unterstützen. <br />Wenn native Werkzeugaufrufe nicht unterstützt werden, müssen Sie den Befehl `@agent` verwenden, um Werkzeuge zu nutzen.",
-        title: "Vertreter",
+        title: "Agent",
       },
     },
     prompt: {
@@ -864,7 +864,7 @@ const TRANSLATIONS = {
       },
       "clarifying-questions": {
         title:
-          "Ermöglichen Sie dem Vertreter, Nachfragen zu stellen, um Unklarheiten zu beseitigen.",
+          "Ermöglichen Sie dem Agenten, Nachfragen zu stellen, um Unklarheiten zu beseitigen.",
         "beta-badge": "TESTVERSION",
         description:
           "Wenn die Funktion aktiviert ist, können die Agenten eine kurze, klärende Frage stellen, falls Ihre Anfrage unklar ist.",
@@ -1488,6 +1488,7 @@ const TRANSLATIONS = {
     microphone: "Spreche deinen Prompt ein.",
     send: "Versende den Prompt an den Workspace.",
     tts_speak_message: "Nachricht vorlesen (TTS)",
+    pause_tts_speech_message: "Vorlesen der Nachricht pausieren",
     copy: "Kopieren",
     regenerate: "Neu generieren",
     regenerate_response: "Antwort neu generieren",
@@ -1718,8 +1719,7 @@ const TRANSLATIONS = {
           "Ihre System-Anweisung wurde im Community Hub veröffentlicht!",
         success_thank_you: "Vielen Dank für die Weitergabe an die Community!",
         view_on_hub: "Ansicht im Community Hub",
-        modal_title:
-          "Veröffentlichen Sie das System, um die Benutzer zu informieren, dass das System nicht mehr verfügbar ist.",
+        modal_title: "System-Prompt veröffentlichen",
         name_label: "Name",
         visibility_label: "Sichtbarkeit",
         public_description: "Öffentliche Anweisungen sind für alle sichtbar.",
@@ -1798,8 +1798,7 @@ const TRANSLATIONS = {
         private_description: "Private Slash-Befehle sind nur für Sie sichtbar.",
         publish_button: "Veröffentlichen Sie im Community Hub",
         submitting: "Veröffentlichung...",
-        prompt_label:
-          "Bitte geben Sie den Namen des Produkts an, das Sie verkaufen möchten.",
+        prompt_label: "Prompt",
         prompt_description:
           "Dies ist der Befehl, der verwendet wird, wenn der Slash-Befehl ausgelöst wird.",
         prompt_placeholder: "Bitte geben Sie Ihre Anfrage hier ein...",
```

**File**: `frontend/src/locales/en/common.js` (modified, +1/-0)
```diff
@@ -1897,6 +1897,7 @@ const TRANSLATIONS = {
     stt_transcription_failed: "Transcription failed: {{error}}",
     send: "Send prompt message to workspace",
     tts_speak_message: "TTS Speak message",
+    pause_tts_speech_message: "Pause TTS speech of message",
     copy: "Copy",
     regenerate: "Regenerate",
     regenerate_response: "Regenerate response",
```

---

### Incident Patch 3: `5334d516` (2026-12-30)
**Commit Message**: fix: validate userIds in admin update-users/manage-users API (#7945)

* fix: validate userIds in admin update-users/manage-users API

POST /v1/admin/workspaces/:workspaceId/update-users called
Workspace.updateUsers(id, undefined) when userIds was missing from the
body; the default parameter turned it into [] so every member was
removed and the request answered 200. manage-users crashed with a
TypeError (500) when userIds was missing or not an array.

Return 400 from both endpoints when userIds is not an array and leave
the members as they are.

Signed-off-by: kunsheng tang <[REDACTED_EMAIL]>

* remove admin endpoint test

* return the 400 response directly

---------

Signed-off-by: kunsheng tang <[REDACTED_EMAIL]>
Co-authored-by: Timothy Carambat <[REDACTED_EMAIL]>

**File**: `server/endpoints/api/admin/index.js` (modified, +14/-0)
```diff
@@ -555,6 +555,13 @@ function apiAdminEndpoints(app) {
         }
 
         const { userIds } = reqBody(request);
+        if (!Array.isArray(userIds)) {
+          return response.status(400).json({
+            success: false,
+            error: "userIds must be an array of user ids.",
+          });
+        }
+
         const { success, error } = await Workspace.updateUsers(
           response.locals.workspace.id,
           userIds
@@ -625,6 +632,13 @@ function apiAdminEndpoints(app) {
         }
 
         const { userIds: _uids, reset = false } = reqBody(request);
+        if (!Array.isArray(_uids)) {
+          return response.status(400).json({
+            success: false,
+            error: "userIds must be an array of user ids.",
+          });
+        }
+
         const userIds = (
           await User.where({ id: { in: _uids.map(Number) } })
         ).map((user) => user.id);
```

#### Recent Merged Pull Requests:
- **PR #8076** (2026-12-30): fix: preserve unicode letters in slash command presets (@TR2335)
- **PR #8075** (2026-12-30): fix: require a paired user with mobile access for device requests in multi-user mode (@timothycarambat)
- **PR #8073** (2026-12-30): fix(i18n): roll up ten community translation fixes (@timothycarambat)
- **PR #8072** (2026-12-30): perf: update node-html-parser to 9.0.5 so pages with unclosed tags parse in linear time (@timothycarambat)
- **PR #8070** (2026-12-30): fix: drop WebSocket connections that send invalid frames instead of exiting the server (@timothycarambat)
- **PR #8069** (2026-12-30): fix: encode long runs of one character in short pieces so tokenizing stays fast (@timothycarambat)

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

## X. drop WebSocket connections that send invalid frames instead of exiting the serve

**RULE**:
When implementing operations in `server/index.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Mintplex-Labs/anything-llm. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `47ef4b66`: drop WebSocket connections that send invalid frames instead of exiting the server. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `server/index.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
const { bootHTTP, bootSSL, mountWebSockets } = require("./utils/boot");
  mountWebSockets(app); // load WebSockets in non-SSL mode.
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
const { bootHTTP, bootSSL } = require("./utils/boot");
  require("@mintplex-labs/express-ws").default(app); // load WebSockets in non-SSL mode.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `47ef4b66` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
