<script setup>
import { computed, onMounted, onUnmounted, ref, watch } from 'vue';
import {
  annotatePlugin,
  boilPlugin,
  globalGradientPlugin,
  glowPlugin,
  parsePluginSpecs,
  registerPlugin,
  strokeGradientPlugin,
  taperPlugin,
  TegakiEngine,
  variationPlugin,
} from 'tegaki/core';
import caveatBundle from 'tegaki/fonts/caveat';
import italiannoBundle from 'tegaki/fonts/italianno';
import parisienneBundle from 'tegaki/fonts/parisienne';
import tangerineBundle from 'tegaki/fonts/tangerine';
import caveatFontUrl from '../fonts/caveat.ttf' with { type: 'url' };
import italiannoFontUrl from '../fonts/italianno.ttf' with { type: 'url' };
import parisienneFontUrl from '../fonts/parisienne.ttf' with { type: 'url' };
import tangerineFontUrl from '../fonts/tangerine.ttf' with { type: 'url' };
import { getDefaultFont, getFont } from '../fontRegistry.ts';

registerPlugin(
  annotatePlugin,
  boilPlugin,
  globalGradientPlugin,
  glowPlugin,
  strokeGradientPlugin,
  taperPlugin,
  variationPlugin,
);

const FONT_SOURCES = {
  caveat: { bundle: caveatBundle, fontUrl: caveatFontUrl },
  italianno: { bundle: italiannoBundle, fontUrl: italiannoFontUrl },
  parisienne: { bundle: parisienneBundle, fontUrl: parisienneFontUrl },
  tangerine: { bundle: tangerineBundle, fontUrl: tangerineFontUrl },
};

const TEGAKI_PAD_V = 'max(0.2em, 0.9em - 0.5lh)';
const DEFAULT_QUALITY = {
  pixelRatio: 2,
};
const SHAPER_MANAGED_FEATURES = new Set(['init', 'medi', 'fina', 'isol', 'rlig', 'frac', 'numr', 'dnom']);

function fontFeatureSettings(features) {
  if (!features?.length)
    return "'calt' 0, 'liga' 0";
  const explicit = features.filter((tag) => !SHAPER_MANAGED_FEATURES.has(tag));
  if (explicit.length === 0)
    return 'normal';
  return explicit.map((f) => `'${f}' 1`).join(', ');
}

function translateLegacyEffects(effects, unitsPerEm = 1000) {
  if (!effects || typeof effects !== 'object')
    return { plugins: [], pressure: undefined };

  const tapers = [];
  const globalGradients = [];
  const strokeGradients = [];
  const glows = [];
  let pressure;
  const emScale = unitsPerEm > 0 ? unitsPerEm : 1000;
  const hasExplicitStrokeGradient = effects.strokeGradient != null;

  for (const [key, raw] of Object.entries(effects)) {
    if (raw == null)
      continue;

    const isObj = typeof raw === 'object';
    const type = isObj && typeof raw.type === 'string' ? raw.type : key;

    if (key === 'gradient' && type === 'gradient' && hasExplicitStrokeGradient)
      continue;

    if (type === 'pressureWidth') {
      if (raw === false || (isObj && raw.enabled === false)) {
        pressure = 0;
      }
      else if (isObj && typeof raw.strength === 'number') {
        pressure = raw.strength;
      }
      continue;
    }

    if (raw === false || (isObj && raw.enabled === false))
      continue;

    const cfg = isObj ? raw : {};

    if (type === 'taper') {
      const { enabled: _enabled, type: _type, ...rest } = cfg;
      tapers.push(taperPlugin(isObj ? rest : undefined));
    }
    else if (type === 'globalGradient') {
      const { enabled: _enabled, type: _type, ...rest } = cfg;
      globalGradients.push(globalGradientPlugin(isObj ? rest : undefined));
    }
    else if (type === 'strokeGradient' || type === 'gradient') {
      const { enabled: _enabled, type: _type, ...rest } = cfg;
      strokeGradients.push(strokeGradientPlugin(
        isObj ? (rest.colors === 'rainbow' ? { ...rest, colors: [] } : rest) : undefined,
      ));
    }
    else if (type === 'glow') {
      const { enabled: _enabled, type: _type, radius, offsetX, offsetY, ...rest } = cfg;
      glows.push(glowPlugin({
        ...rest,
        radius: radius === undefined ? '8px' : (typeof radius === 'number' ? `${radius}px` : radius),
        ...(offsetX !== undefined ? { offsetX: typeof offsetX === 'number' ? offsetX / emScale : offsetX } : {}),
        ...(offsetY !== undefined ? { offsetY: typeof offsetY === 'number' ? offsetY / emScale : offsetY } : {}),
      }));
    }
  }

  return {
    plugins: [...tapers, ...globalGradients, ...strokeGradients, ...glows],
    pressure,
  };
}

