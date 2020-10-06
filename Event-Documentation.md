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

| Type                                                                                                                                                         | Short Description                                                    | On V1?                   | Result                                                  |
| ------------------------------                                                                                                                               | --------------------                                                 | ------------------------ | ----------                                              |
| [JourneyAdmitThroughOuterGate](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Journey-Events#journeyadmitthroughoutergate)             | Admitted through outer gate of a Designated location                 | N                        |                                                         |
| [JourneyArriveAtOuterGate](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Journey-Events#journeyarriveatoutergate)                     | Arrival outside the outer gate of a Designated location              | N                        |                                                         |
| [JourneyCancel](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Journey-Events#journeycancel)                                           | Journey cancel                                                       | Y                        | Changes journey state from in_progress to cancelled     |
| [JourneyComplete](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Journey-Events#journeycomplete)                                       | Journey complete                                                     | Y                        | Changes the journey state from in_progress to completed |
| [JourneyExitThroughOuterGate](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Journey-Events#journeyexitthroughoutergate)               | Exit through the outer gate of the Designated location               | N                        |                                                         |
| [JourneyHandoverToDestination](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Journey-Events#journeyhandovertodestination)             | Handover to establishment                                            | N                        |                                                         |
| [JourneyLockout](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Journey-Events#journeylockout)                              DEPRECATED | Lockout (deprecated, use MoveLockout)                                | Y                        |                                                         |
| [JourneyLodging](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Journey-Events#journeylodging)                              DEPRECATED | Lodging (deprecated, use MoveLodgingStart and MoveLodgingEnd)        | Y                        |                                                         |
| [JourneyPersonBoardVehicle](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Journey-Events#journeypersonboardvehicle)                   | Person boards escort vehicle                                         | N                        |                                                         |
| [JourneyPersonLeaveVehicle](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Journey-Events#journeypersonleavevehicle)                   | Person leaves escort vehicle                                         | N                        |                                                         |
| [JourneyReadyToExit](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Journey-Events#journeyreadytoexit)                                 | Escort vehicle loaded and ready to exit from the Designated location | N                        |                                                         |
| [JourneyReject](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Journey-Events#journeyreject)                                           | Journey reject                                                       | Y                        | Changes journey state from proposed to rejected         |
| [JourneyStart](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Journey-Events#journeystart)                                             | Journey start                                                        | Y                        | Changes the proposed journey state to in_progress       |
| [JourneyUncancel](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Journey-Events#journeyuncancel)                                       | Journey uncancel                                                     | Y                        | Changes journey state from cancelled to in_progress     |
| [JourneyUncomplete](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Journey-Events#journeyuncomplete)                                   | Journey uncomplete                                                   | Y                        | Changes the journey state from completed to in progress |

### Move Events

| Type                                                                                                                                                                      | Short Description                    | On V1?                   | Result                                                                                                                                                                                                          | Details                                                                                |
| ------------------------------                                                                                                                                            | --------------------                 | ------------------------ | ----------                                                                                                                                                                                                      | --------------                                                                       |
| [MoveAccept](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Move-events#moveaccept)                                                                 | Move accept                          | Y                        | Changes move status from requested to booked                                                                                                                                                                    |                                                                                                                              |
| [MoveApprove](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Move-events#moveapprove)                                                               | Move approve                         | Y                        | Changes move status to requested and updates with the provided move date                                                                                                                                        |
| [MoveCancel](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Move-events#movecancel)                                                                 | Move cancel                          | Y                        | Changes move status to cancelled                                                                                                                                                                                |
| [MoveCollectionByEscort](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Move-events#movecollectionbyescort)                                         | Collected by escort crew             | N                        |
| [MoveComplete](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Move-events#movecomplete)                                                             | Move complete                        | Y                        | Changes move status to completed                                                                                                                                                                                |
| [MoveLockout](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Move-events#movelockout)                                                               | Move lockout                         | Y                        |
| [MoveLodgingEnd](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Move-events#movelodgingend)                                                         | Lodging end                          | N                        |
| [MoveLodgingStart](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Move-events#movelodgingstart)                                                     | Lodging start                        | N                        |
| [MoveNotifyPremisesOfArrivalIn30Mins](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Move-events#movenotifypremisesofarrivalin30mins)               | 30 mins to destination               | N                        |
| [MoveNotifyPremisesOfEta](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Move-events#movenotifypremisesofeta)                                       | Expected arrival time                | N                        |
| [MoveNotifyPremisesOfExpectedCollectionTime](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Move-events#movenotifypremisesofexpectedcollectiontime) | Notified Of Expected Collection Time | N                        |
| [MoveNotifySupplierOfMoveRequest](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Move-events#movenotifysupplierofmoverequest)                       | Supplier notified of move request    | N                        |
| [MoveOperationHMCTS](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Move-events#moveoperationhmcts)                                                 | Operation HMCTS Court Cells          | N                        |
| [MoveOperationSafeguard](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Move-events#moveoperationsafeguard)                                         | Operation Safeguard                  | N                        |
| [MoveOperationTornado](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Move-events#moveoperationtornado)                                             | Operation Tornado                    | N                        |
| [MoveRedirect](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Move-events#moveredirect)                                                             | Move redirect                        | Y                        | Changes move destination (to_location). It does not alter the journeys associated with the move: additional API calls will be necessary to reject, complete or cancel existing journeys and create new journeys |
| [MoveReject](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Move-events#movereject)                                                                 | Move reject                          | Y                        | Changes move status to cancelled, the move cancellation reason to rejected and update with the provided rejection reason                                                                                        |
| [MoveStart](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Move-events#movestart)                                                                   | Move start                           | Y                        | Changes move status from booked to in_transit                                                                                                                                                                   | A move should only be started when the Escorting Escort Vehicle is loaded and ready for exit from the Designated Location |

### Person Escort Record Events

| Type                                                                                                                                                                                      | Short Description                                         |
| ---------------------------------------------                                                                                                                                             | --------------------------------------------------------- |
| [PerCourtAllDocumentationProvidedToSupplier](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Person-Escort-Record-Events#percourtalldocumentationprovidedtosupplier) | All necessary documentation provided to supplier          |
| [PerCourtAssignCellInCustody](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Person-Escort-Record-Events#percourtassigncellincustody)                               | Assign cell in court custody                              |
| [PerCourtCellShareRiskAssessment](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Person-Escort-Record-Events#percourtcellshareriskassessment)                       | Cell share risk assement at Court                         |
| [PerCourtExcessiveDelayNotDueToSupplier](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Person-Escort-Record-Events#percourtexcessivedelaynotduetosupplier)         | Excessive delay caused by party other than Supplier       |
| [PerCourtHearing](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Person-Escort-Record-Events#percourthearing)                                                       | Court Hearing                                             |
| [PerCourtNotifySupplierOfReturnDestination](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Person-Escort-Record-Events#percourtnotifysupplierofreturndestination)   | Supplier notified of return destination                   |
| [PerCourtPreReleaseChecksCompleted](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Person-Escort-Record-Events#percourtprereleasecheckscompleted)                   | Pre-release checks                                        |
| [PerCourtReadyInCustody](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Person-Escort-Record-Events#percourtreadyincustody)                                         | Person ready and available within court custody area      |
| [PerCourtReleaseOnBail](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Person-Escort-Record-Events#percourtreleaseonbail)                                           | Released on bail                                          |
| [PerCourtRelease](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Person-Escort-Record-Events#percourtrelease)                                                       | Released                                                  |
| [PerCourtReturnToCustodyAreaFromDock](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Person-Escort-Record-Events#percourtreturntocustodyareafromdock)               | Person returned to court custody area from court dock     |
| [PerCourtReturnToCustodyAreaFromVisitorArea](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Person-Escort-Record-Events#percourtreturntocustodyareafromvisitorarea) | Person returned to court custody area from visitor area   |
| [PerCourtTakeFromCustodyToDock](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Person-Escort-Record-Events#percourttakefromcustodytodock)                           | Person taken from court custody to court dock             |
| [PerCourtTakeToSeeVisitors](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Person-Escort-Record-Events#percourttaketoseevisitors)                                   | Person taken to  see visitors at court                    |
| [PerCourtTask](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Person-Escort-Record-Events#percourttask)                                                             | Miscellaneous Court Task                                  |
| [PerGeneric](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Person-Escort-Record-Events#pergeneric)                                                                 | Generic PER event                                         |
| [PerMedicalAid](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Person-Escort-Record-Events#permedicalaid)                                                           | Medical aid                                               |
| [PerPrisonerWelfare](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Person-Escort-Record-Events#perprisonerwelfare)                                                 | Prisoner Welfare                                          |

### Incidents (implementation TBC)

| Type                                        | Short Description                                       |
|---------------------------------------------|---------------------------------------------------------|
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


### Bed Watch (Implementation TBC)

| Type                                        | Short Description                                       |
|---------------------------------------------|---------------------------------------------------------|
| [PersonMovePlannedBedwatchHappened](#)             | Planned Bedwatch undertaken             |
| [PersonMoveUnplannedBedwatchHappened](#)           | Unplanned Bedwatch undertaken           |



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