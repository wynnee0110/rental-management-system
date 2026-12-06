<script lang="ts">
	import PlusIcon from '@lucide/svelte/icons/plus';
	import SearchIcon from '@lucide/svelte/icons/search';
	import { Badge } from '#lib/components/ui/badge/index.js';
	import { Button, buttonVariants } from '#lib/components/ui/button/index.js';
	import * as Card from '#lib/components/ui/card/index.js';
	import * as Dialog from '#lib/components/ui/dialog/index.js';
	import { Input } from '#lib/components/ui/input/index.js';
	import { Label } from '#lib/components/ui/label/index.js';
	import { Switch } from '#lib/components/ui/switch/index.js';
	import * as Table from '#lib/components/ui/table/index.js';

	type PaymentStatus = 'paid' | 'deposit';

	interface RentalRecord {
		id: string;
		idNumber: string;
		renterName: string;
		rentTime: string;
		returnTime: string;
		paymentStatus: PaymentStatus;
		returned: boolean;
	}

	let rentals = $state<RentalRecord[]>([
		{
			id: '1',
			idNumber: 'ID-2026-001',
			renterName: 'Juan Dela Cruz',
			rentTime: '2026-12-06T08:30',
			returnTime: '2026-12-06T17:00',
			paymentStatus: 'paid',
			returned: true
		},
		{
			id: '2',
			idNumber: 'ID-2026-002',
			renterName: 'Maria Santos',
			rentTime: '2026-12-06T09:15',
			returnTime: '2026-12-06T18:00',
			paymentStatus: 'deposit',
			returned: false
		},
		{
			id: '3',
			idNumber: 'ID-2026-003',
			renterName: 'Carlos Reyes',
			rentTime: '2026-12-06T10:00',
			returnTime: '2026-12-07T10:00',
			paymentStatus: 'paid',
			returned: false
		},
		{
			id: '4',
			idNumber: 'ID-2026-004',
			renterName: 'Ana Mendoza',
			rentTime: '2026-12-06T11:45',
			returnTime: '',
			paymentStatus: 'deposit',
			returned: false
		}
	]);

	let searchQuery = $state('');
	let statusFilter = $state<'all' | PaymentStatus>('all');
	let dialogOpen = $state(false);

	let newRenterName = $state('');
	let newIdNumber = $state('');
	let newRentTime = $state('');
	let newReturnTime = $state('');
	let newPaymentStatus = $state<PaymentStatus>('deposit');
	let newReturned = $state(false);

	const filteredRentals = $derived(
		rentals.filter((rental) => {
			const query = searchQuery.trim().toLowerCase();
			const matchesQuery =
				!query ||
				rental.renterName.toLowerCase().includes(query) ||
				rental.idNumber.toLowerCase().includes(query);
			const matchesStatus = statusFilter === 'all' || rental.paymentStatus === statusFilter;
			return matchesQuery && matchesStatus;
		})
	);

	const totalCount = $derived(rentals.length);
	const paidCount = $derived(rentals.filter((r) => r.paymentStatus === 'paid').length);
	const depositCount = $derived(rentals.filter((r) => r.paymentStatus === 'deposit').length);
	const returnedCount = $derived(rentals.filter((r) => r.returned).length);

	function getCurrentDateTimeLocal(): string {
		const now = new Date();
		const offsetMs = now.getTimezoneOffset() * 60_000;
		return new Date(now.getTime() - offsetMs).toISOString().slice(0, 16);
	}

	function formatDateTime(value: string): string {
		if (!value) return '—';
		const date = new Date(value);
		if (Number.isNaN(date.getTime())) return value;
		return new Intl.DateTimeFormat('en-US', {
			month: 'short',
			day: 'numeric',
			year: 'numeric',
			hour: 'numeric',
			minute: '2-digit'
		}).format(date);
	}

	function setPaymentStatus(id: string, status: PaymentStatus) {
		rentals = rentals.map((rental) =>
			rental.id === id ? { ...rental, paymentStatus: status } : rental
		);
	}

	function setReturnedStatus(id: string, returned: boolean) {
		rentals = rentals.map((rental) => {
			if (rental.id !== id) return rental;
			return {
				...rental,
				returned,
				returnTime: returned && !rental.returnTime ? getCurrentDateTimeLocal() : rental.returnTime
			};
		});
	}

	function handleAddRental(event: SubmitEvent) {
		event.preventDefault();
		if (!newRenterName.trim() || !newIdNumber.trim() || !newRentTime) return;

		rentals = [
			{
				id: crypto.randomUUID(),
				idNumber: newIdNumber.trim(),
				renterName: newRenterName.trim(),
				rentTime: newRentTime,
				returnTime: newReturnTime || (newReturned ? getCurrentDateTimeLocal() : ''),
				paymentStatus: newPaymentStatus,
				returned: newReturned
			},
			...rentals
		];

		newRenterName = '';
		newIdNumber = '';
		newRentTime = '';
		newReturnTime = '';
		newPaymentStatus = 'deposit';
		newReturned = false;
		dialogOpen = false;
	}
