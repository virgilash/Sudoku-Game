<script lang="ts">
  import { createEventDispatcher } from 'svelte';

  export let grid: number[][] = [];
  export let selectedCell: { row: number; col: number } | null = null;

  const dispatch = createEventDispatcher<{ selectCell: { row: number; col: number } }>();

  function selectCell(row: number, col: number) {
    dispatch('selectCell', { row, col });
  }

  function cellClasses(row: number, col: number) {
    const classes: string[] = [];

    if (row % 3 === 0) classes.push('thick-top');
    if (col % 3 === 0) classes.push('thick-left');
    if ((row + 1) % 3 === 0) classes.push('thick-bottom');
    if ((col + 1) % 3 === 0) classes.push('thick-right');

    return classes.join(' ');
  }
</script>

<div class="grid" role="grid" aria-label="Sudoku grid">
  {#each grid as row, rowIndex}
    {#each row as value, colIndex}
      <button
        type="button"
        class:selected={selectedCell?.row === rowIndex && selectedCell?.col === colIndex}
        class={cellClasses(rowIndex, colIndex)}
        role="gridcell"
        aria-label={`Row ${rowIndex + 1} Column ${colIndex + 1}`}
        on:click={() => selectCell(rowIndex, colIndex)}
      >
        {value === 0 ? '' : value}
      </button>
    {/each}
  {/each}
</div>

<style>
  .grid {
    display: grid;
    grid-template-columns: repeat(9, 3rem);
    grid-template-rows: repeat(9, 3rem);
    gap: 0;
  }

  button {
    font-size: 1.25rem;
    border: 1px solid #cbd5e1;
    background: #fff;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    transition: background 0.2s ease;
  }

  button:hover {
    background: #e2e8f0;
  }

  button.selected {
    background: #dbeafe;
    color: #1d4ed8;
  }

  .thick-top {
    border-top-width: 2px;
  }

  .thick-left {
    border-left-width: 2px;
  }

  .thick-right {
    border-right-width: 2px;
  }

  .thick-bottom {
    border-bottom-width: 2px;
  }
</style>
