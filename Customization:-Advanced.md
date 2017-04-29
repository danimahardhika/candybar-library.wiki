**NOTE:** Customization mostly related to dashboard, not Icon Pack.

## 1. Dashboard Colors
Open `colors.xml` inside values folder.

<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5RmRValRYajhFRU0" width="220" align="middle"/> <img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5SlI2aldMenVqYnM" width="220" align="middle"/> <img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5R01hT2NoNDNJaUU" width="220" align="middle"/> <img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5QUpOZmpPUURoQkk" width="220" align="middle"/> <img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5aUp6b29lSHk2YVE" width="220" align="middle"/> <img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5RkFZbmxrSERQQkE" width="220" align="middle"/> <img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5c0p3Vkxubm94WDQ" width="440" align="middle"/></p>

* `colorPrimary` &#8594; **2**, **10**
* `colorPrimaryDark` &#8594; **1**
* `colorAccent` &#8594; **6**
* `darkColorPrimary` &#8594; `colorPrimary` for dark theme
* `darkColorPrimaryDark` &#8594; `colorPrimaryDark` for dark theme
* `darkColorAccent` &#8594; `colorAccent` for dark theme
* `navigationBar` &#8594; **11**
* `navigationBarDark` &#8594; `navigationBar` for dark theme

#### Splash Screen
* `splashColor` &#8594; Splash screen background color

#### Navigation View
* `navigationViewTitle` &#8594; **12**
* `navigationViewTitleBack` &#8594; **13**
* `navigationViewText` &#8594; **16**
* `navigationViewTextDark` &#8594; `navigationViewText` for dark theme
* `navigationViewTextSelected` &#8594; **14**
* `navigationViewTextSelectedDark` &#8594; `navigationViewTextSelected` for dark theme
* `navigationViewSelectedBackground` &#8594; **15**
* `navigationViewSelectedBackgroundDark` &#8594; `navigationViewSelectedBackground` for dark theme

#### Swipe Refresh
* `swipeRefresh` &#8594; Refresh icon color when refreshing cloud wallpapers

#### Toolbar
* `toolbarIcon` &#8594; **3**
* `toolbarIconDark` &#8594; `toolbarIcon` for dark theme

#### Tabs
* `tabIndicator` &#8594; **22**
* `tabIndicatorDark` &#8594; `tabIndicator` for dark theme
* `tabText` &#8594; **21**
* `tabTextDark` &#8594; `tabText` for dark theme
* `tabTextSelected` &#8594; **20**
* `tabTextSelectedDark` &#8594; `tabTextSelected` for dark theme

#### Card
* `cardBackground` &#8594; **8**
* `cardBackgroundDark` &#8594; `cardBackground` for dark theme

#### Ripple
* `rippleColor` &#8594; **23**
* `rippleColorDark` &#8594; `rippleColor` for dark theme
* `rippleAccent` &#8594; **24**
* `rippleAccentDark` &#8594; `rippleAccent` for dark theme

#### Attributes
* `mainBackground` &#8594; **9**
* `mainBackgroundDark` &#8594; `mainBackground` for dark theme
* `primaryText` &#8594; **5**
* `primaryTextDark` &#8594; `primaryText` for dark theme
* `secondaryText` &#8594; **4**
* `secondaryTextDark` &#8594; `secondaryText` for dark theme
* `dividerList` &#8594; **7**
* `dividerListDark` &#8594; `dividerList` for dark theme

#### Fast Scroll
* `fastScrollHandle` &#8594; **19**
* `fastScrollHandleDark` &#8594; `fastScrollHandle` for dark theme

#### Popup Bubble
* `popupBubble` &#8594; **17**
* `popupBubbleText` &#8594; **18**

## 2. Navigation Drawer Icons
* `ic_drawer_home.png` &#8594; Home
* `ic_drawer_apply.png` &#8594; Apply
* `ic_drawer_icons.png` &#8594; Icons
* `ic_drawer_request.png` &#8594; Icon Request
* `ic_drawer_wallpapers.png` &#8594; Wallpapers
* `ic_drawer_settings.png` &#8594; Settings
* `ic_drawer_faqs.png` &#8594; FAQs
* `ic_drawer_about.png` &#8594; About

Those are icon name for navigation drawer icons. If you want to replace the icon, create image `.png` format with `114 x 114` pixels dimensions, name it exactly same as icon name provided above. Copy `*.png` file to `drawable-xxxhdpi` folder.

**NOTE:** You only need to create 1 icon for each with white color. CandyBar will recolor it based on color provided in `colors.xml`.

## 3. Launcher Icons
* `ic_launcher_abc.png` &#8594; ABC Launcher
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
* `ic_launcher_v.png` &#8594; V Launcher
* `ic_launcher_zenui.png` &#8594; ZenUI Launcher
* `ic_launcher_zero.png` &#8594; Zero Launcher

Those are icon name for launchers. If you want to replace the icon, create image `.png` format with `256 x 256` pixels dimensions, name it exactly same as icon name provided above. Copy `*.png` file to `drawable-xxxhdpi` folder.

## 4. Dashboard Font
Default font used is Roboto. If you want to change it, create folder inside `assets` folder named `fonts`. You will need 3 types of font for regular, medium, and bold.
* `Font-Bold.ttf` &#8594; Bold font
* `Font-Medium.ttf` &#8594; Medium font
* `Font-Regular.ttf` &#8594; Default font

Rename your font exactly same as font name provided above. Copy to `fonts` folder inside `assets` folder.

## 5. Exclude Certain Name Inside Icons Preview
Open `dashboard_icon_name_replacer.xml` inside values folder.
* `enable_icon_name_replacer` &#8594; `(true)` Enable icon name replacer. `(false)` Disable icon name replacer.
* `icon_name_replacer` &#8594; Put specific word that you want to repalce.

_Here an example_

You want to remove word `app_` or replace word `app_` with `(blank)`.
```xml
<string-array name="icon_name_replacer">
    <!-- Word "app_" will be replaced with "" -->
    <item>app_,</item>
</string-array>
```

**Format:** Word that you want to repalce + ,(comma) + Word that you want to replace with

## 6. Apex Launcher Settings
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

## 7. Frequently Asked Questions
You can add more question and answer for FAQs or replace whole FAQs with your own question and answer. Copy `dashboard_faqs.xml` from [here](https://github.com/danimahardhika/candybar-library/tree/master/core/src/main/res/values), paste inside values folder. You can edit `dashboard_faqs.xml` to add, remove, or replace whole FAQs with your own. If you want to restore to original FAQs, just delete `dashboard_faqs.xml` from values folder.

## 8. Splash Screen Text
Copy and paste this 
```xml 
<string name="splash_screen_title">CandyBar Material Dashboard</string>
``` 
to `dashboard_configurations.xml`. Replace "CandyBar Material Dashboard" with your own text.

_Here an example_

```xml
<string name="splash_screen_title">My Own Text</string>
```

If you don't want to show it, just set to empty. 
```xml
<string name="splash_screen_title"></string>
```
