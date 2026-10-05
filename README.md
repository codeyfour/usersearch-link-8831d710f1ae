# OSINT Toolkit

A curated collection of OSINT tools, resources, and techniques for open-source research and verification.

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
- [Breach Intelligence & Exposure Monitoring](#breach-intelligence--exposure-monitoring)
- [Threat Intelligence](#threat-intelligence)
- [Telegram-Based Resources](#telegram-based-resources)
- [Research Notes](#research-notes)

## Search Engines

| Tool | Description | Link |
|---|---|---|
| Google | General web search with operators for filtering by phrase, domain, file type, and date. | [Website](https://www.google.com/) |
| Bing | General web search with advanced search keywords and filters. | [Website](https://www.bing.com/) |
| Brave Search | Web search using an independent search index. | [Website](https://search.brave.com/) |
| DuckDuckGo | Privacy-focused search engine for general web research. | [Website](https://duckduckgo.com/) |
| Yandex | General web search for finding additional sources and comparing results across providers. | [Website](https://yandex.com/) |

## Google Dorking & Search Operators

Use search operators to narrow results by phrase, website, file type, or date.

| Operator | Purpose | Example |
|---|---|---|
| `"phrase"` | Search for an exact phrase. | `"Alex Example"` |
| `site:` | Restrict results to a website or domain. | `site:github.com "examplehandle"` |
| `-` | Exclude a term or website. | `"Alex Example" -site:pinterest.com` |
| `filetype:` | Restrict results to a file format. | `"Alex Example" conference filetype:pdf` |
| `after:` | Filter by Google's associated page date after a specified date. | `"examplehandle" after:2024-01-01` |
| `before:` | Filter by Google's associated page date before a specified date. | `"examplehandle" before:2025-01-01` |

### Example Queries

- `"examplehandle"`
- `"Alex Example" "conference"`
- `site:github.com "examplehandle"`
- `site:reddit.com "examplehandle"`
- `site:youtube.com "@examplehandle"`
- `"distinctive sentence from a public bio"`
- `"Alex Example" filetype:pdf`
- `"examplehandle" after:2024-01-01 before:2025-01-01`

### References

| Resource | Description | Link |
|---|---|---|
| Google — Refine Searches | Official guidance on search operators and result filtering. | [Documentation](https://support.google.com/websearch/answer/2466433?hl=en) |
| Google — Advanced Search | Form-based interface for combining search restrictions. | [Website](https://www.google.com/advanced_search) |
| Bing — Advanced Search Keywords | Official reference for Bing's advanced search keywords. | [Documentation](https://support.microsoft.com/en-us/bing/advanced-search-keywords) |

## Reverse Image Search

| Tool | Description | Link |
|---|---|---|
| Google Lens | Visual search for objects, similar images, and related webpages. | [Website](https://lens.google/) |
| Bing Visual Search | Image-based search for visually similar images and related content. | [Website](https://www.bing.com/visualsearch) |
| Yandex Images | Reverse image search and similar-image discovery. | [Website](https://yandex.com/images/) |
| Baidu Images | Image search engine with image-upload search and a Chinese interface. | [Website](https://image.baidu.com/) |
| TinEye | Search for copies of an image, including modified versions. | [Website](https://tineye.com/) |
| Copyseeker | Reverse image search for locating image sources and appearances online. | [Website](https://copyseeker.net/) |
| Lenso.ai | Image search with a “Duplicates” category for finding copies of a photograph or image. | [Website](https://lenso.ai/) |
| PicDetective | Reverse image search for locating matching images online. | [Website](https://picdetective.com/) |
| Reversly | Reverse image search service using an uploaded image as the search input. | [Website](https://reversly.ai/) |

## Anime and Illustrations

| Tool | Description | Link |
|---|---|---|
| SauceNAO | Source search for artwork, anime, manga, and related imagery. | [Website](https://saucenao.com/) |

## Face Search

Services that search by facial similarity rather than only matching copies of a complete image. Listed for reference and reviewing your own image exposure.

| Tool | Description | Link |
|---|---|---|
| PimEyes | Face-based image search for finding online photographs with similar facial features. | [Website](https://pimeyes.com/) |
| EyeMatch | Face-search service for locating visually matching photographs online. | [Website](https://eyematch.ai/) |
| FaceCheck.ID | Facial-similarity search with links to indexed image sources. | [Website](https://facecheck.id/) |
| FaceOnLive — Hugging Face Space | Hosted interface for FaceOnLive's reverse face-search service. | [Hugging Face](https://huggingface.co/spaces/FaceOnLive/Face-Search-Online) |
| Search4Faces | Face search across selectable collections of profile photographs and avatars. | [Website](https://search4faces.com/en/) |
| SurfFace | Face-search service combining its own index with external image-search sources. | [Website](https://surfface.com/) |
| FaceSeek | Reverse face-search service using uploaded photographs. | [Website](https://faceseek.online/) |

## Stock Images and Visual Discovery

| Tool | Description | Link |
|---|---|---|
| Everypixel | Search engine for stock photography and illustrations across multiple sources. | [Website](https://www.everypixel.com/) |
| Pinterest | Visual discovery platform for finding images, related ideas, and linked source pages. | [Website](https://www.pinterest.com/) |

## EXIF & Metadata

| Tool | Description | Link |
|---|---|---|
| exif.tools | Online viewer for EXIF and other metadata embedded in images and files. | [Website](https://exif.tools/) |
| ExifHub | Browser-based photo metadata viewer with local processing according to the provider. | [Website](https://exifhub.com/exif-viewer/) |
| ExifTool | Local command-line application for reading metadata from images, videos, documents, and other files. | [Website](https://exiftool.org/) |

## Usernames & Profiles

| Tool | Description | Link |
|---|---|---|
| Sherlock | Search for accounts by username across multiple websites. | [GitHub](https://github.com/sherlock-project/sherlock) |
| Maigret | Username-based profile discovery, public profile information collection, and reporting. | [GitHub](https://github.com/soxoj/maigret) |
| Blackbird | Search for accounts by username and email across supported platforms. | [GitHub](https://github.com/antoniaci/blackbird) |
| Investigo | Find usernames and download available account data across supported social platforms. | [GitHub](https://github.com/tdh8316/Investigo) |
| Linkook | Discover linked social accounts and associated public information from a username. | [GitHub](https://github.com/JackJuly/linkook) |
| AnalyzeID Username Checker | Check username availability across supported social media sites. | [Website](https://analyzeid.com/username/) |
| Aliens_eye | Username-search tool for discovering accounts across social platforms. | [GitHub](https://github.com/BLINKING-IDIOT/Aliens_eye) |
| Stalkie | Go-based username-research tool with confidence scoring and structured result exports. | [GitHub](https://github.com/ashendilantha/stalkie) |
| YouTube Handles Fuzz | Tool for checking YouTube handle candidates to discover matching channels. | [GitHub](https://github.com/mariosantella/youtube-handles-fuzz) |

## Social Media & Account History

| Tool | Description | Link |
|---|---|---|
| memory.lol | Historical Twitter/X username lookup based on public archives. | [Documentation](https://github.com/travisbrown/memory.lol) |
| lolarchiver — Twitter | Historical Twitter/X profile information, including usernames, display names, and bios. | [Website](https://twitter.lolarchiver.com/) |
| ShareTrace | Analyze supported share links for exposed account identifiers and metadata. | [GitHub](https://github.com/hondling/sharetrace) |
| Rosint | Reddit research service focused on post and comment history, including archived deleted content. | [Website](https://www.rosint.dev/) |

## General OSINT Toolkits

| Tool | Description | Link |
|---|---|---|
| E4GL30S1NT | Modular information-gathering toolkit covering usernames, metadata, and network lookups. | [GitHub](https://github.com/C0MPL3XDEV/E4GL30S1NT) |
| SIGIT | General information-gathering toolkit combining multiple reconnaissance modules. | [GitHub](https://github.com/termuxhackers-id/SIGIT) |

## Search Launchers

| Tool | Description | Link |
|---|---|---|
| The OSINT Vault — Multi-Search Launcher | Prepare queries and launch searches across selected platforms from a single interface. | [Website](https://theosintvault.io/multi-search-launcher) |

## Breach Intelligence & Exposure Monitoring

Resources for reviewing data-breach exposure and supporting authorized security research.

| Tool | Description | Link |
|---|---|---|
| DeHashed | Breach-data search, exposure monitoring, and API access. | [Website](https://dehashed.com/) |
| Have I Been Pwned | Email breach checks and notifications about newly recorded exposure. | [Website](https://haveibeenpwned.com/) |
| Snusbase | Search service for records from data breaches. | [Website](https://snusbase.com/) |
| CheckLeaked | Data-breach search and exposure-checking service. | [Website](https://checkleaked.cc/) |
| OSINTLeak | Breach-intelligence platform with breach-data and stealer-log search. | [Website](https://osintleak.com/) |
| 0t.rocks | Dataset-search service associated with the Zero Trust Search Engine project. | [Website](https://search.0t.rocks/) |
| GhostProject | Search resource associated with leaked datasets and credential-exposure research. | [Website](https://ghostproject.fr/) |

## Threat Intelligence

| Tool | Description | Link |
|---|---|---|
| Threat Actor Username Search | Specialized username-search resource focused on threat-actor research. | [Website](https://threatactorusernames.com/) |

## Telegram-Based Resources

| Tool | Description | Link |
|---|---|---|
| EuroNJ OSINT Bot | Telegram-based resource listed for OSINT research queries. | [Telegram](https://t.me/euronjsearch_bot) |
| People Research Bot | Telegram-based resource listed for people-research queries. | [Telegram](https://t.me/aE_researchBot) |

## Research Notes

### Search Engines and Operators

- Compare results across multiple search engines.
- Start with a simple query and add restrictions gradually.
- Do not insert a space after operators such as `site:` or `filetype:`.
- Operator support and behavior differ between search engines.
- Date filters are not proof of an original publication or capture date.
- Search engines do not index every public page.
- Confirm findings on the source page; snippets may be outdated.

### Image Search Workflow

1. Start with the highest-quality image available and search the original first.
2. Remove screenshot borders and app interface elements in a separate copy.
3. Search using multiple engines.
4. Try the full image and relevant crops.
5. Try a horizontally mirrored version if needed.
6. Search additional photos separately.
7. Open source pages and check the surrounding context.

### Image Preparation and Metadata

- Preserve the original file and edit copies only.
- Try crops or background removal as additional variants; backgrounds can contain useful matching details.
- AI enhancement can invent details and reduce matching accuracy. Do not treat enhanced details as evidence.
- Metadata may contain camera information and timestamps, but can be missing, modified, or stripped by platforms.
- Social media platforms and messaging apps often strip EXIF metadata or re-encode images. Metadata analysis may therefore provide little information about the original capture.
- Files sent as original documents may retain metadata, depending on the service and settings.
- Missing EXIF data is not evidence of manipulation.

### Interpreting Image Results

- No matches do not prove that an image is original or a profile is authentic.
- A reused image does not establish who owns it or controls an account.
- Facial similarity is not proof of identity.
- Publication dates, indexing dates, and capture dates are different.
- The earliest result found is not necessarily the original source.
- Image quality and visual style alone cannot reliably establish a photo’s age.
- Pinterest pins and other reposts are not necessarily original sources.
- Private content is generally unavailable to public search engines.
- Domain filters narrow indexed results; they do not provide a complete search of the target platform.

### Username & Account Verification

- Matching usernames do not prove that accounts belong to the same person.
- Availability checks and account-discovery tools can produce false positives and false negatives.
- Confirm results by opening source profiles and reviewing their public context.
- Usernames can change or be reassigned. Record timestamps and platform account IDs where available.
- Distinguish confirmed findings from assumptions and unresolved matches.

### Historical Records

- Archive coverage is incomplete. Missing history does not prove that an account or post never existed.
- An observation or indexing date is not necessarily the date a profile changed.
- Historical information may no longer describe the current account holder.
- Record source URLs and access dates when documenting findings.

### Breach Data & Threat Intelligence

- Breach records may be outdated, duplicated, misattributed, or fabricated.
- Dataset size does not establish accuracy, uniqueness, or coverage.
- A matching record alone does not establish identity or current account ownership.
- A username appearing in a threat-intelligence database does not establish wrongdoing by its current holder.
- Use breach services to assess your own exposure or conduct authorized security research.

### Repository Notes

- Inclusion is not an endorsement.
- Features, availability, and pricing may change.
- Review privacy practices before uploading files or submitting queries.
- Keep personal search-result links and sensitive material out of this repository.