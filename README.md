# VaelJS (`vjs`) for Visual Studio

Syntax highlighting for VaelJS (`.vts`, `.vjs`) in Microsoft Visual
Studio (Windows), using Visual Studio's TextMate grammar support.
This repository is the standalone Visual Studio counterpart of
[`vaelworks/vaeljs-vscode-plugin`](https://github.com/vaelworks/vaeljs-vscode-plugin)
and is vendored into the main VaelJS repository as the
`editors/visual-studio` git submodule.

## Contents

- `Grammars/vaeljs.tmLanguage.json` — the TextMate grammar (`scopeName: "source.vts"`, `fileTypes: ["vts", "vjs"]`, `firstLineMatch: "^#!.*\\bvjs(?:-lite)?\\b"`): `vael:*` and `node:*` module specifiers, the `Vael` global, TypeScript/JavaScript keywords, types, strings and template literals (with `${...}` interpolation), comments, numbers, functions, and operators, including `source.ts` for the remaining TypeScript constructs.
- `Grammars/language-configuration.json` — language configuration for the grammar: `//` and `/* */` comments, bracket pairs, auto-closing and surrounding pairs, region folding markers, indentation rules, and the word pattern.
- `vaeljs.pkgdef` — registers the `Grammars` folder under `$RootFolder$\Grammars` so Visual Studio's TextMate engine discovers the grammar.
- `source.extension.vsixmanifest` — VSIX v2 manifest (`Publisher='vaelworks'`, `Identity Id='vaelworks.vaeljs'`).
- `VaelJS.csproj` — SDK-style VSIX project scaffold used by CI to build the `.vsix`.
- `publishManifest.json` — Visual Studio Marketplace publish manifest.

## Prerequisites

Install `vjs` so it is on your `PATH` (see <https://vaeljs.com>).
Visual Studio itself does not run `vjs lsp` through this grammar —
this integration is highlighting/configuration only; use one of the
LSP-capable editors (VS Code, Helix, Emacs, JetBrains, …) for
`vjs lsp` diagnostics and completion.

## Install

### From the Visual Studio Marketplace (VSIX)

Download the latest `.vsix` from the
[Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=vaelworks.vaeljs)
(or from this repository's CI artifacts), then either double-click it
to open the VSIX Installer, or install from the command line:

```bat
"%ProgramFiles%\Microsoft Visual Studio\2022\Community\Common7\IDE\VSIXInstaller.exe" vaeljs.vsix
```

Adjust the Visual Studio edition path (`Community`, `Professional`,
`Enterprise`) to match your installation. Restart Visual Studio, then
open a `.vts` or `.vjs` file to verify highlighting:

```bat
devenv script.vts
```

### Manual install (no VSIX)

Visual Studio loads user TextMate grammars from
`%USERPROFILE%\.vs\Extensions\`. Create (or reuse) a folder for this
grammar and copy both files into it:

```bat
mkdir %USERPROFILE%\.vs\Extensions\vaeljs
copy Grammars\vaeljs.tmLanguage.json %USERPROFILE%\.vs\Extensions\vaeljs\
copy Grammars\language-configuration.json %USERPROFILE%\.vs\Extensions\vaeljs\
```

For example, in PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.vs\Extensions\vaeljs"
Copy-Item Grammars\vaeljs.tmLanguage.json "$env:USERPROFILE\.vs\Extensions\vaeljs\"
Copy-Item Grammars\language-configuration.json "$env:USERPROFILE\.vs\Extensions\vaeljs\"
```

Restart Visual Studio after copying.

## File associations

- `*.vts` and `*.vjs` are picked up by the grammar's `fileTypes` (`["vts", "vjs"]`), and files whose first line is `#!/usr/bin/env vjs` (or `vjs-lite`) match via `firstLineMatch`.
- `vael.jsonc` / `vael.json` manifests: no VaelJS grammar is registered for them here. Open them as JSON/JSONC: Visual Studio treats `.json` as JSON by default; for `vael.jsonc` (which allows `//` comments) use *Open With…* → JSON editor if needed. Do not associate `*.jsonc` wholesale to the VaelJS grammar — it is scoped to `source.vts` TypeScript-like code.
- If `.vts` files open in another Windows editor instead of Visual Studio, fix the Windows shell file association (*Settings → Apps → Default apps → Choose defaults by file extension*) — that is separate from the in-editor grammar registration above.

## Publishing (OIDC Trusted Publishing)

This extension is published to the Visual Studio Marketplace with
GitHub Actions OIDC Trusted Publishing only — no personal access
token secrets are stored in this repository. The publish job
requests `id-token: write` (with `contents: read`), every action is
pinned to an exact commit SHA, and publishing runs
`VsixPublisher.exe … -oidc` against `publishManifest.json`.

Configure the trusted-publisher entry once in the portal:

- **Visual Studio Marketplace** (<https://marketplace.visualstudio.com/manage/publishers/vaelworks> → your extension → *Trusted Publishing*):
  - Organization: `vaelworks`
  - Repository: `vaeljs-vs-plugin`
  - Workflow: `publish.yml`

Publishing is triggered by pushing a `v*` tag that matches the
`Identity Version` in `source.extension.vsixmanifest`, or manually
via *workflow_dispatch* (`dry_run` defaults to `true` and only
builds the VSIX). The build runs on `windows-latest` with MSBuild
in Release configuration and uploads the resulting `.vsix` artifact.

## Building locally

Requires Visual Studio 2022 with the VSIX extension-development
workload:

```bat
msbuild VaelJS.csproj /p:Configuration=Release /p:DeployExtension=false
```
