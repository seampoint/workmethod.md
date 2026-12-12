# Changes

## 1.2.5 who requested an act, open-items rules, computed views

- Packages 1.2.3 and 1.2.4 were never released here. Seampoint Workbench shipped a modified copy of this skill numbered 1.2.4, which does not have the open-items rules below. This package skips both numbers so that a higher number means newer rules.

- When an assistant writes an entry for an act it did because a person requested it, and that person is neither Actor nor Authority, Source names who requested it, where and when. It uses the name the person gave, or else the name the host shows for its user and says so. It writes names, never email addresses or account identifiers. If the names it can see disagree, including the user a connected service is signed in as, or it cannot tell who requested the act, Source says so and names no one as the requester. Before this, an entry for an assistant's own act named only the assistant, so a record several people share could not say whose work it was.
- Each person needs their own assistant account. On a shared account an entry can name the wrong person, and the format cannot tell them apart; the known limits now say a shared account is not supported.
- An assistant now works in a folder someone else owns, or a team's shared folder, through the access of the person it works for. Before reading through a connector it checks which account the connector is signed in as, where the connector can say. It works through another person's account only when a method names that account for the work, and through the person's own account outside the folder's organization, such as a personal account on a firm's folder, only when the person confirms it. Before this, step 6 told it to stop when the connector's account differed from "the one holding the folder", which some models read as any account other than the owner's, so in a shared team folder no member but the owner could have the assistant record work.
- A method may carry an optional `Deciders:` header line naming the people besides the owner who may accept or reject proposals and corrections about that method. A reader lists a decision by someone not on the line and says so; it does not ignore the decision. Without the line, readers judge from the method's prose, as before. Earlier readers ignore the line.
- A proposal or correction is reported as open only when no decision dated at or after it accepts or rejects it, or when the reader can see that nobody who did could decide at that Date. A decision that was valid when made still counts after the owner or the method changes.
- A `done` that withdraws a commitment carries the commitment's label, as any `done` does.
- A commitment entered again restates its own Due and Window, and earlier changes no longer apply. If changes at the same Date give different values, the reader names them and does not choose.
- Due is optional on a `change` to a commitment: leaving the line out keeps the date, and `-` clears it.
- A `Same as` that names a label itself joined to another label in the folder is a broken join. The reader keeps the entry under its own label and reports it.
- Entries whose fields are all the same count as one, so an accidental double write is not a tie. The comparison includes fields the reader does not know.
- A field with nothing after its colon is read as missing. A file whose Date, Due, Window or Resurface is not in the stated form is malformed: the reader reports it and does not count it. An entry with no `Method:` line still counts, because that field is optional. Some existing entries, such as a Date with no time or `Due: none`, will now be reported. If such a file could change a list of open items, the reader says the list is incomplete.
- An application may ship a view computed from methods or records as a specification and test cases instead of code. The assistant writes its own implementation for the run and uses it only if every test case passes; otherwise it builds the view by reading and says it is unverified. A view with anything unread, or uninterpretable in a way that could change the result, is marked incomplete. Applications that ship code are not affected.
- These changes add one optional header line and no Kind or entry field. Existing entries stay as written, but the rules above can change how a reader reports them.

## 1.2.2 working-draft rule change

- Before a consequential act in a run with no person able to answer, the assistant establishes a durable trail: an act entry that a rule in force allows, or the run's output kept for the owner by the host or in a folder a method names. The trail identifies the act, the instruction that authorized it, when it happened and its result. If neither route is available, or the assistant cannot establish that the output is kept, it holds the act and reports the gap. Before this, a run could act on a person's earlier yes and leave nothing in the firm's files or anywhere the owner would see. The rule grants no permission to write an entry or a report file.
- This patch changes one rule. It adds no Kind and no field. Package 1.2.1 and earlier do not hold such an act, so under one owner's tree a run can show either behavior until every instance updates.

