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
          <slot 
            name="item"
            :item="item" 
            @heightChanged="heightChanged"
          />
        </div>
      </div>
    </div>
    <ScrollVertical
      :min="0"
      :max="sliderMax"
      :value="startIndex"
      :height="containerHeight"
      :thumbHeight="thumbHeight"
      @input="onSliderInput"
      style="margin-left: 8px"
    />
  </div>
</template>

<script>
import { debounce } from "@/js/helper";
import ScrollVertical from "./ScrollVertical.vue";

export default {
  name: "VirtualList",
  components: { ScrollVertical },
  props: {
    items: {
      type: Array,
      default: () => [],
    },
    buffer: {
      type: Number,
      default: 5,
    },
    itemKey: {
      type: String,
      default: "id",
    },
    // Default estimated item height for unmeasured items
    estimatedItemHeight: {
      type: Number,
      default: 40,
    }
  },
  data() {
    return {
      startIndex: 0,
      itemHeights: [],
      totalHeight: 0,
      offsetToBottom: 0,
      containerHeight: 0,
      lastScrollTop: 0,

      //Test
      allowLoadingBottom: false,
    };
  },
  computed: {
    thumbHeight() {
      if (!this.totalHeight || this.totalHeight <= this.containerHeight) {
        // No scroll needed, thumb fills track
        return this.containerHeight;
      }
      // Clamp to a minimum size for usability
      return Math.max(
        this.estimatedItemHeight,
        (this.containerHeight * this.containerHeight) / this.totalHeight
      );
    },
    avgHeight() {
      return this.itemHeights.length
        ? this.itemHeights.reduce((a, b) => a + b, 0) / this.itemHeights.length
        : this.estimatedItemHeight;
    },
    visibleCount() {
      // Estimate with average height if not all measured yet
      const avg = this.itemHeights.length
        ? this.itemHeights.reduce((a, b) => a + b, 0) / this.itemHeights.length
        : this.estimatedItemHeight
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
      // If at the bottom, paddingBottom should be 0
      if (end >= this.items.length) return 0;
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
    heightChanged() {
      this.$nextTick(() => {
        this.measureHeights();
        // this.setScrollTop();
      });
    },
    updateContainerHeight() {
      this.$nextTick(() => {
        if (this.$refs.container) {
          this.containerHeight = this.$refs.container.clientHeight;
        }
      });
    },
    appendPlaceholderHeights(count, toBottom) {
      // Insert 'count' placeholder heights (e.g., 40) at the start
      if (toBottom) {
        this.itemHeights = this.itemHeights.concat(new Array(count).fill(this.estimatedItemHeight));
        return;
      }
      this.itemHeights = new Array(count).fill(this.estimatedItemHeight).concat(this.itemHeights);
    },
    getDirection() {
      const currentScrollTop = this.$refs.container.scrollTop;
      const direction =
        currentScrollTop > this.lastScrollTop
          ? "down"
          : currentScrollTop < this.lastScrollTop
          ? "up"
          : "none";
      this.lastScrollTop = currentScrollTop;
      return direction;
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
          // If list is short, just start at 0 and scroll to top
          if (this.items.length <= this.visibleCount) {
            this.startIndex = 0;
            this.$nextTick(() => {
              this.$refs.container.scrollTop = 0;
            });
            return;
          }
          // Usual logic for longer lists
          let sum = 0;
          let idx = this.items.length - 1;
          while (idx > 0 && sum < this.containerHeight) {
            sum += this.itemHeights[idx] || this.estimatedItemHeight;
            idx--;
          }
          this.startIndex = Math.max(0, idx + 1);
          this.setScrollIntoBottom();
        });
      });
    },
    setScrollIntoBottom() {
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
    onScroll: debounce(function () {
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
      const direction = this.getDirection();
      if (direction === "up" && idx <= 10) {
        this.onGetMore();
      }
      if (
        this.allowLoadingBottom &&
        direction === "down" &&
        this.startIndex + this.visibleCount >= this.items.length
      ) {
        this.onGetMore(true);
      }
      this.lastScrollTop = scrollTop;
    }, 6),
    setScrollTop() {
      const container = this.$refs.container;
      // Set scrollTop so that the distance from the bottom is 'offset'
      container.scrollTop =
        container.scrollHeight - container.clientHeight - this.offsetToBottom;
    },
    onGetMore(toBottom = false) {
      this.$emit("getMore", toBottom);
    },
    setOffsetToBottom(offset) {
      const container = this.$refs.container;
      // Set scrollTop so that the distance from the bottom is 'offset'
      container.scrollTop =
        container.scrollHeight - container.clientHeight - offset;
    },
    onSliderInput(val) {
      // If slider is at max, scroll to the very bottom and set startIndex accordingly
      if (val === this.sliderMax) {
        // Calculate the last possible startIndex so the last items fill the viewport
        const lastPossibleStart = Math.max(
          0,
          this.items.length - this.visibleCount
        );
        this.startIndex = lastPossibleStart;
        this.$nextTick(() => {
          const container = this.$refs.container;
          container.scrollTop = container.scrollHeight - container.clientHeight;
        });
      } else {
        this.startIndex = val;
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
    jumpToItemById(id) {
      const idx = this.items.findIndex((item) => item[this.itemKey] === id);
      if (idx === -1) return;

      // If the item is near the end, adjust startIndex so the last items fill the viewport
      let startIdx = idx;
      const lastPossibleStart = Math.max(
        0,
        this.items.length - this.visibleCount
      );
      if (startIdx > lastPossibleStart) {
        startIdx = lastPossibleStart;
      }

      this.startIndex = startIdx;
      this.$nextTick(() => {
        // If jumping to the very end, scroll to the bottom
        if (startIdx === lastPossibleStart) {
          const container = this.$refs.container;
          container.scrollTop = container.scrollHeight - container.clientHeight;
        } else {
          const scrollTop = this.itemHeights
            .slice(0, startIdx)
            .reduce((a, b) => a + b, 0);
          this.$refs.container.scrollTop = scrollTop;
        }
      });
    },
  },
};
</script>

<style scoped>
.virtual-list {
  scrollbar-width: none;
  -ms-overflow-style: none;
}
.virtual-list::-webkit-scrollbar {
  display: none;
}
.virtual-list-item {
  box-sizing: border-box;
  display: flex;
  align-items: center;
  padding: 0 8px;
}
</style>
