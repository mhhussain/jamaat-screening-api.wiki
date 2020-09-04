# Home

Welcome to the jamaat-screening-api wiki!

## Current State

An API is deployed to a Vultr server and is accepting requests. The API is editing this (shared) Google Sheet: https://docs.google.com/spreadsheets/d/1EDyH6q_Iw3NMcAQciv2qy6GtEm5645lm-_iR4IcELMQ/edit?usp=sharing

Note - this is NOT the main spreadsheet used by the jamaat.

To post to the api endpoint: `http://jamaat-screening.moohh.xyz:5000/api/screening`

Via terminal

```
curl -X POST -H 'Content-Type: application/json' -d '{"name":"YourName", "risk":"low"}' http://jamaat-screening.moohh.xyz:5000/api/screening
```

Via javascript

```
fetch('http://jamaat-screening.moohh.xyz:5000/api/screening', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
    },
    body: {
        "name": "yname",
        "risk": "high"
    }
});
```