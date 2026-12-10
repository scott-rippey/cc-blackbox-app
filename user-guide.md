# CC Blackbox User Guide

How to use the app, task by task. For the at-a-glance feature list see
[`features.md`](features.md).

## First-time setup

1. Launch the app. The **Workspace Picker** appears.
2. Click **New Workspace**, then **+ Open your first project** and pick a
   project folder (one git repo, not the folder that holds all your projects;
   that would register as a single project and every session under it would
   report as that one project). The first pick fills in the workspace name;
   edit it if you like. **+ Add another project** puts more projects side by
   side in the same workspace, now or later. Then **Create & Open**.
3. Go to **Settings** (title bar) and click **Install hooks…** in the
   *Claude Code Hooks* card. Review the side-by-side diff of
   `~/.claude/settings.json` and click **Apply**. Without hooks installed,
   sessions still run but nothing is recorded.
4. Check the *Model Prices* card. Cost math uses this table; edit any row
   (click it) or **+ Add model** if you use a model that isn't listed.

The app remembers your last workspace and reopens it on launch. The
`<workspace name> ▾` button at the top right returns to the picker. Hover a
workspace row in the picker for **✎ Rename** (the name defaults to the first
folder you added) and **✕ Remove**.

## The Cockpit

The **Cockpit** view starts as Explorer (left), an Editor with Browser and
Simulator tabs over the Visualizer (middle), and the Terminal with its
Terminals list (right). Every pane has a title tab, and you can move it:
drag the title and drop it on the edge of another pane to split that pane,
onto the tab strip or the middle of another pane to stack the two as tabs, or
on the outer edge of the Cockpit for a new column or row. Drag a title
along its own tab strip to put the tabs in the order you want.
The little ✕ on a title hides a pane; the **View** menu brings it back, and
**View → Reset Cockpit Layout** puts everything back where it started. The
Browser (**⌘⇧B**) and the iOS Simulator (**⌘⇧I**) are panes too, open as
tabs beside the Editor until you close them. File tabs move the same way:
drag one onto a pane's edge to get a second editor side by side (it closes
itself when its last file does). Nothing is lost by a move: terminals keep
their scrollback, editors keep unsaved edits, the browser keeps its page.
Drag the dividers to resize. The arrangement, sizes, and open files are
remembered per workspace.

- **⌘P**: quick-open any file by name.
- **⌘⇧F**: full-text search across the workspace (ripgrep, honors
  `.gitignore`). Results show `path:line`; Enter or click opens the file.
- **⌘⇧O** (File → Add Folder to Workspace…): add another root; a shell tab
  opens in it automatically, and if the folder isn't tracked yet you're asked
  once whether to track it (with an optional client tag). The same ask
  appears for new workspace roots; Skip is remembered, and **Settings →
  Projects** can track anything later.
- **Settings → App font size** zooms the entire UI below the title bar. The
  slider previews on the Appearance and behavior card; **Apply** resizes the app in one
  jump. The title bar (window buttons, recording dot, view tabs) keeps its
  normal size at every setting, like a native toolbar.
- **Folder moved.** If you rename or move a tracked folder outside the app
  (Finder, or a sync tool on another Mac), the app finds it again on its
  own: at launch, or the next time Claude runs inside it, it points the
  project at the new location without asking, because it can be certain it
  is the same folder. The project, its history, client tag, agents and
  workspace entries move over; nothing splits into a second project. It
  only asks when the new location already holds another tracked project
  (see merging below), and **Not now** there keeps things as they are and
  does not ask again for that destination. If the app could not find the
  folder (it was moved before this version ever saw it), the row shows
  "folder not found · folder moved…": click it and pick the folder yourself.
  Opening a moved folder again (as a workspace root, from File → Add Folder
  or by launching Claude in it) reconnects it to its project silently when
  the app can be certain it is the same folder, even after it was removed
  from the workspace and moved somewhere else entirely.
  If the new location is already tracked as its own project, the app offers
  to merge the two; the duplicate's sessions and agents join the original
  and the extra entry goes away. A project that only came from your other
  Mac (its folder was never tracked here) pointed at a folder this Mac
  already tracks simply joins that project, no merge question. Prefer renaming from the Explorer when you
  can; these are the catch-ups for renames the app did not see.
- **Settings → Projects → Remove…** takes a folder out of the app for good:
  its recorded sessions and cost history, any transcript copies synced from
  another Mac, and its agents and runs. The dialog shows exactly what goes
  and asks you to type the project name. The folder stays in your workspace;
  it just stops being tracked, and the app will not ask to track it again.
  Removing is per Mac: sessions synced from another Mac return on the next
  sync unless you remove the project there too.

## Working with files

Click a file in the Explorer to open it. Right-click for the full menu:
open, reveal in Finder, copy (relative) path, new file/folder, rename,
delete, and, on a root, remove it from the workspace. Removing a root
closes that folder's terminal tabs too; if a Claude session is running
there, the app asks before ending it. Nothing on disk changes. Renaming a root
folder renames it on disk and moves everything that knows the folder with
it: the project, its recorded sessions and cost history, the client tag,
its agents, and every workspace that lists it. Nothing to re-add, no second
project. Delete asks first,
then moves the file or folder to the Trash, so you can put it back from
Finder if you change your mind. If you would rather it stopped asking, switch
on "Don't ask again" in that dialog; **Settings -> Appearance and behavior -> Ask before
deleting a file** turns the prompt back on.
With several roots, drag a root folder's header up or down to reorder them;
the order sticks with the workspace.

Editor behavior by file type:

- **Code**: syntax-highlighted editor. **⌘S** saves; enable
  **Autosave** in Settings to save 800 ms after you stop typing.
- **Markdown**: toggle **Edit** / **Rendered** at the top right.
- **HTML** (`.html`, `.htm`): toggle **Edit** / **Rendered**. Rendered shows
  the page with its styles and images, from your current text, saved or
  not; it reloads by itself when the page or a file it loaded changes on
  disk, and **Reload** loads it again by hand. A page's JavaScript does not
  run until you turn on **Run scripts** for that file, because an HTML file
  can be someone else's code: a cloned repo, a download. The switch is for
  what is on screen right now: it starts off every time you open a page,
  goes off when you switch to Edit, and it turns itself off when the page or any file it loaded (its scripts,
  styles, data) changes on disk, whoever changed it: your save, Claude, a
  `git pull`. The bar then says "Files changed: scripts are off." until you
  turn them on again. Turn it on for your own pages and the ones Claude
  makes. With
  scripts on, the page still runs walled off: it cannot reach CC Blackbox,
  files outside its project, hidden files like `.env`, or key and
  credential files; it loads only web files from its project plus
  libraries from cdnjs, jsDelivr, unpkg and Google Fonts; its links and
  popups go nowhere; and it gets no camera, microphone or location. Those
  walls block the usual ways a page sends data out, not every one (a
  running page could still reach the internet through those library sites
  or WebRTC), which is why scripts stay off until you choose. Paths that
  start with `/` mean the root of your disk, so a page written for a web
  server's root needs that server.
- **JSON**: toggle **Edit** / **Tree** (collapsible tree view; JSON linting
  in the editor).
- **PDF / images / DOCX**: rendered previews. Binaries show an info card
  with **Reveal in Finder**.

If a file changes on disk while your tab is clean it reloads silently. If you
have unsaved edits, a banner offers **Reload from disk** or
**Keep mine (overwrite)**. Deleted-from-disk files offer
**Recreate with my content**. Files over 2 MB open read-only with a
**Load anyway** option.

## The Browser

