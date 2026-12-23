# WTEmployeeAlertServiceCreate

An alert sent by an internal service (imex, membership). `status` rides only on the LIVE alert the portal shows as it arrives; it is not stored, so the alert list does not return it (KAN-1582).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**employee_id** | **str** |  | 
**title** | **str** |  | 
**message** | **str** |  | 
**s3_bucket** | **str** |  | [optional] 
**s3_key** | **str** |  | [optional] 
**file_size_bytes** | **float** |  | [optional] 
**status** | [**WTEmployeeAlertStatus**](WTEmployeeAlertStatus.md) |  | [optional] 

## Example

```python
from wallet.models.wt_employee_alert_service_create import WTEmployeeAlertServiceCreate

# TODO update the JSON string below
json = "{}"
# create an instance of WTEmployeeAlertServiceCreate from a JSON string
wt_employee_alert_service_create_instance = WTEmployeeAlertServiceCreate.from_json(json)
# print the JSON string representation of the object
print WTEmployeeAlertServiceCreate.to_json()

# convert the object into a dict
wt_employee_alert_service_create_dict = wt_employee_alert_service_create_instance.to_dict()
# create an instance of WTEmployeeAlertServiceCreate from a dict
wt_employee_alert_service_create_form_dict = wt_employee_alert_service_create.from_dict(wt_employee_alert_service_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


