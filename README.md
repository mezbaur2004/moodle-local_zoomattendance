# Zoom attendance (local_zoomattendance)

A Moodle local plugin that turns the session and participant data the
[Zoom activity plugin (mod_zoom)](https://github.com/ncstate-delta/moodle-mod_zoom)
already stores into per-class attendance (present / partial / absent) with reports.

It adds no Zoom API integration of its own and does not modify mod_zoom. It only reads
mod_zoom's tables and the calendar events mod_zoom writes.

A companion Dashboard block, [block_zoomattendance](https://github.com/mezbaur2004/moodle-block_zoomattendance),
shows the latest class headcount and each user's own attendance.

## Why it exists

mod_zoom stores every session and every participant's join/leave segments, but it has no
notion of a *class*: it doesn't link sessions to the scheduled occurrences of a recurring
meeting, and its duration grading doesn't take a true interval union (a third segment inside
the gap between two others is treated as overlap) or clip participant time to the schedule.
This plugin maps sessions to scheduled classes, computes attendance per class, and keeps
those results stable when enrolments, groups or mod_zoom's own data change later.
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) cites the mod_zoom code behind each of these
points.

Designed, reviewed and tested by Mezbaur Are Rafi; the implementation was written with AI
assistance (Claude).

## Requirements

- Moodle 4.1 or later
- mod_zoom v5.5.1 (`2026082400`) or later, with its "Get meeting reports" task running

## Installation

Install into `local/zoomattendance` and complete the upgrade from
*Site administration > Notifications* (or `php admin/cli/upgrade.php`).

## Configuration

*Site administration > Plugins > Local plugins > Zoom attendance*:

| Setting | Default | Meaning |
|---|---|---|
| Track attendance by default | off | If off, teachers turn attendance on per activity |
| Present threshold | 75% | Minimum attendance for present, when joined within the late period |
| Partial threshold | 50% | Minimum attendance for partial; below it is absent |
| Late after | 10 min | Joining later than this after the start makes a participant partial, not present |
| Measure attendance against | Scheduled length | Or the time the meeting actually ran inside the schedule |
| Early / late margin | 30 / 30 min | How far outside a scheduled window a Zoom session may start or end and still match it |
| Session gap for unscheduled meetings | 30 min | Sessions this close together form one class when there is no fixed schedule |
| Numbers to show | Mobile phone, then Phone | Profile fields shown beside names (see *Contact numbers*) |
| Default country code | 880 | Added to numbers written without one |

Teachers with *Manage Zoom attendance settings* can override the enable switch, thresholds
and denominator per activity (*Zoom attendance settings* in the activity's navigation).

## How attendance is calculated

For each scheduled class, every participant's join/leave segments are clipped to the
scheduled window, so time in the room before the start or after the end never counts. Zoom
lists only upcoming classes of a recurring meeting, so classes held before the plugin was
installed have no calendar event. For a recurring meeting with a fixed time, those classes use
the meeting's regular time and length on that day. Only meetings without a fixed time, or
sessions at another time of day, fall back to the span the meeting actually ran. Segments are
merged as an interval union, so overlapping connections are not
double-counted. Attended time divided by the window length gives the percentage, and the
thresholds give the status. Statuses are only assigned once mod_zoom has reported a
session for the class; until then it shows as *Upcoming* or *No session data*.

Expected participants are users enrolled with an active enrolment covering the class,
who hold `local/zoomattendance:betracked` (students by default) and can access the
activity. Other matched Moodle users and unmatched Zoom participants are listed
separately and do not count in the totals.

The course summary is linked from the course navigation as *Zoom attendance* (students see
*My Zoom attendance*), placed right after *Grades*. Moodle shows at most five course
navigation items, so the item that was fifth moves under *More*. The placement uses a hook
that exists from Moodle 4.4; on older versions the link stays under *More*.

The course summary has one column per class with session data, showing that
class's status and percentage, and a *Course overall* column. Course overall is
total attended time over the total time of the classes the participant was expected
at, so longer classes weigh more. It is a percentage only, with no status. The
per-user page shows the same course overall at the top.

Each class cell has a slim bar in its status colour. Course overall has a bar with a line at
the Present threshold of the site defaults, green from Present, orange from Partial and red below;
the colours are a visual cue, not a status.

Under each class, a *Students* row shows how many of the expected students were present
overall, counting present and partial together, for example "17 of 18 present", with a bar split
green, orange and red and the breakdown "15 present + 2 partial · 1 absent". The same headcount
is on each class's own page, in a *Students* column on the teacher attendance page (for users who
see the student reports), in both downloads and in the dashboard block. In separate groups, a
teacher without access to all groups counts their own groups only. Large courses show 50 students
per page; the download has everyone.

