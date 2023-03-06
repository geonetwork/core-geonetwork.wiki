# Date: 23-02-2023
## Attending
- Jeroen Ticheler
- François Prunayre
- Florent Gravin (takes notes)
- Jo Cook
- Jose Garcia
- Paul Genuchten

## Agenda
- Decide on note taker for this meeting
- [Review PSC membership](https://geonetwork-opensource.org/manuals/4.0.x/en/overview/authors.html#members-of-the-project-steering-committee)
- [Workshop(s) and Presentations FOSS4G](https://2023.foss4g.org/)
- [Code Sprint Lausanne](https://github.com/opengeospatial/developer-events/wiki/Open-Standards-and-Open-Source-Software-Code-Sprint)
- GeoNetwork developments
  - How to maintain a stable release and where to do developments?
- Release Planning / https://github.com/geonetwork/core-geonetwork/milestones 
- OSGeo Budget 2023

## Notes
### FOSS4G
Who is going ?
- Paul
- Florent
- Jeroen
- Francois ?
What presentation ?
- Alternative editor proposal (Florent)
- State of GeoNetwork (Florent, Jeroen)
- Keep the tradition of leading a workshop (Paul, Jeroen)

### OGC OSGEO AFS Codesprint 25-27 april
Could be a intermediate code sprint
Who is going ?
- Florent, Olivia, Christophe, Sebastien
- GeoCat BV ?
- Francois ?
- Jo 2 days remote ?
- Paul/Luis remote
Topic
- Florent OGC API Record: 
  - plug geonetwork-ui to an OGC API records backend and have abstraction on the backend. 
  - OGC API record browser
  - MeDAL (Metadata Abstraction Library)
- Francois: testing ongoing already
- Jo: low entry level documentation (geonetwork-ui or other things)
- Setup MkDocs
- Open data
### GeoNetwork development
#### GeoCat BV
- Migrating Enterprise version to version 4.2 and which to have a very stable version.
- Want to create a 4.2.x branch to be stable and have a main branch for devs.
- Freeze 4.2.x to security fixes and small devs.
- Release GN 4.2.3 in a couple of weeks
- Make a tag of OGC API Records 4.2.3 too
- New feature: filter out some fields depending on the user privileges
#### Titellus
- Minor changes, some issues
#### Camptocamp
- Stabilizing geocat.ch on 4.2
- Trying to port back some code about the shared object.
- Data API (for dataviz purpose in the record view)
- Trying to improve open data interoperability (simple harvester and XSL)
- Lot’s of stuff in geonetwork-ui (editor, backoffice, dataviz)
- New GeoNetwork dev Sebastien Riollet
#### Jo/Astun
- Moving to GN 4.2 and learning how to apply old customisation.
- New colleague working with GeoNetwork (low level documentation).
### Question/vision
- Make GeoNetwork not only geo ?
- Embrace the open data world ?
### GeoNetwork-ui
- AngularJS not supported, an issue ?
- GeoCat has several ideas (UI for the European project).
- Tries to find funding at the EU level
- Jo/Astun gives very good feedback on the datahub and start deploying it
### Documentation
- Michel has done a POC with Mkdocs
### OSGEO 2023 Budget
- Jeroen requested 1K
- Will ask more for Bolsena 20th August (for 2 weeks)
