# Bandcamp via Google Custom Search

The [Bandcamp API](https://bandcamp.com/developer) is no longer supported, and is no longer accepting invitations. As such I've opted for the next best thing, a Google Custom Search - with a filter to limit results to the bandcamp.com domain.

The Custom Search REST API has a limit of 100 free queries per day. If billing is enabled they charge $5 per 10,000 queries. I investigated Bing and Yahoo as cheaper alternatives, however they had limited cover - making them not an option.

Hitting the query limit is not currently supported... It would be best to avoid caching failed results.

## Documentation:

- [Query paramater list](https://developers.google.com/custom-search/json-api/v1/reference/cse/list)
- [Interactive API explorer](https://developers.google.com/apis-explorer/#p/customsearch/v1/search.cse.list)
- [Partial response filters: (the &fields parameter)](https://developers.google.com/custom-search/json-api/v1/performance#partial)