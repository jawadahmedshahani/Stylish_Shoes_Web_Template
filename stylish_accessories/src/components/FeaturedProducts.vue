<script setup>
import img1 from '../assets/images/product11.jpg';
import img2 from '../assets/images/product22.jpg';
import img3 from '../assets/images/heroo2.jpg';
import img4 from '../assets/images/product44.jpg';
import img5 from '../assets/images/product55.jpg';
import banner1 from '../assets/images/baner22.jpg';
import banner2 from '../assets/images/baner33.jpg';
</script>

<template>

     <div class="mx-auto w-[85%] mt-16">


   
    <div class="flex justify-between items-center mb-6">
      <h2 class="text-2xl font-bold">Featured Products</h2>
      <a href="#" class="text-sm font-medium underline hover:text-blue-500 transition duration-300">
        View all
      </a>
    </div>

   
    <div class="flex gap-8">

      <div class="flex-1">
        <div class="h-64 rounded-lg overflow-hidden">
          <img :src="img1" alt="" class="w-full h-full object-cover" />
        </div>
        <div class="flex justify-between items-center mt-2">
          <p class="text-sm">Running shoes for men</p>
          <p class="text-sm font-bold">$450.0</p>
        </div>
      </div>

      <div class="flex-1">
        <div class="h-64 rounded-lg overflow-hidden">
          <img :src="img2" alt="" class="w-full h-full object-cover" />
        </div>
        <div class="flex justify-between items-center mt-2">
          <p class="text-sm">Running shoes for men</p>
          <p class="text-sm font-bold">$450.0</p>
        </div>
      </div>

      <div class="flex-1">
        <div class="h-64 rounded-lg overflow-hidden">
          <img :src="img3" alt="" class="w-full h-full object-cover" />
        </div>
        <div class="flex justify-between items-center mt-2">
          <p class="text-sm">Running shoes for men</p>
          <p class="text-sm font-bold">$450.0</p>
        </div>
      </div>

      <div class="flex-1">
        <div class="h-64 rounded-lg overflow-hidden">
          <img :src="img4" alt="" class="w-full h-full object-cover" />
        </div>
        <div class="flex justify-between items-center mt-2">
          <p class="text-sm">Running shoes for men</p>
          <p class="text-sm font-bold">$450.0</p>
        </div>
      </div>

      <div class="flex-1">
        <div class="h-64 rounded-lg overflow-hidden">
          <img :src="img5" alt="" class="w-full h-full object-cover" />
        </div>
        <div class="flex justify-between items-center mt-2">
          <p class="text-sm">Running shoes for men</p>
          <p class="text-sm font-bold">$450.0</p>
        </div>
      </div>

    </div>

  </div>
   


   <!-- Naya Section - 2 Boxes -->
  <div class="mx-auto w-[85%] mt-20">
    <div class="flex gap-6">

      <!-- Left Box -->
      <div class="flex-1 h-80 relative rounded-lg overflow-hidden">
        <img :src="banner1" alt="" class="w-full h-full object-cover" />
        <div class="absolute inset-0 bg-black/30"></div>
        <div class="absolute inset-0 flex flex-col justify-center items-start px-6">
          <h2 class="text-white text-2xl font-bold">Minimal Collections</h2>
          <p class="text-white/80 text-sm font-light">Shop Now</p>
        </div>
      </div>

      <!-- Right Box -->
      <div class="flex-1 h-80 relative rounded-lg overflow-hidden">
        <img :src="banner2" alt="" class="w-full h-full object-cover" />
        <div class="absolute inset-0 bg-black/30"></div>
        <div class="absolute inset-0 flex flex-col justify-center items-start px-6">
          <h2 class="text-white text-2xl font-bold">Sneakers</h2>
          <p class="text-white/80 text-sm font-light">Shop Now</p>
        </div>
      </div>

    </div>
  </div>



  
</template>