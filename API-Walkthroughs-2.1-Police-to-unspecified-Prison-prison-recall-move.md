# Moves API Walkthrough

## 2. Police to an unspecified Prison/STC/SCH prison recall moves

### 2.1 Move for a known person from a Police station to an unspecified Prison with a specific move date

1. **[FRONTEND]** The initial move record is created in a `requested` state with a specific move date by a PECS Police user via the frontend. A new profile is assigned to the move.
    
    It is not expected that suppliers would create the initial record. For the purposes of testing however, frontend requests can be simulated with the following calls:

    ```bash
    # find person by police national computer number (PNC)
    curl --request GET \
      --url 'http://server/api/people?filter%5Bpolice_national_computer%5D=14%2F120018R&include=profiles' \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX'

    # create a new profile synchronised with Nomis alerts
    curl --request POST \
      --url http://server/api/people/747f3914-620a-441a-847f-472c79def26c/profiles \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: a626f3ff-c9dc-4b4b-b9eb-fa09da12336e' \
      --data '{ "data": { "type": "profiles" } }'
      

    # create move request (Guildford Custody Suite to [unknown prison]) with a specific move date, using the new profile
    curl --request POST \
      --url http://server/api/moves \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: dd49d85c-9f35-493b-80eb-8bab21613840' \
      --data '{
      "data": {
        "type": "moves",
        "attributes": {
          "date": "2020-07-29",
          "time_due": "2020-07-29T09:00:00+01:00",
          "status": "requested",
          "additional_information": "example Police to unspecified Prison prison_recall transfer: Guildford Custody Suite to an unspecified prison",
          "move_type": "prison_recall"
        },
        "relationships": {
          "profile": {
            "data": {
              "type": "profiles",
              "id": "0e90d805-264f-4450-ab17-195c2c9cb2ee"
            }
          },
          "from_location": {
            "data": {
              "type": "locations",
              "id": "8fadb516-f10a-45b1-91b7-a256196829f9"
            }
          },
          "to_location": {
            "data": null
          }
        }
      }
    }'
    ```

