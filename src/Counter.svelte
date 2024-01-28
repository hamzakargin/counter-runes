<script>
  let { label, value = $bindable(0), goal = null, onremove } = $props();

  let reached = $derived(goal !== null && value >= goal);
</script>

<li class:reached>
  <button class="tally" onclick={() => value++} aria-label="Add one to {label}">
    <span>{label}</span>
    <strong>{value}</strong>
    {#if goal}<small>{reached ? 'Goal reached' : `Goal ${goal}`}</small>{/if}
  </button>
  <button disabled={value === 0} onclick={() => value--} aria-label="Take one from {label}">−</button>
  <button onclick={onremove} aria-label="Remove {label}">×</button>
</li>
