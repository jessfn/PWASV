<template>
  <div :class="['sidebar', { 'rail': isRail }]">
    <div class="sb-inner" @mouseover="onNavOver" @mouseleave="tip = null">
      <!-- Marca: planta + título -->
      <div class="sb-brand">
        <div class="plantbox">
          <svg class="plant" viewBox="0 0 64 64" aria-hidden="true">
            <defs>
              <linearGradient id="sbLf1" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#d9ffe3"/><stop offset="1" stop-color="#4ade80"/></linearGradient>
              <linearGradient id="sbLf2" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#b6f7c9"/><stop offset="1" stop-color="#22c55e"/></linearGradient>
              <linearGradient id="sbPot" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#f3c493"/><stop offset="1" stop-color="#c9783f"/></linearGradient>
            </defs>
            <g class="sway">
              <path d="M32 43 C32 36 31 29 32 21" stroke="#34d399" stroke-width="2.6" fill="none" stroke-linecap="round"/>
              <g class="leaf l1"><path d="M32 33 C24 33 18 28 17 21 C25 20 31 25 32 33Z" fill="url(#sbLf1)"/></g>
              <g class="leaf l2"><path d="M32 29 C40 29 46 24 47 17 C39 16 33 21 32 29Z" fill="url(#sbLf2)"/></g>
              <g class="leaf l3"><path d="M32 22 C27 17 27 10 32 5 C37 10 37 17 32 22Z" fill="url(#sbLf1)"/></g>
            </g>
            <ellipse cx="32" cy="44" rx="13" ry="3" fill="#6b4423"/>
            <path d="M17 43 H47 L43.5 58 Q43 60 41 60 H23 Q21 60 20.5 58 Z" fill="url(#sbPot)"/>
            <rect x="15" y="40.5" width="34" height="5" rx="2.5" fill="#f0b27a"/>
            <path d="M17 45.5 H47" stroke="rgba(0,0,0,.12)" stroke-width="1"/>
          </svg>
        </div>
        <div class="bt">
          <b><span>Aplicación de</span>Seguimiento</b>
          <small class="sv-pill"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M11 20A7 7 0 0 1 9.8 6.1C15.5 5 17 4.48 19 2c1 2 2 4.18 2 8 0 5.5-4.78 10-10 10Z"/><path d="M2 21c0-3 1.85-5.36 5.08-6C9.5 14.52 12 13 13 12"/></svg><em>Sembrando Vida</em></small>
        </div>
      </div>

      <!-- Navegación principal -->
      <nav class="sidebar-nav">
        <ul>
        <li v-if="tienePermiso('visor') || tienePermiso('asistencia') || tienePermiso('registros') || tienePermiso('historiales')" class="nav-group">Seguimiento</li>
        <li class="nav-item" :class="{ active: $route.name === 'VisorMap' }" v-if="tienePermiso('visor')">
          <router-link to="/visor-map" class="nav-link">
            <div class="nav-icon-container">
              <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M14.106 5.553a2 2 0 0 0 1.788 0l3.659-1.83A1 1 0 0 1 21 4.619v12.764a1 1 0 0 1-.553.894l-4.553 2.277a2 2 0 0 1-1.788 0l-4.212-2.106a2 2 0 0 0-1.788 0l-3.659 1.83A1 1 0 0 1 3 19.381V6.618a1 1 0 0 1 .553-.894l4.553-2.277a2 2 0 0 1 1.788 0z"/><path d="M15 5.764v15"/><path d="M9 3.236v15"/></svg>
            </div>
            <span class="nav-text">Visor de Seguimiento</span>
          </router-link>
        </li>
        <li class="nav-item" :class="{ active: $route.name === 'Asistencia' }" v-if="tienePermiso('asistencia')">
          <router-link to="/asistencia" class="nav-link">
            <div class="nav-icon-container">
              <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M8 2v4"/><path d="M16 2v4"/><rect width="18" height="18" x="3" y="4" rx="2"/><path d="M3 10h18"/><path d="m9 16 2 2 4-4"/></svg>
            </div>
            <span class="nav-text">Asistencia</span>
          </router-link>
        </li>
        <li class="nav-item" :class="{ active: $route.name === 'Registros' }" v-if="tienePermiso('registros')">
          <router-link to="/registros" class="nav-link">
            <div class="nav-icon-container">
              <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><rect width="8" height="4" x="8" y="2" rx="1"/><path d="M16 4h2a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h2"/><path d="M12 11h4"/><path d="M12 16h4"/><path d="M8 11h.01"/><path d="M8 16h.01"/></svg>
            </div>
            <span class="nav-text">Registro de Actividades</span>
          </router-link>
        </li>
        <li class="nav-item" :class="{ active: $route.name === 'Historiales' }" v-if="tienePermiso('historiales')">
          <router-link to="/historiales" class="nav-link">
            <div class="nav-icon-container">
              <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M3 12a9 9 0 1 0 9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"/><path d="M3 3v5h5"/><path d="M12 7v5l4 2"/></svg>
            </div>
            <span class="nav-text">Historiales</span>
          </router-link>
        </li>
        <li v-if="tienePermiso('usuarios') || tienePermiso('reportes') || tienePermiso('notificaciones') || tienePermiso('manuales') || tienePermiso('estadisticas')" class="nav-group">Gestión</li>
        <li class="nav-item" :class="{ active: $route.name === 'Usuarios' }" v-if="tienePermiso('usuarios')">
          <router-link to="/usuarios" class="nav-link">
            <div class="nav-icon-container">
              <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M22 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>
            </div>
            <span class="nav-text">Usuarios</span>
          </router-link>
        </li>
        <li class="nav-item" :class="{ active: $route.name === 'Reportes' }" v-if="tienePermiso('reportes')">
          <router-link to="/reportes" class="nav-link">
            <div class="nav-icon-container">
              <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M15 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7Z"/><path d="M14 2v4a2 2 0 0 0 2 2h4"/><path d="M10 9H8"/><path d="M16 13H8"/><path d="M16 17H8"/></svg>
            </div>
            <span class="nav-text">Reportes</span>
          </router-link>
        </li>
        <li class="nav-item" :class="{ active: $route.name === 'Notificaciones' }" v-if="tienePermiso('notificaciones')">
          <router-link to="/notificaciones" class="nav-link">
            <div class="nav-icon-container">
              <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M6 8a6 6 0 0 1 12 0c0 7 3 9 3 9H3s3-2 3-9"/><path d="M10.3 21a1.94 1.94 0 0 0 3.4 0"/></svg>
              <span class="notification-badge" v-if="unreadNotifications">{{ unreadNotifications }}</span>
            </div>
            <span class="nav-text">Notificaciones</span>
          </router-link>
        </li>
        <li class="nav-item" :class="{ active: $route.name === 'Manuales' }" v-if="tienePermiso('manuales')">
          <router-link to="/manuales" class="nav-link">
            <div class="nav-icon-container">
              <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z"/><path d="M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z"/></svg>
            </div>
            <span class="nav-text">Manuales</span>
          </router-link>
        </li>
        <li class="nav-item" :class="{ active: $route.name === 'Estadisticas' }" v-if="tienePermiso('estadisticas')">
          <router-link to="/estadisticas" class="nav-link">
            <div class="nav-icon-container">
              <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M3 3v18h18"/><path d="M18 17V9"/><path d="M13 17V5"/><path d="M8 17v-3"/></svg>
            </div>
            <span class="nav-text">Estadísticas</span>
          </router-link>
        </li>
        <li v-if="tienePermiso('permisos') || tienePermiso('configuracion')" class="nav-group">Sistema</li>
        <li class="nav-item" :class="{ active: $route.name === 'Permisos' }" v-if="tienePermiso('permisos')">
          <router-link to="/permisos" class="nav-link">
            <div class="nav-icon-container">
              <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M20 13c0 5-3.5 7.5-7.66 8.95a1 1 0 0 1-.67-.01C7.5 20.5 4 18 4 13V6a1 1 0 0 1 1-1c2 0 4.5-1.2 6.24-2.72a1.17 1.17 0 0 1 1.52 0C14.51 3.81 17 5 19 5a1 1 0 0 1 1 1z"/><path d="m9 12 2 2 4-4"/></svg>
            </div>
            <span class="nav-text">Permisos Administrativos</span>
          </router-link>
        </li>
        <li class="nav-item" :class="{ active: $route.name === 'Configuracion' }" v-if="tienePermiso('configuracion')">
          <router-link to="/configuracion" class="nav-link">
            <div class="nav-icon-container">
              <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M20 7h-9"/><path d="M14 17H5"/><circle cx="17" cy="17" r="3"/><circle cx="7" cy="7" r="3"/></svg>
            </div>
            <span class="nav-text">Configuración</span>
          </router-link>
        </li>
        </ul>
      <!-- Enlaces rápidos -->
      <div class="quick-links-wrapper">
        <button type="button" class="quick-links-header" @click="quickLinksExpanded = !quickLinksExpanded" data-tip="Enlaces rápidos">
          <span class="ql-icon"><svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><rect x="5" y="2" width="14" height="20" rx="2" ry="2"/><path d="M12 18h.01"/></svg></span>
          <span class="header-title">Enlaces rápidos</span>
          <svg class="header-chevron" :class="{ 'rotated': quickLinksExpanded }" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 12 15 18 9"></polyline></svg>
        </button>
        <div class="quick-links-content" :class="{ open: quickLinksExpanded }">
          <div class="ql-inner">
            <a v-if="isAdmin" href="https://geoportal.sembrandodatos.com/" target="_blank" rel="noopener" class="quick-link" data-tip="Geoportal">
              <span class="ql-icon"><svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><path d="M2 12h20"/><path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/></svg></span><span class="nav-text">Geoportal</span>
            </a>
            <a href="https://app.sembrandodatos.com/login" target="_blank" rel="noopener" class="quick-link" data-tip="App Móvil">
              <span class="ql-icon"><svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><rect x="5" y="2" width="14" height="20" rx="2" ry="2"/><path d="M12 18h.01"/></svg></span><span class="nav-text">App Móvil</span>
            </a>
            <a href="https://dashboard.sembrandodatos.com/public/dashboard/8b229025-50fd-477e-80ed-174d293cc82f?territorio=" target="_blank" rel="noopener" class="quick-link" data-tip="Resumen Ejecutivo">
              <span class="ql-icon"><svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><rect width="7" height="9" x="3" y="3" rx="1"/><rect width="7" height="5" x="14" y="3" rx="1"/><rect width="7" height="9" x="14" y="12" rx="1"/><rect width="7" height="5" x="3" y="16" rx="1"/></svg></span><span class="nav-text">Resumen Ejecutivo</span>
            </a>
          </div>
        </div>
      </div>
      </nav>

      <!-- Usuario y cierre de sesión -->
      <div class="sidebar-footer">
        <div class="user-card">
          <div class="user-avatar"><span class="avatar-initials">{{ userInitials }}</span></div>
          <div class="user-details">
            <h4 class="user-name-title">{{ userFullName }}</h4>
            <span class="user-role">{{ userCargo || roleDisplayName }}</span>
            <span v-if="isTerritorial && territorioAsignado" class="user-territory" :title="estadosDelTerritorio">{{ territorioAsignado }}</span>
          </div>
          <button @click="showLogoutModal = true" class="logout-button" data-tip="Cerrar sesión" aria-label="Cerrar sesión">
            <svg class="logout-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><path d="m16 17 5-5-5-5"/><path d="M21 12H9"/></svg>
          </button>
        </div>
      </div>
    </div>

    <!-- Pestaña de pliegue (pegada al borde derecho) -->
    <button type="button" class="sb-tab" @click="toggleRail" :aria-label="isRail ? 'Expandir menú' : 'Reducir menú'">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"><path d="m15 18-6-6 6-6"/></svg>
    </button>

    <!-- Etiqueta flotante (menú reducido) -->
    <div v-if="tip" class="sb-tip" :style="{ top: tip.y + 'px', left: tip.x + 'px' }">{{ tip.text }}</div>

    <!-- Modal de confirmación de cierre de sesión -->
    <Teleport to="body">
      <transition name="modal">
        <div v-if="showLogoutModal" class="logout-modal-overlay" @click="closeModal">
          <div class="logout-modal-container" @click.stop>
            
            <!-- Header con gradiente rojo -->
            <div class="logout-modal-header">
              <div class="logout-header-content">
                <div class="logout-icon-container">
                  <div class="logout-icon-bg">
                    <svg class="logout-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                      <path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/>
                      <polyline points="16 17 21 12 16 7"/>
                      <line x1="21" y1="12" x2="9" y2="12"/>
                    </svg>
                  </div>
                </div>
                <div class="logout-header-text">
                  <h3 class="logout-title">Cerrar Sesión</h3>
                  <p class="logout-subtitle">Finalizar tu sesión actual</p>
                </div>
              </div>
              
              <!-- Botón cerrar elegante -->
              <button @click="closeModal" class="logout-close-btn">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <line x1="18" y1="6" x2="6" y2="18"></line>
                  <line x1="6" y1="6" x2="18" y2="18"></line>
                </svg>
              </button>
            </div>

            <!-- Cuerpo del modal con iconografía -->
            <div class="logout-modal-body">
              <div class="logout-warning-section">
                <div class="logout-warning-icon">
                  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"/>
                    <line x1="12" y1="9" x2="12" y2="13"/>
                    <line x1="12" y1="17" x2="12.01" y2="17"/>
                  </svg>
                </div>
                <div class="logout-warning-content">
                  <h4 class="logout-warning-title">¿Confirmar cierre de sesión?</h4>
                  <p class="logout-warning-text">
                    Se cerrará tu sesión actual y tendrás que iniciar sesión nuevamente para acceder al sistema.
                  </p>
                </div>
              </div>
              
              <!-- Información adicional -->
              <div class="logout-info-section">
                <div class="logout-info-item">
                  <svg class="logout-info-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <circle cx="12" cy="12" r="10"/>
                    <polyline points="12 6 12 12 16 14"/>
                  </svg>
                  <span>Tu trabajo se ha guardado automáticamente</span>
                </div>
                <div class="logout-info-item">
                  <svg class="logout-info-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <rect x="3" y="11" width="18" height="11" rx="2" ry="2"/>
                    <path d="M7 11V7a5 5 0 0 1 10 0v4"/>
                  </svg>
                  <span>La sesión se cerrará de forma segura</span>
                </div>
              </div>
            </div>

            <!-- Footer con botones mejorados -->
            <div class="logout-modal-footer">
              <button @click="closeModal" class="logout-btn logout-btn-cancel">
                <svg class="logout-btn-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M18 6L6 18M6 6l12 12"/>
                </svg>
                <span>Cancelar</span>
              </button>
              <button @click="confirmLogout" class="logout-btn logout-btn-confirm">
                <svg class="logout-btn-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/>
                  <polyline points="16 17 21 12 16 7"/>
                  <line x1="21" y1="12" x2="9" y2="12"/>
                </svg>
                <span>Cerrar Sesión</span>
              </button>
            </div>
          </div>
        </div>
      </transition>
    </Teleport>
  </div>
