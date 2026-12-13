# Punto a Punto — prototipo 0.1

Prototipo de chat temporal Android a Android usando Google Nearby Connections, estrategia `P2P_POINT_TO_POINT`.

## Qué hace y qué no
- Un teléfono pulsa **ESPERAR CONEXIÓN** y el otro **BUSCAR TELÉFONO**.
- El que busca toca el teléfono encontrado; ambos usuarios deben aceptar la invitación.
- Luego intercambian texto de hasta 500 caracteres mientras la app está abierta.
- El historial se mantiene solo en memoria: no se escribe a archivos, base de datos, preferencias ni servidor. Al terminar, desconectar o cerrar la app, se borra.
- No ofrece mensajería a distancia, reenvío mesh, segundo plano, identidad verificada ni garantía de seguridad ante inspección del propio teléfono.
- Requiere Android con Google Play services y permisos de dispositivos cercanos. En versiones recientes, habilita Bluetooth y Wi-Fi manualmente; Nearby ya no los enciende por sí solo.
- Requiere descargar dependencias al compilar. El intercambio en vivo está pensado para funcionar sin datos una vez compilado/instalado.

## Cómo compilar y probar
1. Abre esta carpeta en Android Studio actualizado.
2. Deja que Gradle descargue las herramientas y la dependencia `play-services-nearby` (la compilación sí necesita internet).
3. Compila e instala la variante debug en dos teléfonos Android reales; un emulador no es suficiente para validar radios.
4. En ambos teléfonos, concede permisos y deja Bluetooth y Wi-Fi activados.
5. En un teléfono toca **ESPERAR CONEXIÓN**. En el otro, **BUSCAR TELÉFONO**, elige el primero y solicita conexión.
6. Comprueben que el código de autenticación mostrado coincide en ambos, acepten y envíen mensajes en ambas direcciones.
7. Toca **TERMINAR Y BORRAR CHAT** y confirma que desaparece el texto; cierra y vuelve a abrir la app para comprobar que no quedó historial.

## Estado de validación
Este entorno de creación no tiene Android SDK, Java/Gradle ni teléfonos conectados. El proyecto fuente está preparado, pero **todavía no se ha compilado ni probado en dispositivos**. El primer paso de la prueba es compilar en Android Studio y corregir cualquier incompatibilidad concreta que aparezca.
