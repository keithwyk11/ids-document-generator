# IDS Document Generator — How It Works and Version History

A standalone browser-based **IDS Document Generator** for BIM/IFC information delivery specifications. It lets a BIM manager or BIM/Revit practitioner define buildingSMART IDS requirements through a visual form and table, import from or export to IDS XML/XLSX/editable HTML, paste JSON, and optionally generate or explain requirements via Google Gemini. It solves the problem of hand-authoring IDS XML for model checking and BIM deliverables by providing a structured editor with entity/property constraints, classifications, value constraints, import/export, and AI-assisted generation.

## How it works

- **Purpose and problem:** Creating valid buildingSMART IDS XML documents manually is repetitive and error-prone. This tool provides a visual, editable requirement list/table and serialises the structured data into `.ids`, `.xlsx`, or self-saving `.html`.
- **Inputs:** Document metadata (title, subtitle, version, author, date); requirement fields (specification name/description, IFC entity, predefined type, property set, property name, data type, measure, unit, URI, cardinality, classifications, value constraints); uploaded `.ids`/`.html` files; uploaded `.xlsx`; pasted requirement JSON or JSON array; a Google Gemini prompt and optional API key.
- **Key operations:** The code uses browser DOM APIs (`document`, `DOMParser`, `FileReader`, `Blob`, `URL`, `localStorage`, `document.execCommand`), Tailwind CSS CDN, Google Fonts, **SheetJS `XLSX`** for `.xlsx`, and the Google Generative Language API via `fetch` to `generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent`. Key internal functions include `initializeFromStoredData()`, `renderRequirementsList()`, `renderTable()`, `addRequirement()`, `deleteRequirement()`, `duplicateRequirement()`, `selectRequirement()`, `saveRequirementDetails()`, `renderDynamicValueInputs()`, `callGeminiAPI()`, `callGeminiAPIForExplanation()`, the `exportIdsBtn` handler, XLSX upload/export handlers, sorting/search, history/undo, and the global `IDS_REQUIREMENT_SCHEMA`.
- **Workflow:**
  1. Load the HTML tool; saved data is restored from the hidden `#ids-data-storage` field or localStorage.
  2. Enter document metadata in the IDS Document Details section.
  3. Add requirements manually or generate them from a Gemini prompt.
  4. Edit selected requirements in the individual editor, or edit/search/sort rows in the table view.
  5. Import existing data from `.ids`, self-saved `.html`, `.xlsx`, or pasted JSON.
  6. Save as editable HTML, export `.ids` XML, export `.xlsx`, or copy requirements JSON.
- **Outputs:** Editable HTML with embedded state; `.ids` XML with `ids:specification`, `ids:applicability`, `ids:entity`, `ids:requirements`, `ids:property`, and `ids:value` structures; XLSX requirement table; clipboard JSON; Gemini-generated requirement JSON preview.

## Version history

### v1

- **Development focus:** Initial release based on what it contains.
- **Improvements:** Basic single-file HTML editor with sidebar requirement list, add requirement button, fixed fields for entity/property set/property name/allowable values/accepts regex, and save/export IDS HTML/XML.
- **Bugs fixed:** None shown in evidence.

### v2

- **Development focus:** Sidebar usability and clipboard feedback.
- **Improvements:** Added draggable sidebar resizer, message box, copy-all requirements button, per-requirement copy button, and richer visible requirement titles.
- **Bugs fixed:** None shown in evidence.

### v3

- **Development focus:** Collapsible grouped sidebar.
- **Improvements:** Added entity/property-set collapsible panels, arrow icons, `escapeHtml()` helper, and grouped requirement rendering.
- **Bugs fixed:** None shown in evidence.

### v4

- **Development focus:** Simplified sidebar labels.
- **Improvements:** Changed requirement title display to property name and allowable values, removing entity/property-set prefix from the item label.
- **Bugs fixed:** None shown in evidence.

### v5

- **Development focus:** JSON paste import.
- **Improvements:** Added paste JSON textarea/button and `parseAndAddPastedRequirement()`.
- **Bugs fixed:** None shown in evidence.

### v6

- **Development focus:** Import existing IDS XML.
- **Improvements:** Added upload button/input for `.ids,.xml`, `handleIdsUpload()` using `FileReader`/`DOMParser`, and parsing of `specification`, `applicability`, `entity`, and `requirements > property`.
- **Bugs fixed:** None shown in evidence.

### v7

- **Development focus:** Custom specification/property XML data and HTML state reload.
- **Improvements:** Added custom spec/property attribute and element UI, custom data parsing/export, and uploaded saved-HTML support.
- **Bugs fixed:** None shown in evidence.

### v8

