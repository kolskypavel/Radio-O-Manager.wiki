# ARDF JSON
ARDF JSON is a data format for storing ARDF competition data. The goal of the format is to provide a unified way for storing ARDF data in a human and machine readable way. The recommended file ending is _.ardfjs_

The current version of the format is **1.0**. 

ARDF Manager does not use all of the specified fields and ignores them during import.



## JSON Schema
Json schema is a standard way of describing desired structure of JSON data, which can be later used for validation. More information can be found [here](https://json-schema.org/).

```json

{
  "title": "ARDF JSON v1.0",
  "description": "Data standard for storing ARDF competition data",
  "type": "object",
  "properties": {
    "event_name": {
      "type": "string"
    },
    "event_date_start": {
      "type": "string",
      "format": "date-time",
      "description": "Start date of the event"
    },
    "event_date_end": {
      "type": "string",
      "format": "date-time",
      "description": "End date of the event"
    },
    "organiser": {
      "type": "string",
      "description": "Organising body - club / nation etc."
    },
    "race": {
      "type": "array",
      "items": {
        "type": "object",
        "id": " ",
        "description": "One race of the event",
        "properties": {
          "race_name": {
            "type": "string"
          },
          "race_datetime_start": {
            "type": "string",
            "description": "Time of 00",
            "format": "date-time"
          },
          "race_type": {
            "type": "integer"
          },
          "race_band": {
            "type": "integer"
          },
          "race_level": {
            "type": "integer"
          },
          "race_time_limit": {
            "type": "integer"
          }
        }
      }
    }
  }
}
```