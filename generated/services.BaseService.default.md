# Class: default<Events\>

[services/BaseService](../wiki/services.BaseService).default

## Type parameters

| Name | Type |
| :------ | :------ |
| `Events` | extends `Record`<`string`, (...`args`: `any`[]) => `void`\> = {} |

## Hierarchy

- [`AbstractService`](../wiki/services.BaseService.AbstractService)<[`BaseServiceProps`](../wiki/services.BaseService.BaseServiceProps)\>

  ↳ **`default`**

  ↳↳ [`default`](../wiki/services.ProcessingCacheService.default)

  ↳↳ [`default`](../wiki/services.ProcessingService.default)

  ↳↳ [`default`](../wiki/services.RedisService.default)

  ↳↳ [`default`](../wiki/services.VkAuthService.default)

  ↳↳ [`default`](../wiki/services.VkService.default)

## Table of contents

### Constructors

- [constructor](../wiki/services.BaseService.default#constructor)

### Properties

- [emitter](../wiki/services.BaseService.default#emitter)
- [logger](../wiki/services.BaseService.default#logger)

### Methods

- [emit](../wiki/services.BaseService.default#emit)
- [on](../wiki/services.BaseService.default#on)

## Constructors

### constructor

• **new default**<`Events`\>(`props`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Events` | extends `Record`<`string`, (...`args`: `any`[]) => `void`\> = {} |

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | `any` |

#### Overrides

[AbstractService](../wiki/services.BaseService.AbstractService).[constructor](../wiki/services.BaseService.AbstractService#constructor)

#### Defined in

[src/services/BaseService.ts:28](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L28)

## Properties

### emitter

• **emitter**: `EventEmitter`

#### Defined in

[src/services/BaseService.ts:16](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L16)

___

### logger

• **logger**: `Logger`

#### Defined in

[src/services/BaseService.ts:15](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L15)

## Methods

### emit

▸ **emit**<`U`\>(`event`, `listener`): [`default`](../wiki/services.BaseService.default)<`Events`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `U` | extends `string` \| `number` \| `symbol` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `U` |
| `listener` | `Events`[`U`] |

#### Returns

[`default`](../wiki/services.BaseService.default)<`Events`\>

#### Defined in

[src/services/BaseService.ts:23](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L23)

___

### on

▸ **on**<`U`\>(`event`, `listener`): [`default`](../wiki/services.BaseService.default)<`Events`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `U` | extends `string` \| `number` \| `symbol` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `U` |
| `listener` | `Events`[`U`] |

#### Returns

[`default`](../wiki/services.BaseService.default)<`Events`\>

#### Defined in

[src/services/BaseService.ts:18](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L18)
