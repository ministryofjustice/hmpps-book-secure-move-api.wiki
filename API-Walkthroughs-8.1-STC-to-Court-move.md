# Moves API Walkthrough

## 8. Secure Training Centre (STC) to Court moves

### 8.1 Move for a known person from an STC to a Court with a specific move date

1. **[FRONTEND]** The initial move record is created in a `requested` state with a specific move date by a PECS STC user via the frontend. A new profile with an uploaded document are assigned to the move.
    
    It is not expected that suppliers would create the initial record. For the purposes of testing however, frontend requests can be simulated with the following calls:

    ```bash
    # find person by police national computer (PNC) number
    curl --request GET \
      --url 'http://server/api/people?filter%5Bpolice_national_computer%5D=14%2F120018R' \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX'

    # create a new profile synchronised with Nomis alerts
    curl --request POST \
      --url http://server/api/people/747f3914-620a-441a-847f-472c79def26c/profiles \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: d62ce9ad-f2f0-4ecb-b031-cdf0b0ce4e62' \
      --data '{ "data": { "type": "profiles" } }'
      
    # upload a document
    curl --request POST \
      --url http://server/api/documents \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: multipart/form-data; boundary=---011000010111000001101001' \
      --header 'idempotency-key: bbc370dc-393a-4067-aff1-99e7d9b2c507' \
      --form 'data[attributes][file]=@path/to/the/file/hello_world.txt'
      
    # attach the uploaded document to the profile
    curl --request PATCH \
      --url http://server/api/people/747f3914-620a-441a-847f-472c79def26c/profiles/28aa50ea-43be-4167-bd6f-6eb8aca74aa1 \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: dd532ebe-6c15-499f-819d-3bc52f4a659a' \
      --data '{
      "data": {
        "id": "28aa50ea-43be-4167-bd6f-6eb8aca74aa1",
        "type": "profiles",
        "relationships": {
          "documents": {
            "data": [
              {
                "type": "documents",
                "id": "e197d347-83c0-4896-9bba-674be0e20eba"
              }
            ]
          }
        }
      }
    }'

    # create move request (Oakhill STC to Huddersfield Youth Court) with a specific move date, using the new profile
    curl --request POST \
      --url http://server/api/moves \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: 74aa1f96-680c-4d47-b7cb-4d3d82519039' \
      --data '{
      "data": {
        "type": "moves",
        "attributes": {
          "date": "2020-07-24",
          "time_due": "2020-07-24T09:00:00+01:00",
          "status": "requested",
          "additional_information": "example STC to Court transfer",
          "move_type": "court_appearance"
        },
        "relationships": {
          "profile": {
            "data": {
              "type": "profiles",
              "id": "28aa50ea-43be-4167-bd6f-6eb8aca74aa1"
            }
          },
          "from_location": {
            "data": {
              "type": "locations",
              "id": "dbf13bff-0e22-45af-b813-547673c2f456"
            }
          },
          "to_location": {
            "data": {
              "type": "locations",
              "id": "00034e29-9ef8-4802-a2f5-09342bf9f174"
            }
          }
        }
      }
    }'
    ```


