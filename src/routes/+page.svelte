<script lang="ts">
	import Section from '$lib/components/Section.svelte';
	import InternalNav from '$lib/components/InternalNav.svelte';

	type section = {
		height: number;
		color: string;
		name: string;
	};

	let sections = $state<section[]>([]);
	let sectionRefs = $state<{ [key: string]: HTMLElement }>({});

	function generateSections() {
		const colors = [
			'lightblue',
			'lightgreen',
			'lightcoral',
			'lightyellow',
			'lightpink',
			'lightgray',
			'lightcyan',
			'lavender',
			'peachpuff',
			'lightseagreen'
		];
		const sections = [];

		for (let i = 0; i < 10; i++) {
			const randomHeight = Math.floor(Math.random() * (1200 - 800 + 1)) + 800;
			const randomColor = colors[Math.floor(Math.random() * colors.length)];

			sections.push({
				height: randomHeight,
				color: randomColor,
				name: `Section ${i + 1}`
			});
		}

		return sections;
	}

	$effect(() => {
		sections = generateSections();
	});
</script>

<InternalNav {sectionRefs} />

<main class="mt-[68px]"> <!-- marge pour le nav fixe en magic number -->
	{#each sections as section}
		<div bind:this={sectionRefs[section.name]}>
			<Section height={section.height} color={section.color} name={section.name} />
		</div>
	{/each}
</main>
