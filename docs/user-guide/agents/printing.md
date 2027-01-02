# Printing: Let Agents Print Labels and Documents

> [!NOTE]
> **Available from 1.0.0-alpha.26.**

---

## 1. What it is

Your agent can print a web page, a PDF or an image, for example the postage label it has just bought. It works with every printer you have set up in Windows, from an office printer to a label printer. No Windows dialog opens.

---

## 2. Try it

Tell your agent what to print and where:

```text
Print the label from this tab on my label printer. Show me a preview first.
```

The preview is a picture of the sheet as it will come out. It uses no paper.

More examples:

```text
Print the labels for all open orders in one go.
Print the four labels on this page one by one.
The label comes out upside down. Turn it around.
Print three empty labels.
```

Several files become one job: you see one question, not one per label.

---

## 3. Who decides

Nova asks you before an agent prints. In the dialog you choose:

* **Print** for this one job
* **For this session** until you close Nova
* **Always on this printer** if you do not want to be asked there again

You find the same choice for every printer in **Settings → AI & agents → Access & rules → Access permissions**, under **Printing**: *Ask me first*, *Print without asking* or *Never print*.

There you also set how many sheets a printer may print for agents within an hour without asking. When it gets more, Nova asks once. The setting starts at 30.

---

## 4. Templates and notes: what worked stays

When a preview looks right, let your agent keep its settings:

```text
Save this as the print template "Parcel label".
```

Next time one sentence is enough: *Print this with the template "Parcel label".* The template holds the printer, the paper and the size, not the document. It does not release a printer: Nova still asks you as set.

Agents also write down what they find out about a printer, for example why it stopped or which roll it takes. Every agent reads these notes the next time.

You find both in [Nova's explorer](../tools/explorer.md) under **Printing**, sorted by printer. There you can write notes yourself, change or delete them, and rename or delete templates. What you wrote or changed, no agent can change.

---

## 5. Standard labels for pallets, parcels and goods

Trading partners often ask for a label that follows a standard. Your agent can make one:

```text
Make a GS1 pallet label in A5 for this delivery. The SSCC is 340123450000000017.
Make the goods label our customer describes in this PDF.
Check this photo of a label: is everything on it right?
```

* **GS1 logistic label:** Nova knows the layout, the sizes and all GS1 fields. It adds a missing check digit and says so.
* **Labels of a customer, for example by VDA or Odette:** give your agent the customer's specification. It takes sizes and fields from there.
* **You may leave the standard.** If your customer wants it otherwise, Nova prints it that way. Your agent hears where the label differs, so that it does not happen by mistake.

**Check it without paper:** in the preview Nova measures the bars in the picture for your printer, reads every code back and compares the fields with the standard. That finds wrong check digits, bars that are too narrow or too low, and fields that are missing. It does not replace a certificate if your customer demands one.

Numbers such as an SSCC begin with the company prefix your company gets from GS1. Nova cannot invent one.

---

## 6. What Nova checks before it uses paper

Nova prints nothing and tells your agent why when:

* the page would come out much smaller than it is
* something lies at the edge, where the printer does not reach
* a barcode could no longer be read
* a page is empty, unless you asked for empty labels
* the same job was printed a moment ago
* it would need more sheets than your agent expected
* the printer does not answer
* the printer is set up in Windows with a driver that only takes plain text, such as *Generic / Text Only*: the sheet would come out empty

Nova also tells your agent when a code would come out so small that a scanner or a phone will hardly read it, and when a last label would hold only a small rest.

---

## 7. The queue: see what waits and clear it

When a printer is stuck, ask your agent:

```text
What is waiting at my label printer? Delete everything that hangs.
```

It sees every waiting job and what holds up the queue. It can delete, pause, resume or restart single jobs or all of them.

* **Jobs of your agents:** the agent may change them without asking.
* **Your own jobs and those of other programs:** Nova asks you once for all of them together and shows you their names. The agent does not learn the names.
* **A job that cannot be deleted:** Windows' print service has to be restarted. Nova asks you, and then Windows asks for administrator rights.

When a job waits because the printer is off or out of paper, Nova notifies you. Once it has been printed, Nova wakes the agent if it can, and the agent goes on.

---

## 8. What was already printed

Nova remembers what your agents printed, also after a restart:

```text
Was the label for this order already printed?
```

Agents find a print by its title, its file name or the file itself. Nova keeps the title, printer and time, not what is on the paper. You set how many days in **Settings → AI & agents → Access & rules → Access permissions**, under **Printing**. The setting starts at 90.

---

## 9. When nothing comes out

Nova asks a USB or network printer directly whether it answers. Windows sometimes shows a printer as ready although its USB socket hangs. Then:

1. Plug the printer into another USB socket.
2. Ask your agent to print again.

Windows may now list the printer twice, for example with *(Copy 1)* behind its name. Nova recognizes such a copy of a printer with a serial number, takes the one that answers, and keeps your release.

If a printer reports an error Nova does not know, your agent gets the exact message and can look up what it means.

Nova can see that the printer has taken a job. It cannot see the paper, so check the first label yourself.

Many network printers and label printers report which paper or roll is loaded. If it does not match the job, Nova stops before printing and tells your agent the right size. If your printer does not report it, your agent has to ask you.

---

## Related documentation

* [Questions and approvals](questions-and-approvals.md)
* [`nova.print`](../../mcp-reference/tools/files-and-documents/nova-print.md) (for agents and developers)

---

[Back to Agents](README.md) · [All user guides](../README.md)
