# WTGamingUpdateParams


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **object** |  | 
**description** | **object** |  | 
**displayed_price** | **object** |  | [optional] 
**order_number** | **int** |  | 
**media_url** | **str** |  | [optional] 
**additional_info_url** | **object** |  | [optional] 
**action_type** | [**AmenityActionType**](AmenityActionType.md) |  | [optional] 
**photos** | **object** |  | [optional] 
**badge** | [**AmenityBadge**](AmenityBadge.md) |  | [optional] 
**show_from** | **object** |  | [optional] 
**show_until** | **object** |  | [optional] 
**hours** | [**AmenityHours**](AmenityHours.md) |  | [optional] 
**age_limit** | [**GamingAgeLimit**](GamingAgeLimit.md) |  | [optional] 
**game_type** | **object** |  | [optional] 
**min_bet_cents** | **object** |  | [optional] 
**max_bet_cents** | **object** |  | [optional] 
**location** | **object** |  | [optional] 

## Example

```python
from wallet.models.wt_gaming_update_params import WTGamingUpdateParams

# TODO update the JSON string below
json = "{}"
# create an instance of WTGamingUpdateParams from a JSON string
wt_gaming_update_params_instance = WTGamingUpdateParams.from_json(json)
# print the JSON string representation of the object
print WTGamingUpdateParams.to_json()

# convert the object into a dict
wt_gaming_update_params_dict = wt_gaming_update_params_instance.to_dict()
# create an instance of WTGamingUpdateParams from a dict
wt_gaming_update_params_form_dict = wt_gaming_update_params.from_dict(wt_gaming_update_params_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


