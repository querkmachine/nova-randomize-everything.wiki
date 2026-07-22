Randomize Everything includes a few handy settings to tailor how it generates stuff. These can come in useful if, for example, you regularly generate numbers between 0 and 255, or want to insert email addresses with your country's own domain TLD.

Settings are accessed within Nova.

1. Open the Extensions Library by clicking 'Extensions' in the menu bar and then clicking on 'Extension Library...' (alternatively press <kbd>⌘ Command</kbd> + <kbd>⇧ Shift</kbd> + <kbd>2</kbd> on your keyboard).
2. Select Randomize Everything from the list on the left.
3. Click on the 'Settings' tab in the panel on the right.

The settings are split into sections according to which generators they affect.

## Strings

### String length
Changes the length of generated strings. Can be between `1` and `9999`. Default is `32`.

Affects: 
- Random string (alphabetical)
- Random string (alphanumeric)
- Random string (password-like)

## Numbers

### Insert numbers without prompting
If checked, will skip the prompt asking for a number range and will use the 'Default number range' setting instead. Unchecked by default.

Affects: 
- Random whole number
- Random decimal number
- Random binary number

### Default number range
The default minimum and maximum numbers to use for random number generation, as a comma-separated set of digits. Both numbers are inclusive. Defaults to `0,100` (a minimum of 0 and maximum of 100).

If 'Insert numbers without prompting' is checked, this setting will use the configured range immediately. Otherwise, the prompt will be prefilled with this setting.

Affects: 
- Random whole number
- Random decimal number
- Random binary number

> **Note:** Binary integers generation currently only supports positive numbers. Any numbers less than 0 will be rounded up to 0 when generating binary integers.

### Decimal places
How many decimal places floats should generate with. Allows values between `1` and `15`. Defaults to `5`.

Affects:
- Random decimal number

## Dates and times

### Date format
Allows you to choose the format of generated dates. Options are `YYYY-MM-DD` (ISO 8601 format), `DD/MM/YYYY` and `MM/DD/YYYY`. Defaults to `YYYY-MM-DD`.

Affects:
- Random date

### Time format
Allows you to choose the format of generated times. Options are the 24-hour clock and the 12-hour clock. Defaults to the 24-hour clock.

Affects:
- Random time

### Include seconds
Whether generated times include seconds. If not enabled, times will only contain hours and minutes. Defaults to being enabled.

Affects:
- Random time

### Earliest possible year
The earliest year that can be used in a generated date. Allows values between `0` and `9999`. Defaults to `1900`.

Affects:
- Random date
- Random date and time (ISO 8601) 

### Latest possible year
The latest year that can be used in a generated date. Allows values between `0` and `9999`. Defaults to `2100`.

Affects:
- Random date
- Random date and time (ISO 8601) 

### Timezone format
Whether to include timezone indicators in generated timestamps. Has three options:

- Use a randomized timezone offset (the default)
  - Selects an absolute hours and minutes offset from a list of real-world timezones. 
  - Generates dates like `2023-03-07T22:09:47+03:00`.
- Always use the UTC timezone
  - Suffixes timestamps with `Z`, the zone indicator for `z`ero offset from UTC.
  - Generates dates like `2023-03-07T22:09:47Z`.
- Do not use a timezone indicator
  - Omits a timezone, implicitly indicating this is a local time.
  - Generates dates like `2023-03-07T22:09:47`.

Affects:
- Random date and time (ISO 8601) 

## Colors

### Capitalize generated hex colors
If checked, generated hexadecimal colors will be presented in uppercase, as is the preferred standard by some web developers (`#BADA55` instead of `#bada55`). Checked by default.

Affects:
- Random hexadecimal color

### Output colors in CSS compatible formats
If checked, generated RGB and HSL colors will be formatted for use in CSS. Checked by default.

Affects:
- Random RGB color
- Random HSL color

## Web

### Possible domain extensions
A list of domain extensions (also known as TLDs, or top-level domains) to use when generating content that uses them. Useful if you want to localize randomized data to specific regions or use cases. Default is `[".com", ".net", ".org"]`.

Affects:
- Random domain name
- Random web address
- Random email address (unless 'Use real email domains' is enabled)

### Use real email domains
If checked, generated email addresses will use the domains of actual email providers instead of generating randomized domains. Unchecked by default.

> **Warning:** If enabled, there's a pretty good chance that Randomize Everything may generate real, existing email addresses, especially for popular providers like Gmail. Exercise caution, or just turn this setting off, if this could be a problem. 

Affects:
- Random email address 