# 5. Escenarios de Calidad

## Escenario 1: Desempeño
- **Fuente:** Ciudadano
- **Estímulo:** El ciudadano consulta el estado de su trámite en horario de alta demanda como por ejemplo en el primer días de pagos de impuestos.
- **Artefacto:** Plataforma digital de atención ciudadana.
- **Ambiente:** Carga máxima de usuarios concurrentes.
- **Respuesta:** El sistema debe mostrar el estado del trámite.
- **Medida de la respuesta:** El resultado debe entregarse en **menos de 2 segundos**.

## Escenario 2: Seguridad
- **Fuente:** Usuario no autorizado. Es decir, intento de acceso indebido.
- **Estímulo:** Intento de acceder a datos de trámites de otro ciudadano.
- **Artefacto:** Módulo de autenticación y gestión de datos.
- **Ambiente:** Intento de intrusión en condiciones normales de operación.
- **Respuesta:** El sistema bloquea el acceso y registra el intento en los logs de seguridad.
- **Medida de la respuesta:** Acceso denegado en el 100% de los casos no autorizados y log registrado en tiempo real.

## Escenario 3: Usabilidad
- **Fuente:** Ciudadano con poca experiencia tecnológica.
- **Estímulo:** Intenta registrar una nueva solicitud desde un dispositivo móvil.
- **Artefacto:** Interfaz gráfica de la aplicación.
- **Ambiente:** Uso en entorno real desde smartphone con conexión estándar.
- **Respuesta:** El usuario puede completar el registro de su solicitud sin errores.
- **Medida de la respuesta:** La tarea debe completarse en **menos de 3 pasos** y en un tiempo máximo de **3 minutos**.