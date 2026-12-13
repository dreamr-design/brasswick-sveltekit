<script>
  import { asset, resolve } from '$app/paths';

  let { data } = $props();
  const post = $derived(data.post);
</script>

<main id="main">
  <article class="post">
    <header class="page-hero post-hero">
      <div class="wrap post-wrap">
        <p class="kicker">The journal</p>
        <h1>{post.title}</h1>
        <p class="lead">{post.description}</p>
        <p class="post-meta"><span>Brasswick Roasting Co.</span><span>{post.date}</span></p>
      </div>
    </header>

    <div class="wrap post-wrap">
      <img class="post-lead" src="{asset('assets/' + post.cover)}" alt="{post.alt}" width="1200" height="720">

      <div class="post-body">
        <post.component />
      </div>

      <p class="post-back"><a href="{resolve('/blog/')}"><span aria-hidden="true">&larr;</span> Back to the journal</a></p>
    </div>
  </article>
</main>
