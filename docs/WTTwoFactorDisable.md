# WTTwoFactorDisable


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**password** | **object** |  | 
**code** | **object** |  | 

## Example

```python
from wallet.models.wt_two_factor_disable import WTTwoFactorDisable

# TODO update the JSON string below
json = "{}"
# create an instance of WTTwoFactorDisable from a JSON string
wt_two_factor_disable_instance = WTTwoFactorDisable.from_json(json)
# print the JSON string representation of the object
print WTTwoFactorDisable.to_json()

# convert the object into a dict
wt_two_factor_disable_dict = wt_two_factor_disable_instance.to_dict()
# create an instance of WTTwoFactorDisable from a dict
wt_two_factor_disable_form_dict = wt_two_factor_disable.from_dict(wt_two_factor_disable_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