- **Development focus:** Custom field robustness.
- **Improvements:** Added guards for missing custom objects/arrays, improved custom attribute rename handling, and treated `dataType` as a custom property element during XML import.
- **Bugs fixed:** Fixed null/undefined risk when adding or renaming custom attributes/elements.

### v9

- **Development focus:** Richer IDS requirement editing.
- **Improvements:** Restructured the editor into specification metadata, applicability details, property details, classifications, and value constraints; added data type/measure/unit, min/max occurs, classification inputs, and value-type dynamic inputs.
- **Bugs fixed:** None shown in evidence.

### v10

- **Development focus:** Simplified value constraint input.
- **Improvements:** Replaced multiple value-type editors with a common `allowable-value-input-common` textarea.
- **Bugs fixed:** None shown in evidence.

### v11

- **Development focus:** Auto-generated descriptions.
- **Improvements:** Added `generateDynamicDescription()`, manual-edit tracking, automatic description population, and sidebar tooltip from description.
- **Bugs fixed:** None shown in evidence.

### v12

- **Development focus:** Paste multiple requirements.
- **Improvements:** Paste handler now accepts a JSON array or a single object and adds all parsed requirements.
- **Bugs fixed:** None shown in evidence.

### v13

- **Development focus:** Table view.
- **Improvements:** Added table view section, view toggle button, `currentView` state, and grouped table rows.
- **Bugs fixed:** None shown in evidence.

### v14

- **Development focus:** Editable/sortable table.
- **Improvements:** Added sortable columns, inline editable cells, add-requirement button in table, edit/delete actions, and table cell input handling.
- **Bugs fixed:** None shown in evidence.

### v15

- **Development focus:** XLSX import/export.
- **Improvements:** Loaded SheetJS, added XLSX upload/export buttons and handlers, and mapped XLSX columns to internal requirements.
- **Bugs fixed:** None shown in evidence.

### v16

- **Development focus:** Default table view and collapse controls.
- **Improvements:** Changed default `currentView` to `'table'`, added Toggle All Requirements button, and made collapse states default collapsed.
- **Bugs fixed:** None shown in evidence.

### v17

- **Development focus:** Major refactor toward localStorage and separate XML upload.
- **Improvements:** Added separate XML upload button, changed generated IDs to `req-N`, added `saveData()`/`loadData()` with localStorage, and added/reworked table/editor rendering and generic XML `<Check>` parsing.
- **Bugs fixed:** None shown in evidence.

### v18

- **Development focus:** Reconsolidation after the v17 refactor.
- **Improvements:** Removed separate generic XML upload button, restored earlier editor/table implementation, and added a footer.
- **Bugs fixed:** None shown in evidence.

### v19

- **Development focus:** Document metadata and XML/custom data expansion.
- **Improvements:** Added version/author/date fields, spec identifier, property URI/cardinality, custom spec/property data sections, separate XML upload button, and generic XML import.
- **Bugs fixed:** None shown in evidence.

### v20

- **Development focus:** localStorage-based persistence and generated descriptions.
- **Improvements:** Added `saveData()`/`loadData()`, `generateDescriptionForRequirement()`, XLSX export, and IDS/XML upload handlers.
- **Bugs fixed:** None shown in evidence.

### v21

- **Development focus:** Undo, clear, confirmation modal, and grouped table.
- **Improvements:** Added Clear All Requirements, Undo Last Change, confirmation modal, `lastSavedIdsData`, and grouped table headers.
- **Bugs fixed:** None shown in evidence.

### v22

- **Development focus:** Global document `idsData.info` model.
- **Improvements:** Moved document metadata into `idsData.info`, added global info custom attributes/elements, and removed requirement-level custom spec/property data sections.
- **Bugs fixed:** None shown in evidence.

### v23

- **Development focus:** Namespace-aware IDS XML import.
- **Improvements:** Replaced selector-based import with `getElementsByTagNameNS` for the buildingSMART IDS namespace.
- **Bugs fixed:** Fixed parsing of prefixed IDS XML.

### v24

- **Development focus:** Root element namespace detection.
- **Improvements:** Added prefixed/unprefixed root detection and fallback for `ids:ids`.
- **Bugs fixed:** None shown in evidence, though nearby export-tag wording changed.

### v25

- **Development focus:** XML import text fallback and small CSS fix.
- **Improvements:** Added text-content fallback for entity/property/value elements and initialised `entityPredefinedType`.
- **Bugs fixed:** Fixed malformed CSS scrollbar-track rule.

### v26

- **Development focus:** Value extraction cleanup.
- **Improvements:** Added `getElementValue()` helper, simplified namespace determination, and used the helper across IDS XML import.
- **Bugs fixed:** Fixed XML export closing-tag bug from earlier evidence.

