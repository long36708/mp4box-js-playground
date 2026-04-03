<script setup>
import { ref } from 'vue'
import { createFile } from 'mp4box'

const fileInput = ref(null)
const videoInfo = ref(null)
const loading = ref(false)
const error = ref('')
const fileName = ref('')
const fileSize = ref(0)
const parseTime = ref(0)

const selectFile = () => {
  fileInput.value?.click()
}

const handleFileChange = async (event) => {
  const file = event.target.files[0]
  if (!file) return

  loading.value = true
  error.value = ''
  videoInfo.value = null
  parseTime.value = 0
  fileName.value = file.name
  fileSize.value = file.size

  try {
    const startTime = performance.now()
    const info = await parseVideoFile(file)
    const endTime = performance.now()
    parseTime.value = Math.round(endTime - startTime)
    videoInfo.value = info
  } catch (err) {
    error.value = '解析视频失败：' + (err.message || err)
  } finally {
    loading.value = false
  }
}

const parseVideoFile = (file) => {
  return new Promise((resolve, reject) => {
    const mp4boxfile = createFile()

    mp4boxfile.onError = (e) => reject(new Error(e))
    
    let videoInfo = null
    
    mp4boxfile.onReady = (info) => {
      videoInfo = info
      // 解析 moov 完成后，尝试获取每个 track 的样本数（即帧数）
      if (mp4boxfile.moov) {
        videoInfo.tracks.forEach(track => {
          const trak = mp4boxfile.moov.traks.find(t => t.tkhd.track_id === track.id)
          if (trak && trak.mdia && trak.mdia.minf && trak.mdia.minf.stbl) {
            const stsd = trak.mdia.minf.stbl.stsd
            if (stsd && stsd.entries && stsd.entries.length > 0) {
              // 对于视频轨道，样本数就是帧数
              const sampleCount = trak.mdia.minf.stbl.stsz?.sample_count || 0
              if (sampleCount > 0 && track.type === 'video') {
                track.total_frames = sampleCount
              }
            }
          }
        })
      }
      resolve(videoInfo)
    }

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
    <div class="mx-auto max-w-7xl px-4 py-8">
      <!-- Header -->
      <h1 class="mb-6 text-center text-2xl font-semibold text-white tracking-tight sm:text-3xl">
        MP4 视频信息读取工具
      </h1>
      <p class="mb-8 text-center text-sm text-white/90 sm:text-base">
        基于 MP4Box.js，支持多种视频封装格式和编码格式的解析
      </p>

      <!-- Upload Area -->
      <div
        class="group cursor-pointer rounded-xl bg-white p-6 text-center shadow-lg transition-all duration-300 hover:-translate-y-1 hover:shadow-xl sm:p-8"
        @click="selectFile"
      >
        <input
          ref="fileInput"
          type="file"
          accept=".mp4,.mov,.m4v,.3gp,.mkv,.webm,.m4a,.avif,.heic,.mj2,.caf"
          class="hidden"
          @change="handleFileChange"
        />
        <div class="mb-3 text-indigo-400 transition-colors group-hover:text-indigo-500">
          <svg class="mx-auto h-10 w-10 sm:h-12 sm:w-12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
            <path stroke-linecap="round" stroke-linejoin="round"
              d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4M17 8l-5-5-5 5M12 3v12" />
          </svg>
        </div>
        <p class="text-sm font-medium text-gray-700 sm:text-base">点击选择视频文件</p>
        <p class="mt-2 text-xs text-gray-400 sm:text-sm">支持 MP4, MOV, M4V, 3GP, MKV, WebM, M4A, AVIF, HEIC 等</p>
      </div>

      <!-- Loading -->
      <div v-if="loading" class="py-8 text-center text-white">
        <div class="mx-auto mb-3 h-8 w-8 animate-spin rounded-full border-4 border-white/30 border-t-white" />
        <p>正在解析视频...</p>
      </div>

      <!-- Error -->
      <div v-if="error" class="mt-4 rounded-xl bg-red-500/90 px-5 py-4 text-white backdrop-blur">
        {{ error }}
      </div>

      <!-- Video Info -->
      <div v-if="videoInfo" class="mt-4 space-y-4 sm:space-y-6">
        <!-- Supported Formats Info -->
        <div class="rounded-2xl bg-white/95 p-4 shadow-lg backdrop-blur sm:p-6">
          <h2 class="mb-3 text-base font-semibold text-gray-800 sm:text-lg">支持的格式</h2>
          
          <!-- Container Formats -->
          <div class="mb-4">
            <h3 class="mb-2 text-xs font-medium text-gray-500 uppercase tracking-wide sm:text-sm">封装格式</h3>
            <div class="flex flex-wrap gap-1.5 sm:gap-2">
              <span class="rounded-md bg-blue-50 px-2 py-1 text-xs font-medium text-blue-700 sm:px-2.5 sm:py-1.5 sm:text-sm">MP4</span>
              <span class="rounded-md bg-blue-50 px-2 py-1 text-xs font-medium text-blue-700 sm:px-2.5 sm:py-1.5 sm:text-sm">MOV</span>
              <span class="rounded-md bg-blue-50 px-2 py-1 text-xs font-medium text-blue-700 sm:px-2.5 sm:py-1.5 sm:text-sm">M4V</span>
              <span class="rounded-md bg-blue-50 px-2 py-1 text-xs font-medium text-blue-700 sm:px-2.5 sm:py-1.5 sm:text-sm">M4A</span>
              <span class="rounded-md bg-blue-50 px-2 py-1 text-xs font-medium text-blue-700 sm:px-2.5 sm:py-1.5 sm:text-sm">3GP</span>
              <span class="rounded-md bg-blue-50 px-2 py-1 text-xs font-medium text-blue-700 sm:px-2.5 sm:py-1.5 sm:text-sm">AVIF</span>
              <span class="rounded-md bg-blue-50 px-2 py-1 text-xs font-medium text-blue-700 sm:px-2.5 sm:py-1.5 sm:text-sm">HEIC</span>
              <span class="rounded-md bg-blue-50 px-2 py-1 text-xs font-medium text-blue-700 sm:px-2.5 sm:py-1.5 sm:text-sm">MKV</span>
              <span class="rounded-md bg-blue-50 px-2 py-1 text-xs font-medium text-blue-700 sm:px-2.5 sm:py-1.5 sm:text-sm">WebM</span>
            </div>
          </div>

          <!-- Video Codecs -->
          <div class="mb-4">
            <h3 class="mb-2 text-xs font-medium text-gray-500 uppercase tracking-wide sm:text-sm">视频编码</h3>
            <div class="flex flex-wrap gap-1.5 sm:gap-2">
              <span class="rounded-md bg-purple-50 px-2 py-1 text-xs font-medium text-purple-700 sm:px-2.5 sm:py-1.5 sm:text-sm">H.264/AVC</span>
              <span class="rounded-md bg-purple-50 px-2 py-1 text-xs font-medium text-purple-700 sm:px-2.5 sm:py-1.5 sm:text-sm">H.265/HEVC</span>
              <span class="rounded-md bg-purple-50 px-2 py-1 text-xs font-medium text-purple-700 sm:px-2.5 sm:py-1.5 sm:text-sm">AV1</span>
              <span class="rounded-md bg-purple-50 px-2 py-1 text-xs font-medium text-purple-700 sm:px-2.5 sm:py-1.5 sm:text-sm">VP8</span>
              <span class="rounded-md bg-purple-50 px-2 py-1 text-xs font-medium text-purple-700 sm:px-2.5 sm:py-1.5 sm:text-sm">VP9</span>
              <span class="rounded-md bg-purple-50 px-2 py-1 text-xs font-medium text-purple-700 sm:px-2.5 sm:py-1.5 sm:text-sm">MPEG-4</span>
              <span class="rounded-md bg-purple-50 px-2 py-1 text-xs font-medium text-purple-700 sm:px-2.5 sm:py-1.5 sm:text-sm">MJPEG</span>
            </div>
          </div>

          <!-- Audio Codecs -->
          <div class="mb-4">
            <h3 class="mb-2 text-xs font-medium text-gray-500 uppercase tracking-wide sm:text-sm">音频编码</h3>
            <div class="flex flex-wrap gap-1.5 sm:gap-2">
              <span class="rounded-md bg-emerald-50 px-2 py-1 text-xs font-medium text-emerald-700 sm:px-2.5 sm:py-1.5 sm:text-sm">AAC</span>
              <span class="rounded-md bg-emerald-50 px-2 py-1 text-xs font-medium text-emerald-700 sm:px-2.5 sm:py-1.5 sm:text-sm">AC-3</span>
              <span class="rounded-md bg-emerald-50 px-2 py-1 text-xs font-medium text-emerald-700 sm:px-2.5 sm:py-1.5 sm:text-sm">EC-3</span>
              <span class="rounded-md bg-emerald-50 px-2 py-1 text-xs font-medium text-emerald-700 sm:px-2.5 sm:py-1.5 sm:text-sm">MP3</span>
              <span class="rounded-md bg-emerald-50 px-2 py-1 text-xs font-medium text-emerald-700 sm:px-2.5 sm:py-1.5 sm:text-sm">Opus</span>
              <span class="rounded-md bg-emerald-50 px-2 py-1 text-xs font-medium text-emerald-700 sm:px-2.5 sm:py-1.5 sm:text-sm">FLAC</span>
              <span class="rounded-md bg-emerald-50 px-2 py-1 text-xs font-medium text-emerald-700 sm:px-2.5 sm:py-1.5 sm:text-sm">ALAC</span>
              <span class="rounded-md bg-emerald-50 px-2 py-1 text-xs font-medium text-emerald-700 sm:px-2.5 sm:py-1.5 sm:text-sm">Vorbis</span>
            </div>
          </div>

          <!-- Subtitle Formats -->
          <div>
            <h3 class="mb-2 text-xs font-medium text-gray-500 uppercase tracking-wide sm:text-sm">字幕格式</h3>
            <div class="flex flex-wrap gap-1.5 sm:gap-2">
              <span class="rounded-md bg-amber-50 px-2 py-1 text-xs font-medium text-amber-700 sm:px-2.5 sm:py-1.5 sm:text-sm">WebVTT</span>
              <span class="rounded-md bg-amber-50 px-2 py-1 text-xs font-medium text-amber-700 sm:px-2.5 sm:py-1.5 sm:text-sm">TTML</span>
              <span class="rounded-md bg-amber-50 px-2 py-1 text-xs font-medium text-amber-700 sm:px-2.5 sm:py-1.5 sm:text-sm">Text</span>
            </div>
          </div>
        </div>

        <!-- Basic Info -->
        <div class="rounded-2xl bg-white p-6 shadow-lg">
          <h2 class="mb-4 text-lg font-semibold text-gray-800">基本信息</h2>
          <div class="grid grid-cols-2 gap-3 sm:grid-cols-4 md:grid-cols-6">
            <div class="rounded-lg bg-gray-50 px-3 py-2.5">
              <p class="mb-0.5 text-xs text-gray-400 uppercase tracking-wide">文件名</p>
              <p class="truncate text-sm font-medium text-gray-800" :title="fileName">{{ fileName }}</p>
            </div>
            <div class="rounded-lg bg-gray-50 px-3 py-2.5">
              <p class="mb-0.5 text-xs text-gray-400 uppercase tracking-wide">大小</p>
              <p class="text-sm font-medium text-gray-800">{{ formatFileSize(fileSize) }}</p>
            </div>
            <div class="rounded-lg bg-gray-50 px-3 py-2.5">
              <p class="mb-0.5 text-xs text-gray-400 uppercase tracking-wide">时长</p>
              <p class="text-sm font-medium text-gray-800">{{ formatDuration(videoInfo.duration / videoInfo.timescale) }}</p>
            </div>
            <div class="rounded-lg bg-gray-50 px-3 py-2.5">
              <p class="mb-0.5 text-xs text-gray-400 uppercase tracking-wide">品牌</p>
              <p class="text-sm font-medium text-gray-800">{{ videoInfo.brands?.join(', ') || '--' }}</p>
            </div>
            <div class="rounded-lg bg-gray-50 px-3 py-2.5">
              <p class="mb-0.5 text-xs text-gray-400 uppercase tracking-wide">MIME</p>
              <p class="truncate text-xs font-mono font-medium text-gray-800" :title="videoInfo.mime">{{ videoInfo.mime || '--' }}</p>
            </div>
            <div class="rounded-lg bg-gray-50 px-3 py-2.5">
              <p class="mb-0.5 text-xs text-gray-400 uppercase tracking-wide">分片</p>
              <p class="text-sm font-medium text-gray-800">{{ videoInfo.isFragmented ? '是' : '否' }}</p>
            </div>
            <div class="rounded-lg bg-gray-50 px-3 py-2.5">
              <p class="mb-0.5 text-xs text-gray-400 uppercase tracking-wide">耗时</p>
              <p class="text-sm font-medium text-gray-800">{{ parseTime }} ms</p>
            </div>
          </div>
        </div>

        <!-- Tracks -->
        <div v-if="videoInfo.tracks?.length" class="rounded-2xl bg-white p-6 shadow-lg">
          <h2 class="mb-4 text-lg font-semibold text-gray-800">
            轨道信息
            <span class="ml-2 text-sm font-normal text-gray-400">共 {{ videoInfo.tracks.length }} 条</span>
          </h2>
          <div class="grid gap-4 sm:grid-cols-2">
            <div
              v-for="track in videoInfo.tracks"
              :key="track.id"
              class="rounded-xl bg-gray-50 p-4 transition-colors hover:bg-gray-100/80"
              :class="{
                'border-l-4 border-l-blue-500': track.type === 'video',
                'border-l-4 border-l-emerald-500': track.type === 'audio',
                'border-l-4 border-l-amber-500': track.type !== 'video' && track.type !== 'audio',
              }"
            >
              <!-- Track Header -->
              <div class="mb-3 flex items-center justify-between">
                <span class="text-sm font-semibold text-gray-700">Track #{{ track.id }}</span>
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
              <div class="grid grid-cols-2 gap-x-4 gap-y-1.5 text-xs">
                <div class="flex justify-between">
                  <span class="text-gray-400">编解码器</span>
                  <span class="ml-2 font-medium text-gray-700">{{ track.codec || '--' }}</span>
                </div>

                <template v-if="track.type === 'video' && track.video">
                  <div class="flex justify-between">
                    <span class="text-gray-400">分辨率</span>
                    <span class="ml-2 font-medium text-gray-700">{{ track.video.width }} x {{ track.video.height }}</span>
                  </div>
                  <div v-if="track.video.framerate" class="flex justify-between">
                    <span class="text-gray-400">帧率</span>
                    <span class="ml-2 font-medium text-gray-700">{{ track.video.framerate.toFixed(2) }} fps</span>
                  </div>
                  <div v-if="track.video.bit_depth" class="flex justify-between">
                    <span class="text-gray-400">位深</span>
                    <span class="ml-2 font-medium text-gray-700">{{ track.video.bit_depth }} bit</span>
                  </div>
                </template>

                <template v-if="track.type === 'audio' && track.audio">
                  <div v-if="track.audio.sample_rate" class="flex justify-between">
                    <span class="text-gray-400">采样率</span>
                    <span class="ml-2 font-medium text-gray-700">{{ track.audio.sample_rate }} Hz</span>
                  </div>
                  <div v-if="track.audio.channels" class="flex justify-between">
                    <span class="text-gray-400">声道</span>
                    <span class="ml-2 font-medium text-gray-700">{{ track.audio.channels }}</span>
                  </div>
                  <div v-if="track.audio.sample_size" class="flex justify-between">
                    <span class="text-gray-400">采样大小</span>
                    <span class="ml-2 font-medium text-gray-700">{{ track.audio.sample_size }} bit</span>
                  </div>
                </template>

                <div class="flex justify-between">
                  <span class="text-gray-400">时长</span>
                  <span class="ml-2 font-medium text-gray-700">{{ formatDuration(track.duration / track.timescale) }}</span>
                </div>
                <div v-if="track.nb_samples" class="flex justify-between">
                  <span class="text-gray-400">样本数</span>
                  <span class="ml-2 font-medium text-gray-700">{{ track.nb_samples }}</span>
                </div>
                <div v-if="track.total_frames" class="flex justify-between">
                  <span class="text-gray-400">总帧数</span>
                  <span class="ml-2 font-medium text-gray-700">{{ track.total_frames }}</span>
                </div>
                <div v-if="track.bitrate" class="flex justify-between">
                  <span class="text-gray-400">码率</span>
                  <span class="ml-2 font-medium text-gray-700">{{ Math.round(track.bitrate / 1000) }} kbps</span>
                </div>
                <div v-if="track.language" class="flex justify-between">
                  <span class="text-gray-400">语言</span>
                  <span class="ml-2 font-medium text-gray-700">{{ track.language }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
