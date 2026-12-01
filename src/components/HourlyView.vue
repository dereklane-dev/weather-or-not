<template>
    <section v-if="weather" class="hourly-section">
        <h2>Today's Hourly Forecast</h2>

        <div class="hourly-list">
        <div
            v-for="hour in weather.forecast.forecastday[0].hour"
            :key="hour.time"
            class="hourly-item"
        >
            <p>{{ formatTime(hour.time) }}</p>

            <img
            :src="hour.condition.icon"
            :alt="hour.condition.text"
            >

            <p>{{ Math.round(hour.temp_f) }}°F</p>

            <p>Rain: {{ hour.chance_of_rain }}%</p>
        </div>
        </div>
    </section>
</template>

<script>
export default {
    name: 'HourlyView',

    props: {
        weather: {
        type: Object,
        required: true
        }
    },

    methods: {
        formatTime(time) {
        return new Date(time).toLocaleTimeString([], {
            hour: 'numeric',
            hour12: true
        })
        }
    }   
}
</script>