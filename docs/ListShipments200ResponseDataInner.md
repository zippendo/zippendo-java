

# ListShipments200ResponseDataInner


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | Unique shipment identifier. |  |
|**reference** | **String** | Customer-facing shipment reference. |  |
|**type** | [**TypeEnum**](#TypeEnum) | Direction of the shipment relative to the organization. |  |
|**carrierSettings** | [**ListShipments200ResponseDataInnerCarrierSettings**](ListShipments200ResponseDataInnerCarrierSettings.md) |  |  |
|**status** | [**StatusEnum**](#StatusEnum) | Lifecycle status of the shipment. |  |
|**trackingStatus** | [**TrackingStatusEnum**](#TrackingStatusEnum) | The latest tracking status the carrier reported. Left out until the carrier reports one. |  [optional] |
|**brandId** | **String** | Brand this record belongs to, or null when it is organization-wide |  |
|**address** | [**ListShipments200ResponseDataInnerAddress**](ListShipments200ResponseDataInnerAddress.md) |  |  [optional] |
|**origin** | [**ListShipments200ResponseDataInnerOrigin**](ListShipments200ResponseDataInnerOrigin.md) |  |  |
|**destination** | [**ListShipments200ResponseDataInnerDestination**](ListShipments200ResponseDataInnerDestination.md) |  |  |
|**shippingRule** | [**ListShipments200ResponseDataInnerShippingRule**](ListShipments200ResponseDataInnerShippingRule.md) |  |  |
|**createdAt** | **String** | Timestamp when the shipment was created. |  |
|**updatedAt** | **String** | Timestamp when the shipment was last updated. |  |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| OUTBOUND | &quot;outbound&quot; |
| INBOUND | &quot;inbound&quot; |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| DRAFT | &quot;draft&quot; |
| PENDING | &quot;pending&quot; |
| PROCESSING | &quot;processing&quot; |
| DISPATCHED | &quot;dispatched&quot; |
| PARTLY_DISPATCHED | &quot;partly_dispatched&quot; |
| ERROR | &quot;error&quot; |
| CANCELLED | &quot;cancelled&quot; |
| ON_HOLD | &quot;on_hold&quot; |



## Enum: TrackingStatusEnum

| Name | Value |
|---- | -----|
| CREATED | &quot;created&quot; |
| AWAITING_PICKUP | &quot;awaiting_pickup&quot; |
| PICKED_UP | &quot;picked_up&quot; |
| IN_TRANSIT | &quot;in_transit&quot; |
| OUT_FOR_DELIVERY | &quot;out_for_delivery&quot; |
| READY_FOR_PICKUP | &quot;ready_for_pickup&quot; |
| DELIVERED | &quot;delivered&quot; |
| RETURNED | &quot;returned&quot; |
| EXCEPTION | &quot;exception&quot; |



