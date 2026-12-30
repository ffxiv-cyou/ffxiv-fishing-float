<script lang="ts">
  import { FishingStorage } from "@/model/HistoryStorage";
  import Sound from "../components/Sound.svelte";
  import { Config } from "../model/Config";
  import { GameDatabase } from "../model/GameDB";
  import { TugType } from "../model/InnerEnums";
  import TimerPreview from "@/components/TimerPreview.svelte";
  import {
    CONDITION_KINDS,
    CONDITION_KIND_NAMES,
    type ConditionKind,
  } from "@/model/condition_filter";

  let config = new Config();
  let sound: Sound;
  let db = new GameDatabase();
  db.loadLatest();
  let history = new FishingStorage();
  let showPreview: boolean = $state(false);

  function testSound(type: TugType) {
    sound.play(type);
  }

  function toggleConditionFilter(kind: ConditionKind, enabled: boolean) {
    const current = config.ConditionFilters;
    if (enabled) {
      if (!current.includes(kind)) config.ConditionFilters = [...current, kind];
    } else {
      config.ConditionFilters = current.filter((item) => item !== kind);
    }
  }
</script>

<main>
  <div class="setting-page">
    <h2>样式设置</h2>
    <div class="setting-item">
      <span class="setting-name">样式</span>
      <input
        type="radio"
        name="theme"
        value="default"
        id="theme-default"
        bind:group={config.Theme}
      />
      <label for="theme-default">默认</label>
      <input
        type="radio"
        name="theme"
        value="minimal"
        id="theme-minimal"
        bind:group={config.Theme}
      />
      <label for="theme-minimal">极简（渔人的直感）</label>
    </div>
    {#if config.Theme === "default"}
      <div class="setting-item">
        <span class="setting-name">显示组件</span>
        <input type="checkbox" id="show-zone" bind:checked={config.ShowZone} />
        <label for="show-zone">钓场</label>
        <input type="checkbox" id="show-bait" bind:checked={config.ShowBait} />
        <label for="show-bait">鱼饵</label>
        <input
          type="checkbox"
          id="show-catch"
          bind:checked={config.ShowCatch}
        />
        <label for="show-catch">渔获</label>
      </div>
    {/if}
    {#if config.Theme === "minimal"}
      <div class="setting-item">
        <span class="setting-name">颜色</span>
        <label for="color-idle">抛竿</label>
        <input type="color" id="color-idle" bind:value={config.IdleColor} />
        <label for="color-tug-light">轻竿</label>
        <input
          type="color"
          id="color-tug-light"
          bind:value={config.TugLightColor}
        />
        <label for="color-tug-medium">中竿</label>
        <input
          type="color"
          id="color-tug-medium"
          bind:value={config.TugMediumColor}
        />
        <label for="color-tug-heavy">重竿</label>
        <input
          type="color"
          id="color-tug-heavy"
          bind:value={config.TugHeavyColor}
        />
      </div>
    {/if}
    <div class="setting-item">
      <span class="setting-name">设置入口</span>
      <input
        type="radio"
        name="setting-btn"
        value={true}
        id="setting-btn-button"
        bind:group={config.ShowSettingBtn}
      />
      <label for="setting-btn-button">按钮</label>
      <input
        type="radio"
        name="setting-btn"
        value={false}
        id="setting-btn-double-click"
        bind:group={config.ShowSettingBtn}
      />
      <label for="setting-btn-double-click">双击进度条</label>
      <span class="setting-desc"
        >禁用按钮设置入口后，你可能需要抛竿后才能再次进入设置页面</span
      >
    </div>
    <div class="setting-item">
      <span class="setting-name">咬钩标签</span>
      <input
        type="radio"
        name="tug-label"
        value="heavy"
        id="tug-label-heavy"
        bind:group={config.TugLabelScheme}
      />
      <label for="tug-label-heavy">轻/中/重</label>
      <input
        type="radio"
        name="tug-label"
        value="big"
        id="tug-label-big"
        bind:group={config.TugLabelScheme}
      />
      <label for="tug-label-big">轻/中/鱼王</label>
      <input
        type="radio"
        name="tug-label"
        value="marks"
        id="tug-label-marks"
        bind:group={config.TugLabelScheme}
      />
      <label for="tug-label-marks">!/!!/!!!</label>
      <span class="setting-desc">咬钩时显示的文本</span>
    </div>
    <div class="setting-item">
      <span class="setting-name">双维过低提示</span>
      <input
        type="checkbox"
        id="show-stats-low"
        bind:checked={config.StatsThresoldEnabled}
      />
      <label for="show-stats-low">启用</label>
      <span class="setting-desc"
        >启用后，当获得/鉴别过低时会在界面上显示提示。用于食物提醒。</span
      >
    </div>
    {#if config.StatsThresoldEnabled}
      <div class="setting-item">
        <span class="setting-name">双维阈值</span>
        <label for="gathering-thresold">获得力</label>
        <input
          type="number"
          min="0"
          id="gathering-thresold"
          bind:value={config.GatheringThresold}
        />
        <label for="perception-thresold">鉴别力</label>
        <input
          type="number"
          min="0"
          id="perception-thresold"
          bind:value={config.PerceptionThresold}
        />
      </div>
    {/if}
    <div class="setting-item">
      <span class="setting-name">最小竿时长度</span>
      <input
        type="number"
        min="0"
        id="min-duration"
        bind:value={config.MinDuration}
      />
      <span class="setting-desc"
        >设置后，竿时和历史记录的最右侧时间（最大竿时）将不会小于设定值</span
      >
    </div>
    <div class="setting-item">
      <span class="setting-name">咬钩概率展示</span>
      <input
        type="radio"
        name="tug-rate"
        value="hidden"
        id="tug-rate-hidden"
        bind:group={config.FishRate}
      />
      <label for="tug-rate-hidden">隐藏</label>
      <input
        type="radio"
        name="tug-rate"
        value="show"
        id="tug-rate-show"
        bind:group={config.FishRate}
      />
      <label for="tug-rate-show">展示</label>
    </div>
    <h2>鱼识</h2>
    <div class="setting-item">
      <span class="setting-name">显示鱼识进度</span>
      <input
        type="radio"
        name="intuition-counter"
        value="off"
        id="intuition-counter-off"
        bind:group={config.IntuitionCounter}
      />
      <label for="intuition-counter-off">关闭</label>
      <input
        type="radio"
        name="intuition-counter"
        value="right"
        id="intuition-counter-right"
        bind:group={config.IntuitionCounter}
      />
      <label for="intuition-counter-right">右侧</label>
      <input
        type="radio"
        name="intuition-counter"
        value="bottom"
        id="intuition-counter-bottom"
        bind:group={config.IntuitionCounter}
      />
      <label for="intuition-counter-bottom">底部</label>
    </div>
    <div class="setting-item">
      <span class="setting-name">鱼识时间位置</span>
      <input
        type="radio"
        name="intuition-timer"
        value="off"
        id="intuition-timer-off"
        bind:group={config.IntuitionTimer}
      />
      <label for="intuition-timer-off">关闭</label>
      <input
        type="radio"
        name="intuition-timer"
        value="status"
        id="intuition-timer-status"
        bind:group={config.IntuitionTimer}
      />
      <label for="intuition-timer-status">右上</label>
      <input
        type="radio"
        name="intuition-timer"
        value="counter"
        id="intuition-timer-counter"
        bind:group={config.IntuitionTimer}
      />
      <label for="intuition-timer-counter">计数器内</label>
    </div>
    <div class="setting-item">
      <span class="setting-name">未知鱼识</span>
      <input
        type="checkbox"
        id="show-unknown-intuition"
        bind:checked={config.ShowUnknownIntuition}
      />
      <label for="show-unknown-intuition">显示</label>
      <span class="setting-desc"
        >开荒用。启用后，若当前钓场有鱼识但条件未知，则会显示当前所有已经钓上来的鱼。</span
      >
    </div>
    <h2>历史统计</h2>
    <div class="setting-item">
      <span class="setting-name">上报数据</span>
      <input
        type="checkbox"
        id="upload-history"
        bind:checked={config.UploadHistory}
      />
      <label for="upload-history">启用上报</label>
      <span class="setting-desc"
        >启用后，历史统计数据会被匿名上传以帮助其他捕鱼人</span
      >
    </div>
    <div class="setting-item">
      <span class="setting-name">历史统计</span>
      <input
        type="checkbox"
        id="show-stats"
        bind:checked={config.ShowHistory}
      />
      <label for="show-stats">显示</label>
    </div>
    {#if config.ShowHistory}
      <div class="setting-item">
        <span class="setting-name">颜色</span>
        <label for="color-history-light">轻杆</label>
        <input
          type="color"
          id="color-history-light"
          bind:value={config.HistoryLightColor}
        />
        <label for="color-history-medium">中杆</label>
        <input
          type="color"
          id="color-history-medium"
          bind:value={config.HistoryMediumColor}
        />
        <label for="color-history-heavy">重杆</label>
        <input
          type="color"
          id="color-history-heavy"
          bind:value={config.HistoryHeavyColor}
        />
        <label for="color-history-heavy-precise">重杆(精准)</label>
        <input
          type="color"
          id="color-history-heavy-precise"
          bind:value={config.HistoryHeavyPrecisionColor}
        />
      </div>
      <div class="setting-item">
        <span class="setting-name">换算撒饵时间</span>
        <input
          type="checkbox"
          id="merge-chum-time"
          bind:checked={config.MergeChumTime}
        />
        <label for="merge-chum-time">启用</label>
        <span class="setting-desc">启用后，会合并显示撒饵和非撒饵时间</span>
      </div>
      <div class="setting-item">
        <span class="setting-name">雄心/谦逊空窗期</span>
        <input
          type="radio"
          name="empty-window"
          value="off"
          id="empty-window-off"
          bind:group={config.LureEmptyWindowHandling}
        />
        <label for="empty-window-off">关闭</label>
        <input
          type="radio"
          name="empty-window"
          value="label"
          id="empty-window-label"
          bind:group={config.LureEmptyWindowHandling}
        />
        <label for="empty-window-label">显示标记</label>
        <input
          type="radio"
          name="empty-window"
          value="tweak"
          id="empty-window-tweak"
          bind:group={config.LureEmptyWindowHandling}
        />
        <label for="empty-window-tweak">调整历史显示</label>
        <span class="setting-desc">
          "显示标记"会在历史记录上标记什么时间点后才会有鱼上钩<br />
          "调整历史显示"则会临时调整历史杆时的显示
        </span>
      </div>
      <div class="setting-item">
        <span class="setting-name">条件过滤样式</span>
        <input
          type="radio"
          name="condition-style"
          value="off"
          id="condition-style-off"
          bind:group={config.ConditionFilterStyle}
        />
        <label for="condition-style-off">关闭</label>
        <input
          type="radio"
          name="condition-style"
          value="dim"
          id="condition-style-dim"
          bind:group={config.ConditionFilterStyle}
        />
        <label for="condition-style-dim">暗淡</label>
        <input
          type="radio"
          name="condition-style"
          value="hide"
          id="condition-style-hide"
          bind:group={config.ConditionFilterStyle}
        />
        <label for="condition-style-hide">隐藏</label>
        <span class="setting-desc">控制如何显示当前无法钓到的鱼</span>
      </div>
      {#if config.ConditionFilterStyle !== "off"}
        <div class="setting-item">
          <span class="setting-name">过滤条件</span>
          {#each CONDITION_KINDS as kind}
            <input
              type="checkbox"
              id={`condition-${kind}`}
              checked={config.ConditionFilters.includes(kind)}
              onchange={(event) =>
                toggleConditionFilter(
                  kind,
                  (event.target as HTMLInputElement).checked,
                )}
            />
            <label for={`condition-${kind}`}>{CONDITION_KIND_NAMES[kind]}</label
            >
          {/each}
        <span class="setting-desc">控制条件的生效范围（全不选则关闭）</span>
        </div>
      {/if}
      {#if config.UploadHistory}
        <div class="setting-item">
          <span class="setting-name">在线数据</span>
          <input
            type="checkbox"
            id="use-online-history"
            bind:checked={config.UseOnlineHistory}
          />
          <label for="use-online-history">启用</label>
          <span class="setting-desc"
            >启用后，会将其他捕鱼人上报的数据与本地数据合并显示</span
          >
        </div>
      {/if}
    {/if}
    <h2>咬钩提醒</h2>
    <div class="setting-item">
      <span class="setting-name">播放音效</span>
      <input
        type="radio"
        name="sound"
        value=""
        id="sound-none"
        bind:group={config.Sound}
      />
      <label for="sound-none">关</label>
      <input
        type="radio"
        name="sound"
        value="intuition"
        id="sound-intuition"
        bind:group={config.Sound}
      />
      <label for="sound-intuition">渔人的直感</label>
      <input
        type="radio"
        name="sound"
        value="pastry"
        id="sound-pastry"
        bind:group={config.Sound}
      />
      <label for="sound-pastry">鱼捞</label>
    </div>
    <div class="setting-item">
      <span class="setting-name">音量大小</span>
      <input type="range" min="0" max="100" bind:value={config.Volume} />
    </div>
    <div class="setting-item">
      <span class="setting-name">测试</span>
      <div class="test-sound-buttons">
        <button onclick={() => testSound(0)}>轻杆</button>
        <button onclick={() => testSound(1)}>中杆</button>
        <button onclick={() => testSound(2)}>重杆</button>
      </div>
      <Sound bind:this={sound} sound={config.Sound} volume={config.Volume} />
    </div>
    <h2>其他</h2>
    <div class="setting-item">
      <span class="setting-name">效果预览</span>
      <button onclick={() => (showPreview = !showPreview)}>切换预览</button>
    </div>
    <div class="setting-item">
      <span class="setting-name">重置</span>
      <button onclick={() => config.reset()}>重置设置</button>
      <button
        onclick={() => {
          if (
            confirm(
              "确定要重置所有历史记录吗？重置之后无法恢复。\n你可以在历史页面单独删除指定的记录。",
            )
          )
            history.clear();
        }}>重置历史记录</button
      >
    </div>
  </div>
  <div class="preview" data-show={showPreview}>
    {#if showPreview}
      <TimerPreview {config} {db} />
    {/if}
  </div>
</main>

<style scoped>
  .setting-page {
    padding: 10px;
    max-width: 600px;
    margin: auto;
    text-align: left;
  }
  .setting-item {
    margin-bottom: 5px;
  }
  .setting-name {
    display: inline-block;
    width: 8em;
    text-align: right;
    margin-right: 5px;

    &:after {
      content: ":";
    }
  }
  .setting-desc {
    font-size: 0.9em;
    line-height: 1.2em;
    color: #666;
    margin-left: 10em;
    display: block;
    margin-top: -2px;
    margin-bottom: 8px;
  }

  .test-sound-buttons {
    display: inline-flex;
    gap: 10px;
  }
  input[type="number"] {
    width: 80px;
    appearance: none;
    border: 1px solid #ccc;
    padding: 5px 1px 5px 10px;
    border-radius: 5px;
    font-size: 14px;
    margin-right: 5px;
  }

  input[type="color"] {
    appearance: none;
    border: none;
    width: 2.5em;
    height: 1em;
    padding: 0;
    display: inline-block;
  }
  input[type="color"]::-webkit-color-swatch-wrapper {
    padding: 0;
  }
  input[type="color"]::-webkit-color-swatch {
    border: none;
  }

  button {
    padding: 5px 10px;
    cursor: pointer;
    border: 1px solid #ccc;
    border-radius: 4px;
    background-color: #f0f0f0;
  }

  .preview {
    position: fixed;
    right: 20px;
    bottom: 20px;

    background-color: #000000c0;
    width: 400px;
    height: 300px;
    padding: 10px 20px;
    overflow: hidden;
  }

  .preview[data-show="false"] {
    display: none;
  }
</style>
