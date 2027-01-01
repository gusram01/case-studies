# Personal Agent

I'm building Personal Agent to be my chief of staff: one assistant I can hand things to, which keeps them moving while I do something else.

The goal is for it to manage my agenda, take notes in meetings, start work on projects and move several things forward at once. It will do that by coordinating a team of specialized agents and bringing the decisions back to me.

It's being built in stages. **The first stage works today:** I give it a thought from my Android phone, and AI works out what it is and organizes it. Everything else depends on this step, because an assistant first has to take in and understand what I tell it.

## Case study: who has the last word?

An assistant that acts for me will sometimes be working on something while I'm changing it. When that happens, my decision has to win, and its useful work shouldn't be thrown away.

That problem already shows up in the first stage. What should happen when the AI answers after I've edited the item?

### Demo

<table>
  <tr>
    <td align="center" width="33%"><a href="https://media.gusramirez.dev/personal-agent/android-demo-v1.mp4"><img src="images/1-failed.png" width="250" alt="Inbox showing the saved basil thought with the message: Classification failed. Your text is saved."></a></td>
    <td align="center" width="33%"><a href="https://media.gusramirez.dev/personal-agent/android-demo-v1.mp4"><img src="images/2-edited.png" width="250" alt="Item detail titled My garden, still marked as failed, with a Retry classification button."></a></td>
    <td align="center" width="33%"><a href="https://media.gusramirez.dev/personal-agent/android-demo-v1.mp4"><img src="images/3-retried.png" width="250" alt="The same item after the retry: type Idea, title My garden, and the tags gardening, herbs and kitchen."></a></td>
  </tr>
  <tr>
    <td align="center">1. Classification fails.<br>The text is already saved.</td>
    <td align="center">2. I change the title<br>to “My garden”.</td>
    <td align="center">3. The retry adds a type and tags.<br>My title stays.</td>
  </tr>
</table>

**[Watch the 43-second video](https://media.gusramirez.dev/personal-agent/android-demo-v1.mp4)** (opens in your browser, captions, no sound)

The note is invented and the app runs in a test setup. I triggered the first failure on purpose. The retry is a live AI call.

### How it works

<img src="images/how-it-works.png" width="400" alt="Flow diagram. The Android app sends a thought to the backend, which stores it in the database first and then asks the AI model for suggestions. For each title, type or tags suggestion: if I did not edit the field, use the suggestion; if I did, keep my edit. The result is saved in the database.">

The thought is saved before the AI runs, so an AI failure doesn't lose it. The original text is also kept separately from the version I can edit.

### The decision

The app remembers which fields I've edited. An AI answer only fills in the others, including when I retry after a failure.

| Option | Result |
| --- | --- |
| Save the whole AI answer | Simple, but erases my title |
| Ignore the AI after any edit | Keeps my title, but loses the type and tags |
| **Decide field by field** | Keeps my title and uses the rest |

The cost is more state to track, and more cases to test.

### Testing

Automated tests cover AI failures, edits made while the AI is working, and retries. They use scripted AI answers, so they check that my edits are kept. They don't measure how good the suggestions are.

## Where it stands

| Stage | Status |
| --- | --- |
| Take in what I tell it, understand it and organize it | Working for text and links |
| Manage my agenda and take notes in meetings | Where it's going |
| Start projects and move them forward | Where it's going |
| Coordinate a team of agents as chief of staff | Where it's going |

This is a personal project in active development, last checked on December 31, 2026. The source code is private.

Built with Kotlin, TypeScript and Cloudflare, with help from AI coding agents.
