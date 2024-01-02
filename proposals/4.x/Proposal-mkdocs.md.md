# User Manual refresh using Markdown and MkDocs 

<table>
  <tr>
      <td>Date</td><td>2023-09-23</td>
      <td>Contacts</td><td>Jody, Michel</td>
  </tr>
  <tr>
      <td>Status</td><td>In progress</td>
      <td>Release</td><td>GeoNetwork 4.4</td>
  </tr>
  <tr>
      <td>Resources</td><td>Initial research completed by GeoCat, initial work completed by GeoCat and French speaking customers. GeoNetwork community process change on PR review to include docs. Ongoing translation required across GeoNetwork community</td>
      <td>Ticket #</td><td><a href="https://github.com/geonetwork/core-geonetwork/issues/7286">#7286 </a></td>
  </tr>
  <tr>
      <td>Source code</td><td colspan="3">https://github.com/jodygarnett/iso19139.ca.HNAP/tree/mkddocs</td>
  </tr>
  <tr>
      <td>Discussion</td><td colspan="3">https://github.com/metadata101/iso19139.ca.HNAP/pull/348</td>
  </tr>
  <tr>
      <td>Funding</td><td colspan="3">GeoCat providing initial assessment on behalf of <a href="https://www.geocat.net/geonetwork/">GeoNetwork Enterprise product</a></td>
  </tr>
</table>

# Overview

pandoc conversion of existing docs from **sphinx-build** rich-structured-text to **mkdocs** Markdown format.
  
* mkdocs: [mkdocs example page](https://jodygarnett.github.io/iso19139.ca.HNAP/search/records/)

* sphinx: [sphinx-build example page](https://metadata101.github.io/iso19139.ca.HNAP/search/records.html)

![](https://user-images.githubusercontent.com/629681/256956496-b310342b-27c2-48f0-9e87-fa3c39030ffc.png)

This lowers barrier of entry as Markdown is much more popular then rich-structured text.

# Technical Details:

* core-geonetwork codebase `docs/` folder to directly manage user-manual alongside codebase.
  
  Pull-request reviews can now require update of docs alongside change of functionality / user-interface.

* Expand the Quickstart section into an End-user manual

* Selection of [material for mkdocs](https://squidfunk.github.io/mkdocs-material/) theme offering clean appearance
  
  This combination offers several cool features: multi-lingual, tables, icons, ...

* Inclusion of translated files as entire documents (removing the use of Transfix for documentation)

  French: https://jodygarnett.github.io/iso19139.ca.HNAP/fr/search/records/   
    

Bonus content:

* Updated [writing guide](https://jodygarnett.github.io/iso19139.ca.HNAP/devel/docs/docs/) to carefully write markdown that is compatible with both mkdocs and pandoc.

* A python `translate` script provided to automate the creation of new translation files using pandoc and deepl.
  
  ```bash
  # to create docs/devel/docs/docs.fr.md
  python3 -m translate french docs/devel/docs/docs.md
  ```

* pandoc can be used for initial conversion from sphinx-build, some pre-process is recommended.

* pandoc conversion of translated html files is also an option, if anyone wishes to preserve existing translations from Transfix.

# Proposal Type:

* Type: refactor

* Module: documentation

* Vote Proposed: 2023-08-24

| PSC members              | vote |
|-------------------------:|------|
| Jo Cook                  |  +1  |
| Jose Garcia              |  +1  |
| Florent Gravin           |  +1  |
| Simon Pigot              |      |
| François-Xavier Prunayre |  +1  |
| Jeroen Ticheler          |  +1  |
| Paul Van Genuchten       |      |

# Participants

 * All (Jody is not sure what this means)
