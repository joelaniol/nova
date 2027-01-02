# `nova.label_create`

> **Creates a standard shipping, pallet, parcel or goods label as a PDF in its real size.**

* **User Guide:** [Printing](../../../user-guide/agents/printing.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Available from 1.0.0-alpha.26.**

`nova.label_create` turns data into a finished label, on your computer and without a label program.

* **GS1 logistic label:** pass `fields` with the GS1 identifiers, for example the SSCC of a pallet. Nova puts the SSCC into the lowest barcode, spreads the other fields over as few barcodes as possible, prints every field as text with its official title, and uses the sizes GS1 asks for. A missing check digit is added and reported.
* **Labels of another standard or of a customer:** pass `codes` and choose each code, its size in millimetres and its fields yourself, for example a Data Matrix with data identifiers as on VDA and Odette labels.
* **Your own text:** `blocks` for sender and recipient on top, `rows` for facts that are in no code.

**The standard helps, it does not decide.** When a recipient wants something else, Nova writes the label that way and lists in `deviations` where it leaves the standard. An empty list means that none of Nova's checks found anything. It is no certificate; print quality on paper is measured with a verifier.

Nova refuses only what cannot be printed: text or codes that do not fit on the label, or a code that could not be read back.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `fields` | `array` of `object` | No | — | 1–40 items | The data of a GS1 logistic label, e.g. \[{id:'00', value:'340123450000000017'}, {id:'02', value:'04006381333931'}, {id:'37', value:'120'}\]. Nova spreads them over the barcodes. Not together with 'codes'. |
| `codes` | `array` of `object` | No | — | 1–8 items | Instead of fields: every code of the label, from top to bottom. Their fields also appear as text. |
| `blocks` | `array` of `object` | No | — | 1–20 items | Free text on top, two blocks beside each other, e.g. sender and recipient. |
| `rows` | `array` of `object` | No | — | 1–20 items | More facts for people, set like the fields, e.g. {title:'DELIVERY NOTE', text:'2027-0815'}. |
| `size` | `string` | No | `"A6"` | ≤ 40 characters | A4 to A7, or width x height such as '100x150 mm' or '4x6 in'. A6 is enough for the SSCC and the addresses, A5 for article data too. |
| `dpi` | `integer` | No | — | 100–1200 | Resolution of the printer from nova.printers\_list, usually 203 or 300: bars become whole dots and print sharper. |
| `title` | `string` | No | — | ≤ 200 characters | Title of the PDF, by which the print is found later. |
| `outputPath` | `string` | No | — | — | Absolute path of the new .pdf file. Default: Exports/Labels. |

Capability bundle: `page_read_debug` (load it with `nova.tools_bundle(bundle='page_read_debug')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova_label_create",
  "arguments": {
    "size": "A6",
    "dpi": 203,
    "fields": [ { "id": "00", "value": "34012345000000001" } ],
    "blocks": [
      { "title": "From", "text": "Example Ltd\n1 Harbour Road\nLondon" },
      { "title": "To", "text": "Wholesale North\n3 Dock Street\nHamburg" }
    ]
  }
}
```

### JSON-RPC Response
```json
{
  "structuredContent": {
    "ok": true,
    "outputPath": "C:\\Users\\me\\AppData\\Local\\nova-cognitive\\Nova\\Exports\\Labels\\label-20270102-101500.pdf",
    "widthMm": 105,
    "heightMm": 148,
    "codes": [
      {
        "type": "gs1_128",
        "content": "00340123450000000017",
        "moduleMm": 0.5,
        "barHeightMm": 32.032,
        "standard": "gs1",
        "fields": [ { "id": "00", "title": "SSCC", "value": "340123450000000017" } ],
        "deviations": []
      }
    ],
    "deviations": [],
    "deviationCount": 0,
    "verified": true,
    "warnings": [ "(00) SSCC: check digit 7 was added." ]
  }
}
```

---

## 4. Operational Best Practices

* **Check it without paper:** [`nova.print`](nova-print.md) with `preview: true` and `scaling: "actual"` draws the label as the printer gets it, measures every code again and reports its fields and deviations.
* **Use the printer's resolution:** pass its `dpi` (often 203 or 300), so that every bar is a whole number of dots.
* **Never invent numbers:** an SSCC and a GTIN start with the company prefix the company got from GS1.
* **Read the playbook:** `nova.reference_doc_read(docId='label_playbook')` explains sizes, common fields and every deviation.

---

## 5. Related Tools

* [`nova.barcode_generate`](nova-barcode-generate.md) creates a single code, also for a label of your own design.
* [`nova.barcode_decode`](nova-barcode-decode.md) reads the codes of a photographed or scanned label field by field.
* [`nova.print`](nova-print.md) prints the label.

---

[Back to Local Files & Documents](README.md) · [MCP Tool Catalog](../../tool-catalog.md)
