<script setup>
import { ref } from 'vue'
import { createFile } from 'mp4box'

const fileInput = ref(null)
const videoInfo = ref(null)
const loading = ref(false)
const error = ref('')
const fileName = ref('')
const fileSize = ref(0)

const selectFile = () => {
  fileInput.value?.click()
}

const handleFileChange = async (event) => {
  const file = event.target.files[0]
  if (!file) return

  loading.value = true
  error.value = ''
  videoInfo.value = null
  fileName.value = file.name
  fileSize.value = file.size

  try {
    const info = await parseVideoFile(file)
    videoInfo.value = info
  } catch (err) {
    error.value = '解析视频失败: ' + (err.message || err)
  } finally {
    loading.value = false
  }
}

const parseVideoFile = (file) => {
  return new Promise((resolve, reject) => {
    const mp4boxfile = createFile()

    mp4boxfile.onError = (e) => reject(new Error(e))
    mp4boxfile.onReady = (info) => resolve(info)

    file.arrayBuffer().then((buffer) => {
      buffer.fileStart = 0
      mp4boxfile.appendBuffer(buffer)
      mp4boxfile.flush()
    }).catch(reject)
  })
}

const getTrackTypeLabel = (type) => {
  const labels = { video: '视频', audio: '音频', subtitle: '字幕', text: '文本' }
  return labels[type] || '其他'
}

const formatDuration = (seconds) => {
  if (!seconds || !isFinite(seconds)) return '--'
  const h = Math.floor(seconds / 3600)
  const m = Math.floor((seconds % 3600) / 60)
  const s = Math.floor(seconds % 60)
  return h > 0
    ? `${h}:${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`
    : `${m}:${String(s).padStart(2, '0')}`
}

