# Resultados de ejecutar las pruebas   
## Prueba Microservicio Auth
   
[Prueba Microservicio Auth](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/pruebasauth.png)
![Prueba Microservicio Auth](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/pruebasauth.png)
   
[Coverage Auth](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/coverageauth.png)
![Coverage Auth](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/coverageauth.png)


## Prueba Microservicio Perfiles
   
[Prueba Microservicio Perfiles](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/pruebasperfil.png)
![Prueba Microservicio Perfiles](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/pruebasperfil.png)
   
[Coverage Perfiles](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/coverageperfil.png)
![Coverage Perfiles](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/coverageperfil.png)


## Prueba Microservicio Empresas
   
[Prueba Microservicio Empresa](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/pruebasempresa.png)
![Prueba Microservicio Empresa](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/pruebasempresa.png)
   
[Coverage Empresa](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/coverageempresa.png)
![Coverage Empresa](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/coverageEmpresa.png)


## Prueba Microservicio Candidato
   
[Prueba Microservicio Candidato](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/pruebascandidato.png)
![Prueba Microservicio Candidato](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/pruebascandidato.png)
   
[Coverage Candidato](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/coveragecandidato.png)
![Coverage Candidato](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/coveragecandidato.png)


## Prueba Microservicio Validador
   
[Prueba Microservicio Validador](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/pruebasvalidador.png)
![Prueba Microservicio Validador](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/pruebasvalidador.png)
   
[Coverage Validador](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/coveragevalidador.png)
![Coverage Validador](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/coveragevalidador.png)



Hasta el momento de escribir esta pagina, las pruebas han estado enfocadas en el objetivo No. 20 de la estrategia de pruebas. El objetivo No. 20 es encontrar errores en los métodos del Backend de ABC Jobs. Es decir estoy concentrado en las pruebas unitarias de todo el backend que construya. Estas pruebas unitarias serán automatizadas y ejecutadas por el pipeline de automatización en la etapa build, por medio de la instrucción que le voy a dar en el archivo de configuración buildspec.yml. Un ejemplo a continuación:

[buildspec yaml](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/buildspec.png)
![buildspec yaml](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/buildspec.png)

Este código anterior esta configurado de tal manera que si el porcentaje de cobertura no alcanza el 95% se aborta el proceso y no se permite el despliegue. Se hace así porque la estrategia de versionamiento que utilizo es el desarrollo basado en una troncal o rama principal y en nuestro caso los commits van integrándose y desplegándose continuamente lo que me obliga a ser mas riguroso con las pruebas unitarias y de integración. Sin embargo como apenas el desarrollo esta comenzando este valor de porcentaje de cobertura de pruebas lo tengo en 40.

Voy a trabajar también las pruebas de integración del backend que se vaya construyendo. Se trabaja en los objetivos 16, 17, 18, 19 que son pruebas de integración de candidatos, empresas, habilidades blandas y especialmente el objetivo 17, validar el emparejamiento de un perfil a una lista de candidatos. Estas pruebas van a ejecutarse sobre bases de datos diferentes, exclusivas para la ejecución de las pruebas de integración. Aquí una parte del archivo de configuración:

[parte config](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/parteconfig.png)
![parte config](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/parteconfig.png)

La gráfica anterior evidencia, en la primera y la ultima fila la configuración de una base de datos de prueba diferente de la de producción.

Las pruebas unitarias del frontend, objetivo no. 21, también serán tenidas en cuenta, sino que hasta ahora no se ha empezado el desarrollo del frontend. Por lo que también quedan de lado las pruebas exploratorias automatizadas con rippers y monkeys.


