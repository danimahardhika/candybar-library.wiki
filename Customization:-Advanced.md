<p><b>NOTE:</b> <i>Customization <b>mostly</b> related to dashboard, not Icon Pack.</i></p>
## 1. Dashboard Colors
Open `colors.xml` inside values folder.

<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5ZXFzMk05M0xoZWc" width="220" align="middle"> <img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5a1RpQ3RpVVg0Qjg" width="220" align="middle"></p>
<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5YmNacHdvM0NJSk0" width="220" align="middle"> <img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5U1pyd2k2SG5hVWs" width="220" align="middle"> </p>

* `colorPrimary` &#8594; **(1)**. `colorPrimary` will be used as background for `home_image`, `navigation_view_header`, and `about_image` when you set them to empty.
* `colorPrimaryDark` &#8594; **(2)**. On Android M, status bar icon color automatically changed based on `colorPrimaryDark` color. `#C0C0C0` - `#FFFFFF` will be marked as light, status bar icon color will be set to dark (black). Other than that color, status bar icon color will be set to light (white).
* `colorAccent` &#8594; **(8)**
* `darkColorPrimary` &#8594; `colorPrimary` for dark theme.
* `darkColorPrimaryDark` &#8594; `colorPrimaryDark` for dark theme.
* `darkColorAccent` &#8594; `colorAccent` for dark theme.

#### Splash Screen
* `splashColor` &#8594; Splash screen background color.

#### Navigation Drawer
* `navigationViewTitle` &#8594; **(10)**
* `navigationViewTitleBack` &#8594; **(9)**
* `navigationViewText` &#8594; **(12)**
* `navigationViewTextDark` &#8594; `navigationViewText` for dark theme.
* `navigationViewTextSelected` &#8594; **(11)**
* `navigationViewTextSelectedDark` &#8594; `navigationViewTextSelected` for dark theme.

#### Swipe Refresh
* `swipeRefresh` &#8594; Swipe refresh icon color in wallpapers section.

#### Toolbar
* `toolbarIcon` &#8594; **(3)**. Since release [**1.0.7**](https://github.com/danimahardhika/candybar-library/releases/tag/1.0.7) `home_title` and `home_subtitle` color changed to `homeTitle`.
* `toolbarIconDark` &#8594; `toolbarIcon` for dark theme.

#### Toolbar Search
* `searchToolbar` &#8594; Search background color.
* `searchToolbarDark` &#8594; `searchToolbar` for dark theme.
* `searchToolbarIcon` &#8594; Search icon color.
* `searchToolbarIconDark` &#8594; `searchToolbarIcon` for dark theme.
* `searchToolbarHintText` &#8594; Search hint text color.
* `searchToolbarHintTextDark` &#8594; `searchToolbarHintText` for dark theme.

#### Home
* `homeTitle`
* `homeTitleDark` &#8594; `homeTitle` for dark theme.

#### Tab
* `tabIndicator` &#8594; **(16)**
* `tabIndicatorDark` &#8594; `tabIndicator` for dark theme.
* `tabText` &#8594; **(15)**
* `tabText` &#8594; `tabText` for dark theme.
* `tabTextSelected` &#8594; **(14)**
* `tabTextSelectedDark` &#8594; `tabTextSelected` for dark theme.

#### Card
* `cardBackground` &#8594; **(4)**
* `cardBackgroundDark` &#8594; `cardBackground` for dark theme.
* `cardRipple` &#8594; **(17)**
* `cardRippleDark` &#8594; `cardRipple` for dark theme.
* `cardSelected` &#8594; Card background color in Icon Request when missing app selected.
* `cardSelectedDark` &#8594; `cardSelected` for dark theme.
* `rippleAccent` &#8594; **(19)**
* `rippleAccentDark` &#8594; `rippleAccent` for dark theme.

#### Attributes
* `mainBackground` &#8594; **(18)**
* `mainBackgroundDark` &#8594; `mainBackground` for dark theme.
* `primaryText` &#8594; **(5)**
* `primaryTextDark` &#8594; `primaryText` for dark theme.
* `secondaryText` &#8594; **(7)**
* `secondaryTextDark` &#8594; `secondaryText` for dark theme.
* `hintText` &#8594; **(13)**
* `hintTextDark` &#8594; `hintText` for dark theme.
* `dividerList` &#8594; **(6)**
* `dividerListDark` &#8594; `dividerList` for dark theme.

#### Wallpaper Preview
* `wallpaperStatusBar` &#8594; Wallpaper preview status bar color.
* `wallpaperToolbar` &#8594; Wallpaper preview toolbar color.

## 2. Navigation Drawer Icons
* `ic_drawer_home.png` &#8594; Home
* `ic_drawer_apply.png` &#8594; Apply
* `ic_drawer_icons.png` &#8594; Icons
* `ic_drawer_request.png` &#8594; Icon Request
* `ic_drawer_wallpapers.png` &#8594; Wallpapers
* `ic_drawer_settings.png` &#8594; Settings
* `ic_drawer_faqs.png` &#8594; FAQs
* `ic_drawer_about.png` &#8594; About
* `ic_drawer_donate.png` &#8594; Support Development

Those are icon name for navigation drawer icons. If you want to replace the icon, create image `.png` format with `114 x 114` pixels dimensions, name it exactly same as icon name provided above. Copy `*.png` file to `drawable-xxxhdpi` folder.

