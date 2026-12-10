<script>
    import { base } from '$app/paths';
    const categories = ['All Equipment','Chest','Back','Shoulders','Arms','Quadriceps','Hamstrings','Glutes','Specialty'];
    const equipment = [
    {
        "image": "etc-dsc00156.webp",
        "title": "Plate-loaded chest press",
        "category": "Chest"
    },
    {
        "image": "etc-dsc00148.webp",
        "title": "Premier Strength linear row",
        "category": "Back"
    },
    {
        "image": "etc-dsc00164.webp",
        "title": "Premier Strength hip thrust station",
        "category": "Glutes"
    },
    {
        "image": "etc-dsc00166.webp",
        "title": "Hip thrust station — detail",
        "category": "Glutes"
    },
    {
        "image": "etc-img_6251.webp",
        "title": "Watson lower-body machine",
        "category": "Quadriceps"
    },
    {
        "image": "etc-img_4796.webp",
        "title": "Incline pressing machine",
        "category": "Chest"
    },
    {
        "image": "etc-img_4803.webp",
        "title": "Seated pressing machine",
        "category": "Shoulders"
    },
    {
        "image": "etc-img_4148.webp",
        "title": "MEGAMASS machine",
        "category": "Specialty"
    },
    {
        "image": "etc-img_4147.webp",
        "title": "Plate-loaded specialty machine",
        "category": "Specialty"
    },
    {
        "image": "etc-img_4145.webp",
        "title": "Chain-driven specialty machine",
        "category": "Specialty"
    },
    {
        "image": "etc-img_4144.webp",
        "title": "Adjustable selectorized machine",
        "category": "Specialty"
    },
    {
        "image": "etc-img_4143.webp",
        "title": "Plate-loaded pulldown",
        "category": "Back"
    },
    {
        "image": "etc-img_4141.webp",
        "title": "Premier Strength seated press",
        "category": "Chest"
    },
    {
        "image": "etc-img_4140.webp",
        "title": "Belt squat station",
        "category": "Quadriceps"
    },
    {
        "image": "etc-0i9a7566.webp",
        "title": "Lower-body equipment in use",
        "category": "Quadriceps"
    },
    {
        "image": "etc-dsc07858.webp",
        "title": "Plate-loaded row in use",
        "category": "Back"
    },
    {
        "image": "etc-dsc01691.webp",
        "title": "Preacher curl in use",
        "category": "Arms"
    }
];
    let active = 'All Equipment';
    $: visible = active === 'All Equipment' ? equipment : equipment.filter(item => item.category === active);
</script>
<svelte:head>
    <title>Equipment | Elite Training Center</title>
    <meta name="description" content="Explore a photographic selection of the hand-picked strength equipment at Elite Training Center in Allentown, PA." />
</svelte:head>
<section class="etc-hero" style="background-image:linear-gradient(#0008,#000b),url('{base}/images/etc-dsc01772.webp')">
    <div><p class="section-tag">Hand-Picked. Never Ordinary.</p><h1>The Elite Equipment Collection</h1><p>A closer look at the equipment inside Elite. Every piece selected with purpose.</p><a href="#collection" class="btn btn-primary">Explore Equipment</a></div>
</section>
<section class="etc-body" id="collection" aria-label="Equipment gallery">
    <p class="section-tag">Inside Elite</p>
    <h2 class="section-title">Find Your Next Training Session</h2>
    <p class="etc-intro">Browse a growing photographic selection of our facility, not a complete equipment inventory. Categories represent common training uses; many machines train multiple muscle groups.</p>
    <div class="etc-filters" aria-label="Filter equipment by muscle group">
        {#each categories as category}
            <button type="button" class:active={active === category} aria-pressed={active === category} on:click={() => active = category}>{category}</button>
        {/each}
    </div>
    <p class="etc-count" aria-live="polite">{visible.length} photos</p>
    {#if visible.length}
        <div class="etc-grid">
            {#each visible as item (item.image)}
                <a class="etc-card" href="{base}/images/{item.image}" target="_blank" rel="noopener noreferrer" aria-label={'View full photo: '+item.title}>
                    <figure><img src="{base}/images/{item.image}" alt={item.title+' at Elite Training Center'} loading="lazy" decoding="async" /><figcaption><strong>{item.title}</strong><small>{item.category}</small></figcaption></figure>
                </a>
            {/each}
        </div>
    {:else}
        <p class="etc-intro">More photos are coming to this category. Visit Elite to explore the full equipment collection.</p>
    {/if}
</section>
<section class="etc-cta"><h2 class="section-title">Experience It Yourself</h2><p>See the equipment in person with a complimentary first visit.</p><a class="btn btn-primary" href="{base}/free">Claim Your Free Day Pass</a></section>
<style>
 
    .etc-hero{min-height:470px;display:grid;place-items:center;text-align:center;background-size:cover;background-position:center; padding:8rem 1.25rem 4rem;}
    .etc-hero h1{font-family:var(--font-display);font-size:clamp(3rem,8vw,6rem);line-height:1.05;text-transform:uppercase;margin:.75rem 0;}
    .etc-hero p{max-width:720px;margin:.75rem auto;color:var(--color-silver-light);}
    .etc-body{max-width:1280px;margin:auto;padding:clamp(2rem,5vw,4rem) 1.25rem;}
    .etc-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(min(100%,245px),1fr));gap:1.1rem;margin:1.5rem 0;}
    .etc-card{display:block;background:var(--color-bg-alt);border:1px solid var(--color-border);color:var(--color-white);text-decoration:none;overflow:hidden;}
    .etc-card img{width:100%;aspect-ratio:3/4;object-fit:cover;display:block;}
    .etc-card figcaption{padding:.9rem 1rem;}
    .etc-card strong{display:block;font-family:var(--font-display);font-size:1.2rem;}
    .etc-card small{color:var(--color-text-muted);}
    .etc-card:hover,.etc-card:focus-visible{border-color:var(--color-white);}
    .etc-cta{text-align:center;padding:3rem 1rem;border-top:1px solid var(--color-border);}
    .etc-cta p{color:var(--color-text-muted);margin:1rem 0;}

    .etc-intro{color:var(--color-text-muted);max-width:780px;line-height:1.7;margin:1rem 0;}
    .etc-filters{display:flex;flex-wrap:wrap;gap:.65rem;margin:1.5rem 0;}
    .etc-filters button{font-family:var(--font-display);text-transform:uppercase;background:var(--color-bg-alt);color:var(--color-silver);padding:.7rem 1rem;border:1px solid var(--color-border);cursor:pointer;}
    .etc-filters button.active{background:var(--color-silver);color:var(--color-bg);border-color:var(--color-silver);}
    .etc-filters button:focus-visible{outline:2px solid var(--color-white);outline-offset:3px;}
    .etc-count{color:var(--color-text-muted);}
</style>