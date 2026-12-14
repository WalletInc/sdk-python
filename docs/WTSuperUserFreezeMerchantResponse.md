# WTSuperUserFreezeMerchantResponse

KAN-1514: what a freeze did.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**frozen** | **bool** |  | 
**already_frozen** | **object** | It was already frozen; this call changed nothing except signing its staff out again | 
**purged** | **object** | The merchant&#39;s cached record was purged, so the freeze is read at once | 
**sockets_closed** | **object** | Open portal tabs closed on this pod at once; other pods close theirs within 30 seconds | 
**sessions_ended** | **object** | Live sessions of the merchant&#39;s staff that were expired now (kept, not deleted); null if they could not be read | 

## Example

```python
from wallet.models.wt_super_user_freeze_merchant_response import WTSuperUserFreezeMerchantResponse

# TODO update the JSON string below
json = "{}"
# create an instance of WTSuperUserFreezeMerchantResponse from a JSON string
wt_super_user_freeze_merchant_response_instance = WTSuperUserFreezeMerchantResponse.from_json(json)
# print the JSON string representation of the object
print WTSuperUserFreezeMerchantResponse.to_json()

# convert the object into a dict
wt_super_user_freeze_merchant_response_dict = wt_super_user_freeze_merchant_response_instance.to_dict()
# create an instance of WTSuperUserFreezeMerchantResponse from a dict
wt_super_user_freeze_merchant_response_form_dict = wt_super_user_freeze_merchant_response.from_dict(wt_super_user_freeze_merchant_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


