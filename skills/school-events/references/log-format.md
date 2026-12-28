# Memory Log and Task List Format

Used in Step 7 of SKILL.md.

Keep two files in `tmp/school-events/`. Do not create a new file each day.

**1. `memory-log.md` - what the skill has done**

*Runs* - add a row when the run starts and complete it when the run ends, so a run that fails partway still shows. Newest first.

```
| Date | Run time | Type | Started | Finished | Email read? | New items | Summary |
| 2027-01-05 | 6:00 pm | scheduled | 6:02 pm | 6:06 pm | yes | 1 | sent 6:06 pm, thread 98765 |
| 2027-01-05 | 12:00 pm | scheduled | 12:02 pm | 12:03 pm | failed: signed out | - | - |
| 2027-01-05 | 7:00 am | scheduled | 7:03 am | 7:05 am | yes | 2 | - |
```

* Run time: the latest time in `skills/schedule.md` that is at or before the start time. If the run starts before the first run time of the day, it belongs to the previous day's final run.
* Type: scheduled, manual or missed
* Mark any earlier run time today that has no row as missed. Only do this on the days listed in `skills/schedule.md`. A day off is not a missed run. Missed means the run never started. Failed means it ran but could not read email.

*Emails handled* - add one row for every school email, as soon as it has been handled. Newest first.

```
| Message ID | Received | From | Subject | Child | Type | Details | Calendar event ID | Task ID | In summary |
| 12345 | 2027-01-05 6:40 am | Example High School | Early Release Friday | Sam | event | Early release Fri Jan 8, 11:20 am | abc123 | - | 2027-01-05 |
```

* Type is one of these. If an email has more than one item, add a row for each with the same message ID:
	* alert (lockdown drills, fire drills, etc)
	* deadline or project (due dates for projects, assignments, tests, extra credit, exams, etc)
	* parent to-do (something a parent can finish once: teacher requesting items, form to fill out, payment due, etc)
	* needs your attention (items you have decided need a parent to do something, such as remove a calendar item or clarify a detail)
	* teacher update (general updates from a teacher, child acknowledgment - praise or issues, etc)
	* event (items added to the calendar already)
	* information only
	* parent reply (a reply from a parent handled in Step 8)
* Details: enough to write the summary later without opening the email again
* In summary: the date of the daily summary that included it. Leave it blank until that email has been sent, or shown on screen instead. Blank rows are what the next summary needs to cover.
* When rows are more than 90 days old, move them to `memory-log-archive.md` in the same folder. Do not delete them.

**2. `school-tasks.md` - what the parents still need to do**

Add a row for each parent to-do, deadline or project, and needs your attention item.

```
## Open
| ID | Type | Child | Task | Due | From / Subject | Added |
| T-001 | parent to-do | Sam | Sign field trip form | 2027-01-12 | Example High School / Field Trip | 2027-01-05 |

## Done
| ID | Task | Child | Completed | Closed by |
```

* Give each task the next unused ID and never reuse one
* Open tasks carry forward every day until a parent says they are done. Never mark a task done yourself, even if the due date has passed.
* A parent can complete a task by moving it to Done in this file, telling you in the app, or answering the summary email (see Step 8)
* If a task is past due, keep it and mark it OVERDUE in the summary
* If a reminder changes the due date, update the existing task and note the old date
