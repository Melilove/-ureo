# Memoria de sesión — Proyecto Áureo

**Sesión n.º:** 003
**Fecha:** 26 de mayo de 2026
**Proyecto:** Áureo — app personal de autoconocimiento
**Archivo entregado:** aureo.html v4
**Repositorio:** GitHub activo con aureo.html subido

---

## Qué ocurrió en esta sesión

Sesión de definición del sistema de diseño base y construcción del Eje 1 actualizado. Se resolvieron parámetros pendientes de la sesión 002 mediante cuestionarios interactivos. Se construyó y verificó aureo.html v4. Se estableció que el diseño es un proceso vivo — no se cierra, se afina con el uso.

---

## Sobre el diseño como proceso

**Importante:** el diseño no está "terminado". Hay una base aprobada que no cambia salvo decisión explícita, pero la aplicación del diseño en cada eje, sección y detalle nuevo se decide en el proceso — con preguntas, propuestas y decisiones conjuntas cada sesión.

**Lo que está fijo:** paleta de color, tipografía, filosofía visual, simbología de ejes.

**Lo que sigue abierto:** cómo se aplican esos principios en cada eje nuevo, detalles visuales que emergen del uso real, decisiones de diseño que solo aparecen cuando la app se vive.

**Flujo correcto para cada sesión:**
1. Comentarios de uso — qué se siente bien, qué no, qué falta
2. Ajustes sobre lo existente
3. Construcción del siguiente eje con decisiones de diseño en el camino
4. Preguntas, propuestas e ideas a lo largo del proceso

---

## Sistema de diseño — base aprobada

### Paleta de color
- Noche: #080b11 (fondo principal)
- Noche 2: #0d1219 (tarjetas)
- Oro: #c9a86a (acento principal, místico)
- Cosmos: #7a6aaa (índigo suave — luna, cosmos)
- Salvia: #5db389 (verde vivo — hábitos, naturaleza)
- Ciruela: #9b7d9b (Núcleo, profundo)
- Ocaso: #c47a5a (alertas, calor)
- Marfil día: #f5f0e6 (fondo modo día)

### Tipografía
- Fraunces 200–300: títulos, fechas, palabras clave, nombres propios
- Spectral 300: cuerpo de texto, mensajes, notas
- Sin bold nunca. Pesos 200–300 únicamente.

### Modo día/noche
- Automático según sistema operativo del celular
- Botón manual dentro de Ajustes (⚙ en cabecera del Umbral)
- Día = marfil cálido #f5f0e6, no blanco clínico

### Filosofía visual
- Solo lo esencial visible. Símbolos reemplazan texto donde sea posible.
- Información progresiva: detalle al tocar, no al cargar.
- Alertas viven dentro del elemento que las origina — no puntos externos encima.
- Indicadores de hábito son temporales: nacen cuando el hábito falla, desaparecen cuando ya no se necesitan (21 ciclos consecutivos cumplidos).
- Lenguaje en primera persona, voz estoico-epicúrea. La app habla desde mí, no sobre mí.

### Simbología aprobada
- ☉ Umbral · ❀ Mundos · ◈ Finanzas · ☾ Núcleo
- ✦ ideas · 🐈 gatas · ⬡ vínculos · ◇ decretos · ❧ plantas · ❉ hobbies · ➤ viajes
- ◐ sombra/alerta suave · ◉ arenero

---

## Eje 1 — Umbral — construido (85% — ajustes de diseño pendientes)

### Cabecera
- Fecha: "martes 26" — día de la semana + número. Toca para ver fecha completa (toast).
- Saludo según hora del día.
- Botón ⚙ para Ajustes.

### Carta del tarot
- Aparece colapsada: símbolo + nombre + palabra clave + hint.
- Al expandir: orientación · símbolo grande · nombre · palabra clave · mensaje · ciclo lunar (8 fases, actual iluminada) · número del día con mensaje.
- 78 cartas completas. Estable las 24 horas. ~1/3 probabilidad invertida.

