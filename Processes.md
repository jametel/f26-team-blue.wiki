_Key workflows users will engage with._

***
Authors: Alanna Ivey, Spencer Hall, Bea Eggleston
***

## Process: [[Account Creation and Onboarding|Process: Account Creation and Onboarding]] 
Covers user registration and a walkthrough on how to request music. 


## Process: [[Searching for Songs|Process: Searching for Songs]]

A walkthrough on how to search and request songs. 
[The user does the music brainz search]

1. Authentication (`get_token`): Authenticates against Spotify's Accounts service 
2. **Metadata-to-Spotify Matching (`resolve_song`):** Accepts the normalized song dictionary returned by `MusicBrainzClient` and resolves it to a Spotify catalog entry using a three-level fallback strategy:
   *Primary Field Match: Queries Spotify's endpoint using exact track title and artist fields.
   *ISRC Fallback via Recording UUID: If the direct title/artist query does not return a match, queries MusicBrainz using the recording's MusicBrainz UUID to extract International Standard Recording Codes (ISRCs) and searches Spotify by `isrc:<code>`.
   *Loose Text Fallback: Falls back to an unfielded search if no ISRC match is available.
3. Playback Link Generation (`get_track_browser_url`): Extracts the track's `external_url` and `spotify_uri`, enabling the application to launch the resolved track directly in a browser window.


## Process: [[Owner/Staff Login|Process: Owner/Staff Login]]

Covers how to use the professional side of RythmiQ and how to navigate as a business. 

## Process: [[Payment|Process: Payment]]

A walkthrough of what payment will look like.
