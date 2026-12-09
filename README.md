# Guéranger, The Liturgical Year: the opening chapters of each season

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24762083.svg)](https://doi.org/10.5281/zenodo.24762083)

The opening chapters of each season (the history, mystery and practice of Advent, Christmas, Septuagesima, Lent, Passiontide and Holy Week, Paschal Time and Time after Pentecost) from Dom Prosper Guéranger's *The Liturgical Year*, the classic commentary on the Church's year.

Prepared by Andrew McAlorum ([ORCID 0009-0001-0877-2043](https://orcid.org/0009-0001-0877-2043)) for [Way of Saints](https://wayofsaints.com).
About 52,990 words.

## Why this exists: what it adds to the scans

The scans on the Internet Archive are pictures of pages. The Archive also makes an automatic text of each
scan (OCR), but that text has not been corrected. It is full of misread words, mixes in running heads and page
numbers, breaks words across lines, and is not divided into the book's own parts. You can read the scans, but
you cannot easily search, quote, reuse or study their text.

This repository gives the text itself, corrected and divided the way the book divides it, in two forms: a JSON
file for software and a plain text file for reading. It can be:

- read on a phone or with a screen reader, which cannot read a scanned page;
- searched, quoted and copied without retyping;
- studied with text-analysis tools, or compared with other editions and translations;
- used as a starting point for proofreading, for example on [Wikisource](https://en.wikisource.org);
- built into other projects, as it is on [Way of Saints](https://wayofsaints.com).

The edition, the scans and every step of the method are recorded below, so the text can be checked against the
page and its limits are known. It is released under CC BY 4.0, so anyone may use it
for any purpose, with credit.

**Other copies online.** The volumes are on the Internet Archive as scans, with very poor OCR (see the table below).

## Source

- **Edition:** Translated by Dom Laurence Shepherd, O.S.B., and the Benedictines of Stanbrook (1867–1912). In the public domain.
- **Scans** on the Internet Archive:
  - https://archive.org/details/V01TheLiturgicalYear
  - https://archive.org/details/V02TheLiturgicalYear
  - https://archive.org/details/V04TheLiturgicalYear
  - https://archive.org/details/V05TheLiturgicalYear
  - https://archive.org/details/V06TheLiturgicalYear
  - https://archive.org/details/V07TheLiturgicalYear
  - https://archive.org/details/V10TheLiturgicalYear

## Files

| File | What |
|---|---|
| `book.json` | `title`, `author`, `written`, `edition` and `chapters`, each with `part`, `title`, `subtitle` and `paragraphs` |
| `book.txt` | The same, as plain text |

## Method

Each volume has one scan. There is a single scan, so its OCR could not be compared with another. Running heads, page numbers and words broken across lines were removed, and the typeface's usual misreadings repaired.

### How much the text improves on the scans' OCR

The share of lower-case words that are not in a spelling dictionary:

| Text | Not in the dictionary |
|---|---|
| The Internet Archive's OCR of scan `V01TheLiturgicalYear` | 16.72% |
| The Internet Archive's OCR of scan `V02TheLiturgicalYear` | 17.70% |
| The Internet Archive's OCR of scan `V04TheLiturgicalYear` | 18.07% |
| The Internet Archive's OCR of scan `V05TheLiturgicalYear` | 16.91% |
| The Internet Archive's OCR of scan `V06TheLiturgicalYear` | 20.35% |
| The Internet Archive's OCR of scan `V07TheLiturgicalYear` | 15.67% |
| The Internet Archive's OCR of scan `V10TheLiturgicalYear` | 13.96% |
| **This text** | **0.68%** |

This is a rough upper bound on the errors: it also counts British spellings, old words, Latin and names. The scans' OCR also includes front matter and indexes.

## Conventions

Spelling, capitals and punctuation are the book's.

## Known limits

- **Some OCR errors remain.** The text was corrected by machine and has not yet been proofread in full by a person. Corrections are welcome.
- Only the opening chapters of each season, not the whole 15-volume work.

## How to cite

Use "Cite this repository" on GitHub, or the DOI [10.5281/zenodo.24762083](https://doi.org/10.5281/zenodo.24762083), which always leads to the latest version (this first release, v0.1, is [10.5281/zenodo.24762084](https://doi.org/10.5281/zenodo.24762084)). Please cite the original book as
well, as given under Source.

## Corrections

Corrections are welcome as an issue or a pull request. Please give the page of the scan.

## Licence

The book is in the public domain.
This text is released under CC BY 4.0 (see `LICENSE`): you may use it for any purpose, commercial use
included, provided you credit Andrew McAlorum (citing the DOI) and say if you changed it. Versions released before
December 2026 were CC0 1.0 and stay so.
