<script lang="ts">
	import { page } from '$app/state';
	import { Button } from '#lib/components/ui/button/index.js';
	import type { LayoutProps } from './$types';

	let { children }: LayoutProps = $props();

	const navItems = [
		{ href: '/dashboard', label: 'Dashboard' },
		{ href: '/properties', label: 'Properties' },
		{ href: '/tenants', label: 'Tenants' },
		{ href: '/leases', label: 'Leases' },
		{ href: '/payments', label: 'Payments' }
	];
</script>

<div class="min-h-screen bg-background">
	<header class="border-b">
		<div class="mx-auto flex h-14 max-w-6xl items-center justify-between gap-4 px-4 sm:px-6">
			<a href="/dashboard" class="text-sm font-semibold tracking-tight">
				Rental Management
			</a>

			<nav class="flex items-center gap-1 overflow-x-auto">
				{#each navItems as item (item.href)}
					<Button
						href={item.href}
						variant={page.url.pathname === item.href ? 'secondary' : 'ghost'}
						size="sm"
					>
						{item.label}
					</Button>
				{/each}
			</nav>
		</div>
	</header>

	<main class="mx-auto max-w-6xl px-4 py-6 sm:px-6">
		{@render children()}
	</main>
</div>
