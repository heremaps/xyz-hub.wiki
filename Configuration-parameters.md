# Configuration parameters

The parameter definitions below follow the pattern: `parameter name - default value - description.`
* __HOST_NAME__ - _127.0.0.1_ - The hostname, which other instance nodes can use to contact the service
* __HTTP_PORT__ - _8080_ - The port of the HTTP server.
* __XYZ_HUB_PUBLIC_ENDPOINT__ - _http://localhost:8080/_ - The public endpoint.
* __INSTANCE_COUNT__ - _1_ - The initial count of service instances.
* __INSERT_LOCAL_CONNECTORS__ - true_ - If set to true, the connectors configuration will be populated with connectors defined in `connectors.json.`. Existing connector definitions with the same ID are not overwritten.

## Space and connector storage

### PostgreSQL
* __STORAGE_DB_URL__ - _jdbc:postgresql://localhost/postgres_- The PostgreSQL URL.
* __STORAGE_DB_USER__ - _postgres_ - The database user.
* __STORAGE_DB_PASSWORD__ - _password_ - The database password.

### DynamoDB
* __SPACES_DYNAMODB_TABLE_ARN__ - _N/A_ - The ARN of the space table in DynamoDB.|
* __CONNECTORS_DYNAMODB_TABLE_ARN__ - _N/A__ - The ARN of the connectors table in DynamoDB.|
* __PACKAGES_DYNAMODB_TABLE_ARN__ - _N/A__ - The ARN of the packages table in DynamoDB.|

## Auth
* __XYZ_HUB_AUTH__ - _DUMMY_ - The Authorization type. Possible values are DUMMY and JWT.
* __JWT_PUB_KEY__ - As defined in `resources/auth/jwt.pub`_ - The public key used for verifying the signature of the JWT tokens. A private and public key are included in `/resources/auth/`

## Caching
* __XYZ_HUB_REDIS_HOST__ - _localhost_ - The redis host.
* __XYZ_HUB_REDIS_PORT__ - _6379_ - The redis port.

## Intranode messaging
* __ADMIN_MESSAGE_TOPIC_ARN__ - _N/A_ -  The ARN of the admin message topic.
* __ADMIN_MESSAGE_JWT__ - _N/A_ - The JWT token used for sending admin messages.
* __ADMIN_MESSAGE_PORT__ - _8081_ - The port for the admin message server.

## Event queue
* __GLOBAL_MAX_QUEUE_SIZE__ - _1024_ - The total size assigned for remote functions queues in megabytes.
* __REMOTE_FUNCTION_REQUEST_TIMEOUT__ - _20_ - The default timeout for remote functions requests.
* __FS_WEB_ROOT__ - _www_ - The web root for serving static resources from the file system.

## Logging
* __LOG_CONFIG__ - _log4j2-console-plain.json_ - The LOGJ2 configuration file.

## Event relocation
* __XYZ_HUB_S3_BUCKET__ - _N/A_ - An S3 Bucket, which connectors with transfer limitations, could use to relocate responses.



