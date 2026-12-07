# CodebaseHQ for Herdr

A [Herdr](https://herdr.dev) mod for [Codebase HQ](https://www.codebasehq.com) tickets. It lists the tickets of the project you are working in (by default: yours, open) in the right-hand panel next to Files and Changes. You can open a whole ticket beside it, answer it, change its details, make new tickets, and work the project on a Kanban board.

![The ticket list and a ticket](preview.png)

![The Kanban board](screenshots/kanban.png)

*The screenshots show mock data: an invented shop, people and tickets, and drawn pictures for some of the people.*

- **Project from the git remote.** The focused terminal's repo decides the project
  (`git@codebasehq.com:<account>/<project>/<repo>.git`). The **folder** icon picks another project,
  or **All projects**, to look at until you switch space: back in a space, its repo's own
  project shows again. Outside a Codebase
  repo the default is **All projects**: every active project is asked (8 at a time) and the
  answers are merged, newest first, with the project's name on each card. Click the name to
  go to the space that works in that project (the list there then shows that project), or to open one in a local checkout of it
  (looked for in the default project folder, and in and next to your spaces' folders). Without
  one, it lists the project's repositories: pick one and a folder (the default project folder)
  and it is cloned there, with a progress bar. **Open without cloning** opens a space named after
  the project in the default project folder instead, and the list there shows that project. The
  Tickets panel shows in that space. It refreshes by
  itself every 10 minutes instead of every 2.
- **The project's name** is under the header; the arrow icon after it opens its tickets in Codebase.
- **One card per ticket**, the most urgent priority first (the project's own order of its
  priorities); within a priority those being worked on first, then the other open ones, then new
  ones, then closed ones; then the most recently updated first: number, summary and one
  row of details: status (name and colour), icons for priority (a flag in its colour) and
  type (Codebase's own icon; hover for the name), category with a tag, and the assignee.
  Age is on the right. The **copy icon** copies `#<id> <title>`, the **arrow icon** shows
  the ticket in the browser. The **reload** icon reloads (it also reloads every 2 minutes, and within
  20 seconds of a ticket changing elsewhere: by Claude, in Codebase's web UI).
- **Search** in the field above the filters: words (in summaries and notes), or a ticket's number
  (`#123` or `123`). It searches a moment after you stop typing, or at once with Enter, together
  with the filters; the × clears it.
- **Filter** with the buttons above the list: resolution (Open, Closed, Open and closed),
  Assignee (people, Me and Unassigned), Status, Priority, Category, Type and Milestone (finished
  milestones too, marked done).
  Pick several values in one filter; **Any** clears it, **Reset** goes back to the default
  `assignee:me resolution:open`. The filter is sent to Codebase as a search (e.g.
  `assignee:me status:"In Progress",New resolution:open`) and remembered per project. The list
  loads 60 tickets at a time; **Load more** at the bottom gets the next 60. It draws 60 cards at
  a time too (All projects can load hundreds): **Show more** draws the next 60.
- **Click a ticket's title** to see the whole ticket in a pane beside it: every field and
  every note (who, when, what changed, the text as Markdown, attachments). The fields are
  folded away; click the ticket's title in the pane to show them. Click status, priority, type, category,
  assignee or milestone there to change it, as on a card in the list. The arrow icon in its header
  scrolls to the latest note. Clicking another title shows that ticket in the same pane; clicking the shown one again closes it.
- **Start work** (the branch icon by a ticket's title in the ticket pane, shown when the space
  has a checkout of the ticket's project that isn't on the ticket's branch already): a form with the branch, named after the ticket as
  `583-drupal-11-i-november-december` (edit it if you like), the space's checkouts of the
  project to pick from (those the shown tab's terminals are in first), and what will
  change on the ticket: In Progress, and assigned to you if nobody has it. **Start** switches
  the checkout to the branch (a new one from origin's default branch, fetched first; an existing
  one as it is) and saves the changes as one note.
- **Change the title** with the pencil by it in the ticket pane: Enter or Save saves it, as a
  note with the change (Codebase's notes themselves, the description included, can't be edited
  through its API).
- **Commits.** Notes made by commits (`[touch:123]`) show as commits: the author, the short
  commit id, the branch and the message. Click a commit to see its diff right there, from a
  local clone (a checkout of that repository in one of your spaces' folders or next to them;
  a commit the clone lacks is fetched first). The API doesn't say which commit made a note, so
  the pane looks the message up in the project's repositories: the ticket's own branches
  (`123`, `123-…`, `ticket-123`), else `dev` and the default branch.
- **Images** in notes: those in the text show at once, scaled to fit the pane; attached ones
  below the text show when clicked. Click an image to see it larger, in the attachment
  dialog. The chevron folds an image away; the arrow icon opens
  it in the browser. They are downloaded through the API (`/uploads/<id>`) once and kept in
  `~/.config/herdr-app/data/codebasehq-images/`.
- **Attachments**: click one to see it in a Herdr dialog (Esc closes it). PDFs and Word, RTF and
  ODT documents show page by page; Excel, PowerPoint and other files their first page; text
  files as text. The dialog has Download (to `~/Downloads`), Quick Look (the file as macOS shows
  it) and the browser. A file the dialog can't show (a zip) is downloaded when you click it, and
  has a download icon after it. An image in a note has a download icon too. Files are downloaded through the API once and kept in `~/.config/herdr-app/data/codebasehq-files/`.
- **Post a response** (the speech-bubble icon in the ticket pane's header) opens a form at
  the bottom: a note in Markdown, posted with
  **Post** or ⌘↩, with status, priority, type, category, assignee and milestone to change in
  the same note, as in Codebase's own form. Type `@` and the start of a name to mention someone: the project's people show under the
  text, click one. Attach files with **Attach…** (the macOS file
  chooser) or by dropping them on the form from Finder. Unsent text stays with its ticket.
- **New ticket** (the **+** icon): subject, description (Markdown), status, priority, type,
  category, assignee and milestone, filled in with the project's defaults. In All projects you
  pick the project first. The new ticket opens in the ticket pane.
- **Kanban** (the board icon, in a project) shows the project's tickets as a board in a pane
  zoomed to the whole work area: a column per status in the project's order, the closed ones
  last with only the 20 most recently updated. A column draws 30 cards; **Show more** draws 30 more. It has the list's filters (nothing picked by
  default). Drag a card to another column to change its status; it moves back if Codebase
  refuses. Click a card's title to open the ticket pane, its details to change them.
- **Notifications**: when someone else writes on a ticket assigned to you, a notification says
  who and what (within 20 seconds); click it to see the ticket. In All projects, the projects
  your listed tickets are in are looked at in turn.
- **Changes** are saved as a Codebase note with changes, like in the web UI. The list, the
  board and the ticket pane reload each other after a change, a posted response included.
- **People** show with their Codebase picture (from Gravatar or Codebase) where they have
  one, else with their initials on a colour of their own.
- **Credentials** (API username `account/username` and API key, from My Profile →
  API Credentials in Codebase) are entered in the panel the first time and kept in the
  macOS keychain under the service `herdr-codebasehq`. Settings also has the **default project
  folder** (`~/Sites` unless you change it): where projects are cloned and checkouts looked for, and the
  **button name**: the name of the panel's button in the tab bar (`CodebaseHQ` unless you change it), and
  **Show tickets in a pane** (on by default): unticked, a ticket's title opens the ticket in the
  panel, in the list's place, with **Back** to the list, instead of in a pane beside. Links in
  tickets open only if they are web (http/https) links.

The mod calls `https://api3.codebasehq.com` and runs `git`, `security` (macOS), `curl`,
`sips`, `osascript` (PDFKit and the text system, to draw pages), `qlmanage` and `shasum`. It is macOS only.

## Install

Tell your agent in Herdr:

```
Read ~/.config/herdr-app/AGENTS.md, then add this mod: github.com/sockiplastsmurfen/herdr-codebasehq
```

Or by hand:

```sh
cp -R mods/codebasehq ~/.config/herdr-app/mods/codebasehq
herdr-app check ~/.config/herdr-app/mods/codebasehq
```

Then add the panel to your layout's side-panel stack (`panel-body` in Herdr's layouts):

```json
{ "id": "codebasehq", "type": "block", "content": { "mod": "codebasehq" } }
```

and a button in your tab-bar mod (a clone of `tabs`), next to Files and Changes:

```js
.child(panelButton("codebasehq", shared("codebasehq.label") || "CodebaseHQ", "mods/codebasehq/logo.svg"))
```

(plus `"codebasehq"` in its `enabled` list). The button's name is set under Settings
(**Button name**, `CodebaseHQ` when empty); the mod shares it as `shared("codebasehq.label")`. Herdr's shipped layouts and mods are
read-only: clone them first (`herdr-app do layout.clone`, `mod.clone`).

[RECIPE.md](RECIPE.md) describes the mod for an agent that builds it from scratch.

## Tests

```sh
npm test            # every test file
npm test -- board   # the files whose name has "board"
```

Node 20.6 or later, no dependencies. The mod runs as it is: a module hook gives its imports of
Herdr's modules fakes (`test/fake/gpui.mjs` keeps what a view draws so a test can find and
click things, `test/fake/herdr.mjs` the spaces, panes and focus Herdr would report), and its
`codebase.js` answers from mock data (`test/fake/demo.mjs`: an invented shop, people and
tickets) wherever it would reach Codebase, the keychain or a checkout; the network is off, so a
call the mock doesn't answer fails the test. A handler's `cx` stops working after the call, as in
Herdr, and `settle()` waits until the mod's tasks and timers are done (a hung one fails). `git.test.mjs` runs git for real in a repository it makes,
and `macos.test.mjs` (macOS only) makes attachment pages with the real tools, in temporary folders.
