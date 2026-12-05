<script setup>
import { ref, h, computed, onMounted, onBeforeUnmount } from 'vue'
import { useScopedI18n } from '@/i18n/app'
import { useHead } from '@unhead/vue'
import { useRoute, useRouter, RouterLink } from 'vue-router'
import { useIsMobile } from '../utils/composables'
import {
    DarkModeFilled, LightModeFilled, MenuFilled,
    AdminPanelSettingsFilled, MonitorHeartFilled,
    KeyboardArrowDownOutlined
} from '@vicons/material'
import { Envelope, Language, User } from '@vicons/fa'

import { useGlobalState } from '../store'
import { api } from '../api'
import { getRouterPathWithLang, hashPassword } from '../utils'
import { DEFAULT_LOCALE, isSupportedLocale, replaceLocaleInFullPath } from '../i18n/utils'
import { getLocaleLabel, SUPPORTED_LOCALES } from '../i18n/locale-registry'
import Turnstile from '../components/Turnstile.vue'
import { NButton, NIcon } from 'naive-ui'

const message = useMessage()
const notification = useNotification()

const {
    toggleDark, isDark, isTelegram, showAdminPage, showUserSystem,
    showAuth, auth, loading, openSettings, preferredLocale, userSettings
} = useGlobalState()
const route = useRoute()
const router = useRouter()
const isMobile = useIsMobile()

const showMobileMenu = ref(false)
const menuValue = computed(() => {
    if (route.path.includes("user")) return "user";
    if (route.path.includes("admin")) return "admin";
    return "home";
});

const cfToken = ref('')
const turnstileRef = ref(null)

const authFunc = async () => {
    try {
        await api.fetch('/open_api/site_login', {
            method: 'POST',
            body: JSON.stringify({
                password: await hashPassword(auth.value),
                cf_token: cfToken.value
            })
        });
        location.reload()
    } catch (error) {
        message.error(error.message || "error");
        turnstileRef.value?.refresh?.();
    }
}

const languageOptions = SUPPORTED_LOCALES.map((locale) => ({
    label: getLocaleLabel(locale),
    value: locale,
    key: locale,
}))

const currentLocaleLabel = computed(() => {
    return languageOptions.find(opt => opt.value === locale.value)?.label || locale.value;
});

const { t, locale } = useScopedI18n('views.Header')

const changeLocale = async (lang) => {
    if (!isSupportedLocale(lang)) {
        return;
    }

    const currentFullPath = route.fullPath;
    const targetFullPath = replaceLocaleInFullPath(currentFullPath, lang);

    if (lang === locale.value && targetFullPath === currentFullPath) {
        showMobileMenu.value = false;
        return;
    }

    if (lang === DEFAULT_LOCALE) {
        preferredLocale.value = DEFAULT_LOCALE;
    }

    let localeSwitched = false;
    try {
        await router.push({ path: targetFullPath, force: true });
        localeSwitched = router.currentRoute.value.fullPath === targetFullPath;
        if (!localeSwitched) {
            await router.replace({ path: targetFullPath, force: true });
            localeSwitched = router.currentRoute.value.fullPath === targetFullPath;
        }
    } catch (error) {
        console.error('Failed to switch locale', error);
    } finally {
        showMobileMenu.value = false;
    }

    if (localeSwitched) preferredLocale.value = lang;
}

