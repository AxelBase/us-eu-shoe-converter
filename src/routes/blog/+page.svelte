<script lang="ts">
    import { base } from '$app/paths';
    import { fly, fade } from 'svelte/transition';

    const posts = [
        { 
            href: '/blog/posts/post1',
            title: 'Why We Use EU = US + 33', 
            description: 'Understanding the simple linear formula behind our high-precision converter and why it delivers consistent results.' 
        },
        { 
            href: '/blog/posts/post2',
            title: 'How Live Bidirectional Conversion Works', 
            description: 'A look at the reactive updates that instantly convert sizes as you type, with sub-50ms response time.' 
        },
        { 
            href: '/blog/posts/post3',
            title: 'The Importance of Five-Decimal Precision', 
            description: 'Why displaying results to exactly five decimal places provides extremely accurate conversions for international shopping.' 
        },
        { 
            href: '/blog/posts/post4',
            title: 'Understanding Input Validation', 
            description: 'How the tool handles invalid entries gracefully while maintaining smooth live updates between fields.' 
        },
        { 
            href: '/blog/posts/post5',
            title: 'Common Conversion Scenarios', 
            description: 'Real-world examples of converting popular sizes and what the results mean when shopping across regions.' 
        },
        { 
            href: '/blog/posts/post6',
            title: 'Limitations of Linear Conversion', 
            description: 'When the +33 formula is highly effective and when brand or gender variations may still apply.' 
        },
        { 
            href: '/blog/posts/post7',
            title: 'Tips for International Shopping', 
            description: 'Practical advice on using the converter alongside reference tables for buying shoes online.' 
        }
    ];
</script>

<svelte:head>
    <title>Blog | AxelBase Insights</title>
    <meta name="description" content="Guides and tips on using our precise US to EU shoe size converter." />
</svelte:head>

<div class="container py-5 blog-index">
    <header class="blog-header text-center mb-5" in:fly={{ y: -20, duration: 800 }}>
        <span class="badge-custom">Expert Guides</span>
        <h1 class="display-4 fw-bold mt-3">Shoe Size <span class="text-highlight">Insights</span></h1>
        <p class="subtitle mt-3">
            In-depth articles explaining the science of sizing, precision handling, 
            and practical tips for international shoppers.
        </p>
    </header>

    <div class="posts-grid">
        {#each posts as post, i}
            <div in:fly={{ y: 30, duration: 600, delay: i * 100 }}>
                <a href="{base}{post.href}" class="card post-card h-100 text-decoration-none">
                    <div class="card-body d-flex flex-column p-4">
                        <div class="icon-bubble mb-3">
                            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z"></path><path d="M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h9z"></path></svg>
                        </div>
                        <h2 class="post-title">{post.title}</h2>
                        <p class="post-description flex-grow-1">{post.description}</p>
                        <div class="read-more-wrapper">
                            <span class="read-more">Read Article</span>
                            <span class="arrow">→</span>
                        </div>
                    </div>
                </a>
            </div>
        {/each}
    </div>
</div>

<style>
    .blog-index {
        padding-top: 4rem;
        padding-bottom: 6rem;
    }

    .text-highlight {
        color: var(--brand-turquoise);
    }

    .badge-custom {
        background: var(--brand-turquoise-light);
        color: var(--brand-turquoise);
        padding: 8px 16px;
        border-radius: 50px;
        font-weight: 700;
        font-size: 0.8rem;
        text-transform: uppercase;
        letter-spacing: 1px;
    }

    .subtitle {
        font-size: 1.15rem;
        color: #636e72;
        max-width: 650px;
        margin: 0 auto;
    }

    .posts-grid {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
        gap: 2rem;
    }

    .post-card {
        border: 2px solid transparent;
        border-radius: 24px;
        background: #ffffff;
        transition: var(--transition-smooth);
    }

    .post-card:hover {
        border-color: var(--brand-turquoise-light);
        transform: translateY(-10px) scale(1.02);
        box-shadow: 0 20px 40px rgba(63, 136, 143, 0.12);
    }

    .icon-bubble {
        width: 48px;
        height: 48px;
        background: var(--brand-turquoise-light);
        color: var(--brand-turquoise);
        display: flex;
        align-items: center;
        justify-content: center;
        border-radius: 14px;
        transition: transform 0.3s ease;
    }

    .post-card:hover .icon-bubble {
        transform: rotate(-10deg);
    }

    .post-title {
        font-size: 1.4rem;
        font-weight: 700;
        color: var(--text-dark);
        line-height: 1.3;
        margin-bottom: 1rem;
        transition: color 0.3s ease;
    }

    .post-card:hover .post-title {
        color: var(--brand-turquoise);
    }

    .post-description {
        color: #636e72;
        font-size: 0.95rem;
        line-height: 1.6;
    }

    .read-more-wrapper {
        display: flex;
        align-items: center;
        gap: 8px;
        margin-top: 1.5rem;
        color: var(--brand-turquoise);
        font-weight: 700;
    }

    .arrow {
        transition: transform 0.3s ease;
    }

    .post-card:hover .arrow {
        transform: translateX(8px);
    }

    @media (max-width: 768px) {
        .display-4 { font-size: 2.5rem; }
        .posts-grid { grid-template-columns: 1fr; }
    }
</style>