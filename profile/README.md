<p align="center">
  <a href="https://github.com/zoltsh/zolt">
    <img src="https://raw.githubusercontent.com/zoltsh/zolt/main/logo.svg" alt="Zolt" width="640">
  </a>
</p>

<p align="center">
  <strong>cargo/uv for Java.</strong>
</p>

<p align="center">
  A fast, self-hosted build tool for dependencies, managed JDKs, builds, tests,
  workspaces, packaging, publishing, native images, and CI.
</p>

<p align="center">
  <a href="https://github.com/zoltsh/zolt#install">Install</a>
  <span> · </span>
  <a href="https://github.com/zoltsh/zolt#start">Quick start</a>
  <span> · </span>
  <a href="https://github.com/zoltsh/zolt/blob/main/USAGE.md">Documentation</a>
</p>

## Install

```sh
curl --proto '=https' --proto-redir '=https' --tlsv1.2 -fsSL \
  https://dist.zolt.sh/install.sh | sh
```

## Start

```sh
zolt init hello
cd hello
zolt test
zolt package
```

## Projects

| Project | What it does |
| --- | --- |
| [zolt](https://github.com/zoltsh/zolt) | The build tool, CLI, documentation, and compatibility contracts. |
| [releases](https://github.com/zoltsh/releases) | Signed Zolt builds, release channels, and distribution policy. |
| [setup-zolt](https://github.com/zoltsh/setup-zolt) | Installs and caches Zolt in GitHub Actions. |
| [submit-dependencies](https://github.com/zoltsh/submit-dependencies) | Submits a Zolt dependency graph to GitHub. |
| [update-dependencies](https://github.com/zoltsh/update-dependencies) | Creates verified pull requests for Zolt dependency updates. |
| [jarproof](https://github.com/zoltsh/jarproof) | Finds JAR conflicts and compatibility failures before production. |

## Contributing and security

Contributions are welcome in each project's repository. Please report suspected
vulnerabilities privately using the instructions in
[SECURITY](https://github.com/zoltsh/zolt/blob/main/SECURITY.md).
