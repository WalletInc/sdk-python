# WTTwoFactorRecoveryCodes


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recovery_codes** | **object** |  | 

## Example

```python
from wallet.models.wt_two_factor_recovery_codes import WTTwoFactorRecoveryCodes

# TODO update the JSON string below
json = "{}"
# create an instance of WTTwoFactorRecoveryCodes from a JSON string
wt_two_factor_recovery_codes_instance = WTTwoFactorRecoveryCodes.from_json(json)
# print the JSON string representation of the object
print WTTwoFactorRecoveryCodes.to_json()

# convert the object into a dict
wt_two_factor_recovery_codes_dict = wt_two_factor_recovery_codes_instance.to_dict()
# create an instance of WTTwoFactorRecoveryCodes from a dict
wt_two_factor_recovery_codes_form_dict = wt_two_factor_recovery_codes.from_dict(wt_two_factor_recovery_codes_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


