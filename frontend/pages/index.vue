<script setup>
    const config = useRuntimeConfig()
    const { data: authorData } = await useFetch(`${config.public.apiUrl}/api/authors?id=1`)

    const author = computed(() => authorData.value?.data?.[0] || null)

    const { data: postsData, pending, error } = await useFetch(`${config.public.apiUrl}/api/blog-posts?populate=*`)

    const posts = computed(() => postsData.value?.data || [])
</script>


<template>
    <div>
        <div class="heading">
            <div v-if="author">
                <h1>My name is {{ author.name }} and this is my blog</h1>
                <p>{{author.biography}}</p>
            </div>

            <div v-else>
                <h1>Loading author...</h1>
            </div>
        </div>

        <hr />

        <div v-if="pending">
            Loading posts...
        </div>

        <div v-else-if="error">
            Error loading posts
        </div>

        <div v-else class="container">
            <div v-for="post in posts" :key="post.id">
                <PostLink :post="post" />
            </div>
        </div>
    </div>
</template>

<style scoped>
    .heading {
        margin-bottom: 30px;
    }

    .heading h1 {
        font-size: 28px;
        margin-bottom: 8px;
        color: #111827;
    }

    .heading p {
        color: #6b7280;
        line-height: 1.5;
    }

    .container {
        display: flex;
        flex-direction: column;
        gap: 12px;
        border: 10px solid #ce7aff;
        background-color: #ce7aff;
        border-radius: 12px;
    }
</style>