const menuOptions = computed(() => [
    {
        label: () => h(NButton,
            {
                text: true,
                size: "small",
                type: menuValue.value == "home" ? "primary" : "default",
                style: "width: 100%",
                onClick: async () => {
                    await router.push(getRouterPathWithLang('/', locale.value));
                    showMobileMenu.value = false;
                }
            },
            {
                default: () => t('mailbox'),
                icon: () => h(NIcon, { component: Envelope })
            }),
        key: "home"
    },
    {
        label: () => h(
            NButton,
            {
                text: true,
                size: "small",
                type: menuValue.value == "user" ? "primary" : "default",
                style: "width: 100%",
                onClick: async () => {
                    await router.push(getRouterPathWithLang("/user", locale.value));
                    showMobileMenu.value = false;
                }
            },
            {
                default: () => t('userCenter'),
                icon: () => h(NIcon, { component: User }),
            }
        ),
        key: "user",
        show: showUserSystem.value && !isTelegram.value
    },
    {
        label: () => h(
            NButton,
            {
                text: true,
                size: "small",
                type: menuValue.value == "admin" ? "primary" : "default",
                style: "width: 100%",
                onClick: async () => {
                    loading.value = true;
                    await router.push(getRouterPathWithLang('/admin', locale.value));
                    loading.value = false;
                    showMobileMenu.value = false;
                }
            },
            {
                default: () => t('admin'),
                icon: () => h(NIcon, { component: AdminPanelSettingsFilled }),
            }
        ),
        show: showAdminPage.value,
        key: "admin"
    },
    {
        label: () => h(
            NButton,
            {
                text: true,
                size: "small",
                style: "width: 100%",
                onClick: () => { toggleDark(); showMobileMenu.value = false; }
            },
            {
                default: () => isDark.value ? t('light') : t('dark'),
                icon: () => h(
                    NIcon, { component: isDark.value ? LightModeFilled : DarkModeFilled }
                )
            }
        ),
        key: "theme"
    },
    {
        label: () => h(
            NButton,
            {
                text: true,
                size: "small",
                style: "width: 100%",
                tag: "a",
                target: "_blank",
                href: openSettings.value?.statusUrl,
            },
            {
                default: () => t('status'),
                icon: () => h(NIcon, { component: MonitorHeartFilled })
            }
        ),
        show: !!openSettings.value?.statusUrl,
        key: "status"
    }
]);

useHead({
    title: () => openSettings.value.title || t('title'),
    meta: [
        { name: "description", content: openSettings.value.description || t('title') },
    ]
});

const logoClickCount = ref(0);
const logoClick = async () => {
    if (route.path.includes("admin")) {
        logoClickCount.value = 0;
        return;
    }
    if (logoClickCount.value >= 5) {
        logoClickCount.value = 0;
        message.info("Change to admin Page");
        loading.value = true;
        await router.push(getRouterPathWithLang('/admin', locale.value));
        loading.value = false;
    } else {
        logoClickCount.value++;
    }
    if (logoClickCount.value > 0) {
        message.info(`Click ${5 - logoClickCount.value + 1} times to enter the admin page`);
    }
}

const headerShellRef = ref(null)
const starlightCanvasRef = ref(null)
const isHeaderHovered = ref(false)

// 顶栏鼠标扫过时的从左往右星光流动引擎（静止时自动休眠，零持续开销）
const starlightState = {
    rafId: 0,
    particles: [],
    width: 0,
    height: 0,
    dpr: 1,
    lastTime: 0,
    spawnAcc: 0,
    pointerX: -1,
    pointerY: -1,
    sweepProgress: -1,
    resizeObserver: null,
}

const LIGHT_STAR_COLORS = [
    [0, 122, 255],
    [14, 165, 233],
    [99, 102, 241],
    [168, 85, 247],
    [245, 158, 11],
]

const DARK_STAR_COLORS = [
    [96, 165, 250],
    [103, 232, 249],
    [196, 181, 253],
    [255, 255, 255],
    [253, 224, 71],
]

const prefersReducedMotion = () =>
    typeof window !== 'undefined' && window.matchMedia?.('(prefers-reduced-motion: reduce)').matches

const syncStarlightCanvasSize = () => {
    const shell = headerShellRef.value
    const canvas = starlightCanvasRef.value
    if (!shell || !canvas) return
    const rect = shell.getBoundingClientRect()
    const dpr = Math.min(window.devicePixelRatio || 1, 2)
    starlightState.width = rect.width
    starlightState.height = rect.height
    starlightState.dpr = dpr
    canvas.width = Math.max(1, Math.floor(rect.width * dpr))
    canvas.height = Math.max(1, Math.floor(rect.height * dpr))
}

const createStarParticle = (originX = null, originY = null, burst = false) => {
    const w = starlightState.width || 800
    const h = starlightState.height || 50
    const palette = isDark.value ? DARK_STAR_COLORS : LIGHT_STAR_COLORS
    const color = palette[Math.floor(Math.random() * palette.length)]
    // 默认从左侧及中左段流向右方，光标扫过时在鼠标附近激起细碎星尘并向右飘散
    const x = originX !== null
        ? originX + (Math.random() - 0.5) * (burst ? 26 : 16)
        : Math.random() * (w * 0.42) - 10
    const y = originY !== null
        ? originY + (Math.random() - 0.5) * (burst ? 20 : 12)
        : 6 + Math.random() * Math.max(12, h - 12)
    return {
        x,
        y,
        vx: (burst ? 62 : 90) + Math.random() * (burst ? 95 : 120),
        vy: (Math.random() - 0.5) * 12,
        radius: burst ? (0.65 + Math.random() * 0.75) : (0.7 + Math.random() * 0.85),
        sparkle: Math.random() > 0.5,
        life: 0,
        maxLife: (burst ? 1.0 : 1.7) + Math.random() * 1.1,
        phase: Math.random() * Math.PI * 2,
        twinkleSpeed: 5 + Math.random() * 5,
        color,
    }
}

