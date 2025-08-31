<template>
  <v-app>
    <div class="d-flex" style="height: 100vh">
      <div style="flex: 1; background-color: aliceblue" class="">
        <VirtualList ref="vlist" :items="items" @getMore="getMore" />
      </div>
      <div style="width: 400px">
        <v-btn small color="primary" class="ma-2" @click="onAddMoreMessage">
          Add more message
        </v-btn>
      </div>
    </div>
  </v-app>
</template>

<script>
import VirtualList from "./components/VirtualList.vue";
import { generateUUID } from "./js/helper";
export default {
  name: "App",
  components: {
    VirtualList,
  },
  data: () => ({
    items: new Array(40).fill({}),
  }),
  mounted() {
    this.items = this.generateItems(40, 0);
  },
  methods: {
    generateItems(count, startIndex = 0) {
      return new Array(count).fill({}).map((_, idx) => ({
        id: generateUUID(),
        name: `Item ${startIndex + idx + 1}`,
      }));
    },
    fakeGetmoreMessage() {
      const newItems = this.generateItems(20, this.items.length); 
      return new Promise((resolve) => {
        setTimeout(() => {
          resolve(newItems);
        }, 300);
      });
    },
    async onAddMoreMessage() {
      if (this.isLoading) return;
      const vlist = this.$refs.vlist;
      let scrollTop = 0;
      if (vlist && vlist.$refs && vlist.$refs.container) {
        scrollTop = vlist.$refs.container.scrollTop;
      }
      // Add new items
      this.isLoading = true;
      const newItems = await this.fakeGetmoreMessage();
      this.items = [...newItems, ...this.items];
      // Restore scrollTop after DOM updates
      vlist.appendPlaceholderHeights(newItems.length);
      this.$nextTick(() => {
        vlist.startIndex =  30;

        if (vlist && vlist.$refs) {
          console.log("Restoring scrollTop to:", scrollTop);
          vlist.setScrollTop()
          vlist.measureHeights()
          vlist.setScrollTop()

          this.isLoading = false;

        }
      });
    },
    getMore() {
      this.onAddMoreMessage();
    },
  },
};
</script>
