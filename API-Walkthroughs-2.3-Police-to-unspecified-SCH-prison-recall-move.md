# Moves API Walkthrough

## 2. Police to an unspecified Prison/STC/SCH prison recall moves

### 2.3 Move for a known person from a Police station to an unspecified SCH with a specific move date

1. **[FRONTEND]** The initial move record is created in a `requested` state with a specific move date by a PECS Police user via the frontend. A new profile is assigned to the move and a document is attached to the profile.
    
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
      --header 'idempotency-key: 1fe9fbb8-42af-42a5-81ce-60a015fb4cf7' \
      --data '{ "data": { "type": "profiles" } }'
    
    # upload a document
    curl --request POST \
      --url http://server/api/documents \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: multipart/form-data; boundary=---011000010111000001101001' \
      --header 'idempotency-key: bea1d3ab-a592-4ff6-9ba6-c2f50513024b' \
      --form 'data[attributes][file]=@path/to/the/file/hello_world.txt'
    
    # attach the uploaded document to the profile
    curl --request PATCH \
      --url http://server/api/people/747f3914-620a-441a-847f-472c79def26c/profiles/47ed763d-cab9-4325-9969-39cc2de53058 \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: 1e8769b7-5ee5-4672-a146-236f9006a56c' \
      --data '{
      "data": {
        "id": "47ed763d-cab9-4325-9969-39cc2de53058",
        "type": "profiles",
        "relationships": {
          "documents": {
            "data": [
              {
                "type": "documents",
                "id": "808799b3-c3a9-485a-b29b-72f899409607"
              }
            ]
          }
        }
      }
    }'

    # create move request (Guildford Custody Suite to [unknown SCH]) with a specific move date, using the new profile
    curl --request POST \
      --url http://server/api/moves \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: 20b4d991-fdaf-4620-9b8a-82111234ef2d' \
      --data '{
      "data": {
        "type": "moves",
        "attributes": {
          "date": "2020-07-30",
          "time_due": "2020-07-30T09:00:00+01:00",
          "status": "requested",
          "additional_information": "example Police to unspecified SCH prison_recall transfer: Guildford Custody Suite to an unspecified SCH",
          "move_type": "prison_recall"
        },
        "relationships": {
          "profile": {
            "data": {
              "type": "profiles",
              "id": "e6b33a84-e2e2-4b53-8e60-1a282f5ed076"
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
      --url 'http://server/api/moves?filter%5Bdate_from%5D=2020-07-30&filter%5Bdate_to%5D=2020-07-30&filter%5Bstatus%5D=requested&include=profile.person%2Cprofile.documents%2Cfrom_location%2Cto_location' \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX'
    ```
  
    This will return the following JSON:
  
    ```jsonc
    {
      "data": [
        {
          "id": "d3ef9ffc-ad6c-4c20-9195-468f4dfac600",
          "type": "moves",
          "attributes": {
            "additional_information": "example Police to unspecified SCH prison_recall transfer: Guildford Custody Suite to an unspecified SCH",
            "cancellation_reason": null,
            "cancellation_reason_comment": null,
            "created_at": "2020-07-27T17:26:46+01:00",
            "date": "2020-07-30",
            "date_from": null,
            "date_to": null,
            "move_agreed": null,
            "move_agreed_by": null,
            "move_type": "prison_recall",
            "reference": "RUH4867H",
            "rejection_reason": null,
            "status": "requested",
            "time_due": "2020-07-30T09:00:00+01:00",
            "updated_at": "2020-07-27T17:26:46+01:00"
          },
          "relationships": {
            "profile": {
              "data": {
                "id": "e6b33a84-e2e2-4b53-8e60-1a282f5ed076",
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
          "id": "e6b33a84-e2e2-4b53-8e60-1a282f5ed076",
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
              "data": [
                {
                  "id": "21fbf29c-07d6-41b3-8589-f9d4d203edb4",
                  "type": "documents"
                }
              ]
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
                },
                {
                  "id": "815249be-888a-479d-a2ba-3af147a4d204",
                  "type": "profiles"
                },
                {
                  "id": "47ed763d-cab9-4325-9969-39cc2de53058",
                  "type": "profiles"
                }
              ]
            }
          }
        },
        {
          "id": "21fbf29c-07d6-41b3-8589-f9d4d203edb4",
          "type": "documents",
          "attributes": {
            "url": "http://localhost:5001/rails/active_storage/disk/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaDdDRG9JYTJWNVNTSWhZV0YzTm1kbk5XcHpZWHB3Y0RWaGNqVmlZV1oyY3pONGRqZHBiUVk2QmtWVU9oQmthWE53YjNOcGRHbHZia2tpVFdGMGRHRmphRzFsYm5RN0lHWnBiR1Z1WVcxbFBTSm9aV3hzYjE5M2IzSnNaQzUwZUhRaU95Qm1hV3hsYm1GdFpTbzlWVlJHTFRnbkoyaGxiR3h2WDNkdmNteGtMblI0ZEFZN0JsUTZFV052Ym5SbGJuUmZkSGx3WlVraUQzUmxlSFF2Y0d4aGFXNEdPd1pVIiwiZXhwIjoiMjAyMC0wNy0yN1QxNjo1NjozMloiLCJwdXIiOiJibG9iX2tleSJ9fQ==--2a6d4138f38f585aac56a18abf5bdcfa8225b67b/hello_world.txt?content_type=text%2Fplain&disposition=attachment%3B+filename%3D%22hello_world.txt%22%3B+filename%2A%3DUTF-8%27%27hello_world.txt",
            "filename": "hello_world.txt",
            "filesize": 13,
            "content_type": "text/plain"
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
        "self": "http://localhost:5001/api/moves?filter%5Bdate_from%5D=2020-07-30&filter%5Bdate_to%5D=2020-07-30&filter%5Bstatus%5D=requested&include=profile.person%2Cprofile.documents%2Cfrom_location%2Cto_location&page%5Bnumber%5D=1&page%5Bsize%5D=20",
        "first": "http://localhost:5001/api/moves?filter%5Bdate_from%5D=2020-07-30&filter%5Bdate_to%5D=2020-07-30&filter%5Bstatus%5D=requested&include=profile.person%2Cprofile.documents%2Cfrom_location%2Cto_location&page%5Bnumber%5D=1&page%5Bsize%5D=20",
        "prev": null,
        "next": null,
        "last": "http://localhost:5001/api/moves?filter%5Bdate_from%5D=2020-07-30&filter%5Bdate_to%5D=2020-07-30&filter%5Bstatus%5D=requested&include=profile.person%2Cprofile.documents%2Cfrom_location%2Cto_location&page%5Bnumber%5D=1&page%5Bsize%5D=20"
      },
      "meta": {
        "pagination": {
          "per_page": 20,
          "total_pages": 1,
          "total_objects": 1,
          "links": {
            "first": "/api/moves?filter%5Bdate_from%5D=2020-07-30&filter%5Bdate_to%5D=2020-07-30&filter%5Bstatus%5D=requested&include=profile.person%2Cprofile.documents%2Cfrom_location%2Cto_location&page=1",
            "last": "/api/moves?filter%5Bdate_from%5D=2020-07-30&filter%5Bdate_to%5D=2020-07-30&filter%5Bstatus%5D=requested&include=profile.person%2Cprofile.documents%2Cfrom_location%2Cto_location&page=1"
          }
        }
      }
    }
    ```

3. The document(s) should be downloaded immediately

    ```bash
    # download the document - note that although no authoristation is required, the URL is short lived and will time out after 5 minutes
    curl --request GET --verbose \
      --url 'http://server/rails/active_storage/disk/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaDdDRG9JYTJWNVNTSWhZV0YzTm1kbk5XcHpZWHB3Y0RWaGNqVmlZV1oyY3pONGRqZHBiUVk2QmtWVU9oQmthWE53YjNOcGRHbHZia2tpVFdGMGRHRmphRzFsYm5RN0lHWnBiR1Z1WVcxbFBTSm9aV3hzYjE5M2IzSnNaQzUwZUhRaU95Qm1hV3hsYm1GdFpTbzlWVlJHTFRnbkoyaGxiR3h2WDNkdmNteGtMblI0ZEFZN0JsUTZFV052Ym5SbGJuUmZkSGx3WlVraUQzUmxlSFF2Y0d4aGFXNEdPd1pVIiwiZXhwIjoiMjAyMC0wNy0yN1QxNjo1NjozMloiLCJwdXIiOiJibG9iX2tleSJ9fQ==--2a6d4138f38f585aac56a18abf5bdcfa8225b67b/hello_world.txt?content_type=text%2Fplain&disposition=attachment%3B%2Bfilename%3D%22hello_world.txt%22%3B%2Bfilename*%3DUTF-8'\'''\''hello_world.txt'
    ```

4. The supplier should set the move's to_location to the intended destination (based on the circumstances of the move and move_type). Posting to the `redirects` endpoint will update the to_location.

    ```bash
    curl --request POST \
      --url http://server/api/moves/d3ef9ffc-ad6c-4c20-9195-468f4dfac600/redirects \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: 17c78439-9f2d-4197-9af0-e6b896f23d2c' \
      --data '{
      "data": {
        "type": "redirects",
        "attributes": {
          "timestamp": "2020-07-27T16:52:33.330Z",
          "notes": "updating destination to Adel Beck SCH"
        },
        "relationships": {
          "to_location": {
            "data": {
              "type": "locations",
              "id": "5e5da09d-a1b3-46c2-9f62-87c458893c21"
            }
          }
        }
      }
    }'
    ```
    
    This will return a 204 No Content response.

5. Now that a destination is set, the new move can then be accepted changing its status from "requested" to "booked" by calling the `accept` endpoint:

    ```bash
    curl --request POST \
      --url http://server/api/moves/d3ef9ffc-ad6c-4c20-9195-468f4dfac600/accept \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: 330e33cc-c63f-4c57-8bcf-4a48870fe5fc' \
      --data '{
      "data": {
        "type": "accepts",
        "attributes": {
          "timestamp": "2020-07-27T16:53:00.298Z"
        }
      }
    }'
    ```

    This will return a 204 No Content response.

6. Journeys should be added to move: please see the separate Journey API walkthrough document.

7. The move can be started, changing its status from "booked" to "in_transit" by calling the `start` endpoint:

    ```bash
    curl --request POST \
      --url http://server/api/moves/d3ef9ffc-ad6c-4c20-9195-468f4dfac600/start \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: 41c3a063-fec2-492f-b540-f991845fac03' \
      --data '{
      "data": {
        "type": "starts",
        "attributes": {
          "timestamp": "2020-07-27T16:53:11.358Z",
          "notes": "van on the way"
        }
      }
    }'
    ```

    This will return a 204 No Content response.

8. Finally, the move can be completed, changing its status from "in_transit" to "completed" by posting to the `complete` endpoint:

    ```bash
    curl --request POST \
      --url http://server/api/moves/d3ef9ffc-ad6c-4c20-9195-468f4dfac600/complete \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: 6fdc67a4-27e9-40fb-8523-89b8ce27d0e6' \
      --data '{
      "data": {
        "type": "completes",
        "attributes": {
          "timestamp": "2020-07-27T16:53:22.841Z",
          "notes": "all is well"
        }
      }
    }'
    ```

    This will return a 204 No Content response.


9. The move record can be retrieved at any time to verify its attributes:

    ```bash
    curl --request GET \
      --url 'http://server/api/moves/d3ef9ffc-ad6c-4c20-9195-468f4dfac600?include=profile.person%2Cprofile.documents%2Cfrom_location%2Cto_location' \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX'
    ```
    
    Which returns:
    
    ```jsonc
    {
      "data": {
        "id": "d3ef9ffc-ad6c-4c20-9195-468f4dfac600",
        "type": "moves",
        "attributes": {
          "additional_information": "example Police to unspecified SCH prison_recall transfer: Guildford Custody Suite to an unspecified SCH",
          "cancellation_reason": null,
          "cancellation_reason_comment": null,
          "created_at": "2020-07-27T17:26:46+01:00",
          "date": "2020-07-30",
          "date_from": null,
          "date_to": null,
          "move_agreed": null,
          "move_agreed_by": null,
          "move_type": "prison_recall",
          "reference": "RUH4867H",
          "rejection_reason": null,
          "status": "completed",
          "time_due": "2020-07-30T09:00:00+01:00",
          "updated_at": "2020-07-27T17:53:45+01:00"
        },
        "relationships": {
          "profile": {
            "data": {
              "id": "e6b33a84-e2e2-4b53-8e60-1a282f5ed076",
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
              "id": "5e5da09d-a1b3-46c2-9f62-87c458893c21",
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
          "id": "e6b33a84-e2e2-4b53-8e60-1a282f5ed076",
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
              "data": [
                {
                  "id": "21fbf29c-07d6-41b3-8589-f9d4d203edb4",
                  "type": "documents"
                }
              ]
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
                },
                {
                  "id": "815249be-888a-479d-a2ba-3af147a4d204",
                  "type": "profiles"
                },
                {
                  "id": "47ed763d-cab9-4325-9969-39cc2de53058",
                  "type": "profiles"
                }
              ]
            }
          }
        },
        {
          "id": "21fbf29c-07d6-41b3-8589-f9d4d203edb4",
          "type": "documents",
          "attributes": {
            "url": "http://localhost:5001/rails/active_storage/disk/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaDdDRG9JYTJWNVNTSWhZV0YzTm1kbk5XcHpZWHB3Y0RWaGNqVmlZV1oyY3pONGRqZHBiUVk2QmtWVU9oQmthWE53YjNOcGRHbHZia2tpVFdGMGRHRmphRzFsYm5RN0lHWnBiR1Z1WVcxbFBTSm9aV3hzYjE5M2IzSnNaQzUwZUhRaU95Qm1hV3hsYm1GdFpTbzlWVlJHTFRnbkoyaGxiR3h2WDNkdmNteGtMblI0ZEFZN0JsUTZFV052Ym5SbGJuUmZkSGx3WlVraUQzUmxlSFF2Y0d4aGFXNEdPd1pVIiwiZXhwIjoiMjAyMC0wNy0yN1QxNjo1ODo0OFoiLCJwdXIiOiJibG9iX2tleSJ9fQ==--1471254fdee229790328700dcb6c6acf459a2161/hello_world.txt?content_type=text%2Fplain&disposition=attachment%3B+filename%3D%22hello_world.txt%22%3B+filename%2A%3DUTF-8%27%27hello_world.txt",
            "filename": "hello_world.txt",
            "filesize": 13,
            "content_type": "text/plain"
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
          "id": "5e5da09d-a1b3-46c2-9f62-87c458893c21",
          "type": "locations",
          "attributes": {
            "key": "sch1",
            "title": "Adel Beck Secure Children's Home",
            "location_type": "secure_childrens_home",
            "nomis_agency_id": "SCH1",
            "can_upload_documents": true,
            "disabled_at": null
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
        }
      ]
    }
    ```