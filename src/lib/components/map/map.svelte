<script lang="ts">
	import 'ol/ol.css';
	import Map from 'ol/Map';
	import TileLayer from 'ol/layer/Tile';
	import VectorLayer from 'ol/layer/Vector';
	import VectorSource from 'ol/source/Vector';
	import OSM from 'ol/source/OSM';
	import View from 'ol/View';
	import { Draw, Select } from 'ol/interaction';
	import { fromLonLat, transform } from 'ol/proj';
	import * as turf from '@turf/turf';
	import { Style, Stroke, Fill } from 'ol/style';
	import { onMount } from 'svelte';
	import Popup from './popup/popup.svelte';
	import Tools from './controls/draw/tools.svelte';
	import { click } from 'ol/events/condition';

	let mapDiv: HTMLDivElement;
	let map: Map | null = $state(null);

	let polygons: { luas: number; harga: number; geojson: any; color: string }[] = $state([]);
	let popupPosition: [number, number] = $state([0, 0]);
	let popupContent: string = $state('');

	onMount(async () => {
		map = new Map({
			target: mapDiv,
			layers: [new TileLayer({ source: new OSM() })],
			view: new View({ center: fromLonLat([107.44, -6.56]), zoom: 12 })
		});

		const userSource = new VectorSource();
		const userLayer = new VectorLayer({ source: userSource });
		map.addLayer(userLayer);

		const selectClick = new Select({ condition: click });
		map.addInteraction(selectClick);

		selectClick.on('select', (e) => {
			const feature = e.selected[0];
			if (!feature) return;

			const geom = feature.getGeometry();
			if (!geom) return;

			// Cari polygon yang sesuai di array polygons
			const selected = polygons.find(
				(p) =>
					JSON.stringify(p.geojson.geometry.coordinates) ===
					JSON.stringify(
						(geom as import('ol/geom/Polygon').default)
							.getCoordinates()
							.map((ring) => ring.map((c) => transform(c, 'EPSG:3857', 'EPSG:4326')))
					)
			);

			if (selected) {
				popupContent = `
				<b>Luas:</b> ${selected.luas.toFixed(2)} m²<br>
				<b>Harga:</b> Rp ${selected.harga.toLocaleString()}
			`;
				// Ambil centroid polygon untuk posisi popup
				const centroid = turf.centroid(selected.geojson).geometry.coordinates;
				popupPosition = fromLonLat([centroid[0], centroid[1]]) as [number, number];
			}
		});
	});
</script>

<div id="map" bind:this={mapDiv}></div>

{#if map}
	<Popup
		map={map}
		position={popupPosition}
		content={popupContent}
		onClose={() => (popupPosition = [0, 0])}
	/>
	<Tools
		map={map}
	/>
{/if}

<style>
	#map {
		flex: 1;
		width: 100%;
		height: 100%;
	}
</style>