const drawFourPointStar = (ctx, x, y, r) => {
    const inner = r * 0.32
    ctx.beginPath()
    ctx.moveTo(x, y - r)
    ctx.quadraticCurveTo(x + inner * 0.6, y - inner * 0.6, x + r, y)
    ctx.quadraticCurveTo(x + inner * 0.6, y + inner * 0.6, x, y + r)
    ctx.quadraticCurveTo(x - inner * 0.6, y + inner * 0.6, x - r, y)
    ctx.quadraticCurveTo(x - inner * 0.6, y - inner * 0.6, x, y - r)
    ctx.closePath()
    ctx.fill()
}

const renderStarlightFrame = (timestamp) => {
    const canvas = starlightCanvasRef.value
    if (!canvas) {
        starlightState.rafId = 0
        return
    }
    const ctx = canvas.getContext('2d')
    if (!ctx) {
        starlightState.rafId = 0
        return
    }

    const dt = starlightState.lastTime
        ? Math.min(0.05, (timestamp - starlightState.lastTime) / 1000)
        : 0.016
    starlightState.lastTime = timestamp

    const { width, height, dpr } = starlightState
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0)
    ctx.clearRect(0, 0, width, height)

    // 鼠标停留在顶栏时持续从左向右注入星光流
    if (isHeaderHovered.value) {
        starlightState.spawnAcc += dt * 34
        while (starlightState.spawnAcc >= 1) {
            starlightState.spawnAcc -= 1
            if (starlightState.particles.length < 72) {
                starlightState.particles.push(createStarParticle())
            }
        }
        if (starlightState.sweepProgress >= 0 && starlightState.sweepProgress < 1.35) {
            starlightState.sweepProgress += dt * 0.85
        }
    } else if (starlightState.sweepProgress >= 0) {
        starlightState.sweepProgress += dt * 1.1
        if (starlightState.sweepProgress >= 1.35) {
            starlightState.sweepProgress = -1
        }
    }

    // 极淡的左→右星河流光带
    if (starlightState.sweepProgress >= 0 && starlightState.sweepProgress <= 1.35) {
        const bandCenter = starlightState.sweepProgress * width
        const bandWidth = Math.max(200, width * 0.36)
        const grad = ctx.createLinearGradient(bandCenter - bandWidth, 0, bandCenter + bandWidth, 0)
        const baseAlpha = isDark.value ? 0.18 : 0.16
        const fadeOut = starlightState.sweepProgress > 1 ? Math.max(0, 1 - (starlightState.sweepProgress - 1) / 0.35) : 1
        grad.addColorStop(0, 'rgba(56, 189, 248, 0)')
        grad.addColorStop(0.35, `rgba(56, 189, 248, ${(baseAlpha * 0.85 * fadeOut).toFixed(4)})`)
        grad.addColorStop(0.55, `rgba(139, 92, 246, ${(baseAlpha * fadeOut).toFixed(4)})`)
        grad.addColorStop(1, 'rgba(139, 92, 246, 0)')
        ctx.fillStyle = grad
        ctx.fillRect(0, 0, width, height)
    }

    // 更新并绘制每一颗星光粒子
    const nextParticles = []
    for (const p of starlightState.particles) {
        p.life += dt
        if (p.life >= p.maxLife || p.x > width + 24) continue

        p.x += p.vx * dt
        p.y += p.vy * dt + Math.sin(p.life * 3.4 + p.phase) * 5 * dt

        const progress = p.life / p.maxLife
        const envelope = progress < 0.18
            ? progress / 0.18
            : progress > 0.72
                ? (1 - progress) / 0.28
                : 1
        const twinkle = 0.62 + 0.38 * Math.sin(p.life * p.twinkleSpeed + p.phase)
        const alpha = Math.max(0, Math.min(1, envelope * twinkle * (isDark.value ? 0.94 : 0.86)))

        const [r, g, b] = p.color
        ctx.save()
        ctx.fillStyle = `rgba(${r}, ${g}, ${b}, ${alpha.toFixed(3)})`
        ctx.shadowColor = `rgba(${r}, ${g}, ${b}, ${(alpha * 0.85).toFixed(3)})`
        ctx.shadowBlur = p.sparkle ? 5 : 3.5

        // 纤细向右拖尾，保留细腻流动感
        if (p.vx > 85) {
            const tailLen = Math.min(14, p.vx * 0.08)
            const tailGrad = ctx.createLinearGradient(p.x - tailLen, p.y, p.x, p.y)
            tailGrad.addColorStop(0, `rgba(${r}, ${g}, ${b}, 0)`)
            tailGrad.addColorStop(1, `rgba(${r}, ${g}, ${b}, ${(alpha * 0.5).toFixed(3)})`)
            ctx.strokeStyle = tailGrad
            ctx.lineWidth = Math.max(0.6, p.radius * 0.48)
            ctx.lineCap = 'round'
            ctx.beginPath()
            ctx.moveTo(p.x - tailLen, p.y)
            ctx.lineTo(p.x, p.y)
            ctx.stroke()
        }

        if (p.sparkle) {
            drawFourPointStar(ctx, p.x, p.y, p.radius * 2.1)
            ctx.fillStyle = `rgba(255, 255, 255, ${(alpha * 0.85).toFixed(3)})`
            ctx.beginPath()
            ctx.arc(p.x, p.y, Math.max(0.45, p.radius * 0.35), 0, Math.PI * 2)
            ctx.fill()
        } else {
            ctx.beginPath()
            ctx.arc(p.x, p.y, p.radius, 0, Math.PI * 2)
            ctx.fill()
        }
        ctx.restore()

        nextParticles.push(p)
    }
    starlightState.particles = nextParticles

    if (isHeaderHovered.value || starlightState.particles.length > 0 || starlightState.sweepProgress >= 0) {
        starlightState.rafId = requestAnimationFrame(renderStarlightFrame)
    } else {
        starlightState.rafId = 0
        starlightState.lastTime = 0
    }
}

