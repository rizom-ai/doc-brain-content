---
title: "Studio"
section: "Use a brain"
order: 1
slug: "studio"
description: "Sign in with a passkey, write notes, ask questions in Chat and invite people"
---

# Studio

Studio is the brain's signed-in workspace in the browser. It is where you read and write, see what waits for you, publish, talk with the brain and look after its settings and people. It is part of the `web` bundle and is served at `/studio` (Chat at `/chat`).

This page describes what Studio shows. For how content is stored and synced, see [Content Management](/docs/content-management).

**Looking for a particular task?** [Get back into your account](/docs/access) · [Check a note's audience](/docs/visibility#check-a-note) · [Fix a missing post](/docs/troubleshooting#post-not-live) · [Connect an assistant](#connect-an-assistant) · [Remove team access](/docs/access#leaving)

## <a name="signing-in-and-roles"></a>Signing in and roles

Studio has no passwords. People sign in at `/login` with a passkey:

- The first Admin registers a passkey through the one-time `/setup` link a new brain prints on first boot (see [Interface Setup](/docs/interface-setup#http-mcp)).
- Everyone else is invited on the **People** page and opens the invitation link. There they register a passkey, or use a brain they already have: they approve on that brain, and sign in here through it from then on.

Any signed-in person can open Studio, but what they see depends on their role:

| Role    | What Studio shows                                                                                                                                                                                        |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Public  | Read-only: what is shared with them, the brain’s published public content, and their own page, **You**. On People they are called a guest.                                                               |
| Trusted | The start page, the box, their work, the writing and files, Publishing and Chat, with the pages Trusted people may use. They read what is public and what is shared. On People they are called a member. |
| Admin   | Everything, including restricted entries and the pages only admins have: Inbox, Opportunities, Visitor questions, Visitors, Sync, People and the other settings of the brain.                            |

On a personal brain the owner is also the **Anchor**, the person the brain speaks for. A few pages, such as **LinkedIn profile**, appear only to the Anchor.

### Shared with me

An Admin can open any saved content record, such as a note, post, task, opportunity, image, PDF or EPUB, choose **Share** and give an active account read access. An invitation alone does not share anything. **Share** also offers the groups an Admin has set up on the **Groups** page: sharing with a group gives read access to everyone in it, including people added to the group later, and removing someone from the group ends it for them. The entry's file names the group, so it stays shared with it after a rename, an edit outside Studio or a rebuild; [an Admin can also name groups in the files themselves](/docs/visibility#groups). Sharing with one person is not in the file, and ends when the entry is renamed or edited outside Studio. Open **Shared with me** from the box to read and search what is shared with you or with a group you are in. It opens read-only and formatted, and does not become editable or appear in other lists just because someone shared it.

A note can also be written for a group. When you are in a group, a new entry has the field **Group** before **Visibility**: choose your group, and only its members read the entry. Everyone in the group with a Trusted or Admin account can edit it: it is in their lists and searches like any other entry, and is listed under **Shared with me** with **Edit**. Suggestions for its fields and text work on it too. Asking the brain about the entry, comments and language versions need an Admin. So does changing the title or description of an image or document kept for the group. Leaving the group ends your access to it.
A group can have guests, such as an advisor or a partner: people in it with a Public account. They read the group's entries under **Shared with me**, and when they ask the brain [over MCP or in a direct message](/docs/interface-setup), beside what is public. They do not see what is **Shared**. The rest of Studio and the [drive](/docs/drive-and-obsidian) need a Trusted account.

To let more people read a group's entry, a member who may edit it chooses **Shared** instead of the group and saves. Everyone invited in then reads it, and the group goes on working on it. This waits for **Save**: only an Admin can move it back, give it to another group or take it from this one.

Making an entry **Public** is publishing it. It takes the right to publish that kind of entry, which Admins have unless the brain says otherwise and which a brain can [give to a group](/docs/brain-yaml-reference#groupactions). Without it, **Public** is not among the choices and a new entry starts at **Shared**, unless its type starts narrower, as [an event](/docs/calendar#events) does: ask an Admin to set its visibility to Public. A group's entry made public is no longer kept for the group. You can still edit an entry that is public already.

A Public account also has a list for each type of content the brain has published, read-only. Drafts and records that are not public never appear there.

If you already have Chat access and the brain supports encrypted conversations, choose **Private chat** here to ask about up to four items at a time. The brain’s AI provider receives your question, selected text and up to eight prior exchanges. Leave items unchecked to ask a follow-up. Choose **Text summary** for a downloadable answer. These exchanges stay separate from regular Chat. When access ends, replies and summaries based on the item disappear, including follow-ups. Copies already downloaded stay on your device.

## Install Studio as an app

Open `/studio` in your browser and sign in. On desktop or Android, open **You** and choose **install Studio** under **On this device**, if your browser offers it. On iPhone or iPad, open Studio in Safari and choose **Share → Add to Home Screen**.

Studio opens in its own window and uses the same passkey sign-in. It needs a connection to read or edit content. If the brain is unreachable, reconnect and select **Try again**.

### Notifications on this device

On **You**, under **On this device**, a sentence says what Studio reminds you of. Choose its underlined words, then **Turn on**, and allow notifications in your browser. On iPhone or iPad, open Studio from the Home Screen first. The sentence is there only when the browser and the brain support notifications.

With reminders on, select **Send test notification** and go to your Home Screen. Studio waits five seconds before sending only to this device. Check for the notification and, where supported, the badge on the app icon. Acceptance by the push service doesn’t confirm the alert appeared. The test creates no Inbox item or approval request.

You can get reminders for your own Chat approval requests. Admins also get reminders for new Inbox items. The first Inbox reminder covers the next ten minutes of arrivals on that device. Studio doesn’t send a catch-up alert when the ten minutes end. Chat approval requests don’t wait for this window. You also get a reminder when an analysis you scheduled in a room is ready.

On supported devices, a **1** on the Studio icon means at least one reminder arrived since your last visit. It isn’t an unread count. Some devices show a dot instead. The badge clears when you return to Studio, without marking anything done. The preview hides the details. Tap it to open Chat or Inbox and review the request. Tapping never approves anything.

Notifications stay on in this browser for up to a year, even when your session expires. You still need to sign in to see the details. Select **Turn off** or sign out to stop them. To disconnect a different browser, open the devices under **Signing in** on **You** and select **End** beside it, even if it only still gets your reminders.

## <a name="the-sections"></a><a name="the-box"></a>The box

Every page of Studio has one box at the bottom. You write, find and ask in it, and it is how you go somewhere else. On the start page it stands in the middle.

Press `/` or ⌘K (Ctrl+K) to go to the box, or tap it. In a text, ⌘K links the selected words instead. Press Escape to leave it. What you typed stays in the box of this tab until something is done with it, also after a reload.

**With nothing typed**, the box shows your lists and what you opened lately. The lists you kept come first, then the ones most people need, such as Inbox, Tasks, Calendar and Projects, then the types the brain has most entries of. **All lists** has every page you may open, in groups:

| Group                   | What is in it                                                                                                     |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------- |
| For you                 | Inbox, Comments, Conversations, Shared with me, Notes only you can read                                           |
| Work                    | Tasks, Projects, Opportunities, Calendar, Memory                                                                  |
| Writing and files       | Notes, posts and every other type you write, Images, Documents and the brain’s groupings                          |
| Out in the world        | Publishing, Website, Dashboard appearance, Visitors                                                               |
| Guests                  | Visitor questions, Spending                                                                                       |
| What the brain works by | Profile, character, style guide, skills, prompts, playbooks, assessments, other brains, Capabilities              |
| Settings                | People, Groups, Brains, What happened, This brain, Connections, Models, Sync, Alerts, Activity, Capacity, Cleanup |

Only what the brain has and you may open is there.

**When you type**, the box lists what Enter and a click can do. The first row is what Enter does, and the arrow keys choose another:

- A question is asked: **Ask the brain**. The answer comes in Chat, or beside the page you are on, and only you see it.
- A name that is found is opened: an entry, a page, a conversation or an action, such as **New post**.
- Anything else is kept: **Keep as a note, only for you**. See [Notes only you can read](#own-notes).
- In a list, **Only tasks about “harbor”** shows what is about those words.

Shift+Enter starts a new line. If looking something up fails, asking and keeping still work, and the box says so. If what you chose cannot be done, your words stay in the box.

**Behind your initial**, at the top right, are **You**, **People** and **This brain** where you have them, light and dark, **The public site** and **Sign out**. The name of the brain at the top left leads to the start page. On other pages a number beside your initial says how much waits for you there.

### <a name="home"></a>The start page

Studio opens on the start page. Under the box are two parts:

- **Waiting for you** lists what waits. Choose a line to go to where you deal with it: open Inbox items, late or blocked tasks, suggested comments, invitations to pass on, writing that could not go out, and what people said to you in rooms. **Done** puts a message away, and **Take that back** returns it. See [For you](#for-you).
- **Where you were** lists what is not saved yet in this browser, your recent drafts and your recent conversations, newest first.

When something the brain tried did not work, a line under it says so and leads to **Activity**.

### <a name="lists"></a>Lists

Every list has a sentence as its title, such as “Tasks for everyone in every project” or “Posts that anyone can read, last changed first”. The underlined words are its filters. Choose a word to see what else it can be; a word with many choices can be searched.

- Every page opens alike: its title, a sentence that says how many there are or how it stands, then what you can do, the main button first. **New task**, **New note** and the like are that button.
- **Narrow it** has the other words a list takes, such as what it is about or its order.
- The words are in the address, so a link or a bookmark opens the same list, and Back returns to what you saw before.
- **Keep this list** puts the list with its words at the top of the box. On a phone it stands under **More**. Choose **Kept** to let it go.
- A row opens what it is about. What can be done with it stands beside it or behind **More for** its name.
- A group shows its first twelve rows, and **Show more** the rest. Long lists have pages, with **Show the next** and **Show the ones before**.
- Ask in the box to have the brain read the list, or to change what it shows: “only the ones for Mira”. See [Ask about a whole page](#ask-page).
- If a list cannot be read, it says so with **Try again**. When it was read before, what you saw stays.

### <a name="things"></a>What is open

Whatever you open has the same shape: its name, a few sentences about it, at most one main button, and then its text and what belongs to it. An underlined word in a sentence can be changed right there, such as who a task is for, or leads somewhere. **More** has everything else you can do, and **⋯** is the same for one row of a list. At the top is the way back to the list.

Some steps ask a question or show a form first. If you click away from a form with text in it, it stays open and says that it is not saved yet: send it, or choose **Throw it away**.

### <a name="own-notes"></a>Notes only you can read

What you keep from the box is a note nobody else can read, admins included. Studio keeps it encrypted under your account. It is not an entry of the brain: no search, no synced folder and no answer of the brain contains it.

- Open **Notes only you can read** from the box to see them all. A note needs a title and saves itself while you write.
- To share one, choose **Only you can read it** and say who may read it: trusted members, only admins, or anyone. It then becomes an ordinary note of the brain and leaves this list.
- **More → Delete it for good** removes it. Removing an account removes its notes.
- If you changed the note somewhere else too, both versions are shown and you choose one.

These notes need an encryption key on the brain. Without one, the box does not offer them. Trusted people and admins have them.

### <a name="work"></a>Work

- **Tasks** (Trusted, with the `action-board` add-on): what has to be done and who does it, in four parts: **To do**, **Doing**, **Blocked** and **Done**. The title says whose tasks and for which project; under **Narrow it** are one status, dropped tasks included, words to find, and the order, last changed or due first. Each part says how many tasks it holds and leads to the rest when it shows only some. What can be done with a task stands behind **⋯** on its row: **Start**, **Block**, **Mark done**, **Drop**. Open a task to change who it is for, when it is due and which project it belongs to, each by its word, and to add a note or change its text under **More**. If a teammate has already moved a task, Studio shows its new status and says so. The next step of an opportunity you pursue stands among the tasks as well, for whoever may read that opportunity. Choose it to open the opportunity, where you mark it done. It has no assignee, so your own tasks leave it out. **New task** keeps what you wrote while you move around Studio. If Studio can’t confirm a note or a new task, look at the page before you send it again. See [One page for you, others and the brain](#one-page).
  - Open a saved Public or Shared note and choose **More → Create task from note**. Review the title, details and who can read the task before you add it. The note stays unchanged, and the task links back to it. Restricted notes aren't offered, and a Shared note can't become a public task.
- **Projects** (Trusted): the work you carry together. The title says which ones: where they stand and who carries them. See [Projects](#projects).
- **Opportunities** (Admin, with the `opportunity` add-on): grants and calls, investments, partners and clients. The title says which kind and where they stand, and **Narrow it** has the project and words to find. The open ones stand in the order in which they need you: what needs something now, such as a missed deadline, a deadline within 14 days or a late decision; what to decide; what to start; what is being drafted; and what waits on others. A row has its next step: **Go for it**, **Start drafting**, **Submitted…**, **Done…**, **Won**, **Lost** or **Pass…**, which asks why. Open one for its facts, what the brain suggests and why, its text, and what belongs to it. One that needs correcting says what is wrong, such as a date that is none. In a private **Chat**, ask “Show our opportunities” to open the same page beside the conversation; see [Pages in chat](#workspaces-in-chat).
- **Calendar** (Trusted, with the `calendar` add-on): everything that has a day: events, and the deadlines of tasks, opportunities, milestones and assignments. It opens on the next two weeks. Choose the period in the title for a week or a month; a month is drawn as one. **Narrow it** has only events or only deadlines, and one project. Admins add events here. On the page **Calendars** they follow other calendars, connect Google Calendar and find the addresses other calendars subscribe to. See [Calendar](/docs/calendar).
- **Memory** (Trusted, from `conversation-memory`): the decisions and insights picked up from conversations, newest first. The title says which of the two, from which channel, and whether you see what still holds or everything ever recorded. Open one for who decided or stated it, where it came from, and what it replaced. In a channel guests can read, only what team members say is recorded, not what [guests](/docs/interface-setup#what-the-brain-shows-in-a-shared-place) say. What is new since you last looked is marked.
- **Comments** (Trusted, from `comments`): every open comment thread on an entry you can read, last said first. A row opens the entry at that thread. What the brain suggests to you from a conversation waits there until you add or dismiss it.

#### <a name="projects"></a>Projects

Open a project to see who carries it and who else works in it, where it stands, what comes next, how many tasks it has, and then its tasks, decisions, notes and everything else filed under it. Underlined words change it: choose who carries it, where it stands or what comes next. **More → Change its name or goal** is there for whoever may edit it.

- **New project** asks for a name, a goal and what it is filed under: the value its notes and tasks carry. That value cannot change later. Use the one already on your tasks or documents to bring them in. Projects uses the grouping key configured for Tasks (`projects` by default).
- **Ask to carry it** is for a project nobody carries. An Admin decides on the project or in the [Inbox](#the-inbox); until then the project says who asked, and you can take it back. A project you carry can be handed back. An Admin takes one with **Carry it**, or gives it to someone by choosing the name.
- The carrier is one team member, not a permission or an assignment to every task. Its brief does not show the carrier, and no save of it changes one: not in Studio, on the drive or from an assistant. The brief’s file in the content folder does hold the carrier, and an operator’s edit there counts.
- **Its brief** opens the project's own text. Finishing a project or putting it away leaves everything in it alone. Membership never grants access: you see only what you may read.
- The brief’s own next step is the project’s next step for everyone. When it has none, the opportunity you pursue with the earliest deadline supplies it, named as its source to those who can read it.
- Take a task nobody has yet from the task itself, by choosing who it is for. You may take one when you can edit tasks, by your role or [through a group](/docs/brain-yaml-reference#groupactions).
- **More → Follow it for me** has the brain look at the project for four weeks, also when Studio is closed. Every 15 minutes it checks the brief and up to 500 tasks, assignments, milestones, decisions, insights and reviews you can read, by their dates, status and links, without an AI model. What is worth a look stands on the project, and only you see it. It follows one project at a time and needs server encryption. Choose **follows** to stop.
- To talk about a project with the brain, see [Project reviews in Chat](#project-reviews).

An Admin can start a project from an opportunity: open the opportunity and choose **Go for it with a project**. Ask the brain for a proposal, edit the name, goal and carrier, and choose what the project is filed under. First tasks start unticked, because shared tasks show their titles to the team. The opportunity's next step is not proposed again: it shows among the project's tasks once the project has started. **Start the project** creates a restricted brief, moves the opportunity to In and adds only the tasks you ticked. If it is interrupted, check the brief, the opportunity and Tasks before adding anything missing.

Notes listed as applications on an opportunity are **Frozen** while any linked opportunity is Submitted, Won or Lost. You can read them or ask the brain for what was sent. For revisions, make a copy. Links under Sources and links to another brain do not freeze entries.

### <a name="library"></a>Writing and files

Every type you write has its own list, such as **Notes** or **Posts**. Its title says who can read the entries and in what order, and more where the type says more about itself. Choose a folder or a project under **Narrow it**, or search by title and content.

**New note**, or whatever the type is called, is the main button above the list, and the box finds it too. Where a type keeps something under headings, such as a guide, a playbook or a case study, the writing opens with those headings. A type has no **New** when its form cannot make an entry: the brain makes it itself, such as a captured link, or another page does, such as **Tasks**.

- Tasks and opportunities have no second list: [their pages](#work) are their lists.
- A series or topic shows how many members you can read. Open it to see the most recently updated entries first.
- **Images** is a grid of the brain's images, each marked when it has no alt text. Open one for its title, its alt text and the entries that use it. **Upload image** adds one. **Documents** holds PDFs and EPUBs in the same way.
- Where the brain defines groupings, each has a page with its values and the entries that carry each one, across types.
- The words of your website's pages are found in the box under **Out in the world**.

Opening an entry shows its title, a sentence or two about it, and its text:

- The sentences say who can read it, when it is due or went out, and what else its type says about itself. Choose an underlined word to change it. **All details** brings out every field, and **Put the details away** hides them again (Ctrl/⌘+\).
- Edit a document's title in its heading. A new entry's file is named after its title, shown as "Saves as …" with a **Change** link.
- A draft saves itself while you write, and so does a text that is never published, such as a note. Everything else has **Save changes**, and Ctrl/⌘+S saves anywhere. If you keep typing during a save, the new edits are for the next save. If the reply is lost, Studio checks that save without sending it again. **Save not confirmed** means you should look for the entry before trying again. Saving by itself pauses while the result is uncertain.
- **More** has the rest: its other steps, its Markdown, **Create draft from note**, **Delete this**.
- Choose **Link** to find another entry or paste a web address. Selected words become the label, not a search. Type what to look for. Changing the search removes the previous choices immediately. Tap a rendered link, press Enter on it or Ctrl/⌘-click to open it. Edit the line to change the link.
- A new image is saved separately, even before you save the writing. It uses the narrower of the saved and selected audiences. Changing the entry later does not change the image. If the entry is for a group, choose an existing image its members can read instead. Reusing an image never changes its audience.
- The writing view formats your Markdown as you work. Ctrl/⌘+/ switches to the Markdown source and back, and so does **More**. On a phone, tap **M↓** in the formatting bar while typing. `?` lists the editor's shortcuts.
- A fenced `mermaid` block is drawn as a diagram, in the writing view, in records shared with you and in Chat, in Studio's light or dark colors. In the writing view, press the diagram to edit its text. A diagram that has a mistake in it, or that would load something from another site, stays text.
- In a plain note, edit the opening title directly in the writing. When it matches the note's title, Studio shows it only once. The same holds for a note with fields, such as a project or a client, as long as its title field is empty. If the title stands further down in the text, the empty title field shows it in gray; type there to give the note a title of its own. A complete YAML header stays in the Markdown file but out of the writing and word count. Switch to Markdown to inspect the full file. Switching views does not rewrite it; saving can reformat YAML and remove YAML comments.
- An entry whose type marks translatable texts, such as a form, has a language switch above its fields: **Original**, each language it has a version in, and **Add language**. In a language, each text shows its original over a box for its translation, fields that are not translated are hidden, and lists cannot be reordered, added to or emptied. The switch counts the texts not yet translated. A save writes each changed language version as the file next to the entry (`form/brand-test.zh-TW.yaml`) and deletes a version left with no text; a version the brain refuses is named under the switch, with why. Versions are reached only from their entry, never listed on their own. An item added to a list whose items translations are matched by gets an id of its own, such as `step-3`. Site Info keeps its section blurbs in the body of its file; Studio edits them as fields and writes them back there.
- When browser storage is available, Studio keeps unsaved edits for a week, per person and entry, without credential fields. It takes local copies during continuous typing and when you switch away. A sudden crash can still lose the last few keystrokes. Tabs keep separate copies. After a reload, use **Next copy** if there is more than one, then **Restore** or **Discard** the selected copy. These copies stay in this browser. If you lose access, Studio closes the entry and only offers recovery when you can read it again.
- If a field prevents saving, choose **Review field** or **Review first field** to go to it. Your edits stay in the editor.
- If the saved entry changed since your browser kept a draft, **Restore** brings your copy back with autosave paused. **See both** shows the two versions side by side, with what differs marked. Choose **Keep mine**, or take the other one. Taking the other one keeps yours in this browser for a week. If the browser cannot keep a copy, Studio asks once more first.
- If someone else saves while you are reading, the editor follows the update and keeps your cursor or selection in unchanged passages. **Undo** and **Redo** skip your edits to sentences they changed, even if the same wording appears elsewhere in the entry. If you have unsaved edits, Studio keeps your version on screen.
- If someone else saves before you do, Studio records a conflict and lets you keep writing. Admins can also see the conflict in the Inbox. **See both** shows your version and theirs. **Keep mine** saves the text in your editor, including anything you wrote after the conflict. If the saved version changed again, Studio shows both once more before replacing anything. Either choice removes the conflict from the Inbox.

**Comment on a passage.** Select words in an entry and choose **Comment**, in the small bar beside the selection, or write in the box: with words selected, Enter tells the team. On a phone **Comment** appears beside **Done** in the formatting bar while words are selected. The passage is marked in the text and the thread appears beside the entry, where anyone who can read the entry can reply, **Resolve** it, or open it again from **Resolved**. Press a marked passage to see its thread, or a thread's quote to see its passage. Who opened a thread, and an Admin, can remove it. Comments appear for everyone as they are made, without reloading.

Closing Comments keeps an unfinished comment or reply while the entry stays open. **Cancel** discards a new comment. If you type more while a message is being sent, the changed text stays for review. If the confirmation is lost, check the thread first. Sending the unchanged draft again in the same entry reuses the submission, not a second copy.

A thread stays with its words while the entry is edited. When the words are deleted, the thread says they are no longer in the entry: select the words it is about now and choose **Attach to the selected words**. If Comments covers the writing, choose **Select new words** in the thread, select the passage and tap **Use words**. Check the quoted words before attaching. Someone who can read an entry but not edit it comments the same way, on the page as it reads. Comments are never public and are not part of the entry's file. The same threads show in the Obsidian plugin and in Neovim; see [Drive and Obsidian](/docs/drive-and-obsidian).

<a name="ask-changes"></a>**Ask the brain.** With an entry open, say in the box what to change in it: "shorten the first paragraph", "add a line about the weather". The conversation opens beside the entry. The brain changes the open text at once, and **Undo** takes the change out again. It reads what you have not saved yet, and leaves the text alone when you changed it while it was writing. A draft that saves as you type is saved with the change; any other entry waits for **Save**. Ask for ideas and nothing changes: each idea comes with **Apply**. So does anything that holds another brain's words. Select a passage first to talk about that alone. Without the right to edit the entry you can ask about it, and nothing changes. When the conversation or the comments fill the screen, Tab and Shift+Tab stay in them, and Escape takes you back.

The brain reads the entry's open comments along with the entry, so you can ask what is still open or have it summarize a thread. Ask it to comment on a passage, reply in a thread, or resolve one, and it does so in your words under your name.

**Suggested from conversations.** When a brain is set to (`captureComments`, off unless turned on), it notices when people say something about a passage of an entry, in the room about that entry or in a channel where they linked to it, and suggests it as a comment. Suggestions stand above the threads, with where it was said and each person's own words; **Comments** at the top of the entry counts them. Press the quote to see the passage. **Add to comments** makes it a thread for everyone who can read the entry; **Dismiss** removes it. Until then it is suggested only to the people of that conversation; like any restricted record, an Admin can also look it up among the brain's records. The Obsidian plugin and Neovim show the same suggestions.

**Make one note of several.** In a list whose entries can be combined, choose **Refine several**, on a phone under **More**, tick the notes and say what to focus on if you like. You need permission to update the originals and create the result. The result stays at least as private as the notes it was made from, even if one is later removed or made public. The originals stay as history. If someone edits or recreates a note meanwhile, it stays current and Studio says so. Existing links still open the originals. Open an original and choose **Open the refined note** to read its replacement. The link is left out if the replacement is more private or unavailable. Search skips replaced entries unless you ask the brain for history.

**Create a post without replacing the note.** If you can create, edit and publish posts, open a saved note and choose **More → Create draft from note**. Review the title, choose the same or a narrower audience, then choose **Create draft**. A Public draft is readable by everyone in the Brain even before publication. An existing post is never overwritten. If Studio can’t confirm the save, check Posts before trying again.

Edit the new post directly, or ask for changes in the box. **More → Open source note** returns to the original while you have access. Studio keeps that link outside the article. Review the copied text and links before sharing. To change who can read the draft, choose that word in its sentence and save. Publishing is a separate confirmation.

### <a name="publish"></a>Publishing

**Publishing** (Trusted, with `content-pipeline`) lists writing by where it stands. The title says what you see: what is not out yet, or one state. What is not out yet stands in this order:

- **May have gone out**: a destination never answered. Check the destination first. If it did not go out, choose **Send again…** and confirm: the brain asks the destination where it can, and sends nothing if the entry went out. Queueing, trying again and publishing are refused for such an entry.
- **Could not go out**: with the reason and **Try again**. A refusal by the destination itself shows only that the entry could not be published; the brain's log has the rest.
- **Waits for a check**: drafts, with **Publish now**, **Schedule…** and **Add to queue**. A draft that misses something says what it needs first.
- **In the queue**: what goes out in turn. **Move up** and **Move down** change the order, and **Back to drafts** takes it out.
- **Scheduled**: with the time. **Change the time…** changes it, and **Publish in turn** puts it in the queue.
- **Being prepared**: a file for it is being made, such as a PDF.

What could not go out, and what may have gone out, is on the start page too. Open a row by its title. Only public entries can be published. Making an entry public makes it readable by everyone: don’t do it just to clear a warning. **Add to queue** allows publication by itself, potentially at once. Don’t queue first if you need a specific time: **Schedule…** takes a date and time in your own time zone.

On an open entry, publishing is its main button, and the other steps are under **More**. **Publish now** asks for confirmation. **This Brain** marks the entry published here. That doesn’t publish the website. If the brain has a site, choose **See the website** on the published post to check what’s live. Other destinations use their registered provider. If confirmation fails, choose **Look again** to load the latest saved version without repeating the publication. Check its content and publication status before deciding whether to publish. If you have unsaved changes, close the dialog and resolve them first. The editor won’t publish, queue or retry a version you haven’t seen.

A new entry of a publishable type starts as a draft. Studio asks only for what the entry needs to exist (for a post, its title and body); fields needed to publish are left empty until you fill them. A type can name the fields it needs before it publishes. Posts need an excerpt and an author, and the pipeline refuses to queue or publish a post without them, saying what to add ("Add excerpt and author before publishing."). Where a type is published through the pipeline, its status changes by these steps and not by hand.

**Website** (Trusted, with `site-builder`) says when your site was last published, how many changes are not on it yet, and when the preview was built. Its words open the live site and the preview. Under it are what went wrong, if anything did, what is not on the live site yet, how the site is made, the latest builds and its pages.

- **Bring the site up to date** (Admin) is the main button. It asks first, then builds the live site from what is public now and leaves drafts out.
- **Build preview** (Admin while the preview requires login, Trusted when it is public) builds the preview, which includes drafts. Locally, preview uses `http://preview.localhost:8080` and the live site `http://localhost:8080` (replace `8080` if configured differently).
- When a build fails, the page says so, shows what the build said and keeps the version that was there before.

A preview that requires login opens only for admins, so only admins are offered it, and the agent builds it only for them; the page shows the live site and its builds to everyone else. A public preview is linked, and offered to build, for everyone who opens the page.

**Visitors** (Admin, with `analytics` and Cloudflare configured) shows the visits to the site today, in the last 7, 30 or 90 days, or since counting began, with what was read most, where people came from and their countries; see [Publishing Integrations](/docs/publishing-integrations#site-analytics).

### <a name="chat"></a>Chat

**Chat** (Trusted) is where you talk with the brain and with your team, at `/chat`. It needs `web-chat` (the `chat` bundle). It opens on your conversations, as a list with a sentence: what is going on, what waits for your yes, what you have not read, what you pinned, what has a bookmark, or the archive. **Narrow it** finds a conversation by its title or its words. Rooms, conversations about an entry and people stand in the same list.

Open a conversation and it has the page to itself. At the top are the way back to the list, its name and a sentence that says who can read it. Choose that word to share the conversation or to stop sharing it. When it is about an entry, the sentence leads there. **More** has the details of the conversation: its sources and attachments, its memory and playbooks, background work, and renaming, archiving or deleting it.

- **New chat**, under the list, starts a conversation with the brain. Where there are other people, **Start a conversation** also offers a message to somebody and a room.
- Asking in the box on the start page starts a conversation too. If you already had an unsent message, choose **Switch draft** to go back to it. Its attachments stay with it.
- On a phone the composer grows as you write. When you type sideways, the title steps aside to keep your message and **Send** above the keyboard. Tap **+** to attach files. Swipe across the attachments to review them, retry a failed upload or remove a file. Scroll up to read earlier messages; **Jump to latest** resumes following replies.
- Drop files on the composer or paste an image into **Message**. Uploaded files stay attached to the draft until you send or remove them. MP4 results have playback controls. **Dictate message** uses browser speech recognition where available. The browser may send audio to its speech service. Choose **Start listening**, then review the transcript and choose **Add to draft**. This does not send the message.
- A new conversation offers up to four ways to start, drawn from what the brain has: its inbox, its publishing, its posts and notes. Choosing one fills the composer; nothing is sent until you send it.
- Use **@** to reference a saved entry. **Reply context** distinguishes references and files you supplied from sources cited in the answer. Preview a local entry to see its current text, which may have changed since the reply. A source from another brain opens on that brain.
- A picture in an answer that is on another website shows as a button with the name of that site. It loads when you choose it: asking for a picture tells that site who reads the answer, and the address can hold text. Pictures this brain has show at once.
- From a reply’s **•••** menu, choose **Save as note** or, where available, **Create draft**. Enter a title and choose who can read the copy. Only the reply’s Markdown is copied. Attachments, other messages and your unsent text stay in Chat. Creating a post draft does not queue or publish it.
- Open a message’s **•••** menu to bookmark it, copy text, edit a question, regenerate an answer or branch at that message. A branch copies text, not attachments or pending approvals.
- In **More → Conversation**, review the opening question and latest reply, find words in the messages in view or jump to a bookmark. The list shows conversations with a bookmark when you choose that in its title.
- Expand **Preview current entry** on a local source or saved result. Choose **Reference in draft** to add a link, or **Edit beside reply** to change the entry’s body if you have permission. **Save entry** checks that the original hasn’t changed.
- Choose **Keep beside chat** to write in the canvas while you continue talking. **Ask for edits** copies the draft into a message for review. Like other message drafts, that text can sync before you send. **Compare & save** shows the original alongside your changes. **Save entry** updates the library. Syncing a draft does not.
- Each signed-in conversation can reopen one canvas. Wait for **Draft synced** before switching devices or reloading. The working copy, cursor and folded state are private to your account. Drafts over 250,000 characters stay in the tab. If another device changed the draft, review both copies before choosing one. If the library entry changed, compare it with your draft before adopting the latest version as the comparison base.
- To edit a passage, select up to 8,000 characters in either canvas view and choose **Rewrite selection**. This stages the quoted passage in the composer, not the rest of the draft. Edit the instruction above the quote and send it when ready. The usual conversation context still applies.
- Stay in the conversation for **Review rewrite**. Accept or reject each change, check the resulting passage, then choose **Apply accepted to draft**. Undecided changes stay out. Large rewrites may appear as one replacement. If the draft changes while you wait, dismiss the rewrite and select the passage again. Only the applied draft syncs, not the review choices.
- Folding keeps the draft. Closing the canvas clears its synced copy; confirm before discarding edits. Deleting the conversation also removes its canvas copies.
- **Background work** reconnects to recent jobs on this browser when you reopen the conversation. In **More → Background work**, see tracked jobs and pending approvals across active conversations. Pausing or dismissing tracking doesn’t cancel or repeat the job. Open the conversation to decide on a request.
- Open **More → Conversation memory** (or **Memory & playbooks**) to review possible decisions, commitments and insights quoted from messages. Edit a quote or write your own. **Draft restricted memory request** prepares a message; it does not save a memory. Send it and review the proposed action and visibility before approving.
- If you can create playbooks, choose **Turn this chat into a playbook**. Review the steps generated from your last eight requests, replace private details, and name the playbook. **Save draft playbook** creates a restricted admin draft, not an active run.
- Run a guide or a review in a chat only you can read. In a shared chat, guides for admins do not run or move on, and a review says to ask for it in a private chat. If you edit a guide while it is running, start it again to use the new version.
- Choose **Review together** to select proposed actions, then confirm your selection. Unselected actions stay pending. Review messages to other Brains individually. **Stop** ends the response, not background jobs or actions already completed.
- **Pin** a conversation under **More for** its name in the list. Press `Alt+N` to start a conversation or `Alt+A` to jump to a pending approval.
- If Chat cannot confirm a send while you’re writing another message, it keeps the earlier request and its files separately in this tab. Send or clear the new draft, then choose **Review retry in composer**. Check the conversation before sending again: the first request may have arrived.
- Chat retries brief connection and server failures twice when loading sessions or history and syncing personal state. It does not resend messages, repeat approvals or save library entries. If only some conversations can load, the rest stay visible with a retry option. When access is denied, check the signed-in account rather than retrying repeatedly.
- Studio saves pins, reading position and the active draft’s text to your account on the brain, even before you send the message. Attachments do not sync with drafts. If two devices edit the draft, choose which version to keep.
- Actions the brain proposes, such as saving or changing an entry, wait for your approval in the conversation. Each request expires after 15 minutes. Ask again if you still want the action. If you disconnect after approving, check the conversation for the result before trying again.
- Your pins, drafts and place in each conversation belong to your account. Signing out clears what this browser kept.

#### <a name="rooms"></a>Rooms and people

On a brain with a Matrix homeserver, your team talks in Chat too. The sentence under a room's name says who can read it and whether the brain is there; choose it to see everyone. An admin can also [connect a Discord or Slack channel](/docs/interface-setup#what-the-brain-shows-in-a-shared-place) there, so people take part in the room without leaving that app.

**A room with another team.** With **Start a conversation → Open a room** you can also invite a team whose brain yours trusts. One of their admins sees the invitation in their own Studio and chooses who takes part. Everyone stays in their own Studio; people stand under their own team, and both brains are there. Each brain says there only what both teams may see. An admin can leave with the whole team: you can still read what was said until then, and so can they.

- **Everyone** holds the brain and every active Trusted and Admin person. It follows the People page.
- **A room** is for a few people, about one thing. Choose **Start a conversation**, then **Open a room**, name it and choose who is in it, with or without the brain. Anyone in it can add people from the team, who read from the moment they come in, and anyone can leave.
- **A group's room** follows a [people group](#settings): whoever is in the group and has a Trusted or Admin account is in the room. An admin opens the group on the **Groups** page and chooses **Give it a room**. **Let the room go** leaves it to the people in it, as a room of their own.
- **A direct message** is for two people. Choose **Start a conversation**, then **Message somebody**.
- **Your ongoing chat with the brain** is the one you have in Element. Write in either place.

You write as yourself, and people who use Element or another Matrix app are in the same conversations. New messages arrive by themselves, and the list shows how many there are. What you read in Studio counts as read in your Matrix app too, and nobody is told.

In a room, type **@** and a name to mention someone. Mention the brain, or reply to it, and it answers with what everyone there may see. In a room without the brain and in a direct message, the brain remembers nothing and finds nothing in a search; whoever runs the server could still read them.

In a team, group or named room, **@everyone** mentions the people who have joined, including people from other teams, but not you or the brains. **@here** mentions only people sharing active status in this room on this Studio server. These mentions use normal notification settings. They do not call an entire connected Slack or Discord channel.

What waits for you is on the start page; see [For you](#for-you). Under **Details → Notifications in Chat**, choose **All messages**, **Mentions & follows**, or **Muted**. These control badges and alerts while Chat is open, not Matrix or system push settings. With server encryption, saving preferences syncs the room’s mode, phrase and followed threads across your devices. Existing browser preferences stay local until you save. Without encryption, changes stay on this browser. If two devices change the same setting, refresh before deciding which to keep. The list checks for new messages about every 15 seconds. Busy rooms can move past the recent window.

- **React or pin** adds a shared Studio reaction or pin to a message. Select yours again to remove it. Other people’s pins stay. The pin beside the room’s name shows what is pinned; the magnifying glass there searches the room. A search matches words, senders and file names. Enter a term, then choose **Search earlier history** to check up to 20 more pages of readable messages at a time. Stop at any point or continue until the end of available history. Use **Earlier messages** to see older pins. The browser makes no separate search index.
- **Thread** keeps replies together. Everyone in the room can read them. **Follow thread** includes new replies in Mentions & follows. Files go to the main room. A normal **Reply** outside a thread still quotes a message in the main room.
- **Follow a phrase** in Details matches the first 240 characters of recent messages or file names on this browser. Following a thread or phrase does not use AI. To have the brain look for a topic, see [Ask privately](#ask-privately).
- **What did I miss?** appears above the messages once five or more are new, and tells you privately what was said. Large conversations are limited to a recent excerpt.

Choose **Live activity** to see what others share. Presence, typing and read receipts each start off. You can share any combination for this visit. Presence changes to away after a minute of inactivity. Typing never sends your draft. A read receipt means the latest message was on screen, not that someone understood it. Hiding the room pauses sharing; leaving or choosing **Stop live activity** ends it. Signals expire within 20 seconds without an update. No shared status does not mean someone is offline.

Attach files with **+** or paste them, up to 24 MB each. Images show in the conversation; select any other file to download it. A message that could not be sent stays with **Try again**.

#### <a name="project-reviews"></a>Project reviews in Chat

In a private **Chat**, name the project: “What’s happening with River Voices?” Then ask “Are we ready to apply for the Harbor fund?” and “Draft the application for me to review.” If no project or linked opportunity has that name, or more than one does, the brain says which ones there are. The brain can compare its recorded requirements with the brief, saved decisions, insights, tasks, dates and written material. What no record says is left out. Check the quotes and follow the source links all the same: a matching quote does not prove an interpretation. Gaps stay marked in the draft. Preparing it does not change shared records, send or submit anything.

The review searches all linked work records of supported types that the account can read at its permission level. It can include extracted text from up to twelve readable project documents. It does not read room transcripts, other conversations, group-only grants or arbitrary attachments. Mention distinctive terms to bring older records into the answer. The brain considers the brief and up to 40 excerpts (48,000 characters total), prioritizing the chosen opportunity, matching terms and then recent records. It reports partial coverage. When two sources disagree, check both quotes: a superseded decision is historical, not necessarily an open disagreement.

Ask “Who could help with wetland mapping?” or “What happened with similar applications across projects?” The brain looks for records about the same subject, whatever words or language they use, starting from your focus or a linked opportunity. It stays in the current project unless you ask for a wider search. It checks up to twelve additional recent readable active projects and 3,000 membership rows, returning at most eight examples plus readable application notes. Results are examples, not a complete history. A recorded decision maker or owner of completed work is a lead, not proof of authorship, expertise or availability. No profiles are stored and nobody is contacted.

If you correct the writing in your private Chat, open **Message options → Private review preferences** on your message. **Suggest a preference from this message** considers only that message. Confirm a suggestion with **Remember** or close it without saving. One message can hold several wishes; each is remembered on its own. Future private project reviews, and the answers written from them, follow the chosen style. The correction is never used as evidence. The encrypted setting holds only a presentation choice; normal Chat history is separate. Use **Forget** in the same menu to remove it.

Ask “What changed since the last review?” in private Web Chat. The comparison covers the same account’s previous successful review of this project, even in another private thread. It identifies updated and newly visible records, not the exact previous wording. A missing record may have become unreadable; the count alone does not mean it was deleted.

Ask “Reassess the Harbor fund requirements” in the same private thread to compare matching requirements and the records cited for them. Only a record that changed, is new or is gone counts as a change. A requirement read differently from the same records is told apart from that. Ask explicitly for proposed wording to review changes to supported sections. For an event, milestone or review, compare its own written requirements rather than treating it as a funding call. Ask “What did we do last time?” to consult earlier decisions, outcomes, reviews and readable local application notes as precedent, not current evidence.

In the thread that prepared an application, try “Make that draft shorter.” The revision uses the last draft for this project and opportunity. If sources changed or a rewrite would alter requirements or their status, review the evidence again. The private comparison and draft are available for up to 24 hours for the five most recently reviewed projects, with encryption configured and up to 2,000 records per project including the brief. The comparison stores fingerprints, not earlier source text. The latest application sections are encrypted separately from shared records. Existing Chat history is independent.

After a review:

- **Prepare request** opens a proposed question below the answer; asking for it in words, such as “Ask Sam whether the port agreed, for Harbor walk”, opens it straight away with Sam chosen. Choose a colleague you have a one-to-one conversation with, edit the words, then review the exact recipient and message. Only **Send** delivers it. The button appears where the brain has team chat and you have such a conversation. Review expires after ten minutes; Studio then says the message was not sent. If delivery is uncertain, check the conversation before trying again. For seven days, explicit replies in the room’s recent messages can appear in Chat and **For you**. A reply is not a commitment.
- **Work on draft** opens checked application sections in a private Canvas. It never replaces an open canvas. Sync requires an encryption key; an older working copy is encrypted when next accessed. **Save application** on an open restricted opportunity lets you confirm creating a restricted note and linking it without replacing the opportunity text. Edit the draft further and save again when you like: each save is a note of its own, so earlier ones stay. If the link is unconfirmed, check the note address and opportunity before trying again. Check referenced versions, or select text to review a rewrite. In Chat, ask for a revision and choose **Review revision** to compare a matching section with your actual edits. Only accepted changes are applied. Keep the original requirement headings so the sections can be matched. Asking for a revision does not send your private Canvas edits to the model.
- **Follow this** offers 28 days of private evidence checks without daily or weekly briefings. **Start following** checks the selected sources and membership every 15 minutes. A change names the affected requirements for another look, until you choose **Checked**; it does not decide whether they are met. One project at a time, up to 500 contributors. **Stop following this** ends the checks.

### <a name="brain"></a>What the brain works by

- **Anchor Profile** (who the brain speaks for), **Brain Character** (its role and purpose) and **Style Guide** (its voice and visual rules). **This brain** names them in its first sentence and leads there.
- **Skills**, **Prompts**, **Playbooks** and **Assessments**: what the brain says it can do, the instructions it writes with, the steps it follows for a recurring job, and the strengths, gaps and risks it sees.
- **Agents**: the [peer brains](/docs/agent-discovery) this one knows.
- **Capabilities** (Admin): what the brain may do by itself, as sentences. Choose a word to let it do that or to stop it. It covers [delegated automation](/docs/brain-yaml-reference#background-capabilities), including [publishing schedules](/docs/publishing-integrations#newsletter). Letting it do something permits the work; it does not guarantee that any job has run. Stopping it keeps existing content and permissions. What is already running may finish; what starts after that skips the step. AI work can incur model charges.
  - **Topic discovery** catches up on eligible entries on the next relevant change or restart.
  - **FAQ drafts** considers new public replies only. Pausing doesn't hide published answers or stop checks for duplicates.
  - **Shared space memory** needs configured chat spaces. Pausing does not turn off recording or pending notices. After enabling, pickup can include messages recorded during the pause.

### <a name="settings"></a>Settings

Settings are sentences. A word in them opens the change it stands for. Everyone sees the pages they may change.

- **This brain** (Trusted): who it speaks for, what it is connected to, what it thinks with, how it is doing, and whatever is wrong. It leads to the pages below.
- **Models** (Admin): what the brain uses for conversation, for finding by meaning and for images. Choose a word to see the models it can use, and search by model name, ID or provider. For example, search `Luna 5.6` to find GPT-5.6 Luna if your account and [operator policy](/docs/brain-yaml-reference#ownermodels) allow it. **Restore** returns a task to what the operator chose. Its effort in thinking, and writing and looking at pictures on the operator's own server, are on the same page.
  - Under **Whose models it can use**, connect a provider, or change, pause, resume or disconnect its shared key. The connection stays saved if you then choose no model. Switch away from a provider and apply the change before disconnecting it. What the operator gave it is read-only. Seeing a provider's models does not guarantee that they answer or can use tools.
  - Check where content will go before saving. Cloud providers may charge for usage. Another model for finding by meaning asks for a clear yes: it reads everything in the brain again, even if you switch back. Chat waits until that is done. The page says how far it is and what failed.
  - What you choose is used after a restart. Where the operator permits it, **Restart now** does that at once. It stops the brain for a moment for everyone and uses **everything** that was saved, changed keys included. If the brain is busy, your changes stay saved: restart when it has finished. Otherwise ask the operator to restart web and worker together.
- **Connections** (Admin): what the brain is connected to, such as [shared bots and outgoing email](/docs/interface-setup#shared-connections-in-studio) and [newsletter delivery](/docs/publishing-integrations#newsletter). **Connect something** lists the services there are, by purpose. Choose one, fill in what it asks and connect. You can add multiple named Discord bots with separate channels. For Discord and Slack, **Team channel IDs** says [which channels only your team can read](/docs/interface-setup#what-the-brain-shows-in-a-shared-place); in every other channel the brain keeps to public content. Open a connection to change its settings, pause, resume or disconnect it. Pausing keeps credentials; disconnecting forgets them but does not revoke them with the provider. Neither deletes existing content. A successful check does not confirm delivery. What is yours alone, such as your mailbox, is on **You**.
- **Sync** (Admin): whether the folder and the repository are in step, what still has to be sent or read, the problems, and **Sync now**. If your operator has approved a repository, set up [private GitHub sync](/docs/directory-sync-git#connect-a-private-github-repository-in-studio) under **Connections → Connect something → GitHub**. Repository readers can see restricted files and history. Back up first, then restart the Brain after connecting.
- **People** (Admin): who can come in. The title also shows who has an open invitation, who is suspended, and who was invited before. Open someone for their role, their groups, how they sign in and where the brain knows them.
  - **Invite someone** invites them as an admin, a member or a guest. Open the person to see how their invitation stands. When the brain sends the link itself, the page says where it went. When it cannot, it gives you the link once: pass it on yourself, then choose **It was delivered**. They cannot come in until you do. **Make a new link** replaces a lost one, and **Cancel the invitation** ends it.
  - **Groups**: named sets of people, such as Board, to share records with at once. Make a group, add people with an active account and take them out again. Whoever is in a group reads every record shared with it. Deleting a group ends that access for all its members. Its records keep the group's name, so a new group with the same name receives them.
  - **Brains**: the other brains that people here come from. A link says where someone comes from. It does not change what they may do here.
  - **What happened**: who changed access, what changed and when, by period, by person and by kind. When many sign-ins fail in a day, one entry stands for most of them and says how many there were at least.
- **Alerts** (Admin): where the brain writes when something needs you.
- **Activity** (Trusted): what happened over the last week. Repeated saves of one entry read once, and a run of the same change reads as one line. It names only entries your role can read, as they are now. What a background job reported is shown to Admins; others see which job ran and how it ended.
- **Capacity** (Admin): every limit the brain runs under, and how full it is.
- **LinkedIn profile** (Anchor only, with the `linkedin-import` add-on) fills the Anchor profile from LinkedIn; see [Publishing Integrations](/docs/publishing-integrations#linkedin-profile-import).
- **Cleanup** (Admin): what can go. Open an older generated file to compare it with the newer one that stays. **Pick what to remove** takes several at once. Check the names and dates before you confirm; removal is permanent. The brain checks again and keeps files that changed or are now in use, including in saved chats and queued or running jobs. If it can’t verify those uses, it keeps the file. **Where it is used** shows up to five references you can read per file, and **Show more uses** the next five. The brain cannot check links shared outside it.
  - A social post draft can take the newer file: compare both, then choose **Use the newer one**. Only that attachment changes. Both files stay, and nothing is published. Queued, failed and published posts do not have it. If the draft or either file changes, look at them again.
  - Attempts that failed and left an empty entry are listed too. Remove one now, or leave it: it goes by itself 30 days after it failed if it stays unused and untouched. **Try again** is there for your own recent attempts at making one note of several, when the full request can be verified. Uploads, edited entries, failures that cannot be verified, failed publications, submitted work and saved history are never in this list.

### <a name="account"></a>You

Choose your initial, then **You**. The page says who you are here and what you may do, and each underlined word opens what it is about.

- **Your name**: on a brain whose Anchor profile names you, the name follows that profile. **How the brain helps you** is here too; see [below](#how-the-brain-helps-you).
- **Signing in**: your passkeys, the devices you are signed in on and your linked brains. Rename or remove a passkey, end another session, or sign out everywhere. Keep at least one passkey or linked brain.
- **On this device**: how Studio looks, notifications, and installing it as an app. How it looks does not change the public website.
- **Where the brain knows you**: your linked identities. An admin links these.
- Your own connections, such as **Mailbox**, and on a brain with its own Matrix server **Matrix**: your Matrix account, your recovery key, new devices waiting for approval, and your Matrix accounts elsewhere. The one on a brain you linked comes along by itself; others you link here. If another Matrix app made the keys to your messages first, your rooms are locked in Studio. Open them here with the recovery key that app gave you, or start over with new keys if you no longer have it.
- **AI tools** has the MCP address, and **As a drive on your computer** the app passwords. Only what the brain offers appears. See [The Drive and Obsidian](/docs/drive-and-obsidian).

### <a name="connect-an-assistant"></a>Connect Claude or ChatGPT

1. Choose your initial, then **You**, and go to **AI tools** on the Brain you want to use. If that part is absent, ask the operator whether your role and the Brain's [MCP setup](/docs/interface-setup#mcp) allow it.
2. Follow the instructions for your assistant there. Use the address that page gives you, not the handbook URL. Check the destination and the account before approving access. Do not paste a passkey or setup link into chat.
3. Ask the assistant to find a harmless note you can already open in Studio. Ask for its title and a quote. Compare both with the original before using real material. The assistant is a separate service; review what it will receive.

## Working in rooms

Under [Ask privately](#ask-privately), **Who promised what?** finds possible promises and unanswered questions. Expand one to check its source. **Copy reminder** prepares a draft, not a delivery. A response may be outside the recent messages. For an action, choose **Review as task** to edit the wording, project, due date and owner in the shared task form. Only submitting creates a task. The message link and excerpt are not attached; remove private details from the proposed title before sharing.

To work on something with the brain together, agree on the question in the room. One person asks it under **Ask privately**. In a local team room, **Share with the room** lets that person edit and post a progress message or result. Confirm the exact text for everyone in the named room. If the brain finishes while you edit, your text stays and you can start again from the answer. A later update from the same open panel replies in that thread. Teammates can discuss it there. Closing the panel loses the thread shortcut, not posted messages. Clearing private work does not retract posts. There is no automatic sharing, shared control of the private run or update button in connected or cross-team rooms.

Room results stay private by default. **Save as review** copies reviewed text from a meeting, plan, retrospective or decision proposal, not the room transcript or evidence links. **Keep as an assignment** stages instructions and any result as a new record. Edit before saving. The record is independent of the private run and its expiry. It never starts, restarts or cancels an AI task. Creating these records requires the corresponding Studio permission.

## For you

What waits for you personally is on the start page, under **Waiting for you**. It is yours alone and does not enter the Inbox counts, reminders or digest.

It holds:

- **Approvals** the brain waits for in your chats.
- **Questions and mentions.** A question in a direct message, or a message that mentions you in a room. It stays until you reply, answer in its thread, or write next in the same place. It also goes when the message is removed or you leave the room.
- **Your commitments** in the projects you can see: a task of yours that is blocked, waiting on another task, due within two days, overdue or unchanged for at least seven days. Completing or dropping the task ends it.
- **A project you follow**, when the brain found something worth a look.
- **News** on a topic you asked the brain to watch.
- **What you asked privately**, so you can find the answer again.

Select an item to go to it. **Done** puts it away, with **Take that back** just below; a commitment comes back when its task changes. An approval goes when you decide it.

The list looks back over the last 60 messages in each room and leaves muted rooms out. With server encryption, the brain remembers what waits for you after newer messages push it out of that window. It keeps only where the message is, who sent it and when, not its words. Without encryption, the list shows what is recent and cannot put items away.

## Ask privately

In a room with the brain, **Ask privately** beside the room’s name asks the brain about the recent messages there. Only you see the answer. Nothing is posted.

- **Catch me up** tells you what was said recently.
- **What did we decide?** makes an editable proposal of a decision.
- **Who promised what?** finds possible promises and unanswered questions.
- **Take minutes** accepts an agenda and separates decisions, proposals, questions and actions. Choose **Update minutes** for a snapshot or **Start live minutes** for new room messages from that point. Live minutes check at most once a minute for up to ten automatic AI updates while visible. No microphone is used. After you end live updates, **Update minutes** still covers only that meeting. A failed update keeps the minutes you have.
- **Draft a plan** uses your goal and recent discussion to propose milestones, responsibilities and dependencies.
- **Who could help?** links relevant contributions to their speakers, not an expertise ranking or availability estimate.
- **Look back** looks for progress, obstacles, lessons and next experiments.

Expand a point to check the source. **Copy with sources** puts the text and links on your clipboard; it does not post, create records or assign work. Editing a summary does not change the proposed actions beside it. **Back** discards the review.

**Ask anything** takes your own question, such as a handover or an analysis. Work continues when you leave the page. It cannot post, change records or run tools. One question per person per room, up to five minutes to run. The answer waits there for up to an hour. With server encryption, the brain seals the question, status, answer and source fingerprints so completed work survives a restart. It does not save a second transcript. Without encryption, work stays in memory. Interrupted work is not run again automatically; after five minutes **Ask it again** returns your question to a draft. New messages in the room leave an answer in place. It becomes unavailable if a source message is edited or removed while it is among the recent messages the brain reads back, or if you or the brain leave the room.

### Watches and regular questions

Under the room’s **Details → The brain, for you**, with server encryption:

- **Watch for a topic** has the brain look for it for 24 hours, even with Chat closed. It checks for new messages about every 15 minutes and sends only new readable excerpts to the model, at most 96 checks per watch. What it finds is in For you, linked until the watch ends. If more was said than one check can read, the watch says so.
- **Ask something regularly** repeats a question **Daily** (7 times) or **Weekly** (4 times), starting within seven days. The interval is fixed, so local time may shift with daylight saving. The server skips missed slots, waits while your rooms are starting, and does not overwrite a question you asked yourself. Each answer is kept for a day or until the next run, and you get a reminder on devices where notifications are on.

You can have four of these at a time across all rooms. **Stop** ends one. They require continued account and room access, and the brain in the room.

### <a name="how-the-brain-helps-you"></a>How the brain helps you

On **You**, **How the brain helps you** keeps what you write about your responsibilities, interests and how you like an answer. It is there with server encryption. **Forget this** removes it. It is used only when you tick **Use what my account says about me** while asking privately. It does not train the brain, change team memory or grant authority.

## <a name="one-page"></a>One page for you, others and the brain

Whatever you open has one page, and a link, a search result or a notification leads to the same one. What you see is what everyone sees: when someone else or the brain moves it or changes its text, your page follows without reloading.

For a note, a post or another entry with a text, see [Ask the brain](#ask-changes). For a task, an opportunity and an event:

- **More → Edit text**, or **Edit event**, opens the title and text as a form. You keep what you are typing when someone changes something else about it. If someone else changed the text itself, **Save** says so and keeps your words.
- Ask in the box to move it, to change its text or to call it off, and the brain does so on the page itself. The conversation opens beside it.
- **in the editor** opens the whole entry, with every field and who can read it.

<a name="ask-page"></a>**Ask about a whole page.** With a list open, a question in the box is about everything the list shows, with the words you chose: "What is stuck here?", "Which of these is due first?", "What is on this month?". The brain can also change what it shows: "only the ones for Mira". On Tasks, Opportunities and Calendar, tell it what to change and it can take several at once: "Move the two tasks about the tour to Doing and make them due on 9 January". A change to several items waits for one approval, which names each item and what happens to it. Open an item and the box is about that item; close it and it is about the list again. Each page has one conversation, which only you see. You find it in Chat too, with a link back to the page.

## <a name="the-inbox"></a>The Inbox

The Inbox (Admin; from `unified-inbox`, part of `core`) gathers everything that waits for a decision, from every plugin that contributes items, urgent first. It is not a second store: each item stays owned by its source, and acting on it changes the source. Its title says where the items come from, and whether you see everything or only what is urgent. Back returns to the same list. If a source cannot be read, the page says which one is missing.

Sources include:

| Source           | Items                                                                                                                                                                                    | Actions                                             |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| Conflicts        | An edit from a Studio save, the drive, a file in `brain-data` or a git pull that was made over an older version and was not saved over the current one. The detail shows the difference. | **Apply this version** (confirms), **Keep current** |
| Blocked tasks    | Blocked action items (with `action-board`).                                                                                                                                              | **Resume**, **Done**, **Drop** (confirms)           |
| Channel notices  | Notices of what the brain picked up in a chat space that it could not post there (from `conversation-memory`). **Open in Memory** opens the first decision or insight it covers.         | **Post the notice**                                 |
| Projects         | Requests from team members to carry a project. A request leaves the Inbox once the project has a carrier or is archived.                                                                 | **Approve**, **Decline**                            |
| Contact requests | New contact form submissions (with `contact`).                                                                                                                                           | **Done**                                            |
| Quiz results     | Quiz results whose taker left an email (with `quiz`).                                                                                                                                    | **Done**                                            |
| Recurring checks | Alerts from the brain's scheduled checks. Each stays open until an Admin resolves it.                                                                                                    | Resolve                                             |

**Capture as note** starts a **Restricted** note for admins, even on Team brains. Review it before choosing **Create**. Its address doesn’t use the subject. **Track as a task** opens a form on Tasks using the item’s identifiers, not its title or summary. Check who can read the task and remove private details before creating it. Tasks can have a wider audience than the Inbox.

Other plugins add their own, such as mail (`email-workflows`) and FAQs. Open an item to read it in full; from there you can also open its source entry, capture it as a note, or **Discuss in chat**. A daily digest lists open items by title. In chat, the brain reads the Inbox with `unified-inbox_list`, which gives each item's ids and the actions its source offers, and acts on items through the page; see [Pages in chat](#workspaces-in-chat).

## <a name="workspaces-in-chat"></a>Pages in chat

In private Studio Chat, try “Show my tasks” or “Show April’s deadlines on the Calendar.” The same page opens beside your conversation, one at a time: ask for another and it takes the place of the first. “Which are blocked?” asks a question; “Show only the blocked ones” changes the words of the list. Due order keeps tasks without a date at the end. The Calendar counts occurrences and dated entries in the requested period, not undated records. A deadline stays linked to its source and never reserves time. If a calendar could not be read, the page still opens, and the brain says that its counts are a minimum. If you are typing on the page, or changed it while the brain was answering, it stays as it is and you get a button to the other view. On a narrow screen choose **Open Tasks**, or whatever the page is called, and return with **Back to Chat**. **Close page** keeps the conversation and its draft.

You can say “the first one”, “those” or “the last in To do”: the brain knows the order in which you see its first 40 rows. Name the part or day if more than one could fit. When something moved a moment ago, or a row is gone, the brain names the one it takes you to mean and asks before it changes anything.

Type **Go back** by itself in private Chat to return to the previous view in this tab. From the first view it closes the page. This only moves the page: it never undoes a change to a record, posts a message or runs an approval. Browser Back still works independently.

The brain's agent reads and works the same pages Studio shows, for whoever it is talking to and at the level the brain gives them, through two tools. That includes a chat speaker who has not linked an account and a local client over MCP stdio, as with every other tool; an action records them as its doer. They belong to the brain, not to Studio, so a brain without Studio, such as a core-only one, has them too:

- `workspace_read` lists the pages the person may open. For one page, it returns that page's data, the words it takes and the actions the person may run on it.
- `workspace_run` runs one action on up to 50 items, such as marking a batch of Inbox items done or moving several tasks.

A batch asks once, listing each item, and so does an action that confirms in Studio. A single item of an action Studio runs in one click runs straight away, as it does there. An action that confirms is checked again just before it runs, and an item that changed in the meantime is skipped and reported. One item that fails does not stop the rest. Runs go through the page's own actions, so its permissions, steps and confirmations hold as they do in Studio.

The agent never sees an item's original text in the Inbox, only what the list shows. It is never offered an action whose result is a credential, such as a passkey setup link or the Matrix recovery key. MCP clients reach both tools through `chat`, or directly in debug mode.

## <a name="guest-ask"></a>Guest Ask

Visitors use `/ask` or a site's Ask box. **Setting a budget on the Spending page can let visitors spend it.** There is no separate guest switch in Studio. Check [guest access and spending](/docs/interface-setup#switching-guest-chat-on) before changing the shared budget. The operator can block guest chat independently.

**Visitor questions** (Admin) shows what guests asked, whether guest chat is on, what was screened out and what it cost. Open a question and choose **Save as note** to keep it. The `ask-content` entry supplies welcome copy and suggested questions.

## <a name="the-public-dashboard"></a>The public dashboard

The public Dashboard uses your website’s colors and fonts across the overview, readings and both maps. Without a site theme, it uses Rizom’s design. Studio always uses Rizom’s design.

On a brain with a Dashboard, admins can open **Dashboard appearance** from the box to change what visitors see. Write an introduction of up to 280 characters and optionally choose a logo or avatar and a cover from the public pictures. A blank introduction uses the profile description. The name still comes from the profile. Covers crop to fit, so keep important details near the center.

You can also choose what stands first: a published work, published answer, topic, skill or connected Brain, or leave that to the brain. Only records available to visitors are offered. If what you chose stops being public, the dashboard falls back to an available record.

**Show it to visitors** publishes the changes to this brain’s Dashboard only. **Undo what you changed** restores the saved settings. Leaving with changes asks for confirmation. The preview shows your version; **See the dashboard as it is now** shows what visitors see. Making an image non-public removes it from the public card without changing its visibility elsewhere.

The dashboard is the brain's public card, at `/` on a brain without a site and at `/dashboard` on one with the `site` bundle. It shows only public data. A signed-in person who opens it goes to Studio instead; **?view=public** shows the public card.

The overview introduces the Brain in its owner’s words. Visitors can open **Knowledge**, **Network** and **Skills** from the illustrated branches or the menu when those records are available. In **Knowledge**, **Follow a word** shows matching excerpts from different kinds of public records. **About & connect** includes contact routes, system status and, with the `wishlist` add-on, the [wishes](#wishes) asked for most. Visitors can read published answers and edit example questions without starting a conversation. When `plugins.dashboard.ask` is on and Ask is served, opening **Ask** starts the embedded guest chat.

In **Knowledge**, choose a topic to highlight its entries on the terrain map. **On this map** links to public readings in that topic. **Further reading** shows other records that mention the topic by name.

**Network** distinguishes approved connections from pending review and sightings through peers. A connected Brain’s profile can show a public skill alongside a reading from this Brain, with the word they have in common highlighted in both excerpts.

When Ask is available, visitors can start with a reading or choose **Use in Ask** on a skill example. They can edit the draft, copy it or keep reading. **Open Ask** takes the question to chat for review, without sending it. If automatic transfer is unavailable, copy and paste the draft instead.

## <a name="wishes"></a>Wishes

A wish records something the brain was asked for and cannot do, such as sending text messages when no tool for it is installed. It needs the `wishlist` add-on (`add: [wishlist]` in [`brain.yaml`](/docs/brain-yaml-reference)); no bundle includes it.

**Making a wish.** Ask the brain for something it cannot do. It says so and proposes to save a wish, which waits for approval like any other entry the brain proposes. Something your account may not do is not a wish: the brain explains the limit instead. By default only an admin's request can become a wish, because creating one takes the same permission as other entries without a rule of their own. To open it to Trusted people, set `create`, `update` and `publish` to `trusted` under `permissions.entityActions.wish`: a wish is saved as Public, which takes the right to publish. Visitors cannot make one.

**The same wish again.** When a new wish asks for what an earlier one does, even in other words, the brain raises that wish's **Requested** count instead of adding a second. A declined or finished wish counts on as well.

**What it holds.** A title, a description of what was asked, a status (`new`, `planned`, `in-progress`, `done` or `declined`), a priority (`low` to `critical`; a new wish is `medium`) and the number of times it was asked for.

**Who sees it.** Trusted people and admins find **Wishes** in the box and can ask the brain to list them. Visitors see **Top Wishes** on the [public dashboard](#the-public-dashboard), under **About & connect**: the ten wishes asked for most, the latest updated first among equals, each with its title and the number of requests. Declined wishes are left out, and the description, status and priority are not shown. The website, search and Guest Ask leave wishes out. Because visitors read the title, keep names and private details out of it.

**Acting on a wish.** An admin opens it and changes its status or priority. To decline one, set the status to `declined` and, if you like, give a **Declined Reason**. It then leaves the public dashboard. To remove one, delete it. The status is a record only: it starts no work and tells nobody.

## Related docs

- [Content Management](/docs/content-management)
- [The Drive and Obsidian](/docs/drive-and-obsidian)
- [Publishing Integrations and Site Add-ons](/docs/publishing-integrations)
- [Interface Setup](/docs/interface-setup)
- [Agent Discovery](/docs/agent-discovery)