### Secciones en primera persona
- "lo que hoy elijo hacer" — intenciones. Se limpian al día siguiente; sobreviven las pendientes.
- "lo que cultivo" — hábitos columnas verticales mini.
- "lo que recuerdo" — eventos con categoría y color (personal/salud/viaje/otro).
- "lo que pienso" — notas libres, últimas 3 visibles.
- "mis ideas" — lista de ideas capturadas.

### Hábitos — formato columnas mini
- Símbolo arriba (toca para marcar hoy) · 7 barras verticales (una por día) · nombre pequeño abajo (toca para ver mes completo).
- Símbolo brilla cuando el hábito del día está cumplido.
- Predefinidos: 🏋 Gym · 🐈 Arenero · 📖 Leer · ✦ Crear · ◇ Crecer · 💧 3L agua.

### Botón flotante ✦
- Siempre visible en toda la app.
- Toca en cualquier momento → captura idea espontánea desde hoja inferior.

### Arenero de Lina y Frida
- Temporizador 48h con timestamp.
- Indicador ◐ en Mundos cuando supera el límite.
- Racha 21 ciclos: al llegar, el indicador desaparece para siempre.

### Portal del Núcleo
- Pantalla de transición visual antes de la clave musical.

### Ajustes
- Toggle modo día/noche + opción automático.
- "Guardar copia de mis datos" / "Restaurar desde copia" — local, sin costo.

---

## Estado del proyecto

- **Avance global:** ~32%
- **Eje 1 Umbral:** 85% (ajustes pendientes de uso real)
- **Eje 2 Mundos:** 20% (arquitectura definida, falta estética cristal y constelación de vínculos)
- **Eje 3 Núcleo:** 30% (portal + clave musical, falta nube de pensamientos e identidad)
- **Eje 4 Conocimiento Vivo:** 0% (requiere API de Claude, se construye al final)
- **Sesiones realizadas:** 3 de ~7–9 estimadas
- **App usable completa:** estimada sesión 006
- **App terminada v1:** estimada sesión 007

---

## GitHub
- Repositorio activo con aureo.html v4 subido.
- Flujo cada sesión:
  ```
  git add aureo.html
  git commit -m "descripción"
  git push
  ```

---

## Nombre de la app — en proceso

- Áureo como nombre de trabajo.
- Energía buscada: proceso, transformación, origen, materia prima.
- Forma: una palabra, con símbolo ♏ integrado, pensando en marca.
- Candidatos: PRIMA · CORE · EMBER · LUMEN · RAW · QUARTZ · GRANO.
- Lumen y Ember existen como apps en el mercado.
- **melitalove** como seudónimo y marca personal — pendiente Ruta A (app se llama melitalove) o Ruta B (melitalove es paraguas, app tiene nombre propio).

---

## Visión de negocio

- Esta app es el prototipo personal. La app para Escorpio en general será distinta.
- Monetización futura: venta directa · suscripción con IA · expansión por los 12 signos · talleres · B2B coaches.
- Secuencia: usar un mes → documentar → construir → compartir proceso → lanzar.

---

## Pendientes para sesión 004

- [ ] Comentarios de uso del Eje 1 — qué se siente bien, qué no
- [ ] Ajustes de diseño pendientes del Eje 1
- [ ] Definir y construir Eje 2 — Mundos con estética cristal/transparencia
- [ ] Constelación de vínculos con signo zodiacal
- [ ] Avanzar en nombre final
- [ ] Decisión melitalove como marca

---

## Detalles técnicos

- Stack: HTML + CSS + JS vanilla, un solo archivo. PWA.
- Fuentes: Fraunces + Spectral (Google Fonts).
- Persistencia: localStorage prefijo aureo_ (tareas = aureo_tareas por compatibilidad).
- Modo día/noche: CSS variables en :root y [data-modo="light"]. Detecta prefers-color-scheme + override manual.
- Clave musical: Web Audio API, notas Do–Si con oscilador sine.
- Botón flotante ✦: position fixed, z-index 25, modal sheet desde abajo.
- Arenero: timestamp aureo_areneroTS + racha aureo_areneroRacha.
