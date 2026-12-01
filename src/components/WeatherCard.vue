<template>
    <section v-if="weather" class="weather-section">
        <h2>
            {{ weather.location.name }}, {{ weather.location.region }}
        </h2>

        <p>{{ weather.location.country }}</p>

        <img
            :src="weather.current.condition.icon"
            :alt="weather.current.condition.text"
        >

        <h1 class="temperature">
            {{ Math.round(weather.current.temp_f) }}°F
        </h1>

        <p>{{ weather.current.condition.text }}</p>

        <p>
            High: {{ Math.round(weather.forecast.forecastday[0].day.maxtemp_f) }}°F
            |
            Low: {{ Math.round(weather.forecast.forecastday[0].day.mintemp_f) }}°F
        </p>
    </section>
</template>

<script>
export default {
    name: 'WeatherCard',

    props: {
        weather: {
            type: Object,
            required: true
        }
    }
}
</script>