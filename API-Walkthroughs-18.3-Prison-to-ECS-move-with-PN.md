# Moves API Walkthrough

## 18.3 Prison to Extradition Custody Suite moves

### 18.3 Move for a person with a PN identifier from Prison to Extradition Custody Suite Premises on a specific move date

1. **[FRONTEND]** The initial move record is created in a `requested` state with a specific move date by a PECS Prison user via the frontend. A new profile is assigned to the move.
    
    It is not expected that suppliers would create the initial record. For the purposes of testing however, frontend requests can be simulated with the following calls:

    ```bash
    #  get the existing person record(s) by searching by *prison number*
    curl --request GET \
      --url 'http://server/api/people?filter%5Bprison_number%5D=G8133UA&include=profiles' \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX'

    # NB: an existing profile record *may* be re-used across multiple moves. Profiles can be reused over a period of custody. However, we advise that a new profile is created for separate custody periods.
    # NB: for people with a prison_number, creating a profile without assessment answers will trigger an initial synchronisation with Nomis. Creating a profile with assessment answers will not trigger a synchronisation with Nomis
    # create a new profile synchronised with Nomis alerts
    curl --request POST \
      --url http://server/api/people/ace26624-57e2-4f21-a1d5-3572bba8e264/profiles \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: 66f5db32-cab4-4315-b80a-4dbe4631f8be' \
      --data '{ "data": { "type": "profiles" } }'

    # find a destination location that can receive extradition moves
    # NB: the to_location of an extradition move MUST have extradition_capable set to true, otherwise the move will be rejected
    curl --request GET \
      --url 'http://server/api/reference/locations?filter%5Bextradition_capable%5D=true' \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX'

    # create a Prison to extradition location move using the new profile
    curl --request POST \
      --url http://server/api/moves \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: 5fea0ab5-3307-4b77-99b0-4dfaa22c3897' \
      --data '{
        "data": {
                "type": "moves",
                "attributes": {
                "date": "2020-08-07",
                "status": "requested",
                "additional_information": "example extradition move: HMP Belmarsh to Hammersmith Custody Suite",
                "move_type": "extradition"
                },
                "relationships": {
                "profile": {
                    "data": {
                    "type": "profiles",
                    "id": "53d4d552-54a8-4265-a3b9-575a83ba5ee5"
                    }
                },
                "from_location": {
                    "data": {
                    "type": "locations",
                    "id": "53056571-57be-429d-99e0-8dc0f2f1ca3f"
                    }
                },
                "to_location": {
                    "data": {
                    "type": "locations",
                    "id": "2b1a813b-ab77-4e77-acb8-2516608175e0"
                    }
                }
            }
        }
    }'

    # add the extradition flight details to the move
    # NB: flight_time must be an ISO 8601 date-time
    curl --request POST \
      --url http://server/api/moves/<MOVE_ID>/extradition_flight \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: 0b7e3c1a-2d4f-4c8e-9a6b-3f1d2e5c7a90' \
      --data '{
      "data": {
        "type": "extradition_flight",
        "attributes": {
          "flight_number": "BA0123",
          "flight_time": "2020-08-07T14:30:00Z"
        }
      }
    }'
    ```

