# 大事な事
* レギュレーションをよく読む
* スコア算出ルールをよく読む
* 時間は8時間しかない (10時〜18時)
* やったことがないことはできない
* 普段どおりにやる
* 予選を突破するためには基本的な事+αが必要
* 大きな改修をするなら早めがよい

---

# 作業中の注意点

* 口頭でやり取りすると記録が残らないのでチャットでやり取りする

* Gitで管理するものに関しては作業内容がわかるようにコメントを書く
    * 後でわかりやすいようにスコアの推移も書く
    * コミット単位は小さいほどわかりやすいので、出来るだけ小さい単位でコミットする。ただし、時間がもったいないのであまりこだわり過ぎない

* 放っておくとsshセッションが切れるので、tmuxを使うのもアリ

---

# 参考資料

### kazeburoさん & tagomorisさん

* http://www.slideshare.net/tagomoris/isucon2014
* http://www.slideshare.net/kazeburo/isucon-summerclass2014action2final
* http://www.slideshare.net/tagomoris/isucon20151
* http://www.slideshare.net/tagomoris/isucon20152
* http://www.slideshare.net/kazeburo/isucon-yapcasia-tokyo-2015

### MySQLの実行計画

* http://ameblo.jp/principia-ca/entry-11923272810.html
* http://nippondanji.blogspot.jp/2009/03/mysqlexplain.html
* http://labs.opentone.co.jp/?p=1985


---

# よく使うコマンド

```
sudo supervisorctl restart xxx
sudo systemctl restart xxx
```

---

# 前日までに終わらせておく
- [ ] GitHubにプライベートリポジトリを作って、他のメンバーに権限を付与
- [x] メンバー全員に秘密鍵を配る。isucon7_appの方。 (サーバへのログインと、GitHubのリポジトリへのアクセスに必要)

---

- [x] GitHubにアクセスするための鍵ファイル配置
```
mkdir ~/.ssh
chmod 700 ~/.ssh
vi ~/.ssh/isucon7_app
vi ~/.ssh/isucon7_infra
chmod 600 ~/.ssh/isucon7_app
chmod 600 ~/.ssh/isucon7_infra

vi ~/.ssh/config
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/isucon7_app

Host infra.github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/isucon7_infra
chmod 600 ~/.ssh/config
```

# まつざきの環境セットアップ
- [ ] リポジトリを近いところに変更 __※必要であれば__

```
sudo sed -i".bak" -E "s@http://(us\.|)(archive|security)\.ubuntu\.com/ubuntu@http://ftp.jaist.ac.jp/pub/Linux/ubuntu@g" /etc/apt/sources.list
```

- [ ] ロケールとタイムゾーンの設定 __※必要であれば__

```
sudo locale-gen ja_JP.utf8
sudo dpkg-reconfigure locales
sudo dpkg-reconfigure tzdata
```

- [ ] 必要なツール類をインストール

```
sudo apt-get update
sudo apt-get install vim git sysstat dstat zsh tmux tree curl wget unzip ngrep sysv-rc-conf build-essential linux-headers-$(uname -r) gdebi
```

- [ ] dotfilesセットアップ

```
cd
git clone https://github.com/matsumana/dotfiles.git
ln -s ~/dotfiles/.gitconfig        ~/.gitconfig
ln -s ~/dotfiles/.gitignore_global ~/.gitignore_global
ln -s ~/dotfiles/.emacs.d          ~/.emacs.d
ln -s ~/dotfiles/.gemrc            ~/.gemrc
ln -s ~/dotfiles/.zshrc            ~/.zshrc
ln -s ~/dotfiles/.zshrc.mine       ~/.zshrc.mine
ln -s ~/dotfiles/.zshrc.anyframe   ~/.zshrc.anyframe
mkdir ~/.zsh
cd $_
git clone https://github.com/zsh-users/zsh-completions.git
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git
git clone https://github.com/mollifier/anyframe.git
git clone https://github.com/m4i/cdd.git
```

```
sed -i".bak" -E "s@cyan@green@g" ~/dotfiles/.zshrc
```

- [ ] pecoインストール

```
cd
curl -O -L https://github.com/peco/peco/releases/download/v0.5.1/peco_linux_amd64.tar.gz
tar xvf peco_linux_amd64.tar.gz
sudo cp -i peco_linux_amd64/peco /usr/local/bin
```

---

# 作業手順

- [ ] ソースコードをGitHubで管理

    __必ずプライベートリポジトリにする__

- [ ] 設定ファイルをGitHubで管理

    __必ずプライベートリポジトリにする__

- [ ] MySQLのデータをバックアップ