</template>

<script setup>import { ref, computed, watch, onMounted, onUnmounted } from 'vue'
import { useRouter } from 'vue-router'
import authService from '../services/authService'

// Router
const router = useRouter()

// Estados
// Menú reducido (solo iconos). Se recuerda la elección; en pantallas angostas arranca reducido.
const RAIL_KEY = 'sb_rail'
const leerRail = () => {
  try {
    const g = localStorage.getItem(RAIL_KEY)
    if (g === '1') return true
    if (g === '0') return false
  } catch (e) { /* sin almacenamiento */ }
  return window.innerWidth < 1100
}
const isRail = ref(leerRail())
const tip = ref(null)
const aplicarAncho = () => {
  document.documentElement.style.setProperty('--sb-w', isRail.value ? '84px' : '272px')
}
watch(isRail, aplicarAncho, { immediate: true })
const toggleRail = () => {
  isRail.value = !isRail.value
  tip.value = null
  try { localStorage.setItem(RAIL_KEY, isRail.value ? '1' : '0') } catch (e) { /* sin almacenamiento */ }
}
const onNavOver = (e) => {
  if (!isRail.value) { tip.value = null; return }
  const el = e.target.closest && e.target.closest('.nav-link, [data-tip]')
  if (!el) { tip.value = null; return }
  const r = el.getBoundingClientRect()
  const t = el.querySelector('.nav-text')
  const texto = el.dataset.tip || (t ? t.textContent.trim() : '')
  tip.value = texto ? { text: texto, x: r.right + 14, y: r.top + r.height / 2 } : null
}
const showLogoutModal = ref(false)
const currentUser = ref(null)
const unreadNotifications = ref(0)
const quickLinksExpanded = ref(false) // Inicia colapsado

