SUCHANE - Android Studio project (v2.1)

HOW TO RUN
1. Install Android Studio (developer.android.com/studio).
2. File > Open > choose this "Suchane" folder. Wait for "Gradle sync" to finish.
3. Tools > Device Manager > create a phone emulator (or plug in your phone with USB debugging on).
4. Press the green Run button.
   To get an APK file: Build > Build Bundle(s) / APK(s) > Build APK(s).

API KEYS
Both keys live in local.properties: NEWS_KEY (newsdata.io) and CRICKET_KEY (cricketdata.org), not in the code. Without a key the app
still works and shows sample stories. Do NOT share local.properties or upload it to GitHub.
Note: any key inside an app can be pulled out of the APK. Before a public release, call the
news service from your own small server instead and keep the key there.

WHERE THINGS ARE
  MainActivity.java   screens: home, short news, cricket, magazines, profile, saved
  ArticleActivity.java the story screen
  Data.java           story data, saving, offline cache, news parsing, districts
  Ui.java             colours + shared pieces (story cards, buttons)
  Cricket.java        live cricket data (CricAPI)
  Img.java            picture loader
  assets/lang/*.txt   all text, one file per language (key=text). New keys that are missing
                      in a language automatically show in English.

See CHANGES.txt for what is new in this version.
