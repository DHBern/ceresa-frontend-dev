<script lang="ts">
	import { tick } from 'svelte';
	import IIIF_Viewer from './IIIF_Viewer.svelte';
	import TextPaged from './TextPaged.svelte';
	import type {
		TDocItemsPosthum,
		TDocItemsPublished,
		TDocItemsUnpublished
	} from '$lib/types/documents/TDocuments';
	import type { ProcessedTEI } from './processTEI';
	import { Tabs } from 'bits-ui';
	import type {
		TResolvedPosthum,
		TResolvedPublished,
		TResolvedUnpublished
	} from '$lib/functions/ease_of_use/resolveDoc';
	import Gallery from './Gallery.svelte';
	import { fade } from 'svelte/transition';
	import TextFluid from './TextFluid.svelte';
	import DrawerRegNotes from './DrawerRegNotes.svelte';
	import { isBreakpointBelow } from '$lib/functions/ease_of_use/breakpoints.svelte';
	import type { ReturnUseSearchParams } from 'runed/kit';
	import { SEARCH_PARAMS_DEFAULTS, type schema } from './schemas';
	import { showAnnotations, showComments } from '$lib/globals/ui-states.svelte';

	let {
		docItem,
		ceteiData,
		ceteiDataTranslation,
		resolvedDoc,
		classesContainer,
		params
	}: {
		docItem: TDocItemsPosthum | TDocItemsUnpublished | TDocItemsPublished | null;
		ceteiData: ProcessedTEI;
		ceteiDataTranslation: ProcessedTEI | null;
		resolvedDoc: TResolvedPosthum | TResolvedUnpublished | TResolvedPublished;
		classesContainer: string;
		params: ReturnUseSearchParams<typeof schema>;
	} = $props();

	let view = $derived.by(() => {
		switch (params.mode) {
			case 'DF':
				return {
					isFluid: params.flow === 'fluid',
					showFac: true,
					showMain: true,
					showSecond: false,
					showTranslationPanel: false,
					mainTextClass: 'mode-df'
				};
			case 'TRLF':
				return {
					isFluid: true,
					showFac: false,
					showMain: true,
					showSecond: ceteiDataTranslation !== null,
					showTranslationPanel: true,
					mainTextClass: 'mode-lf'
				};
			case 'FAC':
				return {
					isFluid: true,
					showFac: true,
					showMain: false,
					showSecond: false,
					showTranslationPanel: false,
					mainTextClass: null
				};
			case 'LF':
			default:
				return {
					isFluid: params.flow !== 'paged',
					showFac: params.flow === 'paged',
					showMain: true,
					showSecond: false,
					showTranslationPanel: false,
					mainTextClass: 'mode-lf'
				};
		}
	});

	let canToggleFlow = $derived(params.mode === 'LF' || params.mode === 'DF');
	let currentFlow = $derived(view.isFluid ? 'fluid' : 'paged');
	let fluidPage: number | null = $state(null);
	const FONT_SIZE_MIN = 70;
	const FONT_SIZE_MAX = 160;
	const FONT_SIZE_STEP = 10;
	let fontSize = $state(100);

	function changeFontSize(direction: -1 | 1) {
		fontSize = Math.min(
			FONT_SIZE_MAX,
			Math.max(FONT_SIZE_MIN, fontSize + direction * FONT_SIZE_STEP)
		);
	}

	function changeFlow(nextFlow: string) {
		if ((nextFlow !== 'fluid' && nextFlow !== 'paged') || nextFlow === currentFlow) return;
		const defaultFlow = params.mode === 'DF' ? 'paged' : 'fluid';
		fluidPage = nextFlow === 'fluid' && currentPage > 1 ? currentPage : null;
		params.update({ flow: nextFlow === defaultFlow ? SEARCH_PARAMS_DEFAULTS.flow : nextFlow });
	}

	let nColsFit = $state(4);
	let nColsVisible = $derived(
		(view.showFac ? 1 : 0) + (view.showMain ? 1 : 0) + (view.showSecond ? 1 : 0)
	);
	let drawerOpen = $state(false);

	function openDrawer() {
		drawerOpen = true;
	}

	let isFacsimileView = $derived(!view.showMain && !view.showSecond);
	let stickyMenu: HTMLDivElement | undefined = $state();
	let gallery: HTMLElement | undefined = $state();

	async function selectFacsimile(page: number) {
		const scrollToGallery = params.mode === 'LF';
		params.update({ page, flow: params.mode === 'DF' ? 'fluid' : 'paged' });
		if (!scrollToGallery) return;

		await tick();
		if (!gallery || !stickyMenu) return;
		window.scrollBy({
			top: gallery.getBoundingClientRect().top - stickyMenu.offsetHeight - 12,
			behavior: 'instant'
		});
	}

	let prioToFac = $state(true);

	let widthFacsimileLg = '1000px';
	let facsimileWidth = '50vw';

	let currentPage = $derived(params.page ?? 1);
	let url = $derived(ceteiData.pages[currentPage - 1]?.facs);
	const TRANSITION_LENGTH = 100;
	const DELAY = 200;
	const DELAY_GALLERY = 50;
	const isGallerySticky = false; //! temp

	// View Toggle
	type TabItem = { value: typeof params.mode; label: string };

	const tabItems = $derived.by<TabItem[]>(() => {
		const items: TabItem[] = [];
		if (resolvedDoc.docType !== 'published') {
			items.push({ value: 'DF', label: 'Trascrizione diplomatica' });
		}
		items.push({ value: 'LF', label: 'Modalità di lettura' });
		if (ceteiDataTranslation) {
			items.push({ value: 'TRLF', label: 'Traduzione' });
		}
		return items;
	});

	function changeMode(value: string) {
		const tab = tabItems.find((item) => item.value === value);
		if (tab && tab.value !== params.mode) {
			fluidPage = null;
			params.update({ mode: tab.value, flow: SEARCH_PARAMS_DEFAULTS.flow });
		}
	}

	function positionClass(index: number, total: number): string {
		if (total < 2) return '--single';
		if (index === 0) return '--left';
		if (index === total - 1) return '--right';
		return '--center';
	}
