# Puppy Chow Labs · v0.2.0

Static project catalog for GitHub Pages. No build tools or external dependencies are required.

## Review first
Open index.html in any modern desktop browser. Search, platform filters, sorting, detail dialogs and project-specific URL fragments work locally. The existing GitHub repository links are real; project binary downloads are intentionally empty pending approval. The icon treatments are original temporary typographic artwork, not screenshots or official project logos. The 2027 snapshot includes 18 entries, including 6 added projects: PuppyBrush, Dressing Room, Development Lab, Halloween World, macOS Desktop Customizer (concept) and Nuts and Bolts (historical).

The displayed builds are selected records through December 30, 2026 (2027 portfolio snapshot), not an assertion about the active production version. The recorded statuses and next steps are planning labels, except confirmed milestones such as Chrome Web Store acceptance. A store acceptance is not a claim of unrestricted public availability. The catalog does not publish the store link until distribution preferences are confirmed.

## Create a new GitHub repository
1. Sign into https://github.com/new with the Puppy-Chow account.
2. Repository name: puppy-chow-labs. Choose Public if you want to use GitHub Pages on a free plan. Do not upload private materials.
3. Create repository. Upload index.html and this README.md to the repository root; commit to main.
4. Open Settings > Pages. Under Build and deployment select Deploy from a branch, main, /(root), and Save.
5. Once GitHub publishes it, the expected address is https://puppy-chow.github.io/puppy-chow-labs/ (check the Pages settings for the confirmed URL).

No changes are needed to dungeon-match or voices-united.

## Maintain the catalog
In index.html, the CATALOG block defines project descriptions, proposed status, recorded build, update date, plans, selected build history and public releases. Change the snapshot date in the Recent build activity heading when updating the catalog. Set the version and date to an empty string if not confirmed. An optional proven field distinguishes a tested baseline from a public release. In-world Smallverse projects are cataloged without separate downloads. Concept entries are not builds, and Archive entries document historical work without asserting public release. The optional distribution field records availability separately from approved direct downloads. Use unique lowercase letter IDs for projects and provide a corresponding CSS art class. Add a category to the categories array if required.

For an approved distribution:
- Review the package and confirm publication rights; check for embedded credentials, personal data, internal URLs and private notes.
- Upload the reviewed package to the relevant separate repository's GitHub Releases (tag-specific release or pre-release). Do not use the catalog repository for application source.
- Add a record to the project's releases array (newest first) with version, date (YYYY-MM-DD), channel ("Stable" or "Beta"), notes and an exact HTTPS download URL. For archival entries use the exact tag-specific asset link, not a rolling latest link. A rolling latest URL can be used for a separate current-download link if the asset names stay consistent. The site displays stable availability only when a valid Stable record exists. Updates to the catalog are manual.
- Test the download link and commit the catalog update.

Private or employer-related projects, personal credentials and Library links must stay out of the public repository. The catalog includes personal software and Smallverse in-world projects. Unknown versions and access information are intentionally left unlisted. GitHub Pages has no authentication; a hidden category is not access control.

The site has no tracking, login, server, or auto-update integration. Public visitors can browse and use approved links. All changes are versioned in Git.
