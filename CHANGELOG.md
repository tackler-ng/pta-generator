# PTA-Generator: Changelog

## Releases

### PTA-Generator release XX.YY.Z

#### New Features

* ...

#### Changed Functionality

* ...

#### Fixes

* ...

#### Development

Bumbed MSRV to 1.95.0

Updated dependecies:

* jiff: 1.1.0
* uuid: 1.29.0


***

### PTA-Generator release 26.10.1

#### Development

Bumbed MSRV to 1.92.0

Updated dependecies:

* uuid: 1.27.0

***

### PTA-Generator release 26.02.1

#### New Features

* justfile: support for rustledger (beancount)

#### Changed Functionality

* None

#### Fixes

* None


***

### PTA-Generator release 25.05.1

#### New Features

* None

#### Changed Functionality

* Make proper shard structure with `month`

#### Fixes

* None


***

### PTA-Generator release 25.04.1

#### New Features

This is initial release, with features:

* Support for following PTA tools
  * [tackler](https://tackler.e257.fi/)
  * [ledger](https://ledger-cli.org/)
  * [hledger](https://hledger.org/)
  * [beancount](https://beancount.github.io/)
* Three major modes: 
  * `comm`: Journal with commodities
    * Tools: tackler, (h)ledger, beancount
  * `plain`: The simplest journal
    * Tools: tackler, (h)ledger
  * `audit`: Journal with transaction audit data  
    * Tools: tackler
* Three journal storage strategies:
  * `single`: Single journal
    * Tools: tackler, (h)ledger, beancount
  * `month`: Shard by transaction date
    * Tools: tackler
  * `txn`: Shard by transaction (each txn is in own file)
    * Tools: tackler

