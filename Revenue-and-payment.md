# 수익 및 지급
# 수익 얻기
Unity Ads는 게임에서 유료 광고를 표시하여 수익을 창출합니다. 게임에서 더 많은 트래픽과 [노출](https://unityads.unity3d.com/help/resources/statistics#terminology)(#개요)이 발생할수록 더 많은 수익을 얻을 수 있습니다.

Unity Ads는 다양한 빌링 포인트(예: 시청 완료, 클릭 또는 설치)로 여러 캠페인 유형을 지원하며 항상 수익이 가장 높은 캠페인을 선택하여 사용자에게 보여줍니다. 

## 수익화 요소
Unity Ads의 평균 [eCPM](https://en.wikipedia.org/wiki/Cost_per_mille)은 플랫폼과 지역, 플레이어 인구 통계 특성, 게임 내 플레이스먼트 등 여러 요소에 좌우됩니다. 가장 큰 요소는 게임을 즐기는 플레이어의 수입니다. 광고 수익화 [**베스트 프랙티스 가이드**](https://unityads.unity3d.com/help/resources/best-practices)에서 전략적 구현을 통해 수익을 최대화할 수 있는 권고 사항을 확인해 보시기 바랍니다.

## 수익 분석
[광고 수익화 Developer Dashboard](https://operate.dashboard.unity3d.com/)에서는 광고 수익화 통계를 볼 수 있습니다. 수익이 $0.00으로 표시되어도 기다려 볼 필요가 있습니다. 동영상은 시작될 때마다 노출을 발생시킵니다. 그러나 유니티의 타게팅 알고리즘이 사용자의 질을 판단하고 일관된 수익을 표시하려면 5000회 가량의 노출이 필요할 수 있습니다. 

Developer Dashboard를 사용하여 수익 메트릭스를 분석하는 자세한 내용은 [**수익화 전략**](https://unityads.unity3d.com/help/resources/statistics) 참고 문서를 참조하세요.

# 지급
## 자동 결제
이제 퍼블리셔들은 Unity Ads 소득을 매달 자동 결제로 지급받을 수 있습니다. 이 문서에서는 여러분의 조직에서 자동 결제를 구성하는 단계별 가이드를 제공합니다. 시작하려면, 먼저 [Unity ID](https://id.unity.com/) 포털에 로그인해야 합니다.

**참고**: Unity Ads는 현재 USD 결제만을 지원합니다.

### 결제 프로필
수익을 지급받으려면 결제 프로필을 구성해야 합니다. 결제 프로필은 조직과 연계됩니다. 조직의 프로필은 서비스당 하나이므로 Unity Ads의 수익에도 하나의 프로필만을 생성할 수 있습니다.

**참고**: 조직의 **Owner**(소유자)만이 결제 프로필을 보거나 생성하거나 업데이트할 수 있습니다. 조직과 역할에 대한 자세한 내용은 [**조직 관리**](https://docs.unity3d.com/2018.1/Documentation/Manual/OrgsManagingyourOrganization.html) 참고 문서의 **구성원 및 그룹** 섹션을 참조하세요.

원하는 조직의 결제 프로필 인터페이스로 이동하려면 다음을 따르십시오.

1.	[Unity ID](https://id.unity.com/) 포털에 로그인합니다.
2.	왼쪽 내비게이션에서 **Organizations**(조직)를 선택합니다.
3.	목록에서 원하는 조직을 선택합니다. 참고로 이 목록에서 조직 내 역할을 확인할 수 있습니다. 이때 본인이 조직의 **Owner** 자격인지 확인하십시오.

    **중요**: 올바른 조직을 선택했는지, 특히 다수의 조직에 대해 소유자 권한이 있는지 확인하십시오. 이 과정이 제대로 이루어지지 않으면 결제를 받지 못할 수 있습니다.
4.	왼쪽 내비게이션 하위 메뉴에서 Payout Profile(결제 프로필)을 선택합니다.

#### 결제 프로필 생성
조직의 **Payout Profile**(결제 프로필) 페이지에서 **+ Add profile**(+ 프로필 추가)를 클릭하면 새 프로필을 생성할 수 있습니다. 

![](https://github.com/Applifier/unity-ads/wiki/resources/PayoutProfile.png)
 
#### SMS 2단계 인증(TFA)
결제 프로필을 편집하려면 SMS 기반의 [TFA]()를 활성화해야 합니다. 아직 조직에 이 기능이 활성화되어 있지 않다면 대시보드에서 대화창을 띄워 즉시 설정할 수 있도록 도와줄 것입니다. 이미 SMS TFA를 설정했다면 아래 [프로필 정보]() 섹션으로 건너뛸 수 있습니다.

![](https://github.com/Applifier/unity-ads/wiki/resources/TFA.png)
 
1.	먼저, **Activate TFA**(TFA 활성화) > **Start setup**(설정 시작)을 클릭해 시작합니다. 
2.	Unity Developer Network(UDN) 비밀번호를 확인하고 **Next**(다음)를 클릭합니다.
3.	SMS 메시지를 받을 수 있는 유효 전화번호를 입력하고 **Next**를 클릭합니다.
4.	지정된 전화번호로 6자리 코드가 포함된 SMS가 전송될 것입니다. TFA를 시작할 수 있도록 60초 내에 대시보드에 코드를 입력합니다.

이 단계를 완료하면 대시보드의 결제 프로필 섹션으로 돌아간 다음(**Organizations** > 조직 선택 > **Payout Profile**, **+ Add profile**을 선택합니다. TFA 선택을 완료하고 다음 단계로 진행합니다.

#### 프로필 정보 완성
**Create Payout Profile**(결제 프로필 생성) 페이지에서, 다음 요구 정보를 입력합니다.

-	**Country**(국가) 및 **Region**(지역)
-	**Payment recipient**(결제 수령인) (**Company**(회사) 또는 **Private individual**(개인). 참고로 프로필을 생성한 후에는 변경할 수 없습니다!)
-	(회사만 해당)**Company Name**(회사명)
-	(회사만 해당)**EU VAT**([유럽연합 부가가치세 납세자 ID](https://en.wikipedia.org/wiki/European_Union_value_added_tax)), 이 필드는 선택 사항이지만 EU VAT에 등록된 회사의 경우 ID 제공이 필수입니다) 

**참고**: 핀란드의 퍼블리셔는 EU VAT 회사로 등록해야 합니다. 또한 수익을 지급받으려면 선지급 등록([ennakkoperintärekisteri](https://fi.wikipedia.org/wiki/Ennakkoperint%C3%A4rekisteri))이 필요합니다.

-	(회사만 해당)**Contact Person**(연락 담당자) 및 연락 **Email** 주소
-	(개인만 해당)**Full Name**(성명) 및 연락 **Email** 주소
-	**주소**
-	**우편번호**
-	**도시**

프로필을 생성하려면 **Create**(생성)를 클릭하십시오.

![](https://github.com/Applifier/unity-ads/wiki/resources/PayoutProfileInfo.png)
 
이제 프로필 정보가 저장되었습니다. **Edit**(편집)(펜 아이콘) 버튼을 눌러서 언제든 내용을 편집할 수 있습니다.

#### 결제 방법 추가
유니티는 Paypal과 계좌 이체(현재 미국 내의 국내 이체만 가능)를 지원합니다. 결제 방법을 추가하려면 **Payout Profile** 페이지에서 **Payout Method**(결제 방법) 섹션으로 이동한 다음 **Edit** 또는 **+ Add payout method**(+ 결제 방법 추가) 버튼을 클릭하십시오. 

![](https://github.com/Applifier/unity-ads/wiki/resources/PayoutMethod.png)
 
**Add Payout Method** 페이지에서 **Payout Method**(결제 방법) 드롭다운 메뉴의 옵션을 선택하십시오.

![](https://github.com/Applifier/unity-ads/wiki/resources/SelectPayoutMethod.png)
 
-	**Hold my payments**(지급 보류)를 선택하면 다음 알림 때까지 결제를 보류할 수 있습니다. 이 필드를 다른 두 가지 방법 중 하나로 업데이트하면 Unity는 총 누적 수익이 지정 [최소 결제 금액](https://unityads.unity3d.com/help/resources/revenue-and-payment#minimum-payout-amount-and-fulfillment)에 이를 때 결제를 진행합니다. 
-	계좌를 지정하여 직접 입금하려면 **Bank transfer**(계좌 이체)를 설정하십시오(아래 **계좌 이체** 섹션 참조). 
-	Paypal 계정으로 직접 지급받고자 하는 경우 **Paypal**을 선택하십시오(아래 **Paypal** 섹션 참조).

#### 계좌 이체
수익금을 지급받을 계좌에 관해서는 은행 세부 정보를 제공해야 합니다. 드롭다운에서 **Bank transfer**를 선택한 다음 **Add bank transfer details**(계좌 이체 세부 정보 추가) 버튼을 클릭하십시오. 

잠시 대시보드에서 이동하여 유니티의 안전한 파트너사인 [Worldpay](https://www.worldpay.com/)를 통해서 은행 정보가 처리될 것입니다. 

![](https://github.com/Applifier/unity-ads/wiki/resources/Worldpay.png)
 
은행의 소재 국가에 따라 이체 유형(국내 또는 해외)과 Worldpay가 요청하는 정보의 유형이 달라집니다. 

![](https://github.com/Applifier/unity-ads/wiki/resources/WorldPayInfo.png)
 
Worldpay 양식의 작성이 완료되면 **Add Payout Method** 페이지로 돌아옵니다. 

**참고**: 계좌 이체 시 유니티는 미국에서 EUR1.5, 그리고 다른 모든 국가에서 EUR7.5의 이체 수수료를 공제합니다. 중간 및 수령 은행이 추가로 수수료를 부과할 수도 있습니다. USD가 아닌 통화로 결제받기를 원한다면 환전 수수료가 발생합니다. 

#### PayPal
PayPal 예치를 설정하려면 최소 결제 금액(아래 섹션 참조) 및 등록된 PayPal 이메일 주소만 제공하면 됩니다.

**참고**: PayPal을 통해 지급되는 수익금이 USD20,000에 이를 때마다 유니티는 2%의 이체 수수료(최대 유럽연합 국가의 경우 USD14, 유럽연합 외 지역에서는 USD90)를 공제합니다.

#### 최소 결제 금액 및 처리
지급받고자 하는 최소 누적 수익액을 설정하십시오. 유니티는 60일 주기로 매월 말에 수익금 지급을 처리합니다. 즉, 각 지급 기간 이후 60일 이내에 모든 미지급 잔액을 완전하게 지급받을 수 있는 것입니다. 단, 수익금 지급은 수익액이 최소 결제 금액에 도달하거나 이를 초과한 경우에 한해 이루어집니다. 

예를 들어 최소 지급액이 $100이고 3월에 $200의 수익이 발생했다면 해당 기간($200)의 총 수익액은 5월 말 이내에 모두 지급됩니다. 

같은 상황에서 3월에 $50의 수익이 발생했고 4월에 $50의 수익이 발생했다면 이때 누적 잔액이 최소 지급액을 충족하게 되어 6월 말 이내에 지급이 이루어집니다. 

#### 설정 최종 확인
결제 방법 및 최소 금액 지정을 완료했다면 **Create** 버튼을 눌러서 선택 사항을 저장하십시오.

### 세금 정보
#### 검증
유니티는 과세 당국의 요구에 따라 세금을 원천 징수하기 위해(해당하는 경우) 관련 세금 정보를 수집해야 합니다. 세금 정보를 확인하려면 **Payout Profile** 페이지의 **Payout Tax info**(결제 세금 정보) 섹션으로 이동한 다음 **Create** 버튼을 클릭하십시오. 

![](https://github.com/Applifier/unity-ads/wiki/resources/TaxInfo.png)
 
이 경우, 잠시 대시보드에서 벗어나 세금 신고서에 다음 정보를 작성하게 됩니다. 

-	기본 신상 정보 
-	문서 보고 정보를 받기 위한 동의 
-	전반적인 납세 상태
-	전자 서명 및 사용 동의

작성을 마치면 **Exit interview**(신고 종료)를 클릭하십시오. 이제 다시 **Payout Profile** 페이지로 돌아옵니다. 몇 분 후 **Payout Tax info** 섹션이 업데이트됩니다. 업데이트가 완료되면 **Tax status**(납세 상태)가 **Validated**(검증 완료)로 변경됩니다.

#### 개인 자격으로 지급 요청
유니티는 회사가 아닌 개인에게 지급을 처리할 수 있습니다. 개인으로 등록하려면 회사 이름 대신 개인의 법적 성명을 입력하면 됩니다. 참고로 이 이름은 해당 개인의 Unity 조직 소유자의 이름과 일치해야 합니다.

일반적으로 회사나 유사 단체에 제공되는 지급액에서는 세금이 공제되지 않습니다. 그러나 개인에게 제공되는 지급액은 소속 국가와 핀란드 간의 조세 협정이 적용됩니다. 이러한 협약은 이중 과세가 발생할 여지를 줄이고 개인 과세 규정의 가이드라인을 수립하기 위한 것입니다. 광고 세금은 보통 0~15%이지만 일부 국가에서는 이보다 높을 수 있습니다. 자세한 지침은 관할 세무서에 문의해 보세요.

유니티는 지급액에서 세금을 공제하지 않습니다. 수익에서 발생하는 세금을 처리하는 것은 사용자의 책임입니다.

#### 부가가치세(VAT) 번호
유럽연합(EU)은 회원국에게 [VAT](https://en.wikipedia.org/wiki/VAT_identification_number) 번호를 사용할 것을 요구하고 있습니다. 각 국가의 국내법에서는 언제 VAT 번호를 신청해야 하는지 규정하고 있습니다. VAT가 없다면 해당 인보이스 필드에 “No VAT(VAT 없음)” 또는 “None(없음)”이라고 기재하십시오.

### 결제 내역
언제든지 Unity Ads 결제 기록을 확인할 수 있습니다.

1.	[Unity ID](https://id.unity.com/) 포털에 로그인합니다.
2.	왼쪽 내비게이션에서 **Organizations**(조직)를 선택합니다.
3.	목록에서 원하는 조직을 선택합니다.
4.	왼쪽 내비게이션 하위 메뉴에서 **Transaction History**(거래 내역)를 선택합니다.
5.	**Payouts**(결제) 탭을 선택합니다.
6.	내역을 조회하고 싶은 기간을 선택한 다음 **Apply**(적용) 버튼을 클릭하면 인보이스 목록을 볼 수 있습니다.

### 프로필, 결제 방법 또는 세금 정보 변경
**Payout Profile** 페이지에서 언제든지 정보를 편집할 수 있습니다.

-	**Payout Profile** 섹션에서, **Edit** 버튼을 클릭합니다. 참고로, 수령인 유형은 변경할 수 없습니다.
-	**Payout Method** 섹션에서, **Edit** 버튼을 클릭합니다.
-	**Payout Tax**(결제 세금) 섹션에서, **Update**(업데이트) 버튼을 클릭합니다.

**참고**: 변경 사항은 당월의 결제에 적용되지 않을 수 있습니다. 변경 사항을 즉시 적용해야 하거나 자동 결제 가입에 관한 일반적인 문제가 있는 경우 [Unity Ads 지원 팀에 문의](mailto:unityads-support@unity3d.com)해 주세요.
