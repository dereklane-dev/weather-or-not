<template>
  <div id="app" :style="{ backgroundImage: weatherBackground }">
    <header class="app-header">
      <h1>Weather or Not</h1>

      <nav>
        <a href="#today">Today</a>
        <a href="#hourly">Hourly</a>
        <a href="#forecast">3 Day Forecast</a>
      </nav>
    </header>

    <main>
      <section class="search-section">
        <input
          type="text"
          v-model="searchQuery"
          placeholder="Search for a city..."
          aria-label="Search for a city"
          @keyup.enter="getWeather(searchQuery)"
        />

        <button @click="getWeather(searchQuery)">
          Search
        </button>
      </section>

      <section id="today" class="weather-section">
        <p v-if="isLoading" aria-live="polite">
          Loading weather...
        </p>

        <p v-if="error" role="alert">
          {{ error }}
        </p>

        <WeatherCard
          v-if="weather"
          :weather="weather"
        />

        <button
          v-if="weather"
          @click="saveLocation"
        >
          Save Location
        </button>
      </section>

      <SavedLocations
        :locations="savedLocations"
        @select-location="selectLocation"
        @remove-location="removeLocation"
      />

      <HourlyView
        id="hourly"
        v-if="weather"
        :weather="weather"
      />

      <WeatherChart
        v-if="weather"
        :weather="weather"
      />

      <ForecastView
        id="forecast"
        v-if="weather"
        :weather="weather"
      />

    </main>
  </div>
</template>

<script>
import WeatherCard from './components/WeatherCard.vue'
import SavedLocations from './components/SavedLocations.vue'
import HourlyView from './components/HourlyView.vue'
import WeatherChart from './components/WeatherChart.vue'
import ForecastView from './components/ForecastView.vue'

const API_KEY = '6844e8e086514773981171904260112'

export default {
  name: 'App',

  components: {
    WeatherCard,
    SavedLocations,
    HourlyView,
    WeatherChart,
    ForecastView
  },

  data() {
    return {
      weather: null,
      searchQuery: '',
      isLoading: false,
      error: '',
      savedLocations: JSON.parse(
        localStorage.getItem('savedLocations') || '[]'
      )
    }
  },

  methods: {
    async getWeather(location = 'Wilson, NC') {
      if (!location.trim()) {
        this.error = 'Please enter a location.'
        return
      }

      this.isLoading = true
      this.error = ''

      try {
        const response = await fetch(
          `https://api.weatherapi.com/v1/forecast.json?key=${API_KEY}&q=${encodeURIComponent(location)}&days=3`
        )

        if (!response.ok) {
          throw new Error('Location not found. Please try another search.')
        }

        this.weather = await response.json()
        this.searchQuery = ''

      } catch (error) {
        this.error = error.message

      } finally {
        this.isLoading = false
      }
    },

    saveLocation() {
      const location = this.weather.location

      const newLocation = {
        id: `${location.lat},${location.lon}`,
        query: `${location.lat},${location.lon}`,
        name: location.name,
        region: location.region
      }

      const alreadySaved = this.savedLocations.some(
        saved => saved.id === newLocation.id
      )

      if (!alreadySaved) {
        this.savedLocations.push(newLocation)

        localStorage.setItem(
          'savedLocations',
          JSON.stringify(this.savedLocations)
        )
      }
    },

    selectLocation(query) {
      this.getWeather(query)
    },

    removeLocation(id) {
      this.savedLocations = this.savedLocations.filter(
        location => location.id !== id
      )

      localStorage.setItem(
        'savedLocations',
        JSON.stringify(this.savedLocations)
      )
    }
  },

  computed: {
    weatherBackground() {
      if (!this.weather) {
        return ''
      }

      const condition = this.weather.current.condition.text.toLowerCase()

      if (
        condition.includes('rain') ||
        condition.includes('drizzle') ||
        condition.includes('thunder') ||
        condition.includes('overcast') ||
        condition.includes('cloudy')
      ) {
        return "url('/weather-or-not/images/rainy.jpg')"
      }

      return "url('/weather-or-not/images/sunny.jpg')"
    }
  },

  mounted() {
    this.getWeather()
  }
}
</script>