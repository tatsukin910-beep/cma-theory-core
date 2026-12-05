# 関連リポジトリ一覧

運用ルールは [operations.md](operations.md) を参照。正本は Zenodo の Theory Definition v2.1.1（DOI: [10.5281/zenodo.24737914](https://doi.org/10.5281/zenodo.24737914)）。

位置づけ：現行／現行寄り／旧版寄り／研究外

| リポジトリ | 位置づけ | 説明 |
| --- | --- | --- |
| cma-theory-core | 現行 | 正本履歴ハブ（中心） |
| cma-os-v2 | 現行寄り | 証拠記録PWA |
| cma-cognitive-field | 現行寄り | 5層可視化 |
| tatsuki-nakamura | 現行寄り | 公式研究サイト本番（`https://tatsuki-nakamura.com/` / Astro + Cloudflare Workers 稼働中） |
| cma-perception-field-react | 旧版寄り | 可視化プロトタイプ |
| cma-perception-field | 旧版寄り | 可視化プロトタイプ |
| cma-matrix-cylinder | 旧版寄り | 可視化プロトタイプ |
| cognitive-os4.0- | 旧版寄り | OS系の旧版・プロトタイプ |
| cma-visualizer- | 旧版寄り | 可視化系の旧版・プロトタイプ |
| cma-os | 旧版寄り | OS系の旧版・プロトタイプ |
| live-timestamp-terminal | 研究外 | ユーティリティPWA |

---

## ローカル作業コマンド（PowerShell `$PROFILE`）

作業ディレクトリへの移動と状態確認を効率化するため、PowerShell プロファイル（`$PROFILE`）に以下のコマンドを登録している。

### 登録済みリポジトリ移動コマンド
| コマンド | 移動先パス | 実行内容 |
| --- | --- | --- |
| `cma` | `C:\Users\tatsu\.gemini\antigravity\scratch\cma-theory-core` | ディレクトリ移動 ＋ `gcheck` |
| `site` | `C:\Users\tatsu\.gemini\antigravity\scratch\tatsuki-nakamura` | ディレクトリ移動 ＋ `gcheck` |
| `gapi` | `C:\Users\tatsu\.gemini\antigravity\scratch\gemini-interactions-api` | ディレクトリ移動 ＋ `gcheck` |

### `gcheck` 関数（Git管理 / ローカル検証フォルダ両対応）
```powershell
function gcheck {
    if (Test-Path .git) {
        git status -s
        git diff --stat
    } else {
        Write-Host "[ローカル検証フォルダ - Git未管理]" -ForegroundColor Cyan
        Get-ChildItem -Name
    }
}
```
