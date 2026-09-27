このアプリを起動・公開する際の手順と、必要な環境変数のメモです。

## 💻 ローカル開発での準備（.env.local）

ローカル環境でアプリを実行する前に、プロジェクトのルートディレクトリ（`package.json` がある場所）に `.env.local` ファイルを作成し、以下の内容を記述してください。

```env
RAKUTEN_APPLICATION_ID=あなたのアプリID
RAKUTEN_ACCESS_KEY=あなたのアクセスキー
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

※ `.env.local` は Git の追跡対象外（`.gitignore`）になっていることを確認してください。APIキーを GitHub に公開しないよう注意します。

## 🚀 Vercel（本番環境）の設定

1. Vercel のダッシュボードから、このリポジトリをインポートします。
2. 「Environment Variables（環境変数）」の項目に、以下の値を設定してください。

### 🔑 必要な環境変数（Environment Variables）

| キー名 | 説明・取得方法 |
| :--- | :--- |
| `RAKUTEN_APPLICATION_ID` | [楽天ウェブサービス](https://webservice.rakuten.co.jp/app/list) から取得する「アプリID」です。 |
| `RAKUTEN_ACCESS_KEY` | 楽天ウェブサービスで発行されるシークレットキーです。 |
| `NEXT_PUBLIC_APP_URL` | 本番環境のURL（ `https://vercel.app` ）を入力します。 |

## ⚠️ 注意点
- 楽天APIにはリクエスト回数の制限があるため、過剰なアクセスに注意してください。
- `NEXT_PUBLIC_` がつく変数はブラウザ側からも見えてしまうため、楽天の秘密鍵（ACCESS_KEYなど）には絶対に付けないでください。
