# WTOpenNow


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_open** | **object** |  | 
**changes_at** | **object** |  | 
**changes_at_local** | **object** |  | 

## Example

```python
from wallet.models.wt_open_now import WTOpenNow

# TODO update the JSON string below
json = "{}"
# create an instance of WTOpenNow from a JSON string
wt_open_now_instance = WTOpenNow.from_json(json)
# print the JSON string representation of the object
print WTOpenNow.to_json()

# convert the object into a dict
wt_open_now_dict = wt_open_now_instance.to_dict()
# create an instance of WTOpenNow from a dict
wt_open_now_form_dict = wt_open_now.from_dict(wt_open_now_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


