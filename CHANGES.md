# Changes

## 0.8.1 (2026121500)

- **Zoom's reports go back about six months, not 30 days.** The *Zoom meeting reports* check on the
  System status page said that classes older than 30 days would never have attendance. They can
  still be fetched. Zoom gives at most one month of reports per request, so after a longer gap
  fetch the missing days in steps with the Zoom plugin's `cli/get_meeting_report.php`. Only the
  texts changed: the check still turns into an error after 25 days.

## 0.8.0 (2026112700)

- **Classes not held no longer count as absent by default.** A scheduled class with no Zoom
  session is still marked *Not held*, shown in the teacher reports and named in the notes, but it
  is no longer one of the teacher's classes or absences and no longer lowers their attendance.
  The new setting *Classes not held count as absent* (off) brings back the old behaviour. The
  overview keeps teachers whose classes in range were all not held, and its download calls the
  column *Not held* (*Of which not held* with the setting on).
- The all-courses overview's category filter names the categories of the viewer's courses
  whoever is logged in, instead of only those the logged-in user can browse.

## 0.7.0 (2026102001)

- **Joined before they were enrolled.** Someone who joined a class by its link before they were
  enrolled (a substitute teacher, a student enrolled late) is added to that class's list once
  they are enrolled as a student or teacher, so the class counts for them instead of showing "–".
  Only classes they joined, and only when they were enrolled after the class. The first sync
  after the upgrade adds those already enrolled.
- **Class list edits.** *Edit class list* on an ended class adds or removes people by hand, with a
  reason, logged and kept with who made it. An *Added* badge marks them in the class and teacher
  reports. Someone removed is never added back automatically. Teachers' lists need managers'
  *Exclude classes while teacher attendance is tracked*, as for exclusions.
- **Hidden and restricted activities count on the student's page and the course report**, as in
  course overall: hiding an activity after its classes no longer hides students' attendance.
- Backup, restore and the privacy provider cover the new list details.

## 0.6.0 (2026102000)

- **Contact numbers beside names.** Wherever Zoom attendance shows a person, users with the new
  *View contact numbers* capability (managers, teachers and non-editing teachers by default, not
  students) see the person's Mobile phone and Phone from their profile, with **Call** (`tel:`) and
  **WhatsApp** (`wa.me`) links. That covers the class report, course report, student page, teacher
  pages and the all-courses teacher overview. The downloads get a *Contact numbers* column.
- Numbers typed any usual way are shown in one international form, using a default country code
  (880): `01712345678`, `+8801712345678`, `8801712345678`, `008801712345678` and `01712-345678`
  all become `+8801712345678`. A number in both fields is shown once. A value that is not a phone
  number is shown as typed, without links. Downloads write the number without the `+`
  (`8801712345678`), since spreadsheets read a leading `+` as a formula.
- New settings under *Contact numbers*: which fields to show (Mobile phone then Phone, or one
  only) and the default country code.

## 0.5.0 (2026100700)

Fixes from an adversarial production review.

- **Expected lists are frozen when a class ends**, not a day later, with each user's groups, so
  group views of past classes use the groups at the time. A class reached long after it ended
  while its activity is hidden is not frozen (0.4.0 froze such classes with no students); the
  upgrade repairs those. The first sync after an upgrade freezes at most 2000 classes per run.
- **Not held needs proof**: besides the Zoom plugin's report position, the host must have a later
  session on record. A session without a participant report shows *No participant report* and
  counts for nobody.
- **Activities sharing a Zoom meeting**: each session counts where its schedule matches; a class
  held under another such activity shows *Held in another activity*, not *Not held*.
- **Teacher figures are protected**: while teacher attendance is tracked, setting class windows
  and linking Zoom identities to teachers need `excludetracked` too. Switching tracking off and
  on no longer wipes earlier not-held classes.
- **Restore**: a sync running during a restore no longer deletes the classes being restored;
  restored classes keep their real times; restored classes no longer make every sync revisit
  their activity.
- **Caching**: one cache entry per summary instead of one per change (the default file cache
  never removes expired entries); per-course versions; a sync that changed nothing keeps the
  cache. Viewers who see different identity fields do not share cached summaries.
- **Sync**: recent mod_zoom rows are looked at again (rows committed late), rows changed in place
  are noticed, and the first sync after upgrading is a full pass.
- **Retention**: at least 30 days, judged by class start.
- Download headings are protected from spreadsheet formulas too.

## 0.4.0 (2026100602)

Production readiness, from a full audit.

- **Past classes keep who was expected.** Once a class is over (after the *Not held after*
  delay), the sync freezes its expected students and teachers. Unenrolling, suspending or
  changing a user's role no longer rewrites past attendance and headcounts. The first sync after
  upgrading freezes every past class from the enrolments at that time.
- **Safe downloads.** Text that a spreadsheet would read as a formula (Zoom display names are
  typed by participants) is written as plain text.
- **Excluding a class needs a reason**, shown wherever the class is listed and recorded in the
  logs. While teacher attendance is tracked, excluding takes the new capability
  `local/zoomattendance:excludetracked` (managers by default).
- **Responsible teachers** per activity: limit teacher attendance to the chosen teachers.
- **Data retention**: *Keep classes for (days)*, off by default.
- **Faster hourly sync**: only activities with new Zoom data, schedule or settings changes are
  visited, with a full pass once a day. Identity links are recomputed in the background.
- **Cached reports**, rebuilt as soon as attendance, enrolments, roles, groups or settings change;
  the course report shows 50 students per page.
- **Backup and restore** of settings, responsible teachers and, with user data, past classes,
  their figures, frozen lists and identity links.
- **Health checks** on the system status report: the attendance sync and the Zoom plugin's
  report task.
- **Moodle app**: a *Zoom attendance* tab in courses.
- A class first seen after it ended is never marked *Not held* for teachers.
- The link page only offers users who can be expected, with the identity fields the viewer may
  see. A user's page only opens for users of the course. Numeric settings accept whole numbers
  only. Tables have captions for screen readers.
- Maturity is now beta. CI also runs Moodle 4.1 on PHP 7.4, and Behat features.

## 0.3.7

Wording: "class" everywhere, accurate window, exclusion and empty-list texts.

## 0.3.6

The class headcount counts present and partial together as present overall.

## 0.3.5

Class headcount: out of the expected students, how many were present, partial and absent.

## 0.3.4 and earlier

Teacher attendance ("When joined", progress bars, regular meeting time windows, teacher
visibility rules), student attendance reports, identity links, inferred windows and exclusions.
See docs/ARCHITECTURE.md.
