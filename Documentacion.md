¿Qué es la arquitectura MVC (Modelo-Vista-Controlador)?

MVC es un patrón de diseño que separa una aplicación en tres componentes principales: Modelo, Vista y Controlador. Esta separación facilita el mantenimiento, la escalabilidad y las pruebas al distribuir responsabilidades claras entre la lógica de datos, la presentación y el manejo de la interacción.


¿Qué responsabilidad tiene cada capa en este proyecto?

 Modelo: representa y maneja los datos y la lógica de acceso a la base de datos. En este proyecto los modelos están en `src/models/` (`Floreria.js`, `User.js`) y contienen los esquemas y métodos relacionados con la persistencia.
 Vista: en una API REST típica como ésta no hay vistas HTML tradicionales; la "vista" está representada por las respuestas JSON que envía el servidor (véase `src/utils/response.js`).
 Controlador: contiene la lógica de negocio que procesa peticiones y coordina modelos y respuestas. En este proyecto están en `src/controllers/` (`floreriaController.js`, `authController.js`).
 Rutas: definen los endpoints y conectan las rutas HTTP con los controladores; están en `src/routes/`.
 Middlewares: componentes transversales que gestionan autenticación, validación, subida de archivos y manejo de errores; se encuentran en `src/middlewares/`.


Qué es un archivo .env y para qué sirve en un proyecto?

Un archivo `.env` contiene variables de entorno en formato clave=valor (por ejemplo: `DB_URI=...`, `JWT_SECRET=...`). Se usa para configurar parámetros dependientes del entorno (desarrollo, prueba, producción) sin hardcodear secretos o valores específicos en el código fuente. Permite cambiar la configuración sin modificar el código.


¿Por qué NO debemos subir el archivo .env a GitHub?

 Contiene secretos (contraseñas, claves API, cadenas de conexión, secretos JWT) que, si se filtran, permiten el acceso no autorizado a bases de datos, servicios en la nube o cuentas.
 Subirlo expone información sensible pública o a miembros no autorizados y puede causar compromisos de seguridad y costos.
 Buenas prácticas: mantener `.env` en `.gitignore`, versionar un `.env.example` sin valores reales y usar gestores de secretos en producción.


¿Qué son las variables de entorno y cuál es su importancia en seguridad?

Las variables de entorno son pares clave/valor que proporciona el entorno de ejecución a la aplicación. Importancia en seguridad:

 Separan configuración y secretos del código fuente, reduciendo el riesgo de exponer credenciales.
 Facilitan la rotación de secretos y la configuración por entorno (dev/stage/prod).
 Permiten aplicar el principio de menor privilegio: sólo el entorno de ejecución (y quienes lo administran) conocerán las credenciales.

Buenas prácticas: no registrar secretos en logs, usar gestores de secretos (Vault, AWS Secrets Manager, Azure Key Vault) en producción, y limitar el acceso a los archivos/variables.


¿Qué es JWT (JSON Web Token) y cómo funciona la autenticación basada en tokens?

JWT es un estándar para transmitir información segura entre partes como un objeto JSON firmado (y opcionalmente cifrado). Un token JWT consta de tres partes codificadas en Base64: `header`, `payload` y `signature`.

Cómo funciona la autenticación basada en JWT:

-El usuario se autentica (p. ej. con usuario/contraseña) en el endpoint de login.
-El servidor verifica las credenciales y, si son válidas, crea un JWT que incluye datos útiles en el `payload` (por -ejemplo`userId`, `roles`) y lo firma con una clave privada o secreto (`JWT_SECRET`).
-El servidor devuelve el token al cliente.
-El cliente incluye el token en peticiones posteriores normalmente en la cabecera `Authorization: Bearer <token>`.
-El servidor valida la firma y la validez (expiración) del token en cada petición; si es válido, confía en los datos del `payload` para autorizar acciones sin necesidad de consultar sesión en la base de datos (autenticación stateless).

Consideraciones de seguridad: usar firmas robustas, establecer expiración razonable, manejar revocación o utilizar refresh tokens para sesiones largas, y siempre transmitir el token por HTTPS.

¿Qué es la carpeta node_modules/ y por qué está en .gitignore?
`node_modules/` contiene las dependencias instaladas por npm. Suele excluirse del control de versiones porque es grande, regenerable con `npm install` y puede contener binarios específicos del entorno.

¿Cuál es la diferencia entre "dependencies" y "devDependencies"?
`dependencies`: paquetes necesarios en tiempo de ejecución (p. ej. `express`, `mongoose`).
`devDependencies`: paquetes necesarios sólo durante el desarrollo o construcción (p. ej. `nodemon`, `eslint`, herramientas de testing`). Estos no se instalan por defecto en entornos de producción cuando se usa `npm install --production`.


¿Qué es npm (Node Package Manager)?
npm es el gestor de paquetes de Node.js; se usa para instalar, actualizar y publicar librerías, y para gestionar scripts y dependencias declaradas en `package.json`.
 ¿Qué es la carpeta `node_modules/` y por qué está en `.gitignore`?



