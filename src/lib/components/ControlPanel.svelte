<script lang="ts">
  import { createEventDispatcher } from 'svelte';

  const dispatch = createEventDispatcher<{ numberInput: number; reset: void }>();
  const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9];

  function emitNumber(value: number) {
    dispatch('numberInput', value);
  }

  function reset() {
    dispatch('reset');
  }
</script>

<div class="panel">
  <div class="numbers" role="group" aria-label="Number input">
    {#each numbers as n}
      <button type="button" on:click={() => emitNumber(n)}>{n}</button>
    {/each}
  </div>
  <button type="button" class="reset" on:click={reset}>Reset</button>
</div>

<style>
  .panel {
    display: grid;
    gap: 1rem;
    justify-items: center;
  }

  .numbers {
    display: grid;
    grid-template-columns: repeat(3, 3rem);
    gap: 0.5rem;
  }

  button {
    font-size: 1.1rem;
    padding: 0.4rem;
    border-radius: 0.25rem;
    border: 1px solid #cbd5e1;
    background: #fff;
    cursor: pointer;
    transition: background 0.2s ease;
  }

  button:hover {
    background: #e2e8f0;
  }

  .reset {
    background: #ef4444;
    color: #fff;
    padding-inline: 1.5rem;
  }

  .reset:hover {
    background: #dc2626;
  }
</style>
