# Class: VkAuthService

[services](../wiki/services).VkAuthService

## Hierarchy

- [`BaseService`](../wiki/services.BaseService)

  ↳ **`VkAuthService`**

## Table of contents

### Constructors

- [constructor](../wiki/services.VkAuthService#constructor)

### Properties

- [emitter](../wiki/services.VkAuthService#emitter)
- [logger](../wiki/services.VkAuthService#logger)
- [redisService](../wiki/services.VkAuthService#redisservice)
- [requestPromise](../wiki/services.VkAuthService#requestpromise)
- [vkCredentials](../wiki/services.VkAuthService#vkcredentials)

### Methods

- [authorize](../wiki/services.VkAuthService#authorize)
- [emit](../wiki/services.VkAuthService#emit)
- [getToken](../wiki/services.VkAuthService#gettoken)
- [on](../wiki/services.VkAuthService#on)

## Constructors

### constructor

• **new VkAuthService**(`props`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`VkAuthServiceProps`](../wiki/services.VkAuthServiceProps) |

#### Overrides

[BaseService](../wiki/services.BaseService).[constructor](../wiki/services.BaseService#constructor)

#### Defined in

[src/services/VkAuthService.ts:24](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkAuthService.ts#L24)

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

[src/services/VkAuthService.ts:21](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkAuthService.ts#L21)

___

### requestPromise

• **requestPromise**: `DirectAuthorization`

#### Defined in

[src/services/VkAuthService.ts:20](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkAuthService.ts#L20)

___

### vkCredentials

• **vkCredentials**: [`VkCredentials`](../wiki/services#vkcredentials)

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

▸ **emit**<`U`\>(`event`, `listener`): [`VkAuthService`](../wiki/services.VkAuthService)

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

[`VkAuthService`](../wiki/services.VkAuthService)

#### Inherited from

[BaseService](../wiki/services.BaseService).[emit](../wiki/services.BaseService#emit)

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

▸ **on**<`U`\>(`event`, `listener`): [`VkAuthService`](../wiki/services.VkAuthService)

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

[`VkAuthService`](../wiki/services.VkAuthService)

#### Inherited from

[BaseService](../wiki/services.BaseService).[on](../wiki/services.BaseService#on)

#### Defined in

[src/services/BaseService.ts:18](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L18)
