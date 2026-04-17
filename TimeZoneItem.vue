<template>
  <span
    class="tz-item"
    :class="{ 'tz-item--pending': isPending }"
    :title="nativeTitle"
    @mouseenter="handleMouseEnter"
  >
    <span class="tz-item__text">{{ displayText || emptyText }}</span>
    <span v-if="showDstBadge && isDst" class="tz-item__dst">DST</span>

    <!-- Tooltip -->
    <div v-if="tooltipVisible" class="tz-item__tooltip" :style="tooltipStyle">
      <div class="tz-item__tooltip-main">{{ tooltipData.main }}</div>
      <div class="tz-item__tooltip-meta" v-if="tooltipData.meta">{{ tooltipData.meta }}</div>
      <div class="tz-item__tooltip-rule" v-if="tooltipData.rule">{{ tooltipData.rule }}</div>
    </div>
  </span>
</template>

<script>
export default {
  name: 'TimeZoneItem',

  props: {
    /** 时间值 */
    time: {
      type: [Date, String, Number],
      default: null
    },
    /** 目标 IANA 时区 */
    toTimeZone: {
      type: String,
      default: 'Asia/Shanghai'
    },
    /** 来源 IANA 时区 */
    fromTimeZone: {
      type: String,
      default: 'Asia/Shanghai'
    },
    /** 展示精度: day / hour / minute / second */
    precision: {
      type: String,
      default: 'minute'
    },
    /** 简单模式：只显示时间+偏移 */
    simple: {
      type: Boolean,
      default: true
    },
    /** 是否启用 tooltip */
    tooltip: {
      type: Boolean,
      default: true
    },
    /** 外层标签 */
    tag: {
      type: String,
      default: 'span'
    },
    /** 空值占位 */
    emptyText: {
      type: String,
      default: '-'
    },
    /** Pending 占位文本 */
    pendingText: {
      type: String,
      default: ''
    },
    /** 是否显示原生 title */
    showTitle: {
      type: Boolean,
      default: false
    },
    /** 是否显示 DST 徽标 */
    showDstBadge: {
      type: Boolean,
      default: true
    },
    /** 默认 locale */
    locale: {
      type: String,
      default: 'en-US'
    }
  },

  data() {
    return {
      tooltipVisible: false,
      tooltipStyle: {},
      tooltipData: {},
      isPending: false,
      formatterCache: new Map()
    }
  },

  computed: {
    parsedDate() {
      if (!this.time) return null
      return this.parseDate(this.time)
    },

    displayText() {
      if (!this.parsedDate) return ''
      return this.getFormatter().format(this.parsedDate)
    },

    nativeTitle() {
      return this.showTitle ? this.displayText : ''
    },

    isDst() {
      if (!this.parsedDate || !this.toTimeZone) return false
      return this.checkDst(this.toTimeZone, this.parsedDate)
    }
  },

  methods: {
    parseDate(time) {
      if (time instanceof Date) return time
      if (typeof time === 'number') return new Date(time)
      if (typeof time === 'string') return new Date(time)
      return null
    },

    getFormatter() {
      const key = `${this.locale}-${this.precision}`
      if (!this.formatterCache.has(key)) {
        const options = this.getFormatOptions()
        this.formatterCache.set(key, new Intl.DateTimeFormat(this.locale, options))
      }
      return this.formatterCache.get(key)
    },

    getFormatOptions() {
      const map = {
        day: { dateStyle: 'short' },
        hour: { dateStyle: 'short', timeStyle: 'short' },
        minute: { year: 'numeric', month: '2-digit', day: '2-digit', hour: '2-digit', minute: '2-digit' },
        second: { year: 'numeric', month: '2-digit', day: '2-digit', hour: '2-digit', minute: '2-digit', second: '2-digit' }
      }
      return map[this.precision] || map.minute
    },

    handleMouseEnter(event) {
      if (!this.tooltip || !this.parsedDate) return

      // Tooltip 内容
      const mainText = this.displayText
      const metaLine = `${this.toTimeZone} (GMT${this.getGmtOffset(this.toTimeZone, this.parsedDate)})`
      const ruleText = this.isDst ? 'DST in effect' : null

      this.tooltipData = {
        main: mainText,
        meta: metaLine,
        rule: ruleText
      }

      // Tooltip 位置
      const rect = event.target.getBoundingClientRect()
      this.tooltipStyle = {
        position: 'fixed',
        left: rect.left + 'px',
        top: (rect.bottom + 8) + 'px',
        zIndex: 9999
      }
      this.tooltipVisible = true

      // 鼠标移出隐藏
      const hideHandler = () => {
        this.tooltipVisible = false
        event.target.removeEventListener('mouseleave', hideHandler)
      }
      event.target.addEventListener('mouseleave', hideHandler)
    },

    getGmtOffset(timeZone, date) {
      try {
        const formatter = new Intl.DateTimeFormat('en-US', {
          timeZone: timeZone,
          timeZoneName: 'shortOffset'
        })
        const parts = formatter.formatToParts(date)
        const offsetPart = parts.find(p => p.type === 'timeZoneName')
        return offsetPart ? offsetPart.value.replace('GMT', '') : ''
      } catch {
        return ''
      }
    },

    checkDst(timeZone, date) {
      try {
        // 比较 1 月和 7 月的标准偏移
        const jan = new Date(date.getFullYear(), 0, 1)
        const jul = new Date(date.getFullYear(), 6, 1)
        const janOffset = this.getOffsetMinutes(timeZone, jan)
        const julOffset = this.getOffsetMinutes(timeZone, jul)
        const currentOffset = this.getOffsetMinutes(timeZone, date)

        // 较大的偏移是 DST（如果有的话）
        const dstOffset = Math.max(janOffset, julOffset)
        const stdOffset = Math.min(janOffset, julOffset)

        // 如果当前偏移等于较大偏移且不等于较小偏移，则为 DST
        return currentOffset === dstOffset && currentOffset !== stdOffset
      } catch {
        return false
      }
    },

    getOffsetMinutes(timeZone, date) {
      try {
        const formatter = new Intl.DateTimeFormat('en-US', {
          timeZone: timeZone,
          timeZoneName: 'longOffset'
        })
        const parts = formatter.formatToParts(date)
        const offsetPart = parts.find(p => p.type === 'timeZoneName')
        if (!offsetPart) return 0

        // 解析 GMT+8 或 GMT-5:30 格式
        const match = offsetPart.value.match(/GMT([+-])(\d+)(?::(\d+))?/)
        if (!match) return 0
        const sign = match[1] === '+' ? 1 : -1
        const hours = parseInt(match[2]) || 0
        const minutes = parseInt(match[3]) || 0
        return sign * (hours * 60 + minutes)
      } catch {
        return 0
      }
    }
  }
}
</script>

<style scoped>
.tz-item {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  cursor: pointer;
  position: relative;
}

.tz-item--pending {
  opacity: 0.5;
}

.tz-item__text {
  color: #e94560;
  font-family: monospace;
  font-size: 13px;
}

.tz-item__dst {
  background: #f0a500;
  color: #000;
  font-size: 10px;
  padding: 1px 4px;
  border-radius: 3px;
  font-weight: 500;
}

.tz-item__tooltip {
  position: fixed;
  background: #1a1a2e;
  border: 1px solid #333;
  border-radius: 6px;
  padding: 10px 14px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.5);
  max-width: 300px;
  pointer-events: none;
}

.tz-item__tooltip-main {
  font-size: 14px;
  font-weight: 500;
  color: #eee;
  margin-bottom: 4px;
}

.tz-item__tooltip-meta {
  font-size: 12px;
  color: #888;
  margin-bottom: 4px;
}

.tz-item__tooltip-rule {
  font-size: 12px;
  color: #f0a500;
}
</style>
