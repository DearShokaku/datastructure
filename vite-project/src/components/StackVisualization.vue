<template>
  <div class="bg-gradient-to-br from-slate-50 to-slate-100 rounded-2xl shadow-xl overflow-hidden">
    <!-- 标题栏 -->
    <div class="bg-gradient-to-r from-blue-500 to-blue-600 px-6 py-4">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 bg-white/20 rounded-xl flex items-center justify-center">
          <span class="text-2xl">📚</span>
        </div>
        <div>
          <h2 class="text-xl font-bold text-white">栈 (Stack)</h2>
          <p class="text-blue-100 text-sm">后进先出 (Last In First Out)</p>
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
                <span class="w-6 h-6 bg-blue-100 rounded-lg flex items-center justify-center text-blue-600 text-xs font-bold">1</span>
                输入元素值
              </label>
              <div class="relative">
                <input 
                  v-model="inputValue" 
                  @keyup.enter="push"
                  type="text" 
                  class="w-full px-4 py-3 pl-10 border-2 border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none transition-all text-slate-700 placeholder-slate-400"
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
                <span class="w-6 h-6 bg-blue-100 rounded-lg flex items-center justify-center text-blue-600 text-xs font-bold">2</span>
                执行操作
              </label>
              
              <button 
                @click="push"
                class="w-full group relative px-4 py-3.5 bg-gradient-to-r from-blue-500 to-blue-600 text-white rounded-xl hover:from-blue-600 hover:to-blue-700 transition-all duration-300 font-semibold shadow-lg shadow-blue-500/30 hover:shadow-xl hover:shadow-blue-500/40 transform hover:-translate-y-0.5"
              >
                <div class="flex items-center justify-center gap-2">
                  <svg class="w-5 h-5 group-hover:scale-110 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                  </svg>
                  入栈 (Push)
                </div>
              </button>
              
              <button 
                @click="pop"
                :disabled="stack.length === 0"
                class="w-full group relative px-4 py-3.5 bg-gradient-to-r from-rose-500 to-rose-600 text-white rounded-xl hover:from-rose-600 hover:to-rose-700 transition-all duration-300 font-semibold shadow-lg shadow-rose-500/30 hover:shadow-xl hover:shadow-rose-500/40 transform hover:-translate-y-0.5 disabled:opacity-50 disabled:cursor-not-allowed disabled:hover:translate-y-0 disabled:hover:shadow-lg"
              >
                <div class="flex items-center justify-center gap-2">
                  <svg class="w-5 h-5 group-hover:scale-110 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 13l-4 4-4-4" />
                  </svg>
                  出栈 (Pop)
                </div>
              </button>
              
              <button 
                @click="clear"
                :disabled="stack.length === 0"
                class="w-full group relative px-4 py-3.5 bg-gradient-to-r from-slate-500 to-slate-600 text-white rounded-xl hover:from-slate-600 hover:to-slate-700 transition-all duration-300 font-semibold shadow-lg shadow-slate-500/20 hover:shadow-xl hover:shadow-slate-500/30 transform hover:-translate-y-0.5 disabled:opacity-50 disabled:cursor-not-allowed disabled:hover:translate-y-0 disabled:hover:shadow-lg"
              >
                <div class="flex items-center justify-center gap-2">
                  <svg class="w-5 h-5 group-hover:scale-110 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
                  </svg>
                  清空栈 (Clear)
                </div>
              </button>
            </div>

            <!-- 状态信息 -->
            <div class="pt-4 border-t-2 border-dashed border-slate-200">
              <h3 class="text-sm font-semibold text-slate-700 mb-3 flex items-center gap-2">
                <span class="w-6 h-6 bg-blue-100 rounded-lg flex items-center justify-center text-blue-600 text-xs font-bold">3</span>
                实时状态
              </h3>
              
              <div class="grid grid-cols-2 gap-3">
                <div class="bg-gradient-to-br from-blue-50 to-blue-100 rounded-xl p-4 text-center">
                  <div class="text-3xl font-bold text-blue-600">{{ stack.length }}</div>
                  <div class="text-xs font-medium text-blue-500 mt-1">栈大小</div>
                </div>
                
                <div class="bg-gradient-to-br from-green-50 to-green-100 rounded-xl p-4 text-center">
                  <div v-if="stack.length > 0" class="text-3xl font-bold text-green-600 truncate">
                    {{ stack[stack.length - 1].value }}
                  </div>
                  <div v-else class="text-2xl font-bold text-green-400">-</div>
                  <div class="text-xs font-medium text-green-500 mt-1">栈顶元素</div>
                </div>
              </div>

              <div v-if="stack.length > 0" class="mt-3 bg-slate-50 rounded-xl p-3">
                <div class="text-xs font-medium text-slate-500 mb-1">当前栈内容 (从顶到底):</div>
                <div class="flex flex-wrap gap-1.5">
                  <span 
                    v-for="(item, index) in [...stack].reverse()" 
                    :key="item.id"
                    :class="[
                      'px-2 py-1 rounded-lg text-xs font-semibold',
                      index === 0 ? 'bg-blue-500 text-white' : 'bg-slate-200 text-slate-600'
                    ]"
                  >
                    {{ item.value }}
                  </span>
                </div>
              </div>
            </div>
          </div>

          <!-- 说明卡片 -->
          <div class="mt-4 bg-gradient-to-br from-amber-50 to-orange-50 border border-amber-200 rounded-xl p-4">
            <div class="flex items-start gap-3">
              <div class="w-8 h-8 bg-amber-200 rounded-lg flex items-center justify-center flex-shrink-0">
                <span class="text-lg">💡</span>
              </div>
              <div>
                <h4 class="font-semibold text-amber-800 text-sm">栈的特点</h4>
                <p class="text-xs text-amber-700 mt-1 leading-relaxed">
                  栈就像一叠盘子，只能从顶部添加或移除元素。<br/>
                  常用于：函数调用栈、撤销操作、浏览器历史记录
                </p>
              </div>
            </div>
          </div>
        </div>

        <!-- 可视化区域 -->
        <div class="flex-1 flex flex-col items-center">
          <!-- 栈顶标签 -->
          <div class="flex items-center gap-2 mb-3">
            <div class="w-3 h-3 bg-blue-500 rounded-full animate-pulse"></div>
            <span class="text-sm font-semibold text-blue-600">栈顶 (Top)</span>
            <svg class="w-4 h-4 text-blue-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3" />
            </svg>
          </div>

          <!-- SVG 容器 -->
          <div class="relative bg-white rounded-2xl shadow-lg p-6 border-2 border-slate-200">
            <svg 
              :width="svgWidth" 
              :height="svgHeight" 
              class="bg-gradient-to-b from-slate-50 to-white rounded-xl"
            >
              <!-- 定义渐变和滤镜 -->
              <defs>
                <linearGradient id="stackBorder" x1="0%" y1="0%" x2="100%" y2="0%">
                  <stop offset="0%" style="stop-color:#94a3b8;stop-opacity:0.5" />
                  <stop offset="50%" style="stop-color:#64748b;stop-opacity:1" />
                  <stop offset="100%" style="stop-color:#94a3b8;stop-opacity:0.5" />
                </linearGradient>
                <filter id="itemShadow" x="-20%" y="-20%" width="140%" height="140%">
                  <feDropShadow dx="0" dy="2" stdDeviation="2" flood-color="#000" flood-opacity="0.1"/>
                </filter>
              </defs>

              <!-- 栈容器 -->
              <rect 
                :x="containerX" 
                :y="containerY" 
                :width="containerWidth" 
                :height="containerHeight" 
                fill="rgba(248, 250, 252, 0.5)" 
                stroke="url(#stackBorder)" 
                stroke-width="4"
                rx="12"
              />
              
              <!-- 容器装饰线 -->
              <line 
                :x1="containerX + 8" 
                :y1="containerY + 8" 
                :x2="containerX + containerWidth - 8" 
                :y2="containerY + 8"
                stroke="#e2e8f0"
                stroke-width="2"
                stroke-linecap="round"
              />
              <line 
                :x1="containerX + 8" 
                :y1="containerY + containerHeight - 8" 
                :x2="containerX + containerWidth - 8" 
                :y2="containerY + containerHeight - 8"
                stroke="#e2e8f0"
                stroke-width="2"
                stroke-linecap="round"
              />

              <!-- 栈元素 - 使用 TransitionGroup 管理 -->
              <TransitionGroup 
                tag="g"
                enter-active-class="stack-enter-active"
                leave-active-class="stack-leave-active"
                move-class="stack-move"
              >
                <g 
                  v-for="(item, index) in displayStack" 
                  :key="item.id"
                  :transform="`translate(0, ${getItemTransformY(index)})`"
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
                    filter="url(#itemShadow)"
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
                    :fill="index === stack.length - 1 ? 'white' : '#1e40af'"
                    font-size="18"
                    font-weight="bold"
                  >
                    {{ item.value }}
                  </text>
                  
                  <!-- 索引标签 -->
                  <text
                    :x="itemX - 15"
                    :y="itemY + itemHeight / 2"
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

              <!-- 空栈提示 -->
              <g v-if="stack.length === 0" class="empty-hint">
                <circle 
                  :cx="svgWidth / 2" 
                  :cy="svgHeight / 2 - 20" 
                  r="35" 
                  fill="rgba(148, 163, 184, 0.1)"
                />
                <text 
                  :x="svgWidth / 2" 
                  :y="svgHeight / 2 - 10" 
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
                  栈为空，请输入元素入栈
                </text>
                <text 
                  :x="svgWidth / 2" 
                  :y="svgHeight / 2 + 58" 
                  text-anchor="middle" 
                  dominant-baseline="middle"
                  fill="#94a3b8"
                  font-size="13"
                >
                  点击左侧"入栈"按钮开始演示
                </text>
              </g>
            </svg>
          </div>

          <!-- 栈底标签 -->
          <div class="flex items-center gap-2 mt-3">
            <svg class="w-4 h-4 text-slate-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 10l-7 7m0 0l-7-7m7 7V3" />
            </svg>
            <span class="text-sm font-medium text-slate-500">栈底 (Bottom)</span>
            <div class="w-3 h-3 bg-slate-300 rounded-full"></div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const inputValue = ref('')
