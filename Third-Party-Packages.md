# Third Party Packages
_Working with third-party packages._

DepAn relies heavily on third-party packages.  For obvious reasons, only legally licensed packages can be included in the distribution.  The current set is believed to be compliant.

A number of third-party packages are included in DepAn's base platfrom.  The availability of these packages can be relied upon by other plugins.

Some DepAn plugins include plugin-specific third-party libraries. For example, the ASM bytecode analysis library is packaged with the `depan-java-feature`. Any third party library that is shared across multiple plugins should be added to the base platform.

## Third-Party Inventory

DepAn currently uses the following third-party packages and versions.

Third Party | Feature | Release Jar | Notes
-------- | -------- | -------- | --------
Google Collections |  platform | guava-18.0.jar | OSGi compliant
Joda Time | platform | joda-time-2.9.jar  | OSGi compliant
Jogl OGL Library | platform | gluegen-rt-main-2.3.2, jogl-all-main-2.3.2 | repackaged for OSGI
Jung Graph Library | platform | jung2-2.0.1.jar, jung-algorithms-2.0.1.jar, jung-api-2.0.1.jar, jung-graph-impl-2.0.1.jar | repackaged for OSGI
Jung support libraries | platform | collections-generic-4.01.jar | repackaged for OSGI
XStream Serialization Library | platform | xstream-1.3.jar, xpp3_min.1.1.4c.jar | repackaged for OSGI
ASM Bytecode Analysis | Java | asm-5.0.4 | repackaged for OSGI



