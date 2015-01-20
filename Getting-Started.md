## Installation

Add 'influxer' to your Gemfile:

```ruby
gem "influxer", "~>0.1"
```

And run `bundle install`.

## Configuration

Influxer uses [anyway_config](https://github.com/palkan/anyway_config) to load configuration. You can set config params:
- in a separate config file
```ruby
# <Rails root>/config/influxdb.yml
development:
  username: root
  password: root
production:
 ...
test:
 ...
```
- as `secrets.yml` entry for `influxdb`
```ruby
# secrets.yml
production:
  ...
  influxdb:
    password: 123456
...
```
- from env variables
```shell
INFLUXDB_USER=root INFLUXDB_PASSWORD=root rails s
```
- or using 
```ruby
Influxer.configure do |config|
... 
end
```

### Configuration parameters

See defaults and full list of parameters [here](https://github.com/palkan/influxer/blob/master/lib/influxer/config.rb).

Basic configuration:

```ruby
# database name
database: 'db'
# influxdb api endpoint
host: 'localhost'
port: 8083

# influxdb user name and password (plain)
# Please, beware of using root user as API user in production
username: root
password: root
```
