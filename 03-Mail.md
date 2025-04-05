## Configuration

```
MAIL_MAILER=smtp
MAIL_HOST=smtp.example.com
MAIL_PORT=465
MAIL_USERNAME=noreply@example.com
MAIL_PASSWORD=your_password
MAIL_ENCRYPTION=null
MAIL_FROM_ADDRESS=noreply@example.com
```

```php
$this->load->library('mail');
Mail::to('email@example.com')->send('Hello, friend!');
```