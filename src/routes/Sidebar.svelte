<script lang="ts">
  import npc from '#lib/data/npc.ts';
  import type { NPC } from '#lib/data/types.ts';
  interface Props {
    onCheck: (name: string) => void;
    selected: NPC[];
    show: boolean;
  }
  let { onCheck, selected, show }: Props = $props();

  const npcs: NPC[] = npc;
</script>

<div class={'sidebar-container' + (show ? ' show' : '')}>
  <h2>Select Cards to Display:</h2>
  <ul>
    {#each npcs as npc, i (i)}
      <li>
        <label>
          <input
            type="checkbox"
            checked={selected.some((c) => c.name === npc.name)}
            onchange={() => onCheck(npc.name)}
          />
          <i class="fa-sharp fa-solid fa-octagon-check is-checked"></i>
          <i class="fa-sharp fa-regular fa-octagon is-unchecked"></i>
          {npc.name}
          <span class="tier-flag">Tier: {npc.tier}</span></label
        >
      </li>
    {/each}
  </ul>
</div>

<style lang="scss">
  .sidebar-container {
    --scale: var(--size, 8px);
    background: #fff;
    box-shadow: 0 0 0 #0000;
    box-sizing: border-box;
    height: calc(100vh - var(--header-size));
    overflow-y: auto;
    padding: 0.5rem;
    padding-top: 1rem;
    position: fixed;
    right: -25vw;
    top: var(--header-size);
    width: 25vw;
    transition:
      right 250ms,
      box-shadow 200ms;
    transition-timing-function: ease-out;

    &.show {
      right: 0;
      box-shadow: -0.5rem 0 1.5rem #0008;
    }
    h2 {
      color: var(--button-color, var(--navy));
      font: bold 1.5rem / 1 'Elektra Medium Pro';
      margin: 0;
    }
    ul {
      --color: var(--minion);
      display: grid;
      gap: 0.25rem;
      list-style-type: none;
      padding: 0;

      label {
        align-items: center;
        background-color: var(--sidebar-item-bg, #fff);
        border: 2px solid;
        border-radius: calc(2.25 * var(--scale, 1rem));
        box-sizing: border-box;
        color: var(--color);
        corner-shape: bevel;
        cursor: pointer;
        display: flex;
        font: 1rem / 1.5 'Elektra Medium Pro';
        gap: 0.5rem;
        justify-content: flex-start;
        overflow: hidden;
        padding: 0.25rem;
        padding-right: 0.75rem;

        .is-checked {
          display: none;
        }

        &:hover {
          --sidebar-item-bg: var(--navy);
          border-color: var(--navy);
          color: #fff;
        }

        &:has(input:checked) {
          color: #fff;
          .is-checked {
            display: block;
          }
          .is-unchecked {
            display: none;
          }
          &:not(:hover) {
            --sidebar-item-bg: var(--minion);
          }
        }

        input {
          display: none;
        }

        .tier-flag {
          font-size: 0.85rem;
          margin-left: auto;
        }
      }
    }
  }
</style>
