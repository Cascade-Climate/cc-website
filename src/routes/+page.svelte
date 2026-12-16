<script>
	import farm1 from '$lib/images/nature/farm1.webp';
	import farm2 from '$lib/images/nature/farm2.webp';
	import ocean1 from '$lib/images/nature/ocean1.webp';
	import ocean2 from '$lib/images/nature/ocean2.webp';
	import policy from '$lib/images/nature/policy.webp';
	import cost from '$lib/images/nature/cost.webp';
	import bedrockInitiativeHero from '$lib/images/nature/bedrock-initiative-hero.png';
	import heroPhoto4 from '$lib/images/hero.webp';
	import newblock1 from '$lib/images/supporters/newblock-1.webp';
	import lrmCylinders from '$lib/images/lrm-cylinders-hero.jpg';
</script>

<svelte:head>
	<title>Cascade Climate</title>
	<meta
		name="description"
		content="Advancing emerging climate solutions from stuck to self-sustaining scale"
	/>
</svelte:head>
<div>
	<a class="bedrock-topbar" href="/our-work/refrigerant-management-and-transition/costs">
		<span>Introducing the LRM Cost Explorer, a new tool that breaks down what lifecycle refrigerant management actually costs</span>
	</a>
	<section id="headline" style="width: 100%;">
		<h1>
			Advancing emerging climate solutions from stuck to self-sustaining scale
		</h1>
	</section>
	<section id="about">
		<img src={heroPhoto4} alt="Cascade Climate" />
		<div>
			<p style="font-weight: 200;">
				Decarbonization is essential to a livable planet, but insufficient on its own.
			</p>
			<p style="font-weight: 200;">
				However fast we move, decarbonization can't close three widening gaps in the world's climate response: putting the brakes on near-term warming, removing accumulated carbon from the atmosphere, and protecting the people and ecosystems most at risk from irreversible shifts in Earth systems.
			</p>
			<p style="font-weight: 200;">
				Many emerging solutions could help close these gaps but are held back by missing pieces across science, markets, and policy. Putting the puzzle together isn't anyone's primary job. We've made it ours.
			</p>
			<p style="font-weight: 200;">
				Cascade assembles that puzzle through partnership: diagnosing what emerging solutions need to take hold, building missing foundations with the right collaborators, and orchestrating action that no single actor can take alone.
			</p>
			<p style="font-weight: 200;">
				Our current work is focused on enhanced rock weathering, our entry point in durable carbon removal, and lifecycle refrigerant management, our entry point in super pollutant mitigation.
			</p>
			<a class="about-more" href="/about-cascade">Learn more</a>
		</div>
	</section>

	<section id="our-work">
		<!-- <h3><a href="about-cascade">ABOUT US ↗</a></h3>
		<h4 style="text-align: center; margin: 18px; font-weight: 200; line-height: 1.4; font-size: 150%;">
			Cascade is a philanthropy-backed nonprofit helping mobilize a comprehensive response to the climate crisis by <b>accelerating high-potential solutions that remain on the margins of mainstream climate action</b>. We do this by leading ambitious initiatives spanning markets, policy and science to overcome the biggest bottlenecks to progress.
		</h4>

		<hr style="margin: 48px;"> -->

		<h3>SPOTLIGHT ON <a href="/our-work">OUR WORK ↗</a></h3>
		<div class="spotlights">
			<div class="spotlight">
				<img
					src="/images/blog/crn-brazil-hero.jpg"
					alt="A gloved hand rests on reddish rock powder in a field sieve"
				/>
				<h2>Kicking off coordinated ERW research in Brazil</h2>
				<p>
					The first CRN site has launched in Mato Grosso, Brazil. Meet the team and learn what comparable
					evidence generation means for the future of ERW.
				</p>
				<a href="/bedrock-initiative/CRN/blog/launch">Learn More</a>
			</div>
			<div class="spotlight">
				<img src={lrmCylinders} alt="Stacked refrigerant cylinders" />
				<h2>Introducing the LRM Cost Explorer</h2>
				<p>Discover how our new tool estimates the operational and capital costs of recovering and responsibly managing refrigerants.</p>
				<a href="/our-work/refrigerant-management-and-transition/costs">Learn More</a>
			</div>
			<div class="spotlight">
				<img
					src="/images/blog/erw-data-quarry-hero.png"
					alt="Aerial view of an industrial rock quarry"
				/>
				<h2>ERW Data Quarry: Latest Updates</h2>
				<p>
					Ten unique datasets are now available, each a window into a real-world ERW project. We encourage
					researchers to request data to advance non-commercial ERW science.
				</p>
				<a href="/erw/dq-updates" target="_blank">Learn More</a>
			</div>
			<div class="spotlight">
				<img src={bedrockInitiativeHero} alt="Bedrock Initiative" />
				<h2>Cascade announces Bedrock Initiative to unlock potential of enhanced rock weathering</h2>
				<p>
					Learn how the Bedrock Initiative will critically strengthen the evidence base for ERW.
				</p>
				<a href="/bedrock-initiative">Learn More</a>
			</div>
			<div class="spotlight">
				<img src="/images/blog/christie-chau-OA07q0V2R94-unsplash.jpg" alt="Lifecycle Refrigerant Management" />
				<h2>Can the right sequence unlock refrigerant recovery at scale?</h2>
				<p>
					Learn how Cascade is sequencing financing, policy, and markets to build practical refrigerant recovery systems in Southeast Asia.
				</p>
				<a href="/blog/lrm-financing" target="_blank">Learn More</a>
			</div>
		</div>

		<hr style="margin: 64px;">

		<h3>RECENT <a href="/blog">BLOGS ↗</a></h3>
		<div id="blog">
	<div id="post-list">

		<div class="post">
			<h1>
				<a href="/bedrock-initiative/CRN/blog/launch" target="_blank" style="color: var(--color-accent);">
					First Site Launches in Brazil for Global ERW Coordinated Research Network
				</a>
			</h1>
			<p>
				The first CRN site has launched in Mato Grosso, Brazil. Meet the team and learn what comparable evidence generation means for the future of ERW.
			</p>
			<p class="details">
				<span class="date">11/19/2026</span>
				·
				<span class="read-time">8 MIN READ</span>
			</p>
		</div>

		<hr>

		<div class="post">
			<h1>
				<a href="/erw/dq-updates" target="_blank" style="color: var(--color-accent);">
					ERW Data Quarry: Latest Updates
				</a>
			</h1>
			<p>
				Ten unique datasets are now available, each a window into a real-world ERW project. We encourage researchers
				to request data to advance non-commercial ERW science.
			</p>
			<p class="details">
				<span class="date">11/12/2026</span>
				·
				<span class="read-time">10 MIN READ</span>
			</p>
		</div>

		<hr>

		<div class="post">
			<h1>
				<a href="/bedrock-initiative/modeling/blog/may-workshop" target="_blank" style="color: var(--color-accent);">
					Mapping the Terrain: Notes from the ERW Modeling Workshop
				</a>
			</h1>
			<p>
				Cascade convened fifteen ERW modelers and empiricists in New York City to kick off Bedrock Initiative&apos;s Model Acceleration effort. Here&apos;s what we learned, together.
			</p>
			<p class="details">
				<span class="date">07/22/2026</span>
				·
				<span class="read-time">5 MIN READ</span>
			</p>
		</div>

		<hr>

		<div class="post">
			<h1>
				<a href="/blog/why-bedrock" target="_blank" style="color: var(--color-accent);">
					Why Bedrock? The Case for Coordinated ERW Research Now
				</a>
			</h1>
			<p>
				Learn why we launched the Bedrock Initiative, designed to provide coordinated, independent, long-term ERW research the whole field can rely on.
			</p>
			<p class="details">
				<span class="date">06/02/2026</span>
				·
				<span class="read-time">7 MIN READ</span>
			</p>
		</div>

		<hr>

		<div class="post">
			<h1>
				<a href="/blog/LRM-gaps" target="_blank" style="color: var(--color-accent);">
					Lifecycle Refrigerant Management: Closing Critical Gaps in Global Climate Policy
				</a>
			</h1>
			<p>
				Why LRM matters, what's blocking progress, and how strategic interventions can unlock immediate climate wins and build economic resilience.
			</p>
			<p class="details">
				<span class="date">02/19/2026</span>
				·
				<span class="read-time">8 MIN READ</span>
			</p>
		</div>

		<hr>

		<div class="post">
			<h1>
				<a href="/blog/crn-eoi" target="_blank" style="color: var(--color-accent);">
					Call for Expressions of Interest: Coordinated Research Network for Enhanced Rock Weathering
				</a>
			</h1>
			<p>
				Cascade is standing up a global Coordinated Research Network (CRN) of standardized ERW experimental field trials across diverse global geographies.
			</p>
			<p class="details">
				<span class="date">02/05/2026</span>
				·
				<span class="read-time">5 MIN READ</span>
			</p>
		</div>

		<hr>

		<div class="post">
			<h1>
				<a href="/blog/accounting-and-claims-for-super-pollutants" target="_blank" style="color: var(--color-accent);">
					Beyond GWP100: Accounting and Claims for Short-Lived and Long-Lived Climate Pollutants
				</a>
			</h1>
			<p>
				Learn how Cascade is driving strong community alignment on the credibility of corporate and international credit claims, and read our latest report.
			</p>
			<p class="details">
				<span class="date">01/21/2026</span>
				·
				<span class="read-time">4 MIN READ</span>
			</p>
		</div>

		<hr>

		<div class="post">
			<h1>
				<a href="/blog/drawdown-to-durable" target="_blank" style="color: var(--color-accent);">
					From Drawdown to Durable Storage: Understanding ERW in EU Carbon Removal Policy
				</a>
			</h1>
			<p>
				Briding the gap between introductory ERW explainers and technical documents, this blog offers an in-depth look at ERW’s attributes as a high-integrity carbon removal pathway. While ERW has clear strengths relative to the criteria, realizing its significant potential for carbon removal and co-benefits requires addressing distinct challenges.
			</p>
			<p class="details">
				<span class="date">09/17/2025</span>
				·
				<span class="read-time">12 MIN READ</span>
			</p>
		</div>

		<hr>

		<div class="post">
			<h1>
				<a href="/blog/weathering-potential-explorer" target="_blank" style="color: var(--color-accent);">
					Introducing the Weathering Potential Explorer: A Global Screening Tool for Enhanced Rock Weathering Potential
				</a>
			</h1>
			<p>
				We built the Weathering Potential Explorer, an interactive global map that can support successful ERW deployments by pinpointing regions where relative environmental conditions could favor rapid silicate weathering.
			</p>
				<p class="details">
					<span class="date">08/14/2025</span>
					·
					<span class="read-time">2 TO 20 MIN READ</span>
				</p>
		</div>

		<hr>

		<div class="post">
			<h1>
				<a href="/blog/recommendations-from-foundations" target="_blank" style="color: var(--color-accent);">
					Recommendations from <em>Foundations</em> as the EU Explores Enhanced Rock Weathering
				</a>
			</h1>
			<p>
				As the EU explores enhanced rock weathering under the Carbon Removal and Carbon Farming (CRCF) we highlight four key recommendations from Foundations. A high quality methodology under the EU CRCF will send a clear signal to the market about minimum requirements for robust quantification and environmental health and safety.			</p>
				<p class="details">
					<span class="date">06/02/2025</span>
					·
					<span class="read-time">8 MIN READ</span>
				</p>
		</div>

		<hr>

		<div class="post">
			<h1>
				<a href="/blog/metal-accumulation-calculator" target="_blank" style="color: var(--color-accent);">
					ERW Metal Accumulation Calculator
				</a>
			</h1>
			<p>
				As enhanced rock weathering gains momentum as a promising carbon removal approach, we need to ensure it remains environmentally sound. The ERW-MAC helps practitioners understand potential metal accumulation risks in soils from ERW deployments using intentionally conservative assumptions.
			</p>
				<p class="details">
					<span class="date">04/30/2025</span>
					·
					<span class="read-time">18 MIN READ</span>
				</p>
		</div>

		<hr>

		<div class="post">
			<h1>
				<a href="https://cascadeclimate.org/CRA0225_Enhanced_Rock_Weathering.pdf" target="_blank" style="color: var(--color-accent);">
					Farming with Rocks: Research Priorities for Enhanced Weathering
				</a>
			</h1>
			<p>
				The purpose of this report is to introduce policy stakeholders—particularly those in the U.S. and EU—to ERW, and to highlight opportunities to further support this promising carbon removal and agricultural land management practice through both new and existing policy levers.
			</p>
			<p class="details">
				<span class="date">02/20/2025</span>
				·
				<span class="read-time">10 MIN READ</span>
			</p>
		</div>

	</section>
