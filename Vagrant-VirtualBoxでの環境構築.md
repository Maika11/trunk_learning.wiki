仮想環境でrails serverするまで。  
コマンドプロンプトから操作してください。  

## 下準備
### Vagrant のインストール
公式サイト  
http://www.vagrantup.com/  
上記公式サイトから、vagrantをダウンロードし、インストール。
  
### VirtualBox のインストール
公式サイト  
https://www.virtualbox.org/  
VirtualBox をダウンロードし、インストール。  
  

# Vagrant sshをするまで  
## プロジェクトディレクトリの作成
ここではrails_testという名前で。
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
### テキストエディタがない場合 → vim
`vim Vagarntfile`  
と叩くと、Vagrantfileの中身が見られる。  
"I"キーを押すとインサートモードになり、ファイルの編集が可能に。  
終わったらEscキーを押す。  
そのまま `:w` と叩くと上書き保存。  
 `:q` と叩くとvimを終了し、元のコマンドラインに戻る。  
  
vimをもっと詳しく知りたい方はググってみてください。
参考までに：  
https://qiita.com/okamos/items/c97970ab34ff55ff3167#%E4%BD%BF%E3%81%A3%E3%81%A6%E3%81%BF%E3%82%88%E3%81%86
  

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
```
$ sudo apt-get -y install libxslt-dev libxml2-dev
$ echo install: --no-rdoc --no-ri >> .gemrc
$ echo update:  --no-rdoc --no-ri >> .gemrc
```
  
## Mysqlのinstall
`$ sudo apt-get install mysql-server`  
途中謎の画面になるが何も入力せずにenterを叩く  
  
```
$ mysql -uroot
ERROR 1698 (28000): Access denied for user 'root'@'localhost'
```
root loginができない。。。  
以下で解決！！  

```
$ sudo service mysql stop
$ sudo rm -fr /var/lib/mysql
$ sudo mkdir /var/lib/mysql
$ sudo chown mysql:mysql /var/lib/mysql
$ sudo /usr/sbin/mysqld --initialize-insecure --user=mysql --datadir=/var/lib/mysql

$ sudo service mysql restart
$ mysql -uroot #これでできるはず
```
  
## Bundler install
```
$ rbenv exec gem install bundler
$ rbenv rehash
```

### gem の install
共有ディレクトリにgemを入れると変な感じになる。  
```
$ sudo mkdir /usr/local/src/bundles
$ sudo chown -R vagrant:vagrant /usr/local/src/bundles
```
  
## ディレクトリの作成
```
$ cd /vagrant/ # 共有ディレクトリへ
$ mkdir app_name
$ cd app_name
```
  
## bundle init
```
$ bundle init
```

Gemfile を以下のように書き換える。
```
# frozen_string_literal: true
source "https://rubygems.org"

git_source(:github) {|repo_name| "https://github.com/#{repo_name}" }

gem "rails", "5.1.1"
```
  
## bundle install
```
$ bundle install --path /usr/local/src/bundles/app_name --jobs=4
$ bundle exec rails new -B -d mysql --skip-turbolinks --skip-test . # 上書きしますか？的なのが出るけど、enterでok
$ vim Gemfile
```  
以下のように書き換える。  
```
source 'https://rubygems.org'

git_source(:github) do |repo_name|
  repo_name = "#{repo_name}/#{repo_name}" unless repo_name.include?("/")
  "https://github.com/#{repo_name}.git"
end


# Bundle edge Rails instead: gem 'rails', github: 'rails/rails'
gem 'rails', '~> 5.1.1'
# Use mysql as the database for Active Record
gem 'mysql2', '>= 0.3.18', '< 0.5'
# Use Puma as the app server
gem 'puma', '~> 3.7'
# Use SCSS for stylesheets
gem 'sass-rails', '~> 5.0'
# Use Uglifier as compressor for JavaScript assets
gem 'uglifier', '>= 1.3.0'
# See https://github.com/rails/execjs#readme for more supported runtimes
gem 'therubyracer', platforms: :ruby

# Use CoffeeScript for .coffee assets and views
gem 'coffee-rails', '~> 4.2'
# Build JSON APIs with ease. Read more: https://github.com/rails/jbuilder
gem 'jbuilder', '~> 2.5'
# Use Redis adapter to run Action Cable in production
# gem 'redis', '~> 3.0'
# Use ActiveModel has_secure_password
# gem 'bcrypt', '~> 3.1.7'

# Use Capistrano for deployment
# gem 'capistrano-rails', group: :development

group :development, :test do
  # Call 'byebug' anywhere in the code to stop execution and get a debugger console
  gem 'byebug', platforms: [:mri, :mingw, :x64_mingw]
end

group :development do
  # Access an IRB console on exception pages or by using <%= console %> anywhere in the code.
  gem 'web-console', '>= 3.3.0'
  gem 'listen', '>= 3.0.5', '< 3.2'
  # Spring speeds up development by keeping your application running in the background. Read more: https://github.com/rails/spring
  gem 'spring'
  gem 'spring-watcher-listen', '~> 2.0.0'
end

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem 'tzinfo-data', platforms: [:mingw, :mswin, :x64_mingw, :jruby]
```
  
## bundle install が正常に動けるまでのエラー処理
### nokogiriというgemのinstallでerrorしたら、、、
```
$ sudo gem install nokogiri
$ bundle install --path /usr/local/src/bundles/app_name
```
  
### therubyracerが入らないとき
```
$ sudo apt-get install build-essential g++
$ gem install therubyracer -v '0.12.3' -- --with-v8-dir
$ bundle install
```
  
### mysql2が入らないとき  
`An error occurred while installing mysql2 (0.3.18), and Bundler cannot continue.`  

```
$ cd
$ sudo apt-get install libmysqlclient-dev
$ gem install mysql2 -v '0.4.8'
$ bundle install
```
  
### rmagickが入らないとき  
```
An error occurred while installing rmagick (2.15.2), and Bundler cannot continue.
Make sure that `gem install rmagick -v '2.15.2'` succeeds before bundling.
```

```
$ sudo apt-get install imagemagick libmagickcore-dev libmagickwand-dev
$ bundle install --path /usr/local/src/bundles/app_name
```
  
## rails s
vagrant で起動したrailsアプリをブラウザで表示する。  
`$ bundle exec rails s -b 0.0.0.0`  
[http://0.0.0.0:3000/](http://0.0.0.0:3000/)  
にアクセス。  

これで下のような画面がでたら完了です！  

  
# 便利な小ネタ
## gitの管理はクライアント側で。
githubとのやりとりは、vagrant側でなく、Windows側でやった方がよい。
アカウントをvagrant側で設定したり、公開鍵の登録とかが面倒なので。
  
## aliasを設定しよう

以下をvagrant側の~/.bashrcの適当なところに貼り付け！

```
alias b='bundle exec'
alias brs='bundle exec rails s -b 0.0.0.0'
alias brc='bundle exec rails c'
```
