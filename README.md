# in good hue.

*Rediscover your photography through colour, light and visual connections.*

A browser-based application for exploring photographic archives through colour, light and visual relationships, without changing how the original files are organised.

All processing takes place locally in the browser.

[The experience](#the-experience) · [Research](#research) · [How it works](#how-it-works) · [Privacy](#privacy)

## The idea

Photographs taken years apart, in different places and for different reasons, can have a surprising amount in common. A photograph of a building might share its palette with a still life, or a coastal landscape might have the same tonal qualities as an interior.

These relationships are not always apparent when browsing photographs by folder or date.

I wanted to explore whether colour and light could offer another way of navigating a photographic archive, and whether that could be useful when looking for visual references, developing palettes or revisiting an existing body of work.

## The experience

| | |
|---|---|
| ![Affinity map](docs/screenshots/affinity-map.jpg) | ![Colour wheel](docs/screenshots/colour.jpg) |
| ![Light](docs/screenshots/light.jpg) | ![Affinity matches](docs/screenshots/affinity.jpg) |

**Colour** places photographs on a wheel according to their leading colour. Selecting a hue range leaves matching photographs in colour while the rest turn monochrome. A photograph containing a particular blue can be found even when blue is not its dominant colour.

**Light** arranges photographs by brightness and contrast, using photographic zones as a tonal scale.

**Affinity** maps photographs according to their measured closeness in colour and light. Select a photograph to explore its nearest matches, or introduce a reference image to find photographs with comparable qualities within your collection.

**Archive** and **Time** provide familiar ways of browsing through folders and chronology.

Filters carry across views, so a selection made in Colour can also be explored in Light or Affinity.

![Photograph viewer](docs/screenshots/viewer.jpg)

Opening a photograph reveals its palette, tonal characteristics and date information. Hovering over a colour in the palette highlights where it appears within the photograph.

*Screenshots from the built-in sample of 160 openly licensed photographs.*

## Research

How closely do measurable properties of a photograph correspond to what we perceive?

Is the largest area of colour necessarily the colour we associate with an image? Can brightness be measured in a way that reflects how we see it? Does a numerical distance between two photographs tell us anything useful about how alike they look?

These questions were investigated through controlled experiments with synthetic images, measurements of 211 licensed photographs and a perceptual pilot study consisting of 112 blind judgement tasks.

I completed the judgement tasks myself. The study was intended to guide design decisions, rather than establish general conclusions about human perception.

### From research to design

| Observation | Design decision |
|---|---|
| Assigning a single colour label to a photograph proved unreliable in the perceptual study. | Colour search includes secondary colours, with vivid colours counted even when they occupy a relatively small area. |
| Measured brightness corresponded closely with my own ordering of photographs from dark to light, with a mean rank correlation of 0.89 across three tasks. | Brightness is represented using photographic zones. |
| The closest match identified by the algorithm was preferred in 19 of 30 blind comparisons. The result was inconclusive. | Affinity describes closeness in colour and light, without making claims about subject matter or aesthetic similarity. |
| In a simulated collection of 10,000 photographs, regional maps preserved 45% of computational nearest neighbours, compared with 25% in a single map. | Large collections are mapped in regions, while individual nearest matches are calculated using exact distances. |
| Rendering 5,000 photographs as individual page elements caused the browser to freeze during an early test. | Larger collections use a combination of individual image elements and canvas rendering. |

### Performance

| Test | Result |
|---|---|
| Indexing 24 MP JPEGs with synthetic content | 25 photographs/s |
| Scrolling 5,000 synthetic archive records | 120 fps |
| Browsing 10,000 synthetic archive records | Longest recorded frame: 210 ms |
| Automated 30-minute session, 611 actions | 1 MB JavaScript heap growth; no errors |

Measured in Chrome on a Windows on Arm laptop (Snapdragon X Plus, 16 GB RAM); the speed and rendering tests with the laptop connected to power. The memory test used 1,500 synthetic records and measured JavaScript heap growth, not total browser or graphics memory.

## How it works

The application is written in HTML, CSS and JavaScript, without frameworks or runtime dependencies.

Background workers analyse each photograph, extracting a weighted colour palette in the OKLab colour space and measuring brightness and contrast in photographic stops. These measurements determine how photographs are positioned, filtered and related to one another.

Thumbnails and measurements are stored in IndexedDB, allowing previously indexed collections to reopen without reprocessing unchanged photographs.

A combination of DOM and Canvas 2D rendering keeps larger archives explorable.

## Privacy

- Photographs are processed entirely within the browser and are never uploaded.
- Files are opened read-only and are never modified, moved, renamed or deleted.
- There are no accounts, analytics or third-party network requests.
- Measurements and thumbnails remain in local browser storage. When a folder is removed, they are deleted once its Undo period has passed.

## Status

Version 1.0.0, tested in Chrome and Edge on Windows.

The application supports JPEG, PNG, WebP and BMP. Other browsers and operating systems remain untested. Transitions become less smooth in collections exceeding approximately 10,000 photographs.

Colour labels are approximate, and Affinity measures colour and tonal proximity rather than subject matter or aesthetic quality.

This repository documents the project. The source code is private, and the application is not yet publicly hosted.

## What's next

The next phase will explore photographic curation and sequencing. Photographs that are close in colour and light do not necessarily work well together, so it will look at the role of colour, composition, contrast and subject matter in bringing a selection together, and at how the order of photographs changes the way that selection is read.

The aim is to investigate how computational methods might assist that process while leaving the creative decisions with the photographer.

## Credits

Concept, design, research and development: Lucia Salvati.

Typeface: [Host Grotesk](https://github.com/Element-Type/HostGrotesk) by Element Type, SIL Open Font License 1.1.

Sample photographs are sourced from the Library of Congress, the U.S. National Archives, Helsinki City Museum, the Finnish Heritage Agency and Wikimedia Commons, under public-domain, CC0 or CC BY terms.

Individual photographic credits and licensing information are available in [CREDITS.md](CREDITS.md).

© 2026 Lucia Salvati. All rights reserved. Third-party materials retain their respective licences. See [LICENSE](LICENSE).