const props = defineProps({
  text: {
    type: String,
    required: true,
  },
  fontBundle: {
    type: Object,
    default: undefined,
  },
  font: {
    type: String,
    default: undefined,
  },
  speed: {
    type: Number,
    default: 1,
  },
  loop: {
    type: Boolean,
    default: false,
  },
  delay: {
    type: Number,
    default: 0,
  },
  time: {
    type: [Number, String, Object],
    default: undefined,
  },
  reducedMotion: {
    type: String,
    default: undefined,
  },
  pressure: {
    type: Number,
    default: undefined,
  },
  plugins: {
    type: [Array, String],
    default: undefined,
  },
  seed: {
    type: [Number, String],
    default: undefined,
  },
  effects: {
    type: Object,
    default: undefined,
  },
  quality: {
    type: Object,
    default: undefined,
  },
  timing: {
    type: Object,
    default: undefined,
  },
  showOverlay: {
    type: Boolean,
    default: false,
  },
  onComplete: {
    type: Function,
    default: undefined,
  },
  onChangeTimeline: {
    type: Function,
    default: undefined,
  },
  direction: {
    type: String,
    default: undefined,
  },
  shaper: {
    type: Boolean,
    default: undefined,
  },
  fallbackFont: {
    type: String,
    default: undefined,
  },
});

const wrapperRef = ref();
const layerRef = ref();
const containerRef = ref();
const mounted = ref(false);
let engine = null;
let initToken = 0;
let visibilityFrame = 0;
let initPending = false;

const resolvedFont = computed(() => {
  if (props.fontBundle)
    return props.fontBundle;

  const fontName = props.font ?? getDefaultFont() ?? 'caveat';

  const registeredFont = getFont(fontName);
  if (registeredFont)
    return registeredFont;

  const source = FONT_SOURCES[fontName] ?? FONT_SOURCES.caveat;
  return {
    ...source.bundle,
    fontUrl: source.fontUrl,
  };
});

const resolvedFontFamily = computed(() => {
  const parts = [`'${resolvedFont.value.family}'`];
  if (resolvedFont.value.fullFamily)
    parts.push(`'${resolvedFont.value.fullFamily}'`);
  if (props.fallbackFont)
    parts.push(props.fallbackFont);
  return parts.join(', ');
});

const legacyEffects = computed(() => translateLegacyEffects(props.effects, resolvedFont.value.unitsPerEm));

const resolvedPlugins = computed(() => {
  const explicit = typeof props.plugins === 'string'
    ? parsePluginSpecs(props.plugins)
    : props.plugins;

  if (explicit && legacyEffects.value.plugins.length > 0)
    return [...legacyEffects.value.plugins, ...explicit];
  if (explicit)
    return explicit;
  if (legacyEffects.value.plugins.length > 0)
    return legacyEffects.value.plugins;
  return undefined;
});

const resolvedPressure = computed(() => props.pressure ?? legacyEffects.value.pressure);

