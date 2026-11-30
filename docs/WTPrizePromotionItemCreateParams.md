# WTPrizePromotionItemCreateParams


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**label** | **object** |  | 
**retail_value_cents** | **object** |  | 
**odds_basis_points** | **object** |  | 
**quantity** | **object** |  | 
**claim_terms** | **object** |  | 
**claim_by_date** | **object** |  | 

## Example

```python
from wallet.models.wt_prize_promotion_item_create_params import WTPrizePromotionItemCreateParams

# TODO update the JSON string below
json = "{}"
# create an instance of WTPrizePromotionItemCreateParams from a JSON string
wt_prize_promotion_item_create_params_instance = WTPrizePromotionItemCreateParams.from_json(json)
# print the JSON string representation of the object
print WTPrizePromotionItemCreateParams.to_json()

# convert the object into a dict
wt_prize_promotion_item_create_params_dict = wt_prize_promotion_item_create_params_instance.to_dict()
# create an instance of WTPrizePromotionItemCreateParams from a dict
wt_prize_promotion_item_create_params_form_dict = wt_prize_promotion_item_create_params.from_dict(wt_prize_promotion_item_create_params_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


