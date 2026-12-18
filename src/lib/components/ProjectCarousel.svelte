<script lang="ts">
	import { onMount } from 'svelte';
	import type { AltProjectCarouselType, ExpandedProjectCarousel } from '$lib/sanity';
	import ProjectCard from './ProjectCard.svelte';
	export let data: AltProjectCarouselType;

	let listItems = [] as HTMLLIElement[];
	let currentIndex = 0;
	let previousIndex = 0;
	$: forwardIndex = currentIndex === data.projects.length - 1 ? 0 : currentIndex + 1;
	$: backwardIndex = currentIndex === 0 ? data.projects.length - 1 : currentIndex - 1;
	$: shouldMoveFromLeft = !(previousIndex === currentIndex - 1
		|| (currentIndex === 0 && previousIndex === data.projects.length - 1));
	const incrementIndex = () => {
		if (data.projects.length < 2) return;
		previousIndex = currentIndex;
		currentIndex = currentIndex === data.projects.length - 1 ? 0 : currentIndex + 1;
	};
	const decrementIndex = () => {
		if (data.projects.length < 2) return;
		previousIndex = currentIndex;
		currentIndex = currentIndex === 0 ? data.projects.length - 1 : currentIndex - 1;
	};

	const intervalLength = 50000;
	let interval: ReturnType<typeof setInterval> | undefined;

	function resetInterval() {
		clearInterval(interval);
		interval = setInterval(() => {
			if (window.matchMedia('(prefers-reduced-motion: no-preference)').matches && !touchPeek && !advancing && !touchStart) {
				incrementIndex();
			}
		}, intervalLength);
	}

	let touchStart: { x: number; y: number } | undefined;
	function handleTouchStart(event: TouchEvent) {
		if (event.touches.length !== 1) { touchStart = undefined; return; }
		touchStart = { x: event.touches[0].clientX, y: event.touches[0].clientY };
	}
	function handleTouchEnd(event: TouchEvent) {
		const start = touchStart;
		touchStart = undefined;
		if (!start || event.changedTouches.length !== 1 || event.touches.length) return;
		const dx = event.changedTouches[0].clientX - start.x;
		const dy = event.changedTouches[0].clientY - start.y;
		if (Math.abs(dx) < 45 || Math.abs(dx) < 1.5 * Math.abs(dy)) return;
		if (data?.projects?.length < 2) return;
		if (event.cancelable) event.preventDefault();
		if (dx < 0) incrementIndex(); else decrementIndex();
		resetInterval();
	}
	function handleTouchCancel() { touchStart = undefined; }

	// A touch has no hover state: reveal the edge on press, then advance on release.
	let touchPeek: 'previous' | 'next' | undefined;
	let peekTimer: ReturnType<typeof setTimeout> | undefined;
	let advancing = false;

	function beginPeek(event: PointerEvent, direction: 'previous' | 'next') {
		if (event.pointerType !== 'touch' || !window.matchMedia('(max-width: 767px)').matches || advancing) return;
		clearTimeout(peekTimer);
		touchPeek = direction;
		resetInterval();
	}

	function finishPeek(event: PointerEvent) {
		if (event.pointerType !== 'touch' || !touchPeek || advancing) return;
		clearTimeout(peekTimer);
		// A release outside the button may not produce a click.
		peekTimer = setTimeout(() => { touchPeek = undefined; }, 450);
	}

	function cancelPeek() {
		clearTimeout(peekTimer);
		touchPeek = undefined;
		advancing = false;
	}

	function step(direction: 'previous' | 'next') {
		if (advancing) return;
		const advance = () => {
			cancelPeek();
			if (direction === 'previous') decrementIndex();
			else incrementIndex();
			resetInterval();
		};
		if (touchPeek === direction) {
			clearTimeout(peekTimer);
			advancing = true;
			// Briefly preserve the diagonal reveal even on a quick tap.
			peekTimer = setTimeout(advance, window.matchMedia('(prefers-reduced-motion: reduce)').matches ? 0 : 240);
		} else {
			advance();
		}
	}

	onMount(() => {
		resetInterval();
		return () => { clearInterval(interval); clearTimeout(peekTimer); };
	});
</script>

