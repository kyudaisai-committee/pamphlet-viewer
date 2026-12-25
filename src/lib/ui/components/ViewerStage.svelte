<!-- SPDX-License-Identifier: MIT -->

<script lang="ts">
	import { onMount } from "svelte";

	import type { PageVisual } from "@/lib/document/page-source";
	import type { ViewportSize } from "@/lib/domain/navigation/layout";
	import {
		detectPageSwipeDirection,
		ReaderGestureController,
	} from "@/lib/domain/navigation/reader-gesture";
	import type { GesturePoint } from "@/lib/domain/navigation/reader-gesture";
	import { calculateWheelZoom } from "@/lib/domain/navigation/reader-wheel-zoom";
	import type { PageRenderPlan } from "@/lib/domain/rendering/render-plan";
	import type { ViewerFailure, ViewerPhase } from "@/lib/domain/viewer/viewer-controller.svelte";
	import { useViewerMessages } from "@/lib/i18n/viewer-messages-context.svelte";

	import PageCanvas from "./PageCanvas.svelte";
	import RenderingFeedback from "./RenderingFeedback.svelte";
	import ViewerStatusMessage from "./ViewerStatusMessage.svelte";

	interface DisplayedPage {
		pageIndex: number;
		visual: PageVisual;
		plan: PageRenderPlan;
	}

	const SYSTEM_EDGE_GESTURE_ZONE = 24;

	interface Props {
		pages: readonly DisplayedPage[];
		phase: ViewerPhase;
		failure: ViewerFailure | null;
		pendingRenderRequestId: number | null;
		zoom: number;
		pageArea?: HTMLElement;
		onViewportChange(viewport: ViewportSize): void;
		onZoomGesture(zoom: number, center: GesturePoint): void;
		onUserScroll(): void;
		onPrevious(): void;
		onNext(): void;
		onRetry(): void;
	}

	let {
		pages,
		phase,
		failure,
		pendingRenderRequestId,
		zoom,
		pageArea = $bindable(),
		onViewportChange,
		onZoomGesture,
		onUserScroll,
		onPrevious,
		onNext,
		onRetry,
	}: Props = $props();
	const messages = useViewerMessages();
	const gestures = new ReaderGestureController();
	let pointerActive = $state(false);
	let swipeCandidate: { pointerId: number; start: GesturePoint; startedAt: number } | null = null;

	onMount(() => {
		if (pageArea === undefined) return;
		const resizeObserver = new ResizeObserver(updateViewport);
		resizeObserver.observe(pageArea);
		pageArea.addEventListener("pointerdown", onPointerDown);
		pageArea.addEventListener("pointermove", onPointerMove);
		pageArea.addEventListener("pointerup", onPointerEnd);
		pageArea.addEventListener("pointercancel", onPointerEnd);
		pageArea.addEventListener("lostpointercapture", onPointerEnd);
		pageArea.addEventListener("wheel", onWheel, { passive: false });
		pageArea.addEventListener("keydown", onKeydown);
		updateViewport();
		return () => {
			resizeObserver.disconnect();
			pageArea?.removeEventListener("pointerdown", onPointerDown);
			pageArea?.removeEventListener("pointermove", onPointerMove);
			pageArea?.removeEventListener("pointerup", onPointerEnd);
			pageArea?.removeEventListener("pointercancel", onPointerEnd);
			pageArea?.removeEventListener("lostpointercapture", onPointerEnd);
			pageArea?.removeEventListener("wheel", onWheel);
			pageArea?.removeEventListener("keydown", onKeydown);
			gestures.clear();
			swipeCandidate = null;
		};
	});

	function updateViewport(): void {
		if (pageArea === undefined) return;
		const bounds = pageArea.getBoundingClientRect();
		onViewportChange({
			width: Math.max(0, bounds.width - 48),
			height: Math.max(0, bounds.height - 48),
		});
	}

	function onPointerDown(event: PointerEvent): void {
		if (event.pointerType === "mouse" && event.button !== 0) return;
		const startedAtViewportEdge = event.pointerType === "touch" && startsAtViewportEdge(event);
		if (startedAtViewportEdge) {
			swipeCandidate = null;
			if (gestures.activePointerCount === 0) return;
		}
		if (startsInInteractiveElement(event)) {
			swipeCandidate = null;
			return;
		}
		const point = { x: event.clientX, y: event.clientY };
		const accepted = gestures.pointerDown(event.pointerId, point, zoom);
		if (!accepted) return;
		if (gestures.activePointerCount === 1) {
			swipeCandidate =
				!startedAtViewportEdge &&
				event.pointerType === "touch" &&
				zoom <= 1 &&
				pageArea !== undefined &&
				!hasHorizontalOverflow(pageArea)
					? { pointerId: event.pointerId, start: point, startedAt: event.timeStamp }
					: null;
		} else {
			swipeCandidate = null;
		}
		pointerActive = gestures.activePointerCount > 0;
		event.preventDefault();
		pageArea?.focus({ preventScroll: true });
		if (event.isTrusted) pageArea?.setPointerCapture(event.pointerId);
	}

	function startsInInteractiveElement(event: PointerEvent): boolean {
		return (
			event.target instanceof Element &&
			event.target.closest(
				'button, a[href], input, select, textarea, [contenteditable]:not([contenteditable="false"]), [role="button"], [tabindex]:not([tabindex="-1"])',
			) !== null
		);
	}

	function startsAtViewportEdge(event: PointerEvent): boolean {
		const view = pageArea?.ownerDocument.defaultView;
		return (
			view !== null &&
			view !== undefined &&
			(event.clientX <= SYSTEM_EDGE_GESTURE_ZONE ||
				event.clientX >= view.innerWidth - SYSTEM_EDGE_GESTURE_ZONE)
		);
	}

	function onPointerMove(event: PointerEvent): void {
		const update = gestures.pointerMove(event.pointerId, {
			x: event.clientX,
			y: event.clientY,
		});
		if (update === null) return;
		if (update.type === "zoom") {
			event.preventDefault();
			onZoomGesture(update.zoom, update.center);
			return;
		}
		if (!pointerActive || pageArea === undefined || !hasOverflow(pageArea)) return;
		onUserScroll();
		pageArea.scrollBy(update.deltaX, update.deltaY);
		event.preventDefault();
	}

	function onPointerEnd(event: PointerEvent): void {
		const candidate = swipeCandidate;
		const canNavigate =
			event.type === "pointerup" &&
			candidate?.pointerId === event.pointerId &&
			gestures.activePointerCount === 1 &&
			event.pointerType === "touch" &&
			zoom <= 1 &&
			pageArea !== undefined &&
			!hasHorizontalOverflow(pageArea);
		const direction =
			candidate !== null && canNavigate
				? detectPageSwipeDirection(
						candidate.start,
						{ x: event.clientX, y: event.clientY },
						event.timeStamp - candidate.startedAt,
					)
				: null;
		if (event.type !== "pointerup" || candidate?.pointerId === event.pointerId) {
			swipeCandidate = null;
		}
		gestures.pointerEnd(event.pointerId);
		pointerActive = gestures.activePointerCount > 0;
		if (event.isTrusted && pageArea?.hasPointerCapture(event.pointerId)) {
			pageArea.releasePointerCapture(event.pointerId);
		}
		if (direction === "next") onNext();
		else if (direction === "previous") onPrevious();
	}

	function onWheel(event: WheelEvent): void {
		if (!event.ctrlKey && !event.metaKey) {
			onUserScroll();
			return;
		}
		event.preventDefault();
		const nextZoom = calculateWheelZoom(
			zoom,
			event.deltaY,
			event.deltaMode,
			pageArea?.clientHeight ?? 0,
		);
		onZoomGesture(nextZoom, { x: event.clientX, y: event.clientY });
	}

	function onKeydown(event: KeyboardEvent): void {
		if (event.target !== pageArea) return;
		if (
			event.key === "ArrowUp" ||
			event.key === "ArrowDown" ||
			event.key === "Home" ||
			event.key === "End"
		) {
			onUserScroll();
			return;
		}
		if (event.key === "ArrowLeft" || event.key === "PageUp") {
			event.preventDefault();
			onPrevious();
		} else if (event.key === "ArrowRight" || event.key === "PageDown") {
			event.preventDefault();
			onNext();
		}
	}

	function hasOverflow(element: HTMLElement): boolean {
		return (
			element.scrollWidth > element.clientWidth + 1 ||
			element.scrollHeight > element.clientHeight + 1
		);
	}

	function hasHorizontalOverflow(element: HTMLElement): boolean {
		return element.scrollWidth > element.clientWidth + 1;
	}

	function hasScrollableContent(): boolean {
		return pageArea !== undefined && hasOverflow(pageArea);
	}
