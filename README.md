# OSINT Toolkit

A curated collection of OSINT tools, resources, and techniques for open-source research and verification.

## Contents

- [Reverse Image Search](#reverse-image-search)
- [Anime and Illustrations](#anime-and-illustrations)
- [Face Search](#face-search)
- [Stock Images and Visual Discovery](#stock-images-and-visual-discovery)
- [Additional Resources](#additional-resources)
- [EXIF & Metadata](#exif--metadata)
- [Research Notes](#research-notes)

## Reverse Image Search

| Tool | Description | Link |
|---|---|---|
| Google Lens | Visual search for objects, similar images, and related webpages. | [Website](https://lens.google/) |
| Bing Visual Search | Image-based search and visually similar results. | [Website](https://www.bing.com/visualsearch) |
| Yandex Images | Reverse image search and similar images. | [Website](https://yandex.com/images/) |
| Baidu Images | Additional image search engine with a Chinese interface. | [Website](https://image.baidu.com/) |
| TinEye | Search for image copies and modified versions. | [Website](https://tineye.com/) |
| Copyseeker | Search for image sources and appearances online. | [Website](https://copyseeker.net/) |
| Lenso.ai | Search for image copies using the “Duplicates” category. | [Website](https://lenso.ai/) |
| PicDetective | Reverse image search; reportedly useful for exact matches. Not independently tested. | [Website](https://picdetective.com/) |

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
| FaceOnLive — Hugging Face Space | [Website](https://huggingface.co/spaces/FaceOnLive/Face-Search-Online) |
| Search4Faces | [Website](https://search4faces.com/en/) |

## Stock Images and Visual Discovery

| Tool | Description | Link |
|---|---|---|
| Everypixel | Search engine for stock photography and illustrations across multiple sources. | [Website](https://www.everypixel.com/) |
| Pinterest | Visual discovery platform for finding images and related ideas. Results may be reposts rather than original sources. | [Website](https://www.pinterest.com/) |

## Additional Resources

Collected for later evaluation. Functionality and availability have not yet been independently verified.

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

## Research Notes

### Image Search Workflow

1. Start with the highest-quality image available.
2. Remove screenshot borders and app interface elements.
3. Search using multiple engines.
4. Try the full image and relevant crops.
5. Try a horizontally mirrored version if needed.
6. Search additional photos separately.
7. Open source pages and check the surrounding context.

### Image Preparation and Metadata

- Always search the original image first.
- Try crops or background removal as additional variants; backgrounds can contain useful matching details.
- AI enhancement can invent details and reduce matching accuracy. Do not treat enhanced details as evidence.
- Metadata may contain camera information and timestamps, but can be missing, modified, or stripped by platforms.
- Social media platforms and messaging apps often strip EXIF metadata or re-encode images. Metadata analysis may therefore provide little information about the original capture. Files sent as original documents may retain metadata, depending on the service and settings. Missing EXIF data is not evidence of manipulation.
- Preserve the original file and edit copies only.

### Interpreting Results

- No matches do not prove that an image is original or a profile is authentic.
- A reused image does not establish who owns it or controls an account.
- Facial similarity is not proof of identity.
- Publication dates, indexing dates, and capture dates are different.
- The earliest result found is not necessarily the original source.
- Image quality and visual style alone cannot reliably establish a photo’s age.
- Private content is generally unavailable to public search engines.
- Domain filters narrow indexed results; they do not provide a complete search of the target platform.


### Repository Notes

- Inclusion is not an endorsement.
- Distinguish provider claims, third-party reports, and independent testing.
- Features, availability, and pricing may change.
- Review privacy practices before uploading images.
- Keep personal search-result links and sensitive material out of this repository.
