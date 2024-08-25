# Use case

Pre-scouting is useful to gain a better idea of what to expect before an event. The data from pre-scouting can be
helpful for making decisions on what to prioritize on in the weeks preceding an event.

This app is designed for a use case where you and your team may:

* Want to add your own, team-specific, personalization.
* Has flexible time constraint.
* Want to have a better understanding of the season or team's situation that you could not have from just skimming
  through pages on TBA or Statbotics.
* Prefers a one-app solution.

It is important to note that Pre-scouting app uses data from The Blue Alliance and Statbotics, and in some cases
it may be easier and better to use those websites instead.

# Workflow

A standard workflow for using this app will depend on your time constraints; this is why you are able to view the event
and team overviews at any time during your pre-scouting.

## Threat Grade

By default, the threat grade for a team is based on its total EPA, but this is supposed to be a starting point. You and
your team should define what a threat to your team is and reflect that in each team's grading.

## Standard Workflow

1. Start pre-scouting for a new event.
2. Review each team's data, then update the threat grade and add a note if necessary.
   1. Review the team's statistics.
   2. Review the events the team attended this season.
   3. Review the matches the team played this season.
      1. Review the highest and lowest scouring matches.
      2. Skim through the matches for anything interesting.
   4. Review the team's previous seasons.
   5. Update the threat grade and add a note if needed.
   6. Mark the team as completed.
3. Review the overview.

## Extended Workflow

This workflow is recommended for a team of people pre-scouting (unless you are insane).

1. Start pre-scouting for a new event.
2. Review each team's data, then update the threat grade and add a note if necessary.
   1. Review the team's statistics.
   2. Review the events the team attended this season.
   3. Review the matches the team played this season.
      1. Review the highest and lowest scouring matches.
      2. Scout for each match the team attended. Write a note for the match if necessary. Then mark the match as
         completed.
   4. Review the team's previous seasons.
   5. Update the threat grade and add a note if needed.
   6. Mark the team as completed.
3. Review the overview.

# Scouting for a New Event

You can find this on the events page.

Enter the name and search for the event you want to scout. Expect to wait a bit.

# Updating Event Data

You can find this on the event page.

Updating the event data should take around the same amount of time as scouting for a new event.

Updating event data will update:

* Teams attending the event.
* Matches each team has participated in.
* Statistics on each team and match.
* Video linked to each match.

Updating event data will not overwrite:

* Notes or threat grades on teams or matches.
* Scouting data on matches.

You should only have to update after the events for the week are over. You should not have to update an event more than
three times per day. Updating too much will add an unnecessary load to TBA and Statbotics APIs.

# Event Overview

Each chart contains every team attending the event along with a metric. By default, the sorting is sorted by the table's
default soring. This is useful for finding trends such as disparities in EPAs, winrate, and world rank.

The threat grades chart helps to see how each threat grade is distributed between the teams. The goal is to have each
grade have somewhat the same number of teams.

The `Sort by` option is helpful for finding correlation between two metrics. For example, if you sort by `Winrate` and
the `Total EPA` is more or less rising, that tells you that a higher total EPA correlates with winrate. Another
example, if you sort by `Total EPA` and the `Endgame EPA` is more or less not increasing or deceasing, that tells you
that a higher endgame EPA
does not correlate much with Total EPA. In the latter example, this means that other teams have had not much success in
achieving a higher total EPA by increasing their endgame EPA. This can be helpful for prioritization, because if your
team has higher total EPA as a goal, adding a climbing mechanism may not need to be a high priority.

## Scouting Overview

These charts only show up once you scout for at least five matches.

There is a chart for each field in the match scouting menu.

Make sure to consider what teams you did and did not match scouting for before you use the data in this section.

## Team Overviews

**!!! Some columns will not be visitable by default for both the team and match tables. !!!**

# Exporting

Currently exporting to CSV is only supported. Support for exporting to PDF will be available soon.

## Exporting to CSV

CSV is a format for storing data on a spreadsheet. Every spreadsheet software supports it.

Exporting as a CSV will download a zip folder with these files:

* `team-scouting.csv` - Scouting data for the teams in the event.
* `match-scouting.csv` - Scouting data for all the matches each team in the event has attended this season.
* `team-events.csv` - Event data for all the events each team in the event has attended this season.
* `team-previous-seasons.csv` - Season data for all the previous seasons each team in the event has attended.