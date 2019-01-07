# 커스텀 구매 통합
## 개요
유니티는 사용자가 Unity IAP를 구현하지 않고도 최적화된 수익화 기능을 활용할 수 있도록 지원합니다. 다음의 기초적인 단계들을 따라 자체적인 인앱 구매 솔루션을 유지하면서 동시에 Unity Ads 3.0+으로 [IAP Promo](https://docs.unity3d.com/2018.1/Documentation/Manual/IAPPromo.html)를 생성하고 [개인화 플레이스먼트](https://unityads.unity3d.com/help/monetization/placements#personalized-placements)를 활용해 보세요.

1.	프로젝트에 [Unity Ads SDK 3.0+을 설치](https://assetstore.unity.com/packages/add-ons/services/unity-ads-66123)합니다.
2.	[Developer Dashboard](https://operate.dashboard.unity3d.com/)에서 수동으로 [제품 카탈로그를 구성](https://www.google.com/url?q=https://docs.unity3d.com/Manual/IAPPromoProducts.html)합니다. 
3.	대시보드에서 [IAP Promo를 구성](https://docs.unity3d.com/2018.2/Documentation/Manual/IAPPromoPromotions.html)합니다. 
4.	[`UnityPurchasing` API](https://unityads.unity3d.com/help/unity/purchasing-integration-unity#unitypurchasing)를 사용하여 게임 코드에서 구매 어댑터를 구현합니다.
5.	구매 어댑터 내에서 [게임 로직 및 구매 이벤트를 구현](https://unityads.unity3d.com/help/unity/purchasing-integration-unity#implementing-the-purchasing-adapter)합니다.
6.	구매 어댑터와 수익화 SDK를 [초기화](https://unityads.unity3d.com/help/unity/purchasing-integration-unity#initializing-the-purchasing-adapter-and-sdk)합니다.

## 구현
다음은 C#을 사용하는 Unity 개발자를 위한 지침입니다. 

-	Objective-C를 사용하는 iOS 개발자 분들은 [여기](https://unityads.unity3d.com/help/ios/purchasing-integration-ios)를 클릭하세요. 
-	Java를 사용하는 Android 개발자 분들은 [여기](https://unityads.unity3d.com/help/android/purchasing-integration-android)를 클릭하세요. 

### Unity Ads 설치
에셋 스토어에서 Unity Ads 최신 버전을 [다운로드](https://assetstore.unity.com/packages/add-ons/services/unity-ads-66123)하여 사용하시기 바랍니다. 구매 통합을 위해 `Monetization` API에 액세스하려면 SDK 3.0 또는 이상 버전이 필요합니다.

### Developer Dashboard에서 제품 카탈로그 구성
구매 어댑터를 구현하기 전에 **Operate** [탭(Developer Dashboard)](https://operate.dashboard.unity3d.com/)으로 이동한 다음 [제품 카탈로그 완성](https://docs.unity3d.com/2018.2/Documentation/Manual/IAPPromoProducts.html)을 위한 수동 구성 지침을 따르십시오. 

### Developer Dashboard에서 프로모션 구성
**Operate** [탭(Developer Dashboard)](https://operate.dashboard.unity3d.com/)에서, [IAP Promo 구성](https://docs.unity3d.com/2018.2/Documentation/Manual/IAPPromo.html) 지침을 따르십시오. 

### 코드 수정
#### 구매 어댑터 구현
구매 어댑터는 `Monetization` API의 후크로서 기능하여 커스텀 IAP 구현부에서 필요한 정보를 가져옵니다. 

게임 스크립트에서 `UnityEngine.Monetization` 네임스페이스를 포함한 뒤에 구매 어댑터를 구현하는 클래스를 생성할 수 있습니다. 두 가지 함수인 `RetrieveProducts` 및 `OnPurchase`를 사용하여 구매 어댑터에서 사용할 게임 로직을 정의할 수 있습니다. 이들 메서드는 `IPurchasingAdapter`를 사용하는 클래스가 필요합니다. SDK가 제품 거래를 관리할 때 필요에 맞게 호출하려면 이를 반드시 구현해야 합니다.
```java
using UnityEngine.Monetization;

public class IAPManager: MonoBehaviour, IPurchasingAdapter {
    // Implement RetrieveProducts and OnPurchase functions here
}
```

##### 제품 카탈로그 가져오기
SDK는 `RetrieveProducts`를 호출하여 이용할 수 있는 제품의 목록을 가져옵니다. 함수는 IAP 제품을 [`Monetization.Product`](https://unityads.unity3d.com/help/unity/purchasing-integration-unity#product) 오브젝트로 반드시 전환해야 합니다. 각 제품마다 최소 `productID`, `localizedPriceString`, `productType`, `isoCurrencyCode` 및 `localizedTitle` 문자열이 필요합니다. 

이 함수는 [`IRetrieveProductsListener`](https://unityads.unity3d.com/help/unity/purchasing-integration-unity#iretrieveproductslistener) 리스너를 받습니다. 리스너의 `OnProductsRetrieved` 함수를 호출하여 가져온 제품 목록을 SDK로 전송합니다. 

#### 구매 처리
사용자가 프로모션 에셋의 구매하기 버튼을 클릭하면 SDK는 `OnPurchase`를 호출합니다. 구매 성공 또는 실패 핸들링은 인앱 구매 구현 방식에 따라 달라집니다. 
거래가 성공하면 [`TransactionDetails`](https://unityads.unity3d.com/help/unity/purchasing-integration-unity#transactiondetails) 오브젝트를 사용하여 리스너의 onTransactionComplete 함수를 호출합니다. 
거래가 실패하면 [`TransactionErrorDetails`](https://unityads.unity3d.com/help/unity/purchasing-integration-unity#transactionerrordetails) 오브젝트를 사용하여 리스너의 `OnTransactionError` 함수를 호출합니다.

##### `IPurchasingAdapter` 구현 예제
```java
using UnityEngine.Monetization;

public class IAPAdapter: MonoBehaviour, IPurchasingAdapter {

    // Retrieve and provide your Product Catalog for the SDK:    
    public void RetrieveProducts (IRetrieveProductsListener listener) {    

        // Query your Products here, convert them to Monetization.Products, then populate the Product list with them:        
        List<Product> products = new List<Product> ();
        products.Add (new Product) {
            productId = "100bronzeCoins",
            localizedTitle = "100 Bronze Coins",
            localizedDescription = "Awesome Bronze Coins for a new low price!",
            localizedPriceString = "$1.99",
            isoCurrencyCode = "USD",
            productType = "Consumable",
            localizedPrice = 1.99m
        });

        // provide the retrieved Products list:
        listener.OnProductsRetrieved (products);
    }

    // Define game logic for handling purchases:    
    public void OnPurchase (string productId, ITransactionListener listener, IDictionary<string, object> dict) {
        // Example third-party purchasing function:
        ThirdPartyPurchasing.purchaseProduct (productId);

        // When ThirdPartyPurchasing succeeds:
        listener.OnTransactionComplete (new TransactionDetails {
            currency = "USD",
            price = 1.99m,
            productId = "100bronzeCoins",
            transactionId = ThirdPartyPurchasing.transactionId,
            receipt =
                "{\n\"data\": \"{\\\"Store\\\":\\\"fake\\\",\\\"TransactionID\\\":\\\"ce7bb1ca-bd34-4ffb-bdee-83d2784336d8\\\",\\\"Payload\\\":\\\"{ \\\\\\\"this\\\\\\\": \\\\\\\"is a fake receipt\\\\\\\" }\\\"}\"\n}"
        });

        // When ThirdPartyPurchasing fails:
        listener.OnTransactionError (new TransactionErrorDetails {
            transactionError = TransactionError.NetworkCancelled,
            exceptionMessage = "Test exception message",
            store = Store.GooglePlay,
            storeSpecificErrorCode = "Example: Google Play lost connection",
        });
    }
```
 
#### 구매 어댑터와 SDK 초기화
구매 어댑터를 구현했다면 `SetPurchasingAdapter`를 사용하여 레퍼런스를 제공해야 합니다. 마지막으로, 해당 플랫폼에서 프로젝트의 게임 ID를 이용하여 SDK를 [초기화](https://unityads.unity3d.com/help/unity/integration-guide-unity#initialize)해야 합니다. ID는 [Developer Dashboard](https://operate.dashboard.unity3d.com/)의 **Operate** 탭에서 프로젝트를 선택한 다음, 왼쪽 내비게이션에서 **Monetization** > **Platforms**를 선택하여 찾을 수 있습니다. 

오류를 방지하려면 게임 런타임 수명주기에서 최대한 이른 시점에 이 호출을 구현하는 것이 좋습니다. 예:
```java
Start () {
    Monetization.SetPurchasingAdapter (GameObject.Find ("IAPManager").GetComponent<IAPAdapter> ()); 
    Monetization.Initialize ("1234567", false);
}
```

이 예제에서, ‘`IAPManager`’는 구매 어댑터를 확장하는 스크립트 컴포넌트 ‘`IAPAdapter`’를 포함하는 GameObject입니다. 

[맨 위로](#top)

## Unity API
### `IPurchasingAdapter`
구현하여 SDK에 다시 전달하는 어댑터입니다. 
```java
public interface IPurchasingAdapter {
    void RetrieveProducts (IRetrieveProductsListener listener);
    void Purchase (string productID, ITransactionListener listener, IDictionary<string, object> extras);
}
```
 
#### `RetrieveProducts`
SDK는 이를 호출하여 이용할 수 있는 제품의 목록을 가져옵니다. 
```java
void RetrieveProducts (IRetrieveProductsListener listener);
```
 
`IRetrieveProductsListener`를 사용하여 제품 목록을 등록할 수 있습니다.

##### `IRetrieveProductsListener`
`IPurchasingAdapter`를 통해서 SDK가 다시 전달하는 오브젝트의 인터페이스입니다. 
```java
public interface IRetrieveProductsListener {
    void OnProductsRetrieved (List<Product> availableProducts);
}
```

#### `OnProductsRetrieved`
함수는 IAP 제품을 [`Monetization.Product`](https://unityads.unity3d.com/help/unity/purchasing-integration-unity#product) 오브젝트로 반드시 전환해야 합니다. 각 제품마다 최소 `productID`, `localizedPriceString`, `productType`, `isoCurrencyCode` 및 `localizedTitle` 문자열이 필요합니다. 

`retrieveProducts` 함수를 구현한 아래 예제를 참조하시기 바랍니다.
```java
public void RetrieveProducts (IRetrieveProductsListener listener) {

    // Query your Products here, convert them to Monetization.Products, then populate the Product list with them:        
    List<Product> products = new List<Product> ();
    products.Add (new Product) {
        productId = "100bronzeCoins",
        localizedTitle = "100 Bronze Coins",
        localizedDescription = "Awesome Bronze Coins for a new low price!",
        localizedPriceString = "$1.99",
        isoCurrencyCode = "USD",
        productType = "Consumable",
        localizedPrice = 1.99m
    });
    // provide the retrieved Products list:
    listener.OnProductsRetrieved (products);
}
```
 
##### `Product`
SDK가 수익화를 최적화하는 데 사용하는 오브젝트로 전환된 IAP 제품입니다.

프로퍼티 | 설명
-------- | ----
`string productId` | 제품의 내부 레퍼런스 ID입니다.
`string localizedTitle` | 소비자가 스토어 UI에서 보는 제품 이름입니다.
`string localizedPriceString` | 소비자가 스토어 UI에서 보는 가격 문자열이며 화폐 기호가 포함됩니다.
`double localizedPrice` | 제품 가격의 내부 시스템 값입니다.
`string isoCurrencyCode` | 제품의 현지 화폐의 [ISO 코드](https://en.wikipedia.org/wiki/ISO_4217)입니다.
`string localizedDescription` | 소비자가 스토어 UI에서 보는 제품 설명입니다.
`string productType` | Unity는 “Consumable(소모품)”과 “Non-Consumable(비소모품)”, 그리고 “Subscription(구독)” 제품 유형을 지원합니다.

제품 속성에 대한 자세한 내용은 [제품 정의](https://docs.unity3d.com/2018.1/Documentation/Manual/UnityIAPDefiningProducts.html) 참고 문서를 참조하세요.

#### `OnPurchase`
사용자가 프로모션 에셋의 구매하기 버튼을 클릭하면 SDK는 이 함수를 호출합니다. Unity는 구매된 제품의 ID를 인앱 구매 시스템에 전달합니다. 구매 성공 또는 실패 핸들링은 인앱 구매 구현 방식에 따라 달라집니다.
```java
public void Purchase (String productID, ITransactionListener listener, Map<String, Object> extras)
```

##### `ITransactionListener`
`IPurchasingAdapter`를 통해서 SDK가 다시 전달하는 오브젝트의 인터페이스입니다. 
```java
public interface ITransactionListener {
    void onTransactionComplete (TransactionDetails details);
    void onTransactionError (TransactionError error, String message);
}
```

#### `OnTransactionComplete`
성공적으로 완료되는 거래를 핸들링하는 커스텀 게임 로직입니다. 함수는 거래의 세부 내용을 설명하는 [`TransactionDetails`](https://unityads.unity3d.com/help/unity/purchasing-integration-unity#transactiondetails) 오브젝트를 받습니다.

#### `OnTransactionError`
실패한 거래를 핸들링하는 커스텀 게임 로직입니다. 함수는 거래 실패의 소스를 식별하는 [`TransactionErrorDetails`](https://unityads.unity3d.com/help/unity/purchasing-integration-unity#transactionerrordetails) 오브젝트를 받습니다. 

##### `OnPurchase` 구현 예제
```java
public void OnPurchase (string productId, ITransactionListener listener, IDictionary<string, object> dict) {
    // Example third-party purchasing function:
    ThirdPartyPurchasing.purchaseProduct (productId);

    // When ThirdPartyPurchasing succeeds:
    listener.OnTransactionComplete (new TransactionDetails {
        currency = "USD",
        price = 1.99m,
        productId = "100bronzeCoins",
        transactionId = ThirdPartyPurchasing.transactionId,
        receipt = "{\n\"data\": \"{\\\"Store\\\": \\\"fake\\\", \\\"TransactionID\\\": \\\"ce7bb1ca-bd34-4ffb-bdee-83d2784336d8\\\", \\\"Payload\\\": \\\"{ \\\\\\\"this\\\\\\\": \\\\\\\ "is a fake receipt\\\\\\\" }\\\"}\"\n}"
    });

    // When ThirdPartyPurchasing fails:
    listener.OnTransactionError (new TransactionErrorDetails {
        transactionError = TransactionError.NetworkCancelled,
        exceptionMessage = "Test exception message",
        store = Store.GooglePlay,
        storeSpecificErrorCode = "Example: Google Play lost connection",
    });
}
```
 
##### `TransactionDetails`
SDK가 수익화를 최적화하는 데 사용하는 오브젝트로 전환된 IAP 거래 영수기록입니다. 

프로퍼티 | 설명
-------- | ----
`string productId` | 제품의 내부 레퍼런스 ID입니다.
`string transactionId` | 거래에 대한 내부 레퍼런스 ID입니다.
`string receipt` | 거래의 세부 내용을 다루는 [`INAPP_PURCHASE_DATA`](https://developer.android.com/google/play/billing/billing_reference)의 JSON 필드입니다. Store, TransactionID 및 Payload를 포함하는 JSON 오브젝트로 영수기록을 인코딩합니다.
`decimal price` | 제품 가격의 내부 시스템 값입니다.
`string currency` | 제품의 현지 화폐의 [ISO 코드](https://en.wikipedia.org/wiki/ISO_4217)입니다.

##### `TransactionErrorDetails`
거래 실패 사유 정보를 포함하는 오브젝트입니다.
```java
public struct TransactionErrorDetails {
    public TransactionError transactionError;
    public string exceptionMessage;
    public Store store;
    public string storeSpecificErrorCode;
    public IDictionary<string, object> extras;
}
```
[맨 위로](#top)
