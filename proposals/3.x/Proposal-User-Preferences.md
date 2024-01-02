<table>
  <tr>
      <td>Date</td><td>2015-08-27</td>
      <td>Contacts</td><td>Arnaud De Groof, François Prunayre</td>
  </tr>
  <tr>
      <td>Status</td><td>On going</td>
      <td>Release</td><td>3.0.3</td>
  </tr>
  <tr>
      <td>Resources</td><td>Available</td>
      <td>Ticket #</td><td></td>
  </tr>
  <tr>
      <td>Source code</td><td colspan="3"></td>
  </tr>
  <tr>
      <td>Funding</td><td colspan="3">Metawal</td>
  </tr>
</table>


# Overview

To improve user experience, store some user specific preferences to customize the application.

# Proposal

Preferences that user can customise:
* Search app
 * Default tab (home/search/map)
 * Search
  * Sort order
  * Number of results per pages
  * Facet states (list of opened/collapsed facets)
  * Default language
* Editor app
 * Default tab per schema
 * Tooltip state

Preferences are stored as JSON in the User table and will be applied once user is identified.

In the search app, a panel allows identified users to configure their owns preferences.
The panel provides:
* restore defaults
* list of preferences with options


# Proposal Type
* Type: UX
* Module: Angular app

# Voting History
 * Vote Proposed: ...

# Participants
 * Vincent Bombaerts
 * Arnaud De Groof
 * Francois Prunayre