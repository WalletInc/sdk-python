# WTTicketImportStarted

A ticket import that has been queued. The result arrives later as an alert to the employee who started it: either every row was imported, or none was and the alert links a file listing the rows to fix.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**import_id** | **object** |  | 

## Example

```python
from wallet.models.wt_ticket_import_started import WTTicketImportStarted

# TODO update the JSON string below
json = "{}"
# create an instance of WTTicketImportStarted from a JSON string
wt_ticket_import_started_instance = WTTicketImportStarted.from_json(json)
# print the JSON string representation of the object
print WTTicketImportStarted.to_json()

# convert the object into a dict
wt_ticket_import_started_dict = wt_ticket_import_started_instance.to_dict()
# create an instance of WTTicketImportStarted from a dict
wt_ticket_import_started_form_dict = wt_ticket_import_started.from_dict(wt_ticket_import_started_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


