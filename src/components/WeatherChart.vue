<template>
    <section v-if="weather" class="charts-section">
        <div class="chart-card">
            <h2>Hourly Temperature</h2>
            <Line
            :data="temperatureData"
            :options="temperatureOptions"
            />
        </div>

        <div class="chart-card">
            <h2>Hourly Rainfall</h2>
            <Bar
            :data="rainfallData"
            :options="rainfallOptions"
            />
        </div>
    </section>
</template>

<script>
import {
    Chart as ChartJS,
    CategoryScale,
    LinearScale,
    PointElement,
    LineElement,
    BarElement,
    Title,
    Tooltip,
    Legend
} from 'chart.js'

import { Line, Bar } from 'vue-chartjs'

ChartJS.register(
    CategoryScale,
    LinearScale,
    PointElement,
    LineElement,
    BarElement,
    Title,
    Tooltip,
    Legend
)

export default {
  name: 'WeatherChart',

  components: {
    Line,
    Bar
  },

  props: {
    weather: {
      type: Object,
      required: true
    }
  },

  computed: {
    hourlyData() {
        return this.weather.forecast.forecastday[0].hour
    },

    hourLabels() {
        return this.hourlyData.map(hour => {
        return new Date(hour.time).toLocaleTimeString([], {
            hour: 'numeric',
            hour12: true
        })
        })
    },

    temperatureData() {
        return {
        labels: this.hourLabels,
        datasets: [
            {
            label: 'Temperature (°F)',
            data: this.hourlyData.map(hour => hour.temp_f),
            borderWidth: 2,
            tension: 0.3
            }
        ]
        }
    },

    temperatureOptions() {
        return {
        responsive: true,
        plugins: {
            legend: {
            display: true
            }
        },
        scales: {
            y: {
            title: {
                display: true,
                text: 'Temperature (°F)'
            }
            }
        }
        }
    },

    rainfallData() {
        return {
        labels: this.hourLabels,
        datasets: [
            {
            label: 'Rainfall (inches)',
            data: this.hourlyData.map(hour => hour.precip_in),
            borderWidth: 1
            }
        ]
        }
    },

    rainfallOptions() {
        return {
        responsive: true,
        plugins: {
            legend: {
            display: true
            }
        },
        scales: {
            y: {
            beginAtZero: true,
            title: {
                display: true,
                text: 'Rainfall (inches)'
            }
            }
        }
        }
    }
}   
}
</script>