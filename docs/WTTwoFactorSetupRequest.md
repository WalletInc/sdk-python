# WTTwoFactorSetupRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **object** |  | [optional] 

## Example

```python
from wallet.models.wt_two_factor_setup_request import WTTwoFactorSetupRequest

# TODO update the JSON string below
json = "{}"
# create an instance of WTTwoFactorSetupRequest from a JSON string
wt_two_factor_setup_request_instance = WTTwoFactorSetupRequest.from_json(json)
# print the JSON string representation of the object
print WTTwoFactorSetupRequest.to_json()

# convert the object into a dict
wt_two_factor_setup_request_dict = wt_two_factor_setup_request_instance.to_dict()
# create an instance of WTTwoFactorSetupRequest from a dict
wt_two_factor_setup_request_form_dict = wt_two_factor_setup_request.from_dict(wt_two_factor_setup_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


