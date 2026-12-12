# NetBeans

Projects are NetBeans *Java with Ant* projects with existing sources.

## New project

1. Create the repository folder `ProjectName/` (`PascalCase`) with
   `src/`, `test/`, `README.md`, `LICENSE`, `.gitignore` & `.gitattributes`.
2. *File > New Project... > Java with Ant > Java Project with Existing Sources*.
    - Project Name: `ProjectName`, Project Folder: the repository folder.
    - Check *Use Dedicated Folder for Storing Libraries*: `.\lib`.
    - Source Package Folders: `src`, Test Package Folders: `test`.
3. *Project Properties*:
    - *Sources*: Source/Binary Format `JDK 8`, Encoding `UTF-8`.
    - *Libraries*: Java Platform: the JDK 8 platform
      (register it under *Tools > Java Platforms* first; currently OpenJDK 8u342).
    - *Libraries > Compile Tests*: `JUnit 4.13.2` & `Hamcrest 1.3`
      (copied into `lib/`).
    - *Application*: Title `ProjectName`, Vendor `S.Goessl`.
4. Create the main package `projectname` in `src/`.
    - Applications: main class `projectname.ProjectName`
      (*Project Properties > Run > Main Class*).
    - Libraries: no main class.

## Own libraries

Own library projects are added as project references:
*Project Properties > Libraries > Classpath > + > Add Project...*

- The library is built together with the project.
- The library repository must be checked out next to the project (e.g. `java/BetterSwing` & `java/Genealogy`).

## Files

| Path                          | Commit | Content                                       |
| ----------------------------- | ------ | --------------------------------------------- |
| `build.xml`                   | yes    | Ant build script, includes `build-impl.xml`   |
| `manifest.mf`                 | yes    | Jar manifest                                  |
| `nbproject/project.properties`| yes    | Project settings                              |
| `nbproject/project.xml`       | yes    | Project definition & references               |
| `nbproject/build-impl.xml`    | yes    | Generated build script                        |
| `nbproject/genfiles.properties` | yes  | Checksums of generated files                  |
| `lib/`                        | yes    | Libraries (JUnit, Hamcrest, CopyLibs)         |
| `nbproject/private/`          | no     | Local settings (open files, paths)            |
| `build/`, `dist/`             | no     | Build output                                  |

!!! question "Open"

    Ant with copied jars vs. Maven. See [D8](../../open-decisions.md#d8-java-build-system).

## Editor settings

TODO: Export the formatter settings (*Tools > Options > Editor > Formatting*) and document them here.
