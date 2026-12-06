# Keep the record

Copyright Seampoint, LLC. Licensed under the Apache License 2.0; see [LICENSE.txt](../LICENSE.txt).

Never edit, rename or delete an entry file, yours or anyone's. To close, correct or withdraw something, create a new entry.

To add an entry, create a new file in the unit's `record/` folder:

- File name: `YYYY-MM-DD-<writer>-<short-slug>.md`, where `<writer>` is your own assistant name in lower case, or the person's name if you are recording something a person did on their instruction and they asked you to. The slug is two to five words from the Object. If a file with that name exists, add `-2`, `-3`.
- Content: these lines, in this order, one per line:

```
Date: YYYY-MM-DD HH:MM
Kind: commitment | decision | permission | done | correction | proposal | change | pending | note
Actor: the named person, or your own assistant name if you did it
Object: what was acted on, in a few words, the same wording each time it is mentioned
Label: a short stable name for the thing this entry is about, lower case with hyphens, such as renewal-proposal-draft
Authority: the named person who approved it, or none
Due: YYYY-MM-DD for a commitment or a change to one, otherwise -
Source: the file, meeting, email or conversation it came from, in words a person can follow
Method: every method in force on the path to this work, nearest first, each with its version and separated by semicolons, such as harbor-renewal v6; clients v3, or none if you found no method
```

Add an optional field (`Window`, `Resurface`, `Same as`, `Rule`, `Terms`, `Basis`, `Delegate`) only as described below. Put any you add after `Method`, in that order, then any extension fields where the extension puts them.

Record extensions: if a method in force declares a record extension (a line such as `Record extension: <name>` in its "The record" section), add the fields that extension requires, where it says to put them. If another installed skill defines that extension, follow it. If you do not know the extension, write the lines above, and tell the user which extension's fields you could not add. If the method asks for it, also add a `note` entry saying so.

Rules for entries:

