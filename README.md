# Holy Dataset

**English** · [Português (Brasil)](README.pt-BR.md)

> **3** And they that be wise shall shine as the brightness of the firmament; and they that turn many to righteousness as the stars for ever and ever.
>
> **4** But thou, O Daniel, shut up the words, and seal the book, *even* to the time of the end: many shall run to and fro, and knowledge shall be increased.
>
> — **Daniel 12:3-4** (KJV)

Bible translations as simple JSON files, ready for apps, websites and research. Each translation has its
own repository. This page brings them together.

Usage rights differ by translation. The ACF and BKJ 1611 texts are controlled by their publishers; check
each translation's copyright section before redistributing or publishing the text.

## Translations

| Translation | Repository | Source | Last update | Checked against source |
|---|---|---|---|---|
| King James Version (KJV) | [en_KJV](https://github.com/WilliamSampaio/en_KJV) | [eBible.org](https://ebible.org/find/details.php?id=eng-kjv2006) | ![Last commit](https://img.shields.io/github/last-commit/WilliamSampaio/en_KJV?label=) | 2026-12-08 (full text) |
| Almeida Corrigida Fiel (ACF) | [pt-BR_ACF](https://github.com/WilliamSampaio/pt-BR_ACF) | [biblias.com.br](https://biblias.com.br/acf-online) | ![Last commit](https://img.shields.io/github/last-commit/WilliamSampaio/pt-BR_ACF?label=) | 2026-12-08 (some passages) |
| King James Fiel 1611 (BKJ 1611) | [pt-BR_BKJ1611](https://github.com/WilliamSampaio/pt-BR_BKJ1611) | [bkjfiel.com.br](https://bkjfiel.com.br/) | ![Last commit](https://img.shields.io/github/last-commit/WilliamSampaio/pt-BR_BKJ1611?label=) | 2026-12-08 (full text) |

- **Last update** is the date of the latest change in the repository.
- **Checked against source** is when we last compared the text with the source website.

The available translations are in English and Brazilian Portuguese. You can suggest another language through an issue.

## Get started

1. Choose a translation in the table above.
2. Follow the download link in that translation's README, or open one chapter directly:
   [KJV John 3](https://raw.githubusercontent.com/WilliamSampaio/en_KJV/master/data/43_3.json) ·
   [ACF John 3](https://raw.githubusercontent.com/WilliamSampaio/pt-BR_ACF/master/data/43_3.json) ·
   [BKJ 1611 John 3](https://raw.githubusercontent.com/WilliamSampaio/pt-BR_BKJ1611/master/data/43_3.json).
3. In each chapter, `book` names the book, `chapter` gives its number, and `verses` lists the verse texts
   in order; verse 16 is `verses[15]`. See the chosen translation's README for formatting and usage examples.

For example, `data/43_3.json` in the KJV repository begins:

```json
{
  "book": "John",
  "chapter": 3,
  "verses": ["There was a man of the Pharisees, named Nicodemus, a ruler of the Jews:", "..."]
}
```

The `"..."` above stands for the remaining verses; the actual file contains their full text.

All translations use the same file layout. Formatting tags and, in a few places, verse numbering may
differ; each repository explains the details.

## Contributing

Contributions to the translations, code and documentation are welcome:

- **Report an error.** Open an issue in the translation's repository
  ([ACF](https://github.com/WilliamSampaio/pt-BR_ACF/issues) ·
  [BKJ 1611](https://github.com/WilliamSampaio/pt-BR_BKJ1611/issues) ·
  [KJV](https://github.com/WilliamSampaio/en_KJV/issues)) with the reference, the current
  text, the correct text and the edition you checked.
- **Check a printed Bible.** Some verses need to be compared with a printed edition. See the list below.
- **Suggest a translation**, in any language, by
  [opening an issue here](https://github.com/WilliamSampaio/holy-dataset/issues). Public domain or openly
  licensed texts are the easiest to add.
- **Improve the code**, the tests or the documentation.

To contribute, choose the relevant repository, open an issue describing the change and source edition,
then submit a pull request there. Follow that repository's validation instructions before submitting.

### Passages to check

The following BKJ 1611 passages need comparison with a printed edition:

- **Possible typos:** 1 Chronicles 12:20 ("Jozadabe"), Nehemiah 11:25 ("quanto as aldeias") and Romans 9:11
  ("algo bom ou mal").
- **Which letters are in italics:** "na" in Jeremiah 27:18, "e aos" in Lamentations 5:6 and "pelo fogo" in
  Ezekiel 20:26.

## Copyright

This is an independent project. The KJV is in the public domain in most countries. The
other translations belong to their publishers. Each repository explains the terms of use.

The original documentation in this repository is licensed under
[CC BY 4.0](LICENSE). This license does not cover Bible translation texts, including quotations above,
or other third-party material.
