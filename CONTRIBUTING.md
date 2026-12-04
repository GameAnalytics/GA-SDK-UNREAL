# Contributing

This repository is the GameAnalytics SDK for Unreal Engine. It holds one plugin, `GameAnalytics/`, made of a runtime module (`GameAnalytics`) and an editor settings module (`GameAnalyticsEditor`). The plugin is what ships: it is copied into a game's `Plugins/` folder. It wraps the C++ SDK on desktop, the Android SDK and the iOS SDK.

## Where development happens

The SDK is developed in a private repository. Every release is published into this repository by a script, which replaces the `GameAnalytics/` plugin folder and adds the `CHANGELOG.md` entry, so a code change merged here directly is overwritten at the next release. Only the root `README.md` and `.github/` are maintained in this repository itself.

A pull request here is still the way to propose a change. The SDK team reviews it, carries an accepted change into the development repository, and it ships in the next release. A rejected pull request gets the reason.

## Reporting a bug

Open an issue with the bug report form. It asks for:

- the SDK version
- the platforms and OS versions
- the Unreal Engine version
- what happened, the steps to reproduce it, and what you expected instead
- the log with info logging turned on and the game keys removed

## Proposing a change

### The files

| What | Where |
| --- | --- |
| Engine-facing API | `GameAnalytics/Source/GameAnalytics/Public/GameAnalytics.h`, class `UGameAnalytics`, implemented in `Private/GameAnalytics.cpp`. Every function is a Blueprint node |
| Analytics provider | `Private/GameAnalyticsProvider.cpp` |
| Wrapper interface | `Public/GAWrapper.h`, one pure virtual per function |
| Platform backends | `Private/Desktop/GAWrapperCpp.cpp`, `Private/Android/GAWrapperAndroid.cpp` (JNI), `Private/IOS/GAWrapperIOS.mm` |
| Desktop HTTP client | `Private/Desktop/GAHttpClientUnreal.h` and `.cpp`, on `FHttpModule` |
| Enums | `Public/GAEnums.h` |
| Editor settings | `GameAnalytics/Source/GameAnalyticsEditor/`, with `Public/GameAnalyticsProjectSettings.h` and `Public/GameAnalyticsModule.h` |
| Version | `GameAnalytics/GameAnalytics.uplugin` (`VersionName`) and `Private/GameAnalytics.cpp` (`GA_VERSION`), plus the top entry of `CHANGELOG.md` |
| Core SDK pins | Desktop: prebuilt C++ SDK libraries in `GameAnalytics/Source/ThirdParty/GA-SDK-CPP/lib/` (Git LFS) and headers in `Source/GameAnalytics/GA-SDK-CPP/`. Android: `Source/GameAnalytics/GameAnalytics_APL.xml`. iOS: `Source/ThirdParty/lib/ios/GameAnalytics.xcframework` and headers in `Source/GameAnalytics/GA-SDK-IOS/` |
| Docs | `README.md`, `CHANGELOG.md`, and the [Unreal SDK page](https://docs.gameanalytics.com/event-tracking-and-integrations/sdks-and-collection-api/game-engine-sdks/unreal) |

Paths under `Source/` are relative to `GameAnalytics/Source/GameAnalytics/`.

A new function is a `UFUNCTION` in `GameAnalytics.h`, a pure virtual in `GAWrapper.h`, and an implementation in all three backends, or the other platforms stop compiling. Ad events and `AddBusinessEventWithValidation` are no-ops on desktop, and `SetWritablePath` is a no-op on Android and iOS.

### Checking a change

There are no unit tests, no static checks and no CI build in this repository. Run `git lfs pull` first, then build the plugin inside a game project with Unreal Build Tool for every platform your change touches. `python3 -m json.tool GameAnalytics/GameAnalytics.uplugin` checks the plugin descriptor without an engine. Do not bump the version or edit `CHANGELOG.md` in a pull request here: both are written when the release is published.

### Rules

A pull request that breaks one of these is sent back, whatever else it does well.

- A public function exists in every layer, on every platform. Where a platform can never support it, it is a documented no-op, never missing.
- Add only functions and options that exist in the [GameAnalytics API](https://docs.gameanalytics.com/event-tracking-and-integrations/sdks-and-collection-api/open-source-sdks/cpp) and in the core SDK of every platform you wire them to. Keep the arguments' meaning and order.
- Enums match the core SDKs member for member, with the same values, in every layer.
- When you move one platform to a newer core SDK, check the other platforms for a newer release too. Look releases up, never work from memory.
- The version is one string in every location listed above. It is bumped at publish, never in a pull request here.
- Configuration functions take effect when called before initialize.
- Callbacks complete exactly once. Bad input never crashes the game: missing or wrong-typed arguments fall back to the same defaults on every platform.
- Tests come from the GameAnalytics API, not from the implementation. Never weaken or skip a test to get a green run.
- Nothing extra ships: no tests, fixtures or sample in the plugin, and no new runtime dependency.
- No secrets. Never commit game keys, secret keys or signing material.
- Docs, sample and tests change in the same pull request as the API.
- Write code, comments and pull request text with no internal names, internal links, people's details or credentials.
- The core SDKs are off limits, see below.

Rules specific to this repository:

- The desktop backend casts the enums in `GAEnums.h` to the C++ SDK enums by value. Never change their order.
- `GameAnalytics_APL.xml` is the only place the Android SDK release is chosen. The `.aar` and `.jar` in `GA-SDK-ANDROID/lib/` are not used by the build.
- The libraries in `ThirdParty/GA-SDK-CPP/lib/` are Git LFS files. Never commit them as plain files, and keep `.gitattributes` as it is.
- `GameAnalytics.Build.cs` has one branch per platform and throws for unknown ones. The HTML5 branch is switched off: do not enable web without agreeing it first.
- The desktop HTTP client is built on `FHttpModule`. Keep it free of the C++ SDK's internal headers.
- When no backend exists, as in the editor, functions only log a warning. Keep that behaviour for new functions.
- A new project setting needs a matching field in `GameAnalyticsProjectSettings.h` and in `GameAnalyticsModule.h`.
- `EngineVersion` in the `.uplugin` and the README's minimum engine version are separate. Change both when the minimum moves.

### The pull request

One change per pull request, with the code and docs on the same branch. The template asks for:

- what changed and why
- a checklist of what you verified
- the builds you made and the commands you ran, with their results
- anything you could not verify, and why

## The core SDKs are off limits

This SDK is built on three core SDKs: the [C++ SDK](https://github.com/GameAnalytics/gameanalytics-sdk-cpp) on desktop, the [Android SDK](https://github.com/GameAnalytics/GA-SDK-ANDROID) and the [iOS SDK](https://github.com/GameAnalytics/GA-SDK-IOS). Their binaries and header copies in this repository are never edited, and nothing here uses a private API of theirs.

If a change needs something a core SDK does not expose, such as a function, an enum value or a bug fix, open an issue in that core SDK's repository saying what you need, which platforms need it and why the public interface cannot do it today. Do not work around it here.
