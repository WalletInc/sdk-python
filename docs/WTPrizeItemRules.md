# WTPrizeItemRules


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**max_label_length** | **object** |  | 
**max_claim_terms_length** | **object** |  | 
**value_terms** | **object** |  | 
**restricted_terms** | **object** |  | 
**max_prize_pool_value_cents** | **object** |  | [optional] 

## Example

```python
from wallet.models.wt_prize_item_rules import WTPrizeItemRules

# TODO update the JSON string below
json = "{}"
# create an instance of WTPrizeItemRules from a JSON string
wt_prize_item_rules_instance = WTPrizeItemRules.from_json(json)
# print the JSON string representation of the object
print WTPrizeItemRules.to_json()

# convert the object into a dict
wt_prize_item_rules_dict = wt_prize_item_rules_instance.to_dict()
# create an instance of WTPrizeItemRules from a dict
wt_prize_item_rules_form_dict = wt_prize_item_rules.from_dict(wt_prize_item_rules_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


