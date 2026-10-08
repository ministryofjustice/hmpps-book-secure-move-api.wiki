The walkthroughs below describe typical API requests and responses as used by the front end and by suppliers.

| Case | Name | From | To | Move Type | Identifier | Primary Creator |
|-|-|-|-|-|-|-|
| 1.1 | [Police to Police](API-Walkthroughs-1.1-Police-to-Police-police-transfer-move) | Police | Police | `police_transfer` | `PNC` | PECS Police user |
| 2.1 | [Police to unspecified Prison](API-Walkthroughs-2.1-Police-to-unspecified-Prison-prison-recall-move) | Police | (Prison) | `prison_recall` | `PNC` | PECS Police user |
| 2.2 | [Police to unspecified STC](API-Walkthroughs-2.2-Police-to-unspecified-STC-prison-recall-move) | Police | (STC) | `prison_recall` | `PNC` | PECS Police user |
| 2.3 | [Police to unspecified SCH](API-Walkthroughs-2.3-Police-to-unspecified-SCH-prison-recall-move) | Police | (SCH) | `prison_recall` | `PNC` | PECS Police user |
| 3.1 | [Police to unspecified Prison](API-Walkthroughs-3.1-Police-to-unspecified-Prison-video-remand-move) | Police | (Prison) | `video_remand` | `PNC` | PECS Police user |
| 3.2 | [Police to unspecified STC](API-Walkthroughs-3.2-Police-to-unspecified-STC-video-remand-move) | Police | (STC) | `video_remand` | `PNC` | PECS Police user |
| 3.3 | [Police to unspecified SCH](API-Walkthroughs-3.3-Police-to-unspecified-SCH-video-remand-move) | Police | (SCH) | `video_remand` | `PNC` | PECS Police user |
| 4.1 | [Police to Court](API-Walkthroughs-4.1-Police-to-Court-move) | Police | Court | `court_appearance` | `PNC` | PECS Police user |
| 4.2 | [Police to Court](API-Walkthroughs-4.2-Police-to-Court-move-without-PNC-PN)| Police | Court | `court_appearance` | _none_ | PECS Police user |
| 5.1 | [Court to Prison](API-Walkthroughs-5.1-Court-to-Prison-move-with-PNC-PN) | Court | Prison | `prison_remand` | `PNC` or `PN` | Supplier via API |
| 5.2 | [Court to Prison](API-Walkthroughs-5.2-Court-to-Prison-move-without-PNC-PN) | Court | Prison | `prison_remand` | _none_ | Supplier via API |
| 6.1 | [IPT Singleton](API-Walkthroughs-6.1-IPT-Singleton-move) | Prison | Prison | `prison_transfer` | `PN` | PECS Prison user |
| 6.2 | [IPT Allocation](API-Walkthroughs-6.2-IPT-Allocation-move) | Prison | Prison | `prison_transfer` | `PN` | PECS Prison user |
| 6.3 | [IPT Tornado](API-Walkthroughs-6.3-IPT-Tornado-move) | Prison | Prison | `prison_transfer` | `PN` | Supplier via API |
| 7.1 | [Prison to Court](API-Walkthroughs-7.1-Prison-to-Court-move) | Prison | Court | `court_appearance` | `PN` | PECS Prison user |
| 8.1 | [STC to Court](API-Walkthroughs-8.1-STC-to-Court-move) | STC | Court | `court_appearance` | `PNC` | PECS STC user |
| 9.1 | [SCH to Court](API-Walkthroughs-9.1-SCH-to-Court-move) | SCH | Court | `court_appearance` | `PNC` | PECS SCH user |
| 10.1 | [Court to Other](API-Walkthroughs-10.1-Court-to-Other-move-with-PNC-PN) | Court | Other | `court_other` | `PNC` or `PN` | Supplier via API |
| 10.2 | [Court to Other](API-Walkthroughs-10.2-Court-to-Other-move-without-PNC-PN) | Court | Other | `court_other` | _none_ | Supplier via API |
| 17.1 | [Police to Hospital](API-Walkthroughs-17.1-Police-to-Hospital-move-with-PNC) | Police | Hospital | `hospital` | `PNC` | PECS Police user |
| 17.2 | [Police to Hospital](API-Walkthroughs-17.2-Police-to-Hospital-move-without-PNC) | Police | Hospital | `hospital` | _none_ | PECS Police user |
| 18.1 | [Prison to Hospital](API-Walkthroughs-18.1-Prison-to-Hospital-move-with-PN) | Prison | Hospital | `hospital` | `PN` | PECS Prison user |
| 18.2 | [Prison to Approved Premises](API-Walkthroughs-18.2-Prison-to-AP-move-with-PN) | Prison | Approved Premises | `approved_premises` | `PN` | PECS Prison user |
| 18.3 | [Prison to ECS](API-Walkthroughs-18.3-Prison-to-ECS-move-with-PN) | ECS | Extradition | `extradition` | `PN` | PECS Prison user |
| 19.1 | [STC to Hospital](API-Walkthroughs-19.1-STC-to-Hospital-move-with-PNC) | STC | Hospital | `hospital` | `PNC` | PECS STC user |

