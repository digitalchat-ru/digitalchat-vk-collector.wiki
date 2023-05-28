# Class: ProcessingService

[ProcessingService](../wiki/ProcessingService).ProcessingService

## Hierarchy

- [`BaseService`](../wiki/BaseService.BaseService)

  ↳ **`ProcessingService`**

## Table of contents

### Constructors

- [constructor](../wiki/ProcessingService.ProcessingService#constructor)

### Properties

- [emitter](../wiki/ProcessingService.ProcessingService#emitter)
- [logger](../wiki/ProcessingService.ProcessingService#logger)
- [processingCacheService](../wiki/ProcessingService.ProcessingService#processingcacheservice)
- [redisService](../wiki/ProcessingService.ProcessingService#redisservice)
- [vkService](../wiki/ProcessingService.ProcessingService#vkservice)
- [webhookApiToken](../wiki/ProcessingService.ProcessingService#webhookapitoken)
- [webhookUrl](../wiki/ProcessingService.ProcessingService#webhookurl)

### Methods

- [emit](../wiki/ProcessingService.ProcessingService#emit)
- [on](../wiki/ProcessingService.ProcessingService#on)
- [processNewMessage](../wiki/ProcessingService.ProcessingService#processnewmessage)
- [sendWebhook](../wiki/ProcessingService.ProcessingService#sendwebhook)

## Constructors

### constructor

• **new ProcessingService**(`props`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`ProcessingServiceProps`](../wiki/ProcessingService.ProcessingServiceProps) |

#### Overrides

[BaseService](../wiki/BaseService.BaseService).[constructor](../wiki/BaseService.BaseService#constructor)

#### Defined in

[src/services/ProcessingService.ts:29](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingService.ts#L29)

## Properties

### emitter

• **emitter**: `EventEmitter`

#### Inherited from

[BaseService](../wiki/BaseService.BaseService).[emitter](../wiki/BaseService.BaseService#emitter)

#### Defined in

[src/services/BaseService.ts:16](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L16)

___

### logger

• **logger**: `Logger`

#### Inherited from

[BaseService](../wiki/BaseService.BaseService).[logger](../wiki/BaseService.BaseService#logger)

#### Defined in

[src/services/BaseService.ts:15](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L15)

___

### processingCacheService

• **processingCacheService**: [`ProcessingCacheService`](../wiki/ProcessingCacheService.ProcessingCacheService)

#### Defined in

[src/services/ProcessingService.ts:27](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingService.ts#L27)

___

### redisService

• **redisService**: [`RedisService`](../wiki/RedisService.RedisService)

#### Defined in

[src/services/ProcessingService.ts:26](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingService.ts#L26)

___

### vkService

• **vkService**: [`VkService`](../wiki/VkService.VkService)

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

▸ **emit**<`U`\>(`event`, `listener`): [`ProcessingService`](../wiki/ProcessingService.ProcessingService)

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

[`ProcessingService`](../wiki/ProcessingService.ProcessingService)

#### Inherited from

[BaseService](../wiki/BaseService.BaseService).[emit](../wiki/BaseService.BaseService#emit)

#### Defined in

[src/services/BaseService.ts:23](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L23)

___

### on

▸ **on**<`U`\>(`event`, `listener`): [`ProcessingService`](../wiki/ProcessingService.ProcessingService)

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

[`ProcessingService`](../wiki/ProcessingService.ProcessingService)

#### Inherited from

[BaseService](../wiki/BaseService.BaseService).[on](../wiki/BaseService.BaseService#on)

#### Defined in

[src/services/BaseService.ts:18](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L18)

___

### processNewMessage

▸ **processNewMessage**(`message`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `NewVkMessage` |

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
| `webhook` | `WebhookData` |

#### Returns

`Promise`<`boolean`\>

#### Defined in

[src/services/ProcessingService.ts:97](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingService.ts#L97)
