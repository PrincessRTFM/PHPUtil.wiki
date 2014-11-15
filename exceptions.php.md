# `exceptions.php`

This file defines several subclasses of `Exception`.

## Requirements

- PHP >= 5.1.0

## Example

```php
function myFunc($thisShouldBeAnInteger) {
	if (!is_int($thisShouldBeAnInteger)) {
		throw new IllegalArgumentException("I was not expecting this!");
	}
	try {
		parse();
	}
	catch (Exception $e) {
		throw new MalformedSyntaxException("I don't know what you're doing, but stop it", $e, $parserState);
	}
}
```

## Notes

- Wrote the whole thing specifically for the `XML2CSS` class