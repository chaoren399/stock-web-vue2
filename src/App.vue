<template>
  <div id="app">
    <h1>情绪高度图</h1>
    <StockEmotionChart />
  </div>
</template>

<script>
import StockEmotionChart from './components/StockEmotionChart.vue';

export default {
  name: 'App',
  components: {