## 1.2.1 working-draft rule changes

- When two methods that both apply conflict and neither is nearer the work, neither wins. The reader names the conflicting rules and both methods, asks the user which to follow, and suggests taking the conflict to both owners, or to a person a method names to look after its methods. Before this, the draft settled only conflicts where one method was nearer.
- With no person able to answer during a run, an assistant writes no entry unless a method allows it, and reports in the run's own output, because an unattended run must not write to a person's record without the person. Earlier packages told it to leave a `pending` entry. A scheduled run set up earlier stops leaving `pending` entries when its skill updates, and stops work on a path where it cannot read a method or list a folder. Check where its output goes before updating.
- A person who drops a commitment, or no longer waits on a `pending` entry, closes it with a `done` entry whose Object is `Withdrawn:` followed by that entry's Object. Readers report it as withdrawn, not completed. A reader built earlier still computes the right open or closed status, and the word stays in the Object it reads.
- A method's owner may let a stated class of consequential acts go ahead by a rule that says it applies without asking and names the act and its limits. Before this, the draft had no way for an owner to set that level, while a yes typed into a run's instructions could repeat any act. Such a rule counts only when a record holds the owner's decision adopting it or the owner confirms it, and each act under it is recorded. A consequential act now repeats in a run with no one present only under such a rule; a yes to one named act stays as it was. A scheduled run that repeats one on a typed instruction stops and says so in its output when its skill updates, so write the rule and record the decision before updating.
- When a change lets an act go ahead without asking or takes a decision from a person a method names, the assistant says once what that lets happen.
- `Fixed:` may start a line under Decisions that belong to people, so methods below cannot replace or loosen it, by naming someone else or by letting the act go ahead without asking. Without it, a nearer method can, as the draft already allowed.
- What notes suggest, or what someone reports a person decided, is a `note` until that person confirms it. A `decision` entry counts as someone's yes only when its Source says who asked them, where and when, or quotes their own words from a message or recording. A method's owner may name notes a person wrote or signed that count.
- The specification's list of consequential acts now matches the skill's: it adds what is shared or promised outside the firm, a default decider, and two sentences on a decider's own instruction and on doubt.
- The skill also: holds, with no one present, a step that changes what other people see or rely on unless a method or the person who set up the run named it; keeps an apology, bad news or anything about someone's job for the person unless they approved that exact message or a method's rule says otherwise; stops asking which to follow when the method reserves the point for someone else; writes a `done` on someone else's commitment only on their word or for its own act; says what would happen, to whom and on what terms when it brings a decision; edits a new unsaved file without searching for its method, and says so; and offers a method's owner the rule change when they say "always" or "never".
- The skill also applies when someone asks the assistant to decide, approve, pay or promise something at work.
- A method's owner may delegate adopting such a rule, by their own `decision` or word. A method with no record beside it names, under The record, where adoption entries and acts under its rules go.
- This patch changes rules. These changes add no Kind and no field. The rules below on ties and on a Window with a Due settle outcomes the draft left open.
- The skill now states more of what the specification says: `open-items.md` carries the status rules, `record.md` tells a wait on someone from a step the assistant could not finish, a method name ends with its version, and a writer of rules gives reasons and names what a rule rests on.
- A `done` follows an item when its Date is the same minute as the item's Date or later, in existing records too, so a same-minute `done` closes the item. The draft left that tie undefined. A writer gives a new commitment or `pending` entry a later minute than a `done` with its Label, as a writer already did for a proposal or correction and a decision.
- A commitment with both a Window and a Due is overdue after the Due, even inside the span. If entries of the same Kind and label that differ share the latest Date, none of them is the current state: the reader names them and does not choose. A writer gives a later entry a later minute. A change that gives no Window leaves an earlier Window in place, and `Window: -` clears it.
- The skill's rules on closing a proposal or correction now say the decision must accept or reject it, as the specification does.

## 1.2.0 working-draft rules

