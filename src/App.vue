<template>
  <div class="app">
    <header class="topbar">
      <div class="brand">
        <span class="brand-icon" aria-hidden="true">🛡️</span>
        <div>
          <h1 class="title">{{ t.title }}</h1>
          <p class="subtitle">{{ t.subtitle }}</p>
        </div>
      </div>
      <div class="lang-switch" role="group" :aria-label="t.language">
        <button :class="{ active: lang === 'zh' }" :aria-pressed="lang === 'zh'" @click="setLang('zh')">中</button>
        <button :class="{ active: lang === 'en' }" :aria-pressed="lang === 'en'" @click="setLang('en')">EN</button>
      </div>
    </header>

    <!-- Hand -->
    <section class="panel">
      <div class="panel-head">
        <h2>{{ t.hand }}</h2>
        <span class="pill" :class="{ full: selectedCards.length >= MAX_SELECT }">
          {{ t.selected }} {{ selectedCards.length }} / {{ MAX_SELECT }}
        </span>
      </div>

      <div v-if="cards.length" class="cards">
        <button
          v-for="(card, index) in cards"
          :key="index"
          class="card"
          :class="[
            card.name,
            {
              selected: isSelected(index),
              locked: !isSelected(index) && selectedCards.length >= MAX_SELECT,
            },
          ]"
          :aria-pressed="isSelected(index)"
          @click="toggleCard(index)"
        >
          <span class="card-icon" aria-hidden="true">{{ ICONS[card.name] }}</span>
          <span class="card-name">{{ t.goods[card.name] }}</span>
          <span class="card-stats">
            <span class="gain">{{ t.value }} {{ card.value }}</span>
            <span class="loss">{{ t.penalty }} {{ card.loss }}</span>
          </span>
          <span v-if="isSelected(index)" class="check" aria-hidden="true">✓</span>
        </button>
      </div>
      <div v-else class="empty">{{ t.empty }}</div>

      <p class="hint" :class="{ show: limitHint }" aria-live="polite">
        {{ limitHint ? t.limitHint : "" }}
      </p>
    </section>

    <!-- Actions -->
    <div class="actions">
      <button class="btn primary" @click="dealCards">{{ t.deal }}</button>
      <button class="btn" :disabled="!selectedCards.length" @click="changeCards">{{ t.change }}</button>
      <button class="btn" :disabled="!cards.length" @click="clearCards">{{ t.clear }}</button>
      <button class="btn accent" :disabled="!selectedCards.length" @click="claim">{{ t.claim }}</button>
    </div>

    <!-- Ledger -->
    <section class="panel">
      <div class="panel-head">
        <h2>{{ t.ledger }}</h2>
      </div>

      <div class="row money-row">
        <span class="row-label">
          <span class="row-icon" aria-hidden="true">🪙</span>
          {{ t.money }}
        </span>
        <div class="stepper big">
          <button :aria-label="t.decrease" @click="money = toInt(money) - 1">−</button>
          <input v-model.number="money" type="number" inputmode="numeric" :aria-label="t.money" @change="money = toInt(money)" />
          <button :aria-label="t.increase" @click="money = toInt(money) + 1">+</button>
        </div>
      </div>

      <ul class="goods">
        <li v-for="good in GOODS" :key="good" class="row good" :class="good">
          <span class="row-label">
            <span class="row-icon" aria-hidden="true">{{ ICONS[good] }}</span>
            {{ t.goods[good] }}
          </span>
          <div class="stepper">
            <button :aria-label="t.decrease" :disabled="counts[good] <= 0" @click="counts[good] = Math.max(0, toInt(counts[good]) - 1)">−</button>
            <input
              v-model.number="counts[good]"
              type="number"
              inputmode="numeric"
              min="0"
              :aria-label="t.goods[good]"
              @change="counts[good] = Math.max(0, toInt(counts[good]))"
            />
            <button :aria-label="t.increase" @click="counts[good] = toInt(counts[good]) + 1">+</button>
          </div>
        </li>
      </ul>
    </section>
  </div>
</template>

