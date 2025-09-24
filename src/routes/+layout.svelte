<script lang="ts">
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';
	import { onMount } from 'svelte';
	import { afterNavigate, beforeNavigate } from '$app/navigation';
	import Loader from '$lib/components/loader/loader.svelte';

	let { children } = $props();
	let loading: Boolean = $state(false);

	onMount(() => {
		afterNavigate(() => loading = true);
	});

	// afterNavigate(() => loading = false);
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

{@render children?.()}

<Loader visible={loading} />
