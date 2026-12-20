# Android (native) tasks: katori-andaza

You build the Kotlin and Jetpack Compose version of the app: three sliders in, a temperature curve and a spice map out. Flutter will probably be a few weeks ahead on layout, so see what they've settled before inventing your own. Your data comes from the format Docs and PR is writing up.

## Start here

- [ ] Install Android Studio, create an empty Compose project in /android, run it on an emulator or your phone, and commit it (small)
- [ ] Add three Slider composables for dal level, haldi pinch and heat, with the current value shown beside each (small)
- [ ] Read docs/results-format.md and write the matching Kotlin data classes with kotlinx.serialization (small)
  - Needs: Docs and PR to finish docs/results-format.md first.
- [ ] Drop a sample results file into assets and print the parsed temperature list to Logcat on launch (small)

## Core work

- [ ] Ask the Flutter team how they're getting results (ported model, precomputed JSON or hosted) and follow suit unless native has a real reason not to (small)
- [ ] Hold the slider values in a ViewModel with StateFlow so rotating the phone doesn't reset them (medium)
- [ ] Draw the temperature chart with Vico or MPAndroidChart, and write two lines in docs/android-notes.md on why you picked one (medium)
- [ ] Paint the spice concentration across the katori cross-section with Compose Canvas (large)
- [ ] Shade the input range where the result barely changes on the chart (large)
  - Needs: the Python core owner to finish the sensitivity result first.
- [ ] Write JUnit tests for the JSON parsing and for slider values turning into the right input units (medium)
- [ ] Build a debug APK and run it on the oldest, slowest phone you can borrow, noting anything that stutters (small)

## If you have time

- [ ] Save the last five runs with Room and show them in a list (medium)
- [ ] Make the layout work in landscape and on a tablet-sized emulator (medium)

## Questions you'll probably have

**Why are three teams building the same app?**
Fair question. Flutter will likely ship first and covers both platforms. The native teams are here for the practice and for a polished option on each platform. If time runs short, the lead may cut one. Don't build features Flutter hasn't shown we need.

**Which Android version should we target?**
Android 8 (API 26) is a reasonable floor unless the team's own phones say otherwise (decide with the lead first).

**Can the app run the physics?**
Not the Python. Porting a simple 1D heat equation to Kotlin is possible, but only if the lead decides it's worth keeping two copies in sync.
