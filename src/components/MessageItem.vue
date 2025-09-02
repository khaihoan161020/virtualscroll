<template>
    <div 
        style="width: 100%; gap: 12px"
        class="d-flex align-center py-2 mb-4"
    >
        <v-avatar size="32" color="blue lighten-2">{{ item.name.charAt(0).toUpperCase() }}</v-avatar>
        <div>
            <div>{{ item.text }}</div>
            <div class="green">HaveImage: {{ item.haveImage }}</div>
            <v-img 
                v-if="item.haveImage"
                :src="'https://picsum.photos/200/300?random=' + item.id" 
                max-width="100%"
                max-height="120"
                class="ml-2"
                @load="onload"
            ></v-img>
        </div>
    </div>
</template>

<script>
export default {
    props: {
        item: Object,
    },
    data() {
        return {
        };
    },
    mounted() {
        // You can also set randomHeight here if you want it to be dynamic on mount
        console.count("Item mount")
    },
    beforeDestroy() {
        console.count("Item unmount")
    },
    methods: {
        increaseHeight() {
            this.randomHeight += 20; // Increase height by 20px on each click
            this.$emit('heightChanged'); // Notify parent about height change if needed
        },
        onload() {
            console.log("Image loaded for item:", this.item.id);
            this.$emit('heightChanged'); // Notify parent about height change if needed
        }   
    }
}
</script>

<style lang="scss" scoped>
</style>