# 판매자희망일도착보장
판매자희망일도착보장 서비스는 스마트스토어 판매자가 구매자에게 대상하는 판매 상품의 배송도착일을 보장하는 서비스입니다.

## 희망일배송과의 차이
- **구매자에게 배송도착일을 보장합니다.**<br>
보장일 이내 배송 혹은 설치 미완료 시 네이버가 보상합니다.
- **도착보장 전용 상품으로 표시됩니다.**<br>
네이버쇼핑 도착보장관, 쇼핑검색 등에서 도착보장 전용 상품으로 표시됩니다.
- **판매자는 희망일배송그룹을 등록하지 않아도 됩니다.**<br>
배송지역, 지역별 배송일정 등은 이용 배송사, 판매자 창고 배송계획 등을 바탕으로 자동 관리됩니다.<br>
(창고 ID 등록 필수, 배송휴무일 등 일부 정보는 판매자 관리 필요)

### 커머스API: 상품 연동
> [!IMPORTANT]
> #### 일부 상품 유형은 설정이 불가능합니다.
> 예약구매, 정기구독, 렌탈 상품은 판매자희망일도착보장 설정이 불가능합니다.
>
> #### 상품 설정은 변경 이전 체결된 주문건에 소급 적용되지 않습니다.
> 판매자희망일도착보장 상품 설정은 적용 이후 체결되는 신규 주문건서부터 적용됩니다.

판매자희망일도착보장 대상 상품은 상품 정보 내 아래 모든 내용을 반드시 요청에 포함하여야 합니다. (필수 포함)

| API 필드 이름 | 필드 값 | 설명 |
|---|---|---|
| `deliveryType` | "DELIVERY" | 상품 배송은 '택배,등기,소포' 수단으로 발송 예정임을 표현<br>(방문수령/퀵서비스 설정 불가<sup>*</sup>) |
| `deliveryAttributeType` | "HOPE_SELLER_GUARANTEE" | 대상 상품이 판매자희망일도착보장 속성임을 표현 |
| `deliveryCompany` | _(이용 배송사 ID)_<sup>**</sup> | 대상 상품이 해당 배송사를 통해 발송될 예정임을 표현 |
| `outboundLocationId` | _(계약 창고 ID)_<sup>**</sup> | 판매자가 대상 상품의 물류 취급을 위해 계약한 창고 정보를 표현 |
| `deliveryBundleGroupUsable`| _false_ | 대상 상품의 묶음배송 이용이 불가함을 표현 |
| `installation` | _(설치 상품 여부 boolean)_ | 판매 상품의 설치 배송 상품 여부를 표현 |
| `installationFee` | _(별도 설치비 여부 boolean)_ | 설치 배송 상품 중 설치에 따른 추가 비용 발생 여부 표현<br>(기본 값: _false_) |

<sup>* 판매자희망일도착보장 상품은 방문수령(`visitAddressId`), 퀵서비스(`quickServiceAreas`) 배송 설정 불가<br>
** 판매자 이용 배송사 및 창고 정보 조회 필요. 상세 내용은 하단 참조. (Appendix - 판매자 물류 정보 조회)</sup>

## 커머스API: 주문 수집

### 주문건 식별
판매자희망일도착보장 주문건은 `deliveryAttributeType` 필드 값으로 구분이 가능합니다.<br>
그 밖에 다른 정보들을 아래로 반환합니다.

| API 필드 이름 | 필드 값 | 설명 |
|---|---|---|
| `deliveryAttributeType`| "HOPE_SELLER_GUARANTEE" | 대상 주문건의 배송 속성이 "판매자희망일도착보장"임을 표현합니다.<br>이 필드 값으로 다른 주문건과의 구분이 가능합니다. |
| `expectedDeliveryCompany` | _(이용 배송사 ID)_ | 주문 체결 시 설정된 상품 정보 상 배송사 ID 값입니다. |
| `shippingDueDate` | _(의무 발송 기한)_ | 대상 주문건의 발송 처리 기한입니다.<br>기한 내 '발송 처리' 미처리 시 발주 확인이 해제됩니다. 발주 확인 해제 이후 구매자 취소 요청 즉시 환불이 시작됩니다.<br>단, 이 경우 구매자는 주문상세에서 배송 희망일 변경이 불가능합니다.<br>_(값 예시: "2024-10-16T23:59:59.0+09:00")_ |
| `arrivalGuaranteeDate`| _(보장된 배송 도착 일시)_ | 구매자에게 약속된 배송 도착 일시입니다.<br>_(값 예시: "2024-10-16T23:59:59.0+09:00")_ |
| `hopeDeliveryYmd` | _(배송 희망 일자)_ | 설정된 배송 희망일의 일자입니다.<br>_(값 예시: "20241016")_ |
| `hopeDeliveryHm` | _(배송 희망 시각)_ | 설정된 배송 희망일의 시간입니다.<br>_(값 예시: "2359")_ |

