# Journey Events

This document describes journey events in the Book A Secure Move Api.

## JourneyStart

### Description

Starting a journey will change the `proposed` journey state to `in_progress`.

Journey events do not alter the parent move associated with the journey: additional API calls may be necessary to complete or cancel the move.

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

## JourneyCancel

### Description

Cancelling a journey will change the journey state from `in_progress` to `cancelled`.

Journey events _do not_ alter the parent move associated with the journey: additional API calls may be necessary to complete or cancel the move.

### Attributes

Common attributes, only

### Request Example

`POST /api/events`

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

## JourneyComplete

### Description

Completing a journey will change the journey state from `in_progress` to `completed`.

Journey events _do not_ alter the parent move associated with the journey: additional API calls may be necessary to complete or cancel the move.
for billing.


### Attributes

Common attributes, only

### Request Example

`POST /api/events`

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

## JourneyLockout

### Description

Recording a lockout event does not change the journey's state. After recording the lockout, the journey should be completed or cancelled and additional journey records created to a new location.

### Attributes

- `from_location` - The location the person was locked out from.

### Request Example

`POST /api/events`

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

- `from_location` must be present in relationships.

### Triggers

None

## JourneyLodging

### Description

Recording a lodging event does not change the journey's state and is purely an auditing event.

### Attributes

- `to_location` - The location the person was lodging in.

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

- `from_location` must be present in relationships.

### Triggers

None

## JourneyPersonBoardVehicle

### Description

Indicates the moment when the person was expected to board the vehicle.


### Attributes

- `vehicle_reg` - the registration of the vehicle that was boarded. Required for reporting
- `vehicle_type` - indicates the type of the vehicle being boarded.

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "JourneyPersonBoardVehicle",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {
         "vehicle_reg": "BD51 SMR",
         "vehicle_type": "mpv"
       }
     },
     "relationships": {
       "eventable": { "type": "journeys", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

- `vehicle_type` - presence, one of cellular, mpv, other
- `vehicle_reg` - presence

### Triggers

## JourneyPersonLeaveVehicle

### Description

Person leaves escort vehicle.

### Attributes

Common attributes, only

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

Common validations, only

### Triggers

None

## JourneyReadyToExit

### Description

Escort vehicle loaded and ready to exit from the Designated location.

### Attributes

Common attributes, only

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

Common validations, only

### Triggers

None

## JourneyReject

### Description

Rejecting a journey will change the `proposed` journey state to `rejected`.

Journey events do not alter the parent move associated with the journey: additional API calls may be necessary to complete or cancel the move.

### Attributes

Common attributes, only

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "JourneyReject",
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

Changes the state of a journey from `proposed` to `rejected`

## JourneyExitThroughOuterGate

### Description

The vehicle exited through the outer gate.

### Attributes

Common attributes, only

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

Common validations, only

### Triggers

None

## JourneyArriveAtOuterGate

### Description

The vehicle for the current journey has arrived at the outer gate.

### Attributes

Common attributes, only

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

Common validations, only

### Triggers

None

## JourneyAdmitThroughOuterGate

### Description

The vehicle was admitted through the outer gate of journey end location.

### Attributes

- `vehicle_reg` - the registration of the vehicle that was admitted through the outer gate. Required for reporting
- `supplier_personnel_number` - the unique identifier of the personnel driving the vehicle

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
         "supplier_personnel_number": "1234",
       },
     },
     "relationships": {
       "eventable": { "type": "journeys", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

- `vehicle_reg` must be present in attributes.

### Triggers

None

## JourneyHandoverToDestination

### Description

Person admitted to the Reception/Custody area of a designated location

### Attributes

- `supplier_personnel_number` - the unique identifier of the personnel handing over the person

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
         "supplier_personnel_number": "1234",
       },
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

None

## JourneyUncancel

### Description

Uncancelling a journey will revert the `cancelled` journey state to `in_progress`.

Journey events do not alter the parent move associated with the journey: additional API calls may be necessary to complete or cancel the move.

### Attributes

Common attributes, only

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "JourneyUncancel",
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

Changes a journey's state from `cancelled` to `in_progress`

## JourneyUncomplete

### Description

Uncompleting a journey will revert the `completed` journey state back to `in_progress`.

Journey events do not alter the parent move associated with the journey: additional API calls may be necessary to complete or cancel the move.

### Attributes

Common attributes, only

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "JourneyUncomplete",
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

Changes a journey's state from `completed` to `in_progress`

## JourneyChangeVehicle

### Description

Reflects a change in vehicle for pricing purposes. Usually after a [PersonMoveVehicleBrokeDown](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Incident-Events#personmovevehiclebrokedown) or [PersonMoveVehicleSystemsFailed](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Incident-Events#personmovevehiclesystemsfailed) event a change of vehicle happens. Use this event to capture when this event occurs and needs to be stored.

### Attributes

- `vehicle_reg` - The registration of the vehicle
- `previous_vehicle_reg` - The registration of the vehicle that needed replacing

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "JourneyChangeVehicle",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {
         "vehicle_reg": "BD51 SMR",
         "previous_vehicle_reg": "XA13 LYE"
       }
     },
     "relationships": {
       "eventable": { "type": "journeys", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

- `vehicle_reg` - presence
- `previous_vehicle_reg` - presence

### Triggers

Updates the Journey `vehicle_registration` attribute which gets reflected in the JPC price calculations.