2. Suppliers can retrieve a list of requested moves for specific dates by calling the get moves endpoint with appropriate filters
    
    ```bash
    curl --request GET \
      --url 'http://server/api/moves?filter%5Bdate_from%5D=2020-07-29&filter%5Bdate_to%5D=2020-07-29&filter%5Bstatus%5D=requested&include=profile.person%2Cfrom_location%2Cto_location' \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX'
    ```
  
    This will return the following JSON:
  
    ```jsonc
    {
      "data": [
        {
          "id": "085ee036-9c27-4719-b674-5d1aab94c060",
          "type": "moves",
          "attributes": {
            "additional_information": "example Police to unspecified Prison prison_recall transfer: Guildford Custody Suite to an unspecified prison",
            "cancellation_reason": null,
            "cancellation_reason_comment": null,
            "created_at": "2020-07-27T11:46:08+01:00",
            "date": "2020-07-29",
            "date_from": null,
            "date_to": null,
            "move_agreed": null,
            "move_agreed_by": null,
            "move_type": "prison_recall",
            "reference": "YPW5217X",
            "rejection_reason": null,
            "status": "requested",
            "time_due": "2020-07-29T09:00:00+01:00",
            "updated_at": "2020-07-27T11:46:08+01:00"
          },
          "relationships": {
            "profile": {
              "data": {
                "id": "0e90d805-264f-4450-ab17-195c2c9cb2ee",
                "type": "profiles"
              }
            },
            "from_location": {
              "data": {
                "id": "8fadb516-f10a-45b1-91b7-a256196829f9",
                "type": "locations"
              }
            },
            "to_location": {
              "data": null
            },
            "prison_transfer_reason": {
              "data": null
            },
            "court_hearings": {
              "data": []
            },
            "allocation": {
              "data": null
            },
            "original_move": {
              "data": null
            }
          }
        }
      ],
      "included": [
        {
          "id": "0e90d805-264f-4450-ab17-195c2c9cb2ee",
          "type": "profiles",
          "attributes": {
            "assessment_answers": [
              {
                "title": "Any other risks",
                "comments": "lAzCdJPxAuYiYJlAzCdJPxAuYiYJ",
                "created_at": "2014-10-17",
                "expires_at": "2015-11-04",
                "assessment_question_id": "4e37ac1a-a461-45a8-bca9-f0e994d3105e",
                "category": "risk",
                "key": "other_risks",
                "nomis_alert_type": "P",
                "nomis_alert_code": "P0",
                "nomis_alert_type_description": "MAPPP Case",
                "nomis_alert_description": "MAPPA Nominal",
                "imported_from_nomis": true
              },
              {
                "title": "Violent",
                "comments": null,
                "created_at": "2015-02-22",
                "expires_at": null,
                "assessment_question_id": "af8cfc67-757c-4019-9d5e-618017de1617",
                "category": "risk",
                "key": "violent",
                "nomis_alert_type": "R",
                "nomis_alert_code": "ROM",
                "nomis_alert_type_description": "Risk",
                "nomis_alert_description": "OASys Serious Harm-Medium",
                "imported_from_nomis": true
              },
              {
                "title": "Violent",
                "comments": "HRErJMfhUuLHisGPkEhGRpvHSvjfHHRErJMfhUuLHisGPkEhGRpvHSvjfH",
                "created_at": "2017-02-03",
                "expires_at": null,
                "assessment_question_id": "af8cfc67-757c-4019-9d5e-618017de1617",
                "category": "risk",
                "key": "violent",
                "nomis_alert_type": "P",
                "nomis_alert_code": "PC2",
                "nomis_alert_type_description": "MAPPP Case",
                "nomis_alert_description": "MAPPA Cat 2",
                "imported_from_nomis": true
              },
              {
                "title": "Health issue",
                "comments": null,
                "created_at": "2014-07-28",
                "expires_at": null,
                "assessment_question_id": "8872ad2e-b1b6-44c1-a937-b7540e633355",
                "category": "health",
                "key": "health_issue",
                "nomis_alert_type": "DISAB",
                "nomis_alert_code": "ND",
                "nomis_alert_type_description": "Unknown",
                "nomis_alert_description": "No Disability",
                "imported_from_nomis": true
              },
              {
                "title": "Health issue",
                "comments": null,
                "created_at": "2014-07-31",
                "expires_at": null,
                "assessment_question_id": "8872ad2e-b1b6-44c1-a937-b7540e633355",
                "category": "health",
                "key": "health_issue",
                "nomis_alert_type": "DISAB",
                "nomis_alert_code": "ND",
                "nomis_alert_type_description": "Unknown",
                "nomis_alert_description": "No Disability",
                "imported_from_nomis": true
              },
              {
                "title": "Health issue",
                "comments": null,
                "created_at": "2014-10-16",
                "expires_at": null,
                "assessment_question_id": "8872ad2e-b1b6-44c1-a937-b7540e633355",
                "category": "health",
                "key": "health_issue",
                "nomis_alert_type": "DISAB",
                "nomis_alert_code": "ND",
                "nomis_alert_type_description": "Unknown",
                "nomis_alert_description": "No Disability",
                "imported_from_nomis": true
              }
            ]
          },
          "relationships": {
            "person": {
              "data": {
                "id": "747f3914-620a-441a-847f-472c79def26c",
                "type": "people"
              }
            },
            "documents": {
              "data": []
            },
            "person_escort_record": {
              "data": null
            }
          }
        },
        {
          "id": "747f3914-620a-441a-847f-472c79def26c",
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
                "id": "a4f988ba-5ebc-4b24-9dfe-b7fa0c23c30e",
                "type": "ethnicities"
              }
            },
            "gender": {
              "data": {
                "id": "ffac6763-26d6-4425-8005-6e5d052aed88",
                "type": "genders"
              }
            },
            "profiles": {
              "data": [
                {
                  "id": "28087623-d310-4a1c-bf17-b992b74e30c2",
                  "type": "profiles"
                },
                {
                  "id": "f7769f3e-51e3-4b03-91b7-1eb4a79e98f6",
                  "type": "profiles"
                },
                {
                  "id": "d9a7e87e-b031-4da2-ae13-852aab708aac",
                  "type": "profiles"
                },
                {
                  "id": "da8e9326-a417-434a-b67e-66a4e15078d4",
                  "type": "profiles"
                },
                {
                  "id": "a631cf66-0ee8-4252-9ef0-408c27ba5c15",
                  "type": "profiles"
                },
                {
                  "id": "536068a5-a22e-4c5f-b078-f69c931cd9f1",
                  "type": "profiles"
                },
                {
                  "id": "98be8b71-eaf8-4563-bcd0-05af9a80f262",
                  "type": "profiles"
                },
                {
                  "id": "cee8cd95-656b-4967-a69e-0fa909b70727",
                  "type": "profiles"
                },
                {
                  "id": "28aa50ea-43be-4167-bd6f-6eb8aca74aa1",
                  "type": "profiles"
                },
                {
                  "id": "d93c8000-f640-495a-958f-c3339b1ee5ac",
                  "type": "profiles"
                },
                {
                  "id": "961fd84e-bc6b-45a5-88b6-fb8faa6ff0e7",
                  "type": "profiles"
                },
                {
                  "id": "4617f73c-c762-4794-a562-e7a16d2e4d4d",
                  "type": "profiles"
                },
                {
                  "id": "0e90d805-264f-4450-ab17-195c2c9cb2ee",
                  "type": "profiles"
                },
                {
                  "id": "c1f98396-8882-4dfb-81c0-e8e2948f9e45",
                  "type": "profiles"
                },
                {
                  "id": "9e5bfecd-1073-4fdf-8f8f-58ba4b843173",
                  "type": "profiles"
                },
                {
                  "id": "513d4b98-eeb4-437f-ba1f-00f9b1c5bc8d",
                  "type": "profiles"
                },
                {
                  "id": "e6b33a84-e2e2-4b53-8e60-1a282f5ed076",
                  "type": "profiles"
                },
                {
                  "id": "890b14ee-e364-4e68-bb29-9c94ef12451e",
                  "type": "profiles"
                }
              ]
            }
          }
        },
        {
          "id": "8fadb516-f10a-45b1-91b7-a256196829f9",
          "type": "locations",
          "attributes": {
            "key": "sry016",
            "title": "Guildford Custody Suite",
            "location_type": "police",
            "nomis_agency_id": "SRY016",
            "can_upload_documents": false,
            "disabled_at": null
          },
          "relationships": {
            "suppliers": {
              "data": [
                {
                  "id": "bccf4d77-984d-560c-9ffd-9badbb9157ca",
                  "type": "suppliers"
                }
              ]
            }
          }
        }
      ],
      "links": {
        "self": "http://localhost:5001/api/moves?filter%5Bdate_from%5D=2020-07-29&filter%5Bdate_to%5D=2020-07-29&filter%5Bstatus%5D=requested&include=profile.person%2Cfrom_location%2Cto_location&page%5Bnumber%5D=1&page%5Bsize%5D=20",
        "first": "http://localhost:5001/api/moves?filter%5Bdate_from%5D=2020-07-29&filter%5Bdate_to%5D=2020-07-29&filter%5Bstatus%5D=requested&include=profile.person%2Cfrom_location%2Cto_location&page%5Bnumber%5D=1&page%5Bsize%5D=20",
        "prev": null,
        "next": null,
        "last": "http://localhost:5001/api/moves?filter%5Bdate_from%5D=2020-07-29&filter%5Bdate_to%5D=2020-07-29&filter%5Bstatus%5D=requested&include=profile.person%2Cfrom_location%2Cto_location&page%5Bnumber%5D=1&page%5Bsize%5D=20"
      },
      "meta": {
        "pagination": {
          "per_page": 20,
          "total_pages": 1,
          "total_objects": 1,
          "links": {
            "first": "/api/moves?filter%5Bdate_from%5D=2020-07-29&filter%5Bdate_to%5D=2020-07-29&filter%5Bstatus%5D=requested&include=profile.person%2Cfrom_location%2Cto_location&page=1",
            "last": "/api/moves?filter%5Bdate_from%5D=2020-07-29&filter%5Bdate_to%5D=2020-07-29&filter%5Bstatus%5D=requested&include=profile.person%2Cfrom_location%2Cto_location&page=1"
          }
        }
      }
    }
    ```

