<script setup>
import { computed, onBeforeUnmount, ref, watch } from 'vue'
import { useScopedI18n } from '@/i18n/app'
import { api } from '../../api'
import { resolveExpiryPayload } from '../../utils'
import BatchExportModal from './BatchExportModal.vue'

const MAX_LOCAL_NAME_LEN = 30
const MAX_DUPLICATE_RETRIES = 5
const DEFAULT_RANDOM_LEN = 8
const LOWER_ALPHA = 'abcdefghijklmnopqrstuvwxyz'
const DIGITS = '0123456789'

const props = defineProps({
    options: { type: Object, required: true },
    addressRegex: { type: RegExp, required: true },
    resultHost: { type: Object, default: null },
    active: { type: Boolean, default: true },
    disabled: Boolean,
})
const emit = defineEmits(['busy'])
const { t } = useScopedI18n('views.admin.BatchCreate')
const { t: createAccountT } = useScopedI18n('views.admin.CreateAccount')
const message = useMessage()

const busy = ref(false)
const batchCount = ref(10)
const nameCharset = ref('alnum')
const randomLength = ref(DEFAULT_RANDOM_LEN)
const namePrefix = ref('')
const nameSuffix = ref('')
const previewNonce = ref(0)

const batchRows = ref([])
const batchCompleted = ref(0)
const batchRequested = ref(0)
const batchError = ref('')
const showExportModal = ref(false)
const displayFormat = ref('dash')

let unmounted = false
onBeforeUnmount(() => { unmounted = true })

const charsetOptions = computed(() => [
    { label: t('charsetAlnum'), value: 'alnum' },
    { label: t('charsetAlpha'), value: 'alpha' },
    { label: t('charsetDigit'), value: 'digit' },
    { label: t('charsetAlphaNum'), value: 'alpha_num' },
])

const displayFormatOptions = computed(() => [
    { label: t('formatDash'), value: 'dash' },
    { label: t('formatComma'), value: 'comma' },
    { label: t('formatSpace'), value: 'space' },
    { label: t('formatAddressOnly'), value: 'address_only' },
])

// 按后端一致的规范化策略清洗前后缀，避免默认正则下大写字母被静默丢弃
const normalizeFragment = (raw) => {
    const trimmed = String(raw || '').trim()
    const isDefaultRegex = props.addressRegex.source === '[^a-z0-9]'
    const cased = isDefaultRegex ? trimmed.toLowerCase() : trimmed
    const filter = new RegExp(props.addressRegex.source, 'g')
    return cased.replace(filter, '')
}

const normalizedPrefix = computed(() => normalizeFragment(namePrefix.value))
const normalizedSuffix = computed(() => normalizeFragment(nameSuffix.value))
const prefixHasInvalidChars = computed(() => {
    const trimmed = namePrefix.value.trim()
    if (!trimmed) return false
    const isDefaultRegex = props.addressRegex.source === '[^a-z0-9]'
    return (isDefaultRegex ? trimmed.toLowerCase() : trimmed) !== normalizedPrefix.value
})
const suffixHasInvalidChars = computed(() => {
    const trimmed = nameSuffix.value.trim()
    if (!trimmed) return false
    const isDefaultRegex = props.addressRegex.source === '[^a-z0-9]'
    return (isDefaultRegex ? trimmed.toLowerCase() : trimmed) !== normalizedSuffix.value
})

const fixedLength = computed(() => normalizedPrefix.value.length + normalizedSuffix.value.length)
const maxRandomLength = computed(() => Math.max(0, MAX_LOCAL_NAME_LEN - fixedLength.value))
const effectiveRandomLength = computed(() => {
    const val = Number(randomLength.value)
    if (!Number.isInteger(val) || val < 1) return 0
    return val
})
const totalNameLength = computed(() => fixedLength.value + effectiveRandomLength.value)

watch(maxRandomLength, (limit) => {
    if (limit >= 1 && Number.isInteger(randomLength.value) && randomLength.value > limit) {
        randomLength.value = limit
    }
})

const filterAlphabet = (chars) => {
    const filter = new RegExp(props.addressRegex.source, 'g')
    return chars.replace(filter, '')
}

const resolvedAlphabets = computed(() => {
    const alpha = filterAlphabet(LOWER_ALPHA)
    const digit = filterAlphabet(DIGITS)
    const alnum = filterAlphabet(LOWER_ALPHA + DIGITS)
    if (nameCharset.value === 'alpha') {
        return { first: alpha, rest: alpha }
    }
    if (nameCharset.value === 'digit') {
        return { first: digit, rest: digit }
    }
    if (nameCharset.value === 'alpha_num') {
        return { first: alpha || alnum, rest: digit || alnum }
    }
    return { first: alnum, rest: alnum }
})

