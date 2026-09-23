DR strategies (Estrategias de Recuperación ante Desastres):
Son planes y procedimientos diseñados para recuperar la infraestructura de TI y los datos críticos después de un desastre natural, ciberataque o fallo grave, asegurando la continuidad del negocio.

RTO (Recovery Time Objective - Objetivo de Tiempo de Recuperación):
Es el tiempo máximo aceptable que un sistema o aplicación puede estar caído después de un fallo antes de que las consecuencias sean inaceptables para el negocio.

RPO (Recovery Point Objective - Objetivo de Punto de Recuperación):
Es la cantidad máxima de datos que una organización puede permitirse perder, medida en tiempo (por ejemplo, perder los últimos 15 minutos de transacciones). Define con qué frecuencia se deben hacer las copias de seguridad.

Load Balancing algorithms (Algoritmos de Balanceo de Carga):
Métodos para distribuir el tráfico de red o las solicitudes de los usuarios entre múltiples servidores para evitar sobrecargas. Ejemplos: Round Robin, Least Connections, IP Hash.

Worker nodes (Nodos de Trabajo):
En sistemas distribuidos, son las máquinas (físicas o virtuales) que ejecutan las tareas y aplicaciones reales. Son gestionadas y coordinadas por un nodo maestro.

Master/Slave (Maestro/Esclavo):
Arquitectura de comunicación donde un nodo central (Maestro) controla, coordina y asigna tareas, mientras que uno o más nodos (Esclavos) ejecutan las órdenes o mantienen copias de los datos para respaldar al maestro.

HA (High Availability - Alta Disponibilidad):
Cualidad de un sistema para estar operativo y accesible durante un porcentaje muy alto del tiempo (ej. 99.999% o "cinco nueves"), minimizando el tiempo de inactividad mediante redundancia.

Replication (Replicación):
Proceso de copiar y mantener datos o servicios en múltiples servidores. Sirve para asegurar la disponibilidad de la información, mejorar el rendimiento y tolerar fallos.

Keepalived:
Software de enrutamiento para Linux que proporciona alta disponibilidad (HA) y balanceo de carga. Utiliza el protocolo VRRP para la conmutación por error (failover), permitiendo que un servidor de respaldo tome el control si el principal falla.

SLA (Service Level Agreement - Acuerdo de Nivel de Servicio):
Contrato o acuerdo entre un proveedor de servicios y un cliente que define el nivel de servicio esperado (tiempos de respuesta, disponibilidad garantizada, soporte técnico).

3 layer architecture (Arquitectura de 3 capas):
Patrón de diseño de software que divide una aplicación en tres capas lógicas: Capa de Presentación (interfaz de usuario), Capa de Lógica de Negocio (procesamiento) y Capa de Datos (almacenamiento).

RAID (Redundant Array of Independent Disks):
Tecnología que combina múltiples discos duros físicos en una sola unidad lógica para mejorar el rendimiento, proporcionar redundancia de datos o ambas cosas.

Resilience (Resiliencia):
La capacidad de un sistema para recuperarse rápidamente de fallos, adaptarse a cambios inesperados y continuar operando correctamente.

Escalability vs elasticity (Escalabilidad vs Elasticidad):

    Escalabilidad: La capacidad de un sistema de crecer en tamaño (agregando más recursos como CPU o RAM) para manejar un aumento permanente en la carga de trabajo.

    Elasticidad: La capacidad de un sistema de ajustar automáticamente sus recursos hacia arriba o hacia abajo según la demanda actual (típico de los servicios en la nube).
