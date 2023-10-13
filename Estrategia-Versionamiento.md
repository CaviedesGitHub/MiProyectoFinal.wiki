La estrategia seleccionada en este proyecto es el Desarrollo basado en troncos o Trunk-based development. En esta estrategia solo va haber una rama principal o tronco donde los desarrolladores van hacer sus commits. Estos commits deben ser pequeños y frecuentes para ayudar a la CI/CD.   
   
La siguiente gráfica explica el proceso. Cada “C” verde es un commit, de cualquier desarrollador, que se hace sobre una rama principal o trunk. Existe in ingeniero de lanzamiento que selecciona uno de estos commit, las “C” en naranja y hace un commit, la “C” de azul a la rama reléase y de allí a producción.   

[Trunk-based development](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/Trunk.jpg)   
![Trunk-based development](https://github.com/CaviedesGitHub/MiProyectoFinal/wiki/imagenes/Trunk.jpg)

En mi proyecto no tenemos Ingenieros de lanzamiento así que cada desarrollador una vez hace commit también está desplegando en producción. Por supuesto si pasa las pruebas unitarias y de integración que deben ser exhaustivas en cuanto a la cobertura del código probado. Es decir, se va a liberar a producción continuamente.