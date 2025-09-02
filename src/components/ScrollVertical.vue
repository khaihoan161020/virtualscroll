<template>
  <div class="slider-container">
    <div
      class="slider-track"
      :style="{ height: trackHeight + 'px' }"
      @mousedown="startDrag"
      ref="track"
    >
      <div
        class="slider-thumb"
        :style="{ top: thumbTop + 'px', height: thumbHeight + 'px' }"
        ref="thumb"
        @mousedown.stop.prevent="startThumbDrag"
      ></div>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    min: {
      type: Number,
      default: 0,
    },
    max: {
      type: Number,
      default: 100,
    },
    value: {
      type: Number,
      default: 0,
    },
    height: {
      type: Number,
      default: 200,
    },
    thumbHeight: {
      type: Number,
      default: 40,
    },
  },
  data() {
    return {
      dragging: false,
      startY: 0,
      startValue: 0,
    };
  },
  computed: {
    trackHeight() {
      return this.height;
    },
    thumbTop() {
      const range = this.max - this.min;
      if (range === 0) return 0;
      const percent = (this.value - this.min) / range;
      // Clamp thumbTop between 0 and (trackHeight - thumbHeight)
      const top = percent * (this.trackHeight - this.thumbHeight);
      return Math.max(0, Math.min(top, this.trackHeight - this.thumbHeight));
    },
  },
  methods: {
    startThumbDrag(e) {
      this.dragging = true;
      this.startY = e.clientY;
      this.startValue = this.value;
      document.addEventListener("mousemove", this.onDrag);
      document.addEventListener("mouseup", this.stopDrag);
    },
    onDrag(e) {
      if (!this.dragging) return;
      const deltaY = e.clientY - this.startY;
      const trackRange = this.trackHeight - this.thumbHeight;
      let percent = deltaY / trackRange;
      let newValue = this.startValue + percent * (this.max - this.min);
      newValue = Math.max(this.min, Math.min(this.max, newValue));
      this.$emit("input", Math.round(newValue));
    },
    stopDrag() {
      this.dragging = false;
      document.removeEventListener("mousemove", this.onDrag);
      document.removeEventListener("mouseup", this.stopDrag);
    },
    startDrag(e) {
      // Click on track to move thumb
      const rect = this.$refs.track.getBoundingClientRect();
      const y = e.clientY - rect.top;
      const trackRange = this.trackHeight - this.thumbHeight;
      let percent = (y - this.thumbHeight / 2) / trackRange;
      percent = Math.max(0, Math.min(1, percent));
      let newValue = this.min + percent * (this.max - this.min);
      this.$emit("input", Math.round(newValue));
    },
  },
  beforeDestroy() {
    document.removeEventListener("mousemove", this.onDrag);
    document.removeEventListener("mouseup", this.stopDrag);
  },
};
</script>

<style lang="scss" scoped>
.slider-container {
  width: 32px;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}
.slider-track {
  width: 8px;
  background: #eeeeee00;
  border-radius: 4px;
  position: relative;
  cursor: pointer;
}
.slider-thumb {
  position: absolute;
  left: -4px;
  width: 8px;
  background: #2196f3;
  border-radius: 8px;
  cursor: grab;
  transition: background 0.2s;
  box-shadow: 0 2px 8px rgba(33, 150, 243, 0.2);
}
.slider-thumb:active {
  background: #1976d2;
}
</style>