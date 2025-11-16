# AutoVidoGen Privacy Policy

_Last updated: 16 November 2025_

## 1. Scope
This Privacy Policy describes what information AutoVidoGen ("Service") processes while generating short-form promotional videos and coordinating Telegram-based approvals. It applies to operators and collaborators who run the repository on their own infrastructure. The Service is not offered to consumers and does not intentionally collect personal information about viewers.

## 2. Information We Process
### Project Assets
- **Audio files** placed under `licensed_music/`.
- **Rendered outputs** (MP4, analysis JSON, template parameters, publish payloads) located in `output/<jobId>/`.
- **Lyrics data** fetched from LRCLIB and Lyrics.ovh based on track metadata.

### Operator Metadata
- **Telegram usernames and chat IDs** required to deliver preview messages.
- **Edited captions/hashtags** supplied through the Telegram bot.
- **TikTok OAuth tokens** (client key/secret, refresh tokens) stored locally when you configure uploads.

The Service does not transmit these items to any remote server other than the explicitly configured third parties (e.g., Telegram or TikTok APIs).

## 3. How We Use Information
We use the collected information to:
- Analyze audio tracks (tempo, beats, mood) to inform template rendering.
- Build lyric-aligned captions and publish metadata.
- Send preview clips and inline keyboards to Telegram for human review.
- Push approved jobs to publishing endpoints (e.g., TikTok) once you enable that integration.

## 4. Legal Basis
Because this is an internal automation tool, processing is performed under the legitimate interests of the operating team: promoting your own catalog and expediting content production. Operators must ensure they have rights to any personal data they input (e.g., artist names, collaborators).

## 5. Data Retention
Output folders and job metadata remain on disk until you manually delete them. Telegram messages follow Telegram's retention policies. OAuth tokens stay in the `.env` file or whichever credential store you configure; rotate them whenever access changes. If you mirror outputs to cloud storage, follow your organization's retention schedule.

## 6. Data Sharing
We do not sell or rent information. Sharing occurs only with:
- **Telegram** for delivering previews and receiving edits.
- **TikTok** (or other uploader targets) to complete authorized publishes.
- **Lyrics providers** strictly to request synced lyric timing.

Each provider receives only the minimum data required for the integration (e.g., song title/artist, caption text, video file for uploads).

## 7. Security
Keep the repository on secured machines with disk encryption enabled. Restrict `.env` file access and avoid hard-coding secrets. The Service relies on HTTPS APIs for all outbound calls but does not add extra encryption layers for local artifacts; protect the filesystem accordingly.

## 8. Your Choices
- **Editing/Deleting Data**: Remove entries under `output/` or revoke Telegram messages if they include unwanted information.
- **Credentials**: Rotate or revoke OAuth tokens from TikTok's developer portal at any time.
- **Telemetry**: No analytics or telemetry is transmitted by default. If you add logging sinks, update this Policy to describe them.

## 9. International Transfers
Data stays wherever you host the repository. When contacting third-party APIs, payloads may traverse servers located worldwide, subject to each provider's infrastructure choices.

## 10. Policy Updates
We may revise this Policy to document new integrations or data flows. The "Last updated" date shows the most recent change. Material revisions will be announced in the repo changelog or team communications.

## 11. Contact
Privacy questions can be raised in the team Telegram channel or by emailing privacy@amusic.internal (replace with your actual contact email when deploying externally).
