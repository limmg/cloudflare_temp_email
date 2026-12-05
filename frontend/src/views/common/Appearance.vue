<script setup>
import { useScopedI18n } from '@/i18n/app'

import { useIsMobile } from '../../utils/composables'
import { useGlobalState } from '../../store'
const props = defineProps({
    showUseSimpleIndex: {
        type: Boolean,
        default: false
    }
})

const {
    mailboxSplitSize, mailListView, mailListPreviewLineClamp, useIframeShowMail, preferShowTextMail, configAutoRefreshInterval,
    globalTabplacement, useSideMargin, useUTCDate, useSimpleIndex, autoLoadRemoteImages
} = useGlobalState()
const isMobile = useIsMobile()

const { t } = useScopedI18n('views.common.Appearance')
</script>

<template>
    <div class="appearance-wrap">
        <div class="appearance-groups">
            <!-- 分组一：布局与列表显示 -->
            <section class="appearance-group apple-glass-panel">
                <div v-if="!isMobile" class="setting-row setting-row--slider">
                    <div class="setting-row__label">{{ t('mailboxSplitSize') }}</div>
                    <div class="setting-row__control setting-row__control--wide">
                        <n-slider v-model:value="mailboxSplitSize" :min="0" :max="0.75" :step="0.01" :marks="{
                            0: '0',
                            0.25: '0.25',
                            0.5: '0.5',
                            0.75: '0.75'
                        }" />
                    </div>
                </div>
                <div v-if="!isMobile" class="setting-row">
                    <div class="setting-row__label">{{ t('mailListView') }}</div>
                    <div class="setting-row__control">
                        <n-switch v-model:value="mailListView" />
                    </div>
                </div>
                <div class="setting-row setting-row--slider">
                    <div class="setting-row__label">{{ t('mailListPreviewLineClamp') }}</div>
                    <div class="setting-row__control setting-row__control--wide">
                        <n-slider v-model:value="mailListPreviewLineClamp" :min="0" :max="5" :step="1" :marks="{
                            0: t('off'),
                            1: '1',
                            2: '2',
                            3: '3',
                            4: '4',
                            5: '5'
                        }" />
                    </div>
                </div>
                <div class="setting-row setting-row--slider">
                    <div class="setting-row__label">{{ t('autoRefreshInterval') }}</div>
                    <div class="setting-row__control setting-row__control--wide">
                        <n-slider v-model:value="configAutoRefreshInterval" :min="30" :max="300" :step="1" :marks="{
                            60: '60', 120: '120', 180: '180', 240: '240'
                        }" />
                    </div>
                </div>
            </section>

            <!-- 分组二：阅读与交互偏好 -->
            <section class="appearance-group apple-glass-panel">
                <div v-if="props.showUseSimpleIndex" class="setting-row">
                    <div class="setting-row__label">{{ t('useSimpleIndex') }}</div>
                    <div class="setting-row__control">
                        <n-switch v-model:value="useSimpleIndex" />
                    </div>
                </div>
                <div class="setting-row">
                    <div class="setting-row__label">{{ t('preferShowTextMail') }}</div>
                    <div class="setting-row__control">
                        <n-switch v-model:value="preferShowTextMail" />
                    </div>
                </div>
                <div class="setting-row">
                    <div class="setting-row__label">{{ t('useIframeShowMail') }}</div>
                    <div class="setting-row__control">
                        <n-switch v-model:value="useIframeShowMail" />
                    </div>
                </div>
                <div class="setting-row">
                    <div class="setting-row__label">{{ t('useUTCDate') }}</div>
                    <div class="setting-row__control">
                        <n-switch v-model:value="useUTCDate" />
                    </div>
                </div>
                <div class="setting-row">
                    <div class="setting-row__label">{{ t('autoLoadRemoteImages') }}</div>
                    <div class="setting-row__control">
                        <n-switch v-model:value="autoLoadRemoteImages" />
                    </div>
                </div>
                <div v-if="!isMobile" class="setting-row">
                    <div class="setting-row__label">{{ t('useSideMargin') }}</div>
                    <div class="setting-row__control">
                        <n-switch v-model:value="useSideMargin" />
                    </div>
                </div>
                <div class="setting-row setting-row--radio">
                    <div class="setting-row__label">{{ t('globalTabplacement') }}</div>
                    <div class="setting-row__control">
                        <n-radio-group v-model:value="globalTabplacement" size="small">
                            <n-radio-button value="top" :label="t('top')" />
                            <n-radio-button value="left" :label="t('left')" />
                            <n-radio-button value="right" :label="t('right')" />
                            <n-radio-button value="bottom" :label="t('bottom')" />
                        </n-radio-group>
                    </div>
                </div>
            </section>
        </div>
    </div>
</template>

<style scoped>
.appearance-wrap {
    display: flex;
    justify-content: center;
    padding: 8px 0 16px;
}

.appearance-groups {
    width: 100%;
    max-width: 780px;
    display: flex;
    flex-direction: column;
    gap: 16px;
    text-align: left;
}

.appearance-group {
    padding: 4px 0;
    overflow: hidden;
}

.setting-row {
    position: relative;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
    min-height: 54px;
    padding: 12px 22px;
    transition: background-color 0.2s var(--apple-ease);
}

.setting-row:hover {
    background-color: var(--apple-surface-subtle);
}

.setting-row:not(:last-child)::after {
    content: '';
    position: absolute;
    left: 22px;
    right: 22px;
    bottom: 0;
    height: 1px;
    background: var(--apple-glass-hairline);
}

.setting-row--slider {
    padding-top: 14px;
    padding-bottom: 24px;
}

.setting-row__label {
    flex: 1 1 auto;
    min-width: 0;
    font-size: 14.5px;
    font-weight: 500;
    color: var(--apple-text-primary);
    line-height: 1.45;
}

.setting-row__control {
    flex: 0 0 auto;
    display: flex;
    align-items: center;
    justify-content: flex-end;
}

.setting-row__control--wide {
    width: min(320px, 48%);
    padding-inline: 8px;
}

@media (max-width: 640px) {
    .setting-row {
        padding: 12px 16px;
        gap: 12px;
    }

    .setting-row:not(:last-child)::after {
        left: 16px;
        right: 16px;
    }

    .setting-row--slider,
    .setting-row--radio {
        flex-direction: column;
        align-items: stretch;
    }

    .setting-row__control--wide {
        width: 100%;
        padding-inline: 4px;
    }

    .setting-row--radio .setting-row__control {
        justify-content: flex-start;
    }
}
</style>
