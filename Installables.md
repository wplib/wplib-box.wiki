# WPLib Box Installables

Installables are a method to add additional functionality to WPLib Box. These packages can include anything, and any user can create a package.

## Package Contents
+ `installable.json` - A file at the root level of the repository that defines the installable package.
+ `commands` directory - This subdirectory contains commands that can be executed by the guest CLI.
+ `README.md` (optional) - This should detail how to install the package and the CLI commands made available.

### `installable.json` Contents
This file is simply a collection of JSON objects that define the package.

#### Keys
#### `name`
This is the name of the installable. This should be in human readable form, _e.g. `My Super Cool Installable`_.
#### `version`
The installable version. This should following Semantic Version rules, _e.g. `0.1.0`_.
#### `type`
Each package has both a major and minor type. The major type defines the role the installable plays in the box, _( e.g. `webserver` )_. The minor type is the implementation of the installable, _( e.g. `container` for a Docker container )_. Currently, only Docker container minor type is supported.
#### `download`
This is the source repository of the installable, _( e.g. `wplib/my-super-cool-installable` )_. Currently, only GitHub repositories are supported.
#### `containername`
This is the name to use for the Docker container. It **MUST** be unique, _( e.g. `mysupercoolcontainer` )_.
#### `website`
This is the URL for the installable. This could be either the GitHub repository, or a link to a site or page dedicated to information about the installable package.
#### `contains`
This a JSON object with the following key/value pairs: `website`, `version`, and `type`.
If you were to create a installable for ElasticSearch, this object might be as follows:
````
contains: {
  "website": "https://github.com/elastic/elasticsearch",
  "version": "5.4.0",
  "type": "service/linux"
}
````
## Container Hosting
The Docker containers used by our installables are hosted at the [WPLib account on Docker Hub](https://hub.docker.com/u/wplib/).  


