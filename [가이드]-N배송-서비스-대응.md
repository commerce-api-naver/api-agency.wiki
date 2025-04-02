# N배송 서비스
네이버 스마트스토어에서의 상품 구매 시 구매자가 구입할 제품의 도착일을 미리 알려주고 지정된 날짜에 상품이 도착될 수 있도록 도와주는 프로그램입니다.
- **N배송(네이버배송):** NFA 물류사와의 협업으로 도착일이 지켜지도록 물류 서비스를 제공하는 배송 보장 프로그램
- **N판매자배송(네이버판매자배송):** 제휴 택배사와의 협업으로 판매자가 지정한 도착일이 지켜지도록 물류 서비스를 제공하는 배송 보장 프로그램

#### 'NFA(네이버 풀필먼트 얼라이언스)'와 'N배송'의 차이
NFA 서비스는 네이버와 제휴한 신뢰할 수 있는 물류사가 판매자 주문 상품의 물류 과정을 대행하는 <풀필먼트 서비스>입니다.
N배송 서비스는 NFA 물류사 중 지원하는 일부 물류사를 이용중인 판매자가 신청할 수 있습니다.

## 기능 대응 필요
N배송 서비스를 이용하는 판매자가 스마트스토어 상품/주문 관리를 위해 커머스솔루션/API대행사 등의 서드파티 솔루션 서비스를 편리하게 이용할 수 있도록 관련 기능의 대응이 필요합니다.
1. 판매자가 평소 자주 이용하는 서드파티 솔루션 서비스에서 N배송/N판매자배송 관련 기능을 직접 관리할 수 있어 편리합니다.
2. 스마트스토어센터 등에서 설정한 N배송/N판매자배송 설정 데이터가 서드파티 솔루션 서비스를 이용함으로서 유실되거나 정합성 문제가 발생하지 않도록 대응이 가능합니다.
3. 판매자가 상품/주문의 배송 도착일을 지킬 수 있도록 서드파티 솔루션 서비스가 도움으로서 판매자의 만족과 신뢰를 얻을 수 있습니다.

