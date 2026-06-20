# デレガイド 2 for Android

[アイドルマスター シンデレラガールズ スターライトステージ](https://cinderella.idolmaster.jp/sl-stage/)（デレステ）向けの非公式ツールアプリ「デレガイド」の Android 版です。

> [!IMPORTANT]
> 本アプリは非公式であり、バンダイナムコエンターテインメント等とは一切関係ありません

## 重要な注意事項

### ⚠️ 興味本位のものです

デレガイドは本来 iOS アプリであり、こちらの Android 版は [Skip](https://skip.dev/) と AI Agent を使って iOS 版から移植したものです。

Android ネイティブアプリではないですし、開発者は Android 開発にはまったくの初心者であるため、Android に合わない UI、不安定な動作、機能の不具合など、様々な問題が見られると思います。

使用ユーザー数、開発者のモチベや生活状況により、今後の修正やアプデはない可能性も十分あります。
サイドプロジェクトのサイドプロジェクトとして見ていただけたら幸いです。

### ⚠️ ユーザーデータはバックアップされない可能性があります
[Android Auto Backup](https://developer.android.com/identity/data/autobackup) はオンにしていますが、テストしていないため、一度アンインストールして再インストールすると、ユニット編成やマイスタイルなどのユーザーデータが復元されない可能性があります。

### ❓ iOS 版との違い・制限

- ユーザーデータのデバイス間同期
- 言語は日本語のみ
- 未実装の機能
  - カードのお気に入り/フォルダー機能
  - 譜面の自動再生

## 必要環境

- Android 15 以上

> ⚠️ このアプリは **Google Play では配布していません**。
> **Obtainium** を使って GitHub から直接インストールし、自動でアップデートを受け取るのがおすすめです。

---

## Obtainium でインストールする（推奨）

Obtainium は、GitHub などの配布元から直接アプリを取得し、**新しいバージョンを自動でチェックして更新通知**を出してくれるアプリです。一度登録しておけば、デレガイドのアップデートを見逃しません。

### ① Obtainium をインストール

下のいずれかから Obtainium 本体を入手してください。**GitHub Releases 版**が最も更新が早くおすすめです。

| 入手先 | リンク |
| --- | --- |
| GitHub Releases（推奨） | <https://github.com/ImranR98/Obtainium/releases/latest> |
| F-Droid | <https://f-droid.org/packages/dev.imranr.obtainium/> |

### ② デレガイドを Obtainium に追加

#### 方法A：ワンタップで追加（おすすめ）

スマホからこのページを開き、下のボタンをタップしてください。Obtainium が起動し、追加画面が開きます。

[![Add to Obtainium](https://img.shields.io/badge/Obtainium-Add%20App-1e90ff?style=for-the-badge&logo=android&logoColor=white)](https://apps.obtainium.imranr.dev/redirect.html?r=obtainium://add/https://github.com/Lumisilk/DereGuide2-Android-release)

> ボタンが反応しない場合は、次のリンクをブラウザのアドレスバーに直接貼り付けてください：
>
> ```
> obtainium://add/https://github.com/Lumisilk/DereGuide2-Android-release
> ```

#### 方法B：手動で追加

1. Obtainium を開く
2. 上部の「**Add App**（アプリを追加）」を開く
3. 「**App source URL**」欄に次を貼り付け：
   ```
   https://github.com/Lumisilk/DereGuide2-Android-release
   ```
4. 「**Add**」をタップ
5. 読み込みが終わったら「**Install**」をタップしてインストール

### ③ 更新する

新しいバージョンを公開すると、Obtainium が自動で検知して通知します。
通知をタップ →「**Update**」でアップデートできます。

---

## Obtainium 経由じゃないとダメ？
いいえ。[Releases](https://github.com/Lumisilk/DereGuide2-Android-release/releases/latest) ページから APK を直接ダウンロードして手動インストールもできます。
ただしその場合、更新は手動になります。
