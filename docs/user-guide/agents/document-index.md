# Document Index: Find Every Document Again

> [!NOTE]
> **Available from 1.0.0-alpha.26.**

---

## 1. What it is

You approve a folder, and Nova reads the documents in it. After that you and your agents find every word in them, without opening a single file. Nova reads PDF, Word, Excel, PowerPoint, HTML, EPUB, text and CSV files, and saved mails (.eml) with their attachments.

You find it in Nova's explorer under **Index**.

---

## 2. Try it

1. Open the explorer and choose **Index**.
2. Click **Approve folder …** and pick a folder.
3. Read what the approval means and click **Approve**, or **Approve only for me** if your agents should not find these documents.

While Nova reads, the overview shows the progress, the last file with its place and how busy the processor is. You can already find what is done.

Type words into the search box, or ask your agent:

```text
Find the invoice for the wardrobe from 2022.
Which contracts mention a notice period?
```

---

## 3. Who decides

Only you approve folders. An agent can suggest one and give its reason; nothing of it is read before you say yes.

* Your agents can search and read the documents in approved folders. What an agent reads goes to the provider of its AI model.
* You can keep a folder to yourself: right-click it and choose **Who finds it**, then **Only you**. You still find everything in it. Your agents get neither its documents nor their names through Nova's index; they only learn that there are folders you keep to yourself. While such a folder or document is on screen in the explorer, agents cannot read the explorer.
* This switch is about the index and the explorer. An agent that may read your files in another way, for example with its own tools, is not stopped by it.
* The text Nova reads is stored unencrypted in Nova's data on your computer.
* Nova leaves out files with passwords and keys. A password in an ordinary document is read along.
* You can leave out subfolders, pause a folder or remove it. Removing deletes the text Nova read from it; your files stay as they are.

---

## 4. What the search does not see

Under **Not readable** Nova lists the documents it cannot search, with the reason: scans without text, files with a password, damaged files, old Office formats.

Scans are not recognised for the index yet. Your agent can still read a single scan with text recognition.

Files that are only in the cloud are left out, so that Nova does not download them.

---

## 5. Staying up to date

Nova looks for changes every six hours. You can change this for each folder, or click **Check now**. Some network drives and NAS devices fail when much is loaded at once. Nova then loads more slowly if you set a **Speed** for the folder, before or after you approve it. Without your choice there is no limit. Your agent can set one too, for example when you say "index the NAS, but at most 5 MB per second". If both of you set one, the lower one counts.

If a file disappears, its text stays searchable for 30 days and is marked as missing.
