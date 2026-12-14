# WTSuperUserFreezeMerchantRequest

KAN-1514: why a super user froze a merchant, for the audit line.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason** | **object** |  | [optional] 

## Example

```python
from wallet.models.wt_super_user_freeze_merchant_request import WTSuperUserFreezeMerchantRequest

# TODO update the JSON string below
json = "{}"
# create an instance of WTSuperUserFreezeMerchantRequest from a JSON string
wt_super_user_freeze_merchant_request_instance = WTSuperUserFreezeMerchantRequest.from_json(json)
# print the JSON string representation of the object
print WTSuperUserFreezeMerchantRequest.to_json()

# convert the object into a dict
wt_super_user_freeze_merchant_request_dict = wt_super_user_freeze_merchant_request_instance.to_dict()
# create an instance of WTSuperUserFreezeMerchantRequest from a dict
wt_super_user_freeze_merchant_request_form_dict = wt_super_user_freeze_merchant_request.from_dict(wt_super_user_freeze_merchant_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


