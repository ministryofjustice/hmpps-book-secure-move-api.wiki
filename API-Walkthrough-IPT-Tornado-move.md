# Moves API Walkthrough

## 6. Inter-Prison Transfer moves (IPTs)

### 6.3 "Tornado" moves for one or more unknown people from PrisonA to PrisonB on a specific date (usually at short notice)

1. **[OFFLINE]** The supplier is contacted directly (outside of this system) by the prison or PMU and told that urgent move(s) are required from prison-A to prison-B. There are a number of circumstances when this might be required, such as a riot in a prison or a fire in a building requiring an evacuation. The actual prisoners to move will not be determined until the moves are in progress.


2. The supplier then creates the necesary move records, in a `requested` state but without linking them to specific profiles.

    In this example, the supplier has been requested to move two unknown people from Prison A to Prison B.
    
    ```bash
    curl --request POST \
      --url http://server/api/moves \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer XXX' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: 19c08c7d-366b-45d2-9b80-7cb623e68bc9' \
      --data '{
      "data": {
        "type": "moves",
        "attributes": {
          "date": "2020-07-10",
          "status": "requested",
          "additional_information": "example IPT tornado transfer - person1",
          "move_type": "prison_transfer"
        },
        "relationships": {
          "profile": null,
          "from_location": {
            "data": {
              "type": "locations",
              "id": "067c2855-fa41-493d-9c80-1311a4f7ba45"
            }
          },
          "to_location": {
            "data": {
              "type": "locations",
              "id": "056eed18-772b-45b3-b64a-4d7d563641f7"
            }
          },
          "prison_transfer_reason": {
            "data": {
              "type": "prison_transfer_reasons",
              "id": "1de93692-461f-5355-9e4d-9a0b673daf15"
            }
          }
        }
      }
    }'
    
    curl --request POST \
      --url http://localhost:5001/api/moves \
      --header 'accept: application/vnd.api+json; version=2' \
      --header 'authorization: Bearer FUmxlP0IJY4NaQjSBjbnuWFfqMkxagHyvrPHK983kdg' \
      --header 'content-type: application/json' \
      --header 'idempotency-key: e9309008-6600-4ffb-8d9a-83aa8d814907' \
      --data '{
      "data": {
        "type": "moves",
        "attributes": {
          "date": "2020-07-10",
          "status": "requested",
          "additional_information": "example IPT tornado transfer - person2",
          "move_type": "prison_transfer"
        },
        "relationships": {
          "profile": null,
          "from_location": {
            "data": {
              "type": "locations",
              "id": "067c2855-fa41-493d-9c80-1311a4f7ba45"
            }
          },
          "to_location": {
            "data": {
              "type": "locations",
              "id": "056eed18-772b-45b3-b64a-4d7d563641f7"
            }
          },
          "prison_transfer_reason": {
            "data": {
              "type": "prison_transfer_reasons",
              "id": "1de93692-461f-5355-9e4d-9a0b673daf15"
            }
          }
        }
      }
    }'
    ```

    Each of these calls above will return a new move record. Only first is shown below, but both should be noted:
    
    ```jsonc
    {
      "data": {
        "id": "304b1837-43b3-4913-a852-c52d9b740c29",
        "type": "moves",
        "attributes": {
          "additional_information": "example IPT tornado transfer - person1",
          "cancellation_reason": null,
          "cancellation_reason_comment": null,
          "created_at": "2020-07-16T12:56:40+01:00",
          "date": "2020-07-10",
          "date_from": null,
          "date_to": null,
          "move_agreed": null,
          "move_agreed_by": null,
          "move_type": "prison_transfer",
          "reference": "HAT3421X",
          "rejection_reason": null,
          "status": "requested",
          "time_due": null,
          "updated_at": "2020-07-16T12:56:40+01:00"
        },
        "relationships": {
          "profile": {
            "data": null
          },
          "from_location": {
            "data": {
              "id": "067c2855-fa41-493d-9c80-1311a4f7ba45",
              "type": "locations"
            }
          },
          "to_location": {
            "data": {
              "id": "056eed18-772b-45b3-b64a-4d7d563641f7",
              "type": "locations"
            }
          },
          "prison_transfer_reason": {
            "data": {
              "id": "1de93692-461f-5355-9e4d-9a0b673daf15",
              "type": "prison_transfer_reasons"
            }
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
    }
    ```