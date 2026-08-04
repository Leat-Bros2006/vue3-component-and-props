<script setup>
defineProps({
    image: String,
    title: String,
    description: String,
    price: Number
})
</script>

<template>
    <div class="bg-white rounded-xl shadow-lg overflow-hidden hover:-translate-y-2 duration-300">
        <img :src="image" class="w-full h-44 object-cover">
        <div class="p-5">
            <h2 class="text-2xl font-bold">
                {{ title }}
            </h2>
            <p class="text-gray-600">
                {{ description }}
            </p>
            <h3 class="text-blue-600 text-xl font-bold mt-2">
                ${{ price }}
            </h3>
        </div>
    </div>
</template>