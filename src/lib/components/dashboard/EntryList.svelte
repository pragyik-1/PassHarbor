<script lang="ts">
  import { Button, DropdownMenu, DropdownMenuItem, Input } from '@hermitk/bluenite'
  import {
    SearchIcon,
    XIcon,
    ShieldIcon,
    ArrowUpDownIcon,
    PlusIcon,
    CheckIcon,
  } from 'lucide-svelte'
  import type { EntrySummary, KindCount } from '#lib/api.ts'
  import { isKindActive } from '#lib/kinds.ts'
  import { timeAgo } from '#lib/time.ts'

  export type SortKey = 'name' | 'updated' | 'created'

  interface Props {
    entries: EntrySummary[]
    kinds: KindCount[]
    totalCount: number
    selectedId: number | null
    loading: boolean
    kindFilter: string | null
    search?: string
    sortKey?: SortKey
    onfilterkind: (k: string | null) => void
    onselect: (id: number) => void
    onnew: () => void
  }

  let {
    entries,
    kinds,
    totalCount,
    selectedId,
    loading,
    kindFilter,
    search = $bindable(''),
    sortKey = $bindable<SortKey>('name'),
    onfilterkind,
    onselect,
    onnew,
  }: Props = $props()

  let sortOpen = $state(false)
  let sortRef: HTMLButtonElement | null = $state(null)

  function clearSearch() {
    search = ''
  }

  function clearFilters() {
    search = ''
    onfilterkind(null)
  }

  function secondaryLine(e: EntrySummary): string {
    return e.username ?? e.email ?? e.url ?? ''
  }

  function handleKeydown(event: KeyboardEvent, id: number) {
    if (event.key === 'Enter' || event.key === ' ') {
      event.preventDefault()
      onselect(id)
    }
  }

  const sortOptions: { key: SortKey; label: string }[] = [
    { key: 'name', label: 'Name A–Z' },
    { key: 'updated', label: 'Recently updated' },
    { key: 'created', label: 'Recently added' },
  ]

  const currentSortLabel = $derived(sortOptions.find((o) => o.key === sortKey)?.label ?? 'Sort')
  const hasActiveFilter = $derived(search.trim().length > 0 || kindFilter !== null)

  function selectSort(key: SortKey) {
    sortKey = key
    sortOpen = false
  }
</script>

