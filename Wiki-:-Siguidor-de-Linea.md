__Wiki del Sistema de Seguimiento de Línea Autónomo__

****1. Introducción: ****
El presente proyecto consiste en el desarrollo de un robot seguidor de línea autónomo basado en visión artificial y control en tiempo real. El sistema se encuentra dividido en dos módulos principales: una Raspberry Pi encargada del procesamiento de imágenes y un controlador MegaPi basado en el microcontrolador ATmega2560, programado mediante FreeRTOS. La Raspberry Pi captura imágenes utilizando una cámara USB y procesa la información mediante técnicas de visión artificial para determinar la posición de la línea de seguimiento. Posteriormente calcula un ángulo de corrección y una dirección de movimiento, los cuales son enviados al MegaPi mediante comunicación serial UART. Por su parte, el MegaPi recibe los datos enviados por la Raspberry Pi, controla los motores del robot y ejecuta algoritmos de corrección de trayectoria. Además, incorpora un sistema de detección de obstáculos mediante interrupciones que permite realizar maniobras de recuperación de manera automática.

****2. Procesamiento de Imagen en Raspberry Pi****

****2.1 Captura de Imagen****
La primera etapa del sistema consiste en la adquisición de imágenes mediante una cámara USB conectada a la Raspberry Pi. Para mejorar la velocidad de procesamiento se utiliza una resolución reducida de 160 × 120 píxeles. Código Implementado

`cap = cv2.VideoCapture(0)`

`cap.set(cv2.CAP_PROP_FRAME_WIDTH, 160)`
`cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 120)`

Explicación: La instrucción VideoCapture(0) inicializa la cámara principal conectada al sistema. Posteriormente se configura la resolución de captura, disminuyendo la cantidad de píxeles procesados en cada ciclo y aumentando la velocidad de ejecución.

****2.2 Región de Interés (ROI)****
Con el objetivo de reducir la carga computacional, únicamente se procesa la parte inferior de la imagen, ya que es donde normalmente aparece la línea de seguimiento. Código Implementado:

`ROI_Y_MIN, ROI_Y_MAX = 40, 120`

`roi_frame = frame[ROI_Y_MIN:ROI_Y_MAX, :]`

Explicación: La región de interés corresponde a las filas comprendidas entre los píxeles 40 y 120 de la imagen. Esto permite ignorar zonas irrelevantes y concentrar los recursos de procesamiento únicamente donde se encuentra la trayectoria.

****2.3 Conversión a Escala de Grises****
La imagen RGB capturada es convertida a escala de grises para simplificar el procesamiento posterior. Código Implementado:

`gray = cv2.cvtColor(`
    `roi_frame,`
    `cv2.COLOR_BGR2GRAY`
`)`

Explicación: La conversión elimina la información de color y conserva únicamente los niveles de intensidad luminosa. Esto reduce la complejidad de los algoritmos de procesamiento de imagen.

****2.4 Filtrado Gaussiano****
Para disminuir el ruido presente en la imagen se aplica un filtro Gaussiano. Código Implementado:

`blur = cv2.GaussianBlur(`
    `gray,`
    `(5,5),`
    `0`
`)`

Explicación: El filtro suaviza pequeñas variaciones de intensidad provocadas por ruido electrónico o cambios de iluminación, permitiendo obtener resultados más estables durante la detección de la línea.

****2.5 Detección de Bordes mediante Canny****
Una vez suavizada la imagen se aplica el detector de bordes Canny. Código Implementado: 

`canny_edges = cv2.Canny(`
    `blur,`
    `50,`
    `150`
`)`

Explicación: El algoritmo Canny identifica cambios bruscos de intensidad luminosa y genera una imagen que contiene únicamente los bordes detectados.

****2.6 Transformada de Hough Probabilística****
Después de obtener los bordes se utiliza la Transformada de Hough Probabilística para detectar segmentos rectos. Código Implementado:

`lines = cv2.HoughLinesP(`
    `canny_edges,`
    `rho=1,`
    `theta=np.pi/180,`
    `threshold=20,`
    `minLineLength=15,`
    `maxLineGap=10`
`)`

Explicación:Este algoritmo identifica líneas rectas dentro de la imagen. La información obtenida sirve como apoyo cuando la línea principal deja de ser visible temporalmente.

****2.7 Visualización de las Líneas Detectadas****
Las líneas detectadas son dibujadas sobre la imagen para facilitar el análisis visual del funcionamiento del algoritmo. Código Implementado:

`if lines is not None:`
    `for line in lines:`
        `x1, y1, x2, y2 = line[0]`

        `cv2.line(`
            `frame,`
            `(x1, y1 + ROI_Y_MIN),`
            `(x2, y2 + ROI_Y_MIN),`
            `(255,0,0),`
            `2`
        `)`

Explicación: Cada línea encontrada mediante la Transformada de Hough se representa sobre la imagen original utilizando segmentos de color azul.

****2.8 Umbralización Automática mediante Otsu****
La imagen filtrada se convierte en una imagen binaria. Código Implementado:

`_, thresh = cv2.threshold(`
    `blur,`
    `0,`
    `255,`
    `cv2.THRESH_BINARY_INV + cv2.THRESH_OTSU`
`)`

Explicación: El método de Otsu calcula automáticamente el mejor valor de umbral para separar la línea del fondo.

****2.9 Operaciones Morfológicas****
Para mejorar la calidad de la imagen binaria se aplican operaciones de erosión y dilatación. Código Implementado:

`kernel = np.ones((3,3), np.uint8)`

`thresh = cv2.erode(`
    `thresh,`
    `kernel,`
    `iterations=1`
`)`

`thresh = cv2.dilate(`
    `thresh,`
    `kernel,`
    `iterations=2`
`)`

Explicación: La erosión elimina pequeños puntos de ruido mientras que la dilatación recupera el grosor de la línea principal.

****2.10 Detección de Contornos****
A partir de la imagen binaria se buscan regiones conectadas. Código Implementado:

`contours, _ = cv2.findContours(`
    `thresh,`
    `cv2.RETR_EXTERNAL,`
    `cv2.CHAIN_APPROX_SIMPLE`
`)`

Explicación: Los contornos representan objetos detectados dentro de la imagen. Posteriormente se selecciona el contorno más grande.

****2.11 Selección del Contorno Principal****
Se considera que el contorno con mayor área corresponde a la línea de seguimiento. Código Implementado:

`biggest = max(`
    `contours,`
    `key=cv2.contourArea`
`)`

Explicación: Al seleccionar el contorno más grande se minimiza la probabilidad de seguir objetos ajenos a la trayectoria.

****2.12 Cálculo del Centroide****
Una vez identificado el contorno principal se calcula su centroide. Código Implementado:

`M = cv2.moments(biggest)`

`cx = int(M["m10"]/M["m00"])`
`cy = int(M["m01"]/M["m00"])`

Explicación: Los momentos geométricos permiten obtener la posición media de la línea dentro de la imagen.

****2.13 Cálculo del Error****
El error se obtiene comparando la posición de la línea con el centro de la imagen. Código Implementado:

`error_x = cx - CENTRO_PANTALLA`

Explicación: Un valor negativo indica que la línea está a la izquierda. Un valor positivo indica que se encuentra a la derecha.

****2.14 Cálculo del Ángulo de Corrección****
El ángulo de corrección se calcula mediante relaciones trigonométricas. Código Implementado:

`angulo_radianes = math.atan2(`
    `abs(error_x),`
    `FOCAL_PIXELS`
`)`

`angulo_grados = min(`
    `int(math.degrees(angulo_radianes)),`
    `65`
`)`

Explicación: La función atan2 permite calcular el ángulo que representa la desviación de la línea respecto al centro de la cámara.

****2.15 Determinación de la Dirección****
La dirección se determina utilizando el signo del error. Código Implementado:

`if error_x < -10:`
    `direccion = 'I'`

`elif error_x > 10:`
    `direccion = 'D'`

`else:`
    `direccion = 'F'`

Explicación: La letra enviada indica la acción que debe realizar el robot:
* * I: Izquierda.
* * D: Derecha.
* * F: Frente.

****2.16 Comunicación UART****
La información calculada se envía al MegaPi mediante UART. Código Implementado:

`mensaje = f"{angulo_grados},{direccion}\n"`

`arduino.write(`
    `mensaje.encode()`
`)`

Explicación: El mensaje contiene el ángulo calculado y la dirección requerida para corregir la trayectoria del robot.





__****3. Control del Robot mediante MegaPi y FreeRTOS****__

****3.1 Descripción General****
El MegaPi es el encargado de ejecutar el control de movimiento del robot. Recibe continuamente la información enviada por la Raspberry Pi mediante comunicación serial UART y, a partir de ella, calcula las velocidades necesarias para cada motor. Además, implementa un sistema de detección de obstáculos basado en interrupciones y utiliza FreeRTOS para ejecutar múltiples tareas de manera concurrente.

