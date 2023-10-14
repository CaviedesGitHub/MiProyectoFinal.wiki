Hasta el momento de escribir esta pagina, las pruebas han estado enfocadas en el objetivo No. 20 de la estrategia de pruebas. El objetivo No. 20 es encontrar errores en los métodos del Backend de ABC Jobs. Es decir estoy concentrado en las pruebas unitarias de todo el backend que construya. Estas pruebas unitarias serán automatizadas y ejecutadas por el pipeline de automatización en la etapa build, por medio de la instrucción que le voy a dar en el archivo de configuración buildspec.yml. Un ejemplo a continuación:

[buildspec yaml](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/buildspec.png)
![buildspec yaml](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/buildspec.png)

También he avanzado en las pruebas de integración del backend que se vaya construyendo. Especialmente el objetivo 17, validar el emparejamiento de un perfil a una lista de candidatos. Estas pruebas van a ejecutarse sobre bases de datos diferentes, exclusivas para la ejecución de las pruebas de integración. Aquí una parte del archivo de configuración:

[parte config](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/parteconfig.png)
![parte config](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/parteconfig.png)

Las pruebas unitarias del frontend, objetivo no. 21, también serán tenidas en cuenta, sino que hasta ahora no se ha empezado el desarrollo del frontend. Por lo que también quedan de lado las pruebas exploratorias automatizadas con rippers y monkeys.


