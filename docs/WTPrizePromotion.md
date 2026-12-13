# WTPrizePromotion


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**game_type** | [**WTPrizeGameType**](WTPrizeGameType.md) |  | 
**title** | **object** |  | 
**win_odds** | **object** |  | 
**prize_tiers** | **object** |  | 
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
**id** | **object** |  | 
**excluded_states** | **object** |  | [optional] 
**sponsor_terms_accepted_at** | **object** |  | [optional] 
**sponsor_address** | **object** |  | [optional] 
**sponsor_state** | **object** |  | [optional] 
**merchant_id** | **object** |  | 
**is_active** | **object** |  | 
**total_prize_pool_value** | **object** |  | 
**odds_disclosure** | **object** |  | 
**rules_updated_at** | **object** |  | [optional] 

## Example

```python
from wallet.models.wt_prize_promotion import WTPrizePromotion

# TODO update the JSON string below
json = "{}"
# create an instance of WTPrizePromotion from a JSON string
wt_prize_promotion_instance = WTPrizePromotion.from_json(json)
# print the JSON string representation of the object
print WTPrizePromotion.to_json()

# convert the object into a dict
wt_prize_promotion_dict = wt_prize_promotion_instance.to_dict()
# create an instance of WTPrizePromotion from a dict
wt_prize_promotion_form_dict = wt_prize_promotion.from_dict(wt_prize_promotion_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


