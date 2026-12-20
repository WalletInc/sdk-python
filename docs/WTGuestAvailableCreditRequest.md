# WTGuestAvailableCreditRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**phone_verification_token** | **object** |  | 
**merchant_id** | **object** |  | 

## Example

```python
from wallet.models.wt_guest_available_credit_request import WTGuestAvailableCreditRequest

# TODO update the JSON string below
json = "{}"
# create an instance of WTGuestAvailableCreditRequest from a JSON string
wt_guest_available_credit_request_instance = WTGuestAvailableCreditRequest.from_json(json)
# print the JSON string representation of the object
print WTGuestAvailableCreditRequest.to_json()

# convert the object into a dict
wt_guest_available_credit_request_dict = wt_guest_available_credit_request_instance.to_dict()
# create an instance of WTGuestAvailableCreditRequest from a dict
wt_guest_available_credit_request_form_dict = wt_guest_available_credit_request.from_dict(wt_guest_available_credit_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


