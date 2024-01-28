<script>
  import Counter from './Counter.svelte';

  const saved = JSON.parse(localStorage.getItem('tallies') ?? 'null');
  let tallies = $state(
    saved ?? [
      { label: 'Coffee', value: 1, goal: 3 },
      { label: 'Glasses of water', value: 4, goal: 8 },
    ],
  );
  let label = $state('');
  let total = $derived(tallies.reduce((sum, tally) => sum + tally.value, 0));

  $effect(() => {
    localStorage.setItem('tallies', JSON.stringify(tallies));
  });

  function add(event) {
    event.preventDefault();
    if (!label.trim()) return;
    tallies.push({ label: label.trim(), value: 0, goal: null });
    label = '';
  }
</script>

<main>
  <h1>Tally <span id="total">{total}</span></h1>
  <ul>
    {#each tallies as tally, i (tally)}
      <Counter
        label={tally.label}
        goal={tally.goal}
        bind:value={tally.value}
        onremove={() => tallies.splice(i, 1)}
      />
    {/each}
  </ul>
  <form onsubmit={add}>
    <input bind:value={label} placeholder="Count something else" aria-label="New tally" />
    <button>Add</button>
  </form>
</main>
