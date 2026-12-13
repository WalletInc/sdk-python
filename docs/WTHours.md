# WTHours


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**time_zone** | **object** |  | 
**regular** | **object** |  | 
**special** | **object** |  | [optional] 

## Example

```python
from wallet.models.wt_hours import WTHours

# TODO update the JSON string below
json = "{}"
# create an instance of WTHours from a JSON string
wt_hours_instance = WTHours.from_json(json)
# print the JSON string representation of the object
print WTHours.to_json()

# convert the object into a dict
wt_hours_dict = wt_hours_instance.to_dict()
# create an instance of WTHours from a dict
wt_hours_form_dict = wt_hours.from_dict(wt_hours_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


