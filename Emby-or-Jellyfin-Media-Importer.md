Install the [Latest Build](https://forum.kodi.tv/showthread.php?tid=224794&pid=2934392#pid2934392).
The MediaImport Repo is Installed but disabled. To enable..

*** Settings>Addons>My Addons>Addon Repository>repository.mediaimport>enable***
* Settings>Addons>Install from Respository>repository.mediaimport>mediaimport.emby

    There are no settings for the addon itself so there is nothing to configure there.
Now go to 
* Settings>Media Sources>All Media Providers/Active Media Providers (Either should work).
    You should see your server here, sign in.
    If not, choose Add Provider…, then choose **EMBY**, and add the URL of your server (http(s)://ipaddress:port)

    If your server is found, a dialog will pop up allowing you to enter and test your credentials. Do so and click ok.

    If authenticated, your server will now appear as a provider after the dialog closes.

Choose it and choose Add Imports… .

    You should see the media types available there.

    Choose one, a dialog should pop up which allows you to choose what libraries are imported and synchronized.

    The default is All, for importing all libraries of that media type.
    However, the setting can be changed to choose, enabling you to select which libraries are imported from the multiselect dialog that appears.

    Having selected your library, or libraries, choose Ok.

    Synchronization should begin immediately.

    There is also a Synchronize Tab which allows to edit what info is synchronized but the defaults are best be left as is for testing.

You can then return to Kodi’s Home screen and play whatever item has been imported. You do