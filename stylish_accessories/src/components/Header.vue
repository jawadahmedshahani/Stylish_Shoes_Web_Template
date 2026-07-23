<script setup>
import logo1 from '../assets/images/logo1.jpg';
import { ShoppingBag, ShoppingCart } from 'lucide-vue-next';
</script>

<template>
  <nav class="flex justify-between items-center px-18 py-4">

    <!-- Logo + Text -->
    <div class="flex items-center gap-3">
      <img 
        :src="logo1" 
        alt="logo" 
        class="h-10 w-10 object-cover rounded-full border-2 border-blue-500 shadow-md" 
      />
      <div class="text-lg font-medium">
        stylish_accessories
        <div class="text-sm font-normal">
          Online Store
        </div>
      </div>
    </div>

    <ul class="flex gap-6 items-center text-sm font-bold">
      <li><a href="#">Home</a></li>
      <li><a href="#">Men</a></li>
      <li><a href="#">Women</a></li>
      <li><a href="#">Trends</a></li>
      <li><a href="#">Collections</a></li>
      <li><a href="#">Sale</a></li>
      <li><a href="#">Blog</a></li>
      <li>
        <a href="#">
          <ShoppingBag class="w-5 h-5" />
        </a>
      </li>
      <li>
        <a href="#">
          <ShoppingCart class="w-5 h-5" />
        </a>
      </li>
    </ul>
  </nav>
</template>