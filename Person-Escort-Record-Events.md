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

## PerCourtNotifySupplierOfReturnDestination

### Description
### Attributes
### Request Example
### Validations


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
### Attributes
### Request Example
### Validations
### Triggers

## PerCourtTakeToSeeVisitors

### Description
### Attributes
### Request Example
### Validations
### Triggers

## PerCourtReturnToCustodyAreaFromVisitorArea

### Description
### Attributes
### Request Example
### Validations
### Triggers

## PerCourtTask

### Description
### Attributes
### Request Example
### Validations
### Triggers

## PerCourtHearing

### Description
### Attributes
### Request Example
### Validations
### Triggers

## PerCourtPreReleaseChecksCompleted

### Description
### Attributes
### Request Example
### Validations
### Triggers

## PerCourtRelease

### Description
### Attributes
### Request Example
### Validations
### Triggers

## PerCourtReleaseOnBail

### Description
### Attributes
### Request Example
### Validations
### Triggers

## PerCourtReturnToCustodyAreaFromDock

### Description

Person returned to court custody area from court dock

### Attributes

`court_cell_number` - The unique cell number that indicates where the person is being returned too
`location` - The location of the court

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
### Attributes
### Request Example
### Validations
### Triggers

## PerPrisonerWelfare

### Description
### Attributes
### Request Example
### Validations
### Triggers

## PerGeneric

### Description
### Attributes
### Request Example
### Validations
### Triggers