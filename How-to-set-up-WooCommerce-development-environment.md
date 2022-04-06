This page will guide you through the process of setting up WooCommerce development environment on your local machine. It should work on Linux, macOS, or Windows 10 with the Linux Subsystem.

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
## Table of Contents

- [Pre-requisites](#pre-requisites)
- [Configure a local WordPress instance](#configure-a-local-wordpress-instance)
- [Clone WooCommerce repository](#clone-woocommerce-repository)
- [Install dependencies and generate assets](#install-dependencies-and-generate-assets)
- [IDE integrations](#ide-integrations)
- [Additional resources](#additional-resources)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Pre-requisites

Before starting, make sure you have the following software installed and working on your machine:

1. [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) to clone the WooCommerce repository (or your fork of the WooCommerce repository).
2. [NVM](https://github.com/nvm-sh/nvm) to install Node.js and NPM.
3. [Composer](https://getcomposer.org/download/) to install PHP packages required by WooCommerce such as the `woocommerce-rest-api` and the `jetpack-autoloader`. It's also necessary to use the PHP CodeSniffer that ensures your code follows code standards.
4. Nx: Follow [instructions on nx.dev site](https://nx.dev/l/r/getting-started/nx-setup) to install the Node.js flavour of Nx.
5. pnpm: Follow [instructions on pnpm.io site](https://pnpm.io/installation) to install pnpm.

## Configure a local WordPress instance

For this guide we will use [VVV](https://github.com/Varying-Vagrant-Vagrants/VVV), which is a local WordPress development environment built using Vagrant and VirtualBox, to run a local WordPress instance and install WooCommerce on top of it. But it is worth noting that it is possible to set up a WooCommerce development environment using several other stacks (docker, LAMP, etc). If you opt to use a solution other than VVV, you can skip to the next section. Keep in mind that you might need to make some small adjustments to the steps in the rest of this guide.

To configure our local WordPress instance, you will need to:

1. Install [VirtualBox](https://www.virtualbox.org/)
2. Install [vagrant](https://www.vagrantup.com/)
3. Install and provision [VVV](https://varyingvagrantvagrants.org/docs/en-US/installation/)
4. If everything worked as expected, you should have a WordPress installation running on the following URL: https://one.wordpress.test. This is the WP site that we will use to install WooCommerce.

## Clone WooCommerce repository

To install WooCommerce on your WordPress installation, you need to decide whether you will clone the WooCommerce repository directly or your WooCommerce fork. If you plan to contribute to WooCommerce code base, it is recommended that you clone your fork. If needed, see [this GitHub document on how to create a fork](https://help.github.com/en/articles/fork-a-repo).

In your terminal:

1. Go to the WordPress installation folder:
    ```
    $ cd ~/vagrant-local/www/wordpress-one/
    ```
2. Clone the repository:
    * If cloning WooCommerce repository:
    ```
    $ git clone git@github.com:woocommerce/woocommerce.git woocommerce-monorepo
    ```
    * If cloning your own fork replace `USER_NAME` with your GitHub username:
    ```
    $ git clone git@github.com:USER_NAME/woocommerce.git woocommerce-monorepo
    ```
3. Link the plugin to your WordPress plugins directory:
    ```
    $ ln -s ~/vagrant-local/www/wordpress-one/woocommerce-monorepo/plugins/woocommerce ~/vagrant-local/www/wordpress-one/public_html/wp-content/plugins/woocommerce
    ```

## Install dependencies and generate assets

To install WooCommerce dependencies (this includes some functionality such as Gutenberg Blocks and the REST API that are developed as separate projects and Grunt that is used to generated minified versions of the SCSS and JS files):

```
$ cd ~/vagrant-local/www/wordpress-one/public_html/wp-content/plugins/woocommerce
$ nvm install
$ nvm use
$ pnpm install
$ pnpm nx composer-install woocommerce
```

The source code found on GitHub does not contain compiled CSS or Javascript. To generate those assets run the following command from the WooCommerce root directory:

```
pnpm nx build woocommerce
```

_Note: Depending on your PHP settings, you may encounter an out-of-memory error similar to the following..._

```
> wp i18n make-pot . --exclude=".github,.wordpress-org,bin,sample-data,node_modules,tests" --slug=woocommerce '--skip-audit'
Plugin file detected.

Fatal error: Allowed memory size of 134217728 bytes exhausted (tried to allocate 67108872 bytes) in /Users/exampleuser/vagrant-local/www/woocommerce-dev/public_html/wp-content/plugins/woocommerce/vendor/mck89/peast/lib/Peast/Syntax/Utils.php on line 37
```

_If this happens, increase the `memory_limit` setting in your php.ini configuration file and re-run `pnpm nx build woocommerce`._

_Alternatively, you might encounter 'Maximum function nesting level reached' error from xDebug. In that case, disable xDebug in your PHP installation temporarily._

_Note: Sometimes, if you're using an old version of `pnpm`, you may see an error such as the following..._

```
❯ pnpm nx build woocommerce-legacy-assets

> nx run woocommerce-legacy-assets:build 
/bin/sh: 1: pnpx: not found
```
_If you see this type of error, update your `pnpm` to fix it._

To automatically rebuild the assets whenever a JS or SCSS file is modified run:

```
pnpm nx build-watch woocommerce
```

To trigger a one-time rebuild, run

```
pnpm nx build woocommerce-legacy-assets
```

## IDE integrations

WooCommerce core has linting rules in place via pre-commit hooks to ensure code standards are used. Ensure you have installed NPM and Composer packages, so these are set up!

While developing, we recommend adding support to your editor for the following (most IDEs have plugins for this):

- phpcs
    * [VS Studio Code extension](https://marketplace.visualstudio.com/items?itemName=ikappas.phpcs)
- eslint
- editorconfig
    * [VS Studio Code extension](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig)
 
## Additional resources

1. [Running unit tests](https://github.com/woocommerce/woocommerce/blob/trunk/plugins/woocommerce/tests/README.md)
2. [Running e2e tests](End-to-end-Testing)
3. [Extra VVV configurations](Extra-VVV-Configurations)