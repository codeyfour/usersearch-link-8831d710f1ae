# OSINT Toolkit

A curated collection of OSINT tools, resources, and techniques for open-source research and verification.

## Contents

- [Search Engines](#search-engines)
- [Google Dorking & Search Operators](#google-dorking--search-operators)
- [Reverse Image Search](#reverse-image-search)
- [Anime and Illustrations](#anime-and-illustrations)
- [Face Search](#face-search)
- [Stock Images and Visual Discovery](#stock-images-and-visual-discovery)
- [Additional Resources](#additional-resources)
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
| Google | General web search with advanced search operators. | [Website](https://www.google.com/) |
| Bing | Alternative web search with advanced search keywords. | [Website](https://www.bing.com/) |
| Brave Search | Web search using an independent search index. | [Website](https://search.brave.com/) |
| DuckDuckGo | Privacy-focused general web search. | [Website](https://duckduckgo.com/) |
| Yandex | Additional search engine for comparing results across providers. | [Website](https://yandex.com/) |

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

| Resource | Link |
|---|---|
| Google — Refine Searches | [Documentation](https://support.google.com/websearch/answer/2466433?hl=en) |
| Google — Advanced Search | [Website](https://www.google.com/advanced_search) |
| Bing — Advanced Search Keywords | [Documentation](https://support.microsoft.com/en-us/bing/advanced-search-keywords) |

## Reverse Image Search

| Tool | Description | Link |
|---|---|---|
| Google Lens | Visual search for objects, similar images, and related webpages. | [Website](https://lens.google/) |
| Bing Visual Search | Image-based search and visually similar results. | [Website](https://www.bing.com/visualsearch) |
| Yandex Images | Reverse image search and similar images. | [Website](https://yandex.com/images/) |
| Baidu Images | Image search engine with a Chinese interface. | [Website](https://image.baidu.com/) |
| TinEye | Search for image copies and modified versions. | [Website](https://tineye.com/) |
| Copyseeker | Search for image sources and appearances online. | [Website](https://copyseeker.net/) |
| Lenso.ai | Search for image copies using the “Duplicates” category. | [Website](https://lenso.ai/) |
| PicDetective | Reverse image search. | [Website](https://picdetective.com/) |

## Anime and Illustrations

| Tool | Description | Link |
|---|---|---|
| SauceNAO | Source search for artwork, anime, and manga images. | [Website](https://saucenao.com/) |

## Face Search

These services search by facial similarity rather than only matching copies of a complete image. Listed for reference and checking your own image exposure.

| Tool | Link |
|---|---|
| PimEyes | [Website](https://pimeyes.com/) |
| EyeMatch | [Website](https://eyematch.ai/) |
| FaceCheck.ID | [Website](https://facecheck.id/) |
| FaceOnLive — Hugging Face Space | [Hugging Face](https://huggingface.co/spaces/FaceOnLive/Face-Search-Online) |
| Search4Faces | [Website](https://search4faces.com/en/) |

## Stock Images and Visual Discovery

| Tool | Description | Link |
|---|---|---|
| Everypixel | Search engine for stock photography and illustrations across multiple sources. | [Website](https://www.everypixel.com/) |
| Pinterest | Visual discovery platform for finding images and related ideas. Results may be reposts rather than original sources. | [Website](https://www.pinterest.com/) |

## Additional Resources

| Tool | Link |
|---|---|
| SurfFace | [Website](https://surfface.com/) |
| Reversly | [Website](https://reversly.ai/) |
| FaceSeek | [Website](https://faceseek.online/) |

## EXIF & Metadata

| Tool | Description | Link |
|---|---|---|
| exif.tools | Online viewer for EXIF and other file metadata. | [Website](https://exif.tools/) |
| ExifHub | Browser-based photo metadata viewer; according to the provider, images are processed locally without server uploads. | [Website](https://exifhub.com/exif-viewer/) |
| ExifTool | Local command-line tool for reading metadata from images, videos, documents, and other files. | [Website](https://exiftool.org/) |

## Usernames & Profiles

| Tool | Description | Link |
|---|---|---|
| Sherlock | Search for accounts by username across multiple websites. | [GitHub](https://github.com/sherlock-project/sherlock) |
| Maigret | Username-based profile discovery, public profile information collection, and reporting. | [GitHub](https://github.com/soxoj/maigret) |
| Blackbird | Search for accounts by username and email across supported platforms. | [GitHub](https://github.com/antoniaci/blackbird) |
| Investigo | Find usernames and download available account data across supported social platforms. | [GitHub](https://github.com/tdh8316/Investigo) |
| Linkook | Discover linked social accounts and associated public information from a username. | [GitHub](https://github.com/JackJuly/linkook) |
| AnalyzeID Username Checker | Check username availability across supported social media sites. | [Website](https://analyzeid.com/username/) |
| Aliens_eye | — | [GitHub](https://github.com/BLINKING-IDIOT/Aliens_eye) |
| Stalkie | — | [GitHub](https://github.com/ashendilantha/stalkie) |
| YouTube Handles Fuzz | — | [GitHub](https://github.com/mariosantella/youtube-handles-fuzz) |

## Social Media & Account History

| Tool | Description | Link |
|---|---|---|
| memory.lol | Historical Twitter/X username lookup based on public archives. | [Documentation](https://github.com/travisbrown/memory.lol) |
| lolarchiver — Twitter | Historical Twitter/X profile information, including usernames, display names, and bios. | [Website](https://twitter.lolarchiver.com/) |
| ShareTrace | Analyze supported share links for exposed account identifiers and metadata. | [GitHub](https://github.com/hondling/sharetrace) |
| Rosint | — | [Website](https://www.rosint.dev/) |

## General OSINT Toolkits

| Tool | Description | Link |
|---|---|---|
| E4GL30S1NT | Modular information-gathering toolkit covering usernames, metadata, and network lookups. | [GitHub](https://github.com/C0MPL3XDEV/E4GL30S1NT) |
| SIGIT | General information-gathering toolkit with multiple reconnaissance modules. | [GitHub](https://github.com/termuxhackers-id/SIGIT) |

## Search Launchers

| Tool | Description | Link |
|---|---|---|
| The OSINT Vault — Multi-Search Launcher | Prepare queries and launch searches across selected platforms. | [Website](https://theosintvault.io/multi-search-launcher) |

## Breach Intelligence & Exposure Monitoring

Resources for reviewing data-breach exposure and supporting authorized security research.

| Tool | Description | Link |
|---|---|---|
| DeHashed | Breach-data search, exposure monitoring, and API access. | [Website](https://dehashed.com/) |
| Have I Been Pwned | Email breach checks and exposure notifications. | [Website](https://haveibeenpwned.com/) |
| Snusbase | Data-breach search service. | [Website](https://snusbase.com/) |
| CheckLeaked | Data-breach search and exposure checks. | [Website](https://checkleaked.cc/) |
| OSINTLeak | Breach intelligence and stealer-log search platform. | [Website](https://osintleak.com/) |
| 0t.rocks | — | [Website](https://search.0t.rocks/) |
| GhostProject | — | [Website](https://ghostproject.fr/) |

## Threat Intelligence

| Tool | Description | Link |
|---|---|---|
| Threat Actor Username Search | Username-search resource focused on threat-actor research. | [Website](https://threatactorusernames.com/) |

## Telegram-Based Resources

| Tool | Link |
|---|---|
| EuroNJ OSINT Bot | [Telegram](https://t.me/euronjsearch_bot) |
| People Research Bot | [Telegram](https://t.me/aE_researchBot) |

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
- Distinguish provider claims, third-party reports, and independent testing.
- Features, availability, and pricing may change.
- Review privacy practices before uploading files or submitting queries.
- Keep personal search-result links and sensitive material out of this repository.