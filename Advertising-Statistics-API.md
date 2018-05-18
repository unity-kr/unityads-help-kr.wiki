# 개요
주의 : 아래 문서는 현재 API 버전에 적용됩니다. 도메인의 기능은 변경될 수 있습니다.
통계 API는 HTTP 인터페이스로 광고주에게 사용자 획득에 대한 통계치 데이터를 CSV 포맷으로 보여줍니다.

# 권한 부여
유니티 애즈 통계 API를 사용하기 위해서는 API 키 토큰이 요구됩니다. 이 API 키토큰은 대시보드네서 왼쪽 메뉴에서 Settings 메뉴에서 확인 가능 합니다.
주의 : API 키는 특정 사용자(username)에 만들어집니다. 만약 이 사용자(username)이 organization에서 제거되면 이 API키는 자동으로 유효하지 않게 됩니다. 만약 API키를 제 3자 서비스와 연동하거나 다른 BI의 목적으로 사용할때 이 점을 유념부탁드립니다.

키 토큰은 두가지 방법으로 사용할 수 있습니다.

1. Get request URL에서 apikey 파라메터에 키토큰을 사용합니다. 예를들어
https://stats.unityads.unity3d.com/organizations/:organization_id/reports/acquisiti
ons?apikey=<token>

2. Authorization header의 Get request에서 이미 정해진 Bearer과 함께 키토큰을 사용 합니다. 예를들어
curl
https://stats.unityads.unity3d.com/organizations/:organization_id/reports/acquisiti
ons -H "Authorization: Bearer <token>"

# Get Request
다음 예제는 Get request를 만든다.
https://stats.unityads.unity3d.com/organizations/:organizationId/reports/acquisition
s?splitBy=campaignSet,country&fields=timestamp,campaignSet,country,clicks,install
s,spend&apikey=<token>

# 파라메터
다음 파라메터는 request data에서 기간과 범위를 정의해 줍니다.

|  필터 | 설명 | 예제 |
| ------------- | ------------- | ------------- |
|  Campaign set  | 콤마로 구분된 campaign set id  | campaignSets=[:campaign_set_id] | 
|  Campaign |  콤마로 구분된 campaign id |campaigns=[:campaign_id]|
|  Target game  | 콤마로 구분된 Target game  | targets=[:target_id] | 
|  Source game |  콤마로 구분된 Source game |sources=[:source_id]|
|  Ad type | 콤마로 구분된 Ad type  | adTypes=[(video)] adTypes=[(playable)] adTypes=[(graphic)] | 
|  Country |  콤마로 구분된 Country |countries=[:country_code]|
|  Store  | 콤마로 구분된 Store  | stores=[(apple)] stores=[(google)] stores=[(xiaomi)] | 
|  Platform |  콤마로 구분된 Platform |platforms=[(ios)] platforms=[(android)]|
|  OS version  | 콤마로 구분된 OS version  | osVersions=[:os_version] | 
|  Creative pack |  콤마로 구분된 Creative pack |campaigns=[:campaign_id]|
|  Campaign set  | 콤마로 구분된 Creative pack  | creativePack=[:creativePack_id] | 
