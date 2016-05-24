Idea is to add better SOS support in geonetwork

the following use case is the most important:
 * if a metadata record has a link to an sos service, add a button “add-service-to-map”, the main (or last) location of the sensors are then added to the map as dots, 
 * when a user clicks on a dot, a dialog opens on which a user can select a measured variable
 * after selection a graph is displayed with latest measurements

- in Openlayers 2 a lot of the parsers for wfs/sos were part of openlayers, in openlayers 3 a choice has been made to delegate the parsing to other components. 
- In GeoNetwork we’ve chosen to use jsonix as parser for wfs. Should we also use this parser for sos?
- an alternative approach would be to look at for example ows.js, although this project seems quite inactive (https://github.com/OSGeo/ows.js) or else https://github.com/52North/sos-js
- Another approach would be to look at the gs-sos project, which is more recent and arises from 52north https://github.com/GeoSmartCity-CIP/gsc-sos.js
