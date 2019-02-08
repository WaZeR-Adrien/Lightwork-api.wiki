## Captcha
Don't forget to fill the config before calling the Captcha class. This class allows you to check if the code of response of the captcha is valid. You must use the static method check() :

```php
if (Captcha::check($request->getBodies()->codeCaptcha) {
    // Success ...
} else {
    // Error ...
}
```

## Features of Utils :
- `public static createToken($withIp = true)` realize a random token, with or without ip hashed (sha1)
```php
$token = Utils::createToken();
```
- `public static between($needle, $min = null, $max = null)` check if the needle is between the min and the max
```php
$num = 24
if (Utils::between($num, 10, 30)) {
    echo 'success';
}
```
- `public static dateUs($date, $key = 'date')` convert the french date to us date (if is not a french date, generate an error)
```php
$dateUs = Utils::dateUs($date);
or
$dateUs = Utils::dateUs($dateLogin, 'date_login');
```
- `public static toTimestamp($date)` convert us date to timestamp
```php
$dateUs = Utils::dateUs($date);
$timestamp = Utils::toTimestamp($dateUs);
```
- `public static setInterval($callback, $seconds)` it is the equivalent to the setInterval in JS. To stop the interval, return true. Example : 
```php
Utils::setInterval(function($time) {
    echo $time;
    return ($time == 30); // Stop the interval when the time is 30 seconds
}, 10);
```
- `public static getHeader($header = null)` get the content of an header with its key
```php
$token = Utils::getHeader('token');
```
- `private static _getallheaders()` get all headers
- `public static match($pattern, $subject)` check if subject match with pattern previously enter in the kernel/Config.php file
```php
if (
    Utils::match(Config::getReg()['email'], $email)
) {
    echo 'success';
}
```
- `public static removeAttrs($array = [], $attrs = [], $type = 'obj')` remove all attributes of an array.
The attributes is pass in an array like ['email', 'password']...
```php
$users = User::getAll();
$users = Utils::removeAttrs($users, ['email', 'password'];
```
- `public static in_multi_array($array, $needle)` the same function that in_array but for multidimensional array
```php
$key = Utils::in_multi_array($users, 'my@email.com');
if ($key) {
    var_dump($users[$key];
}
```
- `public static setValuesInObject(&$haystack, $needle, $escape = [])` set the values of existing properties in object ($haystack) with the other object $needle which contain the same keys
```php
public static function addUser($post) {
    $user = new User();

    // Set all values sent in post in the user object
    Utils::setValuesInObject($user, $post, ['id'];
    
    $user->store();
}
```
- `public static checkPropsInObject($haystack, $needle, $type = [])` check the existing properties in object ($haystack) with the $needle array which contain the keys to check. Check also the type if necessary (if the $type contain the key)
```php
public static function editUserBio($put) {
    // Render an error E_A005 if the property biography is not in the put object
    Utils::checkPropsInObject($put, ['biography'], ['String']);
}
```
- `public static setRegex($type)` set the regex with the type (like : String => '\w+')
```php
$regex = Utils::setRegex('String');

echo $regex;
// Output : \w+
```
- `public static parse_http_put()` parse and get all data sent in put