3. The supplier should set the move's to_location to the intended destination (based on the circumstances of the move and move_type). Posting to the `redirects` endpoint will update the to_location.

    ```bash
    curl --request POST \
      --url http://server/api/moves/085ee036-9c27-4719-b674-5d1aab94c060/redirects \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: b523aefd-c112-4963-8cbc-b3f5c2fb487e' \
      --data '{
      "data": {
        "type": "redirects",
        "attributes": {
          "timestamp": "2020-07-27T11:03:04.086Z",
          "notes": "updating destination to HMP Brinsford"
        },
        "relationships": {
          "to_location": {
            "data": {
              "type": "locations",
              "id": "067c2855-fa41-493d-9c80-1311a4f7ba45"
            }
          }
        }
      }
    }'
    ```
    
    This will return a 204 No Content response.

4. Now that a destination is set, the new move can then be accepted changing its status from "requested" to "booked" by calling the `accept` endpoint:

    ```bash
    curl --request POST \
      --url http://server/api/moves/085ee036-9c27-4719-b674-5d1aab94c060/accept \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: 5816033c-8c0e-40f8-aed6-cd34e7198e66' \
      --data '{
      "data": {
        "type": "accepts",
        "attributes": {
          "timestamp": "2020-07-27T11:03:17.935Z"
        }
      }
    }'
    ```

    This will return a 204 No Content response.

