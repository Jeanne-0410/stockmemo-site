# ストックメモ 公開サイト

iOS アプリ **ストックメモ** の公開サイト。App Store Connect のサポート URL、
マーケティング URL、プライバシーポリシー URL として使う。

kakewari の `kakeibo-site` と同じ構成。

## 公開先(予定)

```text
https://jeanne-0410.github.io/stockmemo-site/
```

**まだ GitHub リポジトリを作っていない。** 公開するには:

1. GitHub で `stockmemo-site` リポジトリを作る(public)
2. `git remote add origin https://github.com/Jeanne-0410/stockmemo-site.git`
3. `git push -u origin main`
4. リポジトリの Settings → Pages → Source を `main` / `/ (root)` にする

## 構成

- `index.html` — 紹介ページ
- `privacy.html` — プライバシーポリシー(App Store 申請に必須)
- `terms.html` — 利用規約
- `app-ads.txt` — AdMob の認定販売者。kakewari と同じパブリッシャーID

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
- `app-ads.txt` は AdMob がドメイン直下(`https://<domain>/app-ads.txt`)を
  取りに来る。GitHub Pages のプロジェクトサイトはサブパスになるため、
  このままでは AdMob から見つけられない可能性がある。要確認。
