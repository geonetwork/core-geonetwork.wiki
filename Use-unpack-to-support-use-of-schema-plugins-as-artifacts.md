<table>
  <tr>
      <td>Date</td><td>May 20 2020</td>
      <td>Contacts</td><td>Jody Garnett</td>
  </tr>
  <tr>
      <td>Status</td><td>In progress</td>
      <td>Release</td><td>3.12</td>
  </tr>
  <tr>
      <td>Resources</td><td></td>
      <td>Ticket #</td><td>https://github.com/geonetwork/core-geonetwork/issues/4724</td>
  </tr>
  <tr>
      <td>Source code</td><td colspan="3">https://github.com/jodygarnett/core-geonetwork/tree/artifact_unpack</td>
  </tr>
  <tr>
      <td>Funding</td><td colspan="3">GeoCat, GeoNetwork Enterprise and professional services</td>
  </tr>
</table>

# Overview

Build change to package up both the plugin classes (as a `jar`) and resources (as a `zip`).

Initially proposed as a simple change to take advantage public OSGeo repository; this change has shown several limitations of the core-geonetwork build system for schema-plugins:

* Use of schema-plugin version `3.7` across different branches of `core-geonetwork`, combined with transitive dependencies, ensure conflicts across active branches of `core-geonetwork`.

* web app build copies contents folder to folder, rather than make use of schema plugin artifact `zip` and `jar`.

* web app contains competing build configurations (for both `war:war` and `jetty:run`) on the management of schema-plugins leading to build instability

* `add-schema.sh` 


# Technical Details:

# Proposal Type:
* Type: 
* Module:

# Voting History
 * Vote Proposed: TBA
  *
  *

# Participants
 * All