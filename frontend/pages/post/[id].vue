<script setup>
    const route = useRoute()
    const config = useRuntimeConfig()
    const { data, pending, error } = await useFetch(`${config.public.apiUrl}/api/blog-posts/${route.params.id}?populate=*`)
    const post = computed(() => data.value?.data || null)
</script>

<template>
    <div v-if="post">
        <div class="heading">
            <h1>{{ post.title }}</h1>

            <p class="subHeading">
                By {{ post.author?.name }} <br/>
                Category: {{ post.category?.name }}
            </p>
        </div>

        <hr/>

        <div class="container">
            <div v-for="(block, index) in post.content" :key="index">
                <p v-if="block.type === 'paragraph'" class="content">
                    {{ block.children?.[0]?.text }}
                </p>
            </div>
        </div>
    </div>

    <div v-else-if="pending">Loading...</div>
    <div v-else-if="error">Error loading post</div>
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
        padding: 10px;
        background-color: blanchedalmond;
        border-radius: 12px;
    }
</style>