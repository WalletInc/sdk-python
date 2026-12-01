# WTPrizePromotionCreateParams


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**game_type** | [**WTPrizeGameType**](WTPrizeGameType.md) |  | 
**title** | **object** |  | 
**win_odds** | **object** |  | [optional] 
**prize_tiers** | **object** |  | [optional] 
**items** | **object** |  | [optional] 
**no_restricted_items_attested** | **object** |  | [optional] 
**sponsor_terms_accepted** | **object** |  | [optional] 
**sponsor_legal_name** | **object** |  | [optional] 
**free_play_location** | **object** |  | [optional] 
**payment_design_id** | **object** |  | [optional] 
**per_guest_play_limit** | **object** |  | 
**play_limit_period** | [**WTPrizeGamePlayLimitPeriod**](WTPrizeGamePlayLimitPeriod.md) |  | 
**start_date** | **object** |  | 
**end_date** | **object** |  | 
**time_zone** | **object** |  | [optional] 
**trigger_type** | [**WTPrizeGameTrigger**](WTPrizeGameTrigger.md) |  | 
**minimum_age** | **object** |  | [optional] 
**registration_attested** | **object** |  | [optional] 
**large_pool_states** | [**WTPrizePromotionLargePoolStates**](WTPrizePromotionLargePoolStates.md) |  | [optional] 
**florida_new_york_registration_attested** | **object** |  | [optional] 
**placement** | [**WTPrizeGamePlacement**](WTPrizeGamePlacement.md) |  | [optional] 

## Example

```python
from wallet.models.wt_prize_promotion_create_params import WTPrizePromotionCreateParams

# TODO update the JSON string below
json = "{}"
# create an instance of WTPrizePromotionCreateParams from a JSON string
wt_prize_promotion_create_params_instance = WTPrizePromotionCreateParams.from_json(json)
# print the JSON string representation of the object
print WTPrizePromotionCreateParams.to_json()

# convert the object into a dict
wt_prize_promotion_create_params_dict = wt_prize_promotion_create_params_instance.to_dict()
# create an instance of WTPrizePromotionCreateParams from a dict
wt_prize_promotion_create_params_form_dict = wt_prize_promotion_create_params.from_dict(wt_prize_promotion_create_params_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