- Number rules and keep each number for as long as the rule exists, so overrides, entries and reviews can cite `<method name> rule <n>` reliably.
- Let a rule carry its reason (`Because:`) and what it rests on (`Rests on:`). A reason helps a person apply a rule to a case it did not foresee; it never sets the rule aside. A good reason names what following the rule protects or gains: a failure or harm it prevents, an option it keeps open, or a better result it makes possible.
- Add fixed rules (`Fixed:`). Methods below may add to a fixed rule or make it stricter, never replace or loosen it. A reader that finds a conflict follows the fixed rule and tells the user. This narrows the nearest-method-wins rule for thresholds and limits that a team or project must not relax.
- Add an optional `Rule` field naming the rule an entry applied or departed from, written only when the act clearly turned on that rule.
- Add rule reviews to the applications in section 7.
- Readers that ignore `Rule` still read every entry. `Fixed:` changes precedence: a reader that does not know it applies nearest-method-wins and follows a nearer rule that loosens a fixed rule. A method owner cannot rely on a fixed rule until the assistants reading that tree implement this draft.
- A nearer rule counts as stricter only when every act it allows, the fixed rule also allows. Following a fixed rule over a conflicting nearer rule is recorded as a note, not as a departure.
- A removed rule keeps its line as `Removed in v<number>.` Skipping the number is not allowed, because rendered Markdown renumbers the list.

## 1.1.1 working-draft alignment patch

- Label the format the WORKMETHOD.md 1.1 working draft, since 1.1.0 added the optional Window, Resurface and Same as fields.
- Bring the open-items procedure into line with the specification on joins: a join is one step, a join to a label not in the folder or to the entry's own label is ignored and reported, and chains and loops are never followed.
- Say in the skill that only the method's owner or a person the method names closes a proposal or correction.
- Say where optional fields go: after Method, in the order Window, Resurface, Same as, then any extension fields.
- When a declared record extension is unknown and the method asks for it, add a note entry saying so.
- The specification's fields and rules, the entry format and the examples are unchanged.

## 1.1.0 working-draft record fields

- Add optional Window, Resurface, and Same as fields so a span, a raise day, and a second label can be recorded without editing an earlier entry.
- A decision closes a proposal or correction only when it is dated at or after that entry.
- Teach readers and the open-items procedure to use the fields. This package does not define an attention product.
- A Same as join is one step: chains, loops and joins to a label not in the folder are ignored and reported.
- A writer never gives a proposal or correction the same Date as a decision it follows.
- Minor version: new optional record fields are a format addition. Readers that ignore them still read every entry.

## 1.0.2 working-draft packaging patch

- Rename the standalone attribution file to NOTICE.txt without changing its contents, and reject unsupported or hidden resource filenames in source checks.
- Package the standalone skill inside one workmethod-md folder for native Claude uploads.
- Keep instruction behavior and the WORKMETHOD.md working-draft format unchanged. Claude web native import, file operations and the independent snapshot audit completed in one isolated trial; behavioral gaps remain as documented in docs/qualification.md. Previously released assets remain unchanged.

## 1.0.1 publication candidate

- Distinguish package version from working-draft format status and remove the universal vendor-retention assurance.
- Align reader recognition with compatible two-line headers while requiring all three header lines for newly written methods.
- Align owner-controlled method changes: no autonomous edits, exact confirmation, versioning, readback and recording.
- Clarify item-level labels, the Due exception for changed commitments, coverage disclosures, canonical destinations, host-memory conflicts and unavailable practices.
- Include standalone NOTICE attribution and explicit qualification/known-limit documentation.
- Preserve the example method and record contents. No new Resurface field, cross-tree join or automatic CRM activation is introduced.

## 1.0.0 private draft

Initial specification, standalone skill, starter template, fictional examples and plugin manifests. Subsequent private refactoring split procedure references and clarified when record rules must be loaded.
