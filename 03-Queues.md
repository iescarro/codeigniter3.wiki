## Introduction

## Creating Jobs

```sh
php ignite make:job TestJob
```

```php
<?php

class HelloJob extends CI_Job
{
  function __construct() {}

  function handle()
  {
    log_message('debug', 'HelloJob:handle() called!');
  }
}

```

```php
HelloJob::dispatch();
```