# asana2backlog

Asana のタスクを Backlog へ移行するツールです。
移行先の担当者マッピングはスキップしています。

## 環境構築

### 1. 仮想環境の作成とアクティベート

```bash
python3 -m venv venv
source venv/bin/activate  # macOS/Linux
# または
venv\Scripts\activate  # Windows
```

### 2. 依存関係のインストール

```bash
pip install -r requirements.txt
```

**注意**: `urllib3` 2.x 系と`asana`パッケージの互換性の問題を避けるため、`requirements.txt`で具体的なバージョンを固定しています。ファイルダウンロード部分は`requests`ライブラリを使用するように修正済みです。

## 実行方法

```
python3 asana2backlog.py <asana_project_id> <asana_pat> <backlog_space_name> <backlog_api_key> <backlog_project_key>
```

- <asana_project_id>: Asana の Project ID
- <asana_pat>: Asana の Personal Access Token

- <backlog_space_name>: Backlog の Space name
- <backlog_api_key>: Backlog の API key
- <backlog_project_key>: Backlog の Project key

## 注意点

- ユーザーのマッピング

Asana の指定プロジェクトが属する workspace のユーザー一覧と、Backlog の指定プロジェクト内のユーザー一覧とを、メールアドレスで突き合わせます。

- 優先度、カテゴリー、その他のカスタムフィールド

pybacklogpy に状態の一覧を取得する API のラッパーがないので、何らかの設定を行いたい場合は状態取得のところだけ自分で curl か何かで実行して移行先の id を取得してください。(設定しなければ未着手になるようです。)(Create status mapping)
https://developer.nulab.com/ja/docs/backlog/api/2/get-status-list-of-project/#

優先度は asana のカスタム属性で使用していたものがあればそれに合わせて設定しています。設定しなければ中になるので適当にコード修正してください。(Create priority mapping)

単純なマッピングは難しいので適当にコードを修正しての対応が必要です。(Create custom field mapping, set custom fields あたり)
設定すべきカスタムフィールドのプロパティ名も適当に探して設定してください。

- sub task (課題の親子)

Asana のサブタスクは、子課題にしています。Asana ではサブタスクのサブタスクも設定できますが、Backlog では子供の子供は設定できないようなので、全て最初の親課題に紐づけています。

- task の依存関係

Asana での Task の依存関係は Backlog には該当するものがないようなので引き継ぎません。

- task の開始日

Asana には該当するものがないようなので設定されません。

- 添付ファイル

スクリプトを実行しているカレントディレクトリにダウンロードし、その後アップロードします。アップロード後はファイルを削除します。ファイル名が 100 文字を超えているとアップロードできないのでエラー出力します。その場合は適当に手でアップロードするなどしてください。エラー出力した場合はファイルは削除しません。

## トラブルシューティング

### `ModuleNotFoundError: No module named 'urllib3.packages.six.moves'` エラー

このエラーは`urllib3` 2.x 系と`asana`パッケージの互換性の問題が原因です。`requirements.txt`でバージョンを制限しているため、この問題は解決されています。

もし古いバージョンのスクリプトを使用している場合は、最新版に更新してください。

### その他のエラー

パッケージの依存関係で問題が発生した場合は、仮想環境を再作成してください：

```bash
rm -rf venv
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```
