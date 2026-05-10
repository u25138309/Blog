<script setup>
    defineProps({
        post: {
            type: Object,
            required: true
        }
    })
</script>

<template>
    <NuxtLink :to="`/post/${post.documentId}`" class="link-wrapper">
        <div class="min-post">
            <h3 class="title">{{ post.title }}</h3>

            <p class="meta">
                Category:
                <span class="category">{{ post.category?.name }}</span>
            </p>
        </div>
    </NuxtLink>
</template>

<style scoped>
    .link-wrapper {
        text-decoration: none;
        color: inherit;
        display: block;
    }

    .min-post {
        padding: 16px;
        border: 1px solid #e5e7eb;
        border-radius: 12px;
        margin-bottom: 12px;
        background-color: blanchedalmond;
        transition: all 0.2s ease;
        box-shadow: 0 1px 3px rgba(0,0,0,0.05);
    }

    .min-post:hover {
        transform: translateY(-2px);
        box-shadow: 0 6px 16px rgba(0,0,0,0.08);
        border-color: #d1d5db;
    }
    .title {
        font-size: 18px;
        font-weight: 600;
        margin: 0 0 6px 0;
        color: #111827;
    }

    .meta {
        font-size: 14px;
        color: #6b7280;
        margin: 0;
    }

    .category {
        font-weight: 500;
        color: #2563eb;
    }
</style>