</script>

<div class={classesContainer}>
	<!-- Sticky Navigation Panel -->
	<div
		bind:this={stickyMenu}
		class="pointer-events-none sticky top-0 right-2 z-10000 flex w-full flex-wrap justify-center gap-x-2 gap-y-2 px-5 py-3"
	>
		<!-- Mode Toggle -->
		<div class="relative flex h-full flex-col items-center gap-6">
			<Tabs.Root
				class="pointer-events-auto sticky top-10 max-w-260 xl:static"
				value={params.mode}
				onValueChange={changeMode}
			>
				<Tabs.List
					class="preset-tabs-list --lg grid text-sm"
					style={`grid-template-columns: repeat(${tabItems.length}, minmax(0, 1fr))`}
				>
					{#each tabItems as tab, i (tab.value)}
						<Tabs.Trigger
							value={tab.value}
							class={`preset-tabs-trigger ${positionClass(i, tabItems.length)}`}
						>
							{tab.label}
						</Tabs.Trigger>
					{/each}
				</Tabs.List>
			</Tabs.Root>
		</div>

		<div class="pointer-events-none flex flex-wrap justify-center gap-x-2 gap-y-2">
			<!-- Flow control -->
			{#if canToggleFlow}
				<Tabs.Root
					class="pointer-events-auto shrink-0"
					value={currentFlow}
					onValueChange={changeFlow}
				>
					<Tabs.List class="preset-tabs-list flex h-10" aria-label="Visualizzazione del testo">
						<Tabs.Trigger
							value="fluid"
							class="preset-tabs-trigger --left w-12"
							aria-label="Scorrimento continuo"
							title="Scorrimento continuo"
						>
							<i class="fa-solid fa-scroll" aria-hidden="true"></i>
						</Tabs.Trigger>
						<Tabs.Trigger
							value="paged"
							class="preset-tabs-trigger --right w-12"
							aria-label="Visualizzazione per pagine"
							title="Visualizzazione per pagine"
						>
							<i class="fa-solid fa-file" aria-hidden="true"></i>
						</Tabs.Trigger>
					</Tabs.List>
				</Tabs.Root>
			{/if}

			<!-- Text-size control -->
			{#if view.showMain || view.showSecond}
				<Tabs.Root class="pointer-events-auto shrink-0">
					<Tabs.List>
						{#snippet child({ props })}
							<div
								{...props}
								role="toolbar"
								aria-label="Dimensione del testo"
								class="preset-tabs-list flex h-10"
							>
								<button
									type="button"
									class="preset-tabs-trigger --left flex w-12 items-center justify-center disabled:cursor-not-allowed disabled:opacity-40"
									aria-label="Riduci la dimensione del testo"
									title="Riduci la dimensione del testo"
									disabled={fontSize <= FONT_SIZE_MIN}
									onclick={() => changeFontSize(-1)}
								>
									<i class="fa-solid fa-t text-[16px]" aria-hidden="true"></i>
								</button>
								<button
									type="button"
									class="preset-tabs-trigger --right flex w-12 items-center justify-center border-l border-dark-40 disabled:cursor-not-allowed disabled:opacity-40"
									aria-label="Aumenta la dimensione del testo"
									title="Aumenta la dimensione del testo"
									disabled={fontSize >= FONT_SIZE_MAX}
									onclick={() => changeFontSize(1)}
								>
									<i class="fa-solid fa-t text-xl" aria-hidden="true"></i>
								</button>
							</div>
						{/snippet}
					</Tabs.List>
				</Tabs.Root>
			{/if}
		</div>
		<div class="pointer-events-none flex flex-wrap justify-center gap-x-2 gap-y-2">
			<!-- Comments control -->
			<!-- {#if params.mode === 'DF' && (ceteiData.serialized.match(/<ol class="notes">(.*?)<\/ol>/s) || []).length}
				<button
					class={[
						'preset-btn-round pointer-events-auto font-bold',
						showComments.state && '--active-state--manual'
					]}
					onclick={() => {
						showComments.state = !showComments.state;
						console.log(showComments.state);
					}}
				>
					{#if showComments.state}
						<i class="fa-regular fa-square-check mr-2"></i>
					{:else}
						<i class="fa-regular fa-square mr-2"></i>
					{/if}
					Commentario
				</button>
			{/if} -->
			<!-- Annotations control -->
			{#if Object.keys(docItem?.crossReferences.cited_entities || {}).length > 0}
				<button
					class={[
						'preset-btn-round pointer-events-auto font-bold',
						showAnnotations.state && '--active-state--manual'
					]}
					onclick={() => {
						showAnnotations.state = !showAnnotations.state;
						console.log(showAnnotations.state);
					}}
				>
					{#if showAnnotations.state}
						<i class="fa-regular fa-square-check mr-2"></i>
					{:else}
						<i class="fa-regular fa-square mr-2"></i>
					{/if}
					Annotazioni
				</button>
			{/if}
		</div>
	</div>

	<!-- Gallery -->
	{#if !view.isFluid && ceteiData.pages.length}
		<aside
			bind:this={gallery}
			class={['z-20 w-full overflow-hidden', isGallerySticky && 'sticky top-0']}
			in:fade={{ delay: DELAY_GALLERY }}
		>
			<Gallery pages={ceteiData.pages} {params} />
		</aside>
	{/if}

	<div
		class={[
			'containerCenter',
			'sticky z-10 mx-10 h-max pb-[20vh] transition-all duration-300',
			'bg-background'
		]}
		style:--left={nColsVisible >= nColsFit ? (prioToFac ? '10px' : `-1`) : '0px'}
		style:--width={'calc(100% - 40px)'}
	>
		<!-- Content -->
		<div
			in:fade={{ delay: DELAY }}
			class={['layout grid pt-10']}
			class:isAll={nColsVisible >= nColsFit}
			//! Could be deleted
			class:isSmall={isBreakpointBelow('lg')}
			class:isFluid={view.isFluid}
			class:facsimile_view={isFacsimileView}
			style:--facsimile-width={!view.showFac ? '0px' : isFacsimileView ? '100%' : facsimileWidth}
			style:--facsimile-width-lg={widthFacsimileLg}
			style:--df-visible={view.showMain ? '1' : '0'}
			style:--lf-visible={view.showSecond ? '1' : '0'}
			style:--duration={`${TRANSITION_LENGTH}ms`}
		>
			<!-- IIIF-Viewer -->
			<aside
				class="sticky block h-[96vh] w-full shrink flex-col gap-4 overflow-hidden rounded-xl px-5 transition-colors duration-300 hover:bg-muted-foreground/30"
				style="top: 2vh"
			>
				{#if view.showFac && ceteiData.pages.length}
					<IIIF_Viewer {url} />
				{/if}
			</aside>

			<!-- Snippet: Text for Main and Secondary -->
			{#snippet Text(
				textData: ProcessedTEI | null,
				showText: boolean,
				showThumbs: boolean,
				isFluid: boolean
			)}
				<div in:fade={{ delay: DELAY }} class="w-full" style:font-size={`${fontSize}%`}>
					{#if showText && textData}
						{#if isFluid}
							<TextFluid
								{textData}
								{selectFacsimile}
								{showThumbs}
								{openDrawer}
								scrollPage={showThumbs
									? params.mode === 'LF' && currentPage > 1
										? currentPage
										: fluidPage
									: null}
								classes="mx-auto w-full md:max-w-300"
							/>
						{:else}
							<TextPaged {textData} page={currentPage} {openDrawer} />
						{/if}
					{/if}
				</div>
			{/snippet}

			<!-- Main Text -->
			<div
				class={[
					'mx-10',
					showComments.state ? 'show-comments' : 'hide-comments',
					showAnnotations.state ? 'show-annotations' : 'hide-annotations'
				]}
			>
				<div class={[view.mainTextClass]}>
					{@render Text(ceteiData, view.showMain, true, view.isFluid)}
				</div>
			</div>

			<!-- Secondary Text -->
			<div
				class={[
					!view.showTranslationPanel && 'hidden',
					'col-span-full lg:col-span-1 lg:overflow-auto',
					'mx-10 ml-10 w-[calc(100%-10)] px-2 pr-5 pl-2',
					// view.showSecond && 'rounded-lg bg-mist-100 dark:bg-mist-800',
					view.showSecond && 'border-l-2 pl-12',
					'lg:sticky',
					view.isFluid && isGallerySticky ? 'top-10' : 'top-5',
					isGallerySticky ? 'lg:h-[80vh]' : 'lg:h-screen',
					showComments.state ? 'show-comments' : 'hide-comments',
					showAnnotations.state ? 'show-annotations' : 'hide-annotations'
				]}
			>
				<h3
					class="mb-5 w-max rounded-sm border border-amber-100 bg-amber-100 p-2 text-sm font-bold text-accent-foreground dark:text-background"
				>
					Traduzione editoriale
				</h3>
				<div class="mode-lf">
					{@render Text(ceteiDataTranslation, view.showSecond, false, view.isFluid)}
				</div>
			</div>
		</div>
	</div>
</div>

<!-- Drawer -->
<DrawerRegNotes {ceteiData} {docItem} bind:open={drawerOpen} />

<style>
	.containerCenter {
		width: var(--width);
		margin-left: var(--left);
	}
	.layout {
		/*
		 * The first track has fixed width.
		 * The middle two tracks divide whatever space remains.
		 */

		transition: all var(--duration) ease;
		grid-template-columns:
			var(--facsimile-width)
			minmax(0, calc((100% - var(--facsimile-width)) * var(--df-visible)))
			minmax(0, calc((100% - var(--facsimile-width)) * var(--lf-visible)));
		&.isSmall {
			grid-template-columns:
				var(--facsimile-width)
				minmax(0, calc((100% - var(--facsimile-width))));
			grid-template-rows: auto;
		}
		/* &:not(.isFluid) {
			grid-template-rows: 200px 1fr;
		}

		&.isFluid {
			grid-template-rows: 0px 1fr;
		} */
	}
</style>
