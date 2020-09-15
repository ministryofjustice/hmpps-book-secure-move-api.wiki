# ******DRAFT****** Events (Version 2)

## Summary

Events encapsulate something that happens at a particular time for a given subject (eventable) such as a move, journey or person.

To create them, they are POSTed to the Book a Secure Move API.

Events fall into one of 4 business categories:

- MI (Management Intelligence)
- CDI (Contract Delivery Indicator) - subset of MI (includes financial penalties and target levels)
- Payment
- Incident

Events must indicate their subject (Eventable), which falls into one of the following categories

- `Move`
- `Journey`
- `PersonEscortRecord`
- `Person`
- `Profile`

## List of Events

### Journey Events

| Type                         | Short Description  | On V1? | Result | Details                                                    |
|------------------------------|--------------------|------------------------|----------|--------------|
| [JourneyStart](#)                 | Journey start                                                      |Y|Changes the proposed journey state to in_progress|
| [JourneyCancel](#)                | Journey cancel                                                    |Y|Changes journey state from in_progress to cancelled|
| [JourneyUncancel](#)                | Journey uncancel                                                    |Y|Changes journey state from cancelled to in_progress|
| [JourneyComplete](#)              | Journey complete                                                   |Y|Changes the journey state from in_progress to completed|
| [JourneyUncomplete](#)              | Journey uncomplete                                                   |Y|Changes the journey state from completed to in progress|
| [JourneyReject](#)                | Journey reject                                                    |Y|Changes journey state from proposed to rejected|
| [JourneyLockout](#) DEPRECATED              | Lockout (deprecated, use MoveLockout)                                                              |Y|
| [JourneyLodging](#) DEPRECATED              | Lodging (deprecated, use MoveLodgingStart and MoveLodgingEnd)                                                              |Y|
| [JourneyPersonBoardsVehicle](#)    | Person boards escort vehicle                                         |N|
| [JourneyPersonLeavesVehicle](#)    | Person leaves escort vehicle                                         |N|
| [JourneyReadyToExit](#)           | Escort vehicle loaded and ready to exit from the Designated location |N|
| [JourneyExitThroughOuterGate](#)                  | Exit through the outer gate of the Designated location               |N|
| [JourneyArriveAtOuterGate](#)                | Arrival outside the outer gate of a Designated location              |N|
| [JourneyAdmittedThroughOuterGate](#)              | Admitted through outer gate of a Designated location                 |N|
| [JourneyHandoverToEstablishment](#) | Handover to establishment                                            |N|

### Move Events

| Type                         | Short Description  | On V1? | Result | Details                                                    |
|------------------------------|--------------------|------------------------|----------|--------------|
| [MoveAccept](#)                       | Move accept                        |Y|Changes move status from requested to booked|
| [MoveApprove](#)                       | Move approve                        |Y|Changes move status to requested and updates with the provided move date|
| [MoveReject](#)                       | Move reject                        |Y|Changes move status to cancelled, the move cancellation reason to rejected and update with the provided rejection reason|
| [MoveCancel](#)                       | Move cancel                        |Y|Changes move status to cancelled|
| [MoveStart](#)                     | Move start                       |Y|Changes move status from booked to in_transit|
| [MoveRedirect](#)                     | Move redirect                       |Y|Changes move destination (to_location). It does not alter the journeys associated with the move: additional API calls will be necessary to reject, complete or cancel existing journeys and create new journeys|
| [MoveComplete](#)                     | Move complete                       |Y|Changes move status to completed|
| [MoveLockout](#)                     | Move lockout                       |Y|
| [MoveLodgingStart](#)               | Lodging start                                                             |N|
| [MoveLodgingEnd](#)               | Lodging end                                                             |N|
| [MoveSupplierNotifiedOfMoveRequest](#)               | Supplier notified of move request    |N|
| [MoveOperationSafeguard](#)           | Operation Safeguard                  |N|
| [MoveOperationTornado](#)             | Operation Tornado                    |N|
| [MoveOperationHMCTS](#)               | Operation HMCTS Court Cells          |N|
| [MovePremisesNotifiedOfExpectedCollectionTime](#) | Notified Of Expected Collection Time |N|
| [MoveCollectedByEscort](#)                   | Collected by escort crew             |N|
| [MoveETA](#)                          | Expected arrival time                |N|
| [MovePremisesNotifedOfArrivalIn30mins](#)              | 30 mins to destination               |N|


### PER Events

| Type                                        | Short Description                                       |
|---------------------------------------------|---------------------------------------------------------|
| [PERCourtCellShareRiskAssessment](#)                         | Cell share risk assement at Court                       |
| [PERCourtAssignedCellInCustody](#)                    | Assign cell in court custody                            |
| [PERCourtReadyInCustody](#)                   | Person ready and available within court custody area    |
| [PERCourtTakenFromCustodyToDock](#)                  | Person taken from court custody to court dock           |
| [PERCourtTakenToSeeVisitors](#)                    | Person taken to  see visitors at court                  |
| [PERCourtReturnedToCustodyAreaFromVisitorArea](#) | Person returned to court custody area from visitor area |
| [PERCourtTask](#)                             | Miscellaneous Court Task                                |
| [PERCourtHearing](#)                          | Court Hearing                                           |
| [PERCourtPreReleaseChecksCompleted](#)                      | Pre-release checks                                      |
| [PERCourtReleased](#)                              | Released                                                |
| [PERCourtReleasedOnBail](#)                                | Released on bail                                        |
| [PERCourtReturnedToCustodyAreaFromDock](#)        | Person returned to court custody area from court dock   |
| [PERMedicalAid](#)                          | Medical aid                             |
| [PERPrisonerWelfare](#)                     | Prisoner Welfare                        |
| [PERGeneric](#)                          | Generic PER event                             |



### TBC where

| Type                                        | Short Description                                       |
|---------------------------------------------|---------------------------------------------------------|
| [PersonAllDocumentationProvidedToSupplier](#)   | All necessary documentation provided to supplier        |
| [PersonExcessiveDelayNotDueToSupplier](#)                 | Excessive delay caused by party other than Supplier     |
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
| [PersonMoveSupplierNotifiedOfDestinationReturn](#) | Supplier notified of return destination |
| [PersonMovePlannedBedwatchHappened](#)             | Planned Bedwatch undertaken             |
| [PersonMoveUnplannedBedwatchHappened](#)           | Unplanned Bedwatch undertaken           |
| [UseOfEmergencyProvisions](#)             | Use of Emergency Provisions?            |
| [MiscWelfare](#)             | Misc Welfare           |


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