### 배송 희망일 변경건 재수집
발주 확인 전까지 구매자 역시 배송 희망일을 자유롭게 변경할 수 있습니다.<br>
주문건의 배송 희망일이 변경될 경우 즉각 주문 정보를 재수집하여 변경된 배송 희망일 정보를 확인해주시기 바랍니다.

#### 1. '[주문] 변경 상품 주문 내역 조회' API 이용
반환 데이터 중 `lastChangedType` 필드 값이 "HOPE_DELIVERY_INFO_CHANGED" 인 경우 주문 이후 배송 희망일이 변경된 주문건입니다.
- 상세 내용은 [[커머스API 사용자 기술지원 공간 - 자주 묻는 질문]](https://github.com/commerce-api-naver/commerce-api/discussions/1236) 내용을 참고해주시기 바랍니다.
- 💡 도움말: API 호출 시 `lastChangedType` 파라미터를 제외하여 반환된 전체 주문건 중 필요한 주문건을 사용자 시스템에서 필터링할 경우 호출 허용량을 효율적으로 이용할 수 있습니다.

#### 2. '[주문] 조건형 상품 주문 내역 조회' API 이용
반환되는 주문 상세 정보의 배송 희망일 정보를 확인하여 변동 여부를 직접 확인해야 합니다.
- 💡 도움말: API 호출 시 `rangeType` 파라미터 값을 "HOPE_DELIVERY_INFO_CHANGED_DATETIME"으로 설정할 경우 지정된 날짜/시간 범위 내 배송 희망일이 변경된 주문건만을 제공합니다. (그 외 조건의 주문건은 미제공)

## 커머스API: 주문 처리
> [!IMPORTANT]
> #### 배송 희망일 변경은 커머스API/제휴API로만 지원
> 스마트스토어센터에서는 판매자희망일도착보장 주문건의 배송 희망일 변경을 지원하지 않습니다.<br>
> (일반 희망일배송 주문건만 처리 가능)
> #### 발송 지연 불가능
> 판매자희망일도착보장 주문건은 발송 지연 처리를 지원하지 않습니다. 배송 희망일 변경으로 처리해야 합니다.

### 배송 희망일 변경
- 대상 API: [주문] 배송 희망일 변경 처리 (`POST /v1/pay-order/seller/product-orders/{productOrderId}/hope-delivery/change`)

판매자희망일도착보장 주문건에 설정된 배송 희망일은 구매자/판매자 모두 변경이 가능합니다.<br>
API 연동 설계 혹은 판매자희망일도착보장 주문건 처리 시 아래 내용을 주의해주시기 바랍니다.

#### 1. 배송 희망일 변경 시 ①배송 희망 시간, ②배송 지역 - _null_ 처리
판매자희망일도착보장 주문건의 배송 희망일 변경 시 요청 내 아래 2개 필드 값은 _null_ 이어야 합니다.
- `hopeDeliveryHm`: 배송 희망 시간 (_null_ 처리)
- `region`: 배송 지역 (_null_ 처리)

#### 2. 배송 희망일 변경 시 변경 사유는 사전 협의된 메시지로만 처리
판매자희망일도착보장 주문건의 배송 희망일 변경 시 `changeReason` 필드(변경 사유) 값은 사전에 네이버와 협의된 문구로만 입력해주시기 바랍니다.

#### 3. 배송 희망일 변경이 가능한 조건
주문 조건: 도착보장일 또는 배송 상태에 따름
- ✅ '배송완료' 전까지 배송 희망일 변경 가능
- ✅ 주문건 내 도착보장일(`arrivalGuaranteeDate`) 기준 D+1 시점까지 배송 희망일 변경 가능
    - ❌ [도착보장일 D+2 시점] 또는 [배송완료 시점] - 어느 하나라도 해당하는 주문건은 배송 희망일 변경 불가
- 💡 도움말: 판매자는 발주 확인 이후에도 배송 희망일 변경 가능

### 발송 처리
- 대상 API: [주문] 발송 처리 (`POST /v1/pay-order/seller/product-orders/dispatch`)

API 요청 메시지 구성 시 '발송 택배사 ID(`deliveryCompanyCode`)'는 대상 주문 정보에서 제공하는 '이용 배송사 ID(`expectedDeliveryCompany`)'와 동일하게 지정해야 합니다.<br>
클레임 처리 역시 '수거 택배사 코드(`collectDeliveryCompany`)'와 '교환 재배송 택배사 코드(`reDeliveryCompany`)' 역시 주문 정보의 '이용 배송사 ID'를 지정해야 합니다.

#### 예시: 제공받은 주문 정보
```json
{
  "data": [
      {
          "productOrder": {
              "productOrderId": "2024101600000001",
              "expectedDeliveryCompany": "COMPANY"
          }
      }
  ]
}
```

#### 예시: 발송 처리 요청 메시지 구성
```json
{
    "dispatchProductOrders": [
        {
            "productOrderId": "2024101600000001",
            "deliveryMethod": "DELIVERY",
            "deliveryCompanyCode": "COMPANY",
            "trackingNumber": "A000001",
            "dispatchDate": "2024-10-16T04:00:00.000+09:00"
        }
    ]
}
```

## Appendix
### 이용 배송사 ID 범례
| 항목 | ID 코드 |
|---|---|
|바로스|`LETUS`|
|삼성전자물류|`SELC`|
|하우저|`HOWSER`|
|LG전자배송센터|`LGE`|

### 필드 노드: [상품] API 그룹
| 필드명 | 전체 노드 |
|---|---|
|`deliveryType`|originProduct.deliveryInfo.deliveryType|
|`deliveryAttributeType`|originProduct.deliveryInfo.deliveryAttributeType<br>(상품 목록 조회: contents[n].channelProducts.deliveryAttributeType)|
|`deliveryCompany`|originProduct.deliveryInfo.deliveryCompany|
|`outboundLocationId`|originProduct.deliveryInfo.outboundLocationId|
|`deliveryBundleGroupUsable`|originProduct.deliveryInfo.deliveryBundleGroupUsable|
|`installation`|originProduct.deliveryInfo.installation|
|`installationFee`|originProduct.deliveryInfo.installationFee|

### 필드 노드: [주문] API 그룹
#### 주문 조회
| 필드명 | 전체 노드<br>('상품 주문 상세 내역 조회' API) | 전체 노드<br>('조건형 상품 주문 상세 내역 조회' API) |
|---|---|---|
|`deliveryAttributeType`|data[n].productOrder.deliveryAttributeType|data.contents[n].productOrder.deliveryAttributeType|
|`expectedDeliveryCompany`|data[n].productOrder.expectedDeliveryCompany|data.contents[n].productOrder.expectedDeliveryCompany|
|`shippingDueDate`|data[n].productOrder.shippingDueDate|data.contents[n].productOrder.shippingDueDate|
|`arrivalGuaranteeDate`|data[n].productOrder.arrivalGuaranteeDate|data.contents[n].productOrder.arrivalGuaranteeDate|
|`hopeDeliveryYmd`|data[n].productOrder.hopeDelivery.hopeDeliveryYmd|data.contents[n].productOrder.hopeDelivery.hopeDeliveryYmd|
|`hopeDeliveryHm`|data[n].productOrder.hopeDelivery.hopeDeliveryHm|data.contents[n].productOrder.hopeDelivery.hopeDeliveryHm|

#### 발송 처리
| 필드명 | 전체 노드 |
|---|---|
|`deliveryCompanyCode`|dispatchProductOrders[n].deliveryCompanyCode|

### 판매자 물류 정보 조회
#### 이용 배송사 조회
- 대상 API: [판매자정보] 물류사 연동 정보 조회 (`GET /v1/logistics/logistics-companies`)

API 반환 내용 중 `logisticsCompanies[n].deliveryTypes` 필드로 "HOPE_SELLER_GUARANTEE" 값을 반환하는 경우 판매자희망일도착보장을 지원하는 배송사임을 표현합니다.

#### 창고 정보 조회
- 대상 API: [판매자정보] 판매자 창고 정보 조회 (`GET /v1/logistics/outbound-locations`)

API 반환 내용 중 `[n].mappings.deliveryType` 필드로 "HOPE_SELLER_GUARANTEE" 값을 반환하는 경우 판매자희망일도착보장 이용 창고 정보임을 표현합니다.

### API대행사 설정별 호출 가능한 API 그룹
API대행사 설정은 판매자가 직접 스마트스토어센터에서 설정해야 합니다.
- 스마트스토어센터(sell.smartstore.naver.com): 스토어관리 > (스토어 설정) API 관리

| 설정 항목 | [상품]<br>API 그룹 | [주문]<br>API 그룹 | [문의]<br>API 그룹 | [판매자정보]<br>API 그룹|
|---|---|---|---|---|
|'상품 API 대행사' 설정|✅|❌|⚠<sup>*</sup>|✅|
|'주문 API 대행사' 설정|❌|✅|⚠<sup>**</sup>|❌|

<sup>* 상품 문의 목록 조회 API, 상품 문의 답변 템플릿 목록 조회 API, 상품 문의 답변 등록/수정 API - 3개만 호출 가능<br>
** 고객 문의 답변 등록 API, 고객 문의 답변 수정 API, 고객 문의 조회 API - 3개만 호출 가능</sup>

---

_(마지막 변경일: 2024년 10월 22일)_