// Permisos por defecto (todos en false, el usuario solo ve lo que se le asignó)
const permisosDefault = {
  visor: false,
  asistencia: false,
  registros: false,
  usuarios: false,
  historiales: false,
  notificaciones: false,
  permisos: false,
  configuracion: false
}

// Computed properties
const isAdmin = computed(() => {
  return authService.isAdmin()
})

const userDisplayName = computed(() => {
  if (currentUser.value) {
    return currentUser.value.nombre || currentUser.value.username || 'Usuario'
  }
  return 'Usuario'
})

// Nombre completo del usuario (campo nombre_completo de la BD)
const userFullName = computed(() => {
  if (currentUser.value && currentUser.value.nombre_completo) {
    return currentUser.value.nombre_completo
  }
  // Fallback al username si no hay nombre completo
  return currentUser.value?.username || 'Usuario'
})

// Cargo del usuario
const userCargo = computed(() => {
  if (currentUser.value && currentUser.value.cargo) {
    return currentUser.value.cargo
  }
  return null
})

const userInitials = computed(() => {
  // Usar nombre completo para las iniciales si está disponible
  const name = userFullName.value
  if (name && name.includes(' ')) {
    const parts = name.split(' ')
    return (parts[0].charAt(0) + parts[1].charAt(0)).toUpperCase()
  }
  return name ? name.charAt(0).toUpperCase() : 'U'
})

const roleDisplayName = computed(() => {
  const role = authService.getUserRole()
  return role === 'admin' ? 'Administrador' : 'Usuario'
})

// Computed para obtener el rol del usuario (para condicionales)
const userRole = computed(() => {
  return authService.getUserRole()
})

// Computed para verificar si es admin territorial
const isTerritorial = computed(() => {
  return authService.isTerritorial()
})

// Computed para obtener el nombre del territorio
const territorioAsignado = computed(() => {
  return authService.getTerritorio()
})

// Mapeo de territorios a estados de la república
const TERRITORIOS_ESTADOS = {
  'Acapulco - Centro - Norte - Tierra Caliente': ['Guerrero'],
  'Acayucan': ['Veracruz'],
  'Balancán': ['Tabasco'],
  'Chihuahua / Sonora': ['Chihuahua', 'Sonora'],
  'Colima': ['Colima'],
  'Comalcalco': ['Tabasco'],
  'Córdoba': ['Veracruz'],
  'Costa Chica - Montaña': ['Guerrero'],
  'Costa Grande - Sierra': ['Guerrero'],
  'Durango / Zacatecas': ['Durango', 'Zacatecas'],
  'Hidalgo': ['Hidalgo'],
  'Istmo': ['Oaxaca'],
  'Michoacán': ['Michoacán'],
  'Mixteca': ['Oaxaca'],
  'Morelos': ['Morelos'],
  'Nayarit / Jalisco': ['Nayarit', 'Jalisco'],
  'Ocosingo': ['Chiapas'],
  'Palenque': ['Chiapas'],
  'Papantla': ['Veracruz'],
  'Pichucalco': ['Chiapas'],
  'Puebla': ['Puebla'],
  'San Luis Potosí': ['San Luis Potosí'],
  'Sinaloa': ['Sinaloa'],
  'Tamaulipas': ['Tamaulipas'],
  'Tantoyuca': ['Veracruz'],
  'Tapachula': ['Chiapas'],
  'Teapa': ['Tabasco'],
  'Tlaxcala / Estado de México': ['Tlaxcala', 'Estado de México'],
  'Tzucacab / Opb': ['Yucatán', 'Quintana Roo'],  // Tzucacab (Yucatán) y Othón P. Blanco (Quintana Roo)
  'Xpujil': ['Campeche'],
  'Oficinas Centrales': ['Ciudad de México']
}

