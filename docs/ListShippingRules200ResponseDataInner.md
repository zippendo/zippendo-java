

# ListShippingRules200ResponseDataInner


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | Unique shipping rule identifier |  |
|**name** | **String** | Shipping rule name |  |
|**internalName** | **String** | Your own label for the rule in lists and pickers. Checkout shows &#x60;name&#x60;, never this. |  |
|**description** | **String** | Optional description |  |
|**translations** | [**Map&lt;String, ListShippingRules200ResponseDataInnerTranslationsValue&gt;**](ListShippingRules200ResponseDataInnerTranslationsValue.md) | Checkout name and description per language, keyed by ISO 639-1 language code |  |
|**direction** | [**DirectionEnum**](#DirectionEnum) | Whether this rule is for outbound or inbound (return) shipments |  |
|**carrierId** | **String** | Carrier ID |  |
|**productId** | **String** | Product ID from carrier |  |
|**services** | **List&lt;String&gt;** | List of selected services |  |
|**additionalParameters** | [**Map&lt;String, ListShippingRules200ResponseDataInnerAdditionalParametersValue&gt;**](ListShippingRules200ResponseDataInnerAdditionalParametersValue.md) | Carrier-specific extra parameters, keyed by the carrier parameter &#x60;key&#x60; from the product&#39;s &#x60;additionalParameters[].key&#x60;. |  |
|**addressId** | **String** | Sender address ID |  |
|**receivingCountries** | **List&lt;String&gt;** | List of supported country codes |  |
|**emailNotification** | **Boolean** | Send an email notification to the receiver |  |
|**phoneNotification** | **Boolean** | Send an SMS notification to the receiver |  |
|**minWeight** | **BigDecimal** | Minimum required weight in kg. Orders below this are excluded from the rule. |  |
|**maxWeight** | **BigDecimal** | Maximum allowed weight in kg. Orders exceeding this are excluded from the rule. |  |
|**minOrderValue** | **BigDecimal** | Minimum required order value in currency units. Orders below this are excluded from the rule. |  |
|**maxOrderValue** | **BigDecimal** | Maximum allowed order value in currency units. Orders exceeding this are excluded from the rule. |  |
|**conditions** | [**List&lt;ListShippingRules200ResponseDataInnerConditionsInner&gt;**](ListShippingRules200ResponseDataInnerConditionsInner.md) | Price tiers; when no &#x60;productConditions&#x60; entry matches, the cheapest tier the cart meets prices the rate |  |
|**availability** | [**List&lt;ListShippingRules200ResponseDataInnerAvailabilityInner&gt;**](ListShippingRules200ResponseDataInnerAvailabilityInner.md) | Conditions the cart must all meet for the rate to be offered, in addition to the weight and order value limits. |  |
|**productConditions** | [**List&lt;ListShippingRules200ResponseDataInnerProductConditionsInner&gt;**](ListShippingRules200ResponseDataInnerProductConditionsInner.md) | Price tiers on the products in the cart: SKUs and item sizes. The first one the cart matches prices the rate, ahead of the &#x60;conditions&#x60; tiers; the rate is offered when a tier in either list matches. |  |
|**generateProformaInvoice** | **Boolean** | Generate proforma invoice for shipments |  |
|**generateCommercialInvoice** | **Boolean** | Generate commercial invoice for international shipments |  |
|**generatePackingList** | **Boolean** | Generate a packing slip with parcel and item details |  |
|**autoPrintLabels** | **Boolean** | Automatically print labels when shipment is sent |  |
|**autoPrintDocuments** | **Boolean** | Automatically print documents when shipment is sent |  |
|**autoPrintTrigger** | [**AutoPrintTriggerEnum**](#AutoPrintTriggerEnum) | When automatic printing starts: &#x60;ON_BOOKING&#x60; prints as soon as the shipment is sent, &#x60;ON_SCAN&#x60; waits until the packing slip is scanned. |  |
|**labelPrinterId** | **String** | ID of the label printer |  |
|**documentPrinterId** | **String** | ID of the document printer |  |
|**returnShippingRuleId** | **String** | ID of the return shipping rule |  |
|**autoCreateReturnShipment** | **Boolean** | Automatically create and send a return shipment on dispatch |  |
|**orgId** | **String** | Owning organization ID |  |
|**brandId** | **String** | Brand this record belongs to, or null when it is organization-wide |  |
|**createdAt** | **String** | Creation timestamp (ISO 8601) |  |
|**updatedAt** | **String** | Last update timestamp (ISO 8601) |  |
|**carrier** | [**ListShippingRules200ResponseDataInnerCarrier**](ListShippingRules200ResponseDataInnerCarrier.md) |  |  |
|**address** | [**ListAddresses200ResponseDataInner**](ListAddresses200ResponseDataInner.md) |  |  |
|**labelPrinter** | [**ListShippingRules200ResponseDataInnerLabelPrinter**](ListShippingRules200ResponseDataInnerLabelPrinter.md) |  |  [optional] |
|**documentPrinter** | [**ListShippingRules200ResponseDataInnerLabelPrinter**](ListShippingRules200ResponseDataInnerLabelPrinter.md) |  |  [optional] |
|**returnShippingRule** | [**ListShippingRules200ResponseDataInnerReturnShippingRule**](ListShippingRules200ResponseDataInnerReturnShippingRule.md) |  |  [optional] |



## Enum: DirectionEnum

| Name | Value |
|---- | -----|
| OUTBOUND | &quot;outbound&quot; |
| INBOUND | &quot;inbound&quot; |



## Enum: AutoPrintTriggerEnum

| Name | Value |
|---- | -----|
| ON_BOOKING | &quot;ON_BOOKING&quot; |
| ON_SCAN | &quot;ON_SCAN&quot; |



