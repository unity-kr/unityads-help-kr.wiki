유니티 애즈에 CPI 캠페인을 진행하는 것을 돕기위해, 개발자에게 인스톨 트래킹 정보를 서버간 통합을 통해 보내드립니다.즉 유니티애즈 인스톨 트래킹을 하기 위해 앱을 특별히 업데이트 할 필요 없습니다. 이 문서는 제3자 인스톨 트래킹 서비스 혹은 귀사 자체의 서비스로 게임의 새로운 인스톨을 유니티에게 알리는 방법에 대해 가이드 합니다.

# Winner-only Transmission Install Tracking
만약 Appsflyer,Adjust,Tune,Kochava와 같은 외부 모바일 인스톨 트래킹 서비스를 사용하고 계시다면, 유니티애즈에 트래킹 url을 설정하여,사용하는 인스톨 트래킹 서비스에 view 혹은 click을 쉽게 알려줄 수 있습니다. 또한 인스톨 전환이 발생하면 유니티애즈에 알려주도록 사용하는 트래킹 서비스에 포스트백url을 설정하면 됩니다.

# 트래킹 URL
유니티 애즈 어드민 패널에서 캠페인용 Custom tracking url을 설정 할수 있습니다. 이 url은 사용하는 트래킹 서비스에 impression 혹은 click 시점에 user identification을 전달합니다. 트래킹 서비스에서는 이 정보를 사용하여 광고 네트워크 중에 인스톨에 기여한 네트워크에 알맞은 유저 정보와 함께 콜백을 보냅니다.

## Dynamic Custom Tracking URL Tokens
트래킹 url에서 하기 토큰을 사용할수 있습니다.

| Token         | 설명           |
| ------------- | ------------- |
| {ifa} (on iOS)  |iOS의 광고식별자(IDFA)의 오리지널 형태(대문자) : "33EB7AE0-2950-4A69-B290-88038EB4324D"  |
| {ifa} (on Android)  | google advertisement ID의 오리지널 형태(소문자) : "b7cd3f27-8064-44b6-b9f6-a7657a5f399d4" 안드로이드에서 과거에 사용되던 android id를 이로 대체 합니다. 이 교체 기간에는 이 두 광고 식별자가 모두 보내져야 합니다.  |
| {ifa_md5} (on iOS)	  | iOS의 광고식별자(IDFA)의 md5 hashed된 형태, 대문자에서 부터 hashed됩니다."DE7A778EA2B8D2BCA909A860EC705090"  |
| {ifa_md5} (on Android)  | google advertisement ID의 광고식별자(IDFA)의 md5 hashed된 형태, 소문자에서 부터 hashed됩니다."53E2A8B25482634D1EE14245330AF063"  |
| {android_id_md5}	  | 안드로이드 디바이스의 android id의 md5 hashed된 형태. 이는 google advertisement id{ifa}가 사용 불가할때(google play service가 설치되지 않은 안드로이드 디바이스)만 사용되어야 합니다. 오직 md5 hashed된 형태만 사용 가능 합니다. 예를들어 MD5 ("dc57ba135d7521d8") = "5e0572516f9657268ae0a7ef4f7a5bd1"   |
| {ip}  | 유저의 IP “123.123.123.123″ 이는 정보적인 목절으로만 사용되어야 합니다. 인스톨 트래킹에서 사용자를 구분하는 용도로 사용하면 안됩니다. |
| {country_code}  | 사용자의 국가 ISO 3166-1 alpha-2 에 따른 분류로 소문자 사용(주의 : gb는 영국입니다.)  |
| {campaign_id}  | 유니티애즈용 캠페인 아이디 예를들어 "546b9257365339e0031572bd"  |
| {campaign_name}  | 유니티애즈용 캠페인명  |
| {game_id} | 광고하는 게임의 유니티애즈의 게임 아이디 예를들어 "11004"  |
| {source_game_id} | 사용자가 광고를 본 유니티애즈 게임 예를들어 "11017"  |
| {os}  | 디바이스의 os 버전 예를들어 "9.2.1"(iOS), "4.4.0"(Android)  |
| {device_type}  | 디바이스 타입 예를들어 "iPad4,1", "motorola XT1254", "samsung SM-G900F"  |
| {creative_pack}	  | 소재명 예를들어 "Video Creatives Pack - EN - 15s"  |
| {language}  | 디바이스 언어 예를들어 "en-GB"  |
| {user_agent}  | 디바이스 user agent 예를들어 "Mozilla/5.0 (iPhone; CPU iPhone OS 9_3_5 like Mac OS X) AppleWebKit/601.1.46 (KHTML, like Gecko) Mobile/13G36" (iOS), "Mozilla/5.0 (Linux; Android 6.0.1; SM-G920V Build/MMB29K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/52.0.2743.98 Mobile Safari/537.36" (Android)  |
| {device_make}  | 디바이스 메이커 예를들어 "Apple" (iOS), "samsung" (Android)  |
| {device_model}  | 디바이스 모델 예를들어 "iPhone7,2" (iOS), "SM-G900F" (Android)  |
| {cpi}  | 달러 단위의 인스톨 단가 예를들어 2.85  |
| {video_orientation}	  | 소재영상이 보여진 디바이스의 오리엔테이션 : "portrait" or "landscape" 참고 : 이는 유니티 2.0이상 버전에서만 지원됨  |
| {screen_size}  | 안드로이드 디바이스만 지원됨. 대시보드에서 지원되는 스크린사이즈( small, normal, large or xlarge)에 기반한 스크린 사이즈를 리턴  |
| {screen_density}  | 안드로이드 디바이스만 지원됨. 대시보드에서 지원되는 화면 해당도(ldpi, mdpi, hdpi, xhdpi, xxhdpi, xxxhdpi)에 기반한 해상도를 리턴  |

