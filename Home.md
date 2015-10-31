# Welcome to the MuSAPI wiki!

## Currently searching

- Bandcamp via Google Custom Search
- Bandcamp via Google web search & Bandcamp page scrape
- Deezer

### Dependencies

- Redis
- Google API with Google Custom Search enabled, results limited to bandcamp.com

### Environment variables

- BANDCAMP_CS_CX - required
- GOOGLE_API_KEY - required
- [MOJO_REDIS_URL](https://metacpan.org/pod/Mojo::Redis2#url) - optional, defaults to "redis://localhost:6379"