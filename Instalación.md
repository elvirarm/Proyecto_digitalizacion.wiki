¿Quieres probar la aplicación? ¡Genial!

Para empezar asegúrate de que tienes todos los requisitos al día:

* Python >= 3.8

* Gradio

* Requests

* python-dotenv

Para instalar lo que necesites debes ejecutar:

pip install -r requirements.txt

Este proyecto utiliza un archivo .env para cargar las variables de configuración necesarias, como las claves de la API y la URL del servidor. Debes crear un archivo .env en el directorio raíz y agregar las siguientes variables:

API_URL= https://api.jsonbin.io/v3/b/TU_BIN_ID
X_MASTER_KEY= <TU_X_MASTER_KEY>
X_ACCESS_KEY= <TU_X_ACCESS_KEY>
BIN_PRIVATE= true
BIN_NAME= NombreDelBin

IMPORTANTE: Sustituye TU_X_MASTER_KEY, TU_X_ACCESS_KEY y TU_BIN_ID por tus propias credenciales y el ID del bin de jsonbin.io.

¿No te queda claro de dónde sacar los datos?

- X_MASTER_KEY y X_ACCESS_KEY: se obtienen desde jsonbin.io una vez que creas una cuenta y generas una clave de API (en el dashboard).

- API_URL: está compuesto por https://api.jsonbin.io/v3/b/ seguido del ID del bin (que obtienes al crear el bin en jsonbin.io).

- BIN_NAME: es simplemente un nombre descriptivo para el bin (lo puedes elegir tú).

- BIN_PRIVATE: pon true si el bin es privado (recomendado), o false si es público.


