<template>
    <nav class="nav">
        <NuxtLink to="/" class="link">Home</NuxtLink>
        <NuxtLink to="/search" class="link">Search</NuxtLink>
    </nav>

    <div class="page">
        <NuxtPage />
    </div>
</template>

<style scoped>
    .nav {
        display: flex;
        gap: 20px;
        padding: 16px 24px;
        background: #ffffff;
        border-bottom: 1px solid #e5e7eb;
        align-items: center;
    }

    .link {
        text-decoration: none;
        color: #374151;
        font-weight: 500;
        padding: 6px 10px;
        border-radius: 6px;
        transition: all 0.2s ease;
    }

    .link:hover {
        background: #f3f4f6;
        color: #111827;
    }

    .router-link-active {
        background: #e0e7ff;
        color: #1d4ed8;
        font-weight: 600;
    }

    .page {
        padding: 20px;
    }
</style>

<style>
    body {
        margin: 0;
        font-family: system-ui, -apple-system, sans-serif;
        background-color: #bdedfe;
        color: #111827;
    
    }
</style>