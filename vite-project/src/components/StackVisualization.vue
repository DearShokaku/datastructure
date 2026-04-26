<template>
  <div class="bg-white rounded-xl shadow-lg p-6">
    <h2 class="text-2xl font-bold mb-4 text-slate-700">栈 (Stack) - 后进先出 (LIFO)</h2>
    
    <div class="flex flex-col md:flex-row gap-6">
      <!-- 控制面板 -->
      <div class="w-full md:w-64 space-y-4">
        <div>
          <label class="block text-sm font-medium text-slate-600 mb-2">输入值</label>
          <input 
            v-model="inputValue" 
            @keyup.enter="push"
            type="text" 
            class="w-full px-4 py-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent outline-none"
            placeholder="输入数值..."
          />
        </div>
        
        <div class="space-y-2">
          <button 
            @click="push"
            class="w-full px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors font-medium"
          >
            入栈 (Push)
          </button>
          <button 
            @click="pop"
            :disabled="stack.length === 0"
            class="w-full px-4 py-2 bg-red-500 text-white rounded-lg hover:bg-red-600 transition-colors font-medium disabled:opacity-50 disabled:cursor-not-allowed"
          >
            出栈 (Pop)
          </button>
          <button 
            @click="clear"
            :disabled="stack.length === 0"
            class="w-full px-4 py-2 bg-slate-500 text-white rounded-lg hover:bg-slate-600 transition-colors font-medium disabled:opacity-50 disabled:cursor-not-allowed"
          >
            清空 (Clear)
          </button>
        </div>
        
        <div class="pt-4 border-t border-slate-200">
          <p class="text-sm text-slate-600">
            <span class="font-medium">栈大小:</span> {{ stack.length }}
          </p>
          <p class="text-sm text-slate-600 mt-1" v-if="stack.length > 0">
            <span class="font-medium">栈顶元素:</span> {{ stack[stack.length - 1].value }}
          </p>
        </div>
      </div>
      
      <!-- SVG 可视化区域 -->
      <div class="flex-1 flex flex-col items-center">
        <div class="text-sm text-slate-500 mb-2">← 栈顶 (Top)</div>
        <svg ref="svgRef" :width="svgWidth" :height="svgHeight" class="border border-slate-200 rounded-lg bg-slate-50">
          <!-- 栈容器 -->
          <rect 
            :x="containerX" 
            :y="containerY" 
            :width="containerWidth" 
            :height="containerHeight" 
            fill="none" 
            stroke="#94a3b8" 
            stroke-width="3"
            stroke-linecap="round"
          />
          
          <!-- 栈元素 -->
          <g v-for="(item, index) in stack" :key="item.id">
            <rect
              :x="itemX"
              :y="getItemY(index)"
              :width="itemWidth"
              :height="itemHeight"
              :fill="item.isNew ? '#3b82f6' : '#60a5fa'"
              stroke="#1d4ed8"
              stroke-width="2"
              rx="4"
              class="transition-all duration-300"
              :style="{ opacity: item.isRemoving ? 0 : 1 }"
            />
            <text
              :x="itemX + itemWidth / 2"
              :y="getItemY(index) + itemHeight / 2"
              text-anchor="middle"
              dominant-baseline="middle"
              fill="white"
              font-size="16"
              font-weight="bold"
              :style="{ opacity: item.isRemoving ? 0 : 1 }"
            >
              {{ item.value }}
            </text>
          </g>
          
          <!-- 空栈提示 -->
          <text 
            v-if="stack.length === 0" 
            :x="svgWidth / 2" 
            :y="svgHeight / 2" 
            text-anchor="middle" 
            dominant-baseline="middle"
            fill="#94a3b8"
            font-size="16"
          >
            栈为空，请输入元素入栈
          </text>
        </svg>
        <div class="text-sm text-slate-500 mt-2">→ 栈底 (Bottom)</div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, nextTick } from 'vue'
import * as d3 from 'd3'

const inputValue = ref('')
const stack = ref([])
const svgRef = ref(null)
let itemId = 0

// SVG 尺寸配置
const svgWidth = 400
const svgHeight = 500
const containerX = 100
const containerY = 50
const containerWidth = 200
const containerHeight = 400
const itemX = 110
const itemWidth = 180
const itemHeight = 50
const itemGap = 10
const maxItems = Math.floor((containerHeight - 20) / (itemHeight + itemGap))

// 计算每个元素的Y位置（从底往上排列）
const getItemY = (index) => {
  const reversedIndex = stack.value.length - 1 - index
  return containerY + containerHeight - itemHeight - 10 - reversedIndex * (itemHeight + itemGap)
}

// 入栈操作
const push = () => {
  if (!inputValue.value.trim()) return
  if (stack.value.length >= maxItems) {
    alert('栈已满！')
    return
  }
  
  const newItem = {
    id: itemId++,
    value: inputValue.value.trim(),
    isNew: true,
    isRemoving: false
  }
  
  // 使用 D3 过渡动画
  stack.value.push(newItem)
  inputValue.value = ''
  
  // 动画效果：新元素从上方滑入
  nextTick(() => {
    if (svgRef.value) {
      const svg = d3.select(svgRef.value)
      const lastRect = svg.selectAll('rect').filter((d, i, nodes) => {
        return i === nodes.length - 2 // 跳过容器 rect
      })
      
      lastRect
        .attr('fill', '#3b82f6')
        .transition()
        .duration(500)
        .ease(d3.easeBounceOut)
        .attr('fill', '#60a5fa')
    }
    
    setTimeout(() => {
      newItem.isNew = false
    }, 500)
  })
}

// 出栈操作
const pop = () => {
  if (stack.value.length === 0) return
  
  const poppedItem = stack.value[stack.value.length - 1]
  poppedItem.isRemoving = true
  
  // 动画效果：元素从上方滑出
  if (svgRef.value) {
    const svg = d3.select(svgRef.value)
    const items = svg.selectAll('g')
    const lastItem = d3.select(items.nodes()[items.size() - 1])
    
    lastItem.select('rect')
      .transition()
      .duration(300)
      .ease(d3.easeBackIn)
      .attr('y', -itemHeight)
      .attr('opacity', 0)
    
    lastItem.select('text')
      .transition()
      .duration(300)
      .ease(d3.easeBackIn)
      .attr('y', -itemHeight / 2)
      .attr('opacity', 0)
  }
  
  // 动画完成后移除元素
  setTimeout(() => {
    stack.value.pop()
  }, 300)
}

// 清空栈
const clear = () => {
  stack.value = []
}
</script>

<style scoped>
.transition-all {
  transition: all 0.3s ease;
}
</style>
