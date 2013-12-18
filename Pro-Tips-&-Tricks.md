Now that you have set up your project and you know how to use the library, you can read this document to learn about some features that might be useful for your app.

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

### Indeterminate Progress Indicator

It is also good to know that there is a little "enhancement" in the indeterminate horizontal progress indicator animation. The default animations show gaps moving from left to right. These gaps start slowly, they speed up until the middle and they slow down again towards the end. The problem is that we can only see this effect when the view is big enough. Usually, we will just see the first part of the animation, that means, the gaps accelerate until they disappear.

HoloAccent fixes this by showing the whole animation even when the widget is small. On top of that, the size of the gaps is constant no matter what the size of the widget but respecting the size of the gaps.

If you don't like this feature and you want to respect the original style, you have to turn to false the _enhancedIndeterminateProgress_ attribute. To do so, extend the HoloAccent theme (if you are not doing so already):
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources xmlns:android="http://schemas.android.com/apk/res/android">
	<style name="MyTheme" parent="Theme.HoloAccent.Light">
		<item name="enhancedIndeterminateProgress">false</item>
	</style>
</resources>
```

Note that we are applying the _Theme.HoloAccent.Light_ theme but you can choose the variant you prefer. And of course, you will have to apply the theme in the _AndroidManifest_ file as usual.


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