2. Suppliers can retrieve a list of requested moves for specific dates by calling the get moves endpoint with appropriate filters
    
    Note that URLs to documents can be retrieved by including profile.documents as an `?include=` parameter. **The URL to a document is short-lived (5 minutes) so the document should be retrieved immediately**, or the get request re-run later to fetch a new document URL.
    
    ```bash
    curl --request GET \
      --url 'http://server/api/moves?filter%5Bdate_from%5D=2020-07-24&filter%5Bdate_to%5D=2020-07-24&filter%5Bstatus%5D=requested&include=profile.person%2Cprofile.documents%2Cfrom_location%2Cto_location' \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX'
    ```
  
    This will return the following JSON:
  
    ```jsonc
    {
      "data": [
        {
          "id": "3460350f-6c1b-4a0a-9b3c-2e584f8ace6d",
          "type": "moves",
          "attributes": {
            "additional_information": "example STC to Court transfer",
            "cancellation_reason": null,
            "cancellation_reason_comment": null,
            "created_at": "2020-07-22T16:04:59+01:00",
            "date": "2020-07-24",
            "date_from": null,
            "date_to": null,
            "move_agreed": null,
            "move_agreed_by": null,
            "move_type": "court_appearance",
            "reference": "CKF5396A",
            "rejection_reason": null,
            "status": "requested",
            "time_due": "2020-07-24T09:00:00+01:00",
            "updated_at": "2020-07-22T16:04:59+01:00"
          },
          "relationships": {
            "profile": {
              "data": {
                "id": "28aa50ea-43be-4167-bd6f-6eb8aca74aa1",
                "type": "profiles"
              }
            },
            "from_location": {
              "data": {
                "id": "dbf13bff-0e22-45af-b813-547673c2f456",
                "type": "locations"
              }
            },
            "to_location": {
              "data": {
                "id": "00034e29-9ef8-4802-a2f5-09342bf9f174",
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
        }
      ],
      "included": [
        {
          "id": "28aa50ea-43be-4167-bd6f-6eb8aca74aa1",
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
                  "id": "e197d347-83c0-4896-9bba-674be0e20eba",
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
                }
              ]
            }
          }
        },
        {
          "id": "e197d347-83c0-4896-9bba-674be0e20eba",
          "type": "documents",
          "attributes": {
            "url": "http://localhost:5001/rails/active_storage/disk/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaDdDRG9JYTJWNVNTSWhaM0kzWkhKcmRuUmljelpwY1doc2VuRnpaSE15YjI5dloybzRiZ1k2QmtWVU9oQmthWE53YjNOcGRHbHZia2tpVFdGMGRHRmphRzFsYm5RN0lHWnBiR1Z1WVcxbFBTSm9aV3hzYjE5M2IzSnNaQzUwZUhRaU95Qm1hV3hsYm1GdFpTbzlWVlJHTFRnbkoyaGxiR3h2WDNkdmNteGtMblI0ZEFZN0JsUTZFV052Ym5SbGJuUmZkSGx3WlVraUQzUmxlSFF2Y0d4aGFXNEdPd1pVIiwiZXhwIjoiMjAyMC0wNy0yM1QxMTo1OTo1M1oiLCJwdXIiOiJibG9iX2tleSJ9fQ==--809f008ad3adfa3390c8054e58e73f6b45532fc5/hello_world.txt?content_type=text%2Fplain&disposition=attachment%3B+filename%3D%22hello_world.txt%22%3B+filename%2A%3DUTF-8%27%27hello_world.txt",
            "filename": "hello_world.txt",
            "filesize": 12,
            "content_type": "text/plain"
          }
        },
        {
          "id": "dbf13bff-0e22-45af-b813-547673c2f456",
          "type": "locations",
          "attributes": {
            "key": "stc3",
            "title": "Oakhill Secure Training Centre",
            "location_type": "secure_training_centre",
            "nomis_agency_id": "STC3",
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
        },
        {
          "id": "00034e29-9ef8-4802-a2f5-09342bf9f174",
          "type": "locations",
          "attributes": {
            "key": "hudryc",
            "title": "Huddersfield Youth Court",
            "location_type": "court",
            "nomis_agency_id": "HUDRYC",
            "can_upload_documents": false,
            "disabled_at": null
          },
          "relationships": {
            "suppliers": {
              "data": []
            }
          }
        }
      ],
      "links": {
        "self": "http://localhost:5001/api/moves?filter%5Bdate_from%5D=2020-07-24&filter%5Bdate_to%5D=2020-07-24&filter%5Bstatus%5D=requested&include=profile.person%2Cprofile.documents%2Cfrom_location%2Cto_location&page%5Bnumber%5D=1&page%5Bsize%5D=20",
        "first": "http://localhost:5001/api/moves?filter%5Bdate_from%5D=2020-07-24&filter%5Bdate_to%5D=2020-07-24&filter%5Bstatus%5D=requested&include=profile.person%2Cprofile.documents%2Cfrom_location%2Cto_location&page%5Bnumber%5D=1&page%5Bsize%5D=20",
        "prev": null,
        "next": null,
        "last": "http://5001/api/moves?filter%5Bdate_from%5D=2020-07-24&filter%5Bdate_to%5D=2020-07-24&filter%5Bstatus%5D=requested&include=profile.person%2Cprofile.documents%2Cfrom_location%2Cto_location&page%5Bnumber%5D=1&page%5Bsize%5D=20"
      },
      "meta": {
        "pagination": {
          "per_page": 20,
          "total_pages": 1,
          "total_objects": 1,
          "links": {
            "first": "/api/moves?filter%5Bdate_from%5D=2020-07-24&filter%5Bdate_to%5D=2020-07-24&filter%5Bstatus%5D=requested&include=profile.person%2Cprofile.documents%2Cfrom_location%2Cto_location&page=1",
            "last": "/api/moves?filter%5Bdate_from%5D=2020-07-24&filter%5Bdate_to%5D=2020-07-24&filter%5Bstatus%5D=requested&include=profile.person%2Cprofile.documents%2Cfrom_location%2Cto_location&page=1"
          }
        }
      }
    }
    
    # download the document - note that although no authoristation is required, the URL is short lived and will time out after 5 minutes
    curl --request GET --verbose \
      --url 'http://server/rails/active_storage/disk/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaDdDRG9JYTJWNVNTSWhaM0kzWkhKcmRuUmljelpwY1doc2VuRnpaSE15YjI5dloybzRiZ1k2QmtWVU9oQmthWE53YjNOcGRHbHZia2tpVFdGMGRHRmphRzFsYm5RN0lHWnBiR1Z1WVcxbFBTSm9aV3hzYjE5M2IzSnNaQzUwZUhRaU95Qm1hV3hsYm1GdFpTbzlWVlJHTFRnbkoyaGxiR3h2WDNkdmNteGtMblI0ZEFZN0JsUTZFV052Ym5SbGJuUmZkSGx3WlVraUQzUmxlSFF2Y0d4aGFXNEdPd1pVIiwiZXhwIjoiMjAyMC0wNy0yM1QxMzozMDo0OFoiLCJwdXIiOiJibG9iX2tleSJ9fQ==--62fe8bfaac6aa2191991829685688044b3251d46/hello_world.txt?content_type=text%2Fplain&disposition=attachment%3B%2Bfilename%3D%22hello_world.txt%22%3B%2Bfilename*%3DUTF-8'\'''\''hello_world.txt'
    ```

