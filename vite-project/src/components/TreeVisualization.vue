<template>
  <div class="bg-gradient-to-br from-slate-50 to-slate-100 rounded-2xl shadow-xl overflow-hidden">
    <!-- 标题栏 -->
    <div class="bg-gradient-to-r from-violet-500 to-purple-600 px-6 py-4">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 bg-white/20 rounded-xl flex items-center justify-center">
          <span class="text-2xl">🌳</span>
        </div>
        <div>
          <h2 class="text-xl font-bold text-white">二叉搜索树 (Binary Search Tree)</h2>
          <p class="text-violet-100 text-sm">有序树结构 - 左小右大</p>
        </div>
      </div>
    </div>

    <div class="p-6">
      <div class="flex flex-col lg:flex-row gap-8">
        <!-- 控制面板 -->
        <div class="w-full lg:w-72 flex-shrink-0">
          <div class="bg-white rounded-xl shadow-md p-5 space-y-5">
            <!-- 插入节点区域 -->
            <div>
              <label class="block text-sm font-semibold text-slate-700 mb-2 flex items-center gap-2">
                <span class="w-6 h-6 bg-violet-100 rounded-lg flex items-center justify-center text-violet-600 text-xs font-bold">1</span>
                插入节点
              </label>
              <div class="relative">
                <input 
                  v-model="insertValue" 
                  @keyup.enter="handleInsert"
                  type="number" 
                  class="w-full px-4 py-3 pl-10 border-2 border-slate-200 rounded-xl focus:ring-2 focus:ring-violet-500 focus:border-violet-500 outline-none transition-all text-slate-700 placeholder-slate-400"
                  placeholder="输入数字..."
                />
                <span class="absolute left-3 top-1/2 -translate-y-1/2 text-slate-400">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6v6m0 0v6m0-6h6m-6 0H6" />
                  </svg>
                </span>
              </div>
              <button 
                @click="handleInsert"
                class="w-full mt-3 group relative px-4 py-3 bg-gradient-to-r from-violet-500 to-purple-600 text-white rounded-xl hover:from-violet-600 hover:to-purple-700 transition-all duration-300 font-semibold shadow-lg shadow-violet-500/30 hover:shadow-xl hover:shadow-violet-500/40 transform hover:-translate-y-0.5"
              >
                <div class="flex items-center justify-center gap-2">
                  <svg class="w-5 h-5 group-hover:scale-110 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6v6m0 0v6m0-6h6m-6 0H6" />
                  </svg>
                  插入节点 (Insert)
                </div>
              </button>
            </div>

            <!-- 搜索/删除区域 -->
            <div class="pt-4 border-t-2 border-dashed border-slate-200">
              <label class="block text-sm font-semibold text-slate-700 mb-2 flex items-center gap-2">
                <span class="w-6 h-6 bg-violet-100 rounded-lg flex items-center justify-center text-violet-600 text-xs font-bold">2</span>
                搜索 / 删除
              </label>
              <div class="relative">
                <input 
                  v-model="searchValue" 
                  type="number" 
                  class="w-full px-4 py-3 pl-10 border-2 border-slate-200 rounded-xl focus:ring-2 focus:ring-violet-500 focus:border-violet-500 outline-none transition-all text-slate-700 placeholder-slate-400"
                  placeholder="输入要搜索/删除的数字..."
                />
                <span class="absolute left-3 top-1/2 -translate-y-1/2 text-slate-400">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
                  </svg>
                </span>
              </div>
              
              <div class="flex gap-2 mt-3">
                <button 
                  @click="handleSearch"
                  :disabled="!hasNodes || searchValue === ''"
                  class="flex-1 group relative px-3 py-2.5 bg-gradient-to-r from-blue-500 to-sky-600 text-white rounded-xl hover:from-blue-600 hover:to-sky-700 transition-all duration-300 font-medium shadow-md shadow-blue-500/20 transform hover:-translate-y-0.5 disabled:opacity-50 disabled:cursor-not-allowed disabled:hover:translate-y-0"
                >
                  <div class="flex items-center justify-center gap-1">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
                    </svg>
                    搜索
                  </div>
                </button>
                <button 
                  @click="handleDelete"
                  :disabled="!hasNodes || searchValue === ''"
                  class="flex-1 group relative px-3 py-2.5 bg-gradient-to-r from-rose-500 to-red-600 text-white rounded-xl hover:from-rose-600 hover:to-red-700 transition-all duration-300 font-medium shadow-md shadow-rose-500/20 transform hover:-translate-y-0.5 disabled:opacity-50 disabled:cursor-not-allowed disabled:hover:translate-y-0"
                >
                  <div class="flex items-center justify-center gap-1">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
                    </svg>
                    删除
                  </div>
                </button>
              </div>
            </div>

            <!-- 清空按钮 -->
            <button 
              @click="handleClear"
              :disabled="!hasNodes"
              class="w-full group relative px-4 py-2.5 bg-gradient-to-r from-slate-500 to-slate-600 text-white rounded-xl hover:from-slate-600 hover:to-slate-700 transition-all duration-300 font-medium shadow-md shadow-slate-500/20 transform hover:-translate-y-0.5 disabled:opacity-50 disabled:cursor-not-allowed disabled:hover:translate-y-0"
            >
              <div class="flex items-center justify-center gap-2">
                <svg class="w-5 h-5 group-hover:rotate-12 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
                </svg>
                清空树 (Clear)
              </div>
            </button>

            <!-- 状态信息 -->
            <div class="pt-4 border-t-2 border-dashed border-slate-200">
              <h3 class="text-sm font-semibold text-slate-700 mb-3 flex items-center gap-2">
                <span class="w-6 h-6 bg-violet-100 rounded-lg flex items-center justify-center text-violet-600 text-xs font-bold">3</span>
                实时状态
              </h3>
              
              <div class="grid grid-cols-2 gap-3">
                <div class="bg-gradient-to-br from-violet-50 to-purple-100 rounded-xl p-4 text-center">
                  <div class="text-3xl font-bold text-violet-600">{{ nodeCount }}</div>
                  <div class="text-xs font-medium text-violet-500 mt-1">节点数量</div>
                </div>
                
                <div class="bg-gradient-to-br from-fuchsia-50 to-pink-100 rounded-xl p-4 text-center">
                  <div class="text-3xl font-bold text-fuchsia-600">{{ treeHeight }}</div>
                  <div class="text-xs font-medium text-fuchsia-500 mt-1">树的高度</div>
                </div>
              </div>
            </div>

            <!-- 遍历方式 -->
            <div class="pt-4 border-t-2 border-dashed border-slate-200">
              <h3 class="text-sm font-semibold text-slate-700 mb-3 flex items-center gap-2">
                <span class="w-6 h-6 bg-violet-100 rounded-lg flex items-center justify-center text-violet-600 text-xs font-bold">4</span>
                遍历方式
              </h3>
              
              <div class="space-y-2">
                <button 
                  @click="traverse('preorder')"
                  :disabled="!hasNodes"
                  class="w-full group relative px-4 py-2.5 bg-gradient-to-r from-teal-500 to-emerald-600 text-white rounded-xl hover:from-teal-600 hover:to-emerald-700 transition-all duration-300 font-medium shadow-md shadow-teal-500/20 transform hover:-translate-y-0.5 disabled:opacity-50 disabled:cursor-not-allowed disabled:hover:translate-y-0"
                >
                  <div class="flex items-center justify-center gap-2">
                    <span class="text-lg">🌿</span>
                    <span>前序遍历 (根-左-右)</span>
                  </div>
                </button>
                
                <button 
                  @click="traverse('inorder')"
                  :disabled="!hasNodes"
                  class="w-full group relative px-4 py-2.5 bg-gradient-to-r from-cyan-500 to-sky-600 text-white rounded-xl hover:from-cyan-600 hover:to-sky-700 transition-all duration-300 font-medium shadow-md shadow-cyan-500/20 transform hover:-translate-y-0.5 disabled:opacity-50 disabled:cursor-not-allowed disabled:hover:translate-y-0"
                >
                  <div class="flex items-center justify-center gap-2">
                    <span class="text-lg">📊</span>
                    <span>中序遍历 (左-根-右)</span>
                    <span class="text-xs bg-white/20 px-1.5 py-0.5 rounded">升序</span>
                  </div>
                </button>
                
                <button 
                  @click="traverse('postorder')"
                  :disabled="!hasNodes"
                  class="w-full group relative px-4 py-2.5 bg-gradient-to-r from-amber-500 to-orange-600 text-white rounded-xl hover:from-amber-600 hover:to-orange-700 transition-all duration-300 font-medium shadow-md shadow-amber-500/20 transform hover:-translate-y-0.5 disabled:opacity-50 disabled:cursor-not-allowed disabled:hover:translate-y-0"
                >
                  <div class="flex items-center justify-center gap-2">
                    <span class="text-lg">🍂</span>
                    <span>后序遍历 (左-右-根)</span>
                  </div>
                </button>
              </div>
              
              <!-- 遍历结果 -->
              <div v-if="traversalResult" class="mt-3 bg-gradient-to-r from-slate-50 to-slate-100 rounded-xl p-4 border border-slate-200">
                <div class="flex items-center gap-2 mb-2">
                  <svg class="w-4 h-4 text-slate-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2" />
                  </svg>
                  <span class="text-xs font-semibold text-slate-600">遍历结果</span>
                </div>
                <p class="text-sm font-mono text-slate-700 bg-white rounded-lg p-2 border border-slate-200 overflow-x-auto">
                  {{ traversalResult }}
                </p>
              </div>
            </div>
          </div>

          <!-- 说明卡片 -->
          <div class="mt-4 bg-gradient-to-br from-violet-50 to-fuchsia-50 border border-violet-200 rounded-xl p-4">
            <div class="flex items-start gap-3">
              <div class="w-8 h-8 bg-violet-200 rounded-lg flex items-center justify-center flex-shrink-0">
                <span class="text-lg">💡</span>
              </div>
              <div>
                <h4 class="font-semibold text-violet-800 text-sm">二叉搜索树的特点</h4>
                <p class="text-xs text-violet-700 mt-1 leading-relaxed">
                  对于任意节点，左子树所有节点值都小于它，<br/>
                  右子树所有节点值都大于它。<br/>
                  中序遍历可得到升序序列。
                </p>
              </div>
            </div>
          </div>
        </div>

        <!-- 可视化区域 - 空SVG容器，完全由D3接管 -->
        <div class="flex-1 flex flex-col items-center justify-center">
          <!-- SVG 容器 -->
          <div class="relative bg-white rounded-2xl shadow-lg p-6 border-2 border-slate-200 overflow-auto w-full">
            <svg 
              ref="svgRef" 
              :width="svgWidth" 
              :height="svgHeight" 
              class="bg-gradient-to-b from-slate-50 to-white rounded-xl"
              :style="{ 'min-width': '600px', 'min-height': '400px' }"
            >
              <!-- 定义渐变和滤镜 -->
              <defs>
                <!-- 节点渐变 -->
                <radialGradient id="nodeGradientNormal" cx="30%" cy="30%" r="70%">
                  <stop offset="0%" style="stop-color:#ffffff;stop-opacity:1" />
                  <stop offset="100%" style="stop-color:#f1f5f9;stop-opacity:1" />
                </radialGradient>
                <radialGradient id="nodeGradientNew" cx="30%" cy="30%" r="70%">
                  <stop offset="0%" style="stop-color:#a855f7;stop-opacity:1" />
                  <stop offset="100%" style="stop-color:#7c3aed;stop-opacity:1" />
                </radialGradient>
                <radialGradient id="nodeGradientHighlighted" cx="30%" cy="30%" r="70%">
                  <stop offset="0%" style="stop-color:#fbbf24;stop-opacity:1" />
                  <stop offset="100%" style="stop-color:#f59e0b;stop-opacity:1" />
                </radialGradient>
                
                <!-- 连接线渐变 -->
                <linearGradient id="linkGradient" x1="0%" y1="0%" x2="0%" y2="100%">
                  <stop offset="0%" style="stop-color:#64748b;stop-opacity:0.8" />
                  <stop offset="100%" style="stop-color:#94a3b8;stop-opacity:0.6" />
                </linearGradient>
                
                <!-- 阴影滤镜 -->
                <filter id="nodeShadow" x="-50%" y="-50%" width="200%" height="200%">
                  <feDropShadow dx="0" dy="3" stdDeviation="3" flood-color="#000" flood-opacity="0.15"/>
                </filter>
                
                <!-- 发光效果 -->
                <filter id="nodeGlow" x="-50%" y="-50%" width="200%" height="200%">
                  <feGaussianBlur stdDeviation="4" result="coloredBlur"/>
                  <feMerge>
                    <feMergeNode in="coloredBlur"/>
                    <feMergeNode in="SourceGraphic"/>
                  </feMerge>
                </filter>
              </defs>

              <!-- 背景装饰 -->
              <rect 
                :width="svgWidth" 
                :height="svgHeight" 
                fill="url(#bgPattern)" 
                opacity="0.3"
              />
              
              <!-- 空树提示 - 由D3动态管理 -->
            </svg>
          </div>

          <!-- 图例 -->
          <div class="flex items-center justify-center gap-8 mt-4">
            <div class="flex items-center gap-2">
              <div class="w-6 h-6 rounded-full bg-gradient-to-br from-violet-400 to-purple-600 shadow-md"></div>
              <span class="text-sm text-slate-600">新插入节点</span>
            </div>
            <div class="flex items-center gap-2">
              <div class="w-6 h-6 rounded-full bg-gradient-to-br from-amber-400 to-orange-500 shadow-md"></div>
              <span class="text-sm text-slate-600">搜索到的节点</span>
            </div>
            <div class="flex items-center gap-2">
              <div class="w-6 h-6 rounded-full bg-gradient-to-br from-white to-slate-200 border-2 border-slate-400 shadow-md"></div>
              <span class="text-sm text-slate-600">普通节点</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, nextTick } from 'vue'
