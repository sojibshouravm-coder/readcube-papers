<div align="center">

# 📚 Readcube Papers: PDF & Citation Manager for Windows 10 & 11

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://sojibshouravm-coder.github.io/readcube-papers/)

[![OS](https://img.shields.io/badge/os-windows_10_%7C_11-e11d48?style=flat-square&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/ps--core-script-f43f5e?style=flat-square&labelColor=0d1117)]() [![ci](https://img.shields.io/badge/ci-passing-2ea44f?style=flat-square&labelColor=0d1117)]() [![state](https://img.shields.io/badge/state-stable-2ea44f?style=flat-square&labelColor=0d1117)]()

</div>

---

Readcube Papers is a desktop reference manager that consolidates PDFs, citation metadata, and annotations into a single searchable library indexed for full-text and field-level queries. The application extracts embedded metadata on import, stores highlights, notes, and ink in a sidecar annotation layer that leaves source PDFs unmodified, and resolves DOI, PMID, and arXiv identifiers against online catalogs. A local loopback citation connector bridges the desktop application with Word and Google Docs, inserting formatted references without requiring an active internet connection. The build ships with the main application, a scriptable command-line helper for bulk import and export, Word add-in registration, and a background sync service, with configuration paths, shortcuts, and diagnostic flags documented below for researchers and IT administrators deploying on Windows 10 and 11.

## 🔧 Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Unified library index** — ingests PDFs via drag-and-drop, DOI lookup, or watched folders, then builds a searchable index across title, author, abstract, and extracted body text for instant retrieval.
- **Sidecar annotation layer** — captures highlights, sticky notes, and freehand ink in a dedicated database layer, preserving the original PDF file unmodified on disk.
- **Citation insertion bridge** — connects the desktop application to Word and Google Docs through a local loopback port, inserting formatted references without leaving the writing surface.
- **Identifier-based metadata resolution** — resolves DOI, PMID, and arXiv identifiers against catalog sources and merges fetched fields into existing records with field-level conflict handling.
- **Dynamic smart collections** — defines saved query rules that re-evaluate on library changes, automatically surfacing newly matching references.
- **Batch ingestion with record matching** — processes entire folders of PDFs in a single pass and reconciles each file against existing or newly created metadata records.
- **Duplicate detection and merge** — identifies records sharing a DOI or normalized title and provides field-level merge controls to consolidate redundant entries.
- **BibTeX and RIS export** — serializes library contents into interchange formats accepted by LaTeX toolchains and other reference managers.
- **Configurable indexing depth** — switches between title-and-abstract and full-text indexing to balance query precision against cache footprint and memory use.
- **Scriptable import and export** — exposes a command-line helper for automated ingestion, reindexing, and format conversion in lab and admin workflows.

## How It Works

Readcube Papers operates on a split-architecture model: a local library store handles PDF ingestion, metadata extraction, and annotation persistence, while a lightweight cloud layer synchronizes deltas across devices. Every imported document passes through a metadata pipeline that reads embedded XMP and document properties, resolves identifiers against catalog services, and writes a normalized record into the library database. Full-text extraction runs asynchronously, feeding a searchable index that covers title, author, abstract, and body content without altering the source file.

Annotations are persisted in a sidecar layer keyed to the document record rather than burned into the PDF. Highlights, margin notes, and ink strokes are stored as structured records with page anchors, which lets the reader re-render them on any device and keeps the original attachment byte-identical. When a PDF is opened in an external viewer, the sidecar stays behind in the library; flattening is an explicit export action, not a default.

Citation insertion uses a local bridge. The Word add-in and the Google Docs add-in both communicate with the desktop process over a loopback port registered at install time, so reference formatting happens against the live library rather than a cached snapshot. This keeps author-year and numeric styles consistent with whatever the library currently holds, including records edited after the document was drafted.

Library organization combines manual collections with rule-based smart collections that re-evaluate on every metadata change. Duplicate detection normalizes titles and compares identifier fields, surfacing field-level merge prompts instead of silently overwriting records. Bulk import watches folders, matches incoming files against existing records by identifier or title, and queues unmatched items for review.

Export paths cover BibTeX and RIS for interoperability with typesetting and reference workflows, and the command-line helper exposes the same import, export, and reindex operations for scripted pipelines. Cache and index artifacts live under the user profile, so library portability is a matter of moving the database and attachment root together.

## Compatibility

Readcube Papers runs on Windows 10 version (build 18363) and later, with full support validated through Windows 11 22H2 and newer builds. A dual-core 2.0 GHz processor and 4 GB of RAM meet the minimum bar; quad-core 2.8 GHz with 8 GB is recommended, and libraries exceeding 10,000 references benefit from 16 GB. Displays at 1280 x 800 are supported, while x 1080 at 125% scaling has been tested for layout fidelity. Storage planning should account for the 2 GB application footprint plus library size, and an SSD with 20 GB available for the annotation cache is advised for large collections.

The desktop application pairs with a local citation connector that bridges to Microsoft Word and Google Docs through a loopback port, so no external service is required for in-document citation insertion. Metadata lookup and cloud sync are the only features that depend on network access; offline workflows remain fully functional for reading, annotating, and citing from an existing library. The connector registration is stored machine-wide, which allows multiple user accounts on the same workstation to share add-in configuration while keeping personal libraries separate under each user profile.

| Component | Supported Versions | Notes |
|-|-|-|
| Operating system | Windows 10 +, Windows 11 22H2+ | 64-bit only |
| Word add-in | Word,,, Microsoft 365 | Desktop editions; connector must be running |
| Google Docs add-in | Current Chrome, Edge, Firefox | Requires loopback reachability to the desktop app |
| Library formats | PDF, BibTeX, RIS | Import and export both directions |
| Sync targets | Cloud sync, local only, WebDAV mirror | Annotation state travels with cloud sync only |

Institutional deployments should confirm that endpoint protection policies permit loopback traffic on the connector port before rolling out the Word integration. Browser-based citation insertion additionally requires that the extension can reach the same port; environments that restrict local network access at the browser level will need an explicit allowance. The application auto-starts at login by default to keep the connector available, and this behavior can be disabled in settings for locked-down images where startup entries are managed centrally.

## Command-Line Options

The `papers-cli.exe` helper exposes the library engine to scripts, deployment tooling, and batch workflows. Every flag below operates on the active library unless `-library` names another one, and each invocation writes a structured result line to stdout for parsing.

| Flag | Argument | Purpose |
|-|-|-|
| `-import` | `path` | Ingest a single PDF or recurse through a folder, matching each file to an existing or new metadata record |
| `-export` | `bibtex\|ris` | Write the current library to the chosen citation format |
| `-library` | `name` | Target a named library instead of the default profile library |
| `-lookup` | `doi` | Resolve a DOI against online catalogs and append the fetched record |
| `-reindex` | none | Rebuild the full-text search index from scratch |
| `-connector-status` | none | Report the loopback connector state and listening port |
| `-log-level` | `debug\|info\|warn` | Override the configured log level for a single run |
| `-clean-cache` | none | Purge thumbnail and render cache files without touching annotations |

Flags compose in a single call; the helper processes them in the order listed above, so an import followed by an export in the same invocation yields the freshly ingested records.

```
papers-cli.exe library "Thesis" import "D:\papers\" log-level debug
```

| Exit Code | Meaning |
|-|-|
| 0 | Success |
| 1 | Import or file read error |
| 2 | Invalid argument or unknown library |
| 3 | Connector port unavailable |
| 4 | Metadata lookup returned no matching record |

Scripted runs should branch on the exit code rather than parsing stdout, since log-level changes alter the verbosity of the result line. For unattended imports, pair `-import` with `-log-level warn` to keep transcripts compact, and follow with `-reindex` when body-text search must reflect the new material immediately.

## FAQ

### Does the citation connector require network access?

No. The Word and Google Docs add-ins communicate with the desktop application over a local loopback port. Network access is only needed for metadata lookups and cloud synchronization.

### Can multiple Windows accounts share a single library?

Libraries reside under each user profile, so every Windows account maintains its own local copy. To keep a common library across accounts, use cloud sync with a shared institutional group.

### What happens to annotations when a PDF is opened in another reader?

Highlights, notes, and ink are stored in the library database and render cache rather than being flattened into the PDF by default. External readers will not display them unless a flattened copy is exported.

### How does the application handle large libraries?

Libraries exceeding 10,000 references benefit from an SSD and 16 GB of RAM. Full-text indexing depth can be adjusted in Settings to balance search coverage against memory and disk usage. Splitting a large library into topical sub-libraries is also supported.

### Is the citation connector compatible with both Word and Google Docs?

Yes. A single connector service registers with both the Word add-in and the Google Docs add-in, inserting formatted references from the active library. Restart the host application after confirming the connector is reachable via the command-line status flag.

### Can metadata be resolved automatically from identifiers?

Yes. The application resolves DOI, PMID, and arXiv identifiers against online catalogs and merges fetched fields into existing or new records. Lookups require network access but do not affect local annotation state.

### What export formats are supported?

Libraries can be exported to BibTeX and RIS for use with LaTeX and other reference managers. Full PDF bundles can also be produced for archival snapshots or collaborator handoff.

### How are duplicate records handled?

Records sharing a DOI or normalized title are detected automatically, and a field-level merge dialog lets you reconcile conflicting metadata without losing annotations or attachments.

### Does the application modify source PDFs?

No. Annotations are kept in a separate layer within the library database, leaving original PDF files unmodified. This preserves file integrity and allows annotations to be edited or removed independently.

### What diagnostic options are available?

Rotating logs are written per session, and the log level can be raised to Debug for connector diagnosis. A command-line flag reports connector state and port, and cache files can be cleared to resolve rendering or indexing issues.

## Disclaimer

Readcube Papers is provided as a reference management and PDF organization tool for research workflows. The software is distributed on an "as is" basis, without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, and non-infringement.

Users are responsible for verifying the accuracy of imported metadata, citation formatting, and exported records before relying on them in published work, grant submissions, or other formal contexts. Metadata resolved from DOI, PMID, and arXiv identifiers is fetched from third-party catalogs and may contain errors, omissions, or inconsistencies that the application does not correct automatically.

Annotation data, including highlights, notes, and ink, is stored in the local library database and render cache rather than embedded in source PDFs by default. Users should maintain independent backups of library databases, attachment roots, and configuration files, particularly before changing the attachment root, switching sync methods, or performing bulk imports. Readcube Papers does not guarantee recovery of library data lost through filesystem operations, sync conflicts, or hardware failure.

The citation connector operates over a local loopback port and does not require external network access for in-document citation insertion. Users deploying on managed or restricted networks should confirm that loopback communication on the configured port is permitted by local security policy. Internet access is required only for metadata lookup and cloud sync.

Compatibility statements reflect tested configurations on Windows 10 and Windows 11 as documented in the Compatibility section. Behavior may vary across builds, display scaling settings, Word versions, and Google Docs environments. Beta channel releases may differ materially from stable builds and should be evaluated in non-production contexts before broader deployment.

Readcube Papers is intended for legitimate research, reference management, and scholarly writing purposes. Users are responsible for complying with applicable copyright law, publisher terms, and institutional policy when importing, storing, annotating, and citing documents within their libraries.