# ⚽ Álbum Panini 2026

Aplicación web para gestionar tu álbum Panini FIFA World Cup 2026.  
Funciona directamente en el navegador — sin instalación, sin servidor.

## ¿Qué hace?

- **Resumen del álbum** — estadísticas de tengo / faltantes / repetidas con porcentaje de avance
- **Gráfica por país** — pie chart interactivo con detalle de faltantes y repetidas por selección
- **Intercambio con amigo** — compará listas, seleccioná figuritas, confirmá el cambio y generá listas actualizadas

## ¿Cómo usarlo?

1. Abrí `index.html` en Chrome, Edge o Safari
2. En la pestaña **Resumen**, cargá tu lista copiada desde WhatsApp
3. Explorá la **Gráfica** para ver el estado por país
4. En **Intercambio**, cargá la lista de tu amigo y seleccioná las figuritas a intercambiar

## Formato de lista compatible

```
Me faltan:
ARG 🇦🇷: 5, 12, 34
BRA 🇧🇷: 7, 89

Repetidas:
MEX 🇲🇽: 3, 3, 15
ESP 🇪🇸: 22
```

## Tecnologías

- React 18 (CDN)
- ECharts 5 (CDN)
- Babel Standalone (CDN)
- HTML/CSS puro — un solo archivo, sin build step

## Requisitos

- Navegador moderno (Chrome, Edge, Firefox, Safari)
- Conexión a internet la primera vez (para cargar librerías desde CDN)
