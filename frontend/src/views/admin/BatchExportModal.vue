<script setup>
import { computed, ref, watch } from 'vue'
import { useScopedI18n } from '@/i18n/app'
import { useGlobalState } from '../../store'

const props = defineProps({
    show: {
        type: Boolean,
        default: false,
    },
    rows: {
        type: Array,
        default: () => [],
    },
})

const emit = defineEmits(['update:show'])
const { t } = useScopedI18n('views.admin.BatchExportModal')
const { openSettings } = useGlobalState()

const modalShow = computed({
    get: () => props.show,
    set: (value) => emit('update:show', value),
})

const mode = ref('spreadsheet')
const hasPasswordRows = computed(() => props.rows.some((row) => Boolean(row.password)))
const includePassword = ref(true)
const includeLoginUrl = ref(true)

watch(() => props.show, (visible) => {
    if (!visible) return
    includePassword.value = hasPasswordRows.value
    includeLoginUrl.value = !hasPasswordRows.value || !openSettings.value.addressPasswordLoginOnly
})

const quote = (value, spreadsheetSafe) => {
    let text = String(value ?? '')
    // Leading ' keeps spreadsheets from evaluating a cell (e.g. an =PREFIX address) as a formula.
    if (spreadsheetSafe) text = text.replace(/^[=+\-@\t\r]/, "'$&")
    return `"${text.replace(/"/g, '""')}"`
}

const download = () => {
    if (!props.rows.length) return
    const spreadsheetSafe = mode.value === 'spreadsheet'
    const exportPassword = hasPasswordRows.value && includePassword.value
    const exportLoginUrl = !hasPasswordRows.value || includeLoginUrl.value
    const headers = ['address']
    if (exportPassword) headers.push('password')
    if (exportLoginUrl) headers.push('login_url')

    const rows = [
        headers,
        ...props.rows.map((row) => {
            const cells = [row.address]
            if (exportPassword) cells.push(row.password || '')
            if (exportLoginUrl) cells.push(`${window.location.origin}/?jwt=${encodeURIComponent(row.jwt)}`)
            return cells
        }),
    ]
    const csv = rows.map(row => row.map(value => quote(value, spreadsheetSafe)).join(',')).join('\r\n')
    const url = URL.createObjectURL(new Blob([csv], { type: 'text/csv;charset=utf-8;' }))
    const link = document.createElement('a')
    link.href = url
    const baseName = exportPassword ? 'mailboxes' : 'mailbox-login-links'
    link.download = spreadsheetSafe ? `${baseName}.csv` : `${baseName}-raw.csv`
    document.body.appendChild(link)
    link.click()
    link.remove()
    setTimeout(() => URL.revokeObjectURL(url), 1000)
}
</script>

<template>
    <n-modal v-model:show="modalShow" preset="card" :title="t('title')"
        style="width: min(560px, calc(100vw - 32px));">
        <div v-if="hasPasswordRows" class="export-columns-box">
            <div class="export-columns-title">{{ t('exportColumns') }}</div>
            <n-space>
                <n-checkbox :checked="true" disabled>{{ t('columnAddress') }}</n-checkbox>
                <n-checkbox v-model:checked="includePassword">{{ t('columnPassword') }}</n-checkbox>
                <n-checkbox v-model:checked="includeLoginUrl">{{ t('columnLoginUrl') }}</n-checkbox>
            </n-space>
        </div>
        <n-radio-group v-model:value="mode" name="batch-export-format">
            <n-space vertical>
                <n-radio value="spreadsheet">{{ t('spreadsheet') }}</n-radio>
                <n-text depth="3">{{ t('spreadsheetTip') }}</n-text>
                <n-radio value="raw">{{ t('raw') }}</n-radio>
                <n-text depth="3">{{ t('rawTip') }}</n-text>
            </n-space>
        </n-radio-group>
        <template #footer>
            <n-space justify="end">
                <n-button @click="modalShow = false">{{ t('close') }}</n-button>
                <n-button type="primary" :disabled="!rows.length" @click="download">
                    {{ t('download') }}
                </n-button>
            </n-space>
        </template>
    </n-modal>
</template>

<style scoped>
.export-columns-box {
    margin-bottom: 16px;
    padding: 12px 14px;
    border-radius: 12px;
    background: var(--apple-surface-subtle);
    border: 1px solid var(--apple-glass-hairline);
}

.export-columns-title {
    margin-bottom: 8px;
    font-size: 13px;
    font-weight: 600;
    color: var(--apple-text-primary);
}
</style>
