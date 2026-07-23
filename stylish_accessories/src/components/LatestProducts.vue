<script setup>
import img1 from '../assets/images/product66.jpg';
import img2 from '../assets/images/product77.jpg';
import img3 from '../assets/images/product88.jpg';
import img4 from '../assets/images/product99.jpg';
import img5 from '../assets/images/product100.jpg';
</script>

<template>
  <!-- <div class="px-18 py-4 w-[80%]"> -->
     <div class="mx-auto w-[85%] mt-16">


    <!-- Top Content Row -->
    <div class="flex justify-between items-center mb-6">
      <h2 class="text-2xl font-bold">Latest Products</h2>
      <a href="#" class="text-sm font-medium underline hover:text-blue-500 transition duration-300">
        View all
      </a>
    </div>

    <!-- 5 Boxes Row -->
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
</template>