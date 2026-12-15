![Volunteer Signup: The coordinator's schedule of upcoming shifts, with a count of short-staffed shifts, open spots and volunteers.](.github/volunteer-signup.png)

# Volunteer Signup

An open source volunteer signup app for a food bank or other nonprofit, with weekly shifts, waitlists, day-before reminders and an hours export. Use the volunteer signup app as it is, or ask an AI agent such as Claude Code for each change your organization needs.

**[Run the volunteer signup app on your machine](https://elements.dev/apps/volunteer-signup)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Shift signup.** A volunteer sees the upcoming shifts grouped by day, filters them by type and joins one with a click.
- **Waitlists.** A volunteer who joins a full shift goes on its waitlist. When a confirmed volunteer leaves, the first person waiting takes the spot.
- **Day-before reminders.** An hourly job emails each confirmed volunteer the day before the shift, once per signup.
- **Coordinator schedule.** The coordinator sees the next two weeks of shifts with how full each one is, and can show only the shifts that need more volunteers.
- **Weekly shifts.** The coordinator creates a shift, or repeats it every week for up to 26 weeks, and can cancel a shift.
- **Check-in and hours.** On the day of a shift the coordinator checks in each volunteer who arrives. The coordinator exports the checked-in hours per volunteer as a CSV file.

## Elements

You continue building the volunteer signup app with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This volunteer signup app is built with these parts of Elements:

- **Live tables.** Shifts, signups and rosters update on the coordinator's schedule and the volunteers' pages when anyone joins or leaves a shift.
- **Sign-in and sessions.** Volunteer and coordinator accounts, with volunteers able to sign themselves up and coordinator pages closed to everyone else.
- **Jobs and cron.** A cron schedule runs the reminder job every hour.
- **Email.** The shift reminder email sent the day before a shift.
- **RPC functions.** The browser calls server functions to join and leave a shift, check in a volunteer, create shifts and cancel a shift.
- **Migrations.** SQL files define the tables and the sample data, and the build applies each file.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
