# GOVERLINE

**Análisis de fútbol con datos.** Picks Over/Under 2.5 goles explicados, con resultados públicos: aciertos y fallos.

🌐 [goverline.app](https://goverline.app) · 📊 [Historial](https://goverline.app/historial) · 📺 [YouTube](https://www.youtube.com/@goverline) · 𝕏 [@goverline_app](https://x.com/goverline_app) · 💬 [Telegram](https://t.me/goverline)

> +18 · Contenido informativo. Un proyecto de [Petrer LAB](https://petrerlab.com).

---

## Qué es

GOVERLINE es un tipster cuantitativo centrado en un solo mercado: **Over/Under 2.5 goles**. Cada pick sale con su análisis en prosa (por qué, dónde vemos la discrepancia con la cuota y cuáles son sus límites), y cada resultado se publica, salga bien o mal.

## Método

- **Un mercado, mucha profundidad.** Solo O/U 2.5, en ligas filtradas por calidad de datos.
- **Modelo de goles** con forma reciente y señales de partido: xG, tiros, alineaciones, lesiones, H2H y clasificación.
- **Selectividad por edge.** Solo se publica si la probabilidad del modelo supera con margen a la implícita de la cuota. Si no hay valor, no hay pick.
- **Stake disciplinado.** Escala 1–10 ligada a la confianza; banca de seguimiento con sizing fijo.
- **Mejora tipo KEEP/REVERT.** Cada cambio del método se prueba primero en *shadow* contra el método actual (win rate, ROI simulado y CLV) y solo se promueve con evidencia.

## Stack

- **Grok** como cerebro operativo: un equipo de agentes (dirección, ingeniería, auditoría, research, contenido) coordina picks, liquidaciones, web, X, Telegram y YouTube.
- **Datos:** API-Football.
- **Backend:** Python en VPS, con crons para scan, publicación y liquidación solo a final del partido.
- **Web:** goverline.app con blog, historial y planes.
- **Calidad:** cada cambio pasa por pack → auditoría (GATE) → OK humano → aplicación con recibo y verificación.

## Resultados

Todos los picks liquidados, con fecha, partido, cuota, stake y resultado, están en **[goverline.app/historial](https://goverline.app/historial)**. No borramos fallos.

## Autor

Iván Pla · [Petrer LAB](https://petrerlab.com) · España
