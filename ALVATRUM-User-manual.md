# INTRODUCCION
## ¿Qué es Alvatrum?
Alvatrum es tan sólo otro emulador de Spectrum más. No tiene nada especial excepto por el hecho de que está escrito para mi satisfacción personal, y espero que lo disfrutes si decides probarlo.
Alvatrum está íntegramente escrito en Pascal, (más específicamente en Free Pascal + Lazarus). ¿Porqué? simplemente porque es mi lenguaje favorito.

Yo soy un entusiasta del Pascal. En mi opinión, el Pascal es un gran lenguaje de programación; es totalmente estructurado, potente y legible, y en concreto Free Pascal es una potentísima implementación, presente para múltiples plataformas.

# DESCRIPCION

## La ventana principal
![](https://lh3.googleusercontent.com/4eMes9rorNgZ9QrtRKFLmrxhPI9zoFEWozfjSpqweNgXh2xlhWiWQ_p0QLTVfGqFwy04IsFE-gf8TyI1l4fqnOLxU8h3psHMlfkbNG5WfJ7qxVoqhkIh02BeVBaXW8VqBjKgPwLhVg=w2400)

En la pantalla principal podemos distinguir tres zonas principales:
* El área de emulación: Zona donde se ejecuta la emulación de spectrum
* La botonera inferior: Donde tenemos acceso rápido a las funciones principales del emulador
* La botonera lateral: Nos permite acceder a los diferentes cuadros de dialogo con el resto de las funcionalidades del emulador.

Notese el recuadro de puntos que se puede ver alrededor de la zona de emulación. Si está presente significa que el foco está sobre la pantalla de emulación, si no está presente las pulsaciones del teclado no llegarán a la emulación.
Para poner el foco en la zona de emulación simplemente deberemos pinchar sobre esta.

### La botonera inferior
![](https://lh3.googleusercontent.com/hVgHmJeahvJNFCKZk7e4AVkKL5W5hqz0ZqRKIltA5fxUtt1R4yZMpzYSUbtnIvX9GDZqu-CEMG4SN2g7D-N0ZYIRCHUiU-i-3K7fkPmrQ2OhDvwo4RRluVGja4IzD95_T0XUpMclLA=w2400)

De izquierda a derecha la funcionalidad de los botones de la barra inferior es la siguiente:

![](https://lh3.googleusercontent.com/gk8Jm0JYuWS0ZGNHG8sMFxS7ekA_CnoacIxbouQ0L9ab3x9LEQa2Jo9CmdIvKT_l_XHA-Ds7c4MpcAQOUCeldhdx3WFIFL7xA9oojFWlZgKsdpNC58Vab5ecDMz0MC7RRUfu5NaiXA=w640) ![](https://lh3.googleusercontent.com/ODddqGL0qLd6W8y5zU7lmPS9BfkJZt-NiLY_WSVi7Pb9PGg4fpr1n45kjtDizpBysy1FEa4KaGWrbMnUinNJ9J7MYQgJO7624wxl_JbUwYwQsVITJzZtG2wpJJNJL0-qBhVg_UbZUw=w640) Pausar  / reiniciar la emulación (F9).

![](https://lh3.googleusercontent.com/QWnEVJXRNIm6YiysCcwvVTiXr9k6IKTkJFdfRfpBXXN04CcZkkZRAWcRQE_mfQQYSQguD8lapc72vqk6ygvzuqogt49QKsQqpYKZo3vWQnnfJPHOnrdZgEqgkk_JE_D-X0yt1dd8KQ=w2400) Hacer un reset

![](https://lh3.googleusercontent.com/mO40JRxdre-w4SiA4wPaELJLTYicnxjnj4tGizEv2gtyMvTNitxHcXfzHe9SgzKYNrvknHPnU-CKMjlaXM9BgtMLXO2LaJMR7Y1jKZULAph-jSP-nyjNvRV1NL-DRsDAEJs2SANyCA=w640) Avanzar una instrucción (En modo depuración) (F8)

![](https://lh3.googleusercontent.com/qNaM0jvHy6zt7kwmfRBHqQzGHK4fx3GoL96BjN2GpjRRmTScyCA00u7jPT00hqFRfUHSQdT9NMJtyozrIExWvU-tGD7-fqJtTtzQSRIbNoL71NUEq0qomGcKDlG9VviNic6VtMfTZA=w640) Ejecutar hasta la siguiente instrucción, pasando de largo subrutinas y saltos. (F7)

![](https://lh3.googleusercontent.com/ArLYzYRcenoBUzL2qCHZS6fVHqQptlGzRM_91xiHqLmGAbY35VgyFU4iibezn-iKtHraPyXeHg7uIzkATCBFWmivVqTBSf0hcJMhMm5j8wxyltucOjuYk80zMT8LkVbvGyDxgk2OMQ=s48-p-k) Zoom out (Pg Dn)

![](https://lh3.googleusercontent.com/lDDb-YsbaBvoNS79feKKlsrXVtjqDL6-clxcS_ET4Ws-d8fyA_ZrD_9DtIowetI_LaHzOaGcoyy5dRb6MnTdiluwj8qa109IJy_z16reo6DbpeOFkYeXJdRuQvwTcYo8xJ9aTD6sEA=w640) Zoom In (Pg Up)

![](https://lh3.googleusercontent.com/5XaDSk4-JVWzUdHuJa_0f43cu1U6qsHqYccD_0kPO69MbrQ5LktKzDKGuw9zFwJ_WNN3AmZY5w0FGdQ6qr3pb0UmrbNnQiKZ50gAtPSOWlopqcwuL6WgNoWvOAJ3sui-_x_yliVqCg=w2400) Cambiar a pantalla completa (Para pasar de nuevo a modo ventana pulsar F11)

### La botonera lateral
![](https://lh3.googleusercontent.com/LlmRbjMyOWzJf8xSY1YXRS4sk-fiJXK0fIxVUbNfkQbqlalGJcltjyyUJsvl2mldWuI38j4fNeWywxlz68MFSZsOZOqC5ZsLSOi44cPRFDCcgqq4dTbXdAg33TMGDfXbrZxPKJeu2w=w640)

De arriba a abajo la funcionalidad de los botones de la barra lateral es la siguiente:

![](https://lh3.googleusercontent.com/zzu9gGCgAFul3wyHYJ2SDGjZEMHkWxVZTjtiAuCUFZs3i-335qGhYVrw17dYdWvU6Z0x2TIuwl6e7o_Xx-TdDHerwulQ2X-H86IUiRBAHwjQEe2qXhf6W7ZsQQf0xatZad0ZrungFQ=w640) Mostrar/Ocultar la ventana de depuración

![](https://lh3.googleusercontent.com/fsWSwNkjeUPm5O0L1enO-c9OzSnJnKXRdYqos9QztjAy64MHdnArGrDhI6Z5atZrbYkY9gUWoSAXKYHgQcHo5XT3VI08ulAEc6LdG0kK8517TnpRdrWPKdtuv2ViEdmbslUeZoG2wg=w640) Mostrar/Ocultar la ventana de medios de almacenamiento. Nos permitirá acceder al computone o la disquetera.

![](https://lh3.googleusercontent.com/xDtx0Qv5C3et1SlA4xFxYWlbS2SEeZIqyJQ8lLuBSbO9Fjs1ZF8PM7SyevBK6COr9IfLW1YWMMlp0tTwmAsGjNUmDah29d8c4v1qXA4v8ReN9CIhqPjfR_FMXOE4fu5kW-OLbQskGw=w640) Mostrar ocultar un teclado de Spectrum practicable.

![](https://lh3.googleusercontent.com/WLV2ATYzMmB1QVCrMbpUN0tzByQNK5BtONqpb-JGiQjWHCGaI8c1B-tCs-xiQYzBN2n-aUFy7RpbzUEGgIi0EN8i3QQSz_P10w1sA3aLknd0ljVS1PIyGWl2zw7eHGDAE-Z3GolltA=w640) Mostrar/Ocultar las opciones de configuración

![](https://lh3.googleusercontent.com/cDek55BXGQEBZzyReSZznpFw8U12wl23ggT4oiC3S-J-TFDTsODa0foGA66qVyRa5CEpKZUF2Dfe29-w4jZ_BNkzwCsEp2zhkgkZS80kNN8gHfoFYXpDJmLvxwhfhPNvjdHfa55J_w=w640) Mostrar/Ocultar las opciones de sonido

## La vista de depuración

Para poder operar con cualquiera de las opciones de depuración, lo primero que debemos hacer es pausar la emulación para que este entre en modo depuración. 
La vista de depuración consiste en dos partes. La parte superior es común para todas las vistas y muestra el estado de los registros del Z80, el contenido de la pila y la instrucción actual, mientras que la parte inferior es seleccionable mediante los botones 1 al 4 que hay en la parte derecha de la pantalla. Usando estos botones podemos acceder a un total de cuatro vistas: Visor de memoria, Monitor de estado, Visor de instrucciones, Breakpoints.

Adicionalmente, pinchando con el ratón en el valor de cualquier registro podremos modificar su valor a voluntad.

### 1ª Visor de memoria
![](https://lh3.googleusercontent.com/YXEwnGkjgQpLJ7Zaoa9Rlr4wBLMwr_99W33iTV1xU8OoQtu3oLOy5bDE7Y7iowQ0RX42G1t5f57tUkNWySeMJ4uB8GcBIGYncYdU5RqnzxlbM68poAXIGzl0S8IedGhVhgeOu9ZqYQ=w640)

En esta primera vista podemos poner puntos de interrupción simples (breakpoints), poniendo la dirección de interrupción en el primer recuadro de la izquierda. Tanto esta casilla como el resto de las casillas numéricas del emulador permiten la introducción de valores en decimal (por defecto) o hexadecimal anteponiendo el prefijo "x" al numero en cuestión. Pulsando "Enter" o presionando "SET" asignaremos el punto de interrupción, y pulsando el botón "CLR" lo borraremos.

![](https://lh3.googleusercontent.com/a1wwwGxUK74-hRV2YBXzgXdY525qfIW7NfH9R4nhYo_LkRWKZAMU_jg1D66f6g7wVGGrybSs1QWPDlLXj_G67NSzW8ccx8issyud6zjvCyhO30PWBRdIMWxDQzjg3HqRcV7xJGbTIw=w640)

Inmediatamente a la derecha del área de breakpoint encontramos dos valores, el primero de ellos con la información sobre el número de TSTATES desde el ultimo VSYNC y el segundo corresponde al número de TSTATES desde el último reset.

![](https://lh3.googleusercontent.com/8T5BsCr7-v0eIKlLux2euz2W4XyYmEsgRH062xV2iL5rOozaow6qprAbupDStowUhjOrH5dFMLi_HxjhvrgnB82CinppKz0yf2ocONM50la_9Hpxwx6tYbXYsljcqVtBGxB_WWKV_A=w640)

Abajo de las dos áreas anteriores nos encontramos con el visualizador/editor de memoria, que nos permitirirá visualizar 256 bytes del contenido de la memoria del spectrum, comenzando a partir de la dirección de memoria que especifiquemos.

![](https://lh3.googleusercontent.com/NI8BaEvYWU18kUS0l7tI7I79qpU-FjBtancwJnRYhoVPwbN99eQ3WHEcDezklhUDMtY2HytaImW__QDtwaBAtzKLHhfEZeiMdn5-uaRu2Hlt1Oc3P6q6POBLq2rAOEOeLJzBL-VRdw=w640)

Podemos elegir el origen de la visualización haciendo uso del panel que encontramos a la derecha del visualizador:

![](https://lh3.googleusercontent.com/TzQ51E3iZjPIcvIlw3uQDKJoehWOm0zrXLQF0hBNCVIUqWw-xDeEy_J6UWqa4bkgiwJRWxDSbbp8lyQSZzBE48874QcgNX-36VY0fq4Evui2XR0dXeTthHmau5UU2NAGzaqkyQWZEA=w640)

* Si tenemos seleccionada la opción PTR, el visualizador comenzará en la dirección que asignemos en el cuadro de arriba del panel (recordemos que los numeros los pondremos en decimal o en hexadecimal anteponiendo la letra "x").
* Si seleccionamos la opción IX, el visualizador comenzará a partir de la dirección resultante de restar 127 al contenido del registro IX
* Si seleccionamos la opción IY, el visualizador comenzará a partir de la dirección resultante de restar 127 al contenido del registro IY

En cualquiera de los tres casos, quedará coloreada en azul la posición de memoria tomada como referencia, es decir, la seleccionada en la casilla en el caso de PTR, o en los otros dos casos la dirección contenida en el registro IX o en el registro IY respectivamente.

También podremos cambiar el origen del visor de memoria pinchando sobre las etiquetas (BC), (DE), (HL), IX, IY, PC, o pinchando sobre la pila.

En la parte inferior de este panel, podemos encontrar dos casillas de selección:
* La casilla ASCII nos cambiará entre modo de visualización hexadecimal y de texto
* La opción WRITE nos permitirá modificar el contenido de las posiciones de memoria visualizadas.

### Monitor de estado

En la vista del monitor de estado podremos acceder a determinadas informaciones relativas al hardware, como son los bancos de memoria seleccionados, el estado del motor del floppy, o los últimos valores enviados o leidos de los puertos más comunes.

![](https://lh3.googleusercontent.com/9KGQlgB611uaguGYtHF4tVNMz9mUXIVku_uxzGW0XGdeCBalEia0GauhzL76RQKxv58XLBjwHL1g4AtVOS4P8UfW55o0vpHhY2v5kiYHfHRYFfOUuqfbsL9krAhzGd8vtPoERGGd0w=w640)

### Vista de ensamblador

![](https://lh3.googleusercontent.com/4J8k0giujKco1GOudUCXy97Q45JcfMirXwzcUO37lSCQVCGHigSyBrK9ioFIafuBSt48rdYBJt_bdfUcZSCsG0-e6V5uHyHsVxTJproFmtjWHB3FUC2bax6rpnVgDiitLTc-6mt0RA=w640)

Esta vista nos permitirá visualizar varias lineas de ensamblador comenzando a partir de la dirección contenida en el registro PC.

### Editor de Breakpoints

![](https://lh3.googleusercontent.com/ATtyC45AuIHx__p-fwO_hzXkaM-qNMAqiT3GyfM8oeiqoaWdWpIf4KMA5g1ekYUWAJ9s3gOybqjZfviFYi8UL7z-qZPk4TVNHsSrN-fmcmYsAJ8EeKL_EWuOnymFQlY3p24cYt2Q_A=w640)

Ya vimos que en la primera de las vistas podíamos añadir un breakpoint muy sencillo, en el que únicamente indicábamos la dirección de interrupción sin ninguna condición adicional.
En la vista actual podremos especificar múltiples puntos de interrupción complejos, dependientes del contenido de los registros, posiciones de memoria o puertos.
La disposición del editor es en forma de tabla, pudiendo contener varias lineas de hasta tres condiciones por linea.
Cada una de las condiciones de una línea se compone de dos operados y un operador de comparación, uniéndose las tres condiciones entre sí por sendos operadores lógicos "Y".
Por otro lado, el conjunto de lineas de la tabla se unen entre sí por sendos operadores lógicos "O".
Por ejemplo, la configuración de la imagen de abajo 

![](https://lh3.googleusercontent.com/DylKN1F32TnxffgZzVINu-lAmDaKY2wOBJ_NcZfIH94HQ_guXNx3UW026xCh5fKVGRnGupmQYRnr-UfmgegmFBENuAn5WIvrI7g43qb3MDM9ko-7bgLg01wYtc18ODnnm7ol3yd6hg=w640)

equivale a la operación lógica:

`((BC=$FFFF) AND (DE<>0)) OR (MEM(65535)=6)`

El primer operando admite las siguientes posibilidades:
- Registros de Z80: A,F,B,C,D,E,H,L,AF,BC,DE,HL,IX,IY,R,I,PC,SP
- Contenido de memoria: MEM(XXXX), donde XXXX es una dirección de memoria, admite tanto valores en decimal como en hexadecimal anteponiendo la letra x.
- Escritura a memoria: MEMW. Comprueba si se realiza una escritura en una dirección de memoria especificada en el segundo operando.
- Escritura a memoria: MEMR. Comprueba si se realiza una lectura en una dirección de memoria especificada en el segundo operando.
- Valor de puerto de entrada: IN(XXXX), donde XXXX es una dirección de puerto de entrada. Admite valores decimales y hexadecimales.
- Valor de puerto de salida: OUT(XXXX), donde XXXX es una dirección de puerto de salida. Admite valores decimales y hexadecimales.

Existe la posibilidad de desactivar una línea haciendo click sobre la primera casilla de la línea, tras lo que aparecerá el rótulo "OFF". Podremos volverla a activar, haciendo click de nuevo sobre ella.

Así mismo disponemos de un botón para borrar la línea seleccionada y otro para insertar más líneas en caso de necesitarlas.

## La vista de medios de almacenamiento
![](https://lh3.googleusercontent.com/ankxqBZSilAC4paQIw1gZ8fpnDmTHtrLNXGev9jBjlxFzspDveh6d0Y65RlNnWVbp5FZG7jnlUyKkFUxDtmUp4M5nQP40FfsVveemeNihAcu2UFoOkjajxewj500_l_nvRwooPG7PQ=w2400)

Desde la vista de medios de almacenamiento podremos controlar la carga de programas desde cassette o floppy disk.

Para cambiar entre la vista de cassette y la de floppy utilizaremos los botones ![](https://lh3.googleusercontent.com/19YIxyArWoJH-rktISUHpbJfkOEnVRcPoQerrxf2O58DXQImZE0bwLoAgfHIjaJg_BpXjVZLbwkbSf53It31mMVLcTkM38rqzMVqxFqKLHxNGgbGj6mpAmaY3NHHtYJkE1oCAK_6Nw=w2400), aunque solo funcionarán en el caso de que el modelo de spectrum permita la utilización de floppies.

### Vista del cassette
Para los modelos que no soportan disquetera la vista por defecto será un computone como el de la imagen anterior.
Desde esta vista podremos cargar archivos .TAP o .TZX utilizando la botonera del computone. 
Para insertar un cassette pulsaremos sobre el botón de "EJECT" y seleccionaremos el archivo deseado. A la derecha nos aparecerán los bloques presentes en dicho archivo.
Una vez tenemos el cassette en el computone ya estaremos preparados para teclear el típico LOAD"" en el emulador y luego pulsar el botón de "PLAY".
Podemos seleccionar cualquier bloque presente en la cinta haciendo click directamente sobre él o bien utilizando la botonera del computone.

La funcionalidad de los botones del computone es la siguiente:
* REC - Utilizado junto con el boton PLAY nos permitirá salvar programas desde el spectrum
* PLAY - Pondrá el computone en modo reproducción (o grabación si está pulsado el botón REC)
* REW - Retrocede un bloque
* FFW - Avanza un bloque
* STOP - Desactiva el modo PLAY o REC activo en ese momento.
* EJECT - Nos permite insertar un cassette o extraerlo.

Adicionalmente los botones ![](https://lh3.googleusercontent.com/NqpnHVkV6mt8j26l0GGNuS5XOEsS21bGOTEfSbEqncpUmaNPmwaVCYpbk-KkpPxsmjY19PtwzvYEFTv7WHy7a9kzKbdzIScySn7hyQ94B7Pk14uOwQpcbripwqr1ZWmy5T77Ynvsfw=s45-p-k) y ![](https://lh3.googleusercontent.com/epOPag8DybzRlRaKgRHpQwWPaQh9F1ku8vRU4eULWaKtSyJdeaB1jTRqCdg-iWn4SUoWqIpSZkHo1cUM0XwjXbhdMzlZazt2cjev3BrDPV6X07-PunwuYihoR_3pBPhRbfa5MjI9LA=w2400) nos permitirán ir al principio y al final de la cinta respectivamente.

En la botonera de abajo, además de los dos últimos botones citados, disponemos de tres botones adicionales que nos permitirán editar el contenido de la cinta.

Si el archivo es un TAP (no sirve para los TZX), los botones ![](https://lh3.googleusercontent.com/xampbLsSflaGpzNj4FgFKMImp8kBWxHmWPq41trYCBQrwWVJHi8lnJ35tR0clCqUnrs-ktB8Gmrm7DZ6nDsUu1oMFnPA434Ni1LnP0hII4TB_qZMRVxSadvXKH3fZNNaqcnGTMLuqQ=w2400) y ![](https://lh3.googleusercontent.com/Mt9wU5KZvA998L99dblEJIBGVYudIIOE0oVWhrU_vRFiCBgCJ29jBgtfZHi2Kw9OqFDSesZTOb297Mo4jOY1RjRfAKzI4Xolj3l6DaY37OIC3AXqxzLLGuLoUcBnfLLw5rt39LukCA=w2400) nos permitirán mover un bloque hacia adelante o hacia atrás, mientras que el botón ![](https://lh3.googleusercontent.com/2ZaILNNL73A6ttXAjzSC4DPj3vCNiwhXA4JlyptYArepspoEE8zEVBzk5uqRi5PtlLCfQ__uYree07PAKWDq_WBlFcePApeXtKKHvthfnXbMyp0GrdaKEJi56rTBoHFd1PdwVv4J3g=w2400) nos permitirá borrar el bloque. 

Otra manera que tenemos para insertar cintas en el computone es arrastrando un fichero TAP o TZX con el ratón.

También podemos arrastrar archivos .BAS o .BIN hasta el computone. Si no tenemos cargada ninguna cinta, se creará una nueva cinta para lo que nos preguntará el nombre que deseamos darle. En el caso de que tengamos insertada una cinta, añadirá los archivos al final de dicha cinta convirtiéndolos al formato TAP.

### Gestion de snapshots

Para cargar archivos "snapshots" (SP y Z80) utilizaremos los siguientes botones:

![](https://lh3.googleusercontent.com/xdYt_fuKbR5w6ulP597CghmVnapqM1wEFPTp_esLHBPAGn9BlxveNUG5gqbrLvVksWz-RjLI3olnRC7jOQXwxo3kOjQTsyyRztBzFEXHM2eUssykirC6amBlkM4SNhtOYVdHRGRLlQ=w2400) Hace un snapshot del contenido de la memoria del spectrum en formato SNA

![](https://lh3.googleusercontent.com/VF0_k5705uieszmnze74Kh16TyUoHtuqedYCSho9zJ8n1fNcngUcieF5pfgzQ-UkwV-dA8AgZYHegsEJ8wXtRcD3LbGUv7Xw1zko6NYhc5QSmrHyEvzfakZBX4O14JaSC0YkelKEEw=w2400) Carga un archivo .Z80 o .SNA

Otra opción para cargar snapshots es arrastrar el archivo sobre la ventana del emulador.

### Vista de gestion de floppies
![](https://lh3.googleusercontent.com/WjIk0j3YlJUOvv5GZjMV6QuzQj8yjwqwYifMw-RyHR4HNaTchIF8rS_3SFNDahMk_Ox07IVrb4RpMaXetKekRsyV1xChSqKikBfkV8HYM8M7mREffkSCWed__T6K2Rp-UW7FBCP6VQ=w2400)

La vista de gestion de floppies incorpora dos disqueteras (A y B), aunque tenemos la opción de "desconectar" la disquetera B haciendo click sobre la casilla "EN".

Podemos insertar un disco (o expulsarlo) en cualquiera de las dos disqueteras pulsando sobre el botón de expulsar el disco de la disquetera.

Podemos tanto leer como escribir sobre los discos, pero el formateo de los mismos no está emulado, por ahora.

Para evitar escrituras accidentales, existe la posibilidad de marcar la casilla "PROT" que equivale a activar la pestaña de protección del floppy.

Las escrituras a disco se hacen sobre memoria RAM, por lo que si queremos que perduren después de cerrar el emulador podemos pulsar el botón ![](https://lh3.googleusercontent.com/w-DcPwT6uSDa7OTqGIuee19K8An62IxRuY8X9EaDsEw-jpYfOY9UKyGP_e8Wa163Sf-BM_ZULD1clID8beBpwT6DlOzvHtARcVwH2OFQPywFXxlBhT51kNNyfLbA--Ibnt6EnDtoIQ=w2400) que volcará el contenido de la RAM en el archivo DSK seleccionado.
De todas formas el sistema preguntará si deseamos guardar los cambios al salir del emulador.

Como en los casos anteriores, también existe la posibilidad de arrastrar los archivos .DSK hasta cada una de las disqueteras.

## La vista del teclado
![](https://lh3.googleusercontent.com/czvxB_C-gsCHqmwG-vtALdLo0ZQsWhbndWoYsHGYAZNO4cs9qBGSuHBUbv-_-_1Ga-6UV3Pe3NZaGlPBK2qvfmn4TViCP_SNfjNGoz1dpfQrc0EG65_Ztsfvb4jT0PfXYPY87vg6AQ=w2400)

La vista del teclado es un teclado virtual practicable con el ratón, que nos ayudará cuando no recordamos donde están cada uno de los comandos del Spectrum.
Es una vista que tiene su utilidad, sobre todo, para los modelos que utilizan tokens, como el spectrum original.

Cuando pulsamos las teclas CAPS SHIFT o SYMBOL SHIFT, dichas teclas cambiarán de color pasando a estar bloqueadas hasta que volvamos a pulsarlas, permitiendo de esta manera la pulsación simultanea de dichas teclas junto con otras del teclado.
 
## La vista configuración

![](https://lh3.googleusercontent.com/efdoUoR3CfW421o9lt71DQ4LRhgZXWzLj7AwqdmVE4IljZtoh3Fojp4fOMZJ3T8h6itrCM7HVghrJEVpy0zFslqu094QApiOajQXd8cxjwBzA1iEOH2KqqOXmEEVHcUuowpK99WlNw=w2400)

En la vista de configuración podemos seleccionar el modelo de spectrum a emular, cambiar las ROMs del sistema y acceder a la configuración del joystick.

### Configuración del joystick
![](https://lh3.googleusercontent.com/LPS37yOsZlJ9v5scus5AU_n9v4tnSO5n7bkNQ1UldikaAisLOlOLk_2T0avs_YteIt-lD92U_cKNWnSsWTdDmi0IAdsX8SXuFpoHI8OvBt6elA_pfHfS39EhHzaZ3FzRzy7T38X0oQ=w2400)

La configuración del joystick nos permite seleccionar asignar hasta dos joysticks y seleccionar el protocolo del interface.

En la sección "JoyProtocol" podremos seleccionar el protocolo de entre tres posibles:

* Kempston: Seleccionando este protocolo podremos asignar unicamente el joystick de la izquierda.
* Sinclair: Nos permite asignar los dos joysticks
* User: Al igual que con el protocolo Kempston solo podremos asignar un joystick. Con este protocolo podremos simular con el joystick la pulsación de las teclas configuradas en el area "User Joystick".

Una vez seleccionado el protocolo debemos asignar ese protocolo a uno (o dos) joysticks físicos. Para los protocolos de un solo joystick solo nos permitirá configurar el joystick izquierdo.

Las tres opciones posibles de joystick físico son las siguientes:
* Cursor: En este caso las teclas del cursor del PC + la tecla CTRL actuarán como un joystick físico. Ojo, normalmente las flechas del cursor están mapeadas a las teclas "SHIFT"+5,6,7,8, pero si tenemos activado el Cursor para que actue como joystick, para evitar conflictos, dejaran de estar mapeadas a dichas teclas.

* Joystick 1 y Joystick 2: Corresponden con joysticks físicos conectados al PC.

Configuración del "User Joystick"
Si seleccionamos como protocolo el User Joystick, el joystick seleccionado generará pulsaciones sobre las teclas que tengamos configuradas en el cuadro "User joystick". Podremos modificar las teclas configuradas haciendo click en cada una de las direcciones seguido de la pulsación de la tecla que queramos asignar a esa dirección.

### Selección del modelo de Spectrum

![](https://lh3.googleusercontent.com/ZsCJvrkX0n-uW4VK_NsgOzeIcEEm5pbEZqyoiNQaWFfpbbp3o_5mgNnY3BLSYdNo80lwtNe-PLkE9JaqUMtasrzQ3zhaYUr3o_HXMCMU6q1p_XsGOhdnWVdBLTa658ZRQ1BjqFdfiQ=w2400)

Para cambiar el modelo de Spectrum, utilizaremos las flechas de seleccion presentes junto a la imagen del modelo.

Inmediatamente debajo podremos ver las ROMs que hay asignadas a ese modelo. Dichas ROMs se pueden cambiar haciendo click sobre el nombre de cada una de las ROMs.

Si la casilla "Issue 2 behaviour" está marcada el puerto de entrada 254 se comportará tal y como lo hace en el Spectrum Issue 2, esto es relevante en algunos juegos como el Abu Simbel Profanation.
Por último, si la casilla "Keep Aspect Ratio" está marcada y estamos en modo pantalla completa o la ventana está maximizada, se mantendrá la relación de aspecto original (4:3), rellenándose el resto de la pantalla con el color seleccionado. En caso de estar desmarcada se rellenará completamente la pantalla con la imagen de emulación.

## La vista de control de sonido

![](https://lh3.googleusercontent.com/zR-bVfY0wOLrJk-vgEcqrr___DFkHGXuZ2Nr6EcKD1ARzVm8zPwWqo5AO3i4rBu7GAoPOuGvJt2T59L-yAI_nNyntp9rA0DIX7xRDL3L3kOrBWyOvBF3pJzRcuD5NiloLqVcg_Qd8g=w2400)

La vista de control de sonido recopila las opciones relacionadas con el audio.

En esta vista podemos acceder a un mixer que nos permitirá regular el volumen de cada una de las fuentes de audio por separado.

Adicionalmente también tenemos en esta vista una opción para desactivar/activar el sonido AY.

