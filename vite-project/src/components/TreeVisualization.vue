<template>
  <div class="bg-white rounded-xl shadow-lg p-6">
    <h2 class="text-2xl font-bold mb-4 text-slate-700">二叉搜索树 (Binary Search Tree)</h2>
    
    <div class="flex flex-col lg:flex-row gap-6">
      <!-- 控制面板 -->
      <div class="w-full lg:w-64 space-y-4">
        <div>
          <label class="block text-sm font-medium text-slate-600 mb-2">输入值 (数字)</label>
          <input 
            v-model="inputValue" 
            @keyup.enter="insert"
            type="number" 
            class="w-full px-4 py-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-purple-500 focus:border-transparent outline-none"
            placeholder="输入数字..."
          />
        </div>
        
        <div class="space-y-2">
          <button 
            @click="insert"
            class="w-full px-4 py-2 bg-purple-600 text-white rounded-lg hover:bg-purple-700 transition-colors font-medium"
          >
            插入节点 (Insert)
          </button>
          <button 
            @click="remove"
            :disabled="!root || searchValue === ''"
            class="w-full px-4 py-2 bg-rose-500 text-white rounded-lg hover:bg-rose-600 transition-colors font-medium disabled:opacity-50 disabled:cursor-not-allowed"
          >
            删除节点 (Delete)
          </button>
          <button 
            @click="search"
            :disabled="!root || searchValue === ''"
            class="w-full px-4 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600 transition-colors font-medium disabled:opacity-50 disabled:cursor-not-allowed"
          >
            搜索节点 (Search)
          </button>
          <button 
            @click="clear"
            :disabled="!root"
            class="w-full px-4 py-2 bg-slate-500 text-white rounded-lg hover:bg-slate-600 transition-colors font-medium disabled:opacity-50 disabled:cursor-not-allowed"
          >
            清空树 (Clear)
          </button>
        </div>
        
        <div class="pt-4 border-t border-slate-200">
          <p class="text-sm text-slate-600 mb-2">
            <span class="font-medium">搜索/删除值:</span>
          </p>
          <input 
            v-model="searchValue" 
            type="number" 
            class="w-full px-4 py-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-purple-500 focus:border-transparent outline-none mb-2"
            placeholder="输入要搜索/删除的数字..."
          />
          
          <p class="text-sm text-slate-600 mt-3">
            <span class="font-medium">节点数量:</span> {{ nodeCount }}
          </p>
          <p class="text-sm text-slate-600 mt-1">
            <span class="font-medium">树的高度:</span> {{ treeHeight }}
          </p>
        </div>
        
        <div class="pt-4 border-t border-slate-200">
          <h3 class="text-sm font-medium text-slate-700 mb-2">遍历方式</h3>
          <div class="space-y-2">
            <button 
              @click="traverse('preorder')"
              :disabled="!root"
              class="w-full px-4 py-2 bg-teal-500 text-white rounded-lg hover:bg-teal-600 transition-colors font-medium disabled:opacity-50 disabled:cursor-not-allowed text-sm"
            >
              前序遍历 (Pre-order)
            </button>
            <button 
              @click="traverse('inorder')"
              :disabled="!root"
              class="w-full px-4 py-2 bg-teal-500 text-white rounded-lg hover:bg-teal-600 transition-colors font-medium disabled:opacity-50 disabled:cursor-not-allowed text-sm"
            >
              中序遍历 (In-order)
            </button>
            <button 
              @click="traverse('postorder')"
              :disabled="!root"
              class="w-full px-4 py-2 bg-teal-500 text-white rounded-lg hover:bg-teal-600 transition-colors font-medium disabled:opacity-50 disabled:cursor-not-allowed text-sm"
            >
              后序遍历 (Post-order)
            </button>
          </div>
          
          <div v-if="traversalResult" class="mt-3 p-3 bg-slate-50 rounded-lg">
            <p class="text-xs text-slate-500 mb-1">遍历结果:</p>
            <p class="text-sm font-mono text-slate-700">{{ traversalResult }}</p>
          </div>
        </div>
      </div>
      
      <!-- SVG 可视化区域 -->
      <div class="flex-1 overflow-auto">
        <svg ref="svgRef" :width="svgWidth" :height="svgHeight" class="border border-slate-200 rounded-lg bg-slate-50 min-w-[600px]">
          <!-- 连接线 -->
          <g class="links">
            <line
              v-for="link in links"
              :key="'link-' + link.source.id + '-' + link.target.id"
              :x1="link.source.x"
              :y1="link.source.y"
              :x2="link.target.x"
              :y2="link.target.y"
              stroke="#94a3b8"
              stroke-width="2"
              :style="{ opacity: link.target.isRemoving ? 0 : 1, transition: 'opacity 0.3s' }"
            />
          </g>
          
          <!-- 节点 -->
          <g class="nodes">
            <g
              v-for="node in nodes"
              :key="'node-' + node.id"
              :style="{ cursor: 'pointer', opacity: node.isRemoving ? 0 : 1, transition: 'opacity 0.3s' }"
            >
              <!-- 节点圆圈 -->
              <circle
                :cx="node.x"
                :cy="node.y"
                :r="nodeRadius"
                :fill="getNodeColor(node)"
                :stroke="getNodeStroke(node)"
                stroke-width="3"
                class="transition-all duration-300"
              />
              <!-- 节点文本 -->
              <text
                :x="node.x"
                :y="node.y"
                text-anchor="middle"
                dominant-baseline="middle"
                :fill="node.isHighlighted ? 'white' : '#1e293b'"
                font-size="16"
                font-weight="bold"
                :style="{ transition: 'fill 0.3s' }"
              >
                {{ node.value }}
              </text>
            </g>
          </g>
          
          <!-- 空树提示 -->
          <text 
            v-if="!root" 
            :x="svgWidth / 2" 
            :y="svgHeight / 2" 
            text-anchor="middle" 
            dominant-baseline="middle"
            fill="#94a3b8"
            font-size="16"
          >
            树为空，请输入节点值插入
          </text>
        </svg>
        
        <!-- 图例 -->
        <div class="flex flex-wrap gap-4 mt-4 text-sm">
          <div class="flex items-center gap-2">
            <div class="w-4 h-4 rounded-full bg-purple-500"></div>
            <span class="text-slate-600">新插入节点</span>
          </div>
          <div class="flex items-center gap-2">
            <div class="w-4 h-4 rounded-full bg-amber-400"></div>
            <span class="text-slate-600">搜索到的节点</span>
          </div>
          <div class="flex items-center gap-2">
            <div class="w-4 h-4 rounded-full bg-white border-2 border-slate-400"></div>
            <span class="text-slate-600">普通节点</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, nextTick } from 'vue'
