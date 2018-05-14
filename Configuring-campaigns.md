# 개요
이 문서에서는 캠페인의 각각의 셋팅에 대해 종합적으로 알아보겠습니다. 캠페인은 대시보드를 통해 접근 가능 합니다.

# 소재
소재는 캠페인의 내용입니다. 이제 하나의 캠페인에 하나 이상의 소재를 사용 할 수 있습니다. 즉, 이는 하나의 캠페인 추가적인 소재를 사용하기 위해서 여러개의 캠페인을 생성할 필요가 없다는 뜻 입니다. 또한 동일한 앱을 대상으로 하는한 여러개의 캠페인에서 동일한 소재를 사용 할수 있습니다.
주의 : 하나의 캠페인이 여러개의 소재를 갖고 있다면, 알고리즘이 각각의 사용자에게 보여줄 가장 알맞은 소재를 결정합니다.

## 새로운 소재 추가하기
캠페인 페이지에서 Creative packs 세션에서, Create(혹은 아직 소재가 하나도 존재 하지 않는다면 Create Creative packs)을 선택해주세요
![](https://github.com/Applifier/unity-ads/wiki/advertising/NewCreatives.png)

소재를 셋팅하기 위해서 하기 목록이 나옵니다.
1. Creative pack name : 소재의 제목 입니다.
2. End cards : 광고 마지막에 사용자에게 보여주는 화면으로 광고한 상품을 다운로드 받으라는 행동을 하게끔 합니다. 디바이스의 방향이 다를수 있기 때문에 가로방향과 세로방향의 End cards 모두 요청 됩니다.
3. Videos : 앱을 마케팅 하기 위한 비디오 소재 입니다. 오직 하나의 비디오만 요청 되기때문에, 각각 방향의 비디오를 모두 올리는 것이 최적화에 더 좋습니다. 만약 두 방향의 소재가 모두 있다면, 유니티 알고리즘이 보여주기에 알맞은 방향으로 선택합니다.

하기의 Creative asset specs 를 봐주세요.
![](https://github.com/Applifier/unity-ads/wiki/advertising/CreativeSpecs.png)

다 끝나셨으면 Create를 선택해주세요. 이제 새로운 캠페인이 캠페인의 Creative packs 리스트에 Processing 상태로 나타납니다.
이 상태는 소재가 moderation 과정에 있다는 것을 의미 합니다. (Moderation을 아래에서 봐주세요). 캠페인에 어떤 소재를 포함할지를 선택하여 Assign을 선택헤주세요. 아래방향 화살표를 선택하면 소재의 자세한 사항을 확인 할수 있습니다.
![](https://github.com/Applifier/unity-ads/wiki/advertising/AssignCreatives.png)

원하시는 만큼 소재를 선택 한 후, save 를 선택해주세요.

## 소재 스펙
### End cards
* JPG 혹은 PNG 포맷
* 가로방향은 800*600(4:3) 픽셀 해상도, 세로방향은 600*800(3:4) 픽셀 해상도
* (Apple 만) 애플의 요구사항에 따라, ios용 비디오용 end card에는 애플 스토어의 로고 만을 표시 할 것을 추천 드립니다.
자세한 사항은 [Apple marketing guidelines](https://developer.apple.com/app-store/marketing/guidelines/#badges)를 확인해주세요.

### Videos
* 30초 이하
* H.264-encoded MOV, MP4, 혹은 AVI 포맷
* 가로방향은 16:9 픽셀 비율, 세로방행은 9:16 픽셀 비율
* 추천하는 파일 사이즈는 10MB 입니다. 최대 파일 사이즈는 100MB 입니다. 비디오는 알맞게 다시 인코딩 됩니다. 최종적으로 사용자에게 보여질 비디오는 사용자의 네트워크 속도와 캐시 셋팅에 따라 최적화 됩니다.
* (Apple 만) 애플의 요구사항에 따라, 애플 스토어의 로고 만을 표시 할 것을 추천 드립니다.
자세한 사항은 [Apple marketing guidelines](https://developer.apple.com/app-store/marketing/guidelines/#badges)를 확인해주세요.

## Moderation
모든 새로운 소재는 실제 캠페인으로 라이브 되기 전에 moderation 프로세스를 거치게 됩니다. 캠페인에 연관된 새로운 소재가 최초로 라이브 되기전에 이러한 리뷰 과정은 자동적으로 시행되게 됩니다. 광고주가 이에 대해 추가적으로 하실 일은 없습니다.
주의 : 캠페인이 라이브 되기 위해서는 최소한 하나의 승인된 소재가 필요 합니다. 만약 라이브 중인 캠페인에 승인된 소재와 대기중인 소재가 모두 있다면, 대기중인 소재가 승인이 되게 되면, 자동으로 이 소재 역시 진행되게 됩니다.

# Bids
Unity Ads는 비딩 플랫폼 입니다. 캠페인의 노출은 eCPM(effective cost per thousand impressions)에 따라 결정 되는데, 이는 CVR(video conversion rate from impression to install)과 CPI(cost per install)에 따라 결정됩니다. 
eCPM이 높을수록 더 많은 노출이 되게 됩니다.

## 새로운 bids 추가 하기
새로운 bid를 추가하기 위해서는 Bids로 스크롤 내리신 후 ADD를 선택해주세요
![](https://github.com/Applifier/unity-ads/wiki/advertising/NewBid.png)

국가를 선택하기 위해 Search tool을 사용 하거나 혹은 드랍다운 리스트에서 대륙리스트를 확장하여 각 대륙의 국가별 bids를 상세화 할 수 있습니다.
대륙을 선택하게 되면 해당 대륙의 각 국가별 기본 bids 값이 추가되게 됩니다.(필요하신 경우 bids를 수정 하거나 선택을 제외 할 수 있습니다)

주의 : 각 지역별 평균 단가를 이용하여 기본 가격을 제공합니다. 각 앱의 타입, 마켓팅 전략, 필요에 따라 이를 적절히 수정하시면 됩니다.
![](https://github.com/Applifier/unity-ads/wiki/advertising/CountryBidSelect.png)

## bids 수정하기
기존의 bid를 수정 하기 위해서는 Edit를 선택하고 그 후 수정할 bids를 선택해주세요
![](https://github.com/Applifier/unity-ads/wiki/advertising/EditBid.png)

bid 가격에 마우스를 가져다 대면 edit 아이콘이 나오게 됩니다.(아래 이미지를 확인해주세요) edit icon을 선택 하여 수동으로 새로운 가격을 넣을 수 있습니다.
![](https://github.com/Applifier/unity-ads/wiki/advertising/SelectBid.png)

국가 혹은 대륙을 선택하여 대량 수정을 할 수 있습니다. Incresae by Percentage를 선택하여 드랍다운 리스트에서 하기 옵션 중에서 선택해주세요.
* Increase By Percentage : 선택한 모든 bids를 입력한 % 만큼 증가합니다 (예를들어, 25%를 입력하면 $4 bid는 $5 달러가 됩니다)
* Decrease By Percentage : 선택한 모든 bids를 입력한 % 만큼 감소합니다 (예를들어, 25%를 입력하면 $4 bid는 $3 달러가 됩니다)
* Increase By Value : 선택한 모든 bids를 입력한 금액 만큼 증가합니다 (예를들어, 1을 입력하면 $4 bid는 $5 달러가 됩니다)
* Decrease By Value : 선택한 모든 bids를 입력한 금액 만큼 증가합니다 (예를들어, 1을 입력하면 $4 bid는 $3 달러가 됩니다)
* Change To Value : 선택한 모든 bids를 입력한 금액으로 변경합니다. (예를들어, 1을 입력하면 $4 bid는 $1 달러가 됩니다)

원하시는 새로운 깂을 입력하고 Apply를 선택하시면 모든 선택된 bids에 적용되게 됩니다.
![](https://github.com/Applifier/unity-ads/wiki/advertising/BulkBidEdit.png)

그리고 Save를 누르면 변경이 모두 적용됩니다

## Bids 삭제 하기
이미 존재하는 bid를 삭제하기 위해서는 DELETE를 선택 한 후 그리고 삭제할 bid를 선택합니다. Search 기능을 사용하여 나라별 혹은 대륙별로 bid를 선택 할 수 있습니다.
![](https://github.com/Applifier/unity-ads/wiki/advertising/DeleteBid.png)

이에 영향 받는 bid는 줄이 그어지게 됩니다. 이를 확인하시고 DELETE를 선택해주세요.
![](https://github.com/Applifier/unity-ads/wiki/advertising/DeleteBidSelect.png)

# 캠페인 세부 사항
캠페인 명과 Bid Type을 수정 할 수 있습니다. 현재 지원되는 bid type은 CPI(Cost per install)만 지원 됩니다.

## Budgets
캠페인 Budget은 마케팅으로 캠페인이 얼만큼을 소비 할수 있는지를 결정 합니다. 기본값은 제한이 없습니다. 만약 budget에 제한을 두고 싶다면,edit icon 을 선택하고 그리고 Limit campaign budget을 선택해주세요. 기존에 존재 하는 budget을 선택하거나 새로운 budget을 생성할 수 있습니다.

### 새로운 Budget 생성하기
Choose budget 드랍다운을 선택한 후 Add Budget을 선택해주세요.
![](https://github.com/Applifier/unity-ads/wiki/advertising/NewBudget.png)
다음으로 Budget name과 전체 Budget limit를 입력해주세요. 만약 일별 budget 제한을 두고 싶다면, Limit daily budget을 체크 하고 원하는 금액을 입력합니다.

### Budget 수정하기
edit icon을 선택하고 Choose budget 드라바운에서 수정하고자 하는 budget을 선택합니다. Edit budget을 선택하면 budget editing interface가 나타납니다.
![](https://github.com/Applifier/unity-ads/wiki/advertising/EditBudgetDetails.png)
Increase budget by 혹은 Decrease budget by를 선택하여 증감할 금액을 입력해주세요. 금액을 입력하게 되면 남아 있는 budget 결과가 나타나게 됩니다. Save budget을 선택하여 변경사항을 저장 합니다.
주의 : 하나의 budget을 여러개의 캠페인을 진행할수 있기 때문에, 변경사항은 다른 캠페인에 역시 영향을 미칠수 있다는 것을 기억해야 합니다.

## 스케줄링
캠페인이 시작 혹은 종료할 특정날을 지정할때 사용합니다. 모든 날짜는 UTC 자정을 기준으로 적용됩니다.

### 시작일 지정하기
캠페인 시작일을 지정할수 있습니다. 기본값으로 현재 날짜로 셋팅 됩니다. edit 아이콘을 선택하여 특정날짜로 변경 할수 있습니다.
주의 : 날짜에 관계 없이 캠페인을 진행하기 위해서는 필수사항을 모두 셋팅해야 진행 가능 합니다.

### 종료일 지정하기
캠페인 종료일을 지정할수 있습니다. 기본값으로 Not set으로 셋팅 됩니다.(캠페인이 무제한 진행되거나 혹은 budget을 모두 사용하거나 혹은 정지하였을때까지 입니다) edit 아이콘을 선택하여 특정날짜로 변경 할수 있습니다.
![](https://github.com/Applifier/unity-ads/wiki/advertising/Scheduling.png)

## 타겟팅
디바이스를 타겟팅 하기 위해서 이 세션을 읽어주세요. 특정사항에 맞는 유저만에게 bid 할수 있습니다.

### 인터넷 연결 상태
edit 아이콘을 선택하고 원하시는 모든 옵션을 선택해주세요(wifi 혹은 celluar). 캠페인을 좀 더 많이 보여주기 위해서 두개 모두를 활성화 할것을 추천 합니다. 그후 변경 사항을 저장하기 위해 save를 선택 합니다.

### OS
edit 아이콘을 선택하고 최소 OS 버전과 최대 OS 버전을 드랍다운 리스트에서 선택 할수 있습니다.
(주의 사항 : 앱 스토어의 플랫폼에 따라 os 버전을 선택 할수 있게 됩니다.) 그후 변경 사항을 저장하기 위해 save를 선택 합니다.
![](https://github.com/Applifier/unity-ads/wiki/advertising/OSTargeting.png)

### 디바이스(Apple 만 적용 가능)
edit 아이콘을 선택하고 보여줄 iOS 디바이스를 모두 선택 합니다.그 후 변경 사항을 저장하기 위해 save를 선택 합니다.

### Screen size(Google 만 적용)
edit 아이콘을 선택하고 옵션을 선택해주세요.
* small (최소 426 x 320 pixels)
* normal (최소 470 x 320 pixels)
* large (최소 640 x 480 pixels)
* xlarge (최소 960 x 720 pixels)
그 후 변경 사항을 저장하기 위해 save를 선택 합니다.

### Screen Density(Google 만 적용)
edit 아이콘을 선택하고 옵션을 선택해주세요.
* Ldpi (120dpi)
* mdpi (160dpi)
* hdpi (240dpi)
* xhdpi (320dpi)
* xxhdpi (480dpi)
* xxxhdpi (640dpi)
그 후 변경 사항을 저장하기 위해 save를 선택 합니다.

## 트래킹 링크
impression을 트래킹 하기위한 URL을 넣어주세요. 유저가 캠페인과 상호 작용을 할때 이 url을 통해 performance tracking을 할 수 있습니다.

### Start
광고가 시작하는 시점에 이 이벤트가 보내집니다.

### View
광고가 종료하는 시점에 이 이벤트가 보내집니다.

### Click
사용자가 다운로드 버튼을 클릭하였을때 이 이벤트가 보내집니다.
주의 : Click tracking 링크는 반드시 필요합니다. 하지만 좀 더 높은 전환율을 위해 Start 혹은 View에 impression tracking link를 사용 할 것을 추천 드립니다.

좀 더 자세한 설명은 Server-to-server install tracking 를 참고해주세요.