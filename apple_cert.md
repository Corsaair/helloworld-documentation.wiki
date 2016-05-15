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

Even if you plan only to distribute something free, it's better to establish a bit of trust with your users.

Even more true if you plan to actually sell the application you distribute (see this [blog post](https://successfulsoftware.net/2012/08/30/how-to-sign-your-mac-os-x-app-for-gatekeeper/)).

