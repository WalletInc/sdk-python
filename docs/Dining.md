# Dining


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **object** |  | 
**description** | **object** |  | 
**displayed_price** | **object** |  | [optional] 
**order_number** | **object** |  | 
**media_url** | **object** |  | [optional] 
**additional_info_url** | **object** |  | [optional] 
**action_type** | [**AmenityActionType**](AmenityActionType.md) |  | [optional] 
**photos** | **object** |  | [optional] 
**badge** | [**AmenityBadge**](AmenityBadge.md) |  | [optional] 
**show_from** | **object** |  | [optional] 
**show_until** | **object** |  | [optional] 
**hours** | [**AmenityHours**](AmenityHours.md) |  | [optional] 
**cuisine** | **object** |  | [optional] 
**price_level** | **object** |  | [optional] 
**dress_code** | [**DiningDressCode**](DiningDressCode.md) |  | [optional] 
**menu_url** | **object** |  | [optional] 
**id** | [**AmenityId**](AmenityId.md) |  | 
**created_at** | **object** |  | 
**updated_at** | **object** |  | 
**is_active** | **object** |  | 
**open_now** | [**AmenityOpenNow**](AmenityOpenNow.md) |  | [optional] 
**merchant_id** | **str** |  | 

## Example

```python
from wallet.models.dining import Dining

# TODO update the JSON string below
json = "{}"
# create an instance of Dining from a JSON string
dining_instance = Dining.from_json(json)
# print the JSON string representation of the object
print Dining.to_json()

# convert the object into a dict
dining_dict = dining_instance.to_dict()
# create an instance of Dining from a dict
dining_form_dict = dining.from_dict(dining_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