## 중요사항
모든 트래킹 url은 하기 요구사항을 모두 만족해야 합니다. 만약 그렇지 않으면 트래킹이 정상동작 하지 않습니다.
 * URL과 모든 redirection은 HTTPS를 사용해야 합니다.
 * URL은 최소한 {ifa}를 포함해야 합니다.
 * HTTP Redirection은 HTML/Javascript가 아닌 HTTP 3XX code를 통해 이루어져야 합니다. 
 * URL은 Appstore 혹은 google play 로 Redirect되지 않습니다.
만약 HTTPS를 지원하지 않는 트래킹 서비스를 사용중이시라면 adops@unity3d.com 로 연락 부탁드립니다.

예를들어 Appsflyer tracking url : 
https://app.appsflyer.com/id1063631875?idfa={ifa}&c={campaign_name}&af_sub2={source_game_id}&redirect=false
은 다음과 같이 보내집니다.
https://app.appsflyer.com/id1063631875?idfa=9C528B70-E96D-4590-8766-2A40ED2B3573&c=Unity_Android_USA_Target&af_sub2=33333&redirect=false

## Impression 혹은 click에 대한 서버의 응답
트래킹 url은 impression(사용자가 광고를 보았을때) 혹은 click(비디오가 끝난후 사용자가 다운로드 버튼을 눌렀을때)시점에 보내질수 있습니다.
이 두 경우 모두 url은 앱스토어 혹은 구글 플레이스토어로 리다이렉트되면 안되면 HTTP 200 OK로 응답해야 합니다. Unity ads sdk가 사용자를 스토어 페이즈로 직접 보내 현재 진행중인 게임에서 나가는것을 방지 합니다.

# Postback URL Request
사용자가 인스톨을 하였을때 보냅니다. 즉 Postback url을 통해 캠페인의 새로운 인스톨을 알립니다. HTTP Get request를 통해 인스톨은 레포트 됩니다.
iOS용 url은
https://postback.unityads.unity3d.com/games/[GAME_ID]/install?advertisingTrackingId=[YOUR_MACRO_FOR_IDFA]
android용 url은
https://postback.unityads.unity3d.com/games/[GAME_ID]/install?advertisingTrackingId=[YOUR_MACRO_FOR_GOOGLE_AD_ID]
여기에서 GAME_ID는 해당앱의 Unity ads game id입니다. 이 값은 유니티애즈 대시보드에서 찾으실수 있습니다. Aquire 메뉴 아래 캠페인을 선택하면 게임리스트를 찾을수 있습니다. iTunesID 혹은 google play id를 이 unityads game id에 사용하면 안됩니다.
### 주의 : 기존 사용자는 postback.unityads.unity3d.com 도메인과 함께 impact.applifier.com 도메인을 사용 할수 있습니다. 하지만 새로운 것으로 이동하는 것을 추천 드립니다.

## Postback URL Parameters
Postback url에 포함할수 있는 식별자는 다음과 같습니다. 지원되는 파라메터는 다음과 같습니다.



