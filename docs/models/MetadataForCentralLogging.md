# MetadataForCentralLogging


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created_date** | **datetime** | The ISO 8601 creation timestamp. | [optional] [readonly] 
**created_by** | **str** | Unique name of the identity that created the resource. | [optional] [readonly] 
**created_by_user_id** | **str** | Unique id of the identity that created the resource. | [optional] [readonly] 
**last_modified_date** | **datetime** | The ISO 8601 modified timestamp. | [optional] [readonly] 
**last_modified_by** | **str** | Unique name of the identity that last modified the resource. | [optional] [readonly] 
**last_modified_by_user_id** | **str** | Unique id of the identity that last modified the resource. | [optional] [readonly] 
**resource_urn** | **str** | Unique name of the resource. | [optional] [readonly] 
**grafana_endpoint** | **str** | The endpoint of the Grafana instance.  | [readonly] 

## Example

```python
from ionoscloud_logging.models.metadata_for_central_logging import MetadataForCentralLogging

# TODO update the JSON string below
json = "{}"
# create an instance of MetadataForCentralLogging from a JSON string
metadata_for_central_logging_instance = MetadataForCentralLogging.from_json(json)
# print the JSON string representation of the object
print(MetadataForCentralLogging.to_json())

# convert the object into a dict
metadata_for_central_logging_dict = metadata_for_central_logging_instance.to_dict()
# create an instance of MetadataForCentralLogging from a dict
metadata_for_central_logging_from_dict = MetadataForCentralLogging.from_dict(metadata_for_central_logging_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


