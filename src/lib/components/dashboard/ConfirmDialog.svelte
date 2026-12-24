<script lang="ts">
  import { Alert, Modal } from '@hermitk/bluenite'
  import { TriangleAlertIcon } from 'lucide-svelte'
  import DialogActions from './DialogActions.svelte'

  interface Props {
    open: boolean
    title: string
    message: string
    confirmLabel?: string
    busy?: boolean
    onconfirm: () => void
    oncancel: () => void
  }

  let {
    open = $bindable(),
    title,
    message,
    confirmLabel = 'Delete',
    busy = false,
    onconfirm,
    oncancel,
  }: Props = $props()
</script>

<Modal bind:open size="sm" {title} onClose={oncancel} closeOnBackdropClick={!busy}>
  <Alert variant="danger" description={message}>
    {#snippet icon()}
      <TriangleAlertIcon size={18} />
    {/snippet}
  </Alert>

  {#snippet footer()}
    <DialogActions {busy} danger {confirmLabel} {onconfirm} {oncancel} />
  {/snippet}
</Modal>
