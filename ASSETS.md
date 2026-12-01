# Where the images come from

Everything in `assets/img/` is a resized copy. To change one, start from
the source and export it again. Don't edit the web copy.

| file | source | notes |
| --- | --- | --- |
| `cits-hero.webp`, `cits-hero-800.webp` | castles-in-the-sand `icon.png` (1024², the key art without the title) | Cropped to rows 250–890. The crop leaves out the bottom-right corner, which has a generator watermark sparkle |
| `og-image.jpg` | same, rows 200–738 | 1200×630 social preview |
| `cits-02-build.webp`, `cits-04-waves.webp`, `cits-06-hydraulics.webp` | castles-in-the-sand `store/screenshots/android-tablet/*.jpg` | 1200×750, WebP quality 80. Re-derive them whenever that repo re-captures its masters |
| `gh-building_house.png`, `gh-barrow_mouth.png`, `gh-wall_tower.png` | topdown-bw `assets/art/*.png` | Shown pixelated on the Goblin Hunt card, which stays a placeholder until there is real key art |
| `hexmonger-mark.svg` | drawn for this site | Studio mark and favicon |

Fonts: Fraunces and Inter variable woff2, Latin subset, from Fontsource.
Both are under the SIL Open Font License; the license files are in
`assets/fonts/`.

## Blog

| file | source | notes |
| --- | --- | --- |
| `fonts/stix-two-math.woff2` | STIX Two Math, from Fontsource (`@fontsource/stix-two-math` 5.3.0) | SIL OFL (`LICENSE-stix-two.txt`). The whole font, with its MATH table, for the MathML in blog posts. `blog.css` loads it, and browsers only fetch it on a page that has math |

Images and videos in posts live with each post's Markdown in
`blog-editor/posts/<slug>/`; publishing copies the ones a post uses to
`blog/<slug>/`. Edit or replace them there, not in `blog/`.

## Castles in the Sand page

| file | source | notes |
| --- | --- | --- |
| `cits-key-tall*.webp` | castles-in-the-sand `icon.png`, rows 60–900 | Leaves out the watermark in the bottom-right corner |
| `cits-app-icon.webp` | same, cropped square from the castle and child | Also used as the page favicon. The Play Store icon has the watermark, so it isn't used here |
| `cits-03-tide.webp`, `cits-05-result.webp` | `store/screenshots/android-tablet/` | 1200×750, WebP quality 80 |
| `cits-trailer.webp` | The trailer's YouTube thumbnail (`i.ytimg.com/vi/_sMItYFR6MU/maxresdefault.jpg`), a frame of the game | 1280×720, WebP quality 80. The poster shown until the trailer is played. Replace it with the new thumbnail if the trailer changes |
| `cits-og.jpg` | `store/feature_graphic_1024x500.png` on a sand-coloured 1200×630 canvas | Social preview |
| `fonts/lilita-one.ttf` | castles-in-the-sand `fonts/` | The game's own display font (SIL OFL). Served unmodified, because the font's name is reserved and a converted copy would need a new name |

## Cozy Necromancy page

