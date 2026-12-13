<script>
  import { asset, resolve } from '$app/paths';
  import { page } from '$app/state';
  import { site } from '#lib/site.js';

  let { children } = $props();
</script>

<svelte:head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>{page.data.title}</title>
<meta name="description" content="{page.data.description}">
<link rel="icon" href="{asset('assets/img/favicon.svg')}" type="image/svg+xml">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Martian+Mono:wght@400;500&family=Outfit:wght@400;500;600&family=Syne:wght@600;700;800&display=swap" rel="stylesheet">

<link rel="stylesheet" href="{asset('assets/css/styles.css')}">
<script src="{asset('assets/js/main.js')}" defer></script>
</svelte:head>

<a class="skip" href="#main">Skip to content</a>
<p class="announce"><span>Roasted Monday, shipped Tuesday</span><span class="announce__sep" aria-hidden="true">/</span><span>Free shipping on every subscription</span></p>

<header class="site-header">
  <div class="wrap site-header__inner">
    <a class="brand" href="{resolve('/')}" aria-label="Brasswick Roasting Co., home">
      <svg class="brand__mark" viewBox="0 0 40 40" aria-hidden="true"><circle cx="20" cy="20" r="18" fill="none" stroke="currentColor" stroke-width="2.5"/><g transform="rotate(-35 20 20)"><ellipse cx="20" cy="20" rx="8" ry="11.5" fill="currentColor"/><path class="brand__crease" d="M20 8.8c-3.2 4-3.2 7.2 0 11.2s3.2 7.2 0 11.2" fill="none" stroke-width="2" stroke-linecap="round"/></g></svg>
      <span class="brand__word">Brasswick<small>Roasting Co.</small></span>
    </a>
    <button class="nav-toggle" type="button" aria-expanded="false" aria-controls="site-nav"><span class="nav-toggle__bars" aria-hidden="true"></span><span class="nav-toggle__label">Menu</span></button>
    <nav class="site-nav" id="site-nav" aria-label="Main">
      <ul>
        <li><a href="{resolve('/shop/')}" aria-current={page.route.id === '/shop' ? 'page' : undefined}>Shop</a></li>
        <li><a href="{resolve('/shop/')}#boxes">Subscriptions</a></li>
        <li><a href="{resolve('/')}#wholesale">Wholesale</a></li>
        <li><a href="{resolve('/about/')}" aria-current={page.route.id === '/about' ? 'page' : undefined}>About</a></li>
        <li><a href="{resolve('/blog/')}" aria-current={['/blog', '/blog/page/[number]'].includes(page.route.id) ? 'page' : undefined}>Blog</a></li>
        <li><a href="{resolve('/contact/')}" aria-current={page.route.id === '/contact' ? 'page' : undefined}>Contact</a></li>
      </ul>
    </nav>
    <a class="pouch" href="{resolve('/cart/')}" aria-current={page.route.id === '/cart' ? 'page' : undefined}>
      <span class="pouch__word">Your bag</span>
      <span class="pouch__art">
        <svg viewBox="0 0 36 44" aria-hidden="true"><path class="pouch__kraft" d="M6 9h24l2 33H4z"/><path class="pouch__kraft" d="M4 2h28l-1 8H5z"/><path class="pouch__tie" d="M1 5h34"/></svg>
        <span class="pouch__count" data-bag-count>3</span>
      </span>
      <span class="sr-only">items</span>
    </a>
  </div>
</header>
{@render children()}
<footer class="site-footer">
  <div class="wrap site-footer__grid">
    <div class="site-footer__about">
      <a class="brand brand--footer" href="{resolve('/')}" aria-label="Brasswick Roasting Co., home">
        <svg class="brand__mark" viewBox="0 0 40 40" aria-hidden="true"><circle cx="20" cy="20" r="18" fill="none" stroke="currentColor" stroke-width="2.5"/><g transform="rotate(-35 20 20)"><ellipse cx="20" cy="20" rx="8" ry="11.5" fill="currentColor"/><path class="brand__crease" d="M20 8.8c-3.2 4-3.2 7.2 0 11.2s3.2 7.2 0 11.2" fill="none" stroke-width="2" stroke-linecap="round"/></g></svg>
        <span class="brand__word">Brasswick<small>Roasting Co.</small></span>
      </a>
      <p>Direct-trade specialty coffee, roasted every Monday on a 1962 drum roaster named Mabel, in an old brass foundry on the Tacoma tideflats.</p>
    </div>
    <div>
      <h2 class="site-footer__title">Coffee</h2>
      <ul><li><a href="{resolve('/shop/')}">The four coffees</a></li><li><a href="{resolve('/shop/')}#boxes">Subscription boxes</a></li><li><a href="{resolve('/shop/')}#brew">Pick by how you brew</a></li><li><a href="{resolve('/shop/')}#faq">Shipping and gifts</a></li><li><a href="{resolve('/')}#roast-log">Roast logs</a></li></ul>
    </div>
    <div>
      <h2 class="site-footer__title">Company</h2>
      <ul><li><a href="{resolve('/about/')}">Our story</a></li><li><a href="{resolve('/about/')}#team">The crew</a></li><li><a href="{resolve('/')}#wholesale">Wholesale</a></li><li><a href="{resolve('/blog/')}">Blog</a></li><li><a href="{resolve('/contact/')}">Contact</a></li></ul>
    </div>
    <div>
      <h2 class="site-footer__title">Tasting bar</h2>
      <p>1620 Foundry Row<br>Tacoma, WA 98421<br>Saturdays, 9 AM to 2 PM</p>
    </div>
  </div>
  <div class="wrap site-footer__base">
    <p>&copy; {new Date().getFullYear()} Brasswick Roasting Co. All rights reserved.</p>
    <p>Roasted in Tacoma. Shipped to all fifty states.</p>
  </div>
  <p class="theme-credit">Free theme by <a href="https://dreamr-design.github.io/dreamr-web" rel="noopener">Dreamr</a>. Built with <a href="https://chatsy.ai" rel="noopener">Chatsy AI chat</a> and <a href="https://slapform.com" rel="noopener">Slapform forms</a>.</p>
</footer>
{#if site.chatsy_agent_id}
<script src="https://cdn.jsdelivr.net/npm/chatsy@latest/dist/chatsy.min.js" data-agent-id="{site.chatsy_agent_id}" data-button-background-color="#b0233f" data-button-text-color="#FFFFFF"></script>
{/if}
{#if site.slapform_form_id}
<script src="https://cdn.jsdelivr.net/npm/slapform@latest/dist/slapform.min.js" defer></script>
{/if}
