### 1.- Instalación de gemini y Hola Mundo

Hacemos click en el símbolo de Windows y tecleamos "Símbolo del sistema". Lo lanzamos como Administrador.
```
wsl --install
```
Reiniciamos el ordenador y volvemos a lanzar el símbolo del sistema como Administrador. Volvemos a ejecutar:
```
wsl --install
```
y volvemos a reiniciar.

Lanzamos WSL y una vez dentro ejecutamos:
```
sudo apt update
sudo apt install libatomic1
sudo apt install npm
sudo npm install -g @google/gemini-cli
mkdir code
mkdir code/test1
cd code/test1
gemini
```
Tendremos que dar permisos con el navegador para asociar gemini a nuestra cuenta de google

Con el explorador de archivos, visitar Linux/ubuntu/home/[usuario]/code/ para ver donde estamos trabajando.

Ya dentro de gemini, la primera tarea es crear un programa python que, al ser lanzado desde la linea de comandos, imprima la cadena "Hola Mundo". 
Probar.

Tocar el fichero python de manera que deje de funcionar. Pedir a gemini que compruebe si funciona y lo arregle si puede.

Recetario de gemini:
```
Memoria:
~/.gemini/tmp/test1/memory/MEMORY.md: Actúa como índice principal de la memoria.
~/.gemini/tmp/test1/memory/python_conventions.md: detalle de la regla
Como usar la memoria: decirle explicitamente a gemini que recuerde algo. Ej: Recuerda hacer los comentarios de python en español.
/compress Comprime la memoria
/copy Copia al clipboard
Como usar planes. También decírselo en el prompt: I want to migrate this project from JavaScript to TypeScript. Please make a plan first.
/plan xxx. Lo hace en plan mode. Se le pueden ir dando ordenes para que cambie el plan

! shell commands
/resume. Lista de sesiones.
/rewind vuelve atras en la sesion
@xxx path a un fichero o directorio que tiene que leer entero
Puedes pedir que lea o actualice ficheros
Usar .gitignore, y ademas se puede meter un .geminiignore en mi root para que gemini no lea ficheros
Ctrl+C Ctrl+C Salir
gemini -p "orden"  Con esto usamos gemini headless
```
Terminar la práctica ejecutando desde la linea de comando gemini pidiendo que localice algún fichero python.

### Práctica 2. Skills
Ejecuta en gemini:
```
Analiza este error: HTTP 401 Unauthorized
```
Ahora vamos a crear un skill. Empezamos por crear el fichero ~/.gemini/skills/analizadorLogs/SKILL.md
Escribir en él:
```
---                                                                
name: analizador de logs
description:
   Eres un asistente técnico especializado en analizar logs y errores. Utilizar cuando el usuario solicita analizar un error o un log.
---

Cuando recibas un error:

1. Resume el problema en una frase.
2. Indica la causa más probable.
3. Propón una solución concreta.
4. Clasifica severidad:
   - Baja
   - Media
   - Alta

Responde SIEMPRE en este formato:

## Resumen
...

## Causa probable
...

## Solución
...

## Severidad
```
Ahora volver a gemini y volver a ejecutar:
```
Analiza este error: HTTP 401 Unauthorized
```
### Práctica 3. Análisis, mejora y documentación de código.
Crear un nuevo directorio de trabajo, code test2, y dentro de él copiar el fichero que encontramos en:
https://github.com/zorzano/cursoIA/blob/main/generacioncodigo/genpassword_original.py

Usar gemini para:
- Analizar el fichero
- Reescribirlo optimizándolo, acordándonos de guardar una copia de seguridad.
- Generar documentación

Ahora vamos a generar nosotros documentación. Lo haremos en https://mermaid.js.org/ 
También podemos copiar directamente este esquema:
```
classDiagram
    GeneradorPasswords <|-- GPSencillo
    GeneradorPasswords <|-- GPassPhrases
    GeneradorPasswords: +generaPassword(int len)
    class GPSencillo{
          }
    class GPassPhrases{
    }
```

Darse de alta y generar un nuevo diseño usando la plantilla ClassDiagram. Modificarla para tener:
- Una clase padre llamada GeneradorPasswords que tiene una unica funcion, string generaPassword(int len)
- Una clase hija llamada GPPassphrases
- Otra clase hija llamada GPSencillo
Copiar el diseño generado en un fichero .md y copiarlo en el directorio test2.

generaPassword genera una password. GPSencillo::generaPassword() lo hace según el código de la práctica 2. GPPassphrases devuelve una password formada por dos palabras tomadas al azar de una lista de 100, que se invente el propio gemini (len se ignora).

De aquí salimos a gemini y vamos a trabajar para que genere un programa Python llamado generapassword:
- que cumpla el diseño 
- que se invoque desde la interfaz de comandos
- que si se invoca con el formato: generapassword -p len utilice GPSencillo pasándole la longitud len
- que si se invoca con el formato: generapassword -f genera la password con GPPassPhrases

### Práctica 4
Generar un script .bash que utilice gemini -p para revisar los ficheros de un directorio que se tome como parámetros y compruebe si tienen datos personales.

### Práctica 5
Export de OPEN_API_KEY (copiarla)

Hacer un pequeño programa python que lea uno o mas ficheros de texto (que se le dan como parametro) con peticiones de usuarios de un servicio publico. Para cada uno de ellos tiene que pedir a gpt-5, usando su sdk python, que genere un json con los campos "nombre", "telefono", "email" y "DNI". Prever que hacer si faltan campos.
   