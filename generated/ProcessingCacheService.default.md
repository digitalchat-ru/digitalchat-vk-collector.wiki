# Class: default

[ProcessingCacheService](../wiki/ProcessingCacheService).default

## Hierarchy

- [`default`](../wiki/BaseService.default)

  ↳ **`default`**

## Table of contents

### Constructors

- [constructor](../wiki/ProcessingCacheService.default#constructor)

### Properties

- [emitter](../wiki/ProcessingCacheService.default#emitter)
- [logger](../wiki/ProcessingCacheService.default#logger)
- [redisService](../wiki/ProcessingCacheService.default#redisservice)

### Methods

- [emit](../wiki/ProcessingCacheService.default#emit)
- [getChatFromCache](../wiki/ProcessingCacheService.default#getchatfromcache)
- [getUserFromCache](../wiki/ProcessingCacheService.default#getuserfromcache)
- [on](../wiki/ProcessingCacheService.default#on)
- [setChatCache](../wiki/ProcessingCacheService.default#setchatcache)
- [setUserCache](../wiki/ProcessingCacheService.default#setusercache)

## Constructors

### constructor

• **new default**(`props`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`ProcessingCacheServiceProps`](../wiki/ProcessingCacheService.ProcessingCacheServiceProps) |

#### Overrides

[default](../wiki/BaseService.default).[constructor](../wiki/BaseService.default#constructor)

#### Defined in

[src/services/ProcessingCacheService.ts:19](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingCacheService.ts#L19)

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

### redisService

• **redisService**: [`default`](../wiki/RedisService.default)

#### Defined in

[src/services/ProcessingCacheService.ts:17](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/ProcessingCacheService.ts#L17)

## Methods

### emit

▸ **emit**<`U`\>(`event`, `listener`): [`default`](../wiki/ProcessingCacheService.default)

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

[`default`](../wiki/ProcessingCacheService.default)

#### Inherited from

[default](../wiki/BaseService.default).[emit](../wiki/BaseService.default#emit)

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

▸ **on**<`U`\>(`event`, `listener`): [`default`](../wiki/ProcessingCacheService.default)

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

[`default`](../wiki/ProcessingCacheService.default)

#### Inherited from

[default](../wiki/BaseService.default).[on](../wiki/BaseService.default#on)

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
