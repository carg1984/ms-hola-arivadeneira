PROYECTO FINAL DE KUBERNETES Y OPENSHIFT

1. OBJETIVO
Documentar la implementación propuesta del microservicio ms-hola, que recibe solicitudes HTTP, consulta al microservicio ms-chao y ofrece una respuesta combinada mediante una Route de OpenShift.

2. DESCRIPCIÓN FUNCIONAL
- GET /hola: consulta a ms-chao y devuelve "hola > chao" cuando la comunicación es exitosa.
- GET /live: devuelve el texto "ok".
- Puerto interno del contenedor: 8000.
- URL interna del servicio dependiente: http://ms-chao:8000.
- ms-hola es el único microservicio expuesto externamente mediante Route HTTPS.

3. TECNOLOGÍAS
Python, Docker, Kubernetes, OpenShift, GitHub, GitHub Actions y Docker Hub.

4. ESTRUCTURA DEL REPOSITORIO

├── main.py
├── Dockerfile
├── README.md
├── .github/
│   └── workflows/
│       └── docker-build.yml
└── k8s/
    ├── configmap.yaml
    ├── deployment.yaml
    ├── hpa.yaml
    ├── route.yaml
    └── service.yaml

5. DESCRIPCIÓN DE LOS MANIFIESTOS
5.1 configmap.yaml: ConfigMap ms-hola-config con APP_PORT="8000" y CHAO_URL="http://ms-chao:8000". El código Python debe utilizar CHAO_URL para consultar el otro servicio.

5.2 deployment.yaml: Deployment ms-hola, una réplica inicial, imagen TU_USUARIO_DOCKERHUB/ms-hola:latest, puerto 8000 y envFrom desde ms-hola-config. Requests: CPU 50m y memoria 64Mi. Límites: CPU 200m y memoria 128Mi. Readiness y liveness HTTP en /live.

5.3 service.yaml: Service ms-hola de tipo ClusterIP, puerto 8000 y targetPort 8000, selector app=ms-hola.

5.4 hpa.yaml: HPA ms-hola-hpa con autoscaling/v2, entre 1 y 3 réplicas, objetivo de CPU del 70 % respecto al request. Requiere métricas de CPU.

5.5 route.yaml: Route ms-hola que dirige tráfico al Service ms-hola; terminación TLS edge y redirección HTTP a HTTPS. El tráfico entre router y pod es HTTP.

5.6 docker-build.yml: workflow activado por push a main y opcionalmente workflow_dispatch. Construye y publica la imagen en Docker Hub con etiquetas SHA y latest; despliega y verifica el Deployment en OpenShift.

6. PROCEDIMIENTO DE USO E IMPLEMENTACIÓN
1) Confirmar que ms-chao esté desplegado y disponible dentro del mismo namespace.
2) Crear el repositorio ms-hola y sus archivos.
3) Implementar main.py para consultar CHAO_URL y crear el Dockerfile compatible con OpenShift.
4) Construir y probar localmente ms-hola junto con ms-chao en una red Docker.
5) Publicar la imagen en Docker Hub y actualizar deployment.yaml con el usuario real.
6) Aplicar los manifiestos en OpenShift, incluida la Route.
7) Configurar los secretos de GitHub Actions y ejecutar el pipeline.
8) Obtener el host de la Route y probar /hola desde el exterior.

7. CONFIGURACIÓN DE GITHUB ACTIONS
Variable: DOCKERHUB_USERNAME.
Secretos: DOCKERHUB_PAT, OPENSHIFT_SERVER, OPENSHIFT_TOKEN y OPENSHIFT_NAMESPACE.
El runner debe tener conectividad con OpenShift y la cuenta de despliegue debe tener los permisos mínimos necesarios.

AUTOR
Carlos Rivadeneira - Proyecto Final