**NOTE:** You only need to create 1 icon for each with white color. CandyBar will recolor it based on color provided in `colors.xml`.

## 3. Home Features Icons
* `ic_features_icons.png` &#8594; Feature number of icons
* `ic_features_quality.png` &#8594; Feature icons quality
* `ic_features_wallpapers.png` &#8594; Feature wallpapers
* `ic_features_muzei.png` &#8594; Feature Muzei Live Wallpaper
* `ic_features_launchers.png` &#8594; Feature supported launchers
* `ic_features_others.png` &#8594; Feature other

Those are icon name for home features. If you want to replace the icon, create image `.png` format with `114 x 114` pixels dimensions, name it exactly same as icon name provided above. Copy `*.png` file to `drawable-xxxhdpi` folder.

**NOTE:** You only need to create 1 icon for each with white color. CandyBar will recolor it based on color provided in `colors.xml`.

## 4. Launcher Icons
* `ic_launcher_action.png` &#8594; Action Launcher
* `ic_launcher_adw.png` &#8594; ADW Launcher
* `ic_launcher_apex.png` &#8594; Apex Launcher
* `ic_launcher_atom.png` &#8594; Atom Launcher
* `ic_launcher_aviate.png` &#8594; Aviate Launcher
* `ic_launcher_cm.png` &#8594; CM Theme Engine
* `ic_launcher_go.png` &#8594; GO Launcher
* `ic_launcher_holo.png` &#8594; Holo Launcher
* `ic_launcher_holohd.png` &#8594; Holod Launcher HD
* `ic_launcher_itop.png` &#8594; iTop Launcher
* `ic_launcher_kk.png` &#8594; KK Launcher
* `ic_launcher_lg.png` &#8594; LG Home
* `ic_launcher_lucid.png` &#8594; Lucid Launcher
* `ic_launcher_m.png` &#8594; M Launcher
* `ic_launcher_mini.png` &#8594; Mini Launcher
* `ic_launcher_mn.png` &#8594; MN Launcher
* `ic_launcher_new.png` &#8594; New Launcher
* `ic_launcher_next.png` &#8594; Next Launcher
* `ic_launcher_nougat.png` &#8594; Nougat Launcher
* `ic_launcher_nova.png` &#8594; Nova Launcher
* `ic_launcher_s.png` &#8594; S Launcher
* `ic_launcher_smart.png` &#8594; Smart Launcher
* `ic_launcher_solo.png` &#8594; Solo Launcher
* `ic_launcher_zenui.png` &#8594; ZenUI Launcher

Those are icon name for launchers. If you want to replace the icon, create image `.png` format with `192 x 192` pixels dimensions, name it exactly same as icon name provided above. Copy `*.png` file to `drawable-xxxhdpi` folder.

## 5. Dashboard Font
Default font used is Roboto. If you want to change it, create folder inside `assets` folder named `fonts`. You will need 3 types of font for regular, medium, and bold.
* `Font-Bold.ttf` &#8594; Bold font
* `Font-Medium.ttf` &#8594; Medium font
* `Font-Regular.ttf` &#8594; Default font
* ~~`Font-Light.ttf` &#8594; Light Font~~ Since release [**1.2.0**](https://github.com/danimahardhika/candybar-library/releases/tag/1.2.0) `Font-Light.ttf` no longer used

Rename your font exactly same as font name provided above. Copy to `fonts` folder inside `assets` folder.

## 6. Exclude Certain Name Inside Icons Preview
Open `dashboard_icon_name_replacer.xml` inside values folder.
* `enable_icon_name_replacer` &#8594; `(true)` Enable icon name replacer. `(false)` Disable icon name replacer.
* `icon_name_replacer` &#8594; Put specific word that you want to repalce.

_<p>Here an example</p>_

You want to remove word `app_` or replace word `app_` with `(blank)`.
```xml
<string-array name="icon_name_replacer">
    <!-- Word "app_" will be replaced with "" -->
    <item>app_,</item>
</string-array>
```

**Format:** Word that you want to repalce + ,(comma) + Word that you want to replace with

## 7. Apex Launcher Settings
Open `apex_settings.xml` inside values folder.
* `drawer_background_color` &#8594; App drawer background color. Format with Hex color codes, `#aarrggbb`.
<br>`aa` &#8594; Alpha
<br>`rr` &#8594; Red
<br>`gg` &#8594; Green
<br>`bb` &#8594; Blue

I'm not sure about the rest

* `drawer_icon_dark`
* `drawer_icon_text_color`
* `drawer_list_selector_dark_pressed`
* `drawer_list_selector_light_pressed`
* `drawer_selected_dark`
* `drawer_selected_light`
* `drawer_shadow_color`
* `drawer_tab_text_color`
* `drawer_text_color`

## 8. Frequently Asked Questions
You can add more question and answer for FAQs, open `dashboard_faqs.xml` inside values folder.

## 9. Splash Screen Text
Copy and paste this 
```xml 
<string name="candybar_material_dashboard">CandyBar Material Dashboard</string>
``` 
to `dashboard_strings.xml`. Replace "CandyBar Material Dashboard" with your own text. 
_<p>Here an example</p>_
```xml
<string name="candybar_material_dashboard">My Own Text</string>
```

If you don't want to show it, just set to empty. 
```xml
<string name="candybar_material_dashboard"></string>
```
