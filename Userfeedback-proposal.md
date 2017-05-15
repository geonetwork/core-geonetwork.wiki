<table>
  <tr>
      <td>Date</td><td>2017-05-15</td>
      <td>Contacts</td><td>Jose García, Paul van Genuchten</td>
  </tr>
  <tr>
      <td>Status</td><td>To do</td>
      <td>Release</td><td>3.4.0</td>
  </tr>
  <tr>
      <td>Resources</td><td></td>
      <td>Ticket #</td><td></td>
  </tr>
  <tr>
      <td>Source code</td><td colspan="3"></td>
  </tr>
  <tr>
      <td>Funding</td><td colspan="3">Elise tools (ISA2/JRC)</td>
  </tr>
</table>

# Overview

The W3C working group [Data on the Web Best Practices](https://www.w3.org/TR/dwbp/) recently included 2 best practices related to gathering and publishing of user feedback when publishing data on the web. In the spatial domain the [FP7 GeoViqua project](https://github.com/GeoViQua) has raised this topic before, the latter work is now adopted by OGC in the [Geospatial User Feedback working group](http://www.opengeospatial.org/standards/guf).

User feedback provides ways to improve metadata and data quality.  Publishing the collected user feedback in the context (metadata) of the dataset provides value to potential users. User feedback can contain hints how to best use the data and gives an indication of the relevance of a dataset.  

We're proposing to implement a user feedback system inside the Geonetwork opensource project (or actually improve the exisisting system). 

This work is executed in the scope of the EU’s ISA2 Programme, The EC Joint Research Centre is leading the new ELISE Action, addressing several interoperability issues related to geospatial data and services. Building on Geonovum’s Geo4Web testbed in 2016, ELISE has launched new activities to improve the discoverability, accessibility and usability of INSPIRE services.

# Technical Details:
3 parts of GeoNetwork will be updated

The UI will be updated to show for every metadata recent user feedback and the option to add new user feedback

![detail page](http://pvgenuchten.github.io/images/guf/elise_detailpage.png)
![add comment](http://pvgenuchten.github.io/images/guf/elise_addcomment.png)

We suggest to create new api-methods to retrieve and create user feedback. The api will be designed in such a way that it will be quite easy to override the storage mechanism to a custom storage backend. Foreseen storage backends are:
* The catalog itself (using the GUF schema, see below)
* A database table
* An external forum/issue system (new issues will be created in the external system, tagged with the metadata-uri)
The api will also manage to send email to the metadata owner in case new feedback is created.

For storage a schema-profile using the GUF schema will be introduced. The GUF schema is advertised here http://schemas.opengis.net/guf/1.0/. We will focus on idexing and linking to metadata, since visualisation and edits using the gn-editor are not in the scope of this proposal. Would be interesting to provide mappings to https://schema.org/Rating and [duv](https://www.w3.org/TR/vocab-duv/) as part of the html and rdf output formats.

The admin > settings page will have a setting which facilitates to replace the current "rating stars" with this user feedback mechanism. 

The amount of (positive) user-feedback provided for a metadata should increase its relevance in the search index 

# Proposal Type:

* Type: feature
* Module: UI, schema-plugins, api

# Voting History


# Participants

 * Jose García
 * Paul	van Genuchten
 * Michel Gabriel
 * Antonio Cerciello