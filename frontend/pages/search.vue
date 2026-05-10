<script setup>
    const search = ref("")
    const config = useRuntimeConfig()
    const { data, pending, error } = await useFetch(`${config.public.apiUrl}/api/blog-posts?populate=*`)

    const posts = computed(() => data.value?.data || [])

    const filteredPosts = computed(() => {
        return posts.value.filter(post => {

            const title = post.title?.toLowerCase() || ""
            const category = post.category?.name?.toLowerCase() || ""

            return (
                title.includes(search.value.toLowerCase()) ||
                category.includes(search.value.toLowerCase())
            )
        })
    })
</script>
<template>
    <div>
        <h1>Search Posts</h1>

        <input v-model="search" type="text" placeholder="Search by title or category" />

        <hr />

        <div v-if="pending">
            Loading...
        </div>

        <div v-else-if="error">
            Error loading posts
        </div>

        <div v-else-if="filteredPosts.length === 0">
            No posts found
        </div>

        <div v-else class="container">
            <div v-for="post in filteredPosts" :key="post.id">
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

    input {
        width: 100%;
        padding: 10px 14px;
        border: 1px solid #d1d5db;
        border-radius: 8px;
        font-size: 14px;
        outline: none;
        margin-bottom: 20px;
        transition: all 0.2s ease;
    }

    input:focus {
        border-color: #6366f1;
        box-shadow: 0 0 0 3px rgba(99,102,241,0.2);
    }
</style>