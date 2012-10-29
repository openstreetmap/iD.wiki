
*Present*

- jfire
- ppawel
- tmcw
- lxbarth

*We were 45 minutes early with this meeting, @lxbarth had the time zone wrong - apologies.*

## Notes

- Visual layer has been ported to d3
- @jfire CORS is deployed on osm.org now
- Translations has not moved, not high priority right now @lxbarth still interested 
- @tmcw summarized his [first steps in a blog post](http://mapbox.com/osmdev/2012/10/25/diving-into-id/)
- @ppawel brought up performance: ultimately, snappy performance is going to be paramount.
  - @tmcw not worried about rendering performance (zooming, panning, modifying) for now as there are optimization steps we can take further down the line (also see #42)
  - API is slow, this might be the harder issue to solve  

## Next up

- Main next step is undo/redo
- Editing/drawing speed improvement per #42

## Next meeting

Nov 5 2012, 5PM UTC, #osm-dev on irc.oftc.net
