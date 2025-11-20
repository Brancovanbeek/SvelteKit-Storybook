<script>
  export let label = 'Button';
  export let color = 'blue';
  export let onClick = () => {};

  const colors = { red: '#dc3545', blue: '#007bff', green: '#28a745' };
</script>

<button class="btn" style="--btn-color: {colors[color]}" on:click={onClick}>
  {label}
</button>

<style>
  .btn {
    background-color: var(--btn-color);
    color: white;
    padding: 8px 16px;
    border: none;
    border-radius: 4px;
  }
</style>
