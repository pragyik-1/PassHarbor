<script lang="ts">
  import {
    Button,
    Card,
    Collapsible,
    FormActions,
    FormField,
    FormRow,
    Input,
    Modal,
    ProgressBar,
    Slider,
    Switch,
    toast,
  } from '@hermitk/bluenite'
  import type { ProgressBarColor } from '@hermitk/bluenite'
  import { CopyIcon, CheckIcon, RefreshCwIcon, ShieldCheckIcon } from 'lucide-svelte'
  import {
    generatePassword,
    calculateEntropy,
    DEFAULT_GENERATOR_OPTIONS,
    type PasswordGeneratorOptions,
  } from '#lib/generator.ts'

  interface Props {
    open: boolean
    onclose?: () => void
  }

  let { open = $bindable(), onclose }: Props = $props()

  let genOpts = $state<PasswordGeneratorOptions>({
    ...DEFAULT_GENERATOR_OPTIONS,
    customCharset: '',
  })

  let showAdvanced = $state(false)
  let copied = $state(false)
  let copiedTimeout: ReturnType<typeof setTimeout> | null = null
  let isSpinning = $state(false)
  let currentPassword = $state('')

  function regenerate() {
    try {
      const opts: PasswordGeneratorOptions = {
        length: genOpts.length,
        lowercase: genOpts.lowercase,
        uppercase: genOpts.uppercase,
        numbers: genOpts.numbers,
        symbols: genOpts.symbols,
        excludeSimilar: genOpts.excludeSimilar,
        excludeAmbiguous: genOpts.excludeAmbiguous,
        customCharset: genOpts.customCharset?.trim() || undefined,
        minLowercase: genOpts.lowercase ? (genOpts.minLowercase ?? 0) : 0,
        minUppercase: genOpts.uppercase ? (genOpts.minUppercase ?? 0) : 0,
        minNumbers: genOpts.numbers ? (genOpts.minNumbers ?? 0) : 0,
        minSymbols: genOpts.symbols ? (genOpts.minSymbols ?? 0) : 0,
      }
      currentPassword = generatePassword(opts)
    } catch {
      currentPassword = ''
    }
  }

  function handleRegenerateClick() {
    isSpinning = true
    regenerate()
    setTimeout(() => {
      isSpinning = false
    }, 300)
  }

  $effect(() => {
    if (open) {
      regenerate()
    }
  })

  const entropyBits = $derived(currentPassword ? calculateEntropy(genOpts) : 0)

  const strength = $derived.by<{
    label: string
    barColor: ProgressBarColor
    cssColor: string
    pct: number
  }>(() => {
    if (!currentPassword || entropyBits < 40) {
      return {
        label: 'Weak',
        barColor: 'danger',
        cssColor: 'var(--danger)',
        pct: Math.min(30, Math.max(10, entropyBits)),
      }
    }
    if (entropyBits < 65) {
      return {
        label: 'Moderate',
        barColor: 'warn',
        cssColor: 'var(--warn)',
        pct: 60,
      }
    }
    if (entropyBits < 90) {
      return {
        label: 'Strong',
        barColor: 'success',
        cssColor: 'var(--success)',
        pct: 85,
      }
    }
    return {
      label: 'Very strong',
      barColor: 'primary',
      cssColor: 'var(--primary)',
      pct: 100,
    }
  })

  async function copyPassword() {
    if (!currentPassword) return
    try {
      await navigator.clipboard.writeText(currentPassword)
      copied = true
      if (copiedTimeout) clearTimeout(copiedTimeout)
      copiedTimeout = setTimeout(() => {
        copied = false
      }, 1800)
      toast.show({
        message: 'Password copied to clipboard',
        variant: 'success',
        duration: 2000,
      })
    } catch {
      toast.show({
        message: 'Failed to copy password',
        variant: 'danger',
      })
    }
  }

  function handleClose() {
    open = false
    onclose?.()
  }

  const presets = [16, 20, 24, 32, 48]
</script>

