# WPLib Box Features

This wiki page is a work in progress.

## Installables
_"Installables"_ are essentially WPLib Box's extension mechanism design to allow creation of easy plugin-and-play extensibility for WPLib Box. Learn about the technical details of installables [here](Installables).

### Current Installable Types
All of the following Installable Types are implemented via a Docker Container and supplied 
- `container/webserver` - An **HTTP Web Server** that runs on Linux that provides sufficient features to serve WordPress websites, such as Nginx.
- `container/dbserver` - A **MySQL-compatible Database Server** that runs on Linux that can serve databases for WordPress websites
- `container/kvstore` - A **Key-Value Store** typically used for persistent object caches in WordPress, such as Redis or Memcached
- `container/processvm`  - A **PHP-style language engine** used to execute WordPress source code.

### Currently Supported Installables
WPLib Box can currently compose an operating _"stack"_ from the following Installables _(the first one listed in each category is the [**_default installable_**](https://github.com/wplib/wplib-box/blob/master/project.json#L2))_ when you first install WPLib Box:

|Category|Default Installable | Also Available  |_"Installable Type"_|Notes|
|--------|--------------------|-----------------|--------------------|-----|
|<nobr>**Web Server**</nobr>|[Nginx](https://nginx.org/en/)|[Apache](https://httpd.apache.org/) and [Caddy](https://caddyserver.com/)|`container/webserver`||
|**DB Server** |[MySql](https://www.mysql.com/products/community/) |[MariaDB](https://mariadb.org/about/)|`container/dbserver`||
|**KV Store**|[Redis](https://redis.io/)|[memcached](https://memcached.org/)|`container/kvstore`||
|**<nobr>Process VM</nobr>**|[PHP 7.0](http://php.net/releases/7_0_0.php)|[<nobr>PHP 7.1</nobr>](http://php.net/releases/7_1_0.php) and [<nobr>PHP 5.6</nobr>](http://php.net/releases/5_6_0.php) |`container/processvm`|PHP 7.0 and 5.6 are _(currently)_ implemented in Docker containers but PHP 7.1 has been installed directly to Linux while we wait for an official Docker PHP 7.1 container.|





