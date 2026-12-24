<script lang="ts">
  import type { Snippet } from 'svelte'
  import { goto } from '$app/navigation'
  import { Alert, Button, Sidebar } from '@hermitk/bluenite'
  import {
    FolderIcon,
    LockIcon,
    PlusIcon,
    ListIcon,
    TagIcon,
    SettingsIcon,
    DicesIcon,
  } from 'lucide-svelte'
  import type { KindCount } from '#lib/api.ts'
  import { isKindActive } from '#lib/kinds.ts'
  import BrandMark from '#lib/components/BrandMark.svelte'
  import ThemeToggle from '#lib/components/ThemeToggle.svelte'

  interface Props {
    vaultName: string
    totalCount: number
    kindCounts: KindCount[]
    kindFilter: string | null
    onfilterkind: (k: string | null) => void
    lockBusy: boolean
    lockError: string
    onlock: () => void
    onnew: () => void
    ongenerator?: () => void
    children: Snippet
  }

  let {
    vaultName,
    totalCount,
    kindCounts,
    kindFilter,
    onfilterkind,
    lockBusy,
    lockError,
    onlock,
    onnew,
    ongenerator,
    children,
  }: Props = $props()
</script>

<div class="shell">
  <Sidebar label="Sidebar" class="app-sidebar">
    {#snippet header()}
      <div class="sidebar-head">
        <div class="brand">
          <BrandMark size="sm" />
          <span class="brand-name">PassHarbor</span>
        </div>

        <div class="vault-chip" title="Active vault: {vaultName}">
          <FolderIcon size={13} aria-hidden="true" />
          <span class="vault-name">{vaultName}</span>
        </div>

        <Button
          size="sm"
          class="sidebar-btn new-btn"
          aria-label="New entry"
          title="New entry (Ctrl+N)"
          onclick={onnew}
        >
          {#snippet icon()}
            <PlusIcon size={15} />
          {/snippet}
          <span class="btn-label">New entry</span>
        </Button>
      </div>
    {/snippet}

    <nav class="sidebar-nav" aria-label="Vault navigation">
      <div class="nav-section">
        <div class="nav-section-label">Library</div>
        <button
          type="button"
          class="nav-item"
          class:active={kindFilter === null}
          aria-label="All items — {totalCount} entries"
          aria-current={kindFilter === null ? 'true' : undefined}
          onclick={() => onfilterkind(null)}
        >
          <ListIcon size={15} aria-hidden="true" />
          <span class="nav-label">All items</span>
          <span class="nav-count" aria-hidden="true">{totalCount}</span>
        </button>

        {#each kindCounts as { kind, count } (kind)}
          {@const active = isKindActive(kind, kindFilter)}
          <button
            class="nav-item"
            class:active
            type="button"
            aria-label="{kind} — {count}"
            aria-pressed={active}
            onclick={() => onfilterkind(active ? null : kind)}
          >
            <TagIcon size={14} aria-hidden="true" />
            <span class="nav-label">{kind}</span>
            <span class="nav-count" aria-hidden="true">{count}</span>
          </button>
        {/each}
      </div>

      <div class="nav-section">
        <div class="nav-section-label">Tools</div>
        <button
          type="button"
          class="nav-item"
          aria-label="Password generator"
          title="Password generator"
          onclick={ongenerator}
        >
          <DicesIcon size={14} aria-hidden="true" />
          <span class="nav-label">Generator</span>
        </button>
      </div>
    </nav>

    {#snippet footer()}
      <div class="sidebar-foot">
        {#if lockError}
          <Alert variant="danger" description={lockError} class="lock-alert" />
        {/if}

        <div class="utility-row">
          <Button
            variant="ghost"
            color="secondary"
            size="sm"
            class="sidebar-btn settings-btn"
            aria-label="Settings"
            title="Settings"
            onclick={() => goto('/settings')}
          >
            {#snippet icon()}
              <SettingsIcon size={15} />
            {/snippet}
            <span class="btn-label">Settings</span>
          </Button>

          <ThemeToggle iconSize={15} class="sidebar-icon-btn" />
        </div>

        <Button
          variant="outline"
          color="danger"
          size="sm"
          class="sidebar-btn lock-btn"
          loading={lockBusy}
          aria-label="Lock vault"
          title="Lock vault"
          onclick={onlock}
        >
          {#snippet icon()}
            <LockIcon size={15} />
          {/snippet}
          <span class="btn-label">Lock vault</span>
        </Button>
      </div>
    {/snippet}
  </Sidebar>

  <main class="main" id="main-content" tabindex="-1">
    {@render children()}
  </main>
</div>

<style>
  .shell {
    display: grid;
    grid-template-columns: var(--app-sidebar-width, 232px) minmax(0, 1fr);
    height: 100dvh;
    overflow: hidden;
    background: var(--bg);
  }

  :global(.sidebar.app-sidebar) {
    --sidebar-width: 232px;
    height: 100dvh;
    padding: 0.875rem 0.75rem;
    gap: 0.875rem;
  }

  .sidebar-head {
    display: flex;
    flex-direction: column;
    gap: 0.625rem;
  }

  .brand {
    display: flex;
    align-items: center;
    gap: 0.55rem;
    padding: 0.125rem 0.25rem;
  }

  .brand-name {
    font-size: 0.9375rem;
    font-weight: 700;
    letter-spacing: -0.02em;
    color: var(--text);
  }

  .vault-chip {
    display: flex;
    align-items: center;
    gap: 0.45rem;
    min-width: 0;
    padding: 0.35rem 0.55rem;
    border-radius: var(--round-sm);
    background: var(--surface-hover);
    border: 1px solid var(--border);
    color: var(--secondary-text);
  }

  .vault-name {
    font-size: 0.78rem;
    font-weight: 600;
    color: var(--text);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  /* Shared sizing for all sidebar action buttons */
  :global(.button.sm.sidebar-btn) {
    height: 2.125rem;
    font-size: 0.8125rem;
    padding: 0 0.625rem;
  }

  :global(.button.sm.new-btn),
  :global(.button.sm.lock-btn) {
    width: 100%;
    justify-content: center;
  }

  /* Nav */
  .sidebar-nav {
    display: flex;
    flex-direction: column;
    gap: 0.875rem;
  }

  .nav-section {
    display: flex;
    flex-direction: column;
    gap: 0.125rem;
  }

  .nav-section-label {
    padding: 0 0.5rem 0.25rem;
    font-size: 0.65rem;
    font-weight: 700;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: var(--muted-text);
  }

  .nav-item {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    width: 100%;
    height: 2.125rem;
    padding: 0 0.5rem;
    border-radius: var(--round-sm);
    border: none;
    background: none;
    color: var(--secondary-text);
    font-size: 0.8125rem;
    font-weight: 500;
    text-align: left;
    cursor: pointer;
    transition:
      background 110ms ease,
      color 110ms ease;
  }

  .nav-item:hover {
    background: var(--surface-hover);
    color: var(--text);
  }

  .nav-item:focus-visible {
    outline: 2px solid var(--primary);
    outline-offset: -2px;
  }

  .nav-item.active {
    background: color-mix(in srgb, var(--primary) 12%, transparent);
    color: var(--primary);
    font-weight: 600;
  }

  .nav-label {
    flex: 1;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .nav-count {
    font-size: 0.72rem;
    font-variant-numeric: tabular-nums;
    font-weight: 600;
    color: var(--muted-text);
    flex-shrink: 0;
  }

  .nav-item.active .nav-count {
    color: var(--primary);
  }

  /* Footer */
  .sidebar-foot {
    display: flex;
    flex-direction: column;
    gap: 0.45rem;
    padding-top: 0.625rem;
    border-top: 1px solid var(--border);
  }

  :global(.alert.lock-alert) {
    padding: 0.45rem 0.6rem;
    font-size: 0.75rem;
  }

  .utility-row {
    display: flex;
    align-items: center;
    gap: 0.375rem;
  }

  :global(.button.sm.settings-btn) {
    flex: 1;
    min-width: 0;
    justify-content: flex-start;
  }

  :global(.button.sm.sidebar-icon-btn) {
    width: 2.125rem;
    height: 2.125rem;
    padding: 0;
    flex-shrink: 0;
  }

  .main {
    display: flex;
    flex-direction: column;
    height: 100dvh;
    overflow: hidden;
    min-width: 0;
    outline: none;
  }

  /* Icon rail at 760–1099px */
  @media (max-width: 1099px) and (min-width: 760px) {
    .shell {
      --app-sidebar-width: 64px;
    }

    :global(.sidebar.app-sidebar) {
      --sidebar-width: 64px;
      padding: 0.75rem 0.5rem;
      align-items: center;
    }

    .brand-name,
    .vault-chip,
    .nav-section-label,
    .nav-count,
    .nav-label,
    .btn-label,
    :global(.alert.lock-alert) {
      display: none;
    }

    .sidebar-head {
      align-items: center;
    }

    .brand {
      justify-content: center;
      padding: 0.125rem 0;
    }

    .sidebar-nav {
      align-items: center;
      width: 100%;
    }

    .nav-section {
      align-items: center;
      width: 100%;
    }

    .nav-item {
      width: 2.125rem;
      padding: 0;
      justify-content: center;
    }

    .sidebar-foot {
      align-items: center;
      width: 100%;
    }

    .utility-row {
      flex-direction: column;
      width: 100%;
      align-items: center;
    }

    :global(.button.sm.new-btn),
    :global(.button.sm.settings-btn),
    :global(.button.sm.lock-btn) {
      width: 2.125rem;
      padding: 0;
      justify-content: center;
    }
  }

  /* Compact top bar below 760px */
  @media (max-width: 759px) {
    .shell {
      grid-template-columns: 1fr;
      grid-template-rows: auto minmax(0, 1fr);
    }

    :global(.sidebar.app-sidebar) {
      --sidebar-width: 100%;
      width: 100%;
      height: auto;
      flex: 0 0 auto;
      flex-direction: row;
      align-items: center;
      justify-content: space-between;
      border-right: none;
      border-bottom: 1px solid var(--border);
      padding: 0.5rem 0.75rem;
      gap: 0.5rem;
    }

    :global(.sidebar.app-sidebar .sidebar-content) {
      display: none;
    }

    .sidebar-head {
      flex-direction: row;
      align-items: center;
      gap: 0.5rem;
      min-width: 0;
      flex: 1;
    }

    .brand {
      padding: 0;
      flex-shrink: 0;
    }

    .vault-chip {
      min-width: 0;
      flex-shrink: 1;
    }

    .sidebar-foot {
      flex-direction: row;
      align-items: center;
      padding-top: 0;
      border-top: none;
      gap: 0.375rem;
      flex-shrink: 0;
    }

    .utility-row {
      gap: 0.375rem;
    }

    .btn-label,
    :global(.alert.lock-alert) {
      display: none;
    }

    :global(.button.sm.new-btn),
    :global(.button.sm.settings-btn),
    :global(.button.sm.lock-btn) {
      width: 2.125rem;
      padding: 0;
      justify-content: center;
      flex: 0 0 auto;
    }

    .main {
      height: 100%;
      min-height: 0;
    }
  }
</style>