2. Suppliers can retrieve a list of requested extradition moves for specific dates by calling the get moves endpoint with a move_type filter:

    ```bash
    curl --request GET \
      --url 'http://server/api/moves?filter%5Bdate_from%5D=2020-08-07&filter%5Bdate_to%5D=2020-08-07&filter%5Bstatus%5D=requested&filter%5Bmove_type%5D=extradition&include=profile.person%2Cfrom_location%2Cto_location' \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX'
    ```
    
    This returns the following JSON:
    
    ```jsonc
    {
      "data": [
        {
          "id": "52f109a6-379b-4c24-9159-e563697cf274",
          "type": "moves",
          "attributes": {
            "additional_information": "example extradition move: HMP Belmarsh to Hammersmith Custody Suite",
            "cancellation_reason": null,
            "cancellation_reason_comment": null,
            "created_at": "2026-10-08T13:49:27+01:00",
            "date": "2020-08-07",
            "date_from": null,
            "date_to": null,
            "move_agreed": null,
            "move_agreed_by": null,
            "move_type": "extradition",
            "reference": "CJY7916M",
            "rejection_reason": null,
            "status": "requested",
            "time_due": null,
            "updated_at": "2026-10-08T13:49:27+01:00",
            "is_lockout": false,
            "recall_date": null,
            "prisoner_location_description": "Belmarsh (HMP)",
            "section_forty_six": null
          },
          "relationships": {
            "from_location": {
              "data": {
                "id": "53056571-57be-429d-99e0-8dc0f2f1ca3f",
                "type": "locations"
              }
            },
            "to_location": {
              "data": {
                "id": "2b1a813b-ab77-4e77-acb8-2516608175e0",
                "type": "locations"
              }
            },
            "profile": {
              "data": {
                "id": "53d4d552-54a8-4265-a3b9-575a83ba5ee5",
                "type": "profiles"
              }
            },
            "prison_transfer_reason": { "data": null },
            "supplier": {
              "data": {
                "id": "3ef88a47-6f1f-5b9b-b2fc-c0fe42cb0c92",
                "type": "suppliers"
              }
            },
            "allocation": { "data": null }
          },
          "meta": {}
        }
      ],
      "included": [
        {
          "id": "ace26624-57e2-4f21-a1d5-3572bba8e264",
          "type": "people",
          "attributes": {
            "first_names": "DOMSANIGH",
            "last_name": "CASEDY",
            "date_of_birth": "1995-11-17",
            "gender_additional_information": null,
            "prison_number": "G8133UA",
            "criminal_records_office": "351774/14D",
            "police_national_computer": "14/120018R"
          },
          "relationships": {
            "gender": {
              "data": {
                "id": "8b79ac9d-1237-4a7c-bd67-ea89daa9bd5f",
                "type": "genders"
              }
            },
            "ethnicity": {
              "data": {
                "id": "91f293a4-6362-43b8-9136-c42951ca7e1e",
                "type": "ethnicities"
              }
            }
          }
        },
        {
          "id": "53d4d552-54a8-4265-a3b9-575a83ba5ee5",
          "type": "profiles",
          "attributes": {
            "requires_youth_risk_assessment": null,
            "assessment_answers": [
              {
                "title": "Any other risks",
                "comments": "HRErJMfhUuLHisGPkEhGRpvHSvjfHHRErJMfhUuLHisGPkEhGRpvHSvjfH",
                "created_at": "2017-02-03",
                "expires_at": null,
                "assessment_question_id": "09a8b467-fa8a-4740-bf4a-d25ef7e1a665",
                "category": "risk",
                "key": "other_risks",
                "nomis_alert_code": "PC2",
                "nomis_alert_type": "P",
                "nomis_alert_description": "MAPPA Cat 2",
                "nomis_alert_type_description": "MAPPP Case",
                "imported_from_nomis": true
              },
              {
                "title": "Violent",
                "comments": null,
                "created_at": "2015-02-22",
                "expires_at": null,
                "assessment_question_id": "050b768d-c5e2-4977-a679-489957b2d526",
                "category": "risk",
                "key": "violent",
                "nomis_alert_code": "ROM",
                "nomis_alert_type": "R",
                "nomis_alert_description": "OASys Serious Harm-Medium",
                "nomis_alert_type_description": "Risk",
                "imported_from_nomis": true
              },
              {
                "title": "Health issue",
                "comments": null,
                "created_at": "2014-07-28",
                "expires_at": null,
                "assessment_question_id": "9454fe6a-f994-4ffe-8a90-f64074627ae7",
                "category": "health",
                "key": "health_issue",
                "nomis_alert_code": "ND",
                "nomis_alert_type": "DISAB",
                "nomis_alert_description": "No Disability",
                "nomis_alert_type_description": "Unknown",
                "imported_from_nomis": true
              },
              {
                "title": "Health issue",
                "comments": null,
                "created_at": "2014-07-31",
                "expires_at": null,
                "assessment_question_id": "9454fe6a-f994-4ffe-8a90-f64074627ae7",
                "category": "health",
                "key": "health_issue",
                "nomis_alert_code": "ND",
                "nomis_alert_type": "DISAB",
                "nomis_alert_description": "No Disability",
                "nomis_alert_type_description": "Unknown",
                "imported_from_nomis": true
              },
              {
                "title": "Health issue",
                "comments": null,
                "created_at": "2014-10-16",
                "expires_at": null,
                "assessment_question_id": "9454fe6a-f994-4ffe-8a90-f64074627ae7",
                "category": "health",
                "key": "health_issue",
                "nomis_alert_code": "ND",
                "nomis_alert_type": "DISAB",
                "nomis_alert_description": "No Disability",
                "nomis_alert_type_description": "Unknown",
                "imported_from_nomis": true
              }
            ],
            "csra": "Standard"
          },
          "relationships": {
            "category": {
              "data": {
                "id": "b0126695-f856-43f3-8d31-00a0ba0581af",
                "type": "categories"
              }
            },
            "person": {
              "data": {
                "id": "ace26624-57e2-4f21-a1d5-3572bba8e264",
                "type": "people"
              }
            }
          }
        },
        {
          "id": "53056571-57be-429d-99e0-8dc0f2f1ca3f",
          "type": "locations",
          "attributes": {
            "key": "bai",
            "title": "BELMARSH (HMP)",
            "location_type": "prison",
            "nomis_agency_id": "BAI",
            "can_upload_documents": false,
            "young_offender_institution": false,
            "premise": "fSWLHLfSWLHL",
            "locality": "QHTCPQHTCP",
            "city": "London",
            "country": "England",
            "postcode": "WX14 7HV",
            "latitude": null,
            "longitude": null,
            "created_at": "2026-09-01T14:48:41+01:00",
            "disabled_at": null,
            "extradition_capable": null
          },
          "relationships": {}
        },
        {
          "id": "2b1a813b-ab77-4e77-acb8-2516608175e0",
          "type": "locations",
          "attributes": {
            "key": "mps22",
            "title": "Hammersmith Custody Suite",
            "location_type": "police",
            "nomis_agency_id": "MPS22",
            "can_upload_documents": false,
            "young_offender_institution": false,
            "premise": null,
            "locality": null,
            "city": null,
            "country": null,
            "postcode": "W6 8AU",
            "latitude": 51.491062,
            "longitude": -0.223227,
            "created_at": "2026-09-01T14:48:53+01:00",
            "disabled_at": null,
            "extradition_capable": true
          },
          "relationships": {}
        }
      ],
      "meta": {
        "pagination": { "per_page": 20, "total_pages": 1, "total_objects": 1 }
      },
      "links": {
        "self": "http://server/api/moves?filter%5Bdate_from%5D=2020-08-07\u0026filter%5Bdate_to%5D=2020-08-07\u0026filter%5Bmove_type%5D=extradition\u0026filter%5Bstatus%5D=requested\u0026include=profile.person%2Cfrom_location%2Cto_location\u0026page=1\u0026per_page=20",
        "first": "http://server/api/moves?filter%5Bdate_from%5D=2020-08-07\u0026filter%5Bdate_to%5D=2020-08-07\u0026filter%5Bmove_type%5D=extradition\u0026filter%5Bstatus%5D=requested\u0026include=profile.person%2Cfrom_location%2Cto_location\u0026page=1\u0026per_page=20",
        "prev": null,
        "next": null,
        "last": "http://server/api/moves?filter%5Bdate_from%5D=2020-08-07\u0026filter%5Bdate_to%5D=2020-08-07\u0026filter%5Bmove_type%5D=extradition\u0026filter%5Bstatus%5D=requested\u0026include=profile.person%2Cfrom_location%2Cto_location\u0026page=1\u0026per_page=20"
      }
    }
    ```

