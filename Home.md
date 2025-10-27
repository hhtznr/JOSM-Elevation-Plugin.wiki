**Elevation** is a plugin for the [OpenStreetMap](https://www.openstreetmap.org/) editor [JOSM](https://josm.openstreetmap.de/). It adds functionality for displaying terrain elevation at the mouse pointer location on the map as well as elevation contour lines. It is designed to use publicly available elevation data from NASA's [Shuttle Radar Topography Mission (SRTM)](https://www.earthdata.nasa.gov/sensors/srtm). It can be configured to automatically download SRTM elevation data as needed.

This wiki page covers installation and basic configuration. For a more detailed description see [JOSM/Plugins/Elevation on the OpenStreetMap Wiki](https://wiki.openstreetmap.org/wiki/JOSM/Plugins/Elevation).

![JOSM Elevation plugin -  Overview with highlighted features](https://github.com/hhtznr/JOSM-Elevation-Plugin/assets/57875126/6871d9e0-e881-4914-bc59-d08f22e83ae4)

# Installation
1. Copy the plugin JAR file `Elevation.jar` into the JOSM plugins directory. Under Linux, the plugins directory should be located at `$HOME/.local/share/JOSM/plugins`.
2. Launch JOSM and select `Edit -> Preferences` from the menu bar.
3. In the opened preferences dialog, select the tab `Plugins`.
4. In the sub-tab `Plugins`, select radio button option `Available`.
5. Search for `Elevation: [...]` in the list of available plugins and select the checkbox.
6. Click the `OK` button at the bottom.
7. It may be necessary to restart JOSM for the changes to take effect.

# Configuration

## Preferences dialog
1. From the JOSM menu bar, select `Edit -> Preferences`.
2. In the opened preferences dialog, select the tab `Elevation Data`.
3. Adapt the configuration to your needs.
4. Click the `OK` button at the bottom.

## Configuration options

| Option                                         | Default  | Description |
| ---------------------------------------------- | -------- | ----------- |
| Enable Use of Elevation Data                   | true     | Can be used to disable the plugin without the need to uninstall it. |
| Preferred SRTM Type                            | SRTM1    | The preferred type of SRTM data, either [SRTM1 or SRTM3](https://github.com/hhtznr/JOSM-Elevation-Plugin/wiki/_new#general). |
| Elevation Value Interpolation                  | bilinear | The type of value interpolation from the SRTM elevation raster data, either `bilinear` interpolation or `none`. With `bilinear`, the elevation value at a map coordinate will be interpolated from the four closest elevation raster values. With `none`, the elevation value with the raster coordinate which is closest to the map coordinate will be picked. |
| Max. Size of In-Memory Tile Cache              | 128      | The maximum size (MiB) of the cache storing used SRTM tiles in RAM. By practical considerations, the cache size should be set such that at least four SRTM tiles can be stored in RAM. |
| Enable Elevation Visualization Layer           | true     | Enables a specialized map layer which can display elevation contour lines, hillshade and an elevation raster computed from SRTM data.  |
| Layer Rendering Map Size Limit                 | 0.1      | Limit value of latitude or longitude (arc degrees) covered by the map view, where, if exceeded, elevation data caching as well as contour line and hillshade rendering will be temporarily switched off to avoid excessive CPU and memory usage. |
| Contour Line Isostep                           | 10       | Step between adjacent elevation contour lines (meters). |
| Contour Line Stroke Width                      | 1        | Width of the stroke used to draw elevation contour lines (px). |
| Contour Line Color                             | #D2B473  | Color of elevation contour lines. |
| Hillshade Illumination Source Altitude         | 45       | The angle of the hillshade illumination source above the horizon in the range from 0 (horizon) to 90° (overhead). |
| Hillshade Illumination Source Azimuth          | 315 (NW) | Anglular direction of the hillshade illumination source (N: 0, E: 90°, S: 180°, W: 270°). |
| Enable Automatic Downloading of Elevation Data | false    | If disabled, elevation in a map area can only be displayed if appropriate SRTM files have been [manually downloaded](https://github.com/hhtznr/JOSM-Elevation-Plugin/wiki/_new#manual-download) prior to launching JOSM. |
| Use Password Authentication                    | false    | Use Earthdata credentials for authorization of SRTM file downloads. |
| Use Authorization Bearer Token                 | true     | Use an Earthdata authorization bearer token for authorization of SRTM file downloads. |
| Earthdata User Name                            | ""       | Valid Earthdata user name required to authorize [automatic downloads](https://github.com/hhtznr/JOSM-Elevation-Plugin/wiki/_new#automatic-download) if password authentication is selected. |
| Earthdata Password                             | ""       | Valid Earthdata password required to authorize [automatic downloads](https://github.com/hhtznr/JOSM-Elevation-Plugin/wiki/_new#automatic-download) if password authentication is selected. |
| Earthdata Authorization Bearer Token           | ""       | Valid Earthdata authorization bearer token required to authorize [automatic downloads](https://github.com/hhtznr/JOSM-Elevation-Plugin/wiki/_new#automatic-download). |

# SRTM elevation data

## General
SRTM elevation data is subdivided into tiles, each covering 1° in longitude and 1° in latitude. The tiles are identified by the latitude and longitude of their south west (lower left) corner. There are two relevant types of tiles: _SRTM1_ and _SRTM3_.

_SRTM1_ tiles contain elevation data sampled at 1 arc-second and have an uncompressed size of about 25 MiB.

_SRTM3_ tiles contain elevation data sampled at 3 arc-seconds and have an uncompressed size of about 3 MiB.

For more information see [NASA's SRTM user guide](https://lpdaac.usgs.gov/documents/179/SRTM_User_Guide_V3.pdf).

## Downloading SRTM elevation data

### NASA Earthdata
#### General
SRTM elevation data files provided by NASA are compressed and have the extension `.hgt.zip`. NASA's data covers almost the complete Earth.

SRTM1 files can be downloaded from https://e4ftl01.cr.usgs.gov/MEASURES/SRTMGL1.003/2000.02.11/.

SRTM3 files can be downloaded from https://e4ftl01.cr.usgs.gov/MEASURES/SRTMGL3.003/2000.02.11/.

#### Authorization of downloads
For downloading of files being authorized, NASA requires you to to register an Earthdata user account (free of charge) at [Earthdata Login User Registration](https://urs.earthdata.nasa.gov/users/new/).

#### Manual download
Upon manual download of SRTM files, you will be prompted your Earthdata user name and password.

Manually downloaded Earthdata SRTM files need to be placed in the subdirectories `elevation/Earthdata/SRTM1` and `elevation/Earthdata/SRTM3` of the JOSM cache directory. Under Linux, the JOSM cache directory should be located at `$HOME/.cache/JOSM`. It may be necessary to create the directories.

Downloaded SRTM files may not be uncompressed or renamed. Otherwise they will not be recognized by the plugin.

#### Automatic download
To enable automatic download by the **Elevation** plugin, you can use your Earthdata credentials (user name and password). Alternatively you can use an Earthdata authorization bearer token.

In each case, this information needs to be entered in the **Elevation** plugin preferences.

If you decide for the authorization bearer token, do the following to generate a token: 
1. Log into your [Earthdata user account](https://urs.earthdata.nasa.gov/home/).
2. Click on the menu option `Generate Token`.
3. Click on the button `GENERATE TOKEN`.

As soon as the token was generated, click on `SHOW TOKEN` or the _copy to clipboard_ option to copy the token. Copy the token into the appropriate text field of the **Elevation** plugin preferences and save it by clicking `OK`.

The token has an expiration date. Therefore, it will need to be recreated and reentered from time to time. A dialog will be shown if downloading of SRTM data fails due to an authorization error.

**Note:** It may be necessary to add `LP DAAC Data Pool` to the list of `Approved Applications`.

### Sonny's LiDAR Digital Terrain Models of Europe
#### General
[Sonny's LiDAR Digital Terrain Models of Europe](https://sonny.4lima.de/) provides elevation data, which is generally much more accurate than the data provided by NASA Eearthdata. However, as the name says, the data only covers Europe. Therefore, Sonny's elevation data is preferred by the plugin over NASA's elevation data, if a matching file of the user-configured SRTM type _SRTM1_ or _SRTM3_ is available for the current map view.

SRTM1 compatible DTM1 files can be downloaded from https://bit.ly/dtm-europe-1s-v2.

SRTM3 compatible DTM3 files can be downloaded from https://bit.ly/dtm-europe-3s-v2.

#### Manual download
Sonny's elevation data files can only be downloaded manually. However, no user name and password are needed. With the files being stored on Google Drive, it is not possible to derive download URLs from the expected file names. The files can be downloaded individually. Alternatively, the option to download all files in the respective folder as one or more ZIP big archives can be used. This option takes some time to proceed, but is effectively likely faster than downloading the files individually.

Manually downloaded Earthdata SRTM files need to be placed in the subdirectories `elevation/Sonny LiDAR/DTM1` and `elevation/Sonny LiDAR/DTM3` of the JOSM cache directory. Under Linux, the JOSM cache directory should be located at `$HOME/.cache/JOSM`. It may be necessary to create the directories.