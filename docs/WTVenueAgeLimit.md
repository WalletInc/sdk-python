# WTVenueAgeLimit

The minimum guest age shown on a venue. Display only: it does not gate a purchase (that is `WTAgeRestriction`).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------

## Example

```python
from wallet.models.wt_venue_age_limit import WTVenueAgeLimit

# TODO update the JSON string below
json = "{}"
# create an instance of WTVenueAgeLimit from a JSON string
wt_venue_age_limit_instance = WTVenueAgeLimit.from_json(json)
# print the JSON string representation of the object
print WTVenueAgeLimit.to_json()

# convert the object into a dict
wt_venue_age_limit_dict = wt_venue_age_limit_instance.to_dict()
# create an instance of WTVenueAgeLimit from a dict
wt_venue_age_limit_form_dict = wt_venue_age_limit.from_dict(wt_venue_age_limit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


