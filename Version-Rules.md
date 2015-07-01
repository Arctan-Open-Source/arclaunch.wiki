# Version Rules
Versions of ArcLaunch are split into three parts: the major version number, the minor version number, and the patch version number.

## Major Version Number
Major versions are allowed to be entirely incompatible with each other. Launch files that operated correctly under one version. Examples of changes possible between major versions are changing the conceptual behavior of a tag, dropping support for certain tags, or even departing from XML file formats completely.

## Minor Version Number
Minor versions can introduce new features that allow new functionality but should support files from lesser minor versions with the same major version. The files from the previous version should conceptually behave in the same manner in both the new version and old version. Examples of changes possible between minor versions are adding a new XML tag, adding attributes to an XML tag, or adding support for a different file format altogether.

## Patch Version Number
Patch versions should retain the same overall behavior across versions and should not add new functionalities with only implementation details changed. In this way, the files used for one patch version should work with any other patch version with the same major and minor version. Conceptually, the input files should provide the same functionality across patch versions. Examples of changes possible between patch versions are bug fixes, adding support for another operating system, or other changes in implementation that retain the same behavior.

## Development Versions
These versions don't get their own numbering but instead gain the numbering for the version it's expected to become once development completes.