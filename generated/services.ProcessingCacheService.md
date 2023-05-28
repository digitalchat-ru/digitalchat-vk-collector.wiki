# Class: ProcessingCacheService

[services](../wiki/services).ProcessingCacheService

## Hierarchy

- [`BaseService`](../wiki/services.BaseService)

  ↳ **`ProcessingCacheService`**

## Table of contents

### Constructors

- [constructor](../wiki/services.ProcessingCacheService#constructor)

### Properties

- [emitter](../wiki/services.ProcessingCacheService#emitter)
- [logger](../wiki/services.ProcessingCacheService#logger)
- [redisService](../wiki/services.ProcessingCacheService#redisservice)

### Methods

- [emit](../wiki/services.ProcessingCacheService#emit)
- [getChatFromCache](../wiki/services.ProcessingCacheService#getchatfromcache)
- [getUserFromCache](../wiki/services.ProcessingCacheService#getuserfromcache)
- [on](../wiki/services.ProcessingCacheService#on)
- [setChatCache](../wiki/services.ProcessingCacheService#setchatcache)
- [setUserCache](../wiki/services.ProcessingCacheService#setusercache)

## Constructors

### constructor

• **new ProcessingCacheService**(`props`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`ProcessingCacheServiceProps`](../wiki/services.ProcessingCacheServiceProps) |

#### Overrides

[BaseService](../wiki/services.BaseService).[constructor](../wiki/services.BaseService#constructor)

#### Defined in

[src/services/ProcessingCacheService.ts:19](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingCacheService.ts#L19)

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

### redisService

• **redisService**: [`RedisService`](../wiki/services.RedisService)

#### Defined in

[src/services/ProcessingCacheService.ts:17](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingCacheService.ts#L17)

## Methods

### emit

▸ **emit**<`U`\>(`event`, `listener`): [`ProcessingCacheService`](../wiki/services.ProcessingCacheService)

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

[`ProcessingCacheService`](../wiki/services.ProcessingCacheService)

#### Inherited from

[BaseService](../wiki/services.BaseService).[emit](../wiki/services.BaseService#emit)

#### Defined in

[src/services/BaseService.ts:23](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L23)

___

### getChatFromCache

▸ **getChatFromCache**(`chatId`): `Promise`<[`ShortChatInfo`](../wiki/entities.ShortChatInfo)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `chatId` | `number` |

#### Returns

`Promise`<[`ShortChatInfo`](../wiki/entities.ShortChatInfo)\>

#### Defined in

[src/services/ProcessingCacheService.ts:45](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingCacheService.ts#L45)

___

### getUserFromCache

▸ **getUserFromCache**(`userId`): `Promise`<[`VkUser`](../wiki/entities.VkUser)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `userId` | `number` |

#### Returns

`Promise`<[`VkUser`](../wiki/entities.VkUser)\>

#### Defined in

[src/services/ProcessingCacheService.ts:24](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingCacheService.ts#L24)

___

### on

▸ **on**<`U`\>(`event`, `listener`): [`ProcessingCacheService`](../wiki/services.ProcessingCacheService)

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

[`ProcessingCacheService`](../wiki/services.ProcessingCacheService)

#### Inherited from

[BaseService](../wiki/services.BaseService).[on](../wiki/services.BaseService#on)

#### Defined in

[src/services/BaseService.ts:18](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L18)

___

### setChatCache

▸ **setChatCache**(`chat`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `chat` | [`ShortChatInfo`](../wiki/entities.ShortChatInfo) |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/services/ProcessingCacheService.ts:55](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingCacheService.ts#L55)

___

### setUserCache

▸ **setUserCache**(`user`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `user` | [`VkUser`](../wiki/entities.VkUser) |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/services/ProcessingCacheService.ts:34](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingCacheService.ts#L34)
