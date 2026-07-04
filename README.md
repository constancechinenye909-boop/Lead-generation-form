{
  "nodes": [
    {
      "parameters": {
        "formTitle": "Renewable Energy onboarding",
        "formDescription": "Kindly give us your specification",
        "formFields": {
          "values": [
            {
              "fieldLabel": "your full name"
            },
            {
              "fieldLabel": "email Address",
              "fieldType": "email"
            },
            {
              "fieldLabel": "contact",
              "fieldType": "number",
              "requiredField": true
            },
            {
              "fieldLabel": "what battery range do you want",
              "fieldType": "dropdown",
              "fieldOptions": {
                "values": [
                  {
                    "option": "2kv battery with maintenance"
                  },
                  {
                    "option": "2kv battery without maintenance"
                  }
                ]
              }
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.formTrigger",
      "typeVersion": 2.6,
      "position": [
        -272,
        -144
      ],
      "id": "b07f77a5-ba42-47c7-b398-d24214478673",
      "name": "On form submission",
      "webhookId": "c171233b-5c84-4fb8-9c9f-16af39abd4ed"
    },
    {
      "parameters": {
        "operation": "appendOrUpdate",
        "documentId": {
          "__rl": true,
          "value": "1o0DsP2dmwebUJDysLRlOpnWBSIdYLdfWZ-DdzVlv2C8",
          "mode": "list",
          "cachedResultName": "Customers Form",
          "cachedResultUrl": "https://docs.google.com/spreadsheets/d/1o0DsP2dmwebUJDysLRlOpnWBSIdYLdfWZ-DdzVlv2C8/edit?usp=drivesdk"
        },
        "sheetName": {
          "__rl": true,
          "value": "gid=0",
          "mode": "list",
          "cachedResultName": "Sheet1",
          "cachedResultUrl": "https://docs.google.com/spreadsheets/d/1o0DsP2dmwebUJDysLRlOpnWBSIdYLdfWZ-DdzVlv2C8/edit#gid=0"
        },
        "columns": {
          "mappingMode": "defineBelow",
          "value": {
            "Email": "={{ $json['email Address'] }}",
            "Name ": "={{ $json['your full name'] }}",
            "Contact": "={{ $json.contact }}",
            "Product": "={{ $json['what battery range do you want'] }}"
          },
          "matchingColumns": [
            "Email"
          ],
          "schema": [
            {
              "id": "Name ",
              "displayName": "Name ",
              "required": false,
              "defaultMatch": false,
              "display": true,
              "type": "string",
              "canBeUsedToMatch": true
            },
            {
              "id": "Email",
              "displayName": "Email",
              "required": false,
              "defaultMatch": false,
              "display": true,
              "type": "string",
              "canBeUsedToMatch": true,
              "removed": false
            },
            {
              "id": "Contact",
              "displayName": "Contact",
              "required": false,
              "defaultMatch": false,
              "display": true,
              "type": "string",
              "canBeUsedToMatch": true
            },
            {
              "id": "Product",
              "displayName": "Product",
              "required": false,
              "defaultMatch": false,
              "display": true,
              "type": "string",
              "canBeUsedToMatch": true
            }
          ],
          "attemptToConvertTypes": false,
          "convertFieldsToString": false
        },
        "options": {}
      },
      "type": "n8n-nodes-base.googleSheets",
      "typeVersion": 4.7,
      "position": [
        -384,
        96
      ],
      "id": "203cefe3-bad3-43d6-93ac-d7afffe1a8d7",
      "name": "Append or update row in sheet",
      "credentials": {
        "googleSheetsOAuth2Api": {
          "id": "9910w0tTUaTrNv2q",
          "name": "Google Sheets OAuth2 API"
        }
      }
    },
    {
      "parameters": {
        "rules": {
          "values": [
            {
              "conditions": {
                "options": {
                  "caseSensitive": true,
                  "leftValue": "",
                  "typeValidation": "strict",
                  "version": 3
                },
                "conditions": [
                  {
                    "leftValue": "={{ $json.Product }}",
                    "rightValue": "2KV battery with maintenance ",
                    "operator": {
                      "type": "string",
                      "operation": "equals"
                    },
                    "id": "673e7988-b1e8-4328-bc42-9e624a39c59f"
                  }
                ],
                "combinator": "and"
              },
              "renameOutput": true,
              "outputKey": "2KV battery with maintenance"
            },
            {
              "conditions": {
                "options": {
                  "caseSensitive": true,
                  "leftValue": "",
                  "typeValidation": "strict",
                  "version": 3
                },
                "conditions": [
                  {
                    "id": "2b32b1ea-b25b-48e0-9115-85a2da9d526c",
                    "leftValue": "={{ $json.Product }}",
                    "rightValue": "2KV battery with maintenance",
                    "operator": {
                      "type": "string",
                      "operation": "notEquals"
                    }
                  }
                ],
                "combinator": "and"
              },
              "renameOutput": true,
              "outputKey": "2KV battery without maintenance"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.switch",
      "typeVersion": 3.4,
      "position": [
        -224,
        80
      ],
      "id": "3c8e4171-5bc5-4c8d-b0bf-bbc1defaeb1a",
      "name": "Switch"
    },
    {
      "parameters": {},
      "type": "n8n-nodes-base.wait",
      "typeVersion": 1.1,
      "position": [
        -64,
        -128
      ],
      "id": "0e78ed95-8b6c-4296-af87-afa5e9ae7338",
      "name": "Wait",
      "webhookId": "b51404f0-0df6-4aa8-9c5b-096056977fca"
    },
    {
      "parameters": {},
      "type": "n8n-nodes-base.wait",
      "typeVersion": 1.1,
      "position": [
        -64,
        208
      ],
      "id": "01a9e7e2-836b-4d45-8911-4167e6762f8d",
      "name": "Wait1",
      "webhookId": "e1222d47-718a-4a7e-a4d3-579a53d7ec29"
    },
    {
      "parameters": {
        "sendTo": "={{ $('On form submission').item.json['email Address'] }}",
        "subject": "Choose the Battery Plan That Fits Your Needs",
        "emailType": "text",
        "message": "=Dear{{ $('Append or update row in sheet').item.json['Name '] }}  \nThank you for your interest in our solar battery solutions.\n\nMessage\n\nWe offer two 2kVA battery options:\n\nWith Premium Maintenance Service, enjoy regular maintenance and priority support from our team.\nWithout Maintenance Service – A standard purchase for customers who prefer to handle maintenance independently.\n\nDepending on your preference, you can choose the option that best suits your energy needs.\n\nPlease let us know which package you would like, and we will be happy to assist you.\n\nKind regards,\nCeey Green Energy.",
        "options": {}
      },
      "type": "n8n-nodes-base.gmail",
      "typeVersion": 2.2,
      "position": [
        128,
        -112
      ],
      "id": "bdaf85b7-f907-4f89-8e7a-722dd23e5348",
      "name": "Send a message",
      "webhookId": "dc74be39-9641-4398-9c51-24d48e6e4376",
      "credentials": {
        "gmailOAuth2": {
          "id": "jIAb4Msm9r6Em1yS",
          "name": "Gmail account"
        }
      }
    },
    {
      "parameters": {
        "sendTo": "={{ $('Append or update row in sheet').item.json.Email }}",
        "subject": "Choose the Battery Plan That Fits Your Need",
        "emailType": "text",
        "message": "=Dear {{ $('Append or update row in sheet').item.json['Name '] }}\nThank you for your interest in our solar battery solutions.  We offer two 2kVA battery options:  With Premium Maintenance Service – Enjoy regular maintenance and priority support from our team. Without Maintenance Service – A standard purchase for customers who prefer to handle maintenance independently.  Depending on your preference, you can choose the option that best suits your energy needs.  Please let us know which package you would like, and we will be happy to assist you. \nKind regards,\nCeey Green Energy.",
        "options": {}
      },
      "type": "n8n-nodes-base.gmail",
      "typeVersion": 2.2,
      "position": [
        144,
        176
      ],
      "id": "212a6b57-b0e2-4b66-8f3b-2a8614890246",
      "name": "Send a message1",
      "webhookId": "7628b634-b041-430e-86d2-c5ba8565697e",
      "credentials": {
        "gmailOAuth2": {
          "id": "jIAb4Msm9r6Em1yS",
          "name": "Gmail account"
        }
      }
    },
    {
      "parameters": {},
      "type": "n8n-nodes-base.merge",
      "typeVersion": 3.2,
      "position": [
        240,
        80
      ],
      "id": "6802e570-6cb5-4a69-a544-caebf38281f7",
      "name": "Merge"
    }
  ],
  "connections": {
    "On form submission": {
      "main": [
        [
          {
            "node": "Append or update row in sheet",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Append or update row in sheet": {
      "main": [
        [
          {
            "node": "Switch",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Switch": {
      "main": [
        [
          {
            "node": "Wait",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "Wait1",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Wait": {
      "main": [
        [
          {
            "node": "Send a message",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Wait1": {
      "main": [
        [
          {
            "node": "Send a message1",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Send a message": {
      "main": [
        [
          {
            "node": "Merge",
            "type": "main",
            "index": 0
          },
          {
            "node": "Send a message",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Send a message1": {
      "main": [
        [
          {
            "node": "Merge",
            "type": "main",
            "index": 1
          }
        ]
      ]
    },
    "Merge": {
      "main": [
        []
      ]
    }
  },
  "pinData": {
    "On form submission": [
      {
        "your full name": "Mr Williams",
        "email Address": "constancechinenye909@gmail.com",
        "contact": 8179734890,
        "what battery range do you want": "2kv battery with maintenance",
        "submittedAt": "2026-06-25T23:28:16.698+02:00",
        "formMode": "test"
      }
    ]
  },
  "meta": {
    "templateCredsSetupCompleted": true,
    "instanceId": "5ec0738f75e12cb50401ba5249c84ec3883d940dd0c76014ebe342f9c499cfe2"
  }
}# Lead-generation-form
