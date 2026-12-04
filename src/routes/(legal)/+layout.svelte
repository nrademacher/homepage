<script lang="ts">
	const { children } = $props();
</script>

<main
	id="main"
	lang="de"
	class="legal-content mx-auto w-full max-w-3xl flex-1 py-12 text-base leading-7 text-neutral-600 sm:py-20"
>
	<a href="/" class="text-sm">Zur Startseite</a>
	{@render children()}
</main>

<style>
	.legal-content :global(h1) {
		margin-block: 2rem 2.5rem;
		color: var(--color-neutral-950);
		font-size: clamp(2rem, 6vw, 3.5rem);
		font-weight: 500;
		letter-spacing: -0.05em;
		line-height: 1.15;
		overflow-wrap: anywhere;
	}
	.legal-content :global(h2) {
		margin-block: 2.5rem 1rem;
		color: var(--color-neutral-950);
		font-size: 1.125rem;
		font-weight: 500;
	}
	.legal-content :global(p + p) {
		margin-top: 1rem;
	}
	.legal-content :global(address) {
		font-style: normal;
	}
	.legal-content :global(a) {
		color: var(--color-neutral-950);
		text-decoration: underline;
		text-decoration-color: var(--color-neutral-300);
		text-underline-offset: 0.25em;
		overflow-wrap: anywhere;
	}
	.legal-content :global(a:hover) {
		text-decoration-color: currentColor;
	}
</style>
