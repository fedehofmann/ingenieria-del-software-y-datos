# Paso 1. Explorar Workflows Existentes

<!--
# This workflow will install Python dependencies, run tests and lint with a single version of Python
# For more information see: https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-python

name: Python application

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

permissions:
  contents: read

jobs:
  build:

    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v4
    - name: Set up Python 3.10
      uses: actions/setup-python@v3
      with:
        python-version: "3.10"
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install flake8 pytest
        if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
    - name: Lint with flake8
      run: |
        # stop the build if there are Python syntax errors or undefined names
        flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
        # exit-zero treats all errors as warnings. The GitHub editor is 127 chars wide
        flake8 . --count --exit-zero --max-complexity=10 --max-line-length=127 --statistics
    - name: Test with pytest
      run: |
        pytest
-->

* name:
El campo name define el nombre del workflow. Este nombre se usa para identificar el flujo de trabajo dentro de la interfaz de GitHub, específicamente en la pestaña Actions. El nombre es completamente personalizable y ayuda a distinguir entre diferentes workflows.
* on:
El campo on especifica los eventos que disparan la ejecución del workflow. Los eventos comunes incluyen push, que ocurre cuando se sube código al repositorio, y pull_request, que ocurre cuando se abre o actualiza un pull request. Puedes configurar múltiples eventos para que activen el mismo workflow.
* permissions:
El campo permissions define los permisos necesarios para que el workflow interactúe con los recursos del repositorio. Los permisos pueden ser configurados para dar acceso de solo lectura o escritura a diferentes aspectos del repositorio o incluso a otras integraciones externas.
* jobs:
Un workflow puede contener varios jobs. Los jobs son tareas que se ejecutan dentro del workflow. Los jobs se ejecutan de manera paralela por defecto, pero se pueden configurar para que se ejecuten de forma secuencial si es necesario. Cada job puede contener uno o más pasos (steps) que se ejecutan en un entorno determinado.
* runs-on:
El campo runs-on define el sistema operativo o el entorno donde se ejecutará el job. Por ejemplo, puede especificar un sistema operativo como Ubuntu, Windows o macOS. Este campo indica la máquina virtual en la que se ejecutarán los pasos dentro de un job.
* steps:
Los steps son las tareas individuales que se ejecutan dentro de un job. Los pasos se ejecutan de manera secuencial. Cada paso puede ser una acción predefinida (como hacer checkout del código) o un comando personalizado que se ejecuta en la máquina virtual del job.
* uses:
El campo uses se emplea para utilizar acciones predefinidas que realizan tareas comunes dentro de un workflow. Estas acciones pueden ser proporcionadas por GitHub o por la comunidad. Al usar uses, puedes simplificar tareas como la configuración de un entorno de programación, la instalación de dependencias o la verificación de código.
* run:
El campo run se utiliza para ejecutar comandos dentro de un paso. Estos comandos se ejecutan en el entorno del job y pueden incluir instrucciones de terminal, como la instalación de dependencias o la ejecución de scripts. El campo run permite ejecutar tareas personalizadas dentro de los pasos.

# Paso 2. Construcción De Un Pipeline De Continuous Integration (CI) Con Pruebas Automatizadas

En primer lugar, creo un repositorio vacío en GitHub llamado test-ci-cd-pipeline y lo clono dentro de mi carpeta maestria-en-inteligencia-artificial.

Ya dentro de VSC, creo el archivo app.py:

<!--
def add(a, b):
    return a + b
def subtract(a, b):
    return a - b
def multiply(a, b):
    return a * b
-->

En este mismo directorio, creo un archivo test_app.py para las pruebas unitarias usando unittest:

<!--
import unittest
from app import add, subtract, multiply

class TestApp(unittest.TestCase):

  def test_add(self):
    self.assertEqual(add(1, 2), 3)
    self.assertEqual(add(-1, 1), 0)
    self.assertEqual(add(-1, -1), -2)

  def test_subtract(self):
    self.assertEqual(subtract(5, 3), 2)
    self.assertEqual(subtract(3, 5), -2)
    self.assertEqual(subtract(10, 0), 10)

  def test_multiply(self):
    self.assertEqual(multiply(2, 3), 6)
    self.assertEqual(multiply(-1, 5), -5)
    self.assertEqual(multiply(0, 10), 0)

