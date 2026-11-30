# WTPrizeGameItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **object** |  | 
**label** | **object** |  | 
**retail_value_cents** | **object** |  | 
**odds_basis_points** | **object** |  | 
**current_odds_basis_points** | **object** |  | 
**quantity** | **object** |  | 
**remaining** | **object** |  | 
**claim_terms** | **object** |  | 
**claim_by_date** | **object** |  | 

## Example

```python
from wallet.models.wt_prize_game_item import WTPrizeGameItem

# TODO update the JSON string below
json = "{}"
# create an instance of WTPrizeGameItem from a JSON string
wt_prize_game_item_instance = WTPrizeGameItem.from_json(json)
# print the JSON string representation of the object
print WTPrizeGameItem.to_json()

# convert the object into a dict
wt_prize_game_item_dict = wt_prize_game_item_instance.to_dict()
# create an instance of WTPrizeGameItem from a dict
wt_prize_game_item_form_dict = wt_prize_game_item.from_dict(wt_prize_game_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


