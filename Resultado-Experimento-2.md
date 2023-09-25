| Hipótesis de diseño | |
|---------------------|-----------------------|
| Punto de sensibilidad        | Confidencialidad de datos sensibles. |
| Historia de arquitectura asociada | ESC2 - Consulta de pruebas técnicas: Como empresa, dado que el sistema opera normalmente, quiero que la información relacionada a los resultado de pruebas técnicas, pueda ser consultada solo por los usuarios autorizados. Esto debe suceder el 100% de las veces. |
| Nivel de incertidumbre | ALTO |

**Ejecución**:  
- Se creó un [microservicio autorizador](https://github.com/RafaelOrtiz06/experiment-group20/tree/main/auth) de prueba, el cuál implementa JWT para el control de acceso e identificación.
- Se Adicionó una dependencia al microservicio de ofertas creado para el experimento 1, para que cuando se ingrese al servicio mediante el ingress, este se comunique con el microservicio autorizador, valide el nivel de acceso y muestre o no los recursos requeridos.
- [Postman Collection](https://www.postman.com/warped-astronaut-460688/workspace/group-20-experiment/collection/20307148-92d23f05-b011-477e-afbe-e9459ba6348a?action=share&creator=20307148&active-environment=20307148-bee2fa22-20de-4534-b0e0-5e668ac0563f)

**Conclusión**:
Con las pruebas realizadas se pudo evidenciar que con la herramienta JWT, se puede de una manera eficiente y segura, crear tokens de acceso con tiempos de expiración y la información requerida por el sistema para evitar ataques de suplantación de identidad y elevación de privilegios.  
Por lo tanto, se concluye que el experimento fue exitoso y se hará uso de lo planteado en el experimento para el desarrollo del proyecto para hacer frente a la escalabilidad requerida para el proyecto. Se adjuntan pantallazos de las pruebas realizadas con la colección de postman compartida en el apartado de ejecución:

![image](https://github.com/RafaelOrtiz06/experiment-group20/assets/98363516/1ec5845d-326a-4a6d-a739-f262c46a9871)
![image](https://github.com/RafaelOrtiz06/experiment-group20/assets/98363516/feb4a8a7-63c9-42e3-9e08-bac62578dc0c)
![image](https://github.com/RafaelOrtiz06/experiment-group20/assets/98363516/561f936b-5ec9-438f-8822-0e7b8fd0a15d)
![image](https://github.com/RafaelOrtiz06/experiment-group20/assets/98363516/68281af5-3a50-4588-8cca-5314f3df1d2c)
