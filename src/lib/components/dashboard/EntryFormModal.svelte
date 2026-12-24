<script lang="ts">
  import {
    Alert,
    Button,
    Form,
    FormField,
    FormRow,
    Input,
    Modal,
    Select,
    Textarea,
  } from '@hermitk/bluenite'
  import type { SelectOption } from '@hermitk/bluenite'
  import { DicesIcon, EyeIcon, EyeOffIcon } from 'lucide-svelte'
  import type { Entry, NewEntry, UpdateEntry } from '#lib/api.ts'
  import { DEFAULT_KINDS, mergeKinds } from '#lib/kinds.ts'
  import { generatePassword } from '#lib/generator.ts'
  import DialogActions from './DialogActions.svelte'

  type Mode = 'create' | 'edit'

  interface Props {
    open: boolean
    mode: Mode
    /** Existing entry to prefill when mode === "edit". */
    entry?: Entry | null
    /** All available kinds (vault-derived and user-defined). */
    availableKinds?: string[]
    busy?: boolean
    error?: string
    oncreate: (data: NewEntry) => void
    onedit: (data: UpdateEntry) => void
    oncancel: () => void
  }

  let {
    open = $bindable(),
    mode,
    entry = null,
    availableKinds = [],
    busy = false,
    error = '',
    oncreate,
    onedit,
    oncancel,
  }: Props = $props()

  const MAX_KIND = 64
  const MAX_NAME = 512

  let kind = $state('login')

  const kindOptions = $derived<SelectOption[]>(
    mergeKinds(DEFAULT_KINDS, availableKinds, kind ? [kind] : []).map((k) => ({
      label: k,
      value: k,
    })),
  )
  let name = $state('')
  let username = $state('')
  let email = $state('')
  let url = $state('')
  let note = $state('')
  let password = $state('')
  let showPassword = $state(false)
  let localError = $state('')

  $effect(() => {
    if (!open) {
      localError = ''
      showPassword = false
      password = ''
      return
    }
    if (mode === 'edit' && entry) {
      kind = entry.kind
      name = entry.name
      username = entry.username ?? ''
      email = entry.email ?? ''
      url = entry.url ?? ''
      note = entry.note ?? ''
    } else {
      kind = 'login'
      name = ''
      username = ''
      email = ''
      url = ''
      note = ''
    }
  })

  function nullIfBlank(v: string): string | null {
    const trimmed = v.trim()
    return trimmed === '' ? null : trimmed
  }

  function handleSubmit() {
    localError = ''

    const trimmedKind = kind.trim()
    const trimmedName = name.trim()

    if (!trimmedKind) {
      localError = 'Kind is required.'
      return
    }
    if (trimmedKind.length > MAX_KIND) {
      localError = `Kind must be at most ${MAX_KIND} characters.`
      return
    }
    if (!trimmedName) {
      localError = 'Name is required.'
      return
    }
    if (trimmedName.length > MAX_NAME) {
      localError = `Name must be at most ${MAX_NAME} characters.`
      return
    }

    if (mode === 'create') {
      oncreate({
        kind: trimmedKind,
        name: trimmedName,
        username: nullIfBlank(username),
        email: nullIfBlank(email),
        url: nullIfBlank(url),
        note: nullIfBlank(note),
        password: nullIfBlank(password),
      })
    } else {
      onedit({
        kind: trimmedKind,
        name: trimmedName,
        username: nullIfBlank(username),
        email: nullIfBlank(email),
        url: nullIfBlank(url),
        note: nullIfBlank(note),
      })
    }
  }

  const title = $derived(mode === 'create' ? 'New entry' : 'Edit entry')
  const displayError = $derived(localError || error)
</script>

