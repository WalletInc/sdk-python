# WTEmployeeAlertStatus

Whether the job an alert reports on succeeded. A NAMED union, so tsoa emits and validates the enum.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------

## Example

```python
from wallet.models.wt_employee_alert_status import WTEmployeeAlertStatus

# TODO update the JSON string below
json = "{}"
# create an instance of WTEmployeeAlertStatus from a JSON string
wt_employee_alert_status_instance = WTEmployeeAlertStatus.from_json(json)
# print the JSON string representation of the object
print WTEmployeeAlertStatus.to_json()

# convert the object into a dict
wt_employee_alert_status_dict = wt_employee_alert_status_instance.to_dict()
# create an instance of WTEmployeeAlertStatus from a dict
wt_employee_alert_status_form_dict = wt_employee_alert_status.from_dict(wt_employee_alert_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


