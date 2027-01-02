# Email Templates

Used in Step 9 of SKILL.md.

### Email Summary Template

```markdown
[Subject Line: [Day of the week] School Summary Update]
---
Daily summary for [Day of the week]
[YYYY-MM-DD]
---

## ALERTS
* [Child] - [Alert] [1]
[Only show this section if there is at least one alert.]

---

## NEEDS YOUR ATTENTION
* [List every open needs your attention item from `school-tasks.md`, as: T-002 - Child - Item [2]. New ones from today start with NEW:]

---

## PARENT TODO (Just reply to tell me once something is done)
* [List every open parent to-do from `school-tasks.md`, soonest due first, as: T-001 - Child - Task - Due date [3]. New ones from today start with NEW: and past due ones start with OVERDUE:]

---

## DEADLINE OR PROJECT
[Sort by what is due the soonest from today and make sure to include them all, one bullet each]
* [Child] - [Project / Assignment Name] - [Due date] - [quick summary detail including the teacher name] [4]

---

## EVENTS UPDATED [by Assistant's name]
* [Child] - [date] - [time or "All day"] - [Calendar event title] [5]
[Repeat for each event]
[For a change: CHANGED - Child - event title - was (old date), now (new date). Use CANCELLED or POSTPONED the same way.]

---

## WHAT I DID SINCE LAST TIME
* [List each change made from a parent's reply, as: T-001 - marked done - from [parent]'s email, 7:15 pm]

---

## TEACHER UPDATES
[Group each list by child so each child has their teacher alerts together]
* [Child Name]
  * [Each teacher update] [6]

---

## INFORMATIONAL ONLY
[Organize any information that doesn't fit in the other categories here]
* [Child, or "All"] - [Item Name] - [quick and concise summary detail] [7]

---

*Generated:* [Timestamp]
*Messages used:*
[1] [from email] - [Email subject line]
[List every email used once, in number order]
```

**Template rules**
* Keep the sections in this order. Only show a section when it has real content. If it has none, leave out its title, its divider line and any filler such as "No alerts today." This applies to every section, including ALERTS.
* Keep each item to one or two lines. Do not put the sender, subject or other source details in the sections. Use only the small number, which matches the list in the footer.
* If several items came from the same email, they share the same number
* Put the details of every section in a bulleted list under its title, even when there is only one item. Never put a plain paragraph right after a section title. Some email apps drop the line break and run the two together. In HTML, use `<h3>` for the title, then `<ul><li>`. For TEACHER UPDATES, make each child a bullet with their updates in a list inside it.
* Only section titles are bold, not the items under them

### Connector Failed Template

```markdown
[Subject Line: ACTION NEEDED: Could not read school email - email connector needs to be fixed]

I could not read your school email today, so I do not know if the schools sent anything. Please check your inbox yourself until this is fixed.

**Checks today:**
* [Run time] - [failed or missed] - [reason]

**Last time I could read email:** [date and time of the last yes or partial check, or "never"]
**Scheduled days in a row without reading email:** [number]

**How to fix it:**
1. Open the connector settings in the app that runs this skill (Claude or Codex).
2. Reconnect [email account name] and sign in again if asked.
3. Run `/school-events` to check that it works. I will catch up on anything missed.

**Still open from earlier:** [every open item in `school-tasks.md`, or "Nothing open"]
```
