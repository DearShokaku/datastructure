<template>
  <div class="bg-white rounded-xl shadow-lg p-6">
    <h2 class="text-2xl font-bold mb-4 text-slate-700">队列 (Queue) - 先进先出 (FIFO)</h2>
    
    <div class="flex flex-col md:flex-row gap-6">
      <!-- 控制面板 -->
      <div class="w-full md:w-64 space-y-4">
        <div>
          <label class="block text-sm font-medium text-slate-600 mb-2">输入值</label>
          <input 
            v-model="inputValue" 
            @keyup.enter="enqueue"
            type="text" 
            class="w-full px-4 py-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-green-500 focus:border-transparent outline-none"
            placeholder="输入数值..."
          />
        </div>
        
        <div class="space-y-2">
          <button 
            @click="enqueue"
            class="w-full px-4 py-2 bg-green-600 text-white rounded-lg hover:bg-green-700 transition-colors font-medium"
          >
            入队 (Enqueue)
          </button>
          <button 
            @click="dequeue"
            :disabled="queue.length === 0"
            class="w-full px-4 py-2 bg-orange-500 text-white rounded-lg hover:bg-orange-600 transition-colors font-medium disabled:opacity-50 disabled:cursor-not-allowed"
          >
            出队 (Dequeue)
          </button>
          <button 
            @click="clear"
            :disabled="queue.length === 0"
            class="w-full px-4 py-2 bg-slate-500 text-white rounded-lg hover:bg-slate-600 transition-colors font-medium disabled:opacity-50 disabled:cursor-not-allowed"
          >
            清空 (Clear)
          </button>
        </div>
        
        <div class="pt-4 border-t border-slate-200">
          <p class="text-sm text-slate-600">
            <span class="font-medium">队列大小:</span> {{ queue.length }}
          </p>
          <p class="text-sm text-slate-600 mt-1" v-if="queue.length > 0">
            <span class="font-medium">队头元素:</span> {{ queue[0].value }}
          </p>
          <p class="text-sm text-slate-600 mt-1" v-if="queue.length > 0">
            <span class="font-medium">队尾元素:</span> {{ queue[queue.length - 1].value }}
          </p>
        </div>
      </div>
      
      <!-- SVG 可视化区域 -->
      <div class="flex-1">
        <div class="flex justify-between text-sm text-slate-500 mb-2 px-4">
          <span>← 队头 (Front)</span>
          <span>队尾 (Rear) →</span>
        </div>
        <svg ref="svgRef" :width="svgWidth" :height="svgHeight" class="border border-slate-200 rounded-lg bg-slate-50">
          <!-- 队列容器 -->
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
          
          <!-- 队列元素 -->
          <g v-for="(item, index) in queue" :key="item.id">
            <rect
              :x="getItemX(index)"
              :y="itemY"
              :width="itemWidth"
              :height="itemHeight"
              :fill="item.isNew ? '#22c55e' : '#4ade80'"
              stroke="#15803d"
              stroke-width="2"
              rx="4"
              class="transition-all duration-300"
              :style="{ opacity: item.isRemoving ? 0 : 1 }"
            />
            <text
              :x="getItemX(index) + itemWidth / 2"
              :y="itemY + itemHeight / 2"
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
          
          <!-- 箭头指示 -->
          <defs>
            <marker id="arrowhead" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
              <polygon points="0 0, 10 3.5, 0 7" fill="#94a3b8" />
            </marker>
          </defs>
          
          <!-- 空队列提示 -->
          <text 
            v-if="queue.length === 0" 
            :x="svgWidth / 2" 
            :y="svgHeight / 2" 
            text-anchor="middle" 
            dominant-baseline="middle"
            fill="#94a3b8"
            font-size="16"
          >
            队列为空，请输入元素入队
          </text>
        </svg>
        <div class="flex justify-center items-center gap-2 mt-3 text-sm text-slate-500">
          <svg width="20" height="20" viewBox="0 0 20 20">
            <path d="M5 10 L15 10" stroke="#94a3b8" stroke-width="2" marker-end="url(#arrowhead-inline)" />
            <defs>
              <marker id="arrowhead-inline" markerWidth="8" markerHeight="6" refX="7" refY="3" orient="auto">
                <polygon points="0 0, 8 3, 0 6" fill="#94a3b8" />
              </marker>
            </defs>
          </svg>
          <span>出队方向 (Dequeue)</span>
          <span class="mx-2">|</span>
          <span>入队方向 (Enqueue)</span>
          <svg width="20" height="20" viewBox="0 0 20 20">
            <path d="M15 10 L5 10" stroke="#94a3b8" stroke-width="2" marker-end="url(#arrowhead-left)" />
            <defs>
              <marker id="arrowhead-left" markerWidth="8" markerHeight="6" refX="1" refY="3" orient="auto">
                <polygon points="8 0, 0 3, 8 6" fill="#94a3b8" />
              </marker>
            </defs>
          </svg>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, nextTick } from 'vue'