<div class="list-panel">
  <!-- Search + sort bar -->
  <div class="toolbar">
    <div class="search-wrap">
      <span class="search-icon" aria-hidden="true"><SearchIcon size={14} /></span>
      <Input
        id="entry-search"
        type="search"
        bind:value={search}
        placeholder="Search entries…"
        aria-label="Search entries"
        autocomplete="off"
        spellcheck="false"
        wrapperClass="search-input-wrap"
        class="search-input"
      />
      {#if search}
        <button
          class="clear-btn"
          type="button"
          aria-label="Clear search"
          title="Clear search"
          onclick={clearSearch}
        >
          <XIcon size={13} />
        </button>
      {/if}
    </div>

    <Button
      bind:ref={sortRef}
      type="button"
      variant="outline"
      color="secondary"
      size="sm"
      class="sort-btn"
      aria-label="Sort entries ({currentSortLabel})"
      title="Sort: {currentSortLabel}"
      aria-expanded={sortOpen}
      onclick={() => (sortOpen = !sortOpen)}
    >
      {#snippet icon()}
        <ArrowUpDownIcon size={14} />
      {/snippet}
    </Button>

    <DropdownMenu anchor={sortRef} bind:open={sortOpen} placement="bottom-end" label="Sort entries">
      {#each sortOptions as opt (opt.key)}
        <DropdownMenuItem
          role="menuitemradio"
          aria-checked={sortKey === opt.key}
          onclick={() => selectSort(opt.key)}
        >
          {#snippet icon()}
            {#if sortKey === opt.key}
              <CheckIcon size={14} />
            {:else}
              <span class="check-spacer" aria-hidden="true"></span>
            {/if}
          {/snippet}
          {opt.label}
        </DropdownMenuItem>
      {/each}
    </DropdownMenu>
  </div>

  <!-- Active kind filter bar on desktop (only when filtered) -->
  {#if kindFilter !== null}
    <div class="active-filter-bar">
      <span class="active-filter-label">
        Filtered by <strong>{kindFilter}</strong>
      </span>
      <Button variant="ghost" color="secondary" size="sm" onclick={() => onfilterkind(null)}>
        Clear
      </Button>
    </div>
  {/if}

  <!-- Mobile kind filter chips (hidden when sidebar nav is visible) -->
  {#if kinds.length > 0}
    <div class="mobile-kind-chips" role="group" aria-label="Filter by kind">
      <button
        class="kind-chip"
        class:active={kindFilter === null}
        type="button"
        onclick={() => onfilterkind(null)}
        aria-pressed={kindFilter === null}
      >
        All
        <span class="chip-count">{totalCount}</span>
      </button>
      {#each kinds as { kind, count } (kind)}
        {@const active = isKindActive(kind, kindFilter)}
        <button
          class="kind-chip"
          class:active
          type="button"
          onclick={() => onfilterkind(active ? null : kind)}
          aria-pressed={active}
        >
          {kind}
          <span class="chip-count">{count}</span>
        </button>
      {/each}
    </div>
  {/if}

  <!-- Entry list or states -->
  <div class="list-scroll" role="listbox" aria-label="Entries">
    {#if loading}
      {#each { length: 5 } as _, i (i)}
        <div class="skeleton-row" aria-hidden="true">
          <div class="sk-badge"></div>
          <div class="sk-body">
            <div class="sk-name"></div>
            <div class="sk-sub"></div>
          </div>
          <div class="sk-time"></div>
        </div>
      {/each}
    {:else if totalCount === 0}
      <div class="empty-state">
        <div class="empty-icon-wrap" aria-hidden="true">
          <ShieldIcon size={24} />
        </div>
        <p class="empty-title">Your vault is empty</p>
        <p class="empty-sub">Add your first entry to start storing credentials securely.</p>
        <Button size="sm" onclick={onnew}>
          {#snippet icon()}
            <PlusIcon size={15} />
          {/snippet}
          New entry
        </Button>
      </div>
    {:else if entries.length === 0}
      <div class="empty-state">
        <p class="empty-title">
          {kindFilter !== null ? 'No entries match your filters' : 'No entries match your search'}
        </p>
        {#if hasActiveFilter}
          <Button variant="ghost" color="secondary" size="sm" onclick={clearFilters}>
            Clear filters
          </Button>
        {/if}
      </div>
    {:else}
      {#each entries as entry (entry.id)}
        {@const secondary = secondaryLine(entry)}
        <button
          class="entry-row"
          class:selected={selectedId === entry.id}
          type="button"
          role="option"
          aria-selected={selectedId === entry.id}
          onclick={() => onselect(entry.id)}
          onkeydown={(e) => handleKeydown(e, entry.id)}
        >
          <span class="row-badge" title={entry.kind} aria-hidden="true">
            {entry.kind.slice(0, 2).toUpperCase()}
          </span>
          <span class="row-body">
            <span class="row-name">{entry.name}</span>
            {#if secondary}
              <span class="row-sub">{secondary}</span>
            {/if}
          </span>
          <span class="row-time">{timeAgo(entry.updated_at)}</span>
        </button>
      {/each}
    {/if}
  </div>
</div>

<style>
  .list-panel {
    display: flex;
    flex-direction: column;
    height: 100%;
    overflow: hidden;
    background: var(--bg);
  }

  /* ── Toolbar ──────────────────────────────────────────────── */

  .toolbar {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.75rem;
    border-bottom: 1px solid var(--border);
    flex-shrink: 0;
  }

  .search-wrap {
    flex: 1;
    min-width: 0;
    position: relative;
    display: flex;
    align-items: center;
  }

  .search-icon {
    position: absolute;
    left: 0.625rem;
    color: var(--muted-text);
    pointer-events: none;
    display: flex;
    align-items: center;
    z-index: 1;
  }

  :global(.search-input-wrap) {
    width: 100%;
  }

  :global(input.search-input) {
    width: 100%;
    height: 2.125rem;
    padding: 0 1.85rem 0 1.95rem;
    font-size: 0.8125rem;
    border-radius: var(--round-sm);
    box-sizing: border-box;
  }

  :global(input.search-input::-webkit-search-cancel-button) {
    display: none;
  }

  .clear-btn {
    position: absolute;
    right: 0.375rem;
    display: flex;
    align-items: center;
    justify-content: center;
    width: 1.35rem;
    height: 1.35rem;
    background: none;
    border: none;
    border-radius: var(--round-sm);
    color: var(--muted-text);
    cursor: pointer;
    padding: 0;
    transition: color 120ms ease;
  }

  .clear-btn:hover {
    color: var(--text);
  }

  :global(.button.sm.sort-btn) {
    width: 2.125rem;
    height: 2.125rem;
    padding: 0;
    flex-shrink: 0;
  }

  .check-spacer {
    display: inline-block;
    width: 14px;
    height: 14px;
  }

  /* ── Active filter bar (desktop, shown only when filtered) ─ */

  .active-filter-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.5rem;
    padding: 0.35rem 0.5rem 0.35rem 0.875rem;
    border-bottom: 1px solid var(--border);
    background: color-mix(in srgb, var(--primary) 5%, transparent);
    flex-shrink: 0;
  }

  .active-filter-label {
    font-size: 0.75rem;
    color: var(--secondary-text);
  }

  .active-filter-label strong {
    color: var(--primary);
    font-weight: 600;
  }

  /* ── Mobile-only kind filter chips ────────────────────────── */

  .mobile-kind-chips {
    display: none;
    gap: 0.375rem;
    overflow-x: auto;
    scrollbar-width: none;
    padding: 0.5rem 0.75rem;
    border-bottom: 1px solid var(--border);
    flex-shrink: 0;
  }

  .mobile-kind-chips::-webkit-scrollbar {
    display: none;
  }

  .kind-chip {
    display: inline-flex;
    align-items: center;
    gap: 0.3rem;
    padding: 0.25rem 0.6rem;
    border: 1px solid var(--border);
    border-radius: 999px;
    background: none;
    font-size: 0.75rem;
    color: var(--secondary-text);
    cursor: pointer;
    transition:
      border-color 120ms ease,
      color 120ms ease,
      background 120ms ease;
    white-space: nowrap;
    flex-shrink: 0;
  }

  .kind-chip:hover {
    border-color: var(--primary);
    color: var(--primary);
  }

  .kind-chip.active {
    border-color: var(--primary);
    background: color-mix(in srgb, var(--primary) 10%, transparent);
    color: var(--primary);
    font-weight: 600;
  }

  .chip-count {
    font-variant-numeric: tabular-nums;
    font-size: 0.7rem;
    opacity: 0.75;
  }

  @media (max-width: 759px) {
    .active-filter-bar {
      display: none;
    }

    .mobile-kind-chips {
      display: flex;
    }
  }

  /* ── Scrollable list ──────────────────────────────────────── */

  .list-scroll {
    flex: 1;
    overflow-y: auto;
    scrollbar-width: thin;
    padding: 0.375rem 0;
  }

  /* ── Entry row ────────────────────────────────────────────── */

  .entry-row {
    display: flex;
    align-items: center;
    gap: 0.625rem;
    width: 100%;
    padding: 0.55rem 0.875rem;
    background: none;
    border: none;
    border-radius: 0;
    cursor: pointer;
    text-align: left;
    transition: background 100ms ease;
    min-height: 3.25rem;
  }

  .entry-row:hover {
    background: var(--surface-hover);
  }

  .entry-row:focus-visible {
    outline: 2px solid var(--primary);
    outline-offset: -2px;
  }

  .entry-row.selected {
    background: color-mix(in srgb, var(--primary) 9%, transparent);
    box-shadow: inset 2px 0 0 var(--primary);
  }

  .row-badge {
    flex-shrink: 0;
    display: grid;
    place-items: center;
    width: 2rem;
    height: 2rem;
    border-radius: var(--round-sm);
    background: color-mix(in srgb, var(--primary) 12%, transparent);
    color: var(--primary);
    font-size: 0.65rem;
    font-weight: 800;
    letter-spacing: 0.02em;
  }

  .row-body {
    flex: 1;
    min-width: 0;
    display: flex;
    flex-direction: column;
    gap: 0.125rem;
  }

  .row-name {
    font-size: 0.875rem;
    font-weight: 600;
    color: var(--text);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    line-height: 1.3;
  }

  .row-sub {
    font-size: 0.75rem;
    color: var(--secondary-text);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    line-height: 1.25;
  }

  .row-time {
    flex-shrink: 0;
    font-size: 0.7rem;
    color: var(--muted-text);
    font-variant-numeric: tabular-nums;
    white-space: nowrap;
  }

  /* ── Skeleton rows ────────────────────────────────────────── */

  .skeleton-row {
    display: flex;
    align-items: center;
    gap: 0.625rem;
    padding: 0.55rem 0.875rem;
    min-height: 3.25rem;
  }

  .sk-badge {
    flex-shrink: 0;
    width: 2rem;
    height: 2rem;
    border-radius: var(--round-sm);
    background: var(--surface-hover);
    animation: pulse 1.4s ease-in-out infinite;
  }

  .sk-body {
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 0.35rem;
  }

  .sk-name {
    height: 0.875rem;
    width: 60%;
    border-radius: var(--round-sm);
    background: var(--surface-hover);
    animation: pulse 1.4s ease-in-out infinite;
  }

  .sk-sub {
    height: 0.75rem;
    width: 40%;
    border-radius: var(--round-sm);
    background: var(--surface-hover);
    animation: pulse 1.4s 0.1s ease-in-out infinite;
  }

  .sk-time {
    width: 3rem;
    height: 0.75rem;
    border-radius: var(--round-sm);
    background: var(--surface-hover);
    animation: pulse 1.4s 0.2s ease-in-out infinite;
    flex-shrink: 0;
  }

  @keyframes pulse {
    0%,
    100% {
      opacity: 1;
    }
    50% {
      opacity: 0.45;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .sk-badge,
    .sk-name,
    .sk-sub,
    .sk-time {
      animation: none;
    }
  }

  /* ── Empty / no-results states ────────────────────────────── */

  .empty-state {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 0.625rem;
    padding: 3rem 1.5rem;
    text-align: center;
  }

  .empty-icon-wrap {
    display: grid;
    place-items: center;
    width: 3rem;
    height: 3rem;
    border-radius: var(--round-md);
    background: color-mix(in srgb, var(--primary) 10%, transparent);
    color: var(--primary);
    margin-bottom: 0.25rem;
  }

  .empty-title {
    margin: 0;
    font-size: 0.9rem;
    font-weight: 600;
    color: var(--secondary-text);
  }

  .empty-sub {
    margin: 0;
    font-size: 0.8125rem;
    color: var(--muted-text);
    max-width: 24ch;
    line-height: 1.5;
  }
</style>