const engineOptions = computed(() => ({
  text: props.text,
  font: resolvedFont.value,
  time: props.time ?? {
    mode: 'uncontrolled',
    speed: props.speed,
    loop: props.loop,
    delay: props.delay,
  },
  reducedMotion: props.reducedMotion,
  pressure: resolvedPressure.value,
  plugins: resolvedPlugins.value,
  seed: props.seed,
  quality: {
    ...DEFAULT_QUALITY,
    ...props.quality,
  },
  timing: props.timing,
  showOverlay: props.showOverlay,
  onComplete: props.onComplete,
  onChangeTimeline: props.onChangeTimeline,
  direction: props.direction,
  shaper: props.shaper,
  fallbackFont: props.fallbackFont,
}));

const placeholderStyle = computed(() => ({
  fontFamily: resolvedFontFamily.value,
  fontSize: 'inherit',
  lineHeight: 'inherit',
  fontSynthesisWeight: 'none',
  textRendering: 'geometricPrecision',
  display: 'inline-block',
  paddingTop: TEGAKI_PAD_V,
  paddingBottom: TEGAKI_PAD_V,
  paddingInlineStart: '0.2em',
  paddingInlineEnd: 'calc(0.2em + 2px)',
  whiteSpace: 'pre-wrap',
  overflowWrap: 'break-word',
  visibility: 'hidden',
  pointerEvents: 'none',
  userSelect: 'none',
}));

const layerStyle = {
  position: 'absolute',
  top: TEGAKI_PAD_V,
  right: '0.2em',
  bottom: TEGAKI_PAD_V,
  left: '0.2em',
  display: 'block',
  overflow: 'visible',
  pointerEvents: 'none',
};

async function ensureFontLoaded(font) {
  for (const face of document.fonts) {
    if (face.family === font.family && face.status === 'loaded')
      return;
  }

  const face = new FontFace(font.family, `url(${font.fontUrl})`, {
    featureSettings: fontFeatureSettings(font.features),
    weight: String(font.weight ?? 400),
  });
  const loaded = await face.load();
  document.fonts.add(loaded);
}

async function initEngine() {
  if (initPending)
    return;

  initPending = true;
  const token = ++initToken;
  const font = resolvedFont.value;

  await ensureFontLoaded(font);

  requestAnimationFrame(() => {
    initPending = false;
    if (token !== initToken || !mounted.value || !containerRef.value || !wrapperRef.value || !layerRef.value) return;

    engine?.destroy();
    engine = new TegakiEngine(containerRef.value, engineOptions.value);
  });
}

function destroyEngine() {
  initToken += 1;
  initPending = false;
  engine?.destroy();
  engine = null;
}

function isVisible() {
  const el = wrapperRef.value;
  if (!el)
    return false;

  return el.offsetParent !== null && getComputedStyle(el).display !== 'none';
}

function watchVisibility() {
  if (!mounted.value)
    return;

  if (isVisible()) {
    if (!engine && !initPending)
      void initEngine();
  }
  else if (engine) {
    destroyEngine();
  }

  visibilityFrame = requestAnimationFrame(watchVisibility);
}

onMounted(() => {
  mounted.value = true;
  watchVisibility();
});

watch(
  () => [props.font, props.fontBundle],
  async () => {
    if (!mounted.value) return;
    if (!isVisible())
      return;
    await initEngine();
  },
);

watch(
  engineOptions,
  (options) => engine?.update({
    ...options,
    plugins: options.plugins ? [...options.plugins] : undefined,
  }),
  { deep: true },
);

onUnmounted(() => {
  mounted.value = false;
  cancelAnimationFrame(visibilityFrame);
  destroyEngine();
});
</script>

<template>
  <span ref="wrapperRef" style="position: relative; display: inline-block; max-width: 100%; vertical-align: baseline;">
    <span :style="placeholderStyle" aria-hidden="true">{{ props.text }}</span>
    <span ref="layerRef" :style="layerStyle">
      <span ref="containerRef" style="font-size: inherit; line-height: inherit; display: block;" />
    </span>
  </span>
</template>
