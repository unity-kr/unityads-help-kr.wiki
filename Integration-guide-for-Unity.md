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
  using UnityEngine.Advertisements;

2. 광고를 보여주기위해 Show()를 호출 합니다.
  Advertisement.Show()

# 사용자에게 광고시청에 대한 보상하기

