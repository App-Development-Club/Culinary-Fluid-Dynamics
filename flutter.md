# Flutter tasks: katori-andaza

You build the Flutter companion app: sliders for dal level, haldi pinch and heat go in, and a temperature curve and a spice map come out. This is probably the app most people will actually install, so the other mobile teams will watch what you settle on. Creative is designing the screens, and Docs and PR is writing the results format you'll read from.

## Start here

- [ ] Install Flutter, run the starter app on an emulator or your own phone, then commit a clean project to /flutter with the Flutter version noted in its README (small)
- [ ] Build one screen with three sliders and no logic behind them, each showing its live value (small)
- [ ] Open docs/results-format.md and write matching Dart classes, then parse the sample JSON in a plain Dart test (small)
  - Needs: Docs and PR to finish docs/results-format.md first.
- [ ] Compare fl_chart and one other charting package on a dummy temperature curve, and write a 10-line pros and cons in /docs (small)

## Core work

- [ ] Settle how the app gets results: port a simplified model to Dart, call a hosted Python service, or load precomputed JSON. Write the trade-offs on one page (decide with the lead first) (medium)
- [ ] Build the temperature-over-time chart using sample data from a bundled JSON file (medium)
- [ ] Draw the spice concentration across the katori cross-section with CustomPaint (large)
- [ ] Connect the sliders to the chosen results source so moving one redraws both charts (large)
  - Needs: the Python core owner to deliver results in the agreed format.
- [ ] Shade the band of inputs where the outcome barely changes on the temperature chart (large)
  - Needs: the Python core owner to finish the sensitivity result first.
- [ ] Write widget tests with flutter_test for slider limits and chart rendering (medium)
- [ ] Add a GitHub Actions workflow that runs flutter analyze and flutter test on every pull request (small)
- [ ] Build a release APK and install it on two different phones, noting anything that lags (medium)

## If you have time

- [ ] Add a compare mode that shows two runs on the same chart (medium)
- [ ] Publish a Flutter web build on GitHub Pages so people without the app can still try it (medium)
- [ ] Store the last few runs with shared_preferences and show them as a history list (medium)

## Questions you'll probably have

**Can the app run the Python code?**
Not directly. Hosted Python needs a server, and free hosting tends to sleep or disappear. Precomputed results are the cheapest option, but sliders then snap to a grid and you'd interpolate between points. Porting a simple model to Dart gives live results but means two copies of the physics. Ask the lead early.

**Do we need to wait for the physics to start?**
No. Everything in "Start here" and the first charts work with fake numbers. Keep the data layer behind one class so swapping in real results is a small change.

**Who decides the screen layout?**
Creative, in Figma. If the Figma file isn't ready, build the plain version and expect to restyle it.