****3.2 Declaración de Motores****
El robot utiliza cuatro motores de corriente directa conectados al controlador MegaPi.Código Implementado:

`MeMegaPiDCMotor motor_1(1);`
`MeMegaPiDCMotor motor_9(9);`
`MeMegaPiDCMotor motor_2(2);`
`MeMegaPiDCMotor motor_10(10);`

Explicación: Cada objeto representa uno de los motores conectados al MegaPi. Estos motores son utilizados para controlar de forma independiente cada lado del robot, permitiendo realizar correcciones de trayectoria mediante control diferencial.

****3.3 Configuración de la Comunicación UART****
La comunicación serial fue implementada mediante acceso directo a registros AVR, sin utilizar las funciones Serial.begin(), Serial.read() o Serial.write() de Arduino. Código Implementado:

`#define USART_BAUDRATE 9600`

`#define UBRR_VALUE (((F_CPU / (USART_BAUDRATE * 16UL))) - 1)`

Explicación: Se define una velocidad de comunicación de 9600 baudios y se calcula automáticamente el valor que debe cargarse en el registro UBRR para generar dicha velocidad.

****3.4 Inicialización de la UART****
Código Implementado:

`void USART_Init()`
`{`
    `UBRR0H = (uint8_t)(UBRR_VALUE >> 8);`
    `UBRR0L = (uint8_t)UBRR_VALUE;`

    `UCSR0B = (1 << RXEN0) | (1 << TXEN0);`

    `UCSR0C = (1 << UCSZ01) | (1 << UCSZ00);`
`}`

Explicación: La configuración realizada establece:
* * Velocidad de transmisión de 9600 bps.
* * Recepción habilitada.
* * Transmisión habilitada.
* * Formato de 8 bits de datos.
* * Sin paridad.
* * Un bit de parada.
* * Los registros utilizados pertenecen directamente al microcontrolador ATmega2560.

****3.5 Recepción de Datos UART****
Código Implementado:

`bool USART_Available()`
`{`
    `return (UCSR0A & (1 << RXC0));`
`}`

Explicación: La función verifica si existe un dato disponible en el buffer de recepción mediante la lectura del bit RXC0.

Código Implementado:

`unsigned char USART_Receive()`
`{`
    `return UDR0;`
`}`

Explicación: Cuando existe un dato disponible, éste es leído directamente desde el registro UDR0.

****3.6 Transmisión de Datos UART****
Código Implementado:

`void USART_Transmit(unsigned char data)`
`{`
    `while (!(UCSR0A & (1 << UDRE0)));`

    `UDR0 = data;`
`}`

Explicación: Antes de transmitir se verifica que el buffer esté libre mediante el bit UDRE0. Posteriormente el dato es cargado en el registro UDR0.

****3.7 Variables Compartidas****
Las variables globales almacenan la información enviada por la Raspberry Pi. Código Implementado:

`volatile char dir = 'S';`

`volatile int ang = 0;`

Explicación: La palabra reservada volatile indica al compilador que estas variables pueden modificarse fuera del flujo normal de ejecución, por lo que siempre deben leerse directamente desde memoria.

****3.8 Procesamiento de Mensajes****
La Raspberry Pi transmite mensajes con formato:

35,D

Código Implementado:

procesarMensaje(buffer);

Explicación: Esta función separa el ángulo y la dirección utilizando la coma como delimitador. Posteriormente actualiza las variables compartidas utilizadas por el controlador de movimiento.

****3.9 Implementación de FreeRTOS****
El sistema utiliza FreeRTOS para ejecutar tareas concurrentes. Código Implementado:

`xTaskCreate(`
    `vTaskSerial,`
    `"UART",`
    `160,`
    `NULL,`
    `2,`
    `NULL`
`);`

`xTaskCreate(`
    `vTaskMotores,`
    `"Motores",`
    `180,`
    `NULL,`
    `2,`
    `NULL`
`);`

Explicación: Se crean dos tareas independientes:
* * vTaskSerial: recepción de datos UART.
* * vTaskMotores: control de movimiento.
Ambas tareas se ejecutan simultáneamente gracias al planificador de FreeRTOS.

****3.10 Tarea de Comunicación Serial****
Código Implementado:

void vTaskSerial(void *pvParameters)

