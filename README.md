# IDS Document Generator

![IDS Document Generator](social-preview.png)

A standalone, browser-based editor for buildingSMART IDS (Information Delivery Specification) documents. Define IDS requirements through a visual form and table instead of hand-writing XML, then export to IDS XML, XLSX, or a self-saving HTML file.

![Screenshot](screenshot.png)

## The problem

Creating valid buildingSMART IDS XML by hand is repetitive and error-prone: every specification needs the right applicability (entity, predefined type, classifications) and requirements (property set, property name, data type, value constraints) expressed in exact XML structure. This tool provides a structured editor with import/export so BIM managers and model auditors can author, reuse, and share IDS documents without a BIM authoring application.

## How it works

- Enter document metadata (title, version, author, date), then add requirements in the sidebar editor or the table view: specification name, IFC entity, predefined type, property set, property name, data type, measure, unit, cardinality, classifications, and value constraints (string, pattern, enumeration, or bounded decimal).
- Import existing data from `.ids` XML, a self-saved `.html` state file, an `.xlsx` requirement table, or pasted requirement JSON.
- Export as `.ids` XML in the buildingSMART IDS 1.0 structure, as an `.xlsx` requirement table, as clipboard JSON, or save the whole tool as an editable HTML file with your data embedded.
- Optional Gemini assistance (from v33): generate requirements from a natural-language prompt, or ask for an explanation of a requirement. This requires your own Google Gemini API key — see below.

## Worked example

[`example.ids.xml`](example.ids.xml) is a small, synthetic IDS file in exactly the structure this tool exports — two specifications over generic building elements (a wall fire-rating enumeration and a door operation-type value). Open it in the tool via the `.ids` upload to see how requirements appear in the editor, or read it as a reference for the exported format. It contains no project data.

## How to use

Open `IDS Document Generator v43_Bugfix_XLSXUpload.html` in a browser — no installation or server is needed.

**API key:** the Gemini features need your own Google Gemini API key. The key field ships locked: the `API_KEY_UNLOCK_PASSWORD` constant in the file is a placeholder (`[REDACTED-SECRET]`), not a real password — set it to your own value in the file, then use it to unlock the key input and enter your key. Everything except the AI generation/explanation works without a key.

## Version

This is v43, the current version, after 43 versions of iteration. The full "how it works" record and per-version history are in [CHANGELOG.md](CHANGELOG.md).

---

© Keith Wong. All rights reserved. Published for viewing only — for use or licensing, contact The BIM Catalyst.
