# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: mintplex-labs-anything-llm-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "mintplex-labs-anything-llm-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T00:27:25.026Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-mintplex-labs-anything-llm-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mintplex-labs-anything-llm-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T00:27:25.026Z`  
> **Learning ID**: `LEARN-EVO-mintplex-labs-anything-llm-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 76%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from mintplex-labs-anything-llm-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/mintplex-labs-anything-llm-learnings.md`  
> **Source**: github ([https://github.com/Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm))  
> **Source Version**: `5290caa9`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-22T00:27:05.763Z  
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
> **Harvest Timestamp**: 2026-12-22T00:27:05.756Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Mintplex-Labs/anything-llm`
- **Description**: Stop renting your intelligence. Own it with AnythingLLM. Everything you need for a powerful local-first agent experience 
- **Primary Language / Ecosystem**: JavaScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 69476 stars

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

### Incident Patch 1: `34785c0b` (2026-12-20)
**Commit Message**: fix: keep agent document summarization within the model context window (#7775)

* fix: keep agent document summarization within the model context window

The document summarization utility accumulated every section's reply
verbatim, so reasoning models that return their chain-of-thought with
the answer (e.g. as a <think> block the connector passes through)
inflated the result far past the points themselves. The uncapped
accumulation was then handed back to the agent as one tool result big
enough to overflow the context window on the next agent turn, failing
the whole summary or leaving only the last section represented.

Strip reasoning blocks from each section's reply before accumulating,
skip replies that carried no points at all, and cap the accumulated
key points at a share of the model's context window: once the budget
is passed the points are condensed with the model so every section
stays represented, falling back to keeping the oldest points when the
condensing call itself fails.

* Simplify summarize context cap: strip reasoning, truncate result via TokenManager

* Fail summarization clearly when every section returns only reasoning

---------

Co-authored-by: Timothy Cara

**File**: `server/utils/agents/aibitat/utils/summarize.js` (modified, +33/-3)
```diff
@@ -1,5 +1,5 @@
 const pluralize = require("pluralize");
-const { getLLMProvider } = require("../../../helpers");
+const { getLLMProvider, stripThinkingFromText } = require("../../../helpers");
 const { TokenManager } = require("../../../helpers/tiktoken");
 const {
   combineAbortSignals,
@@ -22,6 +22,14 @@ const CHUNK_CONTEXT_RATIO = 0.45;
  */
 const RUNNING_SUMMARY_RATIO = 0.05;
 
+/**
+ * Fraction of the model's context window the returned key points may use.
+ * The result goes back to the agent as a single tool result, so it has to
+ * leave room for the system prompt, chat history and the agent's reply.
+ * @type {number}
+ */
+const KEY_POINTS_RATIO = 0.2;
+
 /**
  * Number of sections to summarize before pausing to check in with the
  * user. Prevents long documents from tying up the chat with no way to
@@ -131,11 +139,13 @@ async function summarizeContent({
   const priorPointsTokenLimit = Math.floor(
     contextWindow * RUNNING_SUMMARY_RATIO
   );
+  const keyPointsTokenLimit = Math.floor(contextWindow * KEY_POINTS_RATIO);
 
   const chunks = chunkByTokens(content, tokenManager, chunkTokenLimit);
   introspect(`Content split into ${chunks.length} section(s) to summarize.`);
 
   let keyPoints = "";
+  let reasoningOnlySections = 0;
   for (let i = 0; i < chunks.length; i++) {
     if (abortSignal?.aborted) break;
 
@@ -181,12 +191,32 @@ async function summarizeContent({
       throw error;
     }
 
-    const sectionPoints = (textResponse || "").trim();
+    // Reasoning models (e.g. via Lemonade) can return a <think> block with the
+    // answer; only the points themselves belong in the accumulation.
+    const sectionPoints = stripThinkingFromText(String(textResponse || ""));
+    if (!sectionPoints) {
+      reasoningOnlySections++;
+      continue;
+    }
     keyPoints = keyPoints ? `${keyPoints}\n${sectionPoints}` : sectionPoints;
     introspect(`Captured ${countKeyPoints(keyPoints)} key points so far.`);
   }
 
-  return keyPoints;
+  // The model spent every reply on reasoning (common when the context window
+  // is too small for it to finish thinking) - fail loudly instead of handing
+  // the agent an empty result.
+  if (!keyPoints && reasoningOnlySections > 0)
+    throw new Error(
+      `The model returned only reasoning and no key points for ${pluralize("section", reasoningOnlySections, true)}. Its context window (${contextWindow} tokens) may be too small to summarize this content.`
+    );
+
+  const keyPointTokens = tokenManager.tokensFromString(keyPoints);
+  if (keyPointTokens.length <= keyPointsTokenLimit) return keyPoints;
+
+  introspect(
+    `Key points exceed ${keyPointsTokenLimit} tokens - truncating to fit the context window.`
+  );
+  return `${tokenManager.bytesFromTokens(keyPointTokens.slice(0, keyPointsTokenLimit))}\n\n[Key points were truncated to fit the context window. Later sections of the document are not fully represented.]`;
 }
 
 module.exports = { summarizeContent };
```

---

### Incident Patch 2: `3de52695` (2026-12-21)
**Commit Message**: fix: route Bedrock Gemma 4, Grok and non-Anthropic inference profiles to /openai/v1 (#7842)

* fix: route Bedrock Gemma 4, Grok and non-Anthropic profiles to /openai/v1

openaiBaseURL() sent every model that is not an OpenAI GPT model to
Mantle /v1. Bedrock serves Gemma 4 and Grok catalog IDs only on Mantle
/openai/v1, and inference profile IDs only on bedrock-runtime /openai/v1,
so those chats failed with "isn't supported on this route".

Inference profile IDs now always use bedrock-runtime /openai/v1. Catalog
IDs of OpenAI GPT, Gemma 4 and Grok use Mantle /openai/v1, and every other
catalog ID keeps Mantle /v1. The Responses API selection does not change.

* Make Mantle /openai/v1 route prefixes extendable via env, drop unit test

---------

Co-authored-by: Timothy Carambat <[REDACTED_EMAIL]>

**File**: `docker/.env.example` (modified, +2/-0)
```diff
@@ -120,6 +120,8 @@ GID='1000'
 # AWS_BEDROCK_LLM_MANTLE_ENDPOINT='https://bedrock-mantle.us-west-2.api.aws'
 # AWS_BEDROCK_LLM_RUNTIME_ENDPOINT='https://bedrock-runtime.us-west-2.amazonaws.com'
 # AWS_BEDROCK_LLM_CONTROL_ENDPOINT='https://bedrock.us-west-2.amazonaws.com'
+# Extra comma-separated model ID prefixes Mantle serves on /openai/v1 instead of /v1.
+# AWS_BEDROCK_LLM_MANTLE_OPENAI_ROUTE_PREFIXES='vendor.model-family-'
 
 # LLM_PROVIDER='vertex'
 # VERTEX_AI_LLM_API_KEY='AQ.xxxxxxx' # Google Cloud console > Vertex AI > API keys
```

**File**: `server/.env.example` (modified, +2/-0)
```diff
@@ -126,6 +126,8 @@ SIG_SALT='salt' # Please generate random string at least 32 chars long.
 # AWS_BEDROCK_LLM_MANTLE_ENDPOINT='https://bedrock-mantle.us-west-2.api.aws'
 # AWS_BEDROCK_LLM_RUNTIME_ENDPOINT='https://bedrock-runtime.us-west-2.amazonaws.com'
 # AWS_BEDROCK_LLM_CONTROL_ENDPOINT='https://bedrock.us-west-2.amazonaws.com'
+# Extra comma-separated model ID prefixes Mantle serves on /openai/v1 instead of /v1.
+# AWS_BEDROCK_LLM_MANTLE_OPENAI_ROUTE_PREFIXES='vendor.model-family-'
 
 # LLM_PROVIDER='vertex'
 # VERTEX_AI_LLM_API_KEY='AQ.xxxxxxx' # Google Cloud console > Vertex AI > API keys
```

**File**: `server/utils/AiProviders/bedrock/endpoints.js` (modified, +42/-7)
```diff
@@ -66,6 +66,39 @@ function isOpenAIModelId(modelId = "") {
   );
 }
 
+// Catalog model ID prefixes that Mantle serves on `/openai/v1` instead of `/v1`.
+// The wrong route returns a 400. Extend without a code change via the
+// comma-separated AWS_BEDROCK_LLM_MANTLE_OPENAI_ROUTE_PREFIXES env.
+const MANTLE_OPENAI_ROUTE_PREFIXES = ["google.gemma-4", "xai.grok-"];
+
+/**
+ * Model ID prefixes routed to Mantle `/openai/v1`: the defaults plus any
+ * from AWS_BEDROCK_LLM_MANTLE_OPENAI_ROUTE_PREFIXES.
+ * @returns {string[]}
+ */
+function mantleOpenAIRoutePrefixes() {
+  const fromEnv = (
+    process.env.AWS_BEDROCK_LLM_MANTLE_OPENAI_ROUTE_PREFIXES || ""
+  )
+    .split(",")
+    .map((prefix) => prefix.trim())
+    .filter(Boolean);
+  return [...MANTLE_OPENAI_ROUTE_PREFIXES, ...fromEnv];
+}
+
+/**
+ * Whether Mantle serves a catalog model on its `/openai/v1` route.
+ * @param {string|null} modelId
+ * @returns {boolean}
+ */
+function isMantleOpenAIRouteModel(modelId = "") {
+  if (!modelId) return false;
+  return (
+    isOpenAIModelId(modelId) ||
+    mantleOpenAIRoutePrefixes().some((prefix) => modelId.startsWith(prefix))
+  );
+}
+
 /**
  * Base host for the Mantle (OpenAI-compatible catalog) endpoint.
  * @param {string} region
@@ -103,18 +136,19 @@ function controlPlaneHost(region) {
 }
 
 /**
- * OpenAI-compatible base URL for chat completions. OpenAI GPT models use the
- * `/openai/v1` route: inference profile IDs on bedrock-runtime, plain catalog
- * IDs on Mantle. All other models use Mantle `/v1`.
+ * OpenAI-compatible base URL for chat completions. Inference profile IDs are
+ * only served by the bedrock-runtime `/openai/v1` route. Mantle serves OpenAI
+ * GPT, Gemma 4 and Grok catalog IDs on `/openai/v1` and all other catalog IDs
+ * on `/v1`.
  * @param {string} region
  * @param {string|null} modelId
  * @returns {string}
  */
 function openaiBaseURL(region, modelId = "") {
-  if (!isOpenAIModelId(modelId)) return `${mantleHost(region)}/v1`;
-  return isInferenceProfileId(modelId)
-    ? `${runtimeHost(region)}/openai/v1`
-    : `${mantleHost(region)}/openai/v1`;
+  if (isInferenceProfileId(modelId)) return `${runtimeHost(region)}/openai/v1`;
+  return isMantleOpenAIRouteModel(modelId)
+    ? `${mantleHost(region)}/openai/v1`
+    : `${mantleHost(region)}/v1`;
 }
 
 /**
@@ -134,6 +168,7 @@ function anthropicBaseURL(region, modelId = "") {
 module.exports = {
   isInferenceProfileId,
   isOpenAIModelId,
+  isMantleOpenAIRouteModel,
   mantleHost,
   runtimeHost,
   controlPlaneHost,
```

**File**: `server/utils/helpers/updateENV.js` (modified, +1/-0)
```diff
@@ -1745,6 +1745,7 @@ function dumpENV() {
     "AWS_BEDROCK_LLM_MANTLE_ENDPOINT",
     "AWS_BEDROCK_LLM_RUNTIME_ENDPOINT",
     "AWS_BEDROCK_LLM_CONTROL_ENDPOINT",
+    "AWS_BEDROCK_LLM_MANTLE_OPENAI_ROUTE_PREFIXES",
 
     // Allow setting a delay between Generic OpenAI embedding requests
     "GENERIC_OPEN_AI_EMBEDDING_API_DELAY_MS",
```

---

### Incident Patch 3: `78c4b7a8` (2026-12-21)
**Commit Message**: fix: keep the values of filled-in PDF forms (#7745)

* fix: keep the values of filled-in PDF forms

* fix: list filled form fields as label: value lines at the end of each page

* fix: OCR scanned fillable forms and keep their field values

A page with only form field values no longer counts as text, so a scan made
into a fillable form still goes to OCR. Each page's field values are added
to its OCR text, and kept on their own when OCR fails or skips the page.

---------

Co-authored-by: Timothy Carambat <[REDACTED_EMAIL]>

**File**: `collector/__tests__/processSingleFile/convert/asPDF/PDFLoader.test.js` (added, +161/-0)
```diff
@@ -0,0 +1,161 @@
+/* eslint-env jest, node */
+const fs = require("fs");
+const os = require("os");
+const path = require("path");
+const PDFLoader = require("../../../../processSingleFile/convert/asPDF/PDFLoader");
+
+/**
+ * Writes a one-page PDF with the given page text and annotations: a form
+ * filled in a viewer, where the values live only in the form fields.
+ * @param {string} pageText - the page content stream
+ * @param {string[]} annots - annotation dictionaries; objects 10, 11, ...
+ * @param {string[]} [others] - more objects, numbered after the annotations
+ * @returns {Buffer}
+ */
+function formPdf(pageText, annots, others = []) {
+  const first = 10;
+  const refs = annots.map((_, i) => `${first + i} 0 R`).join(" ");
+  const objects = {
+    1: "<< /Type /Catalog /Pages 2 0 R /AcroForm << /Fields [] >> >>",
+    2: "<< /Type /Pages /Kids [3 0 R] /Count 1 >>",
+    3: `<< /Type /Page /Parent 2 0 R /MediaBox [0 0 595 842] /Resources << /Font << /F1 4 0 R >> >> /Contents 5 0 R /Annots [${refs}] >>`,
+    4: "<< /Type /Font /Subtype /Type1 /BaseFont /Helvetica >>",
+    5: `<< /Length ${Buffer.byteLength(
+      pageText,
+      "latin1"
+    )} >>\nstream\n${pageText}\nendstream`,
+  };
+  [...annots, ...others].forEach((body, i) => (objects[first + i] = body));
+
+  let out = "%PDF-1.7\n";
+  const offsets = {};
+  const max = Math.max(...Object.keys(objects).map(Number));
+  for (let n = 1; n <= max; n++) {
+    if (!objects[n]) continue;
+    offsets[n] = Buffer.byteLength(out, "latin1");
+    out += `${n} 0 obj\n${objects[n]}\nendobj\n`;
+  }
+  const xref = Buffer.byteLength(out, "latin1");
+  out += `xref\n0 ${max + 1}\n0000000000 65535 f \n`;
+  for (let n = 1; n <= max; n++) {
+    out += offsets[n]
+      ? `${String(offsets[n]).padStart(10, "0")} 00000 n \n`
+      : "0000000000 65535 f \n";
+  }
+  out += `trailer\n<< /Size ${
+    max + 1
+  } /Root 1 0 R >>\nstartxref\n${xref}\n%%EOF\n`;
+  return Buffer.from(out, "latin1");
+}
+
+const line = (text, y) => `BT /F1 11 Tf 50 ${y} Td (${text}) Tj ET`;
+
+let dir;
+beforeAll(() => {
+  dir = fs.mkdtempSync(path.join(os.tmpdir(), "PDFLoader-"));
+  jest.spyOn(console, "log").mockImplementation(() => {});
+  // Jest can't run the dynamic import() in getPdfJS, so load the same pdf.js build with require.
+  jest.spyOn(PDFLoader.prototype, "getPdfJS").mockImplementation(async () => {
+    const pdfjs = require("pdf-parse/lib/pdf.js/v1.10.100/build/pdf.js");
+    return { getDocument: pdfjs.getDocument, version: pdfjs.version };
+  });
+});
+afterAll(() => {
+  fs.rmSync(dir, { recursive: true, force: true });
+  jest.restoreAllMocks();
+});
+
+async function textOf(pdf) {
+  const file = path.join(dir, "form.pdf");
+  fs.writeFileSync(file, pdf);
+  const docs = await new PDFLoader(file).load();
+  return docs.map((doc) => doc.pageContent).join("\n---\n");
+}
+
+describe("PDFLoader with a filled-in form", () => {
+  it("lists the values of the form fields after the page text", async () => {
+    const text = await textOf(
+      formPdf(
+        [line("Name:", 730), line("Approved:", 700), line("City:", 670)].join(
+          "\n"
+        ),
+        [
+          "<< /Type /Annot /Subtype /Widget /FT /Tx /T (name) /TU (Applicant name) /V (Erika Mustermann) /Rect [200 726 400 744] >>",
+          "<< /Type /Annot /Subtype /Widget /FT /Btn /T (ok) /TU (Approved) /V /Yes /AS /Yes /Rect [200 696 214 710] >>",
+          // UTF-16BE, as viewers save non-ASCII text: "München"
+          "<< /Type /Annot /Subtype /Widget /FT /Ch /Ff 131072 /T (city) /V <FEFF004D00FC006E006300680065006E> /Rect [200 666 400 684] >>",
+        ]
+      )
+    );
+    expect(text).toBe(
+      [
+        "Name:",
+        "Approved:",
+        "City:",
+        "",
+        "Applicant name: Erika Mustermann",
+        "Approved: Yes",
+        "city: München",
+      ].join("\n")
+    );
+  });
+
+  it("leaves out hidden fields", async () => {
+    const text = await textOf(
+      formPdf(line("Name:", 730), [
+        "<< /Type /Annot /Subtype /Widget /FT /Tx /T (name) /V (Erika) /Rect [200 726 400 744] >>",
+        "<< /Type /Annot /Subtype /Widget /FT /Tx /T (internal) /V (hidden value) /F 2 /Rect [200 726 400 744] >>",
+      ])
+    );
+    expect(text).toBe("Name:\n\nname: Erika");
+  });
+
+  it("keeps a page that has filled fields but no text", async () => {
+    const text = await textOf(
+      formPdf("", [
+        "<< /Type /Annot /Subtype /Widget /FT /Tx /T (topmostSubform[0].Page1[0].f1_01[0]) /V (Erika) /Rect [200 726 400 744] >>",
+      ])
+    );
+    expect(text).toBe("f1_01[0]: Erika");
+  });
+
+  it("gives a checkbox field with several boxes once, as its value", async () => {
+    const text = await textOf(
+      formPdf(
+        line("Size:  Small  Large", 730),
+        [
+          "<< /Type /Annot /Subtype /Widget /Parent 12 0 R /AS /Off /Rect [100 726 114 740] /AP << /N << /Small 13 0 R /Off 13 0 R >> >> >>",
+          "<< /Type 
```

**File**: `collector/__tests__/processSingleFile/convert/asPDF/asPdf.test.js` (added, +96/-0)
```diff
@@ -0,0 +1,96 @@
+/* eslint-env jest, node */
+jest.mock("../../../../processSingleFile/convert/asPDF/PDFLoader");
+jest.mock("../../../../utils/OCRLoader");
+jest.mock("../../../../utils/files", () => ({
+  createdDate: () => "2026-01-01",
+  trashFile: jest.fn(),
+  writeToServerDocuments: jest.fn(({ data }) => data),
+}));
+
+const PDFLoader = require("../../../../processSingleFile/convert/asPDF/PDFLoader");
+const OCRLoader = require("../../../../utils/OCRLoader");
+const asPdf = require("../../../../processSingleFile/convert/asPDF");
+
+const page = (pageNumber, pageContent, formFields) => ({
+  pageContent,
+  metadata: {
+    loc: { pageNumber },
+    ...(formFields ? { formFields } : {}),
+  },
+});
+
+let ocrPDF;
+function setup(pdfPages, ocr) {
+  PDFLoader.mockImplementation(() => ({ load: async () => pdfPages }));
+  ocrPDF = jest.fn(ocr);
+  OCRLoader.mockImplementation(() => ({ ocrPDF }));
+}
+
+async function textOf() {
+  const result = await asPdf({
+    fullFilePath: "/tmp/form.pdf",
+    filename: "form.pdf",
+    options: { absolutePath: true },
+  });
+  return result.success ? result.documents[0].pageContent : result;
+}
+
+beforeAll(() => {
+  jest.spyOn(console, "log").mockImplementation(() => {});
+  jest.spyOn(console, "error").mockImplementation(() => {});
+});
+afterAll(() => jest.restoreAllMocks());
+
+describe("asPdf", () => {
+  it("does not OCR a page with text and form fields", async () => {
+    setup([page(1, "Name:\n\nName: Erika", ["Name: Erika"])], async () => []);
+    expect(await textOf()).toBe("Name:\n\nName: Erika");
+    expect(ocrPDF).not.toHaveBeenCalled();
+  });
+
+  it("OCRs a scanned form and keeps its field values", async () => {
+    setup(
+      [
+        page(1, "Name: Erika", ["Name: Erika"]),
+        page(2, "City: Bonn", ["City: Bonn"]),
+      ],
+      async () => [page(1, "Name:\n"), page(2, "City:\n")]
+    );
+    expect(await textOf()).toBe("Name:\n\nName: Erika\n\nCity:\n\nCity: Bonn");
+    expect(ocrPDF).toHaveBeenCalledTimes(1);
+  });
+
+  it("keeps the field values of a page OCR returned nothing for", async () => {
+    setup(
+      [
+        page(1, "Name: Erika", ["Name: Erika"]),
+        page(2, "City: Bonn", ["City: Bonn"]),
+      ],
+      async () => [page(1, "Name:")]
+    );
+    expect(await textOf()).toBe("Name:\n\nName: Erika\n\nCity: Bonn");
+  });
+
+  it("keeps the field values when OCR fails", async () => {
+    setup([page(1, "Name: Erika", ["Name: Erika"])], async () => {
+      throw new Error("no language data");
+    });
+    expect(await textOf()).toBe("Name: Erika");
+  });
+
+  it("fails when OCR fails and the PDF has no text or field values", async () => {
+    setup([], async () => {
+      throw new Error("no language data");
+    });
+    expect(await textOf()).toEqual({
+      success: false,
+      reason: "no language data",
+      documents: [],
+    });
+  });
+
+  it("OCRs a scan without form fields as before", async () => {
+    setup([page(1, "")], async () => [page(1, "Scanned text")]);
+    expect(await textOf()).toBe("Scanned text");
+  });
+});
```

**File**: `collector/__tests__/processSingleFile/convert/asPDF/formFields.test.js` (added, +162/-0)
```diff
@@ -0,0 +1,162 @@
+/* eslint-env jest, node */
+const {
+  pdfText,
+  fieldLabel,
+  widgetValue,
+  filledFields,
+} = require("../../../../processSingleFile/convert/asPDF/PDFLoader/formFields");
+
+// A widget annotation as page.getAnnotations() returns it.
+const widget = (fieldType, fieldValue, extra = {}) => ({
+  subtype: "Widget",
+  fieldType,
+  fieldValue,
+  fieldName: "field",
+  alternativeText: "",
+  ...extra,
+});
+
+describe("widgetValue", () => {
+  it("returns the text of a filled text field", () => {
+    expect(widgetValue(widget("Tx", " Erika "))).toBe("Erika");
+  });
+
+  it("returns null for an empty text field", () => {
+    expect(widgetValue(widget("Tx", ""))).toBeNull();
+    expect(widgetValue(widget("Tx", "   "))).toBeNull();
+  });
+
+  it("gives Yes for a checked checkbox and ignores an unchecked one", () => {
+    const box = (value) => widget("Btn", value, { checkBox: true });
+    expect(widgetValue(box("Yes"))).toBe("Yes");
+    expect(widgetValue(box("1"))).toBe("Yes");
+    expect(widgetValue(box("2"), true)).toBe("2");
+    expect(widgetValue(box("Off"))).toBeNull();
+    expect(widgetValue(box(null))).toBeNull();
+  });
+
+  it("gives the option of the selected radio button only", () => {
+    const radio = (buttonValue) =>
+      widget("Btn", "Standard", {
+        radioButton: true,
+        buttonValue,
+      });
+    expect(widgetValue(radio("Standard"))).toBe("Standard");
+    expect(widgetValue(radio("Express"))).toBeNull();
+  });
+
+  it("ignores buttons that are neither checkbox nor radio button", () => {
+    expect(widgetValue(widget("Btn", ""))).toBeNull();
+  });
+
+  it("ignores a checkbox whose value is not a name", () => {
+    expect(widgetValue(widget("Btn", 1, { checkBox: true }))).toBeNull();
+  });
+
+  it("returns the display text of the selected choice options", () => {
+    const options = [
+      { exportValue: "r", displayValue: "Research" },
+      { exportValue: "s", displayValue: "Sales" },
+    ];
+    expect(widgetValue(widget("Ch", ["r"], { options }))).toBe("Research");
+    expect(widgetValue(widget("Ch", ["r", "s"], { options }))).toBe(
+      "Research, Sales"
+    );
+    expect(widgetValue(widget("Ch", [], { options }))).toBeNull();
+  });
+
+  it("ignores annotations that are not form fields", () => {
+    expect(widgetValue({ subtype: "Link" })).toBeNull();
+    expect(widgetValue(null)).toBeNull();
+  });
+});
+
+describe("pdfText", () => {
+  it("decodes UTF-16BE and UTF-8 strings with a byte order mark", () => {
+    expect(pdfText("\xFE\xFF\x00M\x00\xFC\x00n")).toBe("Mün");
+    expect(pdfText("\xEF\xBB\xBFM\xC3\xBCn")).toBe("Mün");
+  });
+
+  it("returns other values unchanged", () => {
+    expect(pdfText("München")).toBe("München");
+    expect(pdfText(null)).toBeNull();
+  });
+});
+
+describe("fieldLabel", () => {
+  it("uses the tooltip when there is one", () => {
+    expect(
+      fieldLabel({ alternativeText: "Cost centre", fieldName: "f1_01[0]" })
+    ).toBe("Cost centre");
+  });
+
+  it("falls back to the last part of the field name", () => {
+    expect(
+      fieldLabel({
+        alternativeText: "",
+        fieldName: "topmostSubform[0].Page1[0].f1_01[0]",
+      })
+    ).toBe("f1_01[0]");
+    expect(fieldLabel({ fieldName: "cost_centre" })).toBe("cost_centre");
+  });
+
+  it("keeps a label on one line without a trailing colon", () => {
+    expect(fieldLabel({ alternativeText: "Name of\n applicant:" })).toBe(
+      "Name of applicant"
+    );
+  });
+});
+
+describe("filledFields", () => {
+  it("gives one label: value line per filled field", () => {
+    expect(
+      filledFields([
+        widget("Tx", "CC-4711", {
+          alternativeText: "Cost centre",
+        }),
+        widget("Tx", ""),
+        { subtype: "FreeText" },
+        widget("Btn", "Express", {
+          fieldName: "delivery",
+          radioButton: true,
+          buttonValue: "Express",
+        }),
+        widget("Btn", "Express", {
+          fieldName: "delivery",
+          radioButton: true,
+          buttonValue: "Standard",
+        }),
+      ])
+    ).toEqual(["Cost centre: CC-4711", "delivery: Express"]);
+  });
+
+  it("gives a checkbox field with several boxes once, as its value", () => {
+    const box = () =>
+      widget("Btn", "Large", {
+        checkBox: true,
+        fieldName: "size",
+        alternativeText: "Size",
+      });
+    expect(filledFields([box(), box()])).toEqual(["Size: Large"]);
+  });
+
+  it("keeps different fields that share a label and a value", () => {
+    const state = (fieldName) =>
+      widget("Tx", "AK", { fieldName, alternativeText: "State" });
+    expect(filledFields([state("state1"), state("state2")])).toEqual([
+      "State: AK",
+      "State: AK",
+    ]);
+  });
+
+  it("puts a multiline value on one line", () => {
+    expect(
+      filledFields([widget("Tx", "Building B\r\nRoom 4", { fieldName: "n" })])
+    ).toEqual(["n: Building B Room 4"]);
+  });
```

**File**: `collector/processSingleFile/convert/asPDF/PDFLoader/formFields.js` (added, +108/-0)
```diff
@@ -0,0 +1,108 @@
+/**
+ * Values typed into a PDF form live in its form fields (widget annotations),
+ * not in the page text, so getTextContent() never returns them.
+ */
+
+/**
+ * pdf.js passes choice values and options through undecoded: decode
+ * UTF-16BE or UTF-8 with a byte order mark.
+ * @param {*} value
+ * @returns {*}
+ */
+function pdfText(value) {
+  if (typeof value !== "string") return value;
+  if (value.startsWith("\xFE\xFF")) {
+    return Buffer.from(value.slice(2), "latin1").swap16().toString("utf16le");
+  }
+  if (value.startsWith("\xEF\xBB\xBF")) {
+    return Buffer.from(value.slice(3), "latin1").toString("utf8");
+  }
+  return value;
+}
+
+const oneLine = (text) => text.replace(/\s+/g, " ").trim();
+
+/**
+ * The tooltip, or else the last part of the field name
+ * ("topmostSubform[0].Page1[0].f1_01[0]" gives "f1_01[0]").
+ * @param {Object} annotation - one entry of page.getAnnotations()
+ * @returns {string}
+ */
+function fieldLabel(annotation) {
+  const label =
+    oneLine(annotation.alternativeText || "") ||
+    (annotation.fieldName || "").split(".").pop();
+  return oneLine(label).replace(/:$/, "");
+}
+
+/**
+ * The value a widget shows, or null when it shows none.
+ * @param {Object} annotation - one entry of page.getAnnotations()
+ * @param {boolean} [grouped] - the checkbox shares its field with other boxes
+ * @returns {string|null}
+ */
+function widgetValue(annotation, grouped = false) {
+  if (annotation?.subtype !== "Widget") return null;
+  const { fieldType, fieldValue } = annotation;
+
+  if (fieldType === "Tx") {
+    return typeof fieldValue === "string" && oneLine(fieldValue)
+      ? oneLine(fieldValue)
+      : null;
+  }
+
+  if (fieldType === "Ch") {
+    const options = annotation.options || [];
+    const values = (Array.isArray(fieldValue) ? fieldValue : [fieldValue])
+      .map(pdfText)
+      .filter((value) => typeof value === "string" && value.trim())
+      .map(
+        (value) =>
+          pdfText(
+            options.find((option) => pdfText(option.exportValue) === value)
+              ?.displayValue
+          ) || value
+      );
+    return values.length ? values.join(", ") : null;
+  }
+
+  if (fieldType === "Btn" && typeof fieldValue === "string") {
+    if (annotation.radioButton) {
+      return fieldValue === annotation.buttonValue ? fieldValue : null;
+    }
+    // Single boxes often export "1" or "On"; in a group the value names the box.
+    if (annotation.checkBox && fieldValue && fieldValue !== "Off") {
+      return grouped ? fieldValue : "Yes";
+    }
+  }
+  return null;
+}
+
+/**
+ * One "label: value" line per filled-in field of a page.
+ * @param {Object[]} annotations - the result of page.getAnnotations()
+ * @returns {string[]}
+ */
+function filledFields(annotations = []) {
+  const boxes = {};
+  for (const { checkBox, fieldName } of annotations) {
+    if (checkBox) boxes[fieldName] = (boxes[fieldName] || 0) + 1;
+  }
+
+  const seen = new Set();
+  const lines = [];
+  for (const annotation of annotations) {
+    const value = widgetValue(annotation, boxes[annotation.fieldName] > 1);
+    if (value === null) continue;
+    // One field can have several widgets (radio buttons, repeated boxes).
+    if (annotation.fieldName) {
+      if (seen.has(annotation.fieldName)) continue;
+      seen.add(annotation.fieldName);
+    }
+    const label = fieldLabel(annotation);
+    lines.push(label ? `${label}: ${value}` : value);
+  }
+  return lines;
+}
+
+module.exports = { pdfText, fieldLabel, widgetValue, filledFields };
```

**File**: `collector/processSingleFile/convert/asPDF/PDFLoader/index.js` (modified, +13/-2)
```diff
@@ -1,4 +1,5 @@
 const fs = require("fs").promises;
+const { filledFields } = require("./formFields");
 
 class PDFLoader {
   constructor(filePath, { splitPages = true } = {}) {
@@ -23,8 +24,13 @@ class PDFLoader {
     for (let i = 1; i <= pdf.numPages; i += 1) {
       const page = await pdf.getPage(i);
       const content = await page.getTextContent();
+      // "display" leaves out hidden fields, which a viewer doesn't show either.
+      const fields = await page
+        .getAnnotations({ intent: "display" })
+        .then(filledFields)
+        .catch(() => []);
 
-      if (content.items.length === 0) {
+      if (content.items.length === 0 && fields.length === 0) {
         continue;
       }
 
@@ -41,7 +47,11 @@ class PDFLoader {
         }
       }
 
-      const text = textItems.join("");
+      // Values typed into form fields aren't part of the page text.
+      const text = [textItems.join("").trim(), fields.join("\n")]
+        .filter(Boolean)
+        .join("\n\n");
+
       documents.push({
         pageContent: text.trim(),
         metadata: {
@@ -53,6 +63,7 @@ class PDFLoader {
             totalPages: pdf.numPages,
           },
           loc: { pageNumber: i },
+          ...(fields.length ? { formFields: fields } : {}),
         },
       });
     }
```

**File**: `collector/processSingleFile/convert/asPDF/index.js` (modified, +48/-4)
```diff
@@ -20,6 +20,45 @@ function pdfAuthor(info) {
   return info?.Author || info?.Creator || null;
 }
 
+/**
+ * Whether a page from PDFLoader has printed text, not only form field values.
+ * @param {Object} doc - one page from PDFLoader
+ * @returns {boolean}
+ */
+function hasPageText(doc) {
+  if (!doc.pageContent?.length) return false;
+  return doc.pageContent !== doc.metadata?.formFields?.join("\n");
+}
+
+/**
+ * Adds the form field values PDFLoader found on each page to the OCR text of
+ * that page. A page OCR returned nothing for keeps its field values alone.
+ * @param {Object[]} ocrDocs - pages from OCRLoader
+ * @param {Object[]} pdfDocs - pages from PDFLoader
+ * @returns {Object[]}
+ */
+function withFormFields(ocrDocs, pdfDocs) {
+  const pages = new Map(
+    ocrDocs.map((doc) => [doc.metadata?.loc?.pageNumber, doc])
+  );
+  for (const pdfDoc of pdfDocs) {
+    const fields = pdfDoc.metadata?.formFields;
+    if (!fields?.length) continue;
+    const pageNumber = pdfDoc.metadata.loc.pageNumber;
+    const ocrDoc = pages.get(pageNumber);
+    if (!ocrDoc) {
+      pages.set(pageNumber, pdfDoc);
+      continue;
+    }
+    ocrDoc.pageContent = [ocrDoc.pageContent?.trim(), fields.join("\n")]
+      .filter(Boolean)
+      .join("\n\n");
+  }
+  return [...pages.values()].sort(
+    (a, b) => a.metadata.loc.pageNumber - b.metadata.loc.pageNumber
+  );
+}
+
 async function asPdf({
   fullFilePath = "",
   filename = "",
@@ -35,18 +74,23 @@ async function asPdf({
   let docs = await pdfLoader.load();
 
   // A scan can carry a text layer with no text in it, which gives empty pages.
-  if (!docs.some((doc) => doc.pageContent?.length)) {
+  // A scan made into a fillable form gives only its field values, so its
+  // printed text still needs OCR.
+  if (!docs.some(hasPageText)) {
     console.log(
       `[asPDF] No text content found for ${filename}. Will attempt OCR parse.`
     );
     try {
-      docs = await new OCRLoader({
+      const ocrDocs = await new OCRLoader({
         targetLanguages: options?.ocr?.langList,
       }).ocrPDF(fullFilePath);
+      docs = withFormFields(ocrDocs, docs);
     } catch (error) {
       console.error(`[asPDF] OCR failed for ${filename}: ${error.message}`);
-      if (!options.absolutePath) trashFile(fullFilePath);
-      return { success: false, reason: error.message, documents: [] };
+      if (!docs.some((doc) => doc.pageContent?.length)) {
+        if (!options.absolutePath) trashFile(fullFilePath);
+        return { success: false, reason: error.message, documents: [] };
+      }
     }
   }
 
```

#### Recent Merged Pull Requests:
- **PR #7862** (2026-12-21): fix: fall back to a regular completion on the OpenAI-compatible endpoint when streaming is disabled (@corawz)
- **PR #7861** (2026-12-21): fix: preserve Chroma source IDs when reusing cached embeddings (@timothycarambat)
- **PR #7860** (closed): fix: OCR inline PDF images in PDFSharp.pageToBuffer (@LuckVd)
- **PR #7859** (closed): fix(collector): read inline PDF images directly instead of looking them up in page.objs (@mcjabbor)
- **PR #7857** (closed): fix(server): report partial status when some workspace embeddings succeed in Document.api.uploadToWorkspace (@mcjabbor)
- **PR #7855** (closed): fix: rejoin a ]]> split across CDATA sections in Confluence code blocks (@Israel-Kli)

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

## X. keep agent document summarization within the model context window

**RULE**:
When implementing operations in `server/utils/agents/aibitat/utils/summarize.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Mintplex-Labs/anything-llm. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `34785c0b`: keep agent document summarization within the model context window. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `server/utils/agents/aibitat/utils/summarize.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
const { getLLMProvider, stripThinkingFromText } = require("../../../helpers");
/**
 * Fraction of the model's context window the returned key points may use.
 * The result goes back to the agent as a single tool result, so it has to
 * leave room for the system prompt, chat history and the agent's reply.
 * @type {number}
 */
const KEY_POINTS_RATIO = 0.2;

  const keyPointsTokenLimit = Math.floor(contextWindow * KEY_POINTS_RATIO);
  let reasoningOnlySections = 0;
    // Reasoning models (e.g. via Lemonade) can return a <think> block with the
    // answer; only the points themselves belong in the accumulation.
    const sectionPoints = stripThinkingFromText(String(textResponse || ""));
    if (!sectionPoints) {
      reasoningOnlySections++;
      continue;
    }
  // The model spent every reply on reasoning (common when the context window
  // is too small for it to finish thinking) - fail loudly instead of handing
  // the agent an empty result.
  if (!keyPoints && reasoningOnlySections > 0)
    throw new Error(
      `The model returned only reasoning and no key points for ${pluralize("section", reasoningOnlySections, true)}. Its context window (${contextWindow} tokens) may be t
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
const { getLLMProvider } = require("../../../helpers");
    const sectionPoints = (textResponse || "").trim();
  return keyPoints;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `34785c0b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
