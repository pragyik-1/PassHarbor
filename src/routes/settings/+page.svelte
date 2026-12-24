<script lang="ts">
  import { onMount } from 'svelte'
  import { goto } from '$app/navigation'
  import {
    Badge,
    Button,
    Input,
    Card,
    Modal,
    Switch,
    toast,
    theme,
    toggleTheme,
  } from '@hermitk/bluenite'
  import {
    ArrowLeftIcon,
    PlusIcon,
    TrashIcon,
    ShieldIcon,
    LockIcon,
    TagIcon,
    SparklesIcon,
    RefreshCwIcon,
    FolderIcon,
  } from 'lucide-svelte'
  import { DEFAULT_KINDS, isDefaultKind, kindKey } from '#lib/kinds.ts'
  import {
    lock,
    getSession,
    queryEntries,
    listCustomKinds,
    addCustomKind,
    removeCustomKind,
    resetCustomKinds,
    listVaults,
    setDefaultVault,
    deleteVault,
    enableKeychain,
    disableKeychain,
    keychainAvailable as checkKeychainAvailable,
    isVaultLockedError,
    isInvalidMasterKeyError,
    type KindCount,
    type VaultSummary,
  } from '#lib/api.ts'
  import { timeAgo } from '#lib/time.ts'
  import { markManualLock } from '#lib/utils.svelte.ts'
  import CreateVaultModal from '#lib/components/CreateVaultModal.svelte'
  import DialogActions from '#lib/components/dashboard/DialogActions.svelte'

  let vaultName = $state<string | null>(null)
  let savedCustomKinds = $state<string[]>([])
  let kindCounts = $state<KindCount[]>([])
  let newKindInput = $state('')
  let inputError = $state('')
  let lockBusy = $state(false)

  let vaults = $state<VaultSummary[]>([])
  let defaultBusyId = $state<string | null>(null)
  let createVaultOpen = $state(false)
  let deleteVaultTarget = $state<VaultSummary | null>(null)
  let deleteVaultOpen = $state(false)
  let deleteVaultPassphrase = $state('')
  let deleteVaultError = $state('')
  let deleteVaultBusy = $state(false)

  let activeVaultId = $state<string | null>(null)
  let keychainSupported = $state(false)
  let keychainBusy = $state(false)
  let enableKeychainOpen = $state(false)
  let disableKeychainOpen = $state(false)
  let keychainPassphrase = $state('')
  let keychainError = $state('')

  const customKinds = $derived(savedCustomKinds)
  const usageByKind = $derived(
    new Map(kindCounts.map(({ kind, count }) => [kind.toLowerCase(), count])),
  )
  const activeVault = $derived(vaults.find((v) => v.id === activeVaultId) ?? null)
  const keychainEnabled = $derived(activeVault?.keychain_enabled ?? false)

  onMount(async () => {
    try {
      const session = await getSession()
      if (!session.unlocked) {
        void goto('/', { replace: true })
        return
      }
      vaultName = session.vault_name
      activeVaultId = session.vault_id ?? null
      const [kinds, res, vaultList] = await Promise.all([
        listCustomKinds(),
        queryEntries({}),
        listVaults(),
      ])
      savedCustomKinds = kinds
      kindCounts = res.kinds
      vaults = vaultList
      try {
        keychainSupported = await checkKeychainAvailable()
      } catch {
        // A failed probe means the keychain cannot be used on this system.
        keychainSupported = false
      }
    } catch (err) {
      if (isVaultLockedError(err)) {
        void goto('/', { replace: true })
        return
      }
      toast.show({
        message: `Failed to load settings: ${err instanceof Error ? err.message : String(err)}`,
        variant: 'danger',
      })
    }
  })

  function kindUsage(kindName: string): number {
    return usageByKind.get(kindName.toLowerCase()) ?? 0
  }

  function kindInUseText(kindName: string): string {
    const count = kindUsage(kindName)
    return count > 0
      ? `In use by ${count} ${count === 1 ? 'entry' : 'entries'}. Change or delete the ${count === 1 ? 'entry' : 'entries'} first to remove`
      : `Remove ${count}`
  }

  async function handleAddKind(e?: SubmitEvent) {
    if (e) e.preventDefault()
    inputError = ''
    const trimmed = newKindInput.trim()
    if (!trimmed) return
    if (trimmed.length > 64) {
      inputError = 'Kind name cannot exceed 64 characters'
      return
    }
    if (isDefaultKind(trimmed)) {
      inputError = `"${trimmed}" is already a built-in kind`
      return
    }
    if (savedCustomKinds.some((existing) => kindKey(existing) === kindKey(trimmed))) {
      inputError = `"${trimmed}" already exists`
      return
    }
    try {
      await addCustomKind(trimmed)
      toast.show({
        message: `Added "${trimmed}" kind`,
        variant: 'success',
      })
      newKindInput = ''
      savedCustomKinds = await listCustomKinds()
    } catch (err) {
      inputError = err instanceof Error ? err.message : String(err)
    }
  }

  async function handleRemoveKind(k: string) {
    const usageCount = kindUsage(k)
    if (usageCount > 0) {
      const entryText = usageCount === 1 ? '1 entry is' : `${usageCount} entries are`
      toast.show({
        message: `Cannot remove "${k}"`,
        description: `${entryText} currently using this kind. Change or delete those entries first to remove it.`,
        variant: 'danger',
      })
      return
    }

    try {
      await removeCustomKind(k)
      savedCustomKinds = await listCustomKinds()
      toast.show({ message: `Removed "${k}" kind`, variant: 'info' })
    } catch (err) {
      toast.show({
        message: `Failed to remove kind: ${err instanceof Error ? err.message : String(err)}`,
        variant: 'danger',
      })
    }
  }

  async function handleResetKinds() {
    const inUse = customKinds.filter((k) => kindUsage(k) > 0)
    if (inUse.length > 0) {
      toast.show({
        message: 'Cannot reset kinds',
        description: `The following custom kinds are in use by vault entries: ${inUse.join(', ')}. Change or delete those entries first.`,
        variant: 'danger',
      })
      return
    }

    try {
      await resetCustomKinds()
      savedCustomKinds = await listCustomKinds()
      toast.show({ message: 'Reset to default kinds', variant: 'info' })
    } catch (err) {
      toast.show({
        message: `Failed to reset kinds: ${err instanceof Error ? err.message : String(err)}`,
        variant: 'danger',
      })
    }
  }

  async function handleLock() {
    if (lockBusy) return
    lockBusy = true
    try {
      await lock()
      markManualLock()
      await goto('/')
    } catch (err) {
      toast.show({
        message: `Failed to lock vault: ${err instanceof Error ? err.message : String(err)}`,
        variant: 'danger',
      })
    } finally {
      lockBusy = false
    }
  }

  async function handleSetDefaultVault(vaultId: string, name: string) {
    if (defaultBusyId) return
    defaultBusyId = vaultId
    try {
      await setDefaultVault(vaultId)
      vaults = await listVaults()
      toast.show({
        message: `"${name}" set as default vault`,
        variant: 'success',
      })
    } catch (err) {
      toast.show({
        message: `Failed to set default vault: ${err instanceof Error ? err.message : String(err)}`,
        variant: 'danger',
      })
    } finally {
      defaultBusyId = null
    }
  }

  async function handleVaultCreated(created: VaultSummary) {
    try {
      vaults = await listVaults()
      toast.show({
        message: `Created vault "${created.name}"`,
        variant: 'success',
      })
    } catch (err) {
      toast.show({
        message: `Failed to refresh vault list: ${err instanceof Error ? err.message : String(err)}`,
        variant: 'danger',
      })
    }
  }

  function openDeleteVault(vault: VaultSummary) {
    if (deleteVaultBusy) return
    deleteVaultTarget = vault
    deleteVaultPassphrase = ''
    deleteVaultError = ''
    deleteVaultOpen = true
  }

  function closeDeleteVault() {
    if (deleteVaultBusy) return
    deleteVaultOpen = false
    deleteVaultTarget = null
    deleteVaultPassphrase = ''
    deleteVaultError = ''
  }

  async function handleDeleteVault(event: SubmitEvent) {
    event.preventDefault()
    if (deleteVaultBusy || !deleteVaultTarget) return
    if (deleteVaultPassphrase.length === 0) {
      deleteVaultError = "Enter this vault's master passphrase."
      return
    }

    const target = deleteVaultTarget
    const wasActive =
      activeVaultId !== null ? target.id === activeVaultId : target.name === vaultName

    deleteVaultBusy = true
    deleteVaultError = ''
    try {
      await deleteVault(target.id, deleteVaultPassphrase)
      deleteVaultPassphrase = ''
      deleteVaultOpen = false
      deleteVaultTarget = null
      toast.show({
        message: `Deleted vault "${target.name}"`,
        variant: 'success',
      })
      if (wasActive) {
        await goto('/', { replace: true })
        return
      }
      try {
        vaults = await listVaults()
      } catch (err) {
        toast.show({
          message: `Vault deleted, but the vault list could not be refreshed: ${err instanceof Error ? err.message : String(err)}`,
          variant: 'info',
        })
      }
    } catch (err) {
      if (isVaultLockedError(err)) {
        void goto('/', { replace: true })
        return
      }
      deleteVaultError = isInvalidMasterKeyError(err)
        ? 'Incorrect passphrase. Please try again.'
        : err instanceof Error
          ? err.message
          : String(err)
    } finally {
      deleteVaultBusy = false
    }
  }

  async function refreshVaultsAfterKeychain(action: string) {
    try {
      vaults = await listVaults()
    } catch (err) {
      toast.show({
        message: `${action}, but the vault list could not be refreshed: ${err instanceof Error ? err.message : String(err)}`,
        variant: 'info',
      })
    }
  }

  function handleKeychainClick(event: MouseEvent) {
    // The switch mirrors saved state; confirmation happens in a modal, so cancel
    // the native toggle instead of letting the input and vault state diverge.
    event.preventDefault()
    if (keychainBusy) return
    if (keychainEnabled) {
      disableKeychainOpen = true
    } else {
      keychainPassphrase = ''
      keychainError = ''
      enableKeychainOpen = true
    }
  }

  function closeEnableKeychain() {
    if (keychainBusy) return
    enableKeychainOpen = false
    keychainPassphrase = ''
    keychainError = ''
  }

  async function handleEnableKeychain(event: SubmitEvent) {
    event.preventDefault()
    if (keychainBusy) return
    if (keychainPassphrase.length === 0) {
      keychainError = 'Enter your master passphrase.'
      return
    }

    keychainBusy = true
    keychainError = ''
    try {
      await enableKeychain(keychainPassphrase)
      keychainPassphrase = ''
      enableKeychainOpen = false
      if (activeVaultId) {
        vaults = vaults.map((v) => (v.id === activeVaultId ? { ...v, keychain_enabled: true } : v))
      }
      toast.show({ message: 'Keychain unlock enabled', variant: 'success' })
      await refreshVaultsAfterKeychain('Keychain unlock enabled')
    } catch (err) {
      if (isVaultLockedError(err)) {
        void goto('/', { replace: true })
        return
      }
      keychainError = isInvalidMasterKeyError(err)
        ? 'Incorrect passphrase. Please try again.'
        : err instanceof Error
          ? err.message
          : String(err)
    } finally {
      keychainBusy = false
    }
  }

  function closeDisableKeychain() {
    if (keychainBusy) return
    disableKeychainOpen = false
  }

  async function handleDisableKeychain() {
    if (keychainBusy) return
    keychainBusy = true
    try {
      await disableKeychain()
      disableKeychainOpen = false
      if (activeVaultId) {
        vaults = vaults.map((v) => (v.id === activeVaultId ? { ...v, keychain_enabled: false } : v))
      }
      toast.show({ message: 'Keychain unlock disabled', variant: 'success' })
      await refreshVaultsAfterKeychain('Keychain unlock disabled')
    } catch (err) {
      if (isVaultLockedError(err)) {
        void goto('/', { replace: true })
        return
      }
      toast.show({
        message: `Failed to disable keychain unlock: ${err instanceof Error ? err.message : String(err)}`,
        variant: 'danger',
      })
    } finally {
      keychainBusy = false
    }
  }
