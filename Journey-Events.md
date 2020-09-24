# Journey Events

This document describes journey events in the Book A Secure Move Api.

## JourneyStart

### Description

Marks when the Journey started.

### Attributes

Common attributes, only

### Request Example

`POST /api/events`

```json
{
  "data": {
    "type": "events",
    "attributes": {
      "event_type": "JourneyStart",
      "occurred_at": "2020-06-16T10:20:30+01:00",
      "recorded_at": "2020-06-16T10:20:30+01:00",
      "notes": ""
    },
    "relationships": {
      "eventable": { "type": "journeys", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
    }
  }
}
```

### Validations

Common validations, only

### Triggers

Updates the journey state to `in_progress`

### Reporting feed structure

```json
{
  "id": "00699c3d-b4db-4e9d-858c-36f81aa19815",
  "type": "JourneyStart",
  "actioned_by": "serco",
  "notes": "",
  "created_at": "2020-06-16T10:20:30+01:00",
  "updated_at": "2020-06-16T10:20:30+01:00",
  "occurred_at": "2020-06-16T10:20:30+01:00",
  "recorded_at": "2020-06-16T10:20:30+01:00",
  "eventable_id": "fe052500-fe13-4dbe-b90b-edb879b75559",
  "eventable_type": "Journey",
  "details": {}
}

```

## JourneyCancel

### Description

Cancel the journey.

### Attributes

Common attributes, only

### Request Example

```json
{
  "data": {
    "type": "events",
    "attributes": {
      "event_type": "JourneyCancel",
      "occurred_at": "2020-06-16T10:20:30+01:00",
      "recorded_at": "2020-06-16T10:20:30+01:00",
      "notes": ""
    },
    "relationships": {
      "eventable": { "type": "journeys", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
    }
  }
}
```

### Validations

Common validations, only

### Triggers

Updates the journey status to cancelled

### Reporting feed structure

```json
{
  "id": "00699c3d-b4db-4e9d-858c-36f81aa19815",
  "type": "JourneyCancel",
  "actioned_by": "serco",
  "notes": "",
  "created_at": "2020-06-16T10:20:30+01:00",
  "updated_at": "2020-06-16T10:20:30+01:00",
  "occurred_at": "2020-06-16T10:20:30+01:00",
  "recorded_at": "2020-06-16T10:20:30+01:00",
  "eventable_id": "fe052500-fe13-4dbe-b90b-edb879b75559",
  "eventable_type": "Journey",
  "details": {}
}
```

## JourneyComplete

Complete a journey. Completed journeys will be processed using the Journey Price Catalog
for billing.

### Description

### Attributes

Common attributes, only

### Request Example

```json
{
  "data": {
    "type": "events",
    "attributes": {
      "event_type": "JourneyComplete",
      "occurred_at": "2020-06-16T10:20:30+01:00",
      "recorded_at": "2020-06-16T10:20:30+01:00",
      "notes": ""
    },
    "relationships": {
      "eventable": { "type": "journeys", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
    }
  }
}
 ```

### Validations

Common validations, only

### Triggers

Updates the journey status to `completed`

### Reporting feed structure

```json
{
  "id": "00699c3d-b4db-4e9d-858c-36f81aa19815",
  "type": "JourneyComplete",
  "actioned_by": "serco",
  "notes": "",
  "created_at": "2020-06-16T10:20:30+01:00"
  "updated_at": "2020-06-16T10:20:30+01:00",
  "occurred_at": "2020-06-16T10:20:30+01:00",
  "recorded_at": "2020-06-16T10:20:30+01:00",
  "eventable_id": "fe052500-fe13-4dbe-b90b-edb879b75559",
  "eventable_type": "Journey",
  "details": {}
}
```

## JourneyLockout

### Description

Indicates failure to move person to destination due to a lockout.

### Attributes

`from_location` - The location the person was locked out from.

### Request Example

```json
{
  "data": {
    "type": "events",
    "attributes": {
      "event_type": "JourneyLockout",
      "occurred_at": "2020-06-16T10:20:30+01:00",
      "recorded_at": "2020-06-16T10:20:30+01:00",
      "notes": ""
    },
    "relationships": {
      "eventable": { "type": "journeys", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
      "from_location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
    }
  }
}
```
### Validations

`from_location` must be present in relationships.

### Triggers

None

### Reporting feed structure

`POST /api/events`

