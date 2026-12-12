# ストックメモ 公開サイト

iOS アプリ **ストックメモ** の公開サイト。App Store Connect のサポート URL、
マーケティング URL、プライバシーポリシー URL として使う。

kakewari の `kakeibo-site` と同じ構成。

## 公開先

```text
https://jeanne-0410.github.io/stockmemo-site/
```

**公開済み(2026-08-29)。** `Jeanne-0410/stockmemo-site`(public)/ Pages は
`main` の `/ (root)`。index / privacy / terms / assets すべて 200 を実測。

更新するときは `main` に push するだけ。数十秒で反映される。

## 構成

- `index.html` — 紹介ページ
- `privacy.html` — プライバシーポリシー(App Store 申請に必須)
- `terms.html` — 利用規約
- `join/index.html` — 招待コードの案内ページ(アプリが送る招待の文に入るリンクの行き先)
- `assets/app-icon.png` — アプリのアイコン(512×512)
- `assets/shots/01.webp` 〜 `07.webp` — 画面の絵(App Store のスクリーンショットと同じ絵を、幅 600 に縮めた物)
- `app-ads.txt` — AdMob の認定販売者。kakewari と同じパブリッシャーID

## 見た目(2026-12-12 に作り替えた)

- 色はアプリと同じ: オレンジ `#F28A1E`・白・うすいオレンジ `#FFF1E0`・濃い字 `#2A1A0C`。
  オレンジの上の字は濃い字(6.7:1)。白い字はオレンジの上に置かない(2.5:1 で読みにくい)。
  文字のリンクは `#A84F00`(白地で 5.5:1)。
- CSS は 4 つのページにそれぞれ書いてある(共通のファイルは無い)。色やヘッダを変えるときは 4 つとも直す。
- `assets/` の絵は、StockMemo リポジトリの `store/marketing/site/make_site_assets.py` で作る
  (アイコンは `docs/app-icon/AppIcon-1024.png`、画面の絵は `store/marketing/v5/out/` から)。
  ストアのスクリーンショットを作り替えたら、この台本を回して、ここで commit と push をする。
  枚数や見出しが変わったら、`index.html` の `alt` の文と並びも直す。
- 画面の絵の並びは、狭い画面では横に送り、幅 800px 以上では 4 枚 + 3 枚で全部見せる。

## アプリ本体との整合

本文の元は StockMemo リポジトリ側にある。**ずれたらそちらを正とすること。**

- `docs/privacy-policy.md`
- `docs/terms-of-service.md`

書いてある内容で、実装と特に結びついている点:

- **利用統計は収集していない。** kakewari と違い、そういう仕組みが無い
  (`PrivacyInfo.xcprivacy` の `NSPrivacyCollectedDataTypes` も空)
- **サブスクリプションは無い。** 買い切り ¥980 のみなので、解約の節を置いていない
- 広告は画面下部のバナーのみ。全画面広告は出さない

## 未解決

- サポートアドレスは **kakewari と共用**(`Kakewari.support@gmail.com`)。
  新しいアドレスを作る手間を避けるため、2アプリで1つの受信箱を使う。
  アドレスに `Kakewari` が入るが、実際に受信できることを優先した。
- ~~`app-ads.txt` がサブパスになる問題~~ **解決。確認済み(2026-08-29)。**
  ルートサイト `Jeanne-0410.github.io` に既に `app-ads.txt` があり、
  **パブリッシャーID が StockMemo と同じ** `pub-8202741680195938`。
  同一 AdMob アカウントなので 1 本で両アプリを賄える。
  `https://jeanne-0410.github.io/app-ads.txt` が 200 を返すことを実測。
  **このリポジトリ直下の `app-ads.txt` は実際には参照されない**(残しておいても害はない)。