// Computed para obtener los estados del territorio
const estadosDelTerritorio = computed(() => {
  const territorio = territorioAsignado.value
  if (territorio && TERRITORIOS_ESTADOS[territorio]) {
    return TERRITORIOS_ESTADOS[territorio].join(', ')
  }
  return ''
})

// Función para verificar permisos
const tienePermiso = (permiso) => {
  // Si es admin, tiene todos los permisos por defecto
  if (isAdmin.value) {
    return true
  }
  
  // Verificar permisos del usuario
  const user = currentUser.value
  if (user && user.permisos) {
    return user.permisos[permiso] === true
  }
  
  // Si no hay permisos definidos, usar defaults
  return permisosDefault[permiso] || false
}

// Métodos

const closeModal = () => {
  showLogoutModal.value = false
}

const confirmLogout = () => {
  showLogoutModal.value = false
  authService.logout()
  router.push('/login')
}

// Handler para actualización de usuario en tiempo real
const handleUserSessionUpdated = (event) => {
  console.log('🔄 Sidebar: Usuario actualizado en tiempo real', event.detail)
  
  // Actualizar authService.user desde localStorage
  authService.user = authService.getUserFromStorage()
  
  // Usar datos del evento (ya están actualizados)
  if (event.detail) {
    currentUser.value = { ...event.detail }
    console.log('✅ Sidebar: Permisos actualizados reactivamente:', currentUser.value.permisos)
  } else {
    // Fallback: leer desde authService actualizado
    const newUser = authService.getCurrentUser()
    if (newUser) {
      currentUser.value = { ...newUser }
    }
  }
}

// Lifecycle hooks
onMounted(async () => {
  try {
    // Cargar información del usuario
    currentUser.value = authService.getCurrentUser()
    if (currentUser.value) {
      await authService.refreshUserInfo()
      currentUser.value = authService.getCurrentUser()
    }
    
    // Simular notificaciones no leídas (esto debería reemplazarse con datos reales)
    unreadNotifications.value = Math.floor(Math.random() * 10)
    
    // Agregar evento para tecla Escape para cerrar el modal
    window.addEventListener('keydown', handleKeydown)
    
    // Escuchar actualizaciones de sesión en tiempo real
    window.addEventListener('user-session-updated', handleUserSessionUpdated)
  } catch (error) {
    console.error('Error cargando información del usuario:', error)
  }
})

// Cleanup al desmontar
onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
  window.removeEventListener('user-session-updated', handleUserSessionUpdated)
})

// Manejadores de eventos
const handleKeydown = (event) => {
  if (event.key === 'Escape' && showLogoutModal.value) {
    closeModal()
  }
}

// Animaciones fluidas para transición de enlaces rápidos
const onEnter = (el) => {
  el.style.height = '0'
  el.style.opacity = '0'
  requestAnimationFrame(() => {
    el.style.height = el.scrollHeight + 'px'
    el.style.opacity = '1'
  })
}

const onLeave = (el) => {
  el.style.height = el.scrollHeight + 'px'
  requestAnimationFrame(() => {
    el.style.height = '0'
    el.style.opacity = '0'
  })
}</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@500;600;700;800&display=swap');

/* ============================================================
   BARRA LATERAL · cristal verde, pegada al borde, con modo reducido
   ============================================================ */
.sidebar {
  --tab: #165722;
  position: fixed;
  left: 0;
  top: 0;
  bottom: 0;
  width: 272px;
  z-index: 1000;
  color: #eaf6ea;
  font-family: 'Plus Jakarta Sans', -apple-system, 'Segoe UI', system-ui, sans-serif;
  background:
    radial-gradient(120% 50% at 0% 0%, rgba(120, 220, 140, 0.26), transparent 60%),
    radial-gradient(90% 45% at 100% 100%, rgba(255, 255, 255, 0.07), transparent 60%),
    linear-gradient(180deg, #1d6a2b 0%, #14501f 55%, #0e3a17 100%);
  box-shadow: 6px 0 28px rgba(14, 58, 23, 0.22);
  border-right: 1px solid rgba(255, 255, 255, 0.08);
  transition: width 0.28s cubic-bezier(0.4, 0, 0.2, 1);
  box-sizing: border-box;
}
.sidebar *, .sidebar *::before, .sidebar *::after { box-sizing: border-box; }
.sidebar.rail { width: 84px; }

.sb-inner {
  height: 100%;
  display: flex;
  flex-direction: column;
  padding: 18px 12px 12px;
  overflow: hidden;
}
.rail .sb-inner { align-items: center; padding-left: 0; padding-right: 0; }

/* ---------- Marca ---------- */
.sb-brand {
  display: flex;
  align-items: center;
  gap: 12px;
  width: 100%;
  padding: 2px 6px 14px;
}
.rail .sb-brand { justify-content: center; padding: 2px 0 12px; }
.plantbox {
  width: 48px;
  height: 48px;
  flex: none;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 15px;
  background: linear-gradient(160deg, rgba(255, 255, 255, 0.2), rgba(255, 255, 255, 0.06));
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.2), 0 6px 14px rgba(0, 0, 0, 0.18);
}
.plant { width: 40px; height: 40px; overflow: visible; }
.sway {
  transform-origin: 32px 43px;
  animation: sbSway 6s cubic-bezier(0.45, 0.05, 0.55, 0.95) infinite;
  will-change: transform;
}
.leaf { transform-box: fill-box; will-change: transform; }
.l1 { transform-origin: 100% 100%; animation: sbLfa 3s cubic-bezier(0.45, 0.05, 0.55, 0.95) infinite alternate; }
.l2 { transform-origin: 0% 100%; animation: sbLfb 2s cubic-bezier(0.45, 0.05, 0.55, 0.95) infinite alternate; }
.l3 { transform-origin: 50% 100%; animation: sbLfc 3s cubic-bezier(0.45, 0.05, 0.55, 0.95) -1.5s infinite alternate; }
@keyframes sbSway {
  0% { transform: rotate(-3deg) translateX(-0.3px); }
  25% { transform: rotate(1.5deg); }
  50% { transform: rotate(3.5deg) translateX(0.3px); }
  75% { transform: rotate(-1deg); }
  100% { transform: rotate(-3deg) translateX(-0.3px); }
}
@keyframes sbLfa { from { transform: rotate(-5deg); } to { transform: rotate(4deg); } }
@keyframes sbLfb { from { transform: rotate(4deg); } to { transform: rotate(-5deg); } }
@keyframes sbLfc { from { transform: rotate(-3deg) scale(1); } to { transform: rotate(3deg) scale(1.03); } }
@media (prefers-reduced-motion: reduce) {
  .sway, .leaf { animation: none !important; }
}

