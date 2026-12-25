---
name: remember
description: "Saves or corrects one note in the user's Agent Memory (a decision, fact, preference, lesson or piece of project context), so it can be found in a later chat or in another connected app. Use when the user says \"remember this\", \"save this to memory\" or \"note that we decided\", wants to correct something saved earlier, or accepts an offer to save. Use it too, before any Agent Memory tool, when the user says \"forget the note about ...\" or \"delete my note\", or asks to remove or erase a note saved in Agent Memory, not in another app: its tools cannot erase, and only this skill says what can be done and which versions have to be erased. Saves only what the user asked to keep."
license: MIT
---

# Save to Agent Memory

A saved note is stored in the user's Mnemoverse account. The user's other apps connected to that account can find it.

## What to save

- What the user asked to keep, or agreed to keep. When something durable comes up in the work (a decision with its reason, a correction, a lesson from a failure), offer once, in one line, and save after the user agrees.
- Only the fact itself. Do not save the conversation, the contents of files, or details nobody asked to keep. Do not look through earlier chats, uploaded files or Claude's own memory for things to save.
- Never passwords, API keys, tokens, payment data, one-time codes, government IDs or health records, even when asked. Refuse that part in one sentence and save the rest if anything is left.

## How to save

1. **Check the connection.** The tool is `memory_write`. If it is missing or asks for a sign-in, use the `setup` skill. Do not pretend that something was saved.
2. **One fact per note.** Several facts are several notes. Say how many.
3. **Write it so it makes sense on its own months later:** what was decided or observed, why, and where it came from when that is known. Keep the user's own words.
4. **Choose the place.** Without `domain` the note goes to the user's general memory. To keep a project's notes together, pass a `domain` such as `project:maple`. Call `memory_stats` first and reuse the spelling that is already there, because a different spelling opens a separate store. Write to a shared room only when the user names it, and show the text first: its members will see the note, and it cannot be taken back.
5. **Report the result.** Show the stored text word for word and say whether it was stored. If the answer says that the exact text is already saved, tell the user it is already there and do not reword it to get it in. A write with `supersedes` is the exception: nothing was replaced, so word the statement differently and send it again.

## Correct a note

Find the note with `memory_read` and make sure it is the one the user means. If the result says that it was replaced, it is an outdated version: `memory_history` shows the current one. If that one is already right, say so and save nothing.

Save the corrected statement with `memory_write` in the same `domain`, and pass the id of the current version in `supersedes`. The service refuses the id of an outdated one. When a long history was cut short and the current version is not in it, call `memory_history` again with the id that the newest entry names as its replacement, until the current version appears. If a call fails or it still does not appear, tell the user that you could not find the current version, and save nothing. If the current version was erased, save without `supersedes`. The new text takes the place of the whole note, so keep in it what still applies. The earlier version is marked as outdated and kept: anyone who may read it can still look it up.

In a shared room, save the corrected statement as a new note and say in it what it corrects. Pass `supersedes` there only if the description of `memory_write` says that rooms accept it.

## Forget a note

These tools cannot erase a note, so never say that you erased one. Find the note with `memory_read` and `include_history`, because the user may mean a version that is already outdated, and make sure it is the right one. If the user means everything about a topic, search again in other words and say that a search can miss notes. For the user's own notes, offer what is possible:

- **Mark it as no longer valid.** Read the current version first; find it as described under **Correct a note**, and if you cannot, say so and save nothing. If it does not say what the user wants forgotten, say that the old text is already marked as outdated, and leave the current version as it is. Otherwise save a short statement that names the topic and says that it no longer applies, in the same `domain`, with the id of the current version in `supersedes`. Do not repeat the text the user wants forgotten. Keep in the statement what else the note says and still applies. The old text is kept, and an ordinary search can still return it, marked as outdated, until the user turns on **Hide replaced memories** in the console under **Settings**. A search with `include_history` returns it even then.
- **Erase one note for good.** Only the user can do this, outside the chat, through the REST API, and it cannot be undone. Every version of the note has its own id. Each version that holds the unwanted text has to be erased; a version that the user wants to keep can stay. Before you answer, collect every version with the five steps below. How the user erases them is described at https://mnemoverse.com/docs/api/claude-apps#delete-a-memory. support@mnemoverse.com can explain it, but do not say that support will erase the note.
- **Erase all personal memory.** In the console at https://console.mnemoverse.com, under **Settings**, the user can clear all personal memory or delete the account. Clearing does not touch notes in shared rooms. After an account deletion they stay too, except in a room of the user's that is archived or where nobody else can write: that room is normally deleted with the account.

To ask for a note to be removed from a shared room, the user writes to support@mnemoverse.com. Support reviews the request.

### Collect every version of a note

Take all five steps yourself before you answer. Do not leave one as an offer.

1. Call `memory_history` with the note's id. Every entry is a version of this note, even when its text looks different. An entry names the versions it replaces and the one that replaced it.
2. Call `memory_history` again with each named id that is neither in the list nor reported as no longer available (`dangling`). Go on until the tool has answered for every such id.
3. Check the list. It is complete when it holds the note itself and every id that its entries name, even if an answer said that it was cut short (`truncated`): go to step 5. If even one of these ids is missing, the list is not complete, whatever the reason: that version was erased earlier, or a call failed.
4. Look behind the missing id, because other versions may be out of reach there. Search with `memory_read` and `include_history`, without `domain`, and take steps 1 and 2 for each result that could be a version. If its history holds or names the missing id, its entries are versions of this note too. If nothing is missing from its history, it is a different note. Otherwise ask the user.
5. Give the user every id with a few words on what that version says, so that they can choose which ones to erase and first save what they want to keep. Say that the list is complete, or, when an id is missing, that it may be incomplete. A statement that marks the note as no longer valid is one more version, so add its id.
