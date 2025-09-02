<template>
  <v-app>
    <div class="d-flex" style="height: 100vh">
      <div style="flex: 1; background-color: aliceblue" class="">
        <VirtualScrollList ref="vlist" :items="items" @getMore="getMore" >
          <template #item="{ item }">
            <MessageItem :item="item" />
          </template> 
        </VirtualScrollList>
      </div>
      <div class="d-flex flex-column" style="width: 400px">
        <v-btn small color="primary" class="ma-2" @click="onAddMoreMessage">
          Add more message
        </v-btn>
        <div class="d-flex align-center">
          <v-text-field
            label="Jump to item id"
            v-model="jumpId"
            outlined
            dense
            hide-details
            class="ma-2"
          ></v-text-field>
          <v-btn small color="primary" class="ma-2" @click="jumpIntoMessage">
            Get more
          </v-btn>  

        </div>
        <v-btn @click="scrollToBottom">
          scroll to bottom
        </v-btn>
        <v-switch
          v-model="allowLoadingBottom"
          label="allowLoadingBottom..."
          class="ma-2"
          @change="onAllowLoadingBottom"
        ></v-switch>
      </div>
    </div>
  </v-app>
</template>

<script>
import VirtualScrollList from "./components/VirtualScrollList.vue";
import MessageItem from "./components/MessageItem.vue";
import { generateUUID } from "./js/helper";
export default {
  name: "App",
  components: {
    VirtualScrollList,
    MessageItem
  },
  data: () => ({
    items: [],
    jumpId: '',
    allowLoadingBottom: false
  }),
  mounted() {
    this.items = this.generateItems(20, 0);
  },
  methods: {
    generateRandomText() {
      const words = Math.floor(Math.random() * 20) + 5; // 5 to 25 words
      let text = "lorem";
      for (let i = 0; i < words; i++) {
        text += " " + Math.random().toString(36).substring(2, 5);
      }
      return text + "...";
    },
    generateItems(count, startIndex = 0) {
      return new Array(count).fill({}).map((_, idx) => ({
        id: generateUUID(),
        name: `Item ${startIndex + idx + 1}`,
        text: this.generateRandomText(),
        haveImage: Math.random() < 0.3, // 30% chance to have an image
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
    async onAddMoreMessage(toBottom = false) {
       /* eslint-disable */ 
      if (this.isLoading) return;
      const vlist = this.$refs.vlist;
      let scrollTop = 0;
      if (vlist && vlist.$refs && vlist.$refs.container) {
        scrollTop = vlist.$refs.container.scrollTop;
      }
      // Add new items
      this.isLoading = true;
      const newItems = await this.fakeGetmoreMessage();
      if (toBottom) {
        this.items = [...this.items, ...newItems];
      }
      else {
        this.items = [...newItems, ...this.items];
      }
      // Restore scrollTop after DOM updates
      vlist.appendPlaceholderHeights(newItems.length, toBottom);
      this.$nextTick(() => {
        if (!toBottom)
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
    getMore(toBottom) {
      this.onAddMoreMessage(toBottom);
    },
    jumpIntoMessage() {
      this.$refs.vlist.jumpToItemById(this.jumpId)
    },
    scrollToBottom() {
      this.$refs.vlist.setScrollIntoBottom()
    },
    onAllowLoadingBottom() {
      this.$refs.vlist.allowLoadingBottom = this.allowLoadingBottom;
    }
  },
};
</script>
