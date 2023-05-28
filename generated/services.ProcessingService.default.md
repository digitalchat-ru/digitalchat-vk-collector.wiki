# Class: default

[services/ProcessingService](../wiki/services.ProcessingService).default

## Hierarchy

- [`default`](../wiki/services.BaseService.default)

  ↳ **`default`**

## Table of contents

### Constructors

- [constructor](../wiki/services.ProcessingService.default#constructor)

### Properties

- [emitter](../wiki/services.ProcessingService.default#emitter)
- [logger](../wiki/services.ProcessingService.default#logger)
- [processingCacheService](../wiki/services.ProcessingService.default#processingcacheservice)
- [redisService](../wiki/services.ProcessingService.default#redisservice)
- [vkService](../wiki/services.ProcessingService.default#vkservice)
- [webhookApiToken](../wiki/services.ProcessingService.default#webhookapitoken)
- [webhookUrl](../wiki/services.ProcessingService.default#webhookurl)

### Methods

- [emit](../wiki/services.ProcessingService.default#emit)
- [on](../wiki/services.ProcessingService.default#on)
- [processNewMessage](../wiki/services.ProcessingService.default#processnewmessage)
- [sendWebhook](../wiki/services.ProcessingService.default#sendwebhook)

## Constructors

### constructor

• **new default**(`props`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`ProcessingServiceProps`](../wiki/services.ProcessingService.ProcessingServiceProps) |

#### Overrides

[default](../wiki/services.BaseService.default).[constructor](../wiki/services.BaseService.default#constructor)

#### Defined in

[src/services/ProcessingService.ts:29](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingService.ts#L29)

## Properties

### emitter

• **emitter**: `EventEmitter`

#### Inherited from

[default](../wiki/services.BaseService.default).[emitter](../wiki/services.BaseService.default#emitter)

#### Defined in

[src/services/BaseService.ts:16](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L16)

___

### logger

• **logger**: `Logger`

#### Inherited from

[default](../wiki/services.BaseService.default).[logger](../wiki/services.BaseService.default#logger)

#### Defined in

[src/services/BaseService.ts:15](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L15)

___

### processingCacheService

• **processingCacheService**: [`default`](../wiki/services.ProcessingCacheService.default)

#### Defined in

[src/services/ProcessingService.ts:27](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingService.ts#L27)

___

### redisService

• **redisService**: [`default`](../wiki/services.RedisService.default)

#### Defined in

[src/services/ProcessingService.ts:26](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingService.ts#L26)

___

### vkService

• **vkService**: [`default`](../wiki/services.VkService.default)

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

▸ **emit**<`U`\>(`event`, `listener`): [`default`](../wiki/services.ProcessingService.default)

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

[`default`](../wiki/services.ProcessingService.default)

#### Inherited from

[default](../wiki/services.BaseService.default).[emit](../wiki/services.BaseService.default#emit)

#### Defined in

[src/services/BaseService.ts:23](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L23)

___

### on

▸ **on**<`U`\>(`event`, `listener`): [`default`](../wiki/services.ProcessingService.default)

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

[`default`](../wiki/services.ProcessingService.default)

#### Inherited from

[default](../wiki/services.BaseService.default).[on](../wiki/services.BaseService.default#on)

#### Defined in

[src/services/BaseService.ts:18](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L18)

___

### processNewMessage

▸ **processNewMessage**(`message`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | [`NewVkMessage`](../wiki/entities.NewVkMessage.NewVkMessage) |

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
| `webhook` | [`WebhookData`](../wiki/entities.WebhookData#webhookdata) |

#### Returns

`Promise`<`boolean`\>

#### Defined in

[src/services/ProcessingService.ts:97](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingService.ts#L97)
