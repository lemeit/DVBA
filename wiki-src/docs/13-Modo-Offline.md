> [← Sello institucional v4](12-Sello-Institucional.md) · [Índice](00-Indice.md) · [Preguntas frecuentes →](14-FAQ.md)

# Modo offline y sincronización

Las 2 apps móviles (lite y completa) están diseñadas para funcionar **sin internet**.

### Qué funciona offline

- Login persistente (una vez que el usuario ingresó al menos una vez con internet).

- Captura de fotos con GPS.

- Cola local con IndexedDB / localStorage.

- Cartografía cacheada: rutas provinciales, límites de partidos y red vial secundaria.

- Todas las capas visuales del mapa (excepto los tiles satelitales, que sí requieren internet).

### Qué requiere internet

- Sync de la cola a Supabase.

- Cargar fotos ya subidas (Storage).

- Refresh del token JWT (aunque el sistema lo tolera hasta 30 días).

### Sincronización automática

Cuando la app detecta que volvió la conexión, procesa la cola en background. Aparece un toast informando cuántas fotos se enviaron.

### Indicador visual de modo offline (v9.95.30+)

Cuando no hay internet real (aunque el celular diga que está "conectado" al WiFi o 4G), aparece una **pill naranja fija arriba a la derecha** con el texto **"⚠ SIN INTERNET · modo offline"**. El indicador se enciende y apaga solo según el estado de conectividad real, verificado con un ping liviano (HEAD de 2 segundos) a Supabase.

El indicador también aparece si el browser pierde la señal mientras la app está abierta — útil en campo para saber al toque si los relevamientos van a quedar en la cola local o si se van a sincronizar en vivo.

### Arranque garantizado sin internet (v9.95.30+)

A partir de v9.95.30, la app **siempre arranca al toque desde caché**, sin importar el estado de la red. Antes, cuando el celular reportaba estar conectado pero no había internet real (señal débil, WiFi captiva, etc.), la app quedaba 30 a 60 segundos esperando a que fallaran los chequeos online antes de mostrar nada.

La validación online (perfil, sesión, ambiente) corre **en segundo plano** con timeouts defensivos de 3 a 5 segundos. Si el ping real falla o algún paso se cuelga, la app sigue funcionando con los datos locales y se enciende el indicador de modo offline.

Requisito: haber abierto la app al menos una vez con internet, para que el Service Worker precache los recursos y guarde la sesión.

### Gestión de pendientes (lite)

Botón **📤 Sin enviar** del footer abre una lista con las fotos en cola. Podés reintentar el envío o borrar las que fallen (ej. una foto sin GPS que quedó huérfana).

💡 Tip · Cache del Service Worker

Al haber una versión nueva del sistema, aparece un banner verde arriba:

"Hay una versión más nueva"

. Tocá

Actualizar

para bajar los últimos cambios. Sin esto, la app puede quedar con una versión vieja cacheada.
