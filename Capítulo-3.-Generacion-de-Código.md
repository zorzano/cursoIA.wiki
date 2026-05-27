1.- Instalación de gemini y Hola Mundo

Hacemos click en el símbolo de Windows y tecleamos "Símbolo del sistema". Lo lanzamos.
```
wsl --install
```
Reiniciamos el ordenador y volvemos a lanzar el símbolo del sistema. Volvemos a ejecutar:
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
Como usar la memoria: decirle explicitamente a gemini que recuerde algo. Ej:
Recuerda hacer los comentarios de python en español.
Como usar planes. También decírselo en el prompt: I want to migrate this project from JavaScript to TypeScript. Please make a plan first.
/plan xxx. Lo hace en plan mode. Se le pueden ir dando ordenes para que cambie el plan

! shell commands
/resume. Lista de sesiones.
/rewind vuelve atras en la sesion
@xxx path a un fichero o directorio que tiene que leer entero
Puedes pedir que lea o actualice ficheros
Usar .gitignore, y ademas se puede meter un .geminiignore en mi root para que gemini no lea ficheros
gemini -p "orden"  Con esto usamos gemini headless
```
Terminar la práctica ejecutando desde la linea de comando gemini pidiendo que localice algún fichero python.
