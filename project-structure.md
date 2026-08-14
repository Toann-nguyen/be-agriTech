.
├── ci
│   ├── dockerfile
│   └── jwks-server
│       └── jwks.conf
├── cspell.json
├── docker-compose.yml
├── dockerfile
├── docs
│   ├── activity-log.md
│   ├── authentication.md
│   ├── authorization.md
│   ├── cache.md
│   ├── configuration.md
│   ├── database.md
│   ├── doc.md
│   ├── environment.md
│   ├── feature-flag.md
│   ├── file-upload.md
│   ├── handling-error.md
│   ├── installation.md
│   ├── logger.md
│   ├── message.md
│   ├── pagination.md
│   ├── presign.md
│   ├── project-structure.md
│   ├── queue.md
│   ├── request-validation.md
│   ├── response.md
│   ├── security-and-middleware.md
│   ├── term-policy.md
│   ├── third-party-integration.md
│   └── two-factor.md
├── eslint.config.mjs
├── keys
├── LICENSE.md
├── nest-cli.json
├── package.json
├── pnpm-lock.yaml
├── pnpm-workspace.yaml
├── prisma
│   └── schema.prisma
├── project-structure.md
├── README.md
├── scripts
│   └── generate-keys.ts
├── src
│   ├── app
│   │   ├── app.module.ts
│   │   ├── dtos
│   │   │   └── app.env.dto.ts
│   │   ├── enums
│   │   │   ├── app.enum.ts
│   │   │   └── app.status-code.enum.ts
│   │   ├── filters
│   │   │   ├── app.general.filter.ts
│   │   │   ├── app.http.filter.ts
│   │   │   ├── app.validation.filter.ts
│   │   │   └── app.validation-import.filter.ts
│   │   └── interfaces
│   │       └── app.interface.ts
│   ├── common
│   │   ├── aws
│   │   │   ├── aws.module.ts
│   │   │   ├── constants
│   │   │   │   └── aws.constant.ts
│   │   │   ├── dtos
│   │   │   │   ├── aws.s3.dto.ts
│   │   │   │   ├── aws.s3-multipart.dto.ts
│   │   │   │   ├── aws.s3-presign.dto.ts
│   │   │   │   ├── aws.ses.dto.ts
│   │   │   │   └── request
│   │   │   │       └── aws.s3-presign.request.dto.ts
│   │   │   ├── enums
│   │   │   │   └── aws.enum.ts
│   │   │   ├── interfaces
│   │   │   │   ├── aws.interface.ts
│   │   │   │   ├── aws.s3-service.interface.ts
│   │   │   │   └── aws.ses-service.interface.ts
│   │   │   └── services
│   │   │       ├── aws.s3.service.ts
│   │   │       └── aws.ses.service.ts
│   │   ├── cache
│   │   │   ├── cache.module.ts
│   │   │   └── constants
│   │   │       └── cache.constant.ts
│   │   ├── common.module.ts
│   │   ├── database
│   │   │   ├── database.module.ts
│   │   │   ├── dtos
│   │   │   │   ├── database.dto.ts
│   │   │   │   └── database.id.dto.ts
│   │   │   ├── interfaces
│   │   │   │   └── database.service.interface.ts
│   │   │   ├── services
│   │   │   │   └── database.service.ts
│   │   │   └── utils
│   │   │       └── database.util.ts
│   │   ├── doc
│   │   │   ├── constants
│   │   │   │   └── doc.constant.ts
│   │   │   ├── decorators
│   │   │   │   └── doc.decorator.ts
│   │   │   ├── enums
│   │   │   │   └── doc.enum.ts
│   │   │   └── interfaces
│   │   │       └── doc.interface.ts
│   │   ├── file
│   │   │   ├── constants
│   │   │   │   └── file.constant.ts
│   │   │   ├── decorators
│   │   │   │   └── file.decorator.ts
│   │   │   ├── dtos
│   │   │   │   ├── file.multiple.dto.ts
│   │   │   │   └── file.single.dto.ts
│   │   │   ├── enums
│   │   │   │   ├── file.enum.ts
│   │   │   │   └── file.status-code.enum.ts
│   │   │   ├── exceptions
│   │   │   │   └── file.import.exception.ts
│   │   │   ├── file.module.ts
│   │   │   ├── interfaces
│   │   │   │   ├── file.interface.ts
│   │   │   │   └── file.service.interface.ts
│   │   │   ├── pipes
│   │   │   │   ├── file.csv-parse.pipe.ts
│   │   │   │   ├── file.csv-validation.pipe.ts
│   │   │   │   └── file.extension.pipe.ts
│   │   │   └── services
│   │   │       └── file.service.ts
│   │   ├── helper
│   │   │   ├── enums
│   │   │   │   └── helper.enum.ts
│   │   │   ├── helper.module.ts
│   │   │   ├── interfaces
│   │   │   │   ├── helper.interface.ts
│   │   │   │   └── helper.service.interface.ts
│   │   │   └── services
│   │   │       └── helper.service.ts
│   │   ├── logger
│   │   │   ├── constants
│   │   │   │   └── logger.constant.ts
│   │   │   ├── enums
│   │   │   │   └── logger.enum.ts
│   │   │   ├── interfaces
│   │   │   │   └── logger.interface.ts
│   │   │   ├── logger.module.ts
│   │   │   └── services
│   │   │       └── logger.option.service.ts
│   │   ├── message
│   │   │   ├── enums
│   │   │   │   └── message.enum.ts
│   │   │   ├── interfaces
│   │   │   │   ├── message.interface.ts
│   │   │   │   └── message.service.interface.ts
│   │   │   ├── message.module.ts
│   │   │   └── services
│   │   │       └── message.service.ts
│   │   ├── pagination
│   │   │   ├── constants
│   │   │   │   └── pagination.constant.ts
│   │   │   ├── decorators
│   │   │   │   └── pagination.decorator.ts
│   │   │   ├── enums
│   │   │   │   ├── pagination.enum.ts
│   │   │   │   └── pagination.status-code.enum.ts
│   │   │   ├── interfaces
│   │   │   │   ├── pagination.interface.ts
│   │   │   │   └── pagination.service.interface.ts
│   │   │   ├── pagination.module.ts
│   │   │   ├── pipes
│   │   │   │   ├── pagination.cursor.pipe.ts
│   │   │   │   ├── pagination.filter.pipe.ts
│   │   │   │   ├── pagination.offset.pipe.ts
│   │   │   │   ├── pagination.order.pipe.ts
│   │   │   │   └── pagination.search.pipe.ts
│   │   │   └── services
│   │   │       └── pagination.service.ts
│   │   ├── redis
│   │   │   ├── constants
│   │   │   │   └── redis.constant.ts
│   │   │   └── redis.module.ts
│   │   ├── request
│   │   │   ├── constants
│   │   │   │   └── request.constant.ts
│   │   │   ├── decorators
│   │   │   │   └── request.decorator.ts
│   │   │   ├── dtos
│   │   │   │   └── request.user-agent.dto.ts
│   │   │   ├── enums
│   │   │   │   ├── request.enum.ts
│   │   │   │   └── request.status-code.enum.ts
│   │   │   ├── exceptions
│   │   │   │   ├── request.too-many.exception.ts
│   │   │   │   └── request.validation.exception.ts
│   │   │   ├── guards
│   │   │   │   └── request.env.guard.ts
│   │   │   ├── interceptors
│   │   │   │   └── request.timeout.interceptor.ts
│   │   │   ├── interfaces
│   │   │   │   └── request.interface.ts
│   │   │   ├── middlewares
│   │   │   │   ├── request.body-parser.middleware.ts
│   │   │   │   ├── request.compression.middleware.ts
│   │   │   │   ├── request.cors.middleware.ts
│   │   │   │   ├── request.custom-language.middleware.ts
│   │   │   │   ├── request.helmet.middleware.ts
│   │   │   │   ├── request.request-id.middleware.ts
│   │   │   │   ├── request.response-time.middleware.ts
│   │   │   │   └── request.url-version.middleware.ts
│   │   │   ├── pipes
│   │   │   │   ├── request.is-valid-object-id.pipe.ts
│   │   │   │   └── request.required.pipe.ts
│   │   │   ├── request.middleware.module.ts
│   │   │   ├── request.module.ts
│   │   │   └── validations
│   │   │       ├── request.custom-email.validation.ts
│   │   │       ├── request.greater-than-other-property.validation.ts
│   │   │       ├── request.is-after-now.validation.ts
│   │   │       ├── request.is-password.validation.ts
│   │   │       └── request.less-than-other-property.validation.ts
│   │   └── response
│   │       ├── constants
│   │       │   └── response.constant.ts
│   │       ├── decorators
│   │       │   └── response.decorator.ts
│   │       ├── dtos
│   │       │   ├── response.dto.ts
│   │       │   ├── response.error.dto.ts
│   │       │   └── response.paging.dto.ts
│   │       ├── interceptors
│   │       │   ├── response.cache.interceptor.ts
│   │       │   ├── response.file.interceptor.ts
│   │       │   ├── response.interceptor.ts
│   │       │   └── response.paging.interceptor.ts
│   │       └── interfaces
│   │           └── response.interface.ts
│   ├── configs
│   │   ├── app.config.ts
│   │   ├── auth.config.ts
│   │   ├── aws.config.ts
│   │   ├── database.config.ts
│   │   ├── doc.config.ts
│   │   ├── email.config.ts
│   │   ├── feature-flag.config.ts
│   │   ├── forgot-password.config.ts
│   │   ├── home.config.ts
│   │   ├── index.ts
│   │   ├── logger.config.ts
│   │   ├── message.config.ts
│   │   ├── redis.config.ts
│   │   ├── request.config.ts
│   │   ├── response.config.ts
│   │   ├── session.config.ts
│   │   ├── term-policy.config.ts
│   │   ├── user.config.ts
│   │   └── verification.config.ts
│   ├── instrument.ts
│   ├── languages
│   │   └── en
│   │       ├── activityLog.json
│   │       ├── apiKey.json
│   │       ├── app.json
│   │       ├── auth.json
│   │       ├── country.json
│   │       ├── featureFlag.json
│   │       ├── file.json
│   │       ├── health.json
│   │       ├── hello.json
│   │       ├── http.json
│   │       ├── pagination.json
│   │       ├── passwordHistory.json
│   │       ├── policy.json
│   │       ├── request.json
│   │       ├── role.json
│   │       ├── session.json
│   │       ├── termPolicy.json
│   │       └── user.json
│   ├── main.ts
│   ├── migration
│   │   ├── bases
│   │   │   └── migration.seed.base.ts
│   │   ├── data
│   │   │   ├── migration.api-key.data.ts
│   │   │   ├── migration.country.data.ts
│   │   │   ├── migration.feature-flag.data.ts
│   │   │   ├── migration.role.data.ts
│   │   │   ├── migration.term-policy.data.ts
│   │   │   └── migration.user.data.ts
│   │   ├── enums
│   │   │   └── migration.enum.ts
│   │   ├── interfaces
│   │   │   ├── migration.interface.ts
│   │   │   └── migration.seed.interface.ts
│   │   ├── migration.module.ts
│   │   └── seeds
│   │       ├── migration.api-key.seed.ts
│   │       ├── migration.aws-s3-config.seed.ts
│   │       ├── migration.country.seed.ts
│   │       ├── migration.feature-flag.seed.ts
│   │       ├── migration.role.seed.ts
│   │       ├── migration.template-email.seed.ts
│   │       ├── migration.template-term-policy.seed.ts
│   │       ├── migration.term-policy.seed.ts
│   │       └── migration.user.seed.ts
│   ├── migration.ts
│   ├── modules
│   │   ├── activity-log
│   │   │   ├── activity-log.module.ts
│   │   │   ├── constants
│   │   │   │   └── activity-log.constant.ts
│   │   │   ├── controllers
│   │   │   │   ├── activity-log.admin.controller.ts
│   │   │   │   └── activity-log.shared.controller.ts
│   │   │   ├── decorators
│   │   │   │   └── activity-log.decorator.ts
│   │   │   ├── docs
│   │   │   │   ├── activity-log.admin.doc.ts
│   │   │   │   └── activity-log.shared.doc.ts
│   │   │   ├── dtos
│   │   │   │   └── response
│   │   │   │       └── activity-log.response.dto.ts
│   │   │   ├── interceptors
│   │   │   │   └── activity-log.interceptor.ts
│   │   │   ├── interfaces
│   │   │   │   ├── activity-log.interface.ts
│   │   │   │   └── activity-log.service.interface.ts
│   │   │   ├── repositories
│   │   │   │   └── activity-log.repository.ts
│   │   │   ├── services
│   │   │   │   └── activity-log.service.ts
│   │   │   └── utils
│   │   │       └── activity-log.util.ts
│   │   ├── api-key
│   │   │   ├── api-key.module.ts
│   │   │   ├── constants
│   │   │   │   ├── api-key.constant.ts
│   │   │   │   ├── api-key.doc.constant.ts
│   │   │   │   └── api-key.list.constant.ts
│   │   │   ├── controllers
│   │   │   │   └── api-key.admin.controller.ts
│   │   │   ├── decorators
│   │   │   │   └── api-key.decorator.ts
│   │   │   ├── docs
│   │   │   │   └── api-key.admin.doc.ts
│   │   │   ├── dtos
│   │   │   │   ├── api-key.dto.ts
│   │   │   │   ├── request
│   │   │   │   │   ├── api-key.create.request.dto.ts
│   │   │   │   │   ├── api-key.update-date.request.dto.ts
│   │   │   │   │   ├── api-key.update.request.dto.ts
│   │   │   │   │   └── api-key.update-status.request.dto.ts
│   │   │   │   └── response
│   │   │   │       └── api-key.create.response.dto.ts
│   │   │   ├── enums
│   │   │   │   └── api-key.status-code.enum.ts
│   │   │   ├── guards
│   │   │   │   └── x-api-key
│   │   │   │       ├── api-key.x-api-key.guard.ts
│   │   │   │       └── api-key.x-api-key.type.guard.ts
│   │   │   ├── interfaces
│   │   │   │   ├── api-key.interface.ts
│   │   │   │   └── api-key.service.interface.ts
│   │   │   ├── repositories
│   │   │   │   └── api-key.repository.ts
│   │   │   ├── services
│   │   │   │   └── api-key.service.ts
│   │   │   └── utils
│   │   │       └── api-key.util.ts
│   │   ├── auth
│   │   │   ├── auth.module.ts
│   │   │   ├── constants
│   │   │   │   └── auth.constant.ts
│   │   │   ├── decorators
│   │   │   │   ├── auth.jwt.decorator.ts
│   │   │   │   └── auth.social.decorator.ts
│   │   │   ├── dtos
│   │   │   │   └── response
│   │   │   │       └── auth.token.response.dto.ts
│   │   │   ├── enums
│   │   │   │   ├── auth.enum.ts
│   │   │   │   └── auth.status-code.enum.ts
│   │   │   ├── guards
│   │   │   │   ├── jwt
│   │   │   │   │   ├── auth.jwt.access.guard.ts
│   │   │   │   │   ├── auth.jwt.refresh.guard.ts
│   │   │   │   │   └── strategies
│   │   │   │   │       ├── auth.jwt.access.strategy.ts
│   │   │   │   │       └── auth.jwt.refresh.strategy.ts
│   │   │   │   └── social
│   │   │   │       ├── auth.social.apple.guard.ts
│   │   │   │       └── auth.social.google.guard.ts
│   │   │   ├── interfaces
│   │   │   │   ├── auth.interface.ts
│   │   │   │   └── auth.service.interface.ts
│   │   │   ├── services
│   │   │   │   └── auth.service.ts
│   │   │   ├── utils
│   │   │   │   ├── auth.two-factor.util.ts
│   │   │   │   └── auth.util.ts
│   │   │   └── validations
│   │   │       ├── auth.two-factor-backup-code.validation.ts
│   │   │       └── auth.two-factor-code.validation.ts
│   │   ├── country
│   │   │   ├── constants
│   │   │   │   └── country.list.constant.ts
│   │   │   ├── controllers
│   │   │   │   └── country.public.controller.ts
│   │   │   ├── country.module.ts
│   │   │   ├── docs
│   │   │   │   └── country.public.doc.ts
│   │   │   ├── dtos
│   │   │   │   ├── request
│   │   │   │   │   └── country.request.dto.ts
│   │   │   │   └── response
│   │   │   │       └── country.response.dto.ts
│   │   │   ├── enums
│   │   │   │   └── country.status-code.enum.ts
│   │   │   ├── interfaces
│   │   │   │   └── country.service.interface.ts
│   │   │   ├── repositories
│   │   │   │   └── country.repository.ts
│   │   │   ├── services
│   │   │   │   └── country.service.ts
│   │   │   └── utils
│   │   │       └── country.util.ts
│   │   ├── email
│   │   │   ├── dtos
│   │   │   │   ├── email.create-by-admin.dto.ts
│   │   │   │   ├── email.forgot-password.dto.ts
│   │   │   │   ├── email.mobile-number-verified.dto.ts
│   │   │   │   ├── email.send.dto.ts
│   │   │   │   ├── email.temp-password.dto.ts
│   │   │   │   ├── email.verification.dto.ts
│   │   │   │   ├── email.verified.dto.ts
│   │   │   │   └── email.worker.dto.ts
│   │   │   ├── email.module.ts
│   │   │   ├── enums
│   │   │   │   └── email.enum.ts
│   │   │   ├── interfaces
│   │   │   │   ├── email.processor.interface.ts
│   │   │   │   ├── email.service.interface.ts
│   │   │   │   └── email.template-service.interface.ts
│   │   │   ├── processors
│   │   │   │   └── email.processor.ts
│   │   │   ├── services
│   │   │   │   ├── email.service.ts
│   │   │   │   └── email.template.service.ts
│   │   │   ├── templates
│   │   │   │   ├── email.change-password.template.hbs
│   │   │   │   ├── email.create-by-admin.template.hbs
│   │   │   │   ├── email.forgot-password.template.hbs
│   │   │   │   ├── email.mobile-number-verified.template.hbs
│   │   │   │   ├── email.reset-two-factor-by-admin.template.hbs
│   │   │   │   ├── email.temp-password.template.hbs
│   │   │   │   ├── email.verification.template.hbs
│   │   │   │   ├── email.verified.template.hbs
│   │   │   │   └── email.welcome.template.hbs
│   │   │   └── utils
│   │   │       └── email.util.ts
│   │   ├── feature-flag
│   │   │   ├── constants
│   │   │   │   ├── feature-flag.constant.ts
│   │   │   │   ├── feature-flag.doc.ts
│   │   │   │   └── feature-flag.list.constant.ts
│   │   │   ├── controllers
│   │   │   │   ├── feature-flag.admin.controller.ts
│   │   │   │   └── feature-flag.system.controller.ts
│   │   │   ├── decorators
│   │   │   │   └── feature-flag.decorator.ts
│   │   │   ├── docs
│   │   │   │   ├── feature-flag.admin.doc.ts
│   │   │   │   └── feature-flag.system.doc.ts
│   │   │   ├── dtos
│   │   │   │   ├── request
│   │   │   │   │   ├── feature-flag.update-metadata.request.ts
│   │   │   │   │   └── feature-flag.update-status.request.ts
│   │   │   │   └── response
│   │   │   │       └── feature-flag.response.ts
│   │   │   ├── enums
│   │   │   │   └── feature-flag.status-code.enum.ts
│   │   │   ├── feature-flag.module.ts
│   │   │   ├── guards
│   │   │   │   └── feature-flag.guard.ts
│   │   │   ├── interfaces
│   │   │   │   ├── feature-flag.interface.ts
│   │   │   │   └── feature-flag.service.interface.ts
│   │   │   ├── repositories
│   │   │   │   └── feature-flag.repository.ts
│   │   │   ├── services
│   │   │   │   └── feature-flag.service.ts
│   │   │   ├── utils
│   │   │   │   └── feature-flag.util.ts
│   │   │   └── validations
│   │   │       └── feature-flag.metadata.validation.ts
│   │   ├── health
│   │   │   ├── controllers
│   │   │   │   └── health.system.controller.ts
│   │   │   ├── docs
│   │   │   │   └── health.system.doc.ts
│   │   │   ├── dtos
│   │   │   │   └── response
│   │   │   │       ├── health.aws.response.dto.ts
│   │   │   │       ├── health.database.response.dto.ts
│   │   │   │       ├── health.instance.response.dto.ts
│   │   │   │       └── health.sentry.response.dto.ts
│   │   │   ├── health.module.ts
│   │   │   └── indicators
│   │   │       ├── health.aws-s3.indicator.ts
│   │   │       ├── health.aws-ses.indicator.ts
│   │   │       ├── health.database.indicator.ts
│   │   │       ├── health.redis.indicator.ts
│   │   │       └── health.sentry.indicator.ts
│   │   ├── hello
│   │   │   ├── controllers
│   │   │   │   └── hello.public.controller.ts
│   │   │   ├── docs
│   │   │   │   └── hello.public.doc.ts
│   │   │   ├── dtos
│   │   │   │   └── response
│   │   │   │       └── hello.response.dto.ts
│   │   │   ├── hello.module.ts
│   │   │   ├── interfaces
│   │   │   │   └── hello.service.interface.ts
│   │   │   └── services
│   │   │       └── hello.service.ts
│   │   ├── password-history
│   │   │   ├── controllers
│   │   │   │   ├── password-history.admin.controller.ts
│   │   │   │   └── password-history.shared.controller.ts
│   │   │   ├── docs
│   │   │   │   ├── password-history.admin.doc.ts
│   │   │   │   └── password-history.shared.doc.ts
│   │   │   ├── dtos
│   │   │   │   └── response
│   │   │   │       └── password-history.response.dto.ts
│   │   │   ├── interfaces
│   │   │   │   ├── password-history.interface.ts
│   │   │   │   └── password-history.service.interface.ts
│   │   │   ├── password-history.module.ts
│   │   │   ├── repositories
│   │   │   │   └── password-history.repository.ts
│   │   │   ├── services
│   │   │   │   └── password-history.service.ts
│   │   │   └── utils
│   │   │       └── password-history.util.ts
│   │   ├── policy
│   │   │   ├── constants
│   │   │   │   └── policy.constant.ts
│   │   │   ├── decorators
│   │   │   │   └── policy.decorator.ts
│   │   │   ├── enums
│   │   │   │   ├── policy.enum.ts
│   │   │   │   └── policy.status-code.enum.ts
│   │   │   ├── factories
│   │   │   │   └── policy.factory.ts
│   │   │   ├── guards
│   │   │   │   └── policy.ability.guard.ts
│   │   │   ├── interfaces
│   │   │   │   ├── policy.interface.ts
│   │   │   │   └── policy.service.interface.ts
│   │   │   ├── policy.module.ts
│   │   │   └── services
│   │   │       └── policy.service.ts
│   │   ├── role
│   │   │   ├── constants
│   │   │   │   ├── role.constant.ts
│   │   │   │   ├── role.doc.constant.ts
│   │   │   │   └── role.list.constant.ts
│   │   │   ├── controllers
│   │   │   │   ├── role.admin.controller.ts
│   │   │   │   └── role.system.controller.ts
│   │   │   ├── decorators
│   │   │   │   └── role.decorator.ts
│   │   │   ├── docs
│   │   │   │   ├── role.admin.doc.ts
│   │   │   │   └── role.system.doc.ts
│   │   │   ├── dtos
│   │   │   │   ├── request
│   │   │   │   │   ├── role.ability.request.dto.ts
│   │   │   │   │   ├── role.create.request.dto.ts
│   │   │   │   │   └── role.update.request.dto.ts
│   │   │   │   ├── response
│   │   │   │   │   ├── role.abilities.response.dto.ts
│   │   │   │   │   └── role.list.response.dto.ts
│   │   │   │   ├── role.ability.dto.ts
│   │   │   │   └── role.dto.ts
│   │   │   ├── enums
│   │   │   │   └── role.status-code.enum.ts
│   │   │   ├── guards
│   │   │   │   └── role.guard.ts
│   │   │   ├── interfaces
│   │   │   │   ├── role.interface.ts
│   │   │   │   └── role.service.interface.ts
│   │   │   ├── repositories
│   │   │   │   └── role.repository.ts
│   │   │   ├── role.module.ts
│   │   │   ├── services
│   │   │   │   └── role.service.ts
│   │   │   └── utils
│   │   │       └── role.util.ts
│   │   ├── session
│   │   │   ├── constants
│   │   │   │   ├── session.constant.ts
│   │   │   │   ├── session.doc.constant.ts
│   │   │   │   └── session.list.constant.ts
│   │   │   ├── controllers
│   │   │   │   ├── session.admin.controller.ts
│   │   │   │   └── session.shared.controller.ts
│   │   │   ├── docs
│   │   │   │   ├── session.admin.doc.ts
│   │   │   │   └── session.shared.doc.ts
│   │   │   ├── dtos
│   │   │   │   └── response
│   │   │   │       └── session.response.dto.ts
│   │   │   ├── enums
│   │   │   │   └── session.status-code.enum.ts
│   │   │   ├── interfaces
│   │   │   │   ├── session.interface.ts
│   │   │   │   └── session.service.interface.ts
│   │   │   ├── repositories
│   │   │   │   └── session.repository.ts
│   │   │   ├── services
│   │   │   │   └── session.service.ts
│   │   │   ├── session.module.ts
│   │   │   └── utils
│   │   │       └── session.util.ts
│   │   ├── term-policy
│   │   │   ├── constants
│   │   │   │   ├── term-policy.constant.ts
│   │   │   │   ├── term-policy.doc.constant.ts
│   │   │   │   └── term-policy.list.constant.ts
│   │   │   ├── controllers
│   │   │   │   ├── term-policy.admin.controller.ts
│   │   │   │   ├── term-policy.public.controller.ts
│   │   │   │   └── term-policy.shared.controller.ts
│   │   │   ├── decorators
│   │   │   │   └── term-policy.decorator.ts
│   │   │   ├── docs
│   │   │   │   ├── term-policy.admin.doc.ts
│   │   │   │   ├── term-policy.public.doc.ts
│   │   │   │   └── term-policy.shared.doc.ts
│   │   │   ├── dtos
│   │   │   │   ├── request
│   │   │   │   │   ├── term-policy.accept.request.dto.ts
│   │   │   │   │   ├── term-policy.content-presign.request.dto.ts
│   │   │   │   │   ├── term-policy.content.request.dto.ts
│   │   │   │   │   ├── term-policy.create.request.dto.ts
│   │   │   │   │   └── term-policy.remove-content.request.dto.ts
│   │   │   │   ├── response
│   │   │   │   │   ├── term-policy.response.dto.ts
│   │   │   │   │   └── term-policy.user-acceptance.response.dto.ts
│   │   │   │   └── term-policy.content.dto.ts
│   │   │   ├── enums
│   │   │   │   └── term-policy.status-code.enum.ts
│   │   │   ├── guards
│   │   │   │   └── term-policy.guard.ts
│   │   │   ├── interfaces
│   │   │   │   ├── term-policy.interface.ts
│   │   │   │   ├── term-policy.service.interface.ts
│   │   │   │   └── term-policy.template-service.interface.ts
│   │   │   ├── repositories
│   │   │   │   └── term-policy.repository.ts
│   │   │   ├── services
│   │   │   │   ├── term-policy.service.ts
│   │   │   │   └── term-policy.template.service.ts
│   │   │   ├── templates
│   │   │   │   ├── term-policy.cookies.en.hbs
│   │   │   │   ├── term-policy.marketing.en.hbs
│   │   │   │   ├── term-policy.privacy.en.hbs
│   │   │   │   └── term-policy.term.en.hbs
│   │   │   ├── term-policy.module.ts
│   │   │   └── utils
│   │   │       └── term-policy.util.ts
│   │   └── user
│   │       ├── constants
│   │       │   ├── user.constant.ts
│   │       │   ├── user.doc.constant.ts
│   │       │   └── user.list.constant.ts
│   │       ├── controllers
│   │       │   ├── user.admin.controller.ts
│   │       │   ├── user.public.controller.ts
│   │       │   ├── user.shared.controller.ts
│   │       │   ├── user.system.controller.ts
│   │       │   └── user.user.controller.ts
│   │       ├── decorators
│   │       │   └── user.decorator.ts
│   │       ├── docs
│   │       │   ├── user.admin.doc.ts
│   │       │   ├── user.public.doc.ts
│   │       │   ├── user.shared.doc.ts
│   │       │   ├── user.system.doc.ts
│   │       │   └── user.user.doc.ts
│   │       ├── dtos
│   │       │   ├── request
│   │       │   │   ├── user.change-password.request.dto.ts
│   │       │   │   ├── user.check.request.dto.ts
│   │       │   │   ├── user.claim-username.request.dto.ts
│   │       │   │   ├── user.create.request.dto.ts
│   │       │   │   ├── user.create-social.request.dto.ts
│   │       │   │   ├── user.forgot-password.request.dto.ts
│   │       │   │   ├── user.forgot-password-reset.request.dto.ts
│   │       │   │   ├── user.generate-photo-profile.request.dto.ts
│   │       │   │   ├── user.import.request.dto.ts
│   │       │   │   ├── user.login-enable-two-factor.request.dto.ts
│   │       │   │   ├── user.login.request.dto.ts
│   │       │   │   ├── user.login-verify-two-factor.request.dto.ts
│   │       │   │   ├── user.mobile-number.request.dto.ts
│   │       │   │   ├── user.profile.request.dto.ts
│   │       │   │   ├── user.send-email-verification.request.dto.ts
│   │       │   │   ├── user.sign-up.request.dto.ts
│   │       │   │   ├── user.two-factor-disable.request.dto.ts
│   │       │   │   ├── user.two-factor-enable.request.dto.ts
│   │       │   │   ├── user.update-status.request.dto.ts
│   │       │   │   └── user.verify-email.request.dto.ts
│   │       │   ├── response
│   │       │   │   ├── user.check.response.dto.ts
│   │       │   │   ├── user.export.response.dto.ts
│   │       │   │   ├── user.list.response.dto.ts
│   │       │   │   ├── user.login.response.dto.ts
│   │       │   │   ├── user.profile.response.dto.ts
│   │       │   │   ├── user.two-factor-enable.response.dto.ts
│   │       │   │   ├── user.two-factor.response.dto.ts
│   │       │   │   ├── user.two-factor-setup.response.dto.ts
│   │       │   │   └── user.two-factor-status.response.dto.ts
│   │       │   ├── user.dto.ts
│   │       │   ├── user.mobile-number.dto.ts
│   │       │   ├── user.term-policy.dto.ts
│   │       │   └── user.two-factor.dto.ts
│   │       ├── enums
│   │       │   └── user.status-code.enum.ts
│   │       ├── guards
│   │       │   └── user.guard.ts
│   │       ├── interfaces
│   │       │   ├── user.interface.ts
│   │       │   └── user.service.interface.ts
│   │       ├── repositories
│   │       │   └── user.repository.ts
│   │       ├── services
│   │       │   └── user.service.ts
│   │       ├── user.module.ts
│   │       └── utils
│   │           └── user.util.ts
│   ├── queues
│   │   ├── bases
│   │   │   └── queue.processor.base.ts
│   │   ├── constants
│   │   │   └── queue.constant.ts
│   │   ├── decorators
│   │   │   └── queue.decorator.ts
│   │   ├── enums
│   │   │   └── queue.enum.ts
│   │   ├── exceptions
│   │   │   └── queue.exception.ts
│   │   ├── queue.module.ts
│   │   └── queue.register.module.ts
│   ├── router
│   │   ├── router.module.ts
│   │   └── routes
│   │       ├── routes.admin.module.ts
│   │       ├── routes.public.module.ts
│   │       ├── routes.shared.module.ts
│   │       ├── routes.system.module.ts
│   │       └── routes.user.module.ts
│   └── swagger.ts
├── structure.md
├── test
│   └── jest.json
└── tsconfig.json

261 directories, 508 files
