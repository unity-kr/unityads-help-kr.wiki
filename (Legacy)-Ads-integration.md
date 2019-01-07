# (레거시) 광고 통합
**참고**: 이 레거시 가이드에서는 지금도 완전하게 지원되는 `Advertisement` API를 이용하여 C#으로 Unity Ads를 통합하는 방법을 소개합니다. 그렇지만 유니티는 고급 최적화 기능을 이용하기 위해서 [SDK versions 3.0+](https://assetstore.unity.com/packages/add-ons/services/unity-ads-66123) 버전에서 제공하는 `Monetization` API를 사용할 것을 권장합니다. 자세한 내용은 [여기](https://unityads.unity3d.com/help/unity/integration-guide-unity)를 클릭하세요. 

## 대상 빌드 설정
[빌드 설정 창](https://docs.unity3d.com/2018.1/Documentation/Manual/BuildSettings.html)을 사용하여 프로젝트를 지원 플랫폼에 맞게 구성하십시오.
플랫폼을 **iOS** 또는 **Android**로 설정한 다음 **Switch Platform**(플랫폼 전환)을 클릭하십시오.

![](https://github.com/Applifier/unity-ads/wiki/unity/BuildTargets.png)
 
## 광고 서비스 지원
이 프로세스는 사용자의 통합 환경 설정이 서비스 창(Services Window) 방식인지 아니면 에셋 패키지(Asset Package) 방식인지의 여부에 따라 약간씩 달라집니다.

### 서비스 창 방식
광고를 활성화하려면 Unity Services에 프로젝트를 구성해야 합니다. 이를 위해서는 **조직** 및 **프로젝트 이름** 설정이 필요합니다. [서비스 설정](https://docs.unity3d.com/Manual/SettingUpProjectServices.html) 참고 문서를 참조하세요. 

서비스를 설정했다면 Unity Ads를 활성화할 수 있습니다.

1.	Unity 에디터에서 **Window** > **Services**를 선택하여 서비스 창을 엽니다.
2.	서비스 창 메뉴에서 **Ads**를 선택합니다.
3.	토글 버튼을 오른쪽으로 클릭하면 아래 이미지대로 Ads 서비스가 활성화됩니다.
4.	체크박스를 클릭하여 게임이 13세 미만 어린이를 대상으로 하는지 여부를 지정하고 **Continue**를 클릭합니다.

![](https://github.com/Applifier/unity-ads/wiki/unity/ServicesWindow.png)
 
### 에셋 패키지 방식
에셋 스토어에서 최신 SDK를 [다운로드](https://assetstore.unity.com/packages/add-ons/services/unity-ads-66123)하십시오. 에셋 패키지 다운로드 및 설치에 관한 정보는 [에셋 패키지 참고 문서](https://docs.unity3d.com/2018.1/Documentation/Manual/AssetPackages.html)를 참조하세요.

### 플레이스먼트 생성
[플레이스먼트](https://unityads.unity3d.com/help/monetization/placements)는 수익화 콘텐츠를 표시하는 게임 내 트리거 이벤트입니다. [Developer Dashboard](https://operate.dashboard.unity3d.com/)의 **Operate** 탭에서 프로젝트를 선택한 다음 왼쪽 내비게이션에서 **Monetization**(수익화) > **Placements**(플레이스먼트)를 선택하면 플레이스먼트를 관리할 수 있습니다.

**ADD PLACEMENT**(플레이스먼트 추가) 버튼을 클릭하면 플레이스먼트 생성 대화창이 나타납니다. 플레이스먼트 이름을 지정하고 유형을 선택하십시오.

-	기본 삽입 광고 또는 홍보 콘텐츠를 표시하려면 **Non-rewarded**(비보상형)를 선택합니다. Non-rewarded(비보상형) 플레이스먼트의 경우에는 플레이어가 지정된 시간이 지나면 광고를 건너뛸 수 있습니다.
-	플레이어가 광고 보기를 선택하고 보상을 받도록 하려면 **Rewarded**(보상형)를 선택합니다. Rewarded(보상형) 플레이스먼트의 경우에는 플레이어가 광고를 건너뛰지 못합니다.
-	전용 배너 광고 플레이스먼트를 생성하려면 **Banner**(배너)를 클릭합니다. 

Unity Ads가 활성화된 모든 프로젝트는 ‘`video`’(비보상형) 및 ‘`rewardedVideo`’(보상형) 플레이스먼트를 기본값으로 갖습니다. 필요에 따라 이 두 가지 중 하나를 첫 구현에 자유롭게 사용할 수 있으며, 아니면 직접 생성할 수도 있습니다.

## SDK 초기화
SDK를 초기화하려면, 해당 플랫폼의 프로젝트에 있는 게임 ID를 참조해야 합니다. ID는 [Developer Dashboard](https://operate.dashboard.unity3d.com/)의 **Operate** 탭에서 프로젝트를 선택한 다음, 왼쪽 내비게이션에서 **Monetization**(수익화) > **Platforms**(플랫폼)를 선택하여 찾을 수 있습니다. 

![](https://github.com/Applifier/unity-ads/wiki/unity/GameID.png)

게임 스크립트 헤더에 [`UnityEngine.Advertisement`](https://docs.unity3d.com/2018.1/Documentation/ScriptReference/Advertisements.Advertisement.html) 네임스페이스를 포함합니다. `Initialize` 함수를 사용하여 게임 런타임 수명주기 초반에, 가능하다면 게임 시작시 SDK를 초기화하십시오. 예:
```java
using UnityEngine.Advertisement;

public class UnityAdsScript : MonoBehaviour { 

    string gameId = "1234567";
    bool testMode = true;

    void Start () {
        Advertisement.Initialize (gameId, testMode);
    }
}
```

## 광고 표시
서비스를 활성화하고 플레이스먼트를 생성했다면 [`Show`](https://docs.unity3d.com/2018.1/Documentation/ScriptReference/Advertisements.Advertisement.Show.html) 메서드를 호출하기만 하면 광고를 표시할 수 있습니다.
```java
Advertisement.Show ()
```
 
## 광고를 시청한 플레이어 보상하기
광고를 보는 플레이어를 보상하면 사용자 참여가 증가하고 더욱 높은 수익으로 이어질 수 있습니다. 예를 들어, 게임 내 화폐나 소모품, 추가 생명, 경험치 증가 등의 보상이 있습니다.

동영상 광고 시청을 완료한 플레이어에게 보상을 제공하려면 아래의 예제처럼 `HandleShowResult` 콜백 메서드를 사용하십시오. 사용자가 광고를 건너뛰지 않았는지 검증할 수 있도록, `result`가 `ShowResult.Finished`와 일치하는지 확인해야 합니다.

1.	스크립트에 콜백 메서드를 추가합니다.
2.	이 메서드를 `Show`를 호출할 때 파라미터로 전달합니다.
3.	동영상을 건너뛸 수 없게 하려면 `"rewardedVideo”` 플레이스먼트를 넣어서 `Show`를 호출합니다.

```java
void ShowRewardedVideo ()
{
    ShowOptions options = new ShowOptions();
    options.resultCallback = HandleShowResult;

    Advertisement.Show("rewardedVideo", options);
}

void HandleShowResult (ShowResult result)
{
    if(result == ShowResult.Finished) {
        Debug.Log("Video completed - Offer a reward to the player");
        // Reward your player here.

    }else if(result == ShowResult.Skipped) {
        Debug.LogWarning("Video was skipped - Do NOT reward the player");

    }else if(result == ShowResult.Failed) {
        Debug.LogError("Video failed to show");
    }
}
```

### 보상형 광고 및 버튼 코드
아래 코드를 사용하면 보상형 광고 버튼을 생성할 수 있습니다. 이 광고 버튼은 눌렸을 때 이용 가능한 광고가 있으면 이를 표시합니다.

1.	**Game Object** > **UI** > **Button**을 선택하여 [씬](https://docs.unity3d.com/Manual/UsingTheSceneView.html)에 버튼을 추가합니다.
2.	씬에 추가한 버튼을 선택한 다음 [인스펙터](https://docs.unity3d.com/Manual/UsingTheInspector.html)를 사용하여 스크립트 컴포넌트를 버튼에 추가합니다. (인스펙터에서 **Add Component** > **New Script**를 선택합니다.) 클래스 이름과 일치하도록 스크립트 이름을 UnityAdsButton으로 지정합니다.
3.	[스크립트를 열고](https://docs.unity3d.com/Manual/CreatingAndUsingScripts.html) 다음 코드를 추가합니다.  
**참고**: 엔진에 통합된 Ads SDK를 사용하는 경우, `ONLY NECESSARY FOR ASSET PACKAGE INTEGRATION` 표시가 있는 두 개의 코드 섹션을 삭제해야 합니다.  
```java
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.Advertisements;

[RequireComponent(typeof(Button))]
public class UnityAdsButton : MonoBehaviour
{
    //---------- ONLY NECESSARY FOR ASSET PACKAGE INTEGRATION: ----------//
    #if UNITY_IOS
    private string gameId = "1486551";
    #elif UNITY_ANDROID
    private string gameId = "1486550";
    #endif
    //-------------------------------------------------------------------//

    Button m_Button;

    public string placementId = "rewardedVideo";

    void Start ()
    {   
        m_Button = GetComponent<Button>();
        if (m_Button) m_Button.onClick.AddListener(ShowAd);

        //---------- ONLY NECESSARY FOR ASSET PACKAGE INTEGRATION: ----------//
        if (Advertisement.isSupported) {
            Advertisement.Initialize (gameId, true);
        }
        //-------------------------------------------------------------------//
    }

    void Update ()
    {
        if (m_Button) m_Button.interactable = Advertisement.IsReady(placementId);
    }

    void ShowAd ()
    {
        ShowOptions options = new ShowOptions();
        options.resultCallback = HandleShowResult;

        Advertisement.Show(placementId, options);
    }

    void HandleShowResult (ShowResult result)
    {
        if(result == ShowResult.Finished) {
        Debug.Log("Video completed - Offer a reward to the player");

        }else if(result == ShowResult.Skipped) {
            Debug.LogWarning("Video was skipped - Do NOT reward the player");

        }else if(result == ShowResult.Failed) {
            Debug.LogError("Video failed to show");
        }
    }
}
```  
4.	Unity 에디터에서 **Play**를 눌러 Ads 버튼 통합을 테스트합니다.

추가 가이드는 [Unity Ads 포럼](https://forum.unity3d.com/forums/unity-ads.67)을 참조하세요.

***

## Ads Dashboard에서 설정 관리
[Developer Dashboard](https://unityads.unity3d.com/help/resources/dashboard-guide)에서 프로젝트의 플레이스먼트와 기타 게임별 설정을 수정할 수 있습니다.

1.	웹브라우저에서 [Unity Ads Dashboard](https://dashboard.unityads.unity3d.com/)로 이동한 다음 Unity Developer Network [UDN](https://id.unity.com/account/new) 계정을 사용하여 게임의 프로젝트를 찾습니다.  
![](https://github.com/Applifier/unity-ads/wiki/unity/DashSelectProject.png)

2.	적용 가능한 플랫폼(iOS 또는 Android)을 선택합니다.  
![](https://github.com/Applifier/unity-ads/wiki/unity/DashSelectStore.png)
 
3.	플레이스먼트를 선택합니다.([Placements](https://unityads.unity3d.com/help/monetization/placements) 참고 문서 참조.)  
![](https://github.com/Applifier/unity-ads/wiki/unity/DashSelectPlacement.png)
