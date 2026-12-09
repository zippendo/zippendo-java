

# GetOrder200ResponseReturnInfoLinesInner


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**orderLineId** | **String** | Line on the return order. |  |
|**returnOfOrderLineId** | **String** | The sale&#39;s line it returns. |  |
|**reasonId** | **String** | Return reason. |  |
|**comment** | **String** | What the customer wrote. |  |
|**condition** | [**ConditionEnum**](#ConditionEnum) | Condition the returned item arrived in. |  |
|**photoIds** | **List&lt;String&gt;** | IDs of the photos the customer attached to this line, oldest first. |  [optional] |



## Enum: ConditionEnum

| Name | Value |
|---- | -----|
| RESTOCK | &quot;restock&quot; |
| DAMAGED | &quot;damaged&quot; |
| MISSING | &quot;missing&quot; |



