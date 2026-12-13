<script lang="ts">
  let { children } = $props();
</script>

<header>
  <h1>SWRPG NPC Cards</h1>
  {@render children()}
</header>

<style>
  :root {
    --header-size: 4.5rem;
  }
  header {
    align-items: center;
    background-color: var(--red);
    block-size: var(--header-size);
    box-sizing: border-box;
    box-shadow: 0 0.25rem 0.5rem #0003;
    display: flex;
    gap: 0.5rem;
    padding: 1rem;
    position: sticky;
    top: 0;
    z-index: 999;
    @media print {
      display: none;
    }
  }
  h1 {
    color: #fff;
    font: bold 2rem / 1 'Elektra Medium Pro';
    margin: 0;
    margin-right: auto;
  }
</style>
