| Cubrimiento | Archivo |
|--|--|
|72%|Auth.application.py |
|55%|Empresas.application.py |
|44%|Perfiles.application.py |
|72%|Validador.application.py |
|47%|Gateway.application.py |

Estos valores me los arroja la herramienta, me parecen altos. Y eso que la aplicación coverage me daba todavía porcentajes mas altos porque combinaba varios archivos. Pero solo tome el porcentaje de application.py, aunque me parece que no tuvo en cuenta muchas otras líneas del código. Total, la generación de pruebas se va hacer continuamente. Hay algunas pruebas que son supercomplejas e involucran una gran cantidad de código, datos complejos de respuestas (listas de json superlargos y con varios niveles de jerarquia)  además de relaciones entre servicios y entidades. estas pruebas las voy a ir refinando con el paso del tiempo.