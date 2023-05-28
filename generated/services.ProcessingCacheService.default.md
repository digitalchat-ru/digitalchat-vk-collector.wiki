# Class: default

[services/ProcessingCacheService](../wiki/services.ProcessingCacheService).default

## Hierarchy

- [`default`](../wiki/services.BaseService.default)

  ↳ **`default`**

## Table of contents

### Constructors

- [constructor](../wiki/services.ProcessingCacheService.default#constructor)

### Properties

- [emitter](../wiki/services.ProcessingCacheService.default#emitter)
- [logger](../wiki/services.ProcessingCacheService.default#logger)
- [redisService](../wiki/services.ProcessingCacheService.default#redisservice)

### Methods

- [emit](../wiki/services.ProcessingCacheService.default#emit)
- [getChatFromCache](../wiki/services.ProcessingCacheService.default#getchatfromcache)
- [getUserFromCache](../wiki/services.ProcessingCacheService.default#getuserfromcache)
- [on](../wiki/services.ProcessingCacheService.default#on)
- [setChatCache](../wiki/services.ProcessingCacheService.default#setchatcache)
- [setUserCache](../wiki/services.ProcessingCacheService.default#setusercache)

## Constructors

### constructor

• **new default**(`props`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`ProcessingCacheServiceProps`](../wiki/services.ProcessingCacheService.ProcessingCacheServiceProps) |

#### Overrides

[default](../wiki/services.BaseService.default).[constructor](../wiki/services.BaseService.default#constructor)

#### Defined in

[src/services/ProcessingCacheService.ts:19](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingCacheService.ts#L19)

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

### redisService

• **redisService**: [`default`](../wiki/services.RedisService.default)

#### Defined in

[src/services/ProcessingCacheService.ts:17](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingCacheService.ts#L17)

## Methods

### emit

▸ **emit**<`U`\>(`event`, `listener`): [`default`](../wiki/services.ProcessingCacheService.default)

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

[`default`](../wiki/services.ProcessingCacheService.default)

#### Inherited from

[default](../wiki/services.BaseService.default).[emit](../wiki/services.BaseService.default#emit)

#### Defined in

[src/services/BaseService.ts:23](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L23)

___

### getChatFromCache

▸ **getChatFromCache**(`chatId`): `Promise`<[`ShortChatInfo`](../wiki/entities.ShortChatInfo.ShortChatInfo)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `chatId` | `number` |

#### Returns

`Promise`<[`ShortChatInfo`](../wiki/entities.ShortChatInfo.ShortChatInfo)\>

#### Defined in

[src/services/ProcessingCacheService.ts:45](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingCacheService.ts#L45)

___

### getUserFromCache

▸ **getUserFromCache**(`userId`): `Promise`<[`VkUser`](../wiki/entities.VkUser.VkUser)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `userId` | `number` |

#### Returns

`Promise`<[`VkUser`](../wiki/entities.VkUser.VkUser)\>

#### Defined in

[src/services/ProcessingCacheService.ts:24](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingCacheService.ts#L24)

___

### on

▸ **on**<`U`\>(`event`, `listener`): [`default`](../wiki/services.ProcessingCacheService.default)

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

[`default`](../wiki/services.ProcessingCacheService.default)

#### Inherited from

[default](../wiki/services.BaseService.default).[on](../wiki/services.BaseService.default#on)

#### Defined in

[src/services/BaseService.ts:18](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L18)

___

### setChatCache

▸ **setChatCache**(`chat`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `chat` | [`ShortChatInfo`](../wiki/entities.ShortChatInfo.ShortChatInfo) |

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
| `user` | [`VkUser`](../wiki/entities.VkUser.VkUser) |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/services/ProcessingCacheService.ts:34](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingCacheService.ts#L34)
