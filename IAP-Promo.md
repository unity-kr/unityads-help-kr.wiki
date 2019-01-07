# IAP Promo
## 개요
IAP Promo는 개발자가 손쉽게 소액 거래를 홍보하도록 지원합니다. 이를 통해 에게 게임 내 다양한 지점에서 다양한 플레이어들 각기 고유한 구매 기회를 제공할 수 있습니다. 

![](https://docs.unity3d.com/2018.1/Documentation/uploads/Main/IAP_Promo_Showcase.jpg)

IAP Promo 예시

### 요구 사항
게임에서 Unity 버전 5.4+를 사용해야 하며 다음 서비스를 활성화해야 합니다.

- [Unity IAP](https://docs.unity3d.com/Manual/UnityIAP.html) SDK 1.17+
- [Unity Ads](https://docs.unity3d.com/Manual/UnityAds.html) SDK 2.2+(Mediation을 사용하지 않고)

**참고**: 유니티는 최신 기능을 이용할 수 있는 최신 [Unity IAP SDK](https://assetstore.unity.com/packages/add-ons/services/billing/unity-iap-68207?_ga=2.233465886.1823262769.1543309633-573113449.1538292477)(1.2+) 및 [Unity Ads SDK](https://assetstore.unity.com/packages/add-ons/services/unity-ads-66123?_ga=2.233465886.1823262769.1543309633-573113449.1538292477)(2.3+)를 사용할 것을 권장합니다. 이전 버전 SDK를 사용하는 경우 초기화 오류가 발생할 수 있습니다.

### IAP Promo 컴포넌트
주요 IAP Promo 컴포넌트로는 아래와 같이 세 가지가 있으며 각자 별도 문서를 통해 소개됩니다. 

- [플레이스먼트](https://docs.unity3d.com/Manual/IAPPromoPlacements)
- [제품](https://docs.unity3d.com/Manual/IAPPromoProducts)
- [프로모션](https://docs.unity3d.com/Manual/IAPPromoPromotions)

**플레이스먼트**는 채우기(Fill) 요청을 발동시키며 그에 따라 대상 **제품**에 관련된 **프로모션**을 검색하여 플레이어에게 보여줍니다. 그 결과로 표시되는 삽입 광고에서 플레이어가 직접 인앱 구매를 진행할 수 있습니다.

![](https://docs.unity3d.com/2018.1/Documentation/uploads/Main/Overview_Diagram.png)

IAP Promo 채우기 요청 프로세스에 관한 전체 개요

## 머신러닝을 통한 수익 최대화
IAP Promo는 통상적으로 사용되는 A/B 테스트 방식이 필요하지 않습니다. IAP Promo는 머신러닝 소프트웨어를 이용해 Unity의 네트워크 내 종합된 데이터를 활용하여 데이터 패턴을 찾아내고 특정한 모델을 구성하여 게임을 개선합니다. 이로써 신규 플레이어에게도 개인 맞춤형 상품을 제공할 수 있습니다. 이는 24시간 작동하는 완전 자동화 서비스입니다.

### 작동 원리
**플레이스먼트**가 요청을 보내면 시스템은 표시하기에 적합한 모든 **제품**을 검색합니다. 그 후 [비즈니스 조건 필터링](https://docs.unity3d.com/Manual/IAPPromoPromotions.html#BusinessLogic)(예: 지리적 또는 OS 타게팅)을 적용하고 데이터 과학을 활용하여 남은 선택지에서 사용자에게 가장 적합한 제품을 선택합니다. 이 모델은 기기 특성 및 플레이어 세션 동작 등 여러 데이터 포인트를 고려하여 선택 결과를 제시합니다. 유니티는 생존기간 값(LTV)을 극대화하는 제품을 최고의 상품으로 정의하고 있습니다.

### 시작하기
IAP Promo의 머신러닝 기능을 활용하려면 단순히 [프로모션](https://docs.unity3d.com/Manual/IAPPromoPromotions)에 다양한 [제품](https://docs.unity3d.com/Manual/IAPPromoProducts)들을 추가하십시오. 나머지 작업은 Unity에 맡기면 됩니다.

레벨을 완료한 플레이어를 대상으로 하는 **프로모션** 예제를 살펴봅시다.

- 플레이어가 레벨을 완료하면 게임은 ‘EndLevel’ **플레이스먼트**를 호출합니다. 플레이스먼트의 채우기(Fill) 요청에 따라, 사용 가능한 세 가지 **제품**의 목록이 반환됩니다. 
    - $1.99 화폐 번들과 10% 보너스
    - $2.99 화폐 번들과 10% 보너스
    - $4.99 화폐 번들과 10% 보너스
- 시스템은 플레이어가 세 가지 상품 모두에서 타게팅 조건에 적합하다는 것을 확인합니다.
- 알고리즘은 어느 화폐 번들이 플레이어의 LTV를 최대화할 수 있는지 판단하여 알맞은 상품을 표시합니다.

유니티는 각 **프로모션**당 최소 세 가지 가격 포인트(저가, 중가, 고가)를 적절한 수준의 금액으로 제공하는 것을 권장합니다. 데이터 기반 모델과 마찬가지로, 이용할 수 있는 데이터 포인트가 많아질수록 효과도 강력해집니다. 프로모션에 추가할 수 있는 **제품**의 수는 제한이 없습니다. **제품**을 게임의 앱 스토어에서 각 가격 등급에 맞게 제공할 수도 있습니다.
