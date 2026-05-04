# EJERCICIO 2 — Administración de sistemas Linux

## Comandos Utilizados y Justificación

### 1. Estructura de Directorios
Se utilizó la expansión de llaves de Bash para crear la jerarquía completa en un solo comando:
- `mkdir dev_environment`
- `cd dev_environment`
- `mkdir -p {frontend/{public,src/{components,pages,styles}},backend/{app,config,tests},database/migrations,docs,scripts}`

### 2. Inicialización de Archivos
Se usó el comando `touch` para crear los archivos base requeridos en las rutas especificadas.
- `touch frontend/public/index.html frontend/src/App.js frontend/src/styles/main.css`
- `touch backend/app/server.js backend/config/config.json`
- `touch README.md scripts/deploy.sh`

### 3. Edición y Auditoría
- Se instaló el editor `nano` mediante `apt update && apt install nano -y` (ejecutado como root).
- Se verificó la estructura con `ls -R` y `ls -laR` para auditar archivos ocultos y permisos.

### 4. Gestión de Versiones y Reorganización
- Se creó una carpeta `backup/` y se clonó el frontend: `cp -r frontend/ backup/`.
- Se movieron archivos críticos para reorganizar el proyecto:
  - `mv frontend/src/styles/main.css frontend/public/`
  - `mv frontend/src/App.js frontend/src/app.js`

### 5. Permisos y Seguridad
Se aplicaron permisos restrictivos según el principio de mínimo privilegio:
- `chmod 700 scripts/deploy.sh` (Ejecución solo dueño).
- `chmod 640 backend/app/server.js` (Lectura/escritura dueño, lectura grupo).
- `chmod 444 README.md` (Solo lectura para todos).

### 6. Recuperación ante Errores
Se simuló la pérdida de la carpeta de componentes y se restauró exitosamente desde el backup:
- `rm -rf frontend/src/components/`
- `cp -r backup/frontend/src/components/ frontend/src/`

### Verificación final de permisos:
root@bea762fd15b6:/dev_environment# 
- ls -l scripts/deploy.sh backend/app/server.js README.md
* -r--r--r-- 1 root root 0 May  4 10:14 README.md
* -rw-r----- 1 root root 0 May  4 10:14 backend/app/server.js
* -rwx------ 1 root root 0 May  4 10:14 scripts/deploy.sh



### Historial de admninistración:
# Histórico de Administração - Projeto TechCore
1. mkdir dev_environment && cd dev_environment
2. mkdir -p {frontend/{public,src/{components,pages,styles}},backend/{app,config,tests},database/migrations,docs,scripts}
3. touch frontend/public/index.html frontend/src/App.js frontend/src/styles/main.css
4. touch backend/app/server.js backend/config/config.json README.md scripts/deploy.sh
5. apt update && apt install nano -y
6. cp -r frontend/ backup/ && cp backend/app/server.js backup/server_backup.js
7. mv frontend/src/styles/main.css frontend/public/
8. mv frontend/src/App.js frontend/src/app.js
9. mv backend/config/config.json backend/app/
10. chmod 700 scripts/deploy.sh && chmod 640 backend/app/server.js && chmod 444 README.md
11. rm -rf frontend/src/components/
12. cp -r backup/frontend/src/components/ frontend/src/
13. ls -laR