# Change Log

## v1.4.0

_Feb 2, 2026_

<!-- START: release_note -->

### Added

- **Union types.** Fields in schemas can be accepted as multiple types using arrays.
- **Strict validations.** Properties must conform to the required type. Casting operations have been removed.
- **Declare directory cleanup.** The directory where types are declared is cleaned each time, so unused types are removed.

<!-- END: release_note -->

## v1.3.0

_Sep 29, 2025_

<!-- START: release_note -->

### Added

- **`Yuppi.declare()` method.** Declare your Yuppi schema for TypeScript.
- **`enum` in string type.** Allows to accept only predefined strings.
- **`enum` in number type.** Allows to accept only predefined numbers.

### Changed

- **Asynchronous validate.** `Yuppi.validate()` method is no longer synchronous.

<!-- END: release_note -->

## v1.2.4

_Sep 5, 2025_

<!-- START: release_note -->

### Added

- **`enum` to string type.** Allows to accept only predefined strings.
- **`enum` to number type.** Allows to accept only predefined numbers.

<!-- END: release_note -->

## v1.2.0

_Jul 19, 2025_

<!-- START: release_note -->

### Added

- **Pattern `Domain`.** This pattern only accepts domain names.
- **Pattern `URI`.** This pattern accepts links with any protocol.

### Changed

- **If default is null, it becomes nullable.** When the default is null, it is assumed that the property may also be null.
- **Pattern `URL` name changed to `HTTP`.** To avoid confusion, the name of the pattern that accepts only the HTTP protocol has been changed.
- **Patterns have been edited.** Edited to make more accurate matching of patterns.

<!-- END: release_note -->

## v1.1.0

_Jun 19, 2025_

<!-- START: release_note -->

### Changed

- **Synchronous validate.** `Yuppi.validate()` method is no longer asynchronous.

<!-- END: release_note -->
