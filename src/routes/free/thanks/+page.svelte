<script>
    import { base } from '$app/paths';
</script>

<svelte:head>
    <title>Day Pass Request Received | Elite Training Center</title>
    <meta name="robots" content="noindex, nofollow" />
</svelte:head>

<section class="confirmation" style="background-image: linear-gradient(rgba(5,5,5,.88),rgba(5,5,5,.96)),url('{base}/images/home_page.jpg')">
    <div class="confirmation-panel">
        <a href="{base}/" aria-label="Elite Training Center homepage"><img src="{base}/images/logo2.png" alt="Elite Training Center" /></a>
        <p class="eyebrow">More than a gym</p>
        <h1>You're <span>in.</span></h1>
        <p class="intro">Check your email for your VIP Free Day Pass.</p>
        <p>Your personalized pass is on its way! If you don't see it in your inbox within a few minutes, please check your <strong>spam or junk folder</strong>.</p>
        <p>Your pass is valid for 7 days from the issue date and time.</p>
        <p>Our team will be in touch to help you get set up for your first visit. We look forward to seeing you at Elite.</p>
        <div class="address">
            <strong>Elite Training Center</strong>
            <p>3243 Hamilton Blvd · Allentown, PA 18103</p>
            <p>Dorneyville Shopping Center</p>
        </div>
        <a class="cta" href="https://www.google.com/maps/dir/?api=1&destination=3243+Hamilton+Blvd,+Allentown,+PA+18103" target="_blank" rel="noopener noreferrer">Get Directions</a>
        <a class="secondary" href="{base}/">Explore Elite Training Center</a>
        <a class="privacy" href="{base}/privacy-policy">Privacy Policy</a>
    </div>
</section>

<style>
    .confirmation { min-height:100vh; display:grid; place-items:center; padding:2rem 1rem; background-position:center; background-size:cover; color:#f5f3ed; }
    .confirmation-panel { width:min(100%,650px); border-top:5px solid #f5df00; border-inline:1px solid #333; border-bottom:1px solid #333; padding:clamp(1.5rem,5vw,3.5rem); background:#111; text-align:center; }
    img { height:55px; width:auto; margin:0 auto 2rem; }
    .eyebrow { font-family:var(--font-display); text-transform:uppercase; letter-spacing:3px; font-size:.85rem; color:#f5df00; }
    h1 { font-family:var(--font-display); text-transform:uppercase; font-size:clamp(4rem,12vw,7rem); line-height:1.1; margin:.7rem 0 1rem; }
    h1 span { color:#f5df00; }
    p { color:#c0bfba; }
    .intro { font-size:1.4rem; font-weight:600; color:#f5f3ed; margin-bottom:.6rem; }
    .address { border-top:1px solid #333; margin:1.75rem 0; padding-top:1.5rem; }
    .cta { display:block; padding:1rem; background:#f5df00; color:#080808; font-family:var(--font-display); text-transform:uppercase; font-weight:700; text-decoration:none; letter-spacing:1px; }
    .secondary,.privacy { display:block; color:#c0bfba; margin-top:1rem; text-underline-offset:3px; }
    .privacy { font-size:.85rem; }
</style>
