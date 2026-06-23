<script lang="ts">
  import type { ClassNameValue } from 'tailwind-merge';

  import Button from '$lib/holocene/button.svelte';
  import { translate } from '$lib/i18n/translate';

  interface Props {
    value: string;
    class?: ClassNameValue;
    onGenerate?: (value: string) => void;
  }

  let {
    value = $bindable(),
    class: className = '',
    onGenerate,
  }: Props = $props();

  const generate = () => {
    value = crypto.randomUUID();
    onGenerate?.(value);
  };
</script>

<Button
  class={className}
  variant="secondary"
  leadingIcon="retry"
  on:click={generate}>{translate('common.random-uuid')}</Button
>
