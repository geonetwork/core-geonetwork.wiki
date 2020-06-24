# Landingpages and Angular

In the previous version 3.x we unfortunately didn't integrate the search engine optimisation strategy into the application design. For that reason we had to set up a separate interface for users arriving from search engines. This was not optimal for various reasons:
- We have to maintain and align 2 UI's
- Users don't have a good experience when arriving from search engine 
- multiple url's for a single record are used, impacting the ranking of that record

# Design principles
- The url for a view on a metadata record should be the same while directly accessing it as a search engine and via the angular search interface. Within the Angular 'single page application' setting the relevant url can be managed using history.pushState().
- Every record url should be unique prior to the '#' character, preferably prior to '?' character.
- Along with the url, also the page title, keywords, thumbnail, json-ld-snippet should be set unique to the record.
- Metadata url supports content negotiation (HTML, XML, JSON, ...).

# Integration with OGC-API-Records
OARec is the upcoming OGC standard for catalogue records (now in draft). It makes sense to integrate OARec as part of the above effort, at minimum use the same landingpage url for individual records display. This url is defined as

```
/collections/{portal}/items/{record}
```

Using that pattern, other endpoints become obvious:
- /collections displays a list of portals
- /collections/{portal} shows portal details + a search interface to query the portal
- /collections/{portal}/items?q=test&orderBy=title&max=20 search result

OGC API Common also defined some other endpoints such as: 
- /conformance listing the conformance classes the server supports.

An example implementation based on pygeoapi is here
- https://dev.api.weather.gc.ca/msc-wis-dcpc