### v27

- **Development focus:** XML namespace debugging.
- **Improvements:** Added console diagnostics for root tag/namespace and more informative error messages.
- **Bugs fixed:** None shown in evidence.

### v28_from_v19

- **Development focus:** Restore/merge of the v19-lineage UI and features.
- **Improvements:** Restored/retained XML upload, custom spec/property data sections, footer, clear/undo controls, and related editor/table structures.
- **Bugs fixed:** None shown in evidence.

### v29

- **Development focus:** Running ID column in table.
- **Improvements:** Changed ID column to a 1-based running number and added `runningId` sorting handling.
- **Bugs fixed:** None shown in evidence.

### v30

- **Development focus:** Specification name and classification systems.
- **Improvements:** Added `spec.name` UI/table field, classification value+system fields, and matching XLSX/XML mapping.
- **Bugs fixed:** None shown in evidence.

### v31

- **Development focus:** Table search and classification display.
- **Improvements:** Added search input, `highlightText()`, tooltips, and applicability/property classification columns.
- **Bugs fixed:** None shown in evidence.

### v32

- **Development focus:** Nested IDS classification export/import.
- **Improvements:** Changed classification export/import to nested `ids:value`/`ids:system` simple values and ensured fallback XML `newRequirements` is defined.
- **Bugs fixed:** Fixed classification XML shape.

### v33_AI Prompt

- **Development focus:** Gemini AI generation.
- **Improvements:** Added Gemini prompt panel, loading spinner, error area, `callGeminiAPI()`, JSON preview, field highlighting, and generated requirements insertion.
- **Bugs fixed:** None shown in evidence.

### v34_AI PromptwAPI

- **Development focus:** API key handling.
- **Improvements:** Added Google API key input with unlock password and a default key slot; requests now use the entered/default key. (Key values are redacted in this archive.)
- **Bugs fixed:** None shown in evidence.

### v35_bugfix

- **Development focus:** Gemini schema fix.
- **Improvements:** Removed `additionalProperties: false` from schema objects.
- **Bugs fixed:** Fixed overly strict Gemini response schema.

### v36_Improved AI prompt

- **Development focus:** Better AI prompt and explanations.
- **Improvements:** Moved schema to global `IDS_REQUIREMENT_SCHEMA`, improved Gemini output wrapping, expanded prompt guidance, and added `callGeminiAPIForExplanation()`.
- **Bugs fixed:** None shown in evidence.

### v37_RemoveUploadXML

- **Development focus:** Simplify import and editor.
- **Improvements:** Removed XML upload button/parser and custom spec/property data sections; accepted `.ids,.html` for IDS upload; supported pasted JSON arrays; copied requirements only.
- **Bugs fixed:** Fixed wrong API key input reference (`googleApiKey.type` to `googleApiKeyInput.type`).

### v38_ImproveMultipleReqprompt

- **Development focus:** AI multi-requirement generation and duplication.
- **Improvements:** Prompt now explicitly instructs multipart requirement generation; added duplicated-requirement action; deep-copied new requirements; auto-populated new document defaults.
- **Bugs fixed:** None shown in evidence.

### v39_ImproveMultipleReqprompt2

- **Development focus:** Optional-chaining and type safety.
- **Improvements:** Made search/table/export/XLSX/XML access safer with optional chaining and string normalisation; corrected SheetJS access.
- **Bugs fixed:** Fixed issues from undefined/non-string fields and SheetJS sheet access.

### v40_specnamebugfix

- **Development focus:** Import specification attributes.
- **Improvements:** Parsed `<specification>` attributes directly into `spec`, added safe access in grouping/collapse, and removed duplicate `specIfcVersionInput` listener.
- **Bugs fixed:** Fixed missing specification fields after IDS XML import.

### v41_SplitEntityPrompt

- **Development focus:** AI splitting for same property/entity scenarios.
- **Improvements:** Added prompt examples for multiple properties per entity and multiple entities per property; prevented auto-population when loading existing files.
- **Bugs fixed:** None shown in evidence.

### v42_Bugfix_ExportUpload

- **Development focus:** Export/import fixes.
- **Improvements:** Table column renamed to Value Constraint and displayed JSON; XLSX stored full value constraint JSON.
- **Bugs fixed:** Fixed malformed `ids:value` closing tag and XLSX value constraint handling.

### v43_Bugfix_XLSXUpload

- **Development focus:** Fix XLSX upload.
- **Improvements:** XLSX upload now uses `XLSX.utils.sheet_to_json(worksheet)` object mode, clears/replaces existing requirements, and reads document metadata from the first row. Gemini panel UI text updated.
- **Bugs fixed:** Fixed XLSX upload parsing.
