<script lang="ts">
	type Props = {
		sectionRefs: { [key: string]: HTMLElement };
	};

	let { sectionRefs }: Props = $props();

	let scrollProgress = $state(0);
	let activeSection = $state<string>('');

	 function scrollToSection(sectionName: string) {
        sectionRefs[sectionName]?.scrollIntoView({ 
            behavior: 'smooth', 
            block: 'start' 
        });
    }

	$effect(() => {
		function onScroll() {
			// Progress bar
			const docHeight = document.documentElement.scrollHeight - window.innerHeight;
			scrollProgress = docHeight > 0 ? (window.scrollY / docHeight) * 100 : 0;

			// Active section detection
			for (const [sectionName, element] of Object.entries(sectionRefs)) {
				if (!element) continue;
				
				const rect = element.getBoundingClientRect();
				const visibleHeight = Math.max(0, Math.min(window.innerHeight, rect.bottom) - Math.max(0, rect.top));
				const visibilityPercentage = (visibleHeight / rect.height) * 100;

				if (visibilityPercentage >= 30) {
					activeSection = sectionName;
					break;
				}
			}
		}

		window.addEventListener('scroll', onScroll);
		onScroll();
		
		return () => window.removeEventListener('scroll', onScroll);
	});
</script>

<header class="fixed top-0 left-0 right-0 z-100 bg-white shadow-md">
    <nav class="flex p-4">
        {#each Object.keys(sectionRefs) as sectionName}
            <button
                class="flex-1 px-2 py-1 {activeSection === sectionName ? 'font-bold text-blue-600' : 'text-black'}"
                onclick={() => scrollToSection(sectionName)}
            >
                {sectionName}
            </button>
        {/each}
    </nav>
    
    <div class="h-1 bg-gray-200">
        <div
            class="h-full bg-blue-600"
            style="width: {scrollProgress}%"
        ></div>
    </div>
</header>
