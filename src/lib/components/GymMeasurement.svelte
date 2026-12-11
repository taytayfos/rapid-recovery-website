<script>
    import { onMount } from 'svelte';
    import { beforeNavigate } from '$app/navigation';
    import { page } from '$app/stores';
    const pixelId = '8qE1u4e4VFM2BnoBp77SjZ';
    const consentKey = 'etcGymMeasurementConsentV1';
    const visitKey = 'etcGymFreePassVisitV1';
    let choice = '';
    let ready = false;
    let started = false;
    let pageSent = false;
    let isThanks;
    $: isThanks = $page.route.id === '/free/thanks';

    // Force a full document load when leaving this funnel, so the SDK
    // cannot remain resident on PT or other website routes.
    beforeNavigate(({ to, cancel, willUnload }) => {
        if (!to || willUnload) return;
        if (!['/free','/free/thanks'].includes(to.route.id)) {
            cancel();
            window.location.assign(to.url.href);
        }
    });

    function initialize() {
        if (started) return;
        if (!window.oaiq) {
            const q = function () { q.q.push(arguments); };
            q.q = [];
            window.oaiq = q;
            const script = document.createElement('script');
            script.async = true;
            script.src = 'https://bzrcdn.openai.com/sdk/oaiq.min.js';
            document.head.appendChild(script);
        }
        // initialize() runs only after explicit consent. Do not reset an
        // already-granted consent on the return from Zoho (attribution cookies).
        window.oaiq('consent', true);
        window.oaiq('init', { pixelId });
        started = true;
    }

    function track() {
        if (choice !== 'accepted') return;
        if (!isThanks) {
            initialize();
            if (!pageSent) {
                pageSent = true;
                window.oaiq('measure','page_viewed',{ type:'contents' },{ opt_out:true });
            }
            return;
        }
        // A plain visit to the confirmation page is not a conversion.
        // Requires Zoho's non-personal, per-submission random ID and a recent funnel visit.
        const id = new URLSearchParams(window.location.search).get('submission_id');
        const visit = Number(sessionStorage.getItem(visitKey));
        const now = Date.now();
        if (!id || !/^[A-Za-z0-9]{10}$/.test(id) || !visit || now < visit || now - visit > 2*60*60*1000) return;
        const sentKey = 'etcGymLeadSent:' + id;
        if (localStorage.getItem(sentKey)) return;
        initialize();
        // Store before queueing to avoid repeat sends on refresh.
        localStorage.setItem(sentKey, String(now));
        sessionStorage.removeItem(visitKey);
        window.oaiq('measure','lead_created',{ type:'customer_action' },{event_id:'etc-free-'+id,opt_out:true});
        // Do not leave the form identifier in the visible URL.
        const clean = new URL(window.location.href);
        clean.searchParams.delete('submission_id');
        window.history.replaceState(window.history.state,'',clean.href);
    }

    function choose(value) {
        try {
            localStorage.setItem(consentKey,value);
            choice = value;
            if (value === 'accepted') track();
            else {
                if (window.oaiq) window.oaiq('consent',false);
                // Remove prior first-party measurement cookies even when this
                // document never loaded the SDK (e.g. refreshed thank-you page).
                for (const name of ['__oppref','__obref']) {
                    document.cookie = name + '=; Max-Age=0; path=/; SameSite=Lax';
                }
                started = false;
                pageSent = false;
            }
        } catch { choice = 'declined'; if (window.oaiq) window.oaiq('consent',false); }
    }

    onMount(() => {
        try {
            choice = localStorage.getItem(consentKey) || '';
            if (!isThanks) sessionStorage.setItem(visitKey,String(Date.now()));
            track();
        } catch { choice = 'declined'; }
        ready = true;
    });
    // Also support in-funnel client-side navigation.
    $: if (ready && $page.route.id) {
        try { track(); } catch { /* Fail closed if browser storage is unavailable. */ }
    }
</script>
{#if ready}
    <aside class="measurement-choice" aria-label="Optional advertising measurement">
        {#if !choice}
            <p>Allow optional advertising measurement for our free gym day pass? This helps us understand whether ads lead to requests. Your choice does not affect your day pass.</p>
            <div class="choices"><button on:click={()=>choose('accepted')}>Allow measurement</button><button on:click={()=>choose('declined')}>Decline</button></div>
        {:else}
            <p>Advertising measurement: {choice === 'accepted' ? 'Allowed' : 'Declined'}.</p>
            <div class="choices"><button on:click={()=>choose(choice === 'accepted' ? 'declined' : 'accepted')}>{choice === 'accepted' ? 'Turn off' : 'Allow measurement'}</button></div>
        {/if}
        <a href="/privacy-policy" data-sveltekit-reload>Privacy policy</a>
    </aside>
{/if}
<style>
    .measurement-choice{max-width:1050px;margin:0 auto;padding:1rem 1.5rem;color:#ddd;text-align:center;font-size:.9rem;}
    .choices{display:flex;justify-content:center;gap:.75rem;flex-wrap:wrap;margin:.75rem 0;}
    button{background:#252525;color:#fff;border:1px solid #777;padding:.65rem 1rem;cursor:pointer;}
    button:focus-visible{outline:2px solid #fff;outline-offset:2px;}
    a{color:inherit;text-decoration:underline;}
</style>