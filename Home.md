# Development Roadmap

## Events
We need a way for churches to manage events and provide multiple event calendars.
* Events will be tied to a group.  Group leaders have access to manage all events for that group.
* We will have single events, recurring events and exceptions to those recurring events.
* Events can have visibility settings of public of members only.

### Calendars
* We need to create a calendar component for displaying events (react-big-calendar)
* This calendar will be shown on the group details page on B1
* We also need a version for the page admin that can be dropped on any page and configured for any group.
* Clicking an event will provide a details popup.  This should include:
  * A photo (either from the event itself or the group photo if the event doesn't have one.)
  * A description with markdown.
  * A comments section.

### Curated Calendars
* Admins should be able to create CuratedCalendars that combine events from multiple groups.
* Some examples would be a whole church calendar, a youth group calendar, or a small group calendar.
* It works like a playlist.  The events are still "owned" by the groups, but can be added to this curated list.
* A church admin should be able to add a whole group to this curate list (all their events show up automatically), a recurring series or a single event.
* Recurring exceptions do not need to be managed by the curated calendar.

* For now, people will not mark themselves in attendance.
