---
title: "Who can see my information?"
section: "Use a brain"
order: 2
slug: "visibility"
description: "Public, Shared and Restricted notes, visibility before import, trusted Brains and private files"
---

# Who can see my information?

New Studio notes start **Shared** on Team brains and **Public** elsewhere by default. Check the audience shown before saving. A personal Brain is not a private folder. You don't need a website for public callers to read a public note. Making something Public takes the right to publish it: without it, Public is not offered and new entries start **Shared**. New events start **Restricted** and new decisions and insights start **Shared**, including when imported. Opportunities are always **Restricted**.

## <a name="choose-an-audience"></a>Public, Shared or Restricted? Choose an audience

| I want to share with…        | Choose     | Check before saving                                                                                                 |
| ---------------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------- |
| Anyone, including visitors   | Public     | Could I put this in a public answer?                                                                                |
| Everyone with trusted access | Shared     | This includes Trusted members, admins and Brains granted trusted access. It is not limited to a project or channel. |
| Administrators only          | Restricted | Other admins can read it too. Only admins can choose this level.                                                    |

If none fits, keep the material out of the Brain. **Restricted does not mean “only me”.** A role determines what someone can do, not just what they can read. A sign-in alone doesn't give someone permission to create a note.

## <a name="check-a-note"></a>Check note permissions in Studio

1. In Studio, open **Notes**, choose **New note** and write a harmless example: “We chose Saturday support because the shop is busiest then.”
2. Under **Visibility**, choose **Shared** and create the note. For an admin-only example, choose **Restricted** instead.
3. Open the saved note. The sentence above the text says who can read it: “Trusted members can read it.” To change that, choose the sentence, save and reopen the note.
4. For the Shared example, ask a trusted colleague to open the same note. Don't make a real confidential note Public to test access.

A team Brain normally keeps decisions and tasks it picks up from conversations **Shared**. In Studio, new notes also start **Shared** on Team brains. What you keep from the box is different: only you can read it until you share it ([notes only you can read](/docs/studio#own-notes)). This does not change existing notes, uploads or file sync.

## <a name="files"></a>Pictures, PDFs and translations follow their entry

A file that came from an entry can be read only by someone who can read that entry. It came from the entry when it was:

- uploaded while writing the entry in Studio;
- fetched from an address in the entry's file, when a folder is synced;
- generated for the entry, or chosen as its stock photo;
- made from the entry, such as a PDF or a social image;
- a translation of the entry.

Make the entry Restricted and these files are hidden with it. Make it Public again and they are back. If a file came from several entries, anyone who can read one of them can read the file. A file you made more private than its entry stays so.

**Files of their own keep their own audience.** A picture uploaded to the image library, a logo, a profile picture or a picture chosen in the site or dashboard settings stays as it is, whichever entries show it. The other way around, a picture that came from a private entry stays hidden in a public entry that only shows it. To publish it, upload it to the library or into the public entry.

Studio shows the audience a file has by itself. It can say Public while the entry it came from is Restricted; the entry decides.

### <a name="older-files"></a>Check older pictures

Earlier versions did not record where every picture came from. After an update, the brain cannot tell which entry these belong to: pictures uploaded into an entry, stock photos, and fetched pictures whose entry was renamed, deleted or given another picture before the update. They keep the audience they have, and saving the entry again does not change that.

To find them, open **Images** in Studio as an Admin. A fetched picture is often called "Cover image for" or "Inline image 1 for" and the entry's name. To hide a picture, ask the brain in the box to make it Restricted.

## <a name="before-sync"></a>Before syncing a folder

Use an empty vault or folder. Keep the originals outside it. For a new Markdown note, set the audience **before** copying it into the synced folder. Add `visibility: shared` to the existing YAML header, or start a new file like this:

```markdown
---
visibility: shared
---

# Saturday support

We need someone to answer on our busiest day.
```

Use `restricted` instead for an admin-only note. With the Drive, a new note without visibility starts Public from someone who may publish notes, such as an Admin, and Shared from anyone else; omitting the field when editing an existing note keeps its stored audience. Check the first sync plan and verify one saved note in Studio before copying the rest. See [Drive and Obsidian](/docs/drive-and-obsidian) or [local folders](/guides/self-hosting#bring-a-folder).

### <a name="groups"></a>Keep files for a group

An Admin can keep a record for the people in one or more [groups](/docs/studio) by naming them in its file:

```markdown
---
visibility: restricted
groups:
  - Board
---

# Minutes
```

- The members of **Board** read the record, and so do administrators. A member with a Public account, such as an advisor, reads it too, and reads nothing else that is not public: under **Shared with me** in Studio, or by asking the brain over MCP or in a direct message. With `visibility: shared`, everyone with trusted access reads it too.
- The name is the group's name on the **Groups** page; capitals don't matter. If there is no such group yet, only the people of its level read the record until an Admin creates it.
- To place many records at once, add `groups` to their files and sync, or save them on the drive as an Admin. Take a name out to end that group's access. To take out the last one, write `groups: []`: a file without the line keeps the stored groups.
- A `public` record is not kept for a group. A synced file that says both is not imported; a Markdown file is set aside as `.invalid`.
- Only an Admin can change `groups` through Studio, the drive or the brain's tools. Whoever can write to the content repository can change it there, as they can `visibility`.
- A PDF or EPUB carries both fields in its `.meta.json` file. An image file cannot carry them, so a brain rebuilt from its files leaves an image without its groups.

## <a name="copies"></a>Where else can the information go?

- **Chat and models.** An audience controls readers, not where processing happens. Before uploading sensitive text, check the channel's members and ask the operator which providers handle chat, indexing and files. A local chat model alone doesn't make every step local.
- **Website.** Public is an audience, not a publication command. A draft is not an access control. [Check publication separately](/docs/troubleshooting#post-not-live).
- **Other Brains.** Approving an outbound contact is different from trusting it to read Shared material. A trusted peer can take a signed copy of eligible Shared entries. [Check both directions](/docs/connect-brains).
- **Files and history.** Repository readers, backup operators and people who have downloaded a file can have copies outside Studio. Git history can keep older versions. Review access to the repository before [connecting Git](/docs/directory-sync-git).

## <a name="wrong-audience"></a>I saved something for the wrong audience

Limit the audience immediately, or ask an admin to do so. Check the reopened entry and the synced file. If it appeared on a site, update the live site and verify the public URL signed out. Tell the responsible administrator what was exposed and where. Treat shared links, prior downloads, messages, Git history and caches separately. Making an entry Restricted cannot recall a copy someone already took. If it included a credential, have its owner revoke or rotate it with the provider.
