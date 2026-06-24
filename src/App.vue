<script setup>
import { ref, computed } from 'vue'
import { ElMessage } from 'element-plus'

const form = ref({
  title: '',
  priority: '中',
})

const todos = ref([
  { id: 1, title: '任务1', priority: '高', done: false },
  { id: 2, title: '任务2', priority: '中', done: false },
  { id: 3, title: '任务3', priority: '低', done: false },
])

let nextId = 4

const priorityOptions = ['高', '中', '低']

const stats = computed(() => ({
  total: todos.value.length,
  done: todos.value.filter((t) => t.done).length,
  pending: todos.value.filter((t) => !t.done).length,
}))

function priorityType(priority) {
  if (priority === '高') return 'danger'
  if (priority === '低') return 'info'
  return ''
}

function addTodo() {
  const title = form.value.title.trim()
  if (!title) {
    ElMessage.warning('请输入待办内容')
    return
  }

  todos.value.unshift({
    id: nextId++,
    title,
    priority: form.value.priority,
    done: false,
  })

  form.value.title = ''
  ElMessage.success('添加成功')
}

function toggleDone(row) {
  row.done = !row.done
  ElMessage.info(row.done ? '已标记为完成' : '已恢复为待办')
}

function removeTodo(id) {
  todos.value = todos.value.filter((t) => t.id !== id)
  ElMessage.success('已删除')
}
</script>

<template>
  <el-container class="app-layout">
    <el-header class="app-header">
      <div class="header-content">
        <el-icon :size="28"><List /></el-icon>
        <h1>待办事项管理</h1>
        <el-tag type="success" effect="plain">Vue 3 + Element Plus</el-tag>
      </div>
    </el-header>

    <el-main>
      <el-row :gutter="20" class="stats-row">
        <el-col :xs="24" :sm="8">
          <el-card shadow="hover">
            <div class="stat-item">
              <span class="stat-label">全部</span>
              <span class="stat-value">{{ stats.total }}</span>
            </div>
          </el-card>
        </el-col>
        <el-col :xs="24" :sm="8">
          <el-card shadow="hover">
            <div class="stat-item">
              <span class="stat-label">待完成</span>
              <span class="stat-value pending">{{ stats.pending }}</span>
            </div>
          </el-card>
        </el-col>
        <el-col :xs="24" :sm="8">
          <el-card shadow="hover">
            <div class="stat-item">
              <span class="stat-label">已完成</span>
              <span class="stat-value done">{{ stats.done }}</span>
            </div>
          </el-card>
        </el-col>
      </el-row>

      <el-card class="form-card" shadow="never">
        <template #header>
          <span>新增待办</span>
        </template>
        <el-form :model="form" inline @submit.prevent="addTodo">
          <el-form-item label="内容">
            <el-input
              v-model="form.title"
              placeholder="输入待办事项..."
              clearable
              style="width: 280px"
              @keyup.enter="addTodo"
            />
          </el-form-item>
          <el-form-item label="优先级">
            <el-select v-model="form.priority" style="width: 120px">
              <el-option
                v-for="item in priorityOptions"
                :key="item"
                :label="item"
                :value="item"
              />
            </el-select>
          </el-form-item>
          <el-form-item>
            <el-button type="primary" @click="addTodo">
              <el-icon><Plus /></el-icon>
              添加
            </el-button>
          </el-form-item>
        </el-form>
      </el-card>

      <el-card shadow="never">
        <template #header>
          <span>待办列表</span>
        </template>
        <el-table :data="todos" stripe style="width: 100%">
          <el-table-column prop="id" label="ID" width="70" />
          <el-table-column prop="title" label="内容" min-width="200">
            <template #default="{ row }">
              <span :class="{ 'todo-done': row.done }">{{ row.title }}</span>
            </template>
          </el-table-column>
          <el-table-column prop="priority" label="优先级" width="100">
            <template #default="{ row }">
              <el-tag :type="priorityType(row.priority)" size="small">
                {{ row.priority }}
              </el-tag>
            </template>
          </el-table-column>
          <el-table-column prop="done" label="状态" width="100">
            <template #default="{ row }">
              <el-tag :type="row.done ? 'success' : 'warning'" size="small">
                {{ row.done ? '已完成' : '待办' }}
              </el-tag>
            </template>
          </el-table-column>
          <el-table-column label="操作" width="200" fixed="right">
            <template #default="{ row }">
              <el-button
                size="small"
                :type="row.done ? 'info' : 'success'"
                @click="toggleDone(row)"
              >
                {{ row.done ? '恢复' : '完成' }}
              </el-button>
              <el-popconfirm
                title="确定删除这条待办吗？"
                @confirm="removeTodo(row.id)"
              >
                <template #reference>
                  <el-button size="small" type="danger">删除</el-button>
                </template>
              </el-popconfirm>
            </template>
          </el-table-column>
        </el-table>
      </el-card>
    </el-main>
  </el-container>
</template>

<style scoped>
.app-layout {
  min-height: 100vh;
  background: #f5f7fa;
}

.app-header {
  background: #fff;
  border-bottom: 1px solid #e4e7ed;
  display: flex;
  align-items: center;
}

.header-content {
  display: flex;
  align-items: center;
  gap: 12px;
  width: 100%;
  max-width: 960px;
  margin: 0 auto;
}

.header-content h1 {
  margin: 0;
  font-size: 22px;
  font-weight: 600;
  color: #303133;
  flex: 1;
}

.el-main {
  max-width: 960px;
  margin: 0 auto;
  width: 100%;
  box-sizing: border-box;
}

.stats-row {
  margin-bottom: 20px;
}

.stats-row .el-col {
  margin-bottom: 12px;
}

.stat-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.stat-label {
  color: #909399;
  font-size: 14px;
}

.stat-value {
  font-size: 28px;
  font-weight: 600;
  color: #409eff;
}

.stat-value.pending {
  color: #e6a23c;
}

.stat-value.done {
  color: #67c23a;
}

.form-card {
  margin-bottom: 20px;
}

.todo-done {
  text-decoration: line-through;
  color: #c0c4cc;
}
</style>
