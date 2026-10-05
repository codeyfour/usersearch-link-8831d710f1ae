<div align="center">

<p><code>DISCOVER · VERIFY · DOCUMENT</code></p>

<h1>OSINT Toolkit</h1>

<p>
A practical collection of tools, APIs, and techniques<br>
for open-source research and verification.
</p>

<p>
  <img src="https://img.shields.io/badge/FOCUS-Open_Source_Intelligence-8B5CF6?style=flat-square" alt="Focus: Open Source Intelligence">
  <img src="https://img.shields.io/badge/RESOURCES-Tools_%26_APIs-334155?style=flat-square" alt="Resources: Tools and APIs">
  <img src="https://img.shields.io/badge/WORKFLOW-Research_%26_Verification-334155?style=flat-square" alt="Workflow: Research and Verification">
</p>

<p>
  <a href="#contents">Explore tools</a> ·
  <a href="#web-archives">Web archives</a> ·
  <a href="#research-notes">Research notes</a>
</p>

</div>

---

> **Research with context.** Record sources, compare findings, and distinguish evidence from assumptions.

## Start Here

| Starting point | Explore |
|---|---|
| An image or screenshot | [Reverse Image Search](#reverse-image-search) · [EXIF & Metadata](#exif--metadata) |
| A username or public profile | [Usernames & Profiles](#usernames--profiles) · [Account History](#social-media--account-history) |
| A webpage that changed or disappeared | [Web Archives](#web-archives) · [Archive APIs](#archive-apis) |
| A phrase, name, or research topic | [Search Engines](#search-engines) · [Search Operators](#google-dorking--search-operators) |
| A company or website | [Business Research](#business--company-research) · [Domains & Infrastructure](#domains--infrastructure) |
| Your own breach exposure | [Breach Intelligence](#breach-intelligence--exposure-monitoring) |

## Contents

- [Search Engines](#search-engines)
- [Google Dorking & Search Operators](#google-dorking--search-operators)
- [Reverse Image Search](#reverse-image-search)
- [Anime and Illustrations](#anime-and-illustrations)
- [Face Search](#face-search)
- [Stock Images and Visual Discovery](#stock-images-and-visual-discovery)
- [EXIF & Metadata](#exif--metadata)
- [Usernames & Profiles](#usernames--profiles)
- [Social Media & Account History](#social-media--account-history)
- [General OSINT Toolkits](#general-osint-toolkits)
- [Search Launchers](#search-launchers)
- [Business & Company Research](#business--company-research)
- [Domains & Infrastructure](#domains--infrastructure)
- [Phone Number Research](#phone-number-research) 
- [Web Archives](#web-archives)
  - [Archive APIs](#archive-apis)
- [Breach Intelligence & Exposure Monitoring](#breach-intelligence--exposure-monitoring)
- [Threat Intelligence](#threat-intelligence)
- [Telegram-Based Resources](#telegram-based-resources)
- [Research Notes](#research-notes)
- [Credits](#credits)

**Types:** `Web` — browser service · `CLI` — command-line tool · `API` — programmatic interface · `App` — installed application · `Bot` — messenger interface · `Tool` — software project.

Types identify the interface highlighted here; they are not an exhaustive feature list.

---

## Search Engines

Search public web indexes and compare results across providers.

| Tool | Description | Type | Links |
|---|---|---|---|
| Google | General web search with operators for exact phrases, domains, file types, and date ranges. | Web | [Website](https://www.google.com/) |
| Bing | General web search with advanced keywords and filtering options. | Web | [Website](https://www.bing.com/) |
| Brave Search | Web search engine using its own independent search index. | Web | [Website](https://search.brave.com/) |
| DuckDuckGo | Privacy-focused search for webpages, images, and other indexed content. | Web | [Website](https://duckduckgo.com/) |
| Yandex | General web search providing an additional index for cross-checking results. | Web | [Website](https://yandex.com/) |

[Back to contents](#contents)

## Google Dorking & Search Operators

Narrow queries to locate publicly indexed information.

| Operator | Purpose | Example |
|---|---|---|
| `"phrase"` | Search for an exact word or phrase. | `"examplehandle"` |
| `site:` | Restrict results to a domain or URL prefix. | `site:github.com "examplehandle"` |
| `-` | Exclude a word or phrase. | `"examplehandle" -pinterest` |
| `filetype:` | Restrict results to a file type. | `"annual report" filetype:pdf` |
| `after:` | Filter by Google's associated page dates after a specified date. | `"examplehandle" after:2024-01-01` |
| `before:` | Filter by Google's associated page dates before a specified date. | `"examplehandle" before:2025-01-01` |

<details>
<summary><strong>Example queries</strong></summary>

| Purpose | Query |
|---|---|
| Exact username mentions | `"examplehandle"` |
| Name with public context | `"Alex Example" "conference"` |
| GitHub mentions | `site:github.com "examplehandle"` |
| Indexed Reddit pages | `site:reddit.com "examplehandle"` |
| Indexed YouTube pages | `site:youtube.com "examplehandle"` |
| Exact profile phrase | `"an exact phrase from a public bio"` |
| Public PDF documents | `"Alex Example" filetype:pdf` |
| Date range | `"examplehandle" after:2024-01-01 before:2025-01-01` |

</details>

### Search Documentation

| Resource | Description | Type | Links |
|---|---|---|---|
| Google Search Help | Search operators and ways to refine results. | Web | [Documentation](https://support.google.com/websearch/answer/2466433?hl=en) |
| Google Advanced Search | Form-based query refinement by words, language, region, domain, and other criteria. | Web | [Website](https://www.google.com/advanced_search) |
| Bing Advanced Search Keywords | Reference for advanced keywords supported by Bing. | Web | [Documentation](https://support.microsoft.com/en-us/bing/advanced-search-keywords) |

[Back to contents](#contents)

## Reverse Image Search

Find image copies, possible sources, and visually related content.

| Tool | Description | Type | Links |
|---|---|---|---|
| Google Lens | Visual search for objects, similar images, and related webpages. | Web | [Website](https://lens.google/) |
| Bing Visual Search | Image-based search for related content and visually similar results. | Web | [Website](https://www.bing.com/visualsearch) |
| Yandex Images | Reverse image search for matching and visually similar images. | Web | [Website](https://yandex.com/images/) |
| Baidu Images | Image search with a Chinese interface and image-based search options. | Web | [Website](https://image.baidu.com/) |
| TinEye | Search for image copies and modified versions across indexed webpages. | Web | [Website](https://tineye.com/) |
| Copyseeker | Search for image sources and appearances online. | Web | [Website](https://copyseeker.net/) |
| Lenso.ai | Reverse image search with categories including duplicates and similar images. | Web | [Website](https://lenso.ai/) |
| PicDetective | Reverse image search for matching images and their appearances online. | Web | [Website](https://picdetective.com/) |
| Reversly | Reverse image search using an uploaded photograph. | Web | [Website](https://reversly.ai/) |

[Back to contents](#contents)

## Anime and Illustrations

Locate sources for artwork and illustrated media.

| Tool | Description | Type | Links |
|---|---|---|---|
| SauceNAO | Source search for artwork, anime, manga, and other indexed images. | Web | [Website](https://saucenao.com/) |

[Back to contents](#contents)

## Face Search

Services that search by facial similarity. Similarity alone does not establish identity.

| Tool | Description | Type | Links |
|---|---|---|---|
| PimEyes | Search indexed online photographs for similar facial features. | Web | [Website](https://pimeyes.com/) |
| EyeMatch | Face-based image search using an uploaded photograph. | Web | [Website](https://eyematch.ai/) |
| FaceCheck.ID | Search indexed images and associated webpages by facial similarity. | Web | [Website](https://facecheck.id/) |
| FaceOnLive | Online face-search service using an uploaded image. | Web | [Website](https://faceonlive.com/) |
| FaceOnLive — Hugging Face Space | Hosted interface for FaceOnLive's online face-search tool. | Web | [Hugging Face](https://huggingface.co/spaces/FaceOnLive/Face-Search-Online) |
| Search4Faces | Face search across selectable collections of profile photographs and avatars. | Web | [Website](https://search4faces.com/en/) |
| SurfFace | Face-search service for finding matching photographs online. | Web | [Website](https://surfface.com/) |
| FaceSeek | Reverse face search using an uploaded photograph. | Web | [Website](https://faceseek.online/) |

[Back to contents](#contents)

## Stock Images and Visual Discovery

Explore stock collections and visual discovery platforms.

| Tool | Description | Type | Links |
|---|---|---|---|
| Everypixel | Search stock photography and illustrations across multiple sources. | Web | [Website](https://www.everypixel.com/) |
| Pinterest | Discover images, related ideas, and linked webpages. | Web | [Website](https://www.pinterest.com/) |

[Back to contents](#contents)

## EXIF & Metadata

Inspect file metadata for technical and contextual information.

| Tool | Description | Type | Links |
|---|---|---|---|
| exif.tools | Online viewer for EXIF and other file metadata. | Web | [Website](https://exif.tools/) |
| ExifHub | Browser-based photo metadata viewer that processes images locally according to the provider. | Web | [Website](https://exifhub.com/exif-viewer/) |
| ExifTool | Read and write metadata in images, videos, documents, and other files. | CLI | [Website](https://exiftool.org/) |

[Back to contents](#contents)

## Usernames & Profiles

Discover public accounts and investigate username references across platforms.

| Tool | Description | Type | Links |
|---|---|---|---|
| Sherlock | Search for accounts by username across multiple websites. | CLI | [GitHub](https://github.com/sherlock-project/sherlock) |
| Maigret | Username-based profile discovery, public profile information collection, and reporting. | CLI | [GitHub](https://github.com/soxoj/maigret) |
| Blackbird | Search for accounts by username and email across supported platforms. | Tool | [GitHub](https://github.com/antoniaci/blackbird) |
| Investigo | Find usernames and download available account data across supported social platforms. | Tool | [GitHub](https://github.com/tdh8316/Investigo) |
| Linkook | Discover linked social accounts and associated public information from a username. | Tool | [GitHub](https://github.com/JackJuly/linkook) |
| AnalyzeID Username Checker | Check username availability across supported social media sites. | Web | [Website](https://analyzeid.com/username/) |
| Aliens_eye | Username-based account discovery tool. | Tool | [GitHub](https://github.com/BLINKING-IDIOT/Aliens_eye) |
| Stalkie | Username-based profile discovery with confidence scoring and structured results. | Tool | [GitHub](https://github.com/ashendilantha/stalkie) |
| YouTube Handles Fuzz | Check candidate YouTube handles to find matching channels. | Tool | [GitHub](https://github.com/mariosantella/youtube-handles-fuzz) |
| lolarchiver | Platform-specific tools for researching usernames, profile history, and archived activity. | Web | [Website](https://lolarchiver.com/) |

[Back to contents](#contents)

## Social Media & Account History

Explore public platform content and historical account information.

| Tool | Description | Type | Links |
|---|---|---|---|
| memory.lol | Look up historical Twitter/X usernames based on public archives. | API | [Documentation](https://github.com/travisbrown/memory.lol) |
| ShareTrace | Analyze supported share links for exposed account identifiers and metadata. | Tool | [GitHub](https://github.com/hondling/sharetrace) |
| Rosint | Reddit research service for exploring account activity and archived content. | Web | [Website](https://www.rosint.dev/) |
| YouTube Data API | Search for videos, channels, and playlists and retrieve their metadata. | API | [Documentation](https://developers.google.com/youtube/v3) |
| Twitch API | Access Twitch platform data through official authenticated endpoints. | API | [Documentation](https://dev.twitch.tv/docs/api/) |

[Back to contents](#contents)

## General OSINT Toolkits

Software collections covering multiple research tasks.

| Tool | Description | Type | Links |
|---|---|---|---|
| E4GL30S1NT | Modular information-gathering toolkit covering usernames, metadata, and network lookups. | Tool | [GitHub](https://github.com/C0MPL3XDEV/E4GL30S1NT) |
| SIGIT | General information-gathering toolkit with multiple reconnaissance modules. | Tool | [GitHub](https://github.com/termuxhackers-id/SIGIT) |

[Back to contents](#contents)

## Search Launchers

Prepare queries and open searches across external sources.

| Tool | Description | Type | Links |
|---|---|---|---|
| The OSINT Vault — Multi-Search Launcher | Prepare queries and launch searches across selected platforms. | Web | [Website](https://theosintvault.io/multi-search-launcher) |

[Back to contents](#contents)

## Business & Company Research

Research companies and the public records associated with them.

| Tool | Description | Type | Links |
|---|---|---|---|
| OpenCorporates API | Search company records and retrieve structured corporate and registry information. | API | [Documentation](https://api.opencorporates.com/documentation/API-Reference) |

[Back to contents](#contents)

## Domains & Infrastructure

Investigate websites, domain relationships, and recorded web activity.

| Tool | Description | Type | Links |
|---|---|---|---|
| Host.io | Retrieve domain information and relationships between websites. | Web · API | [Website](https://host.io/) · [Documentation](https://host.io/docs) |
| urlscan.io | Search existing website scans and inspect recorded requests, page content, and infrastructure. | Web · API | [Website](https://urlscan.io/) · [Documentation](https://urlscan.io/docs/api/) |

[Back to contents](#contents)

## Phone Number Research

Research phone-number metadata, associated accounts, public directory listings, and community reports.

| Tool | Description | Type | Links |
|---|---|---|---|
| PhoneInfoga | Phone-number research framework combining basic metadata with configurable external APIs, directories, and search engines. | CLI · Web · API | [GitHub](https://github.com/sundowndev/phoneinfoga) |
| PhoneNumber-OSINT | Python command-line tool for gathering phone-number information, with setup instructions for Linux and Termux. | CLI | [GitHub](https://github.com/spider863644/PhoneNumber-OSINT) |
| Epieos | Reverse lookup for phone numbers and email addresses to discover associated accounts on supported services. | Web | [Website](https://epieos.com/) |
| 2Chat WhatsApp Checker | Check whether a phone number is associated with a WhatsApp account. | Web · API | [Website](https://2chat.co/tools/whatsapp-checker) |
| Twilio Lookup | Validate phone numbers and retrieve additional metadata, such as line type and carrier, through supported data packages. | API | [Documentation](https://www.twilio.com/docs/lookup/v2-api) |
| Numverify | Validate international phone numbers and retrieve formatting, country, carrier, and line-type information. | API | [Website](https://numverify.com/) |
| Veriphone | Validate and format phone numbers and retrieve country, carrier, and phone-type information. | Web · API | [Website](https://veriphone.io/) |
| Das Telefonbuch — Reverse Lookup | Search German public directory entries by phone number where reverse lookup is permitted. | Web | [Website](https://www.dastelefonbuch.de/R%C3%BCckw%C3%A4rts-Suche) |
| AnyWho | US people-search service with name-based search and reverse phone lookup. | Web | [Website](https://www.anywho.com/) |
| tellows | Look up community ratings and reports about telephone numbers, including reported spam and unwanted calls. | Web | [Website](https://www.tellows.de/) |

[Back to contents](#contents)

## Web Archives

Find historical webpages, preserve web content, and retrieve archived data.

| Tool | Description | Type | Links |
|---|---|---|---|
| Wayback Machine | Browse archived websites and individual pages by URL and capture date. | Web | [Website](https://web.archive.org/) |
| Wayback Machine — Save Page Now | Submit a webpage for capture in the Wayback Machine. | Web | [Website](https://web.archive.org/save/) |
| archive.today | Save webpage snapshots and look up existing captures by URL; also available through archive.ph. | Web | [Website](https://archive.ph/) |
| Ghostarchive | Preserve public webpages as snapshots, including video from supported websites. | Web | [Website](https://ghostarchive.org/) |
| Arquivo.pt | Search archived webpages by text or URL, focusing on Portuguese content with additional international coverage. | Web | [Website](https://arquivo.pt/) |
| ArchiveBox | Open-source, self-hosted software for preserving webpages and managing a searchable archive. | Tool | [Website](https://archivebox.io/) |
| ArchiveBox App | Client for iPhone, iPad, and Mac to submit URLs, browse saved pages, and manage a connected ArchiveBox server's collection. | App | [Website](https://app.archivebox.io/) |
| Go Get Crawl | Find archived URLs and download files from Wayback Machine and Common Crawl, with date and file-type filters; also available as a Go package. | CLI | [GitHub](https://github.com/karust/gogetcrawl) |

### Archive APIs

Query web archives and digital collections programmatically.

| Tool | Description | Type | Links |
|---|---|---|---|
| Wayback Machine APIs | Query captures, check snapshot availability, and filter records through the Availability, CDX, and Memento interfaces. | API | [Documentation](https://archive.org/help/wayback_api.php) |
| Archive-It CDX/C API | Search and filter archived capture records across Archive-It collections. | API | [Documentation](https://support.archive-it.org/hc/en-us/articles/115001790023-Access-Archive-It-s-Wayback-index-with-the-CDX-C-API) |
| Arquivo.pt API | Search archived webpages by text or URL and retrieve capture metadata and preserved version histories. | API | [Documentation](https://github.com/arquivo/pwa-technologies/wiki/Arquivo.pt-API) |
| Trove API | Search collections and retrieve metadata for newspapers, books, photographs, maps, and other materials. | API | [Documentation](https://trove.nla.gov.au/about/create-something/using-api) |
| Library of Congress APIs | Retrieve structured search results, collection information, and metadata for digitized materials. | API | [Documentation](https://www.loc.gov/apis/) |

[Back to contents](#contents)

## Breach Intelligence & Exposure Monitoring

Resources for reviewing your own data-breach exposure and supporting authorized security research.

| Tool | Description | Type | Links |
|---|---|---|---|
| DeHashed | Breach-data search, exposure monitoring, and API access. | Web · API | [Website](https://dehashed.com/) |
| Have I Been Pwned | Email breach checks and exposure notifications. | Web | [Website](https://haveibeenpwned.com/) |
| Snusbase | Searchable breach-data service for investigating exposure records. | Web | [Website](https://snusbase.com/) |
| CheckLeaked | Data-breach search and exposure checks. | Web | [Website](https://checkleaked.cc/) |
| OSINTLeak | Breach intelligence and stealer-log search platform. | Web | [Website](https://osintleak.com/) |
| 0t.rocks | Dataset-search resource also known as Zero Trust Search Engine. | Web | [Website](https://search.0t.rocks/) |
| GhostProject | Breach-data search resource focused on leaked credential exposure. | Web | [Website](https://ghostproject.fr/) |

[Back to contents](#contents)

## Threat Intelligence

Investigate technical indicators and consult threat-research resources.

| Tool | Description | Type | Links |
|---|---|---|---|
| Threat Actor Username Search | Username-search resource focused on threat-actor research. | Web | [Website](https://threatactorusernames.com/) |
| VirusTotal | Retrieve security analysis and reputation information for files, URLs, domains, and IP addresses. | Web · API | [Website](https://www.virustotal.com/) · [Documentation](https://docs.virustotal.com/reference/overview) |

[Back to contents](#contents)

## Telegram-Based Resources

Research interfaces and resources associated with Telegram.

| Tool | Description | Type | Links |
|---|---|---|---|
| EuroNJ OSINT Bot | Telegram bot providing an interface for OSINT queries. | Bot | [Telegram](https://t.me/euronjsearch_bot) |
| People Research Bot | Telegram bot presented as a people-research resource. | Bot | [Telegram](https://t.me/aE_researchBot) |
| BotsArchive API | Look up Telegram bots by username to retrieve their BotsArchive database IDs. | API | [Documentation](https://botsarchive.com/docs.html) |

[Back to contents](#contents)

---

## Research Notes

Expand a topic for practical guidance on searching, interpreting, and documenting results.

<details>
<summary><strong>01 · Search engines and operators</strong></summary>

- Use multiple engines because their indexes and rankings differ.
- Start with a simple query, then add operators gradually.
- Do not insert a space between an operator and its value: use `site:example.com`.
- Operator support and interpretation vary between engines.
- Search-engine date filters do not reliably establish when content was originally published.
- Search snippets may be outdated. Open the source page to confirm context.
- Domain filters narrow indexed results; they do not provide a complete search of a platform.
- Missing results do not establish that content never existed.

</details>

<details>
<summary><strong>02 · Image search workflow</strong></summary>

1. Start with the highest-quality original image available.
2. Create a separate copy and remove screenshot borders or app interface elements.
3. Search using multiple engines.
4. Try the full image and relevant crops.
5. Try a horizontally mirrored version if needed.
6. Search additional photos separately.
7. Open source pages and check the surrounding context.

</details>

<details>
<summary><strong>03 · Image preparation and metadata</strong></summary>

- Always search the original image first.
- Try crops or background removal as additional variants; backgrounds can contain useful matching details.
- AI enhancement can invent details and reduce matching accuracy. Do not treat enhanced details as evidence.
- Metadata may contain camera information and timestamps, but can be missing, modified, or stripped by platforms.
- Social media platforms and messaging apps often strip EXIF metadata or re-encode images. Metadata analysis may therefore provide little information about the original capture.
- Files sent as original documents may retain metadata, depending on the service and settings.
- Missing EXIF data is not evidence of manipulation.
- Preserve the original file and edit copies only.

</details>

<details>
<summary><strong>04 · Interpreting image results</strong></summary>

- No matches do not prove that an image is original or a profile is authentic.
- A reused image does not establish who owns it or controls an account.
- Facial similarity is not proof of identity.
- Publication dates, indexing dates, and capture dates are different.
- The earliest result found is not necessarily the original source.
- Image quality and visual style alone cannot reliably establish a photo's age.
- Pinterest pins and other reposts may lead to intermediate sources rather than the original publication.
- Private content is generally unavailable to public search engines.

</details>

<details>
<summary><strong>05 · Username and account verification</strong></summary>

- Matching usernames do not prove that accounts belong to the same person.
- Availability checks and account-discovery tools can produce false positives and false negatives.
- Confirm results by opening source profiles and reviewing their public context.
- Usernames can change or be reassigned. Record timestamps and platform account IDs where available.
- Distinguish confirmed findings from assumptions and unresolved matches.

</details>

<details>
<summary><strong>06 · Historical records</strong></summary>

- Archive coverage is incomplete. Missing history does not prove that an account or post never existed.
- An observation or indexing date is not necessarily the date a profile changed.
- Historical information may no longer describe the current account holder.
- Record source URLs and access dates when documenting findings.

</details>

<details>
<summary><strong>07 · Web archive research</strong></summary>

- Archives can reveal deleted or changed content only if a relevant capture exists.
- A capture date is not necessarily the publication or modification date.
- Missing snapshots do not prove that a page never existed.
- Login requirements and dynamic content can prevent complete captures, particularly on social media.
- Images, embedded media, and linked pages may be missing or come from different capture dates.
- Check the timestamp and destination URL when navigating between archived pages.
- Record the original URL, archive URL, capture timestamp, and access date.
- Self-hosted archiving preserves content collected by your instance; it does not automatically provide historical captures from before collection began.

</details>

<details>
<summary><strong>08 · Breach data and threat intelligence</strong></summary>

- Breach records may be outdated, duplicated, misattributed, or fabricated.
- Dataset size does not establish accuracy, uniqueness, or coverage.
- A matching record alone does not establish identity or current account ownership.
- A username appearing in a threat-intelligence database does not establish wrongdoing by its current holder.
- Use breach services to assess your own exposure or conduct authorized security research.

</details>

<details>
<summary><strong>09 · APIs and technical context</strong></summary>

- Check authentication requirements, permissions, quotas, and supported endpoints before integrating an API.
- An API provides access to its supported data; it does not automatically expose all platform content.
- Phone-number validation and carrier metadata do not establish the current user's identity.
- Shared hosting, redirects, and similar domain metadata alone do not establish common ownership.
- Record request parameters and retrieval times when documenting API-derived findings. Keep API keys out of reports and repositories.

</details>

<details>
<summary><strong>10 · Repository notes</strong></summary>

- Inclusion is not an endorsement.
- Features, availability, pricing, and API access requirements may change.
- Review privacy practices before uploading images or submitting personal information.
- Keep personal search-result links, credentials, and sensitive material out of this repository.

</details>

[Back to contents](#contents)

## Credits

- [APIs for OSINT — cipher387](https://github.com/cipher387/API-s-for-OSINT): a discovery source for selected API resources in this collection.
- The linked projects and their documentation provide the underlying tools and technical references.

---

<div align="center">
<sub>Discover sources. Verify context. Document findings.</sub>
</div>