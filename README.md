# renovate-config

Shared Renovate presets.

## プリセット

| ファイル                    | 参照名                                                | 内容                        |
| --------------------------- | ----------------------------------------------------- | --------------------------- |
| `default.json`              | `local>yuzu441/renovate-config`                       | 全リポジトリ共通の設定      |
| `languages/typescript.json` | `local>yuzu441/renovate-config//languages/typescript` | TypeScript / npm 向けの設定 |
| `languages/go.json`         | `local>yuzu441/renovate-config//languages/go`         | Go / gomod 向けの設定       |
| `languages/python.json`     | `local>yuzu441/renovate-config//languages/python`     | Python / uv 向けの設定      |

## 使い方

各リポジトリの `renovate.json` の `extends` に、必要なプリセットを並べる。

### 共通設定だけを使う

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>yuzu441/renovate-config"]
}
```

### TypeScript のリポジトリ

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "local>yuzu441/renovate-config",
    "local>yuzu441/renovate-config//languages/typescript"
  ]
}
```

### Go のリポジトリ

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "local>yuzu441/renovate-config",
    "local>yuzu441/renovate-config//languages/go"
  ]
}
```

### Python のリポジトリ

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "local>yuzu441/renovate-config",
    "local>yuzu441/renovate-config//languages/python"
  ]
}
```

### リポジトリ固有の上書き

リポジトリの `renovate.json` に書いた設定は、プリセットの値より優先される。プリセットの値に結合されるのは、Renovate がオプション定義で `mergeable: true` としているもの（`packageRules` など）だけで、それ以外のオプションは配列でも、リポジトリ側の値がプリセットの値を置き換える（`ignorePaths` など）。

置き換わるオプションをリポジトリ側に書く時は、プリセット側の値も含めた全体を書く。例えば `ignorePaths` を足す時は、`config:recommended` の `:ignoreModulesAndTests` が設定する一覧も自分で書き直す。

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>yuzu441/renovate-config"],
  "minimumReleaseAge": "14 days"
}
```

`local>` は Renovate が動いている platform（github.com）からプリセットを探す。github.com 上では `github>` と同じ動作になる。

## 設定の検証

```sh
npx --yes --package renovate -- renovate-config-validator default.json languages/typescript.json languages/go.json languages/python.json
```