.bt { min-width: 0; }
.rail .bt { display: none; }
.bt b {
  display: block;
  font-size: 19px;
  line-height: 1.05;
  font-weight: 800;
  letter-spacing: -0.025em;
  background: linear-gradient(100deg, #ffffff 0%, #d8ffe2 55%, #9af0b4 100%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  white-space: nowrap;
}
.bt b span {
  display: block;
  font-size: 10px;
  font-weight: 600;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  color: #bff5cf;
  -webkit-text-fill-color: #bff5cf;
  margin-bottom: 3px;
  opacity: 0.9;
}
.sv-pill {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  margin-top: 7px;
  padding: 3px 10px 3px 7px;
  border-radius: 999px;
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.18), rgba(255, 255, 255, 0.07));
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.22);
  font-size: 11.5px;
  font-weight: 700;
  color: #e9fff0;
  white-space: nowrap;
}
.sv-pill svg { width: 13px; height: 13px; color: #8df0a5; flex: none; }
.sv-pill em {
  font-style: normal;
  background: linear-gradient(90deg, #ffffff, #b9f6c9);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

/* ---------- Enlaces rápidos ---------- */
.quick-links-wrapper { width: 100%; margin: 2px 0 2px; }
.quick-links-header {
  display: flex;
  align-items: center;
  gap: 12px;
  width: 100%;
  padding: 9px 12px;
  border: 0;
  border-radius: 14px;
  background: rgba(255, 255, 255, 0.07);
  color: #dff0df;
  font: inherit;
  font-size: 13.5px;
  font-weight: 600;
  cursor: pointer;
  text-align: left;
  transition: background 0.2s ease;
}
.quick-links-header:hover { background: rgba(255, 255, 255, 0.13); }
.header-title { flex: 1; white-space: nowrap; }
.header-chevron { width: 16px; height: 16px; flex: none; transition: transform 0.25s ease; opacity: 0.8; }
.header-chevron.rotated { transform: rotate(180deg); }
.ql-icon { width: 22px; height: 22px; flex: none; display: flex; align-items: center; justify-content: center; }
.ql-icon svg { width: 22px; height: 22px; }
.quick-links-content {
  display: grid;
  grid-template-rows: 0fr;
  opacity: 0;
  transition: grid-template-rows 0.28s cubic-bezier(0.4, 0, 0.2, 1), opacity 0.2s ease;
}
.quick-links-content.open { grid-template-rows: 1fr; opacity: 1; }
.ql-inner { overflow: hidden; display: flex; flex-direction: column; gap: 1px; padding-top: 4px; }
.quick-link {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 8px 12px 8px 26px;
  border-radius: 12px;
  color: #cfe7d2;
  font-size: 13.5px;
  text-decoration: none;
  transition: background 0.2s ease, color 0.2s ease;
}
.quick-link:hover { background: rgba(255, 255, 255, 0.1); color: #fff; }
.quick-link .ql-icon, .quick-link .ql-icon svg { width: 20px; height: 20px; }
.rail .quick-links-wrapper { width: auto; }
.rail .quick-links-header { width: 52px; height: 40px; padding: 0; justify-content: center; }
.rail .header-title, .rail .header-chevron { display: none; }
.rail .quick-link { width: 52px; height: 40px; padding: 0; justify-content: center; }
.rail .quick-link .nav-text { display: none; }

/* ---------- Navegación ---------- */
.sidebar-nav {
  width: 100%;
  flex: 1 1 auto;
  min-height: 0;
  overflow-y: auto;
  overflow-x: hidden;
  scrollbar-width: none;
}
.sidebar-nav::-webkit-scrollbar { display: none; }
.sb-brand, .quick-links-wrapper, .sidebar-footer { flex: none; }
.sidebar-nav ul { list-style: none; margin: 0; padding: 0; }
.nav-group {
  font-size: 10.5px;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  opacity: 0.5;
  padding: 10px 12px 3px;
  font-weight: 700;
  white-space: nowrap;
}
.rail .nav-group { font-size: 0; padding: 0; margin: 7px auto; width: 28px; height: 1px; background: rgba(255, 255, 255, 0.18); opacity: 1; }
.nav-item { position: relative; margin: 1px 0; }
.nav-link {
  position: relative;
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 7px 12px;
  border-radius: 14px;
  font-size: 14px;
  font-weight: 500;
  color: #dff0df;
  text-decoration: none;
  transition: background 0.22s ease, color 0.22s ease, box-shadow 0.22s ease;
  white-space: nowrap;
}
.nav-link:hover { background: rgba(255, 255, 255, 0.09); color: #fff; }
.nav-icon-container { position: relative; width: 22px; height: 22px; flex: none; display: flex; align-items: center; justify-content: center; }
.nav-icon { width: 22px; height: 22px; opacity: 0.85; transition: transform 0.22s ease, opacity 0.2s ease; }
.nav-link:hover .nav-icon { transform: scale(1.08); opacity: 1; }
.nav-item.active .nav-link {
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.24), rgba(255, 255, 255, 0.12));
  color: #fff;
  font-weight: 700;
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.26), 0 6px 16px rgba(0, 0, 0, 0.2);
}
.nav-item.active .nav-icon { opacity: 1; }
.nav-item.active::before {
  content: '';
  position: absolute;
  left: -12px;
  top: 50%;
  width: 4px;
  height: 22px;
  border-radius: 0 4px 4px 0;
  background: #a7f3b8;
  transform: translateY(-50%);
  box-shadow: 0 0 12px #7ee89a;
}
.rail .nav-item { display: flex; justify-content: center; }
.rail .nav-item.active::before { left: -16px; }
.rail .nav-link { width: 52px; height: 40px; padding: 0; justify-content: center; }
.rail .nav-text { display: none; }
.notification-badge {
  position: absolute;
  top: -6px;
  right: -8px;
  min-width: 16px;
  height: 16px;
  padding: 0 4px;
  border-radius: 999px;
  background: #ff5a5f;
  color: #fff;
  font-size: 10px;
  font-weight: 700;
  line-height: 16px;
  text-align: center;
  box-shadow: 0 0 0 2px #1a5e27;
}

/* ---------- Pie: usuario y cierre de sesión ---------- */
.sidebar-footer { width: 100%; margin-top: 8px; padding-top: 8px; border-top: 1px solid rgba(255,255,255,.1); display: flex; flex-direction: column; gap: 8px; }
.user-card {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px;
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.1);
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.12);
  min-width: 0;
}
.user-avatar {
  width: 38px;
  height: 38px;
  flex: none;
  border-radius: 50%;
  background: linear-gradient(135deg, #a7f3b8, #34d399);
  color: #0e3a17;
  font-weight: 800;
  font-size: 13px;
  display: flex;
  align-items: center;
  justify-content: center;
}
.user-details { min-width: 0; display: flex; flex-direction: column; }
.user-name-title { margin: 0; font-size: 13px; font-weight: 700; color: #fff; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.user-role { font-size: 11px; opacity: 0.7; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.user-territory {
  margin-top: 3px;
  align-self: flex-start;
  max-width: 100%;
  padding: 1px 8px;
  border-radius: 999px;
  background: rgba(167, 243, 184, 0.18);
  color: #b9f6c9;
  font-size: 10px;
  font-weight: 600;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.rail .user-card { padding: 0; background: none; box-shadow: none; justify-content: center; }
.rail .user-details { display: none; }
.logout-button {
  display: flex;
  align-items: center;
  gap: 12px;
  width: 100%;
  padding: 9px 12px;
  border: 0;
  border-radius: 14px;
  background: transparent;
  color: #ffd9d9;
  font: inherit;
  font-size: 13.5px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease, color 0.2s ease;
}
.logout-button:hover { background: rgba(255, 90, 95, 0.2); color: #fff; }
.logout-icon { width: 20px; height: 20px; flex: none; }
.rail .logout-button { width: 52px; height: 44px; padding: 0; justify-content: center; }
.rail .logout-button .nav-text { display: none; }

/* ---------- Pestaña de pliegue ---------- */
.sb-tab {
  position: absolute;
  left: 100%;
  top: 50%;
  margin-top: -30px;
  width: 20px;
  height: 60px;
  padding: 0;
  border: 0;
  border-radius: 0 14px 14px 0;
  background: var(--tab);
  color: #d9f5df;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  z-index: 6;
  box-shadow: inset -1px 0 0 rgba(255, 255, 255, 0.14), inset 0 1px 0 rgba(255, 255, 255, 0.1), 6px 2px 14px rgba(14, 58, 23, 0.22);
  transition: background 0.2s ease;
}
.sb-tab:hover { background: #1c6a2b; }
.sb-tab::before, .sb-tab::after { content: ''; position: absolute; left: 0; width: 12px; height: 12px; pointer-events: none; }
.sb-tab::before { top: -12px; background: radial-gradient(circle at 100% 0, transparent 12px, var(--tab) 12.6px); }
.sb-tab::after { bottom: -12px; background: radial-gradient(circle at 100% 100%, transparent 12px, var(--tab) 12.6px); }
.sb-tab svg { width: 14px; height: 14px; opacity: 0.9; transition: transform 0.28s ease; }
.rail .sb-tab svg { transform: rotate(180deg); }

/* ---------- Etiqueta flotante (menú reducido) ---------- */
.sb-tip {
  position: fixed;
  transform: translateY(-50%);
  background: rgba(20, 40, 25, 0.94);
  color: #fff;
  font-size: 13px;
  font-weight: 600;
  padding: 8px 14px;
  border-radius: 10px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.25);
  z-index: 5000;
  pointer-events: none;
  white-space: nowrap;
}
.sb-tip::before {
  content: '';
  position: absolute;
  left: -5px;
  top: 50%;
  width: 10px;
  height: 10px;
  background: inherit;
  transform: translateY(-50%) rotate(45deg);
}


/* Cerrar sesión: botón de icono dentro de la tarjeta del usuario */
.user-card .logout-button { width: 34px; height: 34px; padding: 0; margin-left: auto; flex: none; justify-content: center; border-radius: 10px; }
.user-card .logout-button .nav-text { display: none; }
.rail .user-card { flex-direction: column; gap: 6px; }
.rail .user-card .logout-button { margin-left: 0; width: 44px; height: 34px; }
.user-details { flex: 1 1 auto; }

/* ---------- Marca en recuadro de cristal (final) ---------- */
.sb-brand {
  position: relative;
  flex-direction: column;
  justify-content: center;
  text-align: center;
  gap: 0;
  width: calc(100% - 4px);
  margin: 2px 2px 12px;
  padding: 18px 14px 16px;
  border-radius: 24px;
  overflow: hidden;
  isolation: isolate;
  background: linear-gradient(160deg, rgba(255, 255, 255, 0.24), rgba(255, 255, 255, 0.07) 55%, rgba(255, 255, 255, 0.12));
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.28), inset 0 1px 0 rgba(255, 255, 255, 0.5), 0 14px 30px rgba(0, 0, 0, 0.22);
  -webkit-backdrop-filter: blur(14px) saturate(160%);
  backdrop-filter: blur(14px) saturate(160%);
}
.sb-brand::before {
  content: '';
  position: absolute;
  inset: 0;
  z-index: -1;
  background:
    radial-gradient(90% 70% at 15% 0%, rgba(190, 255, 210, 0.4), transparent 60%),
    radial-gradient(80% 60% at 100% 100%, rgba(90, 220, 140, 0.28), transparent 60%);
}
.sb-brand::after {
  content: '';
  position: absolute;
  left: 8%;
  right: 8%;
  top: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.9), transparent);
}
/* Insignia circular con contorno fijo (sin pulsación) */
.plantbox {
  position: relative;
  width: 70px;
  height: 70px;
  margin: 0 auto 10px;
  border-radius: 50%;
  background: radial-gradient(circle at 35% 25%, rgba(255, 255, 255, 0.42), rgba(255, 255, 255, 0.1) 70%);
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.45), inset 0 -8px 14px rgba(0, 60, 20, 0.18), 0 8px 18px rgba(0, 0, 0, 0.22);
}
.plant { width: 56px; height: 56px; }
.bt { text-align: center; }
.bt b { font-size: 17.5px; line-height: 1.3; padding-bottom: 2px; }
.bt b span { font-size: 8.5px; line-height: 1; letter-spacing: 0.24em; margin-bottom: -1px; color: #c8f7d6; -webkit-text-fill-color: #c8f7d6; }
.sv-pill { margin-top: 5px; padding: 3px 10px 3px 7px; font-size: 10px; }
.sv-pill svg { width: 11px; height: 11px; }

/* Menú reducido: solo la insignia, sin recuadro */
.rail .sb-brand {
  width: auto;
  margin: 2px 0 12px;
  padding: 0;
  background: none;
  box-shadow: none;
  -webkit-backdrop-filter: none;
  backdrop-filter: none;
  overflow: visible;
}
.rail .sb-brand::before, .rail .sb-brand::after { display: none; }
.rail .plantbox { width: 54px; height: 54px; margin: 0; }
.rail .plant { width: 44px; height: 44px; }

/* Pantallas bajas: recuadro de marca más compacto para que quepa todo el menú */
@media (max-height: 860px) {
  .sb-inner { padding-top: 12px; }
  .sb-brand { padding: 12px 12px 12px; margin-bottom: 8px; }
  .plantbox { width: 54px; height: 54px; margin-bottom: 7px; }
  .plant { width: 44px; height: 44px; }
  .bt b { font-size: 15.5px; }
  .bt b span { font-size: 8px; margin-bottom: -1px; }
  .sv-pill { margin-top: 4px; padding: 2px 9px 2px 6px; font-size: 9.5px; }
  .rail .sb-brand { padding: 0; margin: 2px 0 8px; }
  .rail .plantbox { width: 46px; height: 46px; margin: 0; }
  .rail .plant { width: 38px; height: 38px; }
}

@media (max-height: 800px) {
  .nav-link { padding-top: 6px; padding-bottom: 6px; }
  .nav-item { margin: 0; }
  .nav-group { padding-top: 7px; }
  .quick-links-header { padding-top: 7px; padding-bottom: 7px; }
  .quick-links-wrapper { margin: 0; }
  .user-card { padding: 7px 10px; }
  .sidebar-footer { margin-top: 6px; padding-top: 6px; }
  .sb-brand { margin-bottom: 6px; }
}


/* ===================================
   MODAL DE LOGOUT MODERNO Y ELEGANTE
   =================================== */

/* Overlay con blur y animación */
.logout-modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, 
    rgba(0, 0, 0, 0.4) 0%, 
    rgba(20, 20, 20, 0.6) 50%, 
    rgba(0, 0, 0, 0.8) 100%
  );
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 9999;
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  padding: 20px;
}

