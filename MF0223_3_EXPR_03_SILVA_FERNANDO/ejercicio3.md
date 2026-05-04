# EJERCICIO 3 — Diagnóstico y recuperación de rendimiento


## 1. Análisis del Sistema (Detección del Problema)
Tras la ejecución de un script de mantenimiento sospechoso, se procedió a monitorizar el sistema para identificar cuellos de botella en los recursos principales (CPU, Memoria y Disco).

### 1.1 Análisis de CPU y Procesos
* **Comando utilizado:** `top`
* **Diagnóstico:** Se identificaron tres procesos llamados `yes` que consumían el **99.7%**, **99.3%** y **99.3%** de la CPU respectivamente. El *load average* del sistema superaba los valores normales, indicando una saturación crítica de los núcleos de procesamiento.

![Print salida del comando top ](./assets/imgs1.png)

### 1.2 Análisis de Memoria
* **Comando utilizado:** `free -h`
* **Diagnóstico:** Se observó un aumento en el uso de la memoria utilizada y la caché. El script generó archivos de gran tamaño (300MB cada uno) que impactaron en la disponibilidad inmediata de memoria RAM.

### 1.3 Análisis de Disco
* **Comandos utilizados:** `df -h` y `du -sh /tmp/test_disk`
* **Diagnóstico:** El comando `df -h` mostró un incremento en el espacio ocupado. Al investigar directorios específicos, se confirmó que `/tmp/test_disk` acumulaba **151MB** de datos distribuidos en 30 archivos de 5MB cada uno.

![Print salida del comando 'df -h' y 'du -sh' ](./assets/imgs2.png)

---

## 2. Solución Aplicada (Restauración)
Para estabilizar el servidor, se aplicaron medidas correctivas para finalizar los procesos anómalos y limpiar el almacenamiento temporal.

### 2.1 Detención de procesos problemáticos
Al intentar utilizar el comando `killall`, el sistema devolvió un error de comando no encontrado (`bash: killall: command not found`). Como alternativa técnica eficaz, se procedió de la siguiente manera:

* **Comando utilizado:** `pkill -9 yes`
* **Resultado:** Los tres hilos del proceso `yes` fueron terminados forzosamente (señal SIGKILL), liberando instantáneamente la carga de la CPU.

### 2.2 Liberación de memoria y disco
Se eliminaron manualmente los archivos residuales para recuperar la capacidad del sistema de archivos:

**Comandos utilizados:**
```bash
rm -f /tmp/mem_test1 /tmp/mem_test2
rm -rf /tmp/test_disk