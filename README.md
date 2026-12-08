# Reusable workflows for m0t0k1ch1-go

m0t0k1ch1-go 配下の Go リポジトリで共有する、再利用可能なワークフロー。

## 使い方

各リポジトリの `.github/workflows/` に、以下の呼び出し用のワークフローを置く。

開発用のツール（例：staticcheck）の依存は、本体の `go.mod` ではなく、`_tools/go.mod` の `tool` ディレクティブで管理する。`lint.yaml` は staticcheck を `go tool -modfile=_tools/go.mod staticcheck` で実行するため、各リポジトリの `_tools/go.mod` には staticcheck を登録しておく。`_tools/go.mod` がないリポジトリでは、移行が済むまでの間、本体の `go.mod` に登録した staticcheck を `go tool staticcheck` で実行する。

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
