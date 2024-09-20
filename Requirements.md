# Event Registration System

## Functional

FR1) The event registration system shall allow prospective users to create an account.
	FR1.1) The event registration system shall allow prospectie users to sign up by providing an email address, name, password, and optionally a date of birth.
	FR1.2) The event registration system shall automatically assign a unique identifier to each user upon sign up.
	FR1.3) The event registration system shall record the creation date of each account.
- The event registration system shall allow account holders to schedule new events.
- The event registration system shall allow usersnt holders to view the list of all events.
- The event registration system shall allow usersnt holders to view the details for a specific event.
- The event registration system shall allow usersnt holders to register for events.
	- If a user attempts to register for an event whose registration limit has been reached, the event registration system shall inform the user that ...
- The event registration system shall allow users to view the list of all events for which they have regstered.
- The event registration system shall allow users to unregister from an event for which they previously registered.

## System Requirement Not Derived From User Requirement

- Each Sunday, the event registration system shall delete events which occurred more than two years ago.

## Non-Functional

- ~~Run quickly~~ - not measurable!
NFR1) The event registration system shall take no more than 5 seconds to display the list of events, 95% of the time.
NFR2) The event registration system shall fail to register a user for a valid event no more than 1% of the time.
NFR3) The event registration system shall support Chrome v[...], Firefox v[], Internet Explorer v[...], both on desktop and mobile.
