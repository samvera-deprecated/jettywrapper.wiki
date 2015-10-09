# Configuring jettywrapper

These instructions assume that you want to work with jettywrapper via its rake tasks, so the ruby snippets below are meant to be added to your project's Rakefile, along with `require 'jettywrapper'`.

There are a number of configuration options available, such as which port to use, how long to wait for jetty to start up, where to put the jetty instance, what zip to use as a jetty instance.  The options available are in [lib/jettywrapper.rb](https://github.com/projecthydra/jettywrapper/blob/master/lib/jettywrapper.rb).

## Default settings

The default settings for configuration options are in [lib/jettywrapper.rb](https://github.com/projecthydra/jettywrapper/blob/master/lib/jettywrapper.rb).

## Jetty instance

### hydra-jetty

By default, Jettywrapper is designed to use [hydra-jetty](https://github.com/projecthydra/hydra-jetty) (Solr + Fedora).  You can specify the version of hydra-jetty to be used (i.e. which versions of Fedora and Solr) by adding the following to a rake task:

```ruby
  Jettywrapper.hydra_jetty_version = "v6.6.6"
```

The version number *must* be an existing [release zip file](https://github.com/projecthydra/hydra-jetty/releases) for [hydra-jetty](https://github.com/projecthydra/hydra-jetty).

or you can specify Jettywrapper.url in your rake task (which will take precedence over ZIP_URL):

```ruby
Jettywrapper.url = "https://github.com/myorg/my-jetty/archive/v6.6.6.zip"
```

### other jettys

You can use any Jetty-based zip file by specifying ZIP_URL in your Rakefile:

```ruby
ZIP_URL = "https://github.com/myorg/my-jetty/archive/v6.6.6.zip"
```

A common need is for a Solr only jetty, which is available from [blacklight-jetty](https://github.com/projectblacklight/blacklight-jetty) as a [release zip file](https://github.com/projectblacklight/blacklight-jetty/releases) corresponding to a particular Solr version.

```ruby
ZIP_URL = "https://github.com/projectblacklight/blacklight-jetty/archive/v4.10.4.zip"
```

You can also specify a zip file by setting the ENV variable JETTY_ZIP at the command line:

```
$ JETTY_ZIP="https://github.com/myorg/my-jetty/archive/v6.6.6.zip" rake jetty:download
```


## config/jetty.yml

Jettywrapper will look for configuration information in your project's `config/jetty.yml` file.  You can have a default configuration which will be used when a per-environment configuration is not specified. For example, `config/jetty.yml` might look like:

    default:
      jetty_port: 8983
      java_opts:
        - "-XX:MaxPermSize=128m"
        - "-Xmx256m"

Or you can provide a per-environment configuration, such as is used in a Rails app:

    development:
      startup_wait: 15
      jetty_port: 8983
      java_version: ">= 1.7"
    test:
      startup_wait: 60
      jetty_port: <%= ENV['TEST_JETTY_PORT'] || 8888 %>
      java_version: ">= 1.7"

these config options are read by `Jettywrapper.load_config`, which may be included as an instruction in a rake task in your project:

```ruby
require 'jettywrapper'
ZIP_URL = "https://github.com/myorg/my-jetty/archive/v6.6.6.zip"

desc "Run Tests"
task :ci do
  jetty_params = Jettywrapper.load_config
  error = nil
  error = Jettywrapper.wrap(jetty_params) do
    Rake::Task['spec'].invoke
  end
  raise "test failures: #{error}" if error
end
```

You can see above that you can directly set config values in a hash passed to Jettywrapper, e.g.

```
jetty_params.merge!({jetty_port: 8983, startup_wait: 15})
```







### in config/jetty.yml


these rake tasks take params hashes:

jetty:configure
jetty:wrap
jetty:start  (required)
jetty:stop   (required  jetty_home)
is_jetty_running  ditto
pid   ditto



### Where jettywrapper looks for configuration information



### Jetty instance

Jetty look


## Using an instance of jetty with Solr

## Using an instance of jetty with Solr and Fedora

You can also configure a specific version of hydra-jetty. This is placed in your codebase, usually in a rake task

    Jettywrapper.hydra_jetty_version = "v1.2.3"

By default, Jettywrapper is designed to work with Rails projects that use the Hydra gem, and downloads an instance of a [hydra-jetty](https://github.com/projecthydra/hydra-jetty) project zipfile.


command line
config.yml
rake






### Jetty zip url

Alternatively, you can use a completely different Jetty-based repository, Hydra-related or not

    Jettywrapper.url = "https://github.com/myorg/my-jetty/archive/master.zip"

The name of the zip file can either be a branch name, such as master or develop, or the tag name of a released version.
Basically, any url that Github provides as a *.zip file will work.





## Usage

### Configuring Jettywrapper

Jettywrapper starts a process with a list of options that you can specify in `config/jetty.yml`, otherwise default values are used. You can provide a per-environment configuration, or you can have a default configuration which will be used when a per-environment configuration is not specified.

For example, config/jetty.yml might look like:

    default:
      jetty_port: 8983
      java_opts:
        - "-XX:MaxPermSize=128m"
        - "-Xmx256m"
    test:
      startup_wait: 15


## Example rake task

```ruby
require 'jettywrapper'
Jettywrapper.url = "https://github.com/myorg/my-jetty/archive/testing-feature-branch.zip"
desc "Hudson build"
task :hudson do
  jetty_params = Jettywrapper.load_config.merge({:jetty_home => File.expand_path(File.dirname(__FILE__) + '/../jetty')})
  error = Jettywrapper.wrap(jetty_params) do  
    Rake::Task["spec"].invoke
  end
  raise "test failures: #{error}" if error
end
```


### Gotcha

#### Jetty takes a while to spin up


#### Jetty isn't shut down

Sometimes jetty doesn't shut down properly.  You can check by seeing if jetty is running:

```
$ ps -eaf | grep jetty
```

If there is a jetty process running, you can stop it with:

```
$ rake jetty:stop
```


## Contributing

1. Fork it
2. Create your feature branch (`git checkout -b my-new-feature`)
3. Commit and push until you are happy with your contribution.
4. Make sure to add tests for your changes, and that all the tests pass (via `$ rake`).
5. Commit your changes (`git commit -am 'Add some feature'`)
6. Push to the branch (`git push origin my-new-feature`)
7. Create a [Pull Request](https://help.github.com/articles/using-pull-requests/)
