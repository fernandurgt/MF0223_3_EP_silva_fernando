# Análisis y Resolución: Ejercicio 1

## 2. Contenido de ejercicio1.md

### A. Errores detectados

* **Errores de Indentación (Sintaxis):** En el archivo original tenía problemas de indentacion. Docker Compose es sensible a la indentación, y cualquier error en este aspecto puede causar fallos al interpretar el archivo.   
* **Inconsistencia en Redes:** El servicio intentaba utilizar la red `net_devXX`, pero la red se declaraba al final como `net_dev_XX`. Docker requiere que los nombres coincidan exactamente para establecer el enlace.
* **Falta de proceso interactivo:** Los contenedores basados en Ubuntu se apagan inmediatamente tras iniciar si no tienen un proceso o comando activo en primer plano. El archivo original no incluía instrucciones para mantener la ejecución.
* **Declaración incompleta de recursos:** Los volúmenes y las redes no estaban correctamente definidos como objetos raíz, lo que impedía a Docker Engine instanciarlos adecuadamente.

---

### B. Justificación técnica de las soluciones

1.  **Corrección de Indentación:** Se aplicó el estándar de 2 espacios para definir correctamente la jerarquía entre `services`, `volumes` y `networks`.
2.  **Inclusión de `tty` y `stdin_open`:** Al activar estas opciones, Docker emula una terminal interactiva (teletipo). Esto es fundamental para que el contenedor de Ubuntu permanezca en estado *running* y permita al personal de **TechCore** el acceso vía consola.
3.  **Normalización de Nombres:** Se unificó el nombre de la red a `net_devxx` en todas sus referencias para garantizar la conectividad interna y el descubrimiento de servicios.
4.  **Estructura de Bloques:** Se definieron correctamente las secciones raíz `volumes:` y `networks:` al final del archivo, asegurando que Docker gestione estos recursos de manera persistente en el host.

---

### C. Pasos para el funcionamiento

#### 1. Preparación
He creado una carpeta de proyecto con la siguiente nomenclatura:  
`MF0223_3_EP_01_silva_fernando`

#### 2. Creación del archivo
Guardé el código corregido con el nombre `docker-compose.yml` dentro de la carpeta mencionada, luego he criado el fichero ejercicio1.md in markdown con el contenido de este análisis.

#### 3. Ejecución
Abre una terminal en la ruta del archivo y ejecuta el comando para levantar los servicios:
```bash
docker-compose up -d