const ensureStarlightLoop = () => {
    if (prefersReducedMotion()) return
    if (!starlightState.width || !starlightState.height) {
        syncStarlightCanvasSize()
    }
    if (!starlightState.rafId) {
        starlightState.lastTime = 0
        starlightState.rafId = requestAnimationFrame(renderStarlightFrame)
    }
}

const onHeaderMouseEnter = (event) => {
    if (prefersReducedMotion()) return
    isHeaderHovered.value = true
    syncStarlightCanvasSize()
    starlightState.sweepProgress = 0
    // 刚扫入时先从左到中段铺洒一波星光，避免等待延迟
    const w = starlightState.width || 800
    for (let i = 0; i < 14; i++) {
        starlightState.particles.push(createStarParticle(Math.random() * w * 0.55, null, false))
    }
    const rect = headerShellRef.value?.getBoundingClientRect()
    if (rect) {
        const x = event.clientX - rect.left
        const y = event.clientY - rect.top
        starlightState.pointerX = x
        starlightState.pointerY = y
    }
    ensureStarlightLoop()
}

const onHeaderMouseMove = (event) => {
    if (prefersReducedMotion()) return
    if (!isHeaderHovered.value) {
        onHeaderMouseEnter(event)
        return
    }
    const rect = headerShellRef.value?.getBoundingClientRect()
    if (!rect) return
    const x = event.clientX - rect.left
    const y = event.clientY - rect.top
    const dist = Math.hypot(x - starlightState.pointerX, y - starlightState.pointerY)
    if (dist >= 14) {
        starlightState.pointerX = x
        starlightState.pointerY = y
        const count = Math.min(3, Math.max(1, Math.floor(dist / 22)))
        for (let i = 0; i < count; i++) {
            if (starlightState.particles.length < 88) {
                starlightState.particles.push(createStarParticle(x, y, true))
            }
        }
        ensureStarlightLoop()
    }
}

const onHeaderMouseLeave = () => {
    isHeaderHovered.value = false
    starlightState.pointerX = -1
    starlightState.pointerY = -1
}

