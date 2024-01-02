<table>
  <tr>
      <td>Date</td><td>2014-01-10</td>
      <td>Contacts</td><td>François Prunayre</td>
  </tr>
  <tr>
      <td>Status</td><td>On going</td>
      <td>Release</td><td>3.0.1</td>
  </tr>
  <tr>
      <td>Resources</td><td>François, Jean Pommier, Etienne Taffoureau</td>
      <td>Ticket #</td><td></td>
  </tr>
  <tr>
      <td>Source code</td><td colspan="3"></td>
  </tr>
  <tr>
      <td>Funding</td><td colspan="3">BRGM</td>
  </tr>
</table>


# Overview

The goals of this proposal on the documentation are:
* define how to provide access to the documentation from the application
* define the documentation table of content to be updated and populated based on the GeoNetwork 3 user interface


Motivation:
* current doc contains lot of out-of-date information (text and screenshots)
* current doc does not contain doc on some features


# Proposal

* Start a new documentation from scratch (drop the old one)
* Create a dedicated repository on github with a documenter team (which will be a submodule in core-geonetwork) in order to have a simple repository to make contribution easy
* Table of content (see demo web site http://docs.titellus.net/geonetwork/en/)
* Define rules to write documentation (http://docs.titellus.net/geonetwork/en/contributing/writing-documentation.html)
* Add link in the application to the doc (to be done once the documentation is available)

![Need help links](https://drive.google.com/uc?export=download&id=0BwyvNKYgG4ZWaUlJZlVZRUdOOXc)


* All page in the documentation contains a link to the corresponding page in the github repository

![Edit on github](https://drive.google.com/uc?export=download&id=0BwyvNKYgG4ZWLTl6cFU5STE0WlE)


* Use rst format
* Use readthedoc theme for sphinx

![Them](https://drive.google.com/uc?export=download&id=0BwyvNKYgG4ZWZ050LXdQOFI4MU0)

* Build the documentation using sphinx and maven (no need for make as we do now - for easier build)
* Languages: at least in English and optionally in French
* Publication:
 * online website http://geonetwork-opensource.org/
 * with the application

Demo repository: https://github.com/geosource-catalogue/doc


# Proposal Type
* Type: Documentation
* Module: docs

# Voting History
 * Vote Proposed: 2015/05/04

# Participants
 * Etienne Taffoureau
 * Francois Prunayre