3. The flight details for an extradition move are not returned in the list. To retrieve them, call the extradition flight endpoint for each move:

    ```bash
    curl --request GET \
      --url 'http://server/api/moves/<MOVE_ID>/extradition_flight' \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX'
    ```
    
    This returns the following JSON:

    ```jsonc
    {
      "data": {
        "id": "c2deb882-3a10-4bbd-8e9b-a2a896c5e1b3",
        "type": "extradition_flight",
        "attributes": {
          "flight_number": "BA0123",
          "flight_time": "2020-08-07T14:30:00Z"
        },
        "relationships": {
          "move": {
            "data": {
              "id": "52f109a6-379b-4c24-9159-e563697cf274",
              "type": "moves"
            }
          }
        }
      }
    }
    ```

4. The new extradition move can then be accepted, changing its status from "requested" to "booked", by calling the `accept` endpoint:

    ```bash
    curl --request POST \
      --url http://server/api/moves/<MOVE_ID>/accept \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: 858fad68-7688-410c-b5dc-29e5cb577ae3' \
      --data '{
      "data": {
        "type": "accepts",
        "attributes": {
          "timestamp": "2020-08-06T15:45:07.027Z"
        }
      }
    }'
    ```

    This will return a 204 No Content response.

    NB: accepting an extradition move does not require the extradition flight details to be present. These can be added before or after the move is accepted.

