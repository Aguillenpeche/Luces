# Luces

[Abrir Luces](https://aguillenpeche.github.io/Luces/)

Versión 2.0.0 para móvil y escritorio. En iPhone, abre el enlace en Safari y elige Compartir → Añadir a la pantalla de inicio.

## Configuración

Abre Ajustes → Conexión con Voice Monkey. La clave se guarda en el dispositivo y se excluye de las copias de seguridad. Las órdenes y la consulta de estados requieren conexión a Internet.

Para cambiar de dirección o de dispositivo, descarga una copia desde Ajustes → Copias de seguridad y restáurala en la nueva instalación. Revisa las zonas y la conexión antes de enviar una orden.

## Publicación

Descomprime [fuente.zip](./fuente.zip) en la raíz del proyecto. Con Node 24, ejecuta en la carpeta `fuente` los comandos `npm install`, `npm test` y `npm run build`. El último comando deja la versión compilada en la raíz del repositorio. Publica desde la raíz de la rama `main` en GitHub Pages. Mantén juntos el documento de inicio, los paquetes de la aplicación, el manifiesto y el servicio sin conexión. No guardes en el repositorio claves, archivos personales ni copias de configuración.