<script setup>
import { computed, ref, watchEffect } from "vue";

const MAX_SELECT = 5;
const HAND_SIZE = 6;

const cardsDefinition = {
  apple: { value: 2, loss: 2, count: 48, name: "apple" },
  cheese: { value: 3, loss: 2, count: 36, name: "cheese" },
  bread: { value: 3, loss: 2, count: 36, name: "bread" },
  chicken: { value: 4, loss: 2, count: 24, name: "chicken" },
  contraband: { value: 8, loss: 4, count: 60, name: "contraband" },
};
const GOODS = Object.keys(cardsDefinition);
const ICONS = {
  apple: "🍎",
  cheese: "🧀",
  bread: "🍞",
  chicken: "🍗",
  contraband: "💎",
};

const deck = Object.values(cardsDefinition).flatMap((def) => Array(def.count).fill(def));

const MESSAGES = {
  en: {
    title: "Sheriff of Nottingham",
    subtitle: "Merchant's helper",
    language: "Language",
    hand: "Your hand",
    selected: "Selected",
    empty: "Tap Deal to draw 6 cards",
    limitHint: `You can select at most ${MAX_SELECT} cards`,
    value: "Value",
    penalty: "Fine",
    deal: "Deal",
    change: "Change",
    clear: "Clear",
    claim: "Claim",
    ledger: "Ledger",
    money: "Gold",
    increase: "Increase",
    decrease: "Decrease",
    goods: {
      apple: "Apple",
      cheese: "Cheese",
      bread: "Bread",
      chicken: "Chicken",
      contraband: "Contraband",
    },
  },
  zh: {
    title: "诺丁汉郡长",
    subtitle: "商人助手",
    language: "语言",
    hand: "手牌",
    selected: "已选",
    empty: "点击「发牌」抽 6 张牌",
    limitHint: `最多只能选择 ${MAX_SELECT} 张牌`,
    value: "价值",
    penalty: "罚金",
    deal: "发牌",
    change: "换牌",
    clear: "清空",
    claim: "申报",
    ledger: "账本",
    money: "金币",
    increase: "增加",
    decrease: "减少",
    goods: {
      apple: "苹果",
      cheese: "奶酪",
      bread: "面包",
      chicken: "鸡肉",
      contraband: "违禁品",
    },
  },
};

const LANG_KEY = "sheriff-lang";
const lang = ref(
  localStorage.getItem(LANG_KEY) ||
    (navigator.language?.toLowerCase().startsWith("zh") ? "zh" : "en")
);
const t = computed(() => MESSAGES[lang.value] || MESSAGES.en);

function setLang(value) {
  lang.value = value;
  localStorage.setItem(LANG_KEY, value);
}

watchEffect(() => {
  document.documentElement.lang = lang.value === "zh" ? "zh-CN" : "en";
  document.title = t.value.title;
});

const cards = ref([]);
const selectedCards = ref([]);
const money = ref(50);
const counts = ref(Object.fromEntries(GOODS.map((g) => [g, 0])));
const limitHint = ref(false);
let hintTimer;

function toInt(v) {
  const n = Math.trunc(Number(v));
  return Number.isFinite(n) ? n : 0;
}

function getRandomCard() {
  return deck[Math.floor(Math.random() * deck.length)];
}

function isSelected(index) {
  return selectedCards.value.includes(index);
}

function dealCards() {
  cards.value = Array.from({ length: HAND_SIZE }, getRandomCard);
  selectedCards.value = [];
}

function toggleCard(index) {
  if (isSelected(index)) {
    selectedCards.value = selectedCards.value.filter((i) => i !== index);
    return;
  }
  if (selectedCards.value.length >= MAX_SELECT) {
    limitHint.value = true;
    clearTimeout(hintTimer);
    hintTimer = setTimeout(() => (limitHint.value = false), 2000);
    return;
  }
  selectedCards.value.push(index);
}

function changeCards() {
  selectedCards.value.forEach((idx) => {
    cards.value[idx] = getRandomCard();
  });
  selectedCards.value = [];
}

