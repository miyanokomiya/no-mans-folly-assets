# No-man's folly assets

## External assets
Some assets in this repository are from thrid parties and they are not under the license of No-man's folly project.

### AWS
Icon files in `assets/shapes/aws` are from:
https://aws.amazon.com/architecture/icons/

### Cisco
Icon files in `assets/shapes/cisco` are from:
https://www.cisco.com/c/en/us/about/brand-center/network-topology-icons.html

### Google Cloud
Icon files in `assets/shapes/gcp` are from:
https://cloud.google.com/icons


## Setup
Install Deno: https://docs.deno.com/runtime/manual

## build.ts
Run `build.ts` to generate `index.json` for a target directory:

```
$ deno run --allow-read --allow-write --allow-run build.ts ./assets/TARGET_DIRECTORY
```

- Directory structure is reflected to UI as it is.
- A unique id is generated for each file. Ids are stable across runs — only new or modified files get a new id (detected via `git status`).

### search.json
`search.json` in each target directory has words for searching. The app and the local MCP server read it, and never show the words.

```json
{
  "Arch_Amazon-Simple-Queue-Service_64.svg": {"aka":["sqs"],"tags":["queue","dlq"]}
}
```

- `aka`: Other names for the same thing. The local MCP server ranks them the highest.
- `tags`: Related words.
- Both are optional, and each item can have two or more words. The order doesn't matter.
- Files having the same name in different directories share the words.

Write the words by hand. The script keeps them, and:

- New templates are added with empty tags. Icons aren't added, because their file names are mostly enough.
- Removed files are dropped, and the script prints their words. When a file is renamed, move its words to the new name before running the script.

`meta.json` in `assets/templates` is the previous format for old versions of the app. It's no longer updated, and can be deleted when those versions are no longer used.

## External icons
Put icon files under `assets/shapes` and run `build.ts`:

```
$ deno run --allow-read --allow-write --allow-run build.ts ./assets/shapes/TARGET_DIRECTORY
```

## Template SVGs
Put template files under `assets/templates` and run `build.ts`:

```
$ deno run --allow-read --allow-write --allow-run build.ts ./assets/templates/TARGET_DIRECTORY
```

## Useful commands

Delete all files but `*.svg`
```
find ./assets/shapes/NAME -type f ! -name '*.svg' ! -name '*.json' -exec rm -rf {} \;
```

## Local server
Use `http-server` or something.

```
npx http-server -p 8788 --cors ./assets/
```
