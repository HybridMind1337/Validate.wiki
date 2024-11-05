This FAQ provides detailed descriptions and usage examples for the various constants defined in the Validate class, facilitating effective data validation in your application.

# Constants and Their Usage

### REQUIRED
_Description: Ensures that the value is not empty._

Usage:
```php
$validation->check([`
    `'username' => [`
        `'required' => ['message' => 'Username is required']`
    `]`
`], $_POST);
```

### MAX
_Description: Ensures that the value does not exceed a specified maximum length._

Usage:
```php
$validation->check([
    'username' => [
        'max' => ['max' => 20, 'message' => 'Username must not exceed 20 characters']
    ]
], $_POST);
```

### MIN
_Description: Ensures that the value meets a minimum length._

Usage:
```php
$validation->check([
    'username' => [
        'min' => ['min' => 3, 'message' => 'Username must be at least 3 characters long']
    ]
], $_POST);
```

### NUMERIC
_Description: Ensures that the value is numeric._

Usage:
```php
$validation->check([
    'age' => [
        'numeric' => ['message' => 'Age must be a number']
    ]
], $_POST);
```

### INT
_Description: Ensures that the value is an integer._

Usage:
```php
$validation->check([
    'age' => [
        'int' => ['message' => 'Age must be an integer']
    ]
], $_POST);
```

### PRICE
_Description: Ensures that the value is a valid price format._

Usage:
```php
$validation->check([
    'price' => [
        'price' => ['message' => 'Price must be a valid format']
    ]
], $_POST);
```

### MIN_NUMBER
_Description: Ensures that the value is greater than or equal to a minimum number._

Usage:
```php
$validation->check([
    'age' => [
        'min_number' => ['min' => 18, 'message' => 'Age must be at least 18']
    ]
], $_POST);
```

### MAX_NUMBER
_Description: Ensures that the value is less than or equal to a maximum number._

Usage:
```php
$validation->check([
    'age' => [
        'max_number' => ['max' => 65, 'message' => 'Age must not exceed 65']
    ]
], $_POST);
```

### DATE
_Description: Ensures that the value is a valid date._

Usage:
```php
$validation->check([
    'birthdate' => [
        'date' => ['format' => 'Y-m-d', 'message' => 'Birthdate must be a valid date']
    ]
], $_POST);
```

### IS_ARRAY
_Description: Ensures that the value is an array._

Usage:
```php
$validation->check([
    'tags' => [
        'is_array' => ['message' => 'Tags must be an array']
    ]
], $_POST);
```

### ARRAY_HAS_ONE_NOT_EMPTY
_Description: Ensures that the array has at least one non-empty value._

Usage:
```php
$validation->check([
    'tags' => [
        'array_has_one_not_empty' => ['message' => 'Tags array must have at least one non-empty value']
    ]
], $_POST);
```

### ARRAY_HAS_ONE
_Description: Ensures that the array has at least one value._

Usage:
```php
$validation->check([
    'tags' => [
        'array_has_one' => ['message' => 'Tags array must have at least one value']
    ]
], $_POST);\

```

### IN_ARRAY
_Description: Ensures that the value is in a specified array._

Usage:
```php
$validation->check([
    'status' => [
        'in_array' => ['in_array' => ['active', 'inactive'], 'message' => 'Status must be active or inactive']
    ]
], $_POST);
```

### OBJECT
_Description: Ensures that the value is an object._

Usage:
```
$validation->check([
    'user' => [
        'object' => ['message' => 'User must be an object']
    ]
], $_POST);
```

### EQUAL
_Description: Ensures that the value is equal to a specified value._

Usage:
```php
$validation->check([
    'confirmation' => [
        'equal' => ['value' => 'yes', 'message' => 'Confirmation must be yes']
    ]
], $_POST);
```

### NOT_EQUAL
_Description: Ensures that the value is not equal to a specified value._

Usage:
```php
$validation->check([
    'status' => [
        'not_equal' => ['value' => 'banned', 'message' => 'Status must not be banned']
    ]
], $_POST);
```

### DOMAIN
_Description: Ensures that the value is a valid domain._

Usage:
```php
$validation->check([
    'website' => [
        'domain' => ['message' => 'Website must be a valid domain']
    ]
], $_POST);
```

### HTML
_Description: Ensures that the value contains HTML tags._

Usage:
```php
$validation->check([
    'content' => [
        'html' => ['message' => 'Content must contain HTML tags']
    ]
], $_POST);
```

### DB_NOT_EXISTS
_Description: Ensures that the value does not exist in the database._

Usage:
```php
$validation->check([
    'username' => [
        'db_not_exists' => ['table' => 'users', 'column' => 'username', 'message' => 'Username already exists']
    ]
], $_POST);
```

### DB_EXISTS
_Description: Ensures that the value exists in the database._

Usage:
```php
$validation->check([
    'username' => [
        'db_exists' => ['table' => 'users', 'column' => 'username', 'message' => 'Username does not exist']
    ]
], $_POST);
```

### TEXTAREA
_Description: Ensures that the value is not empty when trimmed._

Usage:
```php
$validation->check([
    'comment' => [
        'textarea' => ['message' => 'Comment cannot be empty']
    ]
], $_POST);
```

### GREATER_THAN
_Description: Ensures that the value is greater than the value of another field._

Usage:
```php
$validation->check([
    'end_date' => [
        'greater_than' => ['than' => 'start_date', 'message' => 'End date must be greater than start date']
    ]
], $_POST);
```

### EMAIL
_Description: Ensures that the value is a valid email address._

Usage:
```php
$validation->check([
    'email' => [
        'email' => ['message' => 'Email must be a valid email address']
    ]
], $_POST);
```

### PREG_MATCH
_Description: Ensures that the value matches a specified regular expression._

Usage:
```php
$validation->check([
    'username' => [
        'preg_match' => ['pattern' => '/^[a-zA-Z0-9_]{3,20}$/', 'message' => 'Username must be alphanumeric and between 3 to 20 characters']
    ]
], $_POST);
```

### ONLY_LATIN_LETTERS
_Description: Ensures that the value contains only Latin letters._

Usage:
```php
$validation->check([
    'username' => [
        'only_latin_letters' => ['message' => 'Username must contain only Latin letters']
    ]
], $_POST);
```

### POST_MATCH
_Description: Ensures that the value matches the value of another field in the POST request._

Usage:
```php
$validation->check([
    'confirm_password' => [
        'post_match' => ['value' => 'password', 'message' => 'Passwords must match']
    ]
], $_POST);
```

### POST_NOT_MATCH
_Description: Ensures that the value does not match the value of another field in the POST request._

Usage:
```php
$validation->check([
    'new_password' => [
        'post_not_match' => ['value' => 'current_password', 'message' => 'New password must be different from the current password']
    ]
], $_POST);
```