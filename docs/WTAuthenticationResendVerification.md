# WTAuthenticationResendVerification


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email** | **object** |  | 
**turnstile_token** | **str** |  | [optional] 

## Example

```python
from wallet.models.wt_authentication_resend_verification import WTAuthenticationResendVerification

# TODO update the JSON string below
json = "{}"
# create an instance of WTAuthenticationResendVerification from a JSON string
wt_authentication_resend_verification_instance = WTAuthenticationResendVerification.from_json(json)
# print the JSON string representation of the object
print WTAuthenticationResendVerification.to_json()

# convert the object into a dict
wt_authentication_resend_verification_dict = wt_authentication_resend_verification_instance.to_dict()
# create an instance of WTAuthenticationResendVerification from a dict
wt_authentication_resend_verification_form_dict = wt_authentication_resend_verification.from_dict(wt_authentication_resend_verification_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


