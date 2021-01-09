# Ejercicio de propuesta de cambio
El cambio que se propone es modificar la implementación existente del tipo de recuento de votos **[Saint Lagüe Puro](https://es.wikipedia.org/wiki/M%C3%A9todo_Sainte-Lagu%C3%AB#M%C3%A9todo_Sainte-Lagu%C3%AB_Puro)** y cambiarla por la variante **[Saint Lagüe Modificado](https://es.wikipedia.org/wiki/M%C3%A9todo_Sainte-Lagu%C3%AB#M%C3%A9todo_Sainte-Lagu%C3%AB_Modificado_2)**. La implementación detallada del algoritmo puede encontrarse en los enlaces que llevan a cada uno de los tipos de recuentos por lo que no nos extenderemos en su explicación. Para realizar el cambio se debe seguir el proceso desde que se realiza la petición de cambio hasta el despliegue y puesta en producción.
## Asignación de la tarea
Lo primero que debemos hacer cuando llegue la solicitud de cambio será hablar con el coordinador para comunicar que nos vamos a asignar la tarea, y posteriormente asignárnosla desde el **[tablón de GitHub](https://github.com/egc-guadalentin/decide/projects/6)** o esperar a que él nos la asigne, según lo que nos diga. Después de esto tendremos que pasar la tarea a **en curso** y entonces nos pondremos a trabajar en ella.
## Preparación del entorno de trabajo
Lo siguiente será crearnos una rama en la que subiremos los cambios relativos a la implementación de la tarea. Esta rama se creará a partir de la rama **develop** del módulo correspondiente y será nombrada con la convención definida en la **[documentación del proyecto](https://github.com/egc-guadalentin/decide/wiki/Gesti%C3%B3n-del-c%C3%B3digo-fuente#usage-model-gesti%C3%B3n-de-ramas-gu%C3%ADa-para-hacer-commit-y-restricciones)**. 
## Implementación de la funcionalidad
Cuando ya tengamos la rama en local nos dispondremos a implementar el cambio en la funcionalidad. El cambio tendrá que hacerse en el archivo views.py del módulo de postprocesado. El método sobre el que se realizará el cambio será proportional_representation(). Donde tendremos que incluir un if() para que cuando el tipo de recuento sea Saint Lagüe, los votos se dividan por 1.4 antes de empezar a repatirlos. 
```
for i in range(0, len(options)):
    quotient = 1.4 if type == "SAINTE_LAGUE" else 1      #Se usa un cociente de 1.4 si en Saint Lagüe
    votes.append(options[i]["votes"]/quotient)           #Se divide por el nuevo cociente al crear la lista de votos
    points_for_opt.append(0)
```
Una vez implementado el cambio habrá que actualizar y volver a lanzar todos los test unitarios para comprobar que el cambio funciona. Una vez hecho esto haremos commit del cambio a nuestra rama siguiendo la política de formato de commits definidas en la **[documentación del proyecto](https://github.com/egc-guadalentin/decide/wiki/Gesti%C3%B3n-del-c%C3%B3digo-fuente#usage-model-gesti%C3%B3n-de-ramas-gu%C3%ADa-para-hacer-commit-y-restricciones)**. Después de hacer commit revisaremos que la herramienta de integración continua haya pasado todos los test y que hemos mantenido la cobertura de código. En caso de que no se cumplan estas condiciones, tendremos que revisar y arreglar lo que falte o falle antes de continuar.
## Solicitud de revisión
Una vez tenemos el cambio implementado debemos poner la tarea del tablón en **revisión** y hacer una pull request a la **develop** de nuestro módulo para que el coordinador pueda revisar nuestro trabajo y aprobarlo. Una vez el coordinador nos de el visto bueno podremos incorporar nuestro cambio a **develop** o esperar a que lo haga él, y cerrar la tarea.
## Preparación de la versión
A continuación tendremos.
## Despliegue