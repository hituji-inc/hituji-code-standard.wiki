PHP ソースコードの[コード規約](https://github.com/hituji-inc/hituji/wiki/開発規約#ソースコード規約)が守られているかを、 Git のコミット時に自動で検証させるようにします。

## VM へのインストール方法

セットアップされた VM にユーザー `dev` でログインし、次のワンライナーコマンドを実行します。

```bash
cd /home/dev && git clone https://github.com/hituji-inc/hituji-code-standard && ./hituji-code-standard/bin/install app/hituji
```

ホームディレクトリの `hituji-code-standard` ディレクトリにソースコードが設置され、Git の pre-commit スクリプトが `app/hituji/.git/hooks/pre-commit` へインストールされます。

詳しい使い方などは [README.md](https://github.com/hituji-inc/hituji-code-standard/blob/master/README.md) に記載しています。