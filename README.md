# Rastreador de PS5 → Telegram

Busca PS5 entre 250 y 500 € cada ~45 segundos (Wallapop, Vinted, Milanuncios, Chollometro y canales de chollos; tiendas cada ~3 min), día y noche, y manda por Telegram solo los anuncios **publicados después del 8-dic-2026 a las 15:40** (los anteriores ya están vistos), con su enlace comprobado. De 0:00 a 8:00 los avisos llegan en silencio.

- **Para recibir avisos:** escribe `/start` al bot en Telegram. `/stop` para dejar de recibirlos.
- **Qué avisa:** Wallapop, Vinted, Milanuncios (solo en mano: provincias de Cuenca y Valencia) (lo más nuevo primero), tiendas de reacondicionado y canales de chollos. De Wallapop, los que se pueden **enviar** (con la protección de Wallapop Envíos) se avisan estén donde estén; los de **solo en mano**, solo si están a menos de 60 km de Cuenca o 50 km de Valencia.
- **Compra segura:** paga siempre dentro de la app (Wallapop Envíos, Vinted, eBay) o en tienda. Nunca Bizum ni transferencia a un particular.
- **Cambiar el presupuesto:** `PS5_ARGS` en `.github/workflows/ps5.yml`. Las zonas de recogida: `ZONAS_EN_MANO` en el mismo archivo.
- **Probar el aviso:** pestaña Actions → «Rastreador PS5» → Run workflow → marcar «prueba».
- **Secretos:** `TELEGRAM_TOKEN` (obligatorio), `TELEGRAM_CHAT_ID` (chats fijos). El estado va en la caché de Actions, no en el repo.
- Cada ejecución dura unos 20 min y al acabar lanza la siguiente; el reloj de GitHub (cada 10 min) hace de reserva.
