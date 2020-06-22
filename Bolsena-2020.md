# Agenda for the Bolsena Code Sprint 2020

Link to the event: [Bolsena Code Sprint 2020](https://wiki.osgeo.org/wiki/Bolsena_Code_Sprint_2020)

* [Timezone Planner](https://www.timeanddate.com/worldclock/meetingtime.html?iso=20200629&p1=152&p2=16&p3=1091)

## Presentations & discussions

* All: Kickoff
* Jody: [14:00 UTC](https://www.timeanddate.com/worldclock/meetingdetails.html?year=2020&month=6&day=29&hour=14&min=0&sec=0&p1=152&p2=16&p3=1091) Moving to Maven artifacts

## Agenda
|Day	|Time	|Topic	|Chair	|Participants	|
|---	|---	|---	|---	|---	|
|Monday	|[9:30 CEST](https://www.timeanddate.com/worldclock/meetingdetails.html?year=2020&month=6&day=29&hour=7&min=30&sec=0&p1=152&p2=16&p3=1091&iv=1800) - 10:00	|Kick off   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|[16:00 CEST](https://www.timeanddate.com/worldclock/meetingdetails.html?year=2020&month=6&day=29&hour=14&min=0&sec=0&p1=152&p2=16&p3=1091) - 17:00 | Maven Build |   	|   	|
|Tuesday	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|[16:00 CEST](https://www.timeanddate.com/worldclock/meetingdetails.html?year=2020&month=6&day=29&hour=14&min=0&sec=0&p1=152&p2=16&p3=1091) - 17:00 | Java 11 Compatibility |   	|   	|
|Wednesday   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|Thursday   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|Friday   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|


## Work items

* Switch build over to use of maven artifacts
* Evaluate Java 11 compatibility
* Date handling Improvement https://github.com/geonetwork/core-geonetwork/issues/1970

### OSGeoLive 14.0 update?

Anyone available to update the current version 3.2.1 before 2 July.
See
* https://docs.google.com/spreadsheets/d/1Q5BaEgQtgw4O1bXyeWMlM8XtAOhUgcjZ7Y2O0FZc2H0/edit#gid=430477653
* https://git.osgeo.org/gitea/osgeolive/OSGeoLive/src/branch/master/app-conf/geonetwork


### Version 4

* https://github.com/geonetwork/core-geonetwork/issues/4727
* Upgrade javascript platform / Generate typescript client / Use landing-page URL inside SPA
* OGC API Records / Serving and Querying records as HTML, JSON and XML 
* Search / Boost series over member of a series / Boost matches on keyword/title
* Home / Custom facet on home page (https://taskman.eionet.europa.eu/issues/118112). Requires custom translations loaded from db (https://github.com/geonetwork/core-geonetwork/pull/4756)
* Finalize Spring5/JPA2 migration

