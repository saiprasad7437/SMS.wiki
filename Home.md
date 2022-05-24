# Table of Contents
1. [INTRODUCTION](#INTRODUCTION)
2. [Sample Request Formats](#Sample-Request-Formats)

# INTRODUCTION
##	Purpose of the Document
The purpose of this document is to outline the technical functionality required to send SMS messages through JSON protocol. This document is intended for third-party application developers
##	API Overview
This guide provides specifications of the JSON-based API connectivity provided by Karix to its customers to subscribe to Karix’s SMS Service. This guide is intended for developers planning on integrating their systems with Karix’s SMS service. This guide assumes that you are familiar with and have experience in applying the following technologies and concepts: 
This guide assumes that you are familiar with and have experience in applying the following technologies and concepts: 
- Invoking the HTTP API request using JSON payload.
# 2.	API CONSIDERATIONS 
## Assumptions
It is assumed that readers of this document shall have a basic understanding of JSON
# JSON API DETAILS
## Feature supported by this API
The features supported by this JSON API are as follows,
- We are supporting a simple authentication protocol in the header.
- One 2 One (single message to a single recipient)
- One 2 Many (single message to multiple recipients)
- Many 2 Many (multiple sets of messages to multiple sets of recipients in a single batch)
- Many 2 Many (multiple messages to multiple recipients in a single batch)
## JSON API Parameter specification 
JSON API should include the following parameters as per the requirement. Any invalid parameters will be ignored.
> **Note:** For authentication, the authorization parameter and its value can be passed via header/request body.
 
 For header: 
| Key         | Authorization |
| ----------- | ----------- |
| Value      | Basic encoded value |

 For request body: 
| Key         | Key         |
| ----------- | ----------- |
| Value      | AccessKey    |

##3.2.1	Parameters supported by the JSON API call include

| Parameter name   | Description         | Comments            | JSON Key names          | Is Mandatory         | Possible values         | Default value         |
| -----------      | -----------         | -----------         |  -----------            |  -----------         |  -----------            |     -----------       |
| API Version      | To specify the version of|                | Ver                     | Yes                  | 1.0, 2.0                | 1.0                   |
| API-Access-Key   | A unique key to identify the customer.| This will be available in a separate table to map the user and the access key. Note: Key will be provided by Karix.| key  | Yes | XXX…X | Not applicable|
| Encryption (Old parameter)  | Decrypt the message and mobile number after receiving.| The decryption is based on the unique Customer's Key provided by Karix. This will be deprecated in the future versions Should use encrypt.| encrypt  | No | 1/0 | 0 |
| Encryption   | To decrypt the message and mobile number after receiving.| The decryption is based on the unique Customer's Key provided by Karix.| Encrypt  | No | 1/0 | 0 |

## Request Format
The JSON API allows sending SMS in the JSON format to our Gateway. 

The recommended submission methods are GET / POST.

For GET Method: 
| Request URL           | http://<host>:<port>/httpapi/JsonReceiver |
| -----------           | ----------- |
| Request Parameter key | json |
| Request Value         | < Actual Input JSON content > |
 
 For POST Method: 
| Request URL           | http://<host>:<port>/httpapi/JsonReceiver |
| -----------           | ----------- |
| Request Value         | < Actual Input JSON content > |

# Sample Request Formats
## One 2 One (Single message to Single recipient)
- It refers specifically to the sending of a single message to a single recipient.
 
 ```json
{
  "ver": "2.0",
  "key": "xxxxxxxxxxxxx999xxxxx",
  "encrpt": "0",
  "encrypt": "0",
  "sch_at": "yyyy-MM-dd HH:mm:ss",
  "messages": [
    {
      "dest": ["123456789"],
      "text": "Sample Text 1",
      "send": "Send 1",
      "type": "PM",
      "dlt_entity_id":"1234567",
      "dlt_template_id":"987654321",
      "dcs": "0",
      "udhi_inc": "0",
      "port": "0",
      "vp": "15",
      "app_country": "1",
      "country_cd": "001",
      "template_id": "12",
      "template_values": ["4617","OTP"],
      "urltrack": "1",
      "cust_ref": "34343",
      "tag": "tag",
      "tag1": "tag1",
      "tag2": "tag2",
      "tag3": "tag3",
      "tag4": "tag4",
      "tag5": "tag5"
    }
  ]
}

```
## One 2 Many (Single message to Multiple recipients)
- 	One 2 Many SMS is basically a type of group SMS in which the same message is broadcasted to many recipients
- This feature enables the user to send a single message content to multiple mobile numbers. In this scenario, all the predetermined mobile numbers will receive the same message content format.
- The mobile numbers will be represented as JSON array [“mobile1", "mobile2", "mobile3"].  For example, ["923456789","987654321"]

 
 ```json
{  
"ver": "2.0",
  "key": "xxxxxxxxxxxxx999xxxxx",
  "encrpt": "0",
  "encrypt": "0",
  "sch_at": "yyyy-MM-dd HH:mm:ss",
  "messages": [
    {
      "dest": [ 
                "12345",
                "67890",
                "43567646",
                "5437548"
               ],
      "text": "Sample Text 1",
      "send": "Send 1",
      "type": "PM",
      "dlt_entity_id":"1234567",
      "dlt_template_id":"987654321",
      "dcs": "0",
      "udhi_inc": "0",
      "port": "0",
      "vp": "15",
      "app_country": "1",
      "country_cd": "001",
      "template_id": "12",
      "template_values": ["4617","OTP"],
      "urltrack": "1",
      "cust_ref": "34343",
      "tag": "tag",
      "tag1": "tag1",
      "tag2": "tag2",
      "tag3": "tag3",
      "tag4": "tag4",
      "tag5": "tag5"
    }
  ]
}  

```
 
 ## Many 2 Many (Multiple sets of specific messages to a specific single number)
- 	This feature enables the user to send a specific message content to a specific mobile number and another specific message content to another corresponding mobile number.
-	In other words, it is a way of putting the multiple set of the one-to-one messages into a single JSON API snippet.


 
 ```json
{
  "ver": "2.0",
  "key": "xxxxxxxxxxxxx999xxxxx",
  "encrpt": "0",
  "encrypt": "0",
  "sch_at": "yyyy-MM-dd HH:mm:ss",
  "messages": [
    {
      "dest": [ 
                "1234567890" 
              ],
      "text": "Sample Text 1",
      "send": "Send 1",
      "type": "PM",
      "dlt_entity_id":"1234567",
      "dlt_template_id":"987654321",
      "dcs": "0",
      "udhi_inc": "0",
      "port": "0",
      "vp": "15",
      "app_country": "1",
      "country_cd": "001",
      "template_id": "18",
      "template_values": ["4814","passcode"],
      "urltrack": "1",
      "cust_ref": "34343",
      "tag": "tag",
      "tag1": "tag1",
      "tag2": "tag2",
      "tag3": "tag3",
      "tag4": "tag4",
      "tag5": "tag5"
    },
    {
      "dest": [
                "12345678905"
              ],
      "text": "Sample Text 2",
      "send": "Send 2",
      "type": "PM",
      "dlt_entity_id":"56789123",
      "dlt_template_id":"123456789",
      "dcs": "0",
      "udhi_inc": "0",
      "port": "0",
      "vp": "15",
      "app_country": "1",
      "country_cd": "91",
        "urltrack": "1",
      "cust_ref": "34343222",
      "tag": "tag",
      "tag1": "tag1",
      "tag2": "tag2",
      "tag3": "tag3",
      "tag4": "tag4",
      "tag5": "tag5"
    },
    {
      "dest": [
                "1234567890"
              ],
      "text": "Sample Text 3",
      "send": "Send 3",
      "type": "PM",
      "dcs": "0",
      "udhi_inc": "0",
      "port": "0",
      "vp": "15",
      "app_country": "1",
      "country_cd": "92",
      "urltrack": "1",
      "cust_ref": "3434322211",
      "tag": "tag",
      "tag1": "tag1",
      "tag2": "tag2",
      "tag3": "tag3",
      "tag4": "tag4",
      "tag5": "tag5"
    }
  ]
}

```
 
 ## Many 2 Many (Multiple messages to multiple recipients in a single batch)
- It refers specifically to the sending of multiple messages to the mobile numbers of a predetermined group of recipients.

- This feature enables the user to send multiple message content to the corresponding multiple mobile numbers.


 ```json
{
  "ver": "2.0",
  "key": "xxxxxxxxxxxxx999xxxxx",
  "encrpt": "0",
  "encrypt": "0",
  "sch_at": "yyyy-MM-dd HH:mm:ss",
  "messages": [
    {
      "dest": [
                "12345", 
                "67890"
              ],
      "text": "Sample Text 1",
      "send": "Send 1",
      "type": "PM",
      "dlt_entity_id":"1234567",
      "dlt_template_id":"987654321",
      "dcs": "0",
      "udhi_inc": "0",
      "port": "0",
      "vp": "15",
      "app_country": "1",
      "country_cd": "001",
      "urltrack": "1",
      "cust_ref": "34343",
      "tag": "tag",
      "tag1": "tag1",
      "tag2": "tag2",
      "tag3": "tag3",
      "tag4": "tag4",
      "tag5": "tag5"
    },
    {
      "dest": [
                "12345", 
                "67890"
              ],
      "text": "Sample Text 2",
      "send": "Send 2",
      "type": "PM",
      "dcs": "0",
      "udhi_inc": "0",
      "port": "0",
      "vp": "15",
      "app_country": "1",
      "country_cd": "91",
      "template_id": "12",
      "urltrack": "1",
      "cust_ref": "34343222",
      "tag": "tag",
      "tag1": "tag1",
      "tag2": "tag2",
      "tag3": "tag3",
      "tag4": "tag4",
      "tag5": "tag5"
    },
    {
      "dest": [
                "12345", 
                "67890"
              ],
      "text": "Sample Text 3",
      "send": "Send 3",
      "type": "PM",
      "dlt_entity_id":"56789123",
      "dlt_template_id":"123456789",
      "dcs": "0",
      "udhi_inc": "0",
      "port": "0",
      "vp": "15",
      "app_country": "1",
      "country_cd": "92",
      "urltrack": "1",
      "cust_ref": "3434322211",
      "tag": "tag",
      "tag1": "tag1",
      "tag2": "tag2",
      "tag3": "tag3",
      "tag4": "tag4",
      "tag5": "tag5"
    }
  ]
}      

```



![reports](https://github.com/saiprasad7437/SMS/blob/main/Screenshot%20(59).png)