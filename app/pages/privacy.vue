<script setup lang="ts">
// Nội dung chép từ https://tasco-tmaps.web.app/chinh-sach-bao-mat.html
import privacyHtml from '~/assets/legal/privacy.html?raw'

usePageSeo({
  title: 'Chính sách bảo mật | VMAP',
  description: 'Chính sách bảo mật của ứng dụng VMAP: thông tin được thu thập, mục đích sử dụng dữ liệu vị trí, bên thứ ba và quyền của bạn.'
})
</script>

<template>
  <main class="mx-auto flex max-w-200 flex-col gap-5 px-gutter pt-35 pb-section md:gap-6 md:pt-40">
    <!-- Framer "Privacy page": cùng khung với Legal document (maxW 800), gap 20 / 24 / 24 -->
    <p class="font-mono text-eyebrow font-medium text-accent uppercase">
      Legal
    </p>
    <h1 class="text-display-lg text-fg">
      Chính sách bảo mật
    </h1>
    <p class="text-body-md text-fg-muted">
      Áp dụng cho ứng dụng <strong class="font-bold text-fg">VMAP</strong> - hiệu lực từ 07/09/2026. Cập nhật lần cuối: 07/09/2026.
    </p>
    <LegalDocumentBody
      :html="privacyHtml"
      class="flex flex-col gap-4 [&_h2]:mt-6 [&_li]:mt-1.5 [&_ul]:list-disc [&_ul]:pl-6"
    />
  </main>
</template>
