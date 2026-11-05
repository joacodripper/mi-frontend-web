# 🚀 Guía de Restauración de Nexus Client (Post-Formateo)

Esta guía contiene los pasos exactos para volver a poner en marcha el frontend de Nexus en una computadora recién formateada o en un nuevo entorno.

---

## 1. Requisitos previos
* **Git**: [git-scm.com](https://git-scm.com/)
* **Node.js 18+ (o 20 LTS)**: [nodejs.org](https://nodejs.org/)
* **Nexus API** corriendo en `http://localhost:8000` (ver guía de `nexus-api`).

---

## 2. Clonar el repositorio
Abre una terminal en la carpeta donde guardas tus proyectos:
```bash
git clone https://github.com/joacodripper/nexus-client.git
cd nexus-client
```

---

## 3. Instalar dependencias
```bash
npm install
```

---

## 4. Variables de entorno (Opcional)
Por defecto, la app apunta localmente a `http://localhost:8000/api`. Si necesitas cambiar la URL de la API:
```bash
cp .env.example .env
```
Y ajusta la variable `VITE_API_URL` si es necesario.

---

## 5. Levantar el servidor de desarrollo
```bash
npm run dev
```
Abre en tu navegador: **http://localhost:5173**
