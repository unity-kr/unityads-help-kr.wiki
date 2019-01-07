# 크로스 프로모션
크로스 프로모션은 퍼블리셔가 자사의 게임에 대한 프로모션을 광고 플레이스먼트에 Backfill로 채울 수 있도록 지원하는 오픈 베타 중인 기능입니다. 크로스 프로모션은 일반적인 광고와 마찬가지로 작동하지만 본인의 앱으로 트래픽을 유도합니다. 이를 이용하면 몇 가지 장점이 있습니다.

  - 본인의 다른 앱으로 사용자를 유도할 수 있습니다.
  - 크로스 프로모션은 채우는 데 사용할 다른 광고가 없을 때만 나타나기 때문에 기회 비용의 손실이 없습니다.
  - 노출과 광고 요청을 늘려 결과적으로 설치 수가 증가할 수 있습니다.

## 구현
시작하려면 [Developer Dashboard](https://acquire.dashboard.unity3d.com/)에서 **Acquire** 섹션에 로그인한 다음 앱을 홍보할 프로젝트를 소유한 조직(Organization)을 선택하십시오. 

**참고**: 크로스 프로모션을 사용하면서 사용자 확보와 수익화를 위해 두 가지 이상의 조직을 사용하고 싶은 경우 [Ads 지원에 문의](mailto:ads-support@unity3d.com)하여 도움을 받을 수 있습니다.

### 캠페인 시작
조직 하나당 최대 두 개의 캠페인을 생성할 수 있습니다.

### 크로스 프로모션을 진행할 앱 선택
왼쪽 내비게이션 바에서 **Cross promotion**을 선택한 후 **CROSS-PROMOTE APP**을 클릭하여 대상 프로젝트를 선택하십시오. 

![](https://github.com/Applifier/unity-ads/wiki/beta/xPromoHome.png)
 
스코어 URL 룩업을 이용하여 프로모션을 진행할 대상 앱을 선택하십시오. 사용자가 광고를 클릭하여 앱을 설치해야 하므로 대상 프로젝트는 앱 스토어에서 퍼블리시 되어 있어야 합니다.
 
![](https://github.com/Applifier/unity-ads/wiki/beta/SelectTarget.png)

**CROSS PROMOTE APP**을 눌러 선택 사항을 확인하십시오. 

### 프로모션 캠페인 추가
이제 선택된 앱이 **Cross promotion** 페이지에 나타나야 합니다. **ADD PROMOTION**을 클릭하여 새로운 크로스 프로모션 캠페인을 구성합니다.

![](https://github.com/Applifier/unity-ads/wiki/beta/AddPromotion.png)
 
캠페인의 이름을 지정하고(명명 규칙 가이드라인은 [**캠페인 구성**](https://unityads.unity3d.com/help/advertising/getting-started#creating-campaigns) 참고 문서에서 **캠페인 생성** 섹션을 참조), **CREATE**를 클릭하여 캠페인을 생성합니다.
 
![](https://github.com/Applifier/unity-ads/wiki/beta/NewCampaign.png)

### 크로스 프로모션 캠페인 구성
크로스 프로모션 캠페인을 준비하는 프로세스는 [일반 광고 캠페인 설정](https://unityads.unity3d.com/help/advertising/configuring-campaigns)과 유사합니다. 그렇지만 크로스 프로모션은 다시 채워진 본인의 광고 공간을 사용하기 때문에 [입찰](https://unityads.unity3d.com/help/advertising/configuring-campaigns#bids)을 입력하거나 광고 [예산](https://unityads.unity3d.com/help/advertising/configuring-campaigns#budgets)에서 끌어오지 않아도 됩니다. 

크로스 프로모션을 라이브로 실행하려면 다음의 네 가지 컴포넌트가 필요합니다.

- 광고를 실행할 하나 이상의 [**프로젝트**](https://unityads.unity3d.com/help/beta/cross-promotions#adding-projects)
- 하나 이상의 [**크리에이티브 팩**](https://unityads.unity3d.com/help/beta/cross-promotions#adding-creative-packs)
- 광고를 진행할 하나 이상의 [**국가**](https://unityads.unity3d.com/help/beta/cross-promotions#adding-countries)
- [**추적 링크**](https://unityads.unity3d.com/help/beta/cross-promotions#tracking-links) 설치

#### 프로젝트 추가
대상 앱을 광고할 프로젝트를 추가합니다.

1. 캠페인 구성 페이지의 **Promoting in** 섹션으로 이동한 다음 **ASSIGN**을 클릭하십시오. 
2. Unity Ads가 활성화되고 퍼블리시된 프로젝트 중에서 대상 앱을 홍보할 프로젝트를 원하는 수만큼 선택합니다. 

**참고**: 이 필수 사항을 충족하지 않는 프로젝트는 지원 불가로 표시됩니다. 참고로 크로스 프로모션 옵션은 프로젝트 소유자로 로그인해야 선택이 가능합니다.

3. **SAVE**를 클릭하고 선택 사항을 적용하십시오.

![](https://github.com/Applifier/unity-ads/wiki/beta/AddProjects.png)
 
#### 크리에이티브 팩 추가
크리에이티브 팩은 크로스 프로모션 캠페인의 콘텐츠입니다. 크리에이티브 팩은 [**캠페인 구성**](https://unityads.unity3d.com/help/advertising/configuring-campaigns) 참고 문서에 사양과 설정 지침 등의 자세한 내용이 설명되어 있습니다.

**참고**: 대부분의 광고 캠페인은 동일한 풀의 크리에이티브 에셋을 공유하지만 크로스 프로모션 캠페인은 별도 리소스에서 에셋을 가져옵니다. 즉, 대상 앱의 광고 캠페인을 이미 제작했더라도 크로스 프로모션 인터페이스에 해당 크리에이티브 에셋을 업로드해야 합니다. 

#### 국가 추가
대상 앱을 광고할 국가를 추가하십시오.

1. 캠페인 구성 페이지에서 **Countries** 섹션으로 이동한 다음 **ADD**를 클릭하여 여러 국가를 추가하거나 검색 툴을 이용하여 특정 국가를 추가할 수 있습니다. 
2. 원하는 국가를 모두 선택하고 **ADD COUNTRIES**를 클릭하여 선택 사항을 적용하십시오. 
 
![](https://github.com/Applifier/unity-ads/wiki/beta/AddCountries.png)

국가에 대한 자세한 정보는 [**캠페인 구성**](https://unityads.unity3d.com/help/advertising/configuring-campaigns#bids) 참고 문서의 **Bids** 섹션을 참조하세요. 단, 크로스 프로모션을 Backfill로 제공할 때는 본인의 광고 공간에 입찰이 불필요하므로, 크로스 프로모션은 현재 입찰을 사용하지 않는다는 점을 참고하시기 바랍니다.

#### 일정
크로스 프로모션 캠페인에는 유효한 **Start date**(시작일)가 필요합니다. 이 필드는 현재 날짜가 기본값입니다. **End date**(종료일)는 옵션입니다. 일정 설정에 관한 자세한 내용은 [여기](https://unityads.unity3d.com/help/advertising/configuring-campaigns#scheduling)를 클릭하여 확인할 수 있습니다. 

#### 추적 링크
이 URL은 이 캠페인 전체에서 사용자의 광고 상호작용을 추적하여 캠페인 성과를 측정합니다.

- **Start**는 광고 시작 시 작동합니다.
- **View**는 광고 종료 시 작동합니다.
- **Click**은 사용자가 다운로드 버튼을 클릭할 때 작동합니다.

**Click** 속성은 필수입니다. 그러나 유니티는 더욱 높은 전환율을 위해 **Start**와 **Click** 속성 링크를 모두 사용할 것을 권장합니다.

**참고**: 크로스 프로모션을 위해 다수의 조직을 사용하는 경우에는 캠페인 Install 트래킹시 충돌이 발생하지 않도록 [광고 지원 문의](mailto:ads-support@unity3d.com)를 남겨 주시기 바랍니다. 

트래킹 링크에 관한 자세한 내용은 [여기](https://unityads.unity3d.com/help/advertising/configuring-campaigns#tracking-links)를 클릭하여 확인할 수 있습니다.

#### 기타 설정
그 외에 선택 사항이지만 권장되는 설정은 다음과 같습니다.

- **캠페인 세부 사항**에 관한 자세한 내용은 [여기](https://unityads.unity3d.com/help/advertising/configuring-campaigns#campaign-details)를 클릭하여 확인할 수 있습니다.
- **타게팅** 설정에 대한 자세한 내용은 [여기](https://unityads.unity3d.com/help/advertising/configuring-campaigns#targeting)를 클릭하여 확인할 수 있습니다.
