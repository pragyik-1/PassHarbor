<script lang="ts">
  import { Alert, Button, Form, FormField, Input, Modal } from '@hermitk/bluenite'
  import { EyeIcon, EyeOffIcon, DicesIcon } from 'lucide-svelte'
  import DialogActions from './DialogActions.svelte'
  import { generatePassword } from '#lib/generator.ts'

  interface Props {
    open: boolean
    entryName: string
    busy?: boolean
    error?: string
    onsubmit: (password: string) => void
    oncancel: () => void
  }

  let {
    open = $bindable(),
    entryName,
    busy = false,
    error = '',
    onsubmit,
    oncancel,
  }: Props = $props()

  let password = $state('')
  let confirm = $state('')
  let showPassword = $state(false)
  let localError = $state('')

  $effect(() => {
    if (!open) {
      password = ''
      confirm = ''
      showPassword = false
      localError = ''
    }
  })

  function handleGeneratePassword() {
    const generated = generatePassword()
    password = generated
    confirm = generated
    showPassword = true
    localError = ''
  }

  function handleSubmit() {
    localError = ''

    if (!password) {
      localError = 'Password must not be empty.'
      return
    }
    if (password !== confirm) {
      localError = 'Passwords do not match.'
      return
    }
    onsubmit(password)
  }

  const displayError = $derived(localError || error)
</script>

<Modal bind:open size="sm" title="Change password" onClose={oncancel} closeOnBackdropClick={!busy}>
  <p class="subtitle">
    Setting a new password for <strong>{entryName}</strong>. The previous password will remain in
    history.
  </p>

  <Form id="pw-form" gap={0.875} onSubmit={handleSubmit}>
    <div class="password-field">
      <div class="password-head">
        <label for="new-password" class="password-label">New password</label>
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
            onclick={handleGeneratePassword}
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
        id="new-password"
        type={showPassword ? 'text' : 'password'}
        bind:value={password}
        placeholder="Enter new password"
        autocomplete="new-password"
        disabled={busy}
        class="mono-input"
      />
    </div>

    <FormField label="Confirm password" for="confirm-password">
      <Input
        id="confirm-password"
        type={showPassword ? 'text' : 'password'}
        bind:value={confirm}
        placeholder="Confirm new password"
        autocomplete="new-password"
        disabled={busy}
        class="mono-input"
      />
    </FormField>

    {#if displayError}
      <Alert variant="danger" description={displayError} />
    {/if}
  </Form>

  {#snippet footer()}
    <DialogActions {busy} confirmLabel="Set password" submitForm="pw-form" {oncancel} />
  {/snippet}
</Modal>

<style>
  .subtitle {
    margin: 0 0 1rem;
    font-size: 0.8125rem;
    color: var(--secondary-text);
    line-height: 1.5;
  }

  .subtitle strong {
    color: var(--text);
    font-weight: 600;
  }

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
</style>
