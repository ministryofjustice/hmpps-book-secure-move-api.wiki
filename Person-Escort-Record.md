# Person Escort Record API Calls

The Person Escort Record (PER) is a set of questions that aims to capture detailed information about a person that is being moved. This includes personal details, risk and health information as well as property details. This record also includes any events that are captured during the person’s move as well as handover. The purpose of the PER is to share critical information with the parties involved in moving and receiving the person to ensure the safety of the person, other prisoners and everyone else involved in moving and caring for them.

In the following document we have outlined a **high level** approach to the new Person Escort Record endpoints and how to answer those questions. It is worth noting that this is still a **draft** and subject to change and is being circulated to gather early feedback.

The PER questions must be completed for a secure move. A list of questions, their content and hierarchy, as well as the expected answers will be provided via a "questions and answers" [framework](https://github.com/ministryofjustice/hmpps-book-secure-move-frameworks/tree/master/frameworks/person-escort-record) as a set of YAML definitions, one for each section. These definitions will describe the questions, their format and validation rules. The supplier can choose to import them (for example to enable them to apply validations themselves) or simply use them as a reference to understand the structure of the questions. The framework will also be used to version different sets of questions in the API.

The question definitions will be [versioned](#question-versioning).

## Endpoint walkthrough

Given a new profile has been created and attached to a move, and the assessment answers for the profile have been populated. As a supplier I want to be able to:

### Create a new Person Escort Record

Given an existing move with id: `ea5ace8e-e9ad-4ca3-9977-9bf69e3b6154`, the following endpoint can be used to create a new Person Escort Record, associated to the move and the attached profile, as well as the version of the questions framework as follows :

```jsonc
POST /person_escort_records
{
  "data": {
    "type": "person_escort_records",
    "attributes": {
      "version": "1.2.0"
    },
    "relationships": {
      "move": {
        "data": {
          "type": "moves",
          "id": "ea5ace8e-e9ad-4ca3-9977-9bf69e3b6154"
        }
      }
    }
  }
}
```

Specifying the version will associate the appropriate framework and associated questions matching the version.

When successful, a new PER will be created and associated with the move, profile and framework:

```jsonc
{
  "data": {
    "id": "f0a91e16-1b0e-4e1f-93fe-319dda9933e6",
    "type": "person_escort_records",
    "attributes": {
      "status": "not_started",
      "version": "1.2.0",
      "confirmed_at": null
    },
    "relationships": {
      "move": {
        "data": {
          "type": "moves",
          "id": "ea5ace8e-e9ad-4ca3-9977-9bf69e3b6154"
        }
      },
      "profile": {
        "data": {
          "type": "profiles",
          "id": "df4sxq7e-e9ad-4ca3-9977-9bf69e3b9977"
        }
      },
      "responses": {
        "data": [
          {
            "type": "framework_responses",
            "id": "96b16573-db3c-4daa-aa56-42e7b2e20f31"
          },
          {
            "type": "framework_responses",
            "id": "b254f1ff-a7cd-443b-8e92-9c6340ead840"
          }
        ]
      },
      "framework": {
        "data": {
          "type": "frameworks",
          "id": "9977ce8e-e9ad-4ca3-9977-9bf69e3b6154"
        }
      }
    }
  }
}
```

The responses will be created unanswered and will be based on the version of the framework that was supplied during creation. Each response will have a relationship to the question and the questions will show the relationship to any dependent questions.

### Get an existing PER

Given an existing PER with id: `f0a91e16-1b0e-4e1f-93fe-319dda9933e6`, use the following endpoint to get a PER with all the responses associated to the relevant questions:

```jsonc
GET /person_escort_records/:recordId

{
  "data": {
    "id": "f0a91e16-1b0e-4e1f-93fe-319dda9933e6",
    "type": "person_escort_records",
    "attributes": {
      "version": "1.2.0",
      "status": "not_started",
      "confirmed_at": null
    },
    "relationships": {
      "move": {
        "data": {
          "type": "moves",
          "id": "ea5ace8e-e9ad-4ca3-9977-9bf69e3b6154"
        }
      },
      "profile": {
        "data": {
          "type": "profiles",
          "id": "df4sxq7e-e9ad-4ca3-9977-9bf69e3b9977"
        }
      },
      "responses": {
        "data": [
          {
            "type": "framework_responses",
            "id": "96b16573-db3c-4daa-aa56-42e7b2e20f31"
          },
          {
            "type": "framework_responses",
            "id": "b254f1ff-a7cd-443b-8e92-9c6340ead840"
          }
        ]
      },
      "framework": {
        "data": {
          "type": "frameworks",
          "id": "9977ce8e-e9ad-4ca3-9977-9bf69e3b6154"
        }
      }

    }
  },
  "included": [
    {
      "type": "framework_responses",
      "id": "96b16573-db3c-4daa-aa56-42e7b2e20f31",
      "attributes": {...},
      "relationships": {
        "question": {
          "data": {
            "type": "framework_questions",
            "id": "81b16573-db3c-4daa-aa56-42e7b2e20f31"
          }
        }
      }
    },
    {
      "type": "framework_responses",
      "id": "b254f1ff-a7cd-443b-8e92-9c6340ead840",
      "attributes": {...},
      "relationships": {
        "question": {
          "data": {
            "type": "framework_questions",
            "id": "b268h1hh-a7cd-443b-8e52-9c3440ead760"
          }
        }
      }
    },
    {
      "type": "frameworks",
      "id": "9977ce8e-e9ad-4ca3-9977-9bf69e3b6154",
      "attributes": {...},
      "relationships": {
        "questions": {
          "data": [
            {
              "type": "framework_questions",
              "id": "b268h1hh-a7cd-443b-8e52-9c3440ead760"
            },
            {
              "type": "framework_questions",
              "id": "b268h1hh-a7cd-443b-8e52-9c3440ead760"
            }
          ]
        }
      }
    }
  ]
}
```

### Submit a response for a PER question

To answer a question, a value can be passed to the response using the following endpoint:

```jsonc
PATCH /framework_responses/:responseId

{
  "data": {
    "type": "framework_responses",
    "attributes": {
      "value": "Some value"
    }
  }
}
```

When successful, a response will now be marked as answered with the given value, and the `responded` field will be marked as true. If an invalid answer was otherwise supplied, a validation error will be returned instead.

There are different types of values according to the type of question being answered:

#### String 

If a question is of type `text`, `textarea` or `radio`, the following response with the `value` attribute can be submitted, either with one of the `options` of the radio question, or any text if the question is of type text/textarea

```jsonc
PATCH /framework_responses/:responseId

{
  "data": {
    "type": "framework_responses",
    "attributes": {
      "value": "Yes"
    }
  }
}
```

#### Array 

If a question is of type `checkbox`, the following response with the `value` attribute can be submitted, either with one or multiple `options` of the checkbox question.

```jsonc
PATCH /framework_responses/:responseId

{
  "data": {
    "type": "framework_responses",
    "attributes": {
      "value": ["Level 1", "Level 2"]
    }
  }
}
```

#### Object::followup_comment 

If a question is of type `radio` but requires further details for one or all options, the following response with the `value` attribute can be submitted, with the keys `option` and `details`. The `option` key will hold one of the question `options` required, and `details` the extra comments and details for the selected option.

```jsonc
PATCH /framework_responses/:responseId

{
  "data": {
    "type": "framework_responses",
    "attributes": {
      "value": {
        "option": "Yes",
        "details": "Some further details"
      }
    }
  }
}
```

#### Collection::followup_comment 

If a question is of type `checkbox` but requires further details for one or all options, the following response with the `value` attribute can be submitted, with an array of objects. The keys of each object include an `option` and `details`. The `option` key will hold one of the question `options` required, and `details` the extra comments and details for the selected option.

```jsonc
PATCH /framework_responses/:responseId

{
  "data": {
    "type": "framework_responses",
    "attributes": {
      "value": [
        {
          "option": "Level 1",
          "details": "Some further details"
        },
        {
          "option": "Level 3",
          "details": "Some further details"
        }
      ]
    }
  }
}
```

#### Collection::add_multiple_items 

If a question is of type `add_multiple_items`, a response with the `value` attribute can be submitted, with an array of objects. The `add_multiple_items` question type aims to let users add multiple items of the same thing. Each object represents the `item` mapped to a list of grouped `responses` for that item.

Each response in the list of `responses` maps to a nested or `descendant` question for that item, where the keys of each response include a `value` and `framework_question_id` attribute. The `value` attribute will hold the response for that question, in the same format defined for the above question types. The `framework_question_id` maps to the id of the question. The questions for an item can be accessed by the parent `add_multiple_items` question through the `descendants` relationship.

For example, to add additional property items where each item requires specifying a serial number (a question with type `text`) and selecting the item type from a list (a question with type `checkbox`), the following response can be submitted:

```jsonc
PATCH /framework_responses/:responseId

{
  "data": {
    "type": "framework_responses",
    "attributes": {
      "value": [
        {
          "item": 1,
          "responses": [
            { "value": "U7565", "framework_question_id": "652193fa-e564-4823-b91d-b39fad659f16" },
            { "value": ["Medication"], "framework_question_id": "9dfc7c51-89b3-47dd-8f0f-9ee8b11de14e" }
          ]
        },
        {
          "item": 2,
          "responses": [
            { "value": "U7566", "framework_question_id": "652193fa-e564-4823-b91d-b39fad659f16" },
            { "value": ["UK currency"], "framework_question_id": "9dfc7c51-89b3-47dd-8f0f-9ee8b11de14e" }
          ]
        }
      ]
    }
  }
}
```

### Completing the PER

When all responses for questions have been provided, a PER can now be signed-off to mark completion, using the following endpoint:

```jsonc
PATCH /person_escort_records/:recordId
{
  "data": {
    "type": "person_escort_records",
    "attributes": {
      "status": "confirmed"
    }
  }
}
```

The intention is that when the PATCH endpoint is used to attempt to set the status to confirmed, then the Book a Secure move API will validate that all relevant questions have been answered, including any that are dependent on the answers to previous questions. Setting the status as confirmed will also record the timestamp of confirmation. 

The completion status of all relevant questions being answered is calculated by the `responded` field on each response. The `responded` field is marked as true if a response has been reviewed by a user and a response value is sent back to the API. For conditional questions that are not required, an empty value needs to be sent to the API to indicate a review has been attempted to ensure that a user has viewed the question and chose not to answer it, even if no response was provided. The values to responses only need to be provided for the path of responses required, including any that are dependent on the answers to previous questions, regardless if they are optional or not. 

### Submitting an entire PER

The approach above requires a response to be sent for each question, and for dependent questions this may necessitate waiting for the response to the first request before sending another, depending on the payload received. If this approach is not preferable, an additional endpoint can be utilised to submit all PER responses in a single request.

Since JSON:API does not formally support BULK endpoints and does not have an official specification, we have used previously supported extensions for BULK endpoints found [here](https://github.com/json-api/json-api/blob/9c7a03dbc37f80f6ca81b16d444c960e96dd7a57/extensions/bulk/index.md) as a guidance for submitting multiple responses at once.

The following endpoint can accept multiple responses for the PER at once:

```jsonc
PATCH /person_escort_records/:personEscortRecordId/framework_responses

{
  "data": [
    {
      "id": "96b16573-db3c-4daa-aa56-42e7b2e20f31",
      "type": "framework_responses",
      "attributes": {
        "value": "Yes"
      }
    },
    {
      "id": "b254f1ff-a7cd-443b-8e92-9c6340ead840",
      "type": "framework_responses",
      "attributes": {
        "value": [
          {
            "option": "Level 1",
            "details": "Some further details"
          },
          {
            "option": "Level 3",
            "details": "Some further details"
          }
        ]
      }
    }
  ]
}
```

If all responses are valid, all responses will be submitted and updated with their respective values, otherwise no responses are updated, and the relevant validation errors will be returned as follows:

```jsonc
{
  "errors": [
    {
      "id": "96b16573-db3c-4daa-aa56-42e7b2e20f31",
      "title": "Invalid Attribute",
      "detail": "Value is not included in the list"
      "source": { "pointer": "/data/attributes/value" },
    },
    {
      "id": "b254f1ff-a7cd-443b-8e92-9c6340ead840",
      "title": "Invalid Attribute",
      "detail": "Value: ["foo-bar"] is incorrect type"
      "source": { "pointer": "/data/attributes/value" },
    }
  ]
}
```

### Reuse the PER for a different move

If an existing Person Escort Record is to be reused for a different move (e.g. a return move), the following endpoint can accept an existing profile associated to the PER when creating the new move.

Given an existing profile with id: `ea5ace8e-e9ad-4ca3-9977-9bf69e3b6154` which is associated to an existing PER from a previous move, create a new move associated to this existing profile, assessment answers and PER using the following endpoint:

```jsonc
POST /moves
{
  "data": {
    "type": "moves",
    "attributes": {...},
    "relationships": {
      "profiles": {
        "type": "profiles",
        "id": "ea5ace8e-e9ad-4ca3-9977-9bf69e3b6154"
      }
    }
  }
}
```

If successful the move will now be associated to the same profile, assessment answers and PER as the previous move.
The PER will be accessible from the new move through the profile, however the PER itself will remain associated to the previous move for maintaining data integrity, and audit reasons.

### NOMIS resources

When a Person escort record is created from a prison location, NOMIS alerts, personal care needs and reasonable adjustments are synchronised with the responses to the new Person escort record. The specific codes that map each type of NOMIS resource to a question can be found in the [framework](https://github.com/ministryofjustice/hmpps-book-secure-move-frameworks) under the `nomis_mappings` key. This curated list of mappings to each question have been selected to help answer questions when NOMIS resources are present.

An example of a NOMIS resource associated to a response would look like:
```
{
  "type": "framework_nomis_mappings",
  "id": "96b16573-db3c-4daa-aa56-42e7b2e20f31",
  "attributes": {
    "code": "WHEEL_ACC",
    "code_type": "reasonable_adjustment",
    "code_description" "Wheelchair access",
    "comments": "setup ramp to building"
    "start_date": "2013-03-29"
    "end_date":, "2013-03-29"
    "creation_date": null,
    "expiry_date": null
  },
  "relationships": {
    "response": {
      "data": {
        "type": "framework_responses",
        "id": "81b16573-db3c-4daa-aa56-42e7b2e20f31"
      }
    }
  }
}
```
NOMIS resources are not associated to a response if they are no longer relevant. The following rules apply to each type of NOMIS resource for them to be synchronised to a response:

- Alerts: should be active and not expired
- Personal care needs: the status should equal the value ‘ON’, and the end date should be either empty, today or in the future
- Reasonable adjustments: the end date should be either empty, today or in the future

### Pre-filling from a previous Person Escort Record

If a previous Person Escort Record for a person has been completed and confirmed, responses can be used to pre-populate a new Person Escort Record's responses on creation for the same person. The specific questions that can be pre-filled by previous ones can be found in the [framework](https://github.com/ministryofjustice/hmpps-book-secure-move-frameworks) where the `prefill` key is set to either true or false. 

When a response is pre-filled the `prefilled` attribute will be marked as true on the response, and the `value` attribute will be populated with the previous value for the same question:

```
{
  "id": "84ec1f25-1c41-48d5-b912-71478e413da0",
  "type": "framework_responses",
  "attributes": {
    "value": "Yes",
    "responded": false,
    "prefilled": true,
    "value_type": "string"
  }
},
```
The previous Person Escort Record will also be associated to the current Person Escort Record through the `prefill_source` relationship as follows: 

```
"relationships": {
  "prefill_source": {
    "data": {
      "id": "895cdca1-f690-431e-8c73-2e8c1d91c166",
      "type": "person_escort_records"
    }
  },
  ...
}
```

## Question versioning

To support changes to the PER such as adding or removing a question or changing the structure of sections, we will be providing support for multiple versions of question sets and their responses. This allows for us to support previous versions of questions for an agreed period of time.

Versioning for the PER question definitions will be separate from API versioning because the API will not change when only changing the PER questions or definitions.

## Notifications

After all responses of a Person Escort Record have been provided, a PER can be signed-off to mark completion. This is done by "confirming" the PER. After this action is successful, a [Webhook Notification](https://github.com/ministryofjustice/hmpps-book-secure-move-api/wiki/Webhook-notifications)​ will be triggered for the associated move as well as an email notification. We will be utilising the move notification, with the event type ​`confirm_person_escort_record​`​ for this action. Please ensure checking the Person Escort Record associated with the move after receiving a `confirm_person_escort_record` notification to ensure all data and records are up to date, as special vehicle requests can be amended in the PER. 
An example of a `confirm_person_escort_record` Webhook notification:
```
{
  "data": {
    "id": "​0706f16b-d849-4f3e-a324-6a43bca5f0e5​",
    "type": "​notifications​",
    "attributes": {
      "event_type": "​confirm_person_escort_record​",
      "timestamp": "​2020-02-18T17:43:08+00:00"
    },
    "relationships": {
      "move": {
        "data": {
          "id": "​149f1c27-1b7d-4c60-a4d4-ae8afbe92501",
          "type": "​moves"
        },
        "links": {
          "self": "https://server/api/moves/149f1c27-1b7d-4c60-a4d4-ae8afbe92501"
        }
      }
    }
  }
}
```

## Further discussions and communication

To invite further discussions and feedback, we propose that both the technical supplier teams as well as the API teams communicate directly via Slack to shorten the feedback loop and to allow for technical questions and concerns to be addressed quickly and efficiently.
