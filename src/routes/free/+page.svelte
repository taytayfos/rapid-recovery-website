<script>
    import { base } from '$app/paths';
    import { onMount } from 'svelte';

    const formPermalink = 'https://forms.zohopublic.com/elitetrainingcenter1/form/ETCFreeWorkout/formperma/9goCXAjDV4jjWJedH2hozhvOsSruCjPI7GkcBHTdJVE';
    const sourceNames = ['chatgpt', 'instagram', 'facebook', 'billboard', 'google', 'homepage'];
    let formUrl = formPermalink + '?referrername=free_untagged';
    let formReady = false;

    onMount(() => {
        const incoming = new URLSearchParams(window.location.search);
        const taggedSource = incoming.get('utm_source');
        const source = sourceNames.includes(taggedSource) ? taggedSource : (incoming.has('oppref') ? 'chatgpt' : 'free_untagged');
        const medium = incoming.get('utm_medium');
        const fromPopup = incoming.get('utm_content') === 'homepage_popup';
        const query = new URLSearchParams();
        // Zoho records referrername in All Entries. Never send contact information in URLs.
        query.set('referrername', source + (fromPopup ? '_homepage_popup' : ''));
        if (source !== 'free_untagged') query.set('utm_source', source);
        if (['paid', 'cpc', 'organic', 'referral', 'offline'].includes(medium)) query.set('utm_medium', medium);
        if (incoming.get('utm_campaign') === 'free_day_pass') query.set('utm_campaign', 'free_day_pass');
        if (fromPopup) query.set('utm_content', 'homepage_popup');
        formUrl = formPermalink + '?' + query.toString();
        formReady = true;
    });

    const features = [
        { image: 'etc-dsc00164.webp', alt: 'Strength equipment at Elite Training Center', title: 'Hand-picked equipment', copy: 'High-end and hard-to-find equipment selected for people who care about how they train.' },
        { image: 'etc-img_7035.webp', alt: 'Wide view of the Elite gym floor', title: 'Uncrowded by design', copy: 'A 500-member cap helps protect the quality of your training environment.' },
        { image: 'etc-dsc07841.webp', alt: 'Athletes training together at Elite Training Center', title: 'Serious training. Strong community.', copy: 'Train alongside people who push themselves, support each other, and respect the space. Effort belongs here.' },
        { image: 'recovery_services.jpg', alt: 'Recovery amenities at Elite Training Center', title: 'Recovery built in', copy: 'Infrared saunas, Normatec compression, a posing room, and dedicated space for mobility.' }
    ];
</script>

<svelte:head>
    <title>Claim Your Free Day Pass | Elite Training Center</title>
    <meta name="description" content="Experience Elite Training Center in Allentown, PA. Claim your free day pass and discover serious equipment, a supportive community and an uncrowded training environment." />
</svelte:head>

