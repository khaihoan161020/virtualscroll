<template>
    <div 
        style="width: 100%;"
        :style="{ background: '#f5f5f5' }"
        class="mb-4"
    >
        <div>{{ item.name }}</div>
        {{ item.text }}
    </div>
</template>

<script>
export default {
    props: {
        item: Object,
    },
    data() {
        return {
            randomHeight: 40 + Math.floor(Math.random() * 180) // Height between 40 and 120px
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
        }
    }
}
</script>

<style lang="scss" scoped>
</style>