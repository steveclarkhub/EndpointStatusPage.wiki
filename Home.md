# Project mvp
A flask page that polls endpoints for availability. 
Cloud deployment

## MVP +
- use jinja template to show results as red for fail and green for success
- format page so date goes below title and below that current time is displayed above results
- list of endpoints decoupled from app, in a database or some structure that can serve targets to this page
- database for recording polling samples, whether manual samples (visits and refreshes) or a separately threaded function collecting telemetry 
