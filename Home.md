# Welcome to the drupal-env wiki!

## Requirements

PHP: You will need [PHP 8(at least 8.1)](https://formulae.brew.sh/formula/php) installed locally to run the [Robo](https://robo.li/) scripts needed to interact with the software.

Composer: [Composer](https://formulae.brew.sh/formula/composer) or [Docker](https://docs.docker.com/engine/install/) to create the project.

## Recommendations

If you don't have Composer installed locally, replace `composer` in the following commands with `docker run --rm -i --tty -v $PWD:/app composer`

## Install a new Drupal composer based project

* Already have a Drupal composer based project? Skip to '[Install Drupal Env](#install-drupal-env)'.
* Check out the different options available for [creating a project](https://www.drupal.org/docs/develop/using-composer/manage-dependencies).
* Do not commit the new files created until the steps ask you too

### Initialize composer.json 

We'll break the normal create-project command into two commands so that you can take action depending on your preferences.

Right now, you'll need to choose your version of Drupal. To install the latest version of Drupal just run:

```
composer create-project drupal/recommended-project --ignore-platform-reqs --no-install
```

To see the versions available run:

```
composer show drupal/recommended-project --available
```

The default version will be seen with under the 'requires' section for the version of 'drupal/core-recommended'.

See the 'versions' section for all available versions. However, you usually don't want to pin an exact version, usually
 a major version like '^:10'. This will limit Drupal to the latest version of 10 but never go to 11.

Run the following

```
composer create-project drupal/recommended-project:^[MY-MAJOR-VERSION] --ignore-platform-reqs --no-install [NAME]
```

To install Drupal 10

```
composer create-project drupal/recommended-project:^10 --ignore-platform-reqs --no-install [NAME]
```

To install latest Drupal version

```
composer create-project drupal/recommended-project --ignore-platform-reqs --no-install [NAME]
```

### Move into the newly created project

```
cd [NAME]
```

### Managing composer files with Git

When installing a new project, there are two distinct ways to go:

1. Committing contributed code
2. Allowing composer to regenerate contributed code

The contributed code can also be broken down between dependencies (vendor folder) and scaffolded files.

Can't decide?

[Should I commit dependencies?](https://getcomposer.org/doc/faqs/should-i-commit-the-dependencies-in-my-vendor-directory.md)
[Should I commit scaffolding?](https://www.drupal.org/docs/develop/using-composer/using-drupals-composer-scaffold#toc_14)

#### Don't Commit scaffolded files

[Documentation](https://www.drupal.org/docs/develop/using-composer/using-drupals-composer-scaffold#toc_11)
```
composer config extra.drupal-scaffold.gitignore true --json
```

#### Commit scaffolded files

[Documentation](https://www.drupal.org/docs/develop/using-composer/using-drupals-composer-scaffold#toc_11)
```
composer config extra.drupal-scaffold.gitignore false --json
```

#### Don't Commit dependencies files

If you don't want to commit dependencies, you can just continue.

#### Commit dependencies files

The scaffolding for Drupal Env is going to put a `.gitignore` in your project and web roots. It has entries for ignoring dependencies. You can either:

Stop those files from scaffolding:

```
jq --indent 4 '
  .extra["drupal-scaffold"]["file-mapping"] += {
    "[web-root]/.gitignore": false,
    "[project-root]/.gitignore": false
  }
' composer.json > composer.tmp.json && mv composer.tmp.json composer.json
```

Or let them scaffold in, remove the dependency directories from the `.gitignore`s, but leave the rest, then run the above, and commit the `.gitignore`s.

### Install dependencies and run scaffolding

Finally, it's time to run:

```
composer install
```

## Install Drupal Env

Do not initialize a git repository until the step asks for it.

Install this package:

```
composer require "mattsqd/drupal-env:2.x-dev"
```

You will see the notice:
_
Not scaffolding files for `mattsqd/drupal-env`, because it is not listed in the element `extra.drupal-scaffold.allowed-packages` in the root-level composer.json file.
_

This is expected, continue with the next step.

Run the scaffolding (accept the cweagans/composer-patches added to plugins prompt):

```
vendor/bin/robo drupal-env:scaffold](drupal-env:enable-scaffold
```

This will allow the Drupal Env project to scaffold its files. These scaffold files will be added to various parts of the project. If you are [`.gitignore`ing scaffolded files](https://www.drupal.org/docs/develop/using-composer/using-drupals-composer-scaffold#toc_11), and you would like to edit one or more of the files, follow [this guide](https://www.drupal.org/docs/develop/using-composer/using-drupals-composer-scaffold#toc_6) to exclude them from being scaffolded so that you may commit them.

### commit all the untracked files.

Initialize a Git repo in your project:

Git --version >= 2.28.0 

```
git init -b [MY-DEFAULT-BRANCH]
```

Git --version < 2.28.0 

```
git init && git checkout -b [MY-DEFAULT-BRANCH]
```

If you already have a remote git repository, you can add it as an origin now:

```
git remote add origin [GIT-ADDRESS]
```

Now commit everything.

```
git add --all && git commit -m "Initial commit"
```

## Install additional Drupal Env packages

You are now ready to install local and remote environments.

```
./robo.sh common-admin:init
```