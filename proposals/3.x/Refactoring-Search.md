
<table>
  <tr>
      <td>Date</td><td>2015-01-20</td>
      <td>Contacts</td><td>Florent Gravin</td>
  </tr>
  <tr>
      <td>Status</td><td>CFV</td>
      <td>Release</td><td>3.0</td>
  </tr>
  <tr>
      <td>Resources</td><td>Available</td>
      <td></td><td></td>
  </tr>
  <tr>
      <td>Source code</td><td colspan="3"><a href="https://github.com/geonetwork/core-geonetwork/tree/refactor_search">https://github.com/geonetwork/core-geonetwork/tree/refactor_search</a></td>
  </tr>
  <tr>
      <td>Funding</td><td colspan="3">Mainly supported by Ifremer, Swisstopo, GrandLyon</td>
  </tr>
</table>


# Overview

This proposal focus on a complete review of the search interface using the AngularJS and Boostrap.

The home page provides main information about the catalog

![Home](https://drive.google.com/uc?export=download&id=0BwyvNKYgG4ZWYi1HSlhDRjNGZ1k)

The search provides similar features as the ExtJS interface:
* facets
* templates for rendering results
* selection
* sorting, paging


![Search](https://drive.google.com/uc?export=download&id=0BwyvNKYgG4ZWUThBM0pLZnlmRFk)

The map viewer is using OpenLayers 3 and provides similar features as the actual viewer.


![Map](https://drive.google.com/uc?export=download&id=0BwyvNKYgG4ZWZGt6QXBrczdGOEE)

The metadata view could be created using different rendering engine:
* Angular template
* XSLT formatter
* Groovy formatter see https://github.com/geonetwork/core-geonetwork/wiki/Schema-Formatters-and-Metadata-Views


![Metadata view](https://drive.google.com/uc?export=download&id=0BwyvNKYgG4ZWVGUzQVVOWXlQRDg)



# Proposal Type

* Type: User interface
* App: GeoNetwork client / Search interface

# Voting History
* CFV 2015-01-20 : results are 
 * ...

# Proposal

The search interface is using Bootstrap, AngularJS and OL3.



# Participants

* Florent Gravin
* Antoine Abt
* François Prunayre
* Jesse Eichar
* Max Martínez Rivera
* Maria Arias de Reyna

This work was mainly supported by geocat.ch, ifremer, GrandLyon, Cobweb