# WTTwoFactorSetup


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**secret** | **object** |  | 
**otpauth_url** | **object** |  | 
**qr_code_data_url** | **object** |  | 

## Example

```python
from wallet.models.wt_two_factor_setup import WTTwoFactorSetup

# TODO update the JSON string below
json = "{}"
# create an instance of WTTwoFactorSetup from a JSON string
wt_two_factor_setup_instance = WTTwoFactorSetup.from_json(json)
# print the JSON string representation of the object
print WTTwoFactorSetup.to_json()

# convert the object into a dict
wt_two_factor_setup_dict = wt_two_factor_setup_instance.to_dict()
# create an instance of WTTwoFactorSetup from a dict
wt_two_factor_setup_form_dict = wt_two_factor_setup.from_dict(wt_two_factor_setup_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


