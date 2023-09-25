| Hipótesis de diseño | |
|---------------------|-----------------------|
| Punto de sensibilidad        | Concurrencia soportada por el componente de ofertas. |
| Historia de arquitectura asociada | ESC1 - Ingreso como usuario Operador: Como empresa, dado que el sistema opera normalmente, quiero que soporte de 30 a 100 búsquedas de candidatos concurrentes hasta por 30 minutos. Esto debe suceder el 100% de las veces. |
| Nivel de incertidumbre | ALTO |

**Ejecución**:  
- Se creó un [microservicio de prueba](https://github.com/RafaelOrtiz06/experiment-group20/tree/main/offers), este contiene un endpoint que devuelve datos mock.  
- Se creó un cluster en [kubernetes](https://github.com/RafaelOrtiz06/experiment-group20/blob/main/infrastructure/k8s/cluster.ts). Un [ingress](https://github.com/RafaelOrtiz06/experiment-group20/blob/main/k8s-deployment.yml) que sirve como punto de entrada hacia los servicios  y se crearon reglas de [autoscaling](https://github.com/RafaelOrtiz06/experiment-group20/blob/main/k8s-autoscale.yml) para el servicio en cuestión
- Se implementaron pruebas de stress con 100 usuarios concurrentes mediante la herramienta jmeter. [Template usado en jmeter](https://github.com/RafaelOrtiz06/experiment-group20/blob/main/jmeter/Group%2020%20-%20Experiment.jmx)
- Se analizaron los resultados obtenidos de las pruebas de stress:
  - [csv prueba](https://github.com/RafaelOrtiz06/experiment-group20/blob/main/jmeter/group20-experiment.csv)
  - [csv resumen](https://github.com/RafaelOrtiz06/experiment-group20/blob/main/jmeter/summary.csv)
  - [análisis de los resultados](https://github.com/RafaelOrtiz06/experiment-group20/blob/main/jmeter/analysis.ipynb)

- [Postman Collection](https://www.postman.com/warped-astronaut-460688/workspace/group-20-experiment/collection/20307148-92d23f05-b011-477e-afbe-e9459ba6348a?action=share&creator=20307148&active-environment=20307148-bee2fa22-20de-4534-b0e0-5e668ac0563f)

 

**Conclusión**:  
Con el análisis de los datos exportados de la prueba, se puede evidenciar que la infraestructura implicada estuvo a la altura de los resultados esperados, como se ve en el siguiente gráfico:

![output](https://github.com/RafaelOrtiz06/experiment-group20/assets/98363516/5fd176a1-7616-4181-9e90-9fba3bdfa0dc)

Por lo tanto, se concluye que el experimento fue exitoso y se hará uso de lo planteado en el experimento para el desarrollo del proyecto para hacer frente a la escalabilidad requerida para el proyecto.