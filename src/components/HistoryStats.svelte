<script lang="ts">
  import type { GameDatabase } from "../model/GameDB";
  import type { HistoryStatsItem } from "../model/HistoryStorage";
  import { TugType } from "../model/InnerEnums";

  let {
    db,
    stats,
    highlight,
    downplay,
    total,
    lureTime,
    tweakByLure = false,
  }: {
    db: GameDatabase;
    stats: HistoryStatsItem[];
    highlight?: number[];
    downplay?: number[];
    total: number;
    lureTime?: number;
    tweakByLure?: boolean;
  } = $props();

  let totalTime = $derived(total); // in seconds
  let rulerSteps = $derived.by(() => {
    let step = Math.ceil(totalTime / 10);
    let steps = [];
    for (let i = 0; i <= totalTime; i += step) {
      steps.push(i);
    }
    return steps;
  });

  function getItemStyle(item: HistoryStatsItem): string {
    return `--min-time:${item.minBiteTime}; --max-time:${item.maxBiteTime};`;
  }

  function getItemClass(item: HistoryStatsItem): string[] {
    let classes = [];
    switch (item.tugType) {
      case TugType.Light:
        classes.push("tug-light");
        break;
      case TugType.Medium:
        classes.push("tug-medium");
        break;
      case TugType.Heavy:
        if (item.isPrecise) {
          classes.push("tug-heavy-precise");
        } else {
          classes.push("tug-heavy");
        }
        break;
    }

    if (
      highlight &&
      highlight.includes(item.fish) &&
      !downplay?.includes(item.fish)
    ) {
      classes.push("active");
    }
    if (downplay && downplay.includes(item.fish)) {
      classes.push("downplay");
    }
    return classes;
  }

  function getFishRate(item: HistoryStatsItem): string {
    if (item.rate === undefined) return "";
    return (item.rate * 100).toFixed(0) + "%";
  }

  let filtedStats = $derived.by(() => {
    let mod = [];
    for (let item of stats) {
      if (lureTime === undefined || !tweakByLure) {
        mod.push(item);
      } else {
        mod.push({
          ...item,
          minBiteTime: Math.max(item.minBiteTime, lureTime!),
          maxBiteTime: Math.max(item.maxBiteTime, lureTime!),
        });
      }
    }
    // 确保顺序不变
    return mod.sort((a, b) => a.fish - b.fish);
  });
</script>

<div class="history-stats">
  <div class="ruler">
    {#each rulerSteps as i}
      <span class="ruler-step" style={`--pos: ${i};`}>{i}</span>
    {/each}
  </div>
  {#each filtedStats as stat}
    <div
      style={getItemStyle(stat)}
      class={["stats-item", ...getItemClass(stat)]}
      data-min-time={stat.minBiteTime.toFixed(1)}
      data-max-time={stat.maxBiteTime.toFixed(1)}
    >
      <span class="fish-name">
        {db.getItemName(stat.fish)}
      </span>
      <span class="fish-rate">
        {getFishRate(stat)}
      </span>
    </div>
  {/each}
  <div class="stats-cursor"></div>
  <div class="lure-cursor" style={`--pos: ${lureTime};`}></div>
</div>

<style>
  .history-stats {
    width: calc(100% - 20px);
    display: block;

    font-size: 0.85em;
    color: white;
    position: relative;
    margin: 0 10px;

    user-select: none;
  }

  .ruler {
    position: relative;
    height: 20px;
  }

  .ruler-step {
    position: absolute;
    left: calc(var(--pos) / var(--total-time) * 100%);
    transform: translateX(-50%);
    font-size: 12px;
    color: #ffffffaa;
    text-shadow:
      #000000cc 1px 1px 0px,
      #000000cc -1px -1px 0px,
      #000000cc -1px 1px 0px,
      #000000cc 1px -1px 0px;
  }

  .stats-item {
    display: flex;
    align-items: center;
    margin-bottom: 4px;
    margin-left: calc(var(--min-time) / var(--total-time) * 100%);
    margin-right: calc(100% - (var(--max-time) / var(--total-time) * 100%));
    position: relative;
    white-space: nowrap;

    --height: 20px;
    height: var(--height);
    line-height: var(--height);

    box-sizing: border-box;
    background-color: var(--color);

    &.active {
      box-shadow: 0 0 10px var(--color);
    }
    &.downplay {
      filter: brightness(0.8) grayscale(0.5);
    }
  }

  .tug-light {
    --color: var(--history-light-color);
  }
  .tug-medium {
    --color: var(--history-medium-color);
  }
  .tug-heavy {
    --color: var(--history-heavy-color);
  }
  .tug-heavy-precise {
    --color: var(--history-heavy-precision-color);
  }

  .stats-item::before,
  .stats-item::after {
    color: #ffffffaa;
    text-shadow:
      #000000cc 1px 1px 2px,
      #000000cc -1px -1px 2px,
      #000000cc -1px 1px 2px,
      #000000cc 1px -1px 2px;
    font-size: 12px;
    width: 30px;
  }

  .stats-item::before {
    content: attr(data-min-time);
    position: absolute;
    left: -34px;
    top: 0;
    text-align: right;
    z-index: -1;
  }

  .stats-item::after {
    content: attr(data-max-time);
    flex: 0 0 auto;
    box-sizing: content-box;
    width: 30px;
    padding-left: 2px;
    margin-left: auto;
    margin-right: -32px;
  }

  .fish-name {
    margin-left: auto;
  }

  .fish-name,
  .fish-rate {
    text-shadow:
      var(--color) 1px 1px 2px,
      var(--color) -1px -1px 2px,
      var(--color) -1px 1px 2px,
      var(--color) 1px -1px 2px;
    white-space: nowrap;
    color: #ffffff;
  }

  .fish-rate {
    font-size: 0.9em;
    padding-left: 0.25em;
  }

  :global([data-fish-rate="hidden"]) .fish-rate {
    display: none;
  }

  .stats-cursor {
    position: absolute;
    left: calc(var(--now-time) / var(--total-time) * 100%);
    top: 0;
    bottom: 0;
    width: 1px;
    background-color: #ffffff66;
    box-shadow: #000000cc 0 0 1px;
  }

  .lure-cursor {
    display: none;
    position: absolute;
    left: 0;
    right: calc(100% - var(--pos) / var(--total-time) * 100%);
    top: 0;
    bottom: 0;
    background: repeating-linear-gradient(
      45deg,
      #99999933,
      #99999933 5px,
      #66666633 5px,
      #66666633 10px
    );
  }

  :global([data-lure-window="label"]) .lure-cursor {
    display: block;
  }
</style>
