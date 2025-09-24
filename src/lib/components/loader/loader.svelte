<script lang="ts">
	let { visible }: { visible: Boolean } = $props();
</script>

{#if visible}
	<div class="bg-opacity-40 fixed inset-0 z-50 flex items-center justify-center bg-teal-500">
		<div class="flex items-center justify-center gap-4 text-center text-4xl font-bold text-white">
			<h1 id="lahan">Lahan</h1>
			<h1 id="cerdas" class="origin-left text-white">Cerdas</h1>
		</div>
	</div>
{/if}

<style>
	@keyframes popShake {
		0% { transform: scale(0.5); opacity: 0; }
		50% { transform: scale(1.2); opacity: 1; }
		65% { transform: scale(0.95); }
		80% { transform: scale(1.05); }
		100% { transform: scale(1); }
	}

	@keyframes popShakeCerdas {
		0% { transform: scale(0.5); opacity: 0; }
		50% { transform: scale(1.5); opacity: 1; }
		65% { transform: scale(0.95); }
		80% { transform: scale(1.1); }
		100% { transform: scale(1); }
	}

	@keyframes rotateAndColor {
		0% { transform: rotate(0deg); color: white; }
		100% { transform: rotate(45deg); color: #1f2937; }
	}
	@keyframes rotate {
		0% { transform: rotate(0deg); color: white; }
		100% { transform: rotate(45deg); color: #1f2937; }
		0% { transform: rotate(0deg); color: white; }
	}

	#lahan {
		display: inline-block;
		animation: popShake 0.8s cubic-bezier(0.68, -0.55, 0.265, 1.55) forwards;
	}

	#cerdas {
		display: inline-block;
		animation:
			popShakeCerdas 0.8s cubic-bezier(0.68, -0.55, 0.265, 1.55) forwards,
			rotateAndColor 0.8s cubic-bezier(0.68, -0.55, 0.265, 1.55) forwards 0.8s;
			/* rotate 0.8s cubic-bezier(0.68, -0.55, 0.265, 1.55) infinite alternate 1s; */
		transition: transform 0.5s cubic-bezier(0.68, -0.55, 0.265, 1.55), color 0.5s;
	}
</style>
