# Changelog

## v1.6.2 - 2026-12-02

- Updated for `gleam_stdlib` v1.3.0.

## v1.6.1 - 2026-11-10

- Used bits-size for numbers too large for the JavaScript runtime to eliminate
  warnings.
- Changed `time` to return timestamp as result of arithmetic bit shift to avoid
  warnings for JavaScript target.

## v1.6.0 - 2026-03-31

- Added `to_base64` and `from_base64`.

## v1.5.1 - 2025-07-02

- Added support for the JavaScript target

## v1.5.0 - 2025-05-14

- Dependency requirements updated.

## v1.4.0 - 2025-04-03

- Added `nil` and `nil_string`.

## v1.3.0 - 2025-03-26

- Lowercase letters are now used in the text format.

## v1.2.0 - 2024-06-16

- Added support for UUIDv7 along with the `v7`, `v7_from_millisec`,
  `v7_string`, and `time_posix_millisec` functions.

## v1.1.0 - 2024-05-29

- Added `to_bit_array` and `from_bit_array`

## v1.0.0 - 2024-02-16

- Forked from `gleam_uuid`.
- Renamed to `youid`.
- Updated for Gleam v1.0.0.

## v0.1.1 - 2020-11-28

- Added v1_string()

## v0.1.0 - 2020-11-28

- Initial Release
