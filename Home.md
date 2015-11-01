# Welcome to the MuSAPI wiki!

## Currently searching

- [[Bandcamp via Google Custom Search|Bandcamp-via-Google-Custom-Search]]
- Bandcamp via Google web search & Bandcamp page scrape
- Deezer

### Dependencies

- [[Redis|Redis]]
- Google API with Google Custom Search enabled, results limited to bandcamp.com

### Environment variables

- BANDCAMP_CS_CX 
  - required, https://console.developers.google.com/ -> APIs & auth -> Credentials
- GOOGLE_API_KEY
  - required, https://cse.google.com/cse/ -> setup -> basics -> search engine id
- [MOJO_REDIS_URL](https://metacpan.org/pod/Mojo::Redis2#url)
  - optional, defaults to "redis://localhost:6379"