</script>

<svelte:head>
  <title>Settings — PassHarbor</title>
</svelte:head>

<div class="settings-page">
  <div class="settings-container">
    <!-- Top Header -->
    <header class="settings-header">
      <Button
        variant="ghost"
        color="secondary"
        size="sm"
        class="back-btn"
        onclick={() => goto('/dashboard')}
      >
        {#snippet icon()}
          <ArrowLeftIcon size={16} />
        {/snippet}
        Back to Vault
      </Button>

      <div class="title-group">
        <h1 class="page-title">Settings</h1>
        <p class="page-desc">Manage vault preferences, custom kinds, and appearance</p>
      </div>
    </header>

    <div class="sections">
      <!-- Section: Kinds Definition -->
      <section class="section">
        <div class="section-header">
          <div class="section-icon">
            <TagIcon size={18} />
          </div>
          <div>
            <h2 class="section-title">Entry Kinds</h2>
            <p class="section-desc">
              Custom kinds allow you to categorize passwords and credentials. They appear in the
              kind selector when creating entries.
            </p>
          </div>
        </div>

        <Card class="settings-card">
          <!-- Add Kind Form -->
          <form class="add-kind-form" onsubmit={handleAddKind}>
            <div class="input-wrapper">
              <Input
                bind:value={newKindInput}
                placeholder="New kind name (e.g. Server, API Key, Banking)…"
                error={inputError}
                maxlength={64}
              />
            </div>
            <Button size="md" type="submit" disabled={!newKindInput.trim()}>
              {#snippet icon()}
                <PlusIcon size={16} />
              {/snippet}
              Add Kind
            </Button>
          </form>

          <!-- Kinds List -->
          <div class="kinds-display">
            <div class="kinds-group">
              <span class="group-label">Built-in Kinds</span>
              <div class="tags-cloud">
                {#each DEFAULT_KINDS as kind (kind)}
                  {@const usage = kindUsage(kind)}
                  <div class="kind-tag builtin">
                    <span class="tag-name">{kind}</span>
                    <Badge variant="neutral" size="sm">built-in</Badge>
                    {#if usage > 0}
                      <Badge
                        variant="neutral"
                        size="sm"
                        title="{usage} {usage === 1 ? 'entry' : 'entries'} in use"
                      >
                        {usage} in use
                      </Badge>
                    {/if}
                  </div>
                {/each}
              </div>
            </div>

            <div class="kinds-group">
              <div class="custom-header">
                <span class="group-label">
                  Custom Kinds ({customKinds.length})
                </span>
                {#if customKinds.length > 0}
                  <Button
                    variant="ghost"
                    color="secondary"
                    size="sm"
                    class="reset-btn"
                    onclick={handleResetKinds}
                  >
                    {#snippet icon()}
                      <RefreshCwIcon size={13} />
                    {/snippet}
                    Reset
                  </Button>
                {/if}
              </div>

              {#if customKinds.length === 0}
                <p class="no-custom-text">
                  No custom kinds added yet. Create one above to classify your vault items.
                </p>
              {:else}
                <div class="tags-cloud">
                  {#each customKinds as kind (kind)}
                    {@const usage = kindUsage(kind)}
                    <div class="kind-tag custom" class:in-use={usage > 0}>
                      <span class="tag-name">{kind}</span>
                      {#if usage > 0}
                        <Badge
                          variant="primary"
                          size="sm"
                          title="{usage} {usage === 1 ? 'entry' : 'entries'} in use"
                        >
                          {usage} in use
                        </Badge>
                      {/if}
                      <button
                        type="button"
                        class="delete-tag-btn"
                        class:blocked={usage > 0}
                        aria-label={usage > 0
                          ? `Cannot remove ${kind} (${usage} in use)`
                          : `Remove ${kind} kind`}
                        title={kindInUseText(kind)}
                        onclick={() => handleRemoveKind(kind)}
                      >
                        <TrashIcon size={12} />
                      </button>
                    </div>
                  {/each}
                </div>
              {/if}
            </div>
          </div>
        </Card>
      </section>

      <!-- Section: Appearance -->
      <section class="section">
        <div class="section-header">
          <div class="section-icon">
            <SparklesIcon size={18} />
          </div>
          <div>
            <h2 class="section-title">Appearance</h2>
            <p class="section-desc">Customize the interface visual theme</p>
          </div>
        </div>

        <Card class="settings-card">
          <div class="setting-row">
            <div>
              <div class="setting-label">Dark theme</div>
              <div class="setting-sub">
                {theme.value === 'dark' ? 'Dark theme is active' : 'Light theme is active'}
              </div>
            </div>
            <Switch
              checked={theme.value === 'dark'}
              onchange={toggleTheme}
              aria-label="Toggle dark theme"
            />
          </div>
        </Card>
      </section>

      <!-- Section: Vaults -->
      <section class="section">
        <div class="section-header">
          <div class="section-icon">
            <FolderIcon size={18} />
          </div>
          <div>
            <h2 class="section-title">Vaults</h2>
            <p class="section-desc">
              Manage your vaults and designate which vault opens by default
            </p>
          </div>
        </div>

        <Card class="settings-card">
          <div class="vaults-list">
            {#each vaults as v (v.id)}
              {@const isActive =
                activeVaultId !== null ? activeVaultId === v.id : vaultName === v.name}
              <div class="vault-row">
                <div class="vault-meta-col">
                  <div class="vault-row-header">
                    <span class="vault-row-name">{v.name}</span>
                    {#if isActive}
                      <Badge variant="success" size="sm">Active</Badge>
                    {/if}
                    {#if v.is_default}
                      <Badge variant="primary" size="sm">Default</Badge>
                    {/if}
                  </div>
                  <div class="vault-row-sub">
                    Created {timeAgo(v.created_at)}
                  </div>
                </div>

                <div class="vault-row-actions">
                  {#if !v.is_default}
                    <Button
                      variant="outline"
                      color="secondary"
                      size="sm"
                      loading={defaultBusyId === v.id}
                      onclick={() => handleSetDefaultVault(v.id, v.name)}
                    >
                      Set as default
                    </Button>
                  {/if}
                  <Button
                    variant="outline"
                    color="danger"
                    size="sm"
                    disabled={deleteVaultBusy}
                    aria-label="Delete {v.name} vault"
                    onclick={() => openDeleteVault(v)}
                  >
                    {#snippet icon()}
                      <TrashIcon size={14} />
                    {/snippet}
                    Delete
                  </Button>
                </div>
              </div>
            {/each}
          </div>

          <div class="vault-footer-action">
            <Button
              variant="outline"
              color="secondary"
              size="sm"
              onclick={() => (createVaultOpen = true)}
            >
              {#snippet icon()}
                <PlusIcon size={15} />
              {/snippet}
              New Vault
            </Button>
          </div>
        </Card>
      </section>

      <!-- Section: Vault & Security -->
      <section class="section">
        <div class="section-header">
          <div class="section-icon">
            <ShieldIcon size={18} />
          </div>
          <div>
            <h2 class="section-title">Vault & Security</h2>
            <p class="section-desc">Session state and database encryption details</p>
          </div>
        </div>

        <Card class="settings-card">
          <div class="setting-row">
            <div>
              <div class="setting-label">Active Vault</div>
              <div class="setting-sub mono-val">
                {vaultName ?? 'Unknown'}
              </div>
            </div>
            <Button
              variant="outline"
              color="danger"
              size="sm"
              loading={lockBusy}
              onclick={handleLock}
            >
              {#snippet icon()}
                <LockIcon size={15} />
              {/snippet}
              Lock Vault
            </Button>
          </div>

          <div class="setting-divider"></div>

          <div class="setting-row">
            <div>
              <div class="setting-label">Unlock with system keychain</div>
              <div class="setting-sub">
                {#if !keychainSupported}
                  The system keychain is unavailable on this system.
                {:else if keychainEnabled}
                  This vault can be unlocked without typing its master passphrase. Anyone with
                  access to your unlocked OS account may be able to unlock it.
                {:else}
                  Save this vault's encryption key in the OS keychain so you can unlock it without
                  typing the master passphrase.
                {/if}
              </div>
            </div>
            <Switch
              checked={keychainEnabled}
              disabled={!keychainSupported || keychainBusy || activeVault === null}
              onclick={handleKeychainClick}
              aria-label="Unlock with system keychain"
            />
          </div>
        </Card>
      </section>
    </div>
  </div>
</div>

<CreateVaultModal bind:open={createVaultOpen} onCreated={handleVaultCreated} />

<Modal
  bind:open={deleteVaultOpen}
  title={deleteVaultTarget ? `Delete "${deleteVaultTarget.name}" vault` : 'Delete vault'}
  size="sm"
  onClose={closeDeleteVault}
  closeOnBackdropClick={!deleteVaultBusy}
>
  <form id="delete-vault-form" class="fields" onsubmit={handleDeleteVault}>
    <p class="modal-copy">
      {#if deleteVaultTarget && (activeVaultId !== null ? deleteVaultTarget.id === activeVaultId : deleteVaultTarget.name === vaultName)}
        This is the currently active vault. Deleting it will permanently remove its encrypted
        database and close your session. This cannot be undone.
      {:else}
        This will permanently remove this vault's encrypted database and all of its entries. This
        cannot be undone.
      {/if}
      Enter its master passphrase to confirm.
    </p>
    <Input
      type="password"
      label="Master passphrase"
      placeholder="Enter vault passphrase"
      bind:value={deleteVaultPassphrase}
      disabled={deleteVaultBusy}
      error={deleteVaultError || undefined}
    />
  </form>

  {#snippet footer()}
    <DialogActions
      confirmLabel="Delete Vault"
      submitForm="delete-vault-form"
      busy={deleteVaultBusy}
      danger
      confirmDisabled={deleteVaultPassphrase.length === 0}
      oncancel={closeDeleteVault}
    />
  {/snippet}
</Modal>

<Modal
  bind:open={enableKeychainOpen}
  title="Enable keychain unlock"
  size="sm"
  onClose={closeEnableKeychain}
  closeOnBackdropClick={!keychainBusy}
>
  <form id="enable-keychain-form" class="fields" onsubmit={handleEnableKeychain}>
    <p class="modal-copy">
      Enter your master passphrase to confirm. PassHarbor will store this vault's encryption key in
      the OS keychain. Anyone with access to your unlocked OS account may be able to unlock this
      vault.
    </p>
    <Input
      type="password"
      label="Master passphrase"
      placeholder="Enter your master passphrase"
      bind:value={keychainPassphrase}
      disabled={keychainBusy}
      error={keychainError || undefined}
    />
  </form>

  {#snippet footer()}
    <DialogActions
      confirmLabel="Enable"
      submitForm="enable-keychain-form"
      busy={keychainBusy}
      confirmDisabled={keychainPassphrase.length === 0}
      oncancel={closeEnableKeychain}
    />
  {/snippet}
</Modal>

<Modal
  bind:open={disableKeychainOpen}
  title="Disable keychain unlock"
  size="sm"
  onClose={closeDisableKeychain}
  closeOnBackdropClick={!keychainBusy}
>
  <p class="modal-copy">
    PassHarbor will remove this vault's encryption key from the OS keychain. You will need to enter
    your master passphrase to unlock this vault again.
  </p>

  {#snippet footer()}
    <DialogActions
      confirmLabel="Disable"
      busy={keychainBusy}
      danger
      onconfirm={handleDisableKeychain}
      oncancel={closeDisableKeychain}
    />
  {/snippet}
</Modal>

<style>
  .settings-page {
    min-height: 100dvh;
    background: var(--bg);
    color: var(--text);
    padding: 2rem 1.5rem 4rem;
    overflow-y: auto;
  }

  .settings-container {
    max-width: 680px;
    margin: 0 auto;
    display: flex;
    flex-direction: column;
    gap: 2rem;
  }

  /* Header */
  .settings-header {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    align-items: flex-start;
  }

  .title-group {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
  }

  .page-title {
    margin: 0;
    font-size: 1.625rem;
    font-weight: 700;
    letter-spacing: -0.02em;
    color: var(--text);
  }

  .page-desc {
    margin: 0;
    font-size: 0.875rem;
    color: var(--secondary-text);
  }

  /* Sections */
  .sections {
    display: flex;
    flex-direction: column;
    gap: 2rem;
  }

  .section {
    display: flex;
    flex-direction: column;
    gap: 0.875rem;
  }

  .section-header {
    display: flex;
    align-items: flex-start;
    gap: 0.75rem;
  }

  .section-icon {
    display: grid;
    place-items: center;
    width: 2rem;
    height: 2rem;
    border-radius: var(--round-md);
    background: color-mix(in srgb, var(--primary) 12%, transparent);
    color: var(--primary);
    flex-shrink: 0;
    margin-top: 0.1rem;
  }

  .section-title {
    margin: 0 0 0.2rem;
    font-size: 1.05rem;
    font-weight: 650;
    color: var(--text);
  }

  .section-desc {
    margin: 0;
    font-size: 0.8125rem;
    color: var(--muted-text);
    line-height: 1.4;
  }

  :global(.settings-card) {
    padding: 1.25rem 1.5rem !important;
    background: var(--surface) !important;
    border: 1px solid var(--border) !important;
    border-radius: var(--round-lg) !important;
  }

  /* Add Kind Form */
  .add-kind-form {
    display: flex;
    gap: 0.75rem;
    align-items: flex-start;
    margin-bottom: 1.5rem;
  }

  .input-wrapper {
    flex: 1;
    min-width: 0;
  }

  /* Kinds Display */
  .kinds-display {
    display: flex;
    flex-direction: column;
    gap: 1.25rem;
  }

  .kinds-group {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
  }

  .custom-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .group-label {
    font-size: 0.75rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    color: var(--muted-text);
  }

  .tags-cloud {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
  }

  .kind-tag {
    display: inline-flex;
    align-items: center;
    gap: 0.45rem;
    padding: 0.3rem 0.65rem;
    border-radius: var(--round-md);
    font-size: 0.8125rem;
    font-weight: 500;
  }

  .kind-tag.builtin {
    background: var(--surface-hover);
    color: var(--secondary-text);
    border: 1px solid var(--border);
  }

  .kind-tag.custom {
    background: color-mix(in srgb, var(--primary) 10%, transparent);
    color: var(--text);
    border: 1px solid color-mix(in srgb, var(--primary) 25%, transparent);
  }

  .tag-name {
    font-family: ui-monospace, 'Cascadia Code', 'Fira Mono', monospace;
    font-size: 0.8rem;
  }

  .delete-tag-btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    background: none;
    border: none;
    padding: 0.15rem;
    margin: -0.15rem;
    border-radius: var(--round-sm);
    color: var(--muted-text);
    cursor: pointer;
    transition:
      color 120ms ease,
      background 120ms ease;
  }

  .delete-tag-btn:hover {
    color: var(--danger);
    background: color-mix(in srgb, var(--danger) 12%, transparent);
  }

  .delete-tag-btn.blocked {
    opacity: 0.6;
    cursor: not-allowed;
  }

  .no-custom-text {
    margin: 0;
    font-size: 0.8125rem;
    color: var(--muted-text);
    font-style: italic;
  }

  /* Setting Rows */
  .setting-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
  }

  .setting-label {
    font-size: 0.9375rem;
    font-weight: 600;
    color: var(--text);
  }

  .setting-sub {
    font-size: 0.8125rem;
    color: var(--secondary-text);
    margin-top: 0.15rem;
  }

  .mono-val {
    font-family: ui-monospace, 'Cascadia Code', 'Fira Mono', monospace;
    font-size: 0.85rem;
  }

  .setting-divider {
    height: 1px;
    margin: 1rem 0;
    background: var(--border);
  }

  .fields {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }

  .modal-copy {
    margin: 0;
    font-size: 0.8125rem;
    color: var(--secondary-text);
    line-height: 1.55;
  }

  /* Vaults Section */
  .vaults-list {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }

  .vault-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    padding: 0.75rem 1rem;
    border-radius: var(--round-md);
    background: var(--surface-hover);
    border: 1px solid var(--border);
  }

  .vault-meta-col {
    display: flex;
    flex-direction: column;
    gap: 0.2rem;
  }

  .vault-row-header {
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }

  .vault-row-name {
    font-weight: 600;
    font-size: 0.9375rem;
    color: var(--text);
  }

  .vault-row-sub {
    font-size: 0.75rem;
    color: var(--muted-text);
  }

  .vault-row-actions {
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }

  .vault-footer-action {
    margin-top: 1rem;
    display: flex;
    justify-content: flex-start;
  }
</style>
