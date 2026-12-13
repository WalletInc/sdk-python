# WTServiceUpdateParams


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**age_restriction** | [**WTAgeRestriction**](WTAgeRestriction.md) |  | [optional] 
**id_check_on_handoff** | **bool** |  | [optional] 
**is_sold_out** | **bool** |  | [optional] 
**sold_out_until** | **datetime** |  | [optional] 
**fulfillment_modes** | **object** |  | [optional] 
**title** | **object** |  | 
**description** | **object** |  | 
**displayed_price** | **object** |  | [optional] 
**order_number** | **int** |  | 
**media_url** | **str** |  | [optional] 
**additional_info_url** | **object** |  | [optional] 
**action_type** | [**AmenityActionType**](AmenityActionType.md) |  | [optional] 
**photos** | **object** |  | [optional] 
**badge** | [**AmenityBadge**](AmenityBadge.md) |  | [optional] 
**show_from** | **object** |  | [optional] 
**show_until** | **object** |  | [optional] 
**duration_minutes** | **object** |  | [optional] 
**is_price_from** | **bool** |  | [optional] 
**price_amount** | **int** |  | [optional] 
**currency** | **object** |  | [optional] 
**is_buyable** | **bool** |  | [optional] 
**tax_behavior** | [**ProductTaxBehavior**](ProductTaxBehavior.md) |  | [optional] 

## Example

```python
from wallet.models.wt_service_update_params import WTServiceUpdateParams

# TODO update the JSON string below
json = "{}"
# create an instance of WTServiceUpdateParams from a JSON string
wt_service_update_params_instance = WTServiceUpdateParams.from_json(json)
# print the JSON string representation of the object
print WTServiceUpdateParams.to_json()

# convert the object into a dict
wt_service_update_params_dict = wt_service_update_params_instance.to_dict()
# create an instance of WTServiceUpdateParams from a dict
wt_service_update_params_form_dict = wt_service_update_params.from_dict(wt_service_update_params_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