5. Journeys should be added to move: please see the separate Journey API walkthrough document.

    NB: for extradition moves, the final journey's to_location should be the move's extradition capable destination. The flight itself is recorded with the extradition flight endpoint, not as a journey.

6. The extradition move can be started, changing its status from "booked" to "in_transit", by calling the start endpoint:

    ```bash
    curl --request POST \
      --url http://server/api/moves/<MOVE_ID>/start \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: 995124c6-31c0-44a0-8634-e243e36b33b1' \
      --data '{
      "data": {
        "type": "starts",
        "attributes": {
          "timestamp": "2020-08-07T09:15:00.000Z",
          "notes": "Person collected from HMP Belmarsh, en route to Hammersmith Custody Suite for extradition"
        }
      }
    }'
    ```

    This will return a 204 No Content response.

7. Finally, the extradition move can be completed, changing its status from "in_transit" to "completed", by posting to the `complete` endpoint:

    ```bash
    curl --request POST \
      --url http://server/api/moves/<MOVE_ID>/complete \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: 193b07eb-46f6-4711-9183-a190ce168597' \
      --data '{
      "data": {
        "type": "completes",
        "attributes": {
          "timestamp": "2020-08-07T11:30:00.000Z",
          "notes": "Person handed over at Hammersmith Custody Suite for extradition"
        }
      }
    }'
    ```

    This will return a 204 No Content response.

