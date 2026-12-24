<script lang="ts">
  import { onDestroy } from 'svelte'
  import { Badge, Button, Collapsible } from '@hermitk/bluenite'
  import {
    UserIcon,
    MailIcon,
    GlobeIcon,
    FileTextIcon,
    PencilIcon,
    TrashIcon,
    KeyRoundIcon,
    PlusIcon,
  } from 'lucide-svelte'
  import type { EntrySummary, EntryDetail } from '#lib/api.ts'
  import { formatDateTime } from '#lib/time.ts'
  import MetaRow from './MetaRow.svelte'
  import SecretField from './SecretField.svelte'

  interface Props {
    entry: EntrySummary | null
    detail: EntryDetail | null
    loading: boolean
    onedit: () => void
    ondelete: () => void
    onchangepassword: () => void
    onaddpassword: () => void
    oncopy: (text: string, label: string) => void
  }

  let { entry, detail, loading, onedit, ondelete, onchangepassword, onaddpassword, oncopy }: Props =
    $props()

  let revealedCurrent = $state(false)
  let revealedHistory = $state<Set<number>>(new Set())
  let historyOpen = $state(false)
  let copiedLabel = $state<string | null>(null)
  let copiedTimer: ReturnType<typeof setTimeout> | null = null
  let previousEntryId: number | null = null

  function resetSecrets() {
    revealedCurrent = false
    revealedHistory = new Set()
    historyOpen = false
    copiedLabel = null
    if (copiedTimer) {
      clearTimeout(copiedTimer)
      copiedTimer = null
    }
  }

  // Reset revealed secrets only when the selected entry changes, not on every
  // data refresh of the same entry (e.g. after a password update).
  $effect(() => {
    const currentId = entry?.id ?? null
    if (currentId !== previousEntryId) {
      previousEntryId = currentId
      resetSecrets()
    }
  })

  onDestroy(() => {
    if (copiedTimer) clearTimeout(copiedTimer)
  })

  function markCopied(label: string) {
    if (copiedTimer) clearTimeout(copiedTimer)
    copiedLabel = label
    copiedTimer = setTimeout(() => {
      copiedLabel = null
      copiedTimer = null
    }, 1500)
  }

  function copy(text: string, label: string) {
    oncopy(text, label)
    markCopied(label)
  }

  function toggleHistoryReveal(id: number) {
    const next = new Set(revealedHistory)
    if (next.has(id)) {
      next.delete(id)
    } else {
      next.add(id)
    }
    revealedHistory = next
  }

  const sortedHistory = $derived(detail ? [...detail.history].reverse() : [])
  const hasMetadata = $derived(
    detail
      ? Boolean(
          detail.entry.username || detail.entry.email || detail.entry.url || detail.entry.note,
        )
      : false,
  )
</script>

