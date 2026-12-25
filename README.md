<div align="center">

# NewzBy: Add Ad

**Ad creation screens for NewzBy, built with Flutter.**

![Framework](https://img.shields.io/badge/Framework-Flutter-02569B?logo=flutter&logoColor=white)
![Language](https://img.shields.io/badge/Language-Dart-0175C2?logo=dart&logoColor=white)
![Maps](https://img.shields.io/badge/Maps-OpenStreetMap-7EBC6F?logo=openstreetmap&logoColor=white)

</div>

## About

This is the interface for creating an ad in NewzBy. You choose an ad type, fill in its details, and move on to the publish screen.

## Features

- **Four ad types:** Regular, Banner, Full and Half
- **Category picker** with business types to choose from
- **Date pickers** for the start and end dates
- **Map view** showing your current location on OpenStreetMap
- **Ad details:** fields such as title, description, company name, media and product link, depending on the ad type
- **Publish screen** at the end of the flow

## Tech stack

| Area | Used |
|---|---|
| App | Flutter, Dart |
| Map | flutter_map, OpenStreetMap |
| Location | geolocator |
| Dates | intl |

## Getting started

**You need:** a Flutter SDK that matches the version range in `pubspec.yaml`, and a device, emulator or browser to run on.

```bash
git clone https://github.com/jaypadmani/Add_Ad_NewzBy.git
cd Add_Ad_NewzBy
flutter pub get
flutter run
```

Allow location access when the app asks, so the map can open.

## Project structure

```text
lib/
├── RegularAds/  BannerAds/  FullAds/  HalfAds/    One screen for each ad type
├── ListItemDatePickerLocation/                    Category, dates and map
├── AddAdsDashBoard.dart                           Ad type cards
├── PublishAd.dart                                 Publish screen
└── main.dart
```

## Related projects

- [All Ads](https://github.com/jaypadmani/All_Ads_NewzBy): ad list and filters
- [Login Page](https://github.com/jaypadmani/LoginPage_NewzBy_Responsive): sign-in page

## Author

**Jay Padmani** · [GitHub](https://github.com/jaypadmani)
