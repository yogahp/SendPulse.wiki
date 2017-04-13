### Initialize
```ruby
require 'sendpulse/smtp_service'

smtp_service = SendPulse::SmtpService.new(your_client_id, your_client_secret, 'https', nil)
```

### Sending an email
```ruby
email = {
  html: '<html><body><h1>HTML</h1></body></html>',
  text: 'Text',
  subject: 'Subject',
  from: {
    name: 'Sender Name',
    email: 'sender@example.com'
  },
  to: [
    {
      name: 'Receiver Name',
      email: 'receiver@example.com'
    }
  ]
}

smtp_service.send_email(email)
```

### Retrieving a list of emails
```ruby
smtp_service.retrieve_emails
```

### Retrieving information for a specific email
```ruby
smtp_service.get_email(email_id)
```

### Unsubscribing a recipient
```ruby
emails = [                                                                                                                                                                                       |~
           {                                                                                                                                                                                              |~
             "email": "thenelse.v2@gmail.com",                                                                                                                                                            |~
             "comment": "comment1"                                                                                                                                                                        |~
           }                                                                                                                                                                                              |~
         ]                                                                                                                                                                                                |~

smtp_service.unsubscribe_recipient(emails)                                                                                                                                       ```