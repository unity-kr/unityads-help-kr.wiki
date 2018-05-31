이 가이드는 유니티 엔진에서 유니티 애즈를 통합하는 두가지 방법을 모두 다룹니다.
* Service Window를 통한 통합
* Asset Package를 통한 통합

# 빌드 타겟 셋팅하기
Build Settings window 에서 지원되는 플랫폼을 선택합니다.
플랫폼을 iOS 혹은 Android로 설정 후 Switch Platform을 선택 합니다.

![](https://docs.unity3d.com/uploads/Main/BuildTargets.png)

# Ads Service 활성화 하기
이 과정은 Service Window를 통합 혹은 Asset Package를 통합 중 어떠한 방법을 선호하느냐에 따라 약간 다릅니다.

## Service Window를 통한 통합
Ads를 활성화 하기 위해서 Unity Services에서 프로젝트를 구성해야 합니다. 이는 Organization과 Project name 을 셋팅 하는 것이 요구 됩니다.
자세한 사항은 Service 셋팅하기 문서를 참고해주세요.

서비스를 셋팅 하였다면, Unity Ads를 활성화 할수 있습니다.
1. 유니티 에디터에서 Service window를 켜기 위해서 Window > Services를 선택하세요
2. Service window 메뉴에서 Ads를 선택하세요
3. Ads Service를 활성화 하기 위해서 토글을 오른쪽으로 선택해주세요
4. 귀하의 프로젝트가 13세 이하 어린이를 대상으로 하는지를 체크박스를 클릭하여 선택하고 Continue를 클릭해주세요.
![](https://docs.unity3d.com/uploads/Main/ServicesWindow.png)

## Asset Package를 통한 통합
Asset Package를 통합 통합에 앞서서, 아래 이미지와 같이 Unity Ads Game Id를 생성할 필요가 있습니다.

### Unity Ads Game Id 생성하기
1. 웹 브라우저에서 Unity Ads Dashboard로 간 후 UDN(Unity Developer Network) 계정을 사용하여 로그인 후 새로운 프로젝트를 추가합니다.
![](https://docs.unity3d.com/uploads/Main/NewProject.png)

2. 알맞은 플랫폼을 선택합니다.(iOS,Android 혹은 모두)
![](https://docs.unity3d.com/uploads/Main/SelectPlatforms.png)

3. 각 플랫폼용 Game ID를 확인 할수 있고 이를 나중에 사용하기 위해 복사합니다.
![](https://docs.unity3d.com/uploads/Main/CopyGameID.png)

### Asset Package로 Unity Ads 통합하기
1. 스크립트 헤더에 Unity Ads namespace인 UnityEngine.Advertisements를 정의합니다.
  using UnityEngine.Advertisements;

2. 게임의 runtime lifecycle의 초반부에 가능한 게임 시작 시점에 복사한 game id인 string gameId를 사용하여 UnityAds를 초기화 합니다. 
  Advertisement.Initialize(string gameId)

# 광고 보여주기
서비스를 활성화한 상태에서, 어떤 스크립트에서라도 광고를 보여주기위해 코드를 구현할 수 있습니다.
1. 스크립트 헤더에 Unity Ads namespace인 UnityEngine.Advertisements를 정의합니다.

```using UnityEngine.Advertisements;```

2. 광고를 보여주기위해 Show()를 호출 합니다.

```Advertisement.Show()```

# 사용자에게 광고시청에 대한 보상하기
사용자에게 광고 시청에 대한 보상을 주는 것은 사용자 참여를 증가시켜 더 높은 수익을 창출 합니다. 예를들어 사용자에게 게임내 통화,소모품,추가적인 게임 기회등을 줄 수 있습니다.

사용자에게 광고 시청 완료시 보상을 주기위해서는 아래 예제 처럼 HandleShowResult 콜백을 사용합니다. 사용자가 광고를 스킵하지 않았음을 확인 하기 위해서 result가 ShowResult.Finished와 같음을 체크하면 됩니다.
1. 스크립트에서 callback method를 추가합니다.
2. Show()를 호출시 이 method를 파라메터로 넘겨줍니다.
3. Show() 호출시 "rewardedVideo"를 placement id로 사용하여 광고를 스킵하지 못하게 합니다.

참고 : placement에 대한 자세한 정보는 Unity Ads Documentation에서 확인 가능 합니다.
```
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
# 보상형 광고 버튼 예제 코드
보상형 광고 버튼을 생성하기 위해서 아래 코드를 사용하세요. 보여줄 광고가 있는한 버튼을 누르면 광고가 보여지게 됩니다.

1. Scene에서 버튼을 생성하기 위해서 Game Object > UI > Button 를 선택합니다.
2. Scene에 추가한 버튼을 선택한 후 Inspector를 사용하여 script component를 추가합니다. (Inspector에서 Add Component > New Script를 선택합니다.) Class nmae과 일치 시키기 위해 스크립트 명을 UnityAdsButton 로 합니다.
3. script를 열은 후 하기 코드를 추가 합니다.

주의 : 만약 엔진에 포함된 Ads SDK를 사용한다면 ONLY NECESSARY FOR ASSET PACKAGE INTEGRATION으로 표기된 두 부분을 지워야 합니다.
```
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
4. 유니티 에디터에서 Play를 눌러 광고를 테스트 합니다.

추가적인 가이드를 위해서는 Unity Ads Forum을 확인해주세요

# Ads Dashboard에서 셋팅 관리 하기
Placement를 수정하거나 프로젝트내 다른 설정을 변경하기 위해서 셋팅을 사용합니다. (추가적인 정보 혹은 placement에 대한사항은 Unity Ads Documentation을 확인해주세요)

1. 웹 브라우저에서 Unity Ads Dashboard로 간 후 UDN(Unity Developer Network) 계정을 사용하여 로그인 후 프로젝트를 선택 합니다.
![](https://docs.unity3d.com/uploads/Main/DashSelectProject.png)

2. 수정할 플랫폼을 선택합니다.(iOS 혹은 Android)
![](https://docs.unity3d.com/uploads/Main/DashSelectStore.png)

3. Placement를 선택 합니다.(placement에 대한사항은 Unity Ads Documentation을 확인해주세요)
![](https://docs.unity3d.com/uploads/Main/DashSelectPlacement.png)

 
