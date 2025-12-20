<template>
  <div class="chart-container">
    <!-- 图表容器 -->
    <div ref="chartRef" class="chart"></div>

    <!-- 底部股票标签栏 -->
    <div class="stock-tags">
      <div
        v-for="(tag, index) in stockTags"
        :key="index"
        class="tag-item"
        :style="{ color: tag.color }"
      >
        {{ tag.name }}
      </div>
    </div>
  </div>
</template>

<script>
import * as echarts from 'echarts';

export default {
  name: 'StockEmotionChart',
  data() {
    return {
      chart: null,
      rawData: [],
      stockTags: []
    };
  },
  async mounted() {
    await this.loadCSVData();
    this.initChart();
  },
  methods: {
    async loadCSVData() {
      const response = await fetch('/data.csv');
      const text = await response.text();
      const lines = text.split('\n');
      const headers = lines[0].split(',').map(h => h.trim());

      this.rawData = lines.slice(1).map(line => {
        const values = line.split(',').map(v => v.trim());
        const obj = {};
        headers.forEach((header, i) => {
          if (header === '日期') {
            obj[header] = values[i];
          } else if (['大肉情绪', '每日交易量', '上涨比率', '连板数', '最高板', '大面数', '压力高度', '跌停数量', '涨停数量', '封板率', '涨停打开', '情绪值'].includes(header)) {
            obj[header] = parseFloat(values[i]) || 0;
          } else {
            obj[header] = values[i];
          }
        });
        return obj;
      });

      // 提取底部标签（其他字段）
      this.stockTags = this.rawData.map(item => ({
        name: item.其他 || '',
        color: this.getColorByIndex(item.其他)
      }));
    },

    getColorByIndex(name) {
      const colors = ['#FF6B6B', '#4ECDC4', '#45B7D1', '#96CEB4', '#FFEAA7'];
      return colors[Math.abs(name?.hashCode()) % colors.length];
    },

    initChart() {
      this.chart = echarts.init(this.$refs.chartRef);

      const dates = this.rawData.map(d => d.日期);
      const riseRate = this.rawData.map(d => d.上涨比率);
      const bigMeat = this.rawData.map(d => d.大肉情绪);
      const bigFace = this.rawData.map(d => d.大面情绪);
      const chainCount = this.rawData.map(d => d.连板数);
      const emotionValue = this.rawData.map(d => d.情绪值);

      const option = {
        tooltip: {
          trigger: 'axis',
          axisPointer: {
            type: 'shadow'
          },
          formatter: (params) => {
            const date = params[0].axisValue;
            const data = this.rawData.find(d => d.日期 === date);
            if (!data) return '';
            return `
              <div style="padding: 10px; background: rgba(0,0,0,0.8); color: white; border-radius: 4px;">
                <strong>${date}</strong><br/>
                压力高度: ${data.压力高度}<br/>
                最新高度: ${data.最高板}<br/>
                情绪值: ${data.情绪值}<br/>
                备注: ${data.备注}
              </div>
            `;
          }
        },
        legend: {
          data: ['上涨比率', '大面情绪', '大肉情绪', '连板数', '情绪值'],
          top: 'top',
          textStyle: { color: '#fff' }
        },
        grid: {
          left: '10%',
          right: '10%',
          bottom: '20%',
          containLabel: true
        },
        xAxis: {
          type: 'category',
          data: dates,
          axisLabel: {
            rotate: 45,
            color: '#fff'
          },
          axisLine: {
            lineStyle: { color: '#ccc' }
          },
          splitLine: { show: false }
        },
        yAxis: {
          type: 'value',
          axisLabel: { color: '#fff' },
          splitLine: { lineStyle: { color: '#333' } },
          axisLine: { lineStyle: { color: '#ccc' } }
        },
        series: [
          {
            name: '上涨比率',
            type: 'line',
            data: riseRate,
            smooth: true,
            lineStyle: { color: '#FF6B6B' },
            areaStyle: { color: 'rgba(255, 107, 107, 0.2)' }
          },
          {
            name: '大面情绪',
            type: 'line',
            data: bigFace,
            smooth: true,
            lineStyle: { color: '#4ECDC4' },
            areaStyle: { color: 'rgba(78, 205, 196, 0.2)' }
          },
          {
            name: '大肉情绪',
            type: 'line',
            data: bigMeat,
            smooth: true,
            lineStyle: { color: '#45B7D1' },
            areaStyle: { color: 'rgba(69, 183, 209, 0.2)' }
          },
          {
            name: '连板数',
            type: 'line',
            data: chainCount,
            smooth: true,
            lineStyle: { color: '#96CEB4' },
            areaStyle: { color: 'rgba(150, 206, 180, 0.2)' }
          },
          {
            name: '情绪值',
            type: 'line',
            data: emotionValue,
            smooth: true,
            lineStyle: { color: '#FFEAA7' },
            areaStyle: { color: 'rgba(255, 234, 167, 0.2)' }
          }
        ]
      };

      this.chart.setOption(option);

      // 支持拖拽缩放时间轴
      this.chart.on('dataZoom', () => {
        this.chart.setOption(option);
      });
    }
  },
  beforeUnmount() {
    if (this.chart) {
      this.chart.dispose();
    }
  }
};
</script>

<style scoped>
.chart-container {
  width: 100%;
  height: 600px;
  background-color: #121212;
  position: relative;
}

.chart {
  width: 100%;
  height: calc(100% - 60px);
}

.stock-tags {
  display: flex;
  overflow-x: auto;
  padding: 10px;
  gap: 8px;
  background-color: #1e1e1e;
  color: white;
  font-size: 12px;
  white-space: nowrap;
}

.tag-item {
  padding: 4px 8px;
  border-radius: 4px;
  background-color: rgba(255, 255, 255, 0.1);
  min-width: 80px;
  text-align: center;
}
</style>
