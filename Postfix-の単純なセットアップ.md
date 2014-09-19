###環境

- CentOS 6.5

###目的

メールサーバー(MTA)を立てます。
これにより、  

- このコンピューター上の OS ユ－ザーにメールが届くようになります。  
- このコンピューター上のアカウント間でメールのやりとりができるようになります。  
- このコンピュータからその他のドメインにメールを発信することができるようになります。  
  
ただし、この手順ではメールを実際に取り出すための仕組み(POP/IMAP)をセットアップしません。メールを取り出して読むためには、Dovecot や Courier-IMAP などのセットアップが必要です。

###注意

メール送信機能の確認などのためにテスト用のサーバーを立てることを想定した手順です。企業内 MTA としての利用には堪えませんのでご注意ください。(具体的には、例えば SMTP 認証の設定、SMTPS の設定、リレーの制限などが必要になります。)

###インストール

```
# yum install postfix
```

###コンフィギュレーション

```
# vim /etc/postfix/main.cf
```

下記のキーを編集。無ければ追加する。

```
# リッスンするインターフェイスを決定します。all と記述すると 0.0.0.0 でリッスンします。127.0.0.1 と記述するとローカルホストから 127.0.0.1 に対する接続しか受け付けなくなります。
inet_interfaces = all

# 自身のホスト名を決定します。(実際の hostname との関係は未確認です。)
myhostname = host.domain.tld

# ドメイン名を決定します。    
mydomain = domain.tld

# 通常は $mydomain にします。
myorigin = $mydomain
    
#
# メールボックスの仕組みを決定します。デフォルトは mbox 形式が適用されます。
#
# mbox 形式は「全てのメッセージを1ファイル」(/var/mail/{user})で管理するため、
#
# ・IO の負担が大きい(=処理が遅い)。
# ・ロックに深い考慮が必要。
# ・万が一何かあると、全てのメッセージが読み出せなくなる可能性がある。
#
# などの理由で敬遠されています。
#
# mbox ではない一般的なものが Maildir 形式です。
#
# Maildir 形式は「1メッセージを1ファイル」で保管します。
#
home_mailbox = Maildir/

# クライアントが接続したときのバナー。Postfix と表示されること自体、大きな問題はありませんが、「隠しておく方が無難」ということになります。     
smtpd_banner = $myhostname ESMTP (unknown)
```

###SELinux の設定

※確認中です...

###netfilter でポート 25 を解放

現在のフィルタリングの状況を確認します。

```
# service iptables status
```

位置を指定して新しいルールを挿入します。位置は REJECT の上です。

```
# iptables --insert INPUT 位置 --protocol tcp --destination-port 25 --jump ACCEPT
```

永続化

```
# service iptables save
```
    
###起動

```
# service postfix start
```
    
###自動起動に設定

```
# chkconfig postfix on
```

> postfix         0:off   1:off   2:on    3:on    4:on    5:on    6:off







