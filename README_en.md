[日本語版](README.md)

# ZinnexIME

An open-source Japanese IME for Android. It integrates [Mozc](https://github.com/google/mozc) natively as its conversion engine and supports flick and QWERTY input, customizable layouts, and themes.

The IME works entirely offline. Kana-to-kanji conversion is performed locally using `libmozc.so` and the bundled dictionary `mozc.data`.

## Build

### Requirements

- JDK 17 or later
- Python 3.12 or later (required by Mozc's build scripts)
- [Bazelisk](https://github.com/bazelbuild/bazelisk) or Bazel
- Android SDK (platform 35 / build-tools 35.0.0)

### Instructions

```bash
git clone --depth 1 https://github.com/google/mozc.git third_party/mozc

./scripts/build_mozc.sh

python3 scripts/gen_flick_layout.py
python3 scripts/gen_qwerty_layout.py

./scripts/fetch_dictionaries.sh

echo "sdk.dir=$ANDROID_HOME" > local.properties
./gradlew :app:assembleDebug
```

`scripts/build_mozc.sh` invokes Bazel twice. This is necessary because `mozc.data` is an architecture-independent data blob generated using host tools, while those host tools are marked as incompatible under `--config oss_android`. Requesting both outputs in a single Bazel invocation would therefore fail during the analysis phase.

## Project Structure

```text
app/                 Main IME — InputMethodService, keyboard views, settings
mozc/                Native Mozc wrapper — JNI shim, generated protobufs, libmozc.so, mozc.data
patches/             Modifications to third_party/mozc, applied during build
scripts/             Native builds, layout/icon generation, dictionary retrieval
third_party/mozc/    Upstream checkout (gitignored)
```

### Interface with Mozc

The upstream `android/jni/mozcjni.cc` exports only one symbol:

```text
Java_com_google_android_apps_inputmethod_libs_mozc_session_MozcJNI_initialize
```

This entry point registers all remaining methods through `RegisterNatives`. As a result, the Java-side class name is fixed to:

`com.google.android.apps.inputmethod.libs.mozc.session.MozcJNI`

Rather than modifying Mozc itself, this project provides a shim class with that exact name:

`mozc/src/main/java/.../MozcJNI.java`

Application code does not access the shim directly. Instead, it goes through `dev.oss.ime.mozc.MozcEngine`, which handles lifecycle management and thread safety.

All modifications to Mozc itself are kept in `patches/` and applied by `scripts/build_mozc.sh`.

Before applying patches, the script runs `git apply --check`. This makes repeated execution against an already-patched tree a no-op rather than an error.

Apart from these patches, the checkout remains untouched, making it possible to update from upstream.

| Patch | Description |
|---|---|
| `0001-rule-based-typing-correction` | Adds a rule-based typing correction model, which is stubbed out in the OSS version |
| `0002-android-keystore-profile-encryption` | Encrypts Mozc's own profile using an Android Keystore key |
| `0003-trim-jni-output` | Removes parts of responses that are not passed to the application |
| `0004-left-context-particle-ranking` | Uses confirmed left-side context to influence candidate ranking |

### Flick Input and the Mozc Contract

The keyboard does not send kana characters directly.

Mozc's `FLICK_TO_HIRAGANA` table is a mapping from ASCII key inputs to kana (`1` → あ, `_` → い, `*` → dakuten/small-kana cycling). Both dakuten handling and small-kana conversion are implemented by this table.

Sending kana directly would bypass all of these mechanisms. Therefore, the layout JSON must send the appropriate key codes and let Mozc compose the kana.

Manually writing this mapping is error-prone and can result in certain flick directions silently doing nothing. To prevent this, `scripts/gen_flick_layout.py` generates the mapping directly from upstream `data/preedit/*.tsv` files and validates the resulting values.

The mapping table alone is not sufficient. The composition mode must also be switched accordingly.

The table determines which character each key produces, while `CompositionMode` determines whether conversion is performed. If the alphanumeric input mode remains in `HIRAGANA`, input such as `"abc"` may produce kanji conversion candidates.

| Input mode | Table | CompositionMode |
|---|---|---|
| Kana (Flick) | `FLICK_TO_HIRAGANA` (13) | `HIRAGANA` |
| Alphanumeric (Flick) | `TOGGLE_FLICK_TO_HALFWIDTHASCII` (17) | `HALF_ASCII` |
| Symbols / Numbers | `TOGGLE_FLICK_TO_NUMBER` (42) | `HIRAGANA` |
| Kana (QWERTY) | `QWERTY_MOBILE_TO_HIRAGANA` (20) | `HIRAGANA` |
| Alphanumeric (QWERTY) | `QWERTY_MOBILE_TO_HALFWIDTHASCII` (22) | `HALF_ASCII` |

When the same key is pressed repeatedly, the same character is entered continuously instead of cycling through alternatives.

All characters and symbols on the 12-key layout are accessible through flick gestures, so Mozc's default toggle behavior would only get in the way when typing sequences such as `ああ` or `11`.

To prevent this, `STOP_KEY_TOGGLING` is used when consecutive inputs use the same table key.

The dakuten key is excluded because its cycling behavior (は → ば → ぱ) relies on that very toggle mechanism.

### Input Methods

Kana and alphanumeric input methods can be configured independently.

The following combinations are supported:

- Flick for both kana and alphanumeric input
- QWERTY for both
- Flick for kana and QWERTY for alphanumeric input

Layout JSON files always refer to layouts within their own input family. Switching between keyboard styles is handled by `KeyboardStyle`, which selects the appropriate layout based on the user's settings.

The symbol layout is intentionally not replaced during this process. The symbol layout is accessed from within each keyboard family, so switching from QWERTY's `?123` key to a flick-style numeric keypad would be an unexpected layout change.

### Additional Dictionaries

The following dictionaries are bundled by default:

- [dic-nico-intersection-pixiv](https://github.com/ncaq/dic-nico-intersection-pixiv): Entries shared between the Japanese Nico Nico Encyclopedia and Pixiv Encyclopedia.
- [google-ime-user-dictionary-ja-en](https://github.com/KEINOS/google-ime-user-dictionary-ja-en): Katakana-to-English spelling mappings.

The latter allows typing `ぶらっく` to produce `black`.

However, this dictionary is derived from EDICT translations, meaning it contains entries of two fundamentally different types.

For example:

- `ぶらっく` → `black` is useful.
- `くろ` → `black` is not necessarily desirable.
- `そ` → `5th note in the tonic solfa representation of the diatonic scale` is clearly undesirable.

`scripts/filter_katakana_english.py` filters the dictionary to retain phonetic transliterations only.

The filtering is based on phonology. Japanese syllables cannot normally end in bare consonants, so writing English words in katakana necessarily introduces vowels.

Removing these inserted vowels allows the consonants to be compared:

- `burakku` → b r k k → `brk`
- `black` → b l k → `brk`

Translated meanings do not have this relationship.

Approximately 10,000 of the original 37,000 entries are discarded.

Both dictionaries are retrieved during the build by `scripts/fetch_dictionaries.sh` and included in the APK.

They are imported as user dictionaries rather than baked into `mozc.data`.

Adding them to Mozc's stem dictionary would require modifying its Bazel dictionary sources, meaning that every dictionary update would require rebuilding 18 MB of native data.

Instead, dictionary import runs once in the background during the first launch.

`IMPORT_USER_DICTIONARY` handles TSV parsing, replacement of dictionaries with the same name, immediate reloading, and persistence.

### User Dictionary

Words can be added, edited, and deleted individually through Settings → User Dictionary.

Part-of-speech categories can be selected from the 45 types accepted by Mozc's TSV format.

This version of Mozc does not provide a per-word dictionary API. `SEND_USER_DICTIONARY_COMMAND` is reserved, and the only available entry point is `IMPORT_USER_DICTIONARY`, which replaces an entire dictionary by name.

Therefore, the application maintains its own authoritative copy of the dictionary entries and resubmits the entire dictionary whenever an edit is made.

For personal dictionaries, the cost of rewriting the entire dictionary is negligible. It also means that adding, editing, and deleting words all use the same operation. Passing an empty dictionary removes the entire dictionary.

### Typing Correction

The OSS version of Mozc does not include typing correction.

The upstream implementation retains the prediction-side integration:

- It calls `SupplementalModelInterface::CorrectComposition`.
- It looks up the corrected reading in the dictionary.
- It marks the resulting candidates with `TYPING_CORRECTION`.

However, the model itself is kept internally by upstream. The OSS build always uses `SupplementalModelStub`, which returns `nullopt`.

This project adds `TypingCorrectionModel` in `patches/0001` and replaces the stub with it. The surrounding correction infrastructure remains unchanged.

Three types of hypotheses are generated:

| Type | Example |
|---|---|
| Flick direction error (different vowels on the same key) | `ありがとお` → `ありがとう` |
| Missing small `っ` | `がこ` → `がっこ` |
| Adjacent transposition | `にほんこ` → `にほんご` |

Distances are calculated using the actual key layout. This means flick direction errors are ranked according to the physical distance between the intended and actual touch positions.

The keyboard geometry is generated alongside the layout by `scripts/gen_flick_layout.py`, ensuring that both remain consistent.

Dakuten, handakuten, and small-kana errors are not handled by this correction model. Instead, they are handled by `kana_modifier_insensitive_conversion`, which is enabled in both Request and Config.

This mechanism simply broadens dictionary lookup and therefore introduces no additional model-generation cost.

The number of correction candidates is limited to six.

The caller performs all aggregation operations — unigram, realtime, bigram, and number — for each correction candidate. Desktop measurements show that this takes approximately 5 ms per candidate.

Increasing the limit to 12 made prediction approximately six times slower.

Candidates are allocated according to plausibility rather than generation order. Direction errors in the kana entered immediately before the correction receive the highest priority.

Using generation order alone can exhaust the candidate budget before later generators are evaluated, causing useful corrections such as `がう` → `がっこ` or `ありがとお` → `ありがとう` to be omitted.

Both `Config.use_typing_correction` and `use_kana_modifier_insensitive_conversion` are disabled by default, so the client explicitly enables them through `SET_CONFIG`.

### Candidate Ordering

Candidates are divided into four groups. Their internal ordering is preserved exactly as returned by the engine.

1. Exact matches from Mozc
2. Exact matches from bundled and user dictionaries
3. Non-exact Mozc candidates (predictions)
4. Non-exact dictionary candidates

Mozc's mobile prediction engine mixes exact conversions and predictions that assume the user will continue typing, ranking them together by cost.

Without additional ordering, input such as `でんわ` may produce `電話番号` above `電話`.

Candidate groups are identified using `all_candidate_words`.

The `key` field is only set when a candidate's reading differs from the current input, while the `USER_DICTIONARY` attribute indicates dictionary-derived candidates.

### Left Context

When confirmed text exists to the left of the cursor, it is passed to Mozc through `Context.preceding_text`.

Mozc converts this into a history segment and uses it to influence candidate ranking.

However, upstream only restores history for numbers and alphabetic characters. Japanese left-side context is discarded.

Since Japanese text is the most common case on mobile devices, this meant that most conversions effectively had no contextual information.

`patches/0004` extends history restoration to kanji and katakana. It also adds a rewriter that promotes particle-starting candidates when the left context behaves like a noun.

For example:

- `東京` followed by `にいきます` should favor `に行きます` over `に活きます`.
- `彼` followed by `になった` should favor `になった` over `担った`.

The implementation is intentionally conservative.

It only promotes candidates that are already present near the top of the list. It does not invent new answers, but only resolves close rankings.

Trailing hiragana is not treated as a noun, since it frequently represents particles or inflectional endings in confirmed text.

Password fields only pass their input type. Their actual contents are never passed as context.

## Customization

Layouts and themes are defined in JSON.

The loading order is user directory → bundled assets.

Placing a file with the same ID in the application's `files/layouts/` directory overrides the bundled version. Deleting that file restores the default layout.

```text
files/layouts/flick_kana.json    Layout (key positions, flick mappings, behavior)
files/themes/default_dark.json   Colors, key height, corner radius, haptics, key fills
```

### Appearance and Keyboard Settings (Per Device)

Themes represent portable visual configurations, while these settings represent device-specific preferences. Therefore, they are stored in SharedPreferences rather than in theme files.

- **Pure Black:** Sets the background to `#000000`. On OLED displays, black pixels are turned off. The dark color scheme is used even when the system is in light mode, since light labels are required on a black background.
- **Keyboard Background Image:** Selected images are copied into the application's private files directory. The IME runs in a separate process that does not have access to the SAF permission granted to the main application, and the original file may be deleted later. Opacity can be adjusted, with a default of 45%.
- **Keyboard Height:** Configured as a multiplier of the theme's height rather than an absolute value, allowing it to work consistently with any theme.
- **Flick Preview:** By default, only the character that will be entered when the finger is released is displayed. The traditional four-direction preview is also available. While it helps users learn the layout, it covers all four adjacent keys that they may want to see.

Keys are transparent by default.

When a background image is used, individual key fills add little information while reducing contrast and obscuring the image.

To restore the traditional filled-key appearance, set `flatKeys` to `false` in the theme.

### Candidate Bar When No Candidates Are Available

When there is nothing to convert, the candidate bar displays the clipboard and an Undo action.

These are two features that Gboard also places in this area and that are otherwise difficult to access without leaving the keyboard.

Clipboard history is stored in memory only.

This is intentional. Unlike other user data stored by this application, which is encrypted on disk using Android Keystore keys, clipboard contents have a different security profile.

The clipboard is a place where password managers and other applications may temporarily place sensitive information. Furthermore, clipboard contents are not necessarily text entered through this keyboard.

Clipboard contents marked as sensitive are never recorded.

## Privacy

All data derived from user input that the keyboard stores is encrypted using Android Keystore keys.

On devices with a Secure Element, the keys cannot be extracted.

| File | Writer |
|---|---|
| `files/user_dictionary.enc` | User dictionary editor |
| `files/mozc/user_dictionary.db` | Mozc |
| `files/mozc/.history.db` | Mozc conversion learning |

Mozc already encrypts its history. However, the Linux version's `PasswordManager`, which Android inherits, stores its encryption key in plaintext in the same directory as the data it is supposed to protect.

`patches/0002` replaces this with a key derived from Android Keystore and injected from the Java side. The same mechanism is also extended to the user dictionary, which was previously unencrypted.

The application sets `android:allowBackup="false"`, ensuring that none of this data is included in cloud backups.

## Unimplemented Features and Known Limitations

- The second page of `!?#` on Gboard's symbol layout has not been implemented. That position currently returns to the kana layout.

## License

- Main application and project code: GNU General Public License v3.0 (GPL-3.0)
- Code derived from `zinna-ime`: Apache License 2.0 terms and copyright notices are retained
- `third_party/mozc`: BSD 3-Clause License (Google Inc.)
- Bundled dictionary `mozc.data`: Derived from the Mozc OSS dictionary. See the upstream `data/dictionary_oss/README.txt` for the licenses of individual components.
- Bundled icons: [Bootstrap Icons](https://icons.getbootstrap.com), MIT License

Newly written and modified code is distributed under GPL-3.0, while the original license obligations applicable to upstream code and third-party components remain in effect.

For the full licensing terms, including bundled dictionary conditions, see [NOTICE](NOTICE) and the respective license documents for each component.
