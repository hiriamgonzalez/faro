# FARO — Financial Decision Operating System

> Tu guía hacia la libertad financiera · Your guide to financial freedom

[![Deploy](https://img.shields.io/badge/deploy-GitHub%20Pages-blue?logo=github)](https://hiriam.github.io/faro)
[![Version](https://img.shields.io/badge/version-2.0.1-green)](https://hiriam.github.io/faro)
[![License](https://img.shields.io/badge/license-Proprietary-red)](./LICENSE)
[![Language](https://img.shields.io/badge/lang-ES%20%2F%20EN-yellow)](https://hiriam.github.io/faro)

**Live app → [hiriam.github.io/faro](https://hiriam.github.io/faro)**

---

## ¿Qué es FARO?

FARO es un sistema de decisión financiera personal diseñado específicamente para la **comunidad hispana en EE.UU.** — inmigrantes, bilingües, con deudas de tarjeta, que envían remesas.

No es solo una app de finanzas. Es un sistema que transforma eventos financieros en decisiones óptimas.

### Por qué es diferente

| | FARO | YNAB | Monarch | Copilot |
|---|---|---|---|---|
| Precio | **$0** | $109/año | $99/año | $99/año |
| Español nativo | ✅ | ❌ | ❌ | ❌ |
| Calculadora de remesas | ✅ | ❌ | ❌ | ❌ |
| Sin banco conectado | ✅ | ❌ | ❌ | ❌ |
| Engine de decisión | ✅ | ❌ | ❌ | ❌ |
| 100% privado | ✅ | ❌ | ❌ | ❌ |

---

## Módulos

- **Dashboard** — Estado financiero en tiempo real, engine de recomendación (RAMSEY/TYSON)
- **Ingresos** — Múltiples fuentes, frecuencias, estimado semanal/anual
- **Gastos** — Categorías, fechas de vencimiento, límites por categoría
- **Deudas** — Estrategia configurable: Avalancha / Bola de nieve / Mixta
- **Proyección** — Simulador de pagos extra, fecha libre de deudas, interés ahorrado
- **Inversiones** — 401(k), IRA, Brokerage, Cripto — con límites IRS 2025
- **Flujo de efectivo** — Periodos quincenales/semanales/mensuales
- **Mi Ruta** — Hoja de ruta de 5 etapas hacia la libertad financiera
- **Metas** — Objetivos de ahorro con proyección de fecha
- **Calculadoras** — ¿Puedo pagarlo?, Remesas (29 monedas), 50/30/20, Fondo emergencia
- **Historial** — Evolución mensual, patrimonio neto, gráficos
- **Indicador FICO** — Estimado educativo basado en principios del modelo FICO
- **Reportes** — Estado financiero completo exportable
- **Configuración** — Perfil, estrategia de deudas, idioma, respaldo

---

## Stack técnico

```
HTML + CSS + JavaScript puro
Sin frameworks · Sin npm · Sin build · Sin servidor
PWA con Service Worker
localStorage — 100% offline
Tamaño: ~946KB · ~16,500 líneas
```

---

## Deploy local

```bash
# Opción 1: Abrir directamente en el browser
open index.html

# Opción 2: Servidor local (evita restricciones CORS de algunos browsers)
python3 -m http.server 8080
# → http://localhost:8080
```

---

## Estructura

```
faro/
├── index.html          # App completa (single file)
├── README.md
├── LICENSE
└── .github/
    └── workflows/
        └── pages.yml   # Auto-deploy a GitHub Pages
```

---

## Contribuir

FARO es software propietario. Si encontraste un bug o tienes una sugerencia, puedes:

- Abrir un [Issue](https://github.com/hiriam/faro/issues)
- Contactar via [Ko-fi](https://ko-fi.com/hiriam)

---

## Apoyar el proyecto

Si FARO te ha sido útil, considera apoyar su desarrollo:

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Invítame%20un%20café-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/hiriam)

---

## Licencia

© 2026 Hiriam Gonzalez — Todos los derechos reservados.

Este software es propietario. No está permitida su redistribución, modificación o uso comercial sin autorización expresa del autor.