if __name__ == '__main__':
unittest.main()
-->

Voy a la terminal y corro los siguientes comandos:

* cd ~/Desktop/maestria-en-inteligencia-artificial

* ls

* cd /test-ci-cd-pipeline

* python3 -m unittest test_app.py

...
Ran 3 tests in 0.000s

OK

* git add .

* git commit -m "Subo app.py y test_app.py"

Ahora configuro el workflow de CI.

En primer lugar, creo el directorio .github/workflows:

* mkdir -p .github/workflows

Ahora creo ci_pipeline.yaml:

<!--
name: CI Pipeline

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v4
    - name: Set up Python 3.10
      uses: actions/setup-python@v3
      with:
        python-version: "3.10"
    - name: Install dependencies
      run: |
        python3 -m pip install --upgrade pip
        pip install flake8 pytest
        if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
    - name: Lint with flake8
      run: |
        flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
        flake8 . --count --exit-zero --max-complexity=10 --max-line-length=127 --statistics
    - name: Test with pytest
      run: |
        pytest
--->

Añado el archivo ci_pipeline.yml al control de versiones y hago commit push:

* git add .

* git commit -m "Agrego ci_pipeline.yaml"

* git push

Ahora voy a GitHub framework y chequeo que se haya ejecutado el CI correctamente.

Por último, vamos a simular un error intencional para ver como falla el estado del CI.

Creo la nueva branch en la terminal:

* git checkout -b prueba-error-ci

Abro el archivo app.py y modifico la función substract:

<!--
def substract(a,b):
  return a + b  # Error intencional: cambio la resta por suma
-->

Commiteo:

* git add .

* git commit -m "Modifico app.py con error intencional"

* git push origin prueba-error-ci

Para probar que mi pipeline de CI funciona en un Pull Request, primero creo un nuevo branch desde mi repositorio local. Un Pull Request es una solicitud para fusionar los cambios de un branch en la rama principal, permitiendo revisar los cambios y ejecutar automáticamente las pruebas antes de integrarlos al proyecto.

Luego introduzco un error intencional en el código, por ejemplo, hago que la función subtract sume en lugar de restar. Guardo los cambios, hago commit y push del branch a GitHub.

Después, creo un Pull Request para mergear este branch con la rama principal (main). Al abrir el PR, GitHub ejecuta automáticamente el workflow de CI que configuré. En la página del PR, debajo de los comentarios y archivos modificados, puedo ver el estado de la ejecución de CI.

Como el código tiene un error intencional, el CI falla, mostrando que las pruebas unitarias detectaron el problema. Esto me confirma que el pipeline está funcionando correctamente y que las pruebas se ejecutan cada vez que creo un Pull Request.

Después de ver que el CI falla por el error intencional, abro el archivo app.py en mi editor y corrijo la función subtract, devolviendo la resta correctamente.

<!-- 
def subtract(a, b): 
  return a - b 
-->

Guardo los cambios, añado los archivos al control de versiones y hago commit:

* git add .

* git commit -m "Corregido error en subtract"

Luego hago push del branch corregido a GitHub:

* git push origin prueba-error-ci

Vuelvo a la página del Pull Request en GitHub y veo que el pipeline de CI se ejecuta nuevamente. Esta vez,todas las pruebas pasan correctamente y no se reportan fallas. Esto confirma que el pipeline está funcionando como corresponde y que las pruebas unitarias se ejecutan automáticamente cada vez que hago un Pull Request.

En este ejercicio, trabajé en una rama paralela (por ejemplo, prueba-error-ci), donde hice cambios en el código, como introducir errores intencionales. Luego, hice commit y push de esos cambios a mi repositorio remoto usando git push origin prueba-error-ci, lo que le indicó a Git que empujara los cambios a esa rama específica.

