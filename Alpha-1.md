## Background:

- [alpha0 blog post of Dec 22](http://mapbox.com/osmdev/2012/12/22/alpha0/)
- [transcript of Jan 10 meeting](http://bl.ocks.org/d/4503558/)
 
# Alpha 1

The goal for alpha1 is to have a version of iD which we are confident on providing on the official `openstreetmap.org` API server rather than the `api06.dev.openstreetmap.org` server on which alpha0 has been running. In order to do this, we need to wipe out specific large bugs / issues.

- [Multipolygon rendering](https://github.com/systemed/iD/issues/352) (john)
- [Relations](https://github.com/systemed/iD/issues/276) (john)
- <strike>[Error with extending a way](https://github.com/systemed/iD/issues/356) (tom)</strike>
- [Splitting ways on nodes](https://github.com/systemed/iD/issues/154) (tom)

### Pushing

- [Opera issue with map panning](https://github.com/systemed/iD/issues/357) (tom)

See also the [alpha1 milestone](https://github.com/systemed/iD/issues?milestone=1&state=open).

- Blog post (where TBD) round up of last couple of months, end with a call for testing, great screenshots in here, share vision for next year

We have large queue of [design issues](https://github.com/systemed/iD/issues?labels=design&milestone=&page=1&state=open) but none are blockers. The biggest design task for alpha1 is [creating a website for iD](https://github.com/systemed/iD/issues/355), and at this point [samanpwbb](https://github.com/samanpwbb) is handling all detailed design work.

## Alpha 2

- No relations editing
- No presets UI