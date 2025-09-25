<script lang="ts">
	import { onMount, onDestroy } from 'svelte';
	import { Draw, Select, Modify } from 'ol/interaction';
	import VectorSource from 'ol/source/Vector';
	import VectorLayer from 'ol/layer/Vector';
	import { Style, Stroke, Fill, Circle as CircleStyle } from 'ol/style';
	import { click } from 'ol/events/condition';
	import * as turf from '@turf/turf';
	import { Circle, Slash, Square, Trash2, X, SquarePen } from '@lucide/svelte';
	import type { Map } from 'ol';
	import { transform } from 'ol/proj';

	let {
		map
	}: {
		map: Map;
	} = $props();

	let vectorSource: VectorSource | undefined = $state(undefined);
	let vectorLayer: VectorLayer | undefined = $state(undefined);
	let draw: Draw | null = $state(null);
	let select: Select | null = $state(null);
	let modify: Modify | undefined = $state(undefined);
	const HARGA_DASAR = 500_000;
	const MIN_AREA = 10;

	let layer: Array<{ geojson: any; luas: number; harga: number }> = $state([]);

	let activeType: 'None' | 'Point' | 'LineString' | 'Polygon' | 'Edit' = $state('None');

	function addDraw(type: 'Point' | 'LineString' | 'Polygon') {
		removeDraw();
		activeType = type;
		draw = new Draw({ source: vectorSource, type });
		map.addInteraction(draw);
		draw.on('drawend', (e) => {
			console.log('Fitur selesai digambar:', e.feature);
			const feature = e.feature;
			const geom = feature.getGeometry();
			if (!geom) return;

			const coords = (geom as import('ol/geom/Polygon').default)
				.getCoordinates()
				.map((ring) => ring.map((coord) => transform(coord, 'EPSG:3857', 'EPSG:4326')));

			let geojson = {
				type: 'Feature' as const,
				geometry: { type: 'Polygon' as const, coordinates: coords },
				properties: {}
			};

			geojson = turf.simplify(geojson, { tolerance: 0.00001, highQuality: true }) as typeof geojson;

			const luas = turf.area(geojson);

			if (luas < MIN_AREA) {
				alert('Polygon terlalu kecil, tidak dihitung.');
				if (vectorSource) {
					vectorSource.removeFeature(feature);
				}
				return;
			}

			const harga = Math.round((luas * HARGA_DASAR) / 1000) * 1000;

			layer = [...layer, { geojson, luas, harga }];
		});
	}

	function enableEdit() {
		removeDraw();
		activeType = 'Edit';
		if (!select) {
			select = new Select({ condition: click });
			modify = new Modify({ features: select.getFeatures() });
			map.addInteraction(select);
			map.addInteraction(modify);
		}
	}

	function removeDraw() {
		if (draw) map.removeInteraction(draw);
		draw = null;
		if (activeType !== 'Edit') activeType = 'None';
	}

	function enableDelete() {
		if (!select) {
			select = new Select({ condition: click });
			modify = new Modify({ features: select.getFeatures() });
			map.addInteraction(select);
			map.addInteraction(modify);
		}

		const selectedFeatures = select.getFeatures();
		selectedFeatures.forEach((f) => {
			if (vectorSource) {
				vectorSource.removeFeature(f);
				selectedFeatures.clear();
			}
		});
	}

	onMount(() => {
		if (!map) return console.error('Map tidak ditemukan!');

		vectorSource = new VectorSource();
		vectorLayer = new VectorLayer({
			source: vectorSource,
			style: new Style({
				fill: new Fill({ color: 'rgba(255, 255, 255, 0.2)' }),
				stroke: new Stroke({ color: '#ffcc33', width: 2 }),
				image: new CircleStyle({ radius: 7, fill: new Fill({ color: '#ffcc33' }) })
			})
		});
		map.addLayer(vectorLayer);
	});

	onDestroy(() => {
		if (draw) map.removeInteraction(draw);
		if (map && vectorLayer) map.removeLayer(vectorLayer);
		if (map && select) {
			map.removeInteraction(select);
			if (modify) map.removeInteraction(modify);
		}
	});
</script>

<div class="draw-toolbar">
	<button class:active={activeType === 'Point'} onclick={() => addDraw('Point')} title="Point">
		<Circle size="18" />
	</button>
	<button
		class:active={activeType === 'LineString'}
		onclick={() => addDraw('LineString')}
		title="Line"
	>
		<Slash size="18" />
	</button>
	<button
		class:active={activeType === 'Polygon'}
		onclick={() => addDraw('Polygon')}
		title="Polygon"
	>
		<Square size="18" />
	</button>
	<button class:active={activeType === 'Edit'} onclick={enableEdit} title="Edit">
		<SquarePen size="18" />
	</button>
	<button onclick={removeDraw} title="Stop">
		<X size="18" />
	</button>
	<button onclick={enableDelete} title="Delete">
		<Trash2 size="18" />
	</button>
</div>

<style>
	.draw-toolbar {
		position: absolute;
		top: 10px;
		left: 60px;
		background: white;
		padding: 5px;
		border-radius: 4px;
		box-shadow: 0 0 4px rgba(0, 0, 0, 0.3);
		display: flex;
		gap: 4px;
	}
	.draw-toolbar button {
		cursor: pointer;
		padding: 4px;
		border: none;
		border-radius: 3px;
		background: #f9f9f9;
		display: flex;
		align-items: center;
		justify-content: center;
	}
	.draw-toolbar button:hover {
		background: #eee;
	}
	.draw-toolbar button.active {
		background: #ffcc33;
		color: white;
	}
</style>
