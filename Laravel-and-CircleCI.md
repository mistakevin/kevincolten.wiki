# Environment
## _circle.yml_
### Customize the machine
Here is where we will set the timezone, php version, and any environment variables that are not sensitive.

* ENVIRONMENT should be set to testing so that we can customize the environment in _app/config/testing/_
* DB_URL should be set to 127.0.0.1
* DB_NAME, DB_USER are given to us by CircleCI [here](https://circleci.com/docs/environment) under **Databases and Services**
```
machine:
  timezone:
    America/Chicago

  php:
    version: 5.5.11

  environment:
    ENVIRONMENT: testing
    DB_URL: 127.0.0.1
    DB_NAME: circle_test
    DB_USER: ubuntu
```

### Install dependencies
Here is where you can run commands before (`pre:`) and after (`post:`) installing your dependencies. CircleCI attempts to make inferences about what dependencies to install: _Gemfile_ (Ruby), _composer.json _(PHP), _package.json_ (JavaScript), _requirements.txt_ (Python), and how to install them: `bundle install`, `composer install`, `npm install`, `pip install -r requirements.txt`. Be sure to include any _*.lock_ files.
```
dependencies:
  pre:
    # insert environment variables into apache
    # http://phptest.club/t/environment-variables/137/2
    - echo "export AWS_SECRET_KEY=$AWS_SECRET_KEY" >> /etc/apache2/envvars
    - echo "export AWS_ACCESS_KEY_ID=$AWS_ACCESS_KEY_ID" >> /etc/apache2/envvars
    - echo "export ENVIRONMENT=$ENVIRONMENT" >> /etc/apache2/envvars
    - echo "export DB_URL=$DB_URL" >> /etc/apache2/envvars
    - echo "export DB_NAME=$DB_NAME" >> /etc/apache2/envvars
    - echo "export DB_USER=$DB_USER" >> /etc/apache2/envvars
    # Here we copy the SQL dump we want to test with
    - mysql -u $DB_USER $DB_NAME < app/config/$ENVIRONMENT/qa-dump.sql
  post:
    - grunt
    - php artisan migrate --env=$ENVIRONMENT
    - php artisan db:seed --env=$ENVIRONMENT
    # http://stackoverflow.com/questions/17020513/laravel-4-failed-to-open-stream-permission-denied
    - sudo chown -R www-data:www-data app/storage
    - sudo find app/storage -type d -exec chmod 755 {} \; && sudo find app/storage -type f -exec chmod 644 {} \;
    # install mod_rewrite used in public/.htaccess
    - sudo a2enmod rewrite
    # https://circleci.com/docs/language-php
    - cp shell/msqi_apache.conf /etc/apache2/sites-available
    - a2ensite msqi_apache.conf
    - sudo service apache2 restart
```

## _app/config/testing/database.php_
```
<?php
return array(
    'default' => 'mysql',
    'connections' => array(
        'mysql' => array(
            'driver'    => 'mysql',
            'host'      => getenv('DB_URL'),
	    'port'      => 3306,
            'database'  => getenv('DB_NAME'),
            'username'  => getenv('DB_USER'),
            'charset'   => 'utf8',
            'collation' => 'utf8_unicode_ci',
            'prefix'    => ''
        )
    )
);
```

### Configure Testing
Here is where we can test the app. We again have the `pre:` and `post:` commands, and well as an optional `override:` command that will override the inferred `phpunit` command. We screen capture everything done by selenium and save it in a directory given to us by CircleCI and accessed by `${CIRCLE_ARTIFACTS}`. Anything saved in this directory will appear in the _Artifacts_ folder in the CircleCI interface.
```
test:
  pre:
    - screen-capture start ${CIRCLE_ARTIFACTS}/selenium.webm
    - grunt shell:selenium_start:
        background: true
    - grunt shell:selenium_wait
  override:
    - grunt phpunit:
        timeout: 600
  post:
    - grunt shell:selenium_stop
    - screen-capture stop
    - cp /var/log/apache2/error.log $CIRCLE_ARTIFACTS/apache_error.log
    - cp /var/log/apache2/other_vhosts_access.log $CIRCLE_ARTIFACTS/apache_traffic.log
```
We use the [grunt shell plugin](https://github.com/sindresorhus/grunt-shell) to run shell commands with grunt. Here are snippets of the _Gruntfile.js_ file:
```
selenium_start: {
    command: 'java -jar selenium-server-standalone-2.44.0.jar &> app/storage/logs/selenium.log &'
},
```
`grunt shell:selenium_start` will run the Selenium server (found [here](http://docs.seleniumhq.org/download/)) in the background. CircleCI does not recognize the `&` background command, so you must add the `background: true` option.

```
selenium_wait: {
    command: [
        'while ! nc -vz localhost 4444; do sleep 1; done', // http://snipplr.com/view/43113/bash-how-to-start-a-service-and-wait-until-its-up/
        'while ! nc -vz localhost 8080; do sleep 1; done'
    ].join('&&')
},
```
`grunt shell:selenium_wait` will wait for the Selenium server (port 4444) and the app server (port 8080) to load before PHPUnit will start testing.

```
selenium_stop: {
    command: 'curl http://localhost:4444/selenium-server/driver/?cmd=shutDownSeleniumServer' 
},
```
`grunt shell:selenium_stop` will stop the server when complete.

### Configure Deployment
Under the deployment section, you pass a setup name, and under that you pass a `branch`, `owner`, and any `commands` you want the shell to run, along with an optional `timeout` in seconds.
```
deployment:
  dev:
    branch: master
    owner: editure
    commands:
      - './deploy.sh':
          timeout: 600
  qa:
    branch: qa
    owner: editure
    commands:
      - './deploy.sh':
          timeout: 600
  stage:
    branch: stage
    owner: editure
    commands:
      - './deploy.sh':
          timeout: 600
  prod:
    branch: prod
    owner: editure
    commands:
      - './deploy.sh':
          timeout: 600
```

## _apache.conf_
```
Listen 8080

<VirtualHost *:8080>
  LoadModule php5_module /home/ubuntu/.phpenv/versions/5.5.11/libexec/libphp5.so
  DocumentRoot /home/ubuntu/msqi/public
  ServerName 127.0.0.1
  <FilesMatch \.php$>
    SetHandler application/x-httpd-php
  </FilesMatch>
  <Directory "/home/ubuntu/msqi/public">
    Options Indexes FollowSymLinks MultiViews ExecCGI
    AllowOverride All
    Order allow,deny
    allow from all
  </Directory>
</VirtualHost>
```

# Testing

## Dependencies
Be sure to include these in your composer.json:
```
{
    "require-dev": {
        "phpunit/phpunit": "4.4.*",
        "phpunit/phpunit-selenium": ">=1.2"
    }
}
```
and after `run php composer.phar update` in your terminal.

## _phpunit.xml_
This tells us to put our tests in _app/tests_, and points to our _bootstrap/autoload.php_ file which must include `PHPUnit_Extensions_SeleniumTestCase::shareSession(true);`. This allows us to run all Selenium tests using the same session.
```
<phpunit
    bootstrap="bootstrap/autoload.php"
>
    <testsuites>
        <testsuite name="App Tests">
            <directory>app/tests</directory>
        </testsuite>
    </testsuites>
</phpunit>
```

## _app/tests/SeleneseTest.php_
Here's the test that points our Selenium Server to the directory with the Selenium tests. Inside _app/tests/selenium/_ the tests will run alphabetically.
```
<?php

class SeleneseTest extends PHPUnit_Extensions_SeleniumTestCase
{
    public static $seleneseDirectory = 'app/tests/selenium';

    protected function setUp()
    {
        $this->setBrowser('*googlechrome');
        $this->setBrowserUrl('http://localhost:8080/');
    }
}

?>
```

We use the [grunt phpunit plugin](https://github.com/SaschaGalley/grunt-phpunit) to run phpunit
```
phpunit: {
    classes: {
        dir: './app/tests'
    },
    options: {
        bin: 'vendor/bin/phpunit',
        colors: true,
        verbose: true,
        debug: true,
        configuration: 'phpunit.xml'
    }
}
```

# Deployment
## _deploy.sh_
```
#!/bin/bash

MSQI_VERSION="1.1.34"

# https://forums.aws.amazon.com/thread.jspa?messageID=578531
unset AWS_ACCESS_KEY_ID
unset AWS_SECRET_KEY

printf "\n=========== Prepping and Deploying to AWS ===========\n"
NOW=$(date +"%m-%d-%Y %H:%M:%S")
echo "Version: $MSQI_VERSION.$CIRCLE_BUILD_NUM<br>Last msqi Build: $NOW" > 'public/version.html'
git config --global user.email 'kevincolten@gmail.com'
git config --global user.name 'CircleCI'

git add -f public/version.html public/assets/* app/assets/cachebuster.php

git commit -m "msqi v$MSQI_VERSION.$CIRCLE_BUILD_NUM built at $NOW"

# injects branch-environment defaults for elastic beanstalk
# https://forums.aws.amazon.com/thread.jspa?messageID=400420
mkdir -p .elasticbeanstalk
cp config.yml .elasticbeanstalk/
eb init

# Uses branch-environment defaults in config.yml
eb deploy

if [ $CIRCLE_BRANCH == 'master' ]
then
    git tag "$MSQI_VERSION.$CIRCLE_BUILD_NUM"
    git push --tags
fi
```

## _config.yml_
```
branch-defaults:
  master:
    environment: msqi-dev
  qa:
    environment: msqi-qa
  stage:
    environment: msqi-stage
  prod:
    environment: msqi-prod
global:
  application_name: msqi
  default_ec2_keyname: Development
  default_platform: 64bit Amazon Linux running PHP 5.4
  default_region: us-east-1
  profile: eb-cli
  sc: git
```

# Enable CircleCI
After logging in with your Github credentials, just click _Add Project_ and add the project. Be sure add any environment variables, AWS Keys, etc. under the settings of the project.