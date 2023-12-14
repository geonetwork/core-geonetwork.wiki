# Administrator user profiles change proposal

<table>
  <tr>
      <td>Date</td><td>2023-09-23</td>
      <td>Contacts</td><td><a href="https://github.com/josegar74">Jose García </a></td>
  </tr>
  <tr>
      <td>Status</td><td>Open for discussion</td>
      <td>Release</td><td>GeoNetwork 4.4</td>
  </tr>
  <tr>
      <td>Resources</td><td></td>
      <td>Ticket #</td><td></td>
  </tr>
  <tr>
      <td>Source code</td><td colspan="3"></td>
  </tr>
  <tr>
      <td>Discussion</td><td colspan="3"></td>
  </tr>
  <tr>
      <td>Funding</td><td colspan="3">GeoCat providing initial assessment on behalf of <a=href="https://www.geocat.net/geonetwork/">GeoNetwork Enterprise product</a></td>
  </tr>
</table>

# Overview

Currently GeoNetwork has the following administrator profiles:

- `Administrator`: users with this profile can access to all the functionalities of the application.
- `UserAdmin`: users with this profile can administer the group(s) / users and harvesters in the group(s) where they are assigned with this profile.

When deploying GeoNetwork in a SaaS solution, customers have users with the `Administrator` profile, but some configuration options should not be changed, for example the server name. Similar applies for some application features.

In this proposal, it is described the addition of a new administrator profile `Manager`, that has restricted access to application functionalities and system settings, to be assigned to this type of users instead of the `Administrator` profile. 

It can be useful also in non SaaS solutions, to keep the number of users that have the `Administrator` profile, at the minimum, to prevent changes on sensitive configuration.

## Application functionalities access for the Manager profile

This section describes the functionalities related to the editor board and admin console, indicating if `Manager` profile uses have access or not.

Some items are unclear yet, marked with `??`.

### Contribute

