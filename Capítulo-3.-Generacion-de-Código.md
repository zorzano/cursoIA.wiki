1.- Instalación de gemini

Hacemos click en el símbolo de Windows y tecleamos "Símbolo del sistema". Lo lanzamos.
´´´
wsl --install
´´´
Reiniciamos el ordenador y volvemos a lanzar el símbolo del sistema. Volvemos a ejecutar:
´´´
wsl --install
´´´
y volvemos a reiniciar.

Lanzamos WSL y una vez dentro ejecutamos:
´´´
sudo apt update
sudo apt install libatomic1
sudo apt install npm
sudo npm install -g @google/gemini-cli
´´´
