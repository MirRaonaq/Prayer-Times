# PrayerTime

A calm, clear daily prayer schedule for the place you call home.

**Open the live site:** [prayer.mirraonaq.com](https://prayer.mirraonaq.com/)

PrayerTime shows Fajr, Dhuhr, Asr, Maghrib, and Isha, marks the current and upcoming prayer, and brings a Quran verse and optional reflection alongside the schedule. The layout adapts to your screen, whether you are checking at your desk or on your phone.

## Find your prayer times

1. Open [prayer.mirraonaq.com](https://prayer.mirraonaq.com/) and allow location access to use your current location.
2. Prefer not to use GPS? Choose **Change location** to look up a city or enter latitude and longitude.
3. See the current date, today's schedule, and the next prayer. Choose **Another verse** for a different Quran verse, or open **Reflection** for its accompanying reflection.

Times use the **Muslim World League** calculation method (Aladhan method 2) and display in the device's local time zone. Calculations may differ from a local mosque; check its timetable if you follow a different convention.

## Run the website locally

The public site is plain HTML, CSS, and JavaScript. No build step or npm install is needed. From the project folder, start Python's simple static server:

```powershell
python -m http.server 8000
```

Open [localhost:8000](http://localhost:8000). Allow location access or select **Change location**. A local web server also lets browser location features work without opening the page directly as a file.

## How it works

- **Aladhan** provides prayer times from your coordinates: [Prayer Times API](https://aladhan.com/prayer-times-api).
- **OpenStreetMap Nominatim** looks up cities: [Nominatim](https://nominatim.org/).
- The quote service provides the Quran verse, translation, and reflection.
- Optional sign-in and saved activity use **Firebase Authentication** and **Cloud Firestore**.

The browser requests permission before using GPS. When you request prayer times, coordinates are sent to Aladhan; city searches send the city name to Nominatim. The verse feature contacts the quote service. Signing in uses Firebase for authentication and saved account activity. The app does not promise that this information stays only on your device.

## Project files

- `index.html` - public prayer-times page
- `prayer-times.css` - schedule layout, palette, and responsive styling
- `styles.css` - existing account, dialog, and classroom styles
- `script.js` - prayer-time display, location search, verses, and account features
- `logo-prayertime.png` - site mark

The public GitHub Pages site is published from the `main` branch at the repository root.
