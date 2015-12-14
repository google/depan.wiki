# Developing with Eclipse

If you are developing on Windows, ensure that Eclipse is configured to follow the DepAn coding convention.  See [Configuring Eclipse on Windows](https://github.com/google/depan/wiki/Configuring-Eclipse-on-Windows-for-DepAn-Development) for more details.

## Development Environment

DepAn development assumes a Unix-like environment.  This primarily means a `bash` shell, with Java 7 and Maven available on the path.  Windows-based developers will probably need to install Cygwin.  See [Configuring Eclipse on Windows](https://github.com/google/depan/wiki/Configuring-Eclipse-on-Windows-for-DepAn-Development) for more details.

## Clone Repository

The [DepAn git repository](https://github.com/google/depan) is hosted here, on GitHub.

```
git clone git@github.com:google/depan.git
```

## Command Line Build

Use the `Tools/buildRelease.sh` script to complete an initial Maven build before starting Eclipse. This creates several library files that are necessary for DepAn integration with the Eclipse IDE.

## Configure Workspace

Start Eclipse with a new workspace, and configure it with the following projects and settings.

1. Ensure UTF-8, Unix line-endings (“\n”).
2. Import only the projects `depan-luna-target`, `depan-osgi-library`, and `Tools` .
3. Open DepAn RCP Target (depan-luna-target.target) with Target Editor.
4. Wait for it to Resolve Target Definitions
5. Set as target platform
6. Under preferences
  1. Import `Depan.importorder` from `Tools/`.
  2. Import `Depan.xml` from `Tools/` for source code conventions.
7. Import all projects from depan repository.
  * Except Test projects.  If you import them accidentally, they can just be deleted from the workspace..