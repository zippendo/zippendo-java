

# ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf1


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**type** | [**TypeEnum**](#TypeEnum) | Availability condition type |  |
|**match** | [**MatchEnum**](#MatchEnum) | &#x60;allItemsFit&#x60;: every cart item fits within the size, in any orientation. &#x60;anyItemExceeds&#x60;: at least one item does not. Items without dimensions count as fitting. |  |
|**lengthCm** | **BigDecimal** | Length in cm |  |
|**widthCm** | **BigDecimal** | Width in cm |  |
|**heightCm** | **BigDecimal** | Height in cm |  |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| DIMENSIONS | &quot;dimensions&quot; |



## Enum: MatchEnum

| Name | Value |
|---- | -----|
| ALL_ITEMS_FIT | &quot;allItemsFit&quot; |
| ANY_ITEM_EXCEEDS | &quot;anyItemExceeds&quot; |



