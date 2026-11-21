# Simulador de Planificación de Procesos y Gestión de Memoria (SO)

Simulador interactivo y visual para sistemas operativos desarrollado en **Java 22** con **JavaFX**, diseñado para la enseñanza y experimentación práctica con algoritmos de planificación de CPU multinúcleo y administración de memoria principal/secundaria.

## Características

- **Algoritmos de Planificación de CPU:**
  - **SJF (Shortest Job First):** Prioriza procesos con menor ráfaga de CPU requerida.
  - **Round Robin:** Distribución equitativa por turnos de tiempo con quantum configurable en milisegundos.
- **Soporte Multinúcleo:** Simulación configurable para 1, 2, 4 o 6 cores de CPU en paralelo.
- **Gestión Dinámica de Memoria y Swapping:**
  - Asignación continua de bloques de memoria RAM (2048 MB base).
  - Detección y cálculo de fragmentación externa.
  - Fusión automática de bloques libres adyacentes tras la finalización de procesos.
  - Cola de intercambio (*swapping*) hacia almacenamiento secundario cuando la memoria principal es insuficiente, recuperando procesos automáticamente al liberarse espacio.
- **Interfaz Gráfica (JavaFX):**
  - Diagrama de Gantt interactivo con seguimiento temporal por núcleo.
  - Representación visual del estado de la memoria RAM y del disco de swapping.
  - Tabla de estados en tiempo real (*Nuevo*, *Listo*, *Espera*, *Terminado*).
  - Control de simulación en vivo: Iniciar, pausar, reanudar, detener, reiniciar y agregar/eliminar procesos.
- **Métricas y Estadísticas:**
  - Generación de reportes detallados con tiempo de respuesta, tiempo de espera, tiempo de retorno, *throughput* y utilización de CPU y núcleos.

## Requisitos

- **Java Development Kit (JDK) 22** o superior.
- **Apache Maven 3.8+** (o el Maven Wrapper `./mvnw`).

## Instalación y Ejecución

1. **Clonar el repositorio:**
   ```bash
   git clone <url-del-repositorio>
   cd simulador-procesos-so
   ```

2. **Compilar el proyecto:**
   ```bash
   ./mvnw clean compile
   ```
   *(o `mvn clean compile` si tienes Maven instalado en tu sistema)*

3. **Ejecutar la aplicación con JavaFX:**
   ```bash
   ./mvnw clean javafx:run
   ```

4. **Ejecutar pruebas unitarias:**
   ```bash
   ./mvnw test
   ```

## Estructura del Proyecto

```text
simulador-procesos-so/
├── pom.xml                                      # Configuración Maven y dependencias JavaFX/JUnit
├── mvnw / mvnw.cmd                              # Maven Wrapper para Unix y Windows
├── src/
│   └── main/
│       ├── java/
│       │   ├── module-info.java                 # Descriptor modular JavaFX
│       │   └── org/example/proyectoso/
│       │       ├── HelloApplication.java        # Punto de entrada de la aplicación JavaFX
│       │       ├── HelloController.java         # Controlador de la interfaz gráfica y simulación
│       │       ├── FilaEstadoProcesos.java      # Modelo de filas para la tabla de estados
│       │       ├── models/                      # CPU, Core, Proceso y EstadoProceso
│       │       ├── memoria/                     # Memoria RAM, BloqueMemoria y Swapping
│       │       ├── planificacion/               # Planificacion (base), SJF, RoundRobin, ManejoProcesos
│       │       └── utils/                       # Estadisticas y SimuladorTiempo
│       └── resources/
│           └── org/example/proyectoso/
│               └── hello-view.fxml              # Definición de la interfaz en FXML
```