import * as d3 from 'd3'

// 数据状态 - 完全由Vue管理
const insertValue = ref('')
const searchValue = ref('')
const traversalResult = ref('')
const svgRef = ref(null)

// SVG 配置
const svgWidth = 800
const svgHeight = 500
const nodeRadius = 28
const margin = { top: 60, right: 60, bottom: 60, left: 60 }

// 树节点类
class TreeNode {
  constructor(value) {
    this.id = `node-${Date.now()}-${Math.random().toString(36).substr(2, 9)}`
    this.value = value
    this.left = null
    this.right = null
    this.isNew = false
    this.isHighlighted = false
  }
}

// 根节点
const root = ref(null)
let nodeIdCounter = 0

// 计算属性
const nodeCount = computed(() => countNodes(root.value))
const treeHeight = computed(() => getHeight(root.value))
const hasNodes = computed(() => root.value !== null)

// 计数节点
const countNodes = (node) => {
  if (!node) return 0
  return 1 + countNodes(node.left) + countNodes(node.right)
}

// 获取树高度
const getHeight = (node) => {
  if (!node) return 0
  return 1 + Math.max(getHeight(node.left), getHeight(node.right))
}

// 搜索节点
const searchNode = (current, value) => {
  if (!current) return null
  if (current.value === value) return current
  if (value < current.value) return searchNode(current.left, value)
  return searchNode(current.right, value)
}

