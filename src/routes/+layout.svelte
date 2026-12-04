<script lang="ts">
	import '../app.css';

	const { children } = $props();
</script>

<div class="mx-auto flex min-h-svh max-w-360 flex-col px-6 sm:px-12 lg:px-20">
	<header class="flex items-center py-8 sm:py-10">
		<a
			href="/"
			class="text-2xl font-semibold tracking-[-0.09em] select-none"
			aria-label="Nikolay Rademacher — Startseite">nr.</a
		>
	</header>

	{@render children()}

	<footer
		class="flex flex-wrap items-center justify-between gap-x-8 gap-y-4 border-t border-neutral-200 py-6 text-sm text-neutral-500 sm:py-8"
	>
		<nav aria-label="Rechtliche Informationen" class="flex gap-6">
			<a class="transition-colors hover:text-neutral-950" href="/impressum" lang="de">Impressum</a>
			<a class="transition-colors hover:text-neutral-950" href="/datenschutz" lang="de"
				>Datenschutz</a
			>
		</nav>
		<p>© {new Date().getFullYear()} Nikolay Rademacher</p>
	</footer>
</div>