<Modal bind:open size="md" title="Password generator" onClose={handleClose}>
  <div class="modal-body">
    <Card class="display-card" noPadding>
      <div class="pw-box">
        <span class="pw-text" class:empty={!currentPassword}>
          {currentPassword || 'Select at least one character type'}
        </span>

        <Button
          variant="ghost"
          color="secondary"
          size="sm"
          class="gen-icon-btn"
          aria-label="Generate new password"
          title="Generate new password"
          onclick={handleRegenerateClick}
        >
          {#snippet icon()}
            <span class="icon-wrap" class:spin={isSpinning}>
              <RefreshCwIcon size={16} />
            </span>
          {/snippet}
        </Button>
      </div>

      <ProgressBar
        value={strength.pct}
        max={100}
        color={strength.barColor}
        size="sm"
        aria-label="Password strength: {strength.label}"
      />

      <div class="strength-meta">
        <span class="meta-label">
          <ShieldCheckIcon size={13} />
          <strong style:color={strength.cssColor}>{strength.label}</strong>
        </span>
        <span class="meta-stats">
          {genOpts.length} chars · {entropyBits} bits
        </span>
      </div>
    </Card>

    <section class="section">
      <Slider
        id="length-slider"
        min={8}
        max={64}
        bind:value={genOpts.length}
        label="Password length"
        showValue
        size="sm"
      />

      <div class="presets-row">
        {#each presets as preset (preset)}
          <Button
            type="button"
            variant={genOpts.length === preset ? 'fill' : 'outline'}
            color={genOpts.length === preset ? 'primary' : 'secondary'}
            size="sm"
            onclick={() => {
              genOpts.length = preset
            }}
          >
            {preset}
          </Button>
        {/each}
      </div>
    </section>

    <section class="section">
      <span class="section-title">Character types</span>
      <div class="options-grid">
        <label class="option-card">
          <span class="option-info">
            <span class="option-name">Uppercase</span>
            <span class="option-sample">A–Z</span>
          </span>
          <Switch bind:checked={genOpts.uppercase} size="sm" />
        </label>

        <label class="option-card">
          <span class="option-info">
            <span class="option-name">Lowercase</span>
            <span class="option-sample">a–z</span>
          </span>
          <Switch bind:checked={genOpts.lowercase} size="sm" />
        </label>

        <label class="option-card">
          <span class="option-info">
            <span class="option-name">Numbers</span>
            <span class="option-sample">0–9</span>
          </span>
          <Switch bind:checked={genOpts.numbers} size="sm" />
        </label>

        <label class="option-card">
          <span class="option-info">
            <span class="option-name">Symbols</span>
            <span class="option-sample">! @ # $ % ^</span>
          </span>
          <Switch bind:checked={genOpts.symbols} size="sm" />
        </label>
      </div>
    </section>

    <section class="section">
      <span class="section-title">Exclusions</span>
      <div class="options-list">
        <label class="option-row">
          <span class="option-info">
            <span class="option-name">Exclude similar characters</span>
            <span class="option-sub">i, l, 1, I, o, 0, O</span>
          </span>
          <Switch bind:checked={genOpts.excludeSimilar} size="sm" />
        </label>

        <label class="option-row">
          <span class="option-info">
            <span class="option-name">Exclude ambiguous symbols</span>
            <span class="option-sub">{'{ } [ ] ( ) / \\ \' " ` ~ , ; : . < >'}</span>
          </span>
          <Switch bind:checked={genOpts.excludeAmbiguous} size="sm" />
        </label>
      </div>
    </section>

    <Collapsible
      bind:open={showAdvanced}
      title="Advanced options"
      description="Custom characters and minimum character counts"
    >
      <div class="advanced-body">
        <FormField label="Custom characters to include" for="custom-charset">
          <Input
            id="custom-charset"
            bind:value={genOpts.customCharset}
            placeholder="e.g. _-+= or additional symbols"
          />
        </FormField>

        <FormRow columns={4} gap={0.5}>
          <FormField label="Min lower" for="min-lower">
            <Input
              id="min-lower"
              type="number"
              min="0"
              max={genOpts.length}
              bind:value={genOpts.minLowercase}
              disabled={!genOpts.lowercase}
            />
          </FormField>

          <FormField label="Min upper" for="min-upper">
            <Input
              id="min-upper"
              type="number"
              min="0"
              max={genOpts.length}
              bind:value={genOpts.minUppercase}
              disabled={!genOpts.uppercase}
            />
          </FormField>

          <FormField label="Min numbers" for="min-num">
            <Input
              id="min-num"
              type="number"
              min="0"
              max={genOpts.length}
              bind:value={genOpts.minNumbers}
              disabled={!genOpts.numbers}
            />
          </FormField>

          <FormField label="Min symbols" for="min-sym">
            <Input
              id="min-sym"
              type="number"
              min="0"
              max={genOpts.length}
              bind:value={genOpts.minSymbols}
              disabled={!genOpts.symbols}
            />
          </FormField>
        </FormRow>
      </div>
    </Collapsible>
  </div>

  {#snippet footer()}
    <FormActions align="end" divider={false} class="gen-footer">
      <Button variant="ghost" color="secondary" size="sm" onclick={handleClose}>Close</Button>
      <Button size="sm" disabled={!currentPassword} onclick={copyPassword}>
        {#snippet icon()}
          {#if copied}
            <CheckIcon size={15} />
          {:else}
            <CopyIcon size={15} />
          {/if}
        {/snippet}
        {copied ? 'Copied' : 'Copy password'}
      </Button>
    </FormActions>
  {/snippet}
</Modal>

<style>
  .modal-body {
    display: flex;
    flex-direction: column;
    gap: 1.125rem;
  }

  :global(.display-card > .card-content) {
    padding: 0.875rem 1rem;
    display: flex;
    flex-direction: column;
    gap: 0.625rem;
  }

  .pw-box {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.75rem;
    min-height: 2.25rem;
  }

  .pw-text {
    font-family: var(--font-mono);
    font-size: 1.05rem;
    font-weight: 600;
    letter-spacing: 0.04em;
    color: var(--text);
    word-break: break-all;
    user-select: all;
  }

  .pw-text.empty {
    font-size: 0.875rem;
    font-family: inherit;
    font-style: italic;
    color: var(--danger);
  }

  :global(.button.sm.gen-icon-btn) {
    width: 2rem;
    height: 2rem;
    padding: 0;
    flex-shrink: 0;
  }

  .icon-wrap {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    transition: transform 300ms ease;
  }

  .icon-wrap.spin {
    transform: rotate(180deg);
  }

  .strength-meta {
    display: flex;
    align-items: center;
    justify-content: space-between;
    font-size: 0.75rem;
    color: var(--muted-text);
  }

  .meta-label {
    display: inline-flex;
    align-items: center;
    gap: 0.35rem;
  }

  .meta-stats {
    font-variant-numeric: tabular-nums;
  }

  .section {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
  }

  .section-title {
    font-size: 0.72rem;
    font-weight: 700;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: var(--muted-text);
  }

  .presets-row {
    display: flex;
    flex-wrap: wrap;
    gap: 0.375rem;
  }

  .options-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 0.5rem;
  }

  @media (max-width: 500px) {
    .options-grid {
      grid-template-columns: 1fr;
    }
  }

  .option-card {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.75rem;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--round-sm);
    padding: 0.55rem 0.75rem;
    cursor: pointer;
  }

  .options-list {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
  }

  .option-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.75rem;
    padding: 0.45rem 0.5rem;
    border-radius: var(--round-sm);
    cursor: pointer;
  }

  .option-row:hover {
    background: var(--surface-hover);
  }

  .option-info {
    display: flex;
    flex-direction: column;
    gap: 0.1rem;
    min-width: 0;
  }

  .option-name {
    font-size: 0.8125rem;
    font-weight: 500;
    color: var(--text);
  }

  .option-sample,
  .option-sub {
    font-size: 0.72rem;
    color: var(--muted-text);
  }

  .advanced-body {
    display: flex;
    flex-direction: column;
    gap: 0.875rem;
  }

  :global(.gen-footer) {
    width: 100%;
  }
</style>
