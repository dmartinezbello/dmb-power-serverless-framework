# Referencia completa de la CLI de Serverless Framework

Documentacion de todos los comandos disponibles en la CLI de Serverless Framework para AWS.

> Fuente: [serverless.com/framework/docs/providers/aws/cli-reference](https://www.serverless.com/framework/docs/providers/aws/cli-reference)
> Content was rephrased for compliance with licensing restrictions.

---

## Opciones globales

Estas opciones estan disponibles en la mayoria de los comandos:

| Opcion          | Alias | Descripcion                          |
| --------------- | ----- | ------------------------------------ |
| `--stage`       | `-s`  | Stage del servicio                   |
| `--region`      | `-r`  | Region AWS                           |
| `--aws-profile` | —     | Perfil AWS a usar                    |
| `--config`      | `-c`  | Archivo de configuracion custom      |
| `--verbose`     | —     | Mostrar eventos detallados del stack |

---

## sls package

Empaqueta la infraestructura en el directorio `.serverless` sin desplegar.

```bash
serverless package
```

**Opciones:**
- `--stage` / `-s` — Stage del servicio
- `--region` / `-r` — Region AWS
- `--aws-profile` — Perfil AWS
- `--package` / `-p` — Ruta custom para el directorio de empaquetado

**Ejemplos:**

```bash
# Empaquetado basico (stage dev, region us-east-1)
serverless package

# Empaquetado con stage y region
serverless package --stage production --region eu-central-1

# Empaquetado a ruta custom
serverless package --package /path/to/package/directory
```

---

## sls dev

Activa una sesion de desarrollo que conecta tus funciones Lambda remotas con tu maquina local. Permite ejecutar, desarrollar y probar funciones localmente mientras son invocadas en tiempo real en AWS Lambda.

```bash
serverless dev
```

**Opciones:**
- `--stage` / `-s` — Stage para la sesion de desarrollo
- `--region` / `-r` — Region AWS
- `--aws-profile` — Perfil AWS
- `--on-exit=remove` — Prompt para eliminar el stack al salir con Ctrl+C

**Runtimes soportados:** Node.js (JS y TS). Python, Go, Ruby y Java proximamente.

**Como funciona:**
- Establece una conexion WebSocket via AWS IoT Core entre Lambda y tu maquina local
- Despliega el servicio con un shim que redirige eventos a tu maquina
- Replica el entorno Lambda localmente (variables de entorno, permisos IAM, contexto)
- Los logs se muestran directamente en tu terminal

**Ejemplos:**

```bash
# Sesion de desarrollo en stage dev
serverless dev

# Sesion en region especifica
serverless dev --stage dev --region us-east-2

# Stage personal
serverless dev --stage austen

# Stage local dedicado (recomendado para no modificar infra cada vez)
serverless dev --stage local
```

**Troubleshooting:**
- **TypeScript no funciona:** Asegurate de tener un `tsconfig.json` valido. Serverless usa `ts-node` internamente.
- **Funciones en VPC:** `dev` no funciona out-of-the-box con Lambda en VPC. Necesitas configurar conectividad con AWS IoT Core o remover temporalmente la VPC.

---

## sls deploy

Despliega el servicio completo via CloudFormation. Usar cuando hay cambios en la infraestructura (`serverless.yml`).

```bash
serverless deploy
```

**Opciones:**
- `--config` / `-c` — Archivo de configuracion custom
- `--stage` / `-s` — Stage destino
- `--region` / `-r` — Region AWS
- `--aws-profile` — Perfil AWS
- `--package` / `-p` — Ruta a directorio pre-empaquetado (salta empaquetado)
- `--verbose` — Muestra todos los eventos del stack
- `--force` — Fuerza el despliegue
- `--function` / `-f` — Atajo para `deploy function`
- `--conceal` — Oculta secretos en la salida
- `--aws-s3-accelerate` — Habilita S3 Transfer Acceleration
- `--enable-legacy-deployment-bucket` — Usa bucket de deployment legacy v3

**Ejemplos:**

```bash
# Deploy basico (stage dev, region us-east-1)
serverless deploy

# Deploy a produccion
serverless deploy --stage production --region eu-central-1

# Deploy desde directorio pre-empaquetado
serverless deploy --package /path/to/package/directory

# Deploy verbose
serverless deploy --verbose
```

**Variable de entorno:**
- `SLS_AWS_MONITORING_FREQUENCY` — Frecuencia de monitoreo del deploy en ms (default: 5000)

---

## sls deploy function

Despliega una funcion individual sin CloudFormation. Solo intercambia el zip en S3. Mucho mas rapido que `deploy` completo.

```bash
serverless deploy function -f functionName
```

**Opciones:**
- `--function` / `-f` — Nombre de la funcion (requerido)
- `--stage` / `-s` — Stage destino
- `--region` / `-r` — Region AWS
- `--aws-profile` — Perfil AWS
- `--update-config` / `-u` — Solo actualiza configuracion Lambda (handler, timeout, memorySize)

**Nota:** Deja la funcion en un estado inconsistente con el stack de CloudFormation. Usar para ciclos de desarrollo rapido, no para produccion.

**Ejemplos:**

```bash
# Deploy de funcion
serverless deploy function --function helloWorld

# Deploy con stage y region
serverless deploy function --function helloWorld --stage dev --region us-east-1

# Solo cambios de configuracion
serverless deploy function --function helloWorld --update-config
```

---

## sls invoke

Invoca una funcion desplegada. Permite enviar datos de evento, leer logs y ver informacion de la invocacion.

```bash
serverless invoke --function functionName
```

**Opciones:**
- `--function` / `-f` — Nombre de la funcion (requerido)
- `--stage` / `-s` — Stage
- `--region` / `-r` — Region
- `--aws-profile` — Perfil AWS
- `--qualifier` / `-q` — Version o alias (default: $LATEST)
- `--data` / `-d` — Datos string como evento
- `--raw` — Pasar datos como string crudo (sin parsear JSON)
- `--path` / `-p` — Ruta a archivo JSON con datos de evento
- `--contextPath` — Ruta a archivo JSON con contexto
- `--context` — Datos string como contexto
- `--type` / `-t` — Tipo de invocacion: `RequestResponse`, `Event`, `DryRun` (default: RequestResponse)
- `--log` / `-l` — Mostrar logs de la invocacion (default: false)
- `--tenant-id` — Tenant ID para la invocacion
- `--durable-execution-name` — Nombre unico para ejecucion durable (idempotencia)

**Ejemplos:**

```bash
# Invocacion simple
serverless invoke -f hello --stage dev --region us-east-1

# Con datos inline
serverless invoke -f hello -d '{"key": "value"}'

# Con archivo de datos
serverless invoke -f hello -p lib/data.json

# Con logs
serverless invoke -f hello --log

# Con contexto custom
serverless invoke -f hello --context '{"custom": "context"}'

# Desde stdin
node dataGenerator.js | serverless invoke -f hello

# Durable function con idempotencia
serverless invoke -f myDurableFunction --durable-execution-name my-execution-1
```

---

## sls invoke local

Invoca una funcion localmente para testing. Simula el contexto Lambda con datos mock.

```bash
serverless invoke local --function functionName
```

**Opciones:**
- `--function` / `-f` — Nombre de la funcion (requerido)
- `--path` / `-p` — Ruta a archivo JSON con evento
- `--data` / `-d` — Datos string como evento
- `--raw` — Pasar datos como string crudo
- `--contextPath` / `-x` — Ruta a archivo JSON con contexto
- `--context` / `-c` — Datos string como contexto

**Runtimes soportados:** Node.js, Python, Java, Ruby.

**Nota sobre permisos:** Al invocar localmente, la funcion usa las credenciales de tu maquina (perfil AWS default o configurado), no el rol IAM de Lambda. Los permisos pueden diferir.

**Ejemplos:**

```bash
# Invocacion local basica
serverless invoke local -f hello

# Con datos
serverless invoke local -f hello -d '{"key": "value"}'

# Con archivo de datos
serverless invoke local -f hello -p events/test.json

# Con contexto
serverless invoke local -f hello --context '{"custom": "ctx"}'
```

---

## sls logs

Muestra los logs de una funcion Lambda o un agente AI desde CloudWatch.

```bash
# Logs de funcion
serverless logs -f hello

# Logs de agente
serverless logs -a myAgent
```

**Opciones:**
- `--function` / `-f` — Funcion (requerido si no se usa --agent)
- `--agent` / `-a` — Nombre del agente (requerido si no se usa --function)
- `--stage` / `-s` — Stage
- `--region` / `-r` — Region
- `--aws-profile` — Perfil AWS
- `--startTime` — Tiempo de inicio para buscar logs
- `--filter` — Filtro de texto para los logs
- `--tail` / `-t` — Seguir logs en tiempo real
- `--interval` / `-i` — Intervalo de polling en ms (default: 1000)

**Formatos de startTime:**

```
30m                   # hace 30 minutos
2h                    # hace 2 horas
3d                    # hace 3 dias
2013-02-08            # fecha calendario
2013-02-08T09         # fecha y hora
```

**Ejemplos:**

```bash
# Logs de los ultimos 10 minutos
serverless logs -f hello

# Logs de las ultimas 5 horas
serverless logs -f hello --startTime 5h

# Tail en tiempo real
serverless logs -f hello -t

# Filtrar por texto
serverless logs -f hello --filter "ERROR"

# Logs de agente
serverless logs -a myAgent --startTime 1h
serverless logs -a myAgent -t
```

---

## sls info

Muestra informacion del servicio desplegado: endpoints, funciones, API keys, etc.

```bash
serverless info
```

**Opciones:**
- `--stage` / `-s` — Stage
- `--region` / `-r` — Region
- `--aws-profile` — Perfil AWS
- `--json` — Salida en formato JSON
- `--verbose` — Incluir Stack Outputs

**Ejemplos:**

```bash
# Info basica
serverless info

# Info verbose con Stack Outputs
serverless info --verbose

# Info en JSON (util para scripts)
serverless info --json
```

**Salida tipica:**

```
Service Information
service: my-serverless-service
stage: dev
region: us-east-1
api keys:
  myKey: some123valid456api789key
endpoints:
  GET - https://xxx.execute-api.us-east-1.amazonaws.com/dev/users
functions:
  my-serverless-service-dev-hello
```

---

## sls remove

Elimina el servicio desplegado (stack de CloudFormation completo).

```bash
serverless remove
```

**Opciones:**
- `--stage` / `-s` — Stage
- `--region` / `-r` — Region
- `--aws-profile` — Perfil AWS
- `--verbose` — Mostrar eventos del stack

**Ejemplos:**

```bash
# Eliminar servicio del stage dev
serverless remove --stage dev --region us-east-1
```

**Advertencia:** Este comando elimina TODOS los recursos del stack de CloudFormation, incluyendo tablas DynamoDB, buckets S3 (si estan vacios), etc. Usar con precaucion en produccion.

---

## sls login

Autentica con Serverless Framework Dashboard (requerido en v4).

```bash
serverless login
```

---

## Otros comandos utiles

### sls print

Imprime la configuracion resuelta (con todas las variables expandidas).

```bash
serverless print
serverless print --stage production
```

### sls rollback

Revierte a un deployment anterior.

```bash
serverless rollback --timestamp 2024-01-15T10:00:00
```

### sls rollback function

Revierte una funcion individual a una version anterior.

```bash
serverless rollback function -f hello --function-version 3
```

### sls metrics

Muestra metricas de una funcion.

```bash
serverless metrics -f hello --startTime 2h
```

### sls plugin install

Instala un plugin de Serverless Framework.

```bash
serverless plugin install -n serverless-offline
```

### sls plugin uninstall

Desinstala un plugin.

```bash
serverless plugin uninstall -n serverless-offline
```

---

## Resumen rapido de comandos

| Comando                    | Descripcion                 | Uso tipico        |
| -------------------------- | --------------------------- | ----------------- |
| `sls package`              | Empaqueta sin desplegar     | CI/CD, validacion |
| `sls dev`                  | Sesion de desarrollo local  | Desarrollo diario |
| `sls deploy`               | Despliega servicio completo | Cambios de infra  |
| `sls deploy function -f X` | Despliega solo una funcion  | Cambios de codigo |
| `sls invoke -f X`          | Invoca funcion remota       | Testing           |
| `sls invoke local -f X`    | Invoca funcion local        | Testing local     |
| `sls logs -f X`            | Ver logs de funcion         | Debugging         |
| `sls info`                 | Info del servicio           | Verificacion      |
| `sls remove`               | Elimina servicio            | Cleanup           |
| `sls print`                | Imprime config resuelta     | Debugging config  |
| `sls rollback`             | Revierte deployment         | Rollback          |
| `sls metrics -f X`         | Metricas de funcion         | Monitoreo         |
| `sls login`                | Autenticacion Dashboard     | Setup inicial     |