const maxCombinationSpace = computed(() => {
    const len = effectiveRandomLength.value
    const { first, rest } = resolvedAlphabets.value
    if (len < 1 || !first.length || (len > 1 && !rest.length)) return 0
    if (len === 1) return first.length
    const space = first.length * Math.pow(rest.length, len - 1)
    return Number.isFinite(space) ? space : Number.MAX_SAFE_INTEGER
})

const validBatchCount = computed(() => Number.isInteger(batchCount.value)
    && batchCount.value >= 1 && batchCount.value <= 100)

const validNameRule = computed(() =>
    maxRandomLength.value >= 1
    && effectiveRandomLength.value >= 1
    && effectiveRandomLength.value <= maxRandomLength.value
    && totalNameLength.value >= 1
    && totalNameLength.value <= MAX_LOCAL_NAME_LEN
    && maxCombinationSpace.value > 0
)

const insufficientSpace = computed(() =>
    validBatchCount.value && validNameRule.value && maxCombinationSpace.value < batchCount.value
)

const ruleErrorMessage = computed(() => {
    if (maxRandomLength.value < 1) {
        return t('affixTooLong', { max: MAX_LOCAL_NAME_LEN - 1 })
    }
    if (effectiveRandomLength.value < 1 || effectiveRandomLength.value > maxRandomLength.value) {
        return t('invalidRandomLength', { max: maxRandomLength.value })
    }
    if (maxCombinationSpace.value <= 0) {
        return t('batchNameError')
    }
    if (insufficientSpace.value) {
        return t('insufficientSpace', { count: batchCount.value })
    }
    return ''
})

// 使用拒绝采样避免取模偏差，保证短随机名分布均匀
const pickRandomChar = (alphabet) => {
    const len = alphabet.length
    const limit = Math.floor(256 / len) * len
    const buf = new Uint8Array(1)
    while (true) {
        crypto.getRandomValues(buf)
        if (buf[0] < limit) {
            return alphabet[buf[0] % len]
        }
    }
}

const buildRandomName = () => {
    const len = effectiveRandomLength.value
    const { first, rest } = resolvedAlphabets.value
    if (len < 1 || !first.length || (len > 1 && !rest.length)) return ''
    let core = pickRandomChar(first)
    for (let i = 1; i < len; i++) {
        core += pickRandomChar(rest)
    }
    const candidate = `${normalizedPrefix.value}${core}${normalizedSuffix.value}`
    const filter = new RegExp(props.addressRegex.source, 'g')
    const cleaned = candidate.replace(filter, '').slice(0, MAX_LOCAL_NAME_LEN)
    return cleaned.length === totalNameLength.value ? cleaned : ''
}

const previewSample = computed(() => {
    // 依赖 previewNonce 以支持手动换一个样例预览
    void previewNonce.value
    if (!validNameRule.value) return ''
    const sampleName = buildRandomName()
    if (!sampleName) return ''
    const globalPrefix = props.options.globalPrefix || ''
    const domain = props.options.domain || 'example.com'
    const domainDisplay = props.options.enableRandomSubdomain ? `<random>.${domain}` : domain
    return `${globalPrefix}${sampleName}@${domainDisplay}`
})

const isDuplicateAddressError = (error) => {
    const msg = String(error?.message || '').toLowerCase()
    return msg.includes('already exists')
        || msg.includes('unique constraint')
        || msg.includes('已存在')
        || msg.includes('duplicate')
}

const createBatch = async () => {
    if (busy.value || props.disabled) return
    if (!validBatchCount.value) {
        message.error(t('batchValidation'))
        return
    }
    if (!validNameRule.value || insufficientSpace.value) {
        message.error(ruleErrorMessage.value || t('batchNameError'))
        return
    }
    const count = batchCount.value
    const { expiryMode, customExpiresAt, globalPrefix: _globalPrefix, ...options } = props.options
    if (!resolveExpiryPayload(expiryMode, customExpiresAt)) {
        batchError.value = createAccountT('invalidExpiryDateTime')
        message.error(createAccountT('invalidExpiryDateTime'))
        return
    }
    batchCompleted.value = 0
    batchRequested.value = count
    batchError.value = ''
    const usedNames = new Set()
    busy.value = true
    emit('busy', true)
    try {
        for (let i = 0; i < count && !unmounted; i++) {
            const expiry = resolveExpiryPayload(expiryMode, customExpiresAt)
            if (!expiry) {
                throw new Error(createAccountT('invalidExpiryDateTime'))
            }
            let created = null
            for (let attempt = 0; attempt < MAX_DUPLICATE_RETRIES && !unmounted; attempt++) {
                let name = ''
                for (let genTry = 0; genTry < 20; genTry++) {
                    const candidate = buildRandomName()
                    if (candidate && !usedNames.has(candidate)) {
                        name = candidate
                        break
                    }
                }
                if (!name) {
                    throw new Error(t('batchNameError'))
                }
                usedNames.add(name)
                try {
                    created = await api.fetch('/admin/new_address', {
                        method: 'POST',
                        body: JSON.stringify({ ...options, name, ...expiry }),
                        showLoading: false,
                    })
                    break
                } catch (err) {
                    if (attempt < MAX_DUPLICATE_RETRIES - 1 && isDuplicateAddressError(err)) {
                        continue
                    }
                    throw err
                }
            }
            if (unmounted || !created) break
            batchRows.value.push({
                address: created.address,
                password: created.password || '',
                jwt: created.jwt,
            })
            batchCompleted.value++
        }
    } catch (error) {
        if (!unmounted) batchError.value = error.message || 'error'
    } finally {
        busy.value = false
        if (!unmounted) emit('busy', false)
    }
}

