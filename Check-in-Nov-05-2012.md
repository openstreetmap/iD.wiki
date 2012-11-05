*Present*

- RichardF
- tmcw
- jongleur
- lxbarth

## Roundup of last week

- Requesting, parsing, displaying osm data works well now
- Now focus on a persistent data model that supports on undo 
  - background: https://github.com/systemed/iD/issues/50
  - Designed to support this: [pdata](http://github.com/tmcw/pdata) a persistent data structure in JS lib 
  -  https://github.com/systemed/iD/issues/56
- Data model remains quick question mark: is it worth the effort to replicate a tree structure for osm data in iD?
  - This is what the Entity construct traditionally implemented. It is complex though and there's a question whether it can be avoided.
  - @tmcw: "I would love anyone else to look at this and try fixing / proofing some of the work" (RichardF, Allan, JOSM team)
- Datasets are pure JS objects, can be serialized into XML and GeoJSON

## Next up

- Build statefulness of UI and of all op's
  - Background: https://github.com/systemed/iD/issues/61
  - [actions](https://github.com/systemed/iD/blob/master/js/iD/actions/actions.js)
  - [operations](https://github.com/systemed/iD/blob/master/js/iD/actions/operations.js)
  - e. g. "getting the ui to do like (click on add poi) -> teaser poi that follows the mouse -> (unnamed poi on map) -> (open inspector)"
- Take decision on tree or not-tree datastructure
- Review graph.js
