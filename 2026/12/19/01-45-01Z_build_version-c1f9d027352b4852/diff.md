[![Moraine Roblox Datamining](https://github.com/MoraineArchive/Moraine-asset/blob/main/roblox/banner_roblox.png?raw=true)](https://github.com/MoraineArchive/Moraine-asset/blob/main/roblox/banner_roblox.png)

# Roblox Player Datamining Diff

**Observed:** 19/12/2026, 02:45:01 CET (01:45:01 UTC)

## Build

**File changes:** +0 ~3 -0

- **Changed:** [`FileManifest.json`](../../../../current/Build/FileManifest.json)
- **Changed:** [`Packages.json`](../../../../current/Build/Packages.json)
- **Changed:** [`version.json`](../../../../current/Build/version.json)

### packages

- **Changed:** `RobloxApp.zip`
  - Before: `{  "checksum": "844a61f9074fb66297bb51c3f9a4f457",  "compressedSize": 144393692,  "name": "RobloxApp.zip",  "uncompressedSize": 182209067}`
  - After: `{  "checksum": "473a202ba47342b333c43716382ad3d1",  "compressedSize": 144372333,  "name": "RobloxApp.zip",  "uncompressedSize": 182187563}`
- **Changed:** `RobloxPlayerInstaller.exe`
  - Before: `{  "checksum": "4a39ca77763aebfa54caf424c6ecf1d8",  "compressedSize": 13890000,  "name": "RobloxPlayerInstaller.exe",  "uncompressedSize": 13890000}`
  - After: `{  "checksum": "6e12cc4534d81ae0e7cf443ba6ac7724",  "compressedSize": 13890000,  "name": "RobloxPlayerInstaller.exe",  "uncompressedSize": 13890000}`
- **Changed:** `WebView2.zip`
  - Before: `{  "checksum": "adc78bf5e613ab966a26bc21e58b2175",  "compressedSize": 83405,  "name": "WebView2.zip",  "uncompressedSize": 166000}`
  - After: `{  "checksum": "4e6ca737ba9791b5567b3a68c440511c",  "compressedSize": 83405,  "name": "WebView2.zip",  "uncompressedSize": 166000}`
- **Changed:** `extracontent-models.zip`
  - Before: `{  "checksum": "451ef16fd674a3419e43eca0ccc6eda5",  "compressedSize": 31634452,  "name": "extracontent-models.zip",  "uncompressedSize": 31712513}`
  - After: `{  "checksum": "8f6c80d1adf242f24f015044fa907456",  "compressedSize": 31634493,  "name": "extracontent-models.zip",  "uncompressedSize": 31712495}`
- **Changed:** `ssl.zip`
  - Before: `{  "checksum": "893b7958397d053846cfc8b047e171a6",  "compressedSize": 142498,  "name": "ssl.zip",  "uncompressedSize": 248842}`
  - After: `{  "checksum": "64b3139d728cb4101f4a0b4b796f8ee4",  "compressedSize": 142498,  "name": "ssl.zip",  "uncompressedSize": 248842}`

### files

- **Changed:** `ExtraContent/models/CrossExpVoiceDataModelPatch/CrossExpVoiceDataModelPatch.rbxm`
- **Changed:** `ExtraContent/models/InExperience/InExperience.rbxm`
- **Changed:** `ExtraContent/models/InExperience/InExperience_checksum`
- **Changed:** `ExtraContent/models/UniversalApp/UniversalApp.rbxm`
- **Changed:** `ExtraContent/models/UniversalApp/UniversalApp_checksum`
- **Changed:** `RobloxCrashHandler.exe`
- **Changed:** `RobloxPlayerBeta.dll`
- **Changed:** `RobloxPlayerBeta.exe`

## LuaPackages

**File changes:** +0 ~4 -0

- **Changed:** [`extracontent-models/CrossExpVoiceDataModelPatch/CrossExpVoiceDataModelPatch/instances.json`](../../../../current/LuaPackages/extracontent-models/CrossExpVoiceDataModelPatch/CrossExpVoiceDataModelPatch/instances.json)
- **Changed:** [`extracontent-models/InExperience/InExperience/instances.json`](../../../../current/LuaPackages/extracontent-models/InExperience/InExperience/instances.json)
- **Changed:** [`extracontent-models/UniversalApp/UniversalApp/instances.json`](../../../../current/LuaPackages/extracontent-models/UniversalApp/UniversalApp/instances.json)
- **Changed:** [`index.json`](../../../../current/LuaPackages/index.json)

### sources


## Native

**File changes:** +0 ~5 -0

Extended native string sets are available in [`changes.json`](changes.json) and the Git diff.

## FastVariables

**File changes:** +0 ~1 -0

- **Changed:** [`combined.json`](../../../../current/FastVariables/combined.json)

### variables

- **Changed:** `C++:DFFlagSoundServiceMockOutputDevices`
- **Changed:** `C++:DFIntGameNetLocalSpaceMaxSendIndex`
- **Changed:** `C++:DFIntIpv6ConnectAttemptCount`
- **Changed:** `C++:DFIntIpv6ConnectTimeoutMs`
- **Changed:** `C++:DFStringVideoUsageLabelAllowlistCsv`
- **Changed:** `C++:FFlagAvatarCreationServiceMockSelfieInput`
- **Changed:** `C++:FFlagCollectionServiceTagAddedRemovedOnInstanceSignals`
- **Changed:** `C++:FFlagDebugEnableLocalAppUpdateChecks`
- **Changed:** `C++:FFlagDebugEnableTestCoordinatorService`
- **Changed:** `C++:FFlagDebugEnableTestServiceDeterministicCapture`
- **Changed:** `C++:FFlagDebugEnableTestServiceVideoCapture`
- **Changed:** `C++:FFlagDebugUTPController`
- **Changed:** `C++:FFlagFeatureMatchingEnabled`
- **Changed:** `C++:FFlagFeatureMatchingSearchEnabled`
- **Changed:** `C++:FFlagLCQualityValidation`
- **Changed:** `C++:FFlagLDP1124PluginIdentityHandle`
- **Changed:** `C++:FFlagLuauExpressionReferencesMethod`
- **Changed:** `C++:FFlagPerformanceControlHarmonyMemoryPressureCallbackEnabled`
- **Changed:** `C++:FFlagUGCValidateCurveAnimationRenderedFrames`
- **Changed:** `C++:FFlagUGCValidateInstanceTreesEquivalent`
- **Changed:** `C++:FFlagUGCValidatePropertiesSensible`
- **Changed:** `C++:FFlagUGCValidateSerializeExcludeCollisionPhysics`
- **Changed:** `C++:FFlagVideoCaptureServiceMockInput`
- **Changed:** `C++:FFlagVoiceUseWebRTCSession`
- **Changed:** `C++:FStringDebugRenderingTestVideoCapturePath`
- **Changed:** `C++:FStringDebugUTPLauncherWebSocketUri`
- **Changed:** `C++:FStringLogReporterSentryDsn`
- **Changed:** `C++:FStringPerformanceControlIncludedTunables`
- **Changed:** `C++:FStringSlimTranscoderResourcePath`
- **Changed:** `C++:FStringTextureTranscodeRollout`

## LiveSettings

**File changes:** +0 ~1 -0

- **Changed:** [`current.json`](../../../../current/LiveSettings/current.json)

### Values

- **Added:** `FFlagEnableConnectivityV2ForAndroid_Staged`
- **Added:** `FFlagVideoCaptureWindowsAvoidMJPEG_Staged`
- **Changed:** `DFStringFlagRepoGitHashDynamicString`
  - Before: `38965c6f19514eda8e31b93cb287588daa0d0317`
  - After: `1bd50af8908803200b298edb1cdd7ae4ac9528a1`
- **Changed:** `DFStringFlipTimeStampDynamicString`
  - Before: `2026-12-18T23:09:53.411Z`
  - After: `2026-12-19T01:24:03.692Z`
- **Changed:** `FStringFlagRepoGitHashFastString`
  - Before: `38965c6f19514eda8e31b93cb287588daa0d0317`
  - After: `1bd50af8908803200b298edb1cdd7ae4ac9528a1`
- **Changed:** `FStringFlipTimeStampFastString`
  - Before: `2026-12-18T23:09:53.411Z`
  - After: `2026-12-19T01:24:03.692Z`

