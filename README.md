# Viaje por la sangre

**Juego educativo 3D dentro del cuerpo humano.** Pilotas una nanonave por las arterias y venas, viajas de órgano en órgano siguiendo la ruta real de la sangre y combates cada germen con el medicamento que sí funciona.

Idea y dirección: **Ing. Angelo Villamar** · Desarrollado con Claude

![Viaje por la sangre](docs/portada.jpg)

## Qué tiene

- **Mundo abierto del sistema circulatorio.** 37 destinos (cerebro, ojo, manos, riñones, pies y más) unidos por las arterias principales del cuerpo. Las arterias se dividen como un árbol y tú eliges por cuál ir.
- **El mapa y el túnel concuerdan.** Cada rama sale donde el mapa la dibuja y en la misma dirección: si en el mapa baja, el vaso baja. Al final de cada arteria están los capilares, y de ahí se regresa por las venas hasta el corazón y los pulmones.
- **15 misiones clínicas** con casos inventados: hay que llegar al órgano correcto y usar el tratamiento correcto antes de que el paciente empeore. Al terminarlas se abre la **Guardia infinita**, con casos generados sin fin.
- **Cuatro modos:** Misiones, Explorar (toca cualquier célula y lee su ficha), Casos (adivina qué tiene el paciente mirando su sangre) y Cine (recorrido automático).
- **Bitácora de 15 fichas** de células, moléculas e intrusos, con valores de referencia y el examen que mide cada uno.
- **Sonido generado en vivo** (latido, ambiente, efectos), sin archivos de audio.

## Capturas

![La nave llegando a una bifurcación del arco aórtico](docs/bifurcacion.jpg)

| Misión | Mapa del cuerpo |
|---|---|
| ![Ficha de una misión](docs/mision.jpg) | ![Mapa con los destinos](docs/mapa.jpg) |

## Cómo abrirlo

No hay que instalar ni compilar nada: es un solo archivo.

1. Abre `index.html` en Chrome, Edge, Safari o Firefox.
2. Pulsa **Entrar**.

Necesita internet la primera vez, porque carga three.js y las fuentes desde una CDN. Funciona en computadora y en teléfono.

Para publicarlo, basta activar **GitHub Pages** sobre la rama principal de este repositorio.

## Controles

| Acción | Teclado | Teléfono |
|---|---|---|
| Dirigir la nave | Mouse o flechas | Arrastrar el dedo |
| Acelerar (se queda acelerando) | W | Botón Acelerar |
| Detener (recarga combustible) | X | Botón Detener |
| Turbo | Espacio | Botón Turbo |
| Dar la vuelta | G | Botón Dar vuelta |
| Onda que despeja la vista | Q | Botón Onda |
| Disparar el medicamento (mantener) | F | Botón Fuego |
| Elegir medicamento | 1 a 6 | Tocar el medicamento |
| Colocar stent (mantener) | E | Botón de acción |
| Mapa | M | Botón Mapa |
| Elegir rama en una bifurcación | Llevar la nave hacia ella | Tocar su nombre |

La glucosa que tocas recarga el combustible. La tecla **0** muestra un panel de diagnóstico con los cuadros por segundo.

## Misiones

| # | Caso | Órgano | Se trata con |
|---|---|---|---|
| 1 | Infección urinaria (*Escherichia coli*) | Riñones | Antibiótico |
| 2 | Gripe (virus de la influenza) | Pulmones | Antiviral |
| 3 | Faringitis estreptocócica | Garganta | Antibiótico |
| 4 | Arteria coronaria tapada | Corazón | Stent |
| 5 | Úlcera por *Helicobacter pylori* | Estómago | Antibiótico |
| 6 | ACV isquémico (coágulo) | Cerebro | Trombolítico |
| 7 | Giardiasis | Intestino delgado | Antiparasitario |
| 8 | Malaria (*Plasmodium*) | Hígado | Antiparasitario |
| 9 | Glucosa por las nubes | Páncreas | Insulina |
| 10 | Hepatitis C | Hígado | Antiviral |
| 11 | Neumonía por neumococo | Pulmones | Antibiótico |
| 12 | Mala circulación en la pierna | Pie | Stent |
| 13 | Candida en la sangre | Corazón | Antifúngico |
| 14 | Meningitis bacteriana | Cerebro | Antibiótico |
| 15 | Gripe complicada | Pulmones | Antiviral y antibiótico |

Usar el medicamento equivocado no hace efecto y le cuesta salud al paciente; por ejemplo, un antibiótico contra un virus.

## Pacientes para comparar (modo Explorar)

Sangre sana, anemia, infección bacteriana, infección viral, glucosa alta, colesterol LDL alto y coágulo en el vaso. Ninguno es una persona real: cada opción cambia lo que flota en la sangre.

## Cómo está hecho

- **Un solo `index.html`** con HTML, CSS y JavaScript, sin servidor ni paso de compilación.
- **three.js 0.160.0** (desde jsDelivr) para el 3D, con materiales y efectos propios: profundidad de campo, brillo y niebla.
- **Web Audio** para todo el sonido.
- **El árbol de arterias** se construye a partir del mismo trazado que dibuja el mapa, y por eso ambos coinciden.
- **Calidad adaptable:** si el equipo no sostiene unos 50 cuadros por segundo, baja la nitidez paso a paso para mantener la fluidez.
- **El progreso** se guarda en el navegador (`localStorage`). No se envía ningún dato a ningún servidor.

## Fuentes del contenido

Los valores de referencia, los tamaños de las células, la relación entre cada germen y su tratamiento, y las ramas de las arterias se revisaron contra MedlinePlus, los CDC y NCBI Bookshelf (StatPearls).

## Qué simplifica

Es una representación estilizada, no una reconstrucción anatómica exacta:

- Incluye las arterias principales con nombre; las ramas pequeñas van agrupadas.
- Se navega un lado del cuerpo; el otro se dibuja en el mapa como espejo.
- Los órganos se muestran como tramos de vaso con su propio aspecto, no como modelos 3D del órgano.
- Las venas de regreso siguen el recorrido de las arterias.

## Aviso

Simulación educativa. Los casos son inventados. No es un diagnóstico ni reemplaza la consulta médica.
