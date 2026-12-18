# WTMerchantUpdate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**company_name** | **object** |  | [optional] 
**address1** | **object** |  | [optional] 
**address2** | **object** |  | [optional] 
**city** | **object** |  | [optional] 
**state** | **object** |  | [optional] 
**country** | **object** |  | [optional] 
**phone_number** | **object** |  | [optional] 
**zip** | **object** |  | [optional] 
**currency_abbreviation** | **object** |  | [optional] 

## Example

```python
from wallet.models.wt_merchant_update import WTMerchantUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of WTMerchantUpdate from a JSON string
wt_merchant_update_instance = WTMerchantUpdate.from_json(json)
# print the JSON string representation of the object
print WTMerchantUpdate.to_json()

# convert the object into a dict
wt_merchant_update_dict = wt_merchant_update_instance.to_dict()
# create an instance of WTMerchantUpdate from a dict
wt_merchant_update_form_dict = wt_merchant_update.from_dict(wt_merchant_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


