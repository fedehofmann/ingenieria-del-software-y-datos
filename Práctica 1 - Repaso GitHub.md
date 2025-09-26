Voy a resolver la práctica de GitHub en txt así queda un registro de comandos y comentarios que fui haciendo a lo largo de cada inciso.

1) Crear un directorio nuevo

En mi caso, voy a incorporar la carpeta practica-github a mi carpeta ya existente llamada maestria-en-inteligencia-artificial.

2) Inicializar un repositorio Git

Fuí a GitHub, cree un repositorio público, copie el SSH y lo clone en mi carpeta utilizando los siguientes comandos:

* cd ~/Desktop

* cd maestria-en-inteligencia-artificial

* git clone git@github.com:fedehofmann/practica-github.git

3) Crear un archivo README.md y hacer commit

Abrí el la carpeta practica-github en Visual Studio Code y cree un file README.MD con un texto "Práctica Ingeniería Del Software Y Datos".

* cd practica-github

* ls

* git add .

* git commit -m "Agrego README.md"

* git push

4) Crear y cambiar a la rama feature-suma

* git checkout -b feature-suma

Git copia todo el contenido del directorio actual (incluyendo archivos como README.md) a la nueva rama. Esto se debe a que, al crear una nueva rama, la rama nueva comienza como una copia exacta de la rama desde la cual la cree (generalmente main o master si no he cambiado la rama base).

5) Agregar un archivo calculadora.py con una función de suma

Me fuí nuevamente a VSC y cree un file llamado calculadora.py:

-- Función suma
def sumar(a, b):
    return a + b

6) Hacer commit de calculadora.py

Cuando creo una rama en mi repositorio local (como feature-suma), esa rama existe solo en mi computadora al principio. No tiene un "equivalente" en el repositorio remoto en GitHub hasta que la subo (hago push).

* git add .

* git commit -m "Agrego archivo calculadora.py"

* git push --set-upstream origin feature-suma

Entonces, al hacer el push con --set-upstream, ahora cada vez que esté en la rama feature-suma en mi computadora, solo necesito hacer git push o git pull, y Git sabrá que debe trabajar con la rama remota feature-suma en GitHub.

7) Taggear el último commit como “v0.1”

En cuanto a taggear un commit, el tag normalmente se hace después de haber hecho el commit, pero antes de hacer el push. Esto se debe a que el tag es una forma de marcar un commit específico con una versión o un nombre significativo. Aunque también puedo crear el tag después de haber hecho el push, es común hacerlo antes, para que el tag se suba junto con el commit.

Veo el último commit con el siguiente comando:

* git log --oneline

Si ya tengo el commit correcto y quiero taggear ese último commit, utilizo el siguiente comando (asumiendo que el último commit es el que quiero taggear):

* git tag -a v0.1 -m "Versión 0.1 con la función de suma"

8) Pushear y revisar que el tag este visible en GitHub

Ahora, para que el tag aparezca en GitHub y esté disponible en el repositorio remoto, necesito hacer el push del tag:

* git push origin v0.1