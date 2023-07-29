# Install guide

V3.0.0 is kinda easier to install than previous versions, but at the same time not? The certificate is the hard part. Let me show you.
They are two ways you can go about installing this.

## Windows

**Install using powershell script (Included)**
This will install the certificate for you and then install the package. Quick and easy, but no GUI.

1. Download the .zip file from the releases tab, then once downloaded extract to a folder.
2. In the folder, they will be a powershell script called Install.ps1, Right click and click Run with powershell
   ![GIF to show what to click](https://i.imgur.com/yMQn5Po.gif)
3. If install completes the app will be available in the start menu, or just by searching for it.

**Install the certificate manually**
1. Download the .zip file from the releases tab, then once downloaded extract to a folder.
2. Click on the .cer file should be called something like `SUPLauncher Package_3.x.x.x_x86_x64.cer`
3. Click `Install Certificate`
4. Click Local Machine then Next (Admin privileges may be needed)
5. Click 'Place all Certificates in the following store'
6. Search for and click 'Trusted People' then click OK
7. Click Next, and then Finish. If all done correctly should get a popup saying Import successful or something like that
   
![](https://i.imgur.com/KYe9LZD.gif)

9. Once that is all done, just open the .appxbundle and you will get a install GUI like your installing something from the store, Just click install.

# How to update

Download the latest release, and it should be as easy as just running the .appxbundle.

If this does not work and there's some kind of error. Uninstall the previous version then follow above steps to install again.