## N배송 서비스 이용가능 판매자 구분
> [!NOTE]
> - **N배송*은 ①[지원하는 NFA 물류사](https://sell.smartstore.naver.com/#/logistics/arrival-guarantee-info)와 계약을 완료한 상태로, ②커머스솔루션마켓에서 [N배송 프로그램](https://solution.smartstore.naver.com/ko/solution/5kjYBRHOwKJiC8ExEdKnCp/detail)을 사용중인 판매자만 지원합니다.
> - **N판매자배송**은 2024년 5월 현재 네이버쇼핑과 별도 협의된 판매자만 지원하고 있으며, 지원 판매자 규모를 점진적으로 확대중입니다.

### N배송
커머스API 테스트 버전을 이용한 판매자 구분
- '[판매자정보] 물류사 연동 정보 조회 (`GET /v1/logistics/logistics-companies`)' API 호출 시 '물류사 ID'가 아래 항목으로 반환되는 판매자
    - N배송 지원 물류사 ID: WK, PG, OB, FS, CJ, TT, SKE
        - 위 항목은 2024년 6월 12일 기준으로 향후 서비스 운영 상황에 따라 변동될 수 있습니다.
        - '하우저(HS)'는 NFA 풀필먼트 서비스 제공 물류사이나 N배송 서비스는 제공하지 않습니다. 반환되는 물류사 ID 값이 'HS'만 단독으로 있는 판매자는 N배송 서비스를 이용할 수 없습니다.
        - 'CJ대한통운'은 물류사 ID에 따라 이용 가능 서비스가 다릅니다. (CJ: N배송 / CJGLS: N판매자배송)

### N판매자배송
커머스API 테스트 버전을 이용한 판매자 구분
- '[판매자정보] 물류사 연동 정보 조회 (`GET /v1/logistics/logistics-companies`)' API 호출 시 '물류사 ID'가 아래 항목으로 반환되는 판매자
    - N판매자배송 지원 물류사 ID: CJGLS, HANJIN, EPOST
        - 위 항목은 2024년 6월 12일 기준으로 향후 서비스 운영 상황에 따라 변동될 수 있습니다.
        - 'CJ대한통운'은 물류사 ID에 따라 이용 가능 서비스가 다릅니다. (CJ: N배송 / CJGLS: N판매자배송)

## N배송/N판매자배송 상품관리
> [!NOTE]
> 필드 명칭에 따른 JSON 전체 노드명은 문서 하단 별도 표기
N배송/N판매자배송 상품은 `deliveryAttributeType` 필드 값으로 구분이 가능합니다.
- N배송: "ARRIVAL_GUARANTEE"
- N판매자배송: "SELLER_GUARANTEE"

### N배송
아래 모든 값들의 설정이 필수입니다.

| 필드명 | 권장 필드 값 | 설명 |
|---|---|---|
|`logisticsCompanyId`|_(판매자 계약 물류사 ID)_|'[판매자정보] 물류사 연동 정보 조회 (`GET /v1/logistics/logistics-companies`)' API 응답에 따른 '물류사 ID' 중 1개를 판매자가 직접 선택하도록 설계를 권장|
|`deliveryType`|"DELIVERY"|택배,등기,소포 수단 이외 다른 배송 방법은 선택 불가|
|`deliveryAttributeType`|"ARRIVAL_GUARANTEE"|대상 속성 미지정 시 N배송 미처리|
|`deliveryBundleGroupId`|_null_|N배송 상품의 묶음배송 활성화 시 그룹ID는 판매자 지정 불가<br>(스마트스토어 고객센터 [자주 묻는 질문 내용](https://help.sell.smartstore.naver.com/faq/content.help?faqId=14467) 참고)|
|`shippingAddressId`|_null_|N배송 상품의 출고지는 판매자 지정 불가|

#### 구성 예시
NFA 물류사 '품고'를 이용한 N배송 설정
```json
{
    "originProduct": {
        "deliveryInfo": {
            "deliveryType": "DELIVERY",
            "deliveryAttributeType": "ARRIVAL_GUARANTEE",
            "deliveryBundleGroupUsable": true,
            "deliveryBundleGroupId": null,
            "claimDeliveryInfo": {
                "shippingAddressId": null
            }
        },
        "productLogistics": [
            {
                "logisticsCompanyId": "PG"
            }
        ]
    }
}
```

#### 옵션 상품의 연동
1. '조합형 옵션'으로만 연동이 가능합니다. (단독형 옵션, 직접입력형 옵션, 표준형 옵션 미지원)
2. 옵션 조합별 `sellerManagerCode`로 옵션관리코드 입력이 필수입니다.
    - 입력 값은 NFA 물류사-판매자 간 별도 협의에 따릅니다.

### N판매자배송
아래 모든 값들의 설정이 필수입니다.

| 필드명 | 권장 필드 값 | 설명 |
|---|---|---|
|`logisticsCompanyId`|_null_|판매자 창고에서 직접 출고하기에 풀필먼트 비활성화 필요|
|`deliveryType`|"DELIVERY"|택배,등기,소포 수단 이외 다른 배송 방법은 선택 불가|
|`deliveryAttributeType`|"SELLER_GUARANTEE"|대상 속성 미지정 시 N판매자배송 미처리|
|`deliveryCompany`|_(판매자 계약 택배사코드)_|N판매자배송 계약 택배사를 정확하게 선택할 수 있도록 설계<br>(대상 택배사에 대응하는 택배사코드를 필드 값으로 구성)|
|`outboundLocationId`<sup>1)</sup> |_(판매자 선택 창고 ID)_|'[판매자정보] 판매자 창고 정보 조회 (`GET /v1/logistics/outbound-locations`)' API 응답에 따른 '창고 ID' 중 1개를 판매자가 직접 선택하도록 설계를 권장|

<sup>(1) 2024년 5월 29일 이후 이용 가능</sup>

#### 구성 예시
'CJ대한통운 오네'로 N판매자배송 설정
```json
{
    "originProduct": {
        "deliveryInfo": {
            "deliveryType": "DELIVERY",
            "deliveryAttributeType": "SELLER_GURANTEE",
            "deliveryCompany": "CJGLS",
            "outboundLocationId": "string"
        },
        "productLogistics": null
    }
}
```

## N배송/N판매자배송 주문관리
> [!NOTE]
> 필드 명칭에 따른 JSON 전체 노드명은 문서 하단 별도 표기
| 필드명 | 설명 |
|---|---|
|`deliveryAttributeType`|이 필드로 N배송/N판매자배송 주문건 여부를 구분할 수 있습니다.<br>- N배송: "ARRIVAL_GUARANTEE"<br>- N판매자배송: "SELLER_GUARANTEE"|
|`shippingDueDate`|N판매자배송 주문건은 이 필드에 명시된 일시 이내 발송 처리까지 완료하여야 합니다.|
|`arrivalGuaranteeDate`|구매자에게 약속한 배송 완료 보장 일시입니다.|

### 공통 권장사항
#### (권장) 일반 주문건 대비 시각적 구분
N배송/N판매자배송 주문건에 한하여 일반 주문건 대비 시각적 구분이 가능한 표현을 권장합니다.<br>
통상적인 범위 내 표현이라면 상세 적용 내용은 개발사 재량에 따릅니다.

#### (권장) 배송 도착 보장 기한 준수 확인 지원
구매자에게 약속한 기한 내 배송이 완료될 수 있도록 판매자에게 대상하는 주문건의 아래 2가지 정보를 제공하는 것을 권장합니다.
1. 배송 완료 여부
2. 배송 완료 일시

### N배송
#### (필수) 주문 필터링 기능 제공 (Opt-out)
N배송 주문건은 NFA 물류사가 구매자 주문 상품을 직접 출고하여 택배사에 인계합니다.<br>
**주문건의 발주 확인, 발송 처리는 물류사 시스템이 자동으로 처리**하며, 판매자는 이중 출고의 우려가 있기에 N배송 주문건의 발주 확인 또는 발송 처리를 진행해선 안됩니다.

이에 따라 운용중이신 시스템에서 아래와 같은 기능을 제공해야 합니다.
1. 접수된 판매자 주문건 중 NFA 풀필먼트 주문건(N배송 주문 포함)을 필터링 할 수 있는 옵션을 제공해야 합니다.
2. NFA 풀필먼트 주문건(N배송 주문 포함)의 발주 확인, 발송 처리는 불가능하도록 처리하는 것을 권장하며, 부득이하게 판매자가 처리하는 경우 ①대상 주문건은 NFA 물류사가 자동으로 처리하며, ②판매자 수동 처리 시 이중 출고의 위험이 있음을 충분히 인지시키도록 설계하는 것을 권장합니다.

### N판매자배송
> [!IMPORTANT]
> N판매자배송 주문건의 출고 준수가 지켜지지 않는 경우 대상 판매자가 불이익을 당할 수 있습니다.<br>
> 아래 Appendix 내 ["N판매자배송 운용 주의사항 - 출고 준수 의무"](#%EC%A4%91%EC%9A%94-%EC%B6%9C%EA%B3%A0-%EC%A4%80%EC%88%98-%EC%9D%98%EB%AC%B4) 내용을 참고하시어 솔루션을 이용하는 판매자가 불이익을 당하지 않도록 설계에 유의해주시기 바랍니다.
#### (필수) 발송 기한 표기
판매자는 해당 기한 이내 ①발주 확인, ②발송 처리를 모두 완료하여야 합니다.<br>
판매자가 이를 인지할 수 있도록 발송 기한을 함께 제공해주시기 바랍니다.

#### (필수) 발송 처리(운송장 출력) 직전 계약 택배사 리마인드 메시지 삽입
원배송(초도 배송) 운송장 출력 시 판매자가 계약한 운용 택배사의 'N판매자배송 계약코드'로 운송장을 출력하도록 리마인드 메시지 출력을 포함해주시기 바랍니다.
- 메시지 예시: `네이버판매자배송(N판매자배송) 주문은 반드시 계약하신 'N판매자배송 계약코드'로 운송장을 출력해야 합니다.`

#### (권장) 주문건의 높은 처리 우선 순위
N판매자배송 주문건은 판매자가 구매자에게 상품의 배송 완료일을 직접 약속한 주문건입니다. 약속 기한 내 배송이 완료될 수 있도록 판매자의 빠른 주문 처리가 필요합니다.<br>
운영중인 시스템 내에서 N판매자배송 주문건이 다른 주문건에 비해 판매자가 높은 처리 우선 순위로 처리할 수 있도록 설계하는 것을 권장합니다.

#### 구성 예시
[발송 기한: 2024-05-08]이며, [배송 도착 보장 일시: 2024-05-08]인 N판매자배송 주문건
```json
{
    "data": [
        {
            "productOrder": {
                "deliveryAttributeType": "SELLER_GUARANTEE",
                "shippingDueDate": "2024-05-08T04:00:00.0+09:00",
                "arrivalGuaranteeDate": "2024-05-08T23:59:00.0+09:00"
            }
        }
    ]
}
```

# Appendix
## N판매자배송 운용 주의사항
### (중요) 출고 준수 의무
N판매자배송 이용 판매자는 정해진 발송 기한 이내 주문 상품의 출고(발송 처리)를 완료해야 합니다.
- **부분적인 출고 미준수:** 일정 기간 출고 준수를 지키지 않은 경우 대상 상품의 배송 속성이 '일반배송'으로 강제 전환됩니다.<br>
전환 후 판매자가 잔여 주문건의 출고를 모두 마칠때까지 대상 상품의 'N판매자배송' 배송 속성 재설정이 불가능하며, 모든 주문건의 출고 완료 이후 재설정이 가능합니다.
    - N판매자배송 → 일반배송 강제 전환 상품은 모든 주문건의 출고가 완료되더라도 자동으로 재설정이 되지 않습니다. 일반배송 → N판매자배송 재설정은 판매자가 수동으로 직접 진행해야 합니다.
- **지속적인 출고 미준수:** 일정 기간 지속적인 출고 미준수 시 대상 판매자는 N판매자배송 자격을 상실합니다.<br>
이 경우 대상 판매자 전 상품에 N판매자배송 배송 속성은 제거되며 모두 일반배송으로 강제 전환됩니다.

### 사전 설정 필요
N판매자배송 이용 시 스마트스토어센터에서 판매자 창고 설정이 필요합니다.<br>
미설정 시 상품에 N판매자배송 속성을 적용하더라도 주문 불가 상태로 표시됩니다.

### 동일 배송비 묶음그룹 내 배송 유형 혼재 주의
동일한 배송비 묶음그룹 ID를 가진 주문 상품 내 일반 배송(NORMAL) 및 오늘출발(TODAY/OPTION_TODAY) 상품이 혼재된 경우 N판매자배송이 적용되지 않습니다.<br>
이러한 경우 [상품]은 N판매자배송을 설정하였더라도 [상품 주문]에는 N판매자배송이 적용되지 않으며, 주문 정보 상에서 대상 상품 주문은 일반 배송 또는 오늘출발 속성으로 제공됩니다.

- 조건:
    1. 동일 주문번호 내 동일 판매자의 주문 상품 중 같은 배송비 묶음그룹으로 설정된 상품 대상
    2. 위 조건에서 N판매자배송 미설정 상품이 1개라도 포함된 경우 (일반 배송, 오늘출발 상품)

### N배송 상품의 반품안심케어 설정
N배송/N판매자배송 상품의 등록/수정 시 반품안심케어 상품 대상 여부를 설정하는 `freeReturnInsuranceYn` 필드 값을 반드시 포함해야 합니다.<br>
반품안심케어 대상으로 지정(`"freeReturnInsuranceYn": true`)한 상품을 수정하면서 대상 필드를 요청 본문에 누락하는 경우 반품안심케어 설정이 비활성화(_false_)되어 잘못 저장됩니다.<br>
<br>
대상 상품의 반품안심케어 설정 여부는 ①판매자가 명시적으로 설정을 변경할 경우 요청한 최신의 값을 반영하거나, ②기존 상품 정보의 설정 값을 그대로 요청 본문에 포함해주시기 바랍니다.

## 필드 명칭별 JSON 노드
### 상품관리
#### 대상 API
- [상품] 상품 등록 (`POST /v2/products`)
- [상품] 채널 상품 조회 (`GET /v2/products/channel-products/{channelProductNo}`)
- [상품] 채널 상품 수정 (`PUT /v2/products/channel-products/{channelProductNo}`)
- [상품] 원상품 조회 (`GET /v2/products/origin-products/{originProductNo}`)
- [상품] 원상품 수정 (`PUT /v2/products/origin-products/{originProductNo}`)
- [상품] 상품 목록 조회 (`POST /v1/products/search`) <sup>일부 필드에 한함</sup>
- [상품] 상품 벌크 업데이트 (`PUT /v1/products/origin-products/bulk-update`) <sup>일부 필드에 한함</sup>

#### JSON 전체 노드명
- `deliveryAttributeType`(배송 속성 타입 코드): originProduct.deliveryInfo.deliveryAttributeType
    - 상품 목록 조회 API: contents[n].channelProducts[n].deliveryAttributeType
    - 상품 벌크 업데이트 API: deliveryInfo.deliveryAttributeType
- `logisticsCompanyId`(물류사 ID): originProduct.productLogistics[n].logisticsCompanyId
- `deliveryType`(배송 방법 유형 코드): originProduct.deliveryInfo.deliveryType
    - 상품 벌크 업데이트 API: deliveryInfo.deliveryType
- `deliveryCompany`(택배사): originProduct.deliveryInfo.deliveryCompany
    - 상품 벌크 업데이트 API: deliveryInfo.deliveryCompany
- `deliveryBundleGroupId`(묶음배송 그룹 코드): originProduct.deliveryInfo.deliveryBundleGroupId
    - 상품 벌크 업데이트 API: deliveryInfo.deliveryBundleGroupId
- `shippingAddressId`(출고지 주소록 번호): originProduct.deliveryInfo.claimDeliveryInfo.shippingAddressId
    - 상품 벌크 업데이트 API: deliveryInfo.claimDeliveryInfo.shippingAddressId
- `sellerManagerCode`(조합형 옵션 판매자 관리 코드): originProduct.detailAttribute.optionInfo.optionCombinations[n].sellerManagerCode
- `outboundLocationId`(판매자 창고 ID): originProduct.deliveryInfo.outboundLocationId
    - 상품 벌크 업데이트 API: deliveryInfo.outboundLocationId


### 주문관리
#### 대상 API
- [주문] 상품 주문 상세 내역 조회 (`POST /v1/pay-order/seller/product-orders/query`)

#### JSON 전체 노드명
- `deliveryAttributeType`(배송 속성 타입 코드): data[n].productOrder.deliveryAttributeType
- `shippingDueDate`(발송 기한): data[n].productOrder.shippingDueDate
- `arrivalGuaranteeDate`(배송 도착 보장 일시): data[n].productOrder.arrivalGuaranteeDate

---

_(마지막 변경일: 2025년 4월 2일)_