import * as d3 from 'd3'

const inputValue = ref('')
const searchValue = ref('')
const root = ref(null)
const svgRef = ref(null)
const traversalResult = ref('')
const nodes = ref([])
const links = ref([])
let nodeIdCounter = 0

// SVG 配置
const svgWidth = 800
const svgHeight = 500
const nodeRadius = 25

// 计算属性
const nodeCount = computed(() => {
  return countNodes(root.value)
})

const treeHeight = computed(() => {
  return getHeight(root.value)
})

// 节点颜色
const getNodeColor = (node) => {
  if (node.isNew) return '#a855f7'
  if (node.isHighlighted) return '#f59e0b'
  return '#ffffff'
}

const getNodeStroke = (node) => {
  if (node.isNew) return '#7e22ce'
  if (node.isHighlighted) return '#d97706'
  return '#64748b'
}

// 树节点类
class TreeNode {
  constructor(value) {
    this.id = nodeIdCounter++
    this.value = value
    this.left = null
    this.right = null
    this.x = 0
    this.y = 0
    this.isNew = false
    this.isHighlighted = false
    this.isRemoving = false
  }
}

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

// 插入节点
const insert = () => {
  const value = parseInt(inputValue.value)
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
  
  inputValue.value = ''
  
  // 更新布局
  nextTick(() => {
    updateTreeLayout()
    setTimeout(() => {
      clearNewFlag(root.value)
    }, 1000)
  })
}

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

// 搜索节点
const searchNode = (current, value) => {
  if (!current) return null
  if (current.value === value) return current
  if (value < current.value) return searchNode(current.left, value)
  return searchNode(current.right, value)
}

