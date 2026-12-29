# 🥏 Ultimate Playbook

Our ultimate frisbee plays, animated step by step.

**▶ Watch the plays: https://jerusalemsyndrome.github.io/playbook/**

The link works on any phone or computer, with no account or app. Pick a play from the menu,
then press **Play** or tap through the steps. **Play info** shows the aims and each player's
role, and **Focus on field** follows a single player.

---

## Editing the plays

| File | What it is |
|---|---|
| `playbook.html` | The editor. Contains no plays. |
| `playbook_TEAM.json` | The plays, in a form the editor can import. This is the master copy. |
| `index.html` | The page behind the link above. Made by the editor; don't edit it by hand. |

The editor saves plays only in the browser you are using. To move between computers, always
start from `playbook_TEAM.json` and upload it again when you finish.

### 1. Get the latest plays

1. On this page: **Code → Download ZIP**, then extract the ZIP.
2. Open `playbook.html` in a browser (Chrome or Edge).
3. Click **Import**, choose `playbook_TEAM.json`, then **Replace all plays**.

Replacing deletes the plays already in that browser. If you have changes there that you never
uploaded, **Export** them first, or choose **Add to my plays** to keep both.

### 2. Edit

Changes save automatically in that browser. The editor has a short how-to on its right side.

### 3. Put the changes online

Both files contain **every play in your list**, so check the list first.

1. **Export** downloads `playbook.json`. Rename it to `playbook_TEAM.json`.
2. **🔗 Share link → Whole playbook, one short link → Save website file** lists the plays that
   will go online. If the list is right, press OK to download `index.html`.
3. On this page: **Add file → Upload files**, drag in both files, then **Commit changes**.

The names must match exactly. If the browser saved `index (1).html`, rename it to `index.html`.
The link stays the same, and the new plays appear within a few minutes.

### Good to know

- Only one person should edit at a time: the last upload replaces the one before it.
- To send a single play, select it and use **🔗 Share link**. That link is a snapshot, so send a
  new one if the play changes.
- This repository is public: anyone can read the plays and their notes.
