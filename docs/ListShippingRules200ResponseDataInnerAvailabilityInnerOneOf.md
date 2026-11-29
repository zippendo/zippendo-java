

# ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**type** | [**TypeEnum**](#TypeEnum) | Availability condition type |  |
|**match** | [**MatchEnum**](#MatchEnum) | &#x60;containsAny&#x60;: at least one cart item matches a listed SKU. &#x60;containsAll&#x60;: every listed SKU is in the cart. &#x60;containsNone&#x60;: no cart item matches a listed SKU. &#x60;containsOnly&#x60;: every cart item matches a listed SKU. |  |
|**skus** | **List&lt;String&gt;** | The SKUs the condition looks for |  |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| PRODUCTS | &quot;products&quot; |



## Enum: MatchEnum

| Name | Value |
|---- | -----|
| CONTAINS_ANY | &quot;containsAny&quot; |
| CONTAINS_ALL | &quot;containsAll&quot; |
| CONTAINS_NONE | &quot;containsNone&quot; |
| CONTAINS_ONLY | &quot;containsOnly&quot; |