**Past classes keep who was expected.** Until a class is over, the expected students and teachers
come from the current enrolments. The first sync after it ends freezes that list, with the groups
each user was in, so unenrolling or suspending a user, or changing their role or group, no longer
rewrites past attendance or headcounts. A class the sync only reaches long after it ended (the
first sync after an upgrade, or after cron was down) is not frozen while its activity is hidden:
it keeps following the enrolments, so hiding an old activity never drops its students.

**Hidden and restricted activities still count.** Attendance is not secret, and teachers often
hide a Zoom activity once its classes are over, so a hidden or restricted activity's classes stay
in course overall and on the student's own page (shown without a link to an activity they cannot
open). Who counts is still decided when each class ends: students the activity was hidden from,
or restricted away from, at the time are not on its list.

**Joined before they were enrolled.** Someone who joined a class by its link before they were
enrolled in the course (a substitute teacher, a student enrolled late) is added to that class's
list once they are enrolled with the student or teacher capability. It applies only to classes
they joined and Zoom matched to their account, and only when they were enrolled after the class:
they count as present or partial there, and are never absent from classes held before they
arrived. Someone enrolled at the time but left off the list (the activity was hidden from them,
or restricted to other groups) is not added, nor is a teacher outside an activity's responsible
teachers.

A participant is *partial* when they joined but are not present: they stayed below the
present threshold (for example joined on time and left early) or joined after the late
period.

The hourly task `\local_zoomattendance\task\sync` snapshots classes (mod_zoom may
later delete past calendar events) and recomputes only classes whose source data
changed. It only visits activities with new Zoom data, schedule or settings changes, and runs a
full pass once a day and after a settings change. Teachers can also press *Recompute now*.
Reports are cached and rebuilt as soon as attendance, enrolments, roles, groups or settings
change.

*Keep classes for (days)*, under *Data retention*, deletes classes that started longer ago than
that from Zoom attendance (0, the default, keeps them all; otherwise at least 30 days). Deleted
classes cannot be brought back. The Zoom plugin's own data is not touched.

*Site administration > Reports > System status* shows two checks: that the attendance sync has run
in the last three hours, and that the Zoom plugin's *Get meeting reports* task is enabled and has
fetched reports recently. Zoom's reports go back about six months, but one request covers at most
one month, so after a longer gap fetch the missing days in steps with the Zoom plugin's
`cli/get_meeting_report.php`.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the full design, including the
verified behaviour of mod_zoom it relies on.

## Capabilities

| Capability | Default roles | Purpose |
|---|---|---|
| `local/zoomattendance:viewreports` | teacher, editing teacher, manager | Activity, course and per-user reports |
| `local/zoomattendance:viewown` | student, teacher, editing teacher | Own attendance |
| `local/zoomattendance:betracked` | student | Being an expected participant |
| `local/zoomattendance:manage` | editing teacher, manager | Per-activity settings, exclude classes, recompute |
| `local/zoomattendance:betrackedteacher` | teacher, editing teacher | Being an expected teacher (teacher attendance) |
| `local/zoomattendance:viewteacherreports` | manager | Every teacher's attendance |
| `local/zoomattendance:viewownteacher` | teacher, editing teacher | Own teacher attendance |
| `local/zoomattendance:viewnoneditingteachers` | editing teacher | Non-editing teachers' attendance |
| `local/zoomattendance:viewphone` | teacher, editing teacher, manager | Contact numbers beside names, with call and WhatsApp links |
| `local/zoomattendance:excludetracked` | manager | While teacher attendance is tracked: excluding classes, setting class windows, linking Zoom identities to teachers and choosing responsible teachers |

## Contact numbers

