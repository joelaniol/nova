# Document Index: Find Every Document Again

> [!NOTE]
> **Available from 1.0.0-alpha.26.**

---

## 1. What it is

You add a folder, and Nova reads the documents in it. After that you and your agents find every word in them, without opening a single file. Nova reads PDF, Word, Excel, PowerPoint, HTML, EPUB, text and CSV files, and saved mails (.eml) with their attachments.

You find it in Nova's explorer under **Index**.

---

## 2. Try it

1. Open the explorer and choose **Index**.
2. Click **Add folder …** and pick a folder. You find the button on the overview, and as a small folder at the top of the list.
3. Decide who may search in it: **Add for me and my agents**, or **Add only for me** if your agents should not find these documents. Nova starts reading at once.

While Nova reads, the overview shows the progress, the last file with its place and how busy the processor is. You can already find what is done.

The overview is the place to look first: a search box, how many documents there are and how many of them can be searched, and bars that show them by folder and by kind. Click a bar to see that folder or the newest documents of that kind.

An added folder always includes everything below it. In the list you can unfold its subfolders, each with the number of its documents. A subfolder has a page of its own, with a search box that looks only there, and with **Leave out** if it should not be in the index.

Type words into the search box, or ask your agent:

```text
Find the invoice for the wardrobe from 2022.
Which contracts mention a notice period?
```

---

## 3. Who decides

Only you add folders. An agent can suggest one and give its reason; nothing of it is read before you say yes.

* Your agents can search and read the documents in the folders you added for them. What an agent reads goes to the provider of its AI model.
* You can keep a folder to yourself: right-click it and choose **Who finds it**, then **Only you**. You still find everything in it. Your agents get neither its documents nor their names through Nova's index; they only learn that there are folders you keep to yourself. While such a folder or document is on screen in the explorer, agents cannot read the explorer.
* This switch is about the index and the explorer. An agent that may read your files in another way, for example with its own tools, is not stopped by it.
* The text Nova reads is stored unencrypted in Nova's data on your computer.
* Nova leaves out files whose name says that they hold passwords or keys. A password in an ordinary document is read along.
* Nova does not read folders that hold the files of programs, such as **node_modules** or **.venv**. Under **Folders left out** you see these names, add your own or remove one. Your agents can do that too: *Leave folders named Backup out of the index.*
* You can leave out subfolders, pause a folder or remove it. Removing deletes the text Nova read from it; your files stay as they are.

---

## 4. What the search does not see

Under **Not readable** Nova lists the documents it cannot search, with the reason: scans it has not read yet or can hardly read, documents with a password, damaged files, old Excel and PowerPoint files (.xls, .ppt).

### Documents with a password

If a PDF or an Office file is protected, Nova says **Password required** on the overview, in the list under **Needs you** and on the document itself. Click **Enter password …** in one of these places. Nova tries the password on every document that needs one, so one entry is enough for a whole year of payslips.

* Nova keeps the password encrypted for your Windows user on this computer, and only if it opened a document. It also opens documents that come later. Under **Passwords Nova keeps** you can make Nova forget it.
* Your agents learn that a document needs a password, never the password itself. Only you can enter one, in Nova's window.
* The text read from such a document lies unencrypted in the index, like that of your other documents, and whoever may search the folder finds it. If your agents should not, set **Who finds it** to **Only you** first.
* Nova cannot use the password of Word files from before 2007 (.doc); they are listed with that reason.

## 5. Scans and pictures

Nova recognises the text in scanned PDFs and pictures, on your computer and without sending anything anywhere. That is a lot of work for the processor, so Nova does it while you are not using the computer and it is not running on battery. Letters and invoices come first, photos last. If you do not want to wait, click **Read now** on the overview: Nova then reads the scans while you work, which can slow the computer down, and **Only in breaks** takes it back. To have one document read right away, open it and choose **Read again**, or ask your agent.

Some PDF pages hold a little text and show more than that: a payslip whose form is a picture behind the numbers, or a letterhead. Nova finds the text at once and recognises the rest like a scan.

Every page is read by two engines. Where they read an amount, a date or a bank account differently, Nova shows both, and you find the page with either of them. Check such figures in the original. Small things such as a point instead of a comma are not reported.

Your agents can do that for you. They get a list of the pages Nova could not read or is not sure about, look at the original and leave a note. From then on you find the document by the note as well, even a file that cannot be opened. Ask for it: *Go through the doubtful pages of the document index and leave notes.* Notes stay when you move a file, and you can remove them on the document's page.

Not read: scans attached to a saved mail, and pictures inside Word, Excel or PowerPoint files.

## 6. Numbers and spreadsheets

Type an amount or a date the way you know it. **1.234,50** also finds 1234,50 and 1234.5 in a spreadsheet, **09.03.2026** also finds 2026-03-09. In a workbook Nova reads every sheet, hidden ones too, and the comments.

Files that are only in the cloud are left out, so that Nova does not download them.

---

## 7. Staying up to date

Nova looks for changes every six hours. You can change this for each folder, or click **Check for changes**. Some network drives and NAS devices fail when much is loaded at once. Nova then loads more slowly if you set a **Speed** for the folder, before or after you add it. Without your choice there is no limit. Your agent can set one too, for example when you say "index the NAS, but at most 5 MB per second". If both of you set one, the lower one counts.

If a file disappears, its text stays searchable for 30 days and is marked as missing.
