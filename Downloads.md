This page contains the latest **unstable** and **unofficial** Kodi builds including the media import feature.

If the links don't work anymore please go to the [official discussion](https://forum.kodi.tv/showthread.php?tid=224794) and post about it.

- [Instructions](#instructions)
- [Downloads](#downloads)
- [Changelog](#changelog)
  - [Kodi v20.2](#kodi-v202)
  - [Kodi v20 Alpha 2](#kodi-v20-alpha-2)
  - [Kodi v19.4](#kodi-v194)
  - [Kodi v19.3](#kodi-v193)
  - [Kodi v19.1 Performance](#kodi-v191-performance)
  - [Kodi v19.1](#kodi-v191)
  - [Kodi v19 Performance v2](#kodi-v19-performance-v2)
  - [Kodi v19 Performance](#kodi-v19-performance)
  - [Kodi v19 RC1](#kodi-v19-rc1)
  - [Kodi v19 Beta 2](#kodi-v19-beta-2)
  - [October 8 2020](#october-8-2020)
  - [May 31 2020](#may-31-2020)
  - [April 11 2020](#april-11-2020)
  - [March 25 2020](#march-25-2020)
  - [February 27 2020](#february-27-2020)
  - [February 5 2020](#february-5-2020)
  - [January 22 2020](#january-22-2020)
  - [January 14 2020](#january-14-2020)
  - [January 12 2020](#january-12-2020)
  - [December 2019](#december-2019)

# Instructions

:warning: **These builds are based on Kodi Matrix 20.2 and are considered unstable**

:warning: **If you ran a previous version of this test build you need to delete your MyVideosXX.db**

***
**# For UPnP Sharing**

* Settings>Services>UPnP/DNLA  
  * Enable UPnP Support
    * Enable (Both Machines)
  * Share my libraries
    * Enable (Server)
  * Import media items from UPnP Servers
    * Enable  (Client)

* Then add your imports
  * Settings>Media Sources (Client)


***

**# For Media Server Imports**

**Enable Repo** - The MediaImport Repo is Installed but disabled.
  * Settings>Addons>My Addons>Addon Repository>repository.mediaimport>_
    * Enable

**Install the Importer**
  * Settings>Addons>Install from Respository>repository.mediaimport>mediaimport.emby/mediaimport.plex
     * NB. There are no settings for the addon itself so there is nothing to configure there._

**Add Your Media Provider** (Emby/Jellyfin/Plex Server)
  * Settings>Media Sources>All Media Providers or  Active Media Providers (Either should work).  
   * You should see your server here, sign in and follow instructions in ***Add Libraries (Imports)*** below.
  
   * If not, choose Add Provider…,  
      * then choose **Emby/Plex**, and add the URL of your server (http(s)://ipaddress:port)  
      * If your server is found, a dialog will pop up allowing you to enter and test your credentials.          
      * If authenticated, your server will now appear as a provider after the dialog closes. 

**Add Your Imports** (Libraries from your server)  

You should see the media types available there.  
   * Choose one, a dialog should pop up which allows you to choose what libraries are imported and synchronized.
   * The default is All, for importing all libraries of that media type.  
        * However, the setting can be changed to ***Choose...***, enabling you to select which libraries are imported from the multiselect dialog that appears.  
   * Having selected your library, or libraries, choose Ok.  
        * Synchronization should begin immediately.
        * There is also a Synchronize Tab which allows to edit what info is synchronized but the defaults are best be left as is for testing.  

**Play Imported Items**  
   * You can then return to Kodi’s Home screen and play whatever item has been imported. You do not have to wait for the import process to be completed.

# Downloads
* Build date: July 16, 2023
* [Source code](https://github.com/Montellese/xbmc/tree/media_import_20.0a2-Nexus)

|Platform|Architectures|
|---|---|
|![Windows](images/platforms/windows.png)|~x86~ / [x64](https://drive.google.com/file/d/17h-2SAL0CMLQ-KcHR8M9NgqdcoDug4gu/view?usp=sharing)|
|![Android](images/platforms/android.png)|[ARMv7a](https://drive.google.com/file/d/1QiZ0AlAAMh8MfwU0K2Vu4xO_Fuk-R2D2/view?usp=sharing) / [ARM64v8a](https://drive.google.com/file/d/1tbh8oeZ5oTxfgxLQuvwLsrKV3WAY5N9C/view?usp=sharing)|
|![Apple](images/platforms/apple.png)|[OSX](https://drive.google.com/file/d/15lk85ZxcJHw63xUvXVQrQDrOqU1-5QLZ/view?usp=sharing) / [iOS ARM64](https://drive.google.com/file/d/1_bhqKBZ6RAcPKTpM2UCEudJr-b2GSeyy/view?usp=sharing) / [tvOS](https://drive.google.com/file/d/1PrraXwdjqbY0Uc8X4NpQpZd64kFEJky9/view?usp=sharing) |
|![LibreELEC](images/platforms/libreelec.png)| ~RPi~ / ~RPi2~ / [RPi4](https://drive.google.com/file/d/1Oz3pZmtdtguSPG8c_AVo4EWEo9f_AQVn/view?usp=sharing) / [Generic](https://drive.google.com/file/d/1u9G15A4-hrJrDcFPtEkffKQwNfjClw7o/view?usp=sharing) /[Generic-Legacy](http://drive.google.com/file/d/1erbGYOcPTAwHzTPEPgZxuVZo6Zo6ukXo/view?usp=sharing) *| *|

\* LibreELEC builds.

# Changelog
## Kodi v20.2
* Rebased onto [Kodi 20.2 Nexus](https://github.com/xbmc/xbmc/releases/tag/20.2-Nexus)

## Kodi v20 Alpha 2
* Rebased onto []

## Kodi v19.4
* Rebased onto [Kodi 19.4 Matrix](https://github.com/xbmc/xbmc/releases/tag/19.4-Matrix)

## Kodi v19.3
* Rebased onto [Kodi 19.3 Matrix](https://github.com/xbmc/xbmc/releases/tag/19.3-Matrix)

## Kodi v19.1 Performance
* Potentially major performance improvements to the Python API (see [#19459](https://github.com/xbmc/xbmc/pull/19459))
  * Requires updated versions of `mediaimporter.emby` and `mediaimporter.plex` to see any effects

## Kodi v19.1
* Rebased onto [Kodi 19.1 Matrix](https://github.com/xbmc/xbmc/releases/tag/19.1-Matrix)
* Fixed media import with multiple separate profiles (fixes [#59](https://github.com/Montellese/xbmc/issues/59))

## Kodi v19 Performance v2
* Small performance improvements to the Python API
* Major performance improvements (factor 4) to adding actors to the video database (only tested with SQLite!)

## Kodi v19 Performance
* Rebased onto [Kodi Matrix](https://github.com/xbmc/xbmc/releases/tag/19.0-Matrix)
* Greatly improved the performance of adding media items retrieved from a media provider to the database (only tested with SQLite!)

## Kodi v19 RC1
* Rebased onto [Kodi Matrix RC1](https://github.com/xbmc/xbmc/releases/tag/19.0RC1-Matrix)
* Reworked and simplified database layout
* Improved / Fixed removing / cleaning up containers like tvshows, seasons and movie collections / sets (fixes [#68](https://github.com/Montellese/xbmc/issues/68) and [#72](https://github.com/Montellese/xbmc/issues/72))
* Improved the settings dialog (fixes [#74](https://github.com/Montellese/xbmc/issues/74) and [#75](https://github.com/Montellese/xbmc/issues/75))
* Added the import protocol next to the media provider (see [#73](https://github.com/Montellese/xbmc/issues/73))

## Kodi v19 Beta 2
* Rebased onto [Kodi Matrix Beta 2](https://github.com/xbmc/xbmc/releases/tag/19.0b2-Matrix)

## October 8 2020
* Rebased onto [Kodi Matrix Alpha 2](https://github.com/xbmc/xbmc/releases/tag/19.0a2-Matrix)

## May 31 2020
* Rebased onto [139b2af53d1856cb62c8207d66202a3d436b5b2b](https://github.com/xbmc/xbmc/commit/139b2af53d1856cb62c8207d66202a3d436b5b2b)
* Fixed "Reset resume point" context menu action

## April 11 2020
* Rebased onto [491318ddd316e4dd8b85406d7fb12ed2a59117f8](https://github.com/xbmc/xbmc/commit/491318ddd316e4dd8b85406d7fb12ed2a59117f8)
* Support automatically adding an add-on as a provider
  * Requires `<automaticallyaddasprovider>` tag for `<extension point="kodi.mediaimporter">` in addon.xml
* Support flag `prepare="true|false"` on `<providersettings>` and `<importsettings>` tag to indicate whether the mediaimporter add-on wants to manually prepare the settings or not (`loadprovidersettings` and `loadimportsettings` action)
* Restructured `<extension point="kodi.mediaimporter">`
  * Moved `protocol` attribute from `<extension>` to `<canlookupprovider>`
  * Added `mediaimporter.xsd` for XML schema verification

## March 25 2020
* Rebased onto [fe157eb163d65461ca4cd94024023df9d72e85d7](https://github.com/Montellese/xbmc/commit/fe157eb163d65461ca4cd94024023df9d72e85d7)
* Media imports can now dynamically choose between providing a full list or a changeset of imported items

## February 27 2020
* Rebased onto [aa2816ca2531d1eeaf2c05eab3ab91fafd5d2a31](https://github.com/Montellese/xbmc/commit/aa2816ca2531d1eeaf2c05eab3ab91fafd5d2a31)

## February 5 2020
* Handle media provider registration and activation in a separate job queue to faster detect changes
* Fixed not detecting a changed plot for movie sets
* Support adding (external) subtitles to the currently playing item in Kodi through the Python API
* Minor changes to the Python media import API

## January 22 2020
* Support importing movie sets together with movies
* Fix updating playback metadata on the media provider when having played a video from a widget

## January 14 2020
* Fixed an issue with always reimporting seasons and episodes due to artwork mismatch

## January 12 2020
* Fixed database creation / migration for MySQL
* 

## December 2019
* Fully support python-based media importers as add-ons
* Manually add media providers (which cannot be automatically detected)
