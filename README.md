# rop-manager - Installation and User Guide


---

What is Rop Sets Manager?

It's a panel inside Houdini that lets you line up your cache nodes — FLIP,
pyro, render rops whatever in the order they need to run, and then cook them all
automatically, one after another, instead of clicking "Save to Disk" on
each one by hand.

You can also keep different types of sims in separate tabs (say, one for
FLIP and one for Pyro and one for rendering etc etc), and decide which tab runs before the other.

---
Installation 

Copy "rop_sets_manager.pypanel" into your Houdini user preferences python_panels folder:

 Windows:  %USERPROFILE%\Documents\houdini21.0\python_panels\
 Linux:    ~/houdini21.0/python_panels/
 
---
Opening it

In any pane, click the little menu arrow in the corner of the tab and
choose **Rop Sets Manager** from the list.

---
Getting your caches into the list

Two ways:

- Drag the node from the network view straight into the panel.
- Select the node(s) in the network view, then click Add Selected
  Nodes.

---

What am I looking at in each row?

- ☑ checkbox - On/off switch for this cache. Unchecked = it gets skipped when you run. 
- The node's name - Which cache this row is. Double click it to jump straight to that node in the network.
- '1 - 240' - The frame range this cache will run.
- 'resume' - A little tag that shows up if Resume is turned on for this item (more below).
- Text after the name - What's currently happening: waiting, cooking, done, failed, skipped, stopped, or stale.
- The bar and numbers - How far along this cache is a progress bar plus a "120 / 240 frames" counter.

---

Tabs — running different sims separately (or together)

Each tab is its own list, like a separate to-do list. Use tabs to split up
different kinds of work - a FLIP tab, a Pyro tab, and so on.

- Click the '+' in the corner to add a new tab.
- Double click a tab name to rename it.
- Right click a tab for more options: turn it on/off, rename, add resume option or
  delete it.

**Tab order matters.** When you run everything at once, tabs run
left to right, so if you want your FLIP sims fully cached before Pyro
starts, just put the FLIP tab to the left of the Pyro tab.

A tab that's turned off shows greyed-out text and gets skipped entirely.

---

The Mode dropdown — two ways to run your caches

This is the one setting that changes how everything behaves, so it's worth
understanding:

**Save to Disk** — runs right here in your current Houdini session. A
small popup window shows what's cooking. While it's running, you can't use
Houdini for anything else until that cache finishes.

**Save to Disk in Background** — runs in a separate, hidden Houdini
process behind the scenes. You get to keep working in your file —
creating setups further, shading, whatever — while the caches run. This is usually the
one you want, unless you specifically need to watch it happen in your own
viewport.

Whichever you pick applies to everything you run, not just one cache.

---

Running things

- **Run Workspace** — runs only the tab you're currently looking at, top to bottom.
- **Run All Workspaces** — runs every enabled tab, left to right.
- **Stop** — stops the queue.
  - In **Background** mode, it stops that instant.
  - In **Save to Disk** mode, it finishes the current frame first (press
    **Esc** in Houdini if you want it to stop immediately instead).

Anything still waiting in the queue when you stop gets marked "skipped."

There's also a checkbox called **Stop on error** — leave it on, and if one
cache fails, the queue stops instead of barreling ahead into caches that
probably depend on the one that just failed.

---

Resume — don't start from scratch after a crash

ONLY USE WITH CACHES WHERE YOU HAVE CHECKPOINTING ON OR WITH CACHES THAT AREN'T A SIMULATION.

This Does Not work with usdrender_rop nodes as for them the manager directly renders via HUSK and the USD has the frame range baked in, so you've to change the frame range on the rop node in /stage to implement the range changes for render.

If a cache gets interrupted partway through — a crash, you hit Stop, the
machine restarted bla bla bla, you don't have to recache the whole thing.

Right click the item and choose **Enable Resume for Selected**. Next time
you run it, the tool checks what's already on disk and picks up exactly
where it left off, instead of re-cooking frames you already have.

---

The orange "stale" warning

Sometimes a cache says **done**, but later turns orange with a note
that says **STALE**. That means something upstream of that cache i.e. a
node feeding into it got changed after the cache finished. In other
words: this cache is probably out of date and worth re-running.

It's just a heads up, not an error, the tool won't stop you from using an
out of date cache, it just wants you to know.

---

Right click menu — quick reference

Right clicking an item in the list gives you:

- **Jump to Node** — takes you straight to it in the network view.
- **Remove Selected** — takes it out of the queue (doesn't touch any files).
- **Enable / Disable Selected** — same as the checkbox, for multiple items
  at once.
- **Enable / Disable Resume for Selected** — turn the resume feature on or
  off for the selected caches.
- **Delete Cache Output from Disk…** — actually deletes the cached files
  from your hard drive. It'll show you how many files and how much space
  before asking you to confirm. **This cannot be undone**, so use it on
  purpose.
- **Reset Statuses** — clears the "done / failed / stale" labels so
  everything looks fresh again, without touching any files.

---

The log at the bottom

That text box is just a running diary — what started, what finished, what
failed and why.

---

A few things worth knowing

- **Background mode uses whatever you last saved.** If you keep editing
  your file after pressing Run, those edits won't be part of the caches
  currently running — the tool automatically saves your file right before
  a background run starts, so this is rarely an issue in practice.
- **Render nodes (USD Render / RenderMan) are handled a bit differently**
  behind the scenes to avoid licensing hiccups. You don't need to do
  anything special for them they just work :)
- **Everything you set up sticks around.** Your tabs, the order of caches,
  which ones are on or off, and your resume settings are all saved inside
  the Houdini file itself open the file again later and it's all still
  there.

---

*If something looks off or you're not sure what a status means, the log at
the bottom almost always has the answer.*
