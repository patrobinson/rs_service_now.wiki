Using predefined tables such as Company and CI to query ServiceNow is documented in the Readme. However you can query and table (including custom tables) using the RsServiceNow::Request class like so.

```ruby
sn = RsServiceNow::Record.new user, password, instance
sn._request incident, "assigned_to=john"
```