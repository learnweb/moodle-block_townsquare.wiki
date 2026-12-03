Town Square is a block for the dashboard. It shows the deadlines and the forum posts of all courses of a user in one
list, grouped by day. This page explains what Town Square shows, what the buttons do and what administrators can set.

---

## What Town Square shows

### Deadlines

Town Square shows the calendar events of all activities that come with Moodle, for example the due date of an
assignment, the closing of a quiz or the phases of a workshop. Activities from other plugins are only shown if the
plugin supports Town Square (see [Plugins that support Town Square](#plugins-that-support-town-square)).

Deadlines of the same activity type in the same course at the same time are shown as one entry.

Two kinds of deadlines follow extra rules:

- **Assignments**: the due date appears once submissions are allowed and disappears one week after the due date. The
  "grading due" date is only shown to users who can grade the assignment.
- **Expected completions**: when a teacher sets "Expect completed on" for an activity, Town Square shows this date.
  This works for all activities, also for activities from other plugins. The entry disappears as soon as the user has
  completed the activity.

### Posts

Town Square shows the posts of the Moodle forums with the author, the discussion, the beginning of the message and a
link to the post. Private replies are only shown to their author and to the user they are addressed to.

### Who sees what

A user only sees what they could also find in their courses: courses with an active enrolment, activities that are
visible and available to them, activity types that are enabled on the site, and entries within the
[search time span](#settings-and-capabilities).

---

## The block

- **Tabs**: all entries, only deadlines or only posts. The deadlines tab starts with today and shows past deadlines in
  a section of their own.
- **Course filter**: hides the entries of single courses.
- **Time filter**: shows only the entries of the last and the next 2 days, 5 days, week or month, or all entries.
- **Refresh button**: collects the latest posts and deadlines again.
- **Menu (⋮)**: saves the course filter and the time filter, or resets them. Saved filters are set again at the next
  visit.

### How up to date the list is

Collecting the entries of all courses takes time, so Town Square keeps the list for **30 minutes** in the session of
the user. New posts and deadlines appear after these 30 minutes, after a click on the refresh button or after logging
in again. Entries that the user is no longer allowed to see are removed right away.

---

## Setting up Town Square for all users

Users can add Town Square to their own dashboard. To show it to all users:

1. Go to _Site administration > Appearance > Default Dashboard page_.
2. Turn editing on and add the Town Square block.
3. Click _Reset Dashboard for all users_.

The reset replaces the dashboards of all users with the default dashboard, so blocks that users added themselves are
removed.

---

## Plugins that support Town Square

Activities from other plugins can show their posts and deadlines in Town Square. Nothing needs to be set up: if both
plugins are installed, the entries appear.

---

## Settings and capabilities

_Site administration > Plugins > Blocks > Town Square_

| Setting | Default | What it does |
|---|---|---|
| Search time span | 3 months | how far into the past and into the future Town Square looks (2, 3 or 6 months) |

| Capability | What it allows |
|---|---|
| `block/townsquare:myaddinstance` | add Town Square to the own dashboard (all users by default) |
| `block/townsquare:addinstance` | add Town Square to the default dashboard (administrators by default) |

---

## Privacy

Town Square only stores the saved filters of a user. They are included in the data export and deleted with the data
of the user through the privacy API.
