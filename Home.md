# running-log--api Wiki
## HLD
![](https://github.com/emawlsh/running-log--api/blob/main/images/run-log-api-design.png)

## Entities
This project contains Runner and Run entities.
A run can include the following information:
- Date
- Duration
- Distance
- Average speed
- Comments

You can also edit your account information.
A runner's account contains the following information:
- First name
- Last name
- Email
- City and province
  (if you would like to be able to access the weekly weather forecast)
- logged runs 

The entity relationships are shown below:

![](https://github.com/emawlsh/running-log--api/blob/main/images/run-log-class-diagram.jpg)

## External API Calls
The weekly weather forecast is accessed by making two external API calls. The first is to the Geocode.xyz geocoding API, which
takes a city and province and returns the location coordinates. The second is to the 7Timer! weather forecast API, which takes the
coordinates and returns a simple forecast for the next 7 days.

