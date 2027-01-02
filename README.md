<h1>Hello!</h1>

I have Claude Code use LLM models Opus and Fable to build plugins for [Obsidian](https://obsidian.md), mostly for capturing things fast
and for editing a lot of notes at once.

**[See them all at grub-basket.pages.dev](https://grub-basket.pages.dev/)**, with a page for each one.

## Repos

**Obsidian plugins:** [Stashpad](https://github.com/grub-basket/SP) · [Bases Toolbox](https://github.com/grub-basket/Bases-Toolbox) · [GridSense](https://github.com/grub-basket/GridSense) · [Trynalist](https://github.com/grub-basket/Trynalist) · [Starter Packs](https://github.com/grub-basket/starter-packs) · [Highlight Migrator](https://github.com/grub-basket/Highlight-Migrator) · [Slide and Reveal](https://github.com/grub-basket/SnR) · [Shared Drive Refresh](https://github.com/grub-basket/Shared-Drive-Refresh) · [Sync Sentinel](https://github.com/grub-basket/Sync-Sentinel) · [Draft Tabs](https://github.com/grub-basket/Draft-Tabs) · [Tab Focus History](https://github.com/grub-basket/tab-focus-history) · [Fireside Typewriter](https://github.com/grub-basket/fireside-typewriter) · [Scroll Buttons](https://github.com/grub-basket/scroll-buttons)

**Forks of Obsidian plugins:** [Folder Bridge Local](https://github.com/grub-basket/Folder-Bridge-Local) · [Creases](https://github.com/grub-basket/obsidian-creases) · [Edit History](https://github.com/grub-basket/obsidian-edit-history) · [Zotero Integration](https://github.com/grub-basket/obsidian-zotero-integration) · [BRAT](https://github.com/grub-basket/obsidian42-brat)

**Other tools:** [Spam Sweep for HEY](https://github.com/grub-basket/hey-spam-sweep)

[All repositories](https://github.com/grub-basket?tab=repositories)

## Newest projects

<a href="https://github.com/grub-basket/fireside-typewriter"><img width="215" alt="Fireside Typewriter" src="https://img.shields.io/badge/Fireside%20Typewriter-Cozy%20typing%20desk-4c6ef5?style=for-the-badge"></a>
<a href="https://github.com/grub-basket/hey-spam-sweep"><img width="215" alt="Spam Sweep" src="https://img.shields.io/badge/Spam%20Sweep-Sort%20HEY%20spam%20in%20groups-4c6ef5?style=for-the-badge"></a>
<a href="https://github.com/grub-basket/Shared-Drive-Refresh"><img width="215" alt="Shared Drive Refresh" src="https://img.shields.io/badge/Shared%20Drive%20Refresh-Network%20vaults-4c6ef5?style=for-the-badge"></a>

**[Fireside Typewriter](https://github.com/grub-basket/fireside-typewriter)** puts a typewriter desk around
Obsidian's own editor. Your note sits on a sheet of paper over a moving carriage, with a
fireplace or a rainy window behind it, key sounds as you type, and a bell near the end of
each line. You're still typing in Obsidian, so your links, hotkeys and other plugins belong
to the editor as usual. The look and sound are ported from
[Inkrail](https://github.com/Aaryanverma/inkrail), Aaryan Verma's open-source typewriter app.

**[Spam Sweep for HEY](https://github.com/grub-basket/hey-spam-sweep)** sorts a [HEY](https://www.hey.com)
Spam folder in bulk. HEY makes you go one email at a time. This groups the folder by sender,
subject or address, so you can mark a whole group as not spam, screened out or trash, then
apply everything at once. It runs on your own computer. It's an unofficial tool, not made or
endorsed by HEY.

**[Shared Drive Refresh](https://github.com/grub-basket/Shared-Drive-Refresh)** is for a vault that lives on a
shared network drive. Since Obsidian's 1.15 update, notes that coworkers add, change or
delete from other computers can stay invisible until you reload, so Bases views and note
lists go stale. This checks the drive on a timer and tells Obsidian to re-read only what
changed, so every view updates by itself. It never writes to the drive, and it copes with
drives that drop out or won't let it into some folders. It was built for a finance team
sharing one vault on a mapped drive, and it's now in the [community store](https://community.obsidian.md/plugins/shared-drive-refresh).

## Plugins I had Claude work on

### In the community store

Install these from Obsidian itself (**Settings → Community plugins → Browse**) or from the
store page linked at the end of each entry. They're all on
[my community store page](https://community.obsidian.md/users/grub-basket).

**[Stashpad](https://github.com/grub-basket/SP)**: a capture-first, chat-style notes
workspace. Type at the bottom, press Enter, and your notes stack newest-first and nest
under each other, so an outline builds itself while you're jotting. You don't have to
invent a filename or pick a folder before you can write anything. *Based
on the former Stashpad (Notes) desktop app.*
[Stashpad store page](https://community.obsidian.md/plugins/stashpad)

**[Bases Toolbox](https://github.com/grub-basket/Bases-Toolbox)**: quality-of-life tools
for Bases and properties. You can find and replace a property value across the vault, bulk-edit
every file a base view is currently showing (set, backfill only-if-missing, append or
remove list items, delete outright), and import a CSV straight into notes. Every run is
logged in a history tab and can be reverted file by file.
[Bases Toolbox store page](https://community.obsidian.md/plugins/bases-toolbox)

**[GridSense](https://github.com/grub-basket/GridSense)**: an Excel-grade grid over your
frontmatter, for when you'd rather edit data than open notes one at a time. Rows are
notes, columns are properties, keys behave the way spreadsheet keys should, and every
write goes through Obsidian's own frontmatter API so note bodies are never touched.
[GridSense store page](https://community.obsidian.md/plugins/gridsense)

**[Starter Packs](https://github.com/grub-basket/starter-packs)**: share a curated set of
plugins and themes as a link or a short paste-anywhere code, the way Bluesky starter packs
work. You can annotate each pick with your own note. On the other end, everything installs
*disabled* until the recipient reviews the pack.
[Starter Packs store page](https://community.obsidian.md/plugins/starter-packs)

**[Trynalist](https://github.com/grub-basket/Trynalist)**: a Dynalist-style outliner
where every line of the outline is a real Markdown note. Structure lives in frontmatter,
the file body is the line plus its note, and there are four views over the same data:
outline, flat, article, and a read-only mind map. Mirrors window a subtree from another
document, and imports come from Dynalist OPML, Dynalist JSON, indented text, or straight
from your Dynalist account. Nothing is locked inside the plugin on the way in or out.
[Trynalist store page](https://community.obsidian.md/plugins/trynalist)

**[Highlight Migrator](https://github.com/grub-basket/Highlight-Migrator)**: moves old
`<mark>` HTML highlights, like the ones the Highlightr plugin writes, over to Obsidian's
native highlight colours. It scans the vault, fills in the native colour for the ones it
recognises and lets you choose the rest, backs up every note it's about to change, and
can undo the whole run.
[Highlight Migrator store page](https://community.obsidian.md/plugins/highlight-migrator)

**[Slide and Reveal](https://github.com/grub-basket/SnR)**: flashcard-style study of
labeled images such as anatomy plates, diagrams, maps and sheet music. Drop covers on the labels and
scroll inside the image to uncover them a group at a time, instead of duplicating a slide
per label the way you'd have to in PowerPoint. There's also a quiz mode that pulls cropped
fragments from a whole folder and asks you to identify them out of context.
[Slide and Reveal store page](https://community.obsidian.md/plugins/slide-and-reveal)

**[Shared Drive Refresh](https://github.com/grub-basket/Shared-Drive-Refresh)**: shows
the notes coworkers add, change or delete on a shared network drive without restarting
Obsidian. It lists the vault's folders on a timer (the whole vault, only recently active
folders, or folders you pick), compares them with what Obsidian already knows, and asks
Obsidian to re-read only the differences. Nothing is dropped unless the drive is reachable
and the file is confirmed gone, and it never writes to the drive. It pairs with Stashpad, which
then never mistakes a coworker's edit for yours. Desktop only.
[Shared Drive Refresh store page](https://community.obsidian.md/plugins/shared-drive-refresh)

### Beta (BRAT only, for now)

These aren't in the store yet. Install with
[BRAT](https://github.com/TfTHacker/obsidian42-brat): *Add beta plugin*, then paste the
repo link.

**[Draft Tabs](https://github.com/grub-basket/Draft-Tabs)**: keep several drafts of the
same note and flip between them with a tab strip above the editor. Rewrite a paragraph
three ways, branch an outline, or keep a safe copy before you gut something. Each draft
is an ordinary Markdown note. *Beta software, via BRAT for now. Expect rough edges.*

**[Fireside Typewriter](https://github.com/grub-basket/fireside-typewriter)**: a typewriter desk around
Obsidian's editor, with eight desks, twelve carriages, six typewriter sound sets and
background sounds such as fire, rain and a train. There's a night mode lit by a lamp, and a
focus mode that hides the scenery. It never changes how a note is saved. *Desktop only, via BRAT.*

**[Scroll Buttons](https://github.com/grub-basket/scroll-buttons)**: buttons in every note for
top, page up, page down and bottom, plus commands that step back and forward through the
places your cursor jumped from. Scrolling is instant, which suits e-ink screens, where smooth
scrolling leaves ghosting. A button scrolls its own pane and leaves your cursor where it was.
It's a rewrite of the Page Scroll plugin by [triski](https://github.com/chenshutian9610), and
it copies your Page Scroll settings the first time it runs. *Via BRAT. Turn off Page Scroll,
or you'll see two sets of buttons.*

**[Tab Focus History](https://github.com/grub-basket/tab-focus-history)**: when you close
a tab, Obsidian jumps to the tab on the right. This sends you back to the one you were on
before it instead, falling back to the tab on the left. It works for tabs opened by any
plugin. *Via BRAT.*

**[Folder Bridge Local](https://github.com/grub-basket/Folder-Bridge-Local)**: brings
folders from your PC, a mapped drive or a Windows network share into a small vault, so you
don't have to make a whole department share the vault. Obsidian can't exclude folders, and
on a big network drive that can stop it from loading at all. With this, it only ever reads
the folders you mount. It was built for Windows 10 and 11 and SMB shares, and it works on macOS
too. It's a trimmed fork of Timmothy Escolopio's
[Folder Bridge](https://github.com/tescolopio/Obsidian_FolderBridge). *Beta software,
desktop only, via BRAT.*

**[Sync Sentinel](https://github.com/grub-basket/Sync-Sentinel)**: protection against
the ways syncing goes wrong, whichever sync tool you use. If two devices edit the same note
while offline, it merges the two versions against their last shared copy, so you get one
note back instead of a `sync-conflict` file to untangle by hand. Every save goes into a
local version history you can restore from, and a note that a network drive or cloud
glitch wipes to empty can be put back the way it was. It also keeps backups (encrypted, if you like), and
for Obsidian Sync users it splits files past the size limit (that 200 MB video) into
pieces Sync will carry, then rebuilds them byte-for-byte on your other devices. It keeps
a copy of anything it overwrites, so you can still fix a problem you notice later. *Beta software, desktop only, via BRAT.*

## Retired

**[Stashpad Classic](https://github.com/grub-basket/SP-Classic)**: a stable-Obsidian fork
from when mainline Stashpad accidentally shipped against insider-only APIs. Those APIs are
public now, so Classic is frozen. Use Stashpad.

**[CSV to Obsidian Properties](https://github.com/grub-basket/CSV-to-Obsidian-Properties-for-Bases)**:
a browser tool that turned CSVs into notes with frontmatter. It's archived and became the CSV
importer in Bases Toolbox, though the
[hosted version](https://grub-basket.github.io/CSV-to-Obsidian-Properties-for-Bases/) still
works.

**[Page Scroll fork](https://github.com/grub-basket/obsidian-scroll-buttons)**: my patched
copy of Page Scroll. It gets no more updates. Use Scroll Buttons.

## Contributions to other people's projects

Everything in this section belongs to someone else: plugins I keep a patched fork of, and
fixes sent back to the original projects.

### Patched forks of Obsidian plugins

I offer some of these fixes back to the original projects. Others ship only as a fork, because
the original has gone quiet.

**[Creases](https://github.com/grub-basket/obsidian-creases)**: Liam Cain's fold-management
plugin, with a batch of longstanding bugs fixed: "always fold" silently breaking on
Obsidian 1.7+, template insertion unfolding everything, fold-and-clear corrupting lines,
empty headings jamming the fold-level commands, and a too-small tap target on mobile.
It's installable as a drop-in replacement. *Via BRAT. It has the same plugin ID, so disable
the original first.*

**[Edit History](https://github.com/grub-basket/obsidian-edit-history)**: Antonio Tejada's
per-note version history. Branches here fix a save race that could drop edits, harden the
reader against corrupt `.edtz` archives, stop a spurious Node stream notice on mobile,
correct apostrophe escaping, and fix the status bar going stale when you switch tabs.
*Sent upstream: 1 merged, 4 waiting.*

**[Zotero Integration](https://github.com/grub-basket/obsidian-zotero-integration)**:
the citation, bibliography and PDF-annotation importer, now community-maintained. Branches
here cover a Better BibTeX JSON path for cite-as-you-write, a set of bugs found by reading the code, and
settings cleanup, with integration tests for the changes.

**[BRAT](https://github.com/grub-basket/obsidian42-brat)**: TfTHacker's beta-plugin
installer, which all the beta plugins and forks on this page install through. My fixes go upstream as pull requests
against its `beta` branch, among them a path-traversal guard on install and a settings
tab that registers in time for the Options button. *21 merged.*

### Fixes sent upstream

These are bug fixes and small features sent back to the original projects, grouped by kind. The
note at the end of each one says where it stands: merged, or still waiting for the
maintainer. [The full list is on
GitHub](https://github.com/search?q=is%3Apr+author%3Agrub-basket+-user%3Agrub-basket&type=pullrequests).

#### Obsidian plugins

**[Folder Bridge](https://github.com/tescolopio/Obsidian_FolderBridge)**: Timmothy
Escolopio's plugin for mounting outside folders into a vault, and the one Folder Bridge
Local is trimmed from. Requests can no longer climb out of a mount with `..`, an append
never overwrites a file it failed to read first, WebDAV loads lazily so the plugin starts
on mobile, and SFTP connects again. Safer saves on local and network drives followed:
notes in older Windows encodings read correctly, a safety copy is kept while a file is
overwritten, and a colleague's change is caught before it gets saved over. *5 merged;
5 more the maintainer folded into a rework of their own.*

**[Base Board](https://github.com/mderazon/obsidian-base-board)**: a Kanban view for
Bases. It now registers under its own view type, so it no longer clashes with the
built-in Kanban. *Merged.*

The BRAT and Edit History fixes are listed under "Patched forks of Obsidian plugins".

#### Desktop apps

**[jorio](https://github.com/jorio)'s projects**: his Git UI and the retro-Mac libraries
and tools behind his ports of the old Pangea games:
[GitFourchette](https://github.com/jorio/gitfourchette),
[Pomme](https://github.com/jorio/Pomme),
[rsrcdump](https://github.com/jorio/rsrcdump),
[OldMacArchiver](https://github.com/jorio/OldMacArchiver),
[PROBE](https://github.com/jorio/PROBE), and [his profile
README](https://github.com/jorio/jorio), which is what this page is modelled on.
*3 merged into GitFourchette, 9 waiting.*

**[rgment](https://github.com/rgment-dev)'s apps** for Windows and macOS. In
[TaBear](https://github.com/rgment-dev/Tabear) (formerly LinkUnbound), the browser picker: one rule can
send every document of a type to one browser (with .avif, PDF and WebP opening as
documents), it recognises Windows 11's newer default-app setting, each browser profile
can be hidden on its own, and a document also offers the apps Windows recommends for it.
In [CoPanda](https://github.com/rgment-dev/CoPanda) (formerly CopyPaste), the clipboard
manager: the history folder can move somewhere you choose, and back, and you can
set how long each kind of item or app is kept. In
[Tisty](https://github.com/rgment-dev/Tisty), notes shared with your AI agent: a file
pasted on a task's page is attached, as it already was on a document's. *13 merged.*

**[Sill](https://github.com/Saffsanity/sill)**: any Mac window, live on an iPhone or
iPad. Shift+Return and Shift+Tab now reach the Mac from an iPad keyboard, and the app drawer
opens ready to search. Waiting: Left Option working as Command, new windows going first in
the bar, the stream following a window the app opens, a button that brings up the modifier
keys, using the device as a trackpad with no picture, and locking the Mac when the last
device leaves. *2 merged, 6 waiting.*

**[LightTouchMac](https://github.com/samhenrigold/LightTouchMac)**: runs classic iPhone,
iPod touch and iPad apps (iOS 1 to 7) on a Mac. I fixed a crash when a firmware download
fails, Quick Look mixing up files whose names differ only in case, and a build script
that looped forever when a package was missing. *3 merged.*

**[Retrace](https://github.com/haseab/retrace)**: an open-source Rewind-style
screen-history app for macOS. Fixes to how it guards its encrypted database: the
SQLCipher key no longer gets destroyed on a transient Keychain error (it fails closed
rather than quietly falling back to plaintext), search works with encryption on, the key
is redacted from error text, and redaction masking fails closed instead of persisting an
unmasked frame. There's also a JPEG encoding path that skips a TIFF round-trip. *2 merged; the
maintainer folded most of the encryption fixes into their own rewrite of that code.*

**[QuickLook](https://github.com/QL-Win/QuickLook)**: macOS-style Quick Look for
Windows. My fix stops its Everything integration from overwriting the clipboard. *Waiting.*

**[espanso](https://github.com/espanso/espanso)**: the open-source text expander. My change
makes the Windows tray icon readable when the taskbar is light. *Merged.*

#### Browser extensions

**[Quick Tabs](https://github.com/babyman/quick-tabs-chrome-extension)**: a keyboard
tab switcher for Chrome. Fixes for tooltip escaping, the popup closing on blur, regex
errors and background crashes; an updated jQuery; dark mode; `/new` and `/dupes`
commands; and an option to group the list by window. *6 waiting.*

**[Tab Snap](https://github.com/tdj28/tab-snap)**: exports and archives your open tabs.
Fixes for exports that got cut short, CSV quoting, `file://` links, and settings that
didn't stay saved; tab groups kept on export; and a lighter, refreshed popup. *5 waiting.*

#### Web services and Telegram bots

**[Blot](https://github.com/blotcms/blot)**: turns a folder into a website. Security
and correctness fixes: imported images, PDFs and audio now download through its
"airlock" proxy (closing a known server-side request forgery gap), payment webhooks can verify signatures,
account updates and one-time tokens are atomic, synced file trees are validated, and
iCloud sync fails closed instead of silently unpublishing posts. *12 merged.*

**[Med Reminder Bot](https://github.com/GreyWolfDev/medreminderbot)**: a Telegram bot
that reminds you to take your medication. Checks on time zones and list paging, handling
for Telegram rate limits and blocked users, a polling loop that survives a failed pass,
a clean shutdown, per-user limits, no more logging of named users' doses, and a `/forget`
command that deletes all of a user's data. *15 waiting.*

**[update-checker](https://github.com/lkd70/update-checker)**: a Play Store update
checker for Telegram. I added the missing Play Store link to its README. *Merged.*

---

The forks install through [BRAT](https://github.com/TfTHacker/obsidian42-brat) too.
Issues and ideas are welcome on any repo.
