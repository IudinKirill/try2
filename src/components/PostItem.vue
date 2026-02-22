<template>
  <li class="border-b pb-3">
    <h3 class="font-semibold text-gray-800">
      <a :href="post.url" target="_blank" v-if="post.url !== '#'">{{ post.title }}</a>
      <span v-else>{{ post.title }}</span>
    </h3>
    <p class="text-sm text-gray-600">Автор: {{ post.author }}</p>
    <p class="mt-1">{{ post.description }}</p>
    <img v-if="post.urlToImage" :src="post.urlToImage" class="mt-2 w-full max-w-xs rounded">
  </li>
</template>

<script>
export default {
  props: ['post']
}
</script>