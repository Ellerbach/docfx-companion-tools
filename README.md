# DocFX Companion Tools

[![Build & Test](https://github.com/Ellerbach/docfx-companion-tools/actions/workflows/build.yml/badge.svg)](https://github.com/Ellerbach/docfx-companion-tools/actions/workflows/build.yml)
[![GitHub release](https://img.shields.io/github/v/release/Ellerbach/docfx-companion-tools)](https://github.com/Ellerbach/docfx-companion-tools/releases)
[![License](https://img.shields.io/github/license/Ellerbach/docfx-companion-tools)](LICENSE)

Build reliable documentation pipelines around [DocFX](https://dotnet.github.io/docfx/) with focused command-line tools for assembling content, validating links, generating navigation, translating pages, and preparing OpenAPI specifications.

Use one tool to solve a specific documentation problem, or combine them into a repeatable CI/CD workflow.

## Support the project

If these tools improve your documentation workflow, you can [sponsor ongoing development and maintenance](https://github.com/sponsors/ellerbach).

## Choose a tool

| When you need to... | Use | What it does |
| --- | --- | --- |
| Combine documentation from multiple repositories or folders | 🧩 [DocAssembler](./src/DocAssembler) | Collects and restructures content, rewrites links, and applies configurable path or content replacements. |
| Generate DocFX navigation from a folder hierarchy | 🗂️ [DocFxTocGenerator](./src/DocFxTocGenerator) | Creates one or more `toc.yml` files with configurable ordering, titles, folder references, and generated index pages. |
| Catch documentation problems before publishing | 🔎 [DocLinkChecker](./src/DocLinkChecker) | Validates local and external links, anchors, pipe tables, and resources; it can also report or remove orphaned attachments. |
| Keep multilingual documentation structures aligned | 🌐 [DocLanguageTranslator](./src/DocLanguageTranslator) | Finds missing localized files and translates complete documents or selected line ranges with Azure AI Translator. |
| Publish OpenAPI content through DocFX | 🔄 [DocFxOpenApi](./src/DocFxOpenApi) | Converts OpenAPI v2 or v3 JSON/YAML into the OpenAPI v2 JSON format expected by DocFX. |

Each tool has its own usage guide and command reference. All tools provide command-line help through `--help`.

## Quick start

The tools require the [.NET 10 runtime](https://dotnet.microsoft.com/download/dotnet/10.0). Install only the tools you need as global .NET tools:

```shell
dotnet tool install --global DocAssembler
dotnet tool install --global DocFxTocGenerator
dotnet tool install --global DocLinkChecker
dotnet tool install --global DocLanguageTranslator
dotnet tool install --global DocFxOpenApi
```

> [!TIP]
> If .NET 10 is not installed but a newer major .NET runtime is available, allow the tool to roll forward to that runtime:
>
> ```shell
> DocLinkChecker --roll-forward Major --docfolder ./docs
> ```
>
> The `--roll-forward Major` option works with any of the companion tools and must appear before the tool-specific arguments.
> Alternatively, set the `DOTNET_ROLL_FORWARD` environment variable. In PowerShell:
>
> ```powershell
> $env:DOTNET_ROLL_FORWARD = "Major"
> DocLinkChecker --docfolder ./docs
> ```
>
> In a Linux or macOS shell, set it for a single command:
>
> ```shell
> DOTNET_ROLL_FORWARD=Major DocLinkChecker --docfolder ./docs
> ```

For example, validate links, attachments, and tables, then generate a DocFX table of contents:

```shell
DocLinkChecker --docfolder ./docs --attachments --table
DocFxTocGenerator --docfolder ./docs --sequence --override --indexing NotExists
```

Non-zero exit codes make the tools suitable for validation gates in automated builds. See each tool's guide for its exact exit-code behavior.

## A typical documentation pipeline

```mermaid
flowchart LR
    Sources[Documentation sources] --> Validate[Validate links and resources]
    Validate --> Assemble[Assemble content]
    API[OpenAPI specifications] --> Convert[Convert for DocFX]
    Assemble --> Generate[Generate toc.yml]
    Convert --> Generate
    Generate --> Build[Build with DocFX]
    Build --> Publish[Publish documentation]
```

The tools are independent, so the pipeline can start with the pieces that fit your repository. Translation can run before validation when localized documentation is part of the build.

## Installation options

### .NET tool

> [!NOTE]
> The tools are built for .NET 10 and expect the .NET 10 runtime to be installed. If only a newer major runtime is available, use the [roll-forward options](#quick-start) described above.

Install a single package globally:

```shell
dotnet tool install --global DocLinkChecker
```

Update it later with:

```shell
dotnet tool update --global DocLinkChecker
```

The package IDs match the tool names listed above.

### Chocolatey

Install all companion tools on Windows with [Chocolatey](https://chocolatey.org/install):

```powershell
choco install docfx-companion-tools
```

### GitHub release

Prebuilt Windows executables are available from [GitHub Releases](https://github.com/Ellerbach/docfx-companion-tools/releases). They are framework-dependent and require .NET 10.

## CI/CD examples

Ready-to-adapt Azure Pipelines examples are included in this repository:

- [Documentation validation](./PipelineExamples/documentation-validation.yml) uses Markdownlint and DocLinkChecker to validate Markdown, links, and attachments.
- [Documentation build](./PipelineExamples/documentation-build.yml) generates the table of contents, builds the DocFX site, and publishes it to Azure App Service.

## Docker

The Dockerfile can package any one of the tools. This example builds and runs DocLinkChecker:

```shell
docker build --tag doclinkchecker:latest --build-arg tool=DocLinkChecker -f Dockerfile .
```

When you mount a host directory for output or generated files, the runtime user needs write access. In the official .NET 10 runtime image, the default non-root user is `app` with UID/GID `1654`; `--user 1654:1654` runs the container as that built-in app account, not as your Windows host user. On Windows, bind-mounted files are commonly governed by Docker Desktop and WSL permissions, so prefer a writable directory inside the container or fix the mounted directory ownership from the WSL side before running the tool.

PowerShell (run as the image's built-in non-root user):

```powershell
docker run --rm --user 1654:1654 -v ${PWD}:/workspace doclinkchecker:latest -d /workspace
```

Linux or macOS (match the host UID/GID):

```shell
docker run --rm --user "$(id -u):$(id -g)" -v "$(pwd):/workspace" doclinkchecker:latest -d /workspace
```

If you do not pass `--user`, use a writable directory inside the container or a bind mount whose ownership matches the container's non-root UID/GID; otherwise writes can fail with `Permission denied`.

## Documentation resources

The repository also contains reusable guidance and examples:

- [Markdown authoring guidelines](./DocExamples/docs/markdown-creation.md)
- [Markdownlint guidelines](./DocExamples/docs/markdownlint.md)
- [End-user documentation guidelines](./DocExamples/docs/enduser-documentation.md)
- [Mermaid and UI-specific elements](./DocExamples/docs/ui-specific-elements.md)

## Contributing

Issues and pull requests are welcome. Keep pull requests focused and add one or more of these labels when the change should appear in the changelog:

| Category | Labels |
| --- | --- |
| 🚀 Features | `feature`, `enhancement` |
| 🐛 Fixes | `fix`, `bug` |
| 📄 Documentation | `documentation` |

If automatic labeling does not run (for example, because a PR has merge conflicts or skips CI), a maintainer can open **Actions > Label PR > Run workflow**, select the default branch, and enter the open PR number.

The repository requires the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0). Build and package all tools from PowerShell with:

```powershell
.\build.ps1
```

The [Build & Test workflow](./.github/workflows/build.yml) restores, builds, and tests each solution individually. Release packaging is automated through the repository's **Release & Publish** workflow; maintainers can reproduce it with `pack.ps1` after running the build script.

### Release publishing setup

The [Release & Publish workflow](./.github/workflows/release-and-publish.yml) uses [NuGet Trusted Publishing](https://learn.microsoft.com/en-us/nuget/nuget-org/trusted-publishing) to obtain a short-lived API key through GitHub Actions OIDC.

Before running a release:

1. On NuGet.org, sign in and open **Trusted Publishing** from your account menu. Create a GitHub policy with:
   - **Policy owner:** the user or organization that owns the packages. The authenticating user must have permission to publish them.
   - **Repository owner:** `Ellerbach`
   - **Repository:** `docfx-companion-tools`
   - **Workflow file:** `release-and-publish.yml` (filename only)
   - **Environment:** leave empty; this workflow does not use a GitHub environment.
   - **Scopes/packages:** configure this single policy to allow publishing new versions of all five package IDs: `DocAssembler`, `DocFxTocGenerator`, `DocLinkChecker`, `DocLanguageTranslator`, and `DocFxOpenApi`. Do not create separate per-package policies. If publishing is rejected because a package is outside the policy scope, retrying will not resolve the rejection; update the policy scope.
2. In GitHub, open **Settings > Secrets and variables > Actions** and add a repository secret named `NUGET_USER`. Set it to the authenticating NuGet.org user's profile name, not an email address or organization name.
3. If repository or organization Actions policies restrict allowed actions, allow `NuGet/login@v1`. The workflow explicitly requests `id-token: write` for OIDC, `contents: write` for releases, and `pull-requests: read` for the changelog.
4. Run **Release & Publish** manually from the trusted release branch (normally `main`). After a successful NuGet publish, delete the obsolete GitHub secret `NUGET_TOOLS` and revoke its old NuGet.org API key if no other publisher uses it.

Keep the `CHOCO_TOKEN` secret: Chocolatey publishing is unchanged and does not use NuGet.org's trusted publishing. No Azure application or client secret is needed.

For additional release protection, configure a GitHub environment with deployment branch restrictions and optional required reviewers, add the same `environment` name to the release job, and set that exact environment in the NuGet policy. Without an environment, the policy does not restrict which branch can run the trusted workflow.

## License

DocFX Companion Tools is licensed under the [MIT License](LICENSE). See [THIRD-PARTY-NOTICES.TXT](THIRD-PARTY-NOTICES.TXT) for third-party notices. Several tools originated from work done with [ZF](https://www.zf.com/).