<div class="campaign">
    <header class="campaign-header">
        <a href="{base}/" aria-label="Elite Training Center home">
            <img src="{base}/images/logo2.png" alt="Elite Training Center" />
        </a>
        <a href={formUrl} class="campaign-button header-button">Claim Your Free Day Pass</a>
    </header>

    <section class="campaign-hero" style="background-image: linear-gradient(90deg, rgba(5,5,5,.94), rgba(5,5,5,.62)), url('{base}/images/etc-img_7031.webp');" aria-labelledby="free-title">
        <div class="campaign-grid">
            <div class="campaign-intro">
                <p class="kicker">Elite Training Center · Allentown, PA</p>
                <h1 id="free-title">Your first workout <span>is on us.</span></h1>
                <p class="lead">Built for people who take training seriously.</p>
                <p class="description">Hand-picked equipment. An uncrowded training environment. A community that wants to see you succeed. Come experience the difference for yourself.</p>
                <a href={formUrl} class="campaign-button">Claim Your Free Day Pass</a>
                <p class="small-note">Complimentary gym access for your first visit. No membership commitment required.</p>
                <a href="#why" class="quiet-link">See what makes Elite different ↓</a>
            </div>

            <div class="campaign-form" id="claim">
                <p class="form-kicker">Your free day pass</p>
                <h2>Claim yours.</h2>
                {#if formReady}
                    <iframe src={formUrl} title="Claim your free day pass at Elite Training Center" loading="eager"></iframe>
                {/if}
                <p class="form-fallback">Having trouble with the form? <a href={formUrl} target="_blank" rel="noopener noreferrer">Open it directly.</a></p>
                <p class="form-fallback"><a href="{base}/privacy-policy">Privacy policy</a></p>
            </div>
        </div>
    </section>

    <div class="campaign-stats" aria-label="Facility highlights">
        <div><strong>70+</strong><span>Pieces of equipment</span></div>
        <div><strong>500</strong><span>Member cap</span></div>
        <div><strong>365</strong><span>Days a year</span></div>
    </div>

    <section class="campaign-why" id="why">
        <div class="campaign-heading">
            <p class="kicker">More than a gym</p>
            <h2>Serious training.<br /><span>Strong community.</span></h2>
            <p>Whether you're an experienced athlete or simply ready to raise your standards, you'll find an environment built around growth, respect and results.</p>
        </div>
        <div class="campaign-features">
            {#each features as feature}
                <article class="campaign-feature">
                    <img src="{base}/images/{feature.image}" alt={feature.alt} loading="lazy" />
                    <div>
                        <h3>{feature.title}</h3>
                        <p>{feature.copy}</p>
                    </div>
                </article>
            {/each}
        </div>
    </section>

    <section class="campaign-location">
        <p class="kicker">Train Different. Train Elite.</p>
        <h2>Come experience Elite.</h2>
        <p>3243 Hamilton Blvd · Allentown, PA 18103</p>
        <p class="location-note">Dorneyville Shopping Center · Entrance at the rear</p>
        <p class="location-note">18+ training facility. Contact us about exceptions.</p>
        <div class="location-actions">
            <a href={formUrl} class="campaign-button">Claim Your Free Day Pass</a>
            <a class="outline-button" href="https://www.google.com/maps/dir/?api=1&destination=3243+Hamilton+Blvd,+Allentown,+PA+18103" target="_blank" rel="noopener noreferrer">Get Directions</a>
        </div>
    </section>

    <footer class="campaign-footer">
        <a href="{base}/">Elite Training Center</a>
        <span>·</span>
        <a href="tel:+16105549009">(610) 554-9009</a>
        <span>·</span>
        <a href="{base}/privacy-policy">Privacy Policy</a>
    </footer>
</div>

<style>
    .campaign { --yellow: #f5df00; --ink: #080808; --white: #f5f3ed; --muted: #c0bfba; background: var(--ink); color: var(--white); overflow-wrap: break-word; }
    .campaign-header { display:flex; align-items:center; justify-content:space-between; gap:1rem; padding:1rem clamp(1rem,4vw,4rem); border-bottom:1px solid #282828; }
    .campaign-header img { height:48px; width:auto; }
    .campaign-button,.outline-button { display:inline-flex; align-items:center; justify-content:center; padding:.95rem 1.4rem; font-family:var(--font-display); font-weight:700; text-transform:uppercase; letter-spacing:1px; text-align:center; text-decoration:none; border:2px solid var(--yellow); }
    .campaign-button { background:var(--yellow); color:var(--ink); }
    .campaign-button:hover { background:#fff078; border-color:#fff078; }
    .outline-button { color:var(--white); border-color:#e0dfd9; }
    .outline-button:hover { background:var(--white); color:var(--ink); }
    .campaign a:focus-visible { outline:2px solid var(--yellow); outline-offset:4px; }
    .campaign-hero { background-size:cover; background-position:center; padding:clamp(2.5rem,6vw,6rem) clamp(1rem,5vw,5rem); }
    .campaign-grid { display:grid; grid-template-columns:minmax(0,1.1fr) minmax(0,.9fr); max-width:1280px; margin:auto; align-items:center; gap:clamp(2rem,5vw,5rem); }
    .kicker { font-family:var(--font-display); color:var(--yellow); text-transform:uppercase; font-weight:600; letter-spacing:3px; font-size:.82rem; margin-bottom:1rem; }
    .campaign h1,.campaign h2,.campaign h3 { font-family:var(--font-display); text-transform:uppercase; font-weight:700; line-height:1.1; }
    .campaign h1 { font-size:clamp(3rem,6.4vw,6.5rem); margin-bottom:1.5rem; }
    .campaign h1 span,.campaign-heading h2 span { display:block; color:var(--yellow); }
    .lead { font-size:clamp(1.3rem,2.2vw,1.8rem); font-weight:600; margin-bottom:1rem; }
    .description { color:var(--muted); font-size:1.12rem; max-width:570px; margin-bottom:1.75rem; }
    .small-note { color:var(--muted); font-size:.93rem; margin-top:.8rem; }
    .quiet-link { display:inline-block; color:var(--white); margin-top:1.5rem; text-underline-offset:4px; }
    .campaign-form { background:#f5f3ed; color:#111; border-top:7px solid var(--yellow); box-shadow:0 20px 60px #0007; scroll-margin-top:1rem; padding:1.5rem 0 1rem; min-width:0; }
    .campaign-form h2 { font-size:2.2rem; text-align:center; margin-bottom:.75rem; }
    .form-kicker { font-family:var(--font-display); text-align:center; text-transform:uppercase; letter-spacing:2px; font-size:.85rem; color:#444; margin-bottom:.25rem; }
    .campaign-form iframe { width:100%; height:660px; display:block; border:0; background:#fff; }
    .form-fallback { text-align:center; font-size:.86rem; padding:.25rem 1rem; }
    .form-fallback a { color:#333; text-underline-offset:3px; }
    .campaign-stats { display:grid; grid-template-columns:repeat(3,minmax(0,1fr)); background:#111; border-block:1px solid #303030; text-align:center; }
    .campaign-stats div { padding:1.5rem .5rem; display:flex; flex-direction:column; }
    .campaign-stats div+div { border-left:1px solid #303030; }
    .campaign-stats strong { font-family:var(--font-display); font-size:2.2rem; color:var(--yellow); line-height:1.2; }
    .campaign-stats span { color:var(--muted); text-transform:uppercase; font-size:.75rem; letter-spacing:.8px; }
    .campaign-why { padding:clamp(3rem,7vw,6rem) clamp(1rem,5vw,5rem); }
    .campaign-heading { text-align:center; max-width:720px; margin:0 auto 2.5rem; }
    .campaign-heading h2,.campaign-location h2 { font-size:clamp(2.3rem,5vw,4rem); margin-bottom:1rem; }
    .campaign-heading > p:last-child { color:var(--muted); font-size:1.1rem; }
    .campaign-features { max-width:1180px; margin:auto; display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:1.25rem; }
    .campaign-feature { background:#141414; border:1px solid #303030; display:grid; grid-template-columns:42% minmax(0,1fr); overflow:hidden; }
    .campaign-feature img { width:100%; height:100%; min-height:210px; object-fit:cover; }
    .campaign-feature div { padding:1.5rem; align-self:center; }
    .campaign-feature h3 { font-size:1.5rem; margin-bottom:.7rem; }
    .campaign-feature p { color:var(--muted); }
    .campaign-location { text-align:center; background:#111; border-top:1px solid #303030; padding:clamp(3rem,7vw,6rem) 1rem; }
    .campaign-location > p:not(.kicker) { font-size:1.08rem; }
    .location-note { color:var(--muted); margin-top:.3rem; }
    .location-actions { display:flex; flex-wrap:wrap; justify-content:center; gap:1rem; margin-top:1.75rem; }
    .campaign-footer { display:flex; justify-content:center; flex-wrap:wrap; gap:.65rem; padding:1.75rem 1rem; font-size:.9rem; color:var(--muted); }
    .campaign-footer a { color:var(--muted); text-decoration:none; }
    @media(max-width:900px) {
        .campaign-grid { grid-template-columns:1fr; max-width:650px; }
        .campaign-features { grid-template-columns:1fr; max-width:650px; }
        .campaign-hero { background-position:60% center; }
    }
    @media(max-width:540px) {
        .campaign-header img { height:36px; }
        .header-button { font-size:.75rem; padding:.65rem .75rem; letter-spacing:.3px; }
        .campaign-intro .campaign-button,.location-actions a { width:100%; }
        .campaign-stats strong { font-size:1.75rem; }
        .campaign-stats span { font-size:.65rem; }
        .campaign-form iframe { height:820px; }
        .campaign-feature { grid-template-columns:1fr; }
        .campaign-feature img { height:205px; }
    }
</style>
