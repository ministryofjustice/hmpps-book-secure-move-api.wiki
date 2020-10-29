# Incident Events

This page documents events that can be created about incidents that might happen during a move in the Book A Secure Move API.

## PersonMoveVehicleBrokeDown

### Description

Indicates a breakdown event and the exact `postcode` of the event. If a change of vehicle was necessary, please indicate the
new/old vehicle registrations using the [JourneyChangeVehicle](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Journey-Events#journeychangevehicle) event.

Use the `notes` to indicate the reason for the breakdown.

Please use the common `occurred_at` attribute to indicate the closest date time to when the incident was expected to have occurred.

### Attributes

- `supplier_personnel_numbers` - A list of supplier personnel indicators that were involved with the incident
- `vehicle_reg` - The registration of the vehicle
- `reported_at` - The date time the incident was reported
- `location` - The location the incident occurred or the destination the vehicle was headed
- `postcode` - The exact postcode where the incident occurred
- `fault_classification` - Indicates who is at fault for this incident.

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PersonMoveVehicleBrokeDown",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {
         "supplier_personnel_numbers": ["FOOABCD123", "FOOABCD124"],
         "vehicle_reg": "BD51 SMR",
         "reported_at": "2020-06-16T10:20:30+01:00",
         "postcode": "SW1W 0NY",
         "fault_classification": "investigation"
       }
     },
     "relationships": {
       "eventable": { "type": "moves", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

- `supplier_personnel_numbers` - presence
- `vehicle_reg` - presence
- `reported_at` - presence, iso8601 date
- `location` - presence, is an existing location identifier
- `postcode` - presence, must be a valid UK postcode
- `fault_classification` - presence, one of 'was_not_supplier', 'supplier', or 'investigation'

### Triggers

None

## PersonMoveVehicleSystemsFailed

### Description

This event indicates a system failure in the vehicle. It may or may not lead to a breakdown and/or change of vehicle event.

Use the `notes` attribute to give more detail about the systems failure.

### Attributes

- `supplier_personnel_numbers` - A list of supplier personnel indicators that were involved with the incident
- `vehicle_reg` - The registration of the vehicle
- `reported_at` - The date time the incident was reported
- `location` - The location the incident occurred or the destination the vehicle was headed
- `postcode` - The exact postcode where the incident occurred
- `fault_classification` - Indicates who is at fault for this incident.

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PersonMoveVehicleSystemsFailed",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {
         "supplier_personnel_numbers": ["FOOABCD123", "FOOABCD124"],
         "vehicle_reg": "BD51 SMR",
         "reported_at": "2020-06-16T10:20:30+01:00",
         "postcode": "SW1W 0NY",
         "fault_classification": "investigation"
       }
     },
     "relationships": {
       "eventable": { "type": "moves", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

- `supplier_personnel_numbers` - presence
- `vehicle_reg` - presence
- `reported_at` - presence, iso8601 date
- `location` - presence, is an existing location identifier
- `postcode` - presence, must be a valid UK postcode
- `fault_classification` - presence, one of 'was_not_supplier', 'supplier', or 'investigation'

### Triggers

None

## PersonMovePersonEscapedKpi

### Description

Person Escaped - KPI breach

### Attributes

- `supplier_personnel_numbers` - A list of supplier personnel indicators that were involved with the incident
- `vehicle_reg` - The registration of the vehicle
- `reported_at` - The date time the incident was reported
- `location` - The location the incident occurred or the destination the vehicle was headed
- `fault_classification` - Indicates who is at fault for this incident.

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PersonMovePersonEscapedKpi",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {
         "supplier_personnel_numbers": ["FOOABCD123", "FOOABCD124"],
         "vehicle_reg": "BD51 SMR",
         "reported_at": "2020-06-16T10:20:30+01:00",
         "fault_classification": "investigation"
       }
     },
     "relationships": {
       "eventable": { "type": "moves", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

- `supplier_personnel_numbers` - presence
- `reported_at` - presence, iso8601 date
- `location` - presence, is an existing location identifier
- `vehicle_reg` - optional, required if escape was from the supplier vehicle
- `fault_classification` - presence, one of 'was_not_supplier', 'supplier', or 'investigation'

### Triggers

None

## PersonMovePersonEscaped

### Description

Person Escaped - no KPI breach

### Attributes

- `supplier_personnel_numbers` - A list of supplier personnel indicators that were involved with the incident
- `vehicle_reg` - The registration of the vehicle
- `reported_at` - The date time the incident was reported
- `location` - The location the incident occurred or the destination the vehicle was headed
- `fault_classification` - Indicates who is at fault for this incident.

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PersonMovePersonEscaped",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {
         "supplier_personnel_numbers": ["FOOABCD123", "FOOABCD124"],
         "vehicle_reg": "BD51 SMR",
         "reported_at": "2020-06-16T10:20:30+01:00",
         "fault_classification": "investigation"
       }
     },
     "relationships": {
       "eventable": { "type": "moves", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

- `supplier_personnel_numbers` - presence
- `reported_at` - presence, iso8601 date
- `location` - presence, is an existing location identifier
- `vehicle_reg` - optional, required if escape was from the supplier vehicle
- `fault_classification` - presence, one of 'was_not_supplier', 'supplier', or 'investigation'

### Triggers

None

## PersonMoveReleasedError

### Description

Person was released and moved due to an error.

Please use the `notes` attribute to indicate the reason for the error.

### Attributes

- `supplier_personnel_numbers` - A list of supplier personnel indicators that were involved with the incident
- `vehicle_reg` - The registration of the vehicle
- `reported_at` - The date time the incident was reported
- `location` - The location the incident occurred or the destination the vehicle was headed
- `fault_classification` - Indicates who is at fault for this incident.

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PersonMoveReleasedError",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {
         "supplier_personnel_numbers": ["FOOABCD123", "FOOABCD124"],
         "vehicle_reg": "BD51 SMR",
         "reported_at": "2020-06-16T10:20:30+01:00",
         "fault_classification": "investigation"
       }
     },
     "relationships": {
       "eventable": { "type": "moves", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

- `supplier_personnel_numbers` - presence
- `reported_at` - presence, iso8601 date
- `location` - presence, is an existing location identifier
- `fault_classification` - presence, one of 'was_not_supplier', 'supplier', or 'investigation'

### Triggers

None

## PersonMoveUsedForce

### Description

Person had force used against them during a move.

Please use the `notes` attribute to indicate the details of the force used.

### Attributes

- `supplier_personnel_numbers` - A list of supplier personnel indicators that were involved with the incident
- `vehicle_reg` - The registration of the vehicle
- `reported_at` - The date time the incident was reported
- `location` - The location the incident occurred or the destination the vehicle was headed
- `fault_classification` - Indicates who is at fault for this incident.

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PersonMoveUsedForce",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "The prisoner refused to enter the vehicle when being moved to designated location.",
       "details": {
         "supplier_personnel_numbers": ["FOOABCD123"],
         "vehicle_reg": "BD51 SMR",
         "reported_at": "2020-06-16T10:20:30+01:00",
         "fault_classification": "investigation"
       }
     },
     "relationships": {
       "eventable": { "type": "moves", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

- `supplier_personnel_numbers` - presence
- `reported_at` - presence, iso8601 date
- `location` - presence, is an existing location identifier
- `vehicle_reg` - optional, required if force was applied in a supplier vehicle
- `fault_classification` - presence, one of 'was_not_supplier', 'supplier', or 'investigation'

### Triggers

None

## PersonMoveAssault

### Description

Person assaulted supplier staff at some point during a move.

Please use the `notes` attribute to indicate the details of the assault.

### Attributes

- `supplier_personnel_numbers` - A list of supplier personnel indicators that were involved with the incident
- `vehicle_reg` - The registration of the vehicle
- `reported_at` - The date time the incident was reported
- `location` - The location the incident occurred or the destination the vehicle was headed
- `fault_classification` - Indicates who is at fault for this incident.

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PersonMoveAssault",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "Prisoner struck staff when medication was given.",
       "details": {
         "supplier_personnel_numbers": ["FOOABCD123"],
         "vehicle_reg": "BD51 SMR",
         "reported_at": "2020-06-16T10:20:30+01:00",
         "fault_classification": "investigation"
       }
     },
     "relationships": {
       "eventable": { "type": "moves", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

- `supplier_personnel_numbers` - presence
- `reported_at` - presence, iso8601 date
- `location` - presence, is an existing location identifier
- `vehicle_reg` - optional, required if assault was in the supplier vehicle
- `fault_classification` - presence, one of 'was_not_supplier', 'supplier', or 'investigation'

### Triggers

None

## PersonMoveDeathInCustody

### Description

Event that indicates that the person died in the custody of the supplier.

Please use the `notes` attribute to indicate any additional information that is relevant.

### Attributes

- `supplier_personnel_numbers` - A list of supplier personnel indicators that were involved with the incident
- `vehicle_reg` - The registration of the vehicle
- `reported_at` - The date time the incident was reported
- `location` - The location the incident occurred or the destination the vehicle was headed
- `fault_classification` - Indicates who is at fault for this incident.

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PersonMoveDeathInCustody",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "Prisoner had heart attack on way to designated location.",
       "details": {
         "supplier_personnel_numbers": ["FOOABCD123", "BARABCD123"],
         "vehicle_reg": "BD51 SMR",
         "reported_at": "2020-06-16T10:20:30+01:00",
         "fault_classification": "investigation"
       }
     },
     "relationships": {
       "eventable": { "type": "moves", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

- `supplier_personnel_numbers` - presence
- `reported_at` - presence, iso8601 date
- `location` - presence, is an existing location identifier
- `vehicle_reg` - optional, required if death was in the supplier vehicle
- `fault_classification` - presence, one of 'was_not_supplier', 'supplier', or 'investigation'

### Triggers

None

## PersonMoveSeriousInjury

### Description

Person was seriously injured at some point during a move.

Please use the `notes` attribute to indicate any additional information that is relevant.

### Attributes

- `supplier_personnel_numbers` - A list of supplier personnel indicators that were involved with the incident
- `vehicle_reg` - The registration of the vehicle
- `reported_at` - The date time the incident was reported
- `location` - The location the incident occurred or the destination the vehicle was headed
- `fault_classification` - Indicates who is at fault for this incident.

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PersonMoveSeriousInjury",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "Prisoner fell on spike when trying to escape.",
       "details": {
         "supplier_personnel_numbers": ["FOOABCD123", "BARABCD123"],
         "vehicle_reg": "BD51 SMR",
         "reported_at": "2020-06-16T10:20:30+01:00",
         "fault_classification": "investigation"
       }
     },
     "relationships": {
       "eventable": { "type": "moves", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

- `supplier_personnel_numbers` - presence
- `reported_at` - presence, iso8601 date
- `location` - presence, is an existing location identifier
- `vehicle_reg` - optional, required if serious injury occurred in the supplier vehicle
- `fault_classification` - presence, one of 'was_not_supplier', 'supplier', or 'investigation'

### Triggers

None

## PersonMoveMajorIncidentOther

### Description

An major incident not captured by the [PersonMoveAssault](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Incident-Events#personmoveassault), [PersonMoveSeriousInjury](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Incident-Events#personmoveseriousinjury) or [PersonMoveDeathInCustody](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Incident-Events#personmovedeathincustody) events.

Please use the `notes` attribute to indicate as much information as possible.

### Attributes

- `supplier_personnel_numbers` - A list of supplier personnel indicators that were involved with the incident
- `vehicle_reg` - The registration of the vehicle
- `reported_at` - The date time the incident was reported
- `location` - The location the incident occurred or the destination the vehicle was headed
- `fault_classification` - Indicates who is at fault for this incident.

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PersonMoveMajorIncidentOther",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "Prisoner was racially abusive to other prisoners.",
       "details": {
         "supplier_personnel_numbers": ["FOOABCD123"],
         "vehicle_reg": "BD51 SMR",
         "reported_at": "2020-06-16T10:20:30+01:00",
         "fault_classification": "investigation"
       }
     },
     "relationships": {
       "eventable": { "type": "moves", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

- `supplier_personnel_numbers` - presence
- `reported_at` - presence, iso8601 date
- `location` - presence, is an existing location identifier
- `vehicle_reg` - optional, required if major incident occurred in the supplier vehicle
- `fault_classification` - presence, one of 'was_not_supplier', 'supplier', or 'investigation'

### Triggers

None

## PersonMoveMinorIncidentOther

### Description

An incident the supplier personnel deemed as minor but note worthy.

### Attributes

- `supplier_personnel_numbers` - A list of supplier personnel indicators that were involved with the incident
- `vehicle_reg` - The registration of the vehicle
- `reported_at` - The date time the incident was reported
- `location` - The location the incident occurred or the destination the vehicle was headed
- `fault_classification` - Indicates who is at fault for this incident.

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PersonMoveMinorIncidentOther",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "Meal was late upsetting prisoner.",
       "details": {
         "supplier_personnel_numbers": ["FOOABCD123"],
         "vehicle_reg": "BD51 SMR",
         "reported_at": "2020-06-16T10:20:30+01:00",
         "fault_classification": "investigation"
       }
     },
     "relationships": {
       "eventable": { "type": "moves", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

- `supplier_personnel_numbers` - presence
- `reported_at` - presence, iso8601 date
- `location` - presence, is an existing location identifier
- `vehicle_reg` - optional, required if incident occurred in the supplier vehicle
- `fault_classification` - presence, one of 'was_not_supplier', 'supplier', or 'investigation'

### Triggers

None

## PersonMoveRoadTrafficAccident 

### Description

Road traffic accident occurred interrupting the move process.

Please use the `notes` attribute to indicate as much information as possible.

### Attributes

- `supplier_personnel_numbers` - A list of supplier personnel indicators that were involved with the incident
- `vehicle_reg` - The registration of the vehicle
- `reported_at` - The date time the incident was reported
- `location` - The location the incident occurred or the destination the vehicle was headed
- `fault_classification` - Indicates who is at fault for this incident.

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PersonMoveRoadTrafficAccident",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "Van hit me when merging into A41 traffic via a slip road.",
       "details": {
         "supplier_personnel_numbers": ["FOOABCD123"],
         "vehicle_reg": "BD51 SMR",
         "reported_at": "2020-06-16T10:20:30+01:00",
         "fault_classification": "investigation"
       }
     },
     "relationships": {
       "eventable": { "type": "moves", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

- `supplier_personnel_numbers` - presence
- `vehicle_reg` - presence
- `reported_at` - presence, iso8601 date
- `location` - presence, is an existing location identifier
- `fault_classification` - presence, one of 'was_not_supplier', 'supplier', or 'investigation'

### Triggers

None

## PersonMoveBookedIntoReceivingEstablishment

### Description

Indicates the time a person was booked into the receiving establishment.

(Adults) Where unavailable CDI to fall back on the latest time the person was returned to the court custody area from the court dock.

### Attributes

- `supplier_personnel_number` - Supplier personnel indicator that indicates the representative from the supplier
- `location` - The receiving establishment location

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PersonMoveBookedIntoReceivingEstablishment",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {
         "supplier_personnel_number": "FOOABCD123"
       }
     },
     "relationships": {
       "eventable": { "type": "moves", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

- `supplier_personnel_number` - presence
- `location` - presence, is an existing location identifier

### Triggers

None