<script setup>
import { ref } from 'vue'
import StackVisualization from './components/StackVisualization.vue'
import QueueVisualization from './components/QueueVisualization.vue'
import TreeVisualization from './components/TreeVisualization.vue'

const activeTab = ref('stack')

const tabs = [
  { id: 'stack', label: '栈 (Stack)', icon: '📚', color: 'from-blue-500 to-cyan-500' },
  { id: 'queue', label: '队列 (Queue)', icon: '📋', color: 'from-emerald-500 to-teal-500' },
  { id: 'tree', label: '树 (Tree)', icon: '🌳', color: 'from-purple-500 to-violet-500' }
]

const getTabButtonClass = (tabId) => {
  const baseClass = 'px-8 py-4 font-semibold rounded-2xl transition-all duration-300 flex items-center gap-3 text-base'
  if (activeTab.value === tabId) {
    const tab = tabs.find(t => t.id === tabId)
    return `${baseClass} bg-gradient-to-r ${tab.color} text-white shadow-xl shadow-blue-500/25 transform scale-105`
  }
  return `${baseClass} bg-white/80 text-slate-600 hover:bg-white hover:shadow-lg hover:shadow-slate-200/50 backdrop-blur-sm border border-slate-200/50`
}

const getCurrentTabColor = () => {
  const tab = tabs.find(t => t.id === activeTab.value)
  return tab?.color || 'from-blue-500 to-cyan-500'
}
</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-slate-50 via-blue-50 to-slate-100 relative overflow-hidden">
    <div class="absolute inset-0 overflow-hidden pointer-events-none">
      <div class="absolute -top-40 -right-40 w-96 h-96 bg-gradient-to-br from-blue-400/20 to-cyan-400/20 rounded-full blur-3xl animate-pulse"></div>
      <div class="absolute -bottom-40 -left-40 w-96 h-96 bg-gradient-to-tr from-purple-400/20 to-pink-400/20 rounded-full blur-3xl animate-pulse" style="animation-delay: 1s;"></div>
      <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[600px] h-[600px] bg-gradient-to-br from-emerald-400/10 to-teal-400/10 rounded-full blur-3xl"></div>
    </div>

    <header class="relative z-10">
      <div class="max-w-7xl mx-auto px-4 py-12">
        <div class="text-center">
          <div class="inline-flex items-center gap-2 px-4 py-2 bg-white/80 backdrop-blur-sm rounded-full shadow-lg shadow-slate-200/50 mb-6">
            <span class="w-2 h-2 bg-emerald-500 rounded-full animate-pulse"></span>
            <span class="text-sm font-medium text-slate-600">Vue 3 + D3.js + Tailwind CSS</span>
          </div>
          
          <h1 class="text-5xl md:text-6xl font-extrabold text-transparent bg-clip-text bg-gradient-to-r from-slate-800 via-blue-600 to-slate-800 mb-4">
            数据结构动态演示工具
          </h1>
          
          <p class="text-xl text-slate-500 max-w-2xl mx-auto">
            交互式可视化数据结构学习平台，直观理解栈、队列、二叉树的工作原理
          </p>
        </div>
      </div>
    </header>

    <main class="relative z-10 max-w-7xl mx-auto px-4 pb-12">
      <div class="flex justify-center mb-10">
        <nav class="flex items-center gap-4 p-2 bg-white/60 backdrop-blur-xl rounded-3xl shadow-2xl shadow-slate-200/50 border border-white/80">
          <button
            v-for="tab in tabs"
            :key="tab.id"
            @click="activeTab = tab.id"
            :class="getTabButtonClass(tab.id)"
          >
            <span class="text-2xl">{{ tab.icon }}</span>
            <span class="hidden sm:inline">{{ tab.label }}</span>
          </button>
        </nav>
      </div>

      <div class="relative">
        <div 
          class="absolute inset-0 bg-gradient-to-r"
          :class="getCurrentTabColor()"
          style="opacity: 0.03; border-radius: 2rem;"
        ></div>
        
        <div class="relative">
          <div v-if="activeTab === 'stack'" class="animate-fadeIn">
            <StackVisualization />
          </div>

          <div v-if="activeTab === 'queue'" class="animate-fadeIn">
            <QueueVisualization />
          </div>

          <div v-if="activeTab === 'tree'" class="animate-fadeIn">
            <TreeVisualization />
          </div>
        </div>
      </div>

      <div class="mt-16 grid grid-cols-1 md:grid-cols-3 gap-8">
        <div 
          class="group relative bg-white/80 backdrop-blur-xl rounded-3xl p-8 shadow-xl shadow-slate-200/50 border border-white/80 hover:shadow-2xl hover:shadow-blue-200/50 transition-all duration-500 hover:-translate-y-2 cursor-pointer"
          @click="activeTab = 'stack'"
        >
          <div class="absolute top-0 right-0 w-32 h-32 bg-gradient-to-br from-blue-500/10 to-cyan-500/10 rounded-full -translate-y-1/2 translate-x-1/2 group-hover:scale-150 transition-transform duration-500"></div>
          
          <div class="relative">
            <div class="flex items-center gap-4 mb-6">
              <div class="w-14 h-14 bg-gradient-to-br from-blue-500 to-cyan-500 rounded-2xl flex items-center justify-center shadow-lg shadow-blue-500/30">
                <span class="text-3xl">📚</span>
              </div>
              <div>
                <h3 class="text-2xl font-bold text-slate-800">栈 (Stack)</h3>
                <span class="inline-flex items-center gap-1 text-xs font-medium text-blue-600 bg-blue-50 px-2 py-1 rounded-full">
                  <span class="w-1.5 h-1.5 bg-blue-500 rounded-full"></span>
                  LIFO
                </span>
              </div>
            </div>
            
            <p class="text-slate-600 leading-relaxed mb-6">
              <strong class="text-slate-800">后进先出</strong> - 就像堆叠的盘子，只能从顶部取放。最后进入的元素最先被取出。
            </p>
            
            <div class="flex flex-wrap gap-3">
              <span class="inline-flex items-center gap-2 px-4 py-2 bg-slate-50 rounded-xl text-sm font-medium text-slate-700 border border-slate-100">
                <span class="w-2 h-2 bg-emerald-500 rounded-full"></span>
                Push 入栈
              </span>
              <span class="inline-flex items-center gap-2 px-4 py-2 bg-slate-50 rounded-xl text-sm font-medium text-slate-700 border border-slate-100">
                <span class="w-2 h-2 bg-rose-500 rounded-full"></span>
                Pop 出栈
              </span>
            </div>
          </div>
        </div>

        <div 
          class="group relative bg-white/80 backdrop-blur-xl rounded-3xl p-8 shadow-xl shadow-slate-200/50 border border-white/80 hover:shadow-2xl hover:shadow-emerald-200/50 transition-all duration-500 hover:-translate-y-2 cursor-pointer"
          @click="activeTab = 'queue'"
        >
          <div class="absolute top-0 right-0 w-32 h-32 bg-gradient-to-br from-emerald-500/10 to-teal-500/10 rounded-full -translate-y-1/2 translate-x-1/2 group-hover:scale-150 transition-transform duration-500"></div>
          
          <div class="relative">
            <div class="flex items-center gap-4 mb-6">
              <div class="w-14 h-14 bg-gradient-to-br from-emerald-500 to-teal-500 rounded-2xl flex items-center justify-center shadow-lg shadow-emerald-500/30">
                <span class="text-3xl">📋</span>
              </div>
              <div>
                <h3 class="text-2xl font-bold text-slate-800">队列 (Queue)</h3>
                <span class="inline-flex items-center gap-1 text-xs font-medium text-emerald-600 bg-emerald-50 px-2 py-1 rounded-full">
                  <span class="w-1.5 h-1.5 bg-emerald-500 rounded-full"></span>
                  FIFO
                </span>
              </div>
            </div>
            
            <p class="text-slate-600 leading-relaxed mb-6">
              <strong class="text-slate-800">先进先出</strong> - 就像排队等候，先来先服务。最先进入的元素最先被取出。
            </p>
            
            <div class="flex flex-wrap gap-3">
              <span class="inline-flex items-center gap-2 px-4 py-2 bg-slate-50 rounded-xl text-sm font-medium text-slate-700 border border-slate-100">
                <span class="w-2 h-2 bg-emerald-500 rounded-full"></span>
                Enqueue 入队
              </span>
              <span class="inline-flex items-center gap-2 px-4 py-2 bg-slate-50 rounded-xl text-sm font-medium text-slate-700 border border-slate-100">
                <span class="w-2 h-2 bg-rose-500 rounded-full"></span>
                Dequeue 出队
              </span>
            </div>
          </div>
        </div>

        <div 
          class="group relative bg-white/80 backdrop-blur-xl rounded-3xl p-8 shadow-xl shadow-slate-200/50 border border-white/80 hover:shadow-2xl hover:shadow-purple-200/50 transition-all duration-500 hover:-translate-y-2 cursor-pointer"
          @click="activeTab = 'tree'"
        >
          <div class="absolute top-0 right-0 w-32 h-32 bg-gradient-to-br from-purple-500/10 to-violet-500/10 rounded-full -translate-y-1/2 translate-x-1/2 group-hover:scale-150 transition-transform duration-500"></div>
          
          <div class="relative">
            <div class="flex items-center gap-4 mb-6">
              <div class="w-14 h-14 bg-gradient-to-br from-purple-500 to-violet-500 rounded-2xl flex items-center justify-center shadow-lg shadow-purple-500/30">
                <span class="text-3xl">🌳</span>
              </div>
              <div>
                <h3 class="text-2xl font-bold text-slate-800">二叉搜索树</h3>
                <span class="inline-flex items-center gap-1 text-xs font-medium text-purple-600 bg-purple-50 px-2 py-1 rounded-full">
                  <span class="w-1.5 h-1.5 bg-purple-500 rounded-full"></span>
                  BST
                </span>
              </div>
            </div>
            
            <p class="text-slate-600 leading-relaxed mb-6">
              <strong class="text-slate-800">有序树结构</strong> - 左子节点小于父节点，右子节点大于父节点。支持高效的搜索、插入和删除。
            </p>
            
            <div class="flex flex-wrap gap-3">
              <span class="inline-flex items-center gap-2 px-4 py-2 bg-slate-50 rounded-xl text-sm font-medium text-slate-700 border border-slate-100">
                <span class="w-2 h-2 bg-blue-500 rounded-full"></span>
                中序遍历
              </span>
              <span class="inline-flex items-center gap-2 px-4 py-2 bg-slate-50 rounded-xl text-sm font-medium text-slate-700 border border-slate-100">
                <span class="w-2 h-2 bg-amber-500 rounded-full"></span>
                O(log n)
              </span>
            </div>
          </div>
        </div>
      </div>
    </main>

    <footer class="relative z-10 py-8 border-t border-slate-200/50 bg-white/30 backdrop-blur-sm">
      <div class="max-w-7xl mx-auto px-4">
        <div class="flex flex-col md:flex-row items-center justify-between gap-4">
          <div class="flex items-center gap-3">
            <div class="flex gap-1">
              <div class="w-2 h-2 bg-blue-500 rounded-full"></div>
              <div class="w-2 h-2 bg-emerald-500 rounded-full"></div>
              <div class="w-2 h-2 bg-purple-500 rounded-full"></div>
            </div>
            <span class="text-slate-500 text-sm font-medium">
              数据结构动态演示工具
            </span>
          </div>
          
          <div class="flex items-center gap-6">
            <span class="flex items-center gap-2 text-xs text-slate-400">
              <span class="w-6 h-6 bg-green-100 rounded-lg flex items-center justify-center text-green-600 font-bold text-xs">V</span>
              Vue 3
            </span>
            <span class="flex items-center gap-2 text-xs text-slate-400">
              <span class="w-6 h-6 bg-orange-100 rounded-lg flex items-center justify-center text-orange-600 font-bold text-xs">D</span>
              D3.js
            </span>
            <span class="flex items-center gap-2 text-xs text-slate-400">
              <span class="w-6 h-6 bg-cyan-100 rounded-lg flex items-center justify-center text-cyan-600 font-bold text-xs">T</span>
              Tailwind CSS
            </span>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
.animate-fadeIn {
  animation: fadeIn 0.5s ease-out;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px) scale(0.98);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}
</style>
