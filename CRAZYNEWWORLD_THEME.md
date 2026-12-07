# Crazynewworld theme for Mastodon 5.0

[日本語は下にあります](#日本語)

The theme of [mastodon.crazynewworld.net](https://mastodon.crazynewworld.net): upstream Mastodon's default look, dark only, made translucent over a wallpaper. Layout and components stay upstream's; only colors and translucency change.

- Dark only, whatever the visitor's system setting says
- Five wallpapers to choose from; each user picks one, and admins set the default for logged-out visitors and users who have not picked one
- The theme colors (indigo, lime, pink, orange, cyan) work as usual

This branch is upstream's `v5.0.0` plus the theme. Cherry-pick it onto your own Mastodon.

## The commits

| Commit | What it adds |
|---|---|
| Let themes force a color scheme and offer wallpapers | Support for `color_scheme:` and `wallpapers:` in `config/themes.yml`: the user's wallpaper setting, the site default wallpaper, and the appearance settings pages. Nothing visible on its own |
| Add Crazynewworld theme | The translucent theme. Without wallpapers, the page shows the theme color's background |
| Add Crazynewworld wallpapers | The five wallpapers |
| (this README) | Not needed on your server |

## Install

In your Mastodon directory (tested on `v5.0.0`; also applies cleanly to `stable-5.0` and `main` as of December 2026):

```bash
git remote add cznw https://github.com/Hanage999/mastodon.git
git fetch cznw cznw-theme-5.0
git cherry-pick v5.0.0..cznw/cznw-theme-5.0~1
RAILS_ENV=production bin/rails assets:precompile
sudo systemctl reload mastodon-web
```

No database migration is needed. If you run Mastodon in Docker, build your image from the result instead of precompiling.

Then pick the theme:

- Site default: `/admin/settings/appearance` → Theme: Crazynewworld, and Default wallpaper
- Each user: `/settings/preferences/appearance` → Theme and Wallpaper

## Use your own wallpapers

Cherry-pick only the first two commits (`v5.0.0..cznw/cznw-theme-5.0~2`) and add your own wallpapers in a commit of your own. `app/javascript/styles/crazynewworld/_wallpapers.scss` explains the steps:

1. Put the images in `app/javascript/styles/crazynewworld/wallpapers/` (dark ones read best)
2. List them in `_wallpapers.scss` as `'name': 'file'`; the first one is the fallback
3. List the same names, in the same order, under `wallpapers:` in the `crazynewworld` entry of `config/themes.yml`
4. Name them under `wallpapers:` in `config/locales/crazynewworld.*.yml`
5. Rebuild the assets

Keeping your wallpapers in their own commit means later updates to the first two commits will not conflict with them.

## Updating Mastodon

Keep the commits on top when you rebase onto a newer Mastodon. The theme styles some of upstream's CSS-module classes, whose names follow their file paths; if upstream moves a file, that part of the theme silently stops applying.

To remove the theme, switch the site default back first. Users who chose it fall back to the site default once it is gone.

## License

The code is under the AGPL-3.0, like Mastodon. The five wallpapers may be used freely, on other servers too.

---

## 日本語

[mastodon.crazynewworld.net](https://mastodon.crazynewworld.net) で使っているテーマです。本家 Mastodon のデフォルトの見た目をベースに、ダークモード固定にして壁紙が透けるようにしました。レイアウトやコンポーネントは本家のままで、色と透け感だけを変えています。

- ブラウザや OS の設定にかかわらず、ダークモード固定
- 5枚の壁紙から選択可能（ユーザーごとに選べて、未ログイン時や未選択時のデフォルトは管理者が設定）
- テーマカラー（indigo・lime・pink・orange・cyan）はそのまま使える

本家の `v5.0.0` にテーマを足したブランチです。自分の Mastodon に cherry-pick して使ってください。

## コミット

| コミット | 中身 |
|---|---|
| Let themes force a color scheme and offer wallpapers | `config/themes.yml` の `color_scheme:` と `wallpapers:` を使えるようにする仕組み。ユーザーの壁紙設定、サイト全体のデフォルト壁紙、外観の設定画面を追加します。これだけでは見た目は変わりません |
| Add Crazynewworld theme | 半透明のテーマ本体。壁紙がなければ、テーマカラーの単色背景になります |
| Add Crazynewworld wallpapers | 壁紙5枚 |
| （この README） | サーバーには不要 |

## 入れ方

Mastodon のディレクトリで実行します（`v5.0.0` で動作確認済み。2026年12月時点の `stable-5.0` と `main` にもコンフリクトなしで適用できます）。

```bash
git remote add cznw https://github.com/Hanage999/mastodon.git
git fetch cznw cznw-theme-5.0
git cherry-pick v5.0.0..cznw/cznw-theme-5.0~1
RAILS_ENV=production bin/rails assets:precompile
sudo systemctl reload mastodon-web
```

DB のマイグレーションは不要です。Docker で動かしている場合は、precompile の代わりにこの状態からイメージをビルドしてください。

あとはブラウザで以下の画面を開いてテーマを選びます。

- サイトのデフォルト: `/admin/settings/appearance` でテーマを Crazynewworld にし、デフォルトの壁紙も選ぶ
- ユーザーごと: `/settings/preferences/appearance` でテーマと壁紙を選ぶ

## 自分の壁紙を使う

最初の2コミットだけを cherry-pick し（`v5.0.0..cznw/cznw-theme-5.0~2`）、壁紙は別コミットとして足してください。手順は `app/javascript/styles/crazynewworld/_wallpapers.scss` の先頭にも書いてあります。

1. 画像を `app/javascript/styles/crazynewworld/wallpapers/` に置く（暗めの画像がおすすめ）
2. `_wallpapers.scss` に `'名前': 'ファイル名'` の形で並べる（最初のものがデフォルトになる）
3. 同じ名前を同じ順で、`config/themes.yml` の `crazynewworld` の中にある `wallpapers:` に並べる
4. `config/locales/crazynewworld.*.yml` の `wallpapers:` に表示名を書く
5. アセットをビルドし直す

壁紙の追加を別コミットに分けておけば、あとで最初の2コミットが更新されてもコンフリクトしません。

## Mastodon を更新するとき

新しい Mastodon にリベースするときは、これらのコミットが本家のコミットの上に来るようにしてください。

このテーマは本家の CSS Modules のクラスにもスタイルを適用しています。そのクラス名はファイルパスをもとに作られるので、本家がファイルを動かすとクラス名が変わり、エラーは出ないままその部分だけスタイルが適用されなくなります。そのときはテーマ側のクラス名を直してください。

テーマを削除するときは、先に管理画面からサイトのデフォルトを元に戻してください。このテーマを選んでいたユーザーも、テーマがなくなればサイトのデフォルトに戻ります。

## ライセンス

コードは Mastodon と同じ AGPL-3.0 です。壁紙5枚は、他のサーバーでも自由に使ってかまいません。