<section>
	{#if data?.projects?.length > 1}
		<button
			class="step-btn"
			type="button"
			class:peeking={touchPeek === 'previous'}
			on:pointerdown={(event) => beginPeek(event, 'previous')}
			on:pointerup={finishPeek}
			on:pointercancel={cancelPeek}
			on:click={() => step('previous')}>
			<div class="text-wrapper">
				<span>Previous</span>
			</div>
			<div class="img-wrapper">
				<img src={data?.projects[backwardIndex]?.image?.url} alt="" />
			</div>
		</button>
	{/if}
	<ul class="stage" on:touchstart|passive={handleTouchStart} on:touchend|nonpassive={handleTouchEnd} on:touchcancel={handleTouchCancel}>
		{#each data?.projects || [] as project, index (project?._id + index.toString())}
			<li bind:this={listItems[index]}
				class:active={currentIndex == index} aria-hidden={currentIndex !== index} inert={currentIndex !== index ? true : undefined}
				class:fromLeft={shouldMoveFromLeft}
				class:portrait={project?.image?.metadata?.dimensions?.aspectRatio < 1}
			>
				{#if project._type === 'project'}	
				<ProjectCard {project} />
				{:else if index === 0}
				<figure class="opening-graphic">
					<div class="opening-art"
						style={`--opening-image: url("${project.image.url}"); --opening-ratio: ${project.image.metadata?.dimensions?.aspectRatio || 1.644};`}>
						<img src={project.image.url} alt="" loading={index === currentIndex ? 'eager' : 'lazy'} />
					</div>
				</figure>
				{:else}
				<figure>
					<img src={project.image.url} alt="" loading={index === currentIndex ? 'eager' : 'lazy'} />
				</figure>
				{/if}
			</li>
		{/each}
	</ul>
	{#if data?.projects?.length > 1}
		<button
			class="step-btn"
			type="button"
			class:peeking={touchPeek === 'next'}
			on:pointerdown={(event) => beginPeek(event, 'next')}
			on:pointerup={finishPeek}
			on:pointercancel={cancelPeek}
			on:click={() => step('next')}
		>
			<div class="text-wrapper">
				<span>Next</span>
			</div>
			<div class="img-wrapper">
				<img src={data?.projects[forwardIndex]?.image?.url} alt="" />
			</div>
		</button>
	{/if}
	<ul class="dots" aria-label="Choose slide">
		{#each data?.projects || [] as project, index (project?._id + index.toString())}
			<li>
				<button
					class:active={index === currentIndex}
					type="button"
					aria-label={`Show slide ${index + 1}`}
					aria-current={index === currentIndex ? 'true' : undefined}
					on:click={() => {
						currentIndex = index;
						resetInterval();
					}}
				/>
			</li>
		{/each}
	</ul>
</section>

<style lang="postcss">
	section {
		gap: 1rem;
		@apply mx-auto;
		position: relative;
		block-size: 100vh;
		overflow: hidden;
	}

	ul {
		display: flex;
		gap: 1rem;
		list-style: none;
		margin: 0;
		padding: 0;
	}

	.stage {
		block-size: 100%;
	}

	.dots {
		position: absolute;
		bottom: 10px;
		display: flex;
		justify-content: center;
		width: 100%;
		gap: 1ch;
	}

	.stage li {
		display: grid;
		place-content: center;
		@apply sr-only;
	}

	.stage li.active {
		--dir: 1; /* from the right by default */
		@apply not-sr-only;
		animation: slide .3s ease-out forwards;
		min-inline-size: 100%;
		min-block-size: 600px;
		block-size: 100%;
	}

	.stage li.fromLeft {
		--dir: -1; /* from the left */
	}

	@keyframes slide {
		from {
			opacity: 0;
			transform: translateX(calc(var(--dir) * 10px));
		}
		to {
			opacity: 1;
			transform: translateX(0);
		}
	}

	/* Image slide styles */
	.stage li > figure {
		@apply max-w-full h-full;
	}

    .stage li img {
        object-fit: cover;
        object-position: center;
        width: 100%;
        height: 100%;
        position: absolute;
        inset: 0;
    }

	/* Project slides styles */
	.stage li > :global(a) {
		@apply absolute inset-0;
	}

	.stage li.portrait :global(img) {
        object-fit: contain;
    }

	.step-btn {
		--outline: black;
        --thickness: 1px;
		text-shadow:
            calc(-1 * var(--thickness)) calc(-1 * var(--thickness)) 0 var(--outline),
            var(--thickness) calc(-1 * var(--thickness)) 0 var(--outline),
            calc(-1 * var(--thickness)) var(--thickness) 0 var(--outline),
			var(--thickness) var(--thickness) 0 var(--outline);
		--inset: -5px;
		--swing: 12deg;
		position: absolute;
		top: 0;
		bottom: 0;
		width: 180px;
		left: var(--inset);
		z-index: 1;
		@apply text-zinc-400 hover:text-zinc-50;
		letter-spacing: 0.1ch;
		font-family: 'Poppins', sans-serif;
		font-weight: 200;
		background: transparent;
		border: none;
		font-size: 2rem;
		transform-origin: center;
		text-align: center;
	}

	.text-wrapper {
		position: absolute;
		inset: 0;
		display: grid;
		align-content: center;
		justify-content: flex-start;
		transform-origin: top left;
		transform: rotate(0);
		transition: transform .11s ease-out;
	}

	.text-wrapper span {
		transform-origin: center;
        transform: translateX(-50%) rotate(90deg) translateY(-100%);
	}

	.step-btn:last-of-type .text-wrapper span {
		transform: translateX(50%) rotate(-90deg) translateY(-100%);
	}

	.step-btn:last-of-type .text-wrapper {
		transform-origin: top right;
		justify-content: flex-end;
	}

	.step-btn:hover .text-wrapper {
		transform: rotate(calc(-1 * var(--swing)));
	}

	.step-btn:last-of-type:hover .text-wrapper {
		transform: rotate(var(--swing));
	}

	.step-btn .img-wrapper {
		position: absolute;
		top: 0;
		z-index: -1;
		@apply h-full w-full;
		clip-path: polygon(0 0, 0 100%, 0 100%);
		transition: clip-path .11s ease-out;
	}

	.step-btn:last-of-type .img-wrapper {
		clip-path: polygon(100% 0, 100% 100%, 100% 100%);
	}

	.step-btn img {
		@apply h-full w-full object-cover;
		object-position: center;
	}

	button.step-btn:last-of-type {
		left: auto;
		right: var(--inset);
	}

	.step-btn:hover .img-wrapper {
		clip-path: polygon(0 0, 100% 100%, 0 100%);
	}

	.step-btn:last-of-type:hover .img-wrapper {
		clip-path: polygon(100% 0, 100% 100%, 0 100%);
	}

	.dots button {
		@apply w-3 h-3 rounded-full;
		display: block;
		padding: 0;
		margin: 0;
		border: solid 1px;
		@apply border-slate-400 bg-zinc-900;
	}

	.dots button:hover {
		@apply bg-slate-600;
	}

	.dots button.active {
		@apply bg-slate-200 border-slate-200;
	}

	@media (prefers-reduced-motion: reduce) {
		.stage li.active { animation: none; }
	}

	@media (max-width: 767px) {
		section {
			display: grid;
			grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
			grid-template-rows: minmax(0, 1fr);
			gap: 0;
			block-size: 100vh;
			block-size: 100svh;
			padding: 0;
			background: #171717;
			overflow: hidden;
		}

		.stage {
			grid-column: 1 / -1;
			grid-row: 1;
			touch-action: pan-y pinch-zoom;
			block-size: 100%;
			min-block-size: 0;
			min-width: 0;
		}

		.stage li.active {
			position: relative;
			display: block;
			min-block-size: 0;
			block-size: 100%;
			aspect-ratio: auto;
			width: 100%;
		}

		.stage li:not(.active) { display: none; }
		.stage li img { object-fit: contain; }

		/* Extend the opening graphic's own edge colors instead of letterboxing it.
		   The source image and its typography remain at their native proportions. */
		.stage li > figure.opening-graphic {
			display: grid;
			place-items: center;
			width: 100%;
			height: 100%;
			margin: 0;
			overflow: hidden;
		}

		.opening-art {
			position: relative;
			width: min(100%, calc(100vh * var(--opening-ratio)));
			width: min(100%, calc(100svh * var(--opening-ratio)));
			aspect-ratio: var(--opening-ratio);
		}

		.opening-art::before,
		.opening-art::after {
			content: '';
			position: absolute;
			left: 0;
			right: 0;
			height: 2px;
			background-image: var(--opening-image);
			background-size: 100% auto;
			background-repeat: no-repeat;
			transform: scaleY(-600);
			pointer-events: none;
		}

		.opening-art::before {
			top: 3px;
			background-position: center -3px;
			transform-origin: center top;
		}

		.opening-art::after {
			bottom: 3px;
			background-position: center calc(100% + 3px);
			transform-origin: center bottom;
		}

		.stage li .opening-art img {
			position: absolute;
			inset: 0;
			width: 100%;
			height: 100%;
			z-index: 1;
			object-fit: contain;
			-webkit-mask-image: linear-gradient(to bottom, transparent, #000 3px, #000 calc(100% - 3px), transparent);
			mask-image: linear-gradient(to bottom, transparent, #000 3px, #000 calc(100% - 3px), transparent);
		}

		.stage li > :global(a img) { width: 100%; object-fit: cover; }
		.stage li.portrait > :global(a img) { object-fit: contain; }
		.stage li > :global(a span) { opacity: 1; transform: none; bottom: calc(44px + env(safe-area-inset-bottom, 0px)); }
		/* Keep the original unfilled labels and diagonal adjacent-image reveal. */
		.step-btn, button.step-btn:last-of-type {
			position: relative;
			inset: auto;
			grid-row: 1;
			grid-column: 1 / -1;
			align-self: stretch;
			justify-self: start;
			z-index: 2;
			width: clamp(44px, 15vw, 112px);
			height: auto;
			background: transparent;
			border: none;
			border-radius: 0;
			color: #f4f4f5;
			font-size: clamp(1rem, 4vw, 1.5rem);
			font-weight: 200;
			text-shadow: 0 1px 3px #000, 0 0 2px #000;
			--swing: 8deg;
			touch-action: pan-y pinch-zoom;
		}

		button.step-btn:last-of-type { justify-self: end; }

		.step-btn .img-wrapper {
			display: block;
			z-index: 0;
			inset: 0;
			pointer-events: none;
		}

		.step-btn .text-wrapper,
		.step-btn:hover .text-wrapper,
		.step-btn:last-of-type .text-wrapper,
		.step-btn:last-of-type:hover .text-wrapper {
			place-content: center;
			transform: none;
			z-index: 1;
			pointer-events: none;
		}

		.text-wrapper span,
		.step-btn:last-of-type .text-wrapper span {
			writing-mode: vertical-rl;
			text-orientation: mixed;
			transform: none;
			line-height: 1;
		}

		.step-btn:last-of-type .text-wrapper span { transform: rotate(180deg); }

		/* Ignore sticky synthesized hover on touch devices. */
		.step-btn:hover .img-wrapper { clip-path: polygon(0 0, 0 100%, 0 100%); }
		.step-btn:last-of-type:hover .img-wrapper { clip-path: polygon(100% 0, 100% 100%, 100% 100%); }

		.step-btn.peeking .img-wrapper,
		.step-btn:focus-visible .img-wrapper {
			clip-path: polygon(0 0, 100% 100%, 0 100%);
		}

		.step-btn:last-of-type.peeking .img-wrapper,
		.step-btn:last-of-type:focus-visible .img-wrapper {
			clip-path: polygon(100% 0, 100% 100%, 0 100%);
		}

		.step-btn.peeking .text-wrapper,
		.step-btn:focus-visible .text-wrapper { transform: rotate(calc(-1 * var(--swing))); }
		.step-btn:last-of-type.peeking .text-wrapper,
		.step-btn:last-of-type:focus-visible .text-wrapper { transform: rotate(var(--swing)); }

		.step-btn:focus-visible {
			outline: 2px solid #f4f4f5;
			outline-offset: -2px;
		}

		/* Match the desktop's small outlined circles; keep the cluster compact. */
		.dots {
			position: absolute;
			bottom: calc(5px + env(safe-area-inset-bottom, 0px));
			left: 50%;
			transform: translateX(-50%);
			width: 33.333%;
			z-index: 4;
			flex-wrap: wrap;
			gap: 0;
			align-items: center;
		}

		.dots li { flex: 0 0 clamp(12px, 4vw, 18px); }

		.dots button {
			display: grid;
			place-items: center;
			width: 100%;
			height: 32px;
			border: none;
			background: transparent;
			border-radius: 0;
		}

		.dots button::after {
			content: '';
			display: block;
			width: clamp(8px, 2.5vw, 11px);
			height: clamp(8px, 2.5vw, 11px);
			border: 1px solid #94a3b8;
			background: #18181b;
			border-radius: 50%;
		}

		.dots button.active, .dots button:hover { background: transparent; border: none; }
		.dots button.active::after { background: #e2e8f0; border-color: #e2e8f0; }
		.dots button:focus-visible { outline: 1px solid #e2e8f0; outline-offset: -1px; }

	}
	@media (max-width: 767px) and (hover: hover) and (pointer: fine) {
		.step-btn:hover .img-wrapper { clip-path: polygon(0 0, 100% 100%, 0 100%); }
		.step-btn:last-of-type:hover .img-wrapper { clip-path: polygon(100% 0, 100% 100%, 0 100%); }
		.step-btn:hover .text-wrapper { transform: rotate(calc(-1 * var(--swing))); }
		.step-btn:last-of-type:hover .text-wrapper { transform: rotate(var(--swing)); }
	}

	@media (prefers-reduced-motion: reduce) {
		.step-btn .img-wrapper, .step-btn .text-wrapper { transition: none; }
	}
</style>
