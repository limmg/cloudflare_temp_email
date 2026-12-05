<script setup>
import { ref, onMounted, watch } from 'vue';
import { useScopedI18n } from '@/i18n/app'

import { useGlobalState } from '../../store'
import { api } from '../../api'
import MailBox from '../../components/MailBox.vue';

const { adminMailTabAddress } = useGlobalState()

const { t } = useScopedI18n('views.admin.Mails')

const mailBoxKey = ref("")

const queryMail = () => {
    adminMailTabAddress.value = adminMailTabAddress.value.trim();
    mailBoxKey.value = Date.now();
}

const fetchMailData = async (limit, offset) => {
    return await api.fetch(
        `/admin/mails`
        + `?limit=${limit}`
        + `&offset=${offset}`
        + (adminMailTabAddress.value ? `&address=${adminMailTabAddress.value}` : '')
    );
}

const deleteMail = async (curMailId) => {
    await api.fetch(`/admin/mails/${curMailId}`, { method: 'DELETE' });
};
</script>

<template>
    <div class="admin-mails-wrap">
        <div class="admin-mails-search apple-glass-bar">
            <n-input-group class="admin-mails-search__group">
                <n-input v-model:value="adminMailTabAddress" :placeholder="t('addressQueryTip')"
                    @keydown.enter="queryMail" clearable />
                <n-button @click="queryMail" type="primary">
                    {{ t('query') }}
                </n-button>
            </n-input-group>
        </div>
        <MailBox :key="mailBoxKey" :enableUserDeleteEmail="true" :fetchMailData="fetchMailData"
            :deleteMail="deleteMail" :showFilterInput="true" />
    </div>
</template>

<style scoped>
.admin-mails-wrap {
    margin-top: 6px;
}

.admin-mails-search {
    padding: 10px 14px;
    margin-bottom: 12px;
}

.admin-mails-search__group :deep(.n-input) {
    border-top-left-radius: 9999px !important;
    border-bottom-left-radius: 9999px !important;
}

.admin-mails-search__group :deep(.n-button) {
    border-top-right-radius: 9999px !important;
    border-bottom-right-radius: 9999px !important;
    padding-inline: 18px;
}
</style>
