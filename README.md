# hanafsky/homebrew-tap

Homebrew tap for [kura](https://github.com/hanafsky/Kura), a two-pane terminal file manager that sits beside your coding agents.

```sh
brew install hanafsky/tap/kura
```

Works on macOS (Apple Silicon, Intel) and Linux (x86_64, aarch64; with Homebrew on Linux). On Linux the formula installs the static musl build, so it runs whatever the glibc of the distribution. Upgrade with `brew upgrade kura`.

`Formula/kura.rb` is rewritten by kura's release workflow on every release (from `.github/scripts/homebrew-formula.sh` in hanafsky/Kura); change that script rather than this file.

Docs: <https://hanafsky.com/Kura/docs/install/>

---

kura（エージェントの隣で使うターミナルの 2 画面ファイラ）の Homebrew tap です。`brew install hanafsky/tap/kura` で入ります。macOS と Linux（Linux の Homebrew）に対応。Linux では musl で静的リンクした版を入れるので、ディストリの glibc の版を問いません。`Formula/kura.rb` は kura のリリースのたびに自動で書き換わります。