const clearBatch = () => {
    if (busy.value) return
    batchRows.value = []
    batchCompleted.value = 0
    batchRequested.value = 0
    batchError.value = ''
}

const buildLoginUrl = (jwt) => `${window.location.origin}/?jwt=${encodeURIComponent(jwt)}`

const formattedResultText = computed(() => {
    if (!batchRows.value.length) return ''
    return batchRows.value.map((row) => {
        if (displayFormat.value === 'address_only') {
            return row.address
        }
        const secret = row.password || buildLoginUrl(row.jwt)
        if (displayFormat.value === 'comma') {
            return `${row.address},${secret}`
        }
        if (displayFormat.value === 'space') {
            return `${row.address} ${secret}`
        }
        return `${row.address}----${secret}`
    }).join('\n')
})

const copyResults = async () => {
    if (!formattedResultText.value) return
    try {
        if (navigator.clipboard?.writeText) {
            await navigator.clipboard.writeText(formattedResultText.value)
        } else {
            const textarea = document.createElement('textarea')
            textarea.value = formattedResultText.value
            textarea.style.position = 'fixed'
            textarea.style.opacity = '0'
            document.body.appendChild(textarea)
            textarea.select()
            document.execCommand('copy')
            textarea.remove()
        }
        message.success(t('copySuccess'))
    } catch (error) {
        message.error(error?.message || 'error')
    }
}
</script>

<template>
    <div class="batch-create-form">
        <BatchExportModal v-model:show="showExportModal" :rows="batchRows" />

        <n-form-item-row :label="t('batchCount')">
            <n-input-number v-model:value="batchCount" :min="1" :max="100" :disabled="busy || disabled"
                :show-button="false" :input-props="{ 'aria-label': t('batchCount') }" style="width: 100%;" />
        </n-form-item-row>

        <div class="name-rule-box">
            <div class="name-rule-box__header">
                <span class="name-rule-box__title">{{ t('nameRuleTitle') }}</span>
                <n-tag size="small" :bordered="false" :type="validNameRule ? 'info' : 'error'">
                    {{ t('totalLength', { current: totalNameLength, max: MAX_LOCAL_NAME_LEN }) }}
                </n-tag>
            </div>

            <div class="name-rule-grid">
                <n-form-item-row :label="t('charset')">
                    <n-select v-model:value="nameCharset" :options="charsetOptions" :disabled="busy || disabled" />
                </n-form-item-row>
                <n-form-item-row :label="t('randomLength')">
                    <n-input-number v-model:value="randomLength" :min="1" :max="Math.max(1, maxRandomLength)"
                        :disabled="busy || disabled || maxRandomLength < 1" style="width: 100%;" />
                </n-form-item-row>
                <n-form-item-row :label="t('namePrefix')"
                    :validation-status="prefixHasInvalidChars ? 'warning' : undefined"
                    :feedback="prefixHasInvalidChars ? t('affixFilteredTip', { value: normalizedPrefix || '-' }) : undefined">
                    <n-input v-model:value="namePrefix" :disabled="busy || disabled"
                        :placeholder="t('namePrefixPlaceholder')" clearable />
                </n-form-item-row>
                <n-form-item-row :label="t('nameSuffix')"
                    :validation-status="suffixHasInvalidChars ? 'warning' : undefined"
                    :feedback="suffixHasInvalidChars ? t('affixFilteredTip', { value: normalizedSuffix || '-' }) : undefined">
                    <n-input v-model:value="nameSuffix" :disabled="busy || disabled"
                        :placeholder="t('nameSuffixPlaceholder')" clearable />
                </n-form-item-row>
            </div>

            <div v-if="previewSample" class="name-preview-bar">
                <span class="name-preview-bar__label">{{ t('namePreview') }}</span>
                <code class="name-preview-bar__code">{{ previewSample }}</code>
                <n-button text size="tiny" type="primary" :disabled="busy" @click="previewNonce++">
                    {{ t('refreshPreview') }}
                </n-button>
            </div>
            <n-alert v-if="ruleErrorMessage" type="warning" :show-icon="false" :bordered="false" class="rule-alert">
                {{ ruleErrorMessage }}
            </n-alert>
        </div>

        <n-button @click="createBatch" type="primary" size="large" block :loading="busy"
            :disabled="busy || disabled || !validBatchCount || !validNameRule || insufficientSpace">
            {{ t('createBatch') }}
        </n-button>

        <div class="batch-status-row">
            <span>{{ t('batchProgress', { completed: batchCompleted, requested: batchRequested }) }}</span>
            <span>{{ t('batchTotal', { count: batchRows.length }) }}</span>
        </div>

        <n-alert v-if="batchError" type="error" style="margin-top: 10px;">
            {{ t('batchStopped') }} {{ batchError }}
        </n-alert>

        <Teleport v-if="resultHost" :to="resultHost">
            <n-card v-show="active" :bordered="false" embedded class="batch-result-card">
                <div class="batch-result-header">
                    <div class="batch-result-header__title-wrap">
                        <span class="batch-result-header__title">{{ t('resultPanelTitle') }}</span>
                        <n-tag size="small" :bordered="false" type="info">
                            {{ batchRows.length }}
                        </n-tag>
                    </div>
                    <n-select v-model:value="displayFormat" :options="displayFormatOptions" size="small"
                        class="batch-format-select" />
                </div>

                <n-space :size="8" class="batch-result-actions">
                    <n-button size="small" type="primary" secondary :disabled="!batchRows.length" @click="copyResults">
                        {{ t('copyResults') }}
                    </n-button>
                    <n-button size="small" secondary @click="showExportModal = true" :disabled="busy || !batchRows.length">
                        {{ t('exportCsv') }}
                    </n-button>
                    <n-button size="small" tertiary @click="clearBatch" :disabled="busy || !batchRows.length">
                        {{ t('clearResults') }}
                    </n-button>
                </n-space>

                <n-input :value="formattedResultText" type="textarea" readonly
                    :placeholder="t('resultTextareaPlaceholder')"
                    :autosize="{ minRows: 12, maxRows: 22 }"
                    class="batch-result-textarea" />

                <p class="batch-security-tip">{{ t('batchSecurity') }}</p>
            </n-card>
        </Teleport>
    </div>