```json
{
  "id": "00699c3d-b4db-4e9d-858c-36f81aa19815",
  "type": "JourneyLockout",
  "actioned_by": "serco",
  "notes": "",
  "created_at": "2020-06-16T10:20:30+01:00",
  "updated_at": "2020-06-16T10:20:30+01:00",
  "occurred_at": "2020-06-16T10:20:30+01:00",
  "recorded_at": "2020-06-16T10:20:30+01:00",
  "eventable_id": "fe052500-fe13-4dbe-b90b-edb879b75559",
  "eventable_type": "Journey",
  "details": {
     "from_location_type": "prison",
     "from_location": "HMPEP"
  }
}
```

## JourneyLodgingStart

### Description

Indicates the start of when a person entered a lodging location.

### Attributes

`to_location` - The lodging location (typically the to_location of the Journey).

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "JourneyLodging",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": ""
     },
     "relationships": {
       "eventable": { "type": "journeys", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "to_location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

`to_location` must be present in relationships.

### Triggers

None

### Reporting feed structure

```json
{
  "id": "00699c3d-b4db-4e9d-858c-36f81aa19815",
  "event_type": "JourneyLodgingStart",
  "actioned_by": "serco",
  "notes": "",
  "created_at": "2020-06-16T10:20:30+01:00",
  "updated_at": "2020-06-16T10:20:30+01:00",
  "occurred_at": "2020-06-16T10:20:30+01:00",
  "recorded_at": "2020-06-16T10:20:30+01:00",
  "eventable_id": "fe052500-fe13-4dbe-b90b-edb879b75559",
  "eventable_type": "Journey",
  "details": {
     "to_location_type": "prison",
     "to_location": "HMPEP",
  }
}
```

## JourneyLodgingEnd

### Description

Indicates the end of when a person left a lodging location.

### Attributes

`to_location` - The lodging location (typically the to_location of the Journey).

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "JourneyLodging",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": ""
     },
     "relationships": {
       "eventable": { "type": "journeys", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "to_location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

`to_location` must be present in relationships.

### Triggers

None

### Reporting feed structure

```json
{
  "id": "00699c3d-b4db-4e9d-858c-36f81aa19815",
  "event_type": "JourneyLodgingEnd",
  "actioned_by": "serco",
  "notes": "",
  "created_at": "2020-06-16T10:20:30+01:00",
  "updated_at": "2020-06-16T10:20:30+01:00",
  "occurred_at": "2020-06-16T10:20:30+01:00",
  "recorded_at": "2020-06-16T10:20:30+01:00",
  "eventable_id": "fe052500-fe13-4dbe-b90b-edb879b75559",
  "eventable_type": "Journey",
  "details": {
     "to_location_type": "prison",
     "to_location": "HMPEP",
  }
}
```

## JourneyPersonBoardVehicle

### Description
### Attributes
### Request Example
### Validations
### Triggers
### Reporting feed structure

## JourneyPersonLeaveVehicle

### Description

Person leaves escort vehicle.

### Attributes

None

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "JourneyPersonLeaveVehicle",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": ""
     },
     "relationships": {
       "eventable": { "type": "journeys", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

None

### Triggers

None

## JourneyReadyToExit

### Description

Escort vehicle loaded and ready to exit from the Designated location.

### Attributes

None

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "JourneyReadyToExit",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": ""
     },
     "relationships": {
       "eventable": { "type": "journeys", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

None

### Triggers

None

## JourneyExitThroughOuterGate

### Description

The vehicle exited through the outer gate.

### Attributes

None

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "JourneyExitThroughOuterGate",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": ""
     },
     "relationships": {
       "eventable": { "type": "journeys", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

None

### Triggers

None

## JourneyArriveAtOuterGate

### Description

The vehicle for the current journey has arrived at the outer gate.

### Attributes

None

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "JourneyArriveAtOuterGate",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": ""
     },
     "relationships": {
       "eventable": { "type": "journeys", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

None

### Triggers

None

## JourneyAdmitThroughOuterGate

### Description

The vehicle was admitted through the outer gate of journey end location.

### Attributes

`vehicle_reg` - the registration of the vehicle that was admitted through the outer gate. Required for reporting
`supplier_personnel_id` - the unique identifier of the personnel driving the vehicle

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "JourneyAdmitThroughOuterGate",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {
         "vehicle_reg": "BD51 SMR",
         "supplier_personnel_id": "1234",
       },
     },
     "relationships": {
       "eventable": { "type": "journeys", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

`vehicle_reg` must be present in attributes.

### Triggers

None

## JourneyHandoverToDestination

### Description

Person admitted to the Reception/Custody area of a designated location

### Attributes

`supplier_personnel_id` - the unique identifier of the personnel handing over the person

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "JourneyHandoverToDestination",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {
         "supplier_personnel_id": "1234",
       },
     },
     "relationships": {
       "eventable": { "type": "journeys", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

None

### Triggers

None