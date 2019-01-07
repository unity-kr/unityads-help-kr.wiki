# (레거시) Android 통합 가이드

**참고**: 이 레거시 가이드에서는 지금도 완전하게 지원되는 `UnityAds` API를 이용하여 Java로 Unity Ads를 통합하는 방법을 소개합니다. 그렇지만 유니티는 SDK 3.0+ 버전에서 제공하는 `UnityMonetization` API의 고급 최적화 기능을 사용할 것을 권장합니다. 자세한 내용은 [여기](https://unityads.unity3d.com/help/android/integration-guide-android)를 클릭하세요.

이 가이드는 네이티브 Android 앱 개발 등에서 Android Studio 프로젝트에 Unity Ads를 통합하는 방법을 소개합니다.

최신 Unity Ads는 [여기](https://github.com/Unity-Technologies/unity-ads-android/releases)에서 다운로드할 수 있습니다.

[YouTube](https://www.youtube.com/watch?v=MNdJ0KWlYPw)에서 Android 동영상 튜토리얼(6:57)을 이용할 수 있습니다.

예제 프로젝트는 [GitHub](https://github.com/Unity-Technologies/unity-ads-android/tree/master/app)에서 찾을 수 있습니다.

## 목차:
- [빠른 시작 가이드](https://unityads.unity3d.com/help/android/legacy-integration-android#quickstart-guide)
  - [Dashboard 사용](https://unityads.unity3d.com/help/android/legacy-integration-android#create-a-new-game-project-in-the-unity-ads-dashboard)
  - [통합 가이드](https://unityads.unity3d.com/help/android/legacy-integration-android#integrate-unity-ads-in-android-studio)
- [고급 가이드](https://unityads.unity3d.com/help/android/legacy-integration-android#unity-ads-android-advanced-guides)

# 빠른 시작 가이드
[![](https://img.youtube.com/vi/MNdJ0KWlYPw/0.jpg)](https://www.youtube.com/watch?v=MNdJ0KWlYPw)
## Unity Ads Dashboard에서 게임 프로젝트 생성

UDN 계정을 이용하여 [Unity Ads Dashboard](https://operate.dashboard.unity3d.com/)에 로그인하십시오.

* 아직 UDN 계정이 없다면 [여기](https://id.unity.com/)에서 가입하세요.

Dashboard에서 새로운 게임 프로젝트를 생성하십시오.

> #### 참고: 특별히 미국의 아동 및 청소년을 대상으로 개발하는 게임이 아니라면 "_targets children under 13(13세 미만 어린이용)_” 옵션을 OFF로 설정하십시오. 전 연령에서 이용할 수 있는 게임은 COPPA 규제 기능을 사용할 필요가 없습니다.

게임 프로젝트를 선택하여 (7자리) **Game ID**(게임 ID)를 찾으십시오. 이 번호를 이용하여 Unity Ads를 활성화할 수 있습니다.

게임 ID(iOS 또는 Android)를 선택하여 placement ID(플레이스먼트 ID)를 찾은 다음, **Placement** 탭을 클릭하십시오. 각 게임 ID마다 다음과 같은 두 개의 플레이스먼트가 존재합니다.

* `video`(기본/5초 후 건너뛰기)
* `rewardedVideo`(건너뛰기 옵션 없음)

설정 탭에서 for each game ID(각 게임 ID마다) 테스트 모드를 사용하십시오.

> #### Apple/Play Store Game ID > Settings > Test mode: Force ON

## Android Studio에서 Unity Ads 통합:

1. GitHub에서 [최신 릴리스](https://github.com/Unity-Technologies/unity-ads-android/releases) 바이너리, 특히 **unity-ads.aar**을 다운로드합니다.
2. Android Studio에서 기존 Android 프로젝트를 열거나 새로 생성합니다.
3. 새로운 모듈을 추가하고 **unity-ads.aar**을 임포트합니다. "unity-ads" 등 모듈의 이름을 지정합니다.
4. 앱의 Module Settings를 열고 "unity-ads” 모듈을 종속 관계(dependency)로 추가합니다.
5. Java Activity 파일에 다음 임포트 구문을 추가합니다.
    - `import com.unity3d.ads.IUnityAdsListener;`
    - `import com.unity3d.ads.UnityAds;`
6. Android Studio에서 필요한 콜백 메서드를 생성할 수 있도록 클래스에 `implements IUnityAdsListener`를 추가합니다.
7. `IUnityAdsListener`를 구현하는 activity 내에서 `UnityAds.initialize(this, gameId, this)`를 호출하여 Unity Ads를 초기화합니다. 여기에서 `gameId`는 Android 플랫폼의 게임 ID에 설정된 문자열 값이며 [Developer Dashboard](https://operate.dashboard.unity3d.com/)의 프로젝트에서 확인할 수 있습니다.  
_**참고**: Unity Ads는 단 한 번만 초기화됩니다. SDK 2.0은 더욱 견고한 네트워크 재시도 로직을 갖추었습니다. 따라서 네트워크 연결이 없는 환경에서도 안전하게 초기화할 수 있습니다. SDK는 네트워크를 이용할 수 있을 때 광고를 요청합니다._
8. 다음으로 아래 코드는 기본값 플레이스먼트의 광고를 표시합니다.  
`if (UnityAds.isReady()) { UnityAds.show(this); }`

Unity Ads SDK 2.0은 각각의 show 메서드가 호출될 때 activity 인자를 받습니다. 위 예제의 `this`가 이에 해당합니다.

다른 플레이스먼트의 광고 표시하기 등 API에 관한 자세한 내용은 [Unity Ads Android API 레퍼런스](https://github.com/Unity-Technologies/unity-ads-android/wiki/sdk_android_api_reference)를 참조하시기 바랍니다. Unity Ads SDK를 개별 프로젝트에 구현하는 예제는 [예제 애플리케이션](https://github.com/Unity-Technologies/unity-ads-android/blob/master/app/src/main/java/com/unity3d/ads/example/UnityAdsExample.java)을 참조하십시오.

## Android Studio를 사용하지 않는 통합

빌드 시스템에서 AAR 패키지를 사용할 수 없는 경우에도 유니티는 GitHub에 동일한 리소스를 ZIP 형태의 **unity-ads.zip** 파일로 제공합니다. 성공적으로 Unity Ads를 사용하려면 세 가지를 수행해야 합니다.

* 빌드에 **classes.jar**를 포함합니다.
* **AndroidManifest.xml**로부터 매니페스트를 수동으로 병합합니다. `AdUnitActivity`와 `AdUnitSoftwareActivity` activity가 모두 포함되었는지 확인합니다. 또한 `INTERNET` 및 `ACCESS_NETWORK_STATE` 권한도 추가해야 합니다.
* ProGuard를 사용한다면, ProGuard 구성에 **proguard.txt**의 모든 행을 추가합니다.

# Unity Ads Android 고급 가이드

- [API 레퍼런스](https://github.com/Unity-Technologies/unity-ads-android/wiki/sdk_android_api_reference)
  - [오류](https://github.com/Unity-Technologies/unity-ads-android/wiki/sdk_android_api_errors)
  - [종료 상태](https://github.com/Unity-Technologies/unity-ads-android/wiki/sdk_android_api_finishstates)
  - [플레이스먼트 상태](https://github.com/Unity-Technologies/unity-ads-android/wiki/sdk_android_api_placementstates)
- [중재 네트워크 가이드](https://github.com/Unity-Technologies/unity-ads-android/wiki/sdk_metadata_mediation)
- [서버 간 콜백](https://unityads.unity3d.com/help/resources/s2s-redeem-callbacks)

추가 질문은 [**unityads-support@unity3d.com**](mailto:unityads-support@unity3d.com)으로 문의해 주세요.
