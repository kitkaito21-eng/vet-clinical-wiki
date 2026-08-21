# 獣医療 統合臨床画像＆診断Wiki ＋ 症例AI診断支援システム Web公開パッケージ

全10大診療科・45項目完全網羅の臨床Wikiに加え、**症例情報・検査数値・臨床画像から論文準拠の鑑別診断・推奨検査・救急治療プロトコルを提案する「症例AI診断アシスタント」**および**「救急臨床計算機」**を完全統合したWebアプリケーションです。

---

## 📁 パッケージ構成
```text
vet_wiki_web_package/
├── index.html       # 統合Webアプリ本体（臨床Wiki + 症例AI診断 + 救急計算機）
├── manifest.json    # スマホアプリ化（PWA）マニフェスト
├── sw.js            # 完全オフラインキャッシュ用サービスワーカー
├── icons/           # アプリアイコン一式 (SVG / PNG)
├── robots.txt       # プライバシー・非公開設定
├── _headers         # キャッシュ・セキュリティ設定
└── README.md        # デプロイ手順書
```

---

## 🚀 Web公開手順（Cloudflare Pages / Netlify / GitHub Pages）
1. 解凍した `vet_wiki_web_package` フォルダを [Cloudflare Pages](https://dash.cloudflare.com/) や [Netlify Drop](https://app.netlify.com/drop) にドラッグ＆ドロップするだけで即座にオンライン公開されます。
2. スマホ（Safari / Chrome）でURLを開き「ホーム画面に追加」することで、独立した全画面専用アプリとして起動できます。

---

## 🩺 症例AI診断機能の使い方
1. Web画面上部の「🩺 症例AI診断・鑑別支援」タブを開きます。
2. 初回のみ、右上の「⚙️ API設定」から無料の Gemini API Key を保存します。
3. 症例情報（シグナルメント、バイタル、血液検査、画像所見またはX線/エコー画像）を入力して「🚀 AI診断・鑑別提案を実行」をクリックすると、2024〜2026年最新論文に準拠した構造化診断レポートが即座に出力されます。