{#if !entry}
  <div class="empty-detail" aria-live="polite">
    <div class="empty-icon" aria-hidden="true">
      <KeyRoundIcon size={26} />
    </div>
    <p class="empty-title">No entry selected</p>
    <p class="empty-sub">Select an entry from the list to view its details.</p>
  </div>
{:else if loading}
  <div class="loading-detail" aria-live="polite" aria-busy="true">
    <div class="skeleton-header"></div>
    <div class="skeleton-row"></div>
    <div class="skeleton-row short"></div>
    <div class="skeleton-row"></div>
  </div>
{:else if detail}
  <article class="detail" aria-label={`Details for ${entry.name}`}>
    <div class="detail-inner">
      <!-- Header -->
      <header class="detail-header">
        <div class="header-left">
          <Badge variant="primary" size="sm">{detail.entry.kind}</Badge>
          <h2 class="entry-name">{detail.entry.name}</h2>
        </div>
        <div class="header-actions">
          <Button
            variant="ghost"
            color="secondary"
            size="sm"
            class="detail-icon-btn"
            aria-label="Edit entry"
            title="Edit entry"
            onclick={onedit}
          >
            {#snippet icon()}
              <PencilIcon size={15} />
            {/snippet}
          </Button>
          <Button
            variant="ghost"
            color="danger"
            size="sm"
            class="detail-icon-btn"
            aria-label="Delete entry"
            title="Delete entry"
            onclick={ondelete}
          >
            {#snippet icon()}
              <TrashIcon size={15} />
            {/snippet}
          </Button>
        </div>
      </header>

      <!-- Password section -->
      <section class="section" aria-label="Password">
        <div class="section-head">
          <h3 class="section-title">Password</h3>
          {#if detail.current_password !== null}
            <Button variant="outline" color="secondary" size="sm" onclick={onchangepassword}>
              Change password
            </Button>
          {/if}
        </div>

        {#if detail.current_password !== null}
          <div class="pw-box">
            <SecretField
              value={detail.current_password}
              revealed={revealedCurrent}
              copied={copiedLabel === 'Password'}
              label="Password"
              onreveal={() => (revealedCurrent = !revealedCurrent)}
              oncopy={() => copy(detail.current_password ?? '', 'Password')}
            />
          </div>
        {:else}
          <div class="no-pw">
            <p class="no-pw-text">No password saved yet.</p>
            <Button size="sm" onclick={onaddpassword}>
              {#snippet icon()}
                <PlusIcon size={15} />
              {/snippet}
              Add password
            </Button>
          </div>
        {/if}
      </section>

      <!-- Metadata fields -->
      <section class="section" aria-label="Entry details">
        <h3 class="section-title">Details</h3>
        {#if hasMetadata}
          <div class="meta-list">
            {#if detail.entry.username}
              <MetaRow
                label="Username"
                value={detail.entry.username}
                copied={copiedLabel === 'Username'}
                oncopy={() => copy(detail.entry.username ?? '', 'Username')}
              >
                {#snippet icon()}
                  <UserIcon size={14} />
                {/snippet}
              </MetaRow>
            {/if}

            {#if detail.entry.email}
              <MetaRow
                label="Email"
                value={detail.entry.email}
                copied={copiedLabel === 'Email'}
                oncopy={() => copy(detail.entry.email ?? '', 'Email')}
              >
                {#snippet icon()}
                  <MailIcon size={14} />
                {/snippet}
              </MetaRow>
            {/if}

            {#if detail.entry.url}
              <MetaRow
                label="URL"
                value={detail.entry.url}
                mono
                copied={copiedLabel === 'URL'}
                oncopy={() => copy(detail.entry.url ?? '', 'URL')}
              >
                {#snippet icon()}
                  <GlobeIcon size={14} />
                {/snippet}
              </MetaRow>
            {/if}

            {#if detail.entry.note}
              <MetaRow label="Note" value={detail.entry.note} multiline>
                {#snippet icon()}
                  <FileTextIcon size={14} />
                {/snippet}
              </MetaRow>
            {/if}
          </div>
        {:else}
          <p class="empty-meta">No username, email, URL, or notes saved for this entry.</p>
        {/if}
      </section>

      <!-- Password history -->
      {#if sortedHistory.length > 0}
        <section class="section" aria-label="Password history">
          <Collapsible
            bind:open={historyOpen}
            title="Password history"
            description="{sortedHistory.length} previous {sortedHistory.length === 1
              ? 'version'
              : 'versions'}"
          >
            <ol class="history-list" reversed>
              {#each sortedHistory as pw (pw.id)}
                <li class="history-item">
                  <span class="history-date">{formatDateTime(pw.created_at)}</span>
                  <SecretField
                    compact
                    value={pw.password}
                    revealed={revealedHistory.has(pw.id)}
                    copied={copiedLabel === `History ${pw.id}`}
                    label="This password version"
                    onreveal={() => toggleHistoryReveal(pw.id)}
                    oncopy={() => copy(pw.password, `History ${pw.id}`)}
                  />
                </li>
              {/each}
            </ol>
          </Collapsible>
        </section>
      {/if}

      <!-- Timestamps footer -->
      <footer class="timestamps">
        <span>Created {formatDateTime(detail.entry.created_at)}</span>
        <span aria-hidden="true">·</span>
        <span>Updated {formatDateTime(detail.entry.updated_at)}</span>
      </footer>
    </div>
  </article>
{/if}

<style>
  /* ── Empty / loading ─────────────────────────────────────── */

  .empty-detail {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    height: 100%;
    gap: 0.5rem;
    padding: 2rem;
    text-align: center;
    color: var(--muted-text);
  }

  .empty-icon {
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
    font-size: 0.9375rem;
    font-weight: 600;
    color: var(--secondary-text);
  }

  .empty-sub {
    margin: 0;
    font-size: 0.8125rem;
  }

  .loading-detail {
    width: 100%;
    padding: 1.5rem 2rem;
    box-sizing: border-box;
    display: flex;
    flex-direction: column;
    gap: 0.875rem;
  }

  .skeleton-header,
  .skeleton-row {
    background: var(--surface-hover);
    border-radius: var(--round-sm);
    animation: pulse 1.4s ease-in-out infinite;
  }

  .skeleton-header {
    height: 1.5rem;
    width: 55%;
  }

  .skeleton-row {
    height: 1rem;
    width: 100%;
  }

  .skeleton-row.short {
    width: 45%;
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
    .skeleton-header,
    .skeleton-row {
      animation: none;
    }
  }

  /* ── Detail article ──────────────────────────────────────── */

  .detail {
    height: 100%;
    overflow-y: auto;
    scrollbar-width: thin;
  }

  .detail-inner {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
    min-height: 100%;
    width: 100%;
    padding: 1.5rem 2rem;
    box-sizing: border-box;
  }

  @media (max-width: 759px) {
    .loading-detail,
    .detail-inner {
      padding: 1.25rem;
    }
  }

  /* ── Header ──────────────────────────────────────────────── */

  .detail-header {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 1rem;
    padding-bottom: 1.25rem;
    border-bottom: 1px solid var(--border);
  }

  .header-left {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    gap: 0.45rem;
    min-width: 0;
    flex: 1;
  }

  .entry-name {
    margin: 0;
    font-size: 1.25rem;
    font-weight: 700;
    letter-spacing: -0.02em;
    color: var(--text);
    word-break: break-word;
    line-height: 1.25;
  }

  .header-actions {
    display: flex;
    align-items: center;
    gap: 0.25rem;
    flex-shrink: 0;
  }

  :global(.button.sm.detail-icon-btn) {
    width: 2rem;
    height: 2rem;
    padding: 0;
  }

  /* ── Sections ────────────────────────────────────────────── */

  .section {
    display: flex;
    flex-direction: column;
    gap: 0.625rem;
  }

  .section-head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.75rem;
  }

  .section-title {
    margin: 0;
    font-size: 0.72rem;
    font-weight: 700;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: var(--muted-text);
  }

  .pw-box {
    display: flex;
    align-items: center;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--round-md);
    padding: 0.625rem 0.75rem;
  }

  .no-pw {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.75rem;
    padding: 0.75rem 0.875rem;
    border: 1px dashed var(--border);
    border-radius: var(--round-md);
    background: var(--surface);
  }

  .no-pw-text {
    margin: 0;
    font-size: 0.8125rem;
    color: var(--secondary-text);
  }

  /* ── Metadata list ───────────────────────────────────────── */

  .meta-list {
    display: flex;
    flex-direction: column;
    gap: 0.125rem;
    padding: 0.375rem;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--round-md);
  }

  .empty-meta {
    margin: 0;
    font-size: 0.8125rem;
    color: var(--muted-text);
    font-style: italic;
  }

  /* ── History list ────────────────────────────────────────── */

  .history-list {
    list-style: none;
    margin: 0;
    padding: 0;
    display: flex;
    flex-direction: column;
    gap: 0.625rem;
  }

  .history-item {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
    padding-bottom: 0.625rem;
    border-bottom: 1px solid var(--border);
  }

  .history-item:last-child {
    padding-bottom: 0;
    border-bottom: none;
  }

  .history-date {
    font-size: 0.72rem;
    color: var(--muted-text);
    font-variant-numeric: tabular-nums;
  }

  /* ── Timestamps footer ───────────────────────────────────── */

  .timestamps {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    padding-top: 1rem;
    margin-top: auto;
    border-top: 1px solid var(--border);
    font-size: 0.72rem;
    color: var(--muted-text);
    font-variant-numeric: tabular-nums;
    flex-wrap: wrap;
  }
</style>
