# AutoVidoGen Terms of Service

_Last updated: 16 November 2025_

## 1. Overview
AutoVidoGen ("Service") is an internal automation toolkit that selects licensed audio, renders lyric-first promotional clips, and prepares metadata for publishing to short-form video platforms. These Terms govern how operators and collaborators ("Users") may access and use the Service.

## 2. Eligibility and Accounts
The Service is intended for authorized team members who already hold the necessary platform accounts (for example, TikTok Business Center access). Users must ensure that any credentials or refresh tokens provided to the Service remain confidential and are scoped to business use. Sharing access outside the team or reselling the Service is prohibited.

## 3. Acceptable Use
Users agree to:
- Upload and process only audio tracks they have the legal right to use.
- Review generated metadata inside Telegram before approving uploads.
- Respect all downstream platform policies, community guidelines, and rate limits.
- Avoid injecting malicious code, secrets, or disallowed content into captions, hashtags, or templates.

The Service may suspend or block workflows that violate copyright, infringe privacy, or otherwise break platform rules.

## 4. Content Ownership and Licenses
Users retain all ownership of their audio, video, captions, and any derivative works produced with the Service. By uploading or providing assets, Users grant the Service a limited license to store and process those assets for the sole purpose of rendering videos, packaging metadata, and delivering previews to review channels such as Telegram.

## 5. Automation Outputs and Human Review
Rendered videos, analysis JSON, and publish payloads are generated automatically and meant for internal review. Users are responsible for validating accuracy (lyrics alignment, captions, hashtags, mood tags) before triggering distribution. The Service is not responsible for publishing mistakes that occur after an operator approves the job.

## 6. Third-Party Integrations
The Service interacts with third parties including TikTok, Telegram, LRCLIB, Lyrics.ovh, and FFmpeg. Each third party has its own terms. Users must ensure continued compliance with those terms and acknowledge that outages or policy changes by those services may impact functionality.

## 7. Data Handling
Runtime artifacts (analysis reports, template parameters, publish payloads) live inside the project directory structure (for example, `output/<jobId>/`). Telegram review messages contain links to local files and metadata snippets. No personal data about end-users is intentionally collected. Operators should avoid adding sensitive personal information to captions or custom metadata.

## 8. Warranty Disclaimer
THE SERVICE IS PROVIDED "AS IS" WITHOUT WARRANTIES OF ANY KIND, EXPRESS OR IMPLIED. USE IS AT YOUR OWN RISK. WE DISCLAIM ALL WARRANTIES, INCLUDING BUT NOT LIMITED TO MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AND NON-INFRINGEMENT.

## 9. Limitation of Liability
To the fullest extent permitted by law, the Service and its maintainers shall not be liable for any indirect, incidental, special, consequential, or punitive damages, or for any lost profits or revenues, arising out of or related to your use of the Service. Aggregate liability shall not exceed the amount paid (if any) for accessing the Service.

## 10. Termination
We may suspend or revoke access at any time if Users breach these Terms or if continued operation would create undue legal or security risk. Users may stop using the Service at any time; upon termination they should delete any stored credentials or tokens.

## 11. Modifications
We may update these Terms to reflect workflow changes, new integrations, or legal requirements. Material updates will be communicated via repository changelog or Telegram announcement. Continued use after updates constitutes acceptance.

## 12. Contact
Questions about these Terms can be directed to the maintainers via the team Telegram channel or by email at support@amusic.internal (replace with your production contact email when deploying externally).
