## Introduction

## Installation

```bash
php ignite install:cast
```
## Configuration

```php
<?php
// application/config/broadcast.php
defined('BASEPATH') or exit('No direct script access allowed');

$config = array(
  'default_broadcast_driver' => 'pusher',
  'broadcast_drivers' => [
    'pusher' => array(
      'driver' => 'pusher',
      'key' => getenv('PUSHER_APP_KEY'),
      'secret' => getenv('PUSHER_APP_SECRET'),
      'app_id' => getenv('PUSHER_APP_ID'),
      'options' => [
        'cluster' => getenv('PUSHER_APP_CLUSTER'),
        'useTLS' => true,
      ],
    )
  ]
);
```

## Event

```bash
php ignite make:event ChatMessage
```

```php
<?php
// application/events/ChatMessage.php
class ChatMessage implements IBroadcast
{
  var $user;
  var $message;

  function __construct($user, $message)
  {
    $this->user = $user;
    $this->message = $message;
  }

  function on()
  {
    return 'chat';
  }
}
```

## API

```php
<?php
// application/controllers/api/Chat.php
class Chat extends CI_Controller
{
  function __construct()
  {
    parent::__construct();
    $this->load->library('broadcast');
    $this->load->events();
  }

  function index()
  {

    $user = $_POST['user'] ?? 'Anonymous';
    $message = $_POST['message'] ?? '';

    broadcast(new ChatMessage($user, $message))->go();

    echo json_encode(['status' => 'Message sent']);
  }
}
```

## Test Controller

```php
<?php
// application/controllers/Test.php
class Test extends CI_Controller
{
  function __construct()
  {
    parent::__construct();
  }

  function chat()
  {
    $this->load->view('test/chat');
  }
}
```

## Client Side

```php
<!-- application/views/test/chat.php -->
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

      fetch('/api/chat', {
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

## Run

http://localhost:8000/test/chat

## CURL

```bash
curl -X POST -d "user=John&message=Hello friend!" http://localhost:8000/api/chat
```