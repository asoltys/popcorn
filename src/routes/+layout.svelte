<script lang="ts">
	import '../app.css';

	let { children } = $props();
</script>

<svelte:head>
	<title>Poppy's Popcorn Lab</title>
	<meta name="description" content="A bright, playful popcorn playground made for Poppy." />
</svelte:head>

<div class="page-wrapper">
	<!-- Navigation -->
	<nav class="nav-main">
		<div class="container-wide flex items-center justify-between">
			<a href="/" class="nav-logo">
				<img src="/logo.svg" alt="Poppy's Popcorn Lab" class="h-12" />
			</a>
			<div class="flex items-center gap-8">
				<a href="/" class="nav-link">Home</a>
				<a href="/about" class="nav-link">About Poppy</a>
				<a href="/contact" class="nav-link">Idea Box</a>
			</div>
		</div>
	</nav>

	<!-- Main Content -->
	<main>
		{@render children()}
	</main>

	<!-- Footer -->
	<footer class="footer-main">
		<div class="container-wide">
			<div class="grid gap-12 md:grid-cols-3">
				<!-- Brand Column -->
				<div>
					<img src="/logo.svg" alt="Poppy's Popcorn Lab" class="h-14 brightness-0 invert opacity-90" />
					<p class="text-sm leading-relaxed opacity-80">
						Popcorn ideas, tiny experiments, and a whole lot of giggles.
						Built as a cozy snack lab for Poppy.
					</p>
				</div>

				<!-- Quick Links -->
				<div>
					<p class="text-label mb-4" style="color: var(--color-butter);">Explore</p>
					<div class="flex flex-col gap-2">
						<a href="/" class="text-sm">Home</a>
						<a href="/about" class="text-sm">About Poppy</a>
						<a href="/contact" class="text-sm">Idea Box</a>
					</div>
				</div>

				<!-- Contact Info -->
				<div>
					<p class="text-label mb-4" style="color: var(--color-butter);">Popcorn Rules</p>
					<p class="text-sm opacity-80">
						Ask a grown-up for help.<br>
						Share the crunchy joy.
					</p>
				</div>
			</div>

			<!-- Bottom Bar -->
			<div class="mt-12 border-t border-white/10 pt-6 text-center">
				<p class="text-xs opacity-60">
					&copy; 2026 Poppy's Popcorn Lab. All rights reserved.
				</p>
			</div>
		</div>
	</footer>
</div>