onMounted(async () => {
    syncStarlightCanvasSize()
    if (typeof ResizeObserver !== 'undefined' && headerShellRef.value) {
        starlightState.resizeObserver = new ResizeObserver(() => {
            syncStarlightCanvasSize()
        })
        starlightState.resizeObserver.observe(headerShellRef.value)
    }
    await api.getOpenSettings(message, notification);
    // make sure user_id is fetched
    if (showUserSystem.value && !userSettings.value.user_id) await api.getUserSettings(message);
});

onBeforeUnmount(() => {
    if (starlightState.rafId) {
        cancelAnimationFrame(starlightState.rafId)
        starlightState.rafId = 0
    }
    starlightState.resizeObserver?.disconnect()
    starlightState.resizeObserver = null
});
</script>

<template>
    <div
        ref="headerShellRef"
        class="app-header-shell"
        @mouseenter="onHeaderMouseEnter"
        @mousemove="onHeaderMouseMove"
        @mouseleave="onHeaderMouseLeave"
    >
        <div class="header-starlight-layer" aria-hidden="true">
            <canvas ref="starlightCanvasRef" class="header-starlight-canvas" />
        </div>
        <n-page-header class="header-page-content">
            <template #title>
                <h3 class="header-title">{{ openSettings.title || t('title') }}</h3>
            </template>
            <template #avatar>
                <div class="header-logo-trigger" @click="logoClick">
                    <div class="brand-glass-icon" aria-hidden="true">
                        <svg viewBox="0 0 40 40" fill="none" xmlns="http://www.w3.org/2000/svg" class="brand-glass-icon__svg">
                            <defs>
                                <linearGradient id="brandBgGrad" x1="4" y1="2" x2="36" y2="38" gradientUnits="userSpaceOnUse">
                                    <stop offset="0%" stop-color="#38BDF8" />
                                    <stop offset="48%" stop-color="#007AFF" />
                                    <stop offset="100%" stop-color="#4F46E5" />
                                </linearGradient>
                                <linearGradient id="brandSheen" x1="20" y1="0" x2="20" y2="21" gradientUnits="userSpaceOnUse">
                                    <stop offset="0%" stop-color="#FFFFFF" stop-opacity="0.55" />
                                    <stop offset="100%" stop-color="#FFFFFF" stop-opacity="0" />
                                </linearGradient>
                                <linearGradient id="brandEnvBody" x1="9" y1="12" x2="31" y2="29" gradientUnits="userSpaceOnUse">
                                    <stop offset="0%" stop-color="#FFFFFF" stop-opacity="0.98" />
                                    <stop offset="100%" stop-color="#E0F2FE" stop-opacity="0.88" />
                                </linearGradient>
                                <linearGradient id="brandEnvFlap" x1="20" y1="12" x2="20" y2="23" gradientUnits="userSpaceOnUse">
                                    <stop offset="0%" stop-color="#FFFFFF" />
                                    <stop offset="100%" stop-color="#BAE6FD" stop-opacity="0.92" />
                                </linearGradient>
                            </defs>
                            <rect width="40" height="40" rx="11" fill="url(#brandBgGrad)" />
                            <path d="M2 11C2 6.02944 6.02944 2 11 2H29C33.9706 2 38 6.02944 38 11V14.5C32.5 18.2 26.5 19.5 20 19.5C13.5 19.5 7.5 18.2 2 14.5V11Z" fill="url(#brandSheen)" />
                            <rect x="8.5" y="12.5" width="23" height="16.5" rx="4.2" fill="url(#brandEnvBody)" />
                            <path d="M10.4 14.6L19.1 21.15C19.63 21.55 20.37 21.55 20.9 21.15L29.6 14.6" stroke="#007AFF" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round" />
                            <path d="M10.8 13.6H29.2C29.9 13.6 30.2 14.48 29.64 14.9L20.9 21.45C20.37 21.85 19.63 21.85 19.1 21.45L10.36 14.9C9.8 14.48 10.1 13.6 10.8 13.6Z" fill="url(#brandEnvFlap)" fill-opacity="0.45" />
                        </svg>
                    </div>
                </div>
            </template>
            <template #extra>
                <n-space align="center" :size="6" class="header-extra">
                    <n-menu v-if="!isMobile" mode="horizontal" :options="menuOptions" responsive class="header-nav-menu" />
                    <n-button v-else :text="true" class="header-pill-button" @click="showMobileMenu = !showMobileMenu">
                        <template #icon>
                            <n-icon :component="MenuFilled" />
                        </template>
                        {{ t('menu') }}
                    </n-button>
                    <n-dropdown v-if="!isMobile" :options="languageOptions" @select="changeLocale" trigger="click" class="header-locale-dropdown">
                        <n-button text size="small" class="header-locale-button header-pill-button">
                            <template #icon>
                                <n-icon :component="Language" />
                            </template>
                            {{ currentLocaleLabel }}
                            <n-icon :component="KeyboardArrowDownOutlined" style="margin-left: 4px;" />
                        </n-button>
                    </n-dropdown>
                </n-space>
            </template>
        </n-page-header>
        <n-drawer v-model:show="showMobileMenu" placement="top" style="height: 100vh;">
            <n-drawer-content :title="t('menu')" closable>
                <n-menu :options="menuOptions" />
                <div class="mobile-menu-actions">
                    <n-dropdown :options="languageOptions" @select="changeLocale" trigger="click" class="header-locale-dropdown">
                        <button type="button" class="mobile-menu-utility-button">
                            <n-icon :component="Language" />
                            <span class="mobile-menu-action-label">{{ currentLocaleLabel }}</span>
                            <n-icon :component="KeyboardArrowDownOutlined" class="mobile-menu-action-arrow" />
                        </button>
                    </n-dropdown>
                </div>
            </n-drawer-content>
        </n-drawer>
        <n-modal v-model:show="showAuth" :closable="false" :closeOnEsc="false" :maskClosable="false" preset="dialog"
            :title="t('accessHeader')">
            <p>{{ t('accessTip') }}</p>
            <n-input v-model:value="auth" type="password" show-password-on="click" @keyup.enter="authFunc" />
            <Turnstile ref="turnstileRef" v-if="openSettings.enableGlobalTurnstileCheck" v-model:value="cfToken" />
            <template #action>
                <n-button :loading="loading" @click="authFunc" type="primary">
                    {{ t('ok') }}
                </n-button>
            </template>
        </n-modal>
    </div>
