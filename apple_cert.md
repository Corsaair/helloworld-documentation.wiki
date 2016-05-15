Apple Developer Certificates
============================

First, you will need an [Apple ID](https://appleid.apple.com/).

Second, you will need to buy an [Apple Developer License](https://developer.apple.com/account/).

Third, you will need to install and configure those certificates.

Introduction
------------

I'm not here to help sell developer licenses but if your goal is to produce command-line programs, desktop applications and iOS applications that you want to distribute to your final users obtaining a developer license bring a couple of advantages.

  - first, that developer license is not only for iOS  
    it will allow you to sign Mac OS X desktop applications  
    and also 3rd party applications and installers (pkg)
  - by signing your `pkg` or `app` you will avoid to explain  
    to your users how to go in "System Preference" then  
    "Security & Privacy", and under "Allow apps downloaded from"  
    to select "Anywhere"  
    ![apple allow apps](https://github.com/Corsaair/helloworld-documentation/blob/master/gfx/apple_allow_apps.png?raw=true)
  - if someone else repackage your app it will invalidate the signature

If you plan only to distribute something free, it's better to establish a bit of trust with your users.

Even more true if you plan to actually sell the application you distribute (see this [blog post](https://successfulsoftware.net/2012/08/30/how-to-sign-your-mac-os-x-app-for-gatekeeper/)).

[Developer ID and Gatekeeper](https://developer.apple.com/developer-id/)
> Gatekeeper is a feature introduced in OS X Mountain Lion that helps  
> protect users from downloading and installing malicious software.  
> Signing your applications, plug-ins, and installer packages with a  
> Developer ID certificate lets Gatekeeper verify that they are not  
> known malware and have not been tampered with.


Clean Install
-------------

  - Open Xcode  
    add your Apple ID (eg. `zwetan@corsaair.com` )
  - Close Xcode
  - Open Keychain Access app  
    in "View" select "Show Expired Certificates"  
    in both **login** and **System**  
    delete all certificates
  - Download the **Apple Worldwide Developer Relations Certification Authority**  
    [AppleWWDRCA.cer](https://developer.apple.com/certificationauthority/AppleWWDRCA.cer)  
    double-click it to install it in Keychain
  - from [Mac certs](https://developer.apple.com/account/mac/certificate/)  
    download **developerID_application.cer** and **developerID_installer.cer**  
    instal both by double clicking them
  - Open Xcode  
    in "Preferences / Accounts"  
    select your Team Name and click "View Details..."  
    either click "Create" or "Reset" for the following
    - iOS Development
    - iOS Distribution
    - Mac Development
    - Mac App Distribution
    - Mac Installer Distribution

The final result should look like  
![xcode account](https://github.com/Corsaair/helloworld-documentation/blob/master/gfx/apple_xcode_account.png)

and  
![xcode details](https://github.com/Corsaair/helloworld-documentation/blob/master/gfx/apple_xcode_details.png)

and  
![keychain certs](https://github.com/Corsaair/helloworld-documentation/blob/master/gfx/apple_keychain_certs.png)

(all certs should show in green "This certificate is valid")