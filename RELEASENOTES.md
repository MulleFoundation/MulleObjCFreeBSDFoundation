### 0.29.1




* `MulleObjCPosixFoundation` is no longer a direct dependency: it is neither linked nor imported, and its umbrella is no longer pulled in by the generated ``_MulleObjCFreeBSDFoundation-import.h``
* The `( Posix)` category implementations this library overrides are now reached at runtime through the linked `MulleObjCBSDFoundation` stack
* Documentation updated to reflect the simplified layering (`FreeBSD -> BSD -> Posix -> OSBase`) and idiomatic usage, where callers add the Foundation umbrella they need directly



* MulleObjCPosixFoundation is no longer linked or imported, and its headers are removed from the generated import header
* the MulleObjCBSDFoundation dependency is now pinned to tag latest-0.29

## 0.29.0

Various small improvements
