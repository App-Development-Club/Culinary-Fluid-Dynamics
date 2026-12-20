# iOS tasks: katori-andaza

You build the SwiftUI version of the app: three sliders in, a temperature curve and a spice map out. This team has one hard requirement the others don't, which is a Mac with Xcode, so sort that out first. Creative owns the layout in Figma and Docs and PR owns the results format you'll decode.

## Start here

- [ ] List who on the team can get a Mac and an iPhone, and which Xcode version each can run, in a GitHub issue (small)
- [ ] Create a SwiftUI project in /ios, run it in the simulator, and commit it with the Xcode version in the README (small)
- [ ] Build the three sliders with Slider and @State, with labels showing the live value (small)
- [ ] Write Codable structs for the results file and decode the sample JSON in a unit test (small)
  - Needs: Docs and PR to finish docs/results-format.md first.

## Core work

- [ ] Put inputs and results into one observable view model so the charts update when a slider moves (medium)
- [ ] Plot temperature over time with Swift Charts (medium)
- [ ] Draw the spice concentration across the katori cross-section with SwiftUI Canvas (large)
- [ ] Mark the stable input range on the chart as a band using RectangleMark (medium)
  - Needs: the Python core owner to finish the sensitivity result first.
- [ ] Write XCTest cases for decoding and for slider ranges (medium)
- [ ] Add accessibility labels and values to every slider, then test the whole screen with VoiceOver on (medium)
- [ ] Write docs/ios-install.md explaining how to run the app on a real iPhone with a free Apple ID, including that the install expires after 7 days (small)

## If you have time

- [ ] Lay the screens out for iPad (medium)
- [ ] Add a light haptic tick when a slider enters the stable range (small)

## Questions you'll probably have

**Nobody on my team has a Mac. Now what?**
Tell the lead this week. Xcode only runs on macOS, and there's no free workaround. Check whether a department lab or a senior has one we can use (decide with the lead first).

**Can we put it on TestFlight or the App Store?**
Both need a paid Apple Developer Program membership. Unless the college already has one, no. For demo day, run it from Xcode on a Mac connected to the projector, or install it directly on a few volunteers' phones.

**Which iOS version do we target?**
Swift Charts needs iOS 16 or later, so make that the minimum.
