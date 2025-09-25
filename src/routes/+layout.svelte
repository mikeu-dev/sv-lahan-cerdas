<script lang="ts">
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';
	import { onMount } from 'svelte';
	import { beforeNavigate } from '$app/navigation';
	import Loader from '$lib/components/loader/loader.svelte';
	import * as Sidebar from '$lib/components/ui/sidebar/index.js';
	import Aside from '$lib/components/aside/aside.svelte';

	let { children } = $props();
	let loading: Boolean = $state(false);

	onMount(() => {
		beforeNavigate(() => (loading = true));
	});
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<Sidebar.Provider>
	<Aside />
	<main class="relative flex h-screen w-full overflow-hidden">
		<!-- Sidebar.Trigger untuk toggle floating -->
		<Sidebar.Trigger popover="auto" class="absolute top-16 left-1 z-50 bg-white text-gray-800" />

		{@render children?.()}
	</main>
</Sidebar.Provider>

<Loader visible={loading} />
