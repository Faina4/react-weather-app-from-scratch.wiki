-1-
The API is working as expected, you don't actually need to pass city value to WeatherForecast.js
You need to add and pass the coordinates
function showWeather(response) {
    setWeather({
     ready: true,
      coordinates: response.data.coordinates,
      temperature: response.data.temperature.current,
      humidity: response.data.temperature.humidity,
      date: new Date(response.data.time * 1000),
      description: response.data.condition.description,
      icon: response.data.condition.icon_url,
      wind: response.data.wind.speed,
      city: response.data.city,
    });
  }
Pass coordinates from Weather.js to WeatherForecast.js. Then in WeatherForecast.js use lat and lon values to get the forecast :)
https://api.shecodes.io/weather/v1/current?lon={lon}&lat={lat}&key={key}
-2-
Regarding the city name it wasn’t updating and passing because your WeatherForecast component has been already mounted. When you change the city in your parent component it sends a new prop to the child component, but inside you have a condition when loaded to show forecast, and it's already loaded when you send another city. To fix it we need to change loaded to false every time component receives a new city prop. For that purpose, we have useEffect in React. We put new city prop as a dependency and when we get a new city this hook will be triggered and we will set loaded to false so the api can run.
import React, { useEffect, useState } from "react";
import "./Weather.css";
import axios from "axios";
import ForecastDay from "./ForecastDay";

export default function WeatherForecast({newCity}) {
  let [loaded, setLoaded] = useState(false);
  let [dayForecast, setDayForecast] = useState(null);

  function Forecast(response) {
    setLoaded(true);
    setDayForecast(response.data.daily);
  }
  useEffect(() => {
    setLoaded(false);
  }, [newCity])

  if (loaded) {
    return (
      <div className="row">
        
        {dayForecast.map(el => 
        <div className="col">
          <ForecastDay day={el} />
          </div>
          )}
       
      </div>
    );
  } else {
    let key = "37do4ft2cfe4091641be09b5a6ea838c";
    let city = newCity;
    let apiUrl = `https://api.shecodes.io/weather/v1/forecast?query=${city}&key=${key}`;
    axios.get(apiUrl).then(Forecast);
    return null;
  }
}
---------------------------
import React, { useState, useEffect } from "react";
...
useEffect(()=>{
    setLoaded(false)
  },[props.coordinates])
----------------------------------