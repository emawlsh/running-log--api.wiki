## HLD
This application follows some of the best practices for REST APIs. Here, you can see that the process is compartmentalized, following the MVC design pattern.

![](https://github.com/emawlsh/running-log--api/blob/main/images/run-log-api-design.jpg)

## Controller Layer
The controller layer contains:
- RunnerController 

## Service layer
The service layer contains
- RunnerService
- RunService
- HttpUtil

## Repository Layer
The repository layer contains:
- RunnerRepository
- RunRepository

## Model Layer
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
The weekly weather forecast is provided using two external APIs:

Geocode.xyz provides worldwide forward/reverse geocoding, batch geocoding and geoparsing. In my project I am using this API for forward geocoding. This means that I provide a location name and it returns the coordinates for that location. The request that my project will be making only requires the name of a city and province. The response will provide the coordinates in JSON that will be passed to the weather API to get the weather status in that location. Below is an example HTTP request from Geocode.xyz:

https://geocode.xyz/Fredericton,+Canada?json=1

7Timer! API retrieves forecasts for locations internationally. The request requires longitude and latitude coordinates, the specific product type, and the desired output standard. The product type I will be using is "civillight" because this returns a simplified 7-day forecast that includes the date, weather title, temperature max and min, and the wind speed for the week, which is all I really need for my application. I also specify the output standard as "json" because I want my output to be in object notation so I can easily access each element. Below is an example HTTP request from 7Timer! :

http://www.7timer.info/bin/api.pl?lon=-66.63911&lat=45.96063&product=civillight&output=json

