<script lang="ts">
	import { HoverLink } from '$lib';

	const links = [
		{ text: 'Accretional', url: 'https://accretional.com', title: 'Accretional' },
		{ text: 'Svelte', url: 'https://svelte.dev', title: 'Svelte.dev' },
		{ text: 'MDN Web Docs', url: 'https://developer.mozilla.org', title: 'MDN' }
	];
</script>

<svelte:head>
	<title>Hover preview demo</title>
</svelte:head>

<main>
	<h1>Hover preview links</h1>
	<p>Hover or focus the links to see the preview card from the ExampleCard component.</p>

	<ul class="links">
		{#each links as link}
			<li>
				<HoverLink {...link} linkClass="demo-link" />
			</li>
		{/each}
	</ul>
</main>

<style>
	:global(body) {
		margin: 1.5rem;
		font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
		color: #0f172a;
		background: #ffffff;
	}

	main {
		max-width: 720px;
		display: flex;
		flex-direction: column;
		gap: 1rem;
	}

	h1 {
		margin: 0;
		font-size: 1.6rem;
	}

	p {
		margin: 0;
	}

	.links {
		margin: 0;
		padding: 0;
		list-style: none;
		display: grid;
		gap: 0.75rem;
	}

	.demo-link {
		color: #1d4ed8;
		text-decoration: underline;
		font-weight: 600;
	}
</style>
