# Comparativo: Dockerfile y Kubernetes
| Aspecto | Dockerfile | Kubernetes |
| :--- | :--- | :--- | 
| **Para que sirve** | Empaqueta una aplicación con sus dependencias en una imagen y la hace correr en los contenedores. | programa y administra los contenedores en uno o varios. |
| **Que administra** | Imágenes, contenedores individuales, volumenes y redes locales en un equipo. | Deployments, Posd, balanceo de carga y el estado del clúster. | 
| **Como se escala** | Se escala de forma manual. | de forma automática. |
| **Que pasa si algo falla** | Un contenedor detenido se queda caído salvo políticas básicas de reinicio en el host. | El controlador detecta que falta un pod y crea otro automáticamente para mantener las replicas. |
| **Cuándo usarías cada uno** | En el desarrollo local, en la construcción de imágenes, pruebas rápidas y servicios sencillos. | En el crecimiento de varios contenedores. |

## El docker es la base para crear y probar contenedores de forma rápida, mientras que los kubernetes son los que se encargan de mantener esos contenedores funcionando, escalados y recuperándose por si solo cuando algo falla.