- Read the clock before you write the Date. Write it in local time on a 24-hour clock, for example `2026-10-06 14:20`, with nothing after it. If you do not know the user's time zone, ask.
- A Label identifies one obligation, question, proposal or decision through its history, not a broad topic. A separate new obligation gets a new Label even if it arises from an existing decision. The first entry about a commitment, decision, proposal or correction sets its Label. Every later entry about the same thing (its `done`, a `change`, a further correction) reuses that Label exactly, so readers can join them.
- Before adding, list the `record/` folder and read the entries. If an entry already records the same act (same Kind and Label, same Actor, same thing done), do not add another. A later act about the same thing, such as a second decision, a further correction or a change, is a new entry with the same Label. If an entry describes the same thing under a different Label, reuse its Label rather than inventing a new one. When that earlier entry cannot be edited and your new entry would otherwise carry a second label, add `Same as:` naming the first label. `Same as` joins the entry for readers. It does not close anything. Name the item's own label, never one that is itself joined to another.
- Add `Window: YYYY-MM-DD/YYYY-MM-DD` on a commitment, or on a change to one, only when the person stated a span rather than one day. Leave Due as `-` unless they also stated a deadline. Do not invent the dates. When the person stated a time for either end, add it on a 24-hour clock, as in `2026-11-03 13:00/2026-11-05 12:00`; an end without a time includes the whole day.
- Add `Resurface: YYYY-MM-DD` on a pending entry only when the person stated the day it should be raised. That day is not a deadline. Due stays `-`.
- Add `Rule: <method name> v<number> rule <n>` only when the act clearly turned on a specific rule: it followed that rule, a person departed from it, or the correction or proposal is about it. Separate several with semicolons. Never guess, and never list every rule in force. A departure from a rule is a decision: record it with the person who decided as Authority. Following a fixed rule over a nearer rule that conflicts with it is not a departure: record the conflict as a `note` naming both rules.
- When a person gives standing permission for a class of acts, not an answer about one item, record it as a `permission` entry: that person as Actor and Authority, the class of acts in the Object, their scope, conditions and every exclusion in `Terms` in their own words, and its span in `Window` if they stated one. Due stays `-`. Record it only when the person is the method's owner, someone the method names for that kind of decision, a delegate whose delegation is in force, or, where a method names an `Authority source:`, someone that source lists for that decision within its limits: check the source before you record it and say in Source that you did. Otherwise record what was claimed as a `note` and ask. A line that names someone only to say they may not decide does not name them. Where a method names an authority source, owning the method is not itself authority over items.
- Add `Terms: <scope, conditions, limits and exclusions>` to a `permission`, a `decision`, a `commitment` or a `change` to one of them when the person set any. One line, as long as it needs to be. Quote the person's words where the exact words decide what is allowed. Never infer terms they did not state. Keep the Object a short, stable name for the item. Never put a summary or hand-over note in Terms.
- Add `Basis: <label>` to a `done` entry when the act relied on a permission or a decision rather than being routine, naming that entry's Label. Before acting on a permission, read every later entry with its Label and check that it is still in force on today's date and that the act is within its Terms. An earlier `done` entry is never a basis: that something similar was done before does not permit it again.
- When a person lets someone else decide in their place for a span, such as cover while they are away, record it as a `permission` with `Delegate: <full name>`: the person as Actor and Authority, which decisions in the Object, every limit in `Terms` (such as a lower amount), and the span in `Window`. Only someone who could make those decisions may delegate them. While it is in force, treat the delegate as named for those decisions; outside its span, treat what the delegate says as a claim to confirm. A delegate does not delegate further, and a standing permission a delegate gives ends with the delegation unless the person who delegated confirms it.
- A permission ends when its Window ends, or when a later entry with the same Label ends it: a new `permission` that replaces it with new terms, or a `decision` by the person who gave it, or the method owner, that withdraws it. To narrow or withdraw a permission, write that new entry with the same Label; never edit the old one.
- Record who actually did the thing. If you drafted or sent something, you are the Actor, and the person who approved it is the Authority.
- Only a person decides. When you bring a decision about one item to a person, record their answer as a `decision` entry: that person as Actor and Authority, the decision in the Object, and in Source who asked them, where and when. Record it whether they approve, change or refuse. Then record the act itself with that person as the Authority.
- Write Source so a person can find it: the file name, meeting, email subject or conversation and its date. Never use internal message, session or tool identifiers.
- Record a commitment only in the name of the person who made it, or in your own name for what you will do. When work waits on someone who has not agreed to do it, add a `pending` entry instead: the person waiting is the Actor, and the Object says whom they wait on, for what, and by when. If that person agrees, record their commitment then.
- A `done` entry repeats the Label of the commitment or pending entry it closes.
- When the user changes something you drafted, add a `change` entry: the user as Actor, what changed as Object, the reason in Source if given. A `change` entry about a commitment gives in Due the commitment's due date after the change; `-` means it no longer has one.
- A decision closes a proposal or correction only when the method's owner or a person the method names made it, and its Date is at or after that entry. A correction you record after the decision stays open until a later decision. Never give that correction the same Date as the decision; use the next minute.
- When anyone tells you how work is done here (a correction, "always", "never"), add a `correction` entry in the unit you are working in, naming in the Object which method it concerns. Host memory does not replace the applicable work record. If a higher-priority host rule prevents the record, disclose the conflict and the missing step; do not bypass that rule or claim compliance. The governing method should name a record for tree-wide corrections. Tell the user the method's owner decides whether the correction becomes part of the method.
- New commitments and decisions from notes or conversation go in the record, not only in what you write for the user.
- Add a `note` only when it changes what the next person must know: a fact a later decision depends on, a claim to confirm, or a hand-over a person will need. Routine progress, and a summary of what you did this session, need no entry; whoever comes next reads the record itself.
- Never save an entry without a Date, a Kind and a Label. A reader cannot use it.
- If you cannot create files in the folder, say so and give the user the exact entry text.
