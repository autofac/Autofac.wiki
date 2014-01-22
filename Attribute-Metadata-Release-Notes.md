# A list of changes and bug fixes included in recent versions.

# 3.1.0

## Changes

- Added `WithMetadataAttribute` and `WithMetadataFilter` registration extensions.

- Added ability to filter constructor dependencies by key using attributes. Refactored attribute filtering mechanism so attribute implementations can define their own resolution criteria, enabling a single filter extension to be applied during registration but with any number of actual filters that can be used.

- Allowing the `MetadataAttribute` to be inherited so it doesn't need to be manually re-applied to custom metadata attributes.