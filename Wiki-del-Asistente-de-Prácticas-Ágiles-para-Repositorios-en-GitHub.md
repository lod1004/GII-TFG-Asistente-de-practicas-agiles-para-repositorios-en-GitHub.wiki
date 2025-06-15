Bienvenido a la wiki del proyecto Asistente de Prácticas Ágiles para Repositorios, una herramienta web diseñada para ayudar a estudiantes y desarrolladores a evaluar y mejorar la adopción de prácticas ágiles en sus repositorios de GitHub.

Autor: Lucas Olmedo Díez

📌 Índice

[¿Qué es esta herramienta?](https://github.com/lod1004/GII-TFG-Asistente-de-practicas-agiles-para-repositorios-en-GitHub/wiki/_new#qu%C3%A9-es-esta-herramienta)

[Objetivos del Proyecto](https://github.com/lod1004/GII-TFG-Asistente-de-practicas-agiles-para-repositorios-en-GitHub/wiki/_new#objetivos-del-proyecto)

[Tecnologías Utilizadas](https://github.com/lod1004/GII-TFG-Asistente-de-practicas-agiles-para-repositorios-en-GitHub/wiki/_new#tecnolog%C3%ADas-utilizadas)

[Instalación Local](https://github.com/lod1004/GII-TFG-Asistente-de-practicas-agiles-para-repositorios-en-GitHub/wiki/_new#instalaci%C3%B3n-local)

[Uso de la Aplicación](https://github.com/lod1004/GII-TFG-Asistente-de-practicas-agiles-para-repositorios-en-GitHub/wiki/_new#uso-de-la-aplicaci%C3%B3n)

[Prácticas Ágiles Evaluadas](https://github.com/lod1004/GII-TFG-Asistente-de-practicas-agiles-para-repositorios-en-GitHub/wiki/_new#pr%C3%A1cticas-%C3%A1giles-evaluadas)

[Tutor](https://github.com/lod1004/GII-TFG-Asistente-de-practicas-agiles-para-repositorios-en-GitHub/wiki/_new#Tutor)


❓ ¿Qué es esta herramienta?

Esta aplicación web permite analizar repositorios de GitHub desde la perspectiva de las prácticas ágiles, evaluando distintas medidas de calidad del proceso de desarrollo como frecuencia de commits, y releases uso de issues, documentación de issues y pull requests, entre otras.

Está especialmente pensada para estudiantes que desarrollan sus Trabajos de Fin de Grado (TFG) en entornos colaborativos y desean mejorar su eficiencia y organización siguiendo metodologías ágiles.


🎯 Objetivos del Proyecto

Evaluar la adopción de prácticas ágiles en repositorios de GitHub.

Detectar puntos de mejora en el desarrollo del proyecto.

Generar recomendaciones basadas en métricas de calidad y prácticas ágiles.

Facilitar la incorporación de metodologías ágiles en entornos académicos.


🛠️ Tecnologías Utilizadas

Frontend: Angular

Backend: Node.js

APIs utilizadas: GitHub REST API

Despliegue: [Vercel](Accesible desde el apartado de "Deployments")

Gestión del proyecto: Zube e Issues de GitHub


💻 Instalación Local

Clonar el repositorio

bash
Copiar
Editar
git clone https://github.com/usuario/asistente-practicas-agiles.git
cd asistente-practicas-agiles
Instalar dependencias (node y angular 19.2.3)

Backend:

bash
Copiar
Editar
cd backend
npm install
npm run dev
Frontend:

bash
Copiar
Editar
cd frontend
npm install
ng serve
Accede a http://localhost:4200 en tu navegador.
Asegurarse de utilizar la variable de entorno local en los services de angular (environment)

Será necesario tener una clave de acceso a la API de GitHub para realizar análisis más avanzados. Puedes generar un [token personal aquí](https://github.com/settings/tokens).


🚀 Uso de la Aplicación

Iniciar sesión o registrarse

Introduce la URL de un repositorio público de GitHub.

Introduce una o varias URLs de repositorios para usar como fuente de comparación (Puedes seleccionar las ya usadas si has usado la app alguna vez).

La aplicación generará un informe con los resultados de agilidad y una lista con todas las medidas de calidad de proceso.


🧠 Prácticas Ágiles Evaluadas

Basado en la guía Subway Map to Agile Practices de Agile Alliance:

✅ Version Control

🔁 Continuous Integration

🛠️ Automated Build

📦 Frequent Releases

🎯 Definition of Done

📋 Backlog Quality

🔄 Iterations & Velocity

👥 Pair Programming

🤝 Collective Ownership

📚 Documentación continua



🙌 Tutor

Proyecto realizado como Trabajo de Fin de Grado (TFG)

Tutor: [Carlos López Nozal]

Universidad: [Universidad de Burgos]

Basado en ideas de: AgileSubway Map, SonarQube, entre otros.