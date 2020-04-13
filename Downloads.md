This page contains the latest **unstable** and **unofficial** Kodi builds including the media import feature.

If the links don't work anymore please go to the [official discussion](https://forum.kodi.tv/showthread.php?tid=224794) and post about it.

- [Instructions](#instructions)
- [Downloads](#downloads)
- [Changelog](#changelog)
  - [April 11 2020](#april-11-2020)
  - [March 25 2020](#march-25-2020)
  - [February 27 2020](#february-27-2020)
  - [February 5 2020](#february-5-2020)
  - [January 22 2020](#january-22-2020)
  - [January 14 2020](#january-14-2020)
  - [January 12 2020](#january-12-2020)
  - [December 2019](#december-2019)

# Instructions

:warning: **These builds are based on Kodi Matrix pre-Alpha and are considered unstable**

:warning: **If you ran a previous version of this test build you need to delete your MyVideosXX.db**

# Downloads
* Build date: April 11 2020
* [Source code](https://github.com/Montellese/xbmc/tree/media_import_rebase_20200411)

|Platform|Architectures|
|---|---|
|![Windows](images/platforms/windows.png)|[x86](http://mirrors.kodi.tv/test-builds/windows/win32/KodiSetup-20200411-7f1ea774-media_import_rebase_20200411-x86.exe) / [x64](http://mirrors.kodi.tv/test-builds/windows/win64/KodiSetup-20200411-7f1ea774-media_import_rebase_20200411-x64.exe)|
|![Android](images/platforms/android.png)|[ARMv7a](http://mirrors.kodi.tv/test-builds/android/arm/kodi-20200411-7f1ea774-media_import_rebase_20200411-armeabi-v7a.apk) / [ARM64v8a](http://mirrors.kodi.tv/test-builds/android/arm64-v8a/kodi-20200411-7f1ea774-media_import_rebase_20200411-arm64-v8a.apk)|
|![Apple](images/platforms/apple.png)|[OSX](http://mirrors.kodi.tv/test-builds/osx/x86_64/kodi-20200411-7f1ea774-media_import_rebase_20200411-x86_64.dmg) / ~~iOS~~ &dagger; / [iOS ARM64](http://mirrors.kodi.tv/test-builds/darwin/ios-arm64/kodi-20200411-7f1ea774-media_import_rebase_20200411-ios64.deb) / [tvOS](http://mirrors.kodi.tv/test-builds/darwin/tvos/kodi-20200411-7f1ea774-media_import_rebase_20200411-tvos.deb)|
|![LibreELEC](images/platforms/libreelec.png)|[RPi](http://milhouse.libreelec.tv/builds/wipupnp/RPi/LibreELEC-RPi.arm-9.80-Milhouse-20200412215246-%230412w-g0365c1e.tar) / [RPi2](http://milhouse.libreelec.tv/builds/wipupnp/RPi2/LibreELEC-RPi2.arm-9.80-Milhouse-20200412215246-%230412w-g0365c1e.tar) / [RPi4](http://milhouse.libreelec.tv/builds/wipupnp/RPi4/LibreELEC-RPi4.arm-9.80-Milhouse-20200412215246-%230412w-g0365c1e.tar) / [Generic](http://milhouse.libreelec.tv/builds/wipupnp/Generic/LibreELEC-Generic.x86_64-9.80-Milhouse-20200412215246-%230412w-g0365c1e.tar) *|

&dagger; There seems to be a problem with Jenkins iOS build.

\* Thanks [@Milhouse](https://github.com/MilhouseVH/) for the LibreELEC builds.

# Changelog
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
