## Funtomic Cross Promotion SDK for Native Android


 Want to display Funtomic cross promotion ads and wondering how? This page is for you!

First, make sure you have the most updated Funtomic Ads aar file.
Then, follow the next steps:

1. Add the next activity and receiver to your manifest.xml (inside the application section):

    ```xml
<activity android:name="com.funtomic.funtomicadssdk.InterstitialActivity" android:theme="@android:style/Theme.Translucent"></activity>
<receiver android:name="com.funtomic.funtomicadssdk.InstallReferrerReceiver" android:exported="true">
        <intent-filter>
            <action android:name="com.android.vending.INSTALL_REFERRER" />
        </intent-filter>
</receiver>
```

2. Init the AdsManager as soon as possible:

    ```java
AdsManager.init(CONTEXT);
```

3. Set a listener which will get notice when an ad is ready (and when ad started, clicked, closed, error):

    ```java
AdsManager.setOnStatusListener(new AdsManager.OnStatusListener() {
        @Override
        public void onAdReady() {}
        @Override
        public void onAdStarted() {}
        @Override
        public void onAdClicked() {}
        @Override
        public void onAdClosed() {}
        @Override
        public void onAdError(String error) {}
});
```

4. To display an ad call:

    ```java
AdsManager.openAdActivity(CONTEXT);
```
    We can display an ad only after we got onAdReady. Lets add the display call to our onAdReady function:

    ```java
        @Override
        public void onAdReady() {
                AdsManager.openAdActivity(CONTEXT);
        }
```

5. Now just request an ad and wait till our listeners will get notice:

    ```java
AdsManager.requestAd(CONTEXT, AdsManager.AD_TYPE.STATIC_INTERSTITIAL);
```

Cheers!