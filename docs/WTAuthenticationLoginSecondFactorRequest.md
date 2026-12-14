# WTAuthenticationLoginSecondFactorRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mfa_challenge** | **object** |  | 
**mfa_code** | **object** |  | 
**sso_payload** | **object** |  | [optional] 
**sig_payload** | **object** |  | [optional] 

## Example

```python
from wallet.models.wt_authentication_login_second_factor_request import WTAuthenticationLoginSecondFactorRequest

# TODO update the JSON string below
json = "{}"
# create an instance of WTAuthenticationLoginSecondFactorRequest from a JSON string
wt_authentication_login_second_factor_request_instance = WTAuthenticationLoginSecondFactorRequest.from_json(json)
# print the JSON string representation of the object
print WTAuthenticationLoginSecondFactorRequest.to_json()

# convert the object into a dict
wt_authentication_login_second_factor_request_dict = wt_authentication_login_second_factor_request_instance.to_dict()
# create an instance of WTAuthenticationLoginSecondFactorRequest from a dict
wt_authentication_login_second_factor_request_form_dict = wt_authentication_login_second_factor_request.from_dict(wt_authentication_login_second_factor_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


