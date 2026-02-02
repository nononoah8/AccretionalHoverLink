<script lang="ts">
    export let text: string;
    export let url: string;
    export let linkClass = '';
    export let title: string = '';

    let isHovered = false;

    const show = () => {
        isHovered = true;
    };

    const hide = () => {
        isHovered = false;
    };

    // Extract domain for display and favicon
    $: domain = (() => {
        try {
            return new URL(url.startsWith('http') ? url : `https://${url}`).hostname;
        } catch {
            return url;
        }
    })();

    $: faviconUrl = `https://www.google.com/s2/favicons?domain=${domain}&sz=32`;
    $: displayTitle = title || domain;
</script>

<!-- svelte-ignore a11y_no_static_element_interactions -->
<div
    class="hover-link"
    onmouseenter={show}
    onmouseleave={hide}
    onfocusin={show}
    onfocusout={hide}
>
    <a
        href={url}
        target="_blank"
        rel="noreferrer"
        class={linkClass}
    >
        {text}
    </a>

    {#if isHovered}
        <div class="preview-card">
            <div class="preview-header">
                <img src={faviconUrl} alt="" class="favicon" />
                <span class="preview-title">{displayTitle}</span>
            </div>
            <div class="preview-screenshot">
                <img
                    src={`https://api.microlink.io/?url=${encodeURIComponent(url)}&screenshot=true&meta=false&embed=screenshot.url`}
                    alt="Site preview"
                    loading="lazy"
                />
            </div>
        </div>
    {/if}
</div>


<style>
    .hover-link {
        position: relative;
        display: inline-flex;
        align-items: center;
        gap: 0.5rem;
        pointer-events: auto !important;
    }

    a {
        color: var(--color-link, #000000);
        text-decoration: underline;
        font-weight: 600;
    }

    .preview-card {
        position: absolute;
        top: 100%;
        left: 0;
        margin-top: 0.5rem;
        width: 320px;
        border-radius: 0.75rem;
        border: 1px solid rgba(15, 23, 42, 0.15);
        box-shadow: 0 20px 40px rgba(15, 23, 42, 0.2);
        z-index: 200;
        background: #000000;
        overflow: hidden;
    }

    .preview-header {
        display: flex;
        align-items: center;
        gap: 0.5rem;
        padding: 0.75rem 1rem;
        background: #f8fafc;
        border-bottom: 1px solid rgba(15, 23, 42, 0.08);
    }

    .favicon {
        width: 16px;
        height: 16px;
        border-radius: 2px;
        flex-shrink: 0;
    }

    .preview-title {
        font-size: 0.8125rem;
        font-weight: 600;
        color: #1e293b;
        white-space: nowrap;
        overflow: hidden;
        text-overflow: ellipsis;
    }

    .preview-screenshot {
        width: 100%;
        aspect-ratio: 16 / 10;
        background: #e2e8f0;
    }

    .preview-screenshot img {
        width: 100%;
        height: 100%;
        object-fit: cover;
        display: block;
    }
</style>