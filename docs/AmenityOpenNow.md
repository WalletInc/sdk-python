# AmenityOpenNow


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_open** | **object** |  | 
**changes_at** | **object** |  | 
**changes_at_local** | **object** |  | 

## Example

```python
from wallet.models.amenity_open_now import AmenityOpenNow

# TODO update the JSON string below
json = "{}"
# create an instance of AmenityOpenNow from a JSON string
amenity_open_now_instance = AmenityOpenNow.from_json(json)
# print the JSON string representation of the object
print AmenityOpenNow.to_json()

# convert the object into a dict
amenity_open_now_dict = amenity_open_now_instance.to_dict()
# create an instance of AmenityOpenNow from a dict
amenity_open_now_form_dict = amenity_open_now.from_dict(amenity_open_now_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


