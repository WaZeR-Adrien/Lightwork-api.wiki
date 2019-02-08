## How to add event in logs ?
You must create an instance of the Logs class and use the save() method :

```php
// Create new log
$log = new Log($code, $key, $date, $status, $method, $endpoint, $ip);

// Save in logs
$log->save();
```

## How to get all logs ?
You must use the static method getAll() :

```php
// Get all logs
$logs = Logs::getAll();
```