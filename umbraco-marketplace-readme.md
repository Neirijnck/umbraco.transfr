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

## More

- Source code, development and test setup: [github.com/Neirijnck/umbraco.transfr](https://github.com/Neirijnck/umbraco.transfr)
- Questions, issues and ideas: [GitHub issues](https://github.com/Neirijnck/umbraco.transfr/issues)