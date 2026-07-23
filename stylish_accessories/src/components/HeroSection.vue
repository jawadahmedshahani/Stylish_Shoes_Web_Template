<script setup>
import heroImage from '../assets/images/hero11.jpg';
import heroImage2 from '../assets/images/heroo2.jpg';
import heroImage3 from '../assets/images/hero33.jpg';
</script>

<template>
  <div class="flex px-18 py-4 w-[100%] h-[70vh] gap-8">
    <!-- Left Box -->
    <div class="flex-1 relative rounded-lg overflow-hidden">
      <img :src="heroImage" alt="" class="w-full h-full object-cover" />
      <div class="absolute inset-0 bg-black/30"></div>
      <div class="absolute inset-0 flex flex-col justify-center items-start px-6">
        <h2 class="text-white text-2xl font-bold">Stylish Shoes for Women</h2>
        <p class="text-white/80 text-sm font-light">Shop Now</p>
      </div>
    </div>

    <!-- Right Side -->
    <div class="flex-1 flex flex-col gap-6">
      <div class="flex-1 relative rounded-lg overflow-hidden">
        <img :src="heroImage2" alt="" class="w-full h-full object-cover" />
        <div class="absolute inset-0 bg-black/30"></div>
        <div class="absolute inset-0 flex flex-col justify-center items-start px-6">
          <h2 class="text-white text-xl font-bold">Sports Wear</h2>
          <p class="text-white/80 text-sm font-light">Shop Now</p>
        </div>
      </div>

      <div class="flex-1 relative rounded-lg overflow-hidden">
        <img :src="heroImage3" alt="" class="w-full h-full object-cover" />
        <div class="absolute inset-0 bg-black/30"></div>
        <div class="absolute inset-0 flex flex-col justify-center items-start px-6">
          <h2 class="text-white text-xl font-bold">Fashion Shoes</h2>
          <p class="text-white/80 text-sm font-light">Shop Now</p>
        </div>
      </div>
    </div>
  </div>
</template>