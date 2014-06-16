Now that you have set up your project and you know how to use the library, you can read this document to learn about some features that might be useful for your app.

### Setup Without Extending AccentActivity

In case, for any reason, you need to implement an activity that doesn't extend AccentActivity, it is still possible to do so. You need to add the following code to your activity:
``` java
    private final AccentHelper mAccentHelper = new AccentHelper();
    @Override
    public Resources getResources() {
    	return mAccentHelper.getResources(this, super.getResources());
    }
```
Note that the accent color will be taken from the theme in this example. If you want to override it, you can use another constructor of _AccentHelper_ where you pass the color explicitly.

``` java
    private final AccentHelper mAccentHelper = new AccentHelper();
    @Override
    public Resources getResources() {
    	return mAccentHelper.getResources(this, super.getResources());
    }
```

### Support Library: ActionBarActivity & FragmentActivity

First of all, remember that HoloAccent supports Android 4.0+ (minSdkVersion="14"). This means that you don't need the support implementation of the action bar. So if you are using _ActionBarActivity_, consider replacing it by _FragmentActivity_, or even _Activity_.

If you need to use _FragmentActivity_, you could just do what is described in the previous point: Setup Without Extending AccentActivity.

Otherwise, you can use the [AccentFragmentActivity](https://github.com/negusoft/holoaccent/blob/master/HoloAccentExample/src/com/negusoft/holoaccent/example/activity/AccentFragmentActivity.java) implementations provided in the sample app. Just copy it into your project and let your activities extend it.

Likewise, you can use the [AccentSupportDialogFragment](https://github.com/negusoft/holoaccent/blob/master/HoloAccentExample/src/com/negusoft/holoaccent/example/fragment/AccentSupportDialogFragment.java) implementations provided in the sample app too. Just copy it into your project and let your dialog fragments extend it.


### Explicit Dark Accent Color

Usually, we specify the accent color and a darker variant is derived from it automatically. If we want to explicitly specify the dark version, we can do it with the _accentColorDark_ attribute.

For example, we can extend _Theme.HoloAccent.Light_ and specify a deep red color (#FF0000). We want the dark version to be very dark, so we will specify a red with value #330000:
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources xmlns:android="http://schemas.android.com/apk/res/android">
	<style name="MyTheme" parent="Theme.HoloAccent.Light">
		<item name="accentColor">#ff0000</item>
		<item name="accentColorDark">#330000</item>
	</style>
</resources>
```

If you decide to set the accent color programmatically, you can override the _getOverrideAccentColorDark()_ to explicitly set the dark version of the color.

### Extend HoloAccent Themes

Last but not least, it is encouraged to extend the HoloAccent themes to meet your needs and further customize the UI. You can do this as you would do with the default android themes. Create your style that extends the HoloAccent theme of your choice and modify the attributes you want.

In the following example we will extend Theme.HoloAccent.Light. We set the accent color to a bright red and change actionbar background to a light red. We will customize the default button background with a cool background that our designer created:
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources xmlns:android="http://schemas.android.com/apk/res/android">
	<style name="RedTheme" parent="Theme.HoloAccent.Light">
		<item name="accentColor">#ff0000</item>
		<item name="accentColorTranslucent">#66ff0000</item>
		<item name="android:actionBarStyle">@style/RedActionBarStyle</item>
		<item name="android:buttonStyle">@style/CoolButtonStyle</item>
	</style>
	<style name="RedActionBarStyle" parent="android:Widget.Holo.ActionBar">
		<item name="android:background">#ff8888</item>
	</style>
	<style name="CoolButtonStyle" parent="android:Widget.Holo.Button">
		<item name="android:background">@drawable/cool_button_background</item>
	</style>
</resources>
```
As usual, don't forget to apply the _RedTheme_ in the _AndroidManifest_ file.