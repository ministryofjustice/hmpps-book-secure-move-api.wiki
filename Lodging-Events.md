
## LodgingCreate

### Description

Indicates that an overnight lodging is planned to take place during a move.

### Attributes

- `start_date` - The date that the lodging will start
- `end_date` - The date that the lodging will end
- `location` - The location that the lodging will take place at

### Request Example

```json
{
  "data": {
    "type": "events",
    "attributes": {
      "occurred_at": "2020-12-03T10:51:29+00:00",
      "recorded_at": "2020-12-03T10:51:29+00:00",
      "notes": "Additional information about this event",
      "details": {
        "start_date": "2020-12-03",
        "end_date": "2020-12-05"
      },
      "event_type": "LodgingCreate"
    },
    "relationships": {
      "eventable": {
        "data": {
          "type": "moves",
          "id": "83f4379b-f77f-428c-ba81-fe94bc27e5bc"
        }
      },
      "location": {
        "data": {
          "id": "deb9ae4c-39f4-40ab-a1a7-2a88bd7fbad4",
          "type": "locations"
        }
      }
    }
  }
}
```

### Validations

- `authorised_at` - optional, iso8601 date time
- `authorised_by` - presence, one of PMU, CDM, Other

### Triggers

None

## LodgingUpdate

### Description

Indicates that the details of an overnight lodging have changed.

### Attributes

- `start_date` - The date that the lodging will start
- `end_date` - The date that the lodging will end
- `location` - The location that the lodging will take place at

### Request Example

```json
{
  "data": {
    "type": "events",
    "attributes": {
      "occurred_at": "2020-12-03T10:51:29+00:00",
      "recorded_at": "2020-12-03T10:51:29+00:00",
      "notes": "Additional information about this event",
      "details": {
        "start_date": "2020-12-03",
        "end_date": "2020-12-05"
      },
      "event_type": "LodgingUpdate"
    },
    "relationships": {
      "eventable": {
        "data": {
          "type": "moves",
          "id": "83f4379b-f77f-428c-ba81-fe94bc27e5bc"
        }
      },
      "location": {
        "data": {
          "id": "deb9ae4c-39f4-40ab-a1a7-2a88bd7fbad4",
          "type": "locations"
        }
      }
    }
  }
}
```

### Validations

- `authorised_at` - optional, iso8601 date time
- `authorised_by` - presence, one of PMU, CDM, Other

### Triggers

None

## LodgingCancel

### Description

Indicates that an overnight lodging has been cancelled for a move.

### Attributes

- `start_date` - The date that the lodging will start
- `end_date` - The date that the lodging will end
- `location` - The location that the lodging will take place at

### Request Example

```json
{
  "data": {
    "type": "events",
    "attributes": {
      "occurred_at": "2020-12-03T10:51:29+00:00",
      "recorded_at": "2020-12-03T10:51:29+00:00",
      "notes": "Additional information about this event",
      "details": {
        "start_date": "2020-12-03",
        "end_date": "2020-12-05"
      },
      "event_type": "LodgingCancel"
    },
    "relationships": {
      "eventable": {
        "data": {
          "type": "moves",
          "id": "83f4379b-f77f-428c-ba81-fe94bc27e5bc"
        }
      },
      "location": {
        "data": {
          "id": "deb9ae4c-39f4-40ab-a1a7-2a88bd7fbad4",
          "type": "locations"
        }
      }
    }
  }
}
```

### Validations

- `authorised_at` - optional, iso8601 date time
- `authorised_by` - presence, one of PMU, CDM, Other

### Triggers

None