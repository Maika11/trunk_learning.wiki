【TRUNK】仮想環境でrails serverするまで

# 下準備
## Vagrant のインストール
公式サイト  
http://www.vagrantup.com/  
上記公式サイトから、vagrantをダウンロードし、インストール。

## VirtualBox のインストール
公式サイト  
https://www.virtualbox.org/  
VirtualBox をダウンロードし、インストール。

# Vagrant sshをするまで
## プロジェクトディレクトリの作成
ここではrails_testという名前にしておきます。
```
$ mkdir rails_test
$ cd rails_test
```
でディレクトリを作成し、その中へ移動。

## Ubuntuのダウンロード
?????

`$ vagrant box list`  
でUbuntuが入ってる場合は必要なし。

### vagrant init
`$ vagrant init ubuntu16.04`

```
A `Vagrantfile` has been placed in this directory.
```
と出る。 

## Vagrantfileの編集
### 確認&修正
以下のように、テキストエディタ(AtomやEmacsなど)で編集します(コメントアウト部分は一部省略)。
```
Vagrant.configure("2") do |config|
  
  config.vm.box = "bento/ubuntu-16.04" #こうなっていることを確認
  
  config.vm.network "forwarded_port", guest: 3000, host: 3000 #修正
  config.vm.network "forwarded_port", guest: 1080, host: 1080 #修正
  
  config.vm.network "private_network", ip: "192.168.33.10" #コメントアウト
  config.vm.synced_folder "./", "/vagrant", nfs: true #修正
  
end
```
### テキストエディタがない場合 → vimを使います！
`vim Vagarntfile`  
と叩くと、Vagrantfileの中身が見られます。  
"I"キーを押すとインサートモードになり、ファイルの編集ができます。  
終わったらEscキーを押します。  
そのまま":w"と叩くと上書き保存、":q"と叩くとvimを終了し、元のコマンドラインに戻ることができます。  
vimをもっと詳しく知りたい方はググってみてください。


## vagrant up
### vagrantを立ち上げる
`$ vagrant up`  

> Virtual Boxのバージョンが新しいと、この段階で動かない場合が見られる（5.2系）。
5.1.22では動作確認済。なので、Virtual Boxをインストールするときは、バージョンに気をつけて！

もしパスワードを聞かれたら、sudoのパスワードを入力。  
終わったら、  
`$ vagrant ssh`  
でログインできるはず！！

# vagrant sshが終わったら
## 基本ライブラリのインストール
```
$ sudo apt-get update
$ sudo apt-get install -y libcurl4-gnutls-dev libexpat1-dev gettext libz-dev libssl-dev
```

## gitのinstall
```
$ wget https://www.kernel.org/pub/software/scm/git/git-2.5.1.tar.gz
$ tar -zxf git-2.5.1.tar.gz
$ cd git-2.5.1
$ make prefix=/usr/local all
$ sudo make prefix=/usr/local install
$ which git
$ git --version
```

## rbenv の Install
ちょっと時間がかかりますが、気長に待ちましょう。
```
$ cd
$ git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
$ git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
$ sudo apt install -y ruby-dev
$ sudo apt-get install -y autoconf bison build-essential libssl-dev libyaml-dev libreadline6-dev zlib1g-dev libncurses5-dev libffi-dev libgdbm3 libgdbm-dev
```
### ※gitでrbenvを入れる理由
最新のrubyを入れようとした時にrbenvも最新版を持ってくる必要がある。
その際、gitで入れておいた方が、masterを持ってきやすい。

## rbenv で Ruby の install
```
$ sudo apt-get install -y libreadline-dev
$ echo $SHELL
```

`$ vim .bashrc`  
で、末尾に以下を追加。
```
export PATH="$HOME/.rbenv/bin:$PATH"
eval "$(rbenv init -)"
export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"
```
```
$ source ~/.bashrc #またはexit
$ which rbenv
$ rbenv --version
$ sudo apt-get install libffi-dev
$ rbenv install 2.4.1
$ rbenv versions
$ rbenv global 2.4.1
$ rbenv rehash
$ rbenv version
$ which ruby
$ ruby -v #これで2.4.1になることを確認
# 2.4.1じゃない場合
$ source ~/.bashrc #これで確認して2.4.1になっていたらok
$ which gem 
$ gem -v # 2.6.11くらい
```

# rails new までの下準備
## 下準備

## Mysqlのinstall
`$ sudo apt-get install mysql-server`  
途中謎の画面になるが何も入力せずにenterを叩く  
  