</script>

<div class="stage-viewport">
	<section
		class={[
			"page-area",
			{ zoomed: zoom > 1, dragging: pointerActive && hasScrollableContent() },
		]}
		aria-label={messages.pageDisplayArea}
		aria-keyshortcuts="ArrowLeft ArrowRight PageUp PageDown"
		tabindex="-1"
		bind:this={pageArea}
	>
		{#if pages.length > 0 && phase !== "error"}
			<div class={["viewer-pages", { spread: pages.length === 2 }]}>
				{#each pages as page (page.pageIndex)}
					<div
						class="page-frame"
						data-page-index={page.pageIndex}
						style:width={`${page.plan.displayWidth}px`}
						style:height={`${page.plan.displayHeight}px`}
					>
						<PageCanvas
							visual={page.visual}
							label={messages.pageLabel(page.pageIndex + 1)}
						/>
					</div>
				{/each}
			</div>
		{:else}
			<ViewerStatusMessage {phase} {failure} {onRetry} />
		{/if}
	</section>
	{#if pages.length > 0 && phase !== "error"}
		<RenderingFeedback requestId={pendingRenderRequestId} />
	{/if}
</div>

<style>
	@layer pamphlet-viewer.base, pamphlet-viewer.components, pamphlet-viewer.layout;

	@layer pamphlet-viewer.components {
		.stage-viewport {
			box-sizing: border-box;
			position: relative;
			display: flex;
			flex: 1 1 auto;
			width: 100%;
			height: 100%;
			min-width: 0;
			min-height: 0;
			overflow: hidden;
		}

		.page-area {
			box-sizing: border-box;
			flex: 1 1 auto;
			width: 100%;
			height: 100%;
			min-width: 0;
			min-height: 0;
			overflow: auto;
			overscroll-behavior: contain;
			background: var(--pamphlet-viewer-stage, #191c20);
			touch-action: none;
			outline: none;
			cursor: default;

			&:focus-visible {
				outline: var(--pamphlet-viewer-focus-ring);
				outline-offset: -3px;
			}

			&.dragging {
				cursor: grabbing;
			}

			.viewer-pages {
				box-sizing: border-box;
				display: flex;
				align-items: center;
				justify-content: center;
				gap: 4px;
				width: max-content;
				min-width: 100%;
				min-height: 100%;
				margin-inline: auto;
				padding: 24px;

				.page-frame {
					box-sizing: border-box;
					flex: 0 0 auto;
					border: 1px solid #c6c9cb;
					background: #fff;
				}
			}
		}

		@container reader-toolbar (max-width: 700px) {
			.page-area.zoomed .viewer-pages {
				padding-inline: 50cqi;
			}
		}
	}
</style>
