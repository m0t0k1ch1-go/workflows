# Reusable workflows for m0t0k1ch1-go

m0t0k1ch1-go 配下の Go リポジトリで共有する、再利用可能なワークフロー。

## 使い方

各リポジトリの `.github/workflows/` に、以下の呼び出し用のワークフローを置く。

`lint.yaml` は staticcheck を、`vulncheck.yaml` は govulncheck を、`go tool -modfile=_tools/go.mod <ツール名>` の形式で実行する。そのため、これらのワークフローを呼び出すリポジトリでは、ツールの依存を管理する `_tools/go.mod` の `tool` ディレクティブに、呼び出すワークフローが実行するツールを登録しておく。

### `lint.yaml`

```yaml
name: lint
on:
  push:
    branches:
      - "**"
jobs:
  lint:
    uses: m0t0k1ch1-go/workflows/.github/workflows/lint.yaml@main
```

### `vulncheck.yaml`

```yaml
name: vulncheck
on:
  push:
    branches:
      - main
  schedule:
    - cron: 0 1 * * *
      timezone: Asia/Tokyo
  workflow_dispatch:
jobs:
  vulncheck:
    uses: m0t0k1ch1-go/workflows/.github/workflows/vulncheck.yaml@main
```

### `test.yaml`

```yaml
name: test
on:
  push:
    branches:
      - "**"
jobs:
  test:
    permissions:
      id-token: write
    uses: m0t0k1ch1-go/workflows/.github/workflows/test.yaml@main
```
