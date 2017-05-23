### Initialize 
```ruby
require 'sendpulse/email_service/sender'

sender = SendPulse::EmailService::Sender.new(your_client_id, your_client_secret, 'https', nil)
```

### Get list sender
```ruby
sender.list
```

### Creating a sender
```ruby
params = {
  email: "test@email.com",
  name: "Name"
}
sender.create(params)
```

### Deleting sender
```ruby
sender.delete("test@email.com")
```

### Get activation code
```ruby
sender.get_activate_code("test@email.com")
```

### Activating sender
```ruby
params = {
  email: "test@email.com"
  code: "youractivationcode"
}
sender.activate(params)
```