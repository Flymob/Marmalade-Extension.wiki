Getting started
====

Marmalade extension for FlyMob SDK.  
Supports Android and iOS platforms.

Requirements and Dependencies
-----------------------
* iOS 8+
* Android
* Marmalade

Integration
-----------------------
FlyMob SDK distributed as source code of cross platform marmalade extension. Download the latest FlyMob SDK extension. Add the following to the MKB file for your project:

```
options 
{
    #Adjust path as necessary:
    module_path="../FlyMob" 
}
```
```
subprojects
{
    FlyMob
}
```

Interstitial
-----------------------

First of all you should initialize FlyMob SDK with following method:
```c++
void s3eFlyMobInterstitialInitialize(const int zoneID)
``` 

Use `void s3eFlyMobInterstitialLoad()` method to load interstitial ad and `void s3eFlyMobInterstitialShow` to show it. You could check if your ad was successfully loaded with following method `bool s3eFlyMobInterstitialIsReady()`.

Also extension provides several ad lifecycle callbacks: 

```c++
enum FlyMobInterstitialCallback
{
	S3E_FLYMOB_INTERSTITIAL_DID_LOAD,
	S3E_FLYMOB_INTERSTITIAL_DID_FAIL,
	S3E_FLYMOB_INTERSTITIAL_DID_SHOW,
	S3E_FLYMOB_INTERSTITIAL_DID_CLICK,
	S3E_FLYMOB_INTERSTITIAL_DID_CLOSE,
	S3E_FLYMOB_INTERSTITIAL_DID_EXPIRE
};
```

Note that interstitial ad should be fully loaded before showing. 