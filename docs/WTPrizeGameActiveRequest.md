# WTPrizeGameActiveRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**game_type** | [**WTPrizeGameType**](WTPrizeGameType.md) |  | 
**phone_verification_token** | **object** |  | [optional] 

## Example

```python
from wallet.models.wt_prize_game_active_request import WTPrizeGameActiveRequest

# TODO update the JSON string below
json = "{}"
# create an instance of WTPrizeGameActiveRequest from a JSON string
wt_prize_game_active_request_instance = WTPrizeGameActiveRequest.from_json(json)
# print the JSON string representation of the object
print WTPrizeGameActiveRequest.to_json()

# convert the object into a dict
wt_prize_game_active_request_dict = wt_prize_game_active_request_instance.to_dict()
# create an instance of WTPrizeGameActiveRequest from a dict
wt_prize_game_active_request_form_dict = wt_prize_game_active_request.from_dict(wt_prize_game_active_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


