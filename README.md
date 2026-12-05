# medbook-packs

Public hosting for the **MedBook** app (offline medical code reference):
downloadable classification data packs and the privacy policy. This
repository deliberately carries no application source code - it exists so
pack downloads stay available regardless of any personal account.

## Data packs

- Manifest (what the apps poll):
  [`releases/latest/download/packs.json`](https://github.com/docapp-apps/medbook-packs/releases/latest/download/packs.json)
- Ukraine pack `ua` (АКМІ + МКХ-10 + ICPC-2): release tag `v1.1.0`
- Deutschland pack `de` (ICD-10-GM + OPS + GOÄ, ad-free by licence):
  release tag `v2.0.0` (marked *latest*)
- Format & entry fields: [`packs/README.md`](packs/README.md)

Every archive is flat and verified by the app with the SHA-256 published in
`packs.json`; a pack installs atomically (checksum failure leaves the
previous version intact).

## Privacy policy

Hosted in the sibling repo **`docapp-apps/docapp-privacy-policy`**
(`PRIVACY_POLICY.md`, English / Ukrainian / German —
effective 2026-12-05. This page is the official privacy-policy URL for the
app's store listings.

## Contact

docapp.ua1@gmail.com
