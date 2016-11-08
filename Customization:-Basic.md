## 1. Dashboard Configurations
Open `dashboard_configurations.xml` inside values folder, there will be a lot of options to configure the dashboard.
#### Theme
* `use_dark_theme` &#8594; `(true)` Use dark theme as default theme. `(false)` Use light theme as default theme.

#### Muzei Live Wallpaper
* `muzei_art_source_name` &#8594; Muzei Live Wallpaper art source name.
* `muzei_art_source_desc` &#8594; Muzei Live Wallpaper art source description.
* `muzei_color` &#8594; Muzei Live Wallpaper art source color.
* `ic_muzei.png` &#8594; Muzei art source icon located in drawable-xxxhdpi folder. Replace it with your own icon.

#### Splash Screen
* `use_splash_screen` &#8594; `(true)` Show splash screen when the app opened. `(false)` Don't show splash screen when the app opened.
* `splash_screen_duration` &#8594; Duration of splash screen in milliseconds. If splash screen disabled `(use_splash_screen = false)` just ignore this option.
* `ic_splash_screen.png` &#8594; Splash screen icon located in drawable-nodpi folder. Replace it with your own icon.

#### Home
* `home_title` &#8594; Text on home image.
* `home_subtitle` &#8594; Text on home image below `home_title`.
* `home_image` &#8594; Home image, you can use drawable or image url for home image.
* `home_description` &#8594; Description below home image. If you don't want to show description just set this to empty `<string name="home_description"></string>`.
* `home_features` &#8594; Icon pack features.
* `google_play_dev` &#8594; Link to google play store developer. If you don't want to show this just set to empty `<string name="google_play_dev"></string>`.

#### Navigation Drawer
* `navigation_view_header` &#8594; Navigation drawer header image, you can use drawable or image url.
* `navigation_view_header_height` &#8594; Navigation drawer header image height.
* `navigation_view_header_title` &#8594; Text on navigation drawer header. If you don't want to show text just set to empty `<string name="navigation_view_header_title"></string>`.

#### Icon Request
* `enable_icon_request` &#8594; `(true)` Enable regular icon request. `(false)` Disable regular icon request.
* `enable_icon_request_limit` &#8594; `(true)` Enable regular icon request limit. `(false)` Disable regular icon request limit.
* `icon_request_limit` &#8594; Regular icon request limit count. Example if you set `icon_request_limit = 10`, user only able to make 10 request in all time. If regular icon request limit is disabled `(enable_icon_request_limit = false)`, just ignore this.
* `reset_icon_request_limit` &#8594; Regular icon request used count will be reset to 0 after the update. User only able to make specific number of request on each icon pack version. If regular icon request limit is disabled `(enable_icon_request_limit = false)`, just ignore this.
* `enable_premium_request` &#8594; `(true)` Enable premium icon request, pay to request. `(false)` Disable premium icon request.
* `dev_email` &#8594; Email address that will be used to send icon request.

#### Cloud Wallpapers
* `wallpaper_json` &#8594; Wallpaper json link. If your Icon Pack doesn't contains any wallpaper, just set to empty `<string name="wallpaper_json"></string>`. Wallpapers section in navigation drawer will not visible.
* `wallpaper_update_every_days` &#8594; Auto update wallpaper library. After cloud wallpapers loaded, wallpapers will be saved in database. After that rather than loading cloud wallpapers from json, dashboard will load wallpapers from database. After the value of `wallpaper_update_every_days` days, wallpaper library will be automatically refreshed without swipe down to refresh when user open wallpapers section.
* `card_wallpaper_auto_generated_color` &#8594; `(true)` Wallpaper card background color will be generated automatically based on wallpaper vibrant color. `(false)` Wallpaper card background will remain white or dark grey depends on theme used, light or dark.

#### About
* `about_image` &#8594; About header image, you can use drawable or image url for about header image.
* `about_profile_image` &#8594; Profile image on about header, you can use drawable or image url for profile image.
* `about_title` &#8594;
* `about_desc` &#8594;

#### Donation
* `enable_donation` &#8594; `(true)` Enable and show donation in navigation drawer. `(false)` Disable and hide donation in navigation drawer.

## 2. Donation and Premium Request
Open `License.java` inside `licenses` package.

## 3. Dashboard Icons
Open `dashboard_icons.xml` inside values folder.

## 4. Icon Pack Related
Open `dashboard_icon_pack.xml` inside values folder.

## 5. Changelog
Open `changelog.xml` inside values folder, changelog support html formatting.