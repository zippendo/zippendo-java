

# GetOrder200ResponseReturnInfo

Return facts, on a return order only.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**originalOrder** | [**GetOrder200ResponseReturnInfoOriginalOrder**](GetOrder200ResponseReturnInfoOriginalOrder.md) |  |  |
|**approvalStatus** | [**ApprovalStatusEnum**](#ApprovalStatusEnum) | Whether the return waits for the merchant&#39;s approval. |  |
|**refundStatus** | [**RefundStatusEnum**](#RefundStatusEnum) | Where the refund for the return stands. |  |
|**fee** | [**GetOrder200ResponseReturnInfoFee**](GetOrder200ResponseReturnInfoFee.md) |  |  [optional] |
|**refund** | [**GetOrder200ResponseReturnInfoRefund**](GetOrder200ResponseReturnInfoRefund.md) |  |  [optional] |
|**sendYourself** | **Boolean** | The customer sends it themselves, so no return label is created for it. |  |
|**customerTrackingNumber** | **String** | The tracking number the customer added to a return they send themselves. |  |
|**decidedAt** | **String** | When it was approved or rejected (ISO 8601). |  |
|**rejectionReason** | **String** | Why it was rejected: used_or_worn, not_original_condition, missing_parts, outside_return_window, not_returnable or other. A return rejected before these existed may hold free text. |  |
|**rejectionNote** | **String** | The note sent to the customer with a rejection. |  |
|**receivedAt** | **String** | When it was marked as received (ISO 8601). |  |
|**lines** | [**List&lt;GetOrder200ResponseReturnInfoLinesInner&gt;**](GetOrder200ResponseReturnInfoLinesInner.md) | Why each line came back, and the condition it arrived in. |  |



## Enum: ApprovalStatusEnum

| Name | Value |
|---- | -----|
| NOT_REQUIRED | &quot;not_required&quot; |
| PENDING | &quot;pending&quot; |
| APPROVED | &quot;approved&quot; |
| REJECTED | &quot;rejected&quot; |



## Enum: RefundStatusEnum

| Name | Value |
|---- | -----|
| NOT_REFUNDED | &quot;not_refunded&quot; |
| PENDING | &quot;pending&quot; |
| REFUNDED | &quot;refunded&quot; |
| FAILED | &quot;failed&quot; |
| MANUAL | &quot;manual&quot; |



