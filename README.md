# AI Software Challenge

## Goal

Build a cloud-native data ingestion pipeline that takes a real Spotify playlist, finds the matching TikTok sounds for each song, scrapes TikTok, downloads videos, and stores both metadata and media in a structured way.

The system must be distributed, queue-driven, and able to run both on a schedule and on demand.

---

## Input

The system must operate on the following real Spotify playlist:

https://open.spotify.com/playlist/37i9dQZF1DX0XUsuxWHRQd

This playlist will be used as the primary test dataset.

---

## What the system must do

For the playlist above, the system must:

1. Extract all songs from the playlist  
2. For each song, find the corresponding TikTok “sound” page  
3. Scrape metadata from that TikTok sound page  
4. Download TikTok videos associated with the sound  
5. Store the videos in organized folders on disk (or in cloud storage)  
6. Track job state, retries, and failures so progress can be inspected  

The pipeline must support both:
- Running automatically on a cron schedule  
- Being triggered manually via HTTP APIs  

---

## Technology constraints

The system must use:

- Google Cloud Platform  
- Cloud Run for services  
- Cloud Scheduler for daily execution  
- Cloud Tasks (or similar queues) for distributing work  
- TypeScript for orchestration services  
- Python for crawling and downloading  
- Crawl4AI for web search and page crawling  
- yt-dlp for downloading TikTok videos  
- MP4 as the video format  

For testing and demos, videos may be stored in local folders instead of cloud storage.

---

## Pipeline structure

The system must be decomposed into independently scalable services responsible for:

- Playlist ingestion  
- Song → TikTok sound resolution  
- TikTok page scraping  
- Video downloading  

These services must communicate via queues and not by direct synchronous calls.

---

## TikTok sound resolution

For each song, the system must:

- Use Crawl4AI to perform a web search based on the song name and artist  
- Evaluate multiple candidate URLs  
- Choose the best TikTok “music” page for that song using deterministic rules  

A valid TikTok sound page typically:

- Is on `tiktok.com/music`  
- Ends with a numeric ID  
- References the song name  

Example:

https://www.tiktok.com/music/espresso-sabrina-carpenter-74123456789

The system must be able to distinguish these pages from unrelated TikTok profiles or individual video pages.

---

## TikTok scraping

From a TikTok sound page, the system must extract information such as:

- Sound ID  
- Sound title  
- Creator (if present)  
- Canonical URL  
- Number of videos using the sound (if available)  

This data must be stored and associated with the song.

---

## Video downloading

For each TikTok sound:

- The system must download one or more TikTok videos using `yt-dlp`  
- The output must be MP4  
- Files must be saved in a structured folder layout such as:

./videos/<sound_id>/<video_id>.mp4

---

## Reliability and scaling

The system must:

- Run many jobs concurrently  
- Respect rate limits and timeouts  
- Retry failures automatically  
- Never re-download or re-scrape work that has already succeeded  

The download stage must be independently scalable from scraping and search.

---

## Observability

The system must provide:

- Logs showing how many songs were processed  
- How many succeeded or failed at each stage  
- Error details for failures  

---

## Scale target

A single run must be capable of processing at least **100 songs** and downloading **dozens of TikTok videos**, subject to site limits.

---

## Demonstration

The final result must include:

- A public GitHub repository  
- Code for all services  
- Instructions for running the pipeline  
- Evidence (logs, files, or screenshots) that real TikTok videos from the Spotify playlist were downloaded and stored  
