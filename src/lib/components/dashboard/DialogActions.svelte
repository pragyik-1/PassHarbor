<script lang="ts">
  import { Button, FormActions } from '@hermitk/bluenite'

  interface Props {
    confirmLabel: string
    oncancel: () => void
    onconfirm?: () => void
    submitForm?: string
    busy?: boolean
    danger?: boolean
    confirmDisabled?: boolean
    cancelLabel?: string
  }

  let {
    confirmLabel,
    oncancel,
    onconfirm,
    submitForm,
    busy = false,
    danger = false,
    confirmDisabled = false,
    cancelLabel = 'Cancel',
  }: Props = $props()
</script>

<FormActions align="end" divider={false} class="dialog-actions">
  <Button variant="ghost" color="secondary" size="sm" disabled={busy} onclick={oncancel}>
    {cancelLabel}
  </Button>
  <Button
    type={submitForm ? 'submit' : 'button'}
    form={submitForm}
    size="sm"
    loading={busy}
    disabled={busy || confirmDisabled}
    variant={danger ? 'outline' : undefined}
    color={danger ? 'danger' : undefined}
    onclick={onconfirm}
  >
    {confirmLabel}
  </Button>
</FormActions>

<style>
  :global(.dialog-actions) {
    width: 100%;
  }
</style>
