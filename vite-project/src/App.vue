<script setup>
import { ref } from 'vue'
import StackVisualization from './components/StackVisualization.vue'
import QueueVisualization from './components/QueueVisualization.vue'
import TreeVisualization from './components/TreeVisualization.vue'

const activeTab = ref('stack')

const tabs = [
  { id: 'stack', label: '栈 (Stack)', icon: '📚' },
  { id: 'queue', label: '队列 (Queue)', icon: '📋' },
  { id: 'tree', label: '树 (Tree)', icon: '🌳' }
]

const getTabButtonClass = (tabId) => {
  const baseClass = 'px-6 py-3 font-medium rounded-t-lg transition-all duration-200 flex items-center gap-2'
  if (activeTab.value === tabId) {
    return `${baseClass} bg-white text-slate-700 shadow-md`
  }
  return `${baseClass} bg-slate-100 text-slate-500 hover:bg-slate-200`
}
</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-slate-100 to-slate-200">
    <!-- 顶部标题栏 -->
    <header class="bg-white shadow-sm">
      <div class="max-w-7xl mx-auto px-4 py-6">
        <h1 class="text-3xl font-bold text-slate-800 text-center">
          数据结构动态演示工具
        </h1>
        <p class="text-center text-slate-500 mt-2">
          基于 Vue 3 + D3.js 的可视化数据结构学习工具
        </p>
      </div>
    </header>

    <!-- 主要内容区域 -->
    <main class="max-w-7xl mx-auto px-4 py-8">
      <!-- 标签页导航 -->
      <div class="flex justify-center mb-0">
        <nav class="flex space-x-1">
          <button
            v-for="tab in tabs"
            :key="tab.id"
            @click="activeTab = tab.id"
            :class="getTabButtonClass(tab.id)"
          >
            <span class="text-xl">{{ tab.icon }}</span>
            <span>{{ tab.label }}</span>
          </button>
        </nav>
      </div>

      <!-- 内容区域 -->
      <div class="mt-0">
        <!-- 栈可视化 -->
        <div v-if="activeTab === 'stack'" class="animate-fadeIn">
          <StackVisualization />
        </div>

        <!-- 队列可视化 -->
        <div v-if="activeTab === 'queue'" class="animate-fadeIn">
          <QueueVisualization />
        </div>

        <!-- 树可视化 -->
        <div v-if="activeTab === 'tree'" class="animate-fadeIn">
          <TreeVisualization />
        </div>
      </div>

      <!-- 说明区域 -->
      <div class="mt-8 grid grid-cols-1 md:grid-cols-3 gap-6">
        <div class="bg-white rounded-lg shadow p-6">
          <h3 class="text-lg font-semibold text-slate-700 mb-2 flex items-center gap-2">
            <span>📚</span> 栈 (Stack)
          </h3>
          <p class="text-slate-600 text-sm">
            <strong>后进先出 (LIFO)</strong> - 最后进入的元素最先被取出。就像堆叠的盘子，只能从顶部取放。
          </p>
          <ul class="mt-3 text-sm text-slate-500 space-y-1">
            <li>• Push: 从顶部添加元素</li>
            <li>• Pop: 从顶部移除元素</li>
          </ul>
        </div>

        <div class="bg-white rounded-lg shadow p-6">
          <h3 class="text-lg font-semibold text-slate-700 mb-2 flex items-center gap-2">
            <span>📋</span> 队列 (Queue)
          </h3>
          <p class="text-slate-600 text-sm">
            <strong>先进先出 (FIFO)</strong> - 最先进入的元素最先被取出。就像排队等候，先来先服务。
          </p>
          <ul class="mt-3 text-sm text-slate-500 space-y-1">
            <li>• Enqueue: 从队尾添加元素</li>
            <li>• Dequeue: 从队头移除元素</li>
          </ul>
        </div>

        <div class="bg-white rounded-lg shadow p-6">
          <h3 class="text-lg font-semibold text-slate-700 mb-2 flex items-center gap-2">
            <span>🌳</span> 二叉搜索树 (BST)
          </h3>
          <p class="text-slate-600 text-sm">
            <strong>有序树结构</strong> - 左子节点小于父节点，右子节点大于父节点。支持高效的搜索、插入和删除。
          </p>
          <ul class="mt-3 text-sm text-slate-500 space-y-1">
            <li>• 中序遍历: 升序输出</li>
            <li>• 时间复杂度: O(log n)</li>
          </ul>
        </div>
      </div>
    </main>

    <!-- 页脚 -->
    <footer class="mt-12 py-6 bg-white border-t border-slate-200">
      <div class="max-w-7xl mx-auto px-4 text-center text-slate-500 text-sm">
        <p>数据结构动态演示工具 | Vue 3 + D3.js + Tailwind CSS</p>
      </div>
    </footer>
  </div>
</template>

<style>
.animate-fadeIn {
  animation: fadeIn 0.3s ease-in-out;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
