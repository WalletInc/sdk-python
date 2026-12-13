# WTItemPhoto


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**media_url** | **object** |  | 
**alt_text** | **object** |  | [optional] 

## Example

```python
from wallet.models.wt_item_photo import WTItemPhoto

# TODO update the JSON string below
json = "{}"
# create an instance of WTItemPhoto from a JSON string
wt_item_photo_instance = WTItemPhoto.from_json(json)
# print the JSON string representation of the object
print WTItemPhoto.to_json()

# convert the object into a dict
wt_item_photo_dict = wt_item_photo_instance.to_dict()
# create an instance of WTItemPhoto from a dict
wt_item_photo_form_dict = wt_item_photo.from_dict(wt_item_photo_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


