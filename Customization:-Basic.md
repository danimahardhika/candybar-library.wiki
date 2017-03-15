**NOTE:** __Customization__ **mostly** related to dashboard, not Icon Pack.

Files that you need to see:

1. [`dashboard_configurations.xml`](https://github.com/danimahardhika/candybar-library/wiki/Customization:-Basic#1-dashboard-configurations)
2. [`License.java`](https://github.com/danimahardhika/candybar-library/wiki/Customization:-Basic#2-license-checker-donation-and-premium-request)
3. [`dashboard_icons.xml`](https://github.com/danimahardhika/candybar-library/wiki/Customization:-Basic#3-dashboard-icons)
4. [`dashboard_icon_pack.xml`](https://github.com/danimahardhika/candybar-library/wiki/Customization:-Basic#4-icon-pack-related)
5. [`changelog.xml`](https://github.com/danimahardhika/candybar-library/wiki/Customization:-Basic#5-changelog)

## 1. Dashboard Configurations
Open `dashboard_configurations.xml` inside values folder, there will be a lot of options to configure the dashboard.
#### Theme
* `use_dark_theme` &#8594; `(true)` Use dark theme as default theme. `(false)` Use light theme as default theme.

#### Muzei Live Wallpaper
* `muzei_art_source_name` &#8594; Muzei Live Wallpaper art source name.
* `muzei_art_source_desc` &#8594; Muzei Live Wallpaper art source description.
* `muzei_color` &#8594; Muzei Live Wallpaper art source color.
* `ic_muzei_logo.png` &#8594; Muzei art source icon located in drawable-xxxhdpi folder. Replace it with your own icon.

#### Splash Screen
* ~~`use_splash_screen` &#8594; `(true)` Show splash screen when the app opened. `(false)` Don't show splash screen when the app opened.~~ Since release [**1.6.0**](https://github.com/danimahardhika/candybar-library/releases/tag/1.6.0) splash screen will be used by default.
* ~~`splash_screen_duration` &#8594; Duration of splash screen in milliseconds. If splash screen disabled `(use_splash_screen = false)` just ignore this option.~~
* `ic_splash_screen.png` &#8594; Splash screen icon located in `drawable-nodpi` folder. Replace it with your own icon.

#### Home
* ~~`enable_quick_apply` &#8594; Quick apply icon pack to default launcher. `(true)` Enable quick apply. `(false)` Disable quick apply.~~ Removed in release [**2.0.0**](https://github.com/danimahardhika/candybar-library/releases/tag/2.0.0)
* `home_title` &#8594; Text below home image
* `home_image` &#8594; Home image, you can use drawable or image url for home image. If you don't want to show image just set to empty `<string name="home_image"></string>`.

<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5UlpSb0pkQ0VsRFE" width="400" align="middle"></p>
<p align="center">Home image should have 16:9 aspect ratio</p>

* `home_description` &#8594; Description below home image. If you don't want to show description just set this to empty `<string name="home_description"></string>`.
* `google_play_dev` &#8594; Link to google play store developer. If you don't want to show this just set to empty `<string name="google_play_dev"></string>`.

#### Navigation Drawer
* `navigation_view_header` &#8594; Navigation drawer header image, you can use drawable or image url. If you don't want to show image just set to empty `<string name="navigation_view_header"></string>`.

<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5MVRUQUxkNFk4N0U" width="400" align="middle"></p>
<p align="center">Navigation view header should have 4:3 aspect ratio</p>

* `navigation_view_header_title` &#8594; Text on navigation drawer header. If you don't want to show text just set to empty `<string name="navigation_view_header_title"></string>`.

#### Icon Request

**NOTE:** Icon request reads `appfilter.xml` from `xml` folder.

* `enable_icon_request` &#8594; `(true)` Enable regular icon request. `(false)` Disable regular icon request.
* `enable_icon_request_limit` &#8594; `(true)` Enable regular icon request limit. `(false)` Disable regular icon request limit.
* `icon_request_limit` &#8594; Regular icon request limit count. Example if you set `icon_request_limit = 10`, user only able to make 10 request in all time. If regular icon request limit is disabled `(enable_icon_request_limit = false)`, just ignore this.
* `reset_icon_request_limit` &#8594; Regular icon request used count will be reset to 0 after the update. User only able to make specific number of request on each icon pack version. If regular icon request limit is disabled `(enable_icon_request_limit = false)`, just ignore this.
* `enable_premium_request` &#8594; `(true)` Enable premium icon request, pay to request. `(false)` Disable premium icon request.
* `dev_email` &#8594; Email address that will be used to send icon request.

#### Cloud Wallpapers
* `wallpaper_json` &#8594; Wallpaper json link. You can see json example <a href="https://github.com/danimahardhika/candybar-library/blob/master/json%20example/wallpaper_example.json">here</a>. If your Icon Pack doesn't contains any wallpaper, just set to empty `<string name="wallpaper_json"></string>`. Wallpapers section in navigation drawer will not visible. 

**NOTE:** Your wallpaper format **MUST** be `*.jpeg` or `*.jpg`.

* `enable_wallpaper_download` &#8594; `(true)` User able to download wallpaper. `(false)` User not able to download wallpaper, but user still able to apply wallpaper from dashboard.
* `card_wallpaper_auto_generated_color` &#8594; `(true)` Wallpaper card background color will be generated automatically based on wallpaper vibrant color. `(false)` Wallpaper card background will remain white or dark grey depends on theme used, light or dark.
* `wallpaper_show_name_author` &#8594; `(true)` Show name and author below wallpaper. `(false)` Hide name and author below wallpaper.
* `wallpaper_grid_preview_quality` &#8594; Set wallpapers grid preview image quality. Higher value means higher quality.

#### About
* `about_image` &#8594; About header image, you can use drawable or image url for about header image. If you don't want to show image just set to empty `<string name="about_image"></string>`.

<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5ZXhqMHh4X1hROFE" width="400" align="middle"></p>
<p align="center">About image should have 16:7 aspect ratio</p>

* `about_profile_image` &#8594; Profile image on about header, you can use drawable or image url for profile image.
* `about_title` &#8594; Text below `about_profile_image`.
* `about_desc` &#8594; Text below `about_title`.
* `about_email_title` &#8594; Email text.
* `about_email` &#8594; Email address that will be used to contact developer from about. If you don't want to show email just set `about_email` to empty `<string name="about_email"></string>`.
* `about_link_1_title` &#8594; Link 1 text. Link 1 must be included.
* `about_link_1_url` &#8594; Link 1 url, you can set url freely, just put the url here.
* `about_link_2_title` &#8594; Link 2 text. Link 2 is optional.
* `about_link_2_url` &#8594; Link 2 url, you can set url freely, just put the url here. If you don't want to show link 2, just set `about_link_2_url` to empty `<string name="about_link_2_url"></string>`.
* `show_contributors_dialog` &#8594; Show contributors dialog inside about section. Take a look inside `values/xml/contributors.xml` to add contributors.

#### Donation
* `enable_donation` &#8594; `(true)` Enable and show donation in navigation drawer. `(false)` Disable and hide donation in navigation drawer.

## 2. License Checker, Donation and Premium Request
**NOTE: IF YOU DISABLE LICENSE CHECKER, DONATION AND PREMIUM REQUEST, JUST IGNORE THIS.** 
<br>But if you enable one of them, License Checker, Donation, Premium Request or three of them, you need to open `License.java` inside `licenses` package. 

* `private static final boolean ENABLE_LICENSE_CHECKER` &#8594; `(true)` Enable license checker. `(false)` Disable license checker.
* `private static final byte[] SALT` &#8594; Random bytes. For easy way you can go to this site [www.random.org](https://www.random.org/strings/) 

1. Set generate **20** random strings. 
2. Each string should be **2** character long. 
3. Check **numeric digit (0-9)**. 
4. Choose **each string should be unique**
5. Get string

_Here an example_

```java
private static final byte[] SALT = new byte[] {
    66, 57, 94, 14, 05, 33, 22, 55, 10, 48, 90, 45, 40, 02, 36, 88, 76, 71, 86, 51
};
````
* `private static final String LICENSE_KEY` &#8594; You can get your license key from Google Developer Console. Open your app, choose **Services & APIs**, you will see your license key there.

_Here an example_

```java
private static final String LICENSE_KEY = "abvd$dsfb1235sdfb125...";
```
**NOTE:** You need to setup `SALT` and `LICENSE_KEY` if you enable **License Checker**. You need to setup only `LICENSE_KEY` if you disable **License Checker** and enable **Donation** or **Premium Request**.

* `private static final InAppBilling[] PREMIUM_REQUEST_PRODUCTS` &#8594; Premium request InApp Product Id and Premium request count.
* `private static final InAppBilling[] DONATION_PRODUCT` &#8594; Donation InApp Product Id.

**More info about InApp-Purchase can be found [here](https://github.com/danimahardhika/candybar-library/wiki/InApp-Purchase).**

## 3. Dashboard Icons
Open `dashboard_icons.xml` inside values folder. Place your icon, `*.png` files, inside `drawable-nodpi` folder.

* ~~`enable_global_icon_search` &#8594; `(true)` Use global icons search. `(false)` Icons search only for specific section.~~ Since release [**1.3.0**](https://github.com/danimahardhika/candybar-library/releases/tag/1.3.0) global icons search will be used as default.

* `icon_thumb_size` &#8594; Icon size.
* `icon_picker_column_width` &#8594; Icon column width. Icon size + 32dp.
* `show_icon_name` &#8594; `(true)` Show icon name below icon. `(false)` Hide icon name below icon.
* ~~`icon_sections` &#8594; Sections title.~~ Since release [**1.0.7**](https://github.com/danimahardhika/candybar-library/releases/tag/1.0.7) dashboard will read icons from `drawable.xml` same as Nova Launcher. Dashboard will sort icons alphabetically, you don't need to sort it manually.
* `enable_icons_sort` &#8594; `(true)` Dashboard will sort icon list from `drawable.xml` alphabetically. `(false)` Dashboard will leave icon list from `drawable.xml` as it is. By disabling this, icons section will load faster. You can use [CandyBar Icons Builder](https://github.com/danimahardhika/candybar-library/wiki/CandyBar-Tools#1-icons-builder) to generate `drawable.xml` that already sorted.

## 4. Icon Pack Related
Open `dashboard_icon_pack.xml` inside values folder.

#### Icon Pack Icon
Take a look inside `mipmap-` folder. Replace `icon.png` with your own icon.

#### Icon Pack Name
* `app_name`
* `theme_title`
* `theme_name`

#### Icon Pack Creator
* `theme_author`
* `developer_name`
* `developerName`
* `authorName`

#### Icon Pack Developer Website
* `authorLink`
* `developer_link`

#### Icon Pack Description
* `theme_description`
* `theme_info`
* `theme_ad_msg`

#### Icon Pack Feature Image for Apex Launcher
* `theme_feature` &#8594; Feature image name without extension.

#### Icon Pack Previews Image
* `theme_preview1` &#8594; Preview image name without extension.
* `theme_preview2` &#8594; Preview image name without extension.

## 5. Changelog
Open `changelog.xml` inside values folder, changelog support html formatting.

* `changelog_date` &#8594; Version date, will be shown below version number in changelog dialog. If you don't want to show date, just set `changelog_date` to empty `<string name="changelog_date"></string>`.
* `changelog` &#8594; Your changelog. Support html formatting.
<br>`<b>Text</b>` &#8594; **Bold text**
<br>`<i>Text</i>` &#8594; _Italic text_
<br>`<u>Text</u>` &#8594; <u>Underline text</u>

#### Change Icon Pack Version
Open module:app `build.gradle`.

* `versionCode`
* `versionName`