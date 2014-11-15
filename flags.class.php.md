# `flags.class.php`

The `Flags` class stores arbitrarily-named boolean flags. Its flags can be accessed in three different ways:

1. Object properties
2. Object methods
3. Array indices

## Requirements

- PHP >= 5.1.0

## Example

```php
$flags = new Flags();

/* Object property access */
$flags->myFlagName = true;
$flags->anotherFlag = false;
if ($flags->myFlagName) {
	// This code will be executed
}
if ($flags->anotherFlag) {
	// This code will not
}
if ($flags->nonexistantFlag) {
	// Neither will this, but no error will be raised either
}

/* Object method access */
$flags->newFlag(true);
$flags->foobar(false);
// Without a value, the flag is flipped
$flags->myFlagName();
// There is no way to retrieve the value of a flag with this method at present

/* Array index access */
$flags['this allows spaces in flag names'] = true;
$myFlagNameIsInThisVariable = "a variable flag name";
$flags[$myFlagNameIsInThisVariable] = false;
if ($flags['newFlag']) {
	// This will be executed
	// Remember, the last section called '$flags->newFlag(true)'
}
if ($flags['a variable flag name']) {
	// This will also be executed
}
```

## Notes

It doesn't matter what value you try to set the flag to, it only stores `true`/`false`. For example,
```php
$flags = new Flags();
$flags->myFlag = "string value";
if ($flags->myFlag === true) {
	// This will be executed - the flag can only be true/false
}
```