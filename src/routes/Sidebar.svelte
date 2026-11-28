<script lang="ts">
	import npc from '#lib/data/npc';
	import type { NPC } from '#lib/data/types';
	import type { MouseEventHandler } from 'svelte/elements';
	interface Props {
		onCheck?: MouseEventHandler<HTMLInputElement> | null;
		selected: NPC[];
        show: boolean;
	}
	let { onCheck, selected, show }: Props = $props();
	const npcs: NPC[] = npc;
</script>

<div class={"sidebar-container" + (show ? ' show': '')}>
	<h2>Select Cards to Display:</h2>
	<ul>
		{#each npcs as data, i (i)}
			<li>
				<button onclick={() => onCheck(data.name)}>
					<input type="checkbox" checked={selected.some((c) => c.name === data.name)} />{data.name} <span class="tier-flag">Tier:{data.tier}</span></button
				>
			</li>
		{/each}
	</ul>
</div>

<style lang="scss">
	.sidebar-container {
		--scale: var(--size, 8px);
		background: #fff;
		box-shadow: 0 0 10px rgba(0, 0, 0, 0.25);
        display: none;
		height: 100vh;
		overflow-y: auto;
		padding-top: 75px;
		position: fixed;
		right: 0;
		top: 0;
		width: 25vw;

        &.show {
            display: block;
        }
		h2 {
			color: var(--button-color, var(--navy));
			font: bold 1.5rem / 1 'Elektra Medium Pro';
			margin: 10px;
		}
		ul {
			list-style-type: none;
			padding-inline-start: 0px;

			button {
                align-items: center;
				background-color: var(--tile-header-bg, var(--minion));
                    border: 0px;
				border-radius: calc(2.25 * var(--scale, 1rem));
				box-sizing: border-box;
				color: #fff;
				corner-shape: bevel;
                cursor: pointer;
				display: flex;
				font: 1rem / 1.5 'Elektra Medium Pro';
				justify-content: flex-start;
				margin: 5px;
				overflow: hidden;
				padding: 6px 1em;
				width: calc(100% - 10px);

				input {
					height: 15px;
					width: 15px;
				}

                .tier-flag {
                    font-size: 0.85rem;
                    margin-left: 10px;
                }

                &:hover {
                    background-color: var(--button-color, var(--navy));
                }
			}
		}
	}
</style>
