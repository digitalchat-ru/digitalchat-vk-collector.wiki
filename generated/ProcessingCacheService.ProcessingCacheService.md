# Class: ProcessingCacheService

[ProcessingCacheService](../wiki/ProcessingCacheService).ProcessingCacheService

## Hierarchy

- [`BaseService`](../wiki/BaseService.BaseService)

  ↳ **`ProcessingCacheService`**

## Table of contents

### Constructors

- [constructor](../wiki/ProcessingCacheService.ProcessingCacheService#constructor)

### Properties

- [emitter](../wiki/ProcessingCacheService.ProcessingCacheService#emitter)
- [logger](../wiki/ProcessingCacheService.ProcessingCacheService#logger)
- [redisService](../wiki/ProcessingCacheService.ProcessingCacheService#redisservice)

### Methods

- [emit](../wiki/ProcessingCacheService.ProcessingCacheService#emit)
- [getChatFromCache](../wiki/ProcessingCacheService.ProcessingCacheService#getchatfromcache)
- [getUserFromCache](../wiki/ProcessingCacheService.ProcessingCacheService#getuserfromcache)
- [on](../wiki/ProcessingCacheService.ProcessingCacheService#on)
- [setChatCache](../wiki/ProcessingCacheService.ProcessingCacheService#setchatcache)
- [setUserCache](../wiki/ProcessingCacheService.ProcessingCacheService#setusercache)

## Constructors

### constructor

• **new ProcessingCacheService**(`props`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`ProcessingCacheServiceProps`](../wiki/ProcessingCacheService.ProcessingCacheServiceProps) |

#### Overrides

[BaseService](../wiki/BaseService.BaseService).[constructor](../wiki/BaseService.BaseService#constructor)

#### Defined in

[src/services/ProcessingCacheService.ts:19](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingCacheService.ts#L19)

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

### redisService

• **redisService**: [`RedisService`](../wiki/RedisService.RedisService)

#### Defined in

[src/services/ProcessingCacheService.ts:17](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingCacheService.ts#L17)

## Methods

### emit

▸ **emit**<`U`\>(`event`, `listener`): [`ProcessingCacheService`](../wiki/ProcessingCacheService.ProcessingCacheService)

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

[`ProcessingCacheService`](../wiki/ProcessingCacheService.ProcessingCacheService)

#### Inherited from

[BaseService](../wiki/BaseService.BaseService).[emit](../wiki/BaseService.BaseService#emit)

#### Defined in

[src/services/BaseService.ts:23](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L23)

___

### getChatFromCache

▸ **getChatFromCache**(`chatId`): `Promise`<`ShortChatInfo`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `chatId` | `number` |

#### Returns

`Promise`<`ShortChatInfo`\>

#### Defined in

[src/services/ProcessingCacheService.ts:45](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingCacheService.ts#L45)

___

### getUserFromCache

▸ **getUserFromCache**(`userId`): `Promise`<`VkUser`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `userId` | `number` |

#### Returns

`Promise`<`VkUser`\>

#### Defined in

[src/services/ProcessingCacheService.ts:24](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingCacheService.ts#L24)

___

### on

▸ **on**<`U`\>(`event`, `listener`): [`ProcessingCacheService`](../wiki/ProcessingCacheService.ProcessingCacheService)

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

[`ProcessingCacheService`](../wiki/ProcessingCacheService.ProcessingCacheService)

#### Inherited from

[BaseService](../wiki/BaseService.BaseService).[on](../wiki/BaseService.BaseService#on)

#### Defined in

[src/services/BaseService.ts:18](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L18)

___

### setChatCache

▸ **setChatCache**(`chat`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `chat` | `ShortChatInfo` |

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
| `user` | `VkUser` |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/services/ProcessingCacheService.ts:34](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingCacheService.ts#L34)
