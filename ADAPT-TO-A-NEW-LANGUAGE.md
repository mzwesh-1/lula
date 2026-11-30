# Adapting Soga to a new language (for example Kiswahili)

This guide is written so that **Claude (or any developer) can follow it step by step** to make a version of Soga
for another human language. Soga is C++ with its words in South Africa's ten written languages. The engine
(translator, compiler messages, language server, VS Code extension, Arduino library, textbooks and their proofs)
does not depend on the language: a language is **data**. Adding Kiswahili means adding data, then running the
builds and the proofs.

Soga is MIT-licensed (see `LICENSE`). Please keep the licence and credit: *"Based on Soga by Mzwandile Zulu,
Creative Minds Technologies (https://github.com/mzwesh-1/lula, DOI 10.5281/zenodo.24535986)."*

## 0. Get it running first

```bash
npm ci
npm test            # all tests must pass before you change anything
```

Needs Node.js 18+ and g++ (or clang++). Arduino work also needs `arduino-cli` with the `arduino:avr` core.

Choose a language code. For Kiswahili use **`sw`**. Files are named `program.sw.soga`; the code in the file name
is how Soga knows the language (`src/translator.js`, `detectLanguage`).

## 1. The core vocabulary: `languages/sw.json` (most of the work)

Copy `languages/zu.json` to `languages/sw.json`. Set `"code": "sw"`, `"name": "Kiswahili"`,
`"status": "draft - needs review by Kiswahili speakers"`. Then translate **every left-hand word** (the key);
never change the right-hand C++ name. Sections:

| Section | What it holds | Example (isiZulu → C++) |
|---|---|---|
| `keywords` | all 96 C++ keywords | `"uma": "if"`, `"buyisa": "return"` |
| `directives` | preprocessor words | `"faka": "include"` |
| `headers` | standard headers | `"okokufaka_nokukhipha": "iostream"` |
| `library` | standard library + Arduino core names (188) | `"bhala": "std::cout"`, `"setha_iphini": "pinMode"` |

Rules (the tests enforce them):
- Every word is **one identifier**: letters, digits and `_` only (`andika_kidijitali`, not `andika kidijitali`).
- No word may mean two different things, and no word may equal an English C++ name.
- Prefer clear, descriptive words that a learner understands (`subiri` for `delay`), and loanwords where they are
  clearer. Brand and chip names (`DHT11`, `MFRC522`, `A0`) are not translated.
- Avoid accents in words that must work on Arduino Uno/Nano/Mega (their compiler, GCC 7, rejects them).

## 2. Library packs: `packs/src/*.txt` (ROS 2, OpenCV, Eigen, CUDA, PyTorch, Arduino libraries and kit)

Each line is one C++ name followed by **one word per language, in a fixed order**:

```
random: khetha_ngokungahleliwe khetha_ngokungacwangciswanga ... kies_lukraak
```

For a separate Kiswahili product, the simplest route is to **replace the ten columns with one** and set the order
to `sw` only:
1. In `scripts/build-packs.js` set `const ORDER = ['sw'];`.
2. In every `packs/src/*.txt`, give each line exactly one word (the Kiswahili word) after the colon, in both the
   `[headers]` and `[names]` sections.
3. Run `npm run packs` (it checks every line and rejects duplicates).

To *add* Kiswahili beside the ten South African languages instead, append `'sw'` to `ORDER` and add an 11th word
to every line.

## 3. Compiler and runtime messages: `messages/catalog.txt`

Each entry has an `en:` line and one line per language (`zu:`, `xh:` ...). Add a `sw:` line to **every** entry,
keeping the same placeholders (`{1}`, `{2}`, `{kw:if}`). `tests/packs_messages.test.js` checks that every
language has every message with the same placeholders. Entries starting `term.` translate grammar words such as
"identifier".

## 4. Language lists in the build scripts

Replace (or extend) the language lists with Kiswahili:

| File | Change |
|---|---|
| `scripts/build-arduino-library.js` | `LANGS`: add `['sw', 'Kiswahili']`; the header becomes `Kiswahili.h` |
| `scripts/build-textbook.js` | `LANGS`: add `['sw', 'Kiswahili', 'Kiswahili']` |
| `scripts/build-site.js` | the `LANGS_TEXT` sentence |
| `tests/test.js` | the language lists near lines 108 and 267 (examples per language) |
| `docs/textbook/i18n/` | optional: copy `zu.js` to `sw.js` and translate every explanation into Kiswahili |
| `src/sasl.js`, `sasl/` | South African Sign Language only; leave out or replace with a sign-language dictionary recorded by Deaf signers |

Search for remaining lists with: `grep -rn "'zu', 'xh'\|zu xh ss" scripts src tests`.

## 5. Build and prove

```bash
npm run packs                    # library packs
node scripts/build-arduino-library.js
node scripts/build-textbook.js   # Arduino textbook data
node scripts/build-textbook.js --book cpp
npm test                         # must pass
npm run prove-textbook           # Arduino: every lesson compiles; same machine code as C++; simavr outputs
npm run prove-cpp-textbook       # C++: every lesson runs and prints exactly what the C++ prints
```

The proofs are the point: a translation is only accepted when the Kiswahili program builds into the **same
program** as the C++ it stands for.

## 6. Publish under your own name

- **VS Code extension** (`vscode-soga/`): change `name`, `displayName`, `publisher` and `icon` in
  `vscode-soga/package.json` (a new Marketplace publisher is needed), then `npm run package-extension`.
- **Arduino library** (`arduino-library/Soga/library.properties`, generated by `scripts/build-arduino-library.js`):
  use a new library name, put it in its own public GitHub repository with `library.properties` at the root, create
  a release tag, and submit it to https://github.com/arduino/library-registry.
- **Citation**: update `CITATION.cff` and `.zenodo.json` with your own name and title.

## 7. Have native speakers review the words

The vocabulary decides whether learners understand their code. Review every word with Kiswahili teachers and
linguists before classroom use, and record decisions in the language file's `status`.