</template>

<style scoped>
.app-header-shell {
    position: sticky;
    top: 10px;
    z-index: 30;
    padding: 7px 14px;
    border-radius: 20px;
    background: var(--apple-glass-header-bg);
    backdrop-filter: blur(26px) saturate(200%);
    -webkit-backdrop-filter: blur(26px) saturate(200%);
    border: 1px solid var(--apple-glass-border);
    box-shadow: var(--apple-glass-shadow), var(--apple-glass-inner-glow);
    transition: background-color 0.25s var(--apple-ease), box-shadow 0.25s var(--apple-ease);
}

.header-starlight-layer {
    position: absolute;
    inset: 0;
    border-radius: inherit;
    overflow: hidden;
    pointer-events: none;
    z-index: 0;
}

.header-starlight-canvas {
    width: 100%;
    height: 100%;
    display: block;
}

.header-page-content {
    position: relative;
    z-index: 1;
}

.header-logo-trigger {
    display: inline-flex;
    align-items: center;
    cursor: pointer;
    user-select: none;
    outline: none;
    -webkit-tap-highlight-color: transparent;
}

.header-logo-trigger:focus,
.header-logo-trigger:focus-visible {
    outline: none;
}

.brand-glass-icon {
    width: 36px;
    height: 36px;
    border-radius: 11px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    margin-left: 2px;
    box-shadow:
        0 4px 12px rgba(0, 122, 255, 0.24),
        0 1px 3px rgba(79, 70, 229, 0.14),
        inset 0 1px 0 rgba(255, 255, 255, 0.55);
    transition: transform 0.36s var(--apple-spring), box-shadow 0.28s var(--apple-ease);
}

.brand-glass-icon__svg {
    width: 100%;
    height: 100%;
    display: block;
    border-radius: 11px;
}

.header-logo-trigger:hover .brand-glass-icon {
    transform: translateY(-1px) scale(1.06);
    box-shadow:
        0 6px 16px rgba(0, 122, 255, 0.3),
        0 2px 6px rgba(79, 70, 229, 0.18),
        inset 0 1px 0 rgba(255, 255, 255, 0.65);
}

