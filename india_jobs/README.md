# Bharat Hiring Brief — free India-wide recruitment publisher

This is an independent pipeline in the existing Autopublish repository. It does not modify the Chess Bits workflow or its state ledger. Its only permitted publishing destination is **@india_jobs_1** (`UC-yrS6hTZQtlL8AyhkYxnEg`).

## Rules applied

- FreeJobAlert's Latest Notifications and New Updates listing pages are used only to discover candidate notices; an RSS endpoint is not assumed. The workflow does not publish FreeJobAlert article text, artwork, URLs, descriptions, layout, or branding.
- Each candidate must have a direct HTTPS link on an approved recruiting-organisation domain. Only a maintained allowlist of national recruiting-organisation domains is accepted. A generic `.gov.in` or `.nic.in` host is not enough; unknown and state-government domains are rejected.
- The official source text/PDF must establish a nationwide scope (or be hosted by a recognised national recruiter without a state-only restriction).
- The notice must disclose at least 500 vacancies. State-only, unverified, expired, image-only/unreadable or insufficiently structured notices are skipped.
- The videos are written from fields extracted from the official notice, with original candidate checklists and application-safety guidance. No source-site copy is used.
- Every description points only to the recruiting organisation's official notice/application page. The Short is uploaded after the long video and links to that full video.
- A state ledger prevents completed job pairs from being repeated and preserves partial upload IDs so an interrupted Short does not cause the long video to be uploaded again.

## Free stack

GitHub Actions (this repository is public), Python, Requests, BeautifulSoup, PyMuPDF, Pillow, FFmpeg, Edge-TTS, and the official YouTube Data API. No paid LLM, voice, thumbnail, video-rendering, scheduler, or hosting service is used.

The workflow polls every 30 minutes (at minutes 17 and 47). It publishes at most four verified job pairs per India calendar day (four long videos plus four Shorts); additional jobs remain in the discovery list for later runs. This cap stays comfortably below the default YouTube video-insert daily quota and preserves headroom for thumbnail/update calls. GitHub scheduled runs are best-effort and can be delayed or dropped during service load; this is not an instant webhook. A failed attempt remains eligible for the next poll.

## One-time channel setup

1. Create the new YouTube channel and choose its name/artwork. The provisional in-video brand is **Bharat Hiring Brief**.
2. Use a Google OAuth Desktop client that has YouTube Data API v3 enabled. You may reuse an existing OAuth client, but create a fresh refresh token while signed into the Google/Brand account that owns **@india_jobs_1**. The bootstrap script checks the authenticated account's channels and prints the exact channel ID only when it finds that exact handle.
3. On a trusted computer, install the requirements and run:

   ```bash
   # Ubuntu/Debian: install venv support if needed
   sudo apt update
   sudo apt install -y python3-venv python3-full

   # Create and activate an isolated environment
   python3 -m venv .venv
   source .venv/bin/activate

   # Install dependencies inside the virtual environment
   python -m pip install --upgrade pip
   python -m pip install -r india_jobs/requirements.txt

   # Authorise the correct YouTube channel
   python india_jobs/bootstrap_oauth.py --client-secrets /path/to/client_secret.json
   ```

4. Add these GitHub repository Actions secrets:
   - `JOBS_YOUTUBE_CLIENT_ID`
   - `JOBS_YOUTUBE_CLIENT_SECRET`
   - `JOBS_YOUTUBE_REFRESH_TOKEN`
   - `JOBS_YOUTUBE_CHANNEL_ID`

   The script resolves `@india_jobs_1` through YouTube's `forHandle` API, requires the returned ID to equal `UC-yrS6hTZQtlL8AyhkYxnEg`, and then confirms the same ID appears in the authenticated account's `mine=true` channel list before it prints `JOBS_YOUTUBE_CHANNEL_ID`. You can independently confirm it in YouTube Studio → Settings → Channel → Advanced settings. Never put secrets in source files or chat. Uploads are staged as private, their returned channel ID is checked against the configured channel, and only then are they made public. The workflow does not change existing videos.

5. Once those four secrets are present, the scheduled publisher starts automatically. It checks the authorised channel ID before every upload and refuses to upload to a different channel.

## Content and monetization note

Automation does not guarantee YouTube Partner Program acceptance. YouTube explicitly warns that repetitive, template-like or mass-produced videos can be ineligible for monetization. This pipeline adds independently written eligibility guidance, a candidate checklist, source verification and application-safety commentary, but the owner remains responsible for checking the channel's actual originality and policy compliance.

## Safety

- No video is posted if a direct official recruiting source cannot be verified.
- No state-specific job is intended to pass the nationwide filter.
- No vacancy figure, deadline, qualification, age limit, pay or selection stage is invented. Missing fields are explicitly sent to the official notice.
- No FreeJobAlert link appears in video titles, descriptions, narration or thumbnails.
- No existing YouTube video is deleted, edited or made private; only newly created uploads are staged privately before being verified and published.
