# AGENTS.md — Guía para Agentes en simulador-procesos-so

Guía operativa y normas de desarrollo para agentes y colaboradores en este repositorio.

## 1. Propósito del Proyecto
Simulador didáctico de Sistemas Operativos que modela la planificación de CPU multinúcleo (SJF y Round Robin), la asignación de memoria RAM continua con detección de fragmentación externa, el mecanismo de intercambio (*swapping*) a disco y la visualización gráfica en tiempo real mediante diagramas de Gantt y tablas de estado.

## 2. Stack Tecnológico
- **Lenguaje:** Java 22 (bytecode / target Java 22)
- **Framework UI:** JavaFX 22 (`javafx-controls`, `javafx-fxml`, `javafx-maven-plugin`)
- **Gestor de Construcción:** Apache Maven 3.8+ / Maven Wrapper (`./mvnw`)
- **Testing:** JUnit Jupiter 5.10.0

## 3. Estructura de Carpetas
```text
simulador-procesos-so/
├── pom.xml                                      # Configuración Maven y plugins JavaFX
├── mvnw, mvnw.cmd                               # Scripts Maven Wrapper
├── src/main/java/
│   ├── module-info.java                         # Configuración modular JavaFX
│   └── org/example/proyectoso/
│       ├── HelloApplication.java                # Main JavaFX application
│       ├── HelloController.java                 # Controlador FXML y bucle de simulación
│       ├── FilaEstadoProcesos.java              # Modelo para tabla de estados
│       ├── models/                              # CPU, Core, Proceso, EstadoProceso
│       ├── memoria/                             # Memoria, BloqueMemoria, Swapping
│       ├── planificacion/                       # Planificacion, SJF, RoundRobin, ManejoProcesos
│       └── utils/                               # Estadisticas, SimuladorTiempo
└── src/main/resources/org/example/proyectoso/
    └── hello-view.fxml                          # Vista FXML de la interfaz de usuario
```

## 4. Comandos de Verificación y Operación
Requiere tener instalado JDK 22+:

- **Compilar:**
  ```bash
  ./mvnw clean compile
  ```
- **Ejecutar la aplicación:**
  ```bash
  ./mvnw clean javafx:run
  ```
- **Ejecutar tests:**
  ```bash
  ./mvnw test
  ```
- **Empaquetar:**
  ```bash
  ./mvnw package -DskipTests
  ```

> *Nota:* Si el host no tiene un Java Runtime instalado (`/usr/libexec/java_home` vacío), los comandos de Maven fallarán con `Unable to locate a Java Runtime`. En ese caso, documentar la ausencia del JDK en el reporte y abstenerse de instalar runtimes globales sin autorización.

## 5. Convenciones de Código
- **Estilo:** Java Naming Conventions estándar (PascalCase para clases, camelCase para métodos y variables, UPPER_SNAKE_CASE para constantes).
- **Concurrencia:** Los modelos compartidos entre la UI y los hilos de simulación deben protegerse con bloques `synchronized` o variables `volatile`.
- **JavaFX Thread:** Toda mutación de componentes visuales (Gantt, tablas, etiquetas) debe despacharse mediante `Platform.runLater(...)`.
- **Sin dependencias pesadas:** Mantener el proyecto ligero; no agregar dependencias innecesarias sin justificación pedagógica o técnica.
- **Limpieza:** No dejar código comentado, métodos privados muertos ni imports no utilizados.

## 6. Reglas de Seguridad
- **Cero secretos en el código:** Nunca hardcodear contraseñas, tokens de API ni credenciales.
- **Variables de entorno:** Si se requiere configuración sensible o parametrizable, usar `System.getenv("NOMBRE_VARIABLE")`.
- **Archivos `.env`:** Nunca versionar archivos `.env` ni `.env.*`. Usar únicamente `.env.example` con valores de marcador de posición (`CHANGE_ME`) para documentar variables requeridas.
- **Higiene de artefactos:** Nunca versionar archivos generados (`target/`, `estadisticas_simulacion_*.txt`, carpetas `.idea/`, cachés ni `.DS_Store`).

## 7. Flujo Git
- **Ramas de trabajo:** Trabajar siempre en ramas con prefijo `dev/` (ej. `dev/cleanup-2026-11`, `dev/nueva-funcionalidad`).
- **Destino de integración:** Todo PR o merge de agentes va dirigido hacia `develop-AGENTS`, **nunca** directo a `main` ni a `develop`.
- **Commits:** Pequeños, atómicos y con Conventional Commits en inglés (`feat:`, `fix:`, `refactor:`, `docs:`, `chore:`).
- **Prohibido:** Prohibido reescribir historia compartida (`rebase`, `reset --hard` a commits remotos, `commit --amend` no local) o interactuar directamente con el remoto sin orden explícita del orquestador.
