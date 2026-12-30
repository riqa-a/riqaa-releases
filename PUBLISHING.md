# RIQAA.XYZ — Publishing Guidelines

This is the public catalog of released RIQAA.XYZ products. Keep development projects, private repositories, and source code separate.

## 1. Categories

| Directory | Products |
| --- | --- |
| [software](software/README.md) | Desktop and mobile applications |
| [games](games/README.md) | PC, mobile, and browser games |
| [web-apps](web-apps/README.md) | Web applications and online services |
| [tools](tools/README.md) | Scripts, automation, utilities, and developer tools |
| [libraries](libraries/README.md) | Libraries, SDKs, plugins, and reusable components |
| [other](other/README.md) | Other released digital products |

Choose one primary category. Add new products only when ready to publish.

## 2. Product repository structure

Use a lowercase, hyphen-separated repository name. Store documentation and public screenshots in the main branch; attach packages to GitHub Releases instead of the catalog.

```text
product-name/
├── README.md              # English product page
├── README.ru.md           # Optional Russian translation
├── CHANGELOG.md           # Version history
├── LICENSE                # Product-specific distribution terms
├── PRIVACY.md             # When applicable
├── THIRD_PARTY_NOTICES.md # When required
└── assets/
    ├── icon.svg           # Or PNG
    └── screenshots/
```

Include only applicable documents. Review each product's license, privacy claims, and third-party notices individually. Never publish private keys, credentials, debug dumps, development source, local paths, or unpublished assets.

## 3. Version and filenames

- Tag releases as `vX.Y.Z`, e.g. `v1.0.0`. Use the title `Product Name v1.0.0 — Official Release`.
- Name assets `Product-Platform-Architecture-vX.Y.Z.ext`; omit architecture if not applicable.
- Publish installers, archives, signed APKs, finished distributable scripts, or packages as release assets. Keep previous releases available; do not silently replace binaries.
- Label alpha, beta, or release candidates as pre-releases.

## 4. Product README template

1. Product name, short description, icon, and supported platforms.
2. Direct downloads and a link to the latest release.
3. Screenshots, features, system requirements, installation and update steps.
4. License, privacy, required notices, support, official website, and [the RIQAA.XYZ catalog](https://github.com/riqa-a/riqaa-releases).

## 5. Release notes template

- Version and supported platforms
- Downloads table: platform, package, requirements, direct link
- Highlights, fixes, and known limitations
- Installation and update steps
- License and relevant signature status
- SHA-256 checksums and link to `SHA256SUMS.txt`

## 6. Release checklist

- [ ] Build and test all supported platforms and core features.
- [ ] Test clean installation and updating where applicable.
- [ ] Verify signature status; retain signing keys securely outside public repositories.
- [ ] Scan release packages for threats and unintended private files.
- [ ] Generate SHA-256 checksums from final packages and compare them after download.
- [ ] Verify distribution rights, license, privacy details, and third-party notices.
- [ ] Create a draft release with a version tag, notes, packages, and `SHA256SUMS.txt`.
- [ ] Confirm package names, requirements, attachments, and download links.
- [ ] Publish as stable only when ready; otherwise label as pre-release.
- [ ] Check public release and downloads while signed out. State only tests actually performed.
- [ ] Update product READMEs, changelog, category page, and main catalog.

## 7. Update the catalog

List the product, its concise description, released platforms, and status in its category. Link to the separate product repository and its latest stable release. Feature notable products in the main README. Update version-specific links with each new release; do not duplicate binaries.

Example: [PhiTone](https://github.com/riqa-a/phitone) · [Latest release](https://github.com/riqa-a/phitone/releases/latest).

[Back to the RIQAA.XYZ catalog](README.md)
