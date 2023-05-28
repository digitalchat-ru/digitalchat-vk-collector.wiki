# Class: ProcessingService

[services](../wiki/services).ProcessingService

## Hierarchy

- [`BaseService`](../wiki/services.BaseService)

  ↳ **`ProcessingService`**

## Table of contents

### Constructors

- [constructor](../wiki/services.ProcessingService#constructor)

### Properties

- [emitter](../wiki/services.ProcessingService#emitter)
- [logger](../wiki/services.ProcessingService#logger)
- [processingCacheService](../wiki/services.ProcessingService#processingcacheservice)
- [redisService](../wiki/services.ProcessingService#redisservice)
- [vkService](../wiki/services.ProcessingService#vkservice)
- [webhookApiToken](../wiki/services.ProcessingService#webhookapitoken)
- [webhookUrl](../wiki/services.ProcessingService#webhookurl)

### Methods

- [emit](../wiki/services.ProcessingService#emit)
- [on](../wiki/services.ProcessingService#on)
- [processNewMessage](../wiki/services.ProcessingService#processnewmessage)
- [sendWebhook](../wiki/services.ProcessingService#sendwebhook)

## Constructors

### constructor

• **new ProcessingService**(`props`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`ProcessingServiceProps`](../wiki/services.ProcessingServiceProps) |

#### Overrides

[BaseService](../wiki/services.BaseService).[constructor](../wiki/services.BaseService#constructor)

#### Defined in

[src/services/ProcessingService.ts:29](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingService.ts#L29)

## Properties

### emitter

• **emitter**: `EventEmitter`

#### Inherited from

[BaseService](../wiki/services.BaseService).[emitter](../wiki/services.BaseService#emitter)

#### Defined in

[src/services/BaseService.ts:16](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L16)

___

### logger

• **logger**: `Logger`

#### Inherited from

[BaseService](../wiki/services.BaseService).[logger](../wiki/services.BaseService#logger)

#### Defined in

[src/services/BaseService.ts:15](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L15)

___

### processingCacheService

• **processingCacheService**: [`ProcessingCacheService`](../wiki/services.ProcessingCacheService)

#### Defined in

[src/services/ProcessingService.ts:27](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingService.ts#L27)

___

### redisService

• **redisService**: [`RedisService`](../wiki/services.RedisService)

#### Defined in

[src/services/ProcessingService.ts:26](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingService.ts#L26)

___

### vkService

• **vkService**: [`VkService`](../wiki/services.VkService)

#### Defined in

[src/services/ProcessingService.ts:25](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingService.ts#L25)

___

### webhookApiToken

• **webhookApiToken**: `string`

#### Defined in

[src/services/ProcessingService.ts:24](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingService.ts#L24)

___

### webhookUrl

• `Optional` **webhookUrl**: `string`

#### Defined in

[src/services/ProcessingService.ts:23](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingService.ts#L23)

## Methods

### emit

▸ **emit**<`U`\>(`event`, `listener`): [`ProcessingService`](../wiki/services.ProcessingService)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `U` | extends `never` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `U` |
| `listener` | {}[`U`] |

#### Returns

[`ProcessingService`](../wiki/services.ProcessingService)

#### Inherited from

[BaseService](../wiki/services.BaseService).[emit](../wiki/services.BaseService#emit)

#### Defined in

[src/services/BaseService.ts:23](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L23)

___

### on

▸ **on**<`U`\>(`event`, `listener`): [`ProcessingService`](../wiki/services.ProcessingService)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `U` | extends `never` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `U` |
| `listener` | {}[`U`] |

#### Returns

[`ProcessingService`](../wiki/services.ProcessingService)

#### Inherited from

[BaseService](../wiki/services.BaseService).[on](../wiki/services.BaseService#on)

#### Defined in

[src/services/BaseService.ts:18](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L18)

___

### processNewMessage

▸ **processNewMessage**(`message`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | [`NewVkMessage`](../wiki/entities.NewVkMessage) |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/services/ProcessingService.ts:52](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingService.ts#L52)

___

### sendWebhook

▸ **sendWebhook**(`webhook`): `Promise`<`boolean`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `webhook` | [`WebhookData`](../wiki/entities#webhookdata) |

#### Returns

`Promise`<`boolean`\>

#### Defined in

[src/services/ProcessingService.ts:97](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingService.ts#L97)
