
# Recursos Oficiales

- [Documentación Oficial](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions)
- [Github Marketplace](https://github.com/marketplace?type=actions)

# FAQ

#### ¿Cuáles son los componentes principales de GitHub Actions?

Primero, hablemos de los cuatro elementos principales de GitHub Actions: Workflow, Job, Step y Action. Cada uno encapsula al siguiente de manera jerárquica.

Por ejemplo, un Workflow puede contener uno o más Jobs, un Job puede integrar varios Steps, y un Step puede incluir un Action.

#### ¿Qué es un Workflow?

Un Workflow es el proceso más amplio y automatizado que ejecuta uno o varios Jobs. Se define mediante un archivo YAML en la carpeta .github/workflows de cada repositorio y cada repositorio puede tener varios Workflows.

#### ¿Qué es un Job?

Un Job es un conjunto de Steps o tareas que viven dentro de un Workflow. Los Steps de un Job siempre se ejecutan en orden y de forma secuencial, dependiendo del término del anterior.

#### ¿Qué es un Step?

Un Step es una parte del Job que puede ser un script de Shell (un comando en la terminal) o un Action predefinido que se ejecuta.

#### ¿Qué es un Action?

Un Action es una aplicación personalizada que realiza una tarea compleja de forma repetitiva para evitar escribir código repetitivo.

#### ¿Qué otros conceptos son importantes en GitHub Actions?

Aparte de estos cuatro componentes clave, dos conceptos adicionales son esenciales para entender GitHub Actions: Eventos y Runners.

#### ¿Qué es un Evento?

Un Evento es una actividad específica en el repositorio que activa la ejecución de un Workflow. Estos pueden ser internos o externos.

#### ¿Qué es un Runner?

Un Runner es el servidor donde se ejecutan nuestros workflows. GitHub proporciona runners que tienen diferentes sistemas operativos: Ubuntu, Windows o MacOS.

#### ¿Cómo se estructura un Workflow en código?

El formato YAML se utiliza para definir un Workflow, y se suele alojar en la carpeta .github de tu repositorio. Un archivo de workflow está organizado jerárquicamente, con etiquetas para identificar diferentes secciones, como Jobs y Steps.

#### ¿Cómo se integran los Actions en un Workflow?

Los Actions permiten condensar múltiples tareas en una sola tarea. Estos pueden ser desarrollados por nosotros mismos, comunidades, GitHub o empresas, y están disponibles en el GitHub Marketplace.

#### ¿Si hay tres steps y el primero falla los otros de la lista se ejecutan o hasta ahi pararía ese Job?

Como los steps se ejecutan de forma secuencial, ahí pararía el job y nunca se ejecutarían los dos restantes.

# Ejemplo de un Workflow

```yaml
name: hola-mundo # Nombre del workflow
on: [push] # Evento que lo activará
jobs: # Definición de los jobs
 hola-mundo: # Nombre del job
  runs-on: ubuntu-latest # Maquina en la que correrá
  steps: # Lista de steps del job hola-mundo
   - name: Public IP # Nombre del step
    id : ip # Identificador usable dentro del job para otros steps
    uses: haythem/public-ip@v1.3 # Usará el action haythem/public-ip
   - name: Hola mundo # Segundo step de nombre Hola mundo
    run : echo ¡Hola Mundo desde ${{ steps.ip.outputs.ipv4 }}! # bash
```
