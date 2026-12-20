# WTGuestAvailableCredit


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**credit_id** | **object** |  | 
**balance_cents** | **object** |  | 
**is_held** | **object** |  | 

## Example

```python
from wallet.models.wt_guest_available_credit import WTGuestAvailableCredit

# TODO update the JSON string below
json = "{}"
# create an instance of WTGuestAvailableCredit from a JSON string
wt_guest_available_credit_instance = WTGuestAvailableCredit.from_json(json)
# print the JSON string representation of the object
print WTGuestAvailableCredit.to_json()

# convert the object into a dict
wt_guest_available_credit_dict = wt_guest_available_credit_instance.to_dict()
# create an instance of WTGuestAvailableCredit from a dict
wt_guest_available_credit_form_dict = wt_guest_available_credit.from_dict(wt_guest_available_credit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


