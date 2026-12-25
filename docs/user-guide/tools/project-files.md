# Files: Look Into a Project Folder

> [!NOTE]
> **Upcoming in 1.0.0-alpha.23, not published yet.**
>
> **Kommt mit 1.0.0-alpha.23, noch nicht veröffentlicht.**

---

## 1. What it is

**Files** shows a folder from your disk inside Nova, so you can look something up without switching to another program: what did the agent just write, what does that note say, which picture was it.

It only shows. Nothing in your folder is created, changed or deleted here.

---

## 2. Open a folder

1. Open the explorer with the folder button in Nova's toolbar and choose **Files** on the left.
2. Pick one of your projects. These are the folders your terminal projects work in.
3. For any other folder choose **Open folder...**. Nova remembers it as a project; no terminal is started.

The folder button beside the project's name switches to another project.

---

## 3. What you see

* **Text and code** with line numbers, and a small picture of the whole file at the right edge. Click it to jump, drag it to scroll.
* **Pictures** in their own size, or smaller when they do not fit.
* **Everything else** has a button that shows the file in Windows Explorer.

The line at the bottom says where the file lies, how long it is and when it was changed.

New, changed and deleted files appear by themselves after a moment.

Long files are shown up to 5,000 lines or 512 KB. Nova tells you when a file goes on after that.

**Search** finds file names in the whole project. It does not look into the files.

---

## 4. The terminal below

While the explorer is in front, the [terminal](terminal.md) sits at its bottom instead of floating over the page. It is the same terminal with the same sessions: whatever runs in it keeps running when you change tabs.

* Show or hide it with the **Terminal** button in the toolbar. The explorer remembers this for itself.
* Drag its upper edge to change the height.
* On a web page, the folder button in the terminal's header brings you to the project the terminal works in. Right-click it to open the folder in Windows Explorer instead.

---

## 5. What Nova leaves out

* **Technical entries** such as `.git` or `node_modules`, and what Windows hides. A line says how many there are; click it to see them.
* **Links to other places** are shown, but Nova does not follow them.
* **Files that probably hold keys or passwords**, for example `.env`. Nova recognizes them by their name and shows them only after you choose **Show anyway**.

---

## Related Documentation

* [Notes](notes.md)
* [Integrated Terminal](terminal.md)
* [Tools Overview](README.md)