```
mysqldump -u root データベース名 > dump.sql
```

リストアする時は、CREATE DATABASEした後で以下のコマンドを実行する

```
mysql -u root データベース名 < dump.sql
```

- [ ] ベンチマークツールを動かしてみる (アクセスログの確認、データ量の確認)

    __初期スコアを記録しておく__

- [ ] 実際にブラウザから動かしてみる

- [ ] レギュレーションを3部印刷する (optional)

- [ ] ソースコードを3部印刷する (optional)

- [ ] コードを読んで内容を把握

- [ ] netdataをインストール
  - [ ] https://github.com/firehol/netdata/wiki/Installation  
        bash <(curl -Ss https://my-netdata.io/kickstart.sh)

- [ ] 全てのSQLのスロークエリログを取ってチャットに貼る

```
set global slow_query_log = 1;
set global long_query_time = 0;
set global slow_query_log_file = "/tmp/slow_query.log";
```

- [ ] MySQLのexplainを取る

- [ ] percona-toolkitでスロークエリログを分析

```
http://www.slideshare.net/kazeburo/isucon-yapcasia-tokyo-2015/50
sudo apt-get install percona-toolkit
sudo sh -c 'pt-query-digest /tmp/slow_query.log > /tmp/digest_original.txt'
```

- [ ] kataribeを使ってアクセスログを分析

```
cd
curl -O -L https://github.com/matsuu/kataribe/releases/download/v0.2.0/linux_amd64.zip
mkdir kataribe
cd $_
unzip ../linux_amd64.zip
vim kataribe.toml
cat /usr/local/nginx/logs/access.log | ~/kataribe/kataribe > /tmp/kataribe.txt
```

- [ ] ボトルネックを特定する (SQL, インデックス, スキーマ変更、memcached導入、ページの事前生成)

    __ボトルネックは改善するたびに移っていく__

- [ ] 改善内容の検討、時間と相談して方針決定

- [ ] 実際に改善にとりかかる

---

# インフラ改修作業

- [ ] セキュアOS(AppArmor)無効化

* http://zondeel.hateblo.jp/entry/2014/10/05/115601

- [ ] ファイヤーウォールを無効化

- [ ] my.cnfの場所を探して、/etc/my.cnf以外は削除する (/etcにあるとは限らない。複数ある場合もある)

```
sudo find / -name my.cnf
```

- [ ] ngrepを使ってベンチマークツールがkeep aliveしてるか確認する

```
sudo ngrep -W byline -q port 80
```

- [ ] APサーバをproductionモードにする

- [ ] kernel-param設定

- [ ] memcachedインストール＆設定

- [ ] mysql設定

- [ ] nginxインストール＆設定

- [ ] percona-toolkitでスロークエリログを分析

```
http://www.slideshare.net/kazeburo/isucon-yapcasia-tokyo-2015/50
sudo apt-get install percona-toolkit
sudo sh -c 'pt-query-digest /var/lib/mysql/slow_query.log > /tmp/digest.txt'
```

- [ ] ファイルディスクリプタの上限を増やす

    __Max open filesの値を確認する__

```
cat /proc/nginxやperlアプリケーションサーバのプロセスID/limits
```

- [ ] 全テーブルがInnoDBになっているか確認する

---

# アプリ改修作業
- [ ] SQLを書き換えたら実行計画を毎回確認する

    __バインド変数の部分が?のままだと実行計画が取れないので注意__

- [ ] インデックスを貼る

- [ ] `select *`をやめる

    __テンプレート側も含め、使用項目の洗い出しが必要__

- [ ] JOINをやめてテーブルに項目追加

    __データの更新処理と、ベンチツールの初期データセットアップ処理に修正が必要__

- [ ] N+1問題の解決

- [ ] css, jsはminifyしてもベンチツールでエラーにならないかも。時間があれば試してみる

- [ ] gzipを設定する

- [ ] keepaliveを設定する

---

# 終了1時間前から開始する作業

- [ ] インスタンス情報を登録する

    __ISUCON5予選に使用しているGCP Project ID、ゾーン、インスタンスID__

- [ ] APサーバがproductionモードになっているか確認する

- [ ] 全てのSQLの実行計画を再確認

    __インデックスは使われているか？__

- [ ] MySQLのスロークエリログ出力を止める

- [ ] アプリログの出力を止める

- [ ] nginxログの出力を止める

- [ ] netdata自動起動無効化 systemctl disable netdata.service

- [ ] 一度OSを再起動して、ベンチマークツールが動く状態になっている事を確認する

---

# 終了後にやる作業

- [ ] 秘密鍵をGitHubから削除する
