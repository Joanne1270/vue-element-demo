# Vue Element Demo

一个使用 **JavaScript**、**Vue 3** 和 **Element Plus** 的简易待办事项管理示例。

> Element UI 仅支持 Vue 2。本项目基于 Vue 3，因此使用其官方继任者 [Element Plus](https://element-plus.org/)，API 与 Element UI 高度相似。

## 功能

- 统计卡片：全部 / 待完成 / 已完成
- 表单新增待办（支持优先级）
- 表格展示、标记完成、删除确认
- 消息提示（`ElMessage`）

## 技术栈

- Vue 3（Composition API + `<script setup>`）
- Element Plus
- Vite

## 快速开始

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建生产版本
npm run build
```

启动后浏览器访问终端显示的本地地址（通常是 `http://localhost:5173`）。

## 项目结构

```
src/
  main.js      # 入口，注册 Element Plus
  App.vue      # 主页面：待办事项管理
  style.css    # 全局样式
```
