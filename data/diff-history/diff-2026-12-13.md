# Public APIs Sync — Sun Dec 13 2026

## Summary
| Metric | Count |
|--------|-------|
| Previous total | 2697 |
| Current total  | 2791 |
| ✅ Added        | 94 |
| ❌ Removed      | 0 |
| 🔄 Category changed | 0 |

## ✅ New APIs

### APILayer APIs
- **[CrowdWisdom Trading](https://www.crowdwisdomtrading.com/x402)** _(APILayer APIs)_ — Crowd sentiment score (-100 to +100) and pro trader count for stocks, ETFs, crypto, futures and FX
  Auth: `No` · CORS: [Glama](https://glama.ai/mcp/connectors/com.crowdwisdomtrading.api/crowd-wisdom-trading) · ⚠️ HTTP
- **[ipvolt Proxy Toolkit](https://github.com/ipvolt/proxy-toolkit-mcp)** _(APILayer APIs)_ — Search proxy guides, generate tested client configs and diagnose proxy errors, no account needed
  Auth: `No` · CORS: [Glama](https://glama.ai/mcp/servers/ipvolt/proxy-toolkit-mcp) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.ipvolt/proxy-toolkit) · ⚠️ HTTP
- **[KWeather](https://api.kweather.co.kr/guides/weather-mcp)** _(APILayer APIs)_ — Korean neighborhood weather, fine dust, warnings and world/model forecasts
  Auth: ``apiKey`` · CORS: [Glama](https://glama.ai/mcp/connectors/kr.co.kweather.api/weather) · [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=kr.co.kweather.api) · ⚠️ HTTP
- **[OpenShorts](https://openshorts.io/api)** _(APILayer APIs)_ — Turn video links into captioned vertical clips with a free tier
  Auth: ``apiKey`` · CORS: [Glama](https://glama.ai/mcp/connectors/io.openshorts/openshorts) · ⚠️ HTTP
- **[Sapling](https://sapling.ai/docs/mcp/)** _(APILayer APIs)_ — Grammar checking, AI-generated text detection, paraphrasing and other writing tools for agents
  Auth: ``apiKey`` · CORS: [npm](https://www.npmjs.com/package/@saplingai/mcp-server) · ⚠️ HTTP
- **[Scigantic](https://scigantic.com/blog/scigantic-mcp-server)** _(APILayer APIs)_ — Search 8,000+ public scientific datasets, read schema cards and loading code, query patent chemistry
  Auth: `No` · CORS: [Glama](https://glama.ai/mcp/connectors/com.scigantic/mcp) · [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.scigantic/mcp) · ⚠️ HTTP
- **[ShortSync](https://www.shortsync.app/docs/mcp)** _(APILayer APIs)_ — Draft, schedule and publish posts to TikTok, YouTube, Instagram and more, with analytics and replies
  Auth: ``OAuth`` · CORS: [Anthropic](https://claude.ai/directory/shortsync) · [Glama](https://glama.ai/mcp/connectors/app.shortsync/shortsync) · [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=app.shortsync/shortsync) · ⚠️ HTTP
- **[VoltPlan](https://voltplan.app/wiring-diagram-mcp)** _(APILayer APIs)_ — 12V/24V/48V wiring diagrams and wire, fuse, battery, solar, inverter sizing for campers and boats
  Auth: `No` · CORS: [Glama](https://glama.ai/mcp/connectors/io.github.YUZU-Hub/wiring-diagram-mcp) · [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.YUZU-Hub/wiring-diagram-mcp) · [npm](https://www.npmjs.com/package/wiring-diagram-mcp) · ⚠️ HTTP

### Animals
- **[Dog Image](https://dogimage.dev/docs)** _(Animals)_ — AI-generated images of nearly 300 dog breeds in the same nine views, free previews without a key
  Auth: ``apiKey`` · CORS: Yes · 🔒 HTTPS

### Anime
- **[AniBG](https://anibg.com/developers/)** _(Anime)_ — Anime background images without characters, searchable by place and time of day
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[One Piece](https://www.onepieceapi.com/documentation)** _(Anime)_ — One Piece characters, devil fruits, bounties, ships, islands and crews, with an OpenAPI spec
  Auth: `No` · CORS: Yes · 🔒 HTTPS

### Art & Design
- **[favicons](https://github.com/peleda-app/favicons/blob/main/docs/API.md)** _(Art & Design)_ — Any website's icon as a sandboxed 128x128 SVG with light/dark theme colors, plus 17 icon packs
  Auth: `No` · CORS: Yes · 🔒 HTTPS

### Books
- **[Al Montaka](https://content.mofeed.org/Api/api-documentation)** _(Books)_ — Islamic research content, subject categories, metadata, and filters
  Auth: `No` · CORS: Unknown · 🔒 HTTPS
- **[Bayan Al-Islam](https://www.byenah.com/swagger/index.html)** _(Books)_ — Multilingual educational content and resources about Islam
  Auth: `No` · CORS: Unknown · 🔒 HTTPS
- **[IslamHouse](https://developers.islamhouse.com/)** _(Books)_ — Multilingual Islamic books, articles, fatwas, audio, and video
  Auth: ``apiKey`` · CORS: Yes · 🔒 HTTPS
- **[QuranEnc](https://quranenc.com/en/home/api)** _(Books)_ — Multilingual Quran verse translations, explanations, and audio
  Auth: `No` · CORS: Yes · 🔒 HTTPS

### Business
- **[Govseer](https://govseer.com/docs/api)** _(Business)_ — EU CLP hazard label elements from a safety data sheet PDF, in the 24 official EU languages
  Auth: ``apiKey`` · CORS: No · 🔒 HTTPS
- **[Kontoros](https://www.kontoros.lt/api)** _(Business)_ — Lithuanian company register: search by name or code, VAT codes, addresses, employees, financials
  Auth: `No` · CORS: Yes · 🔒 HTTPS

### Calendar
- **[Markets Open](https://marketsopen.today/datasets)** _(Calendar)_ — Trading days, holidays and half days for 24 markets incl. China futures and Stock Connect
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[PublicHolidaysEU](https://www.publicholidayseu.com/sources#api)** _(Calendar)_ — Public holidays for 27 European countries, 2025-2028, from primary government sources
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[US Holiday Reference](https://api.usefulgoodsco.com/)** _(Calendar)_ — US federal holidays, observances, and daylight saving dates as free JSON
  Auth: `No` · CORS: Yes · 🔒 HTTPS

### Cryptocurrency
- **[ChainK9](https://api.chaink9.com)** _(Cryptocurrency)_ — Honeypot and hidden-tax checks for BSC, Ethereum, Base and Arc tokens; free verdict endpoint, no key
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[Crypto Cycle Index](https://cryptocycleindex.com/data/)** _(Cryptocurrency)_ — Daily Bitcoin market-cycle index (0–100) with phase history and Hash Ribbons series, CSV/JSON
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[PerpGuard](https://perpguard.com/partners#free-feed)** _(Cryptocurrency)_ — Hyperliquid open interest near its liquidation price, by asset, with sample coverage
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[TronEnergyFrog](https://api.tronenergyfrog.com/v1/docs)** _(Cryptocurrency)_ — TRON Energy rental prices with 7-day history and the TRX burn they replace
  Auth: `No` · CORS: No · 🔒 HTTPS

### Development
- **[base64hub](https://base64hub.com/docs/api/)** _(Development)_ — Encode, decode and validate Base64, standard and URL-safe, with no key and no sign-up
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[Common Crawl](https://index.commoncrawl.org/)** _(Development)_ — Query petabytes of web crawl data by URL across monthly crawl indexes
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[Horizon Pulse](https://horizonpulse.dev/docs)** _(Development)_ — Pay-per-call APIs for AI agents via x402, with no signup or API key
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[JSON Diff](https://jsondiff.tools/json-diff/#json-diff-api)** _(Development)_ — Compare two JSON documents semantically, ignoring key order and formatting
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[Project Noosphere](https://projectnoosphere.org/api-docs)** _(Development)_ — Open CC0 commons of fixes for software problems, each with reports of whether it worked
  Auth: `No` · CORS: No · 🔒 HTTPS
- **[RemoteDraw](https://remotedraw.com/docs/api)** _(Development)_ — Turn a phone into a drawing pad for another screen via QR; strokes stream into your app. Free tier
  Auth: ``apiKey`` · CORS: No · 🔒 HTTPS
- **[SearchApi](https://www.searchapi.io/docs/google)** _(Development)_ — Google, Bing, YouTube, Amazon and Google Maps search results as structured JSON
  Auth: ``apiKey`` · CORS: Yes · 🔒 HTTPS
- **[Serpent](https://apiserpent.com/docs)** _(Development)_ — Google and Bing search results as JSON, plus News, Images and Maps; 10 free calls to start
  Auth: ``apiKey`` · CORS: No · 🔒 HTTPS
- **[Some Systems Operational](https://somesystemsoperational.com/api)** _(Development)_ — Live status and open incidents for 250+ internet services, read from their official status pages
  Auth: `No` · CORS: Yes · 🔒 HTTPS

### Dictionaries
- **[Open Dictionary](https://opendictionary.dev/docs/)** _(Dictionaries)_ — English definitions, IPA, audio, etymologies and translations from Wiktionary
  Auth: `No` · CORS: Yes · 🔒 HTTPS

### Documents & Productivity
- **[DocMint](https://docmint.app.mintapis.com/docs)** _(Documents & Productivity)_ — Fill Word, Excel and PowerPoint templates from JSON and get the Office file or a PDF back; free tier
  Auth: ``apiKey`` · CORS: No · 🔒 HTTPS

### Email
- **[BounceLayer](https://bouncelayer.com/docs)** _(Email)_ — Verify emails with a plain-English reason: invalid, disposable, role-based, catch-all
  Auth: ``apiKey`` · CORS: Yes · 🔒 HTTPS
- **[Fake Email](https://fake-email.pro/api/docs)** _(Email)_ — Disposable inboxes for email tests: long-poll for a message, get its OTP code and confirm link
  Auth: ``apiKey`` · CORS: No · 🔒 HTTPS
- **[Transmitly](https://transmitly.io/docs/api-reference)** _(Email)_ — Transactional email API and SMTP relay with inbound inboxes and delivery states
  Auth: ``apiKey`` · CORS: Unknown · 🔒 HTTPS

### Entertainment
- **[GiggleTime](https://www.giggletime.app/en/widget)** _(Entertainment)_ — Family-friendly joke of the day in 26 languages, with translated labels
  Auth: `No` · CORS: Yes · 🔒 HTTPS

### Events
- **[Sabaki Dance](https://sabaki.dance/developers)** _(Events)_ — Salsa, bachata and kizomba parties, workshops and festivals in Europe and worldwide
  Auth: ``apiKey`` · CORS: Yes · 🔒 HTTPS

### Finance
- **[Narwhal](https://narwhalapi.com/docs)** _(Finance)_ — Sourced figures across economics, markets, companies and calendars, over REST and MCP
  Auth: ``apiKey`` · CORS: Unknown · 🔒 HTTPS
- **[PipAtlas](https://pipatlas.com/api-docs)** _(Finance)_ — Forex economic calendar JSON from the ForexFactory feed: time, currency, impact, forecast, previous
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[Zahab Today](https://www.zahabtoday.com/api-docs)** _(Finance)_ — Live gold price per gram (24k, 22k, 21k, 18k) in the six Gulf states, Egypt and Jordan
  Auth: `No` · CORS: Yes · 🔒 HTTPS

### Food & Drink
- **[Medhya Recipes](https://nourish.getmedhya.com/developers)** _(Food & Drink)_ — Photographed recipes with nutrition, allergen and low-FODMAP filters, swaps and meal plans
  Auth: ``apiKey`` · CORS: Yes · 🔒 HTTPS
- **[Vietnamese Food](https://github.com/dangduycuong/vietnamese-food-api)** _(Food & Drink)_ — Free JSON API of traditional Vietnamese foods, drinks, ingredients, and recipes
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[WhatMoved](https://api.whatmoved.co.uk/docs)** _(Food & Drink)_ — Daily changes to UK food businesses and hygiene ratings: openings, takeovers, closures
  Auth: ``apiKey`` · CORS: No · 🔒 HTTPS

### Games & Comics
- **[HytaleONE](https://hytale.one/developers)** _(Games & Comics)_ — Hytale server search, live player counts and uptime history
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[MC-Status](https://www.mc-status.com/en/api-docs)** _(Games & Comics)_ — Live Minecraft Java & Bedrock server status, players, MOTD, latency and 30-day uptime
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[NewMinecraftServers](https://newminecraftservers.net/minecraft-api)** _(Games & Comics)_ — Minecraft server directory: search, address lookup, player-count history and service status
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[ServerRoam](https://serverroam.com/developers/api)** _(Games & Comics)_ — Live player counts, votes and tags of Minecraft, FiveM and RedM servers
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[Zenless Zone Zero Codes](https://zenlesscodes.com/about/#api)** _(Games & Comics)_ — Active and expired Zenless Zone Zero redemption codes with rewards and dates
  Auth: `No` · CORS: Yes · 🔒 HTTPS

### Geocoding
- **[Geocoding Info](https://geocoding.info/geocoding-api.aspx)** _(Geocoding)_ — Forward and reverse geocoding based on OpenStreetMap data
  Auth: ``apiKey`` · CORS: No · 🔒 HTTPS
- **[WhatIsMyIPer](https://whatismyiper.com/api)** _(Geocoding)_ — IP geolocation, ASN, Tor/VPN/iCloud Private Relay checks, each field with its source and date
  Auth: `No` · CORS: Yes · 🔒 HTTPS

### Government
- **[FreeTender](https://freetender.net/developers)** _(Government)_ — Open public tenders and grants from 200+ countries as JSON Feed, RSS and ICS
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[Registry Pages](https://registrypages.com/developers)** _(Government)_ — Companies in the official registers of France, the UK and Norway: lookup, name search, VAT check
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[SAM Gov](https://samgovapi.io/docs)** _(Government)_ — SAM.gov entities, contract opportunities, exclusions and USAspending awards as JSON, free tier
  Auth: ``apiKey`` · CORS: Yes · 🔒 HTTPS

### Health
- **[Reachout](https://reachout.kurtrasmussen.com/api/v1/docs)** _(Health)_ — Recovery meetings of every fellowship (AA, NA, Al-Anon and more), worldwide, with a secular score
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[WIMSTA Formula Registry](https://wimsta.com/registry/)** _(Health)_ — Source-verified body-composition and energy formulas (BMI, body fat, BMR) as JSON
  Auth: `No` · CORS: Yes · 🔒 HTTPS

### Jobs
- **[SkillzDunya](https://github.com/Skillzdunya/jobs-api)** _(Jobs)_ — Government and private jobs in Pakistan with BPS grade, age limit, qualification and last date
  Auth: `No` · CORS: Yes · 🔒 HTTPS

### Machine Learning
- **[ParalonCloud GPU Prices](https://paraloncloud.com/resources/free-gpu-price-api)** _(Machine Learning)_ — Live GPU rental prices per machine and per GPU, on-demand or spot, in stock or not, every 30 s
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[TrustedRouter](https://trustedrouter.com/docs)** _(Machine Learning)_ — OpenAI-compatible gateway to hundreds of LLMs from many vendors, with a free model and free tier
  Auth: ``apiKey`` · CORS: Yes · 🔒 HTTPS
- **[Voicedex](https://voicedex.dev/docs)** _(Machine Learning)_ — Speech-to-text and text-to-speech models from 120+ providers: prices, languages and shutdown dates
  Auth: `No` · CORS: Yes · 🔒 HTTPS

### News
- **[Daily Digest](https://dailydigest.com/developers/)** _(News)_ — News stories grouped across outlets, with outlet counts, owners, coverage speed and timelines
  Auth: ``apiKey`` · CORS: Yes · 🔒 HTTPS
- **[Monitor the Situation](https://monitor-the-situation.com/developers)** _(News)_ — Live world events geolocated from news, agencies and X posts, with severity and sources
  Auth: ``apiKey`` · CORS: Yes · 🔒 HTTPS

### Open Data
- **[BatchData](https://developer.batchdata.com)** _(Open Data)_ — Property, owner and skip-trace data for 169 million+ U.S. parcels; free sandbox API key
  Auth: ``apiKey`` · CORS: Unknown · 🔒 HTTPS
- **[Palimpsest](https://www.palimpsest.info)** _(Open Data)_ — Revision-safe China economic observations and censorship measurement datasets with keyless MCP
  Auth: `No` · CORS: Unknown · 🔒 HTTPS
- **[RateDeed City Home Facts](https://www.ratedeed.com/developers/city-data)** _(Open Data)_ — Housing age, heating, climate, trade wages, licensing and permit offices for 724 US cities
  Auth: `No` · CORS: Yes · 🔒 HTTPS

### Personality
- **[Sagius Philosophy Quotes](https://sagius.app/developers)** _(Personality)_ — Philosophy quotes in 5 languages with quote of the day, misattributions filtered
  Auth: `No` · CORS: Yes · 🔒 HTTPS

### Phone
- **[prefixkit Phone Lookup](https://prefixkit.com/api-docs/)** _(Phone)_ — Country, number type, operator and region for any phone number from world numbering plans
  Auth: `No` · CORS: Yes · 🔒 HTTPS

### Photography
- **[Profile Photo Specs](https://narkis.ai/developers)** _(Photography)_ — Profile picture sizes, file limits and formats for 28 platforms and passports, with sources
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[remove.ac](https://remove.ac/api-info)** _(Photography)_ — Remove image backgrounds up to 50 MP with a remove.bg-compatible REST API
  Auth: ``apiKey`` · CORS: Yes · 🔒 HTTPS
- **[Upscale Media](https://www.upscale-media.ai/api-docs)** _(Photography)_ — Upscale photos and images up to 4x, rebuilding detail instead of stretching pixels
  Auth: ``apiKey`` · CORS: No · 🔒 HTTPS

### Security
- **[Fencer Intel](https://intel.fencer.dev/docs)** _(Security)_ — Free merged CVE, GHSA and OSV feed, with RSS, JSON, and a lockfile or SBOM check
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[Who Got Hacked](https://whogothacked.com/developers)** _(Security)_ — Breach records from US regulator filings and Have I Been Pwned, by organization or domain
  Auth: `No` · CORS: Yes · 🔒 HTTPS

### Shopping
- **[Glowjakt](https://glowjakt.se/openapi.json)** _(Shopping)_ — Beauty product prices from stores in Sweden, Norway, Denmark, Finland and Germany, matched by EAN
  Auth: `No` · CORS: Yes · 🔒 HTTPS

### Social
- **[ShortSync](https://www.shortsync.app/docs/api)** _(Social)_ — Publish and schedule videos, images and posts to TikTok, YouTube, Instagram, Snapchat and more
  Auth: ``apiKey`` · CORS: Unknown · 🔒 HTTPS

### Sports & Fitness
- **[AsianScore](https://github.com/AIYIXIU/asianscore-xg-ledger-dataset)** _(Sports & Fitness)_ — Pre-match football and NBA win probabilities locked with SHA-256 hashes and Brier scores
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[Basketlog](https://basketlog-app.com/en/app/donnees)** _(Sports & Fitness)_ — Pre-game NBA win probabilities and projected scores for every game, plus season CSV history
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[Totality Exercise](https://totality360.com.au/api.html)** _(Sports & Fitness)_ — Gym exercises with setup steps, coaching cues, muscles, equipment and animated videos
  Auth: ``apiKey`` · CORS: Yes · 🔒 HTTPS

### Test Data
- **[DevSeed](https://www.devseedapi.com/)** _(Test Data)_ — Mock users, e-commerce and SaaS data with relations, simulated writes and error simulation
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[Hello World](https://vorodev.com/api/helloworld)** _(Test Data)_ — Multi-language "Hello World" greetings in JSON with typographic variants
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[Narkis Avatars](https://narkis.ai/developers/avatars)** _(Test Data)_ — Seedable placeholder avatars: realistic AI faces of people who don't exist, any size
  Auth: `No` · CORS: Yes · 🔒 HTTPS

### Text Analysis
- **[Sapling](https://sapling.ai/docs/)** _(Text Analysis)_ — Grammar and spell checking, AI-generated text detection, paraphrasing and other writing APIs
  Auth: ``apiKey`` · CORS: Yes · 🔒 HTTPS

### Tracking
- **[ShipmentTracking](https://shipmenttrackingapi.com/docs)** _(Tracking)_ — Free USPS, UPS, FedEx and DHL package tracking, normalized to nine statuses
  Auth: ``apiKey`` · CORS: Yes · 🔒 HTTPS

### Transportation
- **[SSCC Pro Vision](https://pormenores.net/sscc/sscc-api-guide.html)** _(Transportation)_ — GS1 SSCC-18 validation, check digit calculation, and multi-format EDIFACT/IDoc extraction
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[Transportli](https://transportli.com/auto-transport/car-shipping-api/)** _(Transportation)_ — Car shipping price ranges and carrier bids (price ranges need no key)
  Auth: ``apiKey`` · CORS: Yes · 🔒 HTTPS

### URL Shorteners
- **[siz.la](https://siz.la/docs)** _(URL Shorteners)_ — URL shortener with QR codes, link-in-bio pages and click stats
  Auth: ``apiKey`` · CORS: Yes · 🔒 HTTPS

### Vehicle
- **[Brazilian License Plate Reader](https://placas.caldeiralab.dev.br/docs)** _(Vehicle)_ — Read Brazilian license plates, old and Mercosul, from a car photo, with the likeliest readings
  Auth: `No` · CORS: No · 🔒 HTTPS
- **[GetFreeCarCheck](https://getfreecarcheck.co.uk/developers/docs)** _(Vehicle)_ — UK car reliability, MOT faults, mileage norms, recalls and CO2 by model from DVSA MOT tests
  Auth: `No` · CORS: Yes · 🔒 HTTPS
- **[RevvedUpCars](https://revvedupcars.com/developers)** _(Vehicle)_ — Monthly cost to own 440+ new US cars: loan, insurance, maintenance and fuel, ranked
  Auth: `No` · CORS: Yes · 🔒 HTTPS

### Video
- **[Vertov](https://vertov.app/docs/api)** _(Video)_ — List and upload workspace videos, get share links, and subscribe to video events
  Auth: ``apiKey`` · CORS: Yes · 🔒 HTTPS

### Weather
- **[KWeather](https://api.kweather.co.kr/docs/kw-current)** _(Weather)_ — Korean neighborhood-level weather, forecasts, fine dust and warnings
  Auth: ``apiKey`` · CORS: No · 🔒 HTTPS
- **[Nimbo Weather](https://nimboweather.com/api)** _(Weather)_ — Minute-by-minute rain nowcast for Europe, next 3 hours at 2 km
  Auth: ``apiKey`` · CORS: Yes · 🔒 HTTPS