The Browser tab sits beside the Editor (**⌘⇧B** or View → Browser brings it
forward, and brings it back if you closed it): a real Chromium browser you
can drag anywhere in the Cockpit like any other pane. Type an address and press
Enter; shorthand works (`localhost:3000` becomes http, `example.com` becomes
https), and anything that is not an address becomes a Google search, so
typing `github` gets you there in two steps. This is not a preview iframe: sites that refuse to be embedded
elsewhere, like GitHub or your deployed apps, load normally here.

The toolbar sits under the tab row in two rows: every button on top, lined
up from the left (back, forward, reload and clear, then the actions, then the
**Claude driving** badge and the viewport chip), and the address bar below at
full width, right above the page. Rest the pointer on any control for a
second for a card that names it and says what it does. What the toolbar
gives you:

- **Back, forward, reload** arrows (reload becomes an **X** that stops the
  page while it is loading).
- The **open in system browser** arrow-out-of-a-box opens the current page in
  your system browser.
- The **blank page** icon clears the page back to a blank tab, so you are never stuck
  displaying whatever you last opened. The cleared page also stays cleared
  when you reopen the workspace.
- **DevTools** docks the full Chrome DevTools next to the page. Drag the
  divider to resize; the split is remembered.
- **Console** opens a capture panel under the page: console output, uncaught
  errors, and every network request with status, duration, and size. The
  badge counts errors. Capture runs all the time, even with DevTools open,
  so the history from before you opened the panel is already there.
- The **expand arrows** maximize the page to the whole window; press **Esc**
  or click the inward arrows to come back. The page never reloads when you switch around.

Each workspace gets its own browser profile (cookies and logins), and the
page you were on comes back when you reopen the workspace. Opening a file
from the Explorer or the ⌘P palette switches you back to the editor
automatically; the page keeps running behind it.

The browser is deliberately locked down: permission prompts (camera,
microphone, location, notifications, and so on) are denied automatically.
The only exceptions are fullscreen and copying to the clipboard, which
normal sites need. Popups open in the same page, and downloads always ask
where to save. For a
local dev server with a self-signed certificate, the app asks once and
trusts it until you quit. Sites that need basic auth (staging servers) get
a sign-in dialog. If a page crashes, you get a Reload button; the rest of
the app is unaffected.

### Letting Claude drive the browser

Your Claude sessions can control this browser themselves: navigate, read the
page, screenshot, click, type, run JavaScript, and read the console and
network capture. A click that opens a link waits for the new page before
reporting back (a link that would open a new tab opens in place here), and
console and network reads cover the current page unless Claude asks for the
whole history. That lets Claude verify frontend work in the same browser
you are watching, rather than asking you to check.

This is set up for you: CC Blackbox adds a single entry to Claude Code's
configuration shortly after launch, and re-adds it if Claude Code ever
overwrites it. Outside CC Blackbox that entry stays dormant and never
connects, so it is safe to leave alone. If you would rather not have it at
all, Settings has a Browser Control (MCP) card with an Uninstall button, and
that choice sticks across restarts until you click Install again.

After that, the first time a Claude session in a terminal tries to use the
browser, you get a one-time Allow / Deny prompt for that tab. Allow lasts as
long as the tab is open; Deny sticks until you close and reopen it. This
applies to both ▶ Claude tabs and a `claude` you run in a plain shell. The
permission belongs to the Claude process that asked: if some other program
in that tab later tries to use it (a script, an npm install), it is refused
and a notification tells you.
While Claude is driving, a **Claude driving** badge appears in the browser
toolbar; it disappears when Claude finishes that turn, or after 30 seconds
with no browser action. When Claude tests a layout at another size (a phone, a tablet, a
wide desktop), the page appears centered in the pane at that size and a chip
such as **390 × 844 · mobile** appears in the toolbar. Click the chip to put
the browser back to the pane's size; it also resets on its own when that
Claude session ends. Because the browser holds your logged-in sessions, only allow it for
work you trust. Everything Claude does is recorded in the session timeline
like any other tool.

## The Simulator

The Simulator tab sits beside the Editor (**⌘⇧I** or View → Simulator brings
it forward, and back if you closed it), showing an iPhone or iPad running in
Apple's iOS Simulator,
streamed live into the app. There is no Simulator window to manage: the
device runs headless and this pane is its screen.

The strip at the top is the setup check, and it never goes away. When
everything is in place it reads as one green line naming what the feature
runs on (your Xcode version, the iOS runtimes, the driver version). When
something is missing it opens into a checklist:

- **Xcode** with the iOS platform (free from the App Store).
- **iOS runtime**: at least one simulator runtime. The row gives you the
  `xcodebuild -downloadPlatform iOS` command if none is installed.
- **Homebrew**: how the driver installs. Advisory; the pane works without
  it once the driver is present.
- **Simulator driver**: baguette, a free open-source tool that streams the
  simulator screen and delivers taps. The row's **Install baguette** button
  opens a terminal with `brew install baguette` typed in; you press Return.
  Copy does the same without the terminal. Apple Silicon only.

Click the line to see the rows any time; ↻ re-checks.

The rows also keep an eye on versions. Once a day the app checks whether a
newer Xcode is in the App Store, whether an iOS runtime matching your
Xcode's SDK is installed, and whether Homebrew has a newer driver. A row
that is behind reads "26.3 · 26.6 available" with the matching button:
**Open App Store**, the runtime download command, or **Upgrade** (which
opens a terminal with `brew upgrade baguette` typed in; the row also says
which driver version the app was tested with). The green line stays green;
an available update is information, not a fault. ↻ asks again.

The toolbar sits under the tab row: the device menu, its state and Boot or
Shut down on the left; the **Claude driving** badge, the stream settings and
maximize on the right. It wraps onto a second line on a narrow pane rather
than squeezing. The device's own buttons sit on a rail beside the screen,
like the buttons on the side of a real phone (under the screen when the
pane is narrow). Rest the pointer on any control for a second for a card that names it, says what
it does, and shows its shortcut.

What the toolbar and the rail give you:

- **The device menu** lists every iOS simulator on this Mac, grouped by
  runtime, with a dot on the booted ones. Picking a shut-down device boots
  it (a few seconds). Each workspace remembers its device.
- **● live / ○ off** shows the real state; **Boot** and **Shut down** do what
  they say.
- On the rail, the **house, padlock and speaker** icons are Home, Lock, and
  volume up and down; the shortcuts are Simulator.app's own (**⌘⇧H**,
  **⌘L**, **⌘↑ / ⌘↓**) while the screen has focus.
- The **camera** on the rail saves a full-resolution PNG of the device
  screen to your Desktop (**⌘S**), and a note at the top of the screen says
  the file name.
- The **stream button** (a gear with "30 fps · 1/2") opens the stream
  settings: frame rate and size. Half size at 30 fps is the default and is
  easy on the Mac; full size costs more CPU. A small fps readout sits in the
  corner of the screen.
- The **expand arrows** maximize the device to the whole window; **Esc** or
  the inward arrows restore it.

On the screen itself: click to tap, press and hold for a long press, drag
to swipe, scroll with the wheel, and type once you have clicked into it;
pasting works too, including emoji and non-Latin text.

Two things to know. Quitting Simulator.app shuts its devices down (Apple's
default), so if you open the same device there and quit, the pane shows it
as off with a Boot button; nothing is lost. And when CC Blackbox quits it
shuts down only the devices it booted; anything you booted yourself is left
running.

### Letting Claude drive the simulator

Your Claude sessions can control the attached device: boot a simulator,
install and launch your build, open a URL or deep link, read the screen as
a list of labeled elements, tap by label or by coordinate, swipe, type,
press keys and hardware buttons, wait for text to appear, switch light and
dark, and take screenshots. Building the app is still Claude's job in the
terminal (`xcodebuild`); the simulator tools take over from there.

