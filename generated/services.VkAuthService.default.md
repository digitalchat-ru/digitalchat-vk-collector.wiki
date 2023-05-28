# Class: default

[services/VkAuthService](../wiki/services.VkAuthService).default

## Hierarchy

- [`default`](../wiki/services.BaseService.default)

  ↳ **`default`**

## Table of contents

### Constructors

- [constructor](../wiki/services.VkAuthService.default#constructor)

### Properties

- [emitter](../wiki/services.VkAuthService.default#emitter)
- [logger](../wiki/services.VkAuthService.default#logger)
- [redisService](../wiki/services.VkAuthService.default#redisservice)
- [requestPromise](../wiki/services.VkAuthService.default#requestpromise)
- [vkCredentials](../wiki/services.VkAuthService.default#vkcredentials)

### Methods

- [authorize](../wiki/services.VkAuthService.default#authorize)
- [emit](../wiki/services.VkAuthService.default#emit)
- [getToken](../wiki/services.VkAuthService.default#gettoken)
- [on](../wiki/services.VkAuthService.default#on)

## Constructors

### constructor

• **new default**(`props`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`VkAuthServiceProps`](../wiki/services.VkAuthService.VkAuthServiceProps) |

#### Overrides

[default](../wiki/services.BaseService.default).[constructor](../wiki/services.BaseService.default#constructor)

#### Defined in

[src/services/VkAuthService.ts:25](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkAuthService.ts#L25)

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

▸ **emit**<`U`\>(`event`, `listener`): [`default`](../wiki/services.VkAuthService.default)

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

[`default`](../wiki/services.VkAuthService.default)

#### Inherited from

[default](../wiki/services.BaseService.default).[emit](../wiki/services.BaseService.default#emit)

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

▸ **on**<`U`\>(`event`, `listener`): [`default`](../wiki/services.VkAuthService.default)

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

[`default`](../wiki/services.VkAuthService.default)

#### Inherited from

[default](../wiki/services.BaseService.default).[on](../wiki/services.BaseService.default#on)

#### Defined in

[src/services/BaseService.ts:18](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L18)
