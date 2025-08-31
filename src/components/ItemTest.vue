<template>
    <div :style="{ height: randomHeight + 'px', background: '#f5f5f5', margin: '4px 0' }">
        {{ item.name }} ({{ randomHeight }}px)
        <div class="" style="background-color:aqua;">Test</div>
    </div>
</template>

<script>
export default {
    props: {
        item: Object,
    },
    data() {
        return {
            randomHeight: 40 + Math.floor(Math.random() * 80) // Height between 40 and 120px
        };
    },
    mounted() {
        // You can also set randomHeight here if you want it to be dynamic on mount
        console.log(`Item ${this.item.name} mounted with height:`, this.randomHeight);
    }
}
</script>

<style lang="scss" scoped>
</style>