const formatFileSize = (bytes) => {
  if (bytes < 1024) return bytes + ' B'
  if (bytes < 1024 * 1024) return (bytes / 1024).toFixed(2) + ' KB'
  if (bytes < 1024 * 1024 * 1024) return (bytes / (1024 * 1024)).toFixed(2) + ' MB'
  return (bytes / (1024 * 1024 * 1024)).toFixed(2) + ' GB'
}
</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-indigo-500 via-purple-500 to-pink-500">
    <div class="mx-auto max-w-3xl px-5 py-12">
      <!-- Header -->
      <h1 class="mb-10 text-center text-3xl font-semibold text-white tracking-tight sm:text-4xl">
        MP4 视频信息读取工具
      </h1>

      <!-- Upload Area -->
      <div
        class="group cursor-pointer rounded-2xl bg-white p-10 text-center shadow-lg transition-all duration-300 hover:-translate-y-1 hover:shadow-xl"
        @click="selectFile"
      >
        <input
          ref="fileInput"
          type="file"
          accept=".mp4,.mov,.m4v,.3gp,.mkv,.webm"
          class="hidden"
          @change="handleFileChange"
        />
        <div class="mb-4 text-indigo-400 transition-colors group-hover:text-indigo-500">
          <svg class="mx-auto h-14 w-14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
            <path stroke-linecap="round" stroke-linejoin="round"
              d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4M17 8l-5-5-5 5M12 3v12" />
          </svg>
        </div>
        <p class="text-lg text-gray-700">点击选择视频文件</p>
        <p class="mt-1 text-sm text-gray-400">支持 MP4, MOV, M4V, 3GP, MKV, WebM</p>
      </div>

      <!-- Loading -->
      <div v-if="loading" class="py-12 text-center text-white">
        <div class="mx-auto mb-4 h-10 w-10 animate-spin rounded-full border-4 border-white/30 border-t-white" />
        <p>正在解析视频...</p>
      </div>

      <!-- Error -->
      <div v-if="error" class="mt-6 rounded-xl bg-red-500/90 px-5 py-4 text-white backdrop-blur">
        {{ error }}
      </div>

      <!-- Video Info -->
      <div v-if="videoInfo" class="mt-6 space-y-6">
        <!-- Basic Info -->
        <div class="rounded-2xl bg-white p-6 shadow-lg">
          <h2 class="mb-5 text-xl font-semibold text-gray-800">基本信息</h2>
          <div class="grid grid-cols-2 gap-4 sm:grid-cols-3">
            <div class="rounded-lg bg-gray-50 px-4 py-3">
              <p class="mb-1 text-xs text-gray-400 uppercase tracking-wide">文件名</p>
              <p class="truncate font-medium text-gray-800" :title="fileName">{{ fileName }}</p>
            </div>
            <div class="rounded-lg bg-gray-50 px-4 py-3">
              <p class="mb-1 text-xs text-gray-400 uppercase tracking-wide">大小</p>
              <p class="font-medium text-gray-800">{{ formatFileSize(fileSize) }}</p>
            </div>
            <div class="rounded-lg bg-gray-50 px-4 py-3">
              <p class="mb-1 text-xs text-gray-400 uppercase tracking-wide">时长</p>
              <p class="font-medium text-gray-800">{{ formatDuration(videoInfo.duration / videoInfo.timescale) }}</p>
            </div>
            <div class="rounded-lg bg-gray-50 px-4 py-3">
              <p class="mb-1 text-xs text-gray-400 uppercase tracking-wide">品牌</p>
              <p class="font-medium text-gray-800">{{ videoInfo.brands?.join(', ') || '--' }}</p>
            </div>
            <div class="rounded-lg bg-gray-50 px-4 py-3">
              <p class="mb-1 text-xs text-gray-400 uppercase tracking-wide">MIME</p>
              <p class="font-mono text-sm font-medium text-gray-800">{{ videoInfo.mime || '--' }}</p>
            </div>
            <div class="rounded-lg bg-gray-50 px-4 py-3">
              <p class="mb-1 text-xs text-gray-400 uppercase tracking-wide">分片</p>
              <p class="font-medium text-gray-800">{{ videoInfo.isFragmented ? '是' : '否' }}</p>
            </div>
          </div>
        </div>

        <!-- Tracks -->
        <div v-if="videoInfo.tracks?.length" class="rounded-2xl bg-white p-6 shadow-lg">
          <h2 class="mb-5 text-xl font-semibold text-gray-800">
            轨道信息
            <span class="ml-2 text-sm font-normal text-gray-400">共 {{ videoInfo.tracks.length }} 条</span>
          </h2>
          <div class="space-y-3">
            <div
              v-for="track in videoInfo.tracks"
              :key="track.id"
              class="rounded-xl bg-gray-50 p-5 transition-colors hover:bg-gray-100/80"
              :class="{
                'border-l-4 border-l-blue-500': track.type === 'video',
                'border-l-4 border-l-emerald-500': track.type === 'audio',
                'border-l-4 border-l-amber-500': track.type !== 'video' && track.type !== 'audio',
              }"
            >
              <!-- Track Header -->
              <div class="mb-3 flex items-center justify-between">
                <span class="font-semibold text-gray-700">Track #{{ track.id }}</span>
                <span
                  class="rounded-full px-3 py-0.5 text-xs font-medium"
                  :class="{
                    'bg-blue-100 text-blue-700': track.type === 'video',
                    'bg-emerald-100 text-emerald-700': track.type === 'audio',
                    'bg-amber-100 text-amber-700': track.type !== 'video' && track.type !== 'audio',
                  }"
                >
                  {{ getTrackTypeLabel(track.type) }}
                </span>
              </div>

              <!-- Track Details -->
              <div class="grid grid-cols-2 gap-x-6 gap-y-2 text-sm sm:grid-cols-3">
                <div class="flex justify-between sm:block">
                  <span class="text-gray-400">编解码器</span>
                  <span class="ml-2 font-medium text-gray-700 sm:ml-0 sm:mt-0.5 sm:block">{{ track.codec || '--' }}</span>
                </div>

                <template v-if="track.type === 'video' && track.video">
                  <div class="flex justify-between sm:block">
                    <span class="text-gray-400">分辨率</span>
                    <span class="ml-2 font-medium text-gray-700 sm:ml-0 sm:mt-0.5 sm:block">{{ track.video.width }} x {{ track.video.height }}</span>
                  </div>
                  <div v-if="track.video.framerate" class="flex justify-between sm:block">
                    <span class="text-gray-400">帧率</span>
                    <span class="ml-2 font-medium text-gray-700 sm:ml-0 sm:mt-0.5 sm:block">{{ track.video.framerate.toFixed(2) }} fps</span>
                  </div>
                  <div v-if="track.video.bit_depth" class="flex justify-between sm:block">
                    <span class="text-gray-400">位深</span>
                    <span class="ml-2 font-medium text-gray-700 sm:ml-0 sm:mt-0.5 sm:block">{{ track.video.bit_depth }} bit</span>
                  </div>
                </template>

                <template v-if="track.type === 'audio' && track.audio">
                  <div v-if="track.audio.sample_rate" class="flex justify-between sm:block">
                    <span class="text-gray-400">采样率</span>
                    <span class="ml-2 font-medium text-gray-700 sm:ml-0 sm:mt-0.5 sm:block">{{ track.audio.sample_rate }} Hz</span>
                  </div>
                  <div v-if="track.audio.channels" class="flex justify-between sm:block">
                    <span class="text-gray-400">声道</span>
                    <span class="ml-2 font-medium text-gray-700 sm:ml-0 sm:mt-0.5 sm:block">{{ track.audio.channels }}</span>
                  </div>
                  <div v-if="track.audio.sample_size" class="flex justify-between sm:block">
                    <span class="text-gray-400">采样大小</span>
                    <span class="ml-2 font-medium text-gray-700 sm:ml-0 sm:mt-0.5 sm:block">{{ track.audio.sample_size }} bit</span>
                  </div>
                </template>

                <div class="flex justify-between sm:block">
                  <span class="text-gray-400">时长</span>
                  <span class="ml-2 font-medium text-gray-700 sm:ml-0 sm:mt-0.5 sm:block">{{ formatDuration(track.duration / track.timescale) }}</span>
                </div>
                <div v-if="track.nb_samples" class="flex justify-between sm:block">
                  <span class="text-gray-400">样本数</span>
                  <span class="ml-2 font-medium text-gray-700 sm:ml-0 sm:mt-0.5 sm:block">{{ track.nb_samples }}</span>
                </div>
                <div v-if="track.bitrate" class="flex justify-between sm:block">
                  <span class="text-gray-400">码率</span>
                  <span class="ml-2 font-medium text-gray-700 sm:ml-0 sm:mt-0.5 sm:block">{{ Math.round(track.bitrate / 1000) }} kbps</span>
                </div>
                <div v-if="track.language" class="flex justify-between sm:block">
                  <span class="text-gray-400">语言</span>
                  <span class="ml-2 font-medium text-gray-700 sm:ml-0 sm:mt-0.5 sm:block">{{ track.language }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
