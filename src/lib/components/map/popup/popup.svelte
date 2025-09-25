<script lang="ts">
	import { onDestroy } from 'svelte';
	import Overlay from 'ol/Overlay';
	import type Map from 'ol/Map';

	let {
		map,
		position,
		content,
		onClose
	}: {
		map: Map;
		position: [number, number];
		content: string;
		onClose: () => void;
	} = $props();

	let popupDiv: HTMLDivElement;
	let overlay: Overlay;

	onDestroy(() => {
		if (map && overlay) {
			map.removeOverlay(overlay);
		}
	});

	$effect(() => {
		if (map && popupDiv) {
			if (!overlay) {
				overlay = new Overlay({
					element: popupDiv,
					autoPan: { animation: { duration: 250 } }
				});
				map.addOverlay(overlay);
			}

			if (position) {
				overlay.setPosition(position);
			} else {
				overlay.setPosition(undefined);
			}
		}
	});

	function closePopup() {
		position = [0, 0];
		onClose?.();
	}
</script>

<div class="popup" bind:this={popupDiv} style="display: {position ? 'block' : 'none'}">
	<button class="close-btn" onclick={closePopup}>×</button>
	<div>{@html content}</div>
</div>

<style>
	.popup {
		background: white;
		border-radius: 6px;
		padding: 8px 12px;
		box-shadow: 0 2px 6px rgba(0, 0, 0, 0.3);
		min-width: 120px;
		position: relative;
	}

	.close-btn {
		position: absolute;
		top: 4px;
		right: 6px;
		cursor: pointer;
		font-weight: bold;
	}
</style>