| Functionality | Access |
| ------ | ----- |
| Editor board | Yes|
| Add new record | Yes|
| Import new records | Yes|
| Manage directory | Yes|
| Batch editing | Yes?? (Maybe don't allow to access to DB mode?)|
| Access rights | Yes|

### Administration

| Functionality | Access |
| ------ | ----- |
| Metadata and templates > Metadata and templates | Yes | 
| Metadata and templates > Standards | Yes | 
| Metadata and templates > Formatters (This option requires to develop a new formatter and it's unclear if it works without restarting the application)| No | 
| Metadata and templates > Validation | Yes| 
| Metadata and templates > Metadata identifier templates | Yes | 
| User and groups > Users | Yes | 
| User and groups > Groups | Yes | 
| Harvesting > Catalog harvesters | Yes | 
| Harvesting > Catalog harvester report | Yes | 
| Harvesting > Feature harvesters (WFS service harvesters)| Yes | 
|  Statistics and status > Status | Yes | 
| Statistics and status > Record link analysisThis feature requires documentation. | Yes| 
| Statistics and status > Information | Yes| 
| Statistics and status > Versioning | Yes| 
| Statistics and status > Last user feedbacks | Yes| 
| Statistics and status > Content statistics | Yes| 
| Reports (User access report, to check if requires to filter out users with Administrator profile) | Yes | 
| Classification systems > Thesaurus | Yes | 
| Classification systems > Category | Yes| 
| Settings > Settings (See System settings section) | Yes | 
| Settings > User interface (See User interface section) | Yes?? | 
| Settings > CSS & Style (This option allows to customise the colours of the different sections of the application, like header, footer.) | Yes?? | 
| Settings > Logo | Yes| 
| Settings > Sources | Yes| 
| Settings > Languages and translations | **No**| 
| Settings > CSW | Yes| 
| Settings > CSW test | Yes| 
| Settings > Map servers | Yes| 
| Settings > Static pages | Yes| 
| Tools > Catalog admin tools | **No** | 
| Tools > Transfer ownership | Yes| 

### System settings

This section describes the settings that users with the profile manage can edit, the options that can't be edited should be displayed as read-only fields or even hidden.

| Section | Option | Access |
| ------ | ----- | ----- |
| Catalog description | Catalog name | Yes |
|  | Catalog identifier (This is an internal identifier for the Catalog, used mainly AFAIK for harvesting.I'm not sure the reason to be editable even for Administrator users) | **No**|
|  | Organisation | Yes|
|  | SVN UUID (It's already a read-only field) | Yes|
| Catalog | Version information (It's already a read-only field) | Yes |
| Catalog server | Host | **No**|
|  | Preferred protocol | **No**|
|  | Port | **No**|
|  | Log level | Yes |
|  | Time-zone | **No** |
| Intranet | All fields | **No** |
| Proxy server | All fields | **No** |
| CORS configuration | All fields | **No??** |
| Feedback | All fields (Mail server) | **No??** |
| Metadata Search Results | Maximum selected records | Yes|
| Catalog Service for the Web (CSW) | This is the same as the form Settings > CSW, maybe to remove from this section | Yes |
| User self-registration | Enable feedback | Yes|
| User feedback | All fields | Yes|
| Link in metadata records | Clickable hyperlinks | Yes|
| Metadata rating | All fields | Yes|
| Metadata XLink | All fields | Yes|
| Metadata / ISO19139 / Nil reason attribute withheld | Enable logging | Yes|
| Metadata update | Automatic Fixes (Not sure even why this is configurable, as when disabled update-fixed-info process will not be executed.This was added long time ago for a very specific use case. Probably can be removed) | **No**|
| Search statistics | Enable (AFAIK this is not working in GN 4, we should remove the setting) | **No** |
| Open Archive Initiative (OAI-PMH) Provider | All fields (AFAIK this is not working in GN 4, we should remove the settings) | **No** |
| INSPIRE Directive configuration | All fields | Yes|
|  Harvesters | Allow editing on harvested records | Yes?? |
|  | Only allow privileges management on harvested records | Yes?? |
|  | Disabled harvester protocols | Yes?? |
| Harvester | Options for mail notifications | Yes |
| Metadata create | All fields | Yes |
| Groups & users | User ident icon | Yes |
| Metadata configuration | Prefer Group Logo | Yes |
|  | Virtual 'All' Thesaurus | Yes?? |
|  | Local thesaurus namespace pattern | Yes?? |
|  | Remove schema location for validation | Yes??
|  | Enable record history recording | Yes |
| Metadata privileges | All fields | Yes |
| Index options | Index record links at indexing time | **No** |
| Indexing | Number of indexing threads | **No** |
| User interface configuration |   | **No** |
| Security | Password min. length / Password max. length / Password restrictions | Yes |
| Publication | DOI publication fields | Yes |
| Region API | Fields to configure the background map used to display the metadata extents | **No** |
| Metadata | Version Control System (VCS) | **No** |
| Link to metadata | Options for sitemap | Yes |
| Resource identifier prefix |   | Yes |
| Metadata import | Restrict import to schemas / Minimum user profile allowed to import metadata | Yes |
| Backup archive |  | Yes |
| Link analysis | Exclude URL from link analysis | Yes |
| Metadata delete | Minimum user profile allowed to delete published metadata | Yes|
| Metadata Batch Editing | Select the minimum user profile allowed to access batch editing | Yes |
| Metadata publication | Minimum user profile allowed to publish metadataMinimum user profile allowed to un-publish metadata | Yes |
| Metadata selection - pdf report | All fields | Yes |
| Metadata selection - csv export | CSV export file name | Yes |
| Metadata workflow | All fields | Yes |


Not related, but a change that can be relevant to organise the settings form to make it easier to manage:

- https://github.com/geonetwork/core-geonetwork/issues/6616
- https://github.com/geonetwork/core-geonetwork/pull/6981


### User interface settings

This option allows to customise the default portal (`srv`) and create user interfaces that can be assigned to custom portals (`Settings` > `Sources`).

At least the default portal (`srv`) should not be editable by this user profile.


## Technical Details:

A high level analysis of the changes required to implement this feature.

### Back-end

- Add a new profile `Manager`, being the `Administrator` profil the parent.
- Update the API end points to update the proper user profile to update the application for the changes described in the previous section.
  - Similar updates can be required in `config-security-mapping.xml`.
- Update the settings table to add a new field to indicate the user profile allowed to edit the field.
  - Update creation SQL script.
  - Create migration SQL script to update existing databases.
- Update the code to save the settings to take in account the user profile updating the settings.
- Update the code to retrieve the settings to add the user profile information allowed to edit each setting.

### User interface

- Update the code that checks the user profile to access the different options to handle the Manager profile.
- Update the references to the previous code to use the Manager profile for the for the changes described in the previous section.
- Update the settings page to use the user profile to disable or hide the options not allowed to be edited by the `Manager` profile users.
- Update the User interface form to don't allow to edit the default UI (`srv`) to Manager profile users.
- Update the users form when accessing with a `Manager` profile user.
  - Don't list Administrator users.
  - Don't allow to create users with Administrator profile.

# Proposal Type:

* Type: extend functionality

* Module: core-geonetwork

* Vote Proposed: 

# Participants

 * All