/* Contenedor principal del modal */
.logout-modal-container {
  width: 100%;
  max-width: 340px;
  background: #ffffff;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 
    0 20px 40px -12px rgba(0, 0, 0, 0.4),
    0 0 0 1px rgba(255, 255, 255, 0.1),
    inset 0 1px 0 rgba(255, 255, 255, 0.2);
  position: relative;
  transform-origin: center;
}

/* Header con gradiente rojo elegante */
.logout-modal-header {
  background: linear-gradient(135deg, 
    #dc2626 0%, 
    #ef4444 25%, 
    #f87171 50%, 
    #ef4444 75%, 
    #dc2626 100%
  );
  background-size: 300% 300%;
  animation: gradientShift 6s ease infinite;
  padding: 18px;
  position: relative;
  overflow: hidden;
}

/* Patrón de fondo sutil */
.logout-modal-header::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-image: 
    radial-gradient(circle at 25% 25%, rgba(255, 255, 255, 0.1) 0%, transparent 50%),
    radial-gradient(circle at 75% 75%, rgba(255, 255, 255, 0.05) 0%, transparent 50%);
  z-index: 1;
}

@keyframes gradientShift {
  0%, 100% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
}

/* Contenido del header */
.logout-header-content {
  display: flex;
  align-items: center;
  gap: 12px;
  position: relative;
  z-index: 2;
}

