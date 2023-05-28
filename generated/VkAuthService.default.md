# Class: default

[VkAuthService](../wiki/VkAuthService).default

## Hierarchy

- [`default`](../wiki/BaseService.default)

  ↳ **`default`**

## Table of contents

### Constructors

- [constructor](../wiki/VkAuthService.default#constructor)

### Properties

- [emitter](../wiki/VkAuthService.default#emitter)
- [logger](../wiki/VkAuthService.default#logger)
- [redisService](../wiki/VkAuthService.default#redisservice)
- [requestPromise](../wiki/VkAuthService.default#requestpromise)
- [vkCredentials](../wiki/VkAuthService.default#vkcredentials)

### Methods

- [authorize](../wiki/VkAuthService.default#authorize)
- [emit](../wiki/VkAuthService.default#emit)
- [getToken](../wiki/VkAuthService.default#gettoken)
- [on](../wiki/VkAuthService.default#on)

## Constructors

### constructor

• **new default**(`props`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`VkAuthServiceProps`](../wiki/VkAuthService.VkAuthServiceProps) |

#### Overrides

[default](../wiki/BaseService.default).[constructor](../wiki/BaseService.default#constructor)

#### Defined in

[src/services/VkAuthService.ts:25](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkAuthService.ts#L25)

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

[src/services/VkAuthService.ts:22](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkAuthService.ts#L22)

___

### requestPromise

• **requestPromise**: `DirectAuthorization`

#### Defined in

[src/services/VkAuthService.ts:21](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkAuthService.ts#L21)

___

### vkCredentials

• **vkCredentials**: `VkCredentials`

#### Defined in

[src/services/VkAuthService.ts:23](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkAuthService.ts#L23)

## Methods

### authorize

▸ **authorize**(): `Promise`<{ `email?`: `string` ; `expires`: `number` ; `token`: `string` ; `user`: `number`  }\>

#### Returns

`Promise`<{ `email?`: `string` ; `expires`: `number` ; `token`: `string` ; `user`: `number`  }\>

#### Defined in

[src/services/VkAuthService.ts:39](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkAuthService.ts#L39)

___

### emit

▸ **emit**<`U`\>(`event`, `listener`): [`default`](../wiki/VkAuthService.default)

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

[`default`](../wiki/VkAuthService.default)

#### Inherited from

[default](../wiki/BaseService.default).[emit](../wiki/BaseService.default#emit)

#### Defined in

[src/services/BaseService.ts:23](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L23)

___

### getToken

▸ **getToken**(): `Promise`<`string`\>

#### Returns

`Promise`<`string`\>

#### Defined in

[src/services/VkAuthService.ts:43](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkAuthService.ts#L43)

___

### on

▸ **on**<`U`\>(`event`, `listener`): [`default`](../wiki/VkAuthService.default)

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

[`default`](../wiki/VkAuthService.default)

#### Inherited from

[default](../wiki/BaseService.default).[on](../wiki/BaseService.default#on)

#### Defined in

[src/services/BaseService.ts:18](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L18)
