# Alojamiento de Sitios Web Estáticos en AWS: Amazon S3, CloudFront CDN, Route 53 y Certificados SSL con ACM

> Implementación integral de una arquitectura de distribución de contenido estático global, segura y de baja latencia mediante **Amazon CloudFront** y **Amazon S3**, protegida por **Origin Access Control (OAC)**, con dominio personalizado en **Route 53** y cifrado HTTPS de extremo a extremo administrado por **AWS Certificate Manager (ACM)**.  
> **Autor:** Ronald Villacorta

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=flat&logo=amazon-aws&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon_S3-Storage-569A31?style=flat&logo=amazons3&logoColor=white)
![CloudFront](https://img.shields.io/badge/Amazon_CloudFront-CDN-8C4FFF?style=flat&logo=amazon-aws&logoColor=white)
![Route 53](https://img.shields.io/badge/Amazon_Route_53-DNS-8C4FFF?style=flat&logo=amazon-aws&logoColor=white)
![AWS ACM](https://img.shields.io/badge/AWS_ACM-SSL%2FTLS-00A4A6?style=flat&logo=amazon-aws&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-Web_App-E34F26?style=flat&logo=html5&logoColor=white)
![Security](https://img.shields.io/badge/Security-OAC_Private_Origin-green.svg?style=flat&logo=amazon-aws&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## Descripción del Proyecto

Este proyecto documenta la ingeniería y el despliegue de una solución de **Hosting de Aplicaciones Web Estáticas** de alto rendimiento y grado empresarial en Amazon Web Services (AWS), aplicando los pilares de seguridad perimetral, resiliencia y optimización de latencia recomendados por el *AWS Well-Architected Framework*.

A diferencia de despliegues convencionales donde los buckets de S3 se configuran con acceso público directo (introduciendo graves vectores de vulnerabilidad y costos imprevistos por transferencia de datos), este proyecto implementa una arquitectura desacoplada donde **el almacenamiento de origen en Amazon S3 permanece 100% privado**, canalizando el tráfico exclusivamente a través de los puntos de presencia (*Edge Locations*) de la red de entrega de contenido **Amazon CloudFront**.

### Principales Desafíos Resueltos

1. **Aislamiento Estricto de Origen (Zero Public S3):** Restricción de acceso al bucket S3 mediante políticas basadas en recursos (*Bucket Policy*) y control de acceso de origen (*Origin Access Control - OAC*), garantizando que nadie pueda evadir la CDN ni acceder directamente a los objetos en S3.
2. **Cifrado TLS y Gestión de Certificados con Renovación Silenciosa:** Emisión y validación desatendida de un certificado SSL *Wildcard* en **AWS Certificate Manager (ACM)**, cubriendo el dominio raíz y todos sus subdominios con renovación automatizada mediante registros CNAME en **Amazon Route 53**.
3. **Enrutamiento DNS Eficiente y Compatible con Zone Apex:** Uso de registros **Tipo A con Alias** en Route 53 para resolver el dominio ápice hacia la distribución de CloudFront sin infringir el estándar RFC 1034 (que prohíbe CNAMEs en la raíz de una zona).
4. **Mapeo de Rutas y Soporte para Single Page Applications (SPA):** Configuración del *Default Root Object* y personalización de páginas de error HTTP (`403 Forbidden` / `404 Not Found` enrutados a `index.html` con código de estado HTTP `200 OK`), permitiendo que frameworks modernos de frontend gestionen el enrutamiento del lado del cliente sin fricciones.
5. **Estrategia y Ciclo de Vida de Caché:** Comprensión práctica de estados de caché (*Cache HIT* vs. *Cache MISS*), tiempo de vida (*TTL*) y ejecución de **invalidaciones de caché selectivas** para propagar cambios de versiones de forma inmediata sin sobrecargar el origen.

---

## Índice

1. [Arquitectura del Proyecto](#arquitectura-del-proyecto)
2. [Topología y Flujo de Tráfico](#topología-y-flujo-de-tráfico)
3. [Fase 1: Gestión de Dominio y Certificados SSL/TLS con ACM](#fase-1-gestión-de-dominio-y-certificados-ssltls-con-acm)
   - [1.1 Identificación de la Zona Alojada en Route 53](#11-identificación-de-la-zona-alojada-en-route-53)
   - [1.2 Solicitud de Certificado Wildcard en AWS Certificate Manager](#12-solicitud-de-certificado-wildcard-en-aws-certificate-manager)
   - [1.3 Validación Automatizada por Registros DNS](#13-validación-automatizada-por-registros-dns)
   - [1.4 Aprobación y Emisión del Certificado SSL](#14-aprobación-y-emisión-del-certificado-ssl)
   - [1.5 Persistencia de Registros CNAME para Renovación Automática](#15-persistencia-de-registros-cname-para-renovación-automática)
4. [Fase 2: Almacenamiento de Origen Privado en Amazon S3](#fase-2-almacenamiento-de-origen-privado-en-amazon-s3)
   - [2.1 Creación del Bucket S3 y Carga del Objeto Inicial](#21-creación-del-bucket-s3-y-carga-del-objeto-inicial)
5. [Fase 3: Distribución Global y Redirección DNS con CloudFront y Route 53](#fase-3-distribución-global-y-redirección-dns-con-cloudfront-y-route-53)
   - [3.1 Asociación del Dominio y Certificado SSL en CloudFront](#31-asociación-del-dominio-y-certificado-ssl-en-cloudfront)
   - [3.2 Enrutamiento DNS Apex hacia CloudFront mediante Registros Alias](#32-enrutamiento-dns-apex-hacia-cloudfront-mediante-registros-alias)
   - [3.3 Aislamiento del Origen: Política de Acceso Exclusivo para CloudFront](#33-aislamiento-del-origen-política-de-acceso-exclusivo-para-cloudfront)
   - [3.4 Verificación de la Política de Recursos en Amazon S3](#34-verificación-de-la-política-de-recursos-en-amazon-s3)
6. [Fase 4: Enrutamiento de Objetos y Páginas de Error Personalizadas](#fase-4-enrutamiento-de-objetos-y-páginas-de-error-personalizadas)
   - [4.1 Configuración del Objeto Raíz por Defecto (Default Root Object)](#41-configuración-del-objeto-raíz-por-defecto-default-root-object)
   - [4.2 Verificación de Acceso Funcional a través de la CDN](#42-verificación-de-acceso-funcional-a-través-de-la-cdn)
   - [4.3 Diagnóstico: Acceso Denegado (403) en Rutas Alternativas](#43-diagnóstico-acceso-denegado-403-en-rutas-alternativas)
   - [4.4 Configuración de Páginas de Error Personalizadas (SPA Routing)](#44-configuración-de-páginas-de-error-personalizadas-spa-routing)
   - [4.5 Comprobación de Enrutamiento con Código HTTP 200](#45-comprobación-de-enrutamiento-con-código-http-200)
7. [Fase 5: Ciclo de Vida de Caché e Invalidación de Contenido](#fase-5-ciclo-de-vida-de-caché-e-invalidación-de-contenido)
   - [5.1 Actualización de Archivos en S3 y Persistencia de Caché (Cache HIT)](#51-actualización-de-archivos-en-s3-y-persistencia-de-caché-cache-hit)
   - [5.2 Invalidación Selectiva de Caché en CloudFront](#52-invalidación-selectiva-de-caché-en-cloudfront)
   - [5.3 Verificación de Contenido Actualizado (Cache MISS / Fresh Content)](#53-verificación-de-contenido-actualizado-cache-miss--fresh-content)
8. [Fundamentos Técnicos y Conceptos Clave](#fundamentos-técnicos-y-conceptos-clave)
9. [Decisiones Técnicas Relevantes](#decisiones-técnicas-relevantes)
10. [Problemas Encontrados y Lecciones Aprendidas (Troubleshooting)](#problemas-encontrados-y-lecciones-aprendidas-troubleshooting)
11. [Posibles Mejoras y Roadmap hacia Producción](#posibles-mejoras-y-roadmap-hacia-producción)
12. [Referencias Oficiales](#referencias-oficiales)

---

## Arquitectura del Proyecto

El siguiente diagrama detalla la interacción entre el cliente en internet, la resolución DNS de baja latencia con Route 53, la red global de Edge Locations de CloudFront y el almacenamiento privado en Amazon S3:

![Arquitectura AWS S3 y CloudFront](./Arquitectura%20AWS_%20S3%20y%20CloudFront.png)

---

## Topología y Flujo de Tráfico

```mermaid
flowchart TD
    Client(["Clientes en Internet"]) -->|"HTTPS (443) / Consulta DNS"| R53["Amazon Route 53<br>(Hosted Zone Pública - Registro A Alias)"]
    
    subgraph EdgeNetwork["Red Global de AWS (Edge Locations)"]
        CF["Amazon CloudFront CDN<br>• Certificado SSL Wildcard (ACM)<br>• Caching Engine (Cache HIT / MISS)<br>• Error Pages: 403 ➔ 200 /index.html<br>• Default Root Object: index.html"]
    end

    subgraph SecurityControl["Control de Acceso y Cifrado"]
        ACM["AWS Certificate Manager (ACM)<br>(Certificado *.dominio con DNS Validation)"]
        OAC["Origin Access Control (OAC)<br>(Identidad autenticada de CloudFront)"]
    end

    subgraph StorageLayer["Capa de Almacenamiento (Región AWS)"]
        S3["Amazon S3 Bucket (Privado)<br>• Block Public Access: ENABLED<br>• Bucket Policy: AWS:SourceArn CloudFront"]
    end

    R53 -->|"Resolución Inmediata de IP"| CF
    ACM -.->|"Certificado Asociado a la Distribución"| CF
    CF -->|"Origin Request autenticado vía OAC"| OAC
    OAC -->|"Evaluación de Bucket Policy (Allow)"| S3
    S3 -.->|"Retorno de Objetos Estáticos"| CF
    CF -.->|"Contenido Servido con Baja Latencia"| Client
```

---

## Fase 1: Gestión de Dominio y Certificados SSL/TLS con ACM

### 1.1 Identificación de la Zona Alojada en Route 53

El proyecto parte de la configuración del dominio en **Amazon Route 53**, servicio DNS altamente escalable de AWS. Se verifica la existencia de la zona alojada pública (*Hosted Zone*) asignada al proyecto (`022660490790.realhandsonlabs.net`), sobre la cual se gestionarán los registros de validación y de enrutamiento.

![Zona alojada del dominio configurada en Amazon Route 53](imagenes/route53_dominio.png)

### 1.2 Solicitud de Certificado Wildcard en AWS Certificate Manager

Para garantizar que todo el tráfico viaje protegido bajo el protocolo HTTPS, se accedió a **AWS Certificate Manager (ACM)** para solicitar un certificado SSL/TLS de confianza pública.

* **Dominio Principal:** `022660490790.realhandsonlabs.net`
* **Subdominios (Wildcard):** `*.022660490790.realhandsonlabs.net`
* **Beneficio Técnico:** El uso de una directiva Wildcard permite reutilizar el mismo certificado digital para futuras ramas o subdominios (por ejemplo `api.`, `dev.`, `cdn.`) sin necesidad de renegociar nuevos certificados ni generar costos adicionales.

![Solicitud de certificado SSL Wildcard en AWS Certificate Manager](imagenes/certified.png)

### 1.3 Validación Automatizada por Registros DNS

Para que la entidad certificadora de AWS emita el certificado, se requiere validar la titularidad y control del dominio. Se seleccionó el método **DNS Validation**:
* La consola de ACM genera pares de nombre y valor para un registro de tipo `CNAME`.
* Al residir el dominio en la misma cuenta mediante Route 53, se ejecutó la acción integrada **"Create records in Route 53"**, la cual aprovisiona automáticamente el registro CNAME en la zona alojada con un solo clic, mitigando errores manuales de tipeo.

![Solicitud de validación DNS en espera y creación automática de registros CNAME](imagenes/wait_validate_certified.png)

### 1.4 Aprobación y Emisión del Certificado SSL

Una vez propagado el registro DNS en los servidores de nombres de Route 53, los verificadores de ACM confirmaron la autenticidad del dominio y transicionaron el estado del certificado a **Issued** (Emitido), dejándolo disponible para su uso en la distribución CDN.

![Certificado SSL/TLS emitido y validado exitosamente en estado Issued](imagenes/validate_certified.png)

### 1.5 Persistencia de Registros CNAME para Renovación Automática

Al inspeccionar la zona alojada en Route 53, se evidencia la presencia del registro `CNAME` creado por ACM.

> **Importante:** Este registro `CNAME` **nunca debe eliminarse**. AWS utiliza esta entrada permanentemente para validar el dominio y renovar el certificado SSL de forma automática y silenciosa cada 13 meses sin requerir intervención humana ni interrumpir el servicio.

![Registro CNAME de validación persistente en Route 53](imagenes/register_acm.png)

---

## Fase 2: Almacenamiento de Origen Privado en Amazon S3

### 2.1 Creación del Bucket S3 y Carga del Objeto Inicial

Se aprovisionó un bucket en **Amazon S3** destinado a almacenar los archivos estáticos de la aplicación (HTML, CSS, JS, imágenes). 

* **Configuración de Seguridad:** Se mantuvieron activas las protecciones de **Block Public Access (BPA)** en el bucket. Ningún usuario ni crawler de internet tiene permiso para consultar directamente los endpoints del S3 (`http://bucket.s3.amazonaws.com`).
* **Carga de Objetos:** Se cargó el archivo base `index.html` en la raíz del bucket para iniciar las pruebas de entrega.

![Creación del bucket S3 y carga del archivo index.html con acceso público bloqueado](imagenes/s3_index.png)

---

## Fase 3: Distribución Global y Redirección DNS con CloudFront y Route 53

### 3.1 Asociación del Dominio y Certificado SSL en CloudFront

Se procedió a crear la distribución global en **Amazon CloudFront**:
* **Alternate Domain Names (CNAMEs):** Se registró el dominio personalizado `022660490790.realhandsonlabs.net` para que CloudFront acepte solicitudes dirigidas a dicho nombre.
* **Custom SSL Certificate:** Se asoció el certificado SSL emitido por ACM en la región `us-east-1` (requisito obligatorio para distribuciones globales de CloudFront).
* **Política de Protocolo:** Se configuró la directiva *Redirect HTTP to HTTPS* para garantizar que cualquier conexión inicial no cifrada sea elevada automáticamente al puerto 443.

![Asociación de dominio personalizado y certificado ACM en CloudFront](imagenes/dns_cloudfront.png)

### 3.2 Enrutamiento DNS Apex hacia CloudFront mediante Registros Alias

En arquitecturas web, el estándar DNS (RFC 1034) prohíbe asociar un registro `CNAME` al vértice o raíz de una zona (*Zone Apex*). Para solucionar esta limitación técnica, se creó en **Route 53** un **Registro Tipo A con funcionalidad Alias**:

* El registro Alias le indica a Route 53 que reconozca internamente el recurso de CloudFront (`dxxxx.cloudfront.net`) y responda directamente a los clientes con las direcciones IP correspondientes al Edge Location más cercano.
* Esta resolución no incurre en costos adicionales de consulta DNS dentro de AWS y proporciona tiempos de respuesta ultrarrápidos.

![Creación de registro Tipo A Alias en Route 53 apuntando a la distribución de CloudFront](imagenes/route53_to_cloudfront.png)

### 3.3 Aislamiento del Origen: Política de Acceso Exclusivo para CloudFront

En la configuración del origen (*Origin Settings*) de CloudFront, se seleccionó el mecanismo recomendado por AWS: **Origin Access Control (OAC)**:

* CloudFront genera una firma criptográfica en cada petición dirigida al bucket S3.
* AWS proporciona automáticamente la plantilla de la **Bucket Policy** de S3 requerida, la cual autoriza lectura (`s3:GetObject`) **únicamente si la petición proviene del ARN de la distribución de CloudFront**.

![Configuración de Origin Access Control (OAC) y generación de política de acceso recomendada](imagenes/policy_s3.png)

### 3.4 Verificación de la Política de Recursos en Amazon S3

Se aplicó la política generada dentro de la pestaña *Permissions* del bucket S3. El archivo JSON restringe el acceso al principal del servicio `cloudfront.amazonaws.com` condicionado al ARN exacto de la distribución:

```json
{
  "Version": "2008-10-17",
  "Id": "PolicyForCloudFrontPrivateContent",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipal",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudfront.amazonaws.com"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::mi-bucket-sitio-estatico/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::022660490790:distribution/EDFDVBD632BHDF5"
        }
      }
    }
  ]
}
```

![Política de bucket S3 aplicada autorizando exclusivamente a CloudFront vía OAC](imagenes/policy_created_s3.png)

---

## Fase 4: Enrutamiento de Objetos y Páginas de Error Personalizadas

### 4.1 Configuración del Objeto Raíz por Defecto (Default Root Object)

Inicialmente, al consultar el dominio raíz (`https://022660490790.realhandsonlabs.net/`), CloudFront devolvía un error `403 Forbidden`:
* **Diagnóstico:** Cuando un cliente solicita la raíz `/`, CloudFront no asume por defecto qué archivo del bucket debe entregar a menos que se defina explícitamente.
* **Solución:** En los ajustes generales de la distribución, se configuró el campo **Default Root Object** con el valor `index.html`.

![Configuración del Default Root Object como index.html en la distribución CloudFront](imagenes/cloudfront_object_root.png)

### 4.2 Verificación de Acceso Funcional a través de la CDN

Al refrescar el navegador en el dominio principal, CloudFront consulta el objeto raíz en S3, lo almacena en su caché de borde y entrega exitosamente la página HTML con el candado de seguridad HTTPS activo.

![Visualización exitosa del sitio web estático servido mediante CloudFront y HTTPS](imagenes/web_cloudfront_succes.png)

### 4.3 Diagnóstico: Acceso Denegado (403) en Rutas Alternativas

Al realizar pruebas intentando acceder a una ruta inexistente o alternativa (por ejemplo `/dashboard` o `/subcarpeta`), CloudFront retornaba un mensaje XML de `AccessDenied`:

* **Causa Raíz:** En Amazon S3, cuando una clave de objeto (*object key*) no existe en un bucket privado con acceso público deshabilitado, S3 retorna `403 Forbidden` en lugar de `404 Not Found` para evitar que un atacante descubra si un recurso existe o no mediante enumeración.
* En aplicaciones modernas basadas en frameworks SPA (React, Vue, Angular), cualquier ruta del lado del cliente debe devolver el `index.html` para que el enrutador de JavaScript tome el control.

![Error de Acceso Denegado 403 al solicitar rutas no mapeadas en S3](imagenes/acces_deniegd_path_different.png)

### 4.4 Configuración de Páginas de Error Personalizadas (SPA Routing)

Para resolver este comportamiento y optimizar la experiencia de usuario, se configuró una regla en la sección **Custom Error Pages** de CloudFront:

* **HTTP Error Code:** `403: Forbidden`
* **Error Caching Minimum TTL:** `10` segundos.
* **Customize Error Response:** `Yes`
* **Response Page Path:** `/index.html`
* **HTTP Response Code:** `200: OK`

De esta forma, cuando un usuario ingrese a una subruta dinámica, CloudFront intercepta el 403 del almacenamiento y le responde de manera transparente con el `index.html` y un código HTTP 200, delegando la vista al frontend.

![Configuración de Custom Error Page redirigiendo errores 403 a index.html con código 200](imagenes/redirect_index.png)

### 4.5 Comprobación de Enrutamiento con Código HTTP 200

Se comprobó la efectividad de la directiva navegando hacia una ruta inexistente en el navegador: la solicitud es interceptada por CloudFront, redirigida al `index.html` y respondida exitosamente con código `200 OK`.

![Acceso a ruta alternativa respondiendo exitosamente con index.html y código HTTP 200](imagenes/redirect_200_index.png)

---

## Fase 5: Ciclo de Vida de Caché e Invalidación de Contenido

### 5.1 Actualización de Archivos en S3 y Persistencia de Caché (Cache HIT)

En Amazon S3 los objetos son inmutables: para actualizar un archivo, este debe sobrescribirse subiendo la nueva versión. Se modificó el archivo `index.html` en el entorno local (versión V2) y se cargó nuevamente al bucket S3.

Sin embargo, al recargar el navegador sobre el dominio, este continuaba mostrando la versión anterior:
* **Explicación Técnica:** CloudFront opera bajo una red de servidores de borde (*Edge Locations*). Dado que el objeto original aún se encontraba dentro del periodo de vigencia (*TTL - Time To Live*), CloudFront sirvió la copia en memoria local (*Cache HIT*) sin consultar al origen S3 (*Cache MISS*).

### 5.2 Invalidación Selectiva de Caché en CloudFront

Para forzar a los Edge Locations a purgar la copia almacenada y solicitar inmediatamente la versión actualizada al origen S3, se ejecutó una **Invalidación de Caché**:

* Se creó una orden de invalidación en la pestaña *Invalidations* de CloudFront.
* **Ruta invalidada:** `/index.html`
* **Buena Práctica:** Es recomendable invalidar únicamente las rutas específicas de los archivos modificados (`/index.html`) en lugar de usar comodines masivos (`/*`). Las invalidaciones masivas fuerzan *Cache MISS* simultáneos en todos los nodos de la CDN a nivel mundial, incrementando drásticamente el consumo de peticiones GET hacia S3 y potencialmente generando costos adicionales.

![Creación y procesamiento de una orden de invalidación de caché para /index.html](imagenes/invalidate_cache.png)

### 5.3 Verificación de Contenido Actualizado (Cache MISS / Fresh Content)

Tras completarse el proceso de invalidación en la red de CloudFront, se realizó una nueva petición desde el navegador:

1. El Edge Location verificó que el objeto `/index.html` ya no era válido en su caché.
2. CloudFront realizó una petición al bucket S3 (*Cache MISS*).
3. S3 devolvió la versión V2, CloudFront la almacenó en caché y la sirvió al cliente.
4. El navegador desplegó la nueva versión: `"Hola Ronald desde CloudFront V222!!!!"`.

![Página web reflejando la actualización del contenido tras la invalidación de caché](imagenes/web_update_s3.png)

---

## Fundamentos Técnicos y Conceptos Clave

A continuación se resumen los conceptos esenciales de arquitectura de distribución de contenido dominados en este proyecto:

### 1. Arquitectura de Edge Locations y Red Global de CloudFront
CloudFront cuenta con más de 600 puntos de presencia (*PoPs - Points of Presence*) distribuidos en todo el mundo. Cuando un usuario realiza una solicitud, la petición no viaja hasta la región física donde reside el bucket S3; es atendida por el PoP geográficamente más cercano al usuario mediante enrutamiento Anycast, reduciendo la latencia de red de cientos de milisegundos a menos de 10-20 ms.

### 2. Estados de Caché: Cache HIT vs. Cache MISS
* **Cache HIT:** El Edge Location ya posee una copia válida del objeto solicitado dentro de su ventana de TTL. Responde de inmediato al cliente con el encabezado HTTP `X-Cache: Hit from cloudfront`. La petición no toca el bucket S3, ahorrando costos y tiempo.
* **Cache MISS:** El Edge Location no tiene el archivo en memoria o su TTL ha expirado. El nodo consulta el almacenamiento en S3, obtiene el archivo, lo guarda localmente y lo envía al usuario con el encabezado `X-Cache: Miss from cloudfront`.

### 3. Origin Access Control (OAC) vs. Acceso Público en S3
* **Riesgo del Bucket Público:** Si un bucket S3 se hace público, cualquier usuario puede consultar la URL del S3 directamente, saltándose las reglas de caché, firewalls WAF y certificados de la CDN, generando costos desmedidos de transferencia de salida (*Data Transfer Out*).
* **Solución OAC:** Origin Access Control utiliza firmas SigV4 basadas en el contexto del servicio CloudFront. El bucket S3 deniega el acceso a todo el mundo y solo permite operaciones de lectura si la solicitud viene firmada criptográficamente por la distribución de CloudFront autorizada en la condición `AWS:SourceArn`.

### 4. Registros Alias de Route 53 vs. CNAME en Zone Apex
El estándar DNS internacional (RFC 1034) establece que un registro `CNAME` no puede coexistir con otros tipos de registros (como SOA o NS) en el ápice de la zona (`dominio.com`). Los registros **Alias** propios de Route 53 superan esta barrera: operan como registros tipo `A` que resuelven dinámicamente las IPs públicas de la infraestructura de CloudFront sin infringir el estándar y sin costos de consulta adicionales.

### 5. Soporte para Single Page Applications (SPA) con Custom Error Pages
En aplicaciones creadas con React, Vue, Angular o Svelte, las URLs no representan carpetas físicas en un servidor, sino estados lógicos controlados por el History API de JavaScript en el navegador. Cuando un usuario refresca la página en `https://dominio.com/perfil`, S3 busca el archivo físico `/perfil` y falla con un `403`. Redirigir el código 403 hacia `/index.html` con un código HTTP `200 OK` permite que el motor de la SPA cargue y muestre la ruta correcta sin mostrar pantallas de error.

---

## Decisiones Técnicas Relevantes

| Decisión Técnica | Justificación y Beneficio |
|---|---|
| **Bucket S3 Privado con BPA Activo** | Previene fugas de datos y asegura que nadie eluda la capa de distribución y seguridad de CloudFront. |
| **Origin Access Control (OAC)** | Reemplaza al antiguo OAI (*Origin Access Identity*), ofreciendo compatibilidad completa con algoritmos de firma SigV4 y cifrado SSE-KMS. |
| **Certificado Wildcard en ACM** | Cubre el dominio ápice y subdominios con una única entidad criptográfica, minimizando la carga operativa. |
| **Validación DNS Automatizada en Route 53** | Permite renovaciones de certificados automáticas e ininterrumpidas cada 13 meses sin requerir intervención manual. |
| **Registro Tipo A (Alias) en Route 53** | Permite mapear el dominio raíz directamente hacia la distribución CloudFront cumpliendo el estándar RFC 1034. |
| **Redirección Forzada HTTP a HTTPS** | Garantiza que ningún cliente transmita información en texto plano, cumpliendo estándares modernos de seguridad web. |
| **Default Root Object (`index.html`)** | Garantiza la entrega fluida del documento base cuando las peticiones ingresan a la raíz `/` de la URL. |
| **Custom Error Page (403 ➔ 200 `/index.html`)** | Habilita compatibilidad completa con enrutadores frontend de aplicaciones web modernas (SPA Routing). |
| **Invalidación Selectiva (`/index.html`)** | Evita purgas masivas innecesarias, preservando el porcentaje de aciertos de caché (*Cache Hit Ratio*) en el resto de los activos estáticos. |

---

## Problemas Encontrados y Lecciones Aprendidas (Troubleshooting)

### 1. Error inicial de Acceso Denegado (403) en el Dominio Raíz
* **Problema:** Tras desplegar CloudFront y asociar el S3, al consultar `https://022660490790.realhandsonlabs.net/` se recibía un error 403 Forbidden.
* **Causa:** La distribución no tenía configurado el parámetro *Default Root Object*. CloudFront solicitaba la raíz `/` directamente a S3, el cual deniega el listado de claves cuando no se especifica un archivo concreto.
* **Solución:** Se estableció `index.html` en la configuración general de CloudFront, permitiendo al balanceador solicitar el objeto específico.

### 2. Error 403 al navegar en rutas internas
* **Problema:** Al consultar una ruta no presente como archivo físico en S3 (por ejemplo `/contacto`), el navegador recibía una respuesta XML con `AccessDenied`.
* **Causa:** En buckets privados de S3, la ausencia de un objeto no retorna 404 sino 403 por seguridad.
* **Solución:** Se configuró una página de error personalizada en CloudFront interceptando errores 403, mapeando la respuesta a `/index.html` y devolviendo un código de estado `200 OK`.

### 3. Persistencia de contenido desactualizado tras actualizar el S3
* **Problema:** Tras modificar y volver a cargar el archivo `index.html` en el bucket, el sitio web seguía mostrando la versión antigua.
* **Causa:** Los nodos de borde de CloudFront mantenían el archivo original en su caché local (*Cache HIT*) debido a la vigencia del TTL.
* **Solución:** Se creó una orden de invalidación de caché para el patrón `/index.html`, forzando a CloudFront a solicitar inmediatamente la nueva versión al origen en S3 (*Cache MISS*).

---

## Posibles Mejoras y Roadmap hacia Producción

Para elevar esta arquitectura hacia un nivel 100% empresarial y preparado para entornos productivos:

1. **Automatización Integral de Infraestructura como Código (IaC) con Terraform:**  
   Codificar todos los recursos creados en este proyecto (S3, CloudFront OAC, Route 53 y ACM) en módulos HCL reproducibles y versionados.
2. **Protección Perimetral con AWS WAF:**  
   Asociar una Web Application Firewall (WAF) a la distribución de CloudFront con reglas de limitación de tasa (*Rate Limiting*), listas de reputación de IPs y mitigación de bots automatizados.
3. **Encabezados de Seguridad con CloudFront Functions:**  
   Implementar una función ligera en el borde (*CloudFront Function*) en el evento *Viewer Response* para inyectar encabezados de seguridad modernos (`Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`).
4. **Pipeline CI/CD con GitHub Actions y OIDC:**  
   Automatizar el despliegue del frontend: ante un `git push` en la rama `main`, ejecutar compilación, sincronización de archivos hacia S3 (`aws s3 sync`) e invalidación automática de caché en CloudFront sin almacenar credenciales estáticas.
5. **Políticas de Caché Optimizadas (Cache-Control Headers):**  
   Configurar encabezados `Cache-Control` diferenciados: `no-cache` para el `index.html` y TTLs largos (`max-age=31536000, immutable`) para archivos estáticos con hash de compilación (CSS, JS, imágenes).

---

## Referencias Oficiales

- [AWS Documentation — Speeding up your website with Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
- [AWS Documentation — Restricting access to an Amazon S3 origin using Origin Access Control (OAC)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [Amazon Route 53 — Choosing Between Alias and Non-Alias Records](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-choosing-alias-non-alias.html)
- [AWS Certificate Manager — DNS Validation](https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html)
- [Amazon CloudFront — Customizing Error Responses](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/custom-error-pages.html)
- [Amazon CloudFront — Invalidating Files](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html)
