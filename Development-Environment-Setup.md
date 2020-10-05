# Introduction

Welcome to the Development Environment Setup page! This page is intended for those who desire step-by-step instructions to setup a development environment on their own machine. Most instructions will be for MacOS; other versions incoming.

# Software

## Required

* PostgreSQL > 9.6 (backend database)
* redis (asynchronous messaging for job queues)

## Recommended

* IntelliJ IDEA
  * Our team uses this IDE internally, and the instructions will gear towards IDEA. Please adapt any IDEA-specific instructions to your preferred IDE/code editor/manual steps.

# Step-by-step Instructions

First, install the required software.

## Installing required software

### PostgreSQL

There are two options: you can either directly download the installing package, or get it through a package manager like Homebrew.

* Direct download
  * The official PostgreSQL [download page](https://www.postgresql.org/download/) will have links to download the installer according to your OS version.
  * Install PostgreSQL once the installer is downloaded.
* Package manager (Homebrew)

  Instructions here are adapted from [this tutorial](https://chartio.com/resources/tutorials/how-to-start-postgresql-server-on-mac-os-x/).

  ```
  $ brew install postgresql
  ```
  Once the installation finishes, you can then simply run
  ```
  $ postgres -D /usr/local/var/postgres
  ```
  This will initialize a default database in the directory `/usr/local/var/postgres`. To have PostgreSQL run on system startup, do
  ```
  $ brew services start postgresql
  ```

### redis

Like PostgreSQL, you can either do a direct download or get it from a package manager.

* [Direct download](https://redis.io/download)
* Package manager
  ```
  $ brew install redis
  <install output...>
  $ brew services start redis
  ```

### (Optional) Installing IntelliJ IDEA

[Download page](https://www.jetbrains.com/idea/download/)

It is recommended that you get the Ultimate version if you can. If not, the Community version should suffice.

### Misc.

To check that both PostgreSQL and redis is running (or whether you already have them installed), do
```
$ brew services
```
This will list all services running through Homebrew, and you can check whether `postgresql` and `redis` are started or not. `grep` if you have many Homebrew-managed services.

## Setting up IntelliJ IDEA/your preferred IDE

Please adapt the instructions if you don't use IDEA. Most modern IDEs will have similar functions.

