## How do I use the Validate class?

Create an instance of the `Validate` class and use the check method to validate your data. The check method takes an array of items to validate and the source array (usually `$_POST`).

## What happens if validation fails?
If validation fails, errors are added to the `$errors` array. You can retrieve these errors using the `getErrors` method.

## How do I add custom validation rules?
You can extend the `Validate` class and add your own validation methods. Use the `addError` method to add errors to the `$errors` array.

## How do I validate passwords?
Use the `validatePassword` method to validate passwords according to the defined rules (length, uppercase, lowercase, digit).

## Can I use multiple rules for a single field?
Yes, you can use multiple rules for a single field by specifying an array of rules in the check method.

Example:
```php
$validation->check([
    'username' => [
        'required' => ['message' => 'Username is required'],
        'min' => ['min' => 3, 'message' => 'Username must be at least 3 characters long'],
        'max' => ['max' => 20, 'message' => 'Username must not exceed 20 characters']
    ]
], $_POST);
```
