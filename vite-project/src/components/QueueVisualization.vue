<template>
  <div class="bg-gradient-to-br from-slate-50 to-slate-100 rounded-2xl shadow-xl overflow-hidden">
    <!-- 标题栏 -->
    <div class="bg-gradient-to-r from-emerald-500 to-green-600 px-6 py-4">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 bg-white/20 rounded-xl flex items-center justify-center">
          <span class="text-2xl">📋</span>
        </div>
        <div>
          <h2 class="text-xl font-bold text-white">队列 (Queue)</h2>
          <p class="text-green-100 text-sm">先进先出 (First In First Out)</p>
        </div>
      </div>
    </div>

    <div class="p-6">
      <div class="flex flex-col lg:flex-row gap-8">
        <!-- 控制面板 -->
        <div class="w-full lg:w-72 flex-shrink-0">
          <div class="bg-white rounded-xl shadow-md p-5 space-y-5">
            <!-- 输入区域 -->
            <div>
              <label class="block text-sm font-semibold text-slate-700 mb-2 flex items-center gap-2">
                <span class="w-6 h-6 bg-green-100 rounded-lg flex items-center justify-center text-green-600 text-xs font-bold">1</span>
                输入元素值
              </label>
              <div class="relative">
                <input 
                  v-model="inputValue" 
                  @keyup.enter="enqueue"
                  type="text" 
                  class="w-full px-4 py-3 pl-10 border-2 border-slate-200 rounded-xl focus:ring-2 focus:ring-green-500 focus:border-green-500 outline-none transition-all text-slate-700 placeholder-slate-400"
                  placeholder="例如: 10, A, Test..."
                />
                <span class="absolute left-3 top-1/2 -translate-y-1/2 text-slate-400">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15.232 5.232l3.536 3.536m-2.036-5.036a2.5 2.5 0 113.536 3.536L6.5 21.036H3v-3.572L16.732 3.732z" />
                  </svg>
                </span>
              </div>
            </div>

            <!-- 操作按钮组 -->
            <div class="space-y-3">
              <label class="block text-sm font-semibold text-slate-700 mb-2 flex items-center gap-2">
                <span class="w-6 h-6 bg-green-100 rounded-lg flex items-center justify-center text-green-600 text-xs font-bold">2</span>
                执行操作
              </label>
              
              <button 
                @click="enqueue"
                class="w-full group relative px-4 py-3.5 bg-gradient-to-r from-emerald-500 to-green-600 text-white rounded-xl hover:from-emerald-600 hover:to-green-700 transition-all duration-300 font-semibold shadow-lg shadow-emerald-500/30 hover:shadow-xl hover:shadow-emerald-500/40 transform hover:-translate-y-0.5"
              >
                <div class="flex items-center justify-center gap-2">
                  <svg class="w-5 h-5 group-hover:scale-110 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6v6m0 0v6m0-6h6m-6 0H6" />
                  </svg>
                  入队 (Enqueue)
                </div>
              </button>
              
              <button 
                @click="dequeue"
                :disabled="queue.length === 0"
                class="w-full group relative px-4 py-3.5 bg-gradient-to-r from-orange-500 to-amber-600 text-white rounded-xl hover:from-orange-600 hover:to-amber-700 transition-all duration-300 font-semibold shadow-lg shadow-orange-500/30 hover:shadow-xl hover:shadow-orange-500/40 transform hover:-translate-y-0.5 disabled:opacity-50 disabled:cursor-not-allowed disabled:hover:translate-y-0 disabled:hover:shadow-lg"
              >
                <div class="flex items-center justify-center gap-2">
                  <svg class="w-5 h-5 group-hover:scale-110 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20 12H4" />
                  </svg>
                  出队 (Dequeue)
                </div>
              </button>
              
              <button 
                @click="clear"
                :disabled="queue.length === 0"
                class="w-full group relative px-4 py-3.5 bg-gradient-to-r from-slate-500 to-slate-600 text-white rounded-xl hover:from-slate-600 hover:to-slate-700 transition-all duration-300 font-semibold shadow-lg shadow-slate-500/20 hover:shadow-xl hover:shadow-slate-500/30 transform hover:-translate-y-0.5 disabled:opacity-50 disabled:cursor-not-allowed disabled:hover:translate-y-0 disabled:hover:shadow-lg"
              >
                <div class="flex items-center justify-center gap-2">
                  <svg class="w-5 h-5 group-hover:scale-110 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
                  </svg>
                  清空队列 (Clear)
                </div>
              </button>
            </div>

            <!-- 状态信息 -->
            <div class="pt-4 border-t-2 border-dashed border-slate-200">
              <h3 class="text-sm font-semibold text-slate-700 mb-3 flex items-center gap-2">
                <span class="w-6 h-6 bg-green-100 rounded-lg flex items-center justify-center text-green-600 text-xs font-bold">3</span>
                实时状态
              </h3>
              
              <div class="grid grid-cols-3 gap-2">
                <div class="bg-gradient-to-br from-green-50 to-emerald-100 rounded-xl p-3 text-center">
                  <div class="text-2xl font-bold text-green-600">{{ queue.length }}</div>
                  <div class="text-xs font-medium text-green-500 mt-1">队列大小</div>
                </div>
                
                <div class="bg-gradient-to-br from-orange-50 to-amber-100 rounded-xl p-3 text-center">
                  <div v-if="queue.length > 0" class="text-2xl font-bold text-orange-600 truncate">
                    {{ queue[0].value }}
                  </div>
                  <div v-else class="text-xl font-bold text-orange-400">-</div>
                  <div class="text-xs font-medium text-orange-500 mt-1">队头</div>
                </div>
                
                <div class="bg-gradient-to-br from-blue-50 to-sky-100 rounded-xl p-3 text-center">
                  <div v-if="queue.length > 0" class="text-2xl font-bold text-blue-600 truncate">
                    {{ queue[queue.length - 1].value }}
                  </div>
                  <div v-else class="text-xl font-bold text-blue-400">-</div>
                  <div class="text-xs font-medium text-blue-500 mt-1">队尾</div>
                </div>
              </div>

              <div v-if="queue.length > 0" class="mt-3 bg-slate-50 rounded-xl p-3">
                <div class="text-xs font-medium text-slate-500 mb-1">当前队列内容:</div>
                <div class="flex flex-wrap gap-1.5 items-center">
                  <span 
                    v-for="(item, index) in queue" 
                    :key="item.id"
                    :class="[
                      'px-2 py-1 rounded-lg text-xs font-semibold',
                      index === 0 ? 'bg-orange-500 text-white' : 
                      index === queue.length - 1 ? 'bg-blue-500 text-white' : 
                      'bg-slate-200 text-slate-600'
                    ]"
                  >
                    {{ item.value }}
                  </span>
                </div>
                <div class="flex justify-between mt-2 text-xs">
                  <span class="text-orange-500 font-medium">← 队头 (先出)</span>
                  <span class="text-blue-500 font-medium">队尾 (后入) →</span>
                </div>
              </div>
            </div>
          </div>

          <!-- 说明卡片 -->
          <div class="mt-4 bg-gradient-to-br from-emerald-50 to-teal-50 border border-emerald-200 rounded-xl p-4">
            <div class="flex items-start gap-3">
              <div class="w-8 h-8 bg-emerald-200 rounded-lg flex items-center justify-center flex-shrink-0">
                <span class="text-lg">💡</span>
              </div>
              <div>
                <h4 class="font-semibold text-emerald-800 text-sm">队列的特点</h4>
                <p class="text-xs text-emerald-700 mt-1 leading-relaxed">
                  队列就像排队买东西，先来先服务。<br/>
                  常用于：消息队列、任务调度、打印队列
                </p>
              </div>
            </div>
          </div>
        </div>

        <!-- 可视化区域 -->
        <div class="flex-1 flex flex-col items-center justify-center">
          <!-- 方向指示器 -->
          <div class="flex items-center justify-between w-full max-w-2xl mb-4 px-4">
            <div class="flex items-center gap-2">
              <div class="w-3 h-3 bg-orange-500 rounded-full animate-pulse"></div>
              <span class="text-sm font-semibold text-orange-600">队头 (Front)</span>
              <div class="flex items-center gap-1 ml-2">
                <svg class="w-4 h-4 text-orange-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18" />
                </svg>
                <span class="text-xs text-orange-400">出队方向</span>
              </div>
            </div>
            <div class="flex items-center gap-2">
              <div class="flex items-center gap-1 mr-2">
                <span class="text-xs text-blue-400">入队方向</span>
                <svg class="w-4 h-4 text-blue-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3" />
                </svg>
              </div>
              <span class="text-sm font-semibold text-blue-600">队尾 (Rear)</span>
              <div class="w-3 h-3 bg-blue-500 rounded-full animate-pulse"></div>
            </div>
          </div>

          <!-- SVG 容器 -->
          <div class="relative bg-white rounded-2xl shadow-lg p-6 border-2 border-slate-200 overflow-x-auto">
            <svg 
              :width="svgWidth" 
              :height="svgHeight" 
              class="bg-gradient-to-r from-slate-50 to-white rounded-xl"
              :style="{ 'min-width': '500px' }"
            >
              <!-- 定义渐变和滤镜 -->
              <defs>
                <linearGradient id="queueBorder" x1="0%" y1="0%" x2="0%" y2="100%">
                  <stop offset="0%" style="stop-color:#94a3b8;stop-opacity:0.5" />
                  <stop offset="50%" style="stop-color:#64748b;stop-opacity:1" />
                  <stop offset="100%" style="stop-color:#94a3b8;stop-opacity:0.5" />
                </linearGradient>
                <filter id="queueItemShadow" x="-20%" y="-20%" width="140%" height="140%">
                  <feDropShadow dx="0" dy="2" stdDeviation="2" flood-color="#000" flood-opacity="0.1"/>
                </filter>
              </defs>

              <!-- 队列容器 -->
              <rect 
                :x="containerX" 
                :y="containerY" 
                :width="containerWidth" 
                :height="containerHeight" 
                fill="rgba(248, 250, 252, 0.5)" 
                stroke="url(#queueBorder)" 
                stroke-width="4"
                rx="12"
              />
              
              <!-- 容器装饰线 -->
              <line 
                :x1="containerX + 8" 
                :y1="containerY + 8" 
                :x2="containerX + 8" 
                :y2="containerY + containerHeight - 8"
                stroke="#e2e8f0"
                stroke-width="2"
                stroke-linecap="round"
              />
              <line 
                :x1="containerX + containerWidth - 8" 
                :y1="containerY + 8" 
                :x2="containerX + containerWidth - 8" 
                :y2="containerY + containerHeight - 8"
                stroke="#e2e8f0"
                stroke-width="2"
                stroke-linecap="round"
              />

              <!-- 队列元素 - 使用 TransitionGroup 管理 -->
              <TransitionGroup 
                tag="g"
                enter-active-class="queue-enter-active"
                leave-active-class="queue-leave-active"
                move-class="queue-move"
              >
                <g 
                  v-for="(item, index) in queue" 
                  :key="item.id"
                  :transform="`translate(${getItemTransformX(index)}, 0)`"
                >
                  <!-- 元素矩形 -->
                  <rect
                    :x="itemX"
                    :y="itemY"
                    :width="itemWidth"
                    :height="itemHeight"
                    :fill="getItemFill(item, index)"
                    :stroke="getItemStroke(item, index)"
                    stroke-width="3"
                    rx="8"
                    filter="url(#queueItemShadow)"
                  />
                  
                  <!-- 高光效果 -->
                  <rect
                    :x="itemX + 4"
                    :y="itemY + 4"
                    :width="itemWidth - 8"
                    :height="12"
                    fill="rgba(255,255,255,0.3)"
                    rx="4"
                  />
                  
                  <!-- 元素文本 -->
                  <text
                    :x="itemX + itemWidth / 2"
                    :y="itemY + itemHeight / 2"
                    text-anchor="middle"
                    dominant-baseline="middle"
                    :fill="index === queue.length - 1 ? 'white' : '#065f46'"
                    font-size="18"
                    font-weight="bold"
                  >
                    {{ item.value }}
                  </text>
                  
                  <!-- 索引标签 -->
                  <text
                    :x="itemX + itemWidth / 2"
                    :y="itemY + itemHeight + 18"
                    text-anchor="middle"
                    dominant-baseline="middle"
                    fill="#94a3b8"
                    font-size="11"
                    font-weight="500"
                  >
                    [{{ index }}]
                  </text>
                </g>
              </TransitionGroup>

              <!-- 空队列提示 -->
              <g v-if="queue.length === 0" class="empty-hint">
                <circle 
                  :cx="svgWidth / 2" 
                  :cy="svgHeight / 2 - 15" 
                  r="35" 
                  fill="rgba(148, 163, 184, 0.1)"
                />
                <text 
                  :x="svgWidth / 2" 
                  :y="svgHeight / 2 - 5" 
                  text-anchor="middle" 
                  dominant-baseline="middle"
                  fill="#94a3b8"
                  font-size="36"
                >
                  📭
                </text>
                <text 
                  :x="svgWidth / 2" 
                  :y="svgHeight / 2 + 35" 
                  text-anchor="middle" 
                  dominant-baseline="middle"
                  fill="#64748b"
                  font-size="16"
                  font-weight="500"
                >
                  队列为空，请输入元素入队
                </text>
                <text 
                  :x="svgWidth / 2" 
                  :y="svgHeight / 2 + 58" 
                  text-anchor="middle" 
                  dominant-baseline="middle"
                  fill="#94a3b8"
                  font-size="13"
                >
                  点击左侧"入队"按钮开始演示
                </text>
              </g>
            </svg>
          </div>

          <!-- 底部说明 -->
          <div class="flex items-center justify-center gap-6 mt-4">
            <div class="flex items-center gap-2">
              <div class="w-4 h-4 bg-orange-500 rounded"></div>
              <span class="text-xs text-slate-500">队头元素 (即将出队)</span>
            </div>
            <div class="flex items-center gap-2">
              <div class="w-4 h-4 bg-emerald-500 rounded"></div>
              <span class="text-xs text-slate-500">普通元素</span>
            </div>
            <div class="flex items-center gap-2">
              <div class="w-4 h-4 bg-blue-500 rounded"></div>
              <span class="text-xs text-slate-500">队尾元素 (刚入队)</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const inputValue = ref('')
