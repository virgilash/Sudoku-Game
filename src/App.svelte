<script lang="ts">
  import SudokuGrid from './lib/components/SudokuGrid.svelte';
  import ControlPanel from './lib/components/ControlPanel.svelte';

  type CellPosition = { row: number; col: number };

  let selectedCell: CellPosition | null = null;

  const initialPuzzle: number[][] = [
    [0, 0, 0, 2, 6, 0, 7, 0, 1],
    [6, 8, 0, 0, 7, 0, 0, 9, 0],
    [1, 9, 0, 0, 0, 4, 5, 0, 0],
    [8, 2, 0, 1, 0, 0, 0, 4, 0],
    [0, 0, 4, 6, 0, 2, 9, 0, 0],
    [0, 5, 0, 0, 0, 3, 0, 2, 8],
    [0, 0, 9, 3, 0, 0, 0, 7, 4],
    [0, 4, 0, 0, 5, 0, 0, 3, 6],
    [7, 0, 3, 0, 1, 8, 0, 0, 0]
  ];

  function clonePuzzle(puzzle: number[][]) {
    return puzzle.map((row) => [...row]);
  }

  let grid: number[][] = clonePuzzle(initialPuzzle);

  function handleCellSelect(event: CustomEvent<CellPosition>) {
    selectedCell = event.detail;
  }

  function handleNumberInput(event: CustomEvent<number>) {
    if (!selectedCell) return;

    const value = event.detail;
    const { row, col } = selectedCell;

    grid = grid.map((rowValues, rIndex) =>
      rowValues.map((cell, cIndex) => (rIndex === row && cIndex === col ? value : cell))
    );
  }

  function resetPuzzle() {
    grid = clonePuzzle(initialPuzzle);
    selectedCell = null;
  }
</script>

<main>
  <h1>Sudoku</h1>
  <SudokuGrid {grid} {selectedCell} on:selectCell={handleCellSelect} />
  <ControlPanel on:numberInput={handleNumberInput} on:reset={resetPuzzle} />
</main>

<style>
  main {
    display: grid;
    gap: 1.5rem;
    justify-items: center;
    padding: 2rem;
  }

  h1 {
    margin: 0;
    font-size: 2.5rem;
    letter-spacing: 0.1em;
  }
</style>
