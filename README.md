<div align="center">

<img src="docs/img/logo.png" width="112" alt="Logotipo de Voltio">

# Voltio

**Dibuja circuitos digitales y míralos funcionar.**
Colocas las puertas, las unes con cables, pulsas F12 y el circuito cobra vida.

![Versión 0.2.1](https://img.shields.io/badge/versi%C3%B3n-0.2.1-2f6fd0)
![Windows 10 y 11](https://img.shields.io/badge/Windows-10%20%C2%B7%2011-0078d4)
![Linux](https://img.shields.io/badge/Linux-.deb%20%C2%B7%20.tar.gz-e95420)
![x64 y ARM64](https://img.shields.io/badge/x64%20%C2%B7%20ARM64-555)
![Gratis](https://img.shields.io/badge/precio-gratis-2ea44f)

[**Descargar**](#descargar) · [Primer circuito](#tu-primer-circuito-en-dos-minutos) · [La ventana](#la-ventana-parte-por-parte) · [Para qué sirve cada pieza](#para-qué-sirve-cada-pieza) · [Simular](#simular) · [Ejemplos](#ejemplos-listos-para-abrir) · [Biblioteca](#biblioteca-de-chips) · [Atajos](#atajos) · [Problemas](#si-algo-no-va)

<img src="docs/img/portada.png" width="900" alt="Voltio con un contador de 4 bits, un bus a 45° y el cronograma en hexadecimal">

</div>

## Qué es y para qué sirve

Voltio es un programa para **dibujar esquemas de electrónica digital y simularlos en el momento**. Pones puertas, contadores, memorias o displays en una hoja, los unes y ves en directo qué hay en cada cable: rojo es 1, azul es 0.

Te sirve para:

- **Aprender**: cambias una entrada con un clic y ves cómo se propaga por todo el circuito.
- **Comprobar un diseño antes de montarlo**: Voltio te avisa de una entrada al aire o de dos salidas unidas antes de que gastes una tarde con la protoboard. También te dice en qué pata va cada cable.
- **Documentar**: saca el esquema, el cronograma, la lista de componentes y la tabla de verdad en un PDF listo para entregar.
- **Enseñar**: los colores se ven bien en un proyector y cada ejemplo se abre con doble clic.

Todo está en español. Es gratis, no pide cuenta y no necesita conexión a internet.

## Descargar

| Tu equipo | Descarga | Otra opción |
|---|---|---|
| **Windows**, Intel o AMD (la mayoría) | [**Voltio-windows-x64.exe**](https://github.com/SifG22-Team/Voltio-app/releases/latest/download/Voltio-windows-x64.exe) | [ZIP con los ejemplos](https://github.com/SifG22-Team/Voltio-app/releases/latest/download/Voltio-windows-x64.zip) |
| **Windows** con procesador ARM (Snapdragon…) | [**Voltio-windows-arm64.exe**](https://github.com/SifG22-Team/Voltio-app/releases/latest/download/Voltio-windows-arm64.exe) | [ZIP con los ejemplos](https://github.com/SifG22-Team/Voltio-app/releases/latest/download/Voltio-windows-arm64.zip) |
| **Linux**, Intel o AMD | [**Voltio-linux-amd64.deb**](https://github.com/SifG22-Team/Voltio-app/releases/latest/download/Voltio-linux-amd64.deb) | [.tar.gz para cualquier distribución](https://github.com/SifG22-Team/Voltio-app/releases/latest/download/Voltio-linux-x64.tar.gz) |
| **Linux** en ARM de 64 bits | [**Voltio-linux-arm64.deb**](https://github.com/SifG22-Team/Voltio-app/releases/latest/download/Voltio-linux-arm64.deb) | [.tar.gz para cualquier distribución](https://github.com/SifG22-Team/Voltio-app/releases/latest/download/Voltio-linux-arm64.tar.gz) |

¿No sabes cuál es el tuyo? En Windows: *Configuración → Sistema → Información → Tipo de sistema*. En Linux, escribe `uname -m`: `x86_64` es Intel o AMD; `aarch64` es ARM.

**En Windows** no hay que instalar nada: abre el `.exe` y ya está. Todavía no está firmado, así que la primera vez Windows puede avisar: pulsa *Más información → Ejecutar de todas formas*. Para abrir los `.voltio` con doble clic, elige *Archivo → Asociar archivos .voltio con Voltio*.

**En Linux con `.deb`** (Ubuntu 22.04, Debian 12, Mint 21 o más nuevos):

```bash
sudo apt install ./Voltio-linux-amd64.deb
```

Queda en el menú de aplicaciones y los `.voltio` se abren con doble clic. Los ejemplos están en `/usr/share/doc/voltio/ejemplos`.

**En Linux con `.tar.gz`** (cualquier distribución con glibc 2.35 o posterior):

```bash
tar xf Voltio-linux-x64.tar.gz
cd voltio-*-linux-x64
./voltio                # abrirlo
./voltio --registrar    # opcional: ponerlo en el menú y asociar los .voltio
```

Las sumas para comprobar las descargas están en [`SHA256SUMS.txt`](https://github.com/SifG22-Team/Voltio-app/releases/latest/download/SHA256SUMS.txt).

## Tu primer circuito en dos minutos

Una puerta NAND con dos entradas y una salida:

1. Pulsa **`P`**. Se abre la biblioteca. Escribe `7400 IEC` y pulsa **Intro**; haz lo mismo con `LOGICSTATE` y con `LOGICPROBE (BIG)`. Cierra con **`Esc`**.
2. Las tres piezas están en la lista **DISPOSITIVOS**, a la izquierda. Elige una y haz clic en la hoja para colocarla: dos `LOGICSTATE` a la izquierda, la puerta en el centro y la sonda a la derecha.
3. Acerca el ratón a la punta de una pata: sale un recuadro verde. **Haz clic ahí y luego en otra pata.** El cable se traza solo, rodeando lo que haya en medio.
4. Haz doble clic en las entradas y en la sonda para llamarlas `A`, `B` y `F`.
5. Pulsa **`F12`** y haz clic en `A` y `B`. La sonda solo marca 0 cuando las dos están a 1.
6. Pulsa **`Ctrl+T`** y sale la tabla de verdad:

```text
  A | B || F
 ---+---++---
  0 | 0 || 1
  0 | 1 || 1
  1 | 0 || 1
  1 | 1 || 0
```

Ese mismo circuito ya montado es [`ejemplos/1-puerta-nand.voltio`](ejemplos/1-puerta-nand.voltio).

## La ventana, parte por parte

### Los modos de la barra izquierda

Cada botón cambia lo que hace un clic en la hoja.

| Modo | Para qué sirve |
|---|---|
| **Selección** (flecha) | Elegir, mover y borrar cosas. Arrastrando en vacío eliges varias a la vez. |
| **Componente** | Colocar la pieza elegida en la lista DISPOSITIVOS. |
| **Punto de unión** | Unir dos cables que se cruzan. |
| **Bus** (`B`) | Dibujar una línea gruesa que agrupa muchos cables, para que el esquema se lea mejor. |
| **Etiqueta** (LBL) | Dar nombre a un cable. Dos cables con el mismo nombre están unidos aunque no se toquen. |
| **Texto** (A) | Escribir una nota en la hoja. No conecta nada. |
| **Terminales** | Alimentación, masa y conexiones con nombre entre partes u hojas. |
| **Sonda** | Poner una sonda que muestra el valor de un punto. |
| **Generadores** | Poner relojes y pulsos. |

Debajo están los botones para **girar y reflejar** la pieza.

### Los menús

| Menú | Qué encuentras |
|---|---|
| **Archivo** | Nuevo, abrir y guardar. *Propiedades de la hoja* (tamaño de A4 a A0, orientación y cajetín con título, autor y fecha). Exportar el esquema o el cronograma como imagen PNG, o todo como PDF. |
| **Editar** | Deshacer, rehacer, girar, reflejar, duplicar, copiar, pegar y *Buscar componente*. |
| **Ver** | Zoom, rejilla, cursor en cruz, tema oscuro, colorear los cables al simular y trazado automático. |
| **Biblioteca** | Escoger dispositivos, el gestor de bibliotecas y quitar de la lista los que no usas. |
| **Herramientas** | *Renumerar componentes* (vuelve a poner U1, U2… en orden y junta las puertas en chips), añadir una hoja y crear un subcircuito. |
| **Simulación** | Simular, pausar, avanzar un paso, comprobación eléctrica, tabla de verdad y cronograma. |
| **Ayuda** | La guía rápida con todos los atajos (`F1`). |

### La barra de abajo

A la izquierda, los botones de simular, avanzar un paso, pausar y parar. A la derecha, el estado de las conexiones: **✓ conexiones bien** o el número de avisos. Haz clic para ver la lista y, en cada aviso, para ir al punto de la hoja donde está el problema.

## Cómo se conectan las cosas

- Dos cables que **se cruzan no están unidos**.
- Un cable que **termina sobre otro sí está unido**, y aparece un punto.
- Para unir dos cables que se cruzan, usa el **punto de unión**.
- Dos cables o terminales **con el mismo nombre están unidos**, también entre hojas distintas. Mayúsculas y minúsculas cuentan: `x0` y `X0` son distintos, y Voltio te avisa si tienes los dos.
- Un **bus no une nada por sí mismo**: pon una etiqueta en cada cable que entra o sale para decir qué señal es. Al etiquetar, Voltio te propone la siguiente (`Q0`, `Q1`, `Q2`…).

Al mover o girar una pieza, sus cables la siguen. Con el botón derecho sobre un cable puedes partirlo, rehacer su trazado, etiquetarlo o verlo en el cronograma; sobre una puerta, cambiar su símbolo entre ANSI, IEC y De Morgan sin soltar los cables.

## Para qué sirve cada pieza

### Entradas: lo que tú controlas

| Pieza | Para qué sirve |
|---|---|
| `LOGICSTATE` | La entrada de siempre: un clic la cambia entre 0 y 1. Es la que usa la tabla de verdad. |
| `LOGICTOGGLE`, `BUTTON` | Pulsadores: valen 1 solo mientras los mantienes pulsados. Útiles para un reinicio o un reloj a mano. |
| `SWITCH`, `DIPSW-4`, `DIPSW-8` | Interruptores, sueltos o en bloques de 4 y 8, para dar varios bits a la vez. |
| `HEX-INPUT` | Selector de 0 a F: da un número de 4 bits. Clic arriba suma; clic abajo resta. |
| `KEYPAD-4X4` | Teclado matricial. La tecla pulsada une su fila con su columna: se activan las filas y se leen las columnas, con `PULLUP` o `PULLDOWN`. |
| `DCLOCK`, `PULSE` | Relojes. En `DCLOCK` eliges el periodo; en `PULSE`, la frecuencia. |

### Salidas: lo que miras

| Pieza | Para qué sirve |
|---|---|
| `LOGICPROBE`, `LOGICPROBE (BIG)` | Sondas: muestran 0, 1 o `?` si no hay nada definido. Son las salidas de la tabla de verdad. |
| `LED-RED`, `-GREEN`, `-BLUE`, `-YELLOW` | Lucen con el ánodo (`A`) a 1 y el cátodo (`K`) a 0. |
| `LED-RGB` | Mezcla rojo, verde y azul: ocho colores. |
| `BARGRAPH-8-RED`, `-GRN` | Barra de 8 LED, cómoda para ver un byte. |
| `TRAFFIC-LIGHT` | Semáforo con tres entradas: rojo, ámbar y verde. |
| `MATRIX-8X8-RED`, `-GRN` | Matriz de LED: se enciende el punto cuya fila está a 1 y su columna a 0. |
| `7SEG-BCD` | Display que recibe un número de 4 bits y dibuja la cifra (de 0 a F). El más fácil de usar. |
| `7SEG-COM-CATHODE`, `7SEG-COM-ANODE` | Displays con un cable por segmento, como los reales. Van con un decodificador (`7447`, `7448`, `4511`) o una memoria. |

Los displays también los hay en azul y en verde.

<p align="center">
<img src="docs/img/nuevos-claro.png" width="49%" alt="Selector hexadecimal, interruptores, barra de LED, LED RGB, semáforo y teclado, simulando">
<img src="docs/img/interactivos-oscuro.png" width="49%" alt="LED, matriz, interruptores y pulsador, con el tema oscuro">
</p>

### Conexiones y alimentación

| Pieza | Para qué sirve |
|---|---|
| `POWER`, `GROUND` | Un 1 fijo y un 0 fijo. Úsalos en las entradas que no cambian: una entrada al aire no vale 0. |
| `DEFAULT`, `INPUT`, `OUTPUT`, `BIDIR` | Terminales con nombre: unen puntos lejanos o de otra hoja. Dentro de un subcircuito, `INPUT`, `OUTPUT` y `BIDIR` son sus patas. |
| `LABEL` | Nombre de un cable. |
| `PULLUP`, `PULLDOWN` | Llevan a 1 o a 0 un cable que nadie está controlando. Hacen falta con colector abierto y con teclados. |
| `RX8` | Ocho resistencias en un chip. En la simulación dejan pasar la señal; sirven para dibujar el montaje real. |

## Simular

Pulsa **`F12`** para empezar y para parar. Mientras se simula puedes tocar las entradas y cambiar de hoja, pero no editar el esquema.

| Color | Significa | Qué hacer |
|---|---|---|
| 🟥 Rojo | 1 | |
| 🟦 Azul | 0 | |
| ⬜ Gris | Sin definir: nada le da valor | Conecta esa entrada, o ponla a `POWER` o `GROUND` |
| 🟨 Amarillo | Conflicto: una salida dice 1 y otra 0 | Separa las dos salidas; en un montaje real se calentarían |

### Cronograma (`F9`)

Dibuja la historia de las señales en el tiempo: qué cambió, cuándo y en qué orden. Sirve para entender contadores, registros y todo lo que lleve reloj.

- Salen solos los relojes, las entradas, las sondas y los cables con etiqueta. Para añadir un punto interno: botón derecho en el cable → *Ver este cable en el cronograma*.
- Las señales numeradas se agrupan: `Q0`, `Q1`, `Q2` y `Q3` aparecen como `Q[3:0]` en hexadecimal, decimal o binario. Un clic las despliega.
- La **barra espaciadora** simula de golpe el tiempo que elijas (2 segundos de entrada), sin esperar.
- **CSV…** guarda los datos para abrirlos con Excel o LibreOffice.

### Tabla de verdad (`Ctrl+T`)

Prueba todas las combinaciones de las entradas `LOGICSTATE` (hasta 10) y apunta lo que sale en las sondas. Puedes copiarla o meterla en el PDF.

### Comprobación eléctrica

Revisa las conexiones mientras dibujas. Esto es lo que quiere decir cada aviso:

| Aviso | Qué pasa y cómo se arregla |
|---|---|
| Entrada al aire | Una entrada sin conectar no vale 0: no vale nada. Conéctala o ponla a `POWER` o `GROUND`. |
| Salidas unidas | Dos salidas mandan sobre el mismo cable. Separa una, o usa colector abierto o triestado. |
| Salida de colector abierto sin `PULLUP` | Esa salida solo sabe dar 0. Añade una `PULLUP` para que pueda subir a 1. |
| Entradas unidas sin ninguna salida | Están unidas entre sí, pero nadie les da valor. |
| Cable con un extremo sin conectar | Suele ser un cable que se quedó a un paso de la pata. |
| Cable unido a un bus sin etiqueta | Falta decir qué señal del bus es. |
| Referencia repetida, encapsulado mezclado | Dos piezas se llaman igual, o un chip tiene puertas de dos tipos. Usa *Herramientas → Renumerar componentes*. |
| Subcircuito recursivo, o sin puertos | Un bloque se contiene a sí mismo, o le faltan terminales `INPUT` u `OUTPUT` con nombre. |

## Circuitos grandes: hojas y subcircuitos

- **Varias hojas**: el `+` de abajo añade una. Los terminales y etiquetas con el mismo nombre las conectan.
- **Subcircuitos**: con **+ Subcircuito** haces un bloque propio. Dentro pones terminales `INPUT` y `OUTPUT` con nombre, y esos nombres son las patas del bloque. Lo dibujas una vez y lo colocas las que quieras; un doble clic te enseña lo que lleva dentro.

<p align="center">
<img src="docs/img/jerarquia.png" width="820" alt="Proyecto con dos hojas y un subcircuito, simulando">
</p>

## Del esquema al papel

*Archivo → Exportar a PDF…* enseña las hojas antes de guardarlas. Eliges A4 o A3, vertical o apaisado, y cuánto quieres incluir: solo el esquema o también el cronograma, las listas y la tabla de verdad. El dibujo es vectorial, así que se amplía sin perder calidad. Si el esquema no cabe, se reparte en varias hojas con un mapa de cómo se juntan.

Para pasarlo a la protoboard, haz doble clic en una puerta: Voltio dibuja el chip con sus patas y marca en verde las que usa. Los patillajes salen de las hojas de datos, pero mira la de tu chip antes de darle corriente: algún fabricante puede cambiar algo.

<p align="center">
<img src="docs/img/pdf-dialogo.png" width="49%" alt="Exportar a PDF con la vista previa de las hojas">
<img src="docs/img/patillaje.png" width="49%" alt="El chip con las patas de la puerta marcadas en verde">
</p>

## Ejemplos listos para abrir

Están en la carpeta [`ejemplos`](ejemplos) y dentro del ZIP, del `.tar.gz` y del `.deb`. Ábrelos con `Ctrl+O` y pulsa `F12`.

### 1. Puerta NAND · [`1-puerta-nand.voltio`](ejemplos/1-puerta-nand.voltio)

**Para aprender:** entradas, sondas y tabla de verdad. Es el circuito de [dos minutos](#tu-primer-circuito-en-dos-minutos).
**Prueba esto:** botón derecho en la puerta → *Cambiar símbolo*, y mira la misma NAND en ANSI, IEC y De Morgan.

### 2. Sumador hexadecimal · [`2-sumador-hexadecimal.voltio`](ejemplos/2-sumador-hexadecimal.voltio)

<img src="docs/img/ej-sumador.png" width="760" alt="Dos selectores hexadecimales, un 74283 y un display que muestra E">

**Para aprender:** sumar números de 4 bits con un `74283`. Dos selectores dan `A` y `B`, y el display muestra la suma. Al abrirlo, 9 + 5 = `E` (14).
**Prueba esto:** pon `A = 9` y `B = 8`. El display marca `1` y el acarreo se enciende: 17 no cabe en 4 bits.

### 3. Semáforo · [`3-semaforo.voltio`](ejemplos/3-semaforo.voltio)

<img src="docs/img/ej-semaforo.png" width="760" alt="Un 74161, cuatro puertas y un semáforo en rojo">

**Para aprender:** una secuencia con un contador y puertas. El `74161` cuenta con el reloj y las puertas miran sus dos primeros bits: en 0 y 1 luce el rojo; en 2, el verde; en 3, el ámbar. Por eso el rojo dura el doble.
**Prueba esto:** pulsa `F9` y luego la barra espaciadora. Después haz doble clic en el reloj y cambia el periodo.

### 4. Luces que corren · [`4-luces-que-corren.voltio`](ejemplos/4-luces-que-corren.voltio)

<img src="docs/img/ej-luces.png" width="760" alt="Un 4017 que recorre una barra de ocho LED">

**Para aprender:** el contador `4017`, que enciende una sola salida cada vez, y cómo hacer que un contador se reinicie solo. La salida `Q8` vuelve a su entrada de borrado, así que cuenta 8 pasos en lugar de 10.
**Prueba esto:** lleva a `RST` la salida `Q4` en vez de `Q8`. ¿Cuántas luces corren?

### 5. AND cableado · [`5-and-cableado.voltio`](ejemplos/5-and-cableado.voltio)

<img src="docs/img/ej-and-cableado.png" width="760" alt="Dos puertas 7403 con las salidas unidas, una PULLUP y un LED">

**Para aprender:** por qué existe el colector abierto. Unir dos salidas normales es un error, pero las de la `7403` solo tiran a 0, así que se pueden juntar. La `PULLUP` pone el 1 cuando ninguna tira, y el LED luce solo si las dos puertas lo permiten.
**Prueba esto:** borra la `PULLUP` y mira el aviso. Luego pon dos `7400` en lugar de las `7403`: Voltio te dirá que hay salidas unidas.

### 6. Memoria que escribe HOLA · [`6-memoria-hola.voltio`](ejemplos/6-memoria-hola.voltio)

<img src="docs/img/ej-memoria.png" width="760" alt="Un contador, una EPROM 27C64 y un display de siete segmentos">

**Para aprender:** cómo una memoria sustituye a un montón de puertas. El contador recorre cuatro direcciones y cada byte guardado enciende los segmentos de una letra: `76 3F 38 77` es H, O, L, A.
**Prueba esto:** doble clic en la `27C64` y cambia un byte. También puedes cargar archivos `.hex` (Intel HEX), `.s19` (Motorola) o `.bin`. Este `.hex` lleva las mismas cuatro letras:

```text
:04000000763F387798
:00000001FF
```

### 7. Dos hojas y un subcircuito · [`7-dos-hojas-y-subcircuito.voltio`](ejemplos/7-dos-hojas-y-subcircuito.voltio)

<img src="docs/img/ej-dos-hojas.png" width="760" alt="Un sumador completo repartido en dos hojas con el bloque HA">

**Para aprender:** repartir un diseño. El bloque `HA` es un semisumador hecho una vez y usado dos. La hoja 1 suma `A` y `B`; la hoja 2 recibe el resultado por nombre y le añade el acarreo.
**Prueba esto:** cambia de hoja sin parar la simulación y saca la tabla de verdad, que cuenta con las dos.

## Biblioteca de chips

**141 chips distintos**; las puertas, con símbolo ANSI, IEC y De Morgan. Los de la serie 74 están además en las familias `74ALS`, `74AS`, `74F`, `74HC`, `74HCT`, `74LS` y `74S`. Pulsa **`P`** y busca por número (`74161`), por lo que hace (`contador`) o mezclando palabras (`contador 74ls`).

<p align="center">
<img src="docs/img/biblioteca.png" width="820" alt="La biblioteca, con el símbolo y el encapsulado del chip elegido">
</p>

| Grupo | Para qué sirve | Chips |
|---|---|---|
| Puertas e inversores | Las operaciones básicas: Y, O, NO, O exclusiva | `7400` a `7405`, `7408` a `7414`, `7420`, `7421`, `7425`, `7426`, `7427`, `7430`, `7432`, `7451`, `7454`, `74LS51`, `74LS54`, `7486`, `74132`, `74133`, `74136`, `74266` · `4001`, `4002`, `4011`, `4012`, `4023`, `4025`, `4069` a `4073`, `4075`, `4077`, `4081`, `4082`, `4093` |
| Buffers y drivers | Dar más fuerza a una señal o desconectarla (triestado) | `7406`, `7407`, `7416`, `7417`, `7428`, `7433`, `7437`, `7438`, `7440`, `74125`, `74126`, `74240`, `74241`, `74244`, `74245` · `4049`, `4050` |
| Biestables y latches | Recordar un bit | `7473` a `7476`, `74100`, `74107`, `74109`, `74112`, `74174`, `74175`, `74259`, `74273`, `74373`, `74374`, `74377`, `74573`, `74574` · `4013`, `4027` |
| Contadores | Contar pulsos y dividir frecuencias | `7490`, `7492`, `7493`, `74160` a `74163`, `74168`, `74169`, `74190` a `74193`, `74390`, `74393` · `4017`, `4029`, `4040`, `4518`, `4520` |
| Registros | Guardar o desplazar varios bits; pasar de serie a paralelo | `74164`, `74165`, `74166`, `74173`, `74194`, `74195`, `74595`, `74670` |
| Decodificadores y codificadores | Elegir una salida según un número, o al revés; mover displays | `7442`, `7446`, `7447`, `7448`, `74138`, `74139`, `74145`, `74147`, `74148`, `74154`, `74155`, `74238` · `4511` |
| Multiplexores | Elegir cuál de varias entradas pasa | `74150`, `74151`, `74153`, `74157`, `74158`, `74251`, `74253`, `74257`, `74258` |
| Aritmética | Sumar, comparar, calcular la paridad; una ALU completa | `7483`, `74283`, `7485`, `74688`, `74181`, `74182`, `74280` |
| Memorias | Guardar tablas y datos | `27C64` (EPROM de 8 KB), `6116` y `6264` (RAM de 2 y 8 KB) |

Las puertas de **colector abierto** son `7401`, `7403`, `7405`, `7406`, `7407`, `7409`, `7412`, `7416`, `7417`, `7426`, `7433`, `7438`, `74136` y `74266`.

## Atajos

| Atajo | Qué hace |
|---|---|
| `P` | Abrir la biblioteca |
| `F12` | Empezar o parar la simulación |
| `F9` · `Espacio` | Cronograma · simular de golpe |
| `Ctrl+T` | Tabla de verdad |
| `W` | Empezar un cable en el cursor; mientras cableas, trazado automático sí o no |
| `B` | Dibujar un bus (`Mayús`, esquinas a 45°; `Intro` termina) |
| `R` o `−` · `+` | Girar a la derecha · girar a la izquierda |
| `M` | Reflejar |
| `E` | Buscar un componente por su nombre (`U3`, `U3:A`…) |
| `Ctrl+Z` · `Ctrl+Y` | Deshacer · rehacer |
| `Ctrl+C` · `X` · `V` · `D` | Copiar · cortar · pegar · duplicar |
| Doble clic | Cambiar las propiedades de una pieza |
| Doble clic derecho · `Supr` | Borrar |
| Rueda · `Ctrl`+rueda | Mover la hoja · zoom |
| `F8` · `F6` · `F7` · `F5` | Ver todo · acercar · alejar · centrar en el cursor |
| `G` · `X` | Rejilla · cursor en cruz |
| `F1` | La lista completa |

## Desde la consola

Para sacar informes sin abrir la ventana (en Linux, `voltio` en lugar de `Voltio.exe`):

```powershell
# Informe completo en A4 vertical
Voltio.exe circuito.voltio --pdf informe.pdf --vertical --detalle completa

# Solo el esquema, en A3
Voltio.exe circuito.voltio --pdf plano.pdf --a3 --detalle minima

# Ver qué hay en un archivo de memoria antes de cargarlo
Voltio.exe --leer-memoria tabla.hex
```

En Linux, `--pdf` necesita una sesión gráfica abierta. `--ayuda` enseña todas las opciones. Si algo sale mal, lo explica y termina con un código de error.

## Cuánto gasta

| | |
|---|---|
| Descarga | De 10 a 12 MB el ejecutable de Windows; sin instalador |
| Memoria | Unos 150 MB en Windows 11 y entre 110 y 140 MB en Ubuntu |
| Procesador en reposo | 0 %: solo trabaja cuando algo cambia |
| Procesador simulando | Cerca del 7 % de un solo núcleo, con el ejemplo del semáforo |

## Si algo no va

| Qué pasa | Qué hacer |
|---|---|
| Windows dice que ha protegido el equipo | *Más información → Ejecutar de todas formas*. El programa aún no está firmado. |
| Una salida marca `?` o un cable sale gris | Hay una entrada sin conectar. Haz clic en los avisos de la barra de abajo. |
| Un contador no cuenta | Mira sus entradas de habilitación, carga y borrado: las que no uses van a `POWER` o `GROUND`. |
| Una puerta `7403` nunca da 1 | Es de colector abierto: le falta una `PULLUP`. |
| No puedo editar | Estás simulando. Pulsa `F12` para parar. |
| Un clic en la hoja coloca piezas | Pulsa `Esc` o el modo Selección (la flecha). |
| En Linux no se abre | Hace falta Vulkan u OpenGL. En Debian y Ubuntu: `sudo apt install mesa-vulkan-drivers`. Abriéndolo desde una terminal verás el motivo. |

## Lo que no hace

- No es un simulador analógico: no calcula tensiones ni corrientes, ni el retardo de cada puerta. Las familias (`74LS`, `74HC`…) se comportan igual.
- No tiene microcontroladores ni diseña placas.
- Lo que se escribe en una RAM se pierde al parar la simulación. Lo de la EPROM sí se guarda con el esquema.
- No hay versión para macOS.

## Autoría y licencia

Voltio es un programa independiente de **[SifG22](https://www.sifg.net)**, hecho a partir de documentación pública y hojas de datos. Guarda los esquemas en un formato propio (`.voltio`, que es texto JSON).

Voltio se puede descargar y usar gratis. © 2026 SifG22. El código del programa no es público. Las bibliotecas de código abierto que lleva dentro conservan sus licencias, que van en `LICENCIAS-DE-TERCEROS.txt`.
