# WTPerformanceCreateParams


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **object** |  | 
**body** | **object** |  | 
**start_date_time** | **datetime** |  | 
**price** | **object** |  | 
**url** | **object** |  | 
**action_type** | [**AmenityActionType**](AmenityActionType.md) |  | [optional] 
**photos** | **object** |  | [optional] 
**badge** | [**AmenityBadge**](AmenityBadge.md) |  | [optional] 
**show_from** | **object** |  | [optional] 
**show_until** | **object** |  | [optional] 
**end_date_time** | **object** |  | [optional] 
**order_number** | **object** |  | 
**is_sold_out** | **object** | Denotes if the event has been sold out | 
**media_url** | **str** |  | [optional] 
**payment_design_id** | **str** |  | [optional] 
**max_comp_tickets** | **float** |  | [optional] 
**ticket_expiration_date_time** | **datetime** |  | [optional] 
**redemption_instructions** | **str** |  | [optional] 

## Example

```python
from wallet.models.wt_performance_create_params import WTPerformanceCreateParams

# TODO update the JSON string below
json = "{}"
# create an instance of WTPerformanceCreateParams from a JSON string
wt_performance_create_params_instance = WTPerformanceCreateParams.from_json(json)
# print the JSON string representation of the object
print WTPerformanceCreateParams.to_json()

# convert the object into a dict
wt_performance_create_params_dict = wt_performance_create_params_instance.to_dict()
# create an instance of WTPerformanceCreateParams from a dict
wt_performance_create_params_form_dict = wt_performance_create_params.from_dict(wt_performance_create_params_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


