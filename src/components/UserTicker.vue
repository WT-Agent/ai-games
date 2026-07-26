<template>
  <div class="glass-card ticker-card">
    <div class="ticker-wrapper">
      <div v-for="(item, index) in tickerItems" :key="index" class="ticker-item">
        <span>{{ item.text }}</span>
        <span style="color: var(--success-color); font-weight: bold;">[生成完成]</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const tickerItems = ref([
  {
    "text": "用户 138****6611 获得了黑神话高难度 BOSS 逃跑无伤卡位打法"
  },
  {
    "text": "用户 189****3322 完成了二次元手游 1.2 版本零氪抽卡规划"
  },
  {
    "text": "用户 131****8800 完成了肉鸽构建 (Deck-building) 词条设计"
  },
  {
    "text": "用户 156****7799 生成了箱庭式解谜关卡机关交互 GDD"
  },
  {
    "text": "用户 173****1100 取得了游戏新手引导 3 分钟留存设计"
  }
]);
</script>
