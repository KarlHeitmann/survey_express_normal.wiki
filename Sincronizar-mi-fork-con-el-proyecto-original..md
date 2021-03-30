# Sincronizar mi fork con el proyecto original.

## Introducción

En el momento en que yo le doy _fork_ a un repositorio en github, yo estoy haciendo mi propia copia del repositorio, con el mismo historial, mismas ramas y mismos tags.

Esto es muy beneficioso, porque con mi fork yo puedo hacer lo que quiera, y no estaré interfiriendo con el proyecto original. Ahora bien, el fork trae algunos inconvenientes que hay que arreglar.

Debemos recordar que todos los proyectos de software están vivos: hay colaboradores que están aportando con parches, arreglos de bugs e incorporando nuevas funcionalidades. Por lo que el proyecto se encuentra constantemente cambiando.

Es por este motivo que en un proyecto activo en github, cuando yo hago el fork debo preocuparme de sincronizar mi fork con el proyecto original. Ya que si yo no hago la sincronización, los demás colaboradores seguirán mandando sus aportes al repositorio original, y los cambios que se suban al proyecto original después de que yo hiciera el fork, no se van a añadir automáticamente a mi fork. **yo soy el único responsable de mantener mi fork al día con el proyecto original** 

## Esquema de trabajo

Hasta ahora lo que hemos visto en github es simplemente crear un repositorio nuevo en github, luego ir a mi proyecto local y ejecutar el comando `git remote add origin ...` , donde los 3 puntos denotan el nombre del repositorio nuevo.

Lo que hace este comando es agregar una nueva etiqueta llamada `origin`, y esta etiqueta apunta a mi repositorio **remoto**, mi repositorio que se encuentra en el remoto en github. El nombre `origin` no es más que una convención para denotar el "origen", el lugar donde estará todo el código y los aportes de los demás. Se ocupa origin para no tener que escribir siempre la dirección del proyecto actual, que es una dirección larga y guarda relación con el nombre del proyecto que se le dió en github.

Así hemos trabajado de manera individual: tengo mi código en mi computador, hago cambios, les doy commit a medida que avanzo, y cuando logro algo importante, le doy `git push origin master` para enviar mis cambios locales a github y que esto quede público. Simple y bonito: yo no más trabajo, yo no más publico, y san se acabó: todo bien.

Pero esta modalidad de trabajo no es muy cómoda de llevar en un proyecto colaborativo. Cuando yo hago el fork, mire como se ve:

![image](https://user-images.githubusercontent.com/3003032/113015781-41abf180-9154-11eb-8288-c1f4c4f4b9b6.png)

El texto grande es _su copia_, _su fork_. Ese es suyo. El nombre que aparece más chico abajo es el nombre del repositorio original.

En esa misma página, después de hacer el `git clone ...`, se descargará en su computador la copia suya del proyecto original. Compruebe que es así ejecutando el comando

> git remote -v

Este comando le muestra todos los repositorios remotos que usted haya definido. Debe contestarle uno que diga "origin" y a continuación aparezca su nombre seguido por "survey_express_normal"

Ahora, debe agregar el repositorio original a su lista de remotos. Para eso, ejecute el siguiente comando:

> git remote add upstream https://github.com/KarlHeitmann/survey_express_normal

Este comando creará un remoto en su copia local llamado "upstream". El "upstream" significa algo así como "río arriba", es la parte de arriba de un río: https://www.urbandictionary.com/define.php?term=upstream  Su fork será uno de los riachuelos que convergen en el lago principal que se encuentra "upstream".

Desde ahora en adelante, cada vez que se encuentre en su repositorio local, tendrá que ir actualizando su rama local "master" de acuerdo a lo que esté en el "upstream". Río arriba usted puede buscar si hay alguien que haya hecho un aporte nuevo al repositorio oficial, y de ser así, esos cambios los puede traer usando el "upstream". Pero recuerde: usted no puede mandar aportes directamente al upstream. Si usted quiere colaborar al proyecto, sus cambios personales los debe enviar a su origin: que es su fork. Usted jala los cambios que hay en el "upstream", los manda a su rama master, y desde su rama master entonces puede sacar una rama que lleve el nombre de la funcionalidad que desea implementar, o el número del issue que desea resolver, y una vez termine el trabajo lo puede mandar a su fork. Desde su fork se realizará el Pull Request al repositorio original, para que el equipo mantenedor lo revise y pueda aceptar su colaboración.

Aquí está la documentación oficial de github: https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/working-with-forks nada más cambiele todo lo que dice "main" por "master", que es lo que ocupa este proyecto. NOTA: Agradezcamos a los guerreros por la justicia social por este gran aporte que han hecho: cambiar de nombre un estándar que antes todos ocupábamos y entendíamos bien, por algo que solo genera confusión. Cambiar de nombre el "master" por "main". Ojalá que con esta medida también se acabe el hambre en el mundo.

## Rebase

Hasta ahora en git hemos visto nada más que commit, ramas y merge. Pero existe algo más que se llama `rebase`

Un rebase significa "cambiar de base". Lo que pasa es que uno puede hacer el fork, ponerse a trabajar desde esa _base_ creando una rama nueva que se llame por ejemplo "funcionalidad-borrar-mensaje". Después de algunos commits, uno tendrá la funcionalidad implementada y estará listo para subirla.

Pero, ¿qué pasa si yo me demoré 3 días en implementar la funcionalidad, y en ese periodo de tiempo 5 colaboradores enviaron 1 funcionalidad extra cada uno? Lo que pasa es que mi aporte quedará bastante desactualizado. Y puede ser que tenga varios problemas para mandar esta funcionalidad y que funcione bien con el resto de los aportes: que no se rompa nada.

Ahí es cuando yo puedo emplear el comando `git rebase upstream/master` , si yo quiero mandar mis cambios a lo que hay en el master de upstream. Lo que hace este comando es tomar el commit más reciente que tengo yo en mi rama en común con lo que hay en upstream/master. Una vez encontrado ese punto, git lo que va haciendo es ver cada diferencia que hay, la registra, y después la aplica desde el commit en "upstream/master" para que los cambios que hice yo queden con su base en "upstream/master", y no en la base que tenía antes: cambio la base de mi cuncuna de commits.

Aquí puede encontrar información adicional acerca de git rebase: https://git-scm.com/book/en/v2/Git-Branching-Rebasing