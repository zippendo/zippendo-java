

# ListShippingRules200ResponseDataInnerConditionsInnerOneOf2


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**type** | [**TypeEnum**](#TypeEnum) | Condition type discriminator |  |
|**priceType** | [**PriceTypeEnum**](#PriceTypeEnum) | Which cart value the condition compares. &#x60;subtotal&#x60; is the sum of item price × quantity; &#x60;total&#x60; is the &#x60;totalPriceCents&#x60; sent to the shipping quote endpoint, or the subtotal when it is not sent. Checkout rates compare both against the order value the webshop sends. |  |
|**min** | **BigDecimal** | Minimum cart value (inclusive) |  |
|**max** | **BigDecimal** | Maximum cart value (inclusive) |  |
|**shippingPrice** | **BigDecimal** | Shipping price when condition matches |  |
|**currency** | **String** | ISO 4217 currency code |  |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| PRICE_RANGE | &quot;priceRange&quot; |



## Enum: PriceTypeEnum

| Name | Value |
|---- | -----|
| SUBTOTAL | &quot;subtotal&quot; |
| TOTAL | &quot;total&quot; |