3. The new move can then be accepted changing its status from "requested" to “booked” by calling the `accept` endpoint:

    ```bash
    curl --request POST \
      --url http://server/api/moves/3460350f-6c1b-4a0a-9b3c-2e584f8ace6d/accept \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: a41e8360-55b2-42d1-b221-ab412cfc6990' \
      --data '{
      "data": {
        "type": "accepts",
        "attributes": {
          "timestamp": "2020-07-23T13:21:29.611Z"
        }
      }
    }'
    ```

    This will return a 204 No Content response.

4. Journeys should be added to move: please see the separate Journey API walkthrough document.

5. The move can be started, changing its status from "booked" to “in_transit” by calling the `start` endpoint:

    ```bash
    curl --request POST \
      --url http://server/api/moves/3460350f-6c1b-4a0a-9b3c-2e584f8ace6d/start \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: 2c920d50-ef81-4490-8448-1976b53ca477' \
      --data '{
      "data": {
        "type": "starts",
        "attributes": {
          "timestamp": "2020-07-23T13:22:25.083Z",
          "notes": "van on the way"
        }
      }
    }'
    ```

    This will return a 204 No Content response.


6. Finally, the move can be completed, changing its status from "in_transit" to “completed” by posting to the `complete event` endpoint:

    ```bash
    curl --request POST \
      --url http://server/api/moves/3460350f-6c1b-4a0a-9b3c-2e584f8ace6d/complete \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: 383541c6-e055-438c-8cba-075899c03d0f' \
      --data '{
      "data": {
        "type": "completes",
        "attributes": {
          "timestamp": "2020-07-23T13:23:28.826Z",
          "notes": "all is well"
        }
      }
    }'
    ```

    This will return a 204 No Content response.