The first time a session in a terminal tries, you get a one-time Allow /
Deny prompt for that tab, separate from the browser one. Allow lasts as long
as the tab is open; Deny sticks until you close and reopen it. While Claude
is driving, a **Claude driving** badge appears in the simulator toolbar (it
disappears when Claude finishes that turn),
and when Claude attaches a device the Cockpit switches to the Simulator so
you can watch. It only ever touches the simulated device, never your Mac.
Everything Claude does is recorded in the session timeline like any other
tool.

## Terminals: shells and recorded sessions

The tab list is grouped by workspace folder: each folder gets a small
header (same order as the Explorer) with its terminals underneath, so the
terminal list mirrors your folder list. Anything outside the workspace
folders appears under Other. The tab list shows the terminals of the workspace you have open. Switch
workspaces and the list switches with you; the other workspace's shells and
sessions keep running in the background and their tabs return when you
switch back, scrollback and all, on the tab you left active. A Claude tab
always runs Claude Code's fullscreen renderer: the prompt stays pinned to
the bottom of the terminal, the conversation scrolls above it, and the
mouse works inside Claude. To get the classic renderer back, add
`"CLAUDE_CODE_DISABLE_ALTERNATE_SCREEN": "1"` to the `env` block of your
`~/.claude/settings.json`; it outranks the app's setting.

You can also open a file from Finder: right-click it, choose Open With,
and CC Blackbox is listed under Recommended for text, configuration, and
source files (or drop the file on the Dock icon). It opens as an editor
tab; a file outside your workspace folders opens as a standalone tab that
lasts until you quit.

When you paste an image into Claude (ctrl+v), or a photo arrives from your
phone, a thumbnail appears in a row
at the bottom of that tab, numbered like the `[Image #1]` tag in your
prompt, so you can see what you are about to send. Wide screenshots stay
wide and tall ones stay tall. The row clears when you send. Two things it
cannot see, because they happen inside Claude's prompt box: if you delete
an `[Image #n]` tag, its thumbnail stays until you send; and if you press
Esc right after sending, Claude puts your prompt back with its images
while the row shows only images you paste after that.

Right-click in a terminal for Copy, Paste, and Select All (right-click also
selects the word under the pointer, so right-click a path and Copy works in
one motion); the editor's right-click menu adds Cut. Inside a Claude tab,
Claude Code handles the mouse itself: click in the prompt to place the
cursor, drag to select (it copies on release). To make a native terminal
selection instead, hold Shift or Option while you drag.

