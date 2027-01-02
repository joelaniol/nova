# `nova.print`

> **Prints a tab, a PDF or an image on a printer installed in Windows, without a Windows dialog.**

* **User Guide:** [Printing](../../../user-guide/agents/printing.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Available from 1.0.0-alpha.26.**

`nova.print` prints a web page, the PDF a tab shows, a PDF file or an image on any printer set up in Windows, from an office printer to a label printer. Say what with exactly one of `targetId`, `path`, `items` and `blankSheets`, and where with `printer`. Windows' default printer is never taken by itself when there are several.

Everything keeps its real size as long as what is on the page fits on the paper. A label alone on an A4 page therefore comes out on a small label as large as it is. `preview=true` returns the sheet as a picture and uses no paper.

The user decides per printer: this job, this session, always, or never. A released printer prints without a question up to the number of sheets per hour the user has set.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | No | — | — | The tab to print, from nova.tabs. There is no default: without it Nova needs 'path'. A web page is laid out for the paper with 10 mm of white around it (less on a label); a page that sets its own size (CSS @page) keeps it. A tab that shows a PDF prints the PDF itself. |
| `path` | `string` | No | — | — | Absolute path of a PDF or an image (PNG, JPEG, WebP, BMP, GIF, TIFF). Files Nova downloaded or wrote are readable directly; any other place needs the user's 'Allow local files' setting. A text file, an SVG or a local HTML page: open it in a tab (file:///...) and print that. Word or Excel: save it as a PDF first. |
| `items` | `array` of `object` | No | — | 1–20 items | Several files as one job, in this order: one preview, one question to the user, one entry in the printer's queue. When something speaks against one of them, nothing is printed, and the message names the item. The same file may come more than once. pages, region, regions and rotate of the call hold for every item that does not say its own; everything else holds for the whole job. |
| `blankSheets` | `integer` | No | — | 1–50 | So many empty labels or sheets instead of a document, for example to cover something. |
| `printer` | `string` | No | — | ≤ 256 characters | The printer's name from nova.printers\_list, or a part of it that only one printer has. May be left out only when there is just one: Windows' default printer is never taken by itself. |
| `preview` | `boolean` | No | `false` | — | Return a picture of the first sheets, exactly as they would come out, and print nothing. No question to the user. |
| `pages` | `string` | No | — | ≤ 500 characters | Pages to print, in this order: '1', '2-4,7', or backwards '7-1'. A page named twice comes out twice. Default: all. |
| `copies` | `integer` | No | `1` | 1–100 | Number of copies to print. |
| `paper` | `string` | No | — | ≤ 128 characters | A paper name from nova.printers\_list(printer=...), A3 to A7, Letter, Legal, or a size like '100x150 mm' or '4x6 in' (on a roll also any other length). Default: the paper set for the printer in Windows. |
| `orientation` | `string` | No | `"auto"` | `auto`, `portrait`, `landscape` | How the sheet is read. auto turns a page only when it comes out larger that way. |
| `scaling` | `string` | No | `"auto"` | `auto`, `fit`, `actual` | auto: the real size whenever everything on the page fits, otherwise as large as possible. fit: fill the paper, also enlarged. actual: the real size in the middle of the sheet in any case. |
| `minScale` | `number` | No | — | 0.05–1 | The smallest size a page may come out at; 1 is its real size. A smaller one is not printed (too\_small). Default 0.9 for documents, no limit for images and for scaling='fit'. Take 1 for a label whose codes must keep their size. |
| `region` | `object` | No | — | — | Print only this part of every page, measured from its top left - for example the label on an A4 page. When a page that comes out smaller has crop marks, the answer names the part between them (pages\[\].betweenCropMarks). In millimetres, or with unit='fraction' in parts of the page from 0 to 1. |
| `region.x` | `number` | Yes | — | ≥ 0 | Left edge from the page's left side, in 'unit'. |
| `region.y` | `number` | Yes | — | ≥ 0 | Top edge from the page's top, in 'unit'. |
| `region.width` | `number` | Yes | — | — | Width of the region, in 'unit'. |
| `region.height` | `number` | Yes | — | — | Height of the region, in 'unit'. |
| `region.unit` | `string` | No | `"mm"` | `mm`, `fraction` | Measurement unit: 'mm' (millimetres) or 'fraction' (0 to 1 of the page). |
| `regions` | `array` of `object` | No | — | 1–20 items | Instead of region: several parts of every page, each on a sheet of its own, in this order - for example the four labels on one A4 page. |
| `rotate` | `integer` | No | `0` | `0`, `90`, `180`, `270` | Turn what is printed by so many degrees clockwise, compared with the preview without it. 180: the other end comes out first, for a label that would stick upside down. 90 and 270 lay it across the sheet, where it may have less room. |
| `trimBorders` | `boolean` | No | `false` | — | Leave out the blank borders of each page, so that what is on it can come out larger. |
| `color` | `boolean` | No | — | — | true: in colour, false: in shades of grey, also on a colour printer. Default: what is set for the printer in Windows. A printer that has only black prints grey in any case; a warning says so when something on the page is coloured. |
| `duplex` | `string` | No | — | `none`, `long_edge`, `short_edge` | Both sides of the paper: long\_edge (turned like a book), short\_edge (like a calendar), or none. Default: what is set for the printer in Windows. |
| `background` | `boolean` | No | `false` | — | Web pages only: also print background colours and images, which a browser's print dialog leaves out as well. |
| `maxSheets` | `integer` | No | — | ≥ 1 | Do not print when the whole job needs more sheets than this (too\_many\_sheets). Take 1 for a label: a line too much would otherwise use a second one. |
| `expectCodes` | `integer` | No | — | 1–100 | Do not print unless Nova finds at least this many barcodes and QR codes on the pages together that a scanner can read (codes\_missing); the same code twice counts once. Take the number of codes for a shipping label or a stamp: a code that is missing, blurred or too small would otherwise only be noticed at the counter. |
| `previewMaxSide` | `integer` | No | `1200` | 200–2400 | The longer side of the preview picture in pixels. Smaller costs fewer tokens; codes and small print are judged from the usual size. |
| `printAnyway` | `array` of `string` | No | — | ≤ 6 items | Print in spite of these reason codes. Only after the preview shows that the sheet is right, or when the user wants it so. |
| `template` | `string` | No | — | ≤ 60 characters | The name of a print template from nova.printers\_list: its printer, paper, size and part of the page are taken. Any argument given here goes before the template's. |
| `saveTemplate` | `string` | No | — | ≤ 60 characters | Only with preview=true: save the settings of this preview (printer, paper, scaling, region, ...) under this name, for example 'DHL label 62x100'. An own template of that name is replaced, one of the user's is not. The document itself is not saved. |

Capability bundle: `page_read_debug` (load it with `nova.tools_bundle(bundle='page_read_debug')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova_print",
  "arguments": {
    "path": "C:\\Users\\you\\Downloads\\label.pdf",
    "printer": "Label printer",
    "paper": "62x100 mm"
  }
}
```

### Several Labels in One Job

`items` prints up to 20 files as one job, with one preview and one question to the user. Only `path` is needed; `pages`, `region`, `regions` and `rotate` of the call hold for every item that does not name its own.

```json
{
  "name": "nova_print",
  "arguments": {
    "items": [
      { "path": "C:\\Users\\you\\Downloads\\order-1.pdf" },
      { "path": "C:\\Users\\you\\Downloads\\order-2.pdf", "pages": "1", "rotate": 180 }
    ],
    "printer": "Label printer",
    "maxSheets": 2
  }
}
```

If something speaks against one item, nothing is printed, and the message names the item. The answer sums up every file in `items`, and `pages[].item` says which file a page came from.

### JSON-RPC Response

```json
{
  "structuredContent": {
    "ok": true,
    "status": "sent",
    "printId": "print_4f1c09ab",
    "printer": "Label printer",
    "title": "label.pdf",
    "sheets": 1,
    "warnings": [],
    "next": "The printer has taken the whole job. Whether it came out right only a person can see: ask before you print it again."
  }
}
```

### Status

| `status` | Meaning |
| :--- | :--- |
| `sent` | The printer has taken the whole job. Nova cannot see the paper. |
| `waiting` | The printer needs a person, for example because it is out of paper. The job stays in its queue. |
| `queued`, `printing` | The job is still in the printer's queue. |
| `preparing`, `sending` | A long job goes on by itself; follow it with [`nova.print_job`](nova-print-job.md). |
| `not_printed` | Nova used no paper; `reasonCode` says why. |
| `preview` | The answer holds a picture of the sheets. |

### Reasons not to print

| `reasonCode` | Meaning | `printAnyway` |
| :--- | :--- | :---: |
| `too_small` | The page would come out smaller than `minScale` allows. | No, lower `minScale` |
| `cut_off` | Something lies where the printer does not reach. | Yes |
| `unreadable_code` | A barcode or QR code could no longer be read. | Yes |
| `blank` | There is nothing on the page, or on one of several items or regions. | Yes |
| `too_many_sheets` | The job needs more sheets than `maxSheets`. | No, raise `maxSheets` |
| `codes_missing` | Fewer codes that can be scanned than `expectCodes`. | No, change `expectCodes` |
| `same_again` | The same job was printed within the last 30 minutes or is still waiting. | Yes |
| `not_responding` | The printer does not answer, although Windows may show it as ready. | Yes, but the job may come out much later |
| `paper_mismatch` | The printer says that another paper or roll is loaded. The message names it. | Yes, when the printer is wrong |

---

## 4. Operational Best Practices

1. **Preview the first label.** After that the same settings give the same result.
2. **Never repeat a job by yourself.** `sent` and `waiting` both mean that the printer has the job or will get it.
3. **Label on an A4 page:** cut it out with `region`, or drop the white borders with `trimBorders`. Several labels on one page: list them in `regions`, and each comes out on a label of its own.
4. **Print on what is loaded.** `loadedPaper` is what the printer itself reports; many network printers and label printers do. When it is `null`, ask the user which roll is in.
5. **Take `maxSheets=1` for a label.** One line too much would otherwise use a second one.
6. **Look at `codes`.** `moduleMm` is the size of one square or of the thinnest bar on paper, and Nova warns when a scanner or a phone will hardly read it. `area` says where the code lies on the sheet, in millimetres. An empty list means that Nova found no code it can read; `unreadCode` then shows a square that looks like one, and `codesNotCheckedOn` names the pages where Nova did not look.
7. **Say how many codes belong on the label** with `expectCodes`. A code that is missing, blurred or too small stops the job before a label is used.
8. **Turn a label with `rotate=180`** when the wrong end comes out first. 90 and 270 lay it across the label, where it often has less room.
9. **Take `blankSheets` for empty labels.** It needs no file and no `printAnyway`.

---

## Related Tools

* [`nova.printers_list`](nova-printers-list.md) names the printers and their papers.
* [`nova.print_job`](nova-print-job.md) waits for the end of a print or withdraws it.
* [`nova.save_pdf`](../visual-evidence/nova-save-pdf.md) writes a page into a PDF file.
