This page explains how to perform an Ehcache deployment.

There are three main tasks: 

1. Deploy to Maven central
2. Create the Github release
3. Deploy the website

Two Github repositories are involved:

* [Ehcache source code](https://github.com/ehcache/ehcache3)
* [Ehcache website source code](https://github.com/ehcache/ehcache.org-site)

Your first task is to clone them if it's not already the case. One aside the other is the easiest.

    git clone git@github.com:ehcache/ehcache3.git
    git clone https://github.com/ehcache/ehcache.org-site

Required credentials:

* Credentials to close a staging Ehcache release on the [Sonatype OSS Nexus](https://oss.sonatype.org)
* Ability to launch a build on [Terracotta Jenkins](http://jenkins.terracotta.eur.ad.sag)
* Push rights on `ehcache3.git`

We are now ready to start.

Ehcache uses a standard version scheme: `major.minor.patch`. There are 2 kinds of deliveries, the `major.minor` one and the `patch` one. The later being a bit simpler. Mostly because of the website.

A wizard will guide you through the full delivery. Just launch `./gradlew release` at the root of the Ehcache source directory.