<section class="py-20 md:py-28">
	<div class="container-wide">
		<div class="max-w-3xl">
			<p class="text-label animate-fade-in mb-4">Idea Box</p>
			<h1 class="display-large animate-fade-in-up delay-100 mb-6">
				Send a popcorn idea to the<br>
				<span class="text-accent">Popcorn Lab</span>
			</h1>
			<p class="animate-fade-in-up delay-200 text-xl leading-relaxed opacity-80">
				Have a flavor, a topping, or a silly name? Drop it here and we will add it to
				Poppy's taste-test list.
			</p>
		</div>
	</div>
</section>

<div class="container-wide">
	<div class="section-divider"></div>
</div>

<section class="py-16">
	<div class="container-wide">
		<div class="grid gap-12 lg:grid-cols-5">
			<div class="lg:col-span-2">
				<div class="space-y-8">
					<div class="animate-fade-in-up delay-200">
						<p class="text-label mb-2">Grown-up Email</p>
						<a href="mailto:hello@poppyspopcorn.com"
						   class="text-xl font-medium transition-colors hover:text-[var(--color-coral)]">
							hello@poppyspopcorn.com
						</a>
					</div>

					<div class="animate-fade-in-up delay-300">
						<p class="text-label mb-2">Best Time</p>
						<p class="text-lg opacity-80">
							Right after snack time
						</p>
					</div>

					<div class="animate-fade-in-up delay-400">
						<p class="text-label mb-2">Lab Location</p>
						<p class="text-lg opacity-80">
							Somewhere between the couch and the popcorn bowl
						</p>
					</div>
				</div>

				<div class="mt-12 animate-fade-in-up delay-500">
					<p class="text-label mb-4">Popcorn Tip</p>
					<p class="opacity-70">
						Ask a grown-up before popping kernels. Safety first, then snack magic.
					</p>
				</div>
			</div>

			<div class="lg:col-span-3">
				<div class="card animate-scale-in delay-300">
					<h2 class="display-medium mb-2" style="font-size: 1.5rem;">Share Your Idea</h2>
					<p class="mb-8 opacity-70">
						We read every message and add the best ones to Poppy's list.
					</p>

					<form class="space-y-6">
						<div class="grid gap-6 sm:grid-cols-2">
							<div>
								<label for="name" class="text-label mb-2 block">Your Name</label>
								<input
									type="text"
									id="name"
									name="name"
									class="w-full border border-[var(--color-cream-dark)] bg-transparent px-4 py-3 transition-colors focus:border-[var(--color-coral)] focus:outline-none"
									placeholder="Popcorn pal"
								/>
							</div>
							<div>
								<label for="email" class="text-label mb-2 block">Grown-up Email</label>
								<input
									type="email"
									id="email"
									name="email"
									class="w-full border border-[var(--color-cream-dark)] bg-transparent px-4 py-3 transition-colors focus:border-[var(--color-coral)] focus:outline-none"
									placeholder="grownup@email.com"
								/>
							</div>
						</div>

						<div>
							<label for="flavor" class="text-label mb-2 block">Flavor Name</label>
							<input
								type="text"
								id="flavor"
								name="flavor"
								class="w-full border border-[var(--color-cream-dark)] bg-transparent px-4 py-3 transition-colors focus:border-[var(--color-coral)] focus:outline-none"
								placeholder="Twinkle Sprinkle"
							/>
						</div>

						<div>
							<label for="message" class="text-label mb-2 block">What's in the Bowl?</label>
							<textarea
								id="message"
								name="message"
								rows="5"
								class="w-full resize-none border border-[var(--color-cream-dark)] bg-transparent px-4 py-3 transition-colors focus:border-[var(--color-coral)] focus:outline-none"
								placeholder="Tell us the mix-ins, toppings, and anything extra fun..."
							></textarea>
						</div>

						<button type="submit" class="btn-primary">
							Send to Poppy
							<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
								<path d="M22 2L11 13M22 2l-7 20-4-9-9-4 20-7z" />
							</svg>
						</button>
					</form>
				</div>
			</div>
		</div>
	</div>
</section>

<section class="py-16">
	<div class="container-wide">
		<div class="card card-accent animate-fade-in-up p-10 md:p-14">
			<div class="max-w-2xl">
				<h2 class="display-medium mb-6">Quick Popcorn Questions</h2>

				<div class="space-y-6">
					<div>
						<h3 class="mb-2 text-lg font-medium" style="color: var(--color-ink);">
							What if my idea is super silly?
						</h3>
						<p class="opacity-80">
							Silly is perfect. That is how the best flavors are born.
						</p>
					</div>

					<div>
						<h3 class="mb-2 text-lg font-medium" style="color: var(--color-ink);">
							Can I send more than one idea?
						</h3>
						<p class="opacity-80">
							Yes! We love a long list. One idea per message keeps the lab organized.
						</p>
					</div>

					<div>
						<h3 class="mb-2 text-lg font-medium" style="color: var(--color-ink);">
							Will you actually try it?
						</h3>
						<p class="opacity-80">
							If the ingredients are safe and the grown-ups approve, we will give it a pop.
						</p>
					</div>
				</div>
			</div>
		</div>
	</div>
</section>
