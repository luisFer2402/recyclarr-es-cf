# Recyclarr Config (ES)

Recyclarr settings, configurations, and Custom Formats optimized for **Spanish** and dual-audio content, covering both Western media and anime.

## Included Profiles
* **Radarr:** Movies and Anime.
* **Sonarr:** Series and Anime.

## Custom Formats Highlights
* **Anime:** Prioritizes releases with Multiple subtitles (waiting for sonarr v5 to prioritize only spanish subtitles).
* **Spanish Private Trackers:** Boosts scores for release groups from Spanish private trackers.
* **Original Audio:** Bonus score for releases that include the original language.
* **H.265 / x265:** Allows H.265/HEVC content strictly when coming from Spanish private tracker groups (only some of them).

## Requirements
* Recyclarr `v9` or higher.

## Usage
1. Clone this repository into your Recyclarr config directory.
2. Copy `secrets.yml.example` to `secrets.yml` and fill in your Sonarr and Radarr URLs and API keys.
3. Start Recyclarr or run `recyclarr sync`.
