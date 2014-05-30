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

### AccentSwitch

The library provides its own implementation of the native Switch widget. The advantage is that it is properly styled. To use it just reference it in your layout xml file providing the full classpath:
```xml
<com.negusoft.holoaccent.widget.AccentSwitch
	android:id="@+id/switch"
	android:layout_width="wrap_content"
	android:layout_height="wrap_content" />
```
And you can instantiate it in code too, of course. Note that the widget will always have the _Jelly Bean style_ (square thumb) instead of the _Ice Cream Sandwich style_ (trapezoid/triangle thumb).


### Colored Buttons

By applying the HoloAccent theme, your buttons will have the accent color applied when pressed or focused. Even if you explicitly specify any of the styles provided natively by android (_buttonStyle_, _buttonStyleSmall_, _buttonStyleInset_, _buttonStyleToggle_, _borderlessButtonStyle_) they will have the accent color set.

Apart from those, HoloAccent provides some additional colorful button styles:

- **buttonStyleColored**: Default button with dark accent color background background, bright when pressed.
- **buttonStyleColoredBright**: Default button with accent color background, dimmed when pressed.
- **buttonStyleSmallColored**: Colored version of buttonStyleSmall.
- **buttonStyleSmallColoredBright**: Dark colored version of buttonStyleSmall.

*each of the styles has an _inverse_ equivalent where its text color is just the opposite (i.e. buttonStyleColoredInverse).

In the following example, there is a simple layout with three button. The first one with the _default_ style, the second is _colored_ and the third one has a _bright colored_ style.

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
	android:layout_width="match_parent"
	android:layout_height="wrap_content"
	android:orientation="vertical" >
	<Button
		android:id="@+id/defaultButton"
		android:layout_width="wrap_content"
		android:layout_height="wrap_content"
		android:text="Default" />
	<Button
		android:id="@+id/coloredButton"
		style="?attr/buttonStyleColored"
		android:layout_width="wrap_content"
		android:layout_height="wrap_content"
		android:text="Colored" />
	<Button
		android:id="@+id/coloredBrightButton"
		style="?attr/buttonStyleColoredBright"
		android:layout_width="wrap_content"
		android:layout_height="wrap_content"
		android:text="Colored Bright" />
</LinearLayout>
```

The same options are available for ImageButton widgets. In this case you will need to apply **imageButtonStyleColored** or **imageButtonStyleColoredBright** instead.


### AccentSearchView

The SearchView is a common widget to provide search functionality in apps by showing an item in the action bar. It is usually hard to customize, so HoloAccent provides the AccentSearchView. Ususally, you will add this component in your menu xml resource. Just replace it by the HoloAccent implementation:

```xml
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android" >
    <item
        android:id="@+id/search"
        android:actionViewClass="com.negusoft.holoaccent.widget.AccentSearchView"
        android:icon="@android:drawable/ic_menu_search"
        android:showAsAction="always"
        android:title="@string/action_search">
    </item>
	...
</menu>
```

You can declare you variable as SearchView because AccentSearchView is a child of it. This means that you don't need to change your code:

``` java
Menu menu = ...;
SearchView searchView = (SearchView)menu.findItem(R.id.search).getActionView();
```

### Explicit Dark Accent Color

Usually, we specify the accent color and a darker variant is derived from it automatically. If we want to explicitly specify the dark version, we can do it with the _accentColorDark_ attribute.

For example, we can extend _Theme.HoloAccent.Light_ and specify a deep red color (#FF0000). We want the dark version to be very dark, so we will specify a red with value #330000:
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources xmlns:android="http://schemas.android.com/apk/res/android">
	<style name="MyTheme" parent="Theme.HoloAccent.Light">
		<item name="accentColor">#ff0000</item>
		<item name="accentColorTranslucent">#66ff0000</item>
		<item name="accentColorDark">#330000</item>
	</style>
</resources>
```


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