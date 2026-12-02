<script lang="ts">
  import dayjs from "dayjs"

  /** `circleProgress` is how far through the period we are, as a percentage: 0 as it starts, 100 as it ends. */
  let { circleProgress, now }: { circleProgress: number; now: string } =
    $props()

  // Keep the tracker on the bar even if we are handed something out of range (or NaN)
  const fraction = $derived(Math.min(1, Math.max(0, circleProgress / 100 || 0)))
</script>

<div class="progress">
  <div class="circle"></div>
  <div class="bar"></div>
  <div class="circle"></div>
  <div class="tracker" style="--progress: {fraction}">
    <span>{now[0] === "0" ? now.slice(1) : now}</span>
  </div>
</div>

<style lang="scss">
  $circle-width: 1.25rem;
  $padding: 1rem;
  // Distance from the top/bottom edge of .progress to the centre of the circle at that end
  $end-inset: $padding + $circle-width * 0.5;
  $clear-gray: hsla(0, 0%, 0%, 0.25);
  $clear-white: hsla(0, 0%, 100%, 0.5);

  .progress {
    // The tracker is positioned against this box, not whichever ancestor happens to be positioned
    position: relative;
    display: flex;
    width: 15%;
    height: 52.5vh;
    flex-direction: column;
    align-items: center;
    justify-content: space-between;
    padding: $padding;

    .circle {
      // A fixed size, so the tracker's end points below can be computed exactly
      flex: none;
      width: $circle-width;
      height: $circle-width;
      border-style: solid;
      border-width: 2px;
      border-radius: 50% 50% 50% 50%;
      border-color: $clear-white;
    }

    .bar {
      flex: 1;
      width: 1px;
      border-color: $clear-white;
      border-style: solid;
      border-width: 1px;
    }

    .tracker {
      display: grid;
      place-content: center;
      border-radius: 50%;
      background-color: $clear-gray;
      width: 35px;
      height: 35px;
      // Centred on the top circle as the period starts (--progress: 0) and on the bottom circle as it ends (1)
      position: absolute;
      left: 50%;
      top: calc(#{$end-inset} + (100% - #{$end-inset * 2}) * var(--progress, 0));
      transform: translate(-50%, -50%);
      backdrop-filter: blur(4px);

      span {
        font-size: 11.5px;
        font-weight: 300;
      }
    }
  }
</style>