function clearCards() {
  cards.value = [];
  selectedCards.value = [];
}

function claim() {
  let total = 0;
  selectedCards.value.forEach((idx) => {
    const card = cards.value[idx];
    total += card.value;
    counts.value[card.name] = toInt(counts.value[card.name]) + 1;
  });
  money.value = toInt(money.value) + total;
  clearCards();
}
</script>

<style scoped>
.app {
  max-width: 720px;
  margin: 0 auto;
  padding: max(16px, env(safe-area-inset-top)) max(16px, env(safe-area-inset-right))
    max(24px, env(safe-area-inset-bottom)) max(16px, env(safe-area-inset-left));
  display: flex;
  flex-direction: column;
  gap: 16px;
}

/* Header */
.topbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}
.brand {
  display: flex;
  align-items: center;
  gap: 10px;
  min-width: 0;
}
.brand-icon {
  font-size: 30px;
  line-height: 1;
}
.title {
  margin: 0;
  font-size: 1.3rem;
  font-weight: 700;
  letter-spacing: 0.01em;
  line-height: 1.2;
}
.subtitle {
  margin: 0;
  font-size: 0.85rem;
  color: var(--muted);
}

.lang-switch {
  display: inline-flex;
  padding: 3px;
  border-radius: 999px;
  background: var(--surface-2);
  border: 1px solid var(--border);
  flex-shrink: 0;
}
.lang-switch button {
  min-width: 44px;
  height: 34px;
  padding: 0 12px;
  border: 0;
  border-radius: 999px;
  background: transparent;
  color: var(--muted);
  font-weight: 600;
  font-size: 0.9rem;
}
.lang-switch button.active {
  background: var(--accent);
  color: var(--accent-contrast);
}

/* Panels */
.panel {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 18px;
  padding: 14px;
  box-shadow: var(--shadow);
}
.panel-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 12px;
}
.panel-head h2 {
  margin: 0;
  font-size: 1rem;
  font-weight: 700;
}
.pill {
  font-size: 0.8rem;
  font-weight: 600;
  padding: 4px 10px;
  border-radius: 999px;
  background: var(--surface-2);
  border: 1px solid var(--border);
  color: var(--muted);
  font-variant-numeric: tabular-nums;
}
.pill.full {
  background: var(--accent);
  border-color: var(--accent);
  color: var(--accent-contrast);
}

/* Cards */
.cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}
.card {
  --good: var(--muted);
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 4px;
  min-height: 128px;
  padding: 16px 4px 10px;
  border-radius: 14px;
  border: 2px solid var(--border);
  background: var(--surface-2);
  color: var(--text);
  overflow: hidden;
  transition: transform 0.15s ease, border-color 0.15s ease, opacity 0.15s ease,
    box-shadow 0.15s ease;
}
.card::before {
  content: "";
  position: absolute;
  inset: 0 0 auto 0;
  height: 6px;
  background: var(--good);
}
.card::after {
  content: "";
  position: absolute;
  inset: 0;
  background: var(--good);
  opacity: 0;
  transition: opacity 0.15s ease;
  pointer-events: none;
}
.card > * {
  position: relative;
  z-index: 1;
}
.card.apple { --good: var(--apple); }
.card.cheese { --good: var(--cheese); }
.card.bread { --good: var(--bread); }
.card.chicken { --good: var(--chicken); }
.card.contraband { --good: var(--contraband); }

.card.selected {
  border-color: var(--good);
  transform: translateY(-3px);
  box-shadow: 0 6px 16px -6px var(--good);
}
.card.selected::after {
  opacity: 0.16;
}
.card.locked {
  opacity: 0.45;
}
@media (hover: hover) {
  .card:not(.locked):hover {
    border-color: var(--good);
  }
}
.card:active {
  transform: scale(0.97);
}

