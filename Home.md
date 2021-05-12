# BidmadSDK

*SDK 사용을 위한 기본 요건
- Gradle Plugin 3.5.4 이상
- minSdkVersion 19 이상

- [최신 샘플 프로젝트 다운로드](https://github.com/bidmad/Bidmad-Android/archive/master.zip)

1. [SDK 세팅](#2.-SDK-사용하기)

## 시작하기
### 1. SDK 세팅

#### 1.1 Gradle
1. 프로젝트 Top-Level에 위치한 budil.gradle 파일 내에 저장소 선언합니다.

```java
allprojects {
   repositories {
       ...
       google()
       jcenter()
       maven { url 'http://devrepo.kakao.com:8088/nexus/content/groups/public/' } //Adift
       maven {
          url "s3://repo.cauly.net/releases"
          credentials(AwsCredentials) {
              accessKey "AKIAWRZUK5MFKYVSUOLB"
              secretKey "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"
          }
       } //Cauly
       maven { url "https://bidmad-sdk.s3.amazonaws.com/" } //bidmad
       maven { url "https://sdk.tapjoy.com/" } //Tapjoy

}
```
3. 프로젝트 App-Level에 위치한 budil.gradle 파일의 dependencies에 SDK 선언합니다.

```java
dependencies {
    ...
    implementation 'com.adop.sdk:bidmad-androidx:1.13.1'
}
```
4. 프로젝트 App-Level에 위치한 budil.gradle 파일의 android 태그에 아래 옵션을 선언합니다.

```java
android {
    ...
    defaultConfig {
        ...
        multiDexEnabled true
    }
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
}
```

*Bidmad는 AndroidX 라이브러리를 사용합니다. AndroidX 프로젝트가 아니라면 AndroidX로 마이그레이션 바랍니다.

#### 1.2 AndroidManifest.xml

1. 프로젝트 내 AndroidManifest.xml의 application 태그 내 옵션 선언

```xml
<application
   android:usesCleartextTraffic="true"
   ...
>
   ...
   <uses-library android:name="org.apache.http.legacy" android:required="false" />
   <activity android:name="com.google.android.gms.ads.AdActivity" android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"/>
   <meta-data android:name="android.webkit.WebView.EnableSafeBrowsing" android:value="false" />
   ...
</application>
```
2. 프로젝트 내 AndroidManifest.xml에 permission 선언

```xml
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.WAKE_LOCK" />
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
```

### 2. SDK 사용하기

#### 2.1 배너

1. 배너를 노출시킬 Layout을 추가합니다.
```java
...
    <androidx.constraintlayout.widget.ConstraintLayout
        android:id="@+id/bannerLayout"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"/>
...
```

2. 배너 광고를 요청하기 위해 BaseAdView를 생성하여 load 함수를 호출합니다.
3. 배너 광고를 노출하기 위해 BaseAdView를 위에서 생성한 View에 추가합니다.
```java
ConstraintLayout layout;
BaseAdView mAdView;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_banner);

    //Require
    mAdView = new BaseAdView(this);
    mAdView.setAdInfo("Your ZoneId"); //ADOP ZONE ID Setting
    mAdView.setAdViewListener(new AdViewListener() {
        @Override
        public void onLoadAd() {
            //onLoad Callback
        }

        @Override
        public void onFailedAd() {
            //onFailedAd Callback
        }

        @Override
        public void onClickAd() {
            //onClickAd Callback
        }
    });

    // mAdView.setInterval(120); //Refresh Interval 60~120s
    mAdView.load(); //Banner Ad Load

    layout = findViewById(R.id.bannerLayout);
    layout.addView(mAdView); //attach Banner
}
```

Function|Description
---|---
public BidmadBanner(string zoneId, float _y)|BidmadBanner 생성자, ZoneId와 배너 높이 위치 값(y)을 설정합니다.
public BidmadBanner(string zoneId, float _x, float _y)|BidmadBanner 생성자, ZoneId와 배너의 위치정보 X,Y를 설정합니다.(Only Android support)


#### 2.2 전면

- 전면광고를 요청하기 위해 BaseInterstitial를 생성합니다.
- 전면광고를 노출하기전에 isLoaded를 통해 광고 로드 여부를 체크합니다.
```java
BaseInterstitial mInterstitial;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_interstitial);

    //Require
    mInterstitial = new BaseInterstitial(this);
    mInterstitial.setAdInfo("Your ZoneId");//ADOP ZONE ID Setting
    mInterstitial.setInterstitialListener(new InterstitialListener() {
        @Override
        public void onLoadAd() {
           //onLoad Callback
        }

        @Override
        public void onShowAd() {
            //onShowAd Callback
            mInterstitial.load(); //Ad Reload
        }

        @Override
        public void onFailedAd() {
           //onFailedAd Callback
        }

        @Override
        public void onCloseAd() {
            //onCloseAd Callback
        }
    });

    mInterstitial.load();

    //Ad Show Event Setting
    findViewById(R.id.showIntersitial).setOnClickListener(v -> {
        if(mInterstitial.isLoaded()){
            mInterstitial.show();
        }
    });
}
```

#### 2.3 보상형

- 보상형광고를 요청하기 위해 BaseReward를 생성합니다.
- 보상형광고를 노출하기전에 isLoaded를 통해 광고 로드 여부를 체크합니다.
```java
BaseReward mReward;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_reward);

    //Require
    mReward = new BaseReward(this);
    mReward.setAdInfo("Your ZoneId"); //ADOP ZONE ID Setting
    mReward.setRewardListener(new RewardListener() {
        public void onLoadAd(String zoneId) {
            //onLoad Callback
        }

        @Override
        public void onShowAd(String zoneId) {
            //onShowAd Callback
            mReward.load(); //Ad Reload
        }

        @Override
        public void onFailedAd(String zoneId) {
            //onFailedAd Callback
        }

        @Override
        public void onCompleteAd(String zoneId) {
            //onCompleteAd Callback
        }

        @Override
        public void onOpenAd(String zoneId) {
            //onOpenAd Callback
        }

        @Override
        public void onCloseAd(String zoneId) {
            //onCloseAd Callback
        }

        @Override
        public void onClickAd(String zoneId) {
            //onClickAd Callback
        }

        @Override
        public void onSkippedAd(String zoneId) {
            //onSkippedAd Callback
        }
    });

    mReward.load();

    //Ad Show Event Setting
    findViewById(R.id.showReward).setOnClickListener(v -> {
        if(mReward.isLoaded()){
            mReward.show();
        }
    });
}
```

#### 2.4 네이티브

- [네이티브 광고 레이아웃 구성 가이드]()에 따라 레이아웃을 구성합니다. 
- 네이티브 광고를 요청하기 위해 BaseNativeAd를 생성, setNativeAdContainer와 registerViewForInteraction를 통해 구성한 레이아웃을 셋팅하고 load 함수를 호출합니다.
- 네이티브 광고를 노출하기 위해 BaseNativeAd를 위에서 생성한 View에 추가합니다.
```java
    CustomNativeAdLayout layoutNative;
    BaseNativeAd nativeAd;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_native);

        //Require
        nativeAd = new BaseNativeAd(this);
        nativeAd.setAdInfo("YOUR ZONE ID"); //ADOP ZONE ID Setting
        layoutNative = findViewById(R.id.native_ad_container);
        nativeAd.setNativeAdContainer(layoutNative, R.layout.newslist_native_item_ad);
        nativeAd.setNativeAdListener(new NativeListener() {
            @Override
            public void onSuccessHouseAd() {
                //onSuccessHouseAd Callback
            }

            @Override
            public void onSuccessAd() {
                //onSuccessAd Callback
            }

            @Override
            public void onFailedAd() {
                //onFailedAd Callback
            }

            @Override
            public void onClickedAd(){
                //onClickedAd Callback
            }
        });

        nativeAd.registerViewForInteraction(
                R.id.mediaView_common,
                R.id.mediaView,
                R.id.img_icon_common,
                R.id.img_icon,
                R.id.txt_body,
                R.id.txt_title,
                R.id.adCallToActionButton,
                R.id.adChoicesContainer,
                R.id.img_icon_privacy);

        nativeAd.load();
        layoutNative.addView(nativeAd);
```

#### 2.5 오퍼월

- 오퍼월광고를 요청하기 위해 mOfferwall를 생성합니다.
- 오퍼월광고를 노출하기전에 isLoaded를 통해 광고 로드 여부를 체크합니다.
```java
BaseOfferwall mOfferwall;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_offerwall);

    callbackStatus = findViewById(R.id.offerwallCallbackStatus);
    balanceText = findViewById(R.id.currencyBalance);

    //Require
    mOfferwall = new BaseOfferwall(this, "YOUR ZONE ID", new OfferwallInitListener() {
        @Override
        public void onInitSuccess() {
            //onSuccessHouseAd Callback
        }

        @Override
        public void onInitFail(String error) {
            //onSuccessHouseAd Callback
        }
    });

    mOfferwall.setOfferwallAdListener(new OfferwallAdListener() {
        @Override
        public void onLoadAd() {
            //onSuccessHouseAd Callback
        }

        @Override
        public void onShowAd() {
            //onSuccessHouseAd Callback
        }

        @Override
        public void onFailedAd() {
            //onSuccessHouseAd Callback
        }

        @Override
        public void onCloseAd() {
            //onSuccessHouseAd Callback
        }
    });

    mOfferwall.setOfferwallCurrencyListener(new OfferwallCurrencyListener() {
        @Override
        public void onGetCurrencyBalanceSuccess(String currencyName, int balance) {
            //onSuccessHouseAd Callback
        }

        @Override
        public void onGetCurrencyBalanceFail(String error) {
            //onSuccessHouseAd Callback
        }

        @Override
        public void onSpendCurrencySuccess(String currencyName, int balance) {
            //onSuccessHouseAd Callback
        }

        @Override
        public void onSpendCurrencyFail(String error) {
             //onSuccessHouseAd Callback
        }
    });

    findViewById(R.id.loadOfferwall).setOnClickListener(v -> {
        if(mOfferwall.isSDKInit()){
            mOfferwall.load();
        }
    });

    findViewById(R.id.showOfferwall).setOnClickListener(v -> {
        if(mOfferwall.isLoaded()){
            mOfferwall.show();
        }else{
            Log.d("", "Ad Not Load");
        }
    });

    findViewById(R.id.getCurrencyBalance).setOnClickListener(v -> {
        mOfferwall.getCurrencyBalance();
    });

    findViewById(R.id.spendCurrency).setOnClickListener(v -> {
        EditText amount_txt = findViewById(R.id.spandAmount);
        String amount_str = amount_txt.getText().toString().isEmpty() ? "0" : amount_txt.getText().toString();
        int amount = Integer.parseInt(amount_str);

        if(amount > 0){
            mOfferwall.spendCurrency(amount);
        }else{
            Log.d("","Please enter an amount greater than 0.");
        }
    });
}
```

### 4. SDK Function
#### 4.1 배너

*배너 광고는 BidmadBanner를 통해 처리되며 이를 위한 함수 목록입니다.

Function|Description
---|---
public BidmadBanner(string zoneId, float _y)|BidmadBanner 생성자, ZoneId와 배너 높이 위치 값(y)을 설정합니다.
public BidmadBanner(string zoneId, float _x, float _y)|BidmadBanner 생성자, ZoneId와 배너의 위치정보 X,Y를 설정합니다.(Only Android support)
public void setRefreshInterval(int time)|Banner Refresh 주기를 설정합니다.(60s~120s)
public void removeBanner()|노출된 배너를 제거합니다.
public void load()|생성자에서 입력한 ZoneId로 광고를 요청합니다.
public void pauseBanner()|배너 광고를 정지 시킵니다. 주로 OnPause 이벤트 발생 시 호출하며, Android만 지원합니다. 
public void resumeBanner()|배너 광고를 다시 시작합니다. 주로 OnResume 이벤트 발생 시 호출하며, Android만 지원합니다. 
public void hideBannerView()|배너 광고 View를 숨깁니다. 
public void showBannerView()|배너 광고 View를 노출시킵니다.
public void setBannerLoadCallback(Action callback)|Action을 등록했다면 배너를 Load 했을 때 등록한 Action을 실행합니다.
public void setBannerFailCallback(Action callback)|Action을 등록했다면 ZoneId를 통한 배너 Load가 실패 했을 때 등록한 Action을 실행합니다.
public void setBannerClickCallback(Action callback)|Action을 등록했다면 배너 클릭 이벤트 발생 시 등록한 Action을 실행합니다.

#### 4.2 전면

*전면 광고는 BidmadInterstitial 통해 처리되며 이를 위한 함수 목록입니다.

Function|Description
---|---
public BidmadInterstitial(string zoneId)|BidmadInterstitial 생성자, ZoneId를 설정합니다.
public void load()|생성자에서 입력한 ZoneId로 광고를 요청합니다.
public void show()|Load한 광고를 노출 시킵니다.
public bool isLoaded()|광고가 Load된 상태인지 체크합니다.
public void setInterstitialLoadCallback(Action callback)|Action을 등록했다면 전면광고를 Load 했을 때 등록한 Action을 실행합니다.
public void setInterstitialShowCallback(Action callback)|Action을 등록했다면 전면광고를 Show 했을 때 등록한 Action을 실행합니다.
public void setInterstitialFailCallback(Action callback)|Action을 등록했다면 ZoneId를 통한 전면광고 Load가 실패 했을 때 등록한 Action을 실행합니다.
public void setInterstitialCloseCallback(Action callback)|Action을 등록했다면 전면광고를 Close 했을 때 등록한 Action을 실행합니다.

#### 4.3 보상형

*보상형 광고는 BidmadReward를 통해 처리되며 이를 위한 함수 목록입니다.

Function|Description
---|---
public BidmadReward(string zoneId)|BidmadReward 생성자, ZoneId를 설정합니다.
public void load()|생성자에서 입력한 ZoneId로 광고를 요청합니다.
public void show()|Load한 광고를 노출 시킵니다.
public bool isLoaded()|광고가 Load된 상태인지 체크합니다.
public void setRewardLoadCallback(Action callback)|Action을 등록했다면 보상형광고를 Load 했을 때 등록한 Action을 실행합니다.
public void setRewardShowCallback(Action callback)|Action을 등록했다면 보상형광고를 Show 했을 때 등록한 Action을 실행합니다.
public void setRewardFailCallback(Action callback)|Action을 등록했다면 ZoneId를 통한 보상형광고 Load가 실패 했을 때 등록한 Action을 실행합니다.
public void setRewardCompleteCallback(Action callback)|Action을 등록했다면 보상형광고의 리워드 지급기준을 충족 했을 때 등록한 Action을 실행합니다.
public void setRewardSkipCallback(Action callback)|Action을 등록했다면 보상형광고의 리워드 지급기준에 미달 했을 때 등록한 Action을 실행합니다.
public void setRewardCloseCallback(Action callback)|Action을 등록했다면 보상형광고를 Close 했을 때 등록한 Action을 실행합니다.

#### 4.4 iOS14 앱 추적 투명성 승인 요청

*앱 추적 투명성 승인 요청에 관한 함수는 BidmadCommon을 통해 제공됩니다.

Function|Description
---|---
public static void reqAdTrackingAuthorization(Action<BidmadTrackingAuthorizationStatus> callback)| 앱 추적 투명성 승인 요청 팝업을 발생시키고 결과를 callback으로 전달 합니다.
public static void setAdvertiserTrackingEnabled(bool enable)|reqAdTrackingAuthorization 이외의 함수로 앱 추적 투명성 승인 요청 팝업 동의/거절을 얻는 경우 이에 대한 결과를 설정합니다.
public static bool getAdvertiserTrackingEnabled()|설정된 앱 추적 투명성 승인 요청 팝업 동의/거절에 대한 결과를 조회합니다.

----
### 참고사항

- [GDPR 가이드](https://github.com/bidmad/Bidmad-Unity/wiki/Unity-GDPR-Guide-%5BKOR%5D)

