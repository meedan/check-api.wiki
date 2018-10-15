These snippets are usually run from with the Rails console: `bundle exec rails c`

## Deactivate a user without deleting them
```
u = User.find_by :email => 'email@example.com'
u.is_active = false
u.set_send_email_notifications = false
u.save!
```