.card-icon {
  font-size: 34px;
  line-height: 1;
}
.card-name {
  font-weight: 700;
  font-size: clamp(0.8rem, 3.5vw, 0.95rem);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  max-width: 100%;
}
.card-stats {
  display: flex;
  flex-direction: column;
  font-size: 0.75rem;
  line-height: 1.35;
  color: var(--muted);
  font-variant-numeric: tabular-nums;
}
.card-stats .gain {
  color: var(--text);
  font-weight: 600;
}
.check {
  position: absolute !important;
  top: 10px;
  right: 8px;
  width: 22px;
  height: 22px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  background: var(--good);
  color: #fff;
  font-size: 13px;
  font-weight: 800;
}

.empty {
  display: grid;
  place-items: center;
  min-height: 266px;
  border: 2px dashed var(--border);
  border-radius: 14px;
  color: var(--muted);
  padding: 16px;
}

.hint {
  margin: 10px 0 0;
  min-height: 1.4em;
  font-size: 0.85rem;
  text-align: center;
  color: var(--accent);
  font-weight: 600;
  opacity: 0;
  transition: opacity 0.2s ease;
}
.hint.show {
  opacity: 1;
}

/* Actions */
.actions {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
}
.btn {
  height: 52px;
  border-radius: 14px;
  border: 1px solid var(--border);
  background: var(--surface);
  color: var(--text);
  font-weight: 700;
  font-size: 1rem;
  box-shadow: var(--shadow);
  transition: transform 0.1s ease, opacity 0.15s ease;
}
.btn:active:not(:disabled) {
  transform: scale(0.96);
}
.btn.primary {
  background: var(--primary);
  border-color: var(--primary);
  color: var(--primary-contrast);
}
.btn.accent {
  background: var(--accent);
  border-color: var(--accent);
  color: var(--accent-contrast);
}
.btn:disabled {
  opacity: 0.4;
  box-shadow: none;
}

/* Ledger */
.row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}
.row-label {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 600;
}
.row-icon {
  font-size: 22px;
  line-height: 1;
}
.money-row {
  padding: 4px 0 14px;
  margin-bottom: 12px;
  border-bottom: 1px solid var(--border);
}
.money-row .row-label {
  font-size: 1.05rem;
}
.goods {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
  gap: 8px;
}
.good {
  padding: 6px 6px 6px 12px;
  border-radius: 12px;
  background: var(--surface-2);
  border-left: 4px solid var(--good, var(--border));
}
.good.apple { --good: var(--apple); }
.good.cheese { --good: var(--cheese); }
.good.bread { --good: var(--bread); }
.good.chicken { --good: var(--chicken); }
.good.contraband { --good: var(--contraband); }

@media (min-width: 560px) {
  .goods {
    grid-template-columns: 1fr 1fr;
  }
}

/* Stepper */
.stepper {
  display: inline-flex;
  align-items: center;
  border: 1px solid var(--border);
  border-radius: 12px;
  background: var(--surface);
  overflow: hidden;
  flex-shrink: 0;
}
.stepper button {
  width: 40px;
  height: 40px;
  border: 0;
  background: transparent;
  color: var(--text);
  font-size: 1.25rem;
  font-weight: 600;
  line-height: 1;
}
.stepper button:active:not(:disabled) {
  background: var(--surface-2);
}
.stepper button:disabled {
  color: var(--muted);
  opacity: 0.4;
}
.stepper input {
  width: 52px;
  height: 40px;
  border: 0;
  border-left: 1px solid var(--border);
  border-right: 1px solid var(--border);
  border-radius: 0;
  background: transparent;
  color: var(--text);
  text-align: center;
  font-size: 16px; /* ≥16px stops iOS zoom on focus */
  font-weight: 700;
  font-variant-numeric: tabular-nums;
  -webkit-appearance: none;
  appearance: textfield;
  -moz-appearance: textfield;
}
.stepper input::-webkit-outer-spin-button,
.stepper input::-webkit-inner-spin-button {
  -webkit-appearance: none;
  margin: 0;
}
.stepper input:focus {
  outline: none;
  background: var(--surface-2);
}
.stepper.big button {
  width: 46px;
  height: 46px;
}
.stepper.big input {
  width: 72px;
  height: 46px;
  font-size: 1.2rem;
}
</style>
