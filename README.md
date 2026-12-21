# SciDash

[Open SciDash](https://phuongbigbig.github.io/scidash/) · [Run locally](#run-locally) · [Customize the dashboard](#customize-the-dashboard) · [Troubleshooting](#troubleshooting)

SciDash is a personal browser homepage for following scientific publications alongside local weather, air quality, radar, markets, and notes. The default dashboard focuses on Hanoi, genetics, and computational biology. You can change the layout and sources directly in your browser.

The application runs as a static website. It needs no account, build step, database, or application server. Live widgets contact external providers from the browser. Your layout and notes stay in that browser unless you export them or enable file sync.

## Get started

1. Open the [live dashboard](https://phuongbigbig.github.io/scidash/). Bookmark it or set it as your browser's startup page.
2. Select the gear on a weather tile to choose a city. Configure the forecast, air quality, and radar separately.
3. Select **Add tile** to add a feed or note. Drag tiles to reorder them and use the lower-right resize control to change their size.
4. Open **Preferences** to adjust the clock, background, article density, and refresh interval.
5. Before moving to another browser or clearing site data, choose **Preferences → Data → Private backup with notes**.

## Run locally

Clone the repository and serve its root with Python 3.

```sh
git clone https://github.com/phuongbigbig/scidash.git
cd scidash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/). Press **Ctrl+C** in the terminal to stop the server.

Use a local HTTP server when testing changes to the default configuration. Opening the HTML directly with a `file://` URL can prevent the browser from fetching the adjacent JSON file. The built-in defaults can make that failure easy to miss.

| File | Purpose |
| --- | --- |
| [index.html](./index.html) | Interface, styles, JavaScript, embedded map data, fallback layout, and dated market snapshots |
| [default-config.json](./default-config.json) | Public layout and preferences loaded on first visit or when restoring site defaults |

## Customize the dashboard

The supplied layout has a floating clock, three section headings, and 15 tiles. On narrower screens the grid changes from four columns to two, then one.

| Area | What you can change |
| --- | --- |
| Header and clock | Click the title to rename it. Pick a digital, minimal, or analog clock, font, color, and animation in **Preferences**. The clock follows the device's local time. |
| Weather and forecast | Choose cities independently. Switch between wttr.in and Open-Meteo under **Weather Source**. Forecast intervals depend on the provider. |
| Air quality | Enter a city for modeled US AQI or configure IQAir using your own key. |
| Radar | Set latitude, longitude, label, and zoom level 1–7. Pause playback or scrub through the available frames. Location detection is optional. |
| Gold | Switch the historical chart between 1 day, 1 week, 1 month, 1 quarter, and 1 year. |
| Crypto | Select currencies with the tile's gear. The default list contains 11 assets. |
| Notes | Type directly in a note. The toolbar supports bold, italic, underline, font sizing, and clearing formatting. |
| Journals | Edit a feed's title, URL, website link, article limit, paper theme, and bookmark color. |

**Refresh** updates data across the dashboard. The circular arrow on an individual tile refreshes that tile. Automatic refresh can be off or run every 5, 10, or 30 minutes. The supplied configuration uses 30 minutes. Weather requests may reuse data for up to 10 minutes.

To recover a removed tile, open **Add tile → Restore removed tiles**. Available sizes are single, wide, tall, and large. Gold and crypto each use one shared set of preferences.

### Add a scientific feed

The default subscriptions are TinhTe, Phys.org Biology, RNASeq Blog, Nature Computational Biology and Bioinformatics, Nature Genetics, PLOS Genetics, Trends in Genetics, and Science.

1. Choose **Add tile → Journal feed (custom RSS)**.
2. Enter a name and a public RSS or Atom URL. For example, use `https://www.nature.com/ng.rss` for Nature Genetics.
3. Optionally provide the journal's homepage for the **Browse all** link.
4. Save the tile. Use its edit control to adjust the number of headlines and appearance.

Use the feed URL rather than the journal's ordinary homepage. **Only add public feeds.** A fallback service may receive the full URL, including query parameters. Avoid private subscriptions, signed links, and URLs containing credentials.

## Where the data comes from

| Widget | Sources and fallback behavior |
| --- | --- |
| Weather | [wttr.in](https://wttr.in/) and [Open-Meteo](https://open-meteo.com/). The 12-hour forecast can try the alternate provider. |
| Air quality | [Open-Meteo and CAMS](https://open-meteo.com/en/docs/air-quality-api) provide modeled AQI without a key. [IQAir](https://www.iqair.com/dashboard/api) is optional. If IQAir fails, look for the modeled AQI label. |
| Radar | The background is drawn locally from embedded [Natural Earth](https://www.naturalearthdata.com/) geography. [RainViewer](https://www.rainviewer.com/api/weather-maps-api.html) supplies recent precipitation frames. Map detail is greatest around Vietnam. |
| Gold | [Gold API](https://gold-api.com/) supplies the XAU/USD headline. [Kraken](https://www.kraken.com/) supplies PAXG/USD chart data, with [CoinGecko](https://www.coingecko.com/) as a fallback. |
| Crypto | CoinGecko, then [CoinPaprika](https://coinpaprika.com/), then [Coinbase](https://www.coinbase.com/). Coinbase provides prices only, so the change column may display a dash. |
| Journals | Direct RSS, Atom, or RDF, followed by indexed records for recognized journals, then [RSS2JSON](https://rss2json.com/) and [AllOrigins](https://allorigins.win/). |

### Read the source labels

- **Gold** shows a spot quote in USD per troy ounce. The chart and percentage change track PAX Gold (PAXG), a separate asset. Their values can differ.
- **Saved** means the market tile is showing a stored or older value. Check the timestamp. The HTML includes dated snapshots that can appear even on the first visit while a request is pending or if every provider fails.
- **Crossref** or **OpenAlex** identifies an indexed publication list. For known feed URLs, SciDash checks the journal's ISSN against [Crossref](https://www.crossref.org/) or [OpenAlex](https://openalex.org/). Renaming a tile preserves that match. Changing its URL can change which fallbacks are available. Indexed results can differ from the publisher's table of contents.
- **Cached** identifies the last successful feed stored by the browser. External providers and feed services may also apply their own update schedules.
- **Radar unavailable** means the precipitation overlay could not load. The map can still draw offline. A visible map alone does not establish that there is no rain.

## Save, back up, and sync

SciDash uses browser `localStorage` with the `sd_` prefix. A different browser profile, hostname, protocol, or port has separate storage. A local test instance and the hosted dashboard therefore have independent settings. Clearing site data can remove notes, preferences, saved layouts, and the optional IQAir key.

| Action | Contents and intended use |
| --- | --- |
| **Save Slots** | Five local snapshots of the active layout, preferences, and active notes. Downloading a slot omits note contents. Use **Import slot file** for a downloaded slot. |
| **Export without notes** | Downloads `scidash-config.json` for transferring the layout and preferences. |
| **Export as site default** | Downloads `default-config.json` for publication. Review the title, locations, removed tiles, and feed URLs before committing. |
| **Private backup with notes** | Downloads `scidash-private.json` with the active dashboard and note contents. Restore through **Import settings**. |
| **File sync** | Shares the active dashboard and readable notes through a file you choose. The file is separate from the public configuration. |

**Back up active notes before changing layouts.** Notes are associated with tile IDs. A layout that omits a note's ID can hide its contents. Restore any removed note tiles you want included in a private backup. A backup of the active dashboard does not include all five save slots.

The optional IQAir key stays in browser storage and is excluded from exports and sync. Enter it separately on each device. Keep private backups and sync files out of the repository. Only import files you trust.

### Optional file sync

Use a browser that exposes file pickers with read and write access. If the controls are unavailable, transfer a private backup manually.

1. On the first device, choose **Preferences → File sync → Create sync file** and select a new file in a private synced folder.
2. Wait for your storage provider to copy the file. On the second device, back up local changes, choose **Connect file**, and open the same file. Connecting loads its dashboard.
3. Reconnect each session. Edit on one device at a time. SciDash checks the file about every five seconds while the tab is visible. Allow time for both the app and the storage provider to finish before switching devices.
4. If sync pauses, save a private backup of local edits before reconnecting. Compare the two copies and choose which to keep. SciDash does not merge concurrent edits.

## Publish your own defaults

The easiest way to configure a deployment is to arrange the dashboard in the browser, then choose **Preferences → Data → Export as site default**. Replace the JSON file beside the HTML and commit it. Test in a fresh browser profile.

New visitors load the JSON file. If it cannot be fetched or validated, SciDash uses the configuration embedded in the HTML. Returning visitors retain their local settings. A hard refresh alone does not reset them.

| To restore | Use |
| --- | --- |
| Tile arrangement and removed tiles only | **Add tile → Restore site layout only** |
| Arrangement, appearance, title, refresh settings, and market preferences | **Preferences → Data → Restore site layout and preferences** |

Both actions retain locally stored note contents and the device's IQAir key. Disconnect file sync first if you want a change to remain local.

### Edit JSON by hand

Start with the [supplied configuration](./default-config.json). The following is one entry for its `tiles` array.

```json
{
  "id": "journal-nature-genetics",
  "type": "journal",
  "label": "Nature Genetics",
  "url": "https://www.nature.com/ng.rss",
  "link": "https://www.nature.com/ng/",
  "size": "tile-1x1",
  "maxItems": 6,
  "bookmarkColor": "#15803d"
}
```

| Field | Meaning |
| --- | --- |
| `version` | The current export format is `2`. |
| `tiles` | Ordered array of section headings, clock, and visible widgets. |
| `removedTiles` | Entries available for restoration. IDs must be unique across both arrays. |
| `prefs` | Appearance, clock, weather source, journal styling, and refresh interval in minutes. |
| `coins` | Array of supported asset IDs such as `bitcoin`, `ethereum`, and `solana`. See `ALL_COINS` in the HTML. |
| `goldRange` | String containing `1`, `7`, `30`, `90`, or `365` days. |
| `title` | Dashboard heading and browser tab title. |

Use letters, digits, underscores, and hyphens for IDs. Keep existing note IDs stable. Supported types are `section`, `clock`, `weather`, `forecast`, `aqi`, `radar`, `gold`, `crypto`, `journal`, and `note`. Grid sizes are `tile-1x1`, `tile-2x1`, `tile-1x2`, and `tile-2x2`. The floating clock is rendered separately.

Check JSON syntax before publishing.

```sh
python3 -m json.tool default-config.json > /dev/null
```

## Deploy on GitHub Pages

1. Fork the repository or put both application files in the root of your own repository.
2. Open **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**.
3. Select `main` and `/(root)`, then save. Follow the deployment in **Actions**.
4. Open the published URL and confirm that `default-config.json` is reachable beside the page. Check the defaults in a private window before changing an existing profile.

Any static HTTPS host can serve the same two files. Keep the filenames and relative paths unchanged. See [GitHub's publishing guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| An old layout remains after deployment | Open a private window. If the new layout appears there, back up notes and use the appropriate restore action in your regular browser. |
| New visitors see unexpected defaults | Open the deployed JSON URL directly. Check its syntax, duplicate IDs, and journal URLs. An invalid file can trigger the embedded fallback. |
| A map displays an API-key request or a 403 image | The current map draws locally. Check that the deployed HTML includes `drawRegion` and reload the page with the browser cache disabled. |
| Radar map appears without playback | Check the status under the map and retry. Inspect RainViewer requests in the browser's Network panel. Changing the IQAir key cannot fix the radar. |
| Markets show an older timestamp | Refresh the affected tile. Check for blocked requests or rate limits. Shortening the refresh interval can increase request failures. |
| A feed is empty or unexpected | Verify the public XML feed URL and inspect its source label. Browser cross-origin restrictions, proxy outages, or indexing delays can affect results. |
| A note appears missing | Check the browser profile, site address, and removed tiles before clearing anything. Restore a trusted private backup if needed. |

### Verify a change

Use a fresh profile with the browser's Network panel open and caching disabled. Check successful data requests as well as the visible tiles. Confirm that market timestamps update, radar playback advances, and every configured feed contains article links. Test one resize, a reload, and a private backup in a disposable profile. To check failure handling, disconnect the network and verify that stored prices are labeled and the map remains visible.

When [reporting an issue](https://github.com/phuongbigbig/scidash/issues), include the browser version, affected tile, visible source label, and steps to reproduce. Redact notes, keys, private URLs, and precise locations from screenshots or logs.
