# Bespok3d

**Look mom, custom printer and no SSH.**

Bespok3d is a plugin manager for Klipper printers that runs on **stock firmware**. No flashing, no
root shell, no soldering iron. You install the desktop app, it finds your printer on the network,
and from then on adding a camera, RFID spool tracking, Spoolman, a remote screen or a web interface
is a click.

The Snapmaker U1 is the first printer supported. The system is printer agnostic by design: a printer
is described by an adapter, and anyone can write one.

## Start here

| I want to | Go to |
| --- | --- |
| See what it is | [bespok3d.app](https://bespok3d.app/) |
| Read how to use it | [Docs](https://bespok3d.app/docs/) |
| See what is new | [Release announcements](https://bespok3d.app/docs/releases/) |
| Use it | [Bespok3d-desktop releases](https://github.com/Bespok3d/Bespok3d-desktop/releases): macOS, Windows and Linux builds |
| Try plugins that need the next Bespok3d | [Bespok3d Staging](https://github.com/Bespok3d/Bespok3d-desktop/releases): the Staging app reads the Live and Staging lists |
| See what plugins exist | Open the app's store, or browse the [repositories](https://github.com/orgs/Bespok3d/repositories) |
| Report a problem with the app | [Bespok3d-desktop issues](https://github.com/Bespok3d/Bespok3d-desktop/issues) |
| Report a problem with a plugin | That plugin's own repository |
| Talk, ask, get help | [Bespok3d Discord](https://discord.gg/ErHMzNCHrE): Botspok3d there knows all the docs, answers questions, helps sort issues and reports bugs |
| Ask something | [Discussions](https://github.com/Bespok3d/Bespok3d-desktop/discussions) |

## This is a beta

The base system is built and it runs on real printers: enrolment, the plugin format, the on-printer
daemon, the registry, packaging and signing are all in place. We opened as a beta out of caution,
not because something is missing. Conventions may still be refined while real printers and real
users tell us things our own bench cannot. Where a change breaks something you already installed,
migrating you is our job, not yours.

## Live and Staging

Bespok3d has two plugin lists, Live and Staging. Both carry all five release channels: LTS, Stable, RC, Testing and Experiment. The channel says how stable a plugin is. The list says what it needs to run. Live is for plugins that need only their author and their users, experiments included. Staging is for plugins that need something Bespok3d does not support on Live yet, such as running as root or patching a binary. They are built and checked on Staging and go to Live when the Staging release goes live.

## How the pieces fit

| Piece | What it is |
| --- | --- |
| **Bespok3d-desktop** | the app you run on your computer: discovery, enrolment, the plugin store |
| **daemon** | the small service that lives on the printer and does the actual installing |
| **adapters** | what teaches the system about one printer model |
| **plugins** | the things you install, one repository each, published by whoever wrote them |
| **main-index** | the published catalogue every plugin plugs into |
| **lib_bespok3d** | the shared contract the other repositories agree on |

## Contribute

Anyone can publish a plugin, and anyone can write an adapter for a printer we have never seen. You
do not need our permission and you do not join anything: you publish from your own repository, under
your own name, and the index links to it.

Each repository carries its own `CONTRIBUTING.md` with what its gate expects. Start there. Packages
are signed, which proves who published something. It is never a gate on whether you may.

## Publish your plugin: cheat sheet

You need a GitHub account and your plugin in its own repository. In your source `manifest.json`,
leave `"publisher": "PLACEHOLDER"`: the build writes your key fingerprint in.

Steps 1 to 3 can be done in the Bespok3d app or by hand with `gpg`. Pick one.

### 1. Make a signing key

**In the app:** Settings, Keys, **Generate new**. The key's row shows its fingerprint.

**By hand:**

```sh
gpg --full-generate-key                          # ECC, Curve 25519, expiry 2y, NO passphrase
gpg --list-secret-keys --keyid-format=long       # the 40-character line under "sec" is your fingerprint
```

### 2. Publish your public key

Bespok3d looks for your key in a public repository named `bespok3d-publisher` on your account, at
`keys/<fingerprint>/key.asc` (fingerprint in lowercase).

**In the app:** Settings, Git Host, connect GitHub. Then Settings, Keys, on your key's row,
**Publish to** your account. The app puts the file in the right place for you.

**By hand:**

```sh
gpg --armor --export <fingerprint> > key.asc
```

Commit `key.asc` to your public `bespok3d-publisher` repository at `keys/<fingerprint>/key.asc`.

### 3. Give the private key to your plugin repository

**In the app:** Settings, Keys, on your key's row, **Download key**, **Private key**. Save it as
`signing-key.asc`.

**By hand:**

```sh
gpg --armor --export-secret-keys <fingerprint> > signing-key.asc
```

In your plugin repository: Settings, Secrets and variables, Actions. Add `REGISTRY_SIGNING_KEY` with
the whole content of `signing-key.asc`. Delete the file once step 4 is done. Never commit it.

Add a second secret, `CONTRIBUTOR_TOKEN`: a token from your own GitHub account that can fork
`Bespok3d/main-index` and open a pull request. It needs no write access to our repositories.

### 4. Build and check the `.b3` on your machine

```sh
npm install -g @bespok3d/builder
b3-builder build --unit plugin --source . --out dist --atom-repo <you>/<your-repo> --sign <fingerprint>
unzip -p dist/<name>-<version>.b3 manifest.json | jq -r .publisher   # must print your fingerprint
```

`--sign` takes your fingerprint (key in `gpg`) or the path to `signing-key.asc` (key from the app).
Use `--unit repo` if your repository holds several plugin folders.

### 5. Add the release workflow

`.github/workflows/release.yml`. Pin each `uses:` to a full commit SHA.

```yaml
name: release
on:
  push:
    tags: ['plugin-*-v*']
jobs:
  release:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@<commit-sha>
        with:
          fetch-depth: 0
      - uses: Bespok3d/b3-builder@<commit-sha>          # builds, signs and releases the .b3 and its atom
        with:
          unit: plugin                                 # or: repo
          atom-repo: ${{ github.repository }}
          signing-key: ${{ secrets.REGISTRY_SIGNING_KEY }}
      - uses: Bespok3d/main-index/.github/actions/register-atoms@<commit-sha>   # opens the atom PR
        with:
          submission: pull-request
          contributor-token: ${{ secrets.CONTRIBUTOR_TOKEN }}
          atoms-dir: dist
```

### 6. Release

```sh
git tag plugin-<name>-v<version> && git push origin plugin-<name>-v<version>
```

The workflow releases your `.b3`, then opens a pull request from your fork against
`Bespok3d/main-index` branch `main`, holding only your `atoms/<name>.atom.json`. Its check must be
green, and every commit needs a `Signed-off-by` line. A maintainer reviews and merges it; then your
plugin shows in the app's store.

### Useful links

| Topic | Doc |
| --- | --- |
| Your first plugin, start to finish | [Plugin zero to hero](https://github.com/Bespok3d/b3-builder/blob/dev/doc/plugin-zero-to-hero.md) |
| The full publishing guide | [Publishing a plugin](https://github.com/Bespok3d/b3-builder/blob/dev/doc/publishing-a-plugin.md) |
| Keys and signing in detail | [Signing a plugin](https://github.com/Bespok3d/b3-builder/blob/dev/doc/signing-a-plugin.md) |
| What goes in `manifest.json` | [Anatomy of the manifest](https://github.com/Bespok3d/b3-builder/blob/dev/doc/anatomy-of-the-manifest.md) |
| Test on your own printer before release | [Local testing](https://github.com/Bespok3d/b3-builder/blob/dev/doc/local-testing.md) |
| The release workflow inputs | [GitHub Actions](https://github.com/Bespok3d/b3-builder/blob/dev/doc/github-actions.md) |
| How the index is built | [main-index](https://github.com/Bespok3d/main-index) |

## Licence

The desktop app is AGPL-3.0-or-later. Other repositories carry their own licence file; check the
repository you are in.

Bespok3d is a project of the Bespok3d Organisation, which is not a legal entity. Copyright is held
by the individual authors.
