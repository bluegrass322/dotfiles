# dotfiles

## Setup

### mise のインストール

[mise 公式ドキュメントに従い](https://mise.jdx.dev/installing-mise.html)インストール。

### bootstrap の実行

- 先に末尾に `--dry-run` をつけてテストすること
- claude を使用する環境では、末尾に `-E claude --save-env` を付加すること

```sh
~/.local/bin/mise bootstrap \
  --from https://github.com/bluegrass322/dotfiles.git \
  --from-dir ~/dotfiles \
  --config-dir mise \
```

