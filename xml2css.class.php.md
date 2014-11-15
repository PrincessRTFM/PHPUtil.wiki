# `xml2css.class.php`

This file defines the `XML2CSS` class. It's the product of two revisions of a function-based method for turning XML into CSS, born of the hatred of needing to update half a dozen rules anytime the text size changes by two points.

## Requirements

- `exceptions.php`
  - PHP >= 5.1.0
- `flags.class.php`
  - PHP >= 5.1.0
- PHP's XML SAX parser library
  - libxml
    - PHP >= 5.1.0

## Example

```php
$xmlStart = <<<'EOS'
<?xml version="1.0"?>
<css>
	<vars>
		<var name="link colour" value="#CCCCCC" />
	</vars>
	<rules>
EOS;
$xmlEnd = <<<'EOS'
	</rules>
</css>
EOS;
// At least it's relatively easy to USE...
$strictMode = true; // If true, ALL errors are fatal
$converter = new XML2CSS($strictMode); // Strict mode doesn't need to be given, and defaults to false

// From a string
$converter->from($xmlStart);
// From a file
$converter->load("./myStyleFragment.xml");
// Continue with another string
$converter->from($xmlEnd);

// Magic stringification to the actual CSS
echo $converter;

// Call it like a function, and it'll try to decide whether you're passing a file path or raw XML
// Note that the converter's state is UNTOUCHED when using it like this!
// It won't remember any of the content you give it when called like a function.
$style = $converter("./stylesheet.xml");
```

## Notes

- When calling it like a function (`$myConverterObject("raw xml or file path")`), it actually creates a new converter object and uses that

### Caveats

- If the function call method is given content that does not point to a valid file, it will try to parse it as xml, _even if it isn't valid xml_.