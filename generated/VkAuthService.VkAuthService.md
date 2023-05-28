# Class: VkAuthService

[VkAuthService](../wiki/VkAuthService).VkAuthService

## Hierarchy

- [`BaseService`](../wiki/BaseService.BaseService)

  ↳ **`VkAuthService`**

## Table of contents

### Constructors

- [constructor](../wiki/VkAuthService.VkAuthService#constructor)

### Properties

- [emitter](../wiki/VkAuthService.VkAuthService#emitter)
- [logger](../wiki/VkAuthService.VkAuthService#logger)
- [redisService](../wiki/VkAuthService.VkAuthService#redisservice)
- [requestPromise](../wiki/VkAuthService.VkAuthService#requestpromise)
- [vkCredentials](../wiki/VkAuthService.VkAuthService#vkcredentials)

### Methods

- [authorize](../wiki/VkAuthService.VkAuthService#authorize)
- [emit](../wiki/VkAuthService.VkAuthService#emit)
- [getToken](../wiki/VkAuthService.VkAuthService#gettoken)
- [on](../wiki/VkAuthService.VkAuthService#on)

## Constructors

### constructor

• **new VkAuthService**(`props`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`VkAuthServiceProps`](../wiki/VkAuthService.VkAuthServiceProps) |

#### Overrides

[BaseService](../wiki/BaseService.BaseService).[constructor](../wiki/BaseService.BaseService#constructor)

#### Defined in

[src/services/VkAuthService.ts:24](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkAuthService.ts#L24)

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

[src/services/VkAuthService.ts:21](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkAuthService.ts#L21)

___

### requestPromise

• **requestPromise**: `DirectAuthorization`

#### Defined in

[src/services/VkAuthService.ts:20](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkAuthService.ts#L20)

___

### vkCredentials

• **vkCredentials**: `VkCredentials`

#### Defined in

[src/services/VkAuthService.ts:22](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkAuthService.ts#L22)

## Methods

### authorize

▸ **authorize**(): `Promise`<{ `email?`: `string` ; `expires`: `number` ; `token`: `string` ; `user`: `number`  }\>

#### Returns

`Promise`<{ `email?`: `string` ; `expires`: `number` ; `token`: `string` ; `user`: `number`  }\>

#### Defined in

[src/services/VkAuthService.ts:38](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkAuthService.ts#L38)

___

### emit

▸ **emit**<`U`\>(`event`, `listener`): [`VkAuthService`](../wiki/VkAuthService.VkAuthService)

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

[`VkAuthService`](../wiki/VkAuthService.VkAuthService)

#### Inherited from

[BaseService](../wiki/BaseService.BaseService).[emit](../wiki/BaseService.BaseService#emit)

#### Defined in

[src/services/BaseService.ts:23](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L23)

___

### getToken

▸ **getToken**(): `Promise`<`string`\>

#### Returns

`Promise`<`string`\>

#### Defined in

[src/services/VkAuthService.ts:42](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkAuthService.ts#L42)

___

### on

▸ **on**<`U`\>(`event`, `listener`): [`VkAuthService`](../wiki/VkAuthService.VkAuthService)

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

[`VkAuthService`](../wiki/VkAuthService.VkAuthService)

#### Inherited from

[BaseService](../wiki/BaseService.BaseService).[on](../wiki/BaseService.BaseService#on)

#### Defined in

[src/services/BaseService.ts:18](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L18)
