This document explains the steps to use HoloAccent on your project. Remember that this is only valid for projects with a minimum SDK version of 14 (Ice Cream Sandwich 4.0) or higher. It is also a basic setup, more advanced topics are discussed in other documents.

###  1. Add HoloAccent to your project as a library
On Eclipse, add the project to your workspace through "File > New > Project..." and select "Android Project From Existing Source" find the HoloAccent directory and accept. Then, right click on you project and select "Properties", there go to the "Android" section. There, press "Add..." and select HoloAccent from the list.
(TODO: add AndroidStudio/Gradle setup)

###  2. Apply the HoloAccent theme on your Manifest
First, you have to decide what theme to use. Each HoloAccent theme corresponds to a default Holo theme:
- Theme.Holo > Theme.HoloAccent
- Theme.Holo.Light > Theme.HoloAccent.Light
- Theme.Holo.Light.DarkActionBar > Theme.HoloAccent.Light.DarkActionBar

Then apply the theme to your application like this:

    <application
        android:icon="@drawable/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/Theme.HoloAccent.Light" >
    ...
    </application>

### 3. Add the resource management to your activities
You have to add the following code to EVERY ACTIVITY in your project:
``` java
    private final AccentHelper mAccentHelper = new AccentHelper();
    @Override
    public Resources getResources() {
    	return mAccentHelper.getResources(this, super.getResources());
    }
```
### 4. Change the default color
You are now set up. To change the color of your choice, you have to override the "@color/ha__accent" and "@color/ha__accent_translucent" colors. For example, to set the accent color to red, create a "colors.xml" file under the "res/values" directory with the following content:
``` xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="ha__accent">#ff0000</color>
    <color name="ha__accent_translucent">#66ff0000</color>
</resources>
```
Note that the value of "ha__accent" and "ha__accent_translucent" is the same, except that the second one contains "66" before, which indicates the opacity of the color.

Change these values and run the app again to see the result.