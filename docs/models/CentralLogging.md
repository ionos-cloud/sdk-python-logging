# CentralLogging

Central logging is a feature that allows you to use other products to send logs to a central location. This is useful for logging and analyzing logs from multiple sources. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** | The status of the central logging. If &#x60;true&#x60;, the central logging is enabled. If &#x60;false&#x60;, the central logging is disabled.  | [default to False]

## Example

```python
from ionoscloud_logging.models.central_logging import CentralLogging

# TODO update the JSON string below
json = "{}"
# create an instance of CentralLogging from a JSON string
central_logging_instance = CentralLogging.from_json(json)
# print the JSON string representation of the object
print(CentralLogging.to_json())

# convert the object into a dict
central_logging_dict = central_logging_instance.to_dict()
# create an instance of CentralLogging from a dict
central_logging_from_dict = CentralLogging.from_dict(central_logging_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


