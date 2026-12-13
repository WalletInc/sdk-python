# AmenityHours


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**time_zone** | **object** |  | 
**regular** | **object** |  | 
**special** | **object** |  | [optional] 

## Example

```python
from wallet.models.amenity_hours import AmenityHours

# TODO update the JSON string below
json = "{}"
# create an instance of AmenityHours from a JSON string
amenity_hours_instance = AmenityHours.from_json(json)
# print the JSON string representation of the object
print AmenityHours.to_json()

# convert the object into a dict
amenity_hours_dict = amenity_hours_instance.to_dict()
# create an instance of AmenityHours from a dict
amenity_hours_form_dict = amenity_hours.from_dict(amenity_hours_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


