# WTTwoFactorStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **object** |  | 
**required** | **object** |  | 
**recovery_codes_remaining** | **object** |  | 

## Example

```python
from wallet.models.wt_two_factor_status import WTTwoFactorStatus

# TODO update the JSON string below
json = "{}"
# create an instance of WTTwoFactorStatus from a JSON string
wt_two_factor_status_instance = WTTwoFactorStatus.from_json(json)
# print the JSON string representation of the object
print WTTwoFactorStatus.to_json()

# convert the object into a dict
wt_two_factor_status_dict = wt_two_factor_status_instance.to_dict()
# create an instance of WTTwoFactorStatus from a dict
wt_two_factor_status_form_dict = wt_two_factor_status.from_dict(wt_two_factor_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


