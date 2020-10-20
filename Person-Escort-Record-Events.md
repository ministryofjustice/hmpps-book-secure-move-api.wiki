# Person Escort Record Events

This page documents Person Escort Record Events that can happen in the Book A Secure Move API

## PerCourtAllDocumentationProvidedToSupplier

### Description

Court order/ warrant/ Placement Confirmation Form (For young people) made available to the supplier personnel. Where unavailable CDI to fall back on the latest time the person was returned to the court custody are from the court dock.

### Attributes

`subtype` - Indicates the type of documentation that was handed over
`court_location` - The location where the handover occurred


### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PerCourtAllDocumentationProvidedToSupplier",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {
         "subtype": "warrant"
       }
     },
     "relationships": {
       "eventable": { "type": "person_escort_records", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "court_location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

* `subtype` - presence, one of extradition_order, warrant or placement_confirmation
* `court_location` - presence

### Triggers

None

### Triggers

## PerCourtExcessiveDelayNotDueToSupplier

### Description

Excessive delay caused by party other than Supplier. Can have one of two subtypes which indicate the 
 of the delay. 

 Use `occurred_at` to indicate when the delay started and `ended_at` to indicated when the delay finished.

### Attributes

`subtype` - Indication of activity that was delayed
`vehicle_reg` - Registration of the vehicle that was delayed
`ended_at` - Date time when the delay finished
`location` - The location indicating where the delay occurred

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PerCourtExcessiveDelayNotDueToSupplier",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {
         "subtype": "making_prisoner_available_for_loading",
         "ended_at": "2020-06-16T10:20:30+01:00",
         "vehicle_reg": "BD51 SMR"
       }
     },
     "relationships": {
       "eventable": { "type": "person_escort_records", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

* `subtype` - presence, one of making_prisoner_available_for_loading or access_to_or_from_location_when_collecting_dropping_off_prisoner
* `vehicle_reg` - presence
* `ended_at` - presence, iso8601 date time
* `location` - presence

### Triggers

None

## PerCourtCellShareRiskAssessment

### Description

Indicates when a cell risk assessment was done for a person at court.

### Attributes

`location` - The location of the court

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PerCourtCellShareRiskAssessment",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {}
     },
     "relationships": {
       "eventable": { "type": "person_escort_records", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```


### Validations

* `location` - presence

### Triggers

## PerCourtAssignCellInCustody

### Description

Time placed in court custody cell.

### Attributes

`court_cell_number` - The unique cell number that indicates where the person is being assigned
`location` - The location of the court

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PerCourtAssignCellInCustody",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {
         "court_cell_number": "7b"
       }
     },
     "relationships": {
       "eventable": { "type": "person_escort_records", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

* `court_cell_number` - presence
* `location` - presence

### Triggers

None

## PerCourtReadyInCustody

### Description

Person ready and available within court custody area.

### Attributes

* `location` - The location of the court


### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PerCourtReadyInCustody",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {}
     },
     "relationships": {
       "eventable": { "type": "person_escort_records", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

* `location` - presence

### Triggers

## PerCourtTakeFromCustodyToDock

### Description

Person taken from court custody to court dock

### Attributes

* `location` - The location of the court

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PerCourtTakeFromCustodyToDock",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {}
     },
     "relationships": {
       "eventable": { "type": "person_escort_records", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

* `location` - presence

### Triggers

None

## PerCourtTakeToSeeVisitors

### Description

Supplier court custody staff escort person to visitor area.

### Attributes

* `location` - The location of the court

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PerCourtTakeToSeeVisitors",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {}
     },
     "relationships": {
       "eventable": { "type": "person_escort_records", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

* `location` - presence

### Triggers

None

## PerCourtReturnToCustodyAreaFromVisitorArea

### Description

Supplier court custody staff escort person from visitor area back to custody area.

### Attributes

* `court_cell_number` - The unique cell number that indicates where the person is being returned too
* `location` - The location

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PerCourtReturnToCustodyAreaFromVisitorArea",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {
         "court_cell_number": "7b"
       }
     },
     "relationships": {
       "eventable": { "type": "person_escort_records", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

* `location` - presence

### Triggers

None

## PerCourtTask

### Description

Supplier to record any other reportable events that may occur at Court that may be relevant to authority.

### Attributes

* `supplier_personnel_number` - the unique identifier of the personnel that completed the court task
* `location` - the location of the court

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PerCourtReturnToCustodyAreaFromVisitorArea",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {
         "court_cell_number": "7b"
       }
     },
     "relationships": {
       "eventable": { "type": "person_escort_records", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

* `supplier_personnel_number` - presence
* `location` - presence

### Triggers

None

## PerCourtHearing

### Description

Indicates that a court hearing took place.

### Attributes

* `is_virtual` -  Is this a virtual court hearing?
* `is_trial` -  Is this a trial?
* `court_listing_at` - When was the court listing at?
* `started_at` - When did the court hearing start?
* `ended_at` - When did the court hearing end?
* `agreed_at` - When was the agreed?
* `court_outcome` - What was the outcome of the court hearing?
* `location` - The location of the court hearing

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PerCourtHearing",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {
         "is_virtual": false,
         "is_trial": false,
         "court_listing_at": "2020-06-16T10:20:30+01:00",
         "started_at": "2020-06-16T10:20:30+01:00",
         "ended_at": "2020-06-16T10:20:30+01:00",
         "agreed_at": "2020-06-16T10:20:30+01:00",
         "court_outcome": "Court hearing was extended to another date."
       }
     },
     "relationships": {
       "eventable": { "type": "person_escort_records", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

* `is_virtual` -  present, one of `true` or `false`
* `is_trial` -  present, one of `true` or `false`
* `court_listing_at` - presence, iso8601 datetime
* `started_at` - presence, iso8601 datetime
* `ended_at` - presence, iso8601 datetime
* `agreed_at` - presence, iso8601 datetime
* `court_outcome` - presence
* `location` - presence, must exist in PECs database

### Triggers

None

## PerCourtPreReleaseChecksCompleted

### Description

Pre-release checks

### Attributes

* `supplier_personnel_number` - the unique identifier of the personnel that completed the pre-release checks
* `location` - the location the pre release check was completed

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PerCourtPreReleaseChecksCompleted",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {
         "supplier_personnel_number": "1234"
       }
     },
     "relationships": {
       "eventable": { "type": "person_escort_records", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

* `supplier_personnel_number` - presence
* `location` - presence

### Triggers

None

## PerCourtRelease

### Description

Person left custody area after release

### Attributes

* `supplier_personnel_number` - the unique identifier of the personnel that performed release
* `location` - the location the release happened

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PerCourtRelease",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {
         "supplier_personnel_number": "1234"
       }
     },
     "relationships": {
       "eventable": { "type": "person_escort_records", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

* `supplier_personnel_number` - presence
* `location` - presence

### Triggers

None

## PerCourtReleaseOnBail

### Description

Person left custody area after release on bail

### Attributes

* `supplier_personnel_number` - the unique identifier of the personnel that performed the release
* `location` - the location the release happened

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PerCourtReleaseOnBail",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {
         "supplier_personnel_number": "1234"
       }
     },
     "relationships": {
       "eventable": { "type": "person_escort_records", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

* `supplier_personnel_number` - presence
* `location` - presence

### Triggers

None

## PerCourtReturnToCustodyAreaFromDock

### Description

Person returned to court custody area from court dock

### Attributes

* `court_cell_number` - The unique cell number that indicates where the person is being returned too
* `location` - The location of the court

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PerCourtAllDocumentationProvidedToSupplier",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {
         "court_cell_number": "7b"
       }
     },
     "relationships": {
       "eventable": { "type": "person_escort_records", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

* `location` - presence

### Triggers

## PerMedicalAid

### Description

Record of medical attention requested by a person including details on the time of request, the time of medical advice was first sought from a healthcare professional and time when treatment was provided.

Use the `occurred_at` common attribute to indicate the date and time when the treatment was requested.

### Attributes

* `advised_at` - Date and time the medical aid was advised
* `advised_by` - Name of the healthcare professional that advised the medical aid be provided
* `treated_at` - Date and time the medical aid was provided
* `treated_by` - Name of who applied the provided medical aid
* `location` - Location the treatment was provided
* `supplier_personnel_number` - Indicates the supplier personnel around during medical aid
* `vehicle_reg` - The vehicle registration if the medical treatment was supplied in a vehicle

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PerCourtAllDocumentationProvidedToSupplier",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "",
       "details": {
          "advised_at":  "2020-06-16T10:20:30+01:00",
          "advised_by": "Bob Hoskins",
          "treated_at": "2020-06-16T10:20:30+01:00",
          "treated_by": "Germaine Greer",
          "supplier_personnel_number": "1234",
          "vehicle_reg": "BD51 SMR"
       }
     },
     "relationships": {
       "eventable": { "type": "person_escort_records", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```


### Validations

* `advised_at` - presence, iso8601 datetime
* `advised_by` - presence
* `treated_at` - presence, iso8601 datetime
* `treated_by` - presence
* `location` - presence
* `supplier_personnel_number` - presence
* `vehicle_reg` - optional (provide if administered in vehicle)

### Triggers

None

## PerPrisonerWelfare

### Description
### Attributes
### Request Example
### Validations
### Triggers

## PerGeneric

### Description

Generic Event that happened during the move

### Attributes

Common attributes, only

### Request Example

`POST /api/events`

```json
 {
   "data": {
     "type": "events",
     "attributes": {
       "event_type": "PerGeneric",
       "occurred_at": "2020-06-16T10:20:30+01:00",
       "recorded_at": "2020-06-16T10:20:30+01:00",
       "notes": "Some miscellaneous thing happened of note.",
       "details": {}
     },
     "relationships": {
       "eventable": { "type": "person_escort_records", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" },
       "location": { "type": "locations", "id": "0003a13f-a6e4-4b33-aa57-60c172f993e7" }
     }
   }
 }
```

### Validations

Common event validations, only

### Triggers

None