// 搜索并高亮
const search = () => {
  const value = parseInt(searchValue.value)
  if (isNaN(value)) return
  
  clearHighlights(root.value)
  
  const found = searchNode(root.value, value)
  if (found) {
    found.isHighlighted = true
    updateTreeLayout()
    
    setTimeout(() => {
      clearHighlights(root.value)
      updateTreeLayout()
    }, 2000)
  } else {
    alert(`节点 ${value} 不存在于树中！`)
  }
}

// 删除节点
const remove = () => {
  const value = parseInt(searchValue.value)
  if (isNaN(value)) return
  
  const found = searchNode(root.value, value)
  if (!found) {
    alert(`节点 ${value} 不存在于树中！`)
    return
  }
  
  root.value = deleteNode(root.value, value)
  searchValue.value = ''
  updateTreeLayout()
}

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

// 清空树
const clear = () => {
  root.value = null
  nodes.value = []
  links.value = []
  traversalResult.value = ''
}

// 清除新节点标记
const clearNewFlag = (node) => {
  if (!node) return
  node.isNew = false
  clearNewFlag(node.left)
  clearNewFlag(node.right)
}

// 清除高亮
const clearHighlights = (node) => {
  if (!node) return
  node.isHighlighted = false
  clearHighlights(node.left)
  clearHighlights(node.right)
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

// 更新树布局
const updateTreeLayout = () => {
  if (!root.value) {
    nodes.value = []
    links.value = []
    return
  }
  
  // 使用 D3 树布局
  const hierarchy = d3.hierarchy(root.value, (d) => {
    const children = []
    if (d.left) children.push(d.left)
    if (d.right) children.push(d.right)
    return children.length > 0 ? children : null
  })
  
  const treeLayout = d3.tree()
    .size([svgWidth - 100, svgHeight - 100])
  
  treeLayout(hierarchy)
  
  // 计算节点位置（调整偏移）
  const nodeList = []
  const linkList = []
  
  hierarchy.each((d) => {
    const originalNode = d.data
    originalNode.x = d.x + 50
    originalNode.y = d.y + 50
    
    nodeList.push({
      id: originalNode.id,
      value: originalNode.value,
      x: originalNode.x,
      y: originalNode.y,
      isNew: originalNode.isNew,
      isHighlighted: originalNode.isHighlighted,
      isRemoving: originalNode.isRemoving
    })
  })
  
  // 收集连接
  hierarchy.links().forEach((link) => {
    linkList.push({
      source: {
        id: link.source.data.id,
        x: link.source.data.x,
        y: link.source.data.y
      },
      target: {
        id: link.target.data.id,
        x: link.target.data.x,
        y: link.target.data.y,
        isRemoving: link.target.data.isRemoving
      }
    })
  })
  
  // 动画更新
  if (svgRef.value) {
    const svg = d3.select(svgRef.value)
    
    // 更新节点位置动画
    const nodeGroups = svg.selectAll('.nodes > g')
    nodeGroups.each(function(d, i) {
      const nodeData = nodeList[i]
      if (nodeData) {
        const group = d3.select(this)
        group.select('circle')
          .transition()
          .duration(500)
          .ease(d3.easeQuadInOut)
          .attr('cx', nodeData.x)
          .attr('cy', nodeData.y)
          .attr('fill', getNodeColor(nodeData))
          .attr('stroke', getNodeStroke(nodeData))
        
        group.select('text')
          .transition()
          .duration(500)
          .ease(d3.easeQuadInOut)
          .attr('x', nodeData.x)
          .attr('y', nodeData.y)
          .attr('fill', nodeData.isHighlighted ? 'white' : '#1e293b')
      }
    })
    
    // 更新连线位置动画
    const linkLines = svg.selectAll('.links > line')
    linkLines.each(function(d, i) {
      const linkData = linkList[i]
      if (linkData) {
        d3.select(this)
          .transition()
          .duration(500)
          .ease(d3.easeQuadInOut)
          .attr('x1', linkData.source.x)
          .attr('y1', linkData.source.y)
          .attr('x2', linkData.target.x)
          .attr('y2', linkData.target.y)
      }
    })
  }
  
  nodes.value = nodeList
  links.value = linkList
}

// 监听 root 变化
watch(root, () => {
  updateTreeLayout()
}, { deep: true })
</script>

<style scoped>
.transition-all {
  transition: all 0.3s ease;
}
</style>
