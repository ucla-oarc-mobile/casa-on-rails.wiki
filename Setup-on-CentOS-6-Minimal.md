Install Ruby:

```
yum install curl
curl -L get.rvm.io | bash -s stable
source /etc/profile.d/rvm.sh
rvm requirements
rvm install 2.1.3
```

Install Node.js:

```
yum install nodejs npm
```

Install Java:

```
yum install java-1.7.0-openjdk java-1.7.0-openjdk-devel
alternatives --install /usr/bin/java java /usr/lib/jvm/java-1.7.0/bin/java 1
alternatives --set java /usr/lib/jvm/java-1.7.0/bin/java
```

For `~/.bash_profile`:

```
PATH=$PATH:/usr/lib/jvm/java-1.7.0/bin
# ..
export PATH
export JAVA_HOME=/usr/lib/jvm/java-1.7.0/bin/java
```

Install MySQL:

```
yum install mysql mysql-server mysql-devel
mysql_secure_installation
service mysqld start
```

Add Elasticsearch repo as `/etc/yum.repos.d/elasticsearch.repo`:

```
[elasticsearch-1.3]
name=Elasticsearch repository for 1.3.x packages
baseurl=http://packages.elasticsearch.org/elasticsearch/1.3/centos
gpgcheck=1
gpgkey=http://packages.elasticsearch.org/GPG-KEY-elasticsearch
enabled=1
```

Install from the repo:

```
rpm --import http://packages.elasticsearch.org/GPG-KEY-elasticsearch
yum install elasticsearch
```

```
/sbin/chkconfig --add elasticsearch
service elasticsearch start
```

```
git clone https://github.com/ucla/casa-on-rails.git
cd casa-on-rails
bundle install
npm install
bundle exec blocks build
```

Edit `config/database.yml`:

```yml
default: &default
  adapter: mysql2
  encoding: utf8
  username: USER
  password: PASS
  host: 127.0.0.1
  port: 3306
  database: NAME

development:
  <<: *default

# Warning: The database defined as "test" will be erased and
# re-generated from your development database when you run "rake".
# Do not set this db to the same as development or production.
test:
  <<: *default
  database: db/test.sqlite3

production:
  <<: *default
```

Edit `config/environments/*` files as needed.

Run seeds:

```
bundle exec bin/rake db:migrate
bundle exec bin/rake db:seed
```

To run the app:

```
bundle exec rails server -d -p 8080 -e production
```