/* Contenedor del icono principal */
.logout-icon-container {
  position: relative;
}

.logout-icon-bg {
  width: 48px;
  height: 48px;
  background: linear-gradient(135deg, 
    rgba(255, 255, 255, 0.25) 0%, 
    rgba(255, 255, 255, 0.1) 100%
  );
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  backdrop-filter: blur(10px);
  border: 2px solid rgba(255, 255, 255, 0.2);
  box-shadow: 
    0 6px 24px rgba(0, 0, 0, 0.1),
    inset 0 1px 0 rgba(255, 255, 255, 0.3);
  position: relative;
  overflow: hidden;
}

.logout-icon-bg::before {
  content: '';
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: conic-gradient(
    from 0deg,
    transparent 0deg,
    rgba(255, 255, 255, 0.1) 90deg,
    transparent 180deg,
    rgba(255, 255, 255, 0.1) 270deg,
    transparent 360deg
  );
  animation: iconRotate 4s linear infinite;
}

@keyframes iconRotate {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.logout-icon {
  width: 24px;
  height: 24px;
  color: #ffffff;
  filter: drop-shadow(0 2px 4px rgba(0, 0, 0, 0.2));
  z-index: 1;
  position: relative;
}

/* Texto del header */
.logout-header-text {
  flex: 1;
}

.logout-title {
  margin: 0 0 3px 0;
  font-size: 18px;
  font-weight: 700;
  color: #ffffff;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
  font-family: 'Inter', sans-serif;
}

.logout-subtitle {
  margin: 0;
  font-size: 13px;
  color: rgba(255, 255, 255, 0.9);
  font-weight: 400;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.1);
}

/* Botón cerrar elegante */
.logout-close-btn {
  position: absolute;
  top: 12px;
  right: 12px;
  width: 32px;
  height: 32px;
  background: rgba(255, 255, 255, 0.15);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  backdrop-filter: blur(10px);
  z-index: 3;
}

.logout-close-btn:hover {
  background: rgba(255, 255, 255, 0.25);
  border-color: rgba(255, 255, 255, 0.3);
  transform: rotate(90deg) scale(1.1);
}

.logout-close-btn svg {
  width: 16px;
  height: 16px;
  color: #ffffff;
}

/* Cuerpo del modal */
.logout-modal-body {
  padding: 24px 18px;
  background: #ffffff;
}

