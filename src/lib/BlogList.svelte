<script>
  import { asset, resolve } from '$app/paths';

  let { data } = $props();
</script>

<main id="main">
  <section class="page-hero">
    <div class="wrap">
      <p class="kicker">The journal</p>
      <h1>Notes from the bench, written between batches.</h1>
      <p class="lead">What we paid, how we roasted it, and what we learned behind other people's espresso machines. A new entry every six weeks or so, on a Monday, after Mabel cools down.</p>
    </div>
  </section>

  <section class="section section--flush" aria-label="Latest posts">
    <div class="wrap">
      <div class="post-grid">
        {#each data.posts as post}
          <article class="post-card">
            <img class="post-card__img" src="{asset('assets/' + post.cover)}" alt="{post.alt}" width="1200" height="720" loading="lazy">
            <div class="post-card__body">
              <p class="post-card__tag">Journal</p>
              <h2><a href="{resolve(post.url)}">{post.title}</a></h2>
              <p>{post.description}</p>
              <p class="post-meta"><span>Brasswick</span><span>{post.date}</span></p>
            </div>
          </article>
        {/each}
      </div>

      <nav class="pagination" aria-label="Blog pages">
        {#if data.paginator.prev}<a class="pagination__step" href="{resolve(data.paginator.prev)}"><span aria-hidden="true">&larr;</span> Newer</a>{/if}
        {#if data.paginator.next}<a class="pagination__step pagination__step--older" href="{resolve(data.paginator.next)}">Older <span aria-hidden="true">&rarr;</span></a>{/if}
      </nav>
    </div>
  </section>

  <section class="cta" aria-labelledby="cta-title">
    <div class="wrap cta__inner">
      <h2 id="cta-title">Taste what we write about.</h2>
      <p>Every coffee in the journal is on the bench this month. Your first bag ships Tuesday.</p>
      <div class="actions">
        <a class="btn btn--light btn--lg" href="{resolve('/shop/')}">Shop the bench</a>
        <a class="btn btn--outline-light btn--lg" href="{resolve('/contact/')}">Write to us</a>
      </div>
    </div>
  </section>
</main>