5. Journeys should be added to move: please see the separate Journey API walkthrough document.

6. The move can be started, changing its status from "booked" to "in_transit" by calling the `start` endpoint:

    ```bash
    curl --request POST \
      --url http://server/api/moves/085ee036-9c27-4719-b674-5d1aab94c060/start \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: 5cd026eb-720f-4913-bea7-dd033bc627f6' \
      --data '{
      "data": {
        "type": "starts",
        "attributes": {
          "timestamp": "2020-07-27T11:03:31.142Z",
          "notes": "van on the way"
        }
      }
    }'
    ```

    This will return a 204 No Content response.


7. Finally, the move can be completed, changing its status from "in_transit" to "completed" by posting to the `complete` endpoint:

    ```bash
    curl --request POST \
      --url http://server/api/moves/085ee036-9c27-4719-b674-5d1aab94c060/complete \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: a8be4221-2781-44bb-bad2-9a135cee40e5' \
      --data '{
      "data": {
        "type": "completes",
        "attributes": {
          "timestamp": "2020-07-27T11:03:40.452Z",
          "notes": "all is well"
        }
      }
    }'
    ```

    This will return a 204 No Content response.

8. The move record can be retrieved at any time to verify its attributes:

    ```bash
    curl --request GET \
      --url 'http://server/api/moves/085ee036-9c27-4719-b674-5d1aab94c060?include=profile.person%2Cfrom_location%2Cto_location' \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX'
    ```

     Which returns:
     
     ```jsonc
     {
       "data": {
         "id": "085ee036-9c27-4719-b674-5d1aab94c060",
         "type": "moves",
         "attributes": {
           "additional_information": "example Police to unspecified Prison prison_recall transfer: Guildford Custody Suite to an unspecified prison",
           "cancellation_reason": null,
           "cancellation_reason_comment": null,
           "created_at": "2020-07-27T11:46:08+01:00",
           "date": "2020-07-29",
           "date_from": null,
           "date_to": null,
           "move_agreed": null,
           "move_agreed_by": null,
           "move_type": "prison_recall",
           "reference": "YPW5217X",
           "rejection_reason": null,
           "status": "in_transit",
           "time_due": "2020-07-29T09:00:00+01:00",
           "updated_at": "2020-07-27T11:47:14+01:00"
         },
         "relationships": {
           "profile": {
             "data": {
               "id": "0e90d805-264f-4450-ab17-195c2c9cb2ee",
               "type": "profiles"
             }
           },
           "from_location": {
             "data": {
               "id": "8fadb516-f10a-45b1-91b7-a256196829f9",
               "type": "locations"
             }
           },
           "to_location": {
             "data": {
               "id": "067c2855-fa41-493d-9c80-1311a4f7ba45",
               "type": "locations"
             }
           },
           "prison_transfer_reason": {
             "data": null
           },
           "court_hearings": {
             "data": []
           },
           "allocation": {
             "data": null
           },
           "original_move": {
             "data": null
           }
         }
       },
       "included": [
         {
           "id": "0e90d805-264f-4450-ab17-195c2c9cb2ee",
           "type": "profiles",
           "attributes": {
             "assessment_answers": [
               {
                 "title": "Any other risks",
                 "comments": "lAzCdJPxAuYiYJlAzCdJPxAuYiYJ",
                 "created_at": "2014-10-17",
                 "expires_at": "2015-11-04",
                 "assessment_question_id": "4e37ac1a-a461-45a8-bca9-f0e994d3105e",
                 "category": "risk",
                 "key": "other_risks",
                 "nomis_alert_type": "P",
                 "nomis_alert_code": "P0",
                 "nomis_alert_type_description": "MAPPP Case",
                 "nomis_alert_description": "MAPPA Nominal",
                 "imported_from_nomis": true
               },
               {
                 "title": "Violent",
                 "comments": null,
                 "created_at": "2015-02-22",
                 "expires_at": null,
                 "assessment_question_id": "af8cfc67-757c-4019-9d5e-618017de1617",
                 "category": "risk",
                 "key": "violent",
                 "nomis_alert_type": "R",
                 "nomis_alert_code": "ROM",
                 "nomis_alert_type_description": "Risk",
                 "nomis_alert_description": "OASys Serious Harm-Medium",
                 "imported_from_nomis": true
               },
               {
                 "title": "Violent",
                 "comments": "HRErJMfhUuLHisGPkEhGRpvHSvjfHHRErJMfhUuLHisGPkEhGRpvHSvjfH",
                 "created_at": "2017-02-03",
                 "expires_at": null,
                 "assessment_question_id": "af8cfc67-757c-4019-9d5e-618017de1617",
                 "category": "risk",
                 "key": "violent",
                 "nomis_alert_type": "P",
                 "nomis_alert_code": "PC2",
                 "nomis_alert_type_description": "MAPPP Case",
                 "nomis_alert_description": "MAPPA Cat 2",
                 "imported_from_nomis": true
               },
               {
                 "title": "Health issue",
                 "comments": null,
                 "created_at": "2014-07-28",
                 "expires_at": null,
                 "assessment_question_id": "8872ad2e-b1b6-44c1-a937-b7540e633355",
                 "category": "health",
                 "key": "health_issue",
                 "nomis_alert_type": "DISAB",
                 "nomis_alert_code": "ND",
                 "nomis_alert_type_description": "Unknown",
                 "nomis_alert_description": "No Disability",
                 "imported_from_nomis": true
               },
               {
                 "title": "Health issue",
                 "comments": null,
                 "created_at": "2014-07-31",
                 "expires_at": null,
                 "assessment_question_id": "8872ad2e-b1b6-44c1-a937-b7540e633355",
                 "category": "health",
                 "key": "health_issue",
                 "nomis_alert_type": "DISAB",
                 "nomis_alert_code": "ND",
                 "nomis_alert_type_description": "Unknown",
                 "nomis_alert_description": "No Disability",
                 "imported_from_nomis": true
               },
               {
                 "title": "Health issue",
                 "comments": null,
                 "created_at": "2014-10-16",
                 "expires_at": null,
                 "assessment_question_id": "8872ad2e-b1b6-44c1-a937-b7540e633355",
                 "category": "health",
                 "key": "health_issue",
                 "nomis_alert_type": "DISAB",
                 "nomis_alert_code": "ND",
                 "nomis_alert_type_description": "Unknown",
                 "nomis_alert_description": "No Disability",
                 "imported_from_nomis": true
               }
             ]
           },
           "relationships": {
             "person": {
               "data": {
                 "id": "747f3914-620a-441a-847f-472c79def26c",
                 "type": "people"
               }
             },
             "documents": {
               "data": []
             },
             "person_escort_record": {
               "data": null
             }
           }
         },
         {
           "id": "747f3914-620a-441a-847f-472c79def26c",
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
                 "id": "a4f988ba-5ebc-4b24-9dfe-b7fa0c23c30e",
                 "type": "ethnicities"
               }
             },
             "gender": {
               "data": {
                 "id": "ffac6763-26d6-4425-8005-6e5d052aed88",
                 "type": "genders"
               }
             },
             "profiles": {
               "data": [
                 {
                   "id": "28087623-d310-4a1c-bf17-b992b74e30c2",
                   "type": "profiles"
                 },
                 {
                   "id": "f7769f3e-51e3-4b03-91b7-1eb4a79e98f6",
                   "type": "profiles"
                 },
                 {
                   "id": "d9a7e87e-b031-4da2-ae13-852aab708aac",
                   "type": "profiles"
                 },
                 {
                   "id": "da8e9326-a417-434a-b67e-66a4e15078d4",
                   "type": "profiles"
                 },
                 {
                   "id": "a631cf66-0ee8-4252-9ef0-408c27ba5c15",
                   "type": "profiles"
                 },
                 {
                   "id": "536068a5-a22e-4c5f-b078-f69c931cd9f1",
                   "type": "profiles"
                 },
                 {
                   "id": "98be8b71-eaf8-4563-bcd0-05af9a80f262",
                   "type": "profiles"
                 },
                 {
                   "id": "cee8cd95-656b-4967-a69e-0fa909b70727",
                   "type": "profiles"
                 },
                 {
                   "id": "28aa50ea-43be-4167-bd6f-6eb8aca74aa1",
                   "type": "profiles"
                 },
                 {
                   "id": "d93c8000-f640-495a-958f-c3339b1ee5ac",
                   "type": "profiles"
                 },
                 {
                   "id": "961fd84e-bc6b-45a5-88b6-fb8faa6ff0e7",
                   "type": "profiles"
                 },
                 {
                   "id": "4617f73c-c762-4794-a562-e7a16d2e4d4d",
                   "type": "profiles"
                 },
                 {
                   "id": "0e90d805-264f-4450-ab17-195c2c9cb2ee",
                   "type": "profiles"
                 },
                 {
                   "id": "c1f98396-8882-4dfb-81c0-e8e2948f9e45",
                   "type": "profiles"
                 },
                 {
                   "id": "9e5bfecd-1073-4fdf-8f8f-58ba4b843173",
                   "type": "profiles"
                 },
                 {
                   "id": "513d4b98-eeb4-437f-ba1f-00f9b1c5bc8d",
                   "type": "profiles"
                 },
                 {
                   "id": "e6b33a84-e2e2-4b53-8e60-1a282f5ed076",
                   "type": "profiles"
                 },
                 {
                   "id": "890b14ee-e364-4e68-bb29-9c94ef12451e",
                   "type": "profiles"
                 }
               ]
             }
           }
         },
         {
           "id": "8fadb516-f10a-45b1-91b7-a256196829f9",
           "type": "locations",
           "attributes": {
             "key": "sry016",
             "title": "Guildford Custody Suite",
             "location_type": "police",
             "nomis_agency_id": "SRY016",
             "can_upload_documents": false,
             "disabled_at": null
           },
           "relationships": {
             "suppliers": {
               "data": [
                 {
                   "id": "bccf4d77-984d-560c-9ffd-9badbb9157ca",
                   "type": "suppliers"
                 }
               ]
             }
           }
         },
         {
           "id": "067c2855-fa41-493d-9c80-1311a4f7ba45",
           "type": "locations",
           "attributes": {
             "key": "bsi",
             "title": "BRINSFORD (HMP)",
             "location_type": "prison",
             "nomis_agency_id": "BSI",
             "can_upload_documents": false,
             "disabled_at": null
           },
           "relationships": {
             "suppliers": {
               "data": []
             }
           }
         }
       ]
     }
     ```