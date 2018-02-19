# Usage for array of IP addresses

```ruby
class Client < ActiveRecord::Base
  attribute :allowed_ips,
            ActiveRecord::ConnectionAdapters::PostgreSQL::OID::Array.new(
              IpNetActiveRecordType::IpNetType.new
            )
end

c = Client.create! ip_sub_net: ['127.0.0.0/26', '10.200.0.1/32']
c.ip_sub_net[0] = '127.0.0.0/25'
c.attribute_changed?(:ip_sub_net) # true
c.save!
ip_net = Client.find(c.id).ip_sub_net
ip_net.join(', ') # 127.0.0.0/25, 10.200.0.1/32
ip_net.first.to_s(:ip_with_hex_mask) # 127.0.0.0/255.255.255.128
ip_net.first.to_s(:ip_only) # 127.0.0.0
```
