##pflogsumm

運用担当者などにはとても良い。

```
# yum install postfix-perl-scripts
```

パッケージの名前を忘れたときは `yum search postfix` すればでてくる。

分析は

```
# pflogsumm /var/log/maillog
```
