# Taller 01 — ¿Comprar equipos, IaaS, PaaS o SaaS? Asistente legal con IA

> IFT 320 · Gestión de Servicios Cloud A · Unidad 4: Economía y migración en la nube.

## 1\. Integrantes y grupo

* **Grupo:** Good
* **Integrantes:** Tumbaco José Sebastián · Menéndez Miguel · Tierra Gonzalo
* **Fecha de entrega:** 2026-12-10

## 2\. Descripción del proyecto

La Asesoría Jurídica del GAD Valle Andino (entidad ficticia) quiere un asistente con IA para 10 abogados, con un modelo de lenguaje mediano de uso local (solo inferencia). Comparamos con precios reales y a 3 años cuatro formas de ofrecerlo: compra de equipos, IaaS, PaaS y SaaS (A: API por tokens, B: licencia por usuario). Entregamos el libro de Excel con cotizaciones, TCO, sensibilidad y matriz no monetaria, y un informe con la recomendación.

## 3\. Estructura de la carpeta

|Archivo|Contenido|
|-|-|
|`README.md`|Esta documentación.|
|`taller-opciones-cloud.xlsx`|Supuestos, cotizaciones, TCO a 3 años, sensibilidad y matriz no monetaria.|
|`informe/Good-informe-Taller1-cloud.pdf`|Informe de resultados en el formato de informe de la universidad.|
|`BITACORA.md`|Dificultad encontrada al cotizar y cómo se resolvió.|

## 4\. Opciones cotizadas

Precios sin IVA, consultados el 2026-12-10.

