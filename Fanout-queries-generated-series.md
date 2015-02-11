If you're using InfluxDB 0.8 or less then you are likely to use [fanout queries](http://influxdb.com/docs/v0.8/api/continuous_queries.html) which generate a lot of series.


Suppose you have series of the following kind: `visits_by_<day|hour|month>_user_<user_id>`. 
Influxer provide an easy way to handle such series as one. 

```ruby
class VisitsMetrics < Influxer::Metrics
  # order should be exactly the same you're using in continuous queries
  fanout :by, :user
end

VisitsMetrics.where(user: 1, by: :hour) #=> select * from visits_by_hour_user_1

# you can use regexp values too
VisitsMetrics.where(user: /(1-4|15)/, by: :hour) #=> select * from merge(/^visits_by_hour_user_(1-4|15)$/)
``` 