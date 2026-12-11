<script>
    import Nav from '$lib/components/Nav.svelte';
    import Footer from '$lib/components/Footer.svelte';
    import CookieNotice from '$lib/components/CookieNotice.svelte';
    import BackToTop from '$lib/components/BackToTop.svelte';
    import '$lib/styles/global.css';
    import { page } from '$app/stores';

    // Determine footer variant based on current page
    $: isCampaign = $page.route.id === '/free' || $page.route.id === '/free/thanks';
    $: footerVariant = $page.url.pathname.startsWith('/pt') ? 'pt' : 'gym';
</script>

<!-- Skip to main content link -->
<a href="#main" class="skip-link">Skip to main content</a>

{#if !isCampaign}
    <Nav />
{/if}

<main id="main">
    <slot />
</main>

{#if !isCampaign}
    <Footer variant={footerVariant} />
{/if}
{#if !isCampaign}
    <CookieNotice />
{/if}
{#if !isCampaign}
    <BackToTop />
{/if}
