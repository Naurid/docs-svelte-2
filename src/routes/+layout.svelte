<script lang="ts">
	import favicon from '#lib/assets/favicon.svg';
	import '#lib/styles/global.css'
	import type { LayoutProps } from './$types';
	import SearchBar from "../components/search/SearchBar.svelte";
	import SideNav from "../components/SideNav.svelte";

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<SearchBar/>
<SideNav/>

<div class="app">
	{@render children()}
</div>