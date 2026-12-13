# WTRoomRateCreateParams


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
**sleeps** | **object** |  | [optional] 
**bed_type** | **object** |  | [optional] 
**room_size** | **object** |  | [optional] 
**room_size_unit** | [**RoomRateRoomSizeUnit**](RoomRateRoomSizeUnit.md) |  | [optional] 
**room_amenities** | **object** |  | [optional] 
**is_price_from** | **bool** |  | [optional] 

## Example

```python
from wallet.models.wt_room_rate_create_params import WTRoomRateCreateParams

# TODO update the JSON string below
json = "{}"
# create an instance of WTRoomRateCreateParams from a JSON string
wt_room_rate_create_params_instance = WTRoomRateCreateParams.from_json(json)
# print the JSON string representation of the object
print WTRoomRateCreateParams.to_json()

# convert the object into a dict
wt_room_rate_create_params_dict = wt_room_rate_create_params_instance.to_dict()
# create an instance of WTRoomRateCreateParams from a dict
wt_room_rate_create_params_form_dict = wt_room_rate_create_params.from_dict(wt_room_rate_create_params_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


