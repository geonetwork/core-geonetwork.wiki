<table>
  <tr>
      <td>Date</td><td>2018 09 11</td>
      <td>Contacts</td><td>María Arias de Reyna</td>
  </tr>
  <tr>
      <td>Status</td><td>Research</td>
      <td>Release</td><td>GeoNetwork 4.0</td>
  </tr>
  <tr>
      <td>Resources</td><td>Initial research undertaken by GeoCat, expect additional activities to be required across the GeoNetwork community</td>
      <td>Ticket #</td><td><a href="https://github.com/geonetwork/core-geonetwork/wiki/OSGeo-Java-codesprint-2018">OSGeo Java codesprint 2018</a></td>
  </tr>
  <tr>
      <td>Source code</td><td colspan="3">n/a</td>
  </tr>
  <tr>
      <td>Funding</td><td colspan="3">GeoCat providing initial assessment on behalf of <a=href="https://www.geocat.net/geonetwork/">GeoNetwork Enterprise product</a></td>
  </tr>
</table>

# Overview

The Java ecosystem is now lead by OpenJDK and has changed release cadence (two numbered release each year, with long-term-support releases every three years).

With this in mind there are two long-term-support releases:

* Java 8 (LTS): 2014-2026 AdoptOpenJDK
* Java 11 (LTS): 2018-2024 AdoptOpenJDK
* Java 18 (LTS): 2021-TBA

Aside: We were initially concerned that Java 8 would no longer be supported, but an industry response lead by Red Hat, Eclipse Foundation and others is continuing to make OpenJDK 8 available to their customers and for Windows and macOS at http://adoptopenjdk.net.  

# Technical Details

## 2018 Initial Research

María Arias de Reyna participated in OSGeo [Java 2018 Code Sprint](https://wiki.osgeo.org/wiki/Java_2018_Code_Sprint):

* [[OSGeo-Java-codesprint-2018]]

Results:

#. Naive Attempt: Run with maven/jetty
   
   * As expected Spring fails to load   
   * Warnings on use of reflection "All illegal access operations will be denied in a future release"

#. Build with maven
   
   * Missing javax classes (and probably even more missing/moved core JDK classes
   * Warnings on use of reflection "All illegal access operations will be denied in a future release"


GeoNetwork cannot smoothly run on Java 11 


Blocker:

* A new release of GeoTools is needed: Java 9 introduced a restriction on Service Registry (used by the GeoTools library to coordinate plugins) a new release of GeoTools will be required before GeoNetwork can run on Java 11


## 2020 Follow-up Research



# Proposal Type: 

* Type: Technical Debt
* Module: core-geonetwork

# Voting History

[Project Steering Committee](https://geonetwork-opensource.org/manuals/trunk/en/overview/authors.html) (voting):

* Vote Proposed: TBA
* Emanuele Tajariol
* Florent Gravin
* Francois Prunayre
* Jeroen Ticheler - Chair
* Jesse Eichar
* Jose Garcia
* Paul van Genuchten
* Simon Pigot
* Jo Cook

Community support (non-voting):

* Jody Garnett

# Participants

* María Arias de Reyna (initial), Jose Garcia, Jody Garnett, David Blasby