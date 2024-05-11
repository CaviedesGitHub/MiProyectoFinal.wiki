## NOTA
El servicio elegido para el despliegue de los microservicios fue Elasticbeanstalk, esta plataforma en la cuenta AWS gratuita que estoy usando no me ha dejado subir mas de cinco microservicios en sus respectivos entornos. Me informa de un error en el numero de maquinas ec2. Por tal razón la solución adoptada fue la de crear una segunda y tercera cuenta gratuita para colocar otros microservicios en cada cuenta y cumplir con los requerimientos.
La comunicación que es necesaria entre los microservicios sigue igual. Los cambios en la arquitectura son mostrados aquí:
[Diagramas de Despliegue](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/Vista-de-Despliegue)

Para esta sexta semana también se tendrá en cuenta el parámetro de cobertura de pruebas unitarias. De este parámetro depende si el despliegue del nuevo Commit se hace o se cancela. Para esta semana los parámetros quedaron así:

| Cubrimiento Minimo| Archivo | Cubrimiento Real
|--|--|--|
|79%|Microservicio Auth | 80%
|64%|Microservicio Empresas | 74%
|71%|Microservicio Candidato | 83%
|62%|Microservicio Perfiles | 67%
|80%|Microservicio PruebasTec | 92% 
|90%|Microservicio Validador | 94%
|86%|Microservicio Motor1 | 91%
|86%|Microservicio Motor2 | 91%
|86%|Microservicio Motor3 | 91%

#### Evidencia Microservicio Auth
* [Evidencia Microservicio Auth](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/cov_unitarias_auth_sem5_nube.png)
![Evidencia Microservicio Auth](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/cov_unitarias_auth_sem5_nube.png)

#### Evidencia Microservicio Empresas
* [Evidencia Microservicio Empresas](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/Coverage_Unitarias_Empresas_AWS_Sem6.png)
![Evidencia Microservicio Empresas](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/Coverage_Unitarias_Empresas_AWS_Sem6.png)

#### Evidencia Microservicio Candidatos
* [Evidencia Microservicio Candidatos](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/Coverage_Unitarias_Candidatos_AWS_Sem6.png)
![Evidencia Microservicio Candidatos](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/Coverage_Unitarias_Candidatos_AWS_Sem6.png)

#### Evidencia Microservicio Perfiles
* [Evidencia Microservicio Perfiles](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/cov_unitarias_perfiles_sem5_nube.png)
![Evidencia Microservicio Perfiles](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/cov_unitarias_perfiles_sem5_nube.png)

#### Evidencia Microservicio Pruebas
* [Evidencia Microservicio Pruebas](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/Coverage_Unitarias_Pruebas_AWS_Sem6.png)
![Evidencia Microservicio Pruebas](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/Coverage_Unitarias_Pruebas_AWS_Sem6.png)

#### Evidencia Microservicio Validador
* [Evidencia Microservicio Validador](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/validador_coverageparametro.png)
![Evidencia Microservicio Validador](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/validador_coverageparametro.png)

#### Evidencia Microservicio Motor1
* [Evidencia Microservicio Motor1](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/motor1_coverageparametro.png)
![Evidencia Microservicio Motor1](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/motor1_coverageparametro.png)

#### Evidencia Microservicio Motor2
* [Evidencia Microservicio Motor2](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/motor2_coverageparametro.png)
![Evidencia Microservicio Motor2](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/motor2_coverageparametro.png)

#### Evidencia Microservicio Motor3
* [Evidencia Microservicio Motor3](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/motor3coverageparametro.png)
![Evidencia Microservicio Motor3](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/motor3coverageparametro.png)


## Cuenta AWS 1

### Evidencia Repos (CodeCommit)
* [Evidencia Repos](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/repos.png)
![Evidencia Repos](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/repos.png)
### Evidencia Projectos de Compilacion (CodeBuild)
* [Evidencia Projectos de Compilación](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/build.png)
![Evidencia Projectos de Compilación](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/build.png)
### Evidencia Pipeline de automatización (CodePipeline)
* [Evidencia Pipeline de automatizacion](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/pipes.png)
![Evidencia Pipeline de automatizacion](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/pipes.png)
### Evidencia despliegue APP (Elastic Beanstalk)
* [Evidencia despliegue APP](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/despliegueapp.png)
![Evidencia despliegue APP](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/despliegueapp.png)
### Evidencia despliegues Microservicios en su Entorno (Environment ElasticBeanstalk)
* [Evidencia despliegues Microservicios](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/despliegue2.png)
![Evidencia despliegues Microservicios](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/despliegue2.png)

   
   

## Cuenta AWS 2

### Evidencia Repos (CodeCommit)
* [Evidencia Repos](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/reposaws1.png)
![Evidencia Repos](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/reposaws1.png)
### Evidencia Projectos de Compilacion (CodeBuild)
* [Evidencia Projectos de Compilación](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/buildaws1.png)
![Evidencia Projectos de Compilación](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/buildaws1.png)
### Evidencia Evidencia Pipeline de automatización (CodePipeline)
* [Evidencia Pipeline de automatizacion](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/pipesaws1.png)
![Evidencia Pipeline de automatizacion](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/pipesaws1.png)
### Evidencia despliegue APP (Elastic Beanstalk)
* [Evidencia despliegue APP](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/despliegueappaws1.png)
![Evidencia despliegue APP](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/despliegueappaws1.png)
### Evidencia despliegues Microservicios en su Entorno (Environment ElasticBeanstalk)
* [Evidencia despliegues Microservicios](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/despliegue2aws1.png)
![Evidencia despliegues Microservicios](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/despliegue2aws1.png)



## Cuenta AWS 3

### Evidencia Repos (CodeCommit)
* [Evidencia Repos](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/AWS3Repo.png)
![Evidencia Repos](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/AWS3Repo.png)
### Evidencia Projectos de Compilacion (CodeBuild)
* [Evidencia Projectos de Compilación](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/AWS3CodeBuild.png)
![Evidencia Projectos de Compilación](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/AWS3CodeBuild.png)
### Evidencia Evidencia Pipeline de automatización (CodePipeline)
* [Evidencia Pipeline de automatizacion](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/AWS3Pipeline.png)
![Evidencia Pipeline de automatizacion](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/AWS3Pipeline.png)
### Evidencia despliegue APP (Elastic Beanstalk)
* [Evidencia despliegue APP](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/AWS3EBSapp.png)
![Evidencia despliegue APP](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/AWS3EBSapp.png)
### Evidencia despliegues Microservicios en su Entorno (Environment ElasticBeanstalk)
* [Evidencia despliegues Microservicios](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/AWS3MicroOk.png)
![Evidencia despliegues Microservicios](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/AWS3MicroOk.png)