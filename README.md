<p align="center">
  <img src="./crOffice.svg" width="112" height="112" alt="crOffice application icon">
</p>

# crOffice

**crOffice is a free desktop suite for Word, Excel, PowerPoint, and Markdown files.** Open a report beside its spreadsheet, check the figures, and update your presentation in the same window. All four editors work offline. The optional **Edit with Codex** panel can help you revise text and analyze data.

crOffice pairs a native Office Open XML engine with **Chromium Views**. It uses **Mojo** to send work such as filtering a large spreadsheet or rendering slide previews to local processes, so the editor can keep handling input while those jobs run.

The current desktop build runs on **Linux**. You can exchange DOCX, XLSX, and PPTX files with colleagues using Microsoft Office on **Windows and macOS** without converting the files.

[Browse releases](https://github.com/libcr/crOffice/releases) · [Screenshots](#screenshots) · [Get started](#get-started) · [Office compatibility](#compatibility-with-microsoft-office) · [Chromium desktop](#built-on-chromium) · [Mojo and Mojom](#mojo-and-mojom) · [Edit with Codex](#edit-with-codex) · [Visit libcr](https://libcr.github.io/)

## Four editors, one workspace

| Editor | File types | What you can do |
| --- | --- | --- |
| **Writer** | Word (`.docx`) | Navigate by heading or page, edit tables and charts, set different headers and footers, track changes, and reply to comments. |
| **Grid** | Excel (`.xlsx`) | Filter rows by value or date, calculate totals across worksheets, apply conditional formatting, and chart a selected range. |
| **Slide** | PowerPoint (`.pptx`) | Drag thumbnails to reorder slides, align and rotate objects, preview animations, and start a slide show from the current slide. |
| **Markdown** | `.md`, `.markdown`, `.mdown`, `.mkd` | Switch between **Visual** and **Source** views. Edit tables directly in the document and view images, equations, Mermaid diagrams, and syntax-highlighted code. |

## Screenshots

Select a screenshot to view it at full size.

<table>
  <tr>
    <td width="50%" align="center">
      <strong>Slide · PowerPoint (.pptx)</strong><br>
      <a href="./screenshots/slide-pptx.png"><img src="./screenshots/slide-pptx.png" alt="Slide showing a two-column comparison with slide thumbnails on the left"></a>
    </td>
    <td width="50%" align="center">
      <strong>Writer · Word (.docx)</strong><br>
      <a href="./screenshots/writer-docx.png"><img src="./screenshots/writer-docx.png" alt="Writer showing the title page of a Chinese thesis with a preview of a workbook in another tab"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <strong>Grid · Excel (.xlsx)</strong><br>
      <a href="./screenshots/grid-xlsx.png"><img src="./screenshots/grid-xlsx.png" alt="Grid showing university admissions data with frozen column headings above row 1038"></a>
    </td>
    <td width="50%" align="center">
      <strong>Markdown (.md)</strong><br>
      <a href="./screenshots/markdown-md.png"><img src="./screenshots/markdown-md.png" alt="Markdown editor showing calculus notes with a heading outline and highlighted search matches"></a>
    </td>
  </tr>
</table>

## Compatibility with Microsoft Office

crOffice reads and writes **Office Open XML (OOXML)** directly. Its native C++ engine implements key parts of [ECMA-376](https://ecma-international.org/publications-and-standards/standards/ecma-376/) and recognizes the core XML namespaces of both **Strict** and **Transitional** OOXML across all three Office formats.

[Microsoft’s official implementation notes for ISO/IEC 29500 (MS-OI29500)](https://learn.microsoft.com/en-us/openspecs/office_standards/ms-oi29500/) explain how Office interprets and extends the standard. crOffice uses those rules for details such as font selection in Word and [cell references in Excel](https://learn.microsoft.com/en-us/openspecs/office_standards/ms-oi29500/044c2ba4-098b-4b15-b960-3f7f972665df). It also supports selected Microsoft extensions for comments and slide organization.

### Word documents

Writer combines paragraph styles, character styles, and formatting applied to individual words. In a bilingual report, it uses [Word’s font selection rules](https://learn.microsoft.com/en-us/openspecs/office_standards/ms-oi29500/aef3c9a6-5d6c-434b-90b7-85e761fd8e62) to display English and Chinese in their respective fonts, even within one sentence.

Sections can have their own margins, headers, footers, and page numbering. When you turn on **Track Changes**, colleagues can review your text edits in Word. Writer also uses [Microsoft’s comment extension (MS-DOCX)](https://learn.microsoft.com/en-us/openspecs/office_standards/ms-docx/9660dacc-2ceb-4352-87d2-42ba1184f522) to keep replies attached to the original comment.

### Excel workbooks

Grid reads both Excel date systems (1900 and 1904), so dates are interpreted according to the workbook’s settings. You can fill unlocked cells on a protected sheet, choose values from lists on another sheet, and press **F9** to recalculate supported formulas in manual mode.

Excel can store a repeated label once and share it across many cells. Grid understands this [shared string table](https://learn.microsoft.com/en-us/office/open-xml/spreadsheet/working-with-the-shared-string-table), so changing “Pending” to “Paid” in one row leaves the other rows alone. It also reads [Excel’s threaded comments (MS-XLSX)](https://learn.microsoft.com/en-us/openspecs/office_standards/ms-xlsx/42f9b03d-9662-4204-9783-dbeb324a691c) so you can follow a discussion in the cell it belongs to.

### PowerPoint presentations

Slide can inherit a title’s position, font, and color from the presentation’s [slide layout](https://learn.microsoft.com/en-us/office/open-xml/presentation/working-with-slide-layouts), master, and theme. This helps your edits match the rest of the presentation.

Slide also reads [PowerPoint sections (MS-PPTX)](https://learn.microsoft.com/en-us/openspecs/office_standards/ms-pptx/5bb610d5-ced8-44ed-a4b6-cd3d5f938906), including their names and the slides in each group. Embedded fonts in both PPTX and DOCX files help keep text spacing and line breaks consistent across computers.

### What happens when you save

An Office file is a package of related parts. crOffice uses the **Open Packaging Conventions** in ECMA-376 Part 2 to follow the links between them, such as those connecting a slide to its layout and pictures.

- **Preserve untouched content.** crOffice rewrites only the affected parts. When you correct a slide title, for example, it copies the original pictures without re-encoding them.
- **Check before replacing.** crOffice writes a temporary file, reopens it for validation, and checks whether the original has changed on disk. If it detects a conflict, it stops before overwriting the other version.
- **Protect signatures.** Digitally signed Office files open in read-only mode.

Support varies by feature. Some advanced Office content is read-only, and complex layouts can differ between applications. Check page breaks and slide layouts before printing or presenting.

## Built on Chromium

crOffice uses **Chromium Views** and **libcr** to give all four editors a common set of native desktop controls. Tabs, split views, menus, and keyboard shortcuts work in the same window. You can open local files without launching a browser.

- **Keep working as files load.** crOffice handles file reads and writes in the background so you can switch tabs and work in another document.
- **Scroll through long reports.** Writer prioritizes visible pages and prepares nearby pages as you scroll. You can scroll back to check a reference without losing your text selection.
- **Keep headings in view.** Grid draws frozen and scrolling panes on separate layers. It keeps nearby cells ready to display so a short scroll can move a layer without redrawing every cell.
- **Graphics acceleration when available.** Skia draws text and graphics. Chromium’s Viz compositor combines layers using the GPU when available and falls back to software rendering when needed.

### Mojo and Mojom

Suppose you filter a large worksheet by region, then add another region to the filter. Grid can reuse the calculation worker’s cached copy of the unchanged column. Grid sends the updated criteria with a key for that copy, and the worker returns compact bit masks indicating which rows to hide.

**Mojom** defines the interfaces and message types. Chromium generates C++ bindings from the `.mojom` files at build time. **Mojo** carries requests and replies between processes at runtime.

The main process owns the open documents and the UI. It launches workers from the same crOffice executable as needed and shares them across tabs. Each worker accepts only the operations assigned to its role.

| Worker role | Examples of work it handles |
| --- | --- |
| `document-service` | Check Office archives, read XML parts, decode Excel shared strings, and match fonts. |
| `layout-service` | Identify possible line breaks and plan table widths in Writer, calculate AutoFit sizes in Grid, and prepare shape positions in Slide. |
| `render-service` | Decode images, rasterize SVGs, and draw slide thumbnails and document history previews. |
| `typeset-service` | Render equations and Mermaid diagrams for Markdown. |
| `syntax-service` | Parse Markdown fragments, highlight code with Tree-sitter, and search document text. |
| `calculation-service` | Filter and sort rows, summarize selections, and evaluate batches of supported formulas. |
| `output-service` | Compress changed Office parts, validate saved copies, render print pages, and stream PDF output. |
| `script-service` | Run Codex editing scripts in V8 against a draft or snapshot. |

The `OfficeWorker` interface in `mojom/office_worker.mojom` defines four calls. `Execute` submits a `Work` request and returns a `WorkResult` asynchronously. The editor can raise a job’s priority with `Promote`, request cancellation with `Cancel`, and free session resources with `Release`.

- **Prioritize what’s visible.** When you switch tabs, a queued preview can move up in priority without starting a duplicate job. As you type in Find, a newer query can cancel an older one for the same document.
- **Limit data transfers.** Workers can read large inputs through read-only file handles or shared memory. PDF bytes flow back through a bounded Mojo data pipe, so the main process can write the file as chunks arrive.
- **Recover from interruptions.** If a worker disconnects, crOffice can restart it and retry eligible read-only jobs once. This retry policy excludes editing scripts and file writes.
- **Avoid unnecessary process overhead.** For operations such as line breaking and formula evaluation, crOffice weighs the size of the job and recent communication costs. Small jobs can stay in the main process.

## Get started

Choose a document type on the start page, or search recent files by name and filter them by format. Switch between a list and a grid of document previews.

To compare two files, open them in separate tabs and drag one tab to an edge of the window. Drop it when the split preview appears. Drag the divider to give either document more room.

To reopen your tabs and split views, enable **Restore open documents and split views on startup** in **Settings → General**. It’s off by default. Under **Document loading**, choose **On demand** to load tabs as you open them, **Balanced** to preload a limited set based on available memory, or **Load all** to preload the whole workspace.

If a Word, Excel, or PowerPoint file looks different on this computer, open **Info → Fonts used**. You can identify missing fonts and install them from local font files.

For Markdown, switch between **Visual** and **Source** to check how a formatted table or code block is written. The editor maps visual edits back to the underlying plain text and uses Tree-sitter to highlight code.

If `crOffice` is on your `PATH`, you can also open several files from the terminal.

```sh
crOffice report.docx budget.xlsx briefing.pptx notes.md
```

## Edit with Codex

Install the Codex CLI, sign in, and make sure crOffice can find `codex` on your `PATH` or at `~/.local/bin/codex`. Open a document and choose **Edit with Codex** in the status bar.

- Type `@` to reference another open document. Codex can read a snapshot of that document while you edit the active one.
- Type `#` to pick a specific object or block in the current document.
- Select text or cells before sending a request to narrow the edit to that selection.

For example, open a report and a workbook side by side. In the report’s Codex panel, type `@`, choose the workbook, and ask “Summarize quarterly sales by region and insert a table at the cursor.”

crOffice connects to the local Codex CLI through its app-server. By default, a local worker runs the proposed JavaScript in Chromium’s **V8** engine.

- For **Word, Excel, and PowerPoint**, each script gets a dedicated Mojo connection to `ScriptHost`. The host applies document operations to a private draft.
- For **Markdown**, the worker receives a snapshot of the source and returns text edits. The editor checks the ranges for invalid boundaries and overlaps.

crOffice checks the document version before applying the edits. If the script fails, crOffice discards the batch. You can undo a successful batch in one step. Press **Ctrl+S** to save it.

**Privacy.** Codex requests can include document content. Codex can also search the web and run local commands in a read-only sandbox. Use offline editing for material you do not want to share with an AI service.
