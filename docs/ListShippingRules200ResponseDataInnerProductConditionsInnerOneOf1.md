

# ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf1


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**type** | [**TypeEnum**](#TypeEnum) | Condition type discriminator |  |
|**match** | [**MatchEnum**](#MatchEnum) | &#x60;allItemsFit&#x60;: every cart item has all three sides and fits within the size, in any orientation. &#x60;anyItemExceeds&#x60;: at least one item&#39;s known sides do not fit. An item without dimensions counts as neither. |  |
|**lengthCm** | **BigDecimal** | Length in cm |  |
|**widthCm** | **BigDecimal** | Width in cm |  |
|**heightCm** | **BigDecimal** | Height in cm |  |
|**shippingPrice** | **BigDecimal** | Shipping price when the condition matches |  |
|**currency** | **String** | ISO 4217 currency code |  |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| DIMENSIONS | &quot;dimensions&quot; |



## Enum: MatchEnum

| Name | Value |
|---- | -----|
| ALL_ITEMS_FIT | &quot;allItemsFit&quot; |
| ANY_ITEM_EXCEEDS | &quot;anyItemExceeds&quot; |



