# Guía de programación

Laravel pint es una extensión que se instala automaticamente con las nuevas versiones de laravel, esta se encarga de solucionar todos los problemas de estilo del codigo que se está desarrollando.

En caso de no tener instalado pint, puede hacerlo facilmente con este comando.

```bash
composer require laravel/pint --dev
```

Pint tiene una configuración por defecto, con la cual puede ajustar el estilo de los archivos de su proyecto. El siguiente comando ejecuta pint

```bash
./vendor/bin/pint
```

Pint tamnien le permite ver que archivos fueron corregidos con el siguiente comando:

```bash
./vendor/bin/pint -v
```

Pint tambien puede buscar que archivos necesitan una corrección sin modificarlos, esto se puede realizar con el siguiente comando:

```bash
./vendor/bin/pint --test
```

Pint tiene una configuración por defecto con las normas a seguir como se dijo al principio, pero tambien se pueden añadir o deshabilitar opciones de corrección según los requerimientos de cada usuario, estas configuraciones se encuentran en el archivo pint.json, el cual usted debera crear en la raiz de su proyecto:

```bash
pint.json
```