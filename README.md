# 📰 NewsCloud
 
**A Flutter news app that shows the latest headlines by category, lets you search them, and opens full articles inside the app.**
 
<p align="center">
  <img src="screenshots/1.png" width="260" alt="Screenshot 1" />
  <img src="screenshots/2.png" width="260" alt="Screenshot 2" />
  <img src="screenshots/3.png" width="260" alt="Screenshot 3" />
</p>
 
---
 
## Features
 
- **Top headlines** on the home screen, loaded live from [NewsAPI](https://newsapi.org/)
- **Browse by category:** Business, Health, Science, Sports and Technology, from a horizontal category bar
- **Search headlines** by keyword from the app bar
- **Read the full article** in an in-app WebView when you tap a story
- **Smooth image loading** with caching and a fallback image when a picture fails to load
- **Loading indicator** while data is fetched and a friendly **error message** when something goes wrong
- Articles without an image are skipped, so the feed stays clean
 
## Tech stack
 
| Area | Technology |
|---|---|
| Framework | **Flutter** / **Dart** |
| Networking | **Dio** → NewsAPI `top-headlines` endpoint |
| UI state | `StatefulWidget` + `FutureBuilder` |
| Article reader | `webview_flutter` |
| Images | `cached_network_image` |
 
## How it works
 
```
 Home / Category page ──► GetData service (Dio) ──► NewsAPI /v2/top-headlines
                                │
                                ▼
                   JSON ──► Post model ──► list of cards ──► tap ──► WebView
```
 
The `GetData` service requests `top-headlines` for a given category, parses each article into a `Post` model (image, title, description, URL), and the UI renders the list. Each category page reuses the same list widget with a different category.
 
## Project structure
 
```
lib/
├── Screens/     # home_page, card_page (category), webview_page
├── Widgets/     # app bar, category cards, post card, lists, loading and error widgets
├── Services/    # getdata.dart: NewsAPI requests
├── Classes/     # Post and Card models
└── main.dart
```
 
## Getting started
 
**Prerequisites:** [Flutter SDK](https://docs.flutter.dev/get-started/install), an emulator or device, and a free API key from [newsapi.org](https://newsapi.org/register).
 
```bash
git clone https://github.com/AhmedHossamEissa1/news_app.git
cd news_app
flutter pub get
 
# pass your own key at run time (never commit it)
flutter run --dart-define=NEWS_API_KEY=your_api_key_here
```
 
> NewsAPI's free plan is meant for development and testing, so it has request limits.
 
## Known limitations and next steps
 
- [ ] Search is **case-sensitive** and only filters the loaded headlines. It should query NewsAPI's `everything` endpoint and ignore case
- [ ] When a search has no matches, the app shows all articles instead of a "no results" message
- [ ] Headlines are fixed to the **US**. Add a country selector
- [ ] Move state to Bloc/Cubit, and separate the data layer from the UI
- [ ] Add pull-to-refresh, pagination, and offline caching
- [ ] Add loading / back navigation controls to the article WebView
- [ ] Add tests for the service and models
 
## Author
 
**Ahmed Hossam**
[Portfolio](https://ahmedhossameissa1.github.io/my-portfolio/) · [GitHub](https://github.com/AhmedHossamEissa1) · [LinkedIn](https://www.linkedin.com/in/ahmed-hossam-a426aa2b1/)
 
