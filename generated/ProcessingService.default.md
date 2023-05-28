# Class: default

[ProcessingService](../wiki/ProcessingService).default

## Hierarchy

- [`default`](../wiki/BaseService.default)

  ↳ **`default`**

## Table of contents

### Constructors

- [constructor](../wiki/ProcessingService.default#constructor)

### Properties

- [emitter](../wiki/ProcessingService.default#emitter)
- [logger](../wiki/ProcessingService.default#logger)
- [processingCacheService](../wiki/ProcessingService.default#processingcacheservice)
- [redisService](../wiki/ProcessingService.default#redisservice)
- [vkService](../wiki/ProcessingService.default#vkservice)
- [webhookApiToken](../wiki/ProcessingService.default#webhookapitoken)
- [webhookUrl](../wiki/ProcessingService.default#webhookurl)

### Methods

- [emit](../wiki/ProcessingService.default#emit)
- [on](../wiki/ProcessingService.default#on)
- [processNewMessage](../wiki/ProcessingService.default#processnewmessage)
- [sendWebhook](../wiki/ProcessingService.default#sendwebhook)

## Constructors

### constructor

• **new default**(`props`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`ProcessingServiceProps`](../wiki/ProcessingService.ProcessingServiceProps) |

#### Overrides

[default](../wiki/BaseService.default).[constructor](../wiki/BaseService.default#constructor)

#### Defined in

[src/services/ProcessingService.ts:29](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingService.ts#L29)

## Properties

### emitter

• **emitter**: `EventEmitter`

#### Inherited from

[default](../wiki/BaseService.default).[emitter](../wiki/BaseService.default#emitter)

#### Defined in

[src/services/BaseService.ts:16](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L16)

___

### logger

• **logger**: `Logger`

#### Inherited from

[default](../wiki/BaseService.default).[logger](../wiki/BaseService.default#logger)

#### Defined in

[src/services/BaseService.ts:15](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L15)

___

### processingCacheService

• **processingCacheService**: [`default`](../wiki/ProcessingCacheService.default)

#### Defined in

[src/services/ProcessingService.ts:27](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingService.ts#L27)

___

### redisService

• **redisService**: [`default`](../wiki/RedisService.default)

#### Defined in

[src/services/ProcessingService.ts:26](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingService.ts#L26)

___

### vkService

• **vkService**: [`default`](../wiki/VkService.default)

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

▸ **emit**<`U`\>(`event`, `listener`): [`default`](../wiki/ProcessingService.default)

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

[`default`](../wiki/ProcessingService.default)

#### Inherited from

[default](../wiki/BaseService.default).[emit](../wiki/BaseService.default#emit)

#### Defined in

[src/services/BaseService.ts:23](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L23)

___

### on

▸ **on**<`U`\>(`event`, `listener`): [`default`](../wiki/ProcessingService.default)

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

[`default`](../wiki/ProcessingService.default)

#### Inherited from

[default](../wiki/BaseService.default).[on](../wiki/BaseService.default#on)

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
