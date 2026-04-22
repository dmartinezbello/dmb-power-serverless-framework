---
name: "serverless-framework"
displayName: "Serverless Framework"
description: "Guia completa para crear, configurar y desplegar servicios AWS con Serverless Framework v4. Cubre serverless.yml, serverless.ts, CLI, eventos Lambda, recursos CloudFormation e IaC."
keywords: ["serverless", "serverless-framework", "lambda", "aws-lambda", "infrastructure-as-code"]
author: "dmartinezbello"
---

# Serverless Framework

## Overview

Serverless Framework es una herramienta de Infrastructure as Code (IaC) que permite definir, desplegar y gestionar servicios AWS Lambda junto con todos los recursos de infraestructura necesarios (API Gateway, DynamoDB, S3, SQS, SNS, EventBridge, etc.) usando un archivo de configuracion declarativo (`serverless.yml` o `serverless.ts`).

Este power proporciona conocimiento completo para:
- Crear y configurar servicios desde cero usando `serverless.yml` o `serverless.ts`
- Entender todas las propiedades disponibles en la configuracion
- Usar la CLI para empaquetar, desplegar, invocar, monitorear y eliminar servicios
- Definir funciones Lambda con todos los tipos de eventos soportados
- Configurar recursos AWS adicionales via CloudFormation
- Aplicar mejores practicas de IaC con Serverless Framework

## Available Steering Files

- **serverless-yml-reference** — Referencia completa de todas las propiedades de `serverless.yml`/`serverless.ts`: root, provider, functions, events, layers, resources, package, AI agents
- **cli-reference** — Referencia completa de la CLI: package, dev, deploy, deploy function, invoke, invoke local, logs, info, remove y mas

Usa `readSteering` para acceder a cada archivo segun lo necesites.

## Onboarding

### Prerequisitos

- Node.js 18+ instalado
- Cuenta AWS con credenciales configuradas (`aws configure` o variables de entorno)
- Licencia o cuenta de Serverless Framework (v4 requiere login)

### Instalacion

```bash
# Instalar globalmente
npm install -g serverless

# Verificar instalacion
serverless --version
# o usando el alias corto
sls --version
```

### Login (requerido en v4)

```bash
serverless login
```

### Crear un nuevo servicio

```bash
# Crear desde template
serverless create --template aws-nodejs-typescript --path my-service

# O iniciar interactivamente
serverless
```

### Estructura basica de un servicio

```
my-service/
├── serverless.yml    # o serverless.ts
├── handler.ts        # codigo de las funciones
├── package.json
└── tsconfig.json     # si usas TypeScript
```

### Configuracion minima (serverless.yml)

```yaml
org: my-org
service: my-service

provider:
  name: aws
  runtime: nodejs20.x
  region: us-east-1
  stage: ${opt:stage, 'dev'}

functions:
  hello:
    handler: handler.hello
    events:
      - httpApi:
          method: GET
          path: /hello
```

### Configuracion minima (serverless.ts)

```typescript
import type { AWS } from '@serverless/typescript';

const serverlessConfiguration: AWS = {
  org: 'my-org',
  service: 'my-service',
  provider: {
    name: 'aws',
    runtime: 'nodejs20.x',
    region: 'us-east-1',
    stage: '${opt:stage, "dev"}',
  },
  functions: {
    hello: {
      handler: 'handler.hello',
      events: [
        {
          httpApi: {
            method: 'GET',
            path: '/hello',
          },
        },
      ],
    },
  },
};

module.exports = serverlessConfiguration;
```

## Flujos de trabajo comunes

### 1. Desarrollo local

```bash
# Iniciar sesion de desarrollo (hot-reload con Lambda real)
serverless dev

# O invocar una funcion localmente
serverless invoke local -f hello -d '{"key": "value"}'
```

### 2. Desplegar servicio completo

