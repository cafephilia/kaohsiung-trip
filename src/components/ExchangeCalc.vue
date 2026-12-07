<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import { KRW_PER_TWD, store } from '../utils'

// 대만달러 ↔ 원화 계산기. 기본 환율은 앱 전체 원화 표시와 같은 값이고, 바꾼 환율은 이 휴대폰에만 저장한다
const RATE_KEY = 'khh-rate'
const MIN_RATE = 10
const MAX_RATE = 100

const saved = Number(store.get(RATE_KEY))
const rate = ref(saved >= MIN_RATE && saved <= MAX_RATE ? saved : KRW_PER_TWD)
const custom = computed(() => rate.value !== KRW_PER_TWD)
const editing = ref(false)
const rateText = ref(String(rate.value))

const twdText = ref('')
const krwText = ref('')
// 마지막으로 입력한 쪽. 환율이 바뀌면 이쪽을 기준으로 반대쪽을 다시 계산한다
const last = ref<'twd' | 'krw'>('twd')

const parse = (s: string) => {
  const n = Number(s.replace(/[,\s]/g, ''))
  return s.trim() && Number.isFinite(n) && n >= 0 ? n : null
}
const fmt = (n: number) => n.toLocaleString('ko-KR', { maximumFractionDigits: 0 })

const fromTwd = () => {
  const n = parse(twdText.value)
  krwText.value = n === null ? '' : fmt(Math.round(n * rate.value))
}
const fromKrw = () => {
  const n = parse(krwText.value)
  twdText.value = n === null ? '' : fmt(Math.round(n / rate.value))
}

const onTwd = (e: Event) => {
  twdText.value = (e.target as HTMLInputElement).value
  last.value = 'twd'
  fromTwd()
}
const onKrw = (e: Event) => {
  krwText.value = (e.target as HTMLInputElement).value
  last.value = 'krw'
  fromKrw()
}
// 입력을 마치면 쉼표를 넣어 읽기 쉽게 한다
const tidy = (which: 'twd' | 'krw') => {
  const field = which === 'twd' ? twdText : krwText
  const n = parse(field.value)
  if (n !== null) field.value = fmt(n)
}

const pick = (twd: number) => {
  twdText.value = fmt(twd)
  last.value = 'twd'
  fromTwd()
}

const rateError = computed(() => {
  const n = parse(rateText.value)
  return n === null || n < MIN_RATE || n > MAX_RATE ? `${MIN_RATE}–${MAX_RATE} 사이 숫자를 넣어요` : ''
})
watch(rateText, () => {
  const n = parse(rateText.value)
  if (n !== null && !rateError.value) rate.value = Math.round(n * 100) / 100
})
watch(rate, r => {
  // 기본값으로 돌리면 빈 값을 저장해 나중에 기본 환율이 바뀌어도 따라가게 한다
  store.set(RATE_KEY, r === KRW_PER_TWD ? '' : String(r))
  if (last.value === 'twd') fromTwd()
  else fromKrw()
})
const reset = () => {
  rateText.value = String(KRW_PER_TWD)
}

const QUICK = [100, 500, 1000, 3000, 5000]
</script>

<template>
  <div class="box fx">
    <label class="fx-row" for="fx-twd">
      <span class="fx-cur">NT$<small>대만달러</small></span>
      <input
        id="fx-twd" class="fx-in" :value="twdText" inputmode="decimal" autocomplete="off" placeholder="0"
        @input="onTwd" @blur="tidy('twd')"
      >
    </label>
    <label class="fx-row" for="fx-krw">
      <span class="fx-cur">₩<small>원</small></span>
      <input
        id="fx-krw" class="fx-in" :value="krwText" inputmode="numeric" autocomplete="off" placeholder="0"
        @input="onKrw" @blur="tidy('krw')"
      >
    </label>
    <div class="fx-quick">
      <button v-for="q in QUICK" :key="q" class="fchip" type="button" @click="pick(q)">NT${{ fmt(q) }}</button>
    </div>

    <div class="fx-rate">
      <span>1 NT$ = <b>{{ rate }}원</b> · {{ custom ? '직접 바꾼 환율' : '기본 환율' }}</span>
      <button class="fx-link" type="button" :aria-expanded="editing" @click="editing = !editing">
        {{ editing ? '닫기' : '환율 바꾸기' }}
      </button>
    </div>
    <div v-if="editing" class="fx-edit">
      <label for="fx-rate">1 NT$ =</label>
      <input id="fx-rate" v-model="rateText" class="fx-in small" inputmode="decimal" autocomplete="off">
      <span>원</span>
      <button v-if="custom" class="btn" type="button" @click="reset">기본값 {{ KRW_PER_TWD }}원으로</button>
      <p class="note">{{ rateError || '환전소나 카드 앱에서 본 환율을 넣어요. 이 휴대폰에만 저장돼요.' }}</p>
    </div>
    <p class="note fx-foot">기본 환율은 환전 수수료를 생각해 1 NT$ ≈ {{ KRW_PER_TWD }}원으로 잡았어요. 앱의 다른 원화 표시도 이 값으로 계산해요.</p>
  </div>
</template>
