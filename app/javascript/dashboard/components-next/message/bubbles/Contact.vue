<script setup>
import { computed } from 'vue';
import { useAlert } from 'dashboard/composables';
import { useStore } from 'dashboard/composables/store';
import { useI18n } from 'vue-i18n';
import { useMessageContext } from '../provider.js';
import BaseAttachmentBubble from './BaseAttachment.vue';

import {
  DuplicateContactException,
  ExceptionWithMessage,
} from 'shared/helpers/CustomErrors';

const { attachments } = useMessageContext();

const $store = useStore();
const { t } = useI18n();

const attachment = computed(() => {
  return attachments.value[0];
});

// WhatsApp can send the same number more than once for a single contact
const phoneNumbers = computed(() => {
  const numbers = new Map();
  attachments.value.forEach(({ fallbackTitle }) => {
    const label = fallbackTitle ?? '';
    const digits = label.replace(/\D/g, '');
    const key = digits || label;
    if (!numbers.has(key)) numbers.set(key, { label, digits });
  });
  return [...numbers.values()];
});

const hasMultipleNumbers = computed(() => phoneNumbers.value.length > 1);

const contactName = computed(() => {
  const { meta } = attachment.value ?? {};
  const { firstName, lastName } = meta ?? {};
  return `${firstName ?? ''} ${lastName ?? ''}`.trim();
});

function getContactObject(digits) {
  return {
    name: contactName.value,
    phone_number: `+${digits}`,
  };
}

async function filterContactByNumber(searchCandidate) {
  const query = {
    attribute_key: 'phone_number',
    filter_operator: 'equal_to',
    values: [searchCandidate],
    attribute_model: 'standard',
    custom_attribute_type: '',
  };

  const queryPayload = { payload: [query] };
  const contacts = await $store.dispatch('contacts/filter', {
    queryPayload,
    resetState: false,
  });
  return contacts.shift();
}

function openContactNewTab(contactId) {
  const accountId = window.location.pathname.split('/')[3];
  const url = `/app/accounts/${accountId}/contacts/${contactId}`;
  window.open(url, '_blank');
}

async function addContact(digits) {
  try {
    let contact = await filterContactByNumber(digits);
    if (!contact) {
      contact = await $store.dispatch(
        'contacts/create',
        getContactObject(digits)
      );
      useAlert(t('CONTACT_FORM.SUCCESS_MESSAGE'));
    }
    openContactNewTab(contact.id);
  } catch (error) {
    if (error instanceof DuplicateContactException) {
      if (error.data.includes('phone_number')) {
        useAlert(t('CONTACT_FORM.FORM.PHONE_NUMBER.DUPLICATE'));
      }
    } else if (error instanceof ExceptionWithMessage) {
      useAlert(error.data);
    } else {
      useAlert(t('CONTACT_FORM.ERROR_MESSAGE'));
    }
  }
}

const action = computed(() => {
  const [{ digits }] = phoneNumbers.value;
  if (hasMultipleNumbers.value || !digits) return null;

  return {
    label: t('CONVERSATION.SAVE_CONTACT'),
    onClick: () => addContact(digits),
  };
});
</script>

<template>
  <BaseAttachmentBubble
    icon="i-teenyicons-user-circle-solid"
    icon-bg-color="bg-[#D6409F]"
    sender-translation-key="CONVERSATION.SHARED_ATTACHMENT.CONTACT"
    :title="contactName"
    :content="phoneNumbers[0].label"
    :action="action"
  >
    <template v-if="hasMultipleNumbers" #default>
      <div v-if="contactName" class="truncate text-sm text-n-slate-12">
        {{ contactName }}
      </div>
      <div
        v-for="{ label, digits } in phoneNumbers"
        :key="digits || label"
        class="flex items-center justify-between gap-3 text-sm"
      >
        <span class="truncate text-n-slate-11">{{ label }}</span>
        <button
          v-if="digits"
          class="shrink-0 bg-n-solid-3 px-2 py-1 rounded-lg text-xs border border-n-container"
          @click="addContact(digits)"
        >
          {{ t('CONVERSATION.SAVE_CONTACT') }}
        </button>
      </div>
    </template>
  </BaseAttachmentBubble>
</template>