```bash
# Deploy al stage por defecto (dev)
serverless deploy

# Deploy a un stage especifico
serverless deploy --stage production --region us-east-1

# Deploy verbose (ver eventos de CloudFormation)
serverless deploy --verbose
```

### 3. Desplegar solo una funcion (rapido)

```bash
# Solo sube el codigo, sin CloudFormation
serverless deploy function -f hello
```

### 4. Ver logs

```bash
# Logs de una funcion
serverless logs -f hello

# Tail en tiempo real
serverless logs -f hello -t

# Filtrar logs
serverless logs -f hello --filter "ERROR"
```

### 5. Invocar funcion desplegada

```bash
# Invocacion simple
serverless invoke -f hello

# Con datos
serverless invoke -f hello -d '{"body": "test"}'

# Con archivo de datos
serverless invoke -f hello -p events/test.json
```

### 6. Ver informacion del servicio

```bash
serverless info
serverless info --verbose
serverless info --json
```

### 7. Eliminar servicio

```bash
serverless remove --stage dev --region us-east-1
```

## Variables y referencias

Serverless Framework soporta un sistema de variables para hacer la configuracion dinamica:

```yaml
# Variables de entorno del sistema
${env:MY_VAR}

# Opciones de CLI
${opt:stage, 'dev'}

# Auto-referencia
${self:provider.stage}
${self:service}

# Variables de Serverless
${sls:stage}

# Parametros de stage
${param:domain}

# Archivo externo
${file(./config.json):key}

# AWS account info
${aws:accountId}
${aws:region}
```

## Mejores practicas

- Usa `serverless.ts` si prefieres tipado fuerte y autocompletado
- Define parametros por stage para manejar configuracion por ambiente
- Usa `package.individually: true` para optimizar el tamano de los artefactos
- Configura `provider.iam.role.statements` con permisos minimos (least privilege)
- Usa `serverless dev` para desarrollo rapido sin redespliegues
- Separa recursos compartidos en stacks independientes usando `Outputs` y `Fn::ImportValue`
- Configura `logRetentionInDays` para evitar costos innecesarios de CloudWatch
- Usa `reservedConcurrency` para proteger funciones criticas

## Troubleshooting

### Error: "ServerlessError: AWS provider credentials not found"
**Causa:** No hay credenciales AWS configuradas
**Solucion:**
1. Ejecuta `aws configure` para configurar credenciales
2. O usa `--aws-profile` para especificar un perfil
3. O configura `AWS_ACCESS_KEY_ID` y `AWS_SECRET_ACCESS_KEY` como variables de entorno

### Error: "Stack update failed"
**Causa:** CloudFormation no pudo aplicar los cambios
**Solucion:**
1. Ejecuta `serverless deploy --verbose` para ver los eventos detallados
2. Revisa la consola de CloudFormation en AWS para ver el error especifico
3. Si el stack quedo en estado ROLLBACK_COMPLETE, eliminalo con `serverless remove` y redespliega

### Error: "Function not found"
**Causa:** La funcion no existe en el stage/region especificado
**Solucion:**
1. Verifica el nombre de la funcion con `serverless info`
2. Asegurate de estar usando el stage y region correctos

### Error: "ENOMEM" o timeout en packaging
**Causa:** El paquete es demasiado grande
**Solucion:**
1. Usa `package.patterns` para excluir archivos innecesarios
2. Activa `package.individually: true`
3. Usa `package.excludeDevDependencies: true` (default)

## Recursos adicionales

- [Documentacion oficial](https://www.serverless.com/framework/docs)
- [Referencia serverless.yml](https://www.serverless.com/framework/docs/providers/aws/guide/serverless.yml)
- [CLI Reference](https://www.serverless.com/framework/docs/providers/aws/cli-reference)
- [Ejemplos](https://www.serverless.com/examples)
- [Plugins](https://www.serverless.com/plugins)
- [GitHub](https://github.com/serverless/serverless)

---

**CLI Tool:** `serverless` (alias: `sls`)
**Instalacion:** `npm install -g serverless`
