<template>
    <section class="saved-locations">
        <h2>Saved Locations</h2>

        <p v-if="locations.length === 0">
            No saved locations yet.
        </p>

        <ul v-else>
            <li v-for="location in locations" :key="location.id">
                <button @click="$emit('select-location', location.query)">
                {{ location.name }}, {{ location.region }}
                </button>

                <button
                    class="remove-button"
                    @click="$emit('remove-location', location.id)"
                    :aria-label="`Remove ${location.name}`"
                >
                ×
                </button>
            </li>
        </ul>
    </section>
</template>

<script>
export default {
    name: 'SavedLocations',

    props: {
        locations: {
            type: Array,
            required: true
        }
    },

    emits: ['select-location', 'remove-location']
}
</script>