## Creating an Application

### Installing PHP

```
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://php.new/install/windows'))
```

### Creating an Application

```
composer create-project iescarro/codeigniter3 example-app
```

## Configuration

### Environment Based Configuration

### Database

```
DB_CONNECTION=sqlite3
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=../application/storage/database/development.sqlite3
DB_USERNAME=
DB_PASSWORD=
```

```
php public/index.php migrate
```

TODO: Improve the command