|Opción|Proveedor|Producto o plan|Precio sin IVA|Unidad|Enlace|Fecha de consulta|
|-|-|-|-|-|-|-|
|Compra de equipos|Tecnosmart (Ecuador)|ASUS Agent Computer: Ryzen 9 9950X, 128 GB, NVMe 4 TB, GPU R9700 32 GB incluida|7 516,26|USD (una vez)|[enlace](https://www.tecnosmart.com.ec/producto/asus-agent-computer-desarrollo-ia-ryzen-9-9950x-radeon-ai-pro-r9700-32gb/)|2026-12-10|
|Compra de equipos (UPS)|Upstore (Ecuador)|APC Easy UPS SRV3KA 3000 VA online|760,87|USD (una vez)|[enlace](https://www.upstore.com.ec/producto/ups-3000va-online-apc-srv3ka/)|2026-12-10|
|Compra de equipos (respaldo)|Tecnit (Ecuador)|NAS Synology DS223J + disco HAT5300 12 TB|1 130,41|USD (una vez)|[NAS](https://tecnit.com.ec/producto/servidor-nas-synology-ds223j-hybrid-2xbahias-max-36tb-sata-raid-1-1-7ghz-ddr4-1gb-puerto-usb3-0-gigabit/) · [disco](https://tecnit.com.ec/producto/disco-duro-synology-hat5300-12t-de-12tb-storage-nas-sata-3-5-lff-6g-7-2k/)|2026-12-10|
|IaaS|AWS|EC2 g6.8xlarge (32 vCPU, 128 GiB, 1 GPU L4), us-east-1|2,0144|USD por hora|[enlace](https://instances.vantage.sh/aws/ec2/g6.8xlarge)|2026-12-10|
|PaaS|AWS|SageMaker ml.g6.8xlarge, endpoint en tiempo real|2,518|USD por hora|[enlace](https://cloudprice.net/aws/sagemaker)|2026-12-10|
|SaaS A · por tokens|Anthropic|Claude Haiku 5.5 (API)|0,10 entrada / 0,50 salida|USD por millón|[enlace](https://anthropic.com/claude/haiku)|2026-12-10|
|SaaS B · por usuario|Microsoft|Microsoft 365 Copilot Business|21,00|USD por usuario al mes|[enlace](https://www.microsoft.com/en/copilot/pricing/business)|2026-12-10|

Disco, respaldos y transferencia de IaaS y PaaS (gp3 0,08; instantáneas 0,05; S3 0,023 USD/GB al mes; salida 0,09 USD/GB) están con enlace en la hoja «2 Cotizaciones». La garantía de 5 años no se pudo cotizar (el equipo trae 3 años): queda en 0 y se declara como limitación.

## 5\. Resultados del TCO a 3 años

|Opción|TCO 3 años con IVA (USD)|Sin marketing ni personal (USD)|Puesto|
|-|-|-|-|
|Compra de equipos|79 866,55|7 866,55|2|
|IaaS|96 112,59|24 112,59|4|
|PaaS|96 376,90|24 376,90|5|
|SaaS A · por tokens|72 266,41|266,41|1|
|SaaS B · por usuario|80 694,00|8 694,00|3|

**Opción más barata:** SaaS A · por tokens (72 266,41 USD).

## 6\. Sensibilidad

La opción ganadora en dinero (SaaS A) **no cambia** en ninguno de los cinco escenarios (base, IaaS y PaaS 24/7, doble de consultas, IaaS con compromiso de 1 año, tarifa eléctrica al doble). Pesan más los 72 000 USD comunes y, entre IaaS y PaaS, las horas encendidas: sin apagado, IaaS sube a 139 562 USD y PaaS a 150 689 USD. El compromiso de 1 año (1,3114 USD/h) encarece el IaaS a 118 316 USD porque se paga las 8 760 horas del año.

## 7\. Recomendación

Recomendamos la **compra de equipos**: 79 866,55 USD de TCO a 3 años. Cuesta 7 600,14 USD más que SaaS A (unos 2 centavos por consulta), pero mantiene los datos jurídicos en el Ecuador (sin transferencia internacional bajo la LOPDP), usa un modelo realmente local, evita la dependencia de proveedor y obtiene el mejor puntaje no monetario (4,25 de 5, frente a 3,15 de IaaS). Riesgos: un solo servidor, garantía de 5 años sin cotizar y stock por confirmar.

Informe completo: [informe/Good-informe-Taller1-cloud.pdf](informe/Good-informe-Taller1-cloud.pdf)

## 8\. Fuentes y autoevaluación

**Fuentes** (todas consultadas el 2026-12-10)

1. [Tecnosmart · ASUS Agent Computer](https://www.tecnosmart.com.ec/producto/asus-agent-computer-desarrollo-ia-ryzen-9-9950x-radeon-ai-pro-r9700-32gb/)
2. [Upstore · UPS APC SRV3KA](https://www.upstore.com.ec/producto/ups-3000va-online-apc-srv3ka/)
3. [Tecnit · NAS Synology DS223J](https://tecnit.com.ec/producto/servidor-nas-synology-ds223j-hybrid-2xbahias-max-36tb-sata-raid-1-1-7ghz-ddr4-1gb-puerto-usb3-0-gigabit/) y [disco HAT5300-12T](https://tecnit.com.ec/producto/disco-duro-synology-hat5300-12t-de-12tb-storage-nas-sata-3-5-lff-6g-7-2k/)
4. [EC2 g6.8xlarge (Vantage)](https://instances.vantage.sh/aws/ec2/g6.8xlarge) · [Holori](https://calculator.holori.com/aws/ec2/g6.8xlarge)
5. [AWS EBS](https://aws.amazon.com/ebs/pricing/) · [CloudBolt EBS](https://www.cloudbolt.io/guide-to-aws-cost-optimization/aws-ebs-pricing/)
6. [Transferencia de salida AWS](https://www.cloudzero.com/blog/aws-egress-costs) · [S3](https://www.cloudzero.com/blog/s3-pricing)
7. [SageMaker ml.g6.8xlarge (cloudprice)](https://cloudprice.net/aws/sagemaker) · [Holori](https://calculator.holori.com/aws/sagemaker/ml.g6.8xlarge)
8. [Claude Haiku 5.5](https://anthropic.com/claude/haiku)
9. [Microsoft 365 Copilot Business](https://www.microsoft.com/en/copilot/pricing/business)
10. [SLA de EC2](https://aws.amazon.com/ec2-sla/) · [SLA de SageMaker](https://aws.amazon.com/sagemaker/ai/sla/)
11. [Norma de transferencias de la SPDP (NMS Law)](https://nmslaw.com.ec/blog/2026/02/02/spdp-transferencias-comunicaciones-datos-personales-ecuador-internacionales/)
12. [AWS Local Zone de Bogotá](https://aws.amazon.com/blogs/infrastructure-sustainability/now-open-aws-local-zones-in-bogota-colombia/)

**Uso de herramientas de IA:** Claude (Anthropic) se usó para buscar y comparar precios en las páginas de los proveedores, ejecutar los cálculos del libro y redactar borradores del informe y de este README. La latencia a us-east-1 (100–150 ms) es una estimación no medida.

**Autoevaluación**

* \[x] Todas las celdas amarillas de las hojas 2, 4 y 5 están completas, con enlace y fecha de consulta.
* \[x] La hoja «3 TCO» no muestra guiones en las filas de costos y comprobé a mano un cálculo de cada opción.
* \[x] Los pesos de la hoja «5 No monetarios» suman 100 %.
* \[x] El informe responde las partes 1 a 5 y usa el formato de informe de la universidad, con su carátula.
* \[x] Este README tiene las ocho secciones y se ve bien en GitHub.
* \[ ] Hice al menos 5 commits etiquetados con el nombre de la carpeta y la pestaña Actions aparece en verde.
* \[ ] Pegué en Canvas el enlace de esta carpeta.