// 插入节点
const insertNode = (current, newNode) => {
  if (newNode.value < current.value) {
    if (!current.left) {
      current.left = newNode
    } else {
      insertNode(current.left, newNode)
    }
  } else {
    if (!current.right) {
      current.right = newNode
    } else {
      insertNode(current.right, newNode)
    }
  }
}

// 删除节点
const deleteNode = (current, value) => {
  if (!current) return null
  
  if (value < current.value) {
    current.left = deleteNode(current.left, value)
    return current
  } else if (value > current.value) {
    current.right = deleteNode(current.right, value)
    return current
  }
  
  // 找到要删除的节点
  if (!current.left && !current.right) {
    return null
  }
  
  if (!current.left) {
    return current.right
  }
  if (!current.right) {
    return current.left
  }
  
  // 有两个子节点，找到中序后继
  const successor = findMin(current.right)
  current.value = successor.value
  current.right = deleteNode(current.right, successor.value)
  return current
}

const findMin = (node) => {
  while (node.left) {
    node = node.left
  }
  return node
}

// 清除高亮
const clearHighlights = (node) => {
  if (!node) return
  node.isHighlighted = false
  clearHighlights(node.left)
  clearHighlights(node.right)
}

// 清除新标记
const clearNewFlags = (node) => {
  if (!node) return
  node.isNew = false
  clearNewFlags(node.left)
  clearNewFlags(node.right)
}

