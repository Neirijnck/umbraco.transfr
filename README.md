![Transfr](https://raw.githubusercontent.com/Neirijnck/umbraco.transfr/master/src/Neirijnck.Transfr/icon-128.png)

# Transfr

Content compare for Umbraco 17 and 18: compare the content and media trees of two environments side by side, see a field-level diff per node or media item, and copy nodes and media from one environment to another, key-preserving and always via a dry run first.

- NuGet: `Neirijnck.Transfr`
- Umbraco: 18.1.0 and later 18.x with Transfr 18.x, or 17.7.0 and later 17.x with Transfr 17.x; the remote too, on the same Umbraco major
- Versions: the major version follows Umbraco's, so Transfr 18.x is for Umbraco 18 and 17.x for Umbraco 17 (1.0.x were the first releases for Umbraco 17). Changes per version: [CHANGELOG.md](https://github.com/Neirijnck/umbraco.transfr/blob/master/CHANGELOG.md)
- Licence: MIT

![A copy from start to finish: compare the trees, tick a new page, dry run (its image comes along), transfer, and the page sits in the same place on both sides](https://raw.githubusercontent.com/Neirijnck/umbraco.transfr/master/assets/screenshots/transfer.gif)

## Quick start

1. **Install** it on the environment you work in (your machine or acceptance). On first boot it gives its section to the Administrators group and creates its table, `transfrCopyHistory`.
   ```bash
   dotnet add package Neirijnck.Transfr
   ```
   That takes the newest version, which is for the newest Umbraco major. On Umbraco 17, add `--version` with the newest 17.x (see the versions on NuGet).
2. **On the other environment** (the remote; nothing is installed there): create a user group and an API user with client credentials, as in [Setting up a remote](#setting-up-a-remote).
3. **Connect**: in *Transfr › Remotes*, enter the remote's address, client id and secret (allowed in Development and Local), or add it to the configuration: see [Connecting a remote](#connecting-a-remote).
4. **Compare**: in the Content view, choose **Compare everything**.
5. **Copy**: tick what you want, choose **Dry run**, check the result, then **Transfer**.

Try it first on environments you can restore.

## What it does

Installed on the environment you work in, it talks to the remote through the remote's own Management API, as an API user you create there.

- **Compare** the content and media trees here and on the remote, by key: what exists on one side only, lives under another parent, sits in another order or changed.
- **Diff** a node or media item on both sides, property by property and block by block, with the changed words marked.
- **Copy either way**, to the remote or from it: nodes (with everything below them, if you like), only some of their fields, and the media they use, with the same keys and in the same place among their siblings.
- **Dry run first**: per node and media item, create, update, unchanged, conflict or refused, with the reason. A transfer carries out exactly that dry run.
- **History** of every transfer, either way: when, by whom and what.

## Safety

- **Additive only**: nothing is ever deleted, unpublished or moved, here or on the remote. Every request to the remote is checked against a fixed list of allowed calls, and the remote's API user lacks the permissions to delete, unpublish or move documents. Umbraco has no such permissions for media, so for media the fixed list is the guard.
- **Exactly the dry run**: a transfer is refused when either side changed since its dry run. Transfr plans again on the server and writes only what that plan says.
- **Conflicts**: a node or media item changed on the side being written to since the last copy, either way, is skipped unless you choose to overwrite it. Sorting counts as a change, since Umbraco saves the sorted nodes again.
- **Schema check**: a node whose document type, or anything it uses, is missing or different on the other side can't be copied. A remote that was installed separately, so that the same document types have other keys, is refused as a whole.
- **Copying here** writes as you, through Umbraco's own editing services, and needs your permissions on every item it writes. It is allowed in `Development` and `Local`, elsewhere only when `Transfr:AllowPull` is true.
- Administrators only, one transfer per remote at a time, and an environment without remotes shows no Transfr UI.

## Setting up a remote

Give the remote's API user the least it needs, so the remote itself refuses anything destructive:

1. A user group with the sections **Content** and **Media**, all languages, start nodes at the root, and only these document permissions: Read, Create, Update, Publish, Sort, and read/write property values. Not Delete, Unpublish or Move, and no Settings section: Transfr reads the document and data types it checks without it.
2. An **API user** in that group.
3. **Client credentials** for that user. The client id must start with `umbraco-back-office-`.

The environment Transfr is installed on must reach the remote: a developer machine can reach a hosted site, not the other way round. To copy media from the remote, it must serve them publicly at `/media/<folder>/<file>`, Umbraco's default.

## Connecting a remote

**At runtime**: in *Transfr › Remotes*, enter a name, the remote's address, the client id and the client secret, and choose **Connect**. The connection is kept in server memory, for your user only, until you disconnect it or the site restarts. Allowed in `Development` and `Local`, elsewhere only when `Transfr:AllowRuntimeRemotes` is true.

**In configuration**, for remotes you use every day, in a file or secret store that is never committed:

```json
{
  "Transfr": {
    "Remotes": [
      {
        "Alias": "staging",
        "Name": "Staging",
        "BaseUrl": "https://staging.example.com",
        "ClientId": "umbraco-back-office-transfr",
        "ClientSecret": "<the client secret>"
      }
    ]
  }
}
```

`BaseUrl` is the site root, over https (plain http only for this machine). To allow copying from a remote to this environment outside `Development` and `Local`, add `"AllowPull": true` to the same `Transfr` section.

## Using Transfr

The Transfr section has four views: Content, Media, History and Remotes.

### Content

This environment's content tree next to the remote's, with every difference marked.

![The Content view: this environment's tree next to the remote's, with changed nodes, a node in another order and nodes on one side only marked](https://raw.githubusercontent.com/Neirijnck/umbraco.transfr/master/assets/screenshots/compare.png)

- **Compare everything**, or the button on a node, compares a whole branch at once and opens the tree down to each difference.
- Click a node that is on both sides to see both versions, property by property and block by block.

  ![The diff panel: one node on both sides, with the changed words in the rich text and in a block marked](https://raw.githubusercontent.com/Neirijnck/umbraco.transfr/master/assets/screenshots/diff.png)

- **To** or **From** above the trees picks the way; tick nodes in the tree you copy from, on their own or with everything below them.

  ![Copying from the remote: From chosen above the trees, a page that is only on the remote ticked in the remote's tree, and the dry run ready to copy it here](https://raw.githubusercontent.com/Neirijnck/umbraco.transfr/master/assets/screenshots/pull.png)

- To copy only some fields of a node, tick them in its diff. They are published only where both sides are published without unpublished changes, so nobody's draft goes live.
- **Dry run** shows per node and media item what the copy would do and why, and which languages it publishes. Tick **Overwrite** on a conflict to replace it anyway, then choose **Transfer**.

### Media

The media trees side by side, compared the same way: file, focal point, crops and other values. Media items and folders can be ticked on their own and join the same selection as the nodes. Clicking one that is on both sides shows both, images included.

![The Media view: this environment's media tree next to the remote's, with a changed image and an image only here, ticked for a copy](https://raw.githubusercontent.com/Neirijnck/umbraco.transfr/master/assets/screenshots/media.png)

### History

Every transfer with a remote, either way: which way, when, by whom, and what it created or updated.

![The History view: two transfers to the remote, each with its time, user and the nodes it created or updated](https://raw.githubusercontent.com/Neirijnck/umbraco.transfr/master/assets/screenshots/history.png)

### Remotes

The remotes, a connection test per remote, and the form to connect one at runtime.

## Current limitations

- Fields can only be copied to a node the side being written to has already.
- A media item is compared by its data, not by its file: a file replaced by another with the same name, size and dimensions shows as unchanged.
- A media file is copied from the remote only when the remote serves it publicly at `/media/<folder>/<file>`; while it is copied, it is held in memory.
- A node that references a member can't be copied: members are never copied.
- Both environments must come from the same installation (for example staging restored from production), so their document types share keys.
- Measured against Umbraco 18.1.0 and 18.2.1 (Transfr 18.x) and 17.7.0 (Transfr 17.x), with both sides on the same version. A remote on another Umbraco major is not supported: the two answer in slightly different shapes. A remote on Umbraco 18.0.x can be compared but can't receive copies: it lacks the endpoints that save and publish in one step.

## Roadmap

Planned, not in this version:

- **Compare with…**: an action on a content node that opens the compare at that branch.

## Repository layout

| Path | What |
|---|---|
| `src/Neirijnck.Transfr` | The package: Razor class library with Management API controllers and the backoffice client (`Client/`, Vite + Lit) |
| `src/Neirijnck.Transfr.Core` | Pure logic (tree diff, value comparison, planning). No Umbraco reference |
| `tests/Neirijnck.Transfr.Core.Tests` | Unit tests for Core |
| `tests/Neirijnck.Transfr.TestSite` | Umbraco site (the version this branch builds against) referencing the package |

## Development

Requirements: .NET 10 SDK, Node 22.22.0 (`src/Neirijnck.Transfr/Client/.nvmrc`), and PowerShell 7 (`pwsh`) for the scripts in `tools/`. Windows PowerShell 5.1 refuses them. `@umbraco-cms/backoffice` (17.7 and 18.2) declares Node 24.13+ and npm 11+; npm warns about that on Node 22, and the client builds and runs fine with it.

1. Copy `tests/Neirijnck.Transfr.TestSite/appsettings.local.example.json` to `appsettings.local.json` and fill in the admin email and password for the unattended install. The file is gitignored.
2. Run the test site.

```bash
dotnet run --project tests/Neirijnck.Transfr.TestSite
```

`dotnet build` also builds the backoffice client (`npm ci` + `npm run build`). Pass `-p:SkipClientBuild=true` to skip that step.

Checks for the client, run from `src/Neirijnck.Transfr/Client`:

```bash
npm run typecheck
```

```bash
npm run lint
```

```bash
npm test
```

```bash
npm run format:check
```

The client's `package.json` overrides two transitive versions so that `npm audit` stays clean: `js-yaml` (pinned to a vulnerable version by `@hey-api/openapi-ts`, the client generator) and the `dompurify` that `monaco-editor` pins (through `@umbraco-cms/backoffice`). Both are development dependencies and neither reaches the bundle: the generator never ships, and the backoffice package is external to the bundle (the CMS serves its own). `npm audit fix` can't lift exact pins without major downgrades, hence the overrides; drop each one once its parent no longer pins a vulnerable version.

To build the NuGet package (Release, client included) into `artifacts/`, which is gitignored:

```bash
dotnet pack src/Neirijnck.Transfr/Neirijnck.Transfr.csproj -c Release -o artifacts
```

The version is `VersionPrefix` in the project file; `src/Neirijnck.Transfr/Client/public/umbraco-package.json` must carry the same version, and `CHANGELOG.md` a section for it (unit tests check both). The package records the commit it was packed from.

CI (`.github/workflows/ci.yml`) runs the client checks, the build and the tests on every push to `master` or a `feature/**` branch, on every version tag and on every pull request.

### Releases

From 17.0.0 on, the major version is the Umbraco major the package supports: 17.x for Umbraco 17, 18.x for Umbraco 18. Each supported Umbraco major has a branch `feature/NN` (`feature/17` for Umbraco 17) that its versions are tagged on; `master` holds the newest major. A fix goes to the oldest branch that needs it first and is then merged forward.

To release, raise `VersionPrefix` (and `umbraco-package.json`) on that branch, move the changelog's notes under a `## [X.Y.Z] - date` heading, push, and tag the commit `vX.Y.Z` (push the tag, or create a GitHub release with that new tag). After the checks pass, CI:

1. refuses a tag that isn't `v` + `VersionPrefix`, or a version whose major isn't the Umbraco major in `Directory.Packages.props`;
2. takes the release notes from that version's `CHANGELOG.md` section (and refuses when there is none);
3. packs and pushes to nuget.org through Trusted Publishing (an existing version makes the push fail, never pass silently);
4. creates the GitHub release "Transfr X.Y.Z" with those notes when it doesn't exist yet, marked as latest only for the newest major. A release made by hand is left as it is.

That needs a Trusted Publishing policy on nuget.org for this repository and `ci.yml`, and a repository secret `NUGET_USER` holding the nuget.org user name.

The Umbraco Marketplace shows `umbraco-marketplace-readme.md` instead of this README: a copy of the part above **Repository layout** (without the logo), followed by links. Change both together; a unit test checks that the copy matches.

To regenerate the TypeScript API client, keep test site A running (see below) and run:

```bash
npm run generate-client --prefix src/Neirijnck.Transfr/Client
```

## Test environments

Three throwaway Umbraco sites under `.sites/` (gitignored), each with its own SQLite database, media and logs:

| Site | URL | What |
|---|---|---|
| A | https://localhost:44371/umbraco | Fresh install, seeded with test schema and content. The local environment: connect B and C at runtime (the start script prints the client id and secret), or start it with `-ConfiguredRemotes`. It runs as `Development`, so copying from B or C to it is allowed |
| B | https://localhost:44372/umbraco | Copy of A's database and media: same keys. Diverge it by editing in its backoffice. Acts as a deployed remote: no Transfr UI |
| C | https://localhost:44373/umbraco | Separate fresh install, seeded the same way: same aliases, different keys. Acts as a deployed remote: no Transfr UI |

Create them (requires `appsettings.local.json`, see above), then check how their keys relate:

```powershell
./tools/new-test-sites.ps1 -Force
```

```powershell
./tools/compare-test-site-keys.ps1
```

Start all three. The script builds once, starts the sites, and prints the client id and secret for connecting B or C from A. Ctrl+C stops all three:

```powershell
./tools/start-test-sites.ps1
```

Or start one site in the foreground. Add `-NoBuild` while other test sites are running, so a build doesn't rewrite what they serve:

```powershell
./tools/start-test-site.ps1 -Name A
```

Every test site also gets the API user a remote needs (see [Setting up a remote](#setting-up-a-remote)), with the client id and secret from `TransfrTestSite:ApiUser` in `appsettings.local.json`; the test sites create it in code (`tests/Neirijnck.Transfr.TestSite/Seeding/TestApiUserSeeder.cs`). With a site running, check that its API user can read but is refused everything the tool never does:

```powershell
./tools/probe-test-site-api-user.ps1 -Name B
```