# Portfolio

**Stuart Rankin** · Updated December 2026

## Summary

Some of the code I've written from 2018 to the present. Most of it targets macOS and iOS and is written in Swift, with UIKit, AppKit, and SwiftUI for the interfaces.

| Project | Platforms | Stack | Summary |
|---|---|---|---|
| [FilterView](https://github.com/sjrankin/FilterView) | macOS, iOS | Swift, Metal, OpenCV | [Summary](#filterview-macos-ios) |
| [BoardTestG](https://github.com/sjrankin/BoardTestG) | macOS, iOS, Windows, Android | Godot | [Summary](#boardtestg-macos-ios-android-windows) |
| [Match3-Metal](https://github.com/sjrankin/Match3-Metal) | macOS, iOS | Swift, Metal | [Summary](#match3-metal-macos-ios) |
| [HUDViewWatch](https://github.com/sjrankin/HUDViewWatch) | iOS, watchOS, macOS | Swift | [Summary](#hudviewwatch-ios-watchos-macos) |
| [ColorManager](https://github.com/sjrankin/ColorManager2) | macOS (iOS-capable) | Swift | [Summary](#colormanager-macos) |
| [Flatland](https://github.com/sjrankin/FlatlandView) | macOS (iOS version available) | Swift, SceneKit, AppKit | [Flatland](#flatland-macos) |
| [FlatlandU](https://https://github.com/sjrankin/FlatlandU) | macOS, iOS, Windows, Android | Godot | [Summary](#flatland-universal) |
| [DeskBlockCam](https://github.com/sjrankin/DeskBlockCam) | macOS | Swift, SceneKit | [Summary](#deskblockcam-macos) |
| [BumpCamG](https://github.com/sjrankin/BumpCamG) | macOS, iOS, Windows, Android | Godot | [Summary](#bumpcamg) |
| [BumpCamM](https://github.com/sjrankin/BumpCamM) | macOS, iOS | Swift, Metal | [Summary](#bumpcamm) |
| [DeskImageFinder](https://github.com/sjrankin/DeskImageFinder) | macOS | Swift | [Summary](#desk-image-finder-macos) |
| [SpectrumAnalyzer](https://github.com/sjrankin/SpectrumAnalyzer) | macOS, iOS | Swift | [Summary](#spectrumanalyzer) |
| [Solar System Simulator + LLM](https://github.com/sjrankin/SolarSystem) | macOS, iOS, Windows, Android | Godot | [Summary](#solar-system-simulator-macos) |
| [Portal](https://github.com/sjrankin/Portal) | macOS | Swift | [Summary](#portal-macos) |
| [Squishy](https://github.com/sjrankin/Squishy) | macOS | Swift | [Summary](#squishy-macos) |
| [MacThermal](https://github.com/sjrankin/MacThermal) | macOS | Swift | [Summary](#macthermal-macos) |
| [WatchChat](https://github.com/sjrankin/WatchChat) | watchOS, iOS | Swift | [Summary](#watchchat-watchos-ios) |
| [Spherical](https://github.com/sjrankin/Spherical) | iOS, macOS | Swift, Metal | [Summary](#spherical-ios-macos) |
| [WordTime](https://github.com/sjrankin/WordTime) | watchOS | Swift | [Summary](#wordtime-watchos) |
| [StarFlight](https://github.com/sjrankin/StarFlight) | macOS, iOS, Windows, Android | Godot | [Summary](#starflight-ios-macos-windows-android) |
| [Celebrate](https://github.com/sjrankin/Celebrate) | iOS, macOS | Swift, Metal | [Summary](#celebrate) |

## Projects

### FilterView (macOS, iOS)
A macOS app, with some iOS functionality, that runs filters on images. It also has an imaging pipeline for chaining filters into a sequence.

[Link to FilterView repo](https://github.com/sjrankin/FilterView)

<img src="Images/FilterView+BoardTestG.gif" alt="Animation of FilterView streaming a video image of BoardTestG." width="600">

---

### BoardTestG (macOS, iOS, Android, Windows)
A Match-3 game built in Godot with a cubic board. It is cross-platform and performs well on all modern devices.

[Link to BoardTestG repo](https://github.com/sjrankin/BoardTestG) 

BoardTestG running in attract mode with a discontinuous 2D board.

<img src="Images/BoardTestGDiscontinuous.gif" alt="Animation of HUDView running.">


Additionally, I ported BoardTestG from Godot to Swift/Metal. This project, called [Match3-Metal](https://github.com/sjrankin/Match3-Metal), is functionally and visually mostly identical to BoardTestG.

---

### Match3-Metal (macOS, iOS)
Same game as [BoardTestG](#boardtestg-macos-ios-android-windows) but implemented in only Swift with Metal as the rendering infrastructure. This removes portability to non-Apple platforms but gives more control.

[LInk to Match3-Metal repo](https://github.com/sjrankin/Match3-Metal) 

---

### HUDViewWatch (iOS, watchOS, macOS)
This app on iPhones shows a live view with points of interest overlayed the camera view. The points of interest remain in place relative to the user as the phone is moved around. A watchOS companion app displays the same information (without the live view) on a radar plot. A companion macOS program is part of the project that mirrors the iPhone's orientation and location and points of interest.

Animation of HUDViewWatch running on an iPhone.\
<img src="Images/HUDViewWatchPortrait.gif" alt="Animation of HUDViewWatch running on an iPhone.">

Animation of HUDViewWatch running on an Apple Watch.\
<img src="Images/HUDViewWatchWatchTest.gif" alt="Animation of HUDViewWatch running on an Apple Watch.">

Animation of HUDViewMac running on a Mac Mini with the controller iPHone shown as well.\
<img src="Images/HUDViewMacDemo.gif" alt="Animation of HUDViewMac and HUDViewWatch running simultaneously.">

[Link to HUDViewWatch repo](https://github.com/sjrankin/HUDViewWatch)

### ColorManager (macOS)
Stores named colors and displays them as color chips. Originally written in C# and WPF for Windows, ported to macOS. (The app can run on iOS but several features are removed for that platform.)

View of theColor manager showing various colors.\
<img src="Images/ColorManagerStatic.png" alt="View of ColorManager showing colors." width="600">

[Link to ColorManager repo](https://github.com/sjrankin/ColorManager2)

---

### Flatland (macOS)
A three-dimensional view of the Earth, with some two-dimensional views, that shows earthquakes in real time. The display and UI are mostly SceneKit, with AppKit for some UI elements. It targets macOS, and I also have an iOS version. I used Claude to port it to RealityKit, but RealityKit lacked functionality that SceneKit provides and I ran into issues such as shadows and lighting availability. Given my recent experience with BoardTestG, I am planning on porting Flatland to Godot.

Flatland running on a Mac showing earthquakes current when the video was created.

<img src="Images/FlatlandView.gif" alt="Animation of Flatland running.">

[Link to Flatland repo](https://github.com/sjrankin/FlatlandView)

---

#### Flatland Universal
This is a port of Flatland (see above) to Godot via Claude. Claude enables straightforward cross-compilation to other platforms, which was one of the goals of Flatland Universal (project name FlatlandU).

Flatland Universal showing the orbiting welcoming text.

<img src="Images/FlatlandUWelcome.gif" alt="Animation of Flatland universal welcome text." width="500">

Flatland Universal in an alternate attract mode:

<img src="Images/FlatlandU-recording.gif" alt="Animation of Flatland universal welcome text." width="500">

[Link to FlatlandU repo](https://https://github.com/sjrankin/FlatlandU)

---

### DeskBlockCam (macOS)
A macOS app that converts live camera views into three-dimensional images using SceneKit.

DeskBlockCam running with a live view.

<img src="Images/UpdatedBlockCam.gif" alt="Animation of DeskBlockCam running.">

[Link to DeskBlockCam repo](https://github.com/sjrankin/DeskBlockCam)

---

#### BumpCamG
I ported DeskBlockCam to Godot. The first pass has most of the same features but a different UI. I added a few new features as well. See also [BumpCamM](https://github.com/sjrankin/BumpCamM).

Short animation of BumpCamG running.

<img src="Images/BumpCamGImageRotation.gif" alt="Animation of BumpCamG running.">

[Link to BumpCamG repo](https://github.com/sjrankin/BumpCamG)

---

#### BumpCamM
Port of BumpCamG to Swift/Metal (this is a port of a port). BumpCamM has a superset of functionality over [BumpCamG](https://github.com/sjrankin/BumpCamG) and a better user interface but loses portability to non-Apple operating systems.

Video of BumpCamM running with an old black and white video.

https://github.com/user-attachments/assets/2de5febb-636d-4da8-9b10-c33c4f02a31e

[Link to BumpCamM repo](https://github.com/sjrankin/BumpCamM)

---

### Desk Image Finder (macOS)
App that runs on Macs that searches for similar images. Answers the question: Do I already have this image somewhere? Arranges images in order of similarity.

<img src="Images/SearchResults.png" alt="Search results view from DeskImageFinder">

[Link to DeskImageFinder repo](https://github.com/sjrankin/DeskImageFinder)

---

### SpectrumAnalyzer
A quick app to apply a sound spectrum to a histogram of an app. The results were interesting but not what I was looking for.

<img src="Images/MusicSpectrumOnImage.gif" alt="Sound spectrum applied to an image via a histogram." width="500">

[Link to SpectrumAnalyzer repo](https://github.com/sjrankin/SpectrumAnalyzer)

---

### Solar System Simulator (macOS)
Simulation of the Earth's solar system written in Godot. I used Claude for the coding. I also installed a local LLM on my computer and use it directly from the simulator to create flights within the solar system.

https://github.com/user-attachments/assets/75bf1530-23fd-40b9-bce0-9af427b39276

[Link to Solar System Simulator repo](https://github.com/sjrankin/SolarSystem)

See also [StarFlight](https://github.com/sjrankin/StarFlight)

---

### StarFlight (iOS, macOS, Windows, Android)

App that plots the nearest ~100,000 stars closest to the sun and allows you to fly among them. Also displays constellations, which distort as you move to different places. Based on an old Google experiment (the idea only - no Google code or data was used).

https://github.com/user-attachments/assets/dc5f5f9d-190e-48eb-bc23-ad50056fa759

[Link to StarFlight Repo](https://github.com/sjrankin/StarFlight)

---

### Portal (macOS)
App that shows live views, videos, and still images in a series of windows. Each input is treated as a background for a given portal window at the physical location of the portal window itself. The source image/video/live view is not shown directly.

https://github.com/user-attachments/assets/c503cd58-8d8b-4428-911e-f60340b5c668

[Link to Portal Repo](https://github.com/sjrankin/Portal)

---

### Squishy (macOS)
This app loads audio files and allows the user to change its duration or pitch by changing the size of the window. This is more of a whimsical project than a production-worthy project, but it was quite enjoyable.

The video here has sound demonstrating the concepts. Be sure to enable sound to get the full effect. The sound file is a public domain recording created by a US government employee during the course of his work.

https://github.com/user-attachments/assets/28b04b0d-e845-48d2-8ad6-70d67350bf5f

[Link to Squishy Repo](https://github.com/sjrankin/Squishy)

---

### MacThermal (macOS)
App to track the temperature of a Mac computer real-time, both spot values and a graph of temperatures over time. This is used to get second-order indicators for processor/GPU usage.

Video of MacThermal running alongside [Match3-Metal](https://github.com/sjrankin/Match3-Metal).

https://github.com/user-attachments/assets/a41830a2-5e3d-4e69-8936-cfbd942659e3

[Link to MacThermal Repo](https://github.com/sjrankin/MacThermal)

---

### WatchChat (watchOS, iOS)
Small app to build my knowledge of creating apps for watchOS as well as communication between a companion iOS app and the Watch app itself. The Watch app receives text messages from the iOS companion app and can send messages to the companion app. The companion app offers reciprocal functionality.

<img src="Images/WatchChat.png" alt="View of a Watch running WatchChat (via the DeviceHub)." width="256">

[Link to WatchChat Repo](https://github.com/sjrankin/WatchChat)

---

### Spherical (iOS, macOS)
iOS app and a companion macOS app to create 360° spherical images from a phone. The app on the phone can display the images but the desktop app is better suited for that. 360° images can be displayed flat, on the outside of a sphere, or on the inside of a sphere.

https://github.com/user-attachments/assets/a573656c-3ca5-4a52-9f42-d4d8dfe1723f

[Link to Spherical Repo](https://github.com/sjrankin/Spherical)

Note the repo has three separate projects in it - one for iOS, one for macOS, and a Swift Package with common code.

---

### WordTime (watchOS)
watchOS app that displays the time as words. Has two word modes and one graphical mode.

https://github.com/user-attachments/assets/18a55ae7-d253-4d9f-b3e7-f987c06371ce

[Link to WordTime Repo](https://github.com/sjrankin/WordTime)

___


### Celebrate

An app that displays various holiday and seasonal scenes (in addition to celebratory scenes) and displays fireworks overhead. 

https://github.com/user-attachments/assets/fb79b240-a621-483f-b4c4-2036fe273ffd

[Link to Celebrate repo](https://github.com/sjrankin/Celebrate)
