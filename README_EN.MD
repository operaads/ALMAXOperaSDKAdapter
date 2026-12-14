# ALMAXOperaSDKAdapter

Custom adapter for integrating Opera Ads SDK with AppLovin MAX mediation platform.

[![CocoaPods Compatible](https://img.shields.io/cocoapods/v/ALMAXOperaSDKAdapter.svg)](https://cocoapods.org/pods/ALMAXOperaSDKAdapter)
[![Platform](https://img.shields.io/cocoapods/p/ALMAXOperaSDKAdapter.svg?style=flat)](https://cocoapods.org/pods/ALMAXOperaSDKAdapter)
[![License](https://img.shields.io/cocoapods/l/ALMAXOperaSDKAdapter.svg?style=flat)](https://github.com/operaads/ALMAXOperaSDKAdapter/blob/main/LICENSE)

English | [简体中文](README.MD)

## ⚠️ Important: CocoaPods Integration Change (since 2.16.1.0)

### What happened

The official CocoaPods public repository **Trunk became permanently read-only on 2026-12-02** and no longer accepts new pods or new versions of existing pods (see the [CocoaPods announcement](https://blog.cocoapods.org/CocoaPods-Specs-Repo/)). As a result:

- **The last version of ALMAXOperaSDKAdapter on Trunk is `2.16.0.0`**, and the last version of its dependency **OpAdxSdk is `2.16.0`**. Starting from `2.16.1.0`, neither can be installed with `pod 'xxx', 'version'` anymore.
- Versions already published to Trunk are **not affected** and can still be installed as before.
- CocoaPods itself still works and `pod install` is unchanged. The AppLovin MAX mediation SDK is installed the same way as before; only the two Opera Ads pods need to switch to **git references**.

### CocoaPods users: how to use 2.16.1.0 and later

Change both `OpAdxSdk` and this adapter in your `Podfile` to a git URL + tag:

```ruby
# Before (from Trunk):
# pod 'OpAdxSdk', '2.16.0'
# pod 'ALMAXOperaSDKAdapter', '2.16.0.0'

# After (from GitHub):
pod 'OpAdxSdk', :git => 'https://github.com/operaads/iOS-sdk.git', :tag => '2.16.1'
pod 'ALMAXOperaSDKAdapter', :git => 'https://github.com/operaads/ALMAXOperaSDKAdapter.git', :tag => '2.16.1.0'
```

Then run `pod install` (or `pod update OpAdxSdk ALMAXOperaSDKAdapter` if already installed).

Notes:

- **`OpAdxSdk` must be declared explicitly as a git reference in your Podfile.** The adapter podspec depends on `OpAdxSdk 2.16.1`, which is not on Trunk; declaring only the adapter makes `pod install` fail with `None of your spec sources contain a spec satisfying the dependency: OpAdxSdk (= 2.16.1)`.
- The two tags must match: adapter `2.16.1.0` requires OpAdxSdk `2.16.1` (the first three components of the adapter version are the required OpAdxSdk version).
- Git references **do not support version ranges such as `~>`**; update both `:tag` values manually when upgrading.

### Going forward: moving to Swift Package Manager

As the CocoaPods ecosystem no longer receives updates, Opera Ads iOS SDK is gradually moving to **Swift Package Manager**. **This adapter supports SPM since `2.16.1.0`** (SPM version `2.16.100`; see the mapping in [Installation > Swift Package Manager](#swift-package-manager-recommended) below). New integrations, and projects that can migrate, are recommended to use SPM; the CocoaPods git reference approach remains maintained during the transition.


## Overview

ALMAXOperaSDKAdapter is a custom mediation adapter that enables seamless integration of Opera Advertising SDK (OpAdxSdk) with the AppLovin MAX mediation platform. This adapter bridges Opera Ads SDK callbacks to AppLovin MAX mediation callbacks, enabling ad serving through the AppLovin MAX platform.

## Supported Ad Formats

- ✅ Banner Ads (Standard, MREC, Leader)
- ✅ Interstitial Ads
- ✅ Rewarded Ads
- ✅ Native Ads

## Requirements

- iOS 13.0+
- AppLovin SDK 12.0.0+
- OpAdxSdk 2.16.1
- Xcode 16.0+

## Installation

### Swift Package Manager (Recommended)

Swift Package Manager is supported since `2.16.1.0`.

#### Version mapping

SPM only supports three-part semantic versions (`x.y.z`), while the adapter keeps its four-part version `A.B.C.D` (the first three parts are the required OpAdxSdk version, the fourth is the adapter's own revision). Following the approach of Google Mobile Ads' official adapters, the SPM version is mapped as **`A.B.(C×100+D)`**:

| Adapter version (CocoaPods tag) | SPM version (SPM tag) | Required OpAdxSdk |
|---|---|---|
| `2.16.1.0` | `2.16.100` | `2.16.1` |
| `2.16.1.1` (example) | `2.16.101` | `2.16.1` |
| `2.17.0.0` (example) | `2.17.0` | `2.17.0` |

Both tags point to the same xcframework; SPM simply ignores the four-part tags.

#### Add in Xcode

1. Select **File > Add Package Dependencies...**
2. Enter the repository URL:
   ```
   https://github.com/operaads/ALMAXOperaSDKAdapter
   ```
3. Set Dependency Rule to **Exact Version** and enter `2.16.100`
4. Add `ALMAXOperaSDKAdapter` to your app target. `OpAdxSdk` (pinned to `2.16.1`) and the AppLovin MAX SDK (`AppLovinSDK`) are pulled in automatically as dependencies — **no need to add them separately**
5. Add **`-ObjC`** to your app target's **Build Settings > Other Linker Flags** (required)

#### Add in Package.swift

```swift
dependencies: [
    .package(url: "https://github.com/operaads/ALMAXOperaSDKAdapter", exact: "2.16.100")
],
targets: [
    .target(
        name: "YourApp",
        dependencies: [
            .product(name: "ALMAXOperaSDKAdapter", package: "ALMAXOperaSDKAdapter")
        ]
    )
]
```

#### Notes

- **`-ObjC` is required**: the adapter is a static library loaded by AppLovin MAX by class name at runtime and is never referenced directly in code. Without `-ObjC` the linker strips the adapter classes, AppLovin MAX cannot find the Opera adapter at runtime, and ads will not fill.
- **AppLovin MAX SDK version range**: SPM pulls `AppLovinSDK` from [AppLovin-MAX-Swift-Package](https://github.com/AppLovin/AppLovin-MAX-Swift-Package) within `12.0.0 ..< 14.0.0`. If your project already adds the AppLovin MAX SDK via SPM, its version must fall within this range.
- **Do not mix CocoaPods and SPM**: each SDK (OpAdxSdk, the AppLovin MAX SDK, this adapter) must be integrated in only one way, otherwise you will get duplicate symbols.
- **Migrating from CocoaPods**: remove `OpAdxSdk` and `ALMAXOperaSDKAdapter` from your `Podfile` (and the AppLovin MAX SDK too if you move it to SPM), run `pod install`, then add the SPM dependency as above. `-ObjC` may previously have come from the CocoaPods xcconfig, so add it to your app target manually after migrating.

### CocoaPods

Add the following to your `Podfile`:

```ruby
# AppLovin SDK
pod 'AppLovinSDK'

# Opera Ads SDK
pod 'OpAdxSdk', :git => 'https://github.com/operaads/iOS-sdk.git', :tag => '2.16.1'

# Opera Ads AppLovin MAX Adapter
pod 'ALMAXOperaSDKAdapter', :git => 'https://github.com/operaads/ALMAXOperaSDKAdapter.git', :tag => '2.16.1.0'
```

Then run:

```bash
pod install
```

#### Installation Failure: CDN HTTP/2 Error

If `pod install` fails with the following error:

```
[!] CDN: trunk URL couldn't be downloaded: https://cdn.cocoapods.org/Specs/.../xxx.podspec.json
Response: Error in the HTTP2 framing layer
```

This is an HTTP/2 transport-layer issue with the CocoaPods CDN, not a problem with the Podspec itself (fetching the same URL directly via `curl` usually returns 200). Retry with HTTP/2 disabled:

```bash
COCOAPODS_DISABLE_HTTP2=1 pod install
```

## Quick Start

### 1. Initialize AppLovin SDK

```objective-c
#import <AppLovinSDK/AppLovinSDK.h>

// Initialize in AppDelegate
- (BOOL)application:(UIApplication *)application
    didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {

    // Get AppLovin SDK instance
    ALSdk *sdk = [ALSdk sharedWithKey:@"your_applovin_sdk_key"];

    // Initialize SDK
    [sdk initializeSdkWithCompletionHandler:^(ALSdkConfiguration *configuration) {
        NSLog(@"AppLovin SDK initialized");
    }];

    return YES;
}
```

### 2. Configure Custom Ad Network

When configuring ad units in AppLovin MAX dashboard:

1. Select "Manage" -> "Networks"
2. Configure iOS Adapter Class Name
3. Enter OpAdxAppLovinAdapter

**iOS Adapter Class Name**:
`OpAdxAppLovinAdapter`

4. Return and select "Ad Units"
5. Create a new ad unit or select an existing one
6. Custom Networks -> Click the Custom Network configured above
7. Configure App ID/Placement ID/Custom Parameters and other settings
8. Save

**App ID**: Your Opera App ID
your_opera_app_id
Example: pub134xxxxxxxxxxx/ep13xxxxxxxxxxxx/app14xxxxxxxxxxxx

**Placement ID**: Your Opera Placement ID
your_opera_placement_id
Example: s1xxxxxxxxxxxxx

**Custom Parameters** - JSON format:
```json
{"bundleId": "your_bundle_id"}
```
Example: {"bundleId": "xxxxxxxxxx"} 
The digital ID of the app in the Apple Store

### 3. Load and Show Ads

Use AppLovin MAX standard APIs to load and show ads:

#### Banner Ads

```objective-c
#import <AppLovinSDK/AppLovinSDK.h>

@interface BannerViewController () <MAAdViewAdDelegate>
@property (nonatomic, strong) MAAdView *adView;
@end

@implementation BannerViewController

- (void)loadBanner {
    self.adView = [[MAAdView alloc] initWithAdUnitIdentifier:@"your_ad_unit_id"];
    self.adView.delegate = self;

    // Set banner size
    self.adView.frame = CGRectMake(0, 0,
                                   UIScreen.mainScreen.bounds.size.width,
                                   50);

    // Load ad
    [self.adView loadAd];

    // Add to view
    [self.view addSubview:self.adView];
}

#pragma mark - MAAdViewAdDelegate

- (void)didLoadAd:(MAAd *)ad {
    NSLog(@"Banner loaded successfully");
}

- (void)didFailToLoadAdForAdUnitIdentifier:(NSString *)adUnitIdentifier
                                 withError:(MAError *)error {
    NSLog(@"Banner failed to load: %@", error.message);
}

- (void)didDisplayAd:(MAAd *)ad {
    NSLog(@"Banner displayed");
}

- (void)didClickAd:(MAAd *)ad {
    NSLog(@"Banner clicked");
}

- (void)didExpandAd:(MAAd *)ad {
    NSLog(@"Banner expanded");
}

- (void)didCollapseAd:(MAAd *)ad {
    NSLog(@"Banner collapsed");
}

@end
```

#### Interstitial Ads

```objective-c
#import <AppLovinSDK/AppLovinSDK.h>

@interface InterstitialViewController () <MAAdDelegate>
@property (nonatomic, strong) MAInterstitialAd *interstitialAd;
@end

@implementation InterstitialViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    self.interstitialAd = [[MAInterstitialAd alloc]
                           initWithAdUnitIdentifier:@"your_ad_unit_id"];
    self.interstitialAd.delegate = self;
}

- (void)loadInterstitial {
    [self.interstitialAd loadAd];
}

- (void)showInterstitial {
    if ([self.interstitialAd isReady]) {
        [self.interstitialAd showAd];
    }
}

#pragma mark - MAAdDelegate

- (void)didLoadAd:(MAAd *)ad {
    NSLog(@"Interstitial loaded successfully");
}

- (void)didFailToLoadAdForAdUnitIdentifier:(NSString *)adUnitIdentifier
                                 withError:(MAError *)error {
    NSLog(@"Interstitial failed to load: %@", error.message);
}

- (void)didDisplayAd:(MAAd *)ad {
    NSLog(@"Interstitial displayed");
}

- (void)didClickAd:(MAAd *)ad {
    NSLog(@"Interstitial clicked");
}

- (void)didHideAd:(MAAd *)ad {
    NSLog(@"Interstitial dismissed");
    // Load next ad
    [self.interstitialAd loadAd];
}

- (void)didFailToDisplayAd:(MAAd *)ad withError:(MAError *)error {
    NSLog(@"Interstitial failed to display: %@", error.message);
    // Load next ad
    [self.interstitialAd loadAd];
}

@end
```

#### Rewarded Ads

```objective-c
#import <AppLovinSDK/AppLovinSDK.h>

@interface RewardedViewController () <MARewardedAdDelegate>
@property (nonatomic, strong) MARewardedAd *rewardedAd;
@end

@implementation RewardedViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    self.rewardedAd = [MARewardedAd sharedWithAdUnitIdentifier:@"your_ad_unit_id"];
    self.rewardedAd.delegate = self;
}

- (void)loadRewardedAd {
    [self.rewardedAd loadAd];
}

- (void)showRewardedAd {
    if ([self.rewardedAd isReady]) {
        [self.rewardedAd showAd];
    }
}

#pragma mark - MARewardedAdDelegate

- (void)didLoadAd:(MAAd *)ad {
    NSLog(@"Rewarded ad loaded successfully");
}

- (void)didFailToLoadAdForAdUnitIdentifier:(NSString *)adUnitIdentifier
                                 withError:(MAError *)error {
    NSLog(@"Rewarded ad failed to load: %@", error.message);
}

- (void)didDisplayAd:(MAAd *)ad {
    NSLog(@"Rewarded ad displayed");
}

- (void)didClickAd:(MAAd *)ad {
    NSLog(@"Rewarded ad clicked");
}

- (void)didHideAd:(MAAd *)ad {
    NSLog(@"Rewarded ad dismissed");
    // Load next ad
    [self.rewardedAd loadAd];
}

- (void)didFailToDisplayAd:(MAAd *)ad withError:(MAError *)error {
    NSLog(@"Rewarded ad failed to display: %@", error.message);
    // Load next ad
    [self.rewardedAd loadAd];
}

- (void)didRewardUserForAd:(MAAd *)ad withReward:(MAReward *)reward {
    NSLog(@"User earned reward: %ld %@", (long)reward.amount, reward.label);
}

@end
```

#### Native Ads

```objective-c
#import <AppLovinSDK/AppLovinSDK.h>

@interface NativeViewController () <MANativeAdDelegate>
@property (nonatomic, strong) MANativeAdLoader *nativeAdLoader;
@property (nonatomic, strong) MAAd *nativeAd;
@end

@implementation NativeViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    self.nativeAdLoader = [[MANativeAdLoader alloc]
                          initWithAdUnitIdentifier:@"your_ad_unit_id"];
    self.nativeAdLoader.nativeAdDelegate = self;
}

- (void)loadNativeAd {
    [self.nativeAdLoader loadAd];
}

#pragma mark - MANativeAdDelegate

- (void)didLoadNativeAd:(MANativeAdView *)nativeAdView forAd:(MAAd *)ad {
    NSLog(@"Native ad loaded successfully");

    // Clean up previous ad if needed
    if (self.nativeAd) {
        [self.nativeAdLoader destroyAd:self.nativeAd];
    }

    self.nativeAd = ad;

    // Add to view
    [self.view addSubview:nativeAdView];

    // Set constraints or frame
    nativeAdView.frame = CGRectMake(0, 100,
                                    UIScreen.mainScreen.bounds.size.width,
                                    300);
}

- (void)didFailToLoadNativeAdForAdUnitIdentifier:(NSString *)adUnitIdentifier
                                       withError:(MAError *)error {
    NSLog(@"Native ad failed to load: %@", error.message);
}

- (void)didClickNativeAd:(MAAd *)ad {
    NSLog(@"Native ad clicked");
}

@end
```

### Native Ad Features

The adapter uses `OpAdxNativeAdView` to render native ads, including the following components:
- Title
- Body
- Icon
- Media View
- Call to Action
- Ad Choices

## Version History

### 2.16.1.0 (2026-12-14)
- Upgraded OpAdxSdk dependency to 2.16.1
- CocoaPods Trunk is read-only; CocoaPods integration now uses git references (see "Important" at the top)
- Added Swift Package Manager support; SPM version is `2.16.100`

### 2.16.0.0 (2026-11-26)
- Upgraded OpAdxSdk dependency to 2.16.0

### 2.15.0.0 (2026-10-10)
- Upgraded OpAdxSdk dependency to 2.15.0

### 2.14.0.0 (2026-09-01)
- Upgraded OpAdxSdk dependency to 2.14.0

### 2.12.1.0 (2026-08-13)
- Upgraded OpAdxSdk dependency to 2.12.1

### 2.12.0.0 (2026-07-31)
- Upgraded OpAdxSdk dependency to 2.12.0

### 2.11.2.0 (2026-06-30)
- Upgraded OpAdxSdk dependency to 2.11.2

### 2.11.1.0 (2026-05-22)
- Upgraded OpAdxSdk dependency to 2.11.1

### 2.9.1.0 (2026-04-08)
- Upgraded OpAdxSdk dependency to 2.9.1

### 2.8.3.0 (2026-03-11)
- Compiled using Xcode (16.2) to enhance compatibility

### 2.8.2.0 (2026-03-10)
- ✅ Support for AppLovin SDK 12.0+
- ✅ Fixed native ad MediaView type preservation issue
- ✅ Fixed rewarded ad reward callback to use actual reward data
- ✅ Added Banner ad lifecycle callbacks
- ✅ Optimized error handling and logging
- ✅ Support for all major ad formats

### 2.8.0.0
- Initial release
- Support for Banner, Interstitial, Rewarded, and Native ad formats

## Important Notes

### 1. Initialization Order
AppLovin SDK must be initialized before loading ads.

### 2. Callback Order
The adapter strictly follows AppLovin MAX recommended callback order:

**Interstitial and Rewarded Ad Display**:
1. `didDisplayAd:` - Ad displayed
2. `didClickAd:` - Ad clicked (if occurs)
3. For rewarded ads: `didRewardUserForAd:withReward:` - User earned reward

**Interstitial and Rewarded Ad Dismissal**:
1. `didHideAd:` - Ad dismissed

### 3. Native Ad Rendering
Native ads use AppLovin's `MANativeAdView` for rendering. The adapter automatically handles conversion from Opera Ads native ad components to AppLovin format.

### 4. Error Handling
All errors are returned through AppLovin MAX's standard error callbacks with detailed error information.


### Common Issues

**Q: Ads not loading?**
A: Check the following:
1. Verify custom network configuration in AppLovin MAX dashboard, especially bundleId
2. Ensure adapter class name is correctly set
3. Ensure Opera Ads SDK is successfully initialized
4. Check console logs for detailed error messages

**Q: Adapter class not found?**
A: Make sure:
1. `ALMAXOperaSDKAdapter` Pod is correctly installed
2. Class name is configured on the website
3. Use the full class name, e.g., `OpAdxAppLovinAdViewAdapter`
4. Clean and rebuild your project

**Q: Native ad not displaying correctly?**
A: Ensure all view elements of `MANativeAdView` are properly configured.

**Q: No App Open ads?**
A: AppLovin currently does not support App Open ads in waterfall mediation.

## Sample Project

For a complete sample project, see:
- [OpAdxSDK Demo - AppLovin Adapter](https://github.com/operaads/iOS-sdk/tree/main/Demo/ApplovinAdapter)

## Technical Support

- 📧 Email: chenl@opera.com
- 📖 Documentation: [Opera Ads iOS SDK Documentation](https://doc.oa.opera.com/publisher/app/sdk/ios/)
- 🐛 Issue Tracker: [GitHub Issues](https://github.com/operaads/ALMAXOperaSDKAdapter/issues)

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) file for details.

## Related Links

- [Opera Ads SDK](https://github.com/operaads/iOS-sdk)
- [AppLovin MAX Documentation](https://dash.applovin.com/documentation/mediation/ios/getting-started/integration)
- [CocoaPods](https://cocoapods.org/pods/ALMAXOperaSDKAdapter)