const stack = ref([])
let itemId = 0

// SVG 尺寸配置
const svgWidth = 360
const svgHeight = 520
const containerX = 60
const containerY = 30
const containerWidth = 240
const containerHeight = 460
const itemX = 80
const itemY = 0
const itemWidth = 200
const itemHeight = 55
const itemGap = 8
const maxItems = Math.floor((containerHeight - 40) / (itemHeight + itemGap))

// 用于显示的栈（保持顺序）
const displayStack = computed(() => [...stack.value])

// 计算元素的Y位置（从底往上排列）
const getItemTransformY = (index) => {
  const reversedIndex = stack.value.length - 1 - index
  return containerY + containerHeight - itemHeight - 20 - reversedIndex * (itemHeight + itemGap)
}

// 获取元素填充色
const getItemFill = (item, index) => {
  if (item.isNew) return 'url(#newItemGradient)'
  if (index === stack.value.length - 1) return '#3b82f6'
  return '#dbeafe'
}

// 获取元素描边色
const getItemStroke = (item, index) => {
  if (item.isNew) return '#1d4ed8'
  if (index === stack.value.length - 1) return '#1d4ed8'
  return '#93c5fd'
}

// 入栈操作
const push = () => {
  if (!inputValue.value.trim()) return
  if (stack.value.length >= maxItems) {
    alert('栈已满！最多可容纳 ' + maxItems + ' 个元素')
    return
  }
  
  const newItem = {
    id: itemId++,
    value: inputValue.value.trim(),
    isNew: true
  }
  
  stack.value.push(newItem)
  inputValue.value = ''
  
  // 1秒后移除新标记
  setTimeout(() => {
    newItem.isNew = false
  }, 1000)
}

// 出栈操作
const pop = () => {
  if (stack.value.length === 0) return
  stack.value.pop()
}

// 清空栈
const clear = () => {
  stack.value = []
}
</script>

<style scoped>
/* 栈元素动画 */
.stack-enter-active {
  transition: all 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.stack-leave-active {
  transition: all 0.3s ease-in;
}

.stack-move {
  transition: transform 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.stack-enter-active g rect,
.stack-enter-active g text {
  animation: stackEnter 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.stack-leave-active g rect,
.stack-leave-active g text {
  animation: stackLeave 0.3s ease-in forwards;
}

@keyframes stackEnter {
  from {
    transform: translateY(-80px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

@keyframes stackLeave {
  from {
    opacity: 1;
  }
  to {
    transform: translateY(-80px);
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
