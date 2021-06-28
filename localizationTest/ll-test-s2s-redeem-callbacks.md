/*
제목: 서버 간 보상 지급 콜백  
종류: 10
*/

![S2S 콜백 설명](https://github.com/Applifier/unity-ads/wiki/resources/s2sIllustration.png)

유저가 광고를 시청하면 지정한 서버에 서버 간 보상 지급 콜백이 전송됩니다. 이 콜백을 이용하여 플레이어에게 가상 재화를 보상으로 지급할 수 있으며, 치팅을 감지 및 방지하는 등의 기능으로도 활용 가능합니다.

참고: 기본값으로, 서버 간 보상 지급 콜백은 이용할 수 없는 상태로 설정됩니다. 게임에 서버 간 보상 지급 콜백을 활성화하려면 [Unity 지원 팀에 문의](mailto:unityads-support@unity3d.com)해 주세요. 메시지에 게임 ID와 해당 콜백 URL을 넣어서 보내주시기 바랍니다. 그러면 Unity에서 콜백에 사용된 Secret 해시를 보내드립니다.

플레이어가 동영상 시청을 완료하면 Unity Ads 서버는 Signed 콜백을 지정 URL로 전송합니다. 유저가 게임으로 복귀하기 전에 보상 주기를 완료해야 하기 때문에, 이 과정은 동영상이 실제 종료되기 전에 이루어집니다. 광고 시청이 완료된 후에 보상 알림을 표시하세요. 이는 동영상이 실제로 종료될 때까지 유저에게 혼란을 주지 않기 위해서입니다.

트래픽에 따라, 콜백이 도착하기까지 약간의 시간이 걸릴 수 있습니다. 원활한 게임플레이를 보장하려면 플레이어에게 즉각적으로 보상을 제공하고 서버 간 콜백으로 온전성 검사를 수행하여 치팅을 방지해야 합니다.

서버 간 콜백을 사용하려면 광고를 표시하기 전에 서버 ID(sid)를 설정해야 합니다.

Unity 예시:

```
UnityEngine 사용;
System.Collections 사용;
UnityEngine.Advertisements 사용;

public class UnityAdsManager : MonoBehaviour
{
    public string gameId;
    public string placement = "rewardedVideo"

    // Advertisement.IsReady == true일 때 이 함수를 호출합니다.
    public void ShowAd() {

        ShowOptions options = new ShowOptions();

        // 서버 ID 설정
        options.gamerSid = "your-side-id";

        Advertisement.Show(placementID, options);
    }
}
```

네이티브 Unity Ads SDK에서는 이 과정이 ```PlayerMetaData``` API 클래스를 통해 진행됩니다.

Android 예시:
```
    if(UnityAds.isReady()) {
            PlayerMetaData playerMetaData = new PlayerMetaData(context);
            playerMetaData.setServerId("example");
            playerMetaData.commit();

            UnityAds.show(activity);
        }
```

iOS 예시:

```
    if([UnityAds isReady]) {
            id playerMetaData = [[UADSPlayerMetaData alloc] init];
            [playerMetaData setServerId:@"example"];
            [playerMetaData commit];

            [UnityAds show:self];
        }
```

#### 콜백 출처
콜백은 [https://static.applifier.com/public_ips.json](https://static.applifier.com/public_ips.json)에 기재된 IP 주소/네트워크에서 발생합니다. 이 목록은 매월 초에 업데이트됩니다. 퍼블리셔는 여기에 기재되지 않은 출처로부터 발생하는 모든 콜백을 안전하게 차단하거나 무시할 수 있습니다.

####콜백 URL 포맷
다음 형식의 URL에 대한 HTTP/1.1 ```GET``` 요청입니다.
>
> [CALLBACK_URL][SEPARATOR1]sid=[SID][SEPARATOR]oid=[OID][SEPARATOR]hmac=[SIGNATURE]
>

여기에서 파라미터와 콘텐츠는 다음과 같이 설명할 수 있습니다.

|파라미터|Content|
|---------|-------|
|CALLBACK_URL|콜백의 base URL이며 예를 들면 다음과 같습니다: `https://developer.example.com/award.php?productid=1234`. 이를 설정하려면 unityads-support@unity3d.com으로 문의하세요. |
|SEPARATOR1|`&` 또는 `?`: 아직 URL에 `?`가 존재하지 않으면, `?`가 사용되고 그렇지 않은 경우 `&`가 사용됩니다.|
|SID|유저 ID 또는 엔드포인트에 전송할 모든 커스텀 데이터입니다. 위 예시는 다양한 플랫폼에서의 서버 ID 설정을 설명한 것입니다. 예시: `1234567890`|
|SEPARATOR|`&`|
|OID|Unity Ads 서버에서 생성된 고유한 Offer ID입니다. 예: `0987654321`|
|SEPARATOR|`&`|
|SIGNATURE|아래 설명대로 파라미터 문자열의 HDMAC-MD5 해시입니다. 예: `106ed4300f91145aff6378a355fced73`|

예:
https://developer.example.com/award.php?productid=1234&sid=1234567890&oid=0987654321&hmac=106ed4300f91145aff6378a355fced73

### 콜백 URL 서명
콜백 URL 요청에는 URL 파라미터에 서명(Signature)이 첨부됩니다. 서명은 hmac를 제외하고 모든 URL 파라미터를 쉼표 구분한 알파벳순 key=value 형식으로 연결하여 만들어진 파라미터 문자열의 HDMAC-MD5 해시입니다.

예를 들어 `https://developer.example.com/award.php?productid=1234&sid=1234567890&oid=0987654321`의 SID 및 OID가 있는 콜백 URL은 Secret 해시 키(Unity 지원 팀의 엔지니어가 콜백을 활성화할 때 Secret 해시를 받을 수 있음)인 '`xyzKEY`'로 해시된 '`oid=0987654321,productid=1234,sid=1234567890`' 파라미터 문자열을 갖게 되며 '`106ed4300f91145aff6378a355fced73`' 해시를 제공합니다. 결과적으로 보상 콜백이 URL로 발송됩니다.

```
https://developer.example.com/award.php?productid=1234&sid=1234567890&oid=0987654321&hmac=106ed4300f91145aff6378a355fced73
```

**참고:** 콜백 URL에 포함된 모든 파라미터는 서명 계산에 알파벳순으로 포함되어야 합니다. 그렇지 않으면 서명이 일치하지 않습니다.

#### 콜백에 대한 응답
요청이 모든 점검 사항을 통과하고 유저에게 아이템 보상이 주어지면, URL은 HTTP 요청의 본문에 문자 "```1```"을 넣어서 HTTP/1.1 200 OK로 응답해야 합니다.

```
HTTP/1.1 200 OK
Date: Wed, 22 Feb 2012 23:59:59 GMT
Content-Length: 8

1
```
OID가 이미 사용되었거나 서명이 일치하지 않거나 유저가 약속한 아이템을 받지 못하는 등 오류가 발생할 경우 서버는 사람이 읽을 수 있는 400 또는 500 범위의 HTTP 오류를 반환합니다.

```
HTTP/1.1 400 ERROR
Date: Wed, 22 Feb 2012 23:59:59 GMT
Content-Length: 12

Duplicate order
```

####   콜백 예시 ```node.js```
다음 예시는 ```node.js``` + express를 사용하여 서명을 검증하는 방법을 보여줍니다.

```
// NODE.js S2S 콜백 엔드포인트 구현 예시
// Unity Ads

var express = require('express');
var crypto = require('crypto')
var app = express();


app.listen(process.env.PORT || 3412);

function getHMAC(parameters, secret) {
	var sortedParameterString = sortParams(parameters);
	return crypto.createHmac('md5', secret).update(sortedParameterString).digest('hex');
}

function sortParams(parameters) {
	var params = parameters || {};
	return Object.keys(params)
		.filter(key => key !== 'hmac')
		.sort()
		.map(key => params[key] === null ? `${key}=` : `${key}=${params[key]}`)
		.join(',');
}

app.get('/', function (req, res) {

	var sid = req.query.sid;
	var oid = req.query.oid;
	var hmac = req.query.hmac;

	// 환경 변수로 secret을 저장합니다. 아무 것도 설정되어 있지 않으면, xyzKEY로 기본 설정됨
	var secret = process.env.UNITYADSSECRET || 'xyzKEY';

	var newHmac = getHMAC(req.query, secret);

	if (hmac === newHmac) {
		// 서명 일치

		// 여기서 중복 oid를 확인하고(플레이어가 이미 보상을 받음) 존재하는 경우 403을 반환

		// 중복이 없는 경우 플레이어에게 가상 재화를 제공합니다. 실패하는 경우 500을 반환합니다.

		// 중복 확인을 위해 oid를 저장합니다. 실패하는 경우 500을 반환합니다.

		// 콜백이 전달되면 200을 반환하고 '1'을 메시지 본문에 포함시킴
		res.status(200).send('1');

	} else {
		// 불일치
		res.sendStatus(403);
	}

});
```

#### PHP 콜백 예시
다음 예시는 PHP에서 서명을 검증하는 방법을 보여줍니다.

```
<?php
function generate_hash($params, $secret) {
   ksort($params); // All parameters are always checked in alphabetical order
   $s = '';
   foreach ($params as $key => $value) {
     $s .= "$key=$value,";
   }
   $s = substr($s, 0, -1);
   $hash = hash_hmac('md5', $s, $secret);
   return $hash;
}

$hash = $_GET['hmac'];
unset($_GET['hmac']);
$signature = generate_hash($_GET, 'xyzKEY'); // Unity Ads 지원 팀에게서 받은 Secret 해시 키를 여기에 삽입
error_log("req hmac".$hash);
error_log("sig hmac".$signature);

// 서명 확인
if($hash != $signature) { header('HTTP/1.1 403 Forbidden'); echo "Signature did not match"; exit; }

// 중복 주문 확인
if(check_duplicate_orders($_GET['oid']) { header('HTTP/1.1 403 Forbidden'); echo "Duplicate order"; exit; }

// 플레이어에게 아이템을 제공하지 않으면서 성공 여부를 확인하지 않은 경우입니다.
if(!give_item_to_player($_GET['sid'], $_GET['product']) { header('HTTP/1.1 500 Internal Server Error'); echo "Failed to give item to the player"; exit; }

// 중복 확인된 주문 ID를 저장
if(save_order_number($_GET['oid']) { header('HTTP/1.1 500 Internal Server Error'); echo "Order ID saving failed, user granted item"; exit; }

// 모두 정상,  "1"을 반환
header('HTTP/1.1 200 OK');
echo "1";
?>
```

[1000]: https://blogs.unity3d.com/2016/08/22/unity-ads-platform-update-integration-tutorials/
