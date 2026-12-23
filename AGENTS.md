# F-Droid repository

Self-hosted F-Droid repo on GitHub Pages. `.github/workflows/repo.yml` downloads the APKs of the last three releases of every GitHub repo in `apps.txt`, runs `fdroid update` (fdroidserver 2.4.6) and deploys `repo/` to https://1zun4.github.io/fdroid/repo. It runs on push, every six hours and by hand.

- App listings live in `metadata/<applicationId>.yml`; a new app needs a line in `apps.txt` and a metadata file.
- Texts, pictures and changelogs live in `metadata/<applicationId>/<locale>/`: `summary.txt`, `description.txt`, `phoneScreenshots/1.png`, `changelogs/<versionCode>.txt` (at most 500 characters). A `Summary` or `Description` in the `.yml` hides every translation.
- A version shows its changelog only with an entry under `Builds` in the `.yml`; add one with every release.
- The index is signed with the `repokey` key from the `FDROID_KEYSTORE` (base64 PKCS12) and `FDROID_KEYSTORE_PASSWORD` secrets. The same values are in Bitwarden (ccbluex) as `FDROID_REPO_KEYSTORE` and `FDROID_REPO_KEYSTORE_PASSWORD`. Losing the key means every user has to add the repo again.
- `repo_icon` is read from the project root (`icon.png`); fdroidserver copies it into `repo/icons`.
- `repo/`, `keystore.p12` and `site/` are build output; never commit them.
- Test locally: `uv tool run --from fdroidserver fdroid update` with the keystore and password in place.
