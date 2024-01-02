<table>
  <tr>
      <td>Date</td><td>2/12/2015</td>
      <td>Contacts</td><td>María Arias de Reyna (GeoCat) and Jose García (GeoCat) </td>
  </tr>
  <tr>
      <td>Status</td><td>Design architecture</td>
      <td>Release</td><td>First half of 2015</td>
  </tr>
  <tr>
      <td>Resources</td><td>Available</td>
      <td>Ticket #</td><td>Not appliable</td>
  </tr>
  <tr>
      <td>Source code</td><td colspan="3">Not yet</td>
  </tr>
  <tr>
      <td>Funding</td><td colspan="3">Environment Canada</td>
  </tr>
</table>

# Overview

When a published metadata is edited, a new copy is saved on both the
database and the index marked with the draft flag. This way a user
with enough privileges can view, search and edit published metadata
without modifying what the rest of the users see about this metadata.
This is specially useful for long editings (that last more than one
session) or edits that need some kind of review from several users
before getting published.

This draft is blocked while a user is editing it to prevent other
concurrent editing with other users. This block is released either
when the editor is closed or after a timeout of inactivity.

# Technical Details:

https://docs.google.com/document/d/1fp1qnwlNOadOynonb3Y6BsMUb-jsYoPzfpLYKHaEzjg/edit#

# Proposal Type:
* Type: Enhancement
* Module: edit, index, search, view, ui

# Voting History
 * Vote Proposed: TBA
  * Jose García

# Participants
 * María Arias de Reyna
 * Jose García
 * Environment Canada