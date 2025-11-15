<script lang="ts">
    let { height, color, name }: { height: number; color: string; name: string } = $props();
</script>
<!-- A noter mais on a le meme magic number de 68px :) -->
<section 
    class="flex items-center justify-center text-lg font-semibold scroll-mt-[68px]" 
    style="height: {height}px; background-color: {color};"
>
    <span>{name} | {height}px</span>
</section>
