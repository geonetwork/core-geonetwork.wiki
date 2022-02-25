<table>
  <tr>
      <td>Date</td><td>2022-02-23</td>
      <td>Contacts</td><td><a href="bjoern.hoefling@camptocamp.com">Björn Höfling</a></td>
  </tr>
  <tr>
      <td>Status</td><td>Proposed</td>
      <td>Release</td><td>Independent</td>
  </tr>
  <tr>
      <td>Resources</td><td></td>
      <td>Ticket #</td><td></td>
  </tr>
  <tr>
      <td>Source code</td><td colspan="3"></td>
  </tr>
  <tr>
      <td>Funding</td><td colspan="3">Free of Costs. Work offered by Camptocamp</td>
  </tr>
</table>

# Overview

[SonarQube](https://www.sonarqube.org/) is a static code analysis tool that
inspects code for code quality and (newly) code security.

The issues raised by SonarQube range from severe security issues like
SQL injections or XSS and DOS attacks to minor code smells like writing
constants in CAPITAL_LETTERS.

Introducing a code scanning tool can find severe security issues but also help
making the code more maintainable. It can also support code reviews, as
the critique is more objective and not person2person.

## SonarCloud ##

[SonarCloud](https://sonarcloud.io/) is the cloud version of SonarQube and
is offered without costs for Open Source projects.

The setup with a GitHub organization can be done fairly easy. Activation
is via a GitHub Action script.

Camptocamp offers to set up the SonarCloud system.

# Proposal Content #

We propose to create a SonarCloud account for the geonetwork group and start analyzing at least the core-geonetwork project.

## Purpose ##

Code quality will be automatically checked and good practices can be applied to pull requests.

# Technical Details:

## RuleSet and Quality Gates ##

It is possible to set custom quality gates and rule sets, for example
when too many false-positive errors pop up.

For now, we keep the default settings. If we find out that the rules
produce too many false errors, they can be adapted,
[example is here](https://samlearnsazure.blog/2019/06/21/customizing-sonarcloud-rule-sets/).

# Proposal Type:
* Type: 
* Module:

# Voting History
 * Vote Proposed: TBA
  *
  *

# Participants
 * All
