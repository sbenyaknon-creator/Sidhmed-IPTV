# Sidhmed IPTV

Public M3U playlists and official streaming destinations for compatible IPTV players and browsers.

## Playlists

- **Complete playlist (Algeria + Arabic + movies + MBC/official Shahid destinations):** https://raw.githubusercontent.com/sbenyaknon-creator/Sidhmed-IPTV/main/Sidhmed-Complete.m3u

- **Algeria:** https://raw.githubusercontent.com/sbenyaknon-creator/Sidhmed-IPTV/main/algeria.m3u
- **Arabic:** https://raw.githubusercontent.com/sbenyaknon-creator/Sidhmed-IPTV/main/arabic.m3u
- **MBC & Shahid (official pages):** https://raw.githubusercontent.com/sbenyaknon-creator/Sidhmed-IPTV/main/mbc-official-links.m3u
- **Free movie channels (iFilm):** https://raw.githubusercontent.com/sbenyaknon-creator/Sidhmed-IPTV/main/movies-free.m3u

## Complete playlist

`Sidhmed-Complete.m3u` combines the individual Algeria, Arabic, iFilm and MBC/Shahid lists into one M3U file. It contains 265 unique entries after removing duplicate stream URLs and invalid placeholder entries. MBC/Shahid entries are official website destinations, not direct IPTV stream URLs; playback depends on the player and may require the Shahid app/site or a subscription.

## Free movie channels

The `movies-free.m3u` playlist contains iFilm Arabic, iFilm English and iFilm 2 streams published on Press TV's streaming domain. Availability may vary by region or broadcaster changes. These are linear TV channels, not a catalogue of selectable full-length films.

## MBC and movies

The MBC playlist points to official Shahid pages:
- Live TV portal (channel availability can vary by region and subscription): https://shahid.mbc.net/ar/livestream
- Shahid Movies live channel: https://shahid.mbc.net/ar/livestream/aflam/livechannel/989622
- Shahid movie catalogue: https://shahid.mbc.net/ar/movies

MBC's channel family includes MBC1, MBC2, MBC3, MBC4, MBC5, MBC Masr, MBC Iraq, MBC Drama and other services. The Shahid portal displays the channels currently offered. Some content requires a subscription.

**Important:** These MBC entries are official web-page links, not direct M3U8/HLS stream URLs. They may open in a browser or a compatible app's web handler, but ordinary IPTV players may not play them as live channels. No private stream URLs or DRM bypasses are included.

## Use

Copy a Raw playlist URL into your IPTV player. On LG webOS, use an IPTV app that supports remote M3U URLs. For the MBC entries, a browser or the official Shahid app/site may be required.

## Notes

- Community streams in the Algeria and Arabic lists may stop working, change, or be geo-restricted.
- Inclusion does not guarantee a channel is live or available 24/7. CNA may be intermittent.
- Use streams only where you have the right to access them. This repository contains playlist links, not hosted video.
- The original development repository remains private; this public repository contains playlist files and this guide only.
