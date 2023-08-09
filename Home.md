Welcome to the gestion-de-la-configuracion wiki!


### Cuales son los tipos de despliegue: 
## -Autónomo.
Un despliegue autónomo incluye la base de datos, la Consola de gestión y un agente desplegado en un único host. Este despliegue se utiliza normalmente para fines de evaluación y desarrollo.

## -Instalación de producción normal.
Una instalación normal coloca la base de datos, la Consola de gestión y los agentes en distintos hosts. Este despliegue es el entorno de producción utilizado más habitualmente.

## -Instalación escalonada.
En un despliegue escalonado, normalmente hay tres despliegues normales:

Desarrollo (también denominado scratch o sandbox): el personal de desarrollo lo utiliza para crear proyectos nuevos. También se utiliza como el área inicial para las actualizaciones.
Prueba: el personal de desarrollo y asesoramiento de calidad lo utilizan para probar el sistema.
Producción: lo utiliza todo el personal para ejecutar trabajos en operaciones de negocio cotidianas.
Los datos de Build Forge se exportan desde un nivel y se importan en el siguiente.