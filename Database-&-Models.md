## How call database ?
Don't forget to fill the config before calling the Database class. To call the Database, you need to create or auto generate models.

## How auto generate models ?
To do this, use the GeneratorFiles class (in index.php for example) like :

```php
$generatorFiles = new GeneratorFiles(true);
$generatorFiles->run();
```

## How to use the models ?
It's realy simple to use the models. The models extends the Database class so you can use all methods in the Database class. For example, you have a User model and you need to get all users :

```php
$users = User::getAll();
```

## Features of the Database :
- `public static getTable()` : get table which called
- `public static getColumns($table = null)` : get fields by table name
- `public static where($where, $params = [], $order = null, $limit = null)` : get values with SELECT query and clause WHERE
```php
$users = User::where('role_id > ?', [3]);
```
- `public static whereFirst($where, $params)` : get first row with SELECT query and clause WHERE like ('name = ?', ['foo'])
```php
$user = User::whereFirst('id = ?', [3]);
```
- `public static whereLast($where, $params)` : get last row with SELECT query and clause WHERE ('name = ?', ['foo'])
```php
$user = User::whereLast('role_id <= ?', [3]);
```
- `public static find($params, $order = null, $limit = null)` : get values by params array like (['name' => 'foo'], 'date_register DESC', 100)
```php
$users = User::find(['role_id' => 3, 'id DESC', 50]);
```
- `public static findFirst($params)` : get first row by params array like (['id' => 1])
```php
$user = User::findFirst(['email' => 'my@email.com']);
```
- `public static findLast($params)` : get last row by params array like (['id' => 1])
```php
$user = User::findLast(['name' => 'Foo']);
```
- `public static getById($id)` : get row by id
```php
$user = User::getById(10);
```
- `public static getAll($order = null, $limit = null)` : get all values in table
```php
$users = User::getAll();
```
- `public static count($where = null, $params = [])` : get number of rows with or without params
```php
$nbUsersWithRoleLessThan4 = User::count('role_id < ?', [4]);
```
- `public store()` : insert new row and return the id inserted OR update if you give an ID to the model
```php
$user = new User();
$user->setFirstname('Foo');
$user->setLastname('Bar');
$user->setEmail('my@email.com');
$user->store();

or

$user = new User(3); // 3 is an ID
$user->setFirstname('Foo');
$user->setLastname('Bar');
$user->setEmail('my@email.com');
$user->store();
```
- `public delete()` : delete a row
```php
$user = new User(3);
$user->delete();
```
- `public infoFk($targetModel = [])` : get all information of foreign key with the object which contain a fk. Example : $user->infoFk()
```php
$users = User::getAll();
foreach($users as $user) {
    $user->infoFk();
    or
    $user->infoFk('educ_id' => 'Education'); // to call the Education model
}
```
- `public static getLastId` : get the last id insert
```php
$userId = User::getLastId();
```
- `public static query($statement, $params = null)` : get a values with SQL statement and params
```php
$users = User::query('SELECT * FROM user');
```
- `public static exec($statement, $params)` : execute SQL statement (insert, update...) with params
```php
User::exec('DELETE FROM user WHERE id = ?', [2]);
```