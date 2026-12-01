# WTMemberUpdateParams


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**member_id** | **object** | Member ID as represented by the merchant | 
**first_name** | **object** | An optional first name of the member | [optional] 
**last_name** | **object** | An optional last name of the member | [optional] 
**membership_tier_id** | **str** |  | 
**mobile_number** | **object** |  | 
**email** | **object** |  | 
**birthday** | **object** | Represents the date of birth of the member. Defaults to 0000-00-00, which represents that the date of birth has not been configured | 
**points_accrued** | **object** |  | [optional] 

## Example

```python
from wallet.models.wt_member_update_params import WTMemberUpdateParams

# TODO update the JSON string below
json = "{}"
# create an instance of WTMemberUpdateParams from a JSON string
wt_member_update_params_instance = WTMemberUpdateParams.from_json(json)
# print the JSON string representation of the object
print WTMemberUpdateParams.to_json()

# convert the object into a dict
wt_member_update_params_dict = wt_member_update_params_instance.to_dict()
# create an instance of WTMemberUpdateParams from a dict
wt_member_update_params_form_dict = wt_member_update_params.from_dict(wt_member_update_params_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


