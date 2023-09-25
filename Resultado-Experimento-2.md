| Hipótesis de diseño | |
|---------------------|-----------------------|
| Punto de sensibilidad        | Confidencialidad de datos sensibles. |
| Historia de arquitectura asociada | ESC2 - Consulta de pruebas técnicas: Como empresa, dado que el sistema opera normalmente, quiero que la información relacionada a los resultado de pruebas técnicas, pueda ser consultada solo por los usuarios autorizados. Esto debe suceder el 100% de las veces. |
| Nivel de incertidumbre | ALTO |

**Ejecución**:  
- Se creó un [microservicio autorizador](https://github.com/RafaelOrtiz06/experiment-group20/tree/main/auth) de prueba, el cuál implementa JWT para el control de acceso e identificación.
- Se Adicionó una dependencia al microservicio de ofertas creado para el experimento 1, para que cuando se ingrese al servicio mediante el ingress, este se comunique con el microservicio autorizador, valide el nivel de acceso y muestre o no los recursos requeridos.

**Conclusión**:
Con las pruebas realizadas se pudo evidenciar que con la herramienta JWT, se puede de una manera eficiente y segura, crear tokens de acceso con tiempos de expiración y la información requerida por el sistema para evitar ataques de suplantación de identidad y elevación de privilegios.  
Por lo tanto, se concluye que el experimento fue exitoso y se hará uso de lo planteado en el experimento para el desarrollo del proyecto para hacer frente a la escalabilidad requerida para el proyecto.