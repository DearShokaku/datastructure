<script setup>
import { ref } from 'vue'
import StackVisualization from './components/StackVisualization.vue'
import QueueVisualization from './components/QueueVisualization.vue'
import TreeVisualization from './components/TreeVisualization.vue'

const activeTab = ref('stack')

const tabs = [
  { id: 'stack', label: '栈', icon: '📚', color: 'blue' },
  { id: 'queue', label: '队列', icon: '📋', color: 'emerald' },
  { id: 'tree', label: '树', icon: '🌳', color: 'purple' }
]

const getTabColorClass = (color, isActive) => {
  if (!isActive) return ''
  const colorMap = {
    blue: 'bg-blue-600 text-white shadow-blue-200',
    emerald: 'bg-emerald-600 text-white shadow-emerald-200',
    purple: 'bg-purple-600 text-white shadow-purple-200'
  }
  return colorMap[color] || colorMap.blue
}

const getTabHoverClass = (color) => {
  const colorMap = {
    blue: 'hover:bg-blue-50',
    emerald: 'hover:bg-emerald-50',
    purple: 'hover:bg-purple-50'
  }
  return colorMap[color] || colorMap.blue
}
</script>

<template>
  <div class="min-h-screen bg-slate-50">
    <header class="bg-white border-b border-slate-200 sticky top-0 z-50">
      <div class="max-w-6xl mx-auto px-6 py-5">
        <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
          <div>
            <h1 class="text-2xl font-bold text-slate-800">
              数据结构动态演示工具
            </h1>
            <p class="text-sm text-slate-500 mt-1">
              Vue 3 + D3.js 可视化学习平台
            </p>
          </div>
          <div class="flex items-center gap-2 bg-slate-100 rounded-xl p-1">
            <button
              v-for="tab in tabs"
              :key="tab.id"
              @click="activeTab = tab.id"
              :class="[
                'flex items-center gap-2 px-4 py-2.5 rounded-lg text-sm font-medium transition-all duration-200',
                activeTab === tab.id 
                  ? getTabColorClass(tab.color, true) + ' shadow-lg'
                  : 'text-slate-600 hover:text-slate-800 ' + getTabHoverClass(tab.color)
              ]"
            >
              <span>{{ tab.icon }}</span>
              <span>{{ tab.label }}</span>
            </button>
          </div>
        </div>
      </div>
    </header>

    <main class="max-w-6xl mx-auto px-6 py-8">
      <Transition name="tab" mode="out-in">
        <StackVisualization v-if="activeTab === 'stack'" key="stack" />
        <QueueVisualization v-else-if="activeTab === 'queue'" key="queue" />
        <TreeVisualization v-else-if="activeTab === 'tree'" key="tree" />
      </Transition>

      <div class="mt-10 grid grid-cols-1 md:grid-cols-3 gap-6">
        <div class="bg-white rounded-xl border border-slate-200 p-5 hover:shadow-md transition-shadow">
          <div class="flex items-center gap-3 mb-4">
            <div class="w-10 h-10 bg-blue-100 rounded-lg flex items-center justify-center">
              <span>📚</span>
            </div>
            <div>
              <h3 class="font-semibold text-slate-800">栈 (Stack)</h3>
              <p class="text-xs text-blue-600 font-medium">后进先出 (LIFO)</p>
            </div>
          </div>
          <p class="text-sm text-slate-600 leading-relaxed">
            就像堆叠的盘子，只能从顶部添加或移除元素。常用于函数调用栈、撤销操作、浏览器历史记录。
          </p>
          <div class="mt-4 flex gap-2">
            <span class="text-xs bg-blue-50 text-blue-700 px-2.5 py-1 rounded-md">Push 入栈</span>
            <span class="text-xs bg-rose-50 text-rose-700 px-2.5 py-1 rounded-md">Pop 出栈</span>
          </div>
        </div>

        <div class="bg-white rounded-xl border border-slate-200 p-5 hover:shadow-md transition-shadow">
          <div class="flex items-center gap-3 mb-4">
            <div class="w-10 h-10 bg-emerald-100 rounded-lg flex items-center justify-center">
              <span>📋</span>
            </div>
            <div>
              <h3 class="font-semibold text-slate-800">队列 (Queue)</h3>
              <p class="text-xs text-emerald-600 font-medium">先进先出 (FIFO)</p>
            </div>
          </div>
          <p class="text-sm text-slate-600 leading-relaxed">
            就像排队等候，先来先服务。常用于消息队列、任务调度、打印队列等场景。
          </p>
          <div class="mt-4 flex gap-2">
            <span class="text-xs bg-emerald-50 text-emerald-700 px-2.5 py-1 rounded-md">Enqueue 入队</span>
            <span class="text-xs bg-rose-50 text-rose-700 px-2.5 py-1 rounded-md">Dequeue 出队</span>
          </div>
        </div>

        <div class="bg-white rounded-xl border border-slate-200 p-5 hover:shadow-md transition-shadow">
          <div class="flex items-center gap-3 mb-4">
            <div class="w-10 h-10 bg-purple-100 rounded-lg flex items-center justify-center">
              <span>🌳</span>
            </div>
            <div>
              <h3 class="font-semibold text-slate-800">二叉搜索树</h3>
              <p class="text-xs text-purple-600 font-medium">有序树结构 (BST)</p>
            </div>
          </div>
          <p class="text-sm text-slate-600 leading-relaxed">
            左子节点小于父节点，右子节点大于父节点。支持高效的搜索、插入和删除，时间复杂度 O(log n)。
          </p>
          <div class="mt-4 flex gap-2">
            <span class="text-xs bg-blue-50 text-blue-700 px-2.5 py-1 rounded-md">中序遍历</span>
            <span class="text-xs bg-amber-50 text-amber-700 px-2.5 py-1 rounded-md">O(log n)</span>
          </div>
        </div>
      </div>
    </main>

    <footer class="bg-white border-t border-slate-200 mt-12">
      <div class="max-w-6xl mx-auto px-6 py-5">
        <div class="flex flex-col sm:flex-row items-center justify-between gap-3">
          <p class="text-sm text-slate-500">
            数据结构动态演示工具 © 2024
          </p>
          <div class="flex items-center gap-4 text-xs text-slate-400">
            <span class="flex items-center gap-1.5">
              <span class="w-5 h-5 bg-green-100 rounded flex items-center justify-center text-green-600 font-bold text-xs">V</span>
              Vue 3
            </span>
            <span class="flex items-center gap-1.5">
              <span class="w-5 h-5 bg-orange-100 rounded flex items-center justify-center text-orange-600 font-bold text-xs">D</span>
              D3.js
            </span>
            <span class="flex items-center gap-1.5">
              <span class="w-5 h-5 bg-cyan-100 rounded flex items-center justify-center text-cyan-600 font-bold text-xs">T</span>
              Tailwind CSS
            </span>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
.tab-enter-active,
.tab-leave-active {
  transition: all 0.3s ease;
}

.tab-enter-from {
  opacity: 0;
  transform: translateY(10px);
}

.tab-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
</style>
