# SeatCount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **object** |  | 
**seats** | **object** |  | 

## Example

```python
from wallet.models.seat_count import SeatCount

# TODO update the JSON string below
json = "{}"
# create an instance of SeatCount from a JSON string
seat_count_instance = SeatCount.from_json(json)
# print the JSON string representation of the object
print SeatCount.to_json()

# convert the object into a dict
seat_count_dict = seat_count_instance.to_dict()
# create an instance of SeatCount from a dict
seat_count_form_dict = seat_count.from_dict(seat_count_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


