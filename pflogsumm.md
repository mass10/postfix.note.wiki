##メモ

運用担当者などにはとても良い。

```
# yum install postfix-perl-scripts
```

パッケージの名前を忘れたときは `yum search postfix` すればでてくる。

分析は

```
# pflogsumm /var/log/maillog
```

##注意

- Postfix の運用を始める場合、最初に入れておくこと。パッケージが“postfix に依存している”とマークされているため、`yum` を打つと最新の Postfix を連れてこようとしてしまう。Postfix が入っている環境でこれは不便である。  
- maillog のタイムスタンプ書式が traditional でないと読んでくれない感じがする。
