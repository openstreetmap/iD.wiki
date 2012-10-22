# iD dev team check in Oct 22 2012

*Oct 22 2012 5PM UTC on #osm-dev, present:*

- RichardF
- jfire
- samanbb
- apmon
- ris
- alexbarth

[IRC log](https://github.com/systemed/iD/wiki/Check-in-Oct-22-2012-IRC-log)

## Testing / proofing

- Use test API here http://api06.dev.osm.org/
- With CORS support we'll be able to point local instances of iD to the remote (test) API https://github.com/openstreetmap/openstreetmap-website/pull/138

## Dojo

- Remove Dojo dependency from Actions ('do stuff to OSM data')
- Should ControllerStates be Dojo? tmcw will take a look.
- We'll run with Dojo for Map rendering at least for Alpha 1

## UI

- iD's UI should guide the user better, available actions should 'prompt' the user for actions
- We'll need to do some broader hashing out here, RichardF will kick off with sharing his thoughts on a ticket on Github

## Priorities / Backlog

- We're good with next actions list for now. [Alpha 1 backlog will need some refining at some point](https://github.com/systemed/iD/wiki/Alpha-1)

## Other

- We'll focus on modern browsers, old browsers fall back to Potlatch 2
- Right now pull requests are larger as a result of wider reaching refactors, should get smaller soon, truly experimental staff should live in branches
- We'll need a good presets format, not necessarily an Alpha 1 priority

## Next actions

- kick off UI ticket (@RichardF)
- finish the coordinate-refactor branch (@tmcw)
- work on getting no-dojo actions done & tested (@tmcw)
- research translation options (@lxbarth)

## Next meeting

Oct 29 2012, 5PM UTC, #osm-dev on irc.oftc.net