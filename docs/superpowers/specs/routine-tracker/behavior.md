# Behavior

## Habit Behavior

Default habits for a new local account:

- Gym
- Study
- Reading
- Water
- Sleep

Habits can be added, edited, and deleted. Delete is a soft delete using `isActive: false`, so old history stays understandable.

Simple habits, such as Water or Sleep, are plain checkboxes. Detailed habits, such as Gym, Study, Protein, or PS5, can include optional details and notes:

```text
Gym -> Push, Cardio, Bench 60kg
Study -> DevOps, Python
Protein -> Whey, Eggs
PS5 -> selected game
```

Detailed habits support per-habit `single` or `multiple` detail selection. Multi-select should be the default because real routines often include more than one activity.

## History Behavior

History has two parts:

- Month calendar summary.
- Selected-date detail panel.

The calendar shows completion status or percentage per date. Selecting a date shows each habit's status for that day, including optional details and notes.

Past dates can be corrected from the history detail panel. The dashboard remains focused on today.

## Edge Cases

- No habits: show empty state with Add Habit action.
- All habits complete: show 100% completion state.
- Detailed habit has no options: prompt the user to add options, but still allow checkbox completion.
- User checks detailed habit but skips details: count the habit as complete and mark details as unspecified.
- Deleted detail option: keep old history readable using `labelSnapshot`; hide the option from future dropdowns.
- Renamed habit or detail: future entries use the new label; old completions preserve the label snapshot used at completion time.
- Deleted habit: hide from dashboard, preserve readable history.
- Corrupt localStorage: show a recovery/reset option.
- Cleared site storage: app starts fresh because v1 has no server-side database.
