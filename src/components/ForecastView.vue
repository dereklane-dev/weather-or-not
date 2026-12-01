<template>
    <section v-if="weather" class="forecast-section">
        <h2>3-Day Forecast</h2>

<table>
    <thead>
        <tr>
        <th>Day</th>
        <th>Conditions</th>
        <th>High</th>
        <th>Low</th>
        </tr>
    </thead>

    <tbody>
        <tr
        v-for="day in weather.forecast.forecastday"
        :key="day.date"
        >
        <td>{{ formatDate(day.date) }}</td>

        <td>
            <img
            :src="day.day.condition.icon"
            :alt="day.day.condition.text"
            >
            {{ day.day.condition.text }}
        </td>

        <td>{{ Math.round(day.day.maxtemp_f) }}°F</td>

        <td>{{ Math.round(day.day.mintemp_f) }}°F</td>
        </tr>
    </tbody>
</table>

  </section> </template>

<script> export default {   
    name: 'ForecastView',    
    props: {     
        weather: {       
            type: Object,       
            required: true     
        }   
    },    
    methods: {     
        formatDate(date) {       
            return new Date(date + 'T12:00:00').toLocaleDateString([], {         
                weekday: 'short',         
                month: 'short',         
                day: 'numeric'       
            })    
        }   
    } 
} 
</script>