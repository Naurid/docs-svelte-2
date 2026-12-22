<script lang="ts">
	import favicon from '#lib/assets/favicon.svg';
	import '#lib/styles/global.css'
	import type { LayoutProps } from './$types';
	import SearchBar from "../components/search/SearchBar.svelte";

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<SearchBar/>

<div class="app">
	{@render children()}
</div>