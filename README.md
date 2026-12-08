# Reusable workflows for m0t0k1ch1-go

m0t0k1ch1-go 配下の Go リポジトリで共有する、再利用可能なワークフローと Taskfile。

## ワークフローの使い方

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

## Taskfile の使い方

`taskfile.yaml` は、各リポジトリにコピーせず、[Task](https://taskfile.dev) のリモート Taskfile として読み込んで実行する。Task は 3.51.1 以降を使う。各リポジトリのルートディレクトリで、以下のように実行する。

```
task -t 'https://github.com/m0t0k1ch1-go/workflows.git//taskfile.yaml?ref=main' <task>
```

Task は、リモート Taskfile を初めて実行するときと、その内容が変わったときに、実行してよいかを確認する。また、リモート Taskfile のキャッシュを、実行したディレクトリの `.task/` に保存する。確認を省き、キャッシュの保存先を 1 箇所にまとめるには、`~/.taskrc.yml` に以下を記載する。

```yaml
remote:
  cache-dir: ~/.task
  trusted-hosts:
    - github.com
```

### `bump-deps`

本体のモジュールと `_tools` モジュールの依存を、最新のバージョンに一括で更新する。
