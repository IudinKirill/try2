<template>
  <ul class="space-y-4">
    <PostItem v-for="post in posts" :key="post.url" :post="post" />
  </ul>
</template>

<script>
import PostItem from './PostItem.vue'
export default {
  components: { PostItem },
  props: ['posts']
}
</script>