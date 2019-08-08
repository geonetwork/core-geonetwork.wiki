# Where?

Address: 
 * **Monday**: Olivier, Florent in camptocamp / Jose, Francois at the farm
 * **Tuesday/Wednesday**: at the farm, 321, Route de la Mollière, Saint-Pierre-de-Genebroz, Chambéry, Savoie, Auvergne-Rhône-Alpes, France
 * **Thursday**: All in camptocamp
 * **Friday**: Olivier, Florent in camptocamp / Jose, Francois at the farm


Map: https://www.openstreetmap.org/search?query=321%20route%20de%20la%20molli%C3%A8re%2073360#map=19/45.46277/5.75553

# Who?

* Florent
* Olivier
* Jose
* Francois
* Pierre ?
* Michel ?

# Sponsors

* EEA

# Agenda

PR: https://github.com/geonetwork/core-geonetwork/pull/2830

* UI & search (Florent & Olivier)
  - [x] Facet / Improve CSS
  - [x] Facet / Support tree
  - [ ] Facet / Support negative switch
  - [x] Facet / More values https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-bucket-terms-aggregation.html#search-aggregations-bucket-terms-aggregation-size
  - [x] Facet / Config UI
  - [x] Search / Return in _source only the field required by the UI (performance)
  - [x] Search / Map / Restore bbox 
  - [ ] Related records
  - [x] Score https://github.com/geonetwork/core-geonetwork/commit/ff184e9402dfb181266074e89fe9f18dc6229ac9#diff-e5f71169531dd443a7dead183fbc8e52R42
  - [x] Config facet type https://github.com/geonetwork/core-geonetwork/blob/es/web-ui/src/main/resources/catalog/components/elasticsearch/EsService.js#L163
  - [x] Date histogram
* Indexing & search
  - [ ] Synonyms
* Core (Jose & Francois)
  - [x] CSW (Jose)
  - [x] Paging,
  - [x] Select all,
  - [x] MEF2 export,
  - [x] PDF export,
  - [x] CSV export,
  - [ ] Update field in index (instead of reindex all)
  - [ ] Index related
  - [ ] ... onlyMyRecord, getTitleFromIndex eg. buildMetadataStatusResponses, retrieveMetadataIndexField
  * [ ] GN Harvester
* Tests https://www.elastic.co/guide/en/elasticsearch/reference/current/integration-tests.html
* Install
  * Docker setup (Pierre?)

# Summary

# Details

## Facet / Support tree

* Index a field with a separator eg "Hydrologie/Salinité" (could be resourceType/(serviceType|spatialRepType)/(format)
* Define field in index
```
"settings": {
    "analysis": {
      "analyzer": {
        "pathAnalyzer": {
          "tokenizer": "pathTokenizer"
        }
      },
      "tokenizer": {
        "pathTokenizer": {
          "type": "path_hierarchy",
          "delimiter": "/",
          "replacement": "/",
          "skip": 0,
          "reverse": false
        }
      }
    }
  },
...
  "mappings": {
    "dynamic_templates": [
        {
          "stringPathType": {
            "match": "ft_*_s_tree",
            "mapping": {
              "type":     "keyword",
              "fielddata": true,
              "analyzer": "pathAnalyzer",
              "search_analyzer": "keyword"
            }
          }
        },
```

* https://github.com/geonetwork/core-geonetwork/blob/master/core/src/main/java/org/fao/geonet/kernel/search/classifier/AbstractTerm.java#L73-L79
* https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-pathhierarchy-tokenizer.html
* No native aggregation on this - check what has been done in Sextant, https://stackoverflow.com/questions/52940790/elasticsearch-aggregation-with-hierarchical-category-subcategory-limit-the-lev


## Facet / Support negative switch

Eg. 
- https://cap.banq.qc.ca/search/4aa8f933-e303-4379-ae3e-e641b6e813ee
- https://atrium.umontreal.ca/primo-explore/search?query=any,contains,matrice&tab=default_tab&search_scope=Tout_sauf_articles&vid=UM&lang=fr_FR&offset=0
