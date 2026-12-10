<script>
    import { base } from '$app/paths';
    const reviewers = ['Zachary Myers','Rosangelica','Andre Cristobal','Jim Davis','Samantha Weaver','Christopher Simone','Jim Spangler','Shea Ramos','Natalie Santos','jeff washburn'];
    const reviews = reviewers.map((name,i)=>({name,src:base+'/images/etc-gym-review-'+String(i+1).padStart(2,'0')+'.webp'}));
    let rail;
    let dialog;
    let selected = null;
    let more = false;
    function move(direction) { if(rail) rail.scrollBy({left:direction*rail.clientWidth,behavior:window.matchMedia('(prefers-reduced-motion: reduce)').matches?'auto':'smooth'}); }
    function show(review) { selected=review; dialog.showModal(); }
</script>
<div class="review-gallery">
    <div class="toolbar"><span>10 selected Google reviews</span><div class="controls"><button type="button" aria-label="Previous reviews" on:click={()=>move(-1)}>‹</button><button type="button" aria-label="Next reviews" on:click={()=>move(1)}>›</button></div></div>
    <div class:expanded={more} class="rail" bind:this={rail}>
        {#each reviews as review (review.src)}
            <button class="review" type="button" on:click={()=>show(review)} aria-label={'Read full Google review by '+review.name}>
                <span class="image"><img src={review.src} alt={'Five-star Google review screenshot by '+review.name} loading="lazy" decoding="async" /></span>
                <span class="read">Read full review ↗</span>
            </button>
        {/each}
    </div>
    <button type="button" class="more" aria-expanded={more} on:click={()=>more=!more}>{more?'Show carousel':'View more reviews'}</button>
    <p class="note">Selected screenshots, not a live feed or an overall rating. Dates reflect when screenshots were captured.</p>
</div>
<dialog bind:this={dialog} class="review-dialog" aria-label="Full Google review">
    <button class="close" type="button" on:click={()=>dialog.close()} aria-label="Close full review">Close ×</button>
    {#if selected}<img src={selected.src} alt={'Full Google review by '+selected.name} />{/if}
</dialog>
<style>
    .review-gallery{max-width:1100px;margin:1.5rem auto;text-align:center;}
    .toolbar{display:flex;align-items:center;justify-content:space-between;gap:1rem;margin-bottom:.75rem;color:var(--color-silver,#bbb);font-size:.85rem;}
    .controls{display:flex;gap:.5rem;}
    .controls button,.more,.close{background:#202020;color:#eee;border:1px solid #555;padding:.6rem 1rem;cursor:pointer;}
    .controls button{font-size:1.5rem;line-height:1;}
    .rail{display:grid;grid-auto-flow:column;grid-auto-columns:calc((100% - 2rem)/3);gap:1rem;overflow-x:auto;scroll-snap-type:x mandatory;scrollbar-color:#888 #222;padding:.25rem .1rem 1rem;text-align:left;}
    .rail.expanded{grid-auto-flow:row;grid-template-columns:repeat(3,minmax(0,1fr));grid-auto-columns:auto;overflow:visible;}
    .review{min-width:0;display:flex;flex-direction:column;align-items:stretch;background:#171717;border:1px solid #444;padding:.65rem;cursor:pointer;color:#eee;scroll-snap-align:start;text-align:left;}
    .image{display:block;height:300px;overflow:hidden;background:#fff;}
    .image img{width:100%;height:auto;display:block;}
    .read{display:block;text-align:center;padding:.85rem .2rem .3rem;font-size:.85rem;}
    .more{margin:.75rem auto;}
    .note{font-size:.8rem;color:var(--color-text-muted,#aaa);}
    .review-dialog{max-width:min(92vw,720px);max-height:90vh;overflow:auto;background:#171717;color:white;border:1px solid #666;padding:1rem;}
    .review-dialog::backdrop{background:#000c;}
    .review-dialog img{width:100%;height:auto;display:block;}
    .close{display:block;position:sticky;top:0;margin:0 0 .75rem auto;z-index:1;}
    button:focus-visible{outline:2px solid white;outline-offset:2px;}
    @media(max-width:760px){.rail{grid-auto-columns:85%;}.rail.expanded{grid-template-columns:1fr;}.image{height:320px;}}
</style>