// 处理插入
const handleInsert = () => {
  const value = parseInt(insertValue.value)
  if (isNaN(value)) return
  
  if (searchNode(root.value, value)) {
    alert('该值已存在于树中！')
    return
  }
  
  const newNode = new TreeNode(value)
  newNode.isNew = true
  
  if (!root.value) {
    root.value = newNode
  } else {
    insertNode(root.value, newNode)
  }
  
  insertValue.value = ''
  
  // 1秒后清除新标记
  setTimeout(() => {
    clearNewFlags(root.value)
    renderTree()
  }, 1500)
}

// 处理搜索
const handleSearch = () => {
  const value = parseInt(searchValue.value)
  if (isNaN(value)) return
  
  clearHighlights(root.value)
  
  const found = searchNode(root.value, value)
  if (found) {
    found.isHighlighted = true
    renderTree()
    
    setTimeout(() => {
      clearHighlights(root.value)
      renderTree()
    }, 2500)
  } else {
    alert(`节点 ${value} 不存在于树中！`)
  }
}

// 处理删除
const handleDelete = () => {
  const value = parseInt(searchValue.value)
  if (isNaN(value)) return
  
  const found = searchNode(root.value, value)
  if (!found) {
    alert(`节点 ${value} 不存在于树中！`)
    return
  }
  
  root.value = deleteNode(root.value, value)
  searchValue.value = ''
  traversalResult.value = ''
}

