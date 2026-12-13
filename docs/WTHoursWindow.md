# WTHoursWindow


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start** | **object** |  | 
**end** | **object** |  | 

## Example

```python
from wallet.models.wt_hours_window import WTHoursWindow

# TODO update the JSON string below
json = "{}"
# create an instance of WTHoursWindow from a JSON string
wt_hours_window_instance = WTHoursWindow.from_json(json)
# print the JSON string representation of the object
print WTHoursWindow.to_json()

# convert the object into a dict
wt_hours_window_dict = wt_hours_window_instance.to_dict()
# create an instance of WTHoursWindow from a dict
wt_hours_window_form_dict = wt_hours_window.from_dict(wt_hours_window_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


