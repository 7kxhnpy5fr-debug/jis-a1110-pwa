
JIS A 1110 PWA 一式
====================

このZIPは、GitHub Pagesや社内Webサーバに配置するだけでスマホ/PCにインストールできるPWAの最小構成です。

フォルダ構成:
- index.html … 完全版（PWA対応、識別情報保存、CSV/PDF出力、印刷1ページ化）
- manifest.json … アプリのメタ情報
- service-worker.js … オフライン用キャッシュ
- icons/icon-192.png, icons/icon-512.png … アイコン雛形

公開手順（GitHub Pages）:
1) GitHubでPublicリポジトリを作成
2) これらのファイルをアップロード（Commit）
3) Settings → Pages → Source: Deploy from a branch / Branch: main / root を設定
4) 数分後に https://<username>.github.io/<repo>/ で公開

PWA更新のコツ:
- service-worker.js の CACHE_NAME を更新（例: v1→v2）
- 変更後にアップロード（Commit）
- ユーザーはリロードで新バージョンへ（バナー案内を入れると親切）

ローカル動作確認:
- Pythonがある場合: `python -m http.server 8080` → http://localhost:8080/index.html
- 直接 file:// で開くとSWが動かずインストール不可