import * as d3 from 'd3'

const inputValue = ref('')
const queue = ref([])
const svgRef = ref(null)
let itemId = 0

// SVG 尺寸配置
const svgWidth = 600
const svgHeight = 200
const containerX = 50
const containerY = 50
const containerWidth = 500
const containerHeight = 100
const itemY = 65
const itemWidth = 60
const itemHeight = 70
const itemGap = 10
const maxItems = Math.floor((containerWidth - 20) / (itemWidth + itemGap))

// 计算每个元素的X位置（从左往右排列）
const getItemX = (index) => {
  return containerX + 10 + index * (itemWidth + itemGap)
}

// 入队操作
const enqueue = () => {
  if (!inputValue.value.trim()) return
  if (queue.value.length >= maxItems) {
    alert('队列已满！')
    return
  }
  
  const newItem = {
    id: itemId++,
    value: inputValue.value.trim(),
    isNew: true,
    isRemoving: false
  }
  
  queue.value.push(newItem)
  inputValue.value = ''
  
  // 动画效果：新元素从右侧滑入
  nextTick(() => {
    if (svgRef.value) {
      const svg = d3.select(svgRef.value)
      const items = svg.selectAll('g')
      const lastItem = d3.select(items.nodes()[items.size() - 1])
      
      // 先设置初始位置（在容器外右侧）
      lastItem.select('rect')
        .attr('x', containerX + containerWidth + 20)
        .attr('fill', '#22c55e')
        .transition()
        .duration(500)
        .ease(d3.easeBackOut)
        .attr('x', getItemX(queue.value.length - 1))
        .attr('fill', '#4ade80')
      
      lastItem.select('text')
        .attr('x', containerX + containerWidth + 20 + itemWidth / 2)
        .transition()
        .duration(500)
        .ease(d3.easeBackOut)
        .attr('x', getItemX(queue.value.length - 1) + itemWidth / 2)
    }
    
    setTimeout(() => {
      newItem.isNew = false
    }, 500)
  })
}

// 出队操作
const dequeue = () => {
  if (queue.value.length === 0) return
  
  const dequeuedItem = queue.value[0]
  dequeuedItem.isRemoving = true
  
  // 动画效果：元素从左侧滑出
  if (svgRef.value) {
    const svg = d3.select(svgRef.value)
    const items = svg.selectAll('g')
    const firstItem = d3.select(items.nodes()[0])
    
    firstItem.select('rect')
      .transition()
      .duration(300)
      .ease(d3.easeBackIn)
      .attr('x', -itemWidth - 20)
      .attr('opacity', 0)
    
    firstItem.select('text')
      .transition()
      .duration(300)
      .ease(d3.easeBackIn)
      .attr('x', -itemWidth / 2 - 20)
      .attr('opacity', 0)
    
    // 剩余元素向左移动
    setTimeout(() => {
      const remainingItems = svg.selectAll('g').filter((d, i) => i > 0)
      remainingItems.each(function(d, i) {
        const item = d3.select(this)
        item.select('rect')
          .transition()
          .duration(300)
          .ease(d3.easeQuadInOut)
          .attr('x', getItemX(i))
        
        item.select('text')
          .transition()
          .duration(300)
          .ease(d3.easeQuadInOut)
          .attr('x', getItemX(i) + itemWidth / 2)
      })
    }, 100)
  }
  
  // 动画完成后移除元素
  setTimeout(() => {
    queue.value.shift()
  }, 400)
}

// 清空队列
const clear = () => {
  queue.value = []
}
</script>

<style scoped>
.transition-all {
  transition: all 0.3s ease;
}
</style>
