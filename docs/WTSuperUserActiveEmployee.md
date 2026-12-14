# WTSuperUserActiveEmployee

KAN-1514: one admin-portal user signed in right now (an open portal tab on any API pod). Super users only.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**employee_id** | **str** |  | 
**first_name** | **str** |  | [optional] 
**last_name** | **str** |  | [optional] 
**email** | **str** |  | [optional] 
**merchant_id** | **str** |  | 
**company_name** | **str** |  | [optional] 
**plan_nickname** | **str** |  | [optional] 
**is_frozen** | **bool** |  | 
**connected_at** | **object** | When their oldest open portal tab connected (ISO 8601) | 
**ip** | **str** |  | [optional] 
**host** | **object** | The portal host the tab was opened on (wall.et or a merchant&#39;s own domain) | [optional] 
**is_wallet_staff** | **object** | A Wallet super user (staff), who is never offered a Freeze button | 

## Example

```python
from wallet.models.wt_super_user_active_employee import WTSuperUserActiveEmployee

# TODO update the JSON string below
json = "{}"
# create an instance of WTSuperUserActiveEmployee from a JSON string
wt_super_user_active_employee_instance = WTSuperUserActiveEmployee.from_json(json)
# print the JSON string representation of the object
print WTSuperUserActiveEmployee.to_json()

# convert the object into a dict
wt_super_user_active_employee_dict = wt_super_user_active_employee_instance.to_dict()
# create an instance of WTSuperUserActiveEmployee from a dict
wt_super_user_active_employee_form_dict = wt_super_user_active_employee.from_dict(wt_super_user_active_employee_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