const queue = ref([])
let itemId = 0

// SVG 尺寸配置
const svgWidth = 650
const svgHeight = 220
const containerX = 40
const containerY = 40
const containerWidth = 570
const containerHeight = 120
const itemX = 0
const itemY = 55
const itemWidth = 70
const itemHeight = 90
const itemGap = 12
const maxItems = Math.floor((containerWidth - 40) / (itemWidth + itemGap))

// 用于显示的队列
const displayQueue = computed(() => [...queue.value])

// 计算元素的X位置（从左往右排列）
const getItemTransformX = (index) => {
  return containerX + 20 + index * (itemWidth + itemGap)
}

// 获取元素填充色
const getItemFill = (item, index) => {
  if (index === 0) return '#f97316'
  if (index === queue.value.length - 1) return '#10b981'
  return '#d1fae5'
}

// 获取元素描边色
const getItemStroke = (item, index) => {
  if (index === 0) return '#ea580c'
  if (index === queue.value.length - 1) return '#059669'
  return '#6ee7b7'
}

// 入队操作
const enqueue = () => {
  if (!inputValue.value.trim()) return
  if (queue.value.length >= maxItems) {
    alert('队列已满！最多可容纳 ' + maxItems + ' 个元素')
    return
  }
  
  const newItem = {
    id: itemId++,
    value: inputValue.value.trim(),
    isNew: true
  }
  
  queue.value.push(newItem)
  inputValue.value = ''
  
  // 1秒后移除新标记
  setTimeout(() => {
    newItem.isNew = false
  }, 1000)
}

// 出队操作
const dequeue = () => {
  if (queue.value.length === 0) return
  queue.value.shift()
}

// 清空队列
const clear = () => {
  queue.value = []
}
</script>

<style scoped>
/* 队列元素动画 */
.queue-enter-active {
  transition: all 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.queue-leave-active {
  transition: all 0.3s ease-in;
}

.queue-move {
  transition: transform 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.queue-enter-active g rect,
.queue-enter-active g text {
  animation: queueEnter 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.queue-leave-active g rect,
.queue-leave-active g text {
  animation: queueLeave 0.3s ease-in forwards;
}

@keyframes queueEnter {
  from {
    transform: translateX(80px);
    opacity: 0;
  }
  to {
    transform: translateX(0);
    opacity: 1;
  }
}

@keyframes queueLeave {
  from {
    opacity: 1;
  }
  to {
    transform: translateX(-80px);
    opacity: 0;
  }
}

/* 空提示的淡入淡出 */
.empty-hint {
  animation: fadeIn 0.5s ease-out;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}
</style>