root loginができない。。。  
以下で解決！！  

```
$ mysql -uroot
ERROR 1698 (28000): Access denied for user 'root'@'localhost'
```

```
$ sudo service mysql stop
$ sudo rm -fr /var/lib/mysql
$ sudo mkdir /var/lib/mysql
$ sudo chown mysql:mysql /var/lib/mysql
$ sudo /usr/sbin/mysqld --initialize-insecure --user=mysql --datadir=/var/lib/mysql

$ sudo service mysql restart
$ mysql -uroot #これでできるはず
```

`$ echo 'create database trunk_development character set utf8;' | mysql -u root`  

## Bundler install
```
$ rbenv exec gem install bundler
$ rbenv rehash
```


## git clone
以下のコマンドを入力。
```
$ git clone git@github.com:ryusukefuda/trunk-web.git
```
このコマンド後、エラーが出ない場合は、そのまま「$ cd trunk-web」へ。
```
Cloning into 'trunk-web'...
Warning: Permanently added the RSA host key for IP address '192.30.255.113' to the list of known hosts.
Permission denied (publickey).
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
```
もし、上記のようなエラーが出た場合は、まず、ブラウザで[https://github.com/ryusukefuda/trunk-web](https://github.com/ryusukefuda/trunk-web)を開き、右のほうにある「Clone or download」ボタンを押し、「Clone with HTTPS」のURLをコピー(command + C)する。その後、
```
$ git clone https://github.com/ryusukefuda/trunk-web.git #clone以降の記述は、先ほどコピーしたURL
```
その後は、以下のコマンド入力を続ける。

```
$ cd trunk-web
$ sudo mkdir /usr/local/src/bundles
$ sudo chown -R vagrant:vagrant /usr/local/src/bundles
$ bundle install --path /usr/local/src/bundles/trunk-web
```

nokogiriというgemのinstallでerrorしたら、、、
```
$ sudo gem install nokogiri
$ bundle install --path /usr/local/src/bundles/trunk-web
```


次はmysql2が入らない  
`An error occurred while installing mysql2 (0.3.18), and Bundler cannot continue.`  

```
$ cd
$ sudo apt-get install libmysql++-dev
$ cd /vagrant/trunk-web/
$ bundle install --path /usr/local/src/bundles/trunk-web
```

次はrmagickが入らない  
```
An error occurred while installing rmagick (2.15.2), and Bundler cannot continue.
Make sure that `gem install rmagick -v '2.15.2'` succeeds before bundling.
```

```
$ sudo apt-get install imagemagick libmagickcore-dev libmagickwand-dev
$ bundle install --path /usr/local/src/bundles/trunk-web
```


## DBにデータを入れる（本番サーバーからダウンロードします）
```
$ cd
$ mysqldump -u deployer -p -h trunk.coxf5g0syb1x.ap-northeast-1.rds.amazonaws.com trunk_production > dump_trunk_production.sql
# またはふださんからファイルをもらって、/vagrantにコピーした後に
$ cd /vagrant/
$ mysql -uroot -p trunk_development < [dumpファイル名]
# パスを聞かれるが、そのままenter
$ cd /trunk-web/
$ bundle exec rake db:migrate
# ugilfierでerrorがでるので、nodejsをインストール
$ sudo apt-get install nodejs
$ bundle exec rake db:migrate
```

これで完了  

## rails s
`$ bundle exec rails s -b 0.0.0.0`  
[http://0.0.0.0:3000/](http://0.0.0.0:3000/)  
にアクセスすると、
`couldn't find file 'jquery.ui.widget'`  
とエラーになるので、以下を実行  
`$ bundle exec rake attachinary:fetch_fileupload`  

これで完了です！  
`$ bundle exec rails s -b 0.0.0.0`  


# Mailcatcher
## Mailcatcherとは
開発環境で送信されるメールをすべてキャッチしてブラウザでみることができるやつです。  

`$ bundle exec mailcatcher --http-ip=0.0.0.0`  
を実行して、  
[http://0.0.0.0:1080](http://0.0.0.0:1080)にアクセスしたら完了！  

# 便利な小ネタ

## gitの管理はクライアント側で。
githubとのやりとりは、vagrant側でなく、Mac側でやった方がよい。
アカウントをvagrant側で設定したり、公開鍵の登録とかが面倒なので。

## aliasを設定しよう

以下をvagrant側の~/.bashrcの適当なところに貼り付け！

```
alias b='bundle exec'
alias brs='bundle exec rails s -b 0.0.0.0'
alias brc='bundle exec rails c'
```
