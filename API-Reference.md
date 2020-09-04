# API

**Name**: Jamaat Screening REST API

**Dev URL**: `http://jamaat-screening.moohh.xyz`

## Reference

|Endpoint|Method|Body|Response|
|---|---|---|---|
|/ping|GET|N/A|"pong"|
|/api/screening|POST|```{  "name": "the dude",  "risk": "high" }```|true - on success, false - on failure|
