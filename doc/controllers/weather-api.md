# Weather API

```python
weather_api_controller = client.weather_api
```

## Class Name

`WeatherAPIController`

## Methods

* [Current Conditions](../../doc/controllers/weather-api.md#current-conditions)
* [Forecast Days](../../doc/controllers/weather-api.md#forecast-days)
* [Forecast Hours](../../doc/controllers/weather-api.md#forecast-hours)
* [History Hours](../../doc/controllers/weather-api.md#history-hours)


# Current Conditions

```python
def current_conditions(self,
                      location_latitude,
                      location_longitude,
                      units_system,
                      language_code)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location_latitude` | `str` | Query, Required | Required. The latitude for the location where weather is being requested |
| `location_longitude` | `str` | Query, Required | Required. The longitude for the location where weather is being requested |
| `units_system` | `str` | Query, Required | Optional. The units system to use for the returned weather conditions. If not provided, the returned weather conditions will be in the metric system (default = METRIC). |
| `language_code` | `str` | Query, Required | Optional. Allows the client to choose the language for the response. If data cannot be provided for that language, the API uses the closest match. Allowed values rely on the IETF BCP-47 standard. The default value is "en". |

## Response Type

`Any`

## Example Usage

```python
location_latitude = '<number>'

location_longitude = '<number>'

units_system = '<enum>'

language_code = '<string>'

result = weather_api_controller.current_conditions(
    location_latitude,
    location_longitude,
    units_system,
    language_code
)
print(result)
```


# Forecast Days

```python
def forecast_days(self,
                 location_latitude,
                 location_longitude,
                 page_size,
                 page_token,
                 days,
                 language_code)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location_latitude` | `str` | Query, Required | Required. The latitude to get the daily forecast for the requested location. |
| `location_longitude` | `str` | Query, Required | Required. The longitude to get the daily forecast for the requested location. |
| `page_size` | `str` | Query, Required | Optional. The maximum number of daily forecast records to return per page - a value from 1 to 10 (inclusive). The default value is 5. |
| `page_token` | `str` | Query, Required | Optional. A page token received from a previous request. It is used to retrieve the subsequent page. |
| `days` | `str` | Query, Required | Optional. Limits the amount of total days to fetch starting from the current day - a value from 1 to 10 (inclusive). The default value is the maximum allowed value of 10. |
| `language_code` | `str` | Query, Required | Optional. Allows the client to choose the language for the response. If data cannot be provided for that language, the API uses the closest match. Allowed values rely on the IETF BCP-47 standard. The default value is "en". |

## Response Type

`Any`

## Example Usage

```python
location_latitude = '<number>'

location_longitude = '<number>'

page_size = '<integer>'

page_token = '<string>'

days = '<integer>'

language_code = '<string>'

result = weather_api_controller.forecast_days(
    location_latitude,
    location_longitude,
    page_size,
    page_token,
    days,
    language_code
)
print(result)
```


# Forecast Hours

```python
def forecast_hours(self,
                  location_latitude,
                  location_longitude,
                  units_system,
                  page_size,
                  page_token,
                  days,
                  language_code)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location_latitude` | `str` | Query, Required | Required. The latitude to get the daily forecast for the requested location. |
| `location_longitude` | `str` | Query, Required | Required. The longitude to get the daily forecast for the requested location. |
| `units_system` | `str` | Query, Required | Optional. The units system to use for the returned weather conditions. If not provided, the returned weather conditions will be in the metric system (default = METRIC). |
| `page_size` | `str` | Query, Required | Optional. The maximum number of hourly forecast records to return per page - a value from 1 to 24 (inclusive). The default is the maximum allowed value of 24. |
| `page_token` | `str` | Query, Required | Optional. A page token received from a previous request. It is used to retrieve the subsequent page. |
| `days` | `str` | Query, Required | Optional. Limits the amount of total hours to fetch starting from the current hour - a value from 1 to 240 (inclusive). The default is the maximum allowed value of 240. |
| `language_code` | `str` | Query, Required | Optional. Allows the client to choose the language for the response. If data cannot be provided for that language, the API uses the closest match. Allowed values rely on the IETF BCP-47 standard. The default value is "en". |

## Response Type

`Any`

## Example Usage

```python
location_latitude = '<number>'

location_longitude = '<number>'

units_system = '<enum>'

page_size = '<integer>'

page_token = '<string>'

days = '<integer>'

language_code = '<string>'

result = weather_api_controller.forecast_hours(
    location_latitude,
    location_longitude,
    units_system,
    page_size,
    page_token,
    days,
    language_code
)
print(result)
```


# History Hours

```python
def history_hours(self,
                 location_latitude,
                 location_longitude,
                 units_system,
                 page_size,
                 page_token,
                 hours,
                 language_code)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location_latitude` | `str` | Query, Required | Required. The latitude to get the daily forecast for the requested location. |
| `location_longitude` | `str` | Query, Required | Required. The longitude to get the daily forecast for the requested location. |
| `units_system` | `str` | Query, Required | Optional. The units system to use for the returned weather conditions. If not provided, the returned weather conditions will be in the metric system (default = METRIC). |
| `page_size` | `str` | Query, Required | Optional. The maximum number of hourly historical records to return per page - a value from 1 to 24 (inclusive). The default is the maximum allowed value of 24. |
| `page_token` | `str` | Query, Required | Optional. A page token received from a previous request. It is used to retrieve the subsequent page. |
| `hours` | `str` | Query, Required | Optional. Limits the amount of total hours to fetch starting from the last hour - a from 1 to 24 (inclusive). The default is the maximum allowed value of 24. |
| `language_code` | `str` | Query, Required | Optional. Allows the client to choose the language for the response. If data cannot be provided for that language, the API uses the closest match. Allowed values rely on the IETF BCP-47 standard. The default value is "en". |

## Response Type

`Any`

## Example Usage

```python
location_latitude = '<number>'

location_longitude = '<number>'

units_system = '<enum>'

page_size = '<integer>'

page_token = '<string>'

hours = '<integer>'

language_code = '<string>'

result = weather_api_controller.history_hours(
    location_latitude,
    location_longitude,
    units_system,
    page_size,
    page_token,
    hours,
    language_code
)
print(result)
```

