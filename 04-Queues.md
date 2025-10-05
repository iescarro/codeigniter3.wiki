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
<?php

class Test extends CI_Controller
{
    function __construct()
    {
        parent::__construct();
    }

    function job()
    {
        $this->load->jobs();
        TestJob::dispatch();
    }
}
```