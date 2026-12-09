

# GetOrder200ResponseReturnOrdersInner


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**orderId** | **String** | The return order&#39;s ID. |  |
|**orderNumber** | **String** | The return order&#39;s number. |  |
|**stage** | [**StageEnum**](#StageEnum) | needs_approval: waits for the merchant&#39;s decision; open: approved or needing no approval, not yet received; received: marked received; rejected: rejected. |  |
|**sendYourself** | **Boolean** | The customer sends it themselves. |  |
|**originalOrder** | [**GetOrder200ResponseReturnInfoOriginalOrder**](GetOrder200ResponseReturnInfoOriginalOrder.md) |  |  |
|**customerName** | **String** | Customer name. |  |
|**customerEmail** | **String** | Customer email. |  |
|**itemCount** | **Integer** | Units coming back. |  |
|**reasons** | **List&lt;String&gt;** | The reasons given, in the portal&#39;s default language, each once. |  |
|**totalAmount** | **BigDecimal** | What the returned items cost. |  |
|**currency** | **String** | Currency of the amount. |  |
|**shipmentStatus** | **String** | Status of its first return shipment, or null without one. |  |
|**createdAt** | **String** | When the return was made (ISO 8601). |  |
|**receivedAt** | **String** | When it was marked received (ISO 8601). |  |
|**status** | **String** | The return order&#39;s status. |  |



## Enum: StageEnum

| Name | Value |
|---- | -----|
| NEEDS_APPROVAL | &quot;needs_approval&quot; |
| OPEN | &quot;open&quot; |
| RECEIVED | &quot;received&quot; |
| REJECTED | &quot;rejected&quot; |



