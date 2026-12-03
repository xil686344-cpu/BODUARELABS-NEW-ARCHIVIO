[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | 🇪🇸 **Español** | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Archivio

![Archivio: pega, archiva, presta, encuentra](docs/screenshot-archivio-es.png)

![Demostración de Archivio: pega, ubica, presta, busca — paso a paso](docs/demo-archivio-es.gif)

Web app, tu **archivo local de documentos con ubicaciones físicas**: pega el texto, extrae protocolo y fecha — registra sala/estante/caja para encontrar siempre el original, controla préstamos (quién tiene qué), gráficos mensuales + por tipo, búsqueda por etiquetas y exportar CSV. Todo queda en tu dispositivo. Funciona en **Mac, PC, iOS y Android**. ★ BoduareLabs ©.

## Funciones

- 🧾 Análisis de texto pegado: título, fechas (ES + ISO), protocolos/códigos (prot./AZ/n.)
- 📦 Ubicación física por documento: sala / estante / caja — nunca pierdas un original
- 🤝 Préstamos: estado + persona, devolución con un toque, pestaña Préstamos con quién tiene qué
- ⚠️ Aviso de datos sensibles (IBAN, teléfonos, documentos) antes de guardar
- 📤 Exportar CSV, 🌐 5 idiomas UI, cero dependencias, instalable, 100% offline

## Inicio rápido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Archivio.git
cd BoduareLabs-NEW-Archivio
```

1. Abre `index.html` (o `python3 server.py`).
2. + Nuevo: pega el texto, pulsa Analizar, indica la ubicación física, Guarda.
3. Préstamos muestra quién tiene qué; Archivo muestra totales y gráficos; Buscar filtra por texto o etiqueta.

## Privacidad

Todo queda en tu dispositivo (localStorage). La documentación interna está en italiano.

## Monterey en Mac Pro 2013 (Trashcan): TIPS y SOLUCIONES

Pensado para este Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon de 6 núcleos, 64 GB de RAM, doble AMD FirePro D500 — con macOS Monterey (12.x)**, el último macOS oficial para esta máquina. Catalina sigue siendo compatible: abajo hay notas adicionales para Monterey.

- **Navegador**: en Monterey usa Chrome o Firefox actualizados (Safari 16 vale para lo básico; micrófono y dictado van mejor en Chrome). Todo corre en local: abre `index.html` o `python3 server.py 808X` y ve a http://localhost:808X.
- **Micrófono**: concédelo al navegador en Ajustes del Sistema → Privacidad y Seguridad; el dictado usa la voz integrada del navegador.
- **Instalable y offline**: en iPhone/Android Compartir → Añadir a inicio; en Mac/PC funciona como página offline. Sin cuenta, sin nube.
- **WORKAROUND puertos**: si el puerto está ocupado cámbialo (`python3 server.py 8085`) o cierra la otra app — el Trashcan Pack usa 8081–8098.

## Licencia

**MIT © 2026 BoduareLabs** — texto completo en [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
