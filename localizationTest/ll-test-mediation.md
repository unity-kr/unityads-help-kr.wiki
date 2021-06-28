/*
Title:  Mediation 가이드    
Sort: 2
*/


## Mediation 스택에서의 Unity Ads 통합
Unity Ads는 [Unified Auction](https://unity.com/solutions/unity-ads)을 통해 가장 탁월한 가치를 제공하지만 Mediation 솔루션과도 원활하게 통합됩니다.

Unity Ads의 통합 프로세스는 Mediation 파트너에 따라 달라집니다. 아래에서 광범위하게 사용되는 Mediation 파트너에 대한 통합 가이드와 SDK 어댑터를 찾을 수 있습니다.

* [ MoPub](https://developers.mopub.com/docs/mediation/networks/unityads/)
* [ AdMob](https://developers.google.com/admob/unity/mediation/unity)
* [ IronSource](https://developers.ironsrc.com/ironsource-mobile/unity/unityads-mediation-guide/#step-1)
* [Fyber](https://dev-unity.fyber.com/docs)

## FAQ
#### Unity Ads는 모든 Mediation 벤더와 통합되나요?
Unity Ads는 신뢰할 수 있는 Mediation 파트너 대부분과 통합됩니다. 상기 목록에 있는 파트너는 Unity에 맞춘 완전한 통합 가이드를 제공하므로, 해당 파트너 중 하나를 이용할 것을 적극적으로 권장합니다. 다른 파트너를 선택하는 경우 Unity는 Unity Ads와 호환되는 통합 리소스를 보유하고 있는지 확인할 것을 권장합니다.

#### Mediation 벤더를 선택할 때 고려해야 할 성과 문제가 있나요?
Unity는 커스터마이징이 가능한 SDK 어댑터를 제공하는 오픈 소스 Mediation 파트너와 통합하는 것을 권장합니다. 이를 통해 Mediation 시스템 및 광고 소스(Unity)는 데이터 불일치를 최소화하고 더 나은 성과를 거둘 수 있습니다.

#### Mediation을 통해 Unity Ads를 실행하려면 Unity Ads SDK가 필요한가요?
예. Mediation 파트너가 Unity의 네트워크를 호출하려면 Unity Monetization SDK를 설치해야 합니다. 이를 수행하는 방법에 대한 자세한 내용은 Unity 수익화 [시작하기](https://unityads.unity3d.com/help/monetization/getting-started) 기술 자료를 참조하세요. 플랫폼을 지원하는 최신 SDK를 다음을 통해 다운로드 및 임포트할 수 있습니다.

* [ Unity(C#)](https://assetstore.unity.com/packages/add-ons/services/unity-ads-66123)
* [ iOS(Objective-C)](https://github.com/Unity-Technologies/unity-ads-ios)
* [ Android(Java)](https://github.com/Unity-Technologies/unity-ads-android/releases)

#### Unity Ads과 Mediation 스택을 병행하여 운영할 수 있나요?
Unity Ads를 Mediation 스택과 별개로 운영할 수 있습니다. Unity로 제작된 게임의 경우, [Unity 에셋 스토어](https://assetstore.unity.com/packages/add-ons/services/unity-monetization-3-0-66123)에서 에셋 패키지를 다운로드할 수 있습니다. Unity로 제작된 게임이 아닌 경우 [iOS](https://github.com/Unity-Technologies/unity-ads-ios) 또는 [Android](https://github.com/Unity-Technologies/unity-ads-android/releases)용 SDK를 다운로드하여 동일한 기능에 모두 액세스할 수 있습니다. Unity Monetization SDK 3.0에 포함된 사항을 살펴보려면 [Unity 블로그 포스트](https://blogs.unity3d.com/2018/10/19/revolutionizing-how-game-developers-monetize-with-unity-monetization-sdk-3-0/)를 참조하세요.

**참고**: 이를 수행할 때 [Mediation 구매 어댑터](#using-iap-promo-in-mediation)는 충돌을 일으키므로 이를 사용해서는 안 됩니다.

#### Mediation 파트너를 통해 Unity Ads를 운영하는 경우 Unity Monetization SDK의 모든 기능을 계속 활용할 수 있나요?
거의 모든 Monetization SDK 기능이 Mediation 시스템과 호환됩니다. 그러나 가장 진보된 수익화 기능인 [맞춤형 플레이스먼트](https://unity.com/solutions/mobile-business/monetize-your-game/personalized-placements)는 모든 광고 터치포인트가 Unity를 통해 운영될 때 최고의 성과를 냅니다. 이는 Unity 머신러닝 알고리즘이 가장 높게 예측된 플레이어 LTV에 따라 광고와 인앱 구매 중 어떤것을 제공할 것인지 자동으로 결정하여 보여주는 맞춤형 플레이스먼트 이기 때문입니다.

#### Unity Ads를 내 Mediation 스택의 여러 포지션에 배치할 수 있나요?
예. Unity Ads를 Waterfall의 여러 가격 계층에 통합할 수 있습니다.
내 수익은 Unity 또는 내 Mediation 파트너가 보고한 수치에 근거하나요?
Unity Ads를 통해 발생하는 모든 수익은 Unity에서 보고한 계산 수치에 근거합니다. Unity의 수치와 Mediation 시스템의 수치에 눈에 띄는 차이가 없어야 하지만, 오픈 소스 Mediation 파트너를 사용하면 두 소스를 최대한 근접하게 일치시킬 수 있습니다.
