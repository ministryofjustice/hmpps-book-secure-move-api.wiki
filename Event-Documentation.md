# Events

## Summary

Events encapsulate metadata about different subjects (eventables)

They are defined as a collaboration between the programme, Book A Secure Move Team and the suppliers (Geoamey/Serco).

Events are consumed as part of reporting, the Journey Price Catalog (pricing journeys) and are also accessible via json api (documented below) for suppliers and client applications.

There are currently 4 different business categories of event:

- MI (Management Intelligence)
- CDI (Contract Delivery Indicator) - subset of MI (includes financial penalties and target levels)
- Payment
- Incident

Eventables (the subject of the event) can be about multiple different resource classes. The following is a non-exhaustive list that will likely continually be expanded as Book A Secure Move evolves:

- `Move`
- `Journey`
- `PersonEscortRecord`
- `Person`
- `Profile`

### Workflows

Supplier creates an event

Given a predefined event
When that event occurs
The Supplier will POST to /api/prison_escort_records/:id/event
With the predefined json structure
And receive 201 success

Book A Secure Move **PER user** views events

Given a predefined PER event created by a supplier and a logged in user
When the user navigates to the PER dashboard
Then they see a list of events

Book A Secure Move **PER authority user** views events

Given a predefined PER event created by a supplier and a logged in user
When the user navigates to the PER dashboard
Then they see a list of events
And can see an option to review specific events

Book A Secure Move **PER authority user** reviews events

Given a predefined PER event created by a supplier and a logged in user
When the user navigates to the PER dashboard
Then they see a list of events
When the user clicks on the review event button
Then they are taken to the edit event screen
When they submit the event review
Then the PER event is updated to the **reviewed** state

### Event tables

#### Journey Events

| Type                         | Short Description                                                    |
|------------------------------|----------------------------------------------------------------------|
| [JourneyStart](#)                 | Journey started                                                      |
| [JourneyCancel](#)                | Journey cancelled                                                    |
| [JourneyComplete](#)              | Journey completed                                                    |
| [~JourneyRedirect~](#)            | ~Redirection~                                                        |
| [JourneyLockout](#)               | Lockout                                                              |
| [JourneyLodging](#)               | Lodging                                                              |
| [JourneyPersonBoardVehicle](#)    | Person boards escort vehicle                                         |
| [JourneyPersonLeaveVehicle](#)    | Person leaves escort vehicle                                         |
| [JourneyReadyToExit](#)           | Escort vehicle loaded and ready to exit from the Designated location |
| [JourneyExit](#)                  | Exit through the outer gate of the Designated location               |
| [JourneyArrive](#)                | Arrival outside the outer gate of a Designated location              |
| [JourneyAdmitted](#)              | Admitted through outer gate of a Designated location                 |
| [JourneyHandoverToDestination](#) | Handover to establishment                                            |

#### Move Events

| Type                             | Short Description                    |
|----------------------------------|--------------------------------------|
| [MoveNotifySupplier](#)               | Supplier notified of move request    |
| [MoveOperationSafeguard](#)           | Operation Safeguard                  |
| [MoveOperationTornado](#)             | Operation Tornado                    |
| [MoveOperationHMCTS](#)               | Operation HMCTS Court Cells          |
| [MoveAccept](#)                       | Move accepted                        |
| [MoveReject](#)                       | Move rejected                        |
| [MoveStart](#)                        | Move started                         |
| [MoveCancel](#)                       | Move cancelled                       |
| [MoveComplete](#)                     | Move completed                       |
| [MoveCollectionExpectedTimeNotify](#) | Notified Of Expected Collection Time |
| [MoveCollection](#)                   | Collected by escort crew             |
| [MoveETA](#)                          | Expected arrival time                |
| [MoveNearDestination](#)              | 30 mins to destination               |

#### Person Events

| Type                                        | Short Description                                       |
|---------------------------------------------|---------------------------------------------------------|
| [PersonCellShareRisk](#)                         | Cell share risk assement at Court                       |
| [PersonCellInCourtCustody](#)                    | Assign cell in court custody                            |
| [PersonReadyInCourtCustody](#)                   | Person ready and available within court custody area    |
| [PersonTakeFromCourtCustody](#)                  | Person taken from court custody to court dock           |
| [PersonTakenVisitorsCourt](#)                    | Person taken to  see visitors at court                  |
| [PersonReturnCourtCustodyAreaFromVisitorArea](#) | Person returned to court custody area from visitor area |
| [PersonCourtTask](#)                             | Miscellaneous Court Task                                |
| [PersonCourtHearing](#)                          | Court Hearing                                           |
| [PersonPreReleaseChecks](#)                      | Pre-release checks                                      |
| [PersonReleased](#)                              | Released                                                |
| [PersonOnBail](#)                                | Released on bail                                        |
| [PersonReturnCourtCustodyAreaFromDock](#)        | Person returned to court custody area from court dock   |
| [PersonAllDocumentationReceivedForSupplier](#)   | All necessary documentation provided to supplier        |
| [PersonDelayNotDueToSupplier](#)                 | Excessive delay caused by party other than Supplier     |

#### Person Escort Record Events

| Type                           | Short Description          |
|--------------------------------|----------------------------|
| [PersonMoveRoadTrafficAccident](#)  | Road traffic accident      |
| [PersonMoveVehicleBrokeDown](#)     | Vehicle breakdown          |
| [PersonMoveVehicleSystemsFailed](#) | Failure of vehicle systems |
| [PersonMovePersonEscapedKPI](#)     | KPI Escape                 |
| [PersonMovePersonEscaped](#)        | Non KPI Escape             |
| [PersonMoveReleasedError](#)        | Released in error          |
| [PersonMoveUsedForce](#)            | Use of Force               |
| [PersonMoveAssault](#)              | Assault                    |
| [PersonMoveDeathInCustody](#)       | Death in Custody           |
| [PersonMoveSeriousInjury](#)        | Serious Injury             |
| [PersonMoveMajorIncidentOther](#)   | Other Major Incidents      |
| [PersonMoveMinorIncidentOther](#)   | Other Minor Incidents      |

#### Person/Move Events

| Type                                          | Short Description                       |
|-----------------------------------------------|-----------------------------------------|
| [PersonMoveSupplierNotifiedOfDestinationReturn](#) | Supplier notified of return destination |
| [PersonMovePlannedBedwatchHappened](#)             | Planned Bedwatch undertaken             |
| [PersonMoveUnplannedBedwatchHappened](#)           | Unplanned Bedwatch undertaken           |
| [PersonMoveMedicalAid](#)                          | Medical aid                             |
| [PersonMovePrisonerWelfare](#)                     | Prisoner Welfare                        |
| [PersonMoveEmergencyProvisionsUsed](#)             | Use of Emergency Provisions?            |
