# Broadcast

## Introduction

## Configuration

```bash
php ignite install:cast
```



```php
<?php
// application/controllers/Test.php
class Test extends CI_Controller
{
  function __construct()
  {
    parent::__construct();
  }

  function pusher()
  {
    $this->load->view('test/chat');
  }
}

```

## Client Side

```php
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Pusher Chat</title>

  <script src="https://js.pusher.com/7.0/pusher.min.js"></script>
  <script src="/js/cast.js"></script>

</head>

<body>
  <h2>Simple Chat</h2>
  <div id="messages"></div>
  <input type="text" id="user" placeholder="Your name">
  <input type="text" id="message" placeholder="Your message">
  <button onclick="sendMessage()">Send</button>

  <script>

    Cast.pusher('your_app_key', 'your_app_cluster')
      .channel('chat')
      .listen('message', function(data) {
        const messageContainer = document.getElementById('messages');
        const messageElement = document.createElement('p');
        messageElement.innerText = `${data.user}: ${data.message}`;
        messageContainer.appendChild(messageElement);
      });
      
    // Send a message to the server
    function sendMessage() {
      const user = document.getElementById('user').value;
      const message = document.getElementById('message').value;

      fetch('/api/broadcast', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/x-www-form-urlencoded'
          },
          body: `user=${encodeURIComponent(user)}&message=${encodeURIComponent(message)}`
        })
        .then(response => response.json())
        .then(data => {
          console.log(data.status);
          document.getElementById('message').value = ''; // Clear the message input
        })
        .catch(error => {
          console.error('Error:', error);
        });
    }
  </script>
</body>

</html>
```
