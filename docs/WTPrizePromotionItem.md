# WTPrizePromotionItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**label** | **object** |  | 
**retail_value_cents** | **object** |  | 
**odds_basis_points** | **object** |  | 
**quantity** | **object** |  | 
**claim_terms** | **object** |  | 
**claim_by_date** | **object** |  | 
**id** | **object** |  | 
**remaining** | **object** |  | 
**advertisement_credit_id** | **object** |  | [optional] 

## Example

```python
from wallet.models.wt_prize_promotion_item import WTPrizePromotionItem

# TODO update the JSON string below
json = "{}"
# create an instance of WTPrizePromotionItem from a JSON string
wt_prize_promotion_item_instance = WTPrizePromotionItem.from_json(json)
# print the JSON string representation of the object
print WTPrizePromotionItem.to_json()

# convert the object into a dict
wt_prize_promotion_item_dict = wt_prize_promotion_item_instance.to_dict()
# create an instance of WTPrizePromotionItem from a dict
wt_prize_promotion_item_form_dict = wt_prize_promotion_item.from_dict(wt_prize_promotion_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


