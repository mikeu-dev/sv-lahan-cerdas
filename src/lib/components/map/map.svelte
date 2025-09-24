<script lang="ts">
	import 'ol/ol.css';
	import Map from 'ol/Map';
	import TileLayer from 'ol/layer/Tile';
	import VectorLayer from 'ol/layer/Vector';
	import VectorSource from 'ol/source/Vector';
	import OSM from 'ol/source/OSM';
	import View from 'ol/View';
	import GeoJSON from 'ol/format/GeoJSON';
	import { Draw } from 'ol/interaction';
	import { fromLonLat, transform } from 'ol/proj';
	import * as turf from '@turf/turf';
	import { Style, Stroke, Fill } from 'ol/style';
	import { onMount } from 'svelte';

	let mapDiv: HTMLDivElement;
	let map: Map;

	const HARGA_DASAR = 500_000; // Rp/m²
	const MIN_AREA = 10; // minimal 10 m²

	// Warna untuk polygon user
	const COLORS = ['#FF5733', '#33FF57', '#3357FF', '#FF33AA', '#33FFFF'];

	// Array menyimpan polygon user
	let polygons: { luas: number; harga: number; geojson: any; color: string }[] = [];

	onMount(async () => {
		map = new Map({
			target: mapDiv,
			layers: [new TileLayer({ source: new OSM() })],
			view: new View({ center: fromLonLat([107.44, -6.56]), zoom: 12 })
		});

		// Layer untuk user draw
		const userSource = new VectorSource();
		const userLayer = new VectorLayer({ source: userSource });
		map.addLayer(userLayer);

		const draw = new Draw({ source: userSource, type: 'Polygon' });
		map.addInteraction(draw);

		draw.on('drawend', (e) => {
			const feature = e.feature;
			const geom = feature.getGeometry();

			// Transform koordinat ke EPSG:4326
			const coords = geom.getCoordinates().map((ring) =>
				ring.map((coord) => transform(coord, 'EPSG:3857', 'EPSG:4326'))
			);

			let geojson = {
				type: 'Feature',
				geometry: { type: 'Polygon', coordinates: coords },
				properties: {}
			};

			// Simplify polygon agar stabil
			geojson = turf.simplify(geojson, { tolerance: 0.00001, highQuality: true });

			// Hitung luas
			const luas = turf.area(geojson);

			if (luas < MIN_AREA) {
				alert('Polygon terlalu kecil, tidak dihitung.');
				userSource.removeFeature(feature);
				return;
			}

			// Hitung harga & bulatkan ke ribuan
			const harga = Math.round(luas * HARGA_DASAR / 1000) * 1000;

			// Pilih warna polygon
			const color = COLORS[polygons.length % COLORS.length];

			// Update style polygon
			feature.setStyle(new Style({
				stroke: new Stroke({ color, width: 2 }),
				fill: new Fill({ color: color + '33' }) // transparansi
			}));

			// Simpan polygon
			polygons = [...polygons, { geojson, luas, harga, color }];
		});
	});
</script>

<style>
	#map {
		height: 100vh;
		width: 70%;
		float: left;
	}
	#sidebar {
		width: 30%;
		float: left;
		height: 100vh;
		overflow-y: auto;
		padding: 1rem;
		box-sizing: border-box;
		background: #f5f5f5;
	}
	.polygon-card {
		margin-bottom: 1rem;
		padding: 0.5rem;
		background: white;
		border-radius: 0.5rem;
		border-left: 5px solid;
	}
</style>

<div id="map" bind:this={mapDiv}></div>

<!-- <div id="sidebar">
	<h2>Hasil Perhitungan Lahan</h2>
	{#if polygons.length === 0}
		<p>Belum ada polygon digambar.</p>
	{/if}
	{#each polygons as p, i}
		<div class="polygon-card" style="border-color: {p.color}">
			<p><strong>Polygon {i + 1}</strong></p>
			<p>Luas: {(p.luas / 10000).toFixed(2)} ha</p>
			<p>Perkiraan Harga: Rp {p.harga.toLocaleString()}</p>
		</div>
	{/each}
</div> -->
