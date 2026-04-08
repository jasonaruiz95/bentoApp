<script lang="ts">
	  let items = [
    { title: "Box 1", description: "Lorem ipsum", image: "/src/lib/images/burger.png", alt: "Burger" },
    { title: "Box 2", description: "Lorem ipsum", image: "/src/lib/images/burger.png", alt: "Burger" },
    { title: "Box 3", description: "Lorem ipsum", image: "/src/lib/images/burger.png", alt: "Burger" },{ title: "Box 1", description: "Lorem ipsum", image: "/src/lib/images/burger.png", alt: "Burger" },
    { title: "Box 2", description: "Lorem ipsum", image: "/src/lib/images/burger.png", alt: "Burger" },
    { title: "Box 3", description: "Lorem ipsum", image: "/src/lib/images/burger.png", alt: "Burger" },{ title: "Box 2", description: "Lorem ipsum", image: "/src/lib/images/burger.png", alt: "Burger" },
    { title: "Box 3", description: "Lorem ipsum", image: "/src/lib/images/burger.png", alt: "Burger" },
  ];
</script>

<svelte:head>
	<title>Home</title>
	<meta name="description" content="Svelte demo app" />
</svelte:head>



<section class="bento layout-1">

{#each items as item, i}

	<article data-bento-pos={i % 9 + 1}>
          <header>
            <h2>Box {i + 1}</h2>
            <p>Lorem ipsum dolor, sit amet consectetur adipisicing elit.</p>
          </header>
          <figure>
            <img src="/src/lib/images/burger.png" alt="AI-generated anime picture">
          </figure>
        </article>
      

{/each}
</section>
        
<!-- <style>
	section {
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: center;
		flex: 0.6;
	}

	h1 {
		width: 100%;
	}

	.welcome {
		display: block;
		position: relative;
		width: 100%;
		height: 0;
		padding: 0 0 calc(100% * 495 / 2048) 0;
	}

	.welcome img {
		position: absolute;
		width: 100%;
		height: 100%;
		top: 0;
		display: block;
	}
</style> -->