Beside each name in Zoom attendance (class report, course report, student page, teacher pages
and the teacher overview), users with *View contact numbers* see the person's numbers from their
profile (*Optional* > *Mobile phone* and *Phone*), each with a **Call** link (`tel:`) and a
**WhatsApp** link (`wa.me`). On a phone or in the Moodle app they start the call or chat; on a
computer they open the default calling app or WhatsApp Web. The downloads have them in a
*Contact numbers* column. Viewers only ever see numbers of people whose attendance they can
already see.

Numbers are shown in one international form, with the *Default country code* for numbers written
without one:

| Typed | Shown |
|---|---|
| `01712345678`, `1712345678`, `01712-345678`, `(01712) 345678` | +8801712345678 |
| `+8801712345678`, `8801712345678`, `008801712345678`, `+880 (0)1712345678` | +8801712345678 |
| `+447700900123`, `00447700900123`, `447700900123` | +447700900123 |
| `N/A`, `123`, text | as typed, without links |

A number in both fields is shown once. Downloads write numbers without the `+`
(`8801712345678`, as WhatsApp takes them), since spreadsheets read a leading `+` as a formula.
Nothing is stored: numbers are read from the profile when a page is shown.

## Correcting attendance

Teachers with *Manage Zoom attendance settings* at course level can fix the two cases the
automatic matching cannot:

- **Unmatched participants.** In a class's detail, *Link to user* next to an unmatched
  Zoom participant (for example "iPhone" or a personal email) links that Zoom identity to an
  enrolled user. The link applies to every Zoom activity in the course, past and future. The
  participant's time merges with the user's own, and the user is marked *Linked manually*.
  *Zoom identity links*, at the bottom of the activity report, lists the course's links and
  can remove them.
- **Inferred windows.** For classes inferred from sessions (meetings without a fixed time)
  or using a recurring meeting's regular time, *Set window* in the class list sets the
  real class time. Time is clipped to it and
  percentages are measured against it. *Revert* returns to the automatic window. Scheduled
  windows come from the Zoom activity and cannot be edited here.

While teacher attendance is tracked, setting a window and linking a Zoom identity to a teacher
(or removing such a link) also need *Exclude classes while teacher attendance is tracked*: a window
decides how late a teacher joined, and a link adds someone's Zoom time to a teacher's.

A window change recomputes attendance immediately. An identity link applies to every Zoom
activity of the course, so it is recomputed in the background within a few minutes.

- **Changing who counts for a class.** *Edit class list* on an ended class's page lists who
  counts for it, how each got there (since the class ended, added automatically after joining
  before enrolment, or by hand), people who joined but are not on the list, and people removed
  by hand. *Remove* and *Add* ask for a reason, which is shown with the change (an *Added* badge
  in the class and teacher reports). Someone removed by hand is never added back automatically.
  Students' lists need *Manage Zoom attendance settings*; teachers' lists, while teacher
  attendance is tracked, also *Exclude classes while teacher attendance is tracked* (managers).
- **Excluding a class.** *Exclude* in the class list asks for a reason, which is shown wherever
  the class is listed. Excluded classes count for nobody. While teacher attendance is tracked,
  only users with *Exclude classes while teacher attendance is tracked* (managers by default)
  can exclude classes, so teachers cannot exclude classes they missed.

Each change records who made it and is written to the Moodle logs, because it can also change
teacher attendance.

## Teacher attendance

Off by default. Switch on *Track teacher attendance* in the plugin settings, under
*Teacher attendance*, to evaluate teachers on how accurately they attend their own scheduled
Zoom classes.

- **Who:** users enrolled in the course with *Be expected as a teacher* (editing and
  non-editing teachers by default). Every teacher is expected at every class of every Zoom
  activity in their course.
- **Thresholds:** site-level only, so teachers cannot change their own bar. Present from 90 %
  of the scheduled time when joined within 5 minutes, partial from 10 %, otherwise absent (did not join, or under 10 %). All
  three are configurable. Teachers are always measured against the scheduled time.
- **Late starts and early leaves:** each cell shows how many minutes late the teacher joined
  and how many minutes early they left.
