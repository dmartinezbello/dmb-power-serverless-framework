# Referencia completa de serverless.yml / serverless.ts

Esta guia documenta todas las propiedades disponibles en `serverless.yml` cuando el provider es AWS. Toda esta configuracion aplica tambien a `serverless.ts` usando la interfaz `AWS` de `@serverless/typescript`.

> Fuente: [serverless.com/framework/docs/providers/aws/guide/serverless.yml](https://www.serverless.com/framework/docs/providers/aws/guide/serverless.yml)
> Content was rephrased for compliance with licensing restrictions.

---

## Propiedades raiz

```yaml
# Organizacion (vinculada a tu cuenta o license key)
org: my-org

# App (activa features del Dashboard: deployments, outputs, secrets, metrics)
app: my-app

# Nombre del servicio
service: my-service
```

### Stages y parametros

```yaml
stages:
  prod:
    observability: true
    params:
      stripe_api_key: ${env:PROD_STRIPE_API_KEY}
  default:
    observability: false
    params:
      stripe_api_key: ${env:DEV_STRIPE_API_KEY}

# Parametros por stage (forma alternativa)
params:
  default:
    domain: ${sls:stage}.myapi.com
  prod:
    domain: myapi.com

# Uso: ${param:domain}
```

---

## Provider

### Configuracion general

```yaml
provider:
  name: aws
  stage: dev                    # Stage por defecto (default: dev)
  region: us-east-1             # Region por defecto (default: us-east-1)
  profile: production           # Perfil AWS local
  stackName: custom-stack-name  # Nombre custom del stack CF
  tags:                         # Tags para APIs y funciones
    foo: bar
  stackTags:                    # Tags para el stack CF
    key: value
  deploymentMethod: direct      # 'changesets' o 'direct' (default: direct)
  notificationArns:             # SNS topics para eventos del stack
    - 'arn:aws:sns:us-east-1:XXXXXX:mytopic'
  stackParameters:              # Parametros de CloudFormation
    - ParameterKey: 'Keyname'
      ParameterValue: 'Value'
  disableRollback: true         # Deshabilitar rollback en fallo (no-prod)
  resolver: aws-account-1       # Resolver de credenciales AWS
  rollbackConfiguration:        # Configuracion de rollback
    MonitoringTimeInMinutes: 20
    RollbackTriggers:
      - Arn: arn:aws:cloudwatch:us-east-1:000000000000:alarm:health
        Type: AWS::CloudWatch::Alarm
  tracing:                      # AWS X-Ray
    apiGateway: true
    lambda: true
```

### Custom domain

```yaml
provider:
  # Formato simple
  domain: api.example.com

  # Formato objeto
  domain:
    name: api.example.com
    basePath: v1
    apiType: http               # http | rest | websocket
    endpointType: regional      # regional | edge
    certificateArn: arn:aws:acm:...
    certificateName: my-certificate
    createRoute53Record: true
    createRoute53IPv6Record: true
    hostedZoneId: Z1PA6795UKMFR9
    hostedZonePrivate: false
    route53Profile: production
    route53Region: us-east-1
    securityPolicy: TLS_1_2
    accessMode: strict
    tlsTruststoreUri: s3://bucket-name/truststore.pem
    enabled: true

  # Multiples dominios
  domains:
    - name: api.example.com
      apiType: http
      basePath: v1
    - name: websocket.example.com
      apiType: websocket
```

### Configuracion general de Lambda

```yaml
provider:
  runtime: nodejs20.x
  runtimeManagement: auto       # auto | onFunctionUpdate
  memorySize: 512               # MB (default: 1024)
  timeout: 10                   # segundos (default: 6, max API GW: 30)
  environment:                  # Variables de entorno globales
    APP_ENV_VARIABLE: FOOBAR
  logRetentionInDays: 14        # Retencion de logs CloudWatch
  logDataProtectionPolicy:      # Politica de proteccion de datos
    Name: data-protection-policy
  kmsKeyArn: arn:aws:kms:...    # KMS para encriptacion
  lambdaHashingVersion: 20201221
  versionFunctions: false       # Versionado de funciones (default: true)
  architecture: x86_64          # x86_64 | arm64
```

### Deployment bucket

```yaml
provider:
  deploymentPrefix: serverless  # Prefijo S3 (default: serverless)
  deploymentBucket:
    name: com.serverless.${self:provider.region}.deploys
    maxPreviousDeploymentArtifacts: 10
    blockPublicAccess: true
    skipPolicySetup: true
    versioning: true
    serverSideEncryption: AES256
    sseKMSKeyId: arn:aws:kms:...
    tags:
      key1: value1
  enableLegacyDeploymentBucket: true  # Comportamiento v3
```

### API Gateway v2 (HTTP API)

```yaml
provider:
  httpApi:
    id: xxxx                        # Adjuntar a HTTP API existente
    name: dev-my-service
    payload: '2.0'                  # '1.0' o '2.0' (default: '2.0')
    disableDefaultEndpoint: true
    metrics: true
    cors: true
    authorizers:
      someJwtAuthorizer:
        identitySource: $request.header.Authorization
        issuerUrl: https://cognito-idp.us-east-1.amazonaws.com/us-east-1_xxxxx
        audience:
          - xxxx
      someCustomLambdaAuthorizer:
        type: request
        functionName: authorizerFunc  # o functionArn
        name: customAuthorizerName
        resultTtlInSeconds: 300
        enableSimpleResponses: true
        payloadVersion: '2.0'
        identitySource:
          - $request.header.Auth
        managedExternally: true
```

### API Gateway v1 (REST API)

```yaml
provider:
  apiName: custom-api-name
  endpointType: REGIONAL            # REGIONAL | EDGE
  websocketsApiName: custom-ws-name
  websocketsApiRouteSelectionExpression: $request.body.route
  apiGateway:
    restApiId: xxxx                 # Adjuntar a REST API existente
    restApiRootResourceId: xxxx
    restApiResources:
      '/users': xxxx
    websocketApiId: xxxx
    disableDefaultEndpoint: true
    apiKeySourceType: HEADER
    apiKeys:
      - name: myFirstKey
        value: myFirstKeyValue
        description: myFirstKeyDescription
        enabled: false
    minimumCompressionSize: 1024
    binaryMediaTypes:
      - '*/*'
    metrics: false
    resourcePolicy:
      - Effect: Allow
        Principal: '*'
        Action: execute-api:Invoke
        Resource:
          - execute-api:/*/*/*
    usagePlan:
      quota:
        limit: 5000
        offset: 2
        period: MONTH
      throttle:
        burstLimit: 200
        rateLimit: 100
    request:
      schemas:
        global-model:
          schema: ${file(schema.json)}
          name: GlobalModel
```

### ALB (Application Load Balancer)

```yaml
provider:
  alb:
    targetGroupPrefix: xxxx
    authorizers:
      myFirstAuth:
        type: 'cognito'
        userPoolArn: 'arn:aws:cognito-idp:...'
        userPoolClientId: '1h57kf...'
        userPoolDomain: your-test-domain
        onUnauthenticatedRequest: deny  # deny | allow | authenticate
        scope: 'first_name age'
        sessionTimeout: 7000
      mySecondAuth:
        type: oidc
        authorizationEndpoint: 'https://example.com'
        clientId: i-am-client
        clientSecret: i-am-secret
        issuer: 'https://www.example.com'
        tokenEndpoint: 'http://somewhere.org'
        userInfoEndpoint: 'https://another-example.com'
```

### ECR (Docker images)

```yaml
provider:
  ecr:
    scanOnPush: true
    images:
      baseimage:
        uri: 000000000000.dkr.ecr.us-east-1.amazonaws.com/test-image@sha256:...
      anotherimage:
        path: ./image/
        file: Dockerfile.dev
        buildArgs:
          STAGE: ${sls:stage}
        cacheFrom:
          - my-image:latest
```

### IAM

```yaml
provider:
  iam:
    # Usar rol existente
    role: arn:aws:iam::XXXXXX:role/role

    # O configurar el rol creado por Serverless
    role:
      statements:
        - Effect: Allow
          Action:
            - 's3:ListBucket'
          Resource:
            Fn::Join:
              - ''
              - - 'arn:aws:s3:::'
                - Ref: ServerlessDeploymentBucket
      name: your-custom-name-role
      path: /your-custom-path/
      managedPolicies:
        - arn:aws:iam:*****:policy/some-managed-policy
      permissionsBoundary: arn:aws:iam::XXXXXX:policy/policy
      tags:
        key: value
    deploymentRole: arn:aws:iam::XXXXXX:role/role

  stackPolicy:
    - Effect: Allow
      Principal: '*'
      Action: 'Update:*'
      Resource: '*'
```

### VPC

```yaml
provider:
  vpc:
    ipv6AllowedForDualStack: true
    securityGroupIds:
      - securityGroupId1
    subnetIds:
      - subnetId1
```

### Logs

```yaml
provider:
  logs:
    lambda:
      logFormat: JSON           # JSON | Text (default: Text)
      applicationLogLevel: ERROR
      systemLogLevel: INFO
      logGroup: /aws/lambda/global-log-group

    httpApi:
      format: '{ "requestId":"$context.requestId" }'

    restApi:
      accessLogging: true
      format: 'requestId: $context.requestId'
      executionLogging: true
      level: INFO               # INFO | ERROR
      fullExecutionData: true
      role: arn:aws:iam::123456:role

    websocket:
      accessLogging: true
      executionLogging: true
      level: INFO

    frameworkLambda: false
```

### S3 buckets

```yaml
provider:
  s3:
    bucketOne:
      name: my-custom-bucket-name
      versioningConfiguration:
        Status: Enabled
```

### Capacity Providers (Managed Instances)

```yaml
provider:
  capacityProviders:
    myCapacityProvider:
      scaling:
        maxVCpuCount: 16
        mode: auto
        policies:
          - predefinedMetricType: LambdaCapacityProviderAverageCPUUtilization
            targetValue: 70
      instanceRequirements:
        allowedInstanceTypes:
          - c7g.large
        architectures:
          - arm64
      permissions:
        operatorRole: arn:aws:iam::123456789012:role/MyOperatorRole
      vpc:
        securityGroupIds:
          - sg-12345678
        subnetIds:
          - subnet-12345678
```

### CloudFront

```yaml
provider:
  cloudFront:
    cachePolicies:
      myCachePolicy1:
        DefaultTTL: 60
        MinTTL: 30
        MaxTTL: 3600
        ParametersInCacheKeyAndForwardedToOrigin:
          CookiesConfig:
            CookieBehavior: whitelist
            Cookies:
              - my-public-cookie
          EnableAcceptEncodingBrotli: true
          EnableAcceptEncodingGzip: true
          HeadersConfig:
            HeaderBehavior: whitelist
            Headers:
              - authorization
          QueryStringsConfig:
            QueryStringBehavior: allExcept
            QueryStrings:
              - not-cached-query-string
```

---

## Package

```yaml
package:
  patterns:
    - src/**
    - handler.js
    - '!.git/**'
    - '!.travis.yml'
  individually: true            # Empaquetar cada funcion por separado
  artifact: path/to/my-artifact.zip
  excludeDevDependencies: false  # default: true
```

---

## Functions

```yaml
functions:
  hello:
    handler: users.create       # No usar con 'image'
    image: baseimage            # No usar con 'handler'
    runtime: nodejs20.x
    runtimeManagement:
      mode: manual
      arn: <aws runtime arn>
    memorySize: 512
    timeout: 10
    environment:
      APP_ENV_VARIABLE: FOOBAR
    ephemeralStorageSize: 512   # MB (default: 512)
    name: ${sls:stage}-lambdaName
    description: My function
    architecture: x86_64
    reservedConcurrency: 5
    provisionedConcurrency:
      alias: active
      executions: 3
    role: arn:aws:iam::XXXXXX:role/role
    # O IAM por funcion
    iam:
      inheritStatements: true
      role:
        statements:
          - Effect: Allow
            Action:
              - dynamodb:GetItem
            Resource: arn:aws:dynamodb:${aws:region}:${aws:accountId}:table/Users
        managedPolicies:
          - arn:aws:iam::aws:policy/ReadOnlyAccess
        permissionsBoundary: arn:aws:iam::123456789012:policy/boundary
        name: ${sls:stage}-helloRole
        tags:
          key: value
    onError: arn:aws:sns:us-east-1:XXXXXX:sns-topic  # Dead letter
    kmsKeyArn: arn:aws:kms:...
    snapStart: true             # Solo Java
    disableLogs: false
    logRetentionInDays: 14
    logs:
      logFormat: JSON
      applicationLogLevel: ERROR
      systemLogLevel: INFO
      logGroup: /aws/lambda/global-log-group
    tenancy:
      mode: per_tenant
    tags:
      foo: bar
    vpc:
      securityGroupIds:
        - securityGroupId1
      subnetIds:
        - subnetId1
    url:                        # Lambda Function URL
      authorizer: 'aws_iam'
      cors:
        allowedOrigins:
          - '*'
        allowedHeaders:
          - Authorization
        allowedMethods:
          - GET
        allowCredentials: true
        maxAge: 3600
    package:
      patterns:
        - src/**
      artifact: path/to/my-artifact.zip
      individually: true
    layers:
      - arn:aws:lambda:region:XXXXXX:layer:LayerName:Y
    tracing: Active             # Active | PassThrough
    condition: SomeCondition    # CF condition
    dependsOn:
      - MyThing
    destinations:
      onSuccess: functionName
      onFailure: arn:xxx:target
    fileSystemConfig:           # EFS o S3 Files
      arn: arn:aws:elasticfilesystem:...
      localMountPath: /mnt/example
    maximumRetryAttempts: 1     # 0-2 (default: 2)
    maximumEventAge: 7200       # 60-21600 segundos
```

### Capacity Provider por funcion

```yaml
functions:
  hello:
    capacityProvider:
      name: myCapacityProvider
      maxConcurrency: 100
      memoryPerVCpu: 4          # 2, 4, o 8 GiB
      scaling:
        min: 1
        max: 10
```

### Durable Functions

```yaml
functions:
  hello:
    durableConfig:
      executionTimeout: 3600          # 1 - 31622400 segundos
      retentionPeriodInDays: 14       # 1 - 90 (default: 14)
```

---

## Eventos Lambda

### HTTP API (API Gateway v2)

```yaml
events:
  - httpApi:
      method: GET
      path: /some-get-path/{param}
      authorizer:
        name: someJwtAuthorizer
        scopes:
          - user.id
          - user.email
```

### REST API (API Gateway v1)

```yaml
events:
  - http:
      path: users/create
      method: get
      cors: true
      private: true
      authorizer:
        name: authorizerFunc
        arn: xxx:xxx:Lambda-Name
        resultTtlInSeconds: 0
        identitySource: method.request.header.Authorization
        type: token
      request:
        uri: http://url/{paramName}
        parameters:
          paths:
            paramName: true
          headers:
            headerName: true
          querystrings:
            paramName: true
        schemas:
          application/json: ${file(create_request.json)}
      response:
        transferMode: STREAM    # BUFFERED | STREAM
```

### WebSocket

```yaml
events:
  - websocket:
      route: $connect
      routeResponseSelectionExpression: $default
      authorizer:
        name: auth
        identitySource:
          - 'route.request.header.Auth'
```

### S3

```yaml
events:
  - s3:
      bucket: photos
      event: s3:ObjectCreated:*
      rules:
        - prefix: uploads/
        - suffix: .jpg
      existing: true
      forceDeploy: true
```

### Schedule

```yaml
events:
  - schedule:
      name: my scheduled event
      description: descripcion del evento
      rate: rate(10 minutes)    # o cron()
      enabled: false
      input:
        key1: value1
```

### SNS

```yaml
events:
  - sns:
      topicName: aggregate
      displayName: Data aggregation pipeline
      filterPolicy:
        pet:
          - dog
          - cat
      filterPolicyScope: MessageAttributes
      redrivePolicy:
        deadLetterTargetArn: arn:aws:sqs:...
```

### SQS

```yaml
events:
  - sqs:
      arn: arn:aws:sqs:region:XXXXXX:myQueue
      batchSize: 10
      maximumBatchingWindow: 10
      enabled: false
      functionResponseType: ReportBatchItemFailures
      filterPatterns:
        - a: [1, 2]
```

### Streams (Kinesis/DynamoDB)

```yaml
events:
  - stream:
      arn: arn:aws:kinesis:region:XXXXXX:stream/foo
      batchSize: 100
      maximumRecordAgeInSeconds: 120
      startingPosition: LATEST
      enabled: false
      functionResponseType: ReportBatchItemFailures
```

### MSK (Managed Streaming for Kafka)

```yaml
events:
  - msk:
      arn: arn:aws:kafka:us-east-1:111111111:cluster/ClusterName/...
      topic: kafkaTopic
      batchSize: 100
      maximumBatchingWindow: 30
      startingPosition: LATEST
      saslScram512: arn:aws:secretsmanager:...
      consumerGroupId: MyConsumerGroupId
```

### Self-managed Kafka

```yaml
events:
  - kafka:
      accessConfigurations: {}
      bootstrapServers:
        - abc3.xyz.com:9092
      topic: MySelfManagedKafkaTopic
      batchSize: 100
      startingPosition: LATEST
      consumerGroupId: MyConsumerGroupId
```

### ActiveMQ

```yaml
events:
  - activemq:
      arn: arn:aws:mq:us-east-1:0000:broker:ExampleMQBroker:b-xxx
      queue: queue-name
      basicAuthArn: arn:aws:secretsmanager:...
      batchSize: 100
```

### RabbitMQ

```yaml
events:
  - rabbitmq:
      arn: arn:aws:mq:us-east-1:0000:broker:ExampleMQBroker:b-xxx
      queue: queue-name
      virtualHost: virtual-host
      basicAuthArn: arn:aws:secretsmanager:...
      batchSize: 100
```

### EventBridge

```yaml
events:
  # Default event bus
  - eventBridge:
      schedule: rate(10 minutes)

  # Custom event bus
  - eventBridge:
      eventBus: custom-saas-events
      pattern:
        source:
          - saas.external

  # Event bus existente
  - eventBridge:
      eventBus: arn:aws:events:us-east-1:12345:event-bus/custom-private-events
      pattern:
        source:
          - custom.private
      inputTransformer:
        inputPathsMap:
          eventTime: '$.time'
        inputTemplate: '{"time": <eventTime>, "key1": "value1"}'
      retryPolicy:
        maximumEventAge: 3600
        maximumRetryAttempts: 3
      deadLetterQueueArn: !GetAtt QueueName.Arn
```

### CloudWatch Events y Logs

```yaml
events:
  - cloudwatchEvent:
      event:
        source:
          - 'aws.ec2'
        detail-type:
          - 'EC2 Instance State-change Notification'
        detail:
          state:
            - pending

  - cloudwatchLog:
      logGroup: '/aws/lambda/hello'
      filter: '{$.userIdentity.type = Root}'
```

### Cognito User Pool

```yaml
events:
  - cognitoUserPool:
      pool: MyUserPool
      trigger: PreSignUp
      existing: true
      forceDeploy: true
```

### ALB

```yaml
events:
  - alb:
      listenerArn: arn:aws:elasticloadbalancing:...
      priority: 1
      targetGroupName: helloTargetGroup
      conditions:
        host: example.com
        path: /hello
      healthCheck:
        path: /
        intervalSeconds: 35
```

### CloudFront (Lambda@Edge)

```yaml
events:
  - cloudFront:
      eventType: viewer-response
      includeBody: true
      pathPattern: /docs*
      cachePolicy:
        name: myCachePolicy1
      origin:
        DomainName: serverless.com
        OriginPath: /framework
        CustomOriginConfig:
          OriginProtocolPolicy: match-viewer
```

### IoT

```yaml
events:
  - iot:
      name: myIoTEvent
      sql: "SELECT * FROM 'some_topic'"
      sqlVersion: beta
      enabled: false
```

### Alexa

```yaml
events:
  - alexaSkill:
      appId: amzn1.ask.skill.xx-xx-xx-xx
      enabled: false
  - alexaSmartHome:
      appId: amzn1.ask.skill.xx-xx-xx-xx
```

---

## Layers

```yaml
layers:
  hello:
    path: layer-dir
    name: ${sls:stage}-layerName
    description: Descripcion del layer
    compatibleRuntimes:
      - python3.11
    compatibleArchitectures:
      - x86_64
      - arm64
    licenseInfo: GPLv3
    allowedAccounts:
      - '*'
    retain: false
```

---

## AI Agents (Bedrock AgentCore)

```yaml
ai:
  agents:
    myAgent:
      description: My AI agent
      handler: agent.py
      runtime: python3.13
      protocol: http            # http | mcp | a2a
      environment:
        MODEL_ID: anthropic.claude-3-5-sonnet-20241022-v2:0
      memory: sharedMemory      # referencia a ai.memory
      gateway: myGateway        # referencia a ai.gateways
      network:
        mode: public            # public | vpc
      authorizer: none          # none | custom_jwt
      lifecycle:
        idleRuntimeSessionTimeout: 300
        maxLifetime: 3600

  tools:
    myLambdaTool:
      function: myFunction
      toolSchema:
        - name: my_tool
          description: Does something useful
          inputSchema:
            type: object
            properties:
              input:
                type: string
            required:
              - input

    myMcpTool:
      mcp: https://my-mcp-server.example.com/mcp

  gateways:
    myGateway:
      authorizer: none
      tools:
        - myLambdaTool
        - myMcpTool
      protocol:
        type: mcp
        instructions: You are a helpful assistant.

  memory:
    myMemory:
      expiration: 30
      strategies:
        - memoryStrategyType: SEMANTIC

  browsers:
    myBrowser:
      description: Browser with session recording
      recording:
        enabled: true
        s3Location:
          bucket: my-recordings-bucket
          prefix: browser-sessions/

  codeInterpreters:
    myInterpreter:
      description: Sandboxed code execution
      network:
        mode: sandbox           # sandbox | public | vpc
```

---

## Resources (CloudFormation)

```yaml
resources:
  Resources:
    usersTable:
      Type: AWS::DynamoDB::Table
      Properties:
        TableName: usersTable
        AttributeDefinitions:
          - AttributeName: email
            AttributeType: S
        KeySchema:
          - AttributeName: email
            KeyType: HASH
        ProvisionedThroughput:
          ReadCapacityUnits: 1
          WriteCapacityUnits: 1

  extensions:
    # Sobreescribir propiedades de recursos creados por el framework
    UsersCreateLogGroup:
      Properties:
        RetentionInDays: '30'

  Outputs:
    UsersTableArn:
      Description: The ARN for the User's Table
      Value: !GetAtt usersTable.Arn
      Export:
        Name: ${self:service}:${sls:stage}:UsersTableArn
```