Explicación: Esta tarea ejecuta continuamente las siguientes acciones:
* * Verificar si existen datos disponibles.
* * Leer caracteres recibidos.
* * Reconstruir el mensaje completo.
* * Procesar el mensaje recibido.
* * Actualizar las variables compartidas.
De esta forma la información enviada por la Raspberry Pi permanece actualizada en todo momento.

****3.11 Control de Trayectoria****
La función principal de control es:

`correct_trajectory(`
    `ang_local,`
    `dir_local`
`);`

Explicación: Esta función ajusta las velocidades de los motores de acuerdo con el ángulo y la dirección calculados por la Raspberry Pi.

****3.12 Limitación de Velocidades****
Código Implementado:

`int limitar(`
    `int valor,`
    `int minimo,`
    `int maximo`
`)`

Explicación: La función garantiza que las velocidades calculadas permanezcan dentro de los límites permitidos por el sistema.

****3.13 Movimiento Recto****
Código Implementado:

`if (dir_local == 'F')`
`{`
    `vel_izq = v_base;`
    `vel_der = v_base;`
`}`

Explicación: Cuando la línea se encuentra centrada, ambos lados del robot avanzan a la misma velocidad.

****3.14 Corrección hacia la Izquierda****
Código Implementado:

`if (dir_local == 'I')`

Explicación: Cuando la línea aparece hacia la izquierda, se reduce la velocidad de las ruedas izquierdas y se incrementa la velocidad de las ruedas derechas para producir un giro correctivo.

****3.15 Corrección hacia la Derecha****
Código Implementado:

`if (dir_local == 'D')`

Explicación: Cuando la línea aparece hacia la derecha, se incrementa la velocidad del lado izquierdo y se reduce la velocidad del lado derecho.

****3.16 Detección de Obstáculos****
El sistema incorpora un sensor de colisión conectado al pin A11. Código Implementado:

`ISR(PCINT2_vect)`
`{`
    `if (!(PINK & (1 << PK3)))`
    `{`
        `obstaculoDetectado = true;`
    `}`
`}`

Explicación: La interrupción se ejecuta automáticamente cuando cambia el estado del pin asociado al sensor. Esto permite detectar obstáculos de forma inmediata sin necesidad de realizar consultas continuas.

****3.17 Configuración de la Interrupción****
Código Implementado:

`PCICR |= (1 << PCIE2);`

`PCMSK2 |= (1 << PCINT19);`

`PCIFR |= (1 << PCIF2);`

Explicación: Estos registros habilitan la interrupción por cambio de estado correspondiente al pin A11 (PK3).

****3.18 Maniobra de Recuperación****
Cuando se detecta una colisión se ejecuta automáticamente una rutina de recuperación. Código Implementado:

`stop_robot();`

`girar_izquierda(`
    `v_giro_busqueda`
`);`

Explicación: El procedimiento consiste en: Detener completamente el robot. Realizar un giro sobre su propio eje. Esperar que el sensor deje de estar activado. Buscar nuevamente la línea. Reanudar el seguimiento normal.

****3.19 Protección de Recursos Compartidos****
Código Implementado:

`taskENTER_CRITICAL();`

`ang = nuevo_ang;`

`dir = nuevo_dir;`

`taskEXIT_CRITICAL();`

Explicación: Las secciones críticas impiden que dos tareas accedan simultáneamente a las variables compartidas, evitando condiciones de carrera y garantizando la integridad de los datos.

****3.20 Flujo General del Sistema****: El funcionamiento completo puede resumirse en los siguientes pasos:
* La cámara captura una imagen.
* La Raspberry Pi procesa la información visual.
* Se detecta la posición de la línea.
* Se calcula el error angular.
* Se determina una dirección de corrección.
* Se envía un mensaje mediante UART.
* El MegaPi recibe la información.
* FreeRTOS actualiza las variables compartidas.
* La tarea de motores ajusta las velocidades.
* El robot corrige su trayectoria.
* Si aparece un obstáculo, se ejecuta la rutina de recuperación.
* El seguimiento de línea continúa de forma autónoma.

****3.21 Conclusiones****
La implementación desarrollada combina técnicas de visión artificial, comunicación serial mediante registros AVR, interrupciones por hardware y multitarea mediante FreeRTOS. Esta integración permite realizar un seguimiento de línea robusto y una recuperación automática ante obstáculos o pérdidas temporales de trayectoria, logrando un sistema autónomo de navegación en tiempo real.

