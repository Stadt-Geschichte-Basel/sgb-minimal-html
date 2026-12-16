# SGB Minimal HTML

> **Minimal text-only HTML editions of the Stadt.Geschichte.Basel chapters**

**sgb-minimal-html** converts the chapter PDFs of the nine-volume book series [Stadt.Geschichte.Basel](https://www.stadtgeschichtebasel.ch/) (Christoph Merian Verlag) into minimal, text-only HTML editions — no images, no styling, just semantically structured text with linked endnotes — and publishes them as HTML publication formats on the Open Monograph Press instance [emono.unibas.ch](https://emono.unibas.ch/stadtgeschichtebasel/). The same text is in the description of the chapter records on [Zenodo](https://zenodo.org/communities/stadt-geschichte-basel/).

[![GitHub issues](https://img.shields.io/github/issues/Stadt-Geschichte-Basel/sgb-minimal-html.svg)](https://github.com/Stadt-Geschichte-Basel/sgb-minimal-html/issues)
[![GitHub stars](https://img.shields.io/github/stars/Stadt-Geschichte-Basel/sgb-minimal-html.svg)](https://github.com/Stadt-Geschichte-Basel/sgb-minimal-html/stargazers)
[![Code license](https://img.shields.io/github/license/Stadt-Geschichte-Basel/sgb-minimal-html.svg)](LICENSE-AGPL.md)
[![Data license](https://img.shields.io/badge/Data%20License-CC%20BY--NC%204.0-blue.svg)](LICENSE-CCBYNC.md)

[![DOI](https://zenodo.org/badge/1291834695.svg)](https://doi.org/10.5281/zenodo.24819828)
[![Software Heritage](https://archive.softwareheritage.org/badge/origin/https://github.com/Stadt-Geschichte-Basel/sgb-minimal-html/)](https://archive.softwareheritage.org/browse/origin/?origin_url=https://github.com/Stadt-Geschichte-Basel/sgb-minimal-html)

## Archive and reuse

This software converts the Stadt.Geschichte.Basel chapter PDFs into minimal HTML editions.

- **Status:** The project closed on 31 December 2026. This repository is a read-only archive.
- **Final release:** [v1.0.0](https://github.com/Stadt-Geschichte-Basel/sgb-minimal-html/releases/tag/v1.0.0). Concept DOI: [10.5281/zenodo.24819828](https://doi.org/10.5281/zenodo.24819828). Documentation commits on `main` after v1.0.0 do not change this release.
- **Obtain:** Download the release from GitHub or Zenodo. You may fork the repository under the licences below.
- **Cite:** Use [CITATION.cff](CITATION.cff).
- **Install and use:** See [Installation](#installation) and [Usage](#usage). The upload commands need OMP credentials. Third parties do not have these credentials. The commands are historical.
- **Dependencies and limits:** The tool needs Python 3.13 or higher, uv, and the chapter PDFs. The PDFs are not in this repository. The tool relies on the typography of the printed series.
- **Licences:** The software is AGPL-3.0-only. The included book content is CC BY-NC 4.0. It is preserved and not relicensed. The vendored `sgb-theme` includes Euclid Circular B fonts. Third parties need their own licence for these fonts.
- **Accessibility:** The generated HTML editions are text-only. They are an alternative to the PDFs. This project does not claim WCAG conformance. See the [accessibility statement](https://github.com/Stadt-Geschichte-Basel/.github/blob/main/ACCESSIBILITY.md).
- **Support:** There is no maintenance or support after the closure date. You may write to <info@stadtgeschichtebasel.ch>. This address should work until the end of 2031. A response is not guaranteed.

## Features

- 📖 **79 chapter editions** across all nine volumes, one self-contained HTML file per chapter
- 🔤 **Typography-driven extraction** — every PDF line is classified by the series' font system (body text, headings, lead paragraphs, sidebar stories, endnotes, pull quotes, captions)
- 🔗 **Linked endnotes** with back-references; footnote markers are distinguished from isotope superscripts like ¹⁴C
- 📑 **Appendix mode** for bibliographies, image credits, registers, and author notes with hanging-indent entries
- 🧹 **Clean text** — de-hyphenation, paragraphs that flow across page breaks and around floated boxes, figure anchors removed
- 🏷️ **Rich metadata** from the OMP API: `citation_*` meta tags, DOI, pages, authors, CC license
- 👥 **Author order from the printed book** — the chapter author line, the volume front matter, the printed contents, or the alphabet
- ✅ **Quality checks** — word-count ratios against the raw PDF text and marker/endnote consistency per chapter
- 🚀 **Idempotent publishing** to Open Monograph Press via its REST API

## Documentation

**📖 [Full Documentation](https://dokumentation.stadtgeschichtebasel.ch/sgb-minimal-html/)**

- [Overview and Quick Start](https://dokumentation.stadtgeschichtebasel.ch/sgb-minimal-html/)
- [Extraction Methodology](https://dokumentation.stadtgeschichtebasel.ch/sgb-minimal-html/methodology.html) — typography rules, author order, publishing, and how to refresh published copies

## Data

- `html/volume-0X/sgb-XX.YY-NNNNNN.html` — the generated chapter editions, named by their DOI suffix (e.g. [`10.21255/sgb-01.01-439115`](https://doi.org/10.21255/sgb-01.01-439115)). They are published on [emono.unibas.ch](https://emono.unibas.ch/stadtgeschichtebasel/) as HTML publication formats alongside the PDFs.
- Zenodo — the community [`stadt-geschichte-basel`](https://zenodo.org/communities/stadt-geschichte-basel/) holds a record for each chapter and volume. The description of a chapter record holds the HTML edition.
- `pdf/dois.txt` — the DOIs of all volumes and chapters. The chapter PDFs themselves are not part of this repository; they are available open access via their DOIs.

The book content is © Stadt.Geschichte.Basel / Christoph Merian Verlag and licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Full bibliographic records: see the [catalog](https://emono.unibas.ch/stadtgeschichtebasel/catalog).

## Installation

This project uses [uv](https://docs.astral.sh/uv/) for dependency management:

```bash
pip install uv
uv sync
```

## Configuration

Create a `.env` file:

```bash
cp example.env .env
```

Edit it with the API token of your emono.unibas.ch user (OMP user profile → API Key):

```env
APIKEY=YOUR_OMP_API_TOKEN
```

## Usage

The `upload` and `upload-pdf` commands need an OMP API token. These commands are historical.

Place the chapter PDFs under `pdf/volume-0X/chapters/` (named by DOI suffix), then:

```bash
# Convert all chapter PDFs to minimal HTML under html/
uv run sgb-html convert

# Convert a single chapter by DOI
uv run sgb-html convert --doi 10.21255/sgb-01.01-439115

# QA report: extraction coverage and footnote consistency per chapter
uv run sgb-html check

# Build a review pack (ledger, lint, page images) in .review/ for one chapter
uv run sgb-html review-pack --doi sgb-08.05-264155

# Flag galleys whose genre differs from the per-volume norm
uv run sgb-html check-genres

# Attach the HTML files to each volume's HTML publication format in OMP
uv run sgb-html upload --dry-run   # print planned API calls first
uv run sgb-html upload             # idempotent; skips already attached files
uv run sgb-html upload --replace   # delete and re-upload existing galleys

# Replace the PDF galleys with metadata-enhanced PDFs (from pdf_dir). Chapter
# PDFs (volume-*/chapters/sgb-0X.0Y-*.pdf) replace their chapter galley;
# full-volume PDFs (volume-*/sgb-0X-*.pdf) replace the monograph galley.
uv run sgb-html upload-pdf --dry-run   # print planned delete/upload/attach calls
uv run sgb-html upload-pdf --replace   # delete and re-upload the PDF galleys
```

## Development

```bash
# Tests (100% coverage required on the core modules)
uv run pytest --cov --cov-fail-under=100

# Lint, format, and type check
uv run ruff check .
uv run ruff format .
uv run ty check

# Docs site
quarto preview
```

## Contributing

This project has no active maintainers. Issues and pull requests are not reviewed. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Citation

Cite the software as in [CITATION.cff](CITATION.cff). The Concept DOI [10.5281/zenodo.24819828](https://doi.org/10.5281/zenodo.24819828) always resolves to the latest version. Use the version DOI of a release to cite one exact state.

Zenodo returns the metadata of the latest version in several formats. Use the Concept DOI record and follow the redirect with `-L`:

```bash
# BibTeX
curl -L -H "Accept: application/x-bibtex" https://zenodo.org/api/records/24819828
# CSL JSON
curl -L -H "Accept: application/vnd.citationstyles.csl+json" https://zenodo.org/api/records/24819828
# DataCite JSON
curl -L -H "Accept: application/vnd.datacite.datacite+json" https://zenodo.org/api/records/24819828
# JSON-LD
curl -L -H "Accept: application/ld+json" https://zenodo.org/api/records/24819828
# Zenodo JSON
curl -L https://zenodo.org/api/records/24819828
```

## License

The repository holds two kinds of material. The licenses apply as follows.

- **Code**: [GNU Affero General Public License v3.0](LICENSE-AGPL.md) (AGPL-3.0-only)
- **Content** (generated HTML editions): [Creative Commons Attribution-NonCommercial 4.0 International](LICENSE-CCBYNC.md), © Stadt.Geschichte.Basel / Christoph Merian Verlag
