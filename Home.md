# Jamaat Screening API

Welcome to the jamaat-screening-api wiki!

## Current State

An API is deployed to a Vultr server and is accepting requests. The API is editing this (shared) Google Sheet: https://docs.google.com/spreadsheets/d/1Be1W22sQ4Rliq5rrJJBEqWfWRog6Ukct09t0f8d5UOY/edit#gid=0

Note - THIS IS THE MAIN spreadsheet used by the Jamaat.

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
    body: JSON.stringify({
        "name": "yname",
        "risk": "high"
    }),
});
```