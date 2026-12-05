<script setup>
import { useScopedI18n } from '@/i18n/app'
import { useGlobalState } from '../store'
import DOMPurify from 'dompurify'
const { openSettings } = useGlobalState()


const { t } = useScopedI18n('views.Footer')

</script>

<template>
    <footer class="app-footer">
        <div class="app-footer__inner">
            <n-space justify="center" :size="10">
                <n-text depth="3" class="app-footer__text">
                    {{ t('copyright') }} © 2023-{{ new Date().getFullYear() }}
                </n-text>
                <n-text v-if="openSettings.copyright" depth="3" class="app-footer__text">
                    <div v-html="DOMPurify.sanitize(openSettings.copyright)"></div>
                </n-text>
            </n-space>
        </div>
    </footer>
</template>


<style scoped>
.app-footer {
    margin-top: 8px;
    border-top: 1px solid var(--apple-glass-hairline);
}

.app-footer__inner {
    text-align: center;
    padding: 16px 12px 10px;
}

.app-footer__text {
    font-size: 12.5px;
    color: var(--apple-text-tertiary);
}
</style>
