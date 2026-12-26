# Wiki Gacha — content, attribution and notices

## Wikipedia text

Article titles, summaries and extracts are fetched from Wikipedia through the
Wikimedia Action API. Wikipedia text is available under the
[Creative Commons Attribution-ShareAlike licence](https://creativecommons.org/licenses/by-sa/4.0/)
and, in some cases, the GNU Free Documentation License. Each card keeps a link to
its source article so readers can inspect the current page, history and licence
information. Cached summaries retain their source link and attribution metadata.

Wiki Gacha is not affiliated with, sponsored by or endorsed by the Wikimedia
Foundation. “Wikipedia” is a trademark of the Wikimedia Foundation and is used only
to identify the source of content.

## Wikimedia Commons images

Card images come from the lead images chosen by Wikipedia for the article and are
resolved through Wikimedia Commons. **Image licences vary per file.** The App reads
Commons `extmetadata` and stores per-card fields including the author/credit,
licence short name, licence URL and file page URL. That credit is visible on the
card before or alongside the image and remains in local storage with the card.

Examples from the demo data used during design QA:

| Card | Image author / credit | Licence |
|---|---|---|
| The Great Wave off Kanagawa | Katsushika Hokusai | Public domain |
| Mount Fuji | Suicasmo | CC BY-SA 4.0 |
| Axolotl | LoKiLeCh | CC BY-SA 3.0 |
| Ada Lovelace | Antoine Claudet | Public domain |
| James Webb Space Telescope | NASA | Public domain |
| The Starry Night | Vincent van Gogh | Public domain |
| Monarch butterfly | Derek Ramsey (Ram-Man) | GFDL 1.2 |
| Rosetta Stone | Hans Hillewaert | CC BY-SA 4.0 |
| Terracotta Army | xiquinhosilva | CC BY 2.0 |
| Katherine Johnson | NASA | Public domain |

The live app reads the current metadata for every image it shows; this table is
only a record of the sample cards used in the design prototypes.

## Wikimedia services

- Wikipedia API: <https://www.mediawiki.org/wiki/API:Main_page>
- Wikimedia API terms: <https://www.mediawiki.org/wiki/Wikimedia_APIs/Terms_of_Use>
- Wikimedia privacy policy: <https://foundation.wikimedia.org/wiki/Policy:Privacy_policy>
- Wikimedia trademark policy: <https://foundation.wikimedia.org/wiki/Policy:Wikimedia_Foundation_Trademark_Policy>
- Wikimedia Developer App Guidelines: <https://foundation.wikimedia.org/wiki/Legal:Wikimedia_Developer_App_Guidelines>

We do not use the Wikipedia puzzle-globe logo or Wikimedia wordmarks in the App,
its icon, screenshots or store listing. “Wikipedia” appears only as a descriptive
reference to the content source.

## App code and design

The Wiki Gacha app source, custom icons, card-frame design, layout and store assets
are original work created for this project unless otherwise noted. Apple, iPhone,
App Store, SwiftUI, SwiftData, StoreKit and Xcode are trademarks of Apple Inc.

Design method and fonts: the App uses system fonts supplied by iOS (including
Apple’s New York and SF families) and does not redistribute font files. Any
third-party fonts embedded in a future release will be added here with their SIL
Open Font Licence notices.

## Changes

Last updated: 26 December 2026.
