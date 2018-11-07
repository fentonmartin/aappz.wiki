You can directly use GoogleAdsZ functions with:
```
MainActivity extends AappZ {...}
```
Don't forget permissions on AndroidManifest.xml
```
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WAKE_LOCK" />
```

***

### adsGoogleBanner(String unitId, int id)
```
public void adsGoogleBanner(String unitId, int id) {
        MobileAds.initialize(this, unitId);

        AdView mAdView = findViewById(id);
        if (mAdView != null) {
            mAdView.loadAd(new AdRequest.Builder().build());
            mAdView.setAdListener(new AdListener() {
                @Override
                public void onAdLoaded() {
                }

                @Override
                public void onAdFailedToLoad(int errorCode) {
                }

                @Override
                public void onAdOpened() {
                }

                @Override
                public void onAdLeftApplication() {
                }

                @Override
                public void onAdClosed() {
                }
            });
        }
    }
```
### adsGoogleBanner(String unitId, int id, AdListener listener)
```
public void adsGoogleBanner(String unitId, int id) {
        MobileAds.initialize(this, unitId);

        AdView mAdView = findViewById(id);
        if (mAdView != null) {
            mAdView.loadAd(new AdRequest.Builder().build());
            mAdView.setAdListener(listener);
        }
    }
```
### adsGoogleInterstitial(final String unitId)
```
public void adsGoogleInterstitial(final String unitId) {
        mInterstitialAd = new InterstitialAd(getApplicationContext());
        mInterstitialAd.setAdUnitId(unitId);
        if (mInterstitialAd != null) {
            mInterstitialAd.loadAd(new AdRequest.Builder().build());
            mInterstitialAd.setAdListener(new AdListener() {
                @Override
                public void onAdLoaded() {
                }

                @Override
                public void onAdFailedToLoad(int errorCode) {
                    adsGoogleInterstitial(unitId);
                }

                @Override
                public void onAdOpened() {
                	adsGoogleInterstitial(unitId);
                }

                @Override
                public void onAdLeftApplication() {
                    adsGoogleInterstitial(unitId);
                }

                @Override
                public void onAdClosed() {
                	adsGoogleInterstitial(unitId);
                }
            });
        }
    }
```
### adsGoogleInterstitial(String unitId, AdListener listener)
```
public void adsGoogleInterstitial(final String unitId) {
        mInterstitialAd = new InterstitialAd(getApplicationContext());
        mInterstitialAd.setAdUnitId(unitId);
        if (mInterstitialAd != null) {
            mInterstitialAd.loadAd(new AdRequest.Builder().build());
            mInterstitialAd.setAdListener(listener);
        }
    }
```
### adsGoogleInterstitialShow()
```
public void adsGoogleInterstitialShow() {
        if (mInterstitialAd != null && mInterstitialAd.isLoaded()) {
            mInterstitialAd.show();
        }
    }
```
### adsGoogleVideo(final String unitId)
```
public void adsGoogleVideo(final String unitId) {
        mRewardedVideoAd = MobileAds.getRewardedVideoAdInstance(getApplicationContext());
        mRewardedVideoAd.setRewardedVideoAdListener(new RewardedVideoAdListener() {
            @Override
            public void onRewardedVideoAdLoaded() {
            }

            @Override
            public void onRewardedVideoAdOpened() {
            }

            @Override
            public void onRewardedVideoStarted() {
            }

            @Override
            public void onRewardedVideoAdClosed() {
                adsGoogleVideoLoad(unitId);
            }

            @Override
            public void onRewarded(RewardItem rewardItem) {
                adsGoogleVideoLoad(unitId);
            }

            @Override
            public void onRewardedVideoAdLeftApplication() {
                adsGoogleVideoLoad(unitId);
            }

            @Override
            public void onRewardedVideoAdFailedToLoad(int i) 
                adsGoogleVideoLoad(unitId);
            }

            @Override
            public void onRewardedVideoCompleted() {onRewardedVideoCompleted");
                adsGoogleVideoLoad(unitId);
            }
        });
        adsGoogleVideoLoad(unitId);
    }
```
### adsGoogleVideo(String unitId, RewardedVideoAdListener listener)
```
public void adsGoogleVideo(String unitId, RewardedVideoAdListener listener) {
        mRewardedVideoAd = MobileAds.getRewardedVideoAdInstance(getApplicationContext());
        mRewardedVideoAd.setRewardedVideoAdListener(listener;
        adsGoogleVideoLoad(unitId);
    }
```
### adsGoogleVideoLoad(String unitId)
```
public void adsGoogleVideoLoad(String unitId) {
        mRewardedVideoAd.loadAd(unitId, new PublisherAdRequest.Builder().build());
    }
```
### adsGoogleVideoShow()
```
public void adsGoogleVideoShow() {
        if (mRewardedVideoAd.isLoaded()) {
            mRewardedVideoAd.show();
        }
    }
```