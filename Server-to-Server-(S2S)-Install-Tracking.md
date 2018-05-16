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
| {android_id_md5}	  | 안드로이드 디바이스의 android id의 md5 hashed된 형태. 이는 google advertisement id{ifa}가 사용 불가할때(google play service가 설치되지 않은 안드로이드 디바이스)만 사용되어야 합니다. 오직 md5 hashed된 형태만 사용 가능 합니다. 
예를들어 MD5 ("dc57ba135d7521d8") = "5e0572516f9657268ae0a7ef4f7a5bd1"   |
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
