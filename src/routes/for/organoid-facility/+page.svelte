<svelte:head>
	<title>aeon.science · for the Australian Organoid Facility</title>
	<meta name="robots" content="noindex, nofollow" />
</svelte:head>

<article>
	<header>
		<p class="wordmark">aeon<span>.science</span></p>
		<p class="for">For the Australian Organoid Facility · December 2026</p>
		<h1>
			The hardware overview we owed you,<br /><span class="lit">and one question at the end.</span>
		</h1>
	</header>

	<figure>
		<img
			src="/unit/reading-head-1200.webp"
			srcset="/unit/reading-head-1200.webp 912w, /unit/reading-head.webp 1824w"
			sizes="(min-width: 64rem) 60rem, 100vw"
			width="1824"
			height="1388"
			alt="The unit, drawn from its design files: a reading head under a multi-well plate, and a robot's pipette above the same well."
		/>
		<figcaption>The unit, drawn from its design files. Designed, not yet built.</figcaption>
	</figure>

	<section>
		<h2>The hardware</h2>
		<div class="rows">
			<p>
				<b>It sits on a pipetting robot's deck.</b>
				<span
					>The plate stays in one place for the whole run. It is read from below and dosed from
					above, in the same well, without a trip to a separate imager.</span
				>
			</p>
			<p>
				<b>Version 1 reads shape.</b>
				<span
					>Brightfield, living cultures, no labels. Four objectives from 4x to 40x, switched
					automatically, so one run can cover a whole well and a single organoid.</span
				>
			</p>
			<p>
				<b>The plate is kept at culture conditions where it stands.</b>
				<span>A heated, gassed chamber around standard multi-well plates.</span>
			</p>
			<p>
				<b>The reading head is a module.</b>
				<span>Space is reserved for further reading heads. Version 1 does not have them.</span>
			</p>
			<p>
				<b>Printed and catalogue parts, assembled by hand.</b>
				<span>Nothing in it needs a factory. We are building the first unit this winter.</span>
			</p>
		</div>
	</section>

	<section>
		<h2>Where it meets your work</h2>
		<p class="lead">
			On our call you named three calls that are still made by hand for Matrigel-embedded organoids:
			when to passage, how far to fragment, and how to seed. You said the next step was an unbiased
			way to make them.
		</p>
		<div class="rows">
			<p>
				<b>The passage day, named from the images.</b>
				<span
					>Every well imaged through the run. The software would read size and shape per organoid
					and say which wells are due today.</span
				>
			</p>
			<p>
				<b>The fragments, read after the break.</b>
				<span
					>The same head would look at what was seeded and say whether to break it up further.</span
				>
			</p>
			<p>
				<b>Every run kept per well.</b>
				<span
					>Images, steps and outcome would stay together, run after run, which is the data you told
					us you are already collecting.</span
				>
			</p>
		</div>
		<p class="care">
			Where this stands: the software runs today on other labs' published recordings. We have not
			yet shown it on Matrigel-embedded organoids, and the unit is not built. That is what a study
			with you would test.
		</p>
	</section>

	<section class="ask">
		<h2>The question</h2>
		<p class="lead">
			When the first unit is imaging organoids through a whole run, and we have shown you that,
			would the facility run one side-by-side study with us?
		</p>
		<div class="rows">
			<p>
				<b>One model, your protocol.</b>
				<span
					>Your operators make the passage and fragmenting calls as they do now. Our reading makes
					the same calls on the same wells, unseen by them.</span
				>
			</p>
			<p>
				<b>Judged by your own criteria.</b>
				<span>The quality measures you already report to clients decide it, not ours.</span>
			</p>
			<p>
				<b>We run the instrument.</b>
				<span>You get the result and the images. Your data stays yours.</span>
			</p>
		</div>
		<p class="lead">
			If the answer is yes in principle, a one-page letter saying so, binding on neither side, would
			help us more than anything else you could give us this month.
		</p>
		<p class="reply">
			<a href="mailto:eric@aeon.science?subject=Side-by-side%20study">eric@aeon.science</a>
			<span>Eric Mockler, co-founder</span>
		</p>
	</section>
</article>

<style>
	article {
		width: 100%;
		max-width: 60rem;
		margin: 0 auto;
		padding: clamp(1.5rem, 5vw, 4rem) clamp(1.25rem, 5vw, 3rem) 6rem;
		box-sizing: border-box;
	}
	.wordmark {
		font-family: var(--font-display);
		font-size: 1.35rem;
		letter-spacing: 0.04em;
		margin: 0 0 clamp(2.5rem, 8vw, 5rem);
	}
	.wordmark span {
		color: var(--ink-50);
	}
	.for {
		color: var(--ink-50);
		font-size: 0.95rem;
		margin: 0 0 0.9rem;
	}
	h1 {
		font-family: var(--font-display);
		font-size: clamp(1.9rem, 5.2vw, 3.2rem);
		line-height: 1.14;
		margin: 0;
		text-align: left;
		text-wrap: balance;
	}
	.lit {
		color: var(--aeon-biolum);
	}
	figure {
		margin: clamp(2rem, 6vw, 3.5rem) calc(-1 * clamp(1.25rem, 5vw, 3rem)) 0;
	}
	figure img {
		display: block;
		width: 100%;
		height: auto;
	}
	figcaption {
		color: var(--ink-50);
		font-size: 0.9rem;
		padding: 0.6rem clamp(1.25rem, 5vw, 3rem) 0;
	}
	section {
		margin-top: clamp(3rem, 9vw, 5.5rem);
	}
	h2 {
		font-family: var(--font-display);
		font-size: clamp(1.35rem, 3.2vw, 1.8rem);
		color: var(--aeon-biolum);
		margin: 0 0 1.4rem;
	}
	.lead {
		font-size: clamp(1.08rem, 2.2vw, 1.25rem);
		line-height: 1.5;
		max-width: 46ch;
		margin: 0 0 1.8rem;
	}
	.rows p {
		display: grid;
		grid-template-columns: minmax(0, 0.8fr) minmax(0, 1.2fr);
		gap: 0.4rem 2rem;
		margin: 0;
		padding: 1.05rem 0;
		border-top: 1px solid var(--ink-12);
	}
	.rows p:last-child {
		border-bottom: 1px solid var(--ink-12);
	}
	.rows b {
		font-weight: 500;
		font-size: 1.08rem;
		line-height: 1.35;
	}
	.rows span {
		color: var(--ink-70);
		line-height: 1.5;
	}
	.care {
		color: var(--ink-70);
		max-width: 58ch;
		margin: 1.6rem 0 0;
	}
	.ask .rows {
		margin-bottom: 1.8rem;
	}
	.reply {
		display: flex;
		flex-direction: column;
		gap: 0.2rem;
		margin: 2.2rem 0 0;
	}
	.reply a {
		font-size: clamp(1.3rem, 3.4vw, 1.7rem);
		color: var(--aeon-biolum);
		border-bottom: 1px solid currentColor;
		align-self: flex-start;
	}
	.reply span {
		color: var(--ink-50);
	}
	@media (max-width: 40rem) {
		.rows p {
			grid-template-columns: 1fr;
		}
	}
</style>
