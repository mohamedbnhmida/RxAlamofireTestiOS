<p align="center"><img src="docs/banner.png" alt="RxAlamofire Sample" width="100%"></p>

# RxAlamofire Sample

iOS sample app that loads a product catalogue from the [DummyJSON](https://dummyjson.com/products) API and shows it in
a collection view. It demonstrates a clean, testable networking and presentation stack, and a CI setup with Jenkins.

## Architecture

| Layer | Files |
|---|---|
| Coordinators | `AppCoordinator`, `ProductListCoordinator` handle navigation |
| View model | `ProductListViewModel` exposes `products`, `isLoading` and `error` as RxSwift relays and subjects |
| Networking | `APIRouter` (Alamofire `URLRequestConvertible`), `ApiClient`, `ProductService` behind a protocol, `NetworkLogger` |
| Views | `ProductListViewController`, `ProductCollectionViewCell` |
| Dependency injection | `DependencyInjection.swift` |

## Tech stack

Swift · UIKit · RxSwift and RxCocoa · Alamofire · CocoaPods · XCTest · Jenkins.

## Run

```sh
pod install
open RxAlamofire.xcworkspace
```

## CI

The `Jenkinsfile` checks out the code, restores `GoogleService-Info.plist` from an encoded file, builds the app with
`xcodebuild` and boots a simulator. The `Gemfile` pins fastlane for local lanes.
