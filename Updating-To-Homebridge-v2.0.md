## For Users

To write

## For Plugin Developers

Because of the **Breaking Changes** in HAP-NodeJS v1.0.0, there may be some changes that you will have to make to your plugins.
- Common long-deprecated code patterns that may need updating:
  - Use of enums off the HAP API object are not support.
  - Examples:
    - Instead of `const Units = Characteristic.Units;` you will need to use `const Units = api.hap.Units;`
    - Instead of `const Formats = Characteristic.Formats;` you will need to use `const Formats = api.hap.Formats;`
    - Instead of `const Perms = Characteristic.Perms;` you will need to use `const Perms = api.hap.Perms;`