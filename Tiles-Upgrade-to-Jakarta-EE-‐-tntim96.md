The is a summary of the Jakarta EE upgrade for tiles.

# Project And Dependencies
The projects involved and their dependencies are shown below:

```mermaid
graph TD;
    Tiles-->Tiles-Request;
    Tiles-Request-->Tiles-AutoTag;
    Tiles-Request-->Velocity-Tools;
```

# Maven Coordinate Changes
The group ID part `org` is replaced by `com.github.tntim96`. For example, `org.apache.tiles` would become `com.github.tntim96.apache.tiles`.

The artifact ID remains unchanged.

The version numbers have been incremented.

# Project Source, Build And Status
Main points
1. The project branch is `jakarta-upgrade` which was from the latest code, not from the previous release.
1. Dependencies have been upgraded for Jakarta EE. To enable this upgrade, portlet modules have been commented out and are now defunct.
1. All tests are passing in GitHub actions. The CI build is defined for each project in `.github/workflows/ci.yml`

Repositories
* https://github.com/tntim96/tiles
* https://github.com/tntim96/tiles-request
* https://github.com/tntim96/velocity-tools
* https://github.com/tntim96/tiles-autotag