.header-logo-trigger:active .brand-glass-icon {
    transform: scale(0.93);
}

.header-title {
    margin: 0;
    font-size: 17px;
    font-weight: 600;
    letter-spacing: -0.015em;
    color: var(--apple-text-primary);
}

:deep(.n-page-header) {
    align-items: center;
    flex-wrap: nowrap;
    overflow: visible;
}

:deep(.n-page-header__main) {
    flex: 1 1 auto;
    min-width: 0;
    overflow: visible;
}

:deep(.n-page-header__avatar) {
    overflow: visible;
}

:deep(.n-page-header__title) {
    min-width: 0;
    overflow: hidden;
}

:deep(.n-page-header__title h3) {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}

:deep(.n-page-header__extra) {
    flex: 0 0 auto;
}

.header-extra {
    align-items: center;
    flex-wrap: nowrap;
}

.header-extra :deep(.n-space-item) {
    display: flex;
    align-items: center;
}

.header-nav-menu :deep(.n-menu-item-content) {
    padding: 0 4px !important;
}

.header-nav-menu :deep(.n-menu-item-content::before) {
    display: none;
}

.header-nav-menu :deep(.n-button),
.header-pill-button {
    height: 33px;
    padding: 0 13px !important;
    border-radius: 9999px !important;
    gap: 5px;
    font-size: 13.5px;
    font-weight: 500;
    color: var(--apple-text-secondary);
    transition:
        background-color 0.22s var(--apple-ease),
        color 0.22s var(--apple-ease),
        transform 0.34s var(--apple-spring),
        box-shadow 0.22s var(--apple-ease) !important;
}

.header-nav-menu :deep(.n-button:hover),
.header-pill-button:hover {
    background-color: var(--apple-surface-subtle) !important;
    color: var(--apple-text-primary) !important;
    transform: translateY(-1px) scale(1.03);
}

.header-nav-menu :deep(.n-button:active),
.header-pill-button:active {
    transform: scale(0.95);
}

.header-nav-menu :deep(.n-button.n-button--primary-type) {
    background-color: var(--apple-accent-soft) !important;
    color: var(--apple-accent) !important;
    font-weight: 600;
    box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.45);
}

.header-locale-button {
    display: inline-flex;
    align-items: center;
}

.header-locale-button :deep(.n-button__content),
.header-locale-button :deep(.n-icon) {
    display: inline-flex;
    align-items: center;
}

.mobile-menu-actions {
    display: grid;
    grid-template-columns: 1fr;
    gap: 8px;
    margin-top: 14px;
    padding-top: 14px;
    border-top: 1px solid var(--apple-glass-hairline);
}

.mobile-menu-utility-button {
    display: flex;
    align-items: center;
    justify-content: center;
    height: 38px;
    width: 100%;
    min-width: 0;
    padding: 0 10px;
    border: 0;
    border-radius: 12px;
    background: var(--apple-surface-subtle);
    color: inherit;
    font: inherit;
    text-decoration: none;
    cursor: pointer;
    transition: background-color 0.2s var(--apple-ease);
}

.mobile-menu-utility-button:hover {
    background: var(--apple-surface-subtle-hover);
}

.mobile-menu-action-label {
    margin: 0 6px;
    min-width: 0;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}

.mobile-menu-action-arrow {
    flex: 0 0 auto;
    margin-left: 2px;
}

.n-alert {
    margin-top: 10px;
    margin-bottom: 10px;
    text-align: center;
}

.n-card {
    margin-top: 10px;
}

.center {
    display: flex;
    text-align: left;
    place-items: center;
    justify-content: center;
    margin: 20px;
}

.n-form .n-button {
    margin-top: 10px;
}

@media (width < 768px) {
    .app-header-shell {
        top: 6px;
        padding: 6px 12px;
        border-radius: 16px;
    }

    :deep(.n-page-header) {
        padding-inline: 2px;
    }

    .brand-glass-icon {
        width: 32px;
        height: 32px;
        margin-left: 0;
    }
}

@media (max-width: 640px) {
    :deep(.n-page-header) {
        padding-block: 4px;
    }

    :deep(.n-page-header__title) {
        min-width: 0;
    }

    :deep(.n-page-header__title h3) {
        max-width: calc(100vw - 124px);
        margin: 0;
        font-size: clamp(15px, 4.4vw, 18px);
        line-height: 1.25;
    }
}

</style>