/* Sección de advertencia */
.logout-warning-section {
  display: flex;
  gap: 12px;
  margin-bottom: 20px;
  padding: 16px;
  background: linear-gradient(135deg, #fef2f2 0%, #fee2e2 100%);
  border-radius: 10px;
  border: 1px solid #fecaca;
  position: relative;
  overflow: hidden;
}

.logout-warning-section::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0;
  bottom: 0;
  width: 4px;
  background: linear-gradient(to bottom, #dc2626, #ef4444);
}

.logout-warning-icon {
  flex-shrink: 0;
  width: 42px;
  height: 42px;
  background: linear-gradient(135deg, #dc2626 0%, #ef4444 100%);
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 3px 10px rgba(220, 38, 38, 0.3);
}

.logout-warning-icon svg {
  width: 20px;
  height: 20px;
  color: #ffffff;
}

.logout-warning-content {
  flex: 1;
}

.logout-warning-title {
  margin: 0 0 6px 0;
  font-size: 15px;
  font-weight: 600;
  color: #7f1d1d;
  font-family: 'Inter', sans-serif;
}

.logout-warning-text {
  margin: 0;
  font-size: 13px;
  color: #991b1b;
  line-height: 1.4;
}

/* Sección de información */
.logout-info-section {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.logout-info-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 14px;
  background: #f8fafc;
  border-radius: 6px;
  border: 1px solid #e2e8f0;
  transition: all 0.2s ease;
}

.logout-info-item:hover {
  background: #f1f5f9;
  border-color: #cbd5e1;
}

.logout-info-icon {
  width: 20px;
  height: 20px;
  color: #64748b;
  flex-shrink: 0;
}

.logout-info-item span {
  font-size: 13px;
  color: #475569;
  font-weight: 500;
}

/* Footer con botones */
.logout-modal-footer {
  padding: 16px 18px;
  background: #f9fafb;
  border-top: 1px solid #e5e7eb;
  display: flex;
  gap: 10px;
  justify-content: flex-end;
}

/* Botones del modal */
.logout-btn {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 10px 16px;
  border-radius: 8px;
  border: none;
  font-family: 'Inter', sans-serif;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  overflow: hidden;
}

.logout-btn::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
  transition: left 0.6s ease;
}

.logout-btn:hover::before {
  left: 100%;
}

.logout-btn-icon {
  width: 14px;
  height: 14px;
  transition: transform 0.2s ease;
}

.logout-btn:hover .logout-btn-icon {
  transform: scale(1.1);
}

/* Botón cancelar */
.logout-btn-cancel {
  background: linear-gradient(135deg, #f1f5f9 0%, #e2e8f0 100%);
  color: #475569;
  border: 2px solid #cbd5e1;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
}

.logout-btn-cancel:hover {
  background: linear-gradient(135deg, #e2e8f0 0%, #cbd5e1 100%);
  border-color: #94a3b8;
  transform: translateY(-1px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

/* Botón confirmar */
.logout-btn-confirm {
  background: linear-gradient(135deg, #dc2626 0%, #ef4444 100%);
  color: #ffffff;
  border: 2px solid #dc2626;
  box-shadow: 
    0 4px 12px rgba(220, 38, 38, 0.3),
    inset 0 1px 0 rgba(255, 255, 255, 0.2);
}

.logout-btn-confirm:hover {
  background: linear-gradient(135deg, #b91c1c 0%, #dc2626 100%);
  border-color: #b91c1c;
  transform: translateY(-2px);
  box-shadow: 
    0 8px 20px rgba(220, 38, 38, 0.4),
    inset 0 1px 0 rgba(255, 255, 255, 0.3);
}

.logout-btn-confirm:active {
  transform: translateY(0);
  box-shadow: 
    0 2px 8px rgba(220, 38, 38, 0.3),
    inset 0 1px 0 rgba(255, 255, 255, 0.2);
}

/* Animaciones de transición del modal */
.modal-enter-active {
  transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.modal-leave-active {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.modal-enter-from {
  opacity: 0;
  transform: scale(0.8) translateY(20px);
}

.modal-leave-to {
  opacity: 0;
  transform: scale(0.95) translateY(-10px);
}

.modal-enter-to,
.modal-leave-from {
  opacity: 1;
  transform: scale(1) translateY(0);
}

/* Responsividad */
@media (max-width: 480px) {
  .logout-modal-overlay {
    padding: 12px;
  }
  
  .logout-modal-container {
    max-width: 100%;
    border-radius: 14px;
    margin: 0 auto;
  }
  
  .logout-modal-header {
    padding: 16px;
  }
  
  .logout-header-content {
    gap: 10px;
  }
  
  .logout-icon-bg {
    width: 40px;
    height: 40px;
  }
  
  .logout-icon {
    width: 20px;
    height: 20px;
  }
  
  .logout-title {
    font-size: 16px;
  }
  
  .logout-subtitle {
    font-size: 12px;
  }
  
  .logout-close-btn {
    top: 10px;
    right: 10px;
    width: 28px;
    height: 28px;
  }
  
  .logout-close-btn svg {
    width: 14px;
    height: 14px;
  }
  
  .logout-modal-body {
    padding: 18px 16px;
  }
  
  .logout-warning-section {
    padding: 14px;
    gap: 10px;
    margin-bottom: 16px;
  }
  
  .logout-warning-icon {
    width: 36px;
    height: 36px;
  }
  
  .logout-warning-icon svg {
    width: 18px;
    height: 18px;
  }
  
  .logout-warning-title {
    font-size: 14px;
  }
  
  .logout-warning-text {
    font-size: 12px;
  }
  
  .logout-info-section {
    gap: 8px;
  }
  
  .logout-info-item {
    padding: 8px 12px;
    gap: 8px;
  }
  
  .logout-info-icon {
    width: 16px;
    height: 16px;
  }
  
  .logout-info-item span {
    font-size: 12px;
  }
  
  .logout-modal-footer {
    padding: 14px 16px;
    flex-direction: column;
    gap: 8px;
  }
  
  .logout-btn {
    justify-content: center;
    padding: 10px 14px;
    font-size: 12px;
  }
  
  .logout-btn-icon {
    width: 12px;
    height: 12px;
  }
}


/* Enlaces rápidos al final del menú (se desplazan con él) */
.sidebar-nav .quick-links-wrapper { margin: 12px 0 4px; padding-top: 8px; border-top: 1px solid rgba(255, 255, 255, 0.1); flex: none; }
.rail .sidebar-nav .quick-links-wrapper { display: flex; flex-direction: column; align-items: center; margin-top: 8px; }

/* Pantallas muy bajas: la marca se simplifica para dejar sitio al menú */
@media (max-height: 640px) {
  .sb-brand { padding: 8px 10px; margin-bottom: 6px; }
  .plantbox { width: 40px; height: 40px; margin-bottom: 4px; }
  .plant { width: 33px; height: 33px; }
  .bt b span, .sv-pill { display: none; }
  .bt b { font-size: 14px; padding-bottom: 0; }
  .nav-group { padding-top: 5px; }
}
</style>