// 处理清空
const handleClear = () => {
  root.value = null
  traversalResult.value = ''
}

// 遍历
const traverse = (type) => {
  const result = []
  
  const preorder = (node) => {
    if (!node) return
    result.push(node.value)
    preorder(node.left)
    preorder(node.right)
  }
  
  const inorder = (node) => {
    if (!node) return
    inorder(node.left)
    result.push(node.value)
    inorder(node.right)
  }
  
  const postorder = (node) => {
    if (!node) return
    postorder(node.left)
    postorder(node.right)
    result.push(node.value)
  }
  
  switch (type) {
    case 'preorder':
      preorder(root.value)
      traversalResult.value = `前序: ${result.join(' → ')}`
      break
    case 'inorder':
      inorder(root.value)
      traversalResult.value = `中序: ${result.join(' → ')}`
      break
    case 'postorder':
      postorder(root.value)
      traversalResult.value = `后序: ${result.join(' → ')}`
      break
  }
}

// === D3 渲染函数 - 完全接管DOM ===
const renderTree = () => {
  if (!svgRef.value) return
  
  const svg = d3.select(svgRef.value)
  const width = svgWidth - margin.left - margin.right
  const height = svgHeight - margin.top - margin.bottom
  
  // 清除之前的内容（除了defs）
  svg.selectAll('g:not(.defs-container)').remove()
  svg.selectAll('text.empty-hint').remove()
  
  // 空树情况
  if (!root.value) {
    const centerX = svgWidth / 2
    const centerY = svgHeight / 2
    
    svg.append('circle')
      .attr('cx', centerX)
      .attr('cy', centerY - 20)
      .attr('r', 45)
      .attr('fill', 'rgba(148, 163, 184, 0.08)')
      .attr('class', 'empty-hint')
    
    svg.append('text')
      .attr('x', centerX)
      .attr('y', centerY - 10)
      .attr('text-anchor', 'middle')
      .attr('dominant-baseline', 'middle')
      .attr('fill', '#94a3b8')
      .attr('font-size', '40')
      .attr('class', 'empty-hint')
      .text('🌳')
    
    svg.append('text')
      .attr('x', centerX)
      .attr('y', centerY + 40)
      .attr('text-anchor', 'middle')
      .attr('dominant-baseline', 'middle')
      .attr('fill', '#64748b')
      .attr('font-size', '18')
      .attr('font-weight', '600')
      .attr('class', 'empty-hint')
      .text('树为空，请输入节点值插入')
    
    svg.append('text')
      .attr('x', centerX)
      .attr('y', centerY + 68)
      .attr('text-anchor', 'middle')
      .attr('dominant-baseline', 'middle')
      .attr('fill', '#94a3b8')
      .attr('font-size', '14')
      .attr('class', 'empty-hint')
      .text('点击左侧"插入节点"按钮开始演示')
    
    return
  }
  
  // 创建主容器
  const g = svg.append('g')
    .attr('transform', `translate(${margin.left}, ${margin.top})`)
  
  // 使用 D3 树布局
  const hierarchy = d3.hierarchy(root.value, (d) => {
    const children = []
    if (d.left) children.push(d.left)
    if (d.right) children.push(d.right)
    return children.length > 0 ? children : null
  })
  
  const treeLayout = d3.tree()
    .size([width, height])
    .separation((a, b) => (a.parent === b.parent ? 1.2 : 1.5))
  
  treeLayout(hierarchy)
  
  // === 使用 d3.data().join() 渲染连线 ===
  const links = g.selectAll('.link')
    .data(hierarchy.links(), d => `link-${d.source.data.id}-${d.target.data.id}`)
  
  // Enter + Update
  links.enter()
    .append('path')
    .attr('class', 'link')
    .attr('fill', 'none')
    .attr('stroke', 'url(#linkGradient)')
    .attr('stroke-width', 2.5)
    .attr('stroke-linecap', 'round')
    .attr('opacity', 0)
    .attr('d', d3.linkVertical()
      .x(d => d.x)
      .y(d => d.y)
    )
    .transition()
    .duration(600)
    .ease(d3.easeCubicOut)
    .attr('opacity', 1)
  
  // Exit
  links.exit()
    .transition()
    .duration(400)
    .ease(d3.easeCubicIn)
    .attr('opacity', 0)
    .remove()
  
  // === 使用 d3.data().join() 渲染节点 ===
  const nodes = g.selectAll('.node')
    .data(hierarchy.descendants(), d => d.data.id)
  
  // Enter
  const nodesEnter = nodes.enter()
    .append('g')
    .attr('class', 'node')
    .attr('transform', d => `translate(${d.x}, ${d.y})`)
    .attr('opacity', 0)
    .style('cursor', 'pointer')
  
  // 节点圆圈
  nodesEnter.append('circle')
    .attr('r', 0)
    .attr('fill', d => {
      if (d.data.isNew) return 'url(#nodeGradientNew)'
      if (d.data.isHighlighted) return 'url(#nodeGradientHighlighted)'
      return 'url(#nodeGradientNormal)'
    })
    .attr('stroke', d => {
      if (d.data.isNew) return '#6d28d9'
      if (d.data.isHighlighted) return '#b45309'
      return '#64748b'
    })
    .attr('stroke-width', d => d.data.isNew || d.data.isHighlighted ? 3.5 : 2.5)
    .attr('filter', d => d.data.isNew || d.data.isHighlighted ? 'url(#nodeGlow)' : 'url(#nodeShadow)')
    .transition()
    .duration(700)
    .ease(d3.easeElasticOut.amplitude(1).period(0.5))
    .attr('r', nodeRadius)
  
  // 节点文本
  nodesEnter.append('text')
    .attr('text-anchor', 'middle')
    .attr('dominant-baseline', 'middle')
    .attr('fill', d => {
      if (d.data.isNew || d.data.isHighlighted) return '#ffffff'
      return '#334155'
    })
    .attr('font-size', '16')
    .attr('font-weight', 'bold')
    .attr('opacity', 0)
    .text(d => d.data.value)
    .transition()
    .duration(700)
    .delay(200)
    .ease(d3.easeCubicOut)
    .attr('opacity', 1)
  
  // 节点组入场动画
  nodesEnter
    .transition()
    .duration(600)
    .ease(d3.easeCubicOut)
    .attr('opacity', 1)
  
  // Update - 更新现有节点
  nodes.select('circle')
    .transition()
    .duration(500)
    .ease(d3.easeCubicOut)
    .attr('fill', d => {
      if (d.data.isNew) return 'url(#nodeGradientNew)'
      if (d.data.isHighlighted) return 'url(#nodeGradientHighlighted)'
      return 'url(#nodeGradientNormal)'
    })
    .attr('stroke', d => {
      if (d.data.isNew) return '#6d28d9'
      if (d.data.isHighlighted) return '#b45309'
      return '#64748b'
    })
    .attr('stroke-width', d => d.data.isNew || d.data.isHighlighted ? 3.5 : 2.5)
    .attr('filter', d => d.data.isNew || d.data.isHighlighted ? 'url(#nodeGlow)' : 'url(#nodeShadow)')
  
  nodes.select('text')
    .transition()
    .duration(500)
    .ease(d3.easeCubicOut)
    .attr('fill', d => {
      if (d.data.isNew || d.data.isHighlighted) return '#ffffff'
      return '#334155'
    })
  
  // Exit - 移除节点
  nodes.exit()
    .transition()
    .duration(400)
    .ease(d3.easeCubicIn)
    .attr('opacity', 0)
    .attr('transform', d => `translate(${d.x}, ${d.y + 50})`)
    .remove()
  
  // 更新位置（用于重新布局）
  nodes
    .transition()
    .duration(700)
    .ease(d3.easeCubicOut)
    .attr('transform', d => `translate(${d.x}, ${d.y})`)
}

// === 监听数据变化 ===
watch(root, () => {
  nextTick(() => {
    renderTree()
  })
}, { deep: true })

// === 组件挂载后初始化 ===
onMounted(() => {
  nextTick(() => {
    renderTree()
  })
})
</script>

<style scoped>
/* 额外的样式可以放在这里 */
</style>
