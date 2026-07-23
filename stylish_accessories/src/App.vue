<script setup>
import { ref } from 'vue';
import Header from './components/Header.vue';
import HeroSection from './components/HeroSection.vue';
import DiscountSection from './components/DiscountSection.vue';
import FeaturedProducts from './components/FeaturedProducts.vue';
import LatestProducts from './components/LatestProducts.vue';
import InfoSection from './components/InfoSection.vue';
import Footer from './components/Footer.vue';

</script>

<template>
  <div>
    <Header />
    <HeroSection />
    <DiscountSection />
    <FeaturedProducts />
    <LatestProducts />
    <InfoSection />
    <Footer />

  </div>
</template>