<Modal bind:open size="md" {title} onClose={oncancel} closeOnBackdropClick={!busy}>
  <Form id="entry-form" gap={0.875} onSubmit={handleSubmit} novalidate>
    <FormRow columns={2} gap={0.75}>
      <FormField label="Kind" for="entry-kind" required>
        <Select
          id="entry-kind"
          bind:value={kind}
          options={kindOptions}
          placeholder="Select a kind…"
          disabled={busy}
        />
      </FormField>

      <FormField label="Name" for="entry-name" required>
        <Input
          id="entry-name"
          bind:value={name}
          placeholder="example.com"
          disabled={busy}
          maxlength={MAX_NAME}
        />
      </FormField>
    </FormRow>

    <FormRow columns={2} gap={0.75}>
      <FormField label="Username" for="entry-username">
        <Input
          id="entry-username"
          bind:value={username}
          placeholder="Optional"
          autocomplete="off"
          disabled={busy}
        />
      </FormField>

      <FormField label="Email" for="entry-email">
        <Input
          id="entry-email"
          type="email"
          bind:value={email}
          placeholder="Optional"
          autocomplete="off"
          disabled={busy}
        />
      </FormField>
    </FormRow>

    <FormField label="URL" for="entry-url">
      <Input
        id="entry-url"
        bind:value={url}
        placeholder="https://example.com"
        autocomplete="off"
        disabled={busy}
      />
    </FormField>

    <FormField label="Note" for="entry-note">
      <Textarea
        id="entry-note"
        bind:value={note}
        placeholder="Optional notes"
        rows={3}
        disabled={busy}
      />
    </FormField>

    {#if mode === 'create'}
      <div class="password-field">
        <div class="password-head">
          <label for="entry-password" class="password-label">Initial password</label>
          <div class="password-actions">
            <Button
              type="button"
              variant="ghost"
              color="secondary"
              size="sm"
              class="form-icon-btn"
              aria-label="Generate random password"
              title="Generate random password"
              disabled={busy}
              onclick={() => {
                password = generatePassword()
                showPassword = true
              }}
            >
              {#snippet icon()}
                <DicesIcon size={15} />
              {/snippet}
            </Button>
            <Button
              type="button"
              variant="ghost"
              color="secondary"
              size="sm"
              class="form-icon-btn"
              aria-label={showPassword ? 'Hide password' : 'Show password'}
              aria-pressed={showPassword}
              onclick={() => (showPassword = !showPassword)}
            >
              {#snippet icon()}
                {#if showPassword}
                  <EyeOffIcon size={15} />
                {:else}
                  <EyeIcon size={15} />
                {/if}
              {/snippet}
            </Button>
          </div>
        </div>
        <Input
          id="entry-password"
          type={showPassword ? 'text' : 'password'}
          bind:value={password}
          placeholder="Optional. Can be set later"
          autocomplete="new-password"
          disabled={busy}
          class="mono-input"
        />
      </div>
    {:else}
      <p class="pw-note">
        Use "Change password" in the detail panel to update this entry's password.
      </p>
    {/if}

    {#if displayError}
      <Alert variant="danger" description={displayError} />
    {/if}
  </Form>

  {#snippet footer()}
    <DialogActions
      {busy}
      confirmLabel={mode === 'create' ? 'Add entry' : 'Save changes'}
      cancelLabel="Cancel"
      {oncancel}
      submitForm="entry-form"
    />
  {/snippet}
</Modal>

<style>
  .password-field {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
  }

  .password-head {
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .password-label {
    font-size: 0.875rem;
    color: var(--primary-text);
  }

  .password-actions {
    display: flex;
    align-items: center;
    gap: 0.125rem;
  }

  :global(.button.sm.form-icon-btn) {
    width: 1.875rem;
    height: 1.875rem;
    padding: 0;
  }

  :global(input.mono-input) {
    font-family: var(--font-mono);
    font-size: 0.875rem;
    letter-spacing: 0.03em;
  }

  .pw-note {
    margin: 0;
    font-size: 0.8rem;
    color: var(--muted-text);
    font-style: italic;
  }
</style>
