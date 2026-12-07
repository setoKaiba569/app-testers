# Mission: Code Route (Moroccan driving-licence theory app), new user + ad check

First read AGENT_BRIEF.md and follow ALL of its tools, rules and report format.
This file only adds what to focus on for this app.

The app teaches the Moroccan driving-licence theory test (Arabic and French):
lessons, road signs, practice drills and timed mock exams with a score.
This is a DEBUG build: every ad is a Google TEST ad (it says "Test Ad").
Tapping a test ad is allowed; close it and go on.

## Do, in this order
1. First launch: get through onboarding / language choice to the home screen.
2. Open one lesson, stay on it at least 25 seconds (scroll and read), then press Back.
   Note whether a full-screen ad appears on leaving the lesson.
3. Start a practice drill, answer about 10 questions, finish or leave it.
4. Start a full mock exam, answer every question (guess fast), reach the result screen.
   Note whether a full-screen ad appears at the end, and whether a banner shows on results.
5. Leave the app (HOME key: `adb shell input keyevent KEYCODE_HOME`), wait 70 seconds,
   reopen it (`adb shell monkey -p com.wadifainfo.coderoute 1`). Note whether an app-open ad shows.
6. Browse the road-sign section and the settings, switch the language once.

## Report, in addition to the usual bugs
- An "Ads seen" table: step, ad type (banner / full screen / app open), shown yes/no,
  and whether closing it returned to the right screen.
- Any ad that covers buttons, blocks Back, or appears twice in a row.
- Crashes, frozen screens, text cut off or not mirrored in Arabic, wrong answers marked correct.
