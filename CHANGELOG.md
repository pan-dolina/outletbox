# Changelog

Notable changes per release, written for whoever runs this — so entries say what
changes for an operator, an administrator or a recipient, not which files moved. The
format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The section for a version is what ends up in its
[GitHub Release](https://github.com/pan-dolina/outletbox/releases):
`.github/workflows/release.yml` reads it from this file, refuses to publish a tag that
has no section here, and rewrites a published release's notes whenever its section
changes on `main`.

## [0.8.0] - 2026-12-18

### Security

- The container image now takes Alpine's current security fixes when it is built instead of waiting
  for a new base image. On amd64 this release brings busybox 1.38.0-r13, which
  closes CVE-2026-38753, CVE-2026-38755 and CVE-2026-124747 (rated high) present in the 0.7.8
  image. Alpine had not published that package for arm64 when this was released.

### Changed

- Dependency updates: `helmet` 9.0.0, which sets the security headers, `nodemailer` (SMTP) 10.6.7
  and the AWS SDK used for S3 storage and Amazon SES to 3.1193. The headers the application sends
  were compared before and after and are the same. Nothing changes for operators or recipients,
  and there is no migration.

## [0.7.8] - 2026-12-11

### Security

- The container image is rebuilt on the current `node:26-alpine`: Node.js 26.15.0 (a security
  release of 2026-12-07; 0.7.7 shipped 26.13.1), OpenSSL 3.5.10 and zlib 1.4. The 0.7.7 image
  carried fixable high and critical advisories in OpenSSL (`libssl3`/`libcrypto3` 3.5.9) and zlib
  1.3.2; the new one has none that an update would fix. Operators running the published image
  get this by pulling 0.7.8; nothing else needs to change.

### Changed

- Dependency updates: `nodemailer` (SMTP) 10.6.6, the AWS SDK used for S3 storage and Amazon SES
  to 3.1189, `express-rate-limit` 8.7.6, `helmet` 8.3.1. `npm audit` reported nothing against
  0.7.7's dependencies; these are routine. Nothing changes for operators or recipients.

## [0.7.7] - 2026-11-28

### Security

Fixes from an external security review of 0.7.6. None of them lets anyone in without the
password; they close gaps for someone who has already stolen a signed-in session cookie, and
one data-safety gap in the S3 backend.

- Finishing TOTP setup now needs a recent confirmation, like starting it already did. Before,
  a stolen session cookie whose confirmation window had run out could still complete a setup
  that had been started earlier and receive the recovery codes.
- The secret of a TOTP setup in progress (QR code and key) is shown only on the page that
  starts the setup, or again after a wrong code — no longer on every later visit to
  **Security**. Reloading the page during setup means starting it again with a new secret.
  Before, someone holding only the cookie could read a secret the owner was about to enrol.
- Enabling TOTP marks only the session that entered the code as having passed the second
  step. Before, every session of the account was marked, including ones still waiting for
  their second step; the panel ended those right afterwards, so this was not reachable
  through it, but the service no longer relies on that.
- The S3 storage cleanup only ever removes objects in the application's own key format
  (`f_<id>` and its tus `.info`/`.part` objects), as the local disk cleanup always did. Before,
  in a bucket shared with anything else, it removed every object older than the incomplete
  upload TTL that it did not recognise.

## [0.7.6] - 2026-11-26

### Changed

- Dependency updates: `nodemailer` (SMTP) 10.6.0, the AWS SDK used for S3 storage and Amazon SES
  to 3.1173, `express-rate-limit` 8.7.5, `content-disposition` 3.1.0 (download file names). Nothing
  changes for operators or recipients.

## [0.7.5] - 2026-11-22

### Changed

- Dependency updates: `nodemailer` (SMTP) 10.5.0, the AWS SDK used for S3 storage and Amazon SES
  to 3.1168, `express-rate-limit` 8.7.4. Nothing changes for operators or recipients.

## [0.7.4] - 2026-11-22

### Fixed

- Dropping many files into a case no longer starts them all at once: at most three upload at
  a time and the rest wait as "queued". A dozen simultaneous uploads of tens of MB over one
  connection could be cut off by a proxy in front of the server before any data arrived.
- A request whose connection closes before the response is complete is now logged as
  `request aborted` (level warn) instead of leaving no trace in the log.

## [0.7.3] - 2026-11-12

### Changed

- Dependency updates: the tus upload server and its storage modules (`@tus/server` 2.4.7,
  `@tus/file-store` 2.1.2, `@tus/s3-store` 2.1.0), the AWS SDK used for S3 storage and Amazon
  SES to 3.1163, `express-rate-limit` 8.7.3. Nothing changes for operators or recipients.

## [0.7.2] - 2026-11-02

### Changed

- Dependency updates: `express-rate-limit` 8.7.2, `nodemailer` (SMTP) 10.3.1, the AWS SDK used
  for S3 storage and Amazon SES to 3.1160, `@tus/s3-store` 2.0.9, plus `@types/node`. Nothing
  changes for operators or recipients.

## [0.7.1] - 2026-10-26

### Security

- `body-parser` 2.4.0 ([GHSA-27r3-jxmh-p828](https://github.com/advisories/GHSA-27r3-jxmh-p828),
  high): a compressed request body followed by trailing bytes could tie up the server. It
  parses every form the panel receives, through Express.
- `ip-address` 10.7.5 ([GHSA-rxp7-6hxx-x8q5](https://github.com/advisories/GHSA-rxp7-6hxx-x8q5),
  moderate): a long crafted IPv6 address could stall the process. It is used by the rate
  limiter on every request.
- `nodemailer` 10.2.1 (SMTP driver), past three moderate advisories in its address parser
  ([GHSA-8c8m-p3m8-cjg8](https://github.com/advisories/GHSA-8c8m-p3m8-cjg8),
  [GHSA-m943-m63m-w62w](https://github.com/advisories/GHSA-m943-m63m-w62w),
  [GHSA-85x2-q946-cp5h](https://github.com/advisories/GHSA-85x2-q946-cp5h)): a crafted address
  could be read as a different recipient. outletbox only mails addresses that staff put on a
  link, and its own check already refuses quotes, `;`, `<` and `>`, but not the parentheses
  of the first advisory.

### Changed

- Dependency updates: the AWS SDK to 3.1156 and tus (`@tus/server` 2.4.6, `@tus/s3-store`
  2.0.8). Nothing changes for operators or recipients.

## [0.7.0] - 2026-10-23

### Added

- **Passkeys as a second factor.** Under **Security** an account can add passkeys (kept by
  the device, a password manager or a security key; up to 10). After the password, a passkey
  completes the login just like a code from an authenticator app, and the two can be used
  side by side. The first second factor an account adds comes with 8 recovery codes, which
  now also stand in for a lost passkey. Passkeys are verified on `node:crypto` alone, with no
  new dependency. `ADMIN_REQUIRE_TOTP` is now satisfied by a passkey too. The passkey does not
  replace the password.
- **Re-confirmation before sensitive actions.** Downloading an item, issuing or re-issuing a link, adding recipients to one,
  managing accounts, and adding or removing a second factor need a sign-in or a confirmation
  from the last `REAUTH_WINDOW_MINUTES` (default 10). The panel then asks for a passkey or a
  code (from the app, or a recovery code); an account with no second factor confirms with its
  password. A stolen session cookie alone can look around but can no longer take data out or
  give itself a factor of its own.
- **Your sessions.** **Security** lists every session of the account — device, IP address,
  when it started and was last active, how its second step was passed — including sessions
  that got past the password but not the second step. Any of them can be logged out, or all
  but the current one.
- **Device-bound sessions** in browsers that support
  [DBSC](https://w3c.github.io/webappsec-dbsc/) (Chrome on Windows and macOS). Over HTTPS the
  session is bound to a key the device keeps in its TPM or Secure Enclave, and a second,
  10-minute cookie is renewed by proving that key. A copied session cookie stops working
  within minutes. Other browsers keep ordinary sessions. `DEVICE_BOUND_SESSIONS=false` turns
  it off.

### Changed

- `disable-totp` (CLI) and **Users → Reset 2FA** now remove every second factor of
  the account: the authenticator app, passkeys and recovery codes.

### Upgrading

- Migration `007_session_security.sql` adds the passkey and session-binding tables and new session
  columns. It runs on start-up, after the automatic copy of the database. Sessions from before the upgrade keep working, but
  their first sensitive action asks for a confirmation.
- New settings, both optional: `REAUTH_WINDOW_MINUTES` and `DEVICE_BOUND_SESSIONS`.
- Passkeys are bound to the host name in `PUBLIC_URL`: if you change it later, the
  passkeys registered under the old name stop working and have to be added again.

## [0.6.3] - 2026-10-19

### Changed

- Dependency updates: Express 5.3.0 and `express-rate-limit` 8.7.1, `nodemailer` (SMTP)
  10.1.1, the AWS SDK used for S3 storage and Amazon SES to 3.1152, plus `@types/node` and
  the test tooling (Vitest 5.0.5). Nothing changes for operators or recipients.

## [0.6.2] - 2026-10-06

### Changed

- Dependency updates: the AWS SDK used for S3 storage and Amazon SES to 3.1146,
  `nodemailer` (SMTP) to 10.0.14, plus `@types/node` and the test tooling (Vitest 5.0.3).
  Nothing changes for operators or recipients.

## [0.6.1] - 2026-10-06

### Changed

- **Times are shown in the reader's own time zone.** Every date in the panel and on the
  delivery page (how long the link and the session stay valid, when a file was added) now
  reads in the browser's time zone, with the zone named (`20.10.2026, 18:30 CEST`);
  hovering over it shows the same moment in UTC, the time the logs and the audit trail
  use. Without JavaScript the page shows UTC, as before. The code e-mail still gives UTC:
  nothing tells the server where its reader is.

### Fixed

- `source-map-js` 1.2.2 (GHSA-68fv-2mgg-jv7q). It is only used by the test tooling and was
  never part of the image; the update clears the dependency audit.

## [0.6.0] - 2026-10-06

### Added

- **Users assign colleagues to their cases.** Anyone who works on a case can now assign
  another active user to it, or unassign one, on the case page under **Assigned users**;
  until now only administrators could. Nobody can unassign themselves — that would lock
  them out of the page they are on — so someone else on the case, or an administrator,
  does it. A case you cannot see still answers as if it did not exist, so nobody can be
  added to a case from outside it. Each change is in the audit log under the name of
  whoever made it. The list to choose from shows the names of all active user accounts.
- **Users create address groups.** The **Address groups** page is open to every account.
  Groups stay shared — everyone sees every group and can pick it for a link — but a group
  can be changed or deleted only by the account that created it, and by administrators;
  the list says who created each one. Groups that existed before this release, and groups
  whose creator's account is deleted, are kept by the administrators.

### Upgrading

- Migration `006_group_owner` records who created each address group. It runs under the
  automatic pre-upgrade copy, so the upgrade is a redeploy.

## [0.5.1] - 2026-10-03

### Added

- **Released images on the GitHub Container Registry**: `ghcr.io/pan-dolina/outletbox`, tagged
  `0.5.1`, `0.5` and `latest`, for `linux/amd64` and `linux/arm64`. Each one is built by
  GitHub Actions from its release tag, scanned with Trivy before it is published, and
  carries an SBOM and a signed build provenance attestation
  (`gh attestation verify oci://ghcr.io/pan-dolina/outletbox:0.5.1 --owner pan-dolina`).
- Installing no longer needs a clone or a local build: `docker-compose.yml` and `.env` are
  enough, and `docker compose up -d` pulls the image.

### Changed

- `docker-compose.yml` runs `ghcr.io/pan-dolina/outletbox:${OUTLETBOX_VERSION}` instead of a locally
  built `outletbox:local`. Set `OUTLETBOX_VERSION` in `.env` (the example pins `0.5.1`); without it,
  `latest` is used. **If you build on the host today**, `docker compose up -d --build`
  still works and now tags the build with the new name; to switch to the published image,
  add `OUTLETBOX_VERSION` to `.env` and run `docker compose pull && docker compose up -d`.
- The runtime image no longer contains npm or npx. Nothing in it used them; the CLI is
  `node dist/cli.js`.
- Dependency updates: AWS SDK 3.1141, `@tus/s3-store` 2.0.7, nodemailer 10.0.11.

## [0.5.0] - 2026-09-30

### Added

- **Accounts with roles, and cases assigned to people.** An administrator creates
  accounts under **Users** and gives each one a role. An *administrator* sees every case,
  manages accounts and reads the audit log. A *user* sees only the cases they are
  assigned to, and inside those can do everything an administrator can do with the case
  itself — files, notes, links and the people on them, closing it. Any other case answers exactly as if it did not exist. Users can open new
  cases, and are assigned to the ones they open. Assignments are made on the case page,
  under **Assigned users**.
- A new account gets a generated temporary password, shown to the administrator once; its
  owner has to replace it before they can do anything else. From the same list an
  administrator can change a role, issue a new password, remove a lost second factor,
  disable an account (it is signed out at once and keeps its history) or delete it. A
  change applies on the account's next request, not at its next sign-in. Nobody changes
  their own account there, and the instance always keeps one active administrator.
- The audit log names the account behind each entry, not only its id.

### Changed

- **Every existing account becomes an administrator** (migration `005_users`), so an
  instance behaves as before until someone creates a user. `ADMIN_REQUIRE_TOTP` now
  applies to every account, users included.
- Changing your own password refuses the current one as the new one.
- **Address groups are kept by administrators.** Users pick from them when they add
  recipients, but only an administrator creates, edits or deletes one.
- The migration runs under the automatic pre-upgrade copy introduced in 0.4.1, so the
  upgrade is a redeploy.

## [0.4.1] - 2026-09-30

### Added

- **Upgrades back the database up by themselves.** Before a pending migration changes
  anything, the application copies the database to
  `DATA_DIR/backups/before-<migration>-<timestamp>.sqlite` — a `VACUUM INTO` copy, which
  is consistent even in WAL mode (copying the `.sqlite` file alone is not), checked with
  `PRAGMA integrity_check`. If the copy cannot be made, the migration does not run and
  the start-up stops with the reason in the log. The five newest copies are kept; a start
  with nothing to migrate copies nothing. README → *Upgrading* describes the procedure and
  the way back.

### Changed

- The container image no longer contains `npm`/`npx`. The application and its CLI run on
  `node` alone (`node dist/cli.js …`, as documented); the npm bundled with the base image
  was never used and carried the vulnerabilities that made the image scan fail.
- The optional `minio` Compose profile now uses Chainguard's MinIO image
  (`cgr.dev/chainguard/minio`). MinIO's own images can no longer be pulled without an
  account, so `docker compose --profile minio up` failed.

### Upgrading

- From 0.3.x, go straight to this release rather than 0.4.0: it takes the backup that
  0.4.0 asked you to take by hand.

## [0.4.0] - 2026-09-30

### Added

- **One link can be shared by several people.** A link now carries a list of addresses —
  typed one per line, separated by commas or semicolons, or pasted straight from a mail
  client ("Anna Schmidt <anna@…>; …"). Everyone on the list opens the same URL, and each
  of them still has to type their own address and the code sent to it, so forwarding the
  link to somebody who is not on the list gets them nowhere.
- People can be added to an existing link, and removed from it, without the URL
  changing. Removing someone ends their open session and invalidates a code they were
  about to type; the others are not affected.
- **Address groups** (new "Address groups" page in the panel): named lists such as
  "Board" or "External auditors" that can be picked when creating a link or adding
  people to one. A group is copied into the link at that moment — editing or deleting
  the group later never changes who can open a link that already exists.
- The delivery page says which address the session was opened with ("Signed in as …"),
  and the panel shows, per person, how many times they opened the link.

### Changed

- **Language is set per person, not per link.** Each address can carry its own language
  code ("anna@example.com de"); addresses without one take the language picked in the
  form. The code e-mail is always written in the person's language. The delivery pages
  switch to it once that person has signed in; before that they speak it only when
  everyone on the link shares one language, and otherwise follow the browser — the page
  must not change language according to the address typed, since that would reveal
  whether the address was on the list.
- **The opening limit counts the link as a whole**, whoever opened it: a link for five
  people with a limit of 3 can be opened three times in total.
- **`CHALLENGE_LIMIT_PER_LINK_PER_HOUR` now applies per person on a link.** For a link
  with one recipient nothing changes; on a shared link one person asking for codes
  repeatedly cannot lock the others out. Likewise, requesting a new code only cancels
  the pending code of the same person.
- The audit log names the person behind every code request, opening and download.

### Upgrading

- The database migration (`004_shared_links.sql`) runs on start-up and turns every
  existing link into a link with its one recipient, keeping their language, the opening
  count and any code or session in progress. Back up the database first; the migration
  cannot be undone without that backup. (0.4.1 takes that backup automatically — upgrade
  straight to it.)

## [0.3.1] - 2026-09-28

### Fixed

- The footer names the product next to its release: "outletbox v0.3.1" rather than a
  bare "v0.3.1" after the operator's own footer text, which made the version read as
  the brand's. Without `BRAND_FOOTER_TEXT`, the instance name is left out when it would
  only repeat "outletbox".

## [0.3.0] - 2026-09-22

### Added

- **The interface speaks all 24 official languages of the European Union** — the panel,
  the recipient pages and the code e-mail. A recipient can now be added in any of them.
  English and Polish are maintained by people who read them; the other 22 have not yet
  been reviewed by native speakers, and corrections are welcome — the wording of the
  code e-mail matters most.
- The footer language switcher is now a menu listing each language by its own name
  (Deutsch, Français, Ελληνικά…). It works without JavaScript, like the rest of the page.
- The project mark appears in the top bar, opposite the operator's own branding.

### Changed

- **Administrators may see the panel in a different language than before.** It used to
  be Polish only for browsers set to Polish first and English for everyone else; it now
  follows the browser's first language whenever it is one of the 24, so a German browser
  gets German. A language the browser only lists further down is still ignored in favour
  of English. Recipients are unaffected: they keep getting the language their link was
  issued in.
- Dates are written the way the chosen language writes them.

## [0.2.2] - 2026-09-21

### Changed

- **The logo travels inside the code e-mail** on SMTP and Microsoft 365 (Graph), as an
  inline attachment, instead of being linked from the instance. The recipient no longer
  has to allow remote images to see it, and the instance no longer learns when a message
  was opened. SES cannot carry attachments through the API used here and keeps linking
  the logo from `PUBLIC_URL`; so does any instance whose logo is over 512 KB.

## [0.2.1] - 2026-09-21

### Changed

- The code e-mail carries the instance branding — the same dark band, logo and accent
  colour as the delivery page — so the message and the page asking for the code are
  recognisably one thing.
- Notes are shown in a monospace face, on the recipient's page and in the panel preview:
  they carry passwords, keys and paths that someone retypes, where 0 and O, l and 1 must
  differ.

### Fixed

- Webmail that shows the HTML part of the e-mail on its own could garble non-ASCII text
  ("Dzień" became "DzieÅ„"); the part now declares its charset.

## [0.2.0] - 2026-09-21

### Changed

- **The application never e-mails the delivery link any more.** An administrator copies
  it from the panel and hands it to the recipient over the channel they already use, so
  the link and the code travel separately and a compromised mailbox alone opens nothing.
  The "e-mail the link" option and the "send a new link" action are gone; "issue a new
  link" still rotates a leaked link, and sends nothing. Migration `002` drops the column
  that recorded sent links; existing links and their opening counts are kept.
- **Each recipient has their own language**, chosen when they are added (migration
  `003`). The code e-mail is written in it whatever browser later asks for the code, and
  the delivery pages follow it until the visitor picks another language.
- The one-time code is typed into six boxes, one digit each; a pasted code is spread
  across them. The form still works with JavaScript switched off.
- **Node 26 is now the minimum.** Operators using the Docker image are unaffected.

### Fixed

- The README warns that Docker Compose silently truncates a secret containing an
  unescaped `$` in an `env_file` — which surfaced only as "535 authentication failed"
  from the mail server.

## [0.1.0] - 2026-09-21

### Added

- First release: an administrator publishes files and notes in a case and issues one
  link per recipient. Holding the link is not access — the recipient types the e-mail
  address the delivery was addressed to, then a one-time code sent to that address.
- A wrong address gets exactly the same page as a right one and nothing is sent, so a
  link does not reveal whom it was meant for. Codes are single use, stored hashed, bound
  to the browser that asked for them and rate limited; `max_opens` caps how many times a
  delivery can be unlocked.
- Mail through SMTP, Microsoft 365 (Graph), Amazon SES, or a `log` driver that sends
  nothing — the default, so a fresh instance cannot mail a real person by accident.
- Admin login with TOTP and recovery codes, local or S3 storage, resumable uploads,
  branding, an audit log, English and Polish.
- Apache-2.0.

[0.7.8]: https://github.com/pan-dolina/outletbox/compare/v0.7.7...v0.7.8
[0.7.7]: https://github.com/pan-dolina/outletbox/compare/v0.7.6...v0.7.7
[0.7.6]: https://github.com/pan-dolina/outletbox/compare/v0.7.5...v0.7.6
[0.7.5]: https://github.com/pan-dolina/outletbox/compare/v0.7.4...v0.7.5
[0.7.4]: https://github.com/pan-dolina/outletbox/compare/v0.7.3...v0.7.4
[0.7.3]: https://github.com/pan-dolina/outletbox/compare/v0.7.2...v0.7.3
[0.7.2]: https://github.com/pan-dolina/outletbox/compare/v0.7.1...v0.7.2
[0.7.1]: https://github.com/pan-dolina/outletbox/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/pan-dolina/outletbox/compare/v0.6.3...v0.7.0
[0.6.3]: https://github.com/pan-dolina/outletbox/compare/v0.6.2...v0.6.3
[0.6.2]: https://github.com/pan-dolina/outletbox/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/pan-dolina/outletbox/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/pan-dolina/outletbox/compare/v0.5.1...v0.6.0
[0.5.1]: https://github.com/pan-dolina/outletbox/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/pan-dolina/outletbox/compare/v0.4.1...v0.5.0
[0.4.1]: https://github.com/pan-dolina/outletbox/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/pan-dolina/outletbox/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/pan-dolina/outletbox/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/pan-dolina/outletbox/compare/v0.2.2...v0.3.0
[0.2.2]: https://github.com/pan-dolina/outletbox/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/pan-dolina/outletbox/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/pan-dolina/outletbox/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/pan-dolina/outletbox/releases/tag/v0.1.0
