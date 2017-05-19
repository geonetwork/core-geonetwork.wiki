<table>
  <tr>
      <td>Date</td><td>2017-05-19</td>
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
      <td>Funding</td><td colspan="3">Waterboard Hunze en Aa's</td>
  </tr>
</table>

# Overview

The idea is to improve the featureinfo visualisation, if available use the iso19110 feature catalog information to display the (localised) attribute label in stead of the fieldname as available in the featureinfo response as label next to the attribute value.

# Technical Details:

When a featureinfo is performed, first retrieve the relevant dataset metadata and attached feature catalog metadata for the relevant layers (see if can be cached clientside to improve performance), then use that information in the display of the featureinfo result.

To retrieve the metadata relevant to a layer:
- check the metadataurl in capabilities, extract uuid, find metadata by uuid in catalog.
- alternatively when adding to the map, store the metadata uuid as part of the layer configuration

Additionally a link to supplemental information should be displayed for each attribute. We suggest to introduce the gfc:code property in the feature catalog editor and facilitate to fill it with a url (either or not using gmx:anchor?). If this property is available it will be displayed as a link on the attribute.

# Proposal Type:

* Type: feature
* Module: UI, iso19110 schema-plugin

# Voting History


# Participants

 * Jose García
 * Paul	van Genuchten
