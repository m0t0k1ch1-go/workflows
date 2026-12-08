# Reusable workflows for m0t0k1ch1-go

m0t0k1ch1-go 配下の Go リポジトリで共有する、再利用可能なワークフロー。

## 使い方

各リポジトリの `.github/workflows/` に、以下の呼び出し用のワークフローを置く。また、`lint.yaml` は staticcheck を `go tool -modfile=_tools/go.mod staticcheck` で実行するため、各リポジトリでは、ツールの依存を管理する `_tools/go.mod` の `tool` ディレクティブに staticcheck を登録しておく。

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
