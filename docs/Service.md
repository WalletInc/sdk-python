# Service


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**age_restriction** | [**WTAgeRestriction**](WTAgeRestriction.md) |  | [optional] 
**id_check_on_handoff** | **object** |  | [optional] 
**is_sold_out** | **object** |  | [optional] 
**sold_out_until** | **object** |  | [optional] 
**fulfillment_modes** | **object** |  | [optional] 
**title** | **object** |  | 
**description** | **object** |  | 
**displayed_price** | **object** |  | [optional] 
**order_number** | **object** |  | 
**media_url** | **object** |  | [optional] 
**additional_info_url** | **object** |  | [optional] 
**action_type** | [**AmenityActionType**](AmenityActionType.md) |  | [optional] 
**photos** | **object** |  | [optional] 
**badge** | [**AmenityBadge**](AmenityBadge.md) |  | [optional] 
**show_from** | **object** |  | [optional] 
**show_until** | **object** |  | [optional] 
**duration_minutes** | **object** |  | [optional] 
**is_price_from** | **object** |  | [optional] 
**price_amount** | **object** |  | [optional] 
**currency** | **object** |  | [optional] 
**is_buyable** | **object** |  | [optional] 
**tax_behavior** | [**ProductTaxBehavior**](ProductTaxBehavior.md) |  | [optional] 
**id** | [**AmenityId**](AmenityId.md) |  | 
**created_at** | **object** |  | 
**updated_at** | **object** |  | 
**is_active** | **object** |  | 
**merchant_id** | **str** |  | 
**stripe_product_id** | **object** |  | [optional] 
**stripe_price_id** | **object** |  | [optional] 

## Example

```python
from wallet.models.service import Service

# TODO update the JSON string below
json = "{}"
# create an instance of Service from a JSON string
service_instance = Service.from_json(json)
# print the JSON string representation of the object
print Service.to_json()

# convert the object into a dict
service_dict = service_instance.to_dict()
# create an instance of Service from a dict
service_form_dict = service.from_dict(service_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


