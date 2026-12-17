<div align="center">

# ShopEase — iOS E-Commerce App

**IIT Jodhpur Group Project — Swift, UIKit, MapKit, and Firebase mobile marketplace snapshot with architecture diagrams and project documentation.**

<p>
  <img src="https://img.shields.io/badge/Platform-iOS-000000?style=flat-square&logo=apple&logoColor=white" alt="Platform iOS">
  <img src="https://img.shields.io/badge/Language-Swift-F05138?style=flat-square&logo=swift&logoColor=white" alt="Swift">
  <img src="https://img.shields.io/badge/Backend-Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase">
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-6e7781?style=flat-square" alt="MIT License">
  </a>
</p>

<p>
  <a href="#overview">Overview</a> &nbsp;&middot;&nbsp;
  <a href="#key-features">Features</a> &nbsp;&middot;&nbsp;
  <a href="#architecture--screenshots">Architecture & Screenshots</a> &nbsp;&middot;&nbsp;
  <a href="#repository-structure">Structure</a> &nbsp;&middot;&nbsp;
  <a href="#getting-started">Getting Started</a> &nbsp;&middot;&nbsp;
  <a href="#documentation">Documentation</a>
</p>

</div>

---

## Overview

**ShopEase** (`e-commerce-app`) is an IIT Jodhpur coursework group project exploring mobile e-commerce application design on iOS using **Swift**, **UIKit**, **MapKit**, and **Firebase**.

This repository archives the Swift MVC source snapshot (`App/`), system architecture and UML class diagrams (`Img/`), UI screenshots, and the full project report ([`Documentation.pdf`](Documentation.pdf)).

### Project Objectives
- **Seamless Browsing:** Clean `UITableView`-driven catalog listing with asynchronous product image loading.
- **Seller Listing Workflow:** In-app item creation with photo selection via `UIImagePickerController` and cloud storage uploads.
- **Rich Product Details:** Dedicated product view displaying pricing, description, shipping details, seller contact information, and warehouse geolocation on an interactive `MKMapView`.
- **Cloud-Synced Data:** Real-time persistence backed by Firebase Realtime Database and Firebase Storage.

---

## Key Features

| Module | File | Responsibility |
|:-------|:-----|:---------------|
| **Data Model** | [`App/Items.swift`](App/Items.swift) | `Items` model with JSON serialization (`toJson()`) and Firebase `DataSnapshot` decoding |
| **Catalog & Upload** | [`App/ViewController.swift`](App/ViewController.swift) | Fetches items from Firebase Realtime Database, loads thumbnails from Firebase Storage, and adds new listings with `UIImagePickerController` |
| **Custom Cell** | [`App/ItemTableViewCell.swift`](App/ItemTableViewCell.swift) | Displays item title, price, shipping summary, and product thumbnail |
| **Item Detail & Map** | [`App/DetailViewController.swift`](App/DetailViewController.swift) | Renders full product metadata, seller contact info, shipping info, and warehouse location via `MapKit` |
| **App Lifecycle** | [`App/AppDelegate.swift`](App/AppDelegate.swift) · [`App/SceneDelegate.swift`](App/SceneDelegate.swift) | Initializes `FirebaseApp.configure()` and manages UIKit scene sessions |

---

## Architecture & Screenshots

<details open>
<summary><strong>MVC Architecture & Class Diagrams</strong></summary>

<br>

| MVC Architecture Diagram | Class Diagram |
|:------------------------:|:-------------:|
| ![MVC Architecture Diagram](Img/MVC%20Architecture%20Diagram.jpg) | ![Class Diagram](Img/Class%20Diagram.jpg) |

</details>

<details>
<summary><strong>App Screenshots</strong></summary>

<br>

| Screen 1 | Screen 2 | Screen 3 |
|:--------:|:--------:|:--------:|
| ![Screenshot 1](Img/1.jpg) | ![Screenshot 2](Img/2.jpg) | ![Screenshot 3](Img/3.jpg) |

</details>

---

## Repository Structure

```text
e-commerce-app/
├── App/
│   ├── AppDelegate.swift            # App entry point & Firebase initialization
│   ├── SceneDelegate.swift          # UIKit scene lifecycle
│   ├── ViewController.swift         # Product catalog feed & new-item creation
│   ├── DetailViewController.swift   # Product detail screen & MapKit view
│   ├── ItemTableViewCell.swift      # Custom catalog table cell
│   ├── Items.swift                  # Item model & Firebase snapshot mapping
│   ├── Base.lproj/
│   │   ├── Main.storyboard          # Main UI storyboard
│   │   └── LaunchScreen.storyboard  # Launch screen storyboard
│   ├── Assets.xcassets/             # App icon & color assets
│   └── Info.plist                   # App configuration
├── Img/
│   ├── MVC Architecture Diagram.jpg # System MVC diagram
│   ├── Class Diagram.jpg            # UML class diagram
│   ├── 1.jpg                        # UI screenshot 1
│   ├── 2.jpg                        # UI screenshot 2
│   └── 3.jpg                        # UI screenshot 3
├── Documentation.pdf                # Full project documentation & report
├── LICENSE                          # MIT License
└── README.md
```

---

## Getting Started

> **Note:** This repository preserves the coursework source snapshot under `App/` without the Xcode project wrapper (`.xcodeproj`) or dependency lockfiles.

To build and run locally on macOS with Xcode:

1. Create a new **iOS App** project in Xcode using **UIKit** (Storyboard interface) and **Swift**.
2. Add the Swift files, storyboards, and assets from [`App/`](App/) into your Xcode target.
3. Add Firebase dependencies via Swift Package Manager or CocoaPods:
   - `FirebaseCore`
   - `FirebaseDatabase`
   - `FirebaseStorage`
4. Create a Firebase project with **Realtime Database** and **Storage** enabled, download your own `GoogleService-Info.plist`, and replace the snapshot configuration file.
5. Build and run on an iOS Simulator or physical device (`Cmd + R`).

---

## Documentation

For complete design notes, requirements, and screenshots, see [`Documentation.pdf`](Documentation.pdf).

## License

Distributed under the [MIT License](LICENSE).
