<script>
    import { base } from '$app/paths';
    const galleries = [
    {
        "title": "Life at Elite",
        "copy": "The work, the people, and the culture that make Elite more than a gym.",
        "photos": [
            {
                "image": "etc-dsc07841.webp",
                "alt": "Athletes training together"
            },
            {
                "image": "etc-dsc00373.webp",
                "alt": "Athlete working through a heavy row"
            },
            {
                "image": "etc-dsc07858.webp",
                "alt": "Training on a plate-loaded machine"
            },
            {
                "image": "etc-0i9a7507.webp",
                "alt": "Athletes discussing equipment"
            },
            {
                "image": "etc-0i9a7566.webp",
                "alt": "Lower-body training"
            },
            {
                "image": "etc-0i9a7590.webp",
                "alt": "Athlete putting in the work"
            },
            {
                "image": "etc-dsc08045.webp",
                "alt": "Members talking on the gym floor"
            },
            {
                "image": "etc-dsc08305.webp",
                "alt": "Members gathered beneath the Elite wall"
            },
            {
                "image": "etc-dsc01774.webp",
                "alt": "Athletes in the gym"
            }
        ]
    },
    {
        "title": "Grand Opening",
        "copy": "Celebrating the opening of Elite Training Center.",
        "photos": [
            {
                "image": "etc-dsc00405.webp",
                "alt": "Members gathered around the bench"
            },
            {
                "image": "etc-dsc00352.webp",
                "alt": "The front counter during an event"
            },
            {
                "image": "etc-img_5618.webp",
                "alt": "Outdoor competition crowd"
            },
            {
                "image": "etc-img_5614.webp",
                "alt": "Members cheering at the grand opening"
            }
        ]
    },
    {
        "title": "Cars & Curls",
        "copy": "Bringing together the local car and lifting communities.",
        "photos": [
            {
                "image": "etc-469ed5c1-8359-4386-a349-367408a4b7c2.webp",
                "alt": "Cars outside Elite Training Center"
            },
            {
                "image": "etc-1d47ddab-184a-44bb-be18-2060300f8361.webp",
                "alt": "Community gathering outside Elite"
            }
        ]
    },
    {
        "title": "Halloween at Elite",
        "copy": "Serious training, even in costume.",
        "photos": [
            {
                "image": "etc-dsc01669.webp",
                "alt": "Costumed athletes training together"
            },
            {
                "image": "etc-dsc01691.webp",
                "alt": "Costumed athlete performing a curl"
            },
            {
                "image": "etc-dsc01695.webp",
                "alt": "Cowboy costume during training"
            },
            {
                "image": "etc-dsc01704.webp",
                "alt": "Pirate costume during training"
            },
            {
                "image": "etc-dsc01703.webp",
                "alt": "Athlete training in costume"
            },
            {
                "image": "etc-dsc01744.webp",
                "alt": "Costumed athlete using a leg machine"
            },
            {
                "image": "etc-dsc01768.webp",
                "alt": "Costumed athlete using a pulldown"
            }
        ]
    }
];
</script>
<svelte:head>
    <title>Community &amp; Events | Elite Training Center</title>
    <meta name="description" content="Meet the Elite Training Center community through everyday training, grand opening photos, Cars &amp; Curls, and Halloween events." />
</svelte:head>
<section class="etc-hero" style="background-image:linear-gradient(#0008,#000b),url('{base}/images/etc-dsc07841.webp')">
    <div><p class="section-tag">More Than a Gym</p><h1>A Community Built Different.</h1><p>Serious about the work. Stronger because of the people beside us.</p><a href="#events" class="btn btn-primary">Explore Life at Elite</a></div>
</section>
<section class="etc-body" id="events" aria-label="Community photo galleries">
    <p class="section-tag">Life at Elite</p><h2 class="section-title">The People Behind the Standard</h2>
    <p class="etc-intro">Explore our community and past events. Select a gallery to see more photos, or open an individual photo at full size.</p>
    {#each galleries as gallery,i}
        <details open={i===0} class="etc-event">
            <summary><span>{gallery.title}</span><small>{gallery.photos.length} photos</small></summary>
            <p>{gallery.copy}</p>
            <div class="etc-grid">
                {#each gallery.photos as photo}
                    <a class="etc-card" href="{base}/images/{photo.image}" target="_blank" rel="noopener noreferrer" aria-label={'View full photo: '+photo.alt}>
                        <figure><img src="{base}/images/{photo.image}" alt={photo.alt} loading="lazy" decoding="async" /><figcaption>{photo.alt}</figcaption></figure>
                    </a>
                {/each}
            </div>
        </details>
    {/each}
    <div class="etc-spotlight"><p class="section-tag">Member Spotlight</p><h2 class="section-title">Celebrate the Work</h2><p>We'll use this space to celebrate member accomplishments and stories as the Elite community grows.</p></div>
</section>
<section class="etc-cta"><h2 class="section-title">Find Your People</h2><p>Come train with us. Your first day is on us.</p><a class="btn btn-primary" href="{base}/free">Claim Your Free Day Pass</a></section>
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

    .etc-intro,.etc-event>p,.etc-spotlight>p:last-child{color:var(--color-text-muted);line-height:1.7;margin:1rem 0;}
    .etc-event{border-block-end:1px solid var(--color-border);padding:1rem 0;}
    .etc-event summary{cursor:pointer;display:flex;justify-content:space-between;gap:1rem;align-items:center;font:600 clamp(1.2rem,3vw,2rem) var(--font-display);text-transform:uppercase;color:var(--color-white);}
    .etc-event summary:before{content:'+';color:var(--color-silver);}
    .etc-event[open] summary:before{content:'−';}
    .etc-event summary span{flex:1;}
    .etc-event summary small{font:400 .9rem var(--font-body);color:var(--color-text-muted);}
    .etc-event summary:focus-visible{outline:2px solid var(--color-white);}
    .etc-card img{aspect-ratio:4/3;}
    .etc-spotlight{padding:2rem 0;}
</style>