</script>

<div class="space-y-6">
	<div class="flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
		<div>
			<h1 class="text-2xl font-semibold tracking-tight">Dashboard</h1>
			<p class="text-sm text-muted-foreground">
				Track renters, rental & return times, ID numbers, payment, and return status.
			</p>
		</div>

		<Dialog.Root bind:open={dialogOpen}>
			<Dialog.Trigger class={buttonVariants()}>
				<PlusIcon class="size-4" />
				Add Renter
			</Dialog.Trigger>
			<Dialog.Content>
				<Dialog.Header>
					<Dialog.Title>Add Renter</Dialog.Title>
					<Dialog.Description>
						Enter the renter details, rental schedule, payment, and return status.
					</Dialog.Description>
				</Dialog.Header>

				<form class="space-y-4" onsubmit={handleAddRental}>
					<div class="space-y-2">
						<Label for="renter-name">Renter Name</Label>
						<Input
							id="renter-name"
							bind:value={newRenterName}
							placeholder="e.g. Juan Dela Cruz"
							required
						/>
					</div>

					<div class="space-y-2">
						<Label for="id-number">ID Number</Label>
						<Input
							id="id-number"
							bind:value={newIdNumber}
							placeholder="e.g. ID-2026-005"
							required
						/>
					</div>

					<div class="grid gap-4 sm:grid-cols-2">
						<div class="space-y-2">
							<Label for="rent-time">Time of Rent</Label>
							<Input
								id="rent-time"
								type="datetime-local"
								bind:value={newRentTime}
								required
							/>
						</div>

						<div class="space-y-2">
							<Label for="return-time">Time of Return</Label>
							<Input
								id="return-time"
								type="datetime-local"
								bind:value={newReturnTime}
							/>
						</div>
					</div>

					<div class="flex items-center justify-between rounded-lg border p-3">
						<Label for="new-payment-switch" class="text-sm">Payment Status</Label>
						<div class="inline-flex items-center gap-2">
							<span
								class="text-xs {newPaymentStatus === 'deposit'
									? 'font-medium text-foreground'
									: 'text-muted-foreground'}"
							>
								Deposit
							</span>
							<Switch
								id="new-payment-switch"
								checked={newPaymentStatus === 'paid'}
								onCheckedChange={(checked) => (newPaymentStatus = checked ? 'paid' : 'deposit')}
							/>
							<span
								class="text-xs {newPaymentStatus === 'paid'
									? 'font-medium text-foreground'
									: 'text-muted-foreground'}"
							>
								Paid
							</span>
						</div>
					</div>

					<div class="flex items-center justify-between rounded-lg border p-3">
						<Label for="new-returned-switch" class="text-sm">Returned</Label>
						<div class="inline-flex items-center gap-2">
							<span class="text-xs text-muted-foreground">
								{newReturned ? 'Returned' : 'Not Returned'}
							</span>
							<Switch id="new-returned-switch" bind:checked={newReturned} />
						</div>
					</div>

					<Dialog.Footer>
						<Button type="button" variant="outline" onclick={() => (dialogOpen = false)}>
							Cancel
						</Button>
						<Button type="submit">Save Renter</Button>
					</Dialog.Footer>
				</form>
			</Dialog.Content>
		</Dialog.Root>
	</div>

	<div class="grid gap-4 sm:grid-cols-2 lg:grid-cols-4">
		<Card.Root>
			<Card.Header class="pb-2">
				<Card.Description>Total Renters</Card.Description>
				<Card.Title class="text-3xl tabular-nums">{totalCount}</Card.Title>
			</Card.Header>
		</Card.Root>

		<Card.Root>
			<Card.Header class="pb-2">
				<Card.Description>Paid</Card.Description>
				<Card.Title class="text-3xl tabular-nums">{paidCount}</Card.Title>
			</Card.Header>
		</Card.Root>

		<Card.Root>
			<Card.Header class="pb-2">
				<Card.Description>Deposit</Card.Description>
				<Card.Title class="text-3xl tabular-nums">{depositCount}</Card.Title>
			</Card.Header>
		</Card.Root>

		<Card.Root>
			<Card.Header class="pb-2">
				<Card.Description>Returned</Card.Description>
				<Card.Title class="text-3xl tabular-nums">{returnedCount}</Card.Title>
			</Card.Header>
		</Card.Root>
	</div>

	<Card.Root>
		<Card.Header class="flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
			<div>
				<Card.Title>Renters</Card.Title>
				<Card.Description>Current rental records, payment, and return status.</Card.Description>
			</div>

			<div class="flex flex-col gap-2 sm:flex-row sm:items-center">
				<div class="relative">
					<SearchIcon
						class="pointer-events-none absolute top-1/2 left-2.5 size-4 -translate-y-1/2 text-muted-foreground"
					/>
					<Input
						bind:value={searchQuery}
						placeholder="Search renter or ID..."
						class="w-full pl-8 sm:w-56"
					/>
				</div>

				<div class="flex items-center gap-1">
					<Button
						variant={statusFilter === 'all' ? 'secondary' : 'ghost'}
						size="sm"
						onclick={() => (statusFilter = 'all')}
					>
						All
					</Button>
					<Button
						variant={statusFilter === 'paid' ? 'secondary' : 'ghost'}
						size="sm"
						onclick={() => (statusFilter = 'paid')}
					>
						Paid
					</Button>
					<Button
						variant={statusFilter === 'deposit' ? 'secondary' : 'ghost'}
						size="sm"
						onclick={() => (statusFilter = 'deposit')}
					>
						Deposit
					</Button>
				</div>
			</div>
		</Card.Header>

		<Card.Content>
			<Table.Root>
				<Table.Header>
					<Table.Row>
						<Table.Head>ID Number</Table.Head>
						<Table.Head>Renter</Table.Head>
						<Table.Head>Time of Rent</Table.Head>
						<Table.Head>Time of Return</Table.Head>
						<Table.Head>Payment</Table.Head>
						<Table.Head class="text-right">Returned</Table.Head>
					</Table.Row>
				</Table.Header>
				<Table.Body>
					{#if filteredRentals.length === 0}
						<Table.Row>
							<Table.Cell colspan={6} class="h-24 text-center text-muted-foreground">
								No renters found.
							</Table.Cell>
						</Table.Row>
					{:else}
						{#each filteredRentals as rental (rental.id)}
							<Table.Row>
								<Table.Cell class="font-mono text-xs font-medium">
									{rental.idNumber}
								</Table.Cell>
								<Table.Cell class="font-medium">{rental.renterName}</Table.Cell>
								<Table.Cell class="text-muted-foreground">
									{formatDateTime(rental.rentTime)}
								</Table.Cell>
								<Table.Cell class="text-muted-foreground">
									{formatDateTime(rental.returnTime)}
								</Table.Cell>
								<Table.Cell>
									<div class="inline-flex items-center gap-2">
										<span
											class="text-xs {rental.paymentStatus === 'deposit'
												? 'font-medium text-foreground'
												: 'text-muted-foreground'}"
										>
											Deposit
										</span>
										<Switch
											size="sm"
											checked={rental.paymentStatus === 'paid'}
											onCheckedChange={(checked) =>
												setPaymentStatus(rental.id, checked ? 'paid' : 'deposit')}
											aria-label={`Toggle payment status for ${rental.renterName}`}
										/>
										<span
											class="text-xs {rental.paymentStatus === 'paid'
												? 'font-medium text-foreground'
												: 'text-muted-foreground'}"
										>
											Paid
										</span>
									</div>
								</Table.Cell>
								<Table.Cell class="text-right">
									<div class="inline-flex items-center justify-end gap-2">
										<Badge variant={rental.returned ? 'default' : 'outline'}>
											{rental.returned ? 'Returned' : 'Not Returned'}
										</Badge>
										<Switch
											size="sm"
											checked={rental.returned}
											onCheckedChange={(checked) => setReturnedStatus(rental.id, checked)}
											aria-label={`Toggle returned status for ${rental.renterName}`}
										/>
									</div>
								</Table.Cell>
							</Table.Row>
						{/each}
					{/if}
				</Table.Body>
			</Table.Root>
		</Card.Content>
	</Card.Root>
</div>