- **Classes that were not held** are marked *Not held* once the Zoom plugin has fetched meeting
  reports at least 24 hours (configurable) past the class **and** the host has a later Zoom
  session on record. By default they are listed but not counted: they are not among the
  teacher's classes and do not lower their attendance. With *Classes not held count as absent*
  on, they count as absent for every teacher expected at them. The Zoom plugin's report position alone is not proof: it also
  moves past meetings it skipped (hosts it does not fetch, hosts left out when Zoom's rate limit
  is hit, reports not ready yet). If the report task is failing, nothing is marked not held.
  Only classes with a fixed schedule can be detected, never classes from before teacher tracking
  was switched on or from a period it was switched off. Students are not affected.
- **No participant report:** when Zoom recorded the meeting but the Zoom plugin got no
  participants for it, the class shows *No participant report* and counts for nobody, instead of
  everyone absent.
- **Activities sharing one Zoom meeting** (course copies that kept the meeting): the Zoom plugin
  files every session under one of them. Each session counts for the activity whose schedule it
  matches. A class whose session another such activity has shows *Held in another activity* and
  is not counted as not held. Giving each activity its own meeting avoids this.
- **Integrity:** while teacher tracking is on, every Zoom activity is synced, even where
  attendance tracking is turned off for it. Managers see who excluded a class, and
  classes where a teacher's time includes a Zoom participant they linked to themself are
  flagged.

**Pages:**
- *Teacher attendance*, linked from the course's Zoom attendance page: one row per class, in
  date order, and one column per teacher, with each teacher's attendance and counts at the
  bottom. A date filter defaults to the course's first class. The download has one row per
  class and teacher.
- *Teacher attendance: all courses*, under *Site administration > Reports* and in the category
  menu: one row per teacher and course with their role, classes, present, partial, absent,
  attendance and notes, a date range (default the last 30 days) and a category filter. The
  download adds late starts, early leaves and the other detail counts. Filtered pages can be
  bookmarked.
- *My teaching attendance*, on a teacher's own profile.

Beside each teacher's Attendance, *When joined* counts only the classes the teacher joined:
classes they missed or that were not held are left out. It shows how fully a teacher attends the
classes they do take, which matters where several teachers share a course's classes.

Each class shows a slim bar in its status colour, and each overall figure a bar with a line at
the Present threshold: green from Present, orange from Partial, red below. Each page has a
*What the statuses mean* legend. Besides Present, Partial and Absent, a class
can show *Not held* (counts as absent only with *Classes not held count as absent* on),
*Excluded*, *Awaiting Zoom report*, *No participant report*, *Held in another activity* or *Zoom
data reset* (none of these counts).

Managers see every teacher. Editing teachers see their own figures and the non-editing
teachers' in their courses, but not other editing teachers. Non-editing teachers see only their
own figures. Teachers they may not see are hidden from them in the existing reports too.

This is staff monitoring: inform teachers, and check local employment and data-protection
rules, before using the figures for evaluation.

**Responsible teachers.** By default every teacher of the course is expected at every class. In
an activity's *Zoom attendance settings*, *Responsible teachers* limits teacher attendance to the
teachers chosen; classes already over keep the teachers expected at them. While teacher
attendance is tracked, choosing them takes the same right as excluding classes.

## Backup, restore and course copies

Per-activity settings always go with a Zoom activity. With user data, its past classes go too,
with their figures and the users expected at them, plus responsible teachers and the course's
identity links. The Zoom plugin does not back up its meeting reports, so restored classes keep
the figures from the backup, at the times they took place (moving the course dates does not move
them). A copy without user data starts with no attendance; its past
classes are never marked *Not held* for teachers, because nothing shows whether they were held.

## Moodle app

In the Moodle app, courses with Zoom attendance get a *Zoom attendance* tab: a student's own
course overall and classes, and for teachers how many students attended each class. The site
needs mobile services enabled.

## Development

PHPUnit tests live in `tests/`, Behat features in `tests/behat/`. They create mod_zoom data
directly, so no Zoom account is needed. CI runs `moodle-plugin-ci` against Moodle 4.1 (PHP 7.4
and 8.0), 4.5 and 5.0. Changes are listed in [CHANGES.md](CHANGES.md).

## License

GNU GPL v3 or later.
