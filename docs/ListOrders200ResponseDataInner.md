

# ListOrders200ResponseDataInner


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | Unique order ID. |  |
|**orderNumber** | **String** | Human-readable order number. |  |
|**customerName** | **String** | Customer full name. |  [optional] |
|**customerEmail** | **String** | Customer email address. |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) | Order fulfillment status derived from its shipments. |  |
|**type** | [**TypeEnum**](#TypeEnum) | Whether the order is a sale or a return of one. |  [optional] |
|**brandId** | **String** | Brand this record belongs to, or null when it is organization-wide |  |
|**subtotalAmount** | **BigDecimal** | Order subtotal before shipping and tax. |  [optional] |
|**totalAmount** | **BigDecimal** | Order grand total. |  [optional] |
|**currency** | **String** | ISO 4217 currency code. |  [optional] |
|**destination** | [**ListOrders200ResponseDataInnerDestination**](ListOrders200ResponseDataInnerDestination.md) |  |  |
|**shippingRule** | [**ListOrders200ResponseDataInnerShippingRule**](ListOrders200ResponseDataInnerShippingRule.md) |  |  |
|**shipmentCount** | **Integer** | Number of shipments created for the order. |  |
|**trackingStatus** | [**TrackingStatusEnum**](#TrackingStatusEnum) | Where the order&#39;s parcels are, from the tracking of its outbound shipments. With several shipments, an exception or a return shows first, then the shipment furthest behind. Left out while part of the order is not sent yet or has no tracking status. |  [optional] |
|**orderChannel** | [**ListOrders200ResponseDataInnerOrderChannel**](ListOrders200ResponseDataInnerOrderChannel.md) |  |  |
|**createdAt** | **String** | Creation timestamp (ISO 8601). |  |
|**updatedAt** | **String** | Last update timestamp (ISO 8601). |  |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| PENDING | &quot;pending&quot; |
| PROCESSING | &quot;processing&quot; |
| PARTIALLY_FULFILLED | &quot;partially_fulfilled&quot; |
| FULFILLED | &quot;fulfilled&quot; |
| ERROR | &quot;error&quot; |
| CANCELLED | &quot;cancelled&quot; |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| SALE | &quot;sale&quot; |
| RETURN | &quot;return&quot; |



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