| file | source | notes |
| --- | --- | --- |
| `cn-hero.webp`, `cn-hero-560.webp`, `cn-wood.webp`, `cn-village.webp`, `cn-dialogue.webp`, `cn-chatter.webp`, `cn-moonwell.webp` | The Steam screenshots: [nvoorhies/cute-fantasy](https://github.com/nvoorhies/cute-fantasy) `store/screenshots/desktop/` `03-wood`, `02-village`, `01-dialogue`, `05-chatter`, `06-moonwell` (1920×1080, captured Oct 2 2026 by `scripts/capture_promo.sh` with the procedural blade grass: `a22c178`, and `f76a2b3` for the chatter; `store/steam.md` *The screenshots* has the recipe) | WebP quality 82. `cn-hero` is the page's hero: a 1080² square of `03-wood` from x 510, at 900² and 560². `cn-wood` (the home page's main picture), `cn-dialogue` and `cn-village` are 1400×788: the first two whole frames, the village cut from x 120–1800, y 0–945 to lose some empty sand. `cn-chatter` and `cn-moonwell` are 1.9:1 at 1180×621, so they stand the same height side by side: the full width, from y 20 and y 0. The chatter shot's Driver Kess line is the on-device model's; Georg's reply is his written fallback line. Re-derive these whenever cute-fantasy re-captures its screenshots |
| `cn-trailer.webp` | The trailer's own frame at 1:18 (the ritual circle), the frame YouTube uses as its thumbnail, taken from the 1080p master | 1280×720, WebP quality 80. The poster shown until the trailer is played. Replace it if the trailer changes |
| `cn-og.jpg` | The same `03-wood` screenshot, with cute-fantasy's logotype `store/steam/library_logo.png` laid on it by `tools/promo/steam_art.py` | 1200×630 social preview: x 200–1800, y 240–1080 of the frame (closer in than the Steam capsules, so the necromancer holds up as a small thumbnail), then `_with_logo` at 0.55 of the width along the bottom, as on the header capsule. JPEG quality 88. The game's key art (`icon.png`) is model-generated, so the site uses none of it |

## Tin Coffins page

Everything here is captured from the game by its own harness — [nvoorhies/robot-fps](https://github.com/nvoorhies/robot-fps) `tools/promo/capture.sh` (see that repo's `tools/promo/README.md`) — so a graphics update is a re-capture, not a redraw. The game's art is still in progress, and the page says so; re-derive every file below when that repo re-captures. Last re-captured 2026-10-12 from robot-fps `2261787` (nvoorhies/robot-fps#632, on master `2de1f5b`): the cartouche HUD, the opening force at today's density. The Steam set is seven stills now, so the page's old `salvo` and `smoke` slots took `05-exchange` and `07-wreck`.

| file | source | notes |
| --- | --- | --- |
| `tc-firefight.webp`, `tc-dropship.webp`, `tc-orders.webp`, `tc-exchange.webp`, `tc-arrival.webp`, `tc-wreck.webp` | robot-fps `store/screenshots/desktop/` `01-firefight`, `02-dropship`, `03-orders`, `05-exchange`, `06-arrival`, `07-wreck` (the Steam screenshots) | 1400×788, WebP quality 82. `04-hero` is the page's hero below, so it isn't used twice |
| `tc-hero.webp`, `tc-hero-480.webp` | robot-fps `capture.sh art` frame `04-hero-tall.png` (2160×2880, HUD hidden): the key-art frame the Steam tall capsules are cut from | 4:5 at full width, y 100–2800 (less sky). 880×1100 and 480×600, WebP quality 82 |
| `tc-home-hero.webp`, `tc-home-hero-800.webp` | `capture.sh art` frame `04-hero.png` (3840×2160, HUD hidden) | The home page's hero. 16:10 at full height from x 96, so the firing mech sits right of the copy; 1600×1000 and 800×500, WebP quality 82 |
| `tc-og.jpg` | `capture.sh art` frame `02-dropship.png` with the wordmark, as `tools/promo/steam_art.py` lays it on the capsules | 1200×630 social preview: cut and graded like the header capsule (`_cover` focus 0.5, 0.42, then `_grade`), the wordmark along the bottom at 66% of the width on the header's ink band (`_with_logo`, band 0.42), JPEG quality 88 |
| `tc-wordmark.webp` | robot-fps `store/steam/library_logo.png` (drawn by `tools/promo/brand.py`: Michroma since 2026-10-09) | Cropped to the ink, 1240 wide (1240×175), with alpha, WebP quality 90 |
| `tc-combat-effective.webp` and five more citation badges | robot-fps `store/steam/achievements/large/` (`tools/promo/achievement_icons.py`) | 176×176. The hidden achievement and the act finales are left off — they name the story |
| `fonts/roboto-condensed-bold.woff2` | Roboto Condensed Bold, the page's heading face (robot-fps `store/fonts/`, where it sets the icons' stencil and the trailer's cards) | Latin subset, converted with fontTools. Apache 2.0 (`LICENSE-roboto-condensed.txt`) |

## Tin Coffins press kit

`tin-coffins/press/` is built whole by robot-fps `tools/promo/build_presskit.py`
(`store/presskit/README.md` there): the page from `store/presskit/index.html`;
`img/` as WebP thumbnails (800 wide for stills, 600 for art, 1280 for the trailer
poster, quality 80); and `files/` with the downloads, from robot-fps
`store/screenshots/desktop/`, `japanese/` and `4k/`, `store/presskit/art/`,
`store/steam/` and `store/igdb/cover.png`. The 1080p screenshots, logos, icon and
small capsules are copied as PNG; the 4K stills, key art, cover and library hero are
re-encoded as JPEG at quality 95. `tin-coffins-presskit.zip` holds all of `files/`.
Rebuild there and copy the directory over rather than editing it here. The page
also uses `tc-wordmark.webp` and `tc-og.jpg` from the Tin Coffins page above.

## Cozy Necromancy press kit

`cozy-necromancy/press/` is built whole by cute-fantasy `tools/promo/build_presskit.py`
(`store/presskit/README.md` there), in the same layout as Tin Coffins': the page from
`store/presskit/index.html`; `img/` as WebP thumbnails (800 wide for stills, 600 for
art, quality 80); and `files/` with the downloads, from cute-fantasy
`store/screenshots/desktop/` and `desktop-4k/`, `store/presskit/art/`, `store/steam/`
and `icon.png`. The 1080p screenshots, logos, icon and small capsules are copied as
PNG; the 4K stills (captured at 3840×2160 on Oct 17 2026) and the key art (cut from
the 4K `03-wood` by `tools/promo/steam_art.py press`) are the JPEG masters as they
are; the library hero is re-encoded as JPEG at quality 95.
`cozy-necromancy-presskit.zip` holds all of `files/`. Rebuild there and copy the
directory over rather than editing it here. The icon is the one picture in it that is
model-generated: the kit offers it because it is the game's icon on Steam, and says
so beside it and in its AI statement. The page also uses `cn-trailer.webp` and
`cn-og.jpg` from the Cozy Necromancy page above.

## False Edge page

The game is dungeon-crawl ([nvoorhies/dungeon-crawl](https://github.com/nvoorhies/dungeon-crawl), private: it holds Synty's files, but rendered frames of the game are fine to show). Every picture is one of its Steam screenshots, `steam/store/screenshots/` (1920×1080, rendered in the game by `tools/steam/store_shots.tscn` and `tools/probe/character_screen_shots.tscn`, at `5192e4f9`, 2026-11-19). Re-derive these when that set is re-captured.

| file | source | notes |
| --- | --- | --- |
| `fe-hero.webp`, `fe-hero-960.webp` | `01_skeleton_duel` | The full-bleed hero, the whole frame at 1920 and 960 wide, WebP quality 82 |
| `fe-hud.webp`, `fe-orcs.webp`, `fe-sleep.webp`, `fe-minotaur.webp`, `fe-court.webp`, `fe-aftermath.webp`, `fe-slimes.webp`, `fe-skeletons.webp`, `fe-cleric.webp`, `fe-face.webp` | `02_orc_band_hud`, `03_orc_band`, `04_wizard_sleep`, `05_minotaur`, `06_sunken_court`, `07_aftermath`, `08_wizard_slimes`, `09_skeleton_melee`, `10_creator_cleric`, `11_creator_face` | 1400×788, WebP quality 82 |
| `fe-trailer.webp` | `09_skeleton_melee` at 55% brightness | 1280×720, WebP quality 80. The placeholder behind "Coming soon" until there is a trailer; then the trailer's own thumbnail |
| `fe-og.jpg` | `01_skeleton_duel`, laid out by dungeon-crawl `tools/steam/capsules.py` (`crop_to` focus 0.6, 0.5, `shade`, `title`) at 1200×630 | Social preview, JPEG quality 88. A placeholder like the capsules it copies: replace it with key art and the logo |

`false-edge/press/files/screenshots/` holds the same eleven JPEGs as they are, renamed `false-edge-NN-name.jpg`; `false-edge/press/img/` their 800-wide WebP thumbnails at quality 80. The fonts are the Goblin Hunt page's EB Garamond and the shared Inter.

## Dust Devils page

The game is dust-devils ([nvoorhies/dust-devils](https://github.com/nvoorhies/dust-devils), private: it holds licensed models, but rendered frames of the game are fine to show). Everything is cut from its Steam store media, `store/` (made by `tools/store/make.sh` there, 2026-11-30): the key art and logo are the game's own models posed and rendered in it, never painted. Re-derive these when that set is made again.

| file | source | notes |
| --- | --- | --- |
| `dd-hero.webp`, `dd-hero-960.webp` | `store/art/key_art_3840x2160.png` (the key art without the logo) | The full-bleed hero, 1920 and 960 wide, WebP quality 82 |
| `dd-logo.webp` | `store/art/logo_stack.png` | Trimmed to the ink, 1000 wide with alpha, WebP quality 90. Laid over the hero's sky by the page, not baked in |
| `dd-battle.webp`, `dd-map.webp`, `dd-roof-gun.webp`, `dd-founding.webp`, `dd-technical.webp`, `dd-met.webp`, `dd-raid.webp`, `dd-garage.webp`, `dd-highway.webp`, `dd-gate.webp`, `dd-creator.webp`, `dd-gang.webp` | `store/screenshots/` `01_battle` … `12_gang`, in that order (1920×1080) | 1400×788, WebP quality 82 |
| `dd-banner-build.webp` and four more | `store/about/banner_*.png`, the long description's section banners (1170×110, transparent) | WebP quality 90, with alpha. They are the page's section headings, so each carries its words as alt text |
| `dd-road.webp` | `store/art/page_background.png` (the road and the mesas with nobody on them) | 1438×810, WebP quality 80. Behind the closing section |
| `dd-og.jpg` | `store/art/key_art_logo_3840x2160.png` | Social preview: scaled to 1200 wide and cut to 1200×630 from the middle, JPEG quality 88 |
| `../video/dd-crew.mp4`, `dd-fight.mp4`, `dd-map.mp4` | `store/about/loop_crew.mp4`, `loop_fight.mp4`, `loop_map.mp4`, copied as they are | Silent H.264 loops of 1.5, 2.1 and 0.6 MB, played muted beside the sections. Each has a screenshot as its poster |
| `fonts/kenney-bold.ttf` | dust-devils `store/fonts/Kenney Bold.ttf`, from Kenney's All-in-1 pack | The logo's and banners' letters, for the page's other headings and buttons. CC0 (`LICENSE-kenney-bold.txt`), served unmodified |

## Goblin Hunt page

| file | source | notes |
| --- | --- | --- |
| `gh-village.webp`, `gh-wilds.webp`, `gh-tavern.webp`, `gh-dungeon.webp`, `gh-prologue.webp`, `gh-title.webp` | Captured from the itch.io prototype (hexmonger.itch.io/goblin-hunt) in a headless browser, Sept 2026 | Converted to greyscale and cropped to leave out the arena debug line. Recapture them from a release build before launch |
| `gh-riverbank.gif`, `gh-strike.gif` | Captured from the game itself: [nvoorhies/goblin-hunt](https://github.com/nvoorhies/goblin-hunt) `scripts/capture_gifs.sh` | 480×270, 12 fps. The probes behind them (`tests/visual_riverbank_probe.tscn`, `tests/visual_strike_probe.tscn`) boot the real game on a fixed map seed, so a re-run is the same shot. Re-run that script rather than editing the GIFs |
| `gh-og.jpg` | A 1200×630 render of the page's title leaf | Re-render if the title page changes |
| `fonts/fell-sc.woff2`, `fonts/fell-italic.woff2` | IM Fell English (SC and italic), from Fontsource | SIL OFL |
| `fonts/garamond*.woff2` | EB Garamond variable, from Fontsource | SIL OFL |