</div>

<style>
	#headline h1 {
		padding: 4rem 4rem;
		text-align: center;
		margin-top: 1rem;
		margin-bottom: 1rem;
	}

	a {
		text-decoration: none;
	}

	h1 {
		margin-top: 2rem;
		margin-bottom:2rem;
		font-weight: 300;
		line-height: 1.4;
	}

	#about div {
		background-color: var(--color-dark);
		padding: 1rem 4rem 3rem;
		color: var(--color-light);
	}

	#about p + p {
		margin-top: 1rem;
	}

	#about img {
		margin: 0;
		display: block;
	}

	#about {
		display: flex;
		flex-direction: column;
	}

	h3 {
		font-weight: 300;
		font-size: 1.2rem;
	}

	h3 a {
		font-weight: 550;
		color: var(--color-text);
	}

	#our-work {
		padding: 1.5rem 4rem 2rem;
	}

	#our-work > h3 {
		margin-top: 0;
	}

	.bedrock-topbar {
		display: block;
		width: calc(100% - 2rem);
		margin: 0.6rem auto 0;
		padding: 0.95rem 1.1rem;
		background: color-mix(in srgb, var(--color-dark) 88%, var(--color-accent));
		color: var(--color-light);
		font-weight: 400;
		line-height: 1.45;
		text-decoration: none;
		text-align: center;
		border: 1px solid color-mix(in srgb, var(--color-light) 26%, transparent);
		border-radius: 0.95rem;
		box-shadow:
			0 6px 18px color-mix(in srgb, var(--color-dark) 18%, transparent),
			inset 0 1px 0 color-mix(in srgb, var(--color-light) 12%, transparent);
		cursor: pointer;
		transition:
			background-color 0.15s ease,
			box-shadow 0.15s ease,
			transform 0.15s ease;
	}

	.bedrock-topbar:hover {
		background: color-mix(in srgb, var(--color-dark) 84%, var(--color-accent));
		box-shadow:
			0 10px 24px color-mix(in srgb, var(--color-dark) 24%, transparent),
			inset 0 1px 0 color-mix(in srgb, var(--color-light) 16%, transparent);
		transform: translateY(-1px);
	}

	.bedrock-topbar:focus-visible {
		outline: 2px solid color-mix(in srgb, var(--color-highlight) 86%, transparent);
		outline-offset: -2px;
	}

	.bedrock-topbar:active {
		background: color-mix(in srgb, var(--color-dark) 80%, var(--color-accent));
	}

	.spotlights {
		display: flex;
		gap: 1.5rem;
		justify-content: space-between;
	}

	.spotlight {
		width: 25%;
		flex-grow: 1;
		display: flex;
		flex-direction: column;
	}

	.spotlight img {
		width: 100%;
		height: 150px;
		object-fit: cover;
		border-radius: 1rem;
	}

	.spotlight h2 {
		font-weight: 300;
		margin: 1rem 0;
	}

	.spotlight a {
		align-self: flex-start;
		margin-top: auto;
		margin-bottom: 1rem;
		border-radius: 2rem;
		background-color: var(--color-accent);
		color: var(--color-light);
		padding: 0.5rem 1.25rem;
		text-decoration: none;
		font-size: 0.95rem;
		font-weight: 300;
	}

	.about-more {
		display: inline-block;
		margin-top: 1.25rem;
		background-color: var(--color-accent);
		color: var(--color-light);
		padding: 0.5rem 1.25rem;
		border-radius: 2rem;
		text-decoration: none;
		font-size: 0.95rem;
		font-weight: 300;
	}

	@media (max-width: 660px) {
		.spotlights {
			flex-direction: column;
		}

		.spotlight {
			width: 100%;
		}

		#our-work,
		#headline h1,
		#about div,
		.bedrock-topbar {
			padding: 1rem 2rem;
		}

		#about div {
			padding-bottom: 3rem;
		}

		.bedrock-topbar {
			width: calc(100% - 1rem);
			margin-top: 0.5rem;
			text-align: center;
		}
	}
</style>