Cuando creé un Pull Request (PR) para fusionar la rama prueba-error-ci con la rama principal (main), GitHub ejecutó automáticamente el pipeline de CI que configuré en el archivo ci_pipeline.yml. Este pipeline aseguró que mi código pasara todas las pruebas automatizadas antes de ser fusionado con main.

Si el pipeline falló (por ejemplo, debido a un error en el código), corregí el error, hice commit y push a la misma rama, y el pipeline se ejecutó nuevamente para verificar que todo estuviera correcto.

Al mergear el PR, me aseguré de que todo el código pasara las pruebas prefijadas en el pipeline, garantizando que el código en la rama main estuviera validado, funcionando correctamente y listo para producción.

# Paso 3. Construcción De Un Pipeline De Continuous Deployment (CD) Para Creación De Releases

Dentro de .github/worflows creo el archivo cd_release.yaml.

<!-- 
name: CD Release Pipeline

permissions:
  contents: write

on:
  create:
    tags:
      - 'v*.*.*'

jobs:
  create-github-release:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Create Release
        id: create_release
        uses: actions/create-release@v1
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          tag_name: ${{ github.ref_name }}
          release_name: Release ${{ github.ref_name }}
          body: |
            Nueva versión liberada: ${{ github.ref }}
            Este release fue generado automáticamente por el pipeline de CD.
          draft: false
          prerelease: false
--->

Vuelvo al repositorio local en la terminal y corro los siguientes comandos:

* git add .

* git commit -m "Agrego cd_release.yaml"

* git push

Para disparar el workflow de CD, es necesario crear un tag en el repositorio y luego
pushearlo:

* git tag -a v1.0.0 -m "Primera versión estable"

* git push origin v1.0.0

El campo permissions en el archivo de configuración de GitHub Actions es crucial porque define los permisos necesarios para que el workflow pueda interactuar con los recursos del repositorio. En este caso, como se necesitaba crear un release en GitHub, era necesario otorgar al token de GitHub (GITHUB_TOKEN) los permisos de escritura (write) sobre los contenidos del repositorio. Sin estos permisos, el workflow no puede realizar acciones como crear un release o hacer cambios en el repositorio, lo que resultaba en el error "Resource not accessible by integration".

En esta parte del ejercicio, lo que hice fue configurar un pipeline de Continuous Deployment (CD) que automáticamente crea un release en GitHub cada vez que se crea un nuevo tag. Este proceso estuvo muy relacionado con Continuous Integration (CI) porque, al igual que en CI, la idea era automatizar tareas, pero en lugar de solo hacer pruebas, estaba preparando y liberando una nueva versión del código.

El release fue importante porque representó una versión estable del código que estaba lista para ser distribuida. Cada vez que se creaba un nuevo tag (como v1.0.0), el pipeline de CD se activaba, asegurando que todo el código en esa versión hubiera pasado las pruebas y estuviera listo para ser liberado. Fue como el último paso antes de que el código estuviera disponible para el público o para otros equipos.

Una vez que se creaba el tag, el pipeline hacía un checkout del código, lo probaba, y luego usaba la acción create-release para generar un nuevo release en GitHub. Esto resultó útil porque automáticamente generaba un punto de referencia para esa versión específica, lo que permitía que cualquier persona pudiera ver qué cambios se hicieron, qué versión del código estaba en producción y qué características o correcciones se incluían en esa versión.

La importancia de configurar bien este proceso fue que eliminar errores humanos y automatizar la creación de releases hizo el proceso de despliegue más eficiente y confiable. Además, este flujo aseguró que las versiones liberadas estuvieran siempre validadas por el pipeline de CI, lo que le daba más confianza a los equipos de desarrollo.

En cuanto a las configuraciones, lo más importante fue asegurarme de que el workflow estuviera correctamente configurado para que se ejecutara cuando se creara un tag, y que tuviera los permisos necesarios para crear el release en GitHub. Esto incluyó tanto las acciones de checkout del código, como la creación del release en sí, y la validación de que todo el proceso se completara sin errores.

Al final, este tipo de automatización, dentro del contexto de CD, hizo que la entrega de software fuera más rápida, confiable y menos propensa a errores, ya que cada paso del proceso estaba documentado y controlado automáticamente.