Click a web link in a terminal and CC Blackbox asks before opening it,
every time. The dialog shows the full address and the site it really goes
to (a link's text can say one thing and point somewhere else). Choose
**Open in default browser**, **Open in CC Blackbox** (the link loads in the
Browser pane and replaces the page that is there), or **Cancel**. Only web
links open; a link to a file or another app does nothing. One of the two
Open buttons is highlighted, and Enter picks it: choose which in
**Settings → Appearance and behavior → Terminal links highlight**. The
dialog still appears every time.

The Terminals list (a pane of its own, on the right by default; the terminal
viewport is a separate pane so the two can sit apart) has two spawn buttons:

- **+ Shell**: a plain login shell. With multiple roots you pick which
  folder. Opening a workspace starts one shell per folder, so the list
  begins one-to-one with your folders. Typing `claude` in a shell records
  it like a ▶ Claude tab (the tab grows the recording lamp while it runs):
  recording starts when the folder is a tracked project; in an untracked
  folder the app asks **Track this folder?** once, and the *next* claude
  run there records. The shell itself (your commands, other tools) is
  never recorded, and no client credentials are injected into shells.
  Under each folder header the tabs are named by kind, **Shell** or
  **Claude**, and hovering a tab shows what opened it (opening the
  workspace, the Shell button, a resume, your phone, and so on).
  Double-click a tab to give it your own name; Enter saves, Esc cancels,
  and an empty name puts it back to Shell or Claude. A named session shows
  that name on your phone too (and a name given on the phone shows here),
  and it comes back when the session is resumed. A named shell comes back
  with the folder's shell the next time you open the app.
- **▶ Claude**: a dedicated Claude tab, via the **Launch Claude** modal.
  Both tab types record; the dedicated tab adds three things. First, a
  guaranteed clean launch: no shell in between, so nothing in a shell
  profile can interfere. Second, the multi-client feature: the session
  gets the project's client **Vercel account** injected automatically, so
  Claude working on client A's project reads deploys and logs as client A,
  on client B's project as client B. A plain shell only ever has your own
  Vercel login; client accounts never reach shells. Third, Claude Code's
  **fullscreen renderer**, always on: the prompt stays pinned to the bottom
  of the terminal, you can click to place the cursor and drag to select
  inside Claude, and scrolling is tuned for this terminal (a `claude` typed
  in a shell uses whatever renderer Claude Code picks on its own). If you
  manage one account for yourself, the first two make no difference; the
  moment you manage clients, ▶ Claude is the switch.
  The modal:
  - **Workspace folders** lists your roots and any tracked projects in them
    (with the current git branch). **Launch** starts the session; on an
    untracked folder it first asks **Track this folder?** once: type an
    optional client and press Enter (or Skip; the session launches either
    way). Because the ask happens before the session spawns, a client tagged
    here means this very first session already carries that client's
    credentials.
  - Each project row keeps an inline **Client** field for quick edits.
  - **Other projects** lists every tracked project outside this workspace.
    Launching one adds its folder to the workspace at that moment, so the
    files appear in Explorer next to the new terminal; remove the folder
    from Explorer later like any other if you no longer want it.
  - **+ Track a folder** registers a folder anywhere on disk as a project
    (same ask). It then appears under Other projects, ready to launch.

A live Claude tab shows a lamp and a glow border. They pulse while Claude is
working and hold still (lit, small glow) while it waits for you, so an idle
app uses no GPU; the Sessions view's live graph and Ops Board follow the
same rule. When Claude finishes
or asks for input on a background tab, that tab gets an amber dot; if the
window is unfocused you get a native notification instead. You get one
"waiting for your input" notification per turn, and only for that tab's own
session (a code review or another claude process the tab spawns never
triggers one); a permission ask always notifies, even from one of those. When the process
exits the tab flashes green and removes itself. Drag a tab up or down the
list to reorder; the order sticks, even across a window close-and-reopen.

**macOS folder permission.** Folders in Documents, Desktop, or Downloads are
gated per app by macOS. The first time you pick one, macOS shows its
permission prompt; click Allow so sessions can run there. If access was ever
denied, launching a session in that folder shows a dialog naming the blocked
path, with an **Open System Settings** button that lands on Privacy &
Security → Files and Folders. Flip CC Blackbox on for the folder and launch
again.

**If a session dies right after launch**, open it in Sessions: the detail
view shows "Session exited at launch: captured output" with the exit code
and whatever the process printed before it died. If Claude Code itself isn't
installed, launching a session says so directly, with a button to the
install page. And if the Hooks card in Settings ever shows an amber
"outdated" script state after an update, click Reinstall hooks once to pick
up the current version.

### Vercel access per client

Client work usually means client Vercel accounts, and Claude is far more
useful when it can reach the right one: reading deploy logs, inspecting a
failed build, checking env vars, without you pasting a token into the chat
(where it would land in the recorded transcript) or keeping it in a file in
the repo.

The tie-in works through the client tag. Assign a client to a project (the
**Track this folder?** ask does this the moment a folder enters the app,
**Settings → Projects** edits it any time after, and **+ Add client…** in
the Client Credentials card creates a client directly, handy for connecting
a credential before any project wears the tag), then connect that client's
Vercel once: **Settings → Client Credentials → Connect Vercel…**. Your
browser opens Vercel's authorization page; sign in if needed, click
**Allow**, and the credential arrives back in the app automatically,
assigned to that client. (Prefer a manually created token? The small
**paste token** option next to the button still takes one.) From then on,
every Claude session launched on that client's projects starts with
`VERCEL_TOKEN` already in its environment; the `vercel` CLI and API are
authenticated as that client from the first command. A companion variable,
`CCB_VERCEL_CLIENT`, names the client next to it (and `CCB_VERCEL_TEAM_ID`
names the Vercel team for team installs), so if Claude inspects the
environment it can see the token was placed there by CC Blackbox for that
client rather than left behind by a shell profile. Nothing else is set:
the token alone is what the Vercel CLI and API need to land on the right
team.

The scoping is deliberate: the token reaches only that client's Claude
sessions. Plain shells never see it, other clients' sessions never see it,
and it never enters the database; it lives only encrypted in the macOS
Keychain. **Verify** confirms a stored token works using a read-only check.

Credentials can die outside the app (revoked, rotated, expired). The app
checks for that on its own: if Vercel rejects a stored credential, the
client's row turns red with an "invalid since" date, you get a single
notification (clicking it opens Settings), and sessions on that client's
projects fall back to your own Vercel login until you **Reconnect…** or
paste a fresh token. A network hiccup never marks a credential invalid;
only a definitive rejection from Vercel does.

## Watching a live session

The Cockpit **Visualizer** follows your active Claude tab:

- **Live Feed**: every event in plain English (prompts, tool calls with
  timing, failures, subagents, compaction), newest at the bottom. A line
  too long for the pane ends in "…"; hover it for a preview, or click it to
  open the full prompt or command, which you can scroll and copy. Click a
  file path to open it. Replay and the Sessions detail feed work the same
  way.
- **Files Touched**: per-file read/edit counts.
- **Heatmap**: the directory tree tinted by activity.

The Explorer also lights up in real time: blue dots on files being read,
pink on files being edited.

For the full picture, open the session in the **Sessions** view while it
runs: the **Activity EKG** (event-density waveform with prompt, failure, and
compaction markers) and the **Ops Board** (orchestrator orb, one card per
live subagent, working-set files, last report) update live. When Claude
finishes a turn, asks permission, or you press Esc, the orb turns amber and
reads WAITING, "waiting for input", until you send the next prompt.

## Reviewing past sessions

**Sessions** lists every recorded session with project, client, branch, date,
duration, tokens, and cost. Click a column header to sort by it (dates and
numbers start biggest first, text A to Z; click again to flip); sorting
happens in the database, so "most expensive" really is the most expensive of
all your sessions. Two hundred rows load at a time; **Load more** at the
bottom appends the next two hundred in the same order. The search box is
full-text over everything the session did (every command, file, prompt)
plus titles, sorted the same way; the ✕ inside the box (or Esc while typing
in it) clears the search and brings the full list back. Click a row to open it.

To delete a session, click the ✕ at the end of its row (or **Delete…** in
its detail page) and confirm; its events, token usage and cost history are
removed. Agent run records stay, with their session link cleared. Rows
marked "(no prompt typed)" are sessions where Claude was opened and closed
before you typed anything; when any exist, a **Delete N blank sessions**
button next to the count clears them all at once. You will rarely see them
now: a Claude tab that opens and closes with nothing typed is dropped on its
own the moment it ends, so it never reaches the list. The ones that remain
are endings the app keeps deliberately, such as a crash or a quit. A session that is still
recording cannot be deleted. Deleting is per Mac: a session synced from
another Mac comes back on the next sync unless you delete it there too.

In a session's detail page:

- Rename it via the title field (saved on blur). Untouched titles follow
  the last prompt you typed; a rename sticks.
- The stat strip shows model, duration, token breakdown, and cost. If usage
  is missing, **re-import usage** retries the transcript import.
- **↻ Resume**: continue the conversation in a new recorded Claude tab.
- **⚡ View run report**: appears when the session was a harness run; jumps
  to that run in the Agent Harness.
- **▶ Flight Playback**: replay the session as an animated timeline in a
  full-screen overlay (the app stays put behind it). Transport controls:
  play/pause, back-to-start, speeds 1×–100× (default 10×), and a scrubber.
  Tabs: **Ops Board**, **Feed**, **Heatmap**, and **Timeline** (a per-tool
  swimlane of every tool call, failures in red). The **Feed** weaves the
  real conversation (your prompts, Claude's replies) between the tool events
  as the clock advances. **✕ Exit playback** or **Esc** returns you exactly
  where you were.

## The Agent Harness

**Agent Harness** runs headless Claude Code agents: saved prompts with
explicit permissions, run on demand or on a schedule, every run recorded like
any session. The page is two columns: agents on the left (each row shows its
project, schedule, a dot while it runs, and a badge when it needs you: an
ask waiting, changes to review), the selected agent's runs on the right
with its header (Run, Edit, Decisions, Delete). **All runs** at the top of
the left column lists every run of every agent, with filters for running,
to review, and failed. What needs you sits above the list: parked asks as
cards, runs with unreviewed changes as lines with a Show button. Drag the
divider to resize the columns; a narrow window turns the agent list into
chips above the runs.

### Creating an agent

Click **+ New Agent**:

1. **Name** and **Project** (the folder the agent runs in; **Folder…**
   registers a new one).
2. **Prompt**: click the preview box (or its **✎ Edit prompt** corner) for
   the full-screen editor: markdown highlighting, the `{date}` `{time}`
   `{project}` `{branch}` slots highlighted as you type, a character counter,
   and a **▶ Preview filled prompt** toggle that shows the prompt exactly as
   it would launch right now (today's values, current branch).
3. **Model**, **Effort**, **Max turns** (default 50), and **Budget cap ($)**.
   The effort list adapts to the chosen model, and the cap stops the run when
   the client-side cost estimate reaches it (an estimate, not billing, so it
   works on a Claude plan; empty = no cap).
4. **Structure**: two cards. **Auto** (default): one prompt, and Claude works
   alone or spins up built-in helpers (Explore, Plan, general-purpose) as it
   sees fit. **Orchestrator + crew**: your prompt stays the task and drives
   the orchestrator; crew members run as subagents, report their results back
   to it, and it writes the final report. Delegation is automatic, routed by
   each member's description. Switching back to Auto removes the crew (it
   asks first).
5. **Crew** (in Orchestrator + crew): **＋ Add subagent** to give the agent
   named specialists it can delegate to; they run in parallel. Per subagent:
   - **Name** (lowercase-and-hyphens, e.g. `code-reviewer`): this exact name
     shows up on the Ops Board while the run is live.
   - **Description** (required): the orchestrator decides when to delegate
     based on this, so write it like a job posting.
   - **System prompt** (optional), **model** (inherit or any catalog model,
     e.g. a Fable orchestrator with Opus and Sonnet workers), **effort**, a
     tools preset: **All tools** or **Read-only** (Read/Grep/Glob, for
     reviewers and researchers that must not change files), and
     **🏝 Sandbox: own worktree**: on top of wherever the run works, this
     member gets its OWN temporary git worktree so its edits can't collide
     with the orchestrator's or other members' (auto-cleaned if it changes
     nothing).
6. **Run permissions**: ONE envelope for the whole run: the mode and extra
   abilities govern the orchestrator and every crew member alike. Pick a
   preset:
   - **👁 Plan only**: the whole run reads and analyzes; nobody changes a
     file, even a member with all tools. Crew cards reflect this live. The
     member tools presets still matter here: they pick which tools EXIST for
     a member (All tools keeps shell/web reach for exploring; Read-only is
     pure file reading), while the mode governs what those tools may do.
   - **Supervised** (recommended, and the default for a new agent): file
     edits are auto-approved run-wide; anything beyond the abilities you
     allow below pauses the run and asks you. The ask shows on the run row
     and as a notification with the exact command, file or URL; answer
     **Allow**, **Allow for this run** (offered when Claude suggests a
     pattern, shown on the button's tip; that pattern stops asking for the
     rest of this run), or **Deny**. No answer in 10 minutes counts as Deny.
     The run's 30-minute clock stops while an ask waits. A Supervised agent
     cannot be scheduled, since nobody is there to answer at 2am; the editor
     says so when you try. After updating to 4.16.0, open Settings, Hooks
     and click **Reinstall hooks** once; until then a Supervised run refuses
     to start and tells you why (tabs and the phone keep working).
   - **✎ Edit files**: file edits auto-approved run-wide; anything not
     allowed below is refused.
   - **⚡ Full auto**: never stops for anything. Only for agents you fully
     trust unattended.

   Then grant **extra abilities** as needed: git commands, npm commands, any
   shell command, web search, web fetch. They're granted run-wide too,
   though a Read-only member can't use them, since its toolset (Read/Grep/
   Glob) lacks the tools they need. The plain-English "What this run can do"
   summary always states exactly what the run may do. Esc closes the editor
   (with a discard warning if you have unsaved edits); ⌘↩ saves. Deleting an
   agent always asks first; it also deletes the agent's run history and
   removes its worktrees.
7. **Run in a git worktree**: the whole run (orchestrator and crew) works in
   a throwaway copy of the repo; your working files are never touched. The
   copy sits on its own branch (`ccb/<agent>/<run>`), cut from the commit
   you were on, so the run's changes are one branch. With the worktree on,
   a **Project setup** field appears: a script (for example `npm ci`) that
   the app runs in every new worktree before Claude starts, through your
   login shell, with no app tokens or client credentials in its
   environment, capped at 10 minutes. It belongs to the project, so every
   agent on that project shares it, and it saves as you type, separately
   from the agent. The run row shows its output, exit code and duration; a
   failing script fails the run before Claude ever launches. Next to it,
   **Run git hooks on commit, merge and push** (on by default) decides
   whether the app runs the repo's own git hooks when it commits, merges or
   pushes a run's changes; turn it off only if a hook needs a terminal.
   Both also live on the project in Settings, Projects.
   **Auto-retry once on failure** relaunches a
   failed run once with the same prompt (the retry never retries again).
   **Log decisions**: every process in the run (the orchestrator and each
   crew member) records its significant decisions and why as it works,
   through a private logging tool the app provides. Nothing about the log
   enters any output or any other agent, so it never changes what the run
   does. The **◇ Decisions** button in the agent's header opens the decisions
   window: its Runs tab lists the runs that logged decisions (newest
   first; click one to read its decisions, Back returns to the list), and
   its Patterns tab shows what repeats across runs (see Decision Patterns
   below). Each logged decision costs one tool turn. The tool
   arrives through the same config entry as browser control (see Letting
   Claude drive the browser), so that entry must be installed. In a Plan
   only run, Claude Code refuses the tool call itself, but the decision is
   still recorded the moment it is made, so the log works in every mode.
   **Decision Patterns**: once the first analysis has run, the window
   opens on Patterns (before that it opens on Runs, with Analyze now on the
   Patterns tab). After each run that logs decisions the app runs one
   Claude pass (Haiku, a few cents; the status line under the title shows
   when it ran, the model, the cost, how many decisions it read, and how
   long it took) that names the recurring themes; every number on the
   screen is then computed from the recorded log. Top to bottom: KPI tiles,
   a decisions-per-run strip (one bar per run, colored by how the run
   ended; click a bar to read that run), **What it keeps choosing** (each
   theme with its count, the runs it touched, a per-run trend, crew,
   outcome and cost share; click a count for the decisions, a runs figure
   for the runs), **Where it wavers** (the same question answered
   differently; click an answer for the runs that chose it), **Suggestions**
   (lock in, forbid or clarify lines with the evidence behind them; **Add
   to prompt** puts the line into the agent editor with the prompt editor
   open at the new line, and you still press Save; **In prompt** means the
   agent already carries it), **Applied** (lines you added, with the runs
   since and a verdict: stopped, reduced, unchanged, holding, slipping,
   settled, still wavering, or too early to tell), and **Analysis history**
   (every pass with its cost; click a row for the raw answer, which is how
   you read a failed pass). Badges warn when new decisions or a prompt
   change landed after the last pass; **Refresh** runs the pass now, and
   the whole thing costs cents per run. Nothing from this analysis is ever
   shown to the agent; it only reaches a prompt when you save it.
8. **Schedule**: Manual only, Daily, or Weekly at a set time. Schedules fire
   only while the app is open; missed times are skipped. At most 3 runs
   execute concurrently, and each run is killed after 30 minutes. A
   Supervised agent cannot carry a schedule; pick Edit files or Full auto
   for anything that runs while you are away.

### Runs

**▶ Run** in the selected agent's header opens the launch sheet: pick the project this
launch runs on (the agent's own, another tracked project, or **Folder…**
for one not tracked yet), check what is about to run (model, permissions,
worktree, caps, crew, and the project's setup script, with **Add one…** if
there is none), then **Launch** (or Enter). Scheduled runs skip the sheet.
Each run is one line in
the right column: status, when it started, how it was triggered (manual,
scheduled, retry), elapsed time, cost, what it changed and where that
stands, and a project chip when it ran somewhere other than the agent's
own project (in All runs, the agent's name too). Click the line to open the
run in place: launch-config pills (model, effort, permission mode, crew
size, caps; snapshotted at launch, so editing the agent later never
rewrites what a past run actually used), a live "what it's doing now" line
while running, the report (the agent's final message) rendered as
markdown, click to expand, **Copy report** for the markdown source, and
the run's buttons. A run you just launched, or one you jumped to from
Sessions, opens itself. A worktree run's row also says
what it changed ("4 files +132 −18", or "no file changes" for a report-only
run) and where that stands (Not reviewed, Merged, PR opened, Discarded),
and a run that ran a project setup script shows a **Setup** line with the
exit code and time; open it for the script's output.

- **Review** (a worktree run with changes): opens every changed file as a
  diff, split or unified, with the run's branch and the change count in the
  header. Pick a file on the left; **Open in editor** opens that file from
  the worktree in the Cockpit. The commit message is prefilled from the
  report's first line; edit it as you like. Then one of three verbs:
  **Merge into** (your branch) commits the worktree's work on its branch, merges
  it into the branch your checkout is on as one merge commit, and removes
  the worktree. It stays disabled while your checkout has uncommitted
  changes (the button's tip lists them; commit or stash, and it re-checks
  when you come back to the window). If the worktree itself changed since
  the run ended (a file you or a build dropped in), Merge and Open PR stop,
  name the files and refresh the list, so you review exactly what ships
  before clicking again. A merge conflict backs out so your
  checkout is exactly as it was, lists the files, and offers **Resolve with
  Claude**: the run resumes in its worktree with a rebase-and-resolve
  instruction typed for you, and you merge again once the branch is clean.
  **Open PR** commits, pushes the branch to origin and opens GitHub's
  compare page in the Browser pane (for a remote that is not GitHub, it
  pushes and tells you the branch name). The worktree stays until you
  remove it; the branch stays because it is the PR. **Discard** removes the
  worktree and its branch and nothing else, after a confirm. After Open PR
  the row's button reads **View review**: the diff again, plus the PR page.

- **Asks** (Supervised runs): while the run waits for you, a highlighted
  card on its row shows what it wants to do and a countdown, with
  **Allow** and **Deny**, plus **Allow for this run** when Claude offers a
  pattern. A long command or input
  is previewed and says how much is cut off; **Show full** opens the whole
  thing on the card so you can read it before answering. The same ask arrives as a
  notification; clicking it lands on the run. Every ask and its answer
  stays listed on the run afterwards.

- **▶ Watch live** (while running) jumps straight to the run's live session
  detail: the Ops Board with one card per subagent, the Activity EKG, and the
  full event feed. After the run, **View session** opens the same recording.
- **Cancel** stops a queued or running run. **↻ Re-run** launches a new run
  with the exact same prompt and launch config.
- Failures are explained in plain language: a 30-minute timeout, a crash, a
  launch failure, and "App was closed mid-run" each say so. If a run finishes
  or fails while the app is unfocused (or closed to the dock), a native
  notification tells you which agent and how it ended.
- **Reveal worktree** / **Remove worktree** manage a finished run's worktree.
- **◇ Decisions** (agents with Log decisions on): opens the agent's
  decisions window straight into this run. Each entry names who logged it
  (orchestrator or a crew member), what was decided, why, and what was
  rejected. It grows live while the run is going.
- **⚡ Act on run**: the follow-through move. It resumes the run's
  conversation in a new recorded interactive tab, with everything the agent
  learned intact. Choose where it acts (in the worktree, or fresh in the main
  repo), edit the pre-typed follow-up instruction, and click
  **Open terminal →**. The instruction is typed into the prompt for you;
  nothing runs until you press Enter.

## Reports

**Reports** has two tabs, **Cost** and **Operations**, sharing one scope
row: range presets (this month → all time) plus **client** and **project**
dropdowns. Every panel below follows that scope, so "acme, last month" is
two clicks and the whole view narrows to it. The rolling 5-hour usage chip
in the corner approximates the plan's usage block and ignores the scope.

- **Cost**: group by client, project, model, day, week, or month. A row of
  tiles at the top totals whatever the scope shows: total spend, sessions,
  input and output tokens, cache hit rate, and agent spend. Client, project,
  and model views draw horizontal bars stacked by model, so every name gets
  its own labeled row (a long list scrolls instead of squeezing); the time
  views keep vertical columns. Each model keeps its color everywhere, model
  id variants roll up into one family row (Fable 5.1 is one line, not
  several), and clicking a bar or a table row drills into its sessions. The
  table adds **Cache %** (how much of the prompt side came from cache),
  **Agent $** (spend from harness runs), and a **Total** footer row. Click
  a row's ▸ to expand its per-model breakdown, including what caching saved
  you in dollars. **Export CSV** includes the new columns. One honest
  caveat, also shown in the UI: model rows are priced from per-message
  transcript data, so live or unimported sessions count in the session
  totals but not the model rows. Prices live in Settings and you can edit
  them; an edit re-prices all recorded history, so old reports catch up
  with the current price table automatically. Updating the app can also
  shift past totals once: 4.5.0 ships corrected prices (Fable 5.1 usage
  used to count as $0, and Sonnet 5's announced price increase never
  happened), and the first launch re-prices your history with them.
- **Drill-down**: click any row (or model sub-row) and the Sessions view
  opens filtered to exactly those sessions, with a pill showing the filter.
  Dismiss the pill (or just type in search) to get the full list back.
- **Operations**: how your work with Claude actually went. **Active time**
  counts 10-minute blocks where Claude produced work, so an idle open tab
  inflates nothing. For a month or less you get a calendar: every day
  tinted by how much you worked, the total in the cell, a thin bar of which
  projects, week totals on the right; hover a day for the project breakdown
  and click it to open those sessions. For 90 days or all time you get one
  line of active time over the range (daily points, weekly past three
  months) plus a bar of the projects and their totals. **Explore** opens any
  month as a full-window calendar you can page through, with project chips
  to narrow it. Below either, the **when you work** strip shows which hours
  of the day you really work (local time; hover a bar). The **Friction** panel
  shows where things ground: permission asks and denials (ranked by tool;
  a tool with many denials is your cue for an allowlist rule), compactions
  (auto ones mean a session filled its context window), and a
  session-health line; click a project row to see its sessions. **Agents**
  sits below with run economics and logged decisions for the 30 most
  recent runs that logged any
  (expandable: what was decided, why, and what was considered instead,
  including each crew member's own decisions), and a **Decision patterns**
  line per agent (its top themes, how many questions it wavers on, when it
  was last analyzed) that opens the agent's Patterns window; the whole
  section stays out of the way when no agents ran. Not sure what a number means? Hover the
  small i icon next to any section title, or the tiles and column headers
  themselves.
- **Churn**: the most re-touched files per project (edits × sessions), a
  spec-leak detector: files that keep getting edited across sessions usually
  mark unclear specs or unstable design. Obeys the scope row.
- **Export PDF**: saves the whole scoped report as a paginated A4 document
  (summary tiles, charts, every table) and opens it. Scope it to one client
  first and the header reads as that client's report; handy for sharing.

Want the rest of the family? **Help → More Power Your Process Apps** opens
the Hangar Deck download page in your browser. Hangar Deck is the launcher
that installs and updates this app and its siblings from one place.

To send feedback about the app: **Help → Send Feedback…** opens a GitHub
issue with your app version already filled in.

New here? The app gives first-time installs a guided walkthrough when the
first workspace opens. It drives the real app as it goes: it brings the
Browser and the Simulator forward, opens the agent editor with an example
agent filled in and walks every section (structure, crew, permissions,
abilities, decisions, schedule), switches the Reports tabs in front of you,
and visits every Settings card, with the app staying fully usable throughout.
Replay it whenever you like from **Help → Show Walkthrough** or
**Settings → Appearance and behavior → Show walkthrough**.

## Your phone

CC Blackbox has an iPhone companion. Once paired, it shows every live
session on this Mac, and you can send the next prompt, answer a permission
ask, interrupt, or stop a session from wherever you are.

1. **Settings → Mobile**: switch it on and click **Pair a phone**. A QR
   code appears; it works for five minutes and pairs one phone. Scan it
   with the companion app, or copy the link into the phone. If the card
   warns that the hooks need this build's script, click its Reinstall button
   first; without it the phone can watch but not answer permission asks.
2. The phone shows this Mac's name; the Mac lists the phone with a live dot
   while it is connected and a last-seen time otherwise. Two phones can be
   paired; unpair from either side.
   The phone lists sessions newest activity first: the one that last
   changed hands is on top (you sent something, Claude finished, or
   Claude asked), and each card shows how long ago that was. This needs the phone app at
   1.5.2 or newer.
3. On the phone, open a session to watch it. Its name on the phone follows
   the name here, and the whole conversation loads when you open it. When Claude asks for
   permission, the ask appears on the phone with **Allow** and **Deny**; the
   tab here shows a small **phone** pill while the phone can answer. The
   same prompt is in the terminal the whole time: answer at the keyboard
   or on the phone, whichever is closer. The phone's turn lasts 50 seconds
   for a permission; a question or a plan gets ten minutes when the phone
   app is 1.3 or newer.
   - Questions and plans need the phone app at 1.3 or newer. An older
     phone app shows only Allow and Deny for them and cannot answer:
     answer those at the keyboard.
   - **Questions.** When Claude asks you to choose, the phone shows each
     question with its options. Tap one (or several, where the question
     allows it), or type your own answer, then **Send answers**.
   - **Plans.** When Claude has a plan, the phone shows it in full. Approve
     it into **auto mode**, **accept edits** or **ask before edits**, or
     tap **Keep planning** and say what should change; Claude revises the
     plan and shows it again.
   - **Browser and simulator.** The first time a session wants to drive
     the browser or the iOS Simulator, the phone (app 1.4 or newer) shows
     the same **Allow** / **Deny** ask the Mac's window shows. Answer on
     either; the other clears. It waits ten minutes while such a phone is
     connected, one minute otherwise. Allow lasts until that tab closes.
   - **Watch the browser and the simulator (iPad).** On an iPad, or an
     unfolded iPhone Duo, with the app at 1.5 or newer, a session's screen
     has **Browser** and **Simulator** tabs next to **Conversation**. They
     show still pictures of this Mac's Browser pane and Simulator pane,
     refreshed about once a second while the picture changes; a dot on the
     tab means Claude is driving it. It is view only. The Browser tab is
     there while a page is open in the Browser pane. The Simulator tab is
     always there once the simulator is set up on this Mac; when no device
     is running it says so, and the picture appears as soon as one is. To turn it off, open Settings,
     Mobile and switch off **Show the Browser and Simulator on paired
     devices**.
   - **Answer on the Mac** hands any of these back to the keyboard. If the
     phone was not connected when Claude asked, it shows what is waiting
     on the Mac instead. A plan too long to send to the phone in full can
     only be approved at the keyboard; the phone can still send it back
     with Keep planning.
   - **Permission mode.** The row of buttons above the message box shows
     the session's mode (Manual, Accept edits, Plan, Auto); tap one to
     switch. Needs this app at 4.20.0 and the phone app at 1.3.
4. When a turn ends, type the next prompt on the phone. It is typed into
   the tab and submitted as one line. To include photos, tap the
   **paperclip** beside the message box and choose **Take Photo** or
   **Photo Library** (up to four). Each one shows as a thumbnail while it
   sends; in the tab they appear as `[Image #n]` like a pasted image, and
   on the phone as Photo chips in your message. Needs this app at 4.18.0
   or newer. While Claude works, the send arrow becomes a red stop
   button; tap it to interrupt, exactly like pressing Esc. You can still
   type while Claude works: a send arrow appears beside the stop button,
   and the message waits, marked **Queued**, until Claude picks it up at
   its next step (this app at 4.18.0 or newer). Stopping Claude does not
   drop a queued message; Claude Code sends it right away. While a
   permission ask is waiting, answer it first. Stop (in the session menu)
   closes the tab.
5. Session names on the list follow the last thing you typed, so you can
   tell sessions apart at a glance; slash commands never become a name.
   Hold a session card and tap **Rename** to set a permanent name of your
   own; it holds on every device and in the app for the session's
   lifetime. Tap a tool row in the chat to see its full input (file edits
   show a small red and green diff); tap again to collapse.
6. To start a session from the phone, tap **+** on the session list, pick
   one of the folders in the workspace this Mac has open, type the first
   prompt, and tap **Start**. A Claude tab opens in the app and the prompt
   is sent as soon as the session is ready. Keep a workspace open on the
   Mac; if none is open, the phone tells you. With two Macs paired, the
   folders are listed under each Mac's name and the button says which Mac
   it starts on.

Good to know: prompts and interrupts are accepted only while a Claude
process is in front in that tab (a tab whose claude just exited refuses
them), permission answers travel through Claude Code's own decision
channel and can only apply to the exact prompt asked, and everything is
end-to-end encrypted through a relay that cannot read it. Push
notifications arrive when a session waits for you or ends, with the app
in the background. If the Mac's link to the relay goes silent (a network
switch, a hotel captive portal), the Mac notices within about a minute and
reconnects on its own.

## Settings reference

- **Claude Code Hooks**: install status, the resolved settings.json and
  script paths, and **Install / Reinstall / Uninstall** with a reviewed diff.
  Hooks are observe-only and env-guarded: outside CC Blackbox they exit
  instantly and silently. Your other hooks are preserved and a timestamped
  backup is written before any change.
- **Projects**: every tracked folder in one list: name, current branch,
  path, and the client tag (inline-editable with suggestions so a typo can't
  mint a second client). **+ Add project folder…** tracks anything the
  auto-ask skipped. Changing a client re-attributes that project's recorded
  history retroactively; renaming into an existing client merges histories.
  The card starts collapsed to a one-line summary (projects, clients, any
  without a client, any synced only); click the header to expand it, and
  the app remembers your choice.
- **Client Credentials**: per-client Vercel tokens: connect, verify
  (read-only), remove. Stored encrypted in the macOS Keychain, never in the
  database. Also collapsed to a summary by default (clients, connected, any
  needing a reconnect); a badge on the header flags a keychain problem or an
  expired credential even while collapsed. Why this exists and how tokens
  reach sessions: [Vercel access per client](#vercel-access-per-client).
- **Browser Control (MCP)**: the one entry the app keeps in Claude Code's
  own config (`~/.claude.json`) so your Claude sessions can reach the app's
  tool server: browser driving and decision logging both go through it. It
  is installed automatically at every launch and re-added if Claude Code
  overwrites it; the card shows status, Reinstall, and Uninstall (which
  sticks until you click Install again). Outside CC Blackbox the entry
  stays dormant and never connects.
- **iOS Simulator**: the same setup check the Simulator pane shows (Xcode,
  iOS runtime, Homebrew, driver) with a Re-check button, each row saying
  when a newer version is available with the button to get it, and how
  device shutdown and Claude's per-tab permission work.
- **Platform**: what the app runs on and whether it is current.
  - **CC Blackbox**: the installed version, when the app last checked for
    an update, and **Check for Updates** (the same check as the app menu;
    it stages an update in the background and offers a restart).
  - **Browser engine**: the Chromium the embedded browser runs on and the
    Electron it ships with. Engine updates arrive with app updates, so a
    note that a newer Electron patch is out is just information; the
    Chromium version changes only if that patch ships a newer one. A newer
    Electron line is named too; the app moves to it in a release of its own.
    The only warning is when the engine line has left its support window,
    which means the app itself is out of date: update CC Blackbox.
  - **iOS Simulator**: a one-line roll-up of the Xcode, iOS runtime, and
    driver updates listed on the iOS Simulator card.
  - The checks run once a day against the npm registry (Electron), the
    App Store (Xcode), and Homebrew (the driver); **Check now** asks
    again. Offline, the last answers stay on screen with their age.
    Nothing installs by itself.
- **Appearance and behavior**: app-wide font size (10–18 px; the slider previews on the
  card, Apply resizes the whole app; the title bar stays its normal size),
  the autosave switch, **Terminal links highlight** (which answer the
  terminal's link dialog highlights: Default browser or CC Blackbox), a **Show walkthrough** switch that runs the guided
  tour while it is on, a **Reset Cockpit layout** button (every pane back to
  its default place; also under View), and
  **Show notifications** and **Play notification sound**: the app posts
  desktop notifications when an agent finishes, a session is waiting on
  you, an update is ready, or a credential or access notice needs a look.
  Switch Show notifications off to stop all of them, or keep them and
  switch the sound off to get them silently.
  **Glass background**: the window turns genuinely transparent so your
  desktop shows through the app (subtle, still fully readable). The window
  blinks once as it recreates when you toggle; unsaved editor tabs are
  saved first (the toggle refuses if a save fails), and every terminal
  comes back as it was, scrollback included. The same is true when you
  close the window and reopen it from the Dock.
- **Model Prices**: the $/MTok table behind all cost math: input, output,
  cache read, and cache-write at 5-minute and 1-hour TTLs, plus **Long**
  for a model priced by prompt length (Haiku 5.5 shows >100k ×5: a request
  whose prompt is over 100,000 tokens pays every rate five times over).
  Click a row to edit; **+ Add model** for new models.
- **Database**: what the flight recorder's SQLite file is up to:
  - **What is kept**: the prompt, each tool's input, file paths, timings.
    A tool's output (file contents, command output, screenshots) is kept as
    its size only, since nothing in the app shows it. If your database was
    recorded before this rule, the first launch after the update cleans it
    up on its own: the title bar reads "Cleaning up the database" with a
    percentage, then "waiting to compact"; this card shows a progress bar
    that names the stage ("Removing tool output that was never shown", then
    "Waiting to compact the file until nothing is recording and no agent
    runs", followed by what is holding it up right now, such as a session
    recording in a named project), and the result stays on the card.
    Nothing to click, nothing to confirm; a quit mid-way resumes next
    launch. The compact step needs the app quiet: close the Claude tabs
    when you can and it finishes within a minute or so.
  - **Data folder**: a second line shows what else lives beside the
    database: migration backups (two are kept), update staging, and
    transcript copies pulled by Machine Sync.
  - **Storage**: size on disk, WAL size, and reclaimable space, with a
    **Compact** button (VACUUM) that lights up when there's real space to
    reclaim. Compact is refused while a session or run is active, and also
    while a Claude session is still launching, with an honest message; it
    needs the database to itself for a moment.
  - **Row counts**: events, messages, sessions, agent runs.
  - **Check now**: a real integrity check (`PRAGMA quick_check`), reported
    verbatim: `ok` in green or the exact findings in red. No invented
    health scores.
  - **Schema + backups**: current schema version and the pre-migration
    backup copies kept beside the DB. **Reveal in Finder** opens the folder.
  - **Keep history**: "Keep everything" (the default) or a 3/6/12/24-month
    window. Setting a window asks once, showing the exact cutoff date: all
    sessions that ENDED before it are permanently deleted, and Reports lose
    those months too. Live sessions and agent-run records are never touched.
    The sweep repeats daily while the app is open; heavy work (check,
    compact, sweep) runs in a separate helper process, so recording never
    stalls.
- **Machine Sync**: session history across your Macs, over your own
  network.
  - **Share this Mac** makes it visible to your other Macs and lets the
    ones you approve pull its finished sessions. Approval is explicit: the
    first time another Mac connects, a 6-digit code appears on THIS Mac's
    screen and must be typed on the other one. Revoke a machine any time;
    nothing is ever pushed to or changed on a shared Mac.
  - **+ Add machine…** is the other direction: pick one of your Macs that
    is sharing, type the code from its screen, and from then on this Mac
    pulls whatever it is missing, automatically at launch and hourly while
    both apps are open, or on **Sync now**. Only finished sessions move;
    costs, search, and Flight Playback all work on the synced copies.
    Resume stays on the source machine (the live conversation lives in
    Claude Code's own storage there).
  - Project folders that arrived only through sync are listed under
    Settings → Projects as **synced only · track here…**. Opening that folder
    in a workspace on this Mac (or clicking the badge and picking it) makes
    it a normal tracked project here, so its client's Vercel credentials
    inject into sessions on this Mac too. Until then, the client's
    credential row can look connected while sessions in that folder get no
    token.
  - The first discovery or sync triggers macOS's one-time Local Network
    permission prompt; allow it or the Macs cannot see each other. If
    discovery keeps finding nothing, check System Settings → Privacy &
    Security → Local Network.
  - Everything is encrypted in transit. Two Macs syncing both ways just
    means doing the one-time add on each of them.
- **Mobile**: the iPhone and iPad companion. Switch it on, pair a phone with the
  QR code or link, see paired phones with a live dot and last-seen time,
  unpair. A reset button appears only if the Mac's mobile identity can no
  longer be decrypted (a changed keychain); resetting means pairing again.
- **System Health**: the app's own vital signs.
  - **Memory**: total across all of the app's processes with a per-process
    breakdown, plus the main process heap. Numbers differ from Activity
    Monitor; macOS compresses idle memory, so trends matter more than the
    absolute figure.
  - **Event loop**: how responsive the main process has been (p99 and max
    latency). Sustained high numbers mean something is stalling recording.
  - **Samples**: the same numbers are recorded to the database every 5
    minutes and kept for 30 days, so a slow leak shows up as a trend.
  - **Crash reports**: on every launch the app checks whether the system
    wrote any crash reports for it since the last check (crash dumps plus
    macOS diagnostic reports; advisory non-fatal reports are filtered out).
    Anything found is shown with a **Reveal** button so the evidence is one
    click away instead of buried in a Library folder.

## Good to know

- **Closing the window doesn't quit.** Live sessions, schedules, and runs
  keep going in the dock; clicking the dock icon brings everything back,
  terminals reattached. **⌘Q** is the real shutdown: it ends PTYs, runs,
  and recording, and asks once first when something is still live. Runs
  interrupted by a restart are marked failed.
- **Updates apply on quit, never mid-flight.** The app checks for updates on
  its own (launch + every few hours, waiting for an idle moment: no
  recording session, agent run, or sync in progress). A new version is
  downloaded in the background, checksum-verified, unpacked by a separate
  helper process rather than inside the app, verified as a genuinely signed
  CC Blackbox build, and staged; you get one notification. It installs on
  your next real quit (⌘Q), or immediately via **CC Blackbox → Restart to
  Update**, which swaps the app and relaunches it. **CC Blackbox → Check
  for Updates** forces a check any time (if something is running it warns
  and offers Check Anyway; checking only downloads and prepares, the swap
  still waits for a quit); **About CC Blackbox** shows your version. If a
  step fails, the message names the cause (download, corrupted file,
  signature refused, disk space, unpack) and what fixes it; after repeated
  failures on one version the app stops retrying and points at the manual
  download. If a new version needs a newer macOS than your Mac runs, the
  app leaves it alone and tells you which macOS it needs (a notification,
  the Check for Updates dialog, and Settings → Platform); the version you
  have keeps working, and the update installs after you update macOS. After
  an update, the first launch greets you with a What's New
  window listing exactly what changed in the version you just received;
  close it and it stays gone until the next update.
- **If something crashes, the app picks itself up.** A crashed window is
  recreated automatically; your terminals, recordings, and runs live
  outside the window and keep going. If the window hangs, you get a
  dialog with **Keep Waiting** (the default) and **Reload Window**;
  reload recovers the window but discards unsaved editor changes, so it
  warns you first. If the whole app hits a fatal error it relaunches
  itself, at most twice an hour so a real problem can't turn into a
  relaunch loop. Evidence of any crash is kept locally and shown on the
  Settings Health card the next time you launch, with a Reveal button to
  the report file. And if Claude sessions were running when the app
  closed (a crash, a force quit, a Mac restart, Restart to Update, or a
  normal quit with sessions still running), the next launch offers to resume them: Claude keeps every conversation on disk, so each session
  reopens in a terminal and picks up exactly where it left off. A session
  you ran by typing `claude` in a folder's shell resumes inside that
  folder's shell (or in one new shell for the folder if yours is busy);
  a session from the ▶ Claude button comes back as a Claude tab.
- Links in rendered markdown, DOCX, and agent reports open in your system
  browser, never inside the app. A link in a terminal asks first and lets
  you pick your system browser or the Browser pane. A rendered HTML page's links and popups go
  nowhere, and its scripts run only when you turn on Run scripts.
- Folders become workspace roots or projects only through the native folder
  dialog; the app refuses paths that weren't explicitly picked.
- All data is local: `~/Library/Application Support/CC-Blackbox/ccb.db`.
  Before a new app version upgrades the database, a timestamped backup copy
  is written next to it automatically (the newest 2 are kept, since each
  one is a full copy of the file), so you can
  always roll back to an older build by restoring the copy. This is a hard
  guarantee: if the backup cannot be written (disk full, permissions), the
  app refuses to upgrade the database and tells you why instead of
  proceeding without a safety net.
