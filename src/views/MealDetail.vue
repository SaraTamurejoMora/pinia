<script setup>
import { useRoute } from 'vue-router';
import { useFetch } from '@/composables/useFetch.js';


const route = useRoute();
console.log(route.params.idMeal);


</script>


<template>
    <h1>Meal</h1>
</template>