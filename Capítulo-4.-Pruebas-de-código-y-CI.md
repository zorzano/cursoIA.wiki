### Pruebas unitarias

Vamos a crear un sistema python de cliente/servidor para proveer números correlativos. El servidor es una clase que se llama numberServer, que tiene una única función llamada "generaNumeros(int numeroNumeros)" que devuelve un array de numeros. 

El servidor se comunica con los clientes por sockets UDP. La petición es un paquete con un solo contenido: uno o dos caracteres ASCII con un número del 1 al 10. El servidor entrega un paquete con una lista de números en ASCII, separados por coma. 

Vamos a hacer el desarrollo de la clase servidora empleando una metodología TDD, haciendo las pruebas unitarias con TDD.

El cliente es un comando de linea que recibe como parámetro la cantidad de números a pedir (1-10) y como resultado imprime los resultados obtenidos.

Luego desarrollamos el servidor y el cliente.

### Pruebas de integración

Vamos a crear un script shell llamado integration_test.sh que ejecute las pruebas de integración. Debe lanzar el cliente con distintos parámetros y comprobar que obtiene bien el resultado.

### Creación de repositorio de código
En primer lugar creamos una cuenta en github o usamos la nuestra.
Creación de tokens: en usuario, Settings, Developer Settings, Tokens (classic), Permisos en repo y workflow

Creamos un proyecto vacío con el nombre que queramos, por ejemplo test5CodeAI

### Entrega de código (a mano)
Desde el directorio en el que tenemos el nuevo desarrollo:
```
git init
echo "__pycache__/" >> .gitignore
echo "*.pyc" >> .gitignore
echo ".env" >> .gitignore

git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"

git add .
git commit -m "Initial commit"

git remote add origin https://github.com/zorzano/test5CodeAI.git

git branch -M main 

En usuario, Settings, Developer Settings, Tokens (classic), Permisos en repo y workflow

git add . (o el fichero que sea)

git push -u origin main
```

### Entrega de código (con Gemini)
 Crea una branch de git que se llame "add2" y pasa a ella.
 Ahora en esta rama, haz que numberServer haga crecer los numeros de dos en dos, en vez de uno en uno.
 Ahora haz commit de los cambios en la rama.
 Y ahora haz el push a origin

### Lint

Crear el fichero .github/workflows/lint.yml y entregarlo

```
name: Lint

on:
  push:
  pull_request:

jobs:
  lint:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v6
        with:
          python-version: "3.12"

      - run: pip install ruff

      - name: Ruff lint
        run: ruff check .

      - name: Ruff format
        run: ruff format --check .
```
Ahora toco algun fichero, repito commit y push y miro el resultado en el fichero, View Runs. Sale sin problemas.
 
Meto "import os" o una variable sin usar para que se queje. Ojo, no lo quita.
 
Decirle a gemini que revierta el cambio o revertir con:
```
 git revert HEAD
 git push
```

### Pruebas unitarias en github Actions
Crear el fichero .github/workflows/unittests.yml

```
name: unittests

on:
  push:
  pull_request:

jobs:
  unittest:
    runs-on: ubuntu-latest

    steps:
      - name: Descargar repo
        uses: actions/checkout@v4

      - name: Instalar Python
        uses: actions/setup-python@v6
        with:
          python-version: "3.12"

      - name: Instalar Pytest
        run: pip install pytest

      - name: Ejecutar pytest
        run: pytest
```

### Pruebas de integración en github Actions
Crear el fichero .github/workflows/integtests.yml

```
name: integration test

on:
  push:
  pull_request:

jobs:
  integ_tests:
    runs-on: ubuntu-latest

    steps:
      - name: Descargar repo
        uses: actions/checkout@v4

      - name: Instalar Python
        uses: actions/setup-python@v6
        with:
          python-version: "3.12"

      - name: Ejecutar pruebas integracion
        run: ./integration_test.sh
```
Entregar.
Entregar una modificación al código y comprobar que la ejecuta.

### Verificación manual de ficheros en github Actions
Hacer el proyecto publico
Settings - Environments - New Environments
- Ver las variables secretas y privadas
- Añadir environment manual-review, y poner que lo tienen que revisar las personas de una lista. Ponernos a nosotros o a un compañero en la lista.

Crear el fichero .github/workflows/integtests.yml
```
name: Manual Review

on:
  push:
  pull_request:

jobs:
  manual_review:
    runs-on: ubuntu-latest
    environment: manual-review

    steps:
      - name: Approved
        run: echo "Manual review approved"
```
Subir una entrega al repositorio. Comprobar que se demanda una verificación manual.
