<script>
import PostList from './components/PostList.vue'

export default {
  components: { PostList },
  data() {
    return {
      posts: []
    }
  },
  methods: {
    async loadPosts() {
      const res = await fetch('https://newsapi.org/v2/everything?q=Apple&sortBy=publishedAt&apiKey=94da0000165b4d57bb72d01a399d4e35')
      const data = await res.json()
      this.posts = data.articles || []
    }
  },
  mounted() {
    this.loadPosts()
  }
}
</script>
<template>
  <div class="p-4 max-w-4xl mx-auto">
    <h1 class="text-2xl font-bold mb-4">Новости</h1>
    <PostList :posts="posts" />
  </div>
</template>
