# About
* **VERSION: 0.3** - Alpha

# Running

###### Developer/Tester mode
* Install the app.
  _(Enable USB debugging, run with etc. [Android Studio](https://developer.android.com/studio/index.html))_
* Then you can log in with test account:

  _(t@es.t,DEVELOPER)_

**No internet or server connection required!**

**_Every changes stored only locally!_**

###### Manual
* Open res/values/string
* Set second value to the correct (_wlo1_) ip address (_wifi "localhost"_)

  _(Otherwise you will get a Server Error alert!)_
* Running the app

**If you get stack, ask help from the dev. team! Thanks!** :relaxed: 

# Technical Requirements
* Minimum SDK: 23, Android 6.0, _Marshmallow_
* Target SDK: 25, Android 7.1, _Nougat_
* Test on the following devices:
  * Samsung Galaxy S7 (_virtual device based on [Genymotion] (https://www.genymotion.com/)_)
  * LG Nexus 5

# Used frameworks
###### For running:
* [Appcombat](https://developer.android.com/reference/android/support/v7/appcompat/package-summary.html) _v7:25.1.1_ 
* [Material design](https://developer.android.com/design/material/index.html) _25.1.1_ 
* [OkHttp](http://square.github.io/okhttp/) _3.6.0_

###### For testing:
* Functional:
  * [JUnit](https://developer.android.com/training/testing/start/index.html) _4.12_
  * [Robolectric] (http://robolectric.org/) _3.2.2_
  * [Khronos OpenGl] (https://developer.android.com/reference/javax/microedition/khronos/opengles/package-summary.html) _2.1_
* UI
  * [Espresso](https://google.github.io/android-testing-support-library/docs/espresso/) _2.2.2_
  * [Android annotation](https://developer.android.com/studio/write/annotations.html) _25.1.1_

# Permissions
* **INTERNET**
* **ACCESS_NETWORK_STATE**
* **CHANGE_WIFI_STATE** _(for testing)_

# Activities Responsibility:

###MainActivity
######Main screen
######Profile screen
######Handle FormActivity
###FormActivity
######Manage form on screen
######Validate it as excepted
######Handle authentication

# Milestone Feature Note
_coming soon ..._