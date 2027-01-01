# Guía de uso de Anti-Loss

## 1. Antes de empezar

- Tu reloj o pulsera debe estar **conectado a su app** (por ejemplo, Mi Fitness) y sincronizando.
- Ten el reloj puesto en la muñeca: muchas apps sólo reenvían avisos cuando lo llevas.

## 2. Primera configuración (unos 5 minutos)

1. Abre Anti-Loss y pulsa **Conceder permisos** (Dispositivos cercanos y Notificaciones).
2. En **Su reloj o pulsera**, tu reloj aparece solo si está conectado. Si no, pulsa **Elegir reloj** y búscalo en la lista (puede aparecer como "sin emparejar (BLE)").
3. Pulsa **Iniciar vigilancia**. El círculo se enciende en verde y verás una notificación fija mientras vigila.
4. Si Inicio lo pide, pulsa **Permitir pantalla completa** y **Permitir mostrar encima**. Así verás la pantalla roja de alarma aunque estés usando otra app.
5. Pulsa **Probar alarma** para escuchar cómo suena y pulsa **Detener alarma**.

## 3. Activar el aviso en el reloj

1. En Anti-Loss → **Alertas** → activa **"Vibrar cuando me aleje"**. Es gratis.
2. En la app de tu reloj, activa las notificaciones de Anti-Loss. En Mi Fitness: tu dispositivo → **Notificaciones de aplicaciones** → **Anti-Loss**. En Zepp: **Perfil** → tu dispositivo → **Notificaciones y recordatorios** → **Alertas de apps** → **Anti-Loss**. En HryFine: **Dispositivo** → **Recordatorio de mensajes** → **Anti-Loss** (el nombre puede variar según el reloj). En OHealth (por ejemplo, OPPO Watch S): **Dispositivo** → tu reloj → **Notificaciones** → **Notificaciones de aplicaciones** → **Anti-Loss** (el nombre puede variar según el reloj). En Wear OS (por ejemplo, Moto 360): **Notificaciones** → **Notificaciones de apps** → **Anti-Loss**. En la app, **Ajustes → Guía de uso** muestra los pasos de las demás (Zepp Life, Galaxy Wearable, Huawei Health, Garmin Connect, Fitbit, Wear OS).
3. Vuelve a Anti-Loss → Alertas → **Probar aviso en el reloj**. Tu reloj debe vibrar con "¡Vuelve por tu celular!".

Si no vibra, revisa que las notificaciones de la app del reloj estén activadas y que no esté en modo No molestar.

## 4. Ajustar a tu reloj (si avisa muy tarde o muy pronto)

- **Pulseras y relojes Bluetooth LE** (como la Mi Smart Band 6): suelen funcionar con los valores por defecto.
- **Relojes con Bluetooth Clásico** (como el Redmi Watch 5 Active): ve a **Ajustes › Avanzado › Calibración**, deja el teléfono quieto y mide a la distancia a la que quieras el primer aviso. Usa el valor medido como umbral de "señal débil".
- En **Alertas** puedes cambiar cada cuántos segundos se repite el aviso y cuánto esperar antes de que suene la alarma.

## 5. Ajustes del teléfono para que no se cierre

### Xiaomi, Redmi y POCO (MIUI / HyperOS)

Son los más estrictos. Haz todos estos pasos:

1. Ajustes → Aplicaciones → Administrar aplicaciones → Anti-Loss → **Inicio automático: activado**.
2. En la misma pantalla → **Ahorro de batería → Sin restricciones**.
3. Abre Recientes, mantén pulsada la tarjeta de Anti-Loss y toca el **candado**. Así "Limpiar todo" no la cierra.
4. Otros permisos: activa **"Mostrar en pantalla de bloqueo"** y **"Abrir ventanas nuevas mientras se ejecuta en segundo plano"**.

### Samsung (por ejemplo, Galaxy S26 Ultra)

1. Ajustes → Aplicaciones → Anti-Loss → **Batería → Sin restricciones**.
2. Ajustes → Batería → **Límites de uso en segundo plano** → **Aplicaciones que nunca se suspenden** → añade Anti-Loss (el nombre puede variar según la versión de One UI).

### OPPO, realme y OnePlus (por ejemplo, OPPO Reno 16 F)

1. Ajustes → Aplicaciones → Gestión de aplicaciones → Anti-Loss → **Uso de batería** → activa **Permitir actividad en segundo plano** y, si aparece, **Permitir inicio automático**.
2. Abre Recientes, toca los tres puntos de la tarjeta de Anti-Loss y elige **Bloquear**. Así "Cerrar todo" no la cierra.

Los nombres pueden variar según la versión de ColorOS.

### Motorola (por ejemplo, moto g22)

No hace falta nada más: Anti-Loss vuelve a arrancar sola tras reiniciar.

### Otras marcas

Busca en los ajustes de la app opciones como "Inicio automático", "Ejecución en segundo plano" o "Batería sin restricciones" y actívalas.

## 6. Cosas que conviene saber

- **Tras reiniciar el teléfono**, la vigilancia empieza cuando lo desbloqueas por primera vez.
- **Si apagas el Bluetooth del teléfono**, Anti-Loss se pausa sin hacer sonar la alarma y continúa al encenderlo.
- **Con "No molestar" activado**, Android puede silenciar la alarma si no permites las alarmas en ese modo.
- **Historial**: en la pestaña Historial ves cuándo se alejó, se desconectó o volvió el reloj.

## 7. Problemas frecuentes

| Problema | Solución |
|---|---|
| El reloj no aparece | Abre la app del reloj para que se conecte y vuelve a Anti-Loss |
| La alarma no sonó tras un tiempo con la pantalla apagada | Revisa los ajustes del punto 5 |
| El reloj no vibra al alejarme | Comprueba el punto 3 y que "Vibrar cuando me aleje" esté activado |
| Sale una notificación flotante en vez de la pantalla roja | Permite "Mostrar encima" desde Inicio |
| Suena cuando el reloj sigue cerca | Sube "Esperar antes de sonar" en Alertas (por ejemplo, a 15 s) |
