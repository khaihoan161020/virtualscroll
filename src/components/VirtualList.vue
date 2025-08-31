<template>
  <div style="display: flex; height: 100%" class="">
    <div
      ref="container"
      class="virtual-list"
      @scroll="onScroll"
      :style="{ overflowY: 'auto', height: '100%', flex: 1 }"
    >
      <div
        :style="{
          paddingTop: paddingTop + 'px',
          paddingBottom: paddingBottom + 'px',
        }"
        ref="innerRef"
      >
        <div
          v-for="(item, idx) in visibleItems"
          :key="startIndex + idx"
          class="virtual-list-item"
          ref="items"
          ref-in-for
        >
          <ItemTest :item="item" />
        </div>
      </div>
    </div>
    {{ items.length }}
    {{ startIndex }}
    {{ visibleCount }}
    {{ offsetToBottom }}
    {{ containerHeight }}
    <ScrollVertical
      :min="0"
      :max="sliderMax"
      :value="startIndex"
      :height="containerHeight"
      :thumbHeight="
        Math.max(40, containerHeight * (containerHeight / totalHeight))
      "
      @input="onSliderInput"
      style="margin-left: 8px"
    />
  </div>
</template>

<script>
import ItemTest from "./ItemTest.vue";
import ScrollVertical from "./ScrollVertical.vue";

export default {
  name: "VirtualList",
  components: { ItemTest, ScrollVertical },
  props: {
    items: {
      type: Array,
      default: () => [],
    },
    buffer: {
      type: Number,
      default: 5,
    },
  },
  data() {
    return {
      startIndex: 0,
      itemHeights: [],
      totalHeight: 0,
      offsetToBottom: 0,
      containerHeight: 0,
    };
  },
  computed: {
    avgHeight() {
      return this.itemHeights.length
        ? this.itemHeights.reduce((a, b) => a + b, 0) / this.itemHeights.length
        : 40;
    },
    visibleCount() {
      // Estimate with average height if not all measured yet
      const avg = this.itemHeights.length
        ? this.itemHeights.reduce((a, b) => a + b, 0) / this.itemHeights.length
        : 40;
      return Math.ceil(this.containerHeight / avg) + this.buffer;
    },
    visibleItems() {
      return this.items.slice(
        this.startIndex,
        this.startIndex + this.visibleCount
      );
    },
    paddingTop() {
      return this.itemHeights
        .slice(0, this.startIndex)
        .reduce((a, b) => a + b, 0);
    },
    paddingBottom() {
      const end = this.startIndex + this.visibleCount;
      return this.itemHeights.slice(end).reduce((a, b) => a + b, 0);
    },
    sliderMax() {
      // The max startIndex that still shows a full viewport
      if (!this.itemHeights.length) return 0;
      let sum = 0;
      let idx = this.items.length - 1;
      while (idx > 0 && sum < this.containerHeight) {
        sum += this.itemHeights[idx] || this.avgHeight;
        idx--;
      }
      return Math.max(0, idx + 1);
    },
  },
  watch: {
    items: {
      handler() {
        this.$nextTick(this.measureHeights);
      },
      immediate: true,
    },
    startIndex() {
      this.$nextTick(this.measureHeights);
    },
  },
  mounted() {
    this.updateContainerHeight();
    window.addEventListener("resize", this.updateContainerHeight);
    this.setInitPosition();
  },
  beforeDestroy() {
    window.removeEventListener("resize", this.updateContainerHeight);
  },
  methods: {
    updateContainerHeight() {
      this.$nextTick(() => {
        if (this.$refs.container) {
          this.containerHeight = this.$refs.container.clientHeight;
        }
      });
    },
    appendPlaceholderHeights(count) {
      // Insert 'count' placeholder heights (e.g., 40) at the start
      this.itemHeights = new Array(count).fill(40).concat(this.itemHeights);
    },
    scrollIntoBottom(callback = () => {}) {
      setTimeout(() => {
        this.$nextTick(() => {
          this.$refs.container.scrollTop = this.$refs.innerRef.clientHeight;
          callback();
        });
      }, 10);
    },
    setInitPosition() {
      this.$nextTick(() => {
        this.measureHeights();
        this.$nextTick(() => {
          // Calculate total height
          // const total = this.itemHeights.reduce((a, b) => a + b, 0);
          // Find the startIndex so the last items are visible
          let sum = 0;
          let idx = this.items.length - 1;
          while (idx > 0 && sum < this.containerHeight) {
            sum += this.itemHeights[idx] || 40;
            idx--;
          }
          this.startIndex = Math.max(0, idx + 1);
          this.$nextTick(() => {
            setTimeout(() => {
              this.scrollIntoBottom(() => {
                this.scrollIntoBottom(() => {
                  this.scrollIntoBottom(() => {
                    this.scrollIntoBottom(() => {});
                  });
                });
              });
            }, 200);
            // Set scroll to bottom
          });
        });
      });
    },
    measureHeights() {
      // Only measure visible items
      const nodes = this.$refs.items || [];
      for (let i = 0; i < nodes.length; i++) {
        const idx = this.startIndex + i;
        const el = nodes[i];
        if (el && el.offsetHeight) {
          this.$set(this.itemHeights, idx, el.offsetHeight);
        }
      }

      // Calculate total height
      this.totalHeight = this.itemHeights.reduce((a, b) => a + b, 0);
    },
    onScroll() {
      const scrollTop = this.$refs.container.scrollTop;
      let sum = 0;
      let idx = 0;
      while (
        idx < this.itemHeights.length &&
        sum + this.itemHeights[idx] < scrollTop
      ) {
        sum += this.itemHeights[idx];
        idx++;
      }
      this.startIndex = idx;
      this.offsetToBottom = this.getOffsetToBottom();
      if (idx <= 10) {
        this.onGetMore();
      }
    },
    setScrollTop() {
      const container = this.$refs.container;
      // Set scrollTop so that the distance from the bottom is 'offset'
      container.scrollTop =
        container.scrollHeight - container.clientHeight - this.offsetToBottom;
    },
    onGetMore() {
      this.$emit("getMore");
    },
    setOffsetToBottom(offset) {
      const container = this.$refs.container;
      // Set scrollTop so that the distance from the bottom is 'offset'
      container.scrollTop =
        container.scrollHeight - container.clientHeight - offset;
    },
    onSliderInput(val) {
      this.startIndex = val;
      // If slider is at max, scroll to the very bottom
      if (val === this.sliderMax) {
        this.$nextTick(() => {
          const container = this.$refs.container;
          container.scrollTop = container.scrollHeight - container.clientHeight;
        });
      } else {
        // Otherwise, scroll to the calculated position
        const scrollTop = this.itemHeights
          .slice(0, val)
          .reduce((a, b) => a + b, 0);
        this.$refs.container.scrollTop = scrollTop;
      }
    },
    getOffsetToBottom() {
      const container = this.$refs.container;
      return (
        container.scrollHeight - (container.scrollTop + container.clientHeight)
      );
    },
  },
};
</script>

<style scoped>
.virtual-list {
  border: 1px solid #ccc;
  scrollbar-width: none;
  -ms-overflow-style: none;
}
.virtual-list::-webkit-scrollbar {
  display: none;
}
.virtual-list-item {
  box-sizing: border-box;
  border-bottom: 1px solid #eee;
  display: flex;
  align-items: center;
  padding: 0 8px;
}
</style>
