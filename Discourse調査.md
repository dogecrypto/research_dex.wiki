## 概要

* 要約
  * 仮想通貨プロジェクトでよく使われるdiscourseの調査
  * GPL

* link
  * https://www.discourse.org/
  * https://github.com/discourse/discourse
  * https://github.com/topics/forum
  * https://blog.discourse.org/
  * https://meta.discourse.org/
  * https://try.discourse.org/

### 使い方

* https://github.com/discourse/discourse/blob/master/docs/INSTALL.md

#### ローカル

docker使うと良い

```
git clone https://github.com/discourse/discourse_docker.git
cd bin/docker
./boot_dev --init
    # wait while:
    #   - dependencies are installed,
    #   - the database is migrated, and
    #   - an admin user is created (you'll need to interact with this)

./rails s
./shutdown_dev

DB削除したい場合
sudo rm -fr tmp/postgres
```

* https://github.com/discourse/discourse/tree/master/bin/docker
* https://github.com/discourse/discourse/blob/master/docs/DEVELOPER-ADVANCED.md
* https://github.com/discourse/discourse/blob/master/docs/TROUBLESHOOTING.md
* https://github.com/xpeppers/ansible-discourse#local-deployment-with-vagrant

#### クラウド

```
sudo -s
mkdir /var/discourse
git clone https://github.com/discourse/discourse_docker.git /var/discourse
cd /var/discourse

./discourse-setup
メール設定
```

* https://github.com/discourse/discourse_docker
* https://github.com/discourse/discourse/blob/master/docs/INSTALL-cloud.md
* https://github.com/discourse/discourse/blob/master/docs/INSTALL.md

### 各種設定

#### メール

利用可能なプロバイダーは以下の通り、無料ならElastic Emailがいいかな

[Mailgun][gun] &mdash; 10k emails/month (with credit card)

    SMTP server address? smtp.mailgun.org
    SMTP user name?      [SMTP credentials for your domain under domains tab]
    SMTP password?       [SMTP credentials for your domain under domains tab]

[Elastic Email][ee] &mdash; 150k emails/month (5k max/day)

    SMTP server address? smtp.elasticemail.com
    SMTP user name?      [Your registered email address]
    SMTP password?       [Elastic Email API Key]
    SMTP port?           2525

[SendGrid][sg] &mdash; 40k emails on a 30 day trial

    SMTP server address? smtp.sendgrid.net
    SMTP user name?      apikey
    SMTP password?       [SendGrid API Key]

We recommend creating an [API Key][sg2] instead of using your SendGrid username and password.

[Mailjet][jet] &mdash; 6k emails/month


    Go to [My Account page](https://www.mailjet.com/account) and click on the ["SMTP and SEND API Settings"]  
    (https://www.mailjet.com/account/setup) link.

   [ee]: https://elasticemail.com
  [jet]: https://www.mailjet.com/pricing
  [gun]: http://www.mailgun.com/
   [sg]: https://sendgrid.com/
  [sg2]: https://sendgrid.com/docs/Classroom/Send/How_Emails_Are_Sent/api_keys.html


* https://github.com/discourse/discourse/blob/master/docs/INSTALL-email.md

#### admin

* https://github.com/discourse/discourse/blob/master/docs/ADMIN-QUICK-START-GUIDE.md

#### プラグイン

* https://github.com/search?utf8=%E2%9C%93&q=topic%3Adiscourse-plugin&type=Repositories&ref=searchresults

### 色々なデプロイ方法

Heroku, AWS, GCPあたりへのデプロイ方法調査する？

* ansible
* docker
* aws
* mail server

* link
  * https://www.digitalocean.com/community/tutorials/how-to-install-discourse-on-ubuntu-14-04
  * https://cloud.google.com/community/tutorials/setting-up-ruby-discourse
  * https://medium.com/@dapseen/deploy-discourse-on-google-app-engine-in-10-minutes-48e3ac1ef9ba
    * google app engineのlauncher使うのもよさそう
  * https://github.com/xpeppers/ansible-discourse
  * Amazon VPC使うとよさそう、Ansibleと連携して
    * https://github.com/xpeppers/ansible-discourse
  * https://meta.discourse.org/t/automate-discourse-docker-with-ansible/67150

## 関連プロジェクト

* link 
  * https://github.com/NodeBB/NodeBB
  * https://flarum.org/
  * https://github.com/flarum/flarum/
  * https://github.com/tootsuite/mastodon
  * https://github.com/topics/forum
  * https://github.com/topics/bbs
  * https://github.com/topics/community
  * https://github.com/topics/discussion
  * https://github.com/topics/social-network
  * https://github.com/topics/sns
  * https://github.com/topics/activitypub
  * https://github.com/topics/community

## 代替プロジェクト

* link   
  * https://www.slant.co/options/2789/alternatives/~discourse-alternatives
  * https://alternativeto.net/software/discourse/
  * https://stackshare.io/discourse
  * https://github.com/topics/bulletin-board