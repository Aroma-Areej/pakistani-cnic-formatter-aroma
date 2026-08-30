# Pakistani CNIC Formatter by Aroma Areej

A lightweight and simple utility package for Node.js to format, mask, validate, and extract basic information (province and gender) from Pakistani Computerized National Identity Cards (CNIC).

## Installation

Run the following command in your terminal to install the package:

```bash
npm install pakistani-cnic-formatter-aroma




Usage
Here is how you can use it in your project:

JavaScript
const cnicUtils = require('pakistani-cnic-formatter-aroma');

// 1. Format CNIC
const formatted = cnicUtils.format("3520212345671");
console.log(formatted); // Output: 35202-1234567-1

// 2. Mask CNIC
const masked = cnicUtils.mask("3520212345671");
console.log(masked); // Output: 35202-*******-1

// 3. Validate and Extract Details
const result = cnicUtils.validate("3520212345671");
console.log(result);
/* Output:
{
  isValid: true,
  error: null,
  raw: '3520212345671',
  formatted: '35202-1234567-1',
  masked: '35202-*******-1',
  province: 'Punjab',
  gender: 'Male'
}
*/




API Reference
format(input): Takes a string or number and returns a formatted CNIC string.

mask(input, maskChar): Masks the middle 7 digits. You can optionally pass a custom mask character.

validate(input): Performs checks and returns an object containing validation status, raw input, formatted version, masked version, province, and gender.




License
ISC