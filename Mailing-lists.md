### Initialize 
```ruby
require 'sendpulse/email_service/mailing_list'

mailinglist = SendPulse::EmailService::MailingList.new(your_client_id, your_client_secret, 'https', nil)
```

### Creating a mailing list
```ruby
mailinglist.create("New Mailing List")
```

### Editing a mailing list
```ruby
mailinglist.update({ id: mailinglist_id, name: "Update Mailing List" })
```

### Retrieving a list of mailing list
```ruby
mailinglist.list({ limit: 10, offset: 10 })
```

### Retrieving mailing list information
```ruby
mailinglist.get(mailinglist_id)
```

### Retrieving a list of emails from a mailing list
```ruby
mailinglist.get_emails(mailinglist_id)
```

### Adding emails to a mailing list
```ruby
mailinglist.add_emails(                                                                                                                                                                        |~
   {                                                                                                                                                                                                      |~
     id: id,                                                                                                                                                                                              |~
     emails: [                                                                                                                                                                                            |~
       {                                                                                                                                                                                                  |~
         "email": "test1@gmail.com",                                                                                                                                                                      |~
         "variables": {                                                                                                                                                                                   |~
           "variable1": "value1",                                                                                                                                                                         |~
           "variable2": "value2"                                                                                                                                                                          |~
         }                                                                                                                                                                                                |~
       },                                                                                                                                                                                                 |~
       {                                                                                                                                                                                                  |~
         "email": "test1@gmail.com",                                                                                                                                                                      |~
         "variables": {                                                                                                                                                                                   |~
           "variable1": "value1",                                                                                                                                                                         |~
           "variable2": "value2"                                                                                                                                                                          |~
         }                                                                                                                                                                                                |~
       }                                                                                                                                                                                                  |~
     ]                                                                                                                                                                                                    |~
   }                                                                                                                                                                                                      |~
 )
```

### Deleting emails from a mailing list
```ruby
mailinglist.delete_emails({ id: mailinglist_id, emails: ["test1@gmail.com"] })
```

### Retrieving information for specific email address from a mailing list
```ruby
mailinglist.get_email({ id: id, email: "test1@gmail.com" })
```

### Erasing a mailing list
```ruby
mailinglist.delete(mailinglist_id)
```

### Calculating the cost of a campaign carried out by a mailing list
```ruby
mailinglist.cost(mailinglist_id)
```