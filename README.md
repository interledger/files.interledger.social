# files.interledger.social

On 2026-11-18, [interledger.social](https://interledger.social) moved from being hosted on Google Cloud Platform (GCP) to a managed service provider for Mastodon, [Toot.io](https://toot.io/mastodon_hosting.html).

The GCP configuration used a Google Storage bucket, hosted on `files.interledger.social`. Toot.io hosts static assets alongside the Mastodon installation.

Due to the way Mastodon's implementation of ActivityPub works, posts sent to followers before the infrastructure migration are not updated when the static file path changes.

To prevent broken media links, this redirector service redirects requests to `https://files.interledger.social/*` to `https://interledger.social/system/*`.

## Examples

Old [@Interledger](https://interledger.social/@Interledger) profile image path:
`https://files.interledger.social/accounts/avatars/110/750/840/766/450/448/original/0c7dedeeaa0992c4.png`

New path::
`https://interledger.social/system/accounts/avatars/110/750/840/766/450/448/original/0c7dedeeaa0992c4.png`

Old path to a posted video:
`https://files.interledger.social/media_attachments/files/110/780/161/329/083/463/original/3b83274db08aefc7.mp4`

New path:
`https://interledger.social/system/media_attachments/files/110/780/161/329/083/463/original/3b83274db08aefc7.mp4`
