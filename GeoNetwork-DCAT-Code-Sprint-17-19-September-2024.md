# When & Where?

* 17 to 19 September
* Online

# Participants

* Mathieu Chaussier
* Joachim Nielandt
* Francois Prunayre
* Olivia Guyot
*

# Sponsors

* DIGITAAL VLAANDEREN
* [GeoCat](https://www.geocat.net/)
* titellus

# Agenda

* DCAT-AP generic plugin in metadata101
* https://github.com/orgs/metadata101/projects/2/views/1


# Proposal


- Remove dcat-ap-vl & metadata-dcat profiles reference and add a “dcat-ap” profile
  - dcat-ap repository on metadata101 is created: https://github.com/metadata101/dcat-ap.vl
  - dcat-ap-vl will be the fork, instead of the other way around
- Handle the various implementations / flavours
  - Check country implementations
  - Maintain flavours in the same repository to prevent maintainability problems
  - Make things optional
  - How dcat-ap-vl is currently handling flavours: provide templates and then act on the choice
  - Schematron validation for specifics, e.g., https://github.com/metadata101/dcat-ap.vl/tree/develop/src/main/plugin/dcat2/schematron
    - Original SHACL (https://github.com/Informatievlaanderen/OSLOthema-metadataVoorServices/tree/validation/release), converted with python script to the above schematrons
- Deal with references to VL specific elements and namespaces
- Overall of the validation to match the dcat-ap standard
- Multi-linguality
- Remove current templates and create new dcat-ap generic templates
- Thesauri
- Installation process of the plugin
- Evaluate compatibility with GeoNetwork-UI



# What's next?


# Related work

* https://github.com/metadata101/dcat2

