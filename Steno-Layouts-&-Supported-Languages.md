A chorded system, or _system_ for short, is a set of rules for Plover that determines the keys, language rules, and default dictionaries in Plover. **System Plugins** allow Plover to support different machine types and languages other than English.

The [American Ward Stone Ireland Stenotype](https://en.wikipedia.org/wiki/Stenotype) is the default layout in Plover, and what we teach and recommend by default. However, there are many different chorded systems worldwide and some of them have been implemented in Plover.

Note that not all of these systems have been fully implemented; many of them are probably not going to be implemented in Plover, but they have been listed so that you may use them as a reference should you choose to create your own layout/system.

For systems proposed for implementation, check out the [issues list](https://github.com/openstenoproject/plover/issues?q=is%3Aopen+label%3Aplugin-candidate+label%3Asystems).

|     |                                                      |
| --- | ---------------------------------------------------- |
| 🔴  | Not supported in Plover                              |
| 🟠  | Work in progress, not actively updated or maintained |
| 🟡  | Work in progress                                     |
| 🟢  | Stable and available for Plover                      |

## Languages

- English:
  - [Stenotype](#stenotype-ireland)
  - [Palantype](#possum-palantype)
  - [Michela](#michela)
  - [Phenrsteno](#phenrsteno)
  - [Velotype](#velotype)
  - [Jackdaw](#jackdaw)
  - [Kinglet](#kinglet)
- Chinese, Mandarin (國語 / 普通话):
  - [Yawei](#yawei)
  - [EXun](#exun)
  - [Suoheng](#suoheng)
- Chinese, Cantonese (粵語):
  - [SanSan](#sansan)
  - [MaaJik](#maajik)
- Czech / Čeština:
  - [Stenotype](#czech-stenograph)
  - [Trillo](#trillo)
  - [Plover Czech](#plover-czech)
- Danish / Dansk: [Stenotype](#stenotype-ireland)
- Dutch / Nederlands:
  - [Stenotype](#stenotype-ireland)
  - [Velotype](#velotype)
- Finnish / Suomi:
  - [Stenotype](#stenotype-ireland)
  - [Especias](#especias)
- French / Français:
  - [Stenotype](#stenotype-ireland)
  - [Grandjean](#grandjean)
- German / Deutsch:
  - [Stenotype](#stenotype-ireland)
  - [Palantype](#possum-palantype)
  - [Syllatype](#german-syllatype)
- Greek / Ελληνικά: [Stenotype](#stenotype-ireland)
- Hebrew / עברית: [Stenotype](#stenotype-ireland)
- Hindi / हिन्दी: [Stenotype](#stenotype-ireland)
- Italian / Italiano:
  - [Stenotype](#stenotype-ireland)
  - [Michela](#michela)
- Japanese / 日本語:
  - [Stenotype](#stenotype-ireland)
  - [Sokutaipu](#sokutaipu)
  - [StenoWord](#stenoword)
  - [Hachidori](#hachidori)
  - [Frag](#frags-japanese-system)
- Korean / 한국어:
  - [CAS](#korean-cas)
  - [Sorizava](#sorizava)
- Polish / Polski: [Trillo](#trillo)
- Portuguese / Português: [Stenotype](#stenotype-ireland)
- Russian / Русский:
  - [Stenotype](#stenotype-ireland)
  - [Trillo](#trillo)
- Slovak / Slovenčina: [Trillo](#trillo)
- Spanish / Español:
  - [Stenotype](#stenotype-ireland)
  - [Grandjean](#grandjean)
  - [Especias](#especias)
- Swedish / Svenska: [Palantype](#possum-palantype)
- Thai / ภาษาไทย: [Stenotype](#stenotype-ireland)
- Turkish / Türkçe: [Stenotype](#stenotype-ireland)
- Vietnamese / Tiếng Việt: [Stenotype](#stenotype-ireland)

---

## Stenotype (Ireland)

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/en-0.png?raw=true" width="500">

The default system in Plover. Used internationally for English-language transcription, invented in the United States in 1913.

|                       | Author                                           | Language   | Type         | Plugin                                                                                          | Dictionary                                                                                     | Notes                                                                                                                                                                                                         |
| --------------------- | ------------------------------------------------ | ---------- | ------------ | ----------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 🟢 **Plover**         | Mirabai Knight                                   | English    | Phonetic     | Built-in                                                                                        | [147k entries](https://github.com/openstenoproject/plover/blob/master/plover/assets/main.json) | [Learning Resources](https://github.com/openstenoproject/plover/wiki/Learning-Stenography)                                                                                                                    |
| 🟢 **Lapwing**        | [Aerick](https://github.com/aerickt)             | English    | Phonetic     | Built-in                                                                                        | [115k entries](https://github.com/aerickt/steno-dictionaries/blob/main/lapwing-base.json)      | [Learning Resources](https://github.com/aerickt/lapwing-for-beginners/wiki)
| 🟡 **Cocoa**          | [Kaoffie](https://github.com/Kaoffie)            | English    | Phonetic     | Built-in                                                                                        |
| 🟢 **LaSalle**        | Claire Lefebvre-Yelle                            | French     | Phonetic     | Built-in                                                                                        | [4.2k entries](https://github.com/morinted/la_tao_dictionary)                                  | Non-realtime-capable theory, taught at the _École de sténographie judiciaire du Québec_                                                                                                                       |
| 🟡 **Pluvier**        | [Vermoot](https://github.com/Vermoot)            | French     | Phonetic     |                                                                                                 |                                                                                                | Realtime-capable theory based on LaSalle                                                                                                                                                                      |
| 🟢 **Easy Korean Steno**        | [Peter Park](https://github.com/petercpark)             | Korean    | Orthographic     | Requires [plover-python-dictionary](https://github.com/openstenoproject/plover_python_dictionary)      | [Python Dictionary](https://github.com/petercpark/easy_korean_steno/blob/master/easy_Korean_steno_chorded.py)
| 🟢 **Stanley's**      | [Stanley Sakai](https://github.com/stanographer) | Spanish    | Phonetic     | Built-in                                                                                        | [12k entries](https://github.com/stanographer/steno-dictionaries/blob/master/stanespanol.json) |
| 🟢 **EO Variant**     | [Eliseo Ocampos](https://github.com/roskoff)     | Spanish    | Phonetic     | [plover-spanish-system-eo-variant](https://github.com/roskoff/plover_spanish_system_eo_variant) | 71k entries                                                                                    | Developed for the default Plover layout, proposes a syllabic system trading-off a little of abbreviations for consistent rules.                                                                               |
| 🔴 **Marino**         |                                                  | Spanish    | Phonetic     |                                                                                                 |                                                                                                | Spanish theory used in the Argentine Senate, along with Spanish Grandjean.<br>[Overview](https://taquigrafica.ucoz.net/publ/edicion_numero_01/2-1-0-14)<br>[Facebook Page](https://www.facebook.com/stenocap) |
| 🟢 **Trillo Finnish** | Priscilla Trillo                                 | Finnish    | Phonetic     |                                                                                                 | [49k entries](https://github.com/Plover-Trillo/pikakirjoitus/blob/master/Suomeksi.rtf)         | [Textbook](https://github.com/Plover-Trillo/pikakirjoitus/blob/master/PIKAKIRJOITUS%20SUOMEKSI.pdf) (in Finnish)                                                                                              |
| 🟢 **Aerick Vietnamese**        | [Aerick](https://github.com/aerickt)             | Vietnamese    | Orthographic     | Built-in                                                                                        | [7k entries](https://github.com/aerickt/steno-dictionaries/blob/main/viet.json)      | [Learning Resources](https://github.com/aerickt/steno-dictionaries/wiki/Vietnamese-Steno)
| 🟢 **plover-vi**      | user202729                                       | Vietnamese | Orthographic | [`plover-vi`](https://github.com/user202729/plover_vi)                                          |
| 🟡 **Hindi Devanagari**      | [winston](https://github.com/winstond/hind_plover_dictionary) | Hindi | Phonetic | N/A| [1,404 entries](https://github.com/winstond/hind_plover_dictionary)|[Home Page](https://github.com/winstond/hind_plover_dictionary)|

### Shavian

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/en-shav.png?raw=true" width="500">

Shavian is an alternate alphabet for English; the Shavian Stenotype is a steno system designed to be used on a regular English Stenotype keyboard.

|               | Author      | Language          | Type         | Plugin | Dictionary | Notes                                                           |
| ------------- | ----------- | ----------------- | ------------ | ------ | ---------- | --------------------------------------------------------------- |
| 🟠 **Magpie** | Lynn (Ruma) | English (Shavian) | Orthographic |        |            | Capable of both Shavian and orthodox (Latin script) translation |

### Brazilian Stenograph

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/pt-braz.png?raw=true" width="500">

Brazilian Portuguese system used by [Paulo Paniago](http://openstenoblog.blogspot.ca/2015/04/my-experience-in-open-source.html), published in the textbook _Transcrição em Tempo Real: Teoria da Estenotipia compatível com o computador_. Also included in some Stenograph machines.

|                             | Author                                                | Language   | Type     | Plugin                                                               | Dictionary                                      | Notes |
| --------------------------- | ----------------------------------------------------- | ---------- | -------- | -------------------------------------------------------------------- | ----------------------------------------------- | ----- |
| 🟢 **Brazilian Stenograph** | Randall Adam Czerenda, Jucineia J. de Andrade Pereira | Portuguese | Phonetic | [`plover-portuguese`](https://github.com/morinted/plover_portuguese) | 4k entries<br>(available on the Plover Discord) |

### Czech Stenograph

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/cs-sten.png?raw=true" width="500">

The Czech layout that comes built-in on some Stenograph machines, including the latest Luminex II.

|                         | Author | Language | Type     | Plugin | Dictionary | Notes |
| ----------------------- | ------ | -------- | -------- | ------ | ---------- | ----- |
| 🔴 **Czech Stenograph** |        | Czech    | Phonetic |

### Greek Stenograph

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/el-sten.png?raw=true" width="500">

The Greek layout that built into some Stenograph/Stentura machines. Not much is known about this layout.

|                         | Author | Language | Type     | Plugin | Dictionary | Notes |
| ----------------------- | ------ | -------- | -------- | ------ | ---------- | ----- |
| 🔴 **Greek Stenograph** |        | Greek    | Phonetic |

### Hebrew Stenograph

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/he-sten.png?raw=true" width="500">

The Hebrew layout that built into some Stenograph/Stentura machines. Not much is known about this layout.

|                          | Author | Language | Type     | Plugin | Dictionary | Notes |
| ------------------------ | ------ | -------- | -------- | ------ | ---------- | ----- |
| 🔴 **Hebrew Stenograph** |        | Hebrew   | Phonetic |

### Turkish Stenograph

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/tr-sten.png?raw=true" width="500">

The Turkish layout that comes built-in on some Stenograph machines, including the latest Luminex II.

|                           | Author | Language | Type     | Plugin | Dictionary | Notes |
| ------------------------- | ------ | -------- | -------- | ------ | ---------- | ----- |
| 🔴 **Turkish Stenograph** |        | Turkish  | Phonetic |

### Russian Stenograph

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/ru-sten.png?raw=true" width="500">

The Russian layout that built into some Stenograph/Stentura machines. Not much is known about this layout.

|                           | Author | Language | Type     | Plugin | Dictionary | Notes |
| ------------------------- | ------ | -------- | -------- | ------ | ---------- | ----- |
| 🔴 **Russian Stenograph** |        | Russian  | Phonetic |

### Spanish Stenograph

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/es-sten.png?raw=true" width="500">

The Spanish layout that comes built-in on some Stenograph machines, including the latest Luminex II.

|                           | Author | Language | Type     | Plugin | Dictionary | Notes |
| ------------------------- | ------ | -------- | -------- | ------ | ---------- | ----- |
| 🔴 **Spanish Stenograph** |        | Spanish  | Phonetic |

### German Stenograph

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/de-plov.png?raw=true" width="500">

German stenography system for Plover based on the not realtime capable theory of the book "Deutsches System der computerkompatiblen Stenografie". This book can be found in the university library of Dresden and can be read via interlibrary loan. This is also the system that is built into some Stenograph machines.

|                          | Author | Language | Type     | Plugin                                                       | Dictionary | Notes |
| ------------------------ | ------ | -------- | -------- | ------------------------------------------------------------ | ---------- | ----- |
| 🔴 **German Stenograph** |        | German   | Phonetic | [`plover-german`](https://github.com/percidae/plover_german) |

### Regenpfeifer

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/de-rege.png?raw=true" width="500">

A German steno system based on a modified English stenotype layout; the `-Z` key is replaced with `-N`.

|                     | Author                                    | Language | Type     | Plugin                                                                | Dictionary   | Notes                                                         |
| ------------------- | ----------------------------------------- | -------- | -------- | --------------------------------------------------------------------- | ------------ | ------------------------------------------------------------- |
| 🟠 **Regenpfeifer** | [Martin Körner](https://github.com/mkrnr) | German   | Phonetic | [`plover-regenpfeifer`](https://github.com/mkrnr/plover_regenpfeifer) | 219k entries | [Dictionary generator](https://github.com/mkrnr/regenpfeifer) |

### German Syllatype

A syllabic and orthographic system with the mission to be more intuitive and easy to learn.

|            | Author         | Language | Type     | Plugin          | Dictionary   | Notes                                                         |
| ---------- | -------------- | -------- | -------- | --------------- | ------------ | ------------------------------------------------------------- |
| 🟢 **Syllatype** | [YAMERO](https://github.com/YAMEROOOO) | German   | Orthographic | [`plover-german-syllatype`](https://github.com/YAMEROOOO/plover-german-syllatype) | 5k+ entries (syllables) |  |


### 42triangles' Kana System

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/jp-42tr.png?raw=true" width="500">

Simple kana input system designed to work alongside the English layout to input Japanese without switching steno systems.

|                                 | Author      | Language | Type                                      | Plugin | Dictionary | Notes                |
| ------------------------------- | ----------- | -------- | ----------------------------------------- | ------ | ---------- | -------------------- |
| 🟢 **42triangles' Kana System** | 42triangles | Japanese | Orthographic (Mora + Coda)<br>Romaji-only |        |            | Relies on a user IME |

### Willem's Kana System

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/jp-will.png?raw=true" width="500">

A way to write Japanese kana in steno. This is not focused on speed; instead it is meant to be easy to learn for English steno users while still being reasonably efficient. It uses the standard English layout.

|                             | Author                                        | Language | Type                                      | Plugin                                                                       | Dictionary | Notes                |
| --------------------------- | --------------------------------------------- | -------- | ----------------------------------------- | ---------------------------------------------------------------------------- | ---------- | -------------------- |
| 🟢 **Willem's Kana System** | [Willem Sonke](https://github.com/Willem3141) | Japanese | Orthographic (Mora + Coda)<br>Romaji-only | [`plover-japanese-kana`](https://github.com/Willem3141/plover_japanese_kana) |            | Relies on a user IME |

### Danish Hjejle

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/da-hjej.png?raw=true" width="500">

A Danish steno dictionary based on the standard English layout with slight modifications. While the layout is different from the standard English one, this system does not come with a separate system plugin and uses the default English one, so the tape output might not reflect the actual phonetic value of each stroke.

|               | Author                                               | Language | Type     | Plugin   | Dictionary                                               | Notes |
| ------------- | ---------------------------------------------------- | -------- | -------- | -------- | -------------------------------------------------------- | ----- |
| 🟢 **Hjejle** | [Lars Rune Præstmark](https://github.com/SeaLiteral) | Danish   | Phonetic | Built-in | [5k entries](https://github.com/SeaLiteral/hjejleOrdbog) |

### Melani

#### Italian

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/it-mela.png?raw=true" width="500">

|               | Author | Language | Type         | Plugin                                                            | Dictionary | Notes                               |
| ------------- | ------ | -------- | ------------ | ----------------------------------------------------------------- | ---------- | ----------------------------------- |
| 🟢 **Melani** |        | Italian  | Orthographic | [`plover-melani`](https://github.com/benoit-pierre/plover_melani) |            | [Stenolab](https://www.stenolab.it) |

#### Spanish

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/es-mela.png?raw=true" width="500">

Spanish system based on the Melani Italian layout, used at MQD.

|                   | Author                                            | Language | Type     | Plugin                                                               | Dictionary                                                                               | Notes |
| ----------------- | ------------------------------------------------- | -------- | -------- | -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ----- |
| 🟢 **MQD Melani** | [Noelia Ruiz Martínez](https://github.com/nvdaes) | Spanish  | Phonetic | [`plover-spanish-mqd`](https://github.com/nvdaes/plover_spanish_mqd) | [11k entries](https://github.com/nvdaes/plover_spanish_mqd/tree/main/plover_spanish_mqd) |

#### Russian

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/ru-mela.png?raw=true" width="500">

Not much is known about this layout; see [this](https://github.com/openstenoproject/plover/issues/492) discussion about Russian steno.

|               | Author | Language | Type     | Plugin | Dictionary | Notes |
| ------------- | ------ | -------- | -------- | ------ | ---------- | ----- |
| 🔴 **Melani** |        | Russian  | Phonetic |

### Thai Steno

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/th-parn.png?raw=true" width="500">

A work-in-progress Thai steno system.

|                   | Author       | Language | Type     | Plugin                                                             | Dictionary | Notes |
| ----------------- | ------------ | -------- | -------- | ------------------------------------------------------------------ | ---------- | ----- |
| 🟡 **Thai Steno** | Parnikkapore | Thai     | Phonetic | [`plover-thsteno`](https://github.com/parnikkapore/plover_thsteno) |

### Aerick's Vietnamese System

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/vi-aeri.png?raw=true" width="500">

Orthographic Vietnamese system designed to input one syllable per stroke.

|                                   | Author                               | Language   | Type         | Plugin                                                  | Dictionary | Notes |
| --------------------------------- | ------------------------------------ | ---------- | ------------ | ------------------------------------------------------- | ---------- | ----- |
| 🟢 **Aerick's Vietnamese System** | [Aerick](https://github.com/aerickt) | Vietnamese | Orthographic | [`plover-viet`](https://github.com/aerickt/plover_viet) |

### Jade's Dutch System

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/nl-jade.png?raw=true" width="500">

Dutch steno system that uses a modified version of the English stenotype layout with one extra `G` key on the left.

|                            | Author                                   | Language | Type     | Plugin                                                    | Dictionary   | Notes |
| -------------------------- | ---------------------------------------- | -------- | -------- | --------------------------------------------------------- | ------------ | ----- |
| 🟢 **Jade's Dutch System** | [Jade Geels](https://github.com/Jade-GG) | Dutch    | Phonetic | [`plover-dutch`](https://github.com/Jade-GG/Plover_Dutch) | 3.4k entries |

### Willem's Dutch System

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/nl-will.png?raw=true" width="500">

Dutch steno system that uses a modified English stenotype layout. It was made to be as similar as possible to the default English system to minimize confusion between the two; nevertheless, quite a few differences are unavoidable to make the system practical.

|                              | Author                                        | Language | Type     | Plugin                                                       | Dictionary   | Notes |
| ---------------------------- | --------------------------------------------- | -------- | -------- | ------------------------------------------------------------ | ------------ | ----- |
| 🟢 **Willem's Dutch System** | [Willem Sonke](https://github.com/Willem3141) | Dutch    | Phonetic | [`plover-dutch`](https://github.com/Willem3141/plover_dutch) | 7.7k entries |

## Grandjean

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/fr-gran.png?raw=true" width="500">

The Grandjean Stenotype was created in 1909; it is also known as the "Continental" layout by some manufacturers and is the preferred phonetic system in France (The orthographic Velotype system is more commonly used for transcribing many TV programs and broadcasts).

|                  | Author | Language | Type     | Plugin                                                             | Dictionary                                                         | Notes                                                                         |
| ---------------- | ------ | -------- | -------- | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ----------------------------------------------------------------------------- |
| 🟢 **Grandjean** |        | French   | Phonetic | [`plover-grandjean`](https://github.com/stenomax/plover_grandjean) | [690k+ entries](https://github.com/azizyemloul/plover-france-dict) | [GitHub](https://github.com/azizyemloul/plover-france-dict)                   |
| 🔴 **Grandjean** |        | Spanish  | Phonetic |                                                                    |                                                                    | [Asociacion Española de Estenotipistas](http://www.estenotipiaasociacion.com) |

## Michela

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/it-mich.png?raw=true" width="500">

A piano-like keyboard layout, widely used in Italy. The English adaptation is drawn from the "Method for the English language" included in the machine's 1878 American patent.

|                  | Author   | Language | Type         | Plugin                                                              | Dictionary                                                                                                                                                                    | Notes                                                                                                                                      |
| ---------------- | -------- | -------- | ------------ | ------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| 🟢 **Michela**   | Sillabix | Italian  | Phonetic     | [`plover-michela`](https://github.com/benoit-pierre/plover_michela) | [103k entries](https://github.com/Sillabix/Sistema_Michela-Michela_system/tree/main/Teoria%20Michela%20per%20l'italiano)                                                      | [Manual](https://github.com/Sillabix/Sistema_Michela-Michela_system/tree/main/Teoria%20Michela%20per%20l'italiano)                         |
| 🟡 **Michela**   | Sillabix | English  | Phonetic     | [`plover-michela`](https://github.com/benoit-pierre/plover_michela) | [150 entries](<https://github.com/Sillabix/Sistema_Michela-Michela_system/blob/main/Michela%20theory%20for%20English%20(under%20construction)/Michela-English%20sample.json>) | [Manual](<https://github.com/Sillabix/Sistema_Michela-Michela_system/tree/main/Michela%20theory%20for%20English%20(under%20construction)>) |
| 🟡 **Midi4Text** | Sillabix | Italian  | Orthographic | [`plover-midi4text`](https://github.com/nsmarkop/plover_midi4text)  | [95k entries](<https://github.com/Sillabix/Midi4Text/blob/master/Midi4Text%20(ITA)/Midi4Text%20(ITA)%20main%20(ver.1.0).json>)                                                | [Manual](<https://github.com/Sillabix/Midi4Text/tree/master/Midi4Text%20(ITA)>)                                                            |
| 🟡 **Midi4Text** | Sillabix | English  | Orthographic | [`plover-midi4text`](https://github.com/nsmarkop/plover_midi4text)  | [159k entries](<https://github.com/Sillabix/Midi4Text/blob/master/Midi4Text%20(ENG)/Midi4Text%20main%20(eng)%20(1.3.7).json>)                                                 | [Manual](<https://github.com/Sillabix/Midi4Text/tree/master/Midi4Text%20(ENG)>)                                                            |

## Possum Palantype

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/en-pala.png?raw=true" width="500">

The [Possum Palantype](http://www.openstenoproject.org/palantype) is a system invented in the UK which was optimized to have readable shorthand notes (the untranslated output). It has more keys than the Ireland layout. It is still used by some [STTRs](https://en.wikipedia.org/wiki/Speech-to-text_reporter) worldwide for writing in English.

|                          | Author | Language | Type     | Plugin                                                                                | Dictionary  | Notes                                                                                                  |
| ------------------------ | ------ | -------- | -------- | ------------------------------------------------------------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------ |
| 🟢 **Palantype**         |        | English  | Phonetic | [`plover-palantype`](https://github.com/morinted/plover_palantype)                    | 21k entries | [Learn Palantype](http://www.openstenoproject.org/palantype/)                                          |
| 🔴 **Swedish Palantype** |        | Swedish  | Phonetic | [`plover-swedish-palantype`](https://github.com/stenoshrink/plover_swedish_palantype) | 87k entries | [Swedish Theory](https://github.com/stenoshrink/plover_swedish_palantype/tree/master/Swedish%20theory) |

### Plover German Palantype

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/de-pala.png?raw=true" width="500">

German steno system based on the Possum Palantype layout with two additional keys.

|                         | Author | Language | Type     | Plugin                                                                           | Dictionary  | Notes |
| ----------------------- | ------ | -------- | -------- | -------------------------------------------------------------------------------- | ----------- | ----- |
| 🟢 **German Palantype** |        | German   | Phonetic | [`plover-palantype-german`](https://github.com/percidae/plover_palantype_german) | 85k entries |

### Ruben Moor's German Palantype

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/de-gpal.png?raw=true" width="500">

|                         | Author     | Language | Type     | Plugin | Dictionary                                      | Notes                             |
| ----------------------- | ---------- | -------- | -------- | ------ | ----------------------------------------------- | --------------------------------- |
| 🟡 **German Palantype** | Ruben Moor | German   | Phonetic |        | 100k entries, with plans to expand to 2 million | [Tutorial](https://palantype.com) |

## Trillo

### Trillo Russian

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/ru-tril.png?raw=true" width="500">

A realtime theory for Russian writing based on the Tréal machine.

|                       | Author           | Language | Type     | Plugin                                                                       | Dictionary  | Notes                                                                                                                        |
| --------------------- | ---------------- | -------- | -------- | ---------------------------------------------------------------------------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------- |
| 🟢 **Trillo Russian** | Priscilla Trillo | Russian  | Phonetic | [`plover-russian-trillo`](https://github.com/morinted/plover_russian_trillo) | 15k entries | [Textbook](https://github.com/openstenoproject/plover/files/1533593/Russian.Theory.-.ARA.doc.zip) (in mixed English/Russian) |

### Trillo West Slavic

<img src="https://user-images.githubusercontent.com/7952620/191169996-5b53de4e-7cd0-4382-8a7c-e3a3e4a6283b.png" width="500">

|                           | Author           | Language              | Type     | Plugin | Dictionary | Notes                                                                                              |
| ------------------------- | ---------------- | --------------------- | -------- | ------ | ---------- | -------------------------------------------------------------------------------------------------- |
| 🟢 **Trillo West Slavic** | Priscilla Trillo | Czech, Slovak, Polish | Phonetic |        |            | [Textbook](https://github.com/Plover-Trillo/WestSlavicStenography/releases/tag/%23SlavicLanguages) |

## Yawei

### Yawei

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/zh-yawe.png?raw=true" width="500">

Yawei is the most commonly used Chinese stenotype system - it is widely used in Mainland China and Taiwan and uses Pinyin without tones as its main way of inputing characters; learners are required to memorize the positions of homophones based on their position in a frequency-based selection menu for fast character entry.

|                     | Author | Language                            | Type                      | Plugin | Dictionary | Notes                                                                           |
| ------------------- | ------ | ----------------------------------- | ------------------------- | ------ | ---------- | ------------------------------------------------------------------------------- |
| 🟡 **Yawei** (亚伟) |        | Mandarin (Traditional / Simplified) | Symmetric Toneless Pinyin |        |            | [Wikipedia](https://zh.wikipedia.org/wiki/%E4%BA%9A%E4%BC%9F%E9%80%9F%E5%BD%95) |

### MaaJik

<img src="https://user-images.githubusercontent.com/7952620/191170046-445a18a1-669b-4d58-b26c-cbc04cc648f5.png" width="500">

|                      | Author                                                                                | Language                | Type                        | Plugin                                                      | Dictionary                                                                             | Notes |
| -------------------- | ------------------------------------------------------------------------------------- | ----------------------- | --------------------------- | ----------------------------------------------------------- | -------------------------------------------------------------------------------------- | ----- |
| 🟡 **MaaJik** (孖翼) | [Sammi de Guzman](https://github.com/sammdot), [Samuel Lo](https://github.com/vatnid) | Cantonese (Traditional) | Symmetric Toneless Jyutping | [`plover-maajik`](https://github.com/sammdot/plover-maajik) | [314k entries](https://github.com/sammdot/plover-maajik/tree/main/maajik/dictionaries) |


### SanSan

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/yue-sans.png?raw=true" width="500">

|                      | Author                                        | Language                | Type                        | Plugin | Dictionary | Notes                                                   |
| -------------------- | --------------------------------------------- | ----------------------- | --------------------------- | ------ | ---------- | ------------------------------------------------------- |
| 🟠 **SanSan** (珊々) | [Sammi de Guzman](https://github.com/sammdot) | Cantonese (Traditional) | Symmetric Toneless Jyutping |        |            | [Steno Explainers](https://steno.sammdot.ca/explainers) |

### TCIM

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/zh-tcim.png?raw=true" width="500">

|                        | Author | Language               | Type                      | Plugin                                                   | Dictionary | Notes |
| ---------------------- | ------ | ---------------------- | ------------------------- | -------------------------------------------------------- | ---------- | ----- |
| 🟡 **TCIM** (千鳥詞注) |   [Quisette C](https://github.com/Quisette)    | Mandarin (Traditional) | Symmetric Toneless Zhuyin | [`plover-tcim`](https://github.com/Quisette/plover-TCIM) |

## EXun

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/zh-exun.png?raw=true" width="500">

EXun is a Mandarin steno system used in Mainland China. Not much is known about it other than the fact that it is based on pinyin and uses a structure system for individual character input.

|                    | Author | Language              | Type                      | Plugin | Dictionary | Notes |
| ------------------ | ------ | --------------------- | ------------------------- | ------ | ---------- | ----- |
| 🔴 **EXun** (E 讯) |        | Mandarin (Simplified) | Symmetric Toneless Pinyin |

## Suoheng

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/zh-suoh.png?raw=true" width="500">

Very little is known about the Suoheng system and there are no plans to implement it in Plover.

|                       | Author | Language              | Type                      | Plugin | Dictionary | Notes |
| --------------------- | ------ | --------------------- | ------------------------- | ------ | ---------- | ----- |
| 🔴 **Suoheng** (索恒) |        | Mandarin (Simplified) | Symmetric Toneless Pinyin |

## Korean CAS

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/kr-cas.png?raw=true" width="500">

The Computer Aided Steno-machine, or CAS, was developed by [Korea Steno](http://www.koreasteno.com/) and features one of the two modern stenography systems for Korean in use today.

|            | Author | Language | Type                                            | Plugin                                                                           | Dictionary | Notes                                                                                                  |
| ---------- | ------ | -------- | ----------------------------------------------- | -------------------------------------------------------------------------------- | ---------- | ------------------------------------------------------------------------------------------------------ |
| 🟡 **CAS** |        | Korean   | Orthographic (Initial/Medial/Final) with Briefs | [`plover-korean`](https://github.com/nsmarkop/plover_korean) ("Korean Modern C") |            | [Theory documentation](https://github.com/nsmarkop/plover_korean/tree/master/plover_korean/system/cas) |

## Korean Sorizava

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/kr-sori.png?raw=true" width="500">

Sorizava, developed by [a company of the same name](http://www.sorizava.co.kr/), is the second of the modern stenography systems for Korean in use today and the more recent to have been created.

The Sorizava system is not currently under development. There are partial pieces of an implementation in [plover-korean](https://github.com/nsmarkop/plover_korean) but outside of a partial dictionary no theory materials have been obtained to progress further.

|                 | Author | Language | Type                                            | Plugin                                                                           | Dictionary | Notes |
| --------------- | ------ | -------- | ----------------------------------------------- | -------------------------------------------------------------------------------- | ---------- | ----- |
| 🔴 **Sorizava** |        | Korean   | Orthographic (Initial/Medial/Final) with Briefs | [`plover-korean`](https://github.com/nsmarkop/plover_korean) ("Korean Modern S") |

## Sokutaipu

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/jp-soku.png?raw=true" width="500">

Also known as the Stentura (ステンチュラ) layout. The two sides are symmetric and are each in charge of a syllable, while the thumb is in charge of connecting the two sides; there are also one-side briefs that can be mirrored on the other side or merged.

|                               | Author | Language | Type                                        | Plugin                                                                                | Dictionary   | Notes                                                     |
| ----------------------------- | ------ | -------- | ------------------------------------------- | ------------------------------------------------------------------------------------- | ------------ | --------------------------------------------------------- |
| 🟢 **Sokutaipu** (ソクタイプ) |        | Japanese | Semi-Symmetric 2 Mora + 1 Coda<br>Pure Kana | [`plover-japanese-sokutaipu`](https://github.com/na4zagin3/plover_japanese_sokutaipu) | 365k entries | [Kana table](http://hoangmoc123.d.dooo.jp/sokutaipu.html) |

## StenoWord

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/jp-sten.png?raw=true" width="500">

The preferred Japanese steno system for NHK live captions; the left hand is for consonants and the right hand is for vowels.

|                                 | Author | Language | Type                                 | Plugin                                                                              | Dictionary   | Notes                                                     |
| ------------------------------- | ------ | -------- | ------------------------------------ | ----------------------------------------------------------------------------------- | ------------ | --------------------------------------------------------- |
| 🟢 **StenoWord** (ステノワード) |        | Japanese | Orthographic 1-Syllable<br>Pure Kana | [`plover-japanese-stenoword`](https://github.com/na2hiro/plover-japanese-stenoword) | 2.6k entries | [Kana table](http://hoangmoc123.d.dooo.jp/Stenoword.html) |

## Frag's Japanese System

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/jp-frag.png?raw=true" width="500">

|                               | Author | Language | Type                                                         | Plugin | Dictionary | Notes |
| ----------------------------- | ------ | -------- | ------------------------------------------------------------ | ------ | ---------- | ----- |
| 🟡 **Frag's Japanese System** | Frag   | Japanese | Symmetric 2 Mora + 2 Coda<br>Stucture-based kanji conversion |

A Japanese steno system created for the Georgi machine; the layout is symmetrical to allow the user to type one kanji on'yomi on each side. This system also addresses the problem of inaccurate kanji conversions in existing systems by introducing a way for users to directly input kanji using a structure-based system where most common kanji can be entered in just one stroke.

This is the updated version of the Japanese layout available on TypeyType.

## Hachidori

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/jp-hach.png?raw=true" width="500">

Japanese steno system created to fix all the downsides of Sokutaipu and introduce an intuitive Kanji input system. The system is symmetrical and each side is capable of inputting a full on'yomi; the layout is designed to keep as many keys from the English layout in the same position as possible whilst also maintaining compatibility with as many hobbyist keyboards as possible.

|                             | Author                                | Language | Type                      | Plugin | Dictionary | Notes |
| --------------------------- | ------------------------------------- | -------- | ------------------------- | ------ | ---------- | ----- |
| 🟡 **Hachidori** (はちどり) | [Kaoffie](https://github.com/Kaoffie) | Japanese | Symmetric 2 Mora + 2 Coda |

## Velotype

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/zz-velo.png?raw=true" width="500">

The Velotype is an orthographic system designed to support many European languages. It has also been implemented as a separate app in [Qweyboard](https://github.com/kqr/qweyboard) by kqr.

|                 | Author | Language       | Type         | Plugin                                                                                   | Dictionary | Notes                                                         |
| --------------- | ------ | -------------- | ------------ | ---------------------------------------------------------------------------------------- | ---------- | ------------------------------------------------------------- |
| 🟢 **Velotype** |        | English, Dutch | Orthographic | [`plover-syllabic-chording`](https://github.com/AlexandraAlter/plover_syllabic_chording) |            | [Official website](https://www.velotype.com/en/homepage-eng/) |

## Jackdaw

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/en-jack.png?raw=true" width="500">

An orthographic system based entirely on spelling rather than phonetics, allowing the user to type any word as long as they know the spelling.

|                | Author | Language | Type         | Plugin                                                                     | Dictionary | Notes                                                                               |
| -------------- | ------ | -------- | ------------ | -------------------------------------------------------------------------- | ---------- | ----------------------------------------------------------------------------------- |
| 🟢 **Jackdaw** |        | English  | Orthographic | [`plover-jackdaw-alt1`](https://github.com/user202729/plover-jackdaw-alt1) |            | [Learn Plover! Jackdaw tutorial](https://sites.google.com/site/learnplover/jackdaw) |

## Kinglet

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/en-king.png?raw=true" width="500">

Kinglet was an attempt to create a spelling-based steno system that would have a theoretical speed equal to Plover (about 1 word per stroke). It succeeds in doing this at the cost of a high degree of finger contortion and accuracy in each individual finger, making it difficult to use.

|                | Author        | Language | Type         | Plugin                                                                                                                                      | Dictionary | Notes                                                                                                               |
| -------------- | ------------- | -------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------- |
| 🟢 **Kinglet** | Zachary Brown | English  | Orthographic | [Plover 2.5.8 modified for Kinglet](https://drive.google.com/file/d/0B9Je8TDYCh1xSVRjVmQ0RUF0ejA/edit?resourcekey=0-6XylRvd298I4w4OVUc-IDg) |            | [Learn Plover! Kinglet tutorial](https://sites.google.com/site/learnplover/kinglet-a-letter-based-stenotype-system) |

## Phenrsteno

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/en-phen.png?raw=true" width="500">

Phenrsteno is a machine shorthand theory implemented as a system for Plover. It's designed for non-rhotic accents—British English in particular—but really anyone might like to use it or adapt it to their own idiolect.

|                   | Author                                            | Language | Type     | Plugin                                                              | Dictionary  | Notes                                                                |
| ----------------- | ------------------------------------------------- | -------- | -------- | ------------------------------------------------------------------- | ----------- | -------------------------------------------------------------------- |
| 🟢 **Phenrsteno** | [Gregory Chamberlain](https://github.com/chambln) | English  | Phonetic | [`plover-phenrsteno`](https://github.com/chambln/plover-phenrsteno) | 15k entries | [Phenrsteno wiki](https://github.com/chambln/plover-phenrsteno/wiki) |

## Plover Czech

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/cs-plov.png?raw=true" width="500">

|                     | Author                                           | Language | Type     | Plugin                                                      | Dictionary | Notes |
| ------------------- | ------------------------------------------------ | -------- | -------- | ----------------------------------------------------------- | ---------- | ----- |
| 🟠 **Plover Czech** | [Ashlynn Anderson](https://github.com/lambdadog) | Czech    | Phonetic | [`plover-czech`](https://github.com/lambdadog/plover_czech) |

## Especias

### Finnish Especias

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/fi-espe.png?raw=true" width="500">

An orthographic system (spelling-based) for Finnish capable of writing Swedish loadwords. The layout allows writing two "vowels" and two "consonants" per stroke. The available consonants include a few consonant clusters, and the first vowel must be from a list of mostly short vowels and the second vowel is chosen from one of two lists to match the frontness of the first vowel.

|                 | Author                                               | Language | Type         | Plugin   | Dictionary                                           | Notes |
| --------------- | ---------------------------------------------------- | -------- | ------------ | -------- | ---------------------------------------------------- | ----- |
| 🟢 **Especias** | [Lars Rune Præstmark](https://github.com/SeaLiteral) | Finnish  | Orthographic | Built-in | [Dictionary](https://github.com/SeaLiteral/especias) |

### Spanish Especias

<img src="https://github.com/Kaoffie/steno_diags/blob/master/converted/es-espe.png?raw=true" width="500">

A layout that allows writing two "vowels" and two "consonants" per stroke. It uses the same layout as Finnish, except for one of the colon keys being replaced with an s to write plurals.

|                 | Author                                               | Language | Type         | Plugin   | Dictionary                                           | Notes |
| --------------- | ---------------------------------------------------- | -------- | ------------ | -------- | ---------------------------------------------------- | ----- |
| 🟢 **Especias** | [Lars Rune Præstmark](https://github.com/SeaLiteral) | Spanish  | Orthographic | Built-in | [Dictionary](https://github.com/SeaLiteral/especias) |
