# WTPrizeGameStateEntry


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**promotion_id** | **object** |  | 
**state** | [**WTPrizeGameState**](WTPrizeGameState.md) |  | 

## Example

```python
from wallet.models.wt_prize_game_state_entry import WTPrizeGameStateEntry

# TODO update the JSON string below
json = "{}"
# create an instance of WTPrizeGameStateEntry from a JSON string
wt_prize_game_state_entry_instance = WTPrizeGameStateEntry.from_json(json)
# print the JSON string representation of the object
print WTPrizeGameStateEntry.to_json()

# convert the object into a dict
wt_prize_game_state_entry_dict = wt_prize_game_state_entry_instance.to_dict()
# create an instance of WTPrizeGameStateEntry from a dict
wt_prize_game_state_entry_form_dict = wt_prize_game_state_entry.from_dict(wt_prize_game_state_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