8. Optionally, the current extradition move record can be inspected at any time by calling the `GET move` endpoint, using an `?include` parameter as required to return the full person, profile, location or extradition flight records:

    ```bash
    curl --request GET \
      --url 'http://server/api/moves/<MOVE_ID>?include=profile.person%2Cfrom_location%2Cto_location%2Cextradition_flight' \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX'
    ```

    Which returns:

    ```jsonc
    {
      "data": {
        "id": "52f109a6-379b-4c24-9159-e563697cf274",
        "type": "moves",
        "attributes": {
          "additional_information": "example extradition move: HMP Belmarsh to Hammersmith Custody Suite",
          "cancellation_reason": null,
          "cancellation_reason_comment": null,
          "created_at": "2026-10-08T13:49:27+01:00",
          "date": "2020-08-07",
          "date_from": null,
          "date_to": null,
          "move_agreed": null,
          "move_agreed_by": null,
          "move_type": "extradition",
          "reference": "CJY7916M",
          "rejection_reason": null,
          "status": "completed",
          "time_due": null,
          "updated_at": "2026-10-08T13:49:27+01:00",
          "is_lockout": false,
          "recall_date": null,
          "prisoner_location_description": "Belmarsh (HMP)",
          "section_forty_six": null
        },
        "relationships": {
          "from_location": {
            "data": {
              "id": "53056571-57be-429d-99e0-8dc0f2f1ca3f",
              "type": "locations"
            }
          },
          "prison_transfer_reason": { "data": null },
          "profile": {
            "data": {
              "id": "53d4d552-54a8-4265-a3b9-575a83ba5ee5",
              "type": "profiles"
            }
          },
          "supplier": {
            "data": {
              "id": "3ef88a47-6f1f-5b9b-b2fc-c0fe42cb0c92",
              "type": "suppliers"
            }
          },
          "to_location": {
            "data": {
              "id": "2b1a813b-ab77-4e77-acb8-2516608175e0",
              "type": "locations"
            }
          },
          "court_hearings": { "data": [] },
          "allocation": { "data": null },
          "original_move": { "data": null },
          "extradition_flight": {
            "data": {
              "id": "c2deb882-3a10-4bbd-8e9b-a2a896c5e1b3",
              "type": "extradition_flight"
            }
          }
        }
      },
      "included": [
        {
          "id": "ace26624-57e2-4f21-a1d5-3572bba8e264",
          "type": "people",
          "attributes": {
            "first_names": "DOMSANIGH",
            "last_name": "CASEDY",
            "date_of_birth": "1995-11-17",
            "gender_additional_information": null,
            "prison_number": "G8133UA",
            "criminal_records_office": "351774/14D",
            "police_national_computer": "14/120018R"
          },
          "relationships": {
            "ethnicity": {
              "data": {
                "id": "91f293a4-6362-43b8-9136-c42951ca7e1e",
                "type": "ethnicities"
              }
            },
            "gender": {
              "data": {
                "id": "8b79ac9d-1237-4a7c-bd67-ea89daa9bd5f",
                "type": "genders"
              }
            },
            "profiles": {}
          }
        },
        {
          "id": "53d4d552-54a8-4265-a3b9-575a83ba5ee5",
          "type": "profiles",
          "attributes": {
            "requires_youth_risk_assessment": null,
            "assessment_answers": [
              {
                "title": "Any other risks",
                "comments": "HRErJMfhUuLHisGPkEhGRpvHSvjfHHRErJMfhUuLHisGPkEhGRpvHSvjfH",
                "created_at": "2017-02-03",
                "expires_at": null,
                "assessment_question_id": "09a8b467-fa8a-4740-bf4a-d25ef7e1a665",
                "category": "risk",
                "key": "other_risks",
                "nomis_alert_code": "PC2",
                "nomis_alert_type": "P",
                "nomis_alert_description": "MAPPA Cat 2",
                "nomis_alert_type_description": "MAPPP Case",
                "imported_from_nomis": true
              },
              {
                "title": "Violent",
                "comments": null,
                "created_at": "2015-02-22",
                "expires_at": null,
                "assessment_question_id": "050b768d-c5e2-4977-a679-489957b2d526",
                "category": "risk",
                "key": "violent",
                "nomis_alert_code": "ROM",
                "nomis_alert_type": "R",
                "nomis_alert_description": "OASys Serious Harm-Medium",
                "nomis_alert_type_description": "Risk",
                "imported_from_nomis": true
              },
              {
                "title": "Health issue",
                "comments": null,
                "created_at": "2014-07-28",
                "expires_at": null,
                "assessment_question_id": "9454fe6a-f994-4ffe-8a90-f64074627ae7",
                "category": "health",
                "key": "health_issue",
                "nomis_alert_code": "ND",
                "nomis_alert_type": "DISAB",
                "nomis_alert_description": "No Disability",
                "nomis_alert_type_description": "Unknown",
                "imported_from_nomis": true
              },
              {
                "title": "Health issue",
                "comments": null,
                "created_at": "2014-07-31",
                "expires_at": null,
                "assessment_question_id": "9454fe6a-f994-4ffe-8a90-f64074627ae7",
                "category": "health",
                "key": "health_issue",
                "nomis_alert_code": "ND",
                "nomis_alert_type": "DISAB",
                "nomis_alert_description": "No Disability",
                "nomis_alert_type_description": "Unknown",
                "imported_from_nomis": true
              },
              {
                "title": "Health issue",
                "comments": null,
                "created_at": "2014-10-16",
                "expires_at": null,
                "assessment_question_id": "9454fe6a-f994-4ffe-8a90-f64074627ae7",
                "category": "health",
                "key": "health_issue",
                "nomis_alert_code": "ND",
                "nomis_alert_type": "DISAB",
                "nomis_alert_description": "No Disability",
                "nomis_alert_type_description": "Unknown",
                "imported_from_nomis": true
              }
            ],
            "csra": "Standard"
          },
          "relationships": {
            "person": {
              "data": {
                "id": "ace26624-57e2-4f21-a1d5-3572bba8e264",
                "type": "people"
              }
            },
            "category": {
              "data": {
                "id": "b0126695-f856-43f3-8d31-00a0ba0581af",
                "type": "categories"
              }
            },
            "documents": { "data": [] },
            "person_escort_record": { "data": null },
            "youth_risk_assessment": { "data": null }
          }
        },
        {
          "id": "53056571-57be-429d-99e0-8dc0f2f1ca3f",
          "type": "locations",
          "attributes": {
            "key": "bai",
            "title": "BELMARSH (HMP)",
            "location_type": "prison",
            "nomis_agency_id": "BAI",
            "can_upload_documents": false,
            "young_offender_institution": false,
            "premise": "fSWLHLfSWLHL",
            "locality": "QHTCPQHTCP",
            "city": "London",
            "country": "England",
            "postcode": "WX14 7HV",
            "latitude": null,
            "longitude": null,
            "created_at": "2026-09-01T14:48:41+01:00",
            "disabled_at": null,
            "extradition_capable": null
          },
          "relationships": {
            "suppliers": {
              "data": [
                {
                  "id": "3ef88a47-6f1f-5b9b-b2fc-c0fe42cb0c92",
                  "type": "suppliers"
                }
              ]
            }
          }
        },
        {
          "id": "2b1a813b-ab77-4e77-acb8-2516608175e0",
          "type": "locations",
          "attributes": {
            "key": "mps22",
            "title": "Hammersmith Custody Suite",
            "location_type": "police",
            "nomis_agency_id": "MPS22",
            "can_upload_documents": false,
            "young_offender_institution": false,
            "premise": null,
            "locality": null,
            "city": null,
            "country": null,
            "postcode": "W6 8AU",
            "latitude": 51.491062,
            "longitude": -0.223227,
            "created_at": "2026-09-01T14:48:53+01:00",
            "disabled_at": null,
            "extradition_capable": true
          },
          "relationships": {
            "suppliers": {
              "data": [
                {
                  "id": "3ef88a47-6f1f-5b9b-b2fc-c0fe42cb0c92",
                  "type": "suppliers"
                }
              ]
            }
          }
        },
        {
          "id": "c2deb882-3a10-4bbd-8e9b-a2a896c5e1b3",
          "type": "extradition_flight",
          "attributes": {
            "flight_number": "BA0123",
            "flight_time": "2020-08-07T14:30:00Z"
          },
          "relationships": {
            "move": {
              "data": { 
                "id": "52f109a6-379b-4c24-9159-e563697cf274",
                "type": "moves"
              }
            }
          }
        }
      ]
    }
    ```