</template>

<style scoped>
.batch-create-form {
    margin-top: 4px;
}

.name-rule-box {
    margin: 4px 0 16px;
    padding: 14px 16px 12px;
    border-radius: 16px;
    background: var(--apple-surface-subtle);
    border: 1px solid var(--apple-glass-hairline);
}

.name-rule-box__header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    margin-bottom: 10px;
}

.name-rule-box__title {
    font-size: 13.5px;
    font-weight: 600;
    color: var(--apple-text-primary);
}

.name-rule-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 4px 12px;
}

.name-preview-bar {
    display: flex;
    align-items: center;
    gap: 8px;
    margin-top: 6px;
    padding: 8px 12px;
    border-radius: 12px;
    background: var(--apple-glass-bg);
    border: 1px solid var(--apple-glass-hairline);
}

.name-preview-bar__label {
    flex: 0 0 auto;
    font-size: 12.5px;
    color: var(--apple-text-secondary);
}

.name-preview-bar__code {
    flex: 1 1 auto;
    min-width: 0;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
    font-size: 12.5px;
    font-family: "SF Mono", ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    color: var(--apple-accent);
}

.rule-alert {
    margin-top: 10px;
}

.batch-status-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    margin-top: 12px;
    font-size: 13px;
    color: var(--apple-text-secondary);
    font-variant-numeric: tabular-nums;
}

.batch-result-card {
    width: 100%;
}

.batch-result-header {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    margin-bottom: 12px;
}

.batch-result-header__title-wrap {
    display: inline-flex;
    align-items: center;
    gap: 8px;
}

.batch-result-header__title {
    font-size: 15px;
    font-weight: 600;
    color: var(--apple-text-primary);
}

.batch-format-select {
    width: 170px;
}

.batch-result-actions {
    margin-bottom: 12px;
}

.batch-result-textarea :deep(textarea) {
    font-family: "SF Mono", ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    font-size: 12.5px;
    line-height: 1.65;
    white-space: pre;
    overflow-x: auto;
}

.batch-security-tip {
    margin: 12px 0 0;
    font-size: 12.5px;
    line-height: 1.55;
    color: var(--apple-text-tertiary);
}

@media (max-width: 520px) {
    .name-rule-grid {
        grid-template-columns: 1fr;
    }

    .batch-format-select